# 10 — Deployment and DevOps

> Docker, Render, Vercel, CI, environment variables — and the five failed deploys that taught the real lessons. The failure stories are the valuable part; interviewers have heard "I used Docker" before.

---

## Executive Summary

The backend deploys as a **Docker image on Render** (Singapore region) with a **free Postgres 16** in the same region. The frontend is a **Vercel project** rooted at `frontend/`. CI runs **ruff + mypy strict + pytest** on the backend and **lint + tsc + build** on the frontend via GitHub Actions.

The deploy took **five attempts** to land. Four were real configuration bugs, each with a genuine lesson; the fifth was the platform. Then a real architectural bug appeared that only production could reveal: every planning turn OOM-killed the 512 MB instance.

**Live:** `https://trippilot-api.onrender.com`

---

## 1. Docker

```dockerfile
FROM python:3.11-slim

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

WORKDIR /app

COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/uv

COPY pyproject.toml ./
COPY app ./app
COPY mcp_servers ./mcp_servers
COPY alembic.ini ./

RUN uv pip install --system --no-cache .

COPY docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh
RUN chmod +x /usr/local/bin/docker-entrypoint.sh

EXPOSE 8000
ENTRYPOINT ["/usr/local/bin/docker-entrypoint.sh"]
```

### Line by line

| Line | Why |
|---|---|
| `python:3.11-slim` | Debian-slim: much smaller than the full image, and unlike `alpine` it uses glibc — musl breaks or slows some Python wheels (notably anything with C extensions) and forces source builds |
| `PYTHONUNBUFFERED=1` | **Essential for containers.** Without it, stdout is block-buffered when not a TTY, so logs appear in chunks or vanish on crash — exactly when you need them |
| `PYTHONDONTWRITEBYTECODE=1` | No `.pyc` files; the container is ephemeral so caching them just adds layer size |
| `COPY --from=ghcr.io/astral-sh/uv` | Pulls the `uv` binary from its published image. Far faster than pip. |
| `COPY app` **and** `COPY mcp_servers` | **Both are required** — this was a real bug (§3) |
| Source **before** install | The hatchling build backend packages `app` and `mcp_servers`, so they must exist when the wheel builds |
| `--system --no-cache` | No virtualenv inside a container (the container *is* the isolation); no cache to keep the layer small |
| `ENTRYPOINT` not `CMD` | The entrypoint always runs; `CMD` would be overridable |

### The layer-caching trade-off — be honest about it

The conventional optimization is to copy dependency manifests, install, *then* copy source — so a source change doesn't invalidate the dependency layer.

**That's not possible here.** The build backend packages `app` and `mcp_servers`, so `uv pip install .` fails if they don't exist. Source must be copied first.

> *"I know the ordering is suboptimal for layer caching — every source change reinstalls dependencies. The cause is that `pyproject.toml` uses hatchling to package `app` and `mcp_servers`, so the install can't run before the source exists. The fix would be a multi-stage build: install dependencies from a lockfile in a builder stage, then copy site-packages and the source into a slim runtime stage. That also produces a smaller final image, since `uv` and build tooling never reach it. I didn't do it because I have no Docker locally, so I couldn't iterate on a multi-stage build I couldn't test — which is its own lesson."*

### The entrypoint

```sh
#!/bin/sh
set -e

if [ -n "$DATABASE_URL" ]; then
  echo "running migrations..."
  alembic upgrade head
else
  echo "DATABASE_URL unset — skipping migrations"
fi

exec uvicorn app.main:app \
  --host 0.0.0.0 \
  --port "${PORT:-8000}" \
  --proxy-headers \
  --forwarded-allow-ips="*" \
  --ws-ping-interval 20 \
  --ws-ping-timeout 60
```

**Six deliberate choices:**

