# 18 — Interview Questions, Part 3 (Process & Behavioural)

> **Executive summary.** The remaining questions: Git workflow, CI/CD, deployment lifecycle, environment variables, logging and monitoring, scalability, JSON vs XML, and the seven behavioural questions (requirement changes, technical debt, team collaboration, individual contribution, resource constraints, extensibility, and what you'd do differently).
>
> **Continues:** [`17-Interview-Questions-Part-1.md`](./17-Interview-Questions-Part-1.md), [`18-Interview-Questions-Part-2.md`](./18-Interview-Questions-Part-2.md)
>
> **A note on the behavioural half.** This is a solo project. Do not invent a team. "I worked alone" is a complete answer if you follow it with what you did instead of having colleagues — which reviewer role you played for yourself, what you wrote down because nobody else would remember it, and what you know you missed for lack of a second pair of eyes. **Interviewers can tell the difference between a candidate who worked alone and one who is pretending they didn't.**

---

## Q20 — "Describe your Git workflow."

### 1. Beginner answer

Solo project, so it's simple: I work on `main`, commit small and often with short lowercase messages, and push to GitHub. Pushing triggers a deploy on Render.

### 2. Intermediate answer

Conventions I hold to, from `CLAUDE.md`:

- **Short, human, lowercase messages** — `add weather mcp server`, `fix budget rounding`, `scope mcp calls to one server and cap concurrency`. No `feat:`/`chore:` prefixes, no generated footers.
- **One logical change per commit**, so history is a readable sequence of decisions.
- **The message says what changed and, when it isn't obvious, why.**

The last real commit before the deploy work was literally `scope mcp calls to one server and cap concurrency` — the fix and its two halves, readable a year later without opening the diff.

### 3. Advanced answer

Working solo, the honest position is that **I traded process for speed on purpose, and I know what that cost.** Committing to `main` is fine with one contributor and unacceptable with two, because there's no point at which anyone reviews a change before it's on the branch that deploys.

The team workflow I'd move to, and why each piece exists:

| Practice | What it actually prevents |
|---|---|
| Feature branches + PRs | Unreviewed code reaching the deploy branch |
| Branch protection on `main` | Accidental direct push and force-push |
| Required status checks | Merging something that doesn't compile or pass tests |
| At least one approving review | The single most effective defect-detection practice there is |
| Squash merge | A `main` history of logical changes rather than "wip" and "fix typo" |
| Conventional commits | Only if you're generating changelogs — otherwise it's ceremony |

On rebase versus merge: I'd rebase feature branches onto `main` before merging to keep history linear and bisectable, and never rebase a branch someone else has pulled, because rewriting shared history is how you lose other people's work.

**The practice I'd argue matters most is atomic commits**, and it's not about tidiness. It's about `git bisect`. When a bug appears and you don't know when it was introduced, bisect finds it in log₂(n) steps — but only if every commit builds and runs. A history of half-finished commits makes bisect useless, and bisect is the single most powerful debugging tool Git has.

### 4. What the interviewer is evaluating

Whether you understand *why* the practices exist, not whether you follow them. A solo dev who can explain what branch protection prevents is more valuable than a team dev who follows the process without knowing.

### 5. Common mistakes

- Inventing a team workflow you didn't use.
- "I commit at the end of the day" — commits are logical units, not time units.
- Not knowing what rebase does, or claiming to rebase shared branches.
- Committing secrets. (`.env` in `.gitignore`, and secrets via `sync: false` in `render.yaml`.)
- Dismissing commit hygiene as cosmetic without knowing about bisect.

### 6. Follow-ups

**"How would you handle a merge conflict?"**
Read both sides and understand the intent before resolving — never blindly take one. If it's large, that usually means the branch lived too long, and the fix is shorter-lived branches and more frequent integration.

**"What if you pushed a secret?"**
Rotate the secret first — that's the only step that actually fixes anything. Removing it from history with `filter-repo` or BFG is cleanup, and it doesn't help if the repo was public or already cloned. **Assume any pushed secret is compromised.**

**"How would you revert a bad deploy?"**
`git revert` for a forward-moving fix that keeps history honest, not `reset` on a shared branch. On Render, redeploying the previous commit is faster and I'd do that first, then revert in Git.

**"Trunk-based or GitFlow?"**
Trunk-based with short-lived branches and feature flags for most products — it forces continuous integration, which is the point. GitFlow makes sense when you support multiple released versions simultaneously, which most web products don't.

### 7. Best answer (2 minutes)

> "Solo project, so I work on main with small, frequent, lowercase commits — one logical change each, and the message says what changed and why when that isn't obvious. My last significant one was 'scope mcp calls to one server and cap concurrency', which tells you the fix and both halves of it without opening the diff.
>
> I'd be straight that committing to main is a deliberate trade for speed that only works with one contributor. With two, there's no point where anyone reviews a change before it reaches the branch that deploys.
>
> On a team I'd want feature branches with PRs, branch protection on main, required status checks, and at least one review — review being the single most effective defect-detection practice there is. Squash merges so main reads as logical changes rather than 'wip' and 'fix typo'.
>
> The practice I actually think matters most is atomic commits, and not for tidiness. It's for bisect. When a bug shows up and you don't know when it was introduced, bisect finds it in log-n steps — but only if every commit builds and runs. A history of half-finished commits makes the best debugging tool Git has completely useless."

### 8. Whiteboard explanation

```
SOLO (mine)                 TEAM (what I'd move to)
───────────                 ───────────────────────
main ──●──●──●──●─►         main ──●─────────●───────►
       commit direct              ▲         ▲
       deploy on push       feature ●──●──┘ (PR + review + checks, squash)

  atomic commits ⇒ git bisect works ★
  broken commits ⇒ bisect useless
```

### 9. Production perspective

Add: protected `main`, CODEOWNERS for sensitive paths (auth, migrations), signed commits if compliance requires it, and a rule that migrations get extra scrutiny because they're the changes you can't simply revert. And release tags, so "which commit is in production" is answerable without reading the deploy log.

---

## Q21 — "Do you have CI/CD? Walk me through your deployment."

### 1. Beginner answer

Continuous deployment, yes — pushing to `main` triggers a Render build of the backend and a Vercel build of the frontend. Continuous *integration* in the sense of automated tests gating the deploy: **not built.** I run tests locally.

### 2. Intermediate answer

**Backend:** push → Render builds the Dockerfile → container starts → `docker-entrypoint.sh` runs `alembic upgrade head` → `exec`s Uvicorn.

**Frontend:** push → Vercel builds Next.js → deploys, with preview deployments per branch automatically.

**Infrastructure** is declared in `render.yaml` — services, the database, and environment variables in three forms: `sync: false` for secrets set in the dashboard, `generateValue: true` for values Render generates (like the JWT secret), and `fromDatabase` for the connection string.

The missing piece is a GitHub Actions workflow running `pytest`, `mypy --strict`, and `ruff` on every push, blocking the deploy on failure.

### 3. Advanced answer

The distinction worth drawing precisely: **continuous delivery means every commit is *deployable*; continuous deployment means every commit *is deployed*.** I have the second without the first, which is backwards — I deploy automatically without an automated check that the commit is deployable. That's the gap, and it's a five-line workflow file to close.

**The entrypoint deserves attention** because two details in it are load-bearing:

- **`alembic upgrade head` before the app starts.** Schema migration is part of deployment, not something you remember to run. Deploy failure #5 was exactly this. The subtlety at scale is that this races with multiple instances starting simultaneously — Alembic takes an advisory lock, so it's safe, but the correct pattern at scale is a separate migration job that runs once before any instance starts.
- **`exec "$@"`.** Without `exec`, the shell stays PID 1 and Uvicorn is a child, so Docker's `SIGTERM` goes to the shell, which ignores it, and the container gets `SIGKILL`ed after the grace period — killing in-flight requests. With `exec`, the app *becomes* PID 1 and handles signals directly, so graceful shutdown works.

Plus `PYTHONUNBUFFERED=1`, because Python buffers stdout when it isn't a TTY and buffered logs are lost when a process is killed — which is precisely the situation where you need them. That one line is why I had a crash log for the OOM incident at all.

**Migration safety is the part of deployment most people underrate.** A migration that drops a column breaks the currently-running old version during the rollout window. The safe pattern is expand-contract: deploy the additive migration, deploy code using the new shape, then deploy the removal in a later release. Never in one step, and never a destructive migration and its dependent code change together.

### 4. What the interviewer is evaluating

Whether deployment is something you understand or something that happens to you. The strongest single question they can ask is "how do you roll back," and the strongest answer includes what happens to the database.

### 5. Common mistakes

- Claiming CI when you mean CD.
- No rollback plan.
- Running migrations manually and remembering to.
- Not knowing the difference between the image build and the container start.
- Reversible-code thinking applied to irreversible migrations.

### 6. Follow-ups

**"How do you roll back?"**
Code: redeploy the previous image, which Render makes a one-click operation. **Database: that's the hard part, and it's why I'd only ship expand-contract migrations.** A rollback to code that expects a dropped column fails regardless of what the deploy system does. The real answer is designing migrations so that rollback doesn't require a down-migration.

**"What's in your CI if you build it?"**
`ruff` for lint, `mypy --strict` for types, `pytest` with a Postgres service container, and dependency vulnerability scanning. Blocking on all four. It's an afternoon of work and it's the highest-value thing missing.

**"Blue-green or rolling?"**
Render does rolling with health checks. Blue-green gives instant rollback and a clean cutover at the cost of running two environments; for this project the rolling default is fine, and the thing that would push me to blue-green is a deploy that can't tolerate two versions running simultaneously — which is another argument for expand-contract migrations.

**"How do you know a deploy succeeded?"**
Today: I look at it. That's honest and inadequate. It should be a health check plus a post-deploy smoke test hitting a real endpoint, with an automatic rollback if it fails.

### 7. Best answer (2.5 minutes)

> "I have continuous deployment and not continuous integration, and I'd say that's backwards. Every push to main deploys automatically — Render builds the Docker image, Vercel builds the frontend — but nothing runs my tests before that happens. I run pytest, mypy, and ruff locally. The gap is a GitHub Actions workflow gating the deploy, and it's maybe an afternoon of work.
>
> The deploy itself: Render builds the Dockerfile, starts the container, and the entrypoint runs alembic upgrade head before exec-ing Uvicorn. Two details in that entrypoint matter more than they look. Migrations run at start because schema changes are part of deployment, not a manual step you remember — I learned that from a failed deploy. And the exec is important: without it the shell stays PID 1 and Uvicorn is a child, so Docker's SIGTERM goes to the shell, gets ignored, and the container is SIGKILLed after the grace period, killing in-flight requests. With exec the app becomes PID 1 and shuts down gracefully.
>
> Infrastructure is declared in render.yaml, so the repo has a complete reproducible description of the stack with no secrets in it — secrets are marked sync-false and set in the dashboard, and the JWT secret is generated by Render, so no human has ever seen it.
>
> The thing I'd emphasise about deployment generally is that code rolls back and migrations don't. That's why I'd only ship expand-contract migrations — add the column, deploy code that uses it, remove the old one in a later release. A destructive migration shipped alongside its dependent code means rollback is impossible, and that's the failure mode that actually hurts."

### 8. Whiteboard explanation

```
push to main
     │
     ├──► Render: build Dockerfile ──► start container
     │              │                      │
     │         [MISSING: CI gate ★]   entrypoint:
     │          pytest/mypy/ruff        alembic upgrade head ★
     │                                  exec uvicorn ★ (PID 1 → SIGTERM)
     │
     └──► Vercel: build Next.js ──► deploy (+ preview per branch)

  render.yaml:  sync:false (secret) │ generateValue (JWT) │ fromDatabase

  ROLLBACK:  code = redeploy previous ✓
             schema = expand/contract, never destructive+code together ★
```

### 9. Production perspective

Priority: CI gate first; then a post-deploy smoke test with automatic rollback; then staging that mirrors production, because right now production *is* my test environment; then deploy notifications and a metric on deploy frequency and failure rate. And separate the migration into its own job rather than running it per-instance at boot.

---

## Q22 — "How do you manage environment variables and secrets?"

### 1. Beginner answer

`.env` files locally, never committed — `.env` is in `.gitignore`. In production, environment variables set in the Render and Vercel dashboards. The app reads them through a Pydantic settings class that validates them at startup.

### 2. Intermediate answer

Three tiers:

| Tier | Mechanism |
|---|---|
| Local | `.env`, gitignored, loaded by pydantic-settings |
| Production infra | `render.yaml` declares *which* variables exist, not their values |
| Production values | Dashboard (`sync: false`), Render-generated (`generateValue: true`), or wired from the database (`fromDatabase`) |

`generateValue: true` on the JWT secret is the one I'd point at: **no human has ever seen that value, so no human can leak it.** It isn't in git, in a password manager, or in anyone's terminal history.

On the frontend, `NEXT_PUBLIC_*` variables are substituted at **build time** and are therefore public — visible in the shipped bundle. That distinction is a real security boundary, not a naming convention.

### 3. Advanced answer

Configuration validation is the part people skip and it's the part that saves you. Settings are a pydantic-settings model, so an invalid value fails at **process start** with a clear message rather than becoming a 500 an hour later when the first request hits that code path. Deploy failure #2 was exactly this: an unset CORS origins variable crashed the container at boot — and the crash was the system working correctly. The bug was the missing value.

The `_use_asyncpg_driver` validator is a nice illustration of what belongs in config:

```python
for prefix in ("postgresql://", "postgres://"):
    if value.startswith(prefix):
        return "postgresql+asyncpg://" + value[len(prefix):]
```

Providers emit `postgres://` or `postgresql://` inconsistently, and SQLAlchemy's async engine needs the driver named. Rather than requiring someone to hand-edit a connection string in a dashboard — which they will get wrong, at 2am — the normalisation happens in code. And the `postgres_dsn` property strips it back off, because Alembic and the LangGraph Postgres checkpointer want a plain libpq DSN. **One environment variable, two consumers with different format requirements, reconciled in one place instead of two conventions nobody documented.**

**What I'd want in production** and don't have: a real secret manager (AWS Secrets Manager, Vault, Doppler) with rotation and audit — the dashboard has no rotation policy and no record of who read what; separate credentials per environment, since today there's effectively one; and secret scanning in CI to catch a committed key before it merges rather than after.

And the incident-response rule: **rotate first, clean history second.** Removing a secret from Git history does nothing if the repo was ever public or cloned. Treat any pushed secret as compromised from the moment of the push.

### 4. What the interviewer is evaluating

Whether you understand that secrets management is a lifecycle — creation, distribution, rotation, revocation, audit — not just "don't commit them." And whether you know which of your frontend variables are public.

### 5. Common mistakes

- Committing `.env`.
- Not knowing `NEXT_PUBLIC_*` ships to the browser. **This is a real leak and a common one.**
- No validation, so bad config surfaces as a runtime error far from the cause.
- Same credentials across environments.
- Thinking history rewriting fixes a leaked secret.

### 6. Follow-ups

**"What if a secret leaks?"**
Rotate immediately — that's the fix. Then rewrite history if useful, audit for misuse, and add scanning so the next one is caught pre-merge. History rewriting alone fixes nothing.

**"How do you handle per-environment config?"**
Same variable names, different values per environment, with no environment-checking branches in application code. `if env == "prod"` in business logic means your test environment isn't testing your production code path.

**"What shouldn't be an environment variable?"**
Anything large or structured — that belongs in a config file or a secret manager. And feature flags, which want runtime toggling without a redeploy.

**"How do you know which variables an app needs?"**
`render.yaml` declares them, and the Settings model is the authoritative list — a missing required variable fails at startup with the field name in the error. That's better documentation than a README because it can't go stale.

### 7. Best answer (2 minutes)

> "Three tiers. Locally, a gitignored .env. In production, render.yaml declares which variables exist without their values, and the values come from three places: secrets set manually in the dashboard, values Render generates, and the database connection string wired automatically.
>
> The generated one is my favourite detail — the JWT secret is created by Render with generateValue, so no human has ever seen it. It isn't in git, in a password manager, or in anyone's shell history. You can't leak what you never held.
>
> Everything is read through a Pydantic settings model, which means config is validated at process start. A bad value crashes the deploy with a clear message rather than becoming a 500 an hour later. One of my failed deploys was exactly that — an unset CORS variable crashed the container at boot, and the crash was the system working. The bug was the missing value.
>
> There's a validator I like in there: providers emit database URLs as either postgres:// or postgresql://, and SQLAlchemy's async engine needs the driver named explicitly. So I normalise it in code rather than asking someone to hand-edit a connection string in a dashboard, which they'd get wrong at some point. And a property strips it back off for Alembic, which wants a plain DSN. One variable, two consumers with different formats, reconciled in one place.
>
> On the frontend, NEXT_PUBLIC variables are substituted at build time and ship in the bundle — that's a security boundary, not a naming convention, and it's a common leak.
>
> What I'd want in production and don't have: a real secret manager with rotation and audit, and separate credentials per environment."

### 8. Whiteboard explanation

```
LOCAL           render.yaml (in git, no values)      RUNTIME
─────           ────────────────────────────         ───────
.env      ──►   OPENAI_KEY   sync: false      ──►  Settings (pydantic)
gitignored      JWT_SECRET   generateValue ★         │ validated at STARTUP ★
                DATABASE_URL fromDatabase            │ _use_asyncpg_driver
                                                     └─ postgres_dsn (strip)

FRONTEND: NEXT_PUBLIC_* → build-time → SHIPS TO BROWSER ★ (public!)

LEAK RESPONSE: rotate FIRST. history rewrite ≠ fix.
```

### 9. Production perspective

Move to a managed secret manager with automatic rotation and an audit trail; distinct credentials per environment with least-privilege database roles (the app doesn't need `CREATE TABLE` at runtime — only the migration job does); secret scanning in CI; and a documented rotation schedule, because a secret with no rotation policy is one that will be five years old when it leaks.

---

## Q23 — "How do you handle logging and monitoring?"

### 1. Beginner answer

Honestly — minimally. Logs go to stdout and Render captures them, with `PYTHONUNBUFFERED=1` so they aren't lost when a process is killed. **There's no structured logging, no metrics, no alerting, and no error tracking.** It's the biggest gap in the project.

### 2. Intermediate answer

What exists: stdout logging, unbuffered, captured by the platform. That's genuinely how I found the OOM crash — the kill left a log line.

What doesn't exist, and what each would give me:

| Missing | What it would give me |
|---|---|
| Structured JSON logs | Queryable fields instead of grep on prose |
| Request IDs | Correlating all log lines from one user's request |
| Error tracking (Sentry) | Being told about an exception instead of discovering it |
| Metrics | Latency, memory, error rate over time — **the OOM would have been visible before the crash** |
| Alerting | Knowing at 3am rather than at 9am |
| Tracing | Where 25 seconds of a turn actually goes |

### 3. Advanced answer

I'd frame this with the three pillars — logs, metrics, traces — and be clear that they answer different questions:

- **Logs** — "what happened in this specific request?" High cardinality, expensive at volume.
- **Metrics** — "what is the trend?" Cheap, aggregate, alertable. **This is the one I most needed.**
- **Traces** — "where did the time go across components?" Essential for a system that fans out to five external services.

The OOM incident is the concrete argument for metrics. I found it by reading a crash log *after* the crash. A memory metric with an alert at 70% of cap would have shown me a rising line and let me fix it before any user saw a failure. **Logs told me what happened; a metric would have told me it was going to happen.** That's the distinction, and it's the whole reason both exist.

For an AI application there's a category most systems don't have, and it's worth raising unprompted:

| AI-specific signal | Why it matters |
|---|---|
| Tokens per turn, cost per turn | Cost is a production metric — a prompt change can silently double the bill |
| Validation failure rate | The direct measure of output quality; a spike means a prompt or model regression |
| Refinement rate | How often the first attempt fails — a leading quality indicator |
| Per-provider MCP failure rate | Which external dependency is degrading |
| Time-to-first-event | The latency the user actually perceives, versus total turn time |

**Validation failure rate is the one I'd build first** because it's free — I already compute it every turn and throw it away. It's a quality signal with no new instrumentation, which makes it the highest ratio of value to effort in the whole list.

On what to log: never secrets, tokens, passwords, or full prompts containing user data. Log identifiers and outcomes, not payloads. And logging is not free — at volume it's a real cost line and a real latency source if it's synchronous.

### 4. What the interviewer is evaluating

Whether you know what you'd need to run this for real. **Admitting the gap and describing the target state scores far better than claiming an observability stack you'd fail to describe in the follow-up.** This is a question where honesty is strictly dominant.

### 5. Common mistakes

- Claiming observability you don't have.
- Confusing logging with monitoring — logs are records, monitoring is watching.
- `print()` statements as a logging strategy.
- Logging sensitive data.
- No correlation ID, so you can't reconstruct a single request from interleaved lines.
- Alerting on everything, which trains people to ignore alerts.

### 6. Follow-ups

**"What would you add first?"**
Error tracking, because right now an exception in production is invisible unless I happen to be reading logs. Then memory and latency metrics with alerts, because that's the class of problem that already bit me.

**"What would you alert on?"**
Symptoms users feel, not causes: error rate above a threshold, p95 latency degradation, memory above 70% of cap, and validation failure rate spiking. Not CPU — high CPU isn't a problem unless something else is also wrong. **Alert on symptoms, investigate causes.**

**"How do you debug an issue affecting one user?"**
Today, poorly. With request IDs propagated from the API through the agent nodes into the MCP calls, I could pull every line for one turn. That's the single most useful debugging investment available.

**"What's a good log line?"**
Structured, with a request ID, an event name, and relevant fields — not an English sentence with values interpolated. `{"event": "mcp_call_failed", "server": "weather", "request_id": "...", "duration_ms": 4200}` is queryable; "Weather call failed after 4.2s" is not.

### 7. Best answer (2.5 minutes)

> "I'll be direct — this is the biggest gap in the project. I have stdout logging captured by the platform, with PYTHONUNBUFFERED so logs survive a kill, and that's it. No structured logging, no metrics, no alerting, no error tracking.
>
> The unbuffered flag genuinely mattered once: it's why I had a crash log for the out-of-memory incident at all. Python buffers stdout when it isn't a TTY, and buffered logs are lost exactly when the process is killed, which is when you need them most.
>
> But that incident is also my argument for metrics. I found the problem by reading a crash log after the crash. A memory metric with an alert at seventy percent of cap would have shown me a rising line days earlier. Logs tell you what happened; metrics tell you it's about to. That's the distinction between the two pillars and it's why you need both.
>
> The category I'd add that most systems don't have is AI-specific signals: tokens and cost per turn, validation failure rate, refinement rate, per-provider failure rates. Validation failure rate is the one I'd build first, because I already compute it every single turn and then throw it away. It's a direct measure of output quality with zero new instrumentation — a spike means a prompt or model regression, which is exactly the failure that currently has no detector anywhere in my system.
>
> On alerting, I'd alert on symptoms rather than causes — error rate, p95 latency, memory headroom — not CPU, because high CPU isn't a problem unless something else is also wrong. Alerting on causes is how you train a team to ignore alerts."

### 8. Whiteboard explanation

```
THREE PILLARS          answers                    I have
─────────────          ───────                    ──────
LOGS      "what happened in this request?"        stdout only
METRICS   "what's the trend?"  ← alertable ★      none
TRACES    "where did the 25s go?"                 none

  OOM: log told me AFTER the crash.
       metric would have told me BEFORE. ★

AI-SPECIFIC (nobody else has these):
  tokens/turn · cost/turn · validation failure rate ★ · refinement rate
  ★ already computed every turn — currently discarded
```

### 9. Production perspective

Order: error tracking (Sentry) — an hour of work, immediately changes what I know; structured JSON logging with request IDs propagated through the agent nodes; metrics on latency, memory, error rate, and the AI-specific set; alerts on symptoms; then distributed tracing, which is the most work and the least urgent at one service. And a dashboard I actually look at, because instrumentation nobody reads is just cost.

---

## Q24 — "How would you scale this to a million users?"

### 1. Beginner answer

Right now it's one instance with one user. Scaling means more backend instances behind a load balancer, moving the agent work to background workers, adding caching, and eventually read replicas and sharding for the database.

### 2. Intermediate answer

The useful frame is **what breaks first at each tier**, because scaling is sequential:

| Users | First thing to break | Fix |
|---|---|---|
| 100 | Cold starts on the free tier | Paid tier, always-on |
| 1,000 | **Memory — MCP subprocesses** | Long-lived MCP servers over HTTP; more instances |
| 10,000 | **In-process agent runtime** | Queue + workers + Redis pub/sub for socket fan-out |
| 100,000 | Database writes and external API quotas | Read replicas, checkpoints to Redis, aggressive caching |
| 1,000,000 | Single-database ceiling | Shard by `user_id`, multi-region, event-driven |

### 3. Advanced answer

The honest opener: **I have operated this system at one user.** Everything below is reasoning from the architecture, not from experience, and I'd rather say that than perform expertise I don't have.

That said, I know **where** it breaks because the constraints are visible in the code.

**~1,000 users — memory.** Each MCP call spawns a subprocess at ~50 MB, bounded by a semaphore at 2. That bound is what makes a single instance survive; it's also a throughput ceiling. The fix isn't a bigger bound, it's removing the failure mode: run MCP servers as long-lived HTTP services instead of per-call stdio subprocesses. That converts a memory problem into a connection-pool problem, which is a much better problem.

**~10,000 users — the in-process agent runtime.** This is the real architectural boundary. A 25-second turn runs inside the web process, holding a WebSocket. Two consequences: a deploy kills every in-flight turn, and a socket on instance A can't receive events from a turn on instance B. Both are fixed by the same change — enqueue the turn, run it on a worker, publish events to a per-conversation Redis channel that the socket-holding instance subscribes to. Sticky sessions are the tempting shortcut and they're a trap: they break on every deploy and they make load balancing uneven.

**~100,000 users — writes and quotas.** Reads scale with replicas easily; writes don't, and my highest-volume writes are LangGraph checkpoints. Those move to Redis, and the reason that's a small change rather than a rewrite is that the checkpointer is already a swappable strategy selected at startup — the design decision in ADR-9 pays off here specifically. External API quotas become the harder constraint, and that's where caching stops being an optimisation and becomes a requirement.

**~1,000,000 — sharding.** By `user_id`, because every query is already user-scoped, so there are no cross-shard joins. That's not luck; it's a property of the data model that makes sharding tractable, and it's worth noticing before you need it.

**What I'd refuse to do:** split into microservices early. My natural service boundaries — auth, trips, agents — share a database and a schema, so splitting them buys distributed transactions and network hops in exchange for independent deploys I don't need. **I'd extract the agent workers because they have a genuinely different scaling profile and resource shape, and leave the rest as a monolith.** Splitting by org chart rather than by scaling profile is how you get a distributed monolith.

### 4. What the interviewer is evaluating

Whether you can reason about *your* system's specific limits, or whether you recite generic scaling advice. **"Add a load balancer and a cache" is the generic answer and it's worth almost nothing.** Naming the exact component that fails first, and why, is the whole question.

### 5. Common mistakes

- Generic answers with no reference to your actual architecture.
- Jumping to microservices.
- Claiming production scale experience you don't have.
- Not knowing what breaks first — which means you haven't thought about it.
- Optimising the wrong layer: adding a cache when the problem is that turns don't survive deploys.

### 6. Follow-ups

**"What's your actual bottleneck today?"**
Memory, at ~420 MB estimated peak against a 512 MB cap. Not CPU, not the database.

**"Why not microservices?"**
My services share a database and a schema. Splitting them means distributed transactions and network hops to buy independent deploys I don't need with one contributor. The agent workers I *would* extract, because they have a different resource profile — long-running, memory-heavy, bursty — and that's the right reason to split something.

**"How do you scale WebSockets?"**
Sticky sessions or a pub/sub relay. Relay, because sticky sessions break on every deploy and produce uneven load. The worker publishes to a channel; whichever instance holds the socket subscribes and forwards.

**"What about the LLM cost at a million users?"**
It dominates everything. That's where model routing, caching common queries, and possibly a fine-tuned smaller model for the synthesis step stop being optimisations and become the business model. **At that scale the cost per turn is a product decision, not an engineering one.**

**"Where would sharding hurt?"**
Any query that isn't user-scoped — analytics across all trips, for instance. Those move to a separate analytics store fed by change data capture rather than being served from the sharded transactional database.

### 7. Best answer (3 minutes)

> "I'd start by being honest: I've operated this at one user. So this is reasoning from the architecture, not from experience.
>
> But I do know where it breaks, because the constraints are visible in the code. Around a thousand users it's memory — every MCP tool call spawns a subprocess, and the semaphore that keeps me alive today is also a throughput ceiling. The fix isn't a bigger semaphore, it's running MCP servers as long-lived HTTP services instead of per-call subprocesses, which converts a memory problem into a connection-pool problem.
>
> Around ten thousand is the real architectural boundary: the agent turn runs in the web process, holding the WebSocket. That means a deploy kills every in-flight turn, and a socket on one instance can't receive events from a turn on another. Both are fixed by the same change — enqueue the turn, run it on a worker, and publish events to a per-conversation Redis channel that the socket-holding instance subscribes to. Sticky sessions are the tempting shortcut and they're a trap, because they break on every deploy.
>
> At a hundred thousand, writes become the constraint, and my highest-volume writes are LangGraph checkpoints. Those move to Redis — and that's a small change rather than a rewrite specifically because the checkpointer is already a swappable strategy chosen at startup. That's a design decision from early on paying off much later.
>
> At a million, sharding by user_id, which works cleanly because every query is already user-scoped so there are no cross-shard joins. That's a property of the data model worth noticing before you need it.
>
> What I'd refuse to do is split into microservices early. My natural boundaries share a database and a schema, so splitting them buys distributed transactions in exchange for independent deploys I don't need. The one thing I would extract is the agent workers, because they have a genuinely different resource profile — long-running, memory-heavy, bursty. Splitting by scaling profile is the right reason; splitting by org chart is how you get a distributed monolith."

### 8. Whiteboard explanation

```
  100        1k              10k                100k            1M
   │          │               │                  │               │
cold      MEMORY ★       IN-PROCESS ★        DB WRITES      SINGLE DB
starts   (subprocs)      AGENT RUNTIME       + API quota     CEILING
   │          │               │                  │               │
paid    long-lived MCP    queue + workers    read replicas    shard by
tier    over HTTP         + Redis pub/sub    checkpoints→Redis  user_id
                                              (strategy ★)    (no cross-
                                              aggressive cache  shard joins)

  ✗ REFUSE: early microservices (shared DB+schema)
  ✓ EXTRACT: agent workers (different resource profile) ★
```

### 9. Production perspective

Before any of it: measurement. I'd need load testing to replace my estimated 420 MB peak with a measured one, metrics to see which limit I'm approaching, and a cost model per turn, because at scale LLM spend dominates infrastructure spend by an order of magnitude. **Scaling decisions made without measurements are guesses with a bigger bill.**

---

## Q25 — "JSON or XML?"

### 1. Beginner answer

JSON. It's lighter, native to JavaScript, and the default for web APIs. XML is more verbose but supports schemas, namespaces, attributes, and transformation via XSLT.

### 2. Intermediate answer

| | JSON | XML |
|---|---|---|
| Verbosity | Compact | Heavy — closing tags on everything |
| Parsing | Native in JS, fast everywhere | Needs a parser, slower |
| Schema | JSON Schema (widely used, less mature tooling) | XSD (mature, powerful) |
| Attributes vs elements | No distinction | Both, which is a modelling decision |
| Comments | Not supported | Supported |
| Ecosystem | Web, REST, config | Enterprise, SOAP, documents, publishing |

JSON everywhere here — request bodies, WebSocket events, and JSONB in Postgres.

### 3. Advanced answer

The real distinction is that **XML is a document markup language and JSON is a data serialisation format**, and most of their differences follow from that. XML has mixed content — text interleaved with elements — which is essential for documents and irrelevant for data. It has namespaces because documents get composed from multiple vocabularies. It has attributes *and* elements, which is expressive and forces a modelling decision on every field that JSON simply doesn't have.

For structured data interchange JSON is the better fit, and the pragmatic reason it won is that it's the JavaScript object literal — zero impedance mismatch with the language on one end of every web request.

JSON's genuine weaknesses, worth knowing: **no native date type**, so everyone uses ISO 8601 strings by convention; numbers are IEEE 754 doubles, so integers above 2^53 lose precision — which is why large IDs are serialised as strings, and why my UUIDs are safe; no comments, which is why JSON is a poor config format and why JSON5, YAML, and TOML exist; and no schema by default, though JSON Schema fills that gap. Pydantic effectively gives me JSON Schema for free, since it generates one from the model.

If I were choosing a format for a high-volume internal service, I'd consider neither — Protocol Buffers or MessagePack give you a binary encoding, a required schema, and generated code, at the cost of not being human-readable. **The right question is usually "text or binary, schema or schemaless" rather than "JSON or XML."** For a public web API, JSON's readability and debuggability win regardless.

### 4. What the interviewer is evaluating

Usually a warm-up. The bonus points are for knowing JSON's actual limitations — the number precision issue especially, because it's caused real production bugs at plenty of companies.

### 5. Common mistakes

- "XML is old" as the entire answer.
- Not knowing the number precision limit.
- Not knowing JSON Schema exists.
- Assuming JSON is always the answer without considering binary formats.

### 6. Follow-ups

**"When would you still use XML?"**
Documents rather than data — publishing, DOCX/SVG, anything needing mixed content. Integrating with SOAP services. Domains with mature XSD standards, like finance and healthcare.

**"How do you handle dates in JSON?"**
ISO 8601 strings, UTC, with an explicit offset. Never epoch integers without documenting units, and never local time without an offset.

**"What's the number precision problem?"**
JSON numbers are IEEE 754 doubles, so integers above 2^53 lose precision. A 64-bit ID sent as a JSON number can come back changed. The fix is serialising large IDs as strings. My UUIDs are strings already, so I'm not exposed.

**"Protobuf over JSON?"**
For high-volume internal service-to-service calls: smaller payloads, faster parsing, an enforced schema, generated clients. The cost is you can't read it in a terminal, which matters more than people expect when debugging.

### 7. Best answer (90 seconds)

> "JSON throughout — request bodies, WebSocket events, and JSONB in Postgres.
>
> The framing I'd use is that XML is a document markup language and JSON is a data serialisation format, and most of the differences follow from that. XML has mixed content, namespaces, and attributes-versus-elements because it was designed for documents composed from multiple vocabularies. For structured data those features are overhead, and worse, attributes-versus-elements forces a modelling decision on every single field that JSON just doesn't have.
>
> JSON won pragmatically because it's the JavaScript object literal — zero impedance mismatch on one end of every web request.
>
> I'd flag its real weaknesses though. No native date type, so ISO 8601 by convention. No comments, which is why it's a bad config format. And numbers are IEEE 754 doubles, so integers above two to the fifty-three lose precision — a 64-bit ID sent as a JSON number can come back changed. That's caused real production bugs. My IDs are UUIDs serialised as strings, so I'm not exposed.
>
> And for a high-volume internal service I'd consider neither and use Protobuf. The real question is usually text versus binary and schema versus schemaless, not JSON versus XML."

### 8. Whiteboard explanation

```
XML = document markup          JSON = data serialisation
  mixed content                  no mixed content
  namespaces                     no namespaces
  attributes AND elements ★      one way to model
  XSD, XSLT                      JSON Schema

JSON GOTCHAS:  no date type (ISO 8601 by convention)
               no comments (→ YAML/TOML for config)
               numbers = float64 → >2^53 loses precision ★
```

### 9. Production perspective

For a public API, JSON with a documented schema (OpenAPI, which FastAPI generates from Pydantic). For internal high-volume paths, a binary format with a schema registry. And in either case, version the contract and make consumers tolerant of unknown fields — which is exactly what my frontend's Zod `safeParse` does.

---

# Behavioural questions

## Q26 — "Tell me about a time requirements changed."

**Situation.** Early on, the plan was that the LLM would produce the complete itinerary including weather and place details in one call — simplest thing, one call, one object.

**Task.** Two problems surfaced. Day counts were wrong roughly one time in ten, and weather and place details were plausible fabrications rather than real data.

**Action.** I split the requirement into two. The model generates *structure and content*; Python attaches *facts*. Concretely: the Synthesizer generates the itinerary, then `_attach_weather` and `_attach_grounding` overwrite those fields from real MCP data, deliberately last so attachment always wins. And a deterministic validator with six rules catches semantic errors like the day count, routing back to a Refiner with the specific complaint.

Then a second-order problem appeared: refinement regenerated the whole object and destroyed the attached facts. That needed `_carry_facts(old, new)` to copy grounded fields forward.

**Result.** Day-count errors went to zero, because it's now arithmetic rather than a hope. Weather and place data are real by construction.

**The lesson, which is the part that transfers:** the requirement didn't change — my understanding of it did. "Generate an itinerary" quietly contained two requirements with completely different reliability needs, and the architecture only got good once I separated them. **Most requirement "changes" are really requirement discoveries.**

**Common mistake here:** describing a change imposed from outside as if you were a victim of it. Interviewers want to hear you adapt, not complain.

---

## Q27 — "How do you handle technical debt?"

**My position:** name it, put a trigger on it, and don't pretend it's absent.

The debt I carry deliberately, with what would force each one:

| Debt | Why I accepted it | Trigger to pay it |
|---|---|---|
| No rate limiting | No traffic to abuse | Any public exposure |
| No observability | One user, I read logs | Any real user |
| bcrypt blocking the event loop | Invisible at one login/day | Any real login rate |
| `except Exception: return None` in the MCP pool | Correct intent, hides my bugs | Now — it just needs logging |
| No refresh tokens | Short expiry mitigates | Real user data |
| Frontend/backend types by hand | Two files, low drift risk | A third consumer |
| `validation.py:158` TODOs | Needs MCP data threaded through | When drive times matter |

**The distinction I'd draw** is between *deliberate* debt and *accidental* debt. Deliberate debt is a financing decision — you ship sooner and pay interest knowingly. Accidental debt is just a mistake you haven't noticed yet. The first is a strategy; the second is a code review finding. **What makes debt dangerous is when nobody knows it's there**, which is why the table exists.

**How I'd pay it on a team:** allocate a fixed fraction of each cycle rather than waiting for a "cleanup sprint" that never gets scheduled. And pay debt in the area you're about to build in — refactoring code nobody is touching is a hobby, not engineering.

**Common mistakes:** claiming no technical debt (nobody believes you); listing debt with no plan; or treating all debt as urgent, which is how you never ship.

---

## Q28 — "Tell me about working with a team."

**Answer honestly: this was solo.** Then say what you did in place of colleagues, because that's the actual question.

**What I did instead of having a team:**

- **Wrote the decisions down.** `PROJECT_PLAN.md` for the spec, `PROGRESS.md` updated as work moved, and ADRs recording why choices were made and what was rejected. With no one to ask, my past self is the only other engineer on the project — and the documentation is how I talk to them.
- **Made review structural rather than social.** `mypy --strict`, `ruff`, and 102 tests catch a class of thing a reviewer would catch. That's not equivalent to review, but it's what's available.
- **Designed for a reader.** The `Itinerary` SSOT, one seam per external dependency, pure functions for validation and streaming — those are all decisions that make code legible to someone who didn't write it. On a team that's the difference between a reviewable PR and an unreviewable one.

**What I know I lost:** design review before implementation. Nobody told me the MCP pool would spawn thirty subprocesses; I found it from a crash log. A ten-minute conversation before writing it would have caught it. That's the concrete thing a team gives you that discipline can't replace, and I'd say that plainly.

**On collaboration generally:** the practices I'd want on a team are the ones that catch problems earliest — design review before code, code review before merge, and a shared understanding of *why* something is built a certain way, which is what an ADR is for. Review that only starts at the PR is already too late for architectural mistakes.

**Common mistakes:** inventing a team; describing collaboration as "we had standups" without saying what they achieved; being unable to name what you'd have gained from a colleague.

---

## Q29 — "What was your individual contribution?"

**Everything — architecture, backend, frontend, MCP servers, deployment, and tests.** With AI assistance for pairing and review, which I'd state plainly because it's true, it's normal now, and pretending otherwise is a bad look.

**What that means specifically:** I made every architectural decision and can defend each one, including the ones I'd change. Every file in [`16-Code-Walkthrough.md`](./16-Code-Walkthrough.md), I can open and explain line by line. That's the actual claim, and it's testable — which is why it's the right claim to make.

**How I'd handle the AI-assistance follow-up**, because it's coming: I use AI the way you'd use a strong pair — to argue about trade-offs, to review a design before I write it, and to catch things I'd miss. What I don't do is ship code I can't explain. The OOM fix is a good example: the diagnosis was mine, from the observation that only planning turns crashed and only in production. **The value isn't in who typed it; it's in whether you can defend it.**

**Common mistakes:** overstating scope on a team project (checkable, and fatal when caught); understating your contribution out of modesty; or being cagey about AI assistance, which reads worse than the assistance itself.

---

## Q30 — "How did you work under resource constraints?"

**The constraint was concrete: 512 MB of RAM, a free-tier database, and no budget.**

**It made the architecture better in two specific ways.**

First, it found a real bug. On a machine with 32 GB, the MCP pool spawning thirty subprocesses would have worked fine and shipped. The 512 MB cap turned a latent design flaw into a hard failure I had to fix, and the fix — scoping calls to one server, bounding concurrency — is genuinely better code, not just smaller. **The constraint was the test.**

Second, it forced cost bounds that double as quality bounds. `_MAX_PLACE_QUERIES = 5` and `_RESULTS_PER_QUERY = 4` cap external API spend, and they also cap how much text goes into the synthesis prompt — which keeps the model focused. Routing cheap classification to `gpt-4o-mini` and reserving `gpt-4o` for synthesis was a cost decision that turned out to be the right engineering decision too.

**What it cost me:** cold starts that make the first request take 30–50 seconds, no staging environment (production is my test environment), and no room for a Redis instance or observability tooling I'd otherwise have.

**The general point:** constraints are a forcing function for prioritisation. With unlimited resources I'd have added a cache I couldn't justify and a queue I didn't need. With 512 MB I built the smallest thing that worked and found out where it actually broke. **YAGNI is much easier to follow when the alternative doesn't fit in memory.**

---

## Q31 — "How extensible is your design?"

**Three extension points, each with a concrete example.**

**Adding a data source.** Write a FastMCP server, register it in `mcp/config.py` with its own scoped env keys, call it from the researcher via `call_tool`. **No agent logic changes and no other node knows it exists.** That's the payoff of the MCP boundary, and it's the strongest extensibility claim in the project.

**Adding a validation rule.** Write `(itinerary, trip) -> list[Issue]`, append it to `RULES`, write a test. Nothing else changes. That's open/closed in practice, and it's a two-minute change specifically because the rules are pure functions over a stable schema.

**Adding an agent step.** Add a node and an edge in `graph.py`, extend `ConversationState` if it needs new fields. The graph is explicit, so the change is visible in one file.

**Where it's *not* extensible, which is the more interesting half:**

- `ConversationState` is a shared surface every node can read and write. There's no enforced encapsulation, so nodes could develop hidden coupling. It's discipline, not the compiler.
- The frontend and backend schemas are maintained by hand in parallel — a new field means editing Pydantic and Zod. A third consumer would make that untenable, and the fix is generating TypeScript from the OpenAPI schema.
- Swapping the LLM provider means changing `parse_structured`, and structured outputs are OpenAI-specific. `CLAUDE.md` fixes the provider, so this is an accepted constraint rather than an oversight — but it's a real coupling.

**The principle I'd state:** I extracted an abstraction when the second use case appeared, not before. The MCP pool exists because there are five servers. There is no plugin system, no configuration DSL, and no strategy interface for things with one implementation. **Speculative extensibility is the most expensive kind of complexity, because you pay for it immediately and it's usually the wrong shape when the real requirement arrives.**

---

## Q32 — "What would you do differently?"

Five things, roughly in order of how much they'd have changed the outcome:

1. **Observability from day one.** I found the OOM crash by reading a log after the fact. A memory metric would have shown me a rising line days earlier. Instrumentation is cheap at the start and expensive to retrofit.

2. **CI before continuous deployment.** I have automatic deploys with no automated check that the commit is deployable. That's backwards, and it's an afternoon of work to fix.

3. **Written down the environment differences before the first deploy.** Four of my five failed deploys were environment-parity problems — filesystem contents, env vars, network topology, startup ordering. Enumerating that list up front would have caught three of them.

4. **`httpOnly` cookies from the start.** The `localStorage` choice was made for implementation convenience and it's the weakest security decision in the project. It's harder to change now than it would have been then.

5. **Evals for the AI output.** I have 102 tests and none of them tell me whether a prompt change made itineraries worse. For an AI product that's the most important missing test category, and building it early would have made every prompt change safer.

**What I'd keep, unchanged:** deterministic validation instead of an LLM critic; the MCP boundary despite the memory cost, because the process isolation and secret scoping are worth it; and starting on constrained hardware, which found a real bug that a bigger machine would have hidden until it mattered more.

**The framing that makes this answer land:** the pattern in that list is that I built the *features* first and the *feedback loops* second. If I did it again I'd invert that — instrumentation, CI, and evals are what tell you whether the features work, and they're much cheaper before there's a system to retrofit them into.

---

## Part 3 summary

| Q | Topic | The line that lands |
|---|---|---|
| 20 | Git workflow | "Atomic commits aren't tidiness — they're what makes bisect work" |
| 21 | CI/CD | "Code rolls back; migrations don't" |
| 22 | Env vars & secrets | "You can't leak what you never held" |
| 23 | Logging & monitoring | "Logs told me what happened; a metric would have told me it was going to" |
| 24 | Scalability | "I've run this at one user — but I know where it breaks and why" |
| 25 | JSON vs XML | "XML is document markup; JSON is data serialisation" |
| 26 | Requirement changes | "Most requirement changes are requirement discoveries" |
| 27 | Technical debt | "Deliberate debt is financing; accidental debt is a mistake" |
| 28 | Team collaboration | "Nobody told me the pool would spawn thirty subprocesses" |
| 29 | Individual contribution | "The value isn't who typed it; it's whether you can defend it" |
| 30 | Resource constraints | "YAGNI is easier when the alternative doesn't fit in memory" |
| 31 | Extensibility | "Speculative extensibility is the most expensive complexity" |
| 32 | What you'd change | "I built the features first and the feedback loops second" |

---

**Next:** [`19-System-Design-Expansion.md`](./19-System-Design-Expansion.md) — the whiteboard system design round.