| Choice | Why |
|---|---|
| `set -e` | Exit on any error. A failed migration must fail the container, not start a server against a stale schema. |
| Migrations at **start**, not build | The database isn't reachable at build time, and the same image must run against dev, staging, and prod |
| `if [ -n "$DATABASE_URL" ]` | Lets the image run without a database (smoke tests) |
| **`exec`** | **The important one.** uvicorn *replaces* the shell as PID 1, so the platform's `SIGTERM` reaches uvicorn directly and in-flight WebSockets close cleanly. Without `exec`, the shell is PID 1, doesn't forward signals, and the container gets SIGKILLed with sockets open. |
| `--host 0.0.0.0` | Bind all interfaces. `127.0.0.1` is unreachable from outside the container — a classic first-container mistake. |
| `--port "${PORT:-8000}"` | Render injects `$PORT`. Hardcoding 8000 means the platform can't route to you. |
| `--proxy-headers --forwarded-allow-ips="*"` | Render terminates TLS at its edge and forwards HTTP. Without these, uvicorn sees the proxy IP and thinks the scheme is `http`. |
| `--ws-ping-interval 20 --ws-ping-timeout 60` | **Keeps WebSockets alive through a 30–90 s planning turn.** Idle proxies kill silent connections; a 20-second ping keeps the path warm. |

> **`exec` is a great small detail to volunteer.** *"One character of shell that matters a lot. Without `exec`, the shell stays PID 1 and swallows SIGTERM, so the platform waits its grace period and then SIGKILLs — dropping in-flight WebSocket turns with no close frame. With `exec`, uvicorn is PID 1 and gets the signal directly. It's the difference between a graceful shutdown and a hard kill, and it's invisible until you look for it."*

### docker-compose (local dev)

```yaml
services:
  postgres:
    image: pgvector/pgvector:pg16
    healthcheck: { test: ["CMD-SHELL", "pg_isready -U trippilot"], interval: 5s, ... }
  redis:
    image: redis:7-alpine
    healthcheck: { test: ["CMD", "redis-cli", "ping"], ... }
  backend:
    build: ./backend
    depends_on:
      postgres: { condition: service_healthy }
      redis:    { condition: service_healthy }
volumes:
  pgdata:
```

Three things worth pointing at:

1. **`condition: service_healthy`, not plain `depends_on`.** Plain `depends_on` only waits for the container to *start*, not for Postgres to accept connections. Without the healthcheck, the backend starts, tries to migrate, and fails against a database still initializing.
2. **Named volume `pgdata`** — data survives `docker compose down`. Without it, every restart is an empty database.
3. **`pgvector/pgvector:pg16`, not plain `postgres:16`** — the extension is available for future embedding work. Currently unused, and honest about it.
4. **No MCP server containers.** They're stdio subprocesses inside the backend process, so they need no separate services. The comment in the file says exactly this.

> **Note: Redis is in compose but unused by the app.** Say so if asked — *"It's provisioned for local dev because it's the obvious next dependency, but nothing connects to it. `redis_url` exists in settings and is empty. I'd rather have the honest answer than pretend there's caching."*

---

## 2. Render

```yaml
databases:
  - name: trippilot-db
    databaseName: trippilot
    user: trippilot
    plan: free
    postgresMajorVersion: "16"
    region: singapore          # MUST match the web service

services:
  - type: web
    name: trippilot-api
    runtime: docker
    plan: free
    region: singapore
    rootDir: backend
    dockerfilePath: ./Dockerfile
    healthCheckPath: /api/v1/health
    envVars:
      - key: DATABASE_URL
        fromDatabase: { name: trippilot-db, property: connectionString }
      - key: ENVIRONMENT
        value: production
      - key: DEBUG
        value: "false"
      - key: CHECKPOINTER
        value: postgres
      - key: JWT_SECRET
        generateValue: true
      - key: CORS_ORIGINS
        sync: false
      - key: OPENAI_API_KEY
        sync: false
      - key: OPENWEATHER_KEY
        sync: false
      - key: GOOGLE_MAPS_KEY
        sync: false
      - key: GOOGLE_CLIENT_ID
        sync: false
```

### Infrastructure as code

The whole backend infrastructure is one committed file. Someone can fork this repo, point Render at it, enter five secrets, and have a running system. That's the value of IaC over dashboard clicking: **reproducible, reviewable, and diffable**.

### Every setting, explained

| Setting | Why |
|---|---|
| `region: singapore` (**both**) | Closest free region to Indian users and to the Google APIs called. **On both** — see failure #3. |
| `rootDir: backend` | The repo is a monorepo; the backend builds from its own directory |
| `dockerfilePath: ./Dockerfile` | **Relative to `rootDir`, not the repo root** — see failure #1 |
| `healthCheckPath` | Render probes this; a failing probe blocks the deploy from going live |
| `fromDatabase` | Render injects the connection string — no manual copy, no stale value |
| `DEBUG: "false"` | No tracebacks in HTTP responses |
| `CHECKPOINTER: postgres` | **Not optional here.** The free tier spins down; without durable checkpoints a conversation loses its agent state on every spindown. |
| `generateValue: true` | Render generates the JWT secret once and holds it. Guarantees production never uses the dev default in `config.py` — which is public in the repo. |
| `sync: false` | Declared here, entered in the dashboard, never in git |

### Why Render, not Replit

`PROJECT_PLAN.md` §12 originally named Replit. That changed:

> *"Two workload characteristics ruled it out. The MCP servers are spawned subprocesses, and this app holds WebSockets open for 30 to 90 seconds during a planning turn. Neither is what Replit's hosting is built for. The plan already named Render and Railway as the production path, so it was moving to the intended target earlier rather than a change of direction.*
>
> *The important part is that the image stays plain Docker with no platform-specific code, so migrating to Fly, Railway, or ECS is a config change — not a rewrite. That's the real reason to containerize: portability, not packaging."*

### The free-tier constraints, and what each forced

| Constraint | Consequence |
|---|---|
| **512 MB RAM** | Caused the OOM. Forced `_MAX_CONCURRENT_CALLS = 2`. Current peak ~420 MB — thin. |
| **0.1 CPU** | Process spawning was disproportionately expensive; the memory fix also cut latency |
| **Spins down when idle** | ~30 s cold start; makes `CHECKPOINTER=postgres` mandatory |
| **One Postgres per workspace** | The region fix required deleting and recreating the database |
| **Region immutable** | Couldn't just edit the region — had to recreate |

---

## 3. The Five Failed Deploys

This section is your interview material. Each failure has a genuine, transferable lesson.

### Failure 1 — `dockerfilePath` resolution

**Symptom:** build couldn't find the Dockerfile.

**Cause:** Render resolves `dockerfilePath` relative to **`rootDir`**, not the repo root — contradicting its own documentation. A repo-root-relative `backend/Dockerfile` resolved to `backend/backend/Dockerfile`.

**Lesson:** *"Documentation describes intent; behaviour is ground truth. When a path resolves somewhere unexpected, the fastest debugging move is to make the error tell you what path it actually tried — the doubled `backend/backend/` in the message was the whole answer."*

### Failure 2 — empty `CORS_ORIGINS` crashed the boot

**Symptom:** container started, immediately died with `SettingsError`.

**Cause:** `cors_origins: list[str]` makes pydantic-settings **JSON-parse** the env var. `CORS_ORIGINS=""` isn't "unset" — it's *invalid JSON*, so it raises instead of falling back to the default.

**Lesson, and the interesting part:** *"I initially thought this was a pydantic-settings wart. After thinking about it I decided it's correct. A malformed CORS config that silently falls back to a default produces opaque browser errors an hour later, in a different system, with no stack trace pointing at the cause. A loud boot failure is the better outcome. Fail-fast on configuration is worth defending even when it's the thing blocking your deploy at 2am."*

Reversing your own initial judgement, with a reason, is a strong signal.

### Failure 3 — the region mismatch (the best one)

**Symptom:** `socket.gaierror: Name or service not known` when connecting to the database.

**Cause:** `region: singapore` was set on the web service but **not on the database**, so the database defaulted to Oregon. Render's `connectionString` is an **internal hostname that only resolves within a region**.

**Fix:** set `region` on the database. But region is **immutable**, and the free tier allows one Postgres per workspace — so this required **deleting and recreating** the (fortunately empty) database.

**Lesson:** *"The error pointed nowhere near the cause. `gaierror` is DNS resolution failure, which reads like a networking or typo problem — not 'your two resources are on different continents'. The insight was realising the hostname was *internal*, which means it's scoped, which means scope is the variable. When an error message is misleading, the useful question isn't 'what's wrong with this connection' but 'what assumption does this connection string encode'.*
>
> *The operational lesson is separate: region is immutable and the free tier allows one database, so a five-second config mistake cost a full teardown and recreate. Immutable infrastructure attributes deserve attention proportional to how hard they are to change, not how hard they are to set."*

### Failure 4 — the deploy timeout that wasn't my bug

**Symptom:** deploy timed out — a 12.5-minute gap between "Deploying…" and container start.

**Cause:** free-tier scheduling. **The retry took 4 seconds.**

**Lesson:** *"Not every red build is your bug. I'd just fixed three real config errors, so my prior was strongly 'I broke something again' — and I spent time looking for a fourth mistake that didn't exist. The tell was that nothing in the logs indicated *my* code; the gap was entirely before the container started. Distinguishing 'my failure' from 'platform failure' saves real time, and the way to do it is to ask which component the evidence actually implicates."*

### Failure 5 — the OOM (the real one)

Covered fully in [`09-AI-System.md`](./09-AI-System.md) §4 and [`12-Performance-Optimization.md`](./12-Performance-Optimization.md).

Summary: `get_tools()` with no server name spawned all four MCP servers per call; the Researcher fans out ~8 concurrent calls; peak ~32 interpreters / ~1.6 GB against a 512 MB cap. Fixed by scoping discovery to one server and adding a semaphore. **~32 procs/1.6 GB → 3 procs/174 MB, measured.**

**Lesson:** *"This one couldn't have been found locally. On a 16 GB laptop the behaviour was identical — it just never hit a ceiling, so it presented as 'planning feels a bit slow', which is easy to blame on the LLM. The constraint was the teacher. It's a good argument for developing against production-like resource limits, and for the general principle that you should be suspicious of 'it's just slow' as an explanation."*

---

## 4. The Docker bugs found *before* deploying

Two bugs caught by reviewing the container surface — worth telling because they demonstrate a habit, not just a fix.

### Bug A — `mcp_servers/` was never in the image

The Dockerfile copied only `app`. But every MCP server is spawned as `python -m mcp_servers.<name>` (`app/mcp/config.py`).

**Consequence in production:** all four tool servers would fail with `ModuleNotFoundError`. And because `call_tool` catches every exception and returns `None`, **there would be no crash** — the Researcher would return an empty bundle and the agents would silently degrade to ungrounded LLM output. Plans would look fine and be entirely hallucinated.

> **This is the story to tell about failure modes:** *"That's the worst class of bug — no error, no alert, just quietly worse answers. It's exactly the failure mode my whole architecture exists to prevent, hiding inside my deployment config. And it would have been invisible in a smoke test: the app boots, auth works, planning returns an itinerary. You'd only notice by checking whether the places were real.*
>
> *I caught it by reading the Dockerfile against `app/mcp/config.py` while reviewing the container surface. But I caught it by *reading*, not by *running* — I had no Docker locally, so the image had never been built. That's luck, and the fix is to build the image locally on day one, which is what I'd do differently."*

### Bug B — no `alembic.ini`, no migration step

There was no way to create the schema on a deployed database.

**Fix:** copy `alembic.ini`, add `mcp_servers` to `[tool.hatch.build.targets.wheel]`, reorder the COPY so source precedes install, add the entrypoint, and add `.dockerignore` (which also keeps `.env` out of the image — otherwise local secrets bake into a layer and persist even if a later layer deletes the file).

---

## 5. Vercel

Configured through the dashboard rather than a file — Next.js needs no config on Vercel.

| Setting | Value |
|---|---|
| Root directory | `frontend` |
| Framework | Next.js (auto-detected) |
| Build | `pnpm build` |

**Environment variables:**

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_API_URL` | `https://trippilot-api.onrender.com` |
| `NEXT_PUBLIC_WS_URL` | `wss://trippilot-api.onrender.com` |
| `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | Google Sign-In |
| `NEXT_PUBLIC_GOOGLE_MAPS_KEY` | Route map |

### Two documented footguns

**1. `NEXT_PUBLIC_*` are baked in at build time.**

```typescript
const API_URL = process.env.NEXT_PUBLIC_API_URL ?? "http://localhost:8000";
```

If unset at build, the fallback is compiled into the client bundle. The production site then calls `localhost:8000` — which works perfectly on the developer's machine and fails for everyone else.

> *"This is a nasty one because it fails *only for other people*. The developer has a local backend running, so it looks fine. The variable has to be set before the build, not at runtime, because `NEXT_PUBLIC_*` are string-substituted into the bundle. And by definition anything in that bundle is public — which is why the Maps key needs HTTP-referrer restrictions in the Google console, not secrecy."*

**2. `wss://`, not `ws://`.** A browser on an HTTPS page refuses to open an insecure WebSocket (mixed content), and the failure is a console error that's easy to miss.

### The circular deploy dependency

There's an ordering problem worth naming:

1. Deploy the backend → get the Render URL
2. Set `NEXT_PUBLIC_*` on Vercel → deploy the frontend → get the Vercel origin
3. **Go back** and add the Vercel origin to `CORS_ORIGINS` on Render
4. **And** add it to the Google OAuth authorized origins

> *"The frontend needs the backend's URL and the backend needs the frontend's origin, so it's a two-pass deploy. That's fine once you know it, but it's exactly the kind of thing that's forgotten on the second environment. In a more mature setup I'd use predictable custom domains so both are known before either deploys — which removes the ordering problem entirely rather than documenting it."*

---

## 6. CI/CD

### Backend (`.github/workflows/backend-ci.yml`)

Triggers on push/PR touching `backend/**`:

```
ruff check          → lint + import sorting
mypy --strict       → full type checking
pytest              → 102 tests, against a Postgres service container
```

The workflow provisions a Postgres service and sets `TEST_DATABASE_URL`, because the API tests are genuine integration tests against a real database (§11).

### Frontend (`frontend-ci.yml`)

```
pnpm install --frozen-lockfile
pnpm lint
tsc --noEmit
pnpm build
```

**`--frozen-lockfile`** fails if `pnpm-lock.yaml` doesn't match `package.json` — preventing silent dependency drift between local and CI.

**`tsc --noEmit` separately from `build`** because Next.js can be configured to ignore type errors during build. An explicit type check makes that impossible to skip accidentally.

### CD

**None.** Render auto-deploys on push to `main`; Vercel does the same for the frontend. There's no staging environment and no promotion gate.

> **Be direct about this:** *"There's no real CD pipeline — Render and Vercel both auto-deploy from `main`, which means a green CI run goes straight to production with no staging in between. That's acceptable for a portfolio project with one user and it's not acceptable for anything else.*
>
> *What's missing, in priority order: a staging environment that deploys first, smoke tests that run against it before promoting, and a documented rollback. Render keeps previous images so rollback is a dashboard click, but 'a click someone remembers' isn't a procedure. The one that would have caught my actual production bug is a post-deploy smoke test that runs a real planning turn — the OOM only appeared under a genuine turn, and no unit test would ever have caught it."*

### What CI catches, and what it doesn't

| Catches | Doesn't catch |
|---|---|
| Type errors (mypy strict) | Anything about the Docker image — **it's never built in CI** |
| Lint and import order | Migration correctness against real data |
| 102 backend tests | LLM output quality (no evals) |
| Frontend build failures | Browser behaviour (no E2E) |
| Dependency drift | Vulnerable dependencies (no `pip-audit`, no Dependabot) |

> **The most valuable CI addition:** *"`docker build` in CI. My image shipped without `mcp_servers/` and CI was completely green, because CI never built the image. A build step would have caught nothing by itself — but `docker build` followed by running the container and hitting `/health` would have caught the missing alembic.ini immediately, and a smoke test that runs a planning turn would have caught the missing MCP servers. That's the single highest-value thing missing from my pipeline."*

---

## 7. Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `ENVIRONMENT` | `local` | `local` / `staging` / `production` |
| `DEBUG` | `true` | Tracebacks in responses — **must be false in prod** |
| `CORS_ORIGINS` | `["http://localhost:3000"]` | **JSON array.** Empty crashes the boot. |
| `DATABASE_URL` | `""` | Coerced to `+asyncpg` by a field validator |
| `CHECKPOINTER` | `memory` | `postgres` in production |
| `JWT_SECRET` | dev default | **Generated by Render in prod** |
| `JWT_ALGORITHM` | `HS256` | |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `1440` | 24 hours |
| `OPENAI_API_KEY` | `""` | |
| `OPENWEATHER_KEY` | `""` | Passed only to the weather MCP server |
| `GOOGLE_MAPS_KEY` | `""` | Passed only to places + directions |
| `GOOGLE_CLIENT_ID` | `""` | OAuth audience — empty disables Google auth |
| `MODEL_ROUTER` | `gpt-4o-mini` | |
| `MODEL_PLANNER` | `gpt-4o` | |
| `REDIS_URL` | `""` | **Unused** |
| `PORT` | `8000` | Injected by Render |

### Configuration design

**Convention over configuration** — sensible defaults in `config.py`, env vars override only what varies. The app runs locally with an almost-empty `.env`.

**Defaults are safe for local, unsafe for production** — which is why `JWT_SECRET` uses `generateValue: true` rather than relying on someone remembering to set it. Defaults should fail *safe*, and where they can't, the platform should enforce the override.

**The URL coercion:**
```python
@field_validator("database_url")
@classmethod
def _use_asyncpg_driver(cls, value: str) -> str:
    for prefix in ("postgresql://", "postgres://"):
        if value.startswith(prefix):
            return "postgresql+asyncpg://" + value[len(prefix):]
    return value
```
Managed hosts hand out driver-less URLs. Normalizing at the boundary means the platform's string is wired straight through — no hand-editing, so no stale hand-edited copy.

And the mirror, because the LangGraph checkpointer uses psycopg, not asyncpg:
```python
@property
def postgres_dsn(self) -> str:
    return self.database_url.replace("+asyncpg", "")
```

> *"Two database libraries, one connection string, and exactly one place that knows the difference. Four tests in `test_config.py` cover both directions, because a URL-mangling function is precisely the kind of thing that looks obviously correct and isn't."*

---

## 8. Monitoring and Logging — the honest gap

| Capability | Status |
|---|---|
| Platform logs | ✅ Render's log stream |
| Health check | ✅ `/api/v1/health` |
| Structured logging | ❌ **NOT BUILT** |
| Request IDs / correlation | ❌ **NOT BUILT** |
| Metrics (Prometheus) | ❌ **NOT BUILT** |
| Distributed tracing | ❌ **NOT BUILT** |
| Error tracking (Sentry) | ❌ **NOT BUILT** |
| Alerting | ❌ **NOT BUILT** |
| Uptime monitoring | ❌ **NOT BUILT** |
| LLM cost tracking | ❌ **NOT BUILT** |

> **The full answer:** *"This is the weakest area of the project, and I'd rather say that plainly than dress it up. I have Render's log stream and a health check. That's it.*
>
> *When the OOM happened I diagnosed it by *reasoning* about the code and then reproducing it locally with a measurement script. That worked, but it isn't repeatable and it doesn't scale — I got lucky that the failure mode was deducible from reading the adapter source.*
>
> *What I'd build, in dependency order. First, structured JSON logging with a request ID propagated through the whole turn, because everything else depends on being able to correlate. Then per-node duration and token counts from `parse_structured`, which is the one function every LLM call passes through, so it's a small change that gives me cost and latency per node at once. Then Sentry for exceptions, since right now an unhandled error is a line in a log stream nobody is watching. Then uptime monitoring, which for a free tier that spins down also tells me about cold starts.*
>
> *The general principle: I built a system that spends money per request and has a 30-to-90-second critical path, and I can't answer 'what did that cost' or 'which node was slow'. Those aren't nice-to-haves for this workload."*

---

## 9. Common Mistakes

| Mistake | Consequence |
|---|---|
| Not setting `PYTHONUNBUFFERED` | Logs buffered or lost on crash |
| Omitting `exec` in the entrypoint | Shell is PID 1; SIGTERM swallowed; hard kill |
| Binding `127.0.0.1` in a container | Unreachable from outside |
| Hardcoding the port | Platform can't route |
| Missing `--proxy-headers` behind TLS termination | Wrong scheme and client IP |
| Copying only part of the source | **Silent runtime failure** — the `mcp_servers` bug |
| No `.dockerignore` | Secrets baked into image layers |
| Setting `region` on only one resource | Internal hostnames don't resolve |
| Building without `NEXT_PUBLIC_*` set | Production calls `localhost` |
| `ws://` from an HTTPS page | Blocked as mixed content |
| Migrations at build time | Database unreachable; image not portable across environments |

---

## 10. Interview Questions

### Q: "Walk me through your deployment."
> "The backend is a Docker image on Render in the Singapore region, with a free Postgres 16 in the same region — same region deliberately, because Render's internal connection string only resolves within one. The whole thing is a committed `render.yaml` blueprint, so it's reproducible: fork the repo, point Render at it, enter five secrets. Secrets are `sync: false`, meaning declared in the file but entered in the dashboard, and the JWT secret uses `generateValue` so production can never fall back to the dev default that's public in my repo.
>
> The container entrypoint runs `alembic upgrade head` and then `exec`s uvicorn — `exec` so uvicorn is PID 1 and the platform's SIGTERM reaches it, which matters because I hold WebSockets open for 30 to 90 seconds during a planning turn. Uvicorn binds `$PORT` with proxy headers and 20-second WebSocket pings to survive idle proxies.
>
> The frontend is a Vercel project rooted at `frontend/`. It's a two-pass deploy: the frontend needs the backend's URL, and then the backend needs the frontend's origin added to CORS and to Google's authorized origins.
>
> It took five attempts, and four of those were real bugs worth talking about."

Then let them pick which failure to hear about. Have #3 (region) and #5 (OOM) ready.

### Q: "What was the hardest deployment problem?"
Tell **failure #3** for a debugging story or **failure #5** for an engineering story. Failure #3's punchline: *"the error was DNS resolution, and the cause was geography."*

### Q: "How would you improve your CI/CD?"
> "Three things, in order of value. First, `docker build` in CI — my image shipped without the `mcp_servers` directory and CI was completely green, because CI never built the image. Second, a staging environment with a post-deploy smoke test that runs a real planning turn. That's the one that would have caught my actual production bug: the OOM only appeared under a genuine turn, and no unit test would ever have found it. Third, dependency scanning — `pip-audit` and Dependabot — because right now nothing tells me a dependency has a CVE.
>
> Right now Render and Vercel auto-deploy from `main`, so green CI goes straight to production. That's fine for one user and not fine for anything else."

### Q: "How do you handle secrets?"
§7 and §07 §8. Key points: `sync: false`, `generateValue`, `.dockerignore` excluding `.env`, per-server env in the MCP registry for least privilege. Include the honest note about having briefly put a key in a tracked `.env.example`, and that the real answer is a pre-commit secret scanner because rotation is the only remediation once something is in git history.

### Q: "How do you do zero-downtime deploys?"
> "I don't, currently — free tier, no rolling deploys. The container gets SIGTERM and in-flight requests are cut off. `exec` in the entrypoint at least means uvicorn *receives* the signal rather than the shell swallowing it, so it can attempt a graceful shutdown.
>
> Doing it properly needs three things: rolling deploys with health-gated cutover so the new instance is serving before the old one drains; a SIGTERM handler that stops accepting new connections but lets in-flight requests finish; and for WebSockets specifically, sending a close frame with a code the client treats as 'reconnect' rather than 'auth failure'. My frontend already reconnects with backoff and skips retrying on 4401, so the client half is mostly there. The server half isn't."

---

## References
- `backend/Dockerfile`, `backend/docker-entrypoint.sh`, `render.yaml`, `docker-compose.yml`
- The OOM: [`09-AI-System.md`](./09-AI-System.md) §4, [`12-Performance-Optimization.md`](./12-Performance-Optimization.md)
- War stories: [`14-Project-Challenges.md`](./14-Project-Challenges.md)
- Testing: [`11-Testing.md`](./11-Testing.md)
