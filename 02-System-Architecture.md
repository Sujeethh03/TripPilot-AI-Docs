# 02 — System Architecture

> **The file you'll be asked about most.** "Explain your architecture" is the second question in almost every interview. Every diagram here is Mermaid — render it, and practise redrawing it on a whiteboard.

---

## Executive Summary

TripPilot is a **three-tier system with an agentic core**:

1. **Client tier** — Next.js 14 on Vercel. Two transports: REST for CRUD, WebSocket for planning.
2. **Application tier** — a single FastAPI process on Render, containing both the web API *and* the LangGraph agent runtime.
3. **Data tier** — Postgres 16, holding both application tables *and* LangGraph checkpoints.

Sitting beside the application tier: **four MCP tool servers**, spawned as short-lived stdio subprocesses, each wrapping one external API.

The one structural decision that defines everything: **the agent runtime lives inside the API process, not behind a queue.** That is a deliberate MVP choice with a clear breaking point, and it's the first thing you should offer to change when asked to scale (§13).

---

## 1. High-Level Architecture

```mermaid
graph TB
    subgraph Browser
        UI[Next.js 14 App Router<br/>React 18 + TypeScript]
        TQ[TanStack Query<br/>server cache]
        ZS[Zustand<br/>live turn state]
        UI --> TQ
        UI --> ZS
    end

    subgraph Vercel
        CDN[Edge CDN<br/>static assets + SSR]
    end

    subgraph "Render — Singapore"
        subgraph "FastAPI process"
            MW[CORS middleware]
            AUTH[HTTPBearer dep<br/>get_current_user]
            REST[REST routers<br/>auth · trips · health]
            WS[WebSocket handler<br/>/ws/trips/id/chat]
            REPO[Repository layer]
            GRAPH[LangGraph runtime<br/>7 nodes · app.state.graph]
            POOL[MCP client pool<br/>semaphore cap = 2]
        end

        subgraph "MCP subprocesses — stdio, ephemeral"
            W[weather]
            P[places]
            D[directions]
            C[currency]
        end
    end

    subgraph "Postgres 16 — Singapore"
        T1[(users · trips<br/>conversations · messages)]
        T2[(langgraph checkpoints)]
    end

    subgraph "External APIs"
        OAI[OpenAI<br/>gpt-4o · gpt-4o-mini]
        OWM[OpenWeatherMap]
        GP[Google Places New]
        GD[Google Directions]
        FR[Frankfurter FX]
        GID[Google Identity]
    end

    UI -->|HTTPS| CDN
    TQ -->|REST + Bearer JWT| MW
    ZS -->|WSS ?token=JWT| WS
    MW --> AUTH --> REST --> REPO --> T1
    WS -->|authorize then accept| REPO
    WS -->|astream stream_mode=updates| GRAPH
    GRAPH -->|checkpoint per node| T2
    GRAPH -->|structured outputs| OAI
    GRAPH --> POOL
    POOL -.spawn.-> W & P & D & C
    W --> OWM
    P --> GP
    D --> GD
    C --> FR
    REST -->|verify ID token| GID
```

### Every component, explained

| Component | Responsibility | Why it exists / why here |
|---|---|---|
| **Next.js App Router** | UI, routing, SSR shell | App Router gives Server Components for the static shell and Client Components where interactivity is needed. Auth-gated pages are client-side because the JWT lives in `localStorage`. |
| **TanStack Query** | Cache of *server truth* — trips, messages, user | Handles staleness, retries, invalidation. Explicitly **not** used for the live turn. |
| **Zustand** | *Ephemeral turn state* — streaming messages, agent activity, partial itinerary | A WebSocket event stream isn't a query result. Forcing it into TanStack would abuse the cache. This split is a deliberate design decision — see §06. |
| **Vercel CDN** | Static assets, SSR, TLS | Free, zero-config for Next.js, global edge. |
| **CORS middleware** | Origin allowlist | Explicit list from `settings.cors_origins`; never `*`. An empty value **crashes at boot** — deliberately (§14). |
| **`get_current_user`** | JWT → `User`, or 401 | One FastAPI dependency, reused via `CurrentUser = Annotated[User, Depends(...)]`. |
| **REST routers** | CRUD, auth, PDF, health | Thin. Ownership checks, HTTP mapping, delegate to repositories. |
| **WebSocket handler** | The planning conversation | Authorizes **before** `accept()`, then streams graph updates. |
| **Repository layer** | All data access | Ownership is enforced **inside the query**, not after it. Structural security. |
| **LangGraph runtime** | The 7-node agent graph | Built **once per process** in `lifespan`, stored on `app.state.graph`. |
| **MCP client pool** | Single gateway to all tools | Scoped discovery + concurrency semaphore. The fix for the OOM incident. |
| **MCP subprocesses** | One external API each | Process isolation, per-server least-privilege secrets, independently testable. |
| **Postgres** | App data *and* graph checkpoints | One database, two concerns. Deliberate — see §5.4. |

### Every arrow, explained

| Arrow | Protocol | What travels | Notable |
|---|---|---|---|
| `UI → CDN` | HTTPS | Page loads, static assets | Edge-cached |
| `TanStack → CORS` | HTTPS + `Authorization: Bearer` | JSON DTOs | Zod-validated on arrival (`lib/api.ts:69`) |
| `Zustand → WS` | WSS + `?token=` | `{type:"user_message", content}` | Query param because WS clients can't set headers |
| `WS → Repo` | in-process | Ownership check | Runs **before** `accept()`; failure closes with 4401 |
| `WS → Graph` | in-process async gen | `astream(stream_mode="updates")` | Yields `{node_name: state_update}` per node |
| `Graph → Postgres` | asyncpg/psycopg | Checkpoint after every node | Survives restarts |
| `Graph → OpenAI` | HTTPS | Structured-output requests | Pydantic schema enforced |
| `Pool ⇢ MCP` | stdio pipes | JSON-RPC | Dashed: subprocess spawned per call, then dies |
| `MCP → External` | HTTPS | API calls | Secrets injected per-server only |

---

## 2. Deployment Architecture

```mermaid
graph TB
    subgraph "User"
        B[Browser]
    end

    subgraph "Vercel — global edge"
        V[Next.js project<br/>rootDir: frontend<br/>NEXT_PUBLIC_API_URL<br/>NEXT_PUBLIC_WS_URL<br/>NEXT_PUBLIC_GOOGLE_CLIENT_ID<br/>NEXT_PUBLIC_GOOGLE_MAPS_KEY]
    end

    subgraph "Render — region: singapore"
        subgraph "Web service: trippilot-api"
            EP[docker-entrypoint.sh<br/>alembic upgrade head<br/>exec uvicorn]
            APP[uvicorn PID 1<br/>--proxy-headers<br/>--ws-ping-interval 20<br/>bind 0.0.0.0:$PORT]
            EP --> APP
        end
        DB[(trippilot-db<br/>Postgres 16 · free<br/>region: singapore)]
        APP -->|DATABASE_URL<br/>internal hostname| DB
    end

    B -->|HTTPS| V
    B -->|HTTPS /api/v1/*| APP
    B -->|WSS /ws/*| APP
    APP -.->|healthCheckPath<br/>/api/v1/health| APP
```

### The five deployment lessons, each earned the hard way

| # | Failure | Root cause | Fix |
|---|---|---|---|
| 1 | Build couldn't find the Dockerfile | Render resolves `dockerfilePath` relative to **`rootDir`**, not the repo root — contradicting its own docs. A repo-root path became `backend/backend/`. | `rootDir: backend`, `dockerfilePath: ./Dockerfile` |
| 2 | Boot crash: `SettingsError` | `CORS_ORIGINS` is `list[str]`, so pydantic-settings JSON-parses it. An **empty** env var isn't "missing" — it's invalid JSON, and it raises instead of falling back to the default. | Set a real JSON array. *And this is arguably correct behaviour: a loud boot failure beats opaque browser CORS errors an hour later.* |
| 3 | `socket.gaierror` at connect | `region` was set on the web service but **not** the database, so the DB defaulted to Oregon while the API sat in Singapore. Render's `connectionString` is an **internal hostname that only resolves in-region**. | Set `region` on the database too. Required **deleting and recreating** the DB — region is immutable and the free tier allows one Postgres per workspace. |
| 4 | Deploy timeout | A one-off 12.5-minute gap between "Deploying…" and container start — free-tier scheduling. | Retry. Took 4 seconds. Not every red build is your bug. |
| 5 | **OOM on every planning turn** | See §12. Not a config bug — a real architectural one. | Scoped tool discovery + concurrency semaphore |

> **Interview line:** *"Five failed deploys, four of which were real config bugs and one of which was the platform having a bad day. The genuinely valuable one was the region mismatch — Render's internal connection string only resolves within a region, so a database in the wrong region fails as DNS resolution, not as a connection refusal. That error message points nowhere near the actual cause."*

---

## 3. Request Flow — REST

```mermaid
sequenceDiagram
    autonumber
    participant C as Browser
    participant M as CORS Middleware
    participant D as get_current_user
    participant R as Router (trips.py)
    participant V as Pydantic
    participant Repo as TripRepository
    participant DB as Postgres

    C->>M: GET /api/v1/trips?limit=20&offset=0<br/>Authorization: Bearer eyJ...
    M->>M: Origin in allowlist?
    alt Origin not allowed
        M-->>C: CORS error (browser blocks)
    end
    M->>D: dispatch
    D->>D: decode_access_token(jwt)
    alt Invalid / expired
        D-->>C: 401 + WWW-Authenticate: Bearer
    end
    D->>Repo: UserRepository.get_by_id(sub)
    Repo->>DB: SELECT * FROM users WHERE id = $1
    DB-->>Repo: row
    alt User deleted since token issued
        D-->>C: 401
    end
    D-->>R: User
    R->>V: validate limit(1..100), offset(>=0)
    alt Out of range
        V-->>C: 422 + field-level detail
    end
    R->>Repo: list_for_user(user.id, limit, offset)
    Repo->>DB: SELECT ... WHERE user_id=$1 AND deleted_at IS NULL<br/>ORDER BY created_at DESC LIMIT $2 OFFSET $3
    DB-->>Repo: rows
    Repo-->>R: list[Trip]
    R->>R: TripResponse.model_validate(t) per row
    R-->>C: 200 + JSON
```

**The security-critical step is 15.** `user_id` is a *predicate inside the SQL*, not a check after fetching. There is no code path that loads a trip and then decides whether you own it — the query cannot return someone else's row. A missing check would be a bug; here, a missing check is *impossible without rewriting the query*.

**Note the 404-not-403 choice.** `_get_owned_trip` (`trips.py:30`) raises **404** when you don't own a trip, not 403. A 403 leaks existence — "this ID is real, just not yours" — which is an enumeration oracle. 404 leaks nothing. The WebSocket mirrors this: close code 4401 with no distinction between "bad token" and "not your trip."

---

## 4. Authentication Flow

### 4.1 Email/password

```mermaid
sequenceDiagram
    autonumber
    participant C as Browser
    participant A as auth.py
    participant S as security.py
    participant R as UserRepository
    participant DB as Postgres

    Note over C,DB: Registration
    C->>A: POST /auth/register {email, password, name}
    A->>R: get_by_email(email)
    alt Exists
        A-->>C: 409 Email already registered
    end
    A->>S: hash_password(password)
    S->>S: bcrypt.hashpw(pw, gensalt())
    Note right of S: ~250 ms by design.<br/>Slowness IS the feature.
    S-->>A: $2b$12$...
    A->>R: create(email, hashed_password, name)
    A->>DB: INSERT INTO users
    A-->>C: 201 UserResponse (no token — must log in)

    Note over C,DB: Login
    C->>A: POST /auth/login {email, password}
    A->>R: get_by_email(email)
    alt Not found OR hashed_password IS NULL
        A-->>C: 401 Invalid email or password
    end
    A->>S: verify_password(password, hashed)
    alt Mismatch
        A-->>C: 401 Invalid email or password
    end
    A->>S: create_access_token(str(user.id))
    S-->>A: JWT {sub, exp} HS256, 24h
    A-->>C: 200 {access_token, token_type: bearer}
    C->>C: localStorage.setItem(token)
```

Three details worth defending:

1. **`hashed_password is NULL` → 401.** Google-only accounts have no password. Without this check at `auth.py:39`, `verify_password(pw, None)` would be a crash — or worse, an auth bypass depending on the library's null handling.
2. **Identical error text for both branches.** "Invalid email or password" whether the user doesn't exist or the password is wrong. Distinct messages are a user-enumeration oracle.
3. **Register returns no token.** Registration and authentication are separate concerns. It also means email verification can be inserted later without changing the contract.

### 4.2 Google OAuth (ID-token flow)

```mermaid
sequenceDiagram
    autonumber
    participant C as Browser
    participant G as Google Identity Services
    participant A as auth.py
    participant V as google_oauth.py
    participant R as UserRepository

    C->>G: Load GIS, render Sign-In button
    G->>C: User consents → ID token (JWT signed by Google)
    C->>A: POST /auth/google {id_token}
    A->>V: verify_google_token(id_token)
    V->>G: Fetch Google public keys (cached)
    V->>V: Verify signature<br/>Verify aud == our GOOGLE_CLIENT_ID<br/>Verify iss and exp
    alt Invalid
        V-->>A: None
        A-->>C: 401 Invalid Google token
    end
    V-->>A: GoogleIdentity{google_id, email, name}
    A->>R: get_by_google_id(google_id)
    alt Found
        Note right of A: Returning Google user
    else Not found
        A->>R: get_by_email(identity.email)
        alt Email account exists
            A->>A: user.google_id = identity.google_id
            Note right of A: LINK — same person,<br/>second sign-in method
        else No account
            A->>R: create_google(email, google_id, name)
            Note right of A: New Google-only user<br/>hashed_password stays NULL
        end
    end
    A-->>C: 200 {access_token}  ← OUR JWT, not Google's
```

**Four things to be able to say about this flow:**

1. **This is not the authorization-code flow.** There is no `code`, no redirect, no client secret, no refresh token. Google Identity Services hands the *browser* a signed ID token; we verify it server-side. Correct for "sign in with Google" where you want identity and nothing else. If we needed to *call Google APIs on the user's behalf* — read their Calendar, say — we'd need the auth-code flow with a refresh token.
2. **Audience verification is the whole security model.** A Google ID token is signed by Google and readable by anyone. What makes it *ours* is `aud == GOOGLE_CLIENT_ID`. Skip that check and you accept a valid token issued to a *completely different application* — a total auth bypass. This is the single most common OAuth implementation bug.
3. **We swap Google's token for ours immediately.** Downstream, the system has exactly one token format. Google's token is never stored and never used again.
4. **Account linking is by email.** Register with `sujeeth@gmail.com`, later use Google Sign-In → one account, both methods. The alternative (two accounts, same human) is a support nightmare. The risk: this trusts Google's email verification. Acceptable for Google; would not be for a provider with weak verification.

### 4.3 WebSocket authentication

```mermaid
sequenceDiagram
    autonumber
    participant C as Browser
    participant WS as chat_ws
    participant Auth as _authorize
    participant DB as Postgres

    C->>WS: WSS /ws/trips/{id}/chat?token=JWT
    WS->>Auth: _authorize(trip_id, token)
    Auth->>Auth: token present?
    Auth->>Auth: decode_access_token → sub
    Auth->>Auth: UUID(sub), UUID(trip_id) parse
    Auth->>DB: user exists?
    Auth->>DB: TripRepository.get_for_user(trip, user)
    alt Any check fails
        Auth-->>WS: None
        WS-->>C: close(4401) — BEFORE accept()
        Note over WS,C: Handshake never completes.<br/>No distinction between causes.
    end
    Auth-->>WS: Trip
    WS->>WS: _trip_context(trip) — snapshot while attrs loaded
    WS->>C: accept()
    loop Each turn
        C->>WS: {"type":"user_message","content":"..."}
        WS->>WS: _run_turn(...)
    end
```

**Why `?token=` and not a header:** the browser `WebSocket` constructor accepts only a URL and subprotocols. It cannot set `Authorization`. The three real options:

| Option | Trade-off |
|---|---|
| **Query param** (chosen) | Token may appear in server access logs and proxy logs. Mitigated by TLS (never in transit), short expiry, and low data sensitivity (§01 A8). |
| Cookie | Automatic and header-free, but introduces CSRF surface and cross-site cookie complexity between `vercel.app` and `onrender.com`. |
| Post-connect auth message | Cleanest — accept, then require an auth frame within N seconds. Costs an accepted socket for unauthenticated clients, i.e. a cheap DoS vector, and more state to manage. |

> **The honest interview answer:** *"Query param, and I know it's the weakest of the three because tokens can land in access logs. It's acceptable here because it's TLS-protected in transit, tokens expire in 24 hours, and trip data isn't sensitive. For anything with payment or health data I'd use the post-connect auth-frame pattern — accept the socket, demand an auth message within five seconds, close otherwise."*

**Closing before `accept()` matters.** We never complete the handshake for an unauthorized client. No socket is allocated, no resources held.

---

## 5. Agent Flow — the core

```mermaid
graph TD
    START([START]) --> CM[conversation_manager<br/>gpt-4o-mini]
    CM -->|route=plan| IN[intake<br/>gpt-4o-mini]
    CM -->|route=refine| RF[refiner<br/>gpt-4o]
    CM -->|chit_chat / clarify| E1([END])

    IN --> PL[planner<br/>gpt-4o]
    PL --> RS[researcher<br/>NO LLM — MCP only]
    RS --> SY[synthesizer<br/>gpt-4o]
    SY --> VA[validator<br/>NO LLM — pure Python]

    VA -->|invalid AND count < 2| RF
    VA -->|valid OR count >= 2| E2([END])
    RF --> VA

    style RS fill:#2d6a4f,color:#fff
    style VA fill:#2d6a4f,color:#fff
    style CM fill:#1d3557,color:#fff
    style IN fill:#1d3557,color:#fff
    style PL fill:#457b9d,color:#fff
    style SY fill:#457b9d,color:#fff
    style RF fill:#457b9d,color:#fff
```

**Colour legend:** dark green = **no LLM** (deterministic). Dark blue = `gpt-4o-mini` (cheap). Medium blue = `gpt-4o` (capable).

### The seven nodes

| Node | LLM | Input | Output | Responsibility |
|---|---|---|---|---|
| `conversation_manager` | 4o-mini | message history | `route` + optional inline reply | Classify the turn. Reset `refinement_count`. |
| `intake` | 4o-mini | messages | `TripRequest` | Extract structured intent from natural language |
| `planner` | 4o | `TripRequest` | `list[DaySkeleton]` | Draft per-day themes and target areas |
| `researcher` | **none** | `TripRequest`, skeletons | `ResearchBundle` | Fan out MCP calls; aggregate real data |
| `synthesizer` | 4o | all of the above | `Itinerary` | Assemble the plan, then **overwrite facts** |
| `validator` | **none** | `Itinerary`, `TripRequest` | `ValidationReport` | Run 6 deterministic rules |
| `refiner` | 4o | itinerary + issues + user msg | revised `Itinerary` | Fix problems; **carry facts forward** |

### The two conditional edges

**`_route_after_manager`** (`graph.py:37`) — a plain function reading `state["route"]`. The LLM's *decision* is a data value; the *dispatch* is code. This is the pattern for every LLM-driven branch: let the model choose a label from a closed set, then switch on it deterministically. Never let the model choose a code path directly.

**`_route_after_validator`** (`graph.py:47`) — three conditions must all hold to loop:
```python
if report is not None and not report.is_valid and count < MAX_REFINEMENTS:
    return "refine"
return "end"
```
`report is not None` guards a missing validation. `not is_valid` means at least one **error**-severity issue (warnings never block). `count < MAX_REFINEMENTS` bounds the loop. Drop that third condition and you have an unbounded LLM loop — an availability *and* cost incident.

**Where the counter resets matters.** `conversation_manager` sets `refinement_count: 0` on **every turn** (`conversation_manager.py:49`). So the cap is *2 per turn*, not 2 per conversation. Reset it in the wrong place and either a long conversation exhausts its budget permanently, or the loop never terminates.

### Why the Researcher runs *after* the Planner

Non-obvious and worth volunteering. The Researcher needs to know *what to search for*. Day themes come from the Planner:

```python
raw.append(f"{skeleton.theme} in {area}")   # researcher.py:36
```

"tea plantations in Munnar" is a far better Places query than "things to do in Kerala". So: **plan the shape first, then research to fill it.** The cost is a serial LLM call before any I/O starts. The alternative — research first, plan second — produces generic searches and worse grounding.

### Fan-out inside the Researcher

```python
forecast, candidate_places, hotels, travel_leg = await asyncio.gather(
    fetch_forecast(trip.destination, days=5),
    _gather_places(trip.destination, skeletons),   # itself gathers up to 5
    _gather_hotels(trip.destination),
    _travel_leg(trip),
)
```

Four concurrent branches, one of which fans out to five more — **up to 8 concurrent MCP calls**. This is exactly what caused the OOM: 8 concurrent calls × 4 spawned subprocesses each = ~32 interpreters. The semaphore in the pool now serialises them to 2 at a time. Note `return_exceptions=True` in `_gather_places` — one dead tool must not sink the turn.

---

## 6. Streaming Flow

```mermaid
sequenceDiagram
    autonumber
    participant C as Browser
    participant WS as chat_ws
    participant G as LangGraph
    participant S as streaming.py
    participant DB as Postgres

    C->>WS: {"type":"user_message","content":"5 days Kerala 20k"}
    WS->>G: aget_state(config) — first turn?
    alt Fresh thread AND trip has form data
        WS->>WS: inject system msg (_trip_context)
    end
    WS->>G: astream({messages}, stream_mode="updates")

    loop Per node completion
        G-->>WS: {node_name: state_update}
        WS->>S: node_events(node, update)
        S-->>WS: [event, ...]
        WS->>C: send_json(event)
        Note over WS: also appended to events_log
    end

    WS->>G: aget_state(config) → final itinerary
    alt Itinerary produced but no chat text
        WS->>WS: _plan_summary(itinerary) — deterministic
        WS->>C: assistant_message
    end
    WS->>C: {"type":"complete","itinerary":{...}}
    WS->>DB: _persist_turn — user msg, assistant msg + event log, trip.itinerary
```

### The seven event types

| Event | Emitted by | Payload | UI effect |
|---|---|---|---|
| `route_decision` | conversation_manager | `route` | Route badge |
| `assistant_message` | manager / synthetic | `content` | Chat bubble |
| `agent_update` | intake, planner, researcher | `agent`, `detail` | Activity line |
| `partial_itinerary` | synthesizer, refiner | `data` | Itinerary re-renders |
| `validation_report` | validator | `is_valid`, `issues[]` | Validation panel |
| `complete` | end of turn | `itinerary` | Status → idle, invalidate caches |
| `error` | exception handler | `message` | Error banner, socket stays open |

**Why `streaming.py` is a separate module:** it's a pure function — `node_events(node, update) -> list[dict]` — with zero FastAPI or WebSocket knowledge. That makes the entire event protocol unit-testable without a socket. It's also the seam where you'd add SSE as a second transport without touching the mapping.

**`stream_mode="updates"` vs `"values"`:** `"updates"` yields only what a node *changed*; `"values"` yields the whole state after each node. Updates are far smaller over the wire and map cleanly onto "which agent just did something", which is exactly the UX.

### The `_plan_summary` fix

A real bug worth telling. Planning routes produced an itinerary but **no chat text** — the manager only writes an inline message for `chit_chat`/`clarify`. The user saw the itinerary appear on the right and nothing at all on the left. It read as "the AI ignored me."

The fix (`chat.py:185`) synthesizes an acknowledgment when a turn produced an itinerary but no text — and does it **deterministically**, from the itinerary's own day count and total cost:

```python
f"I've put together a {days}-day {dest} itinerary{cost}. "
"It's on the right — tell me what you'd like to change."
```

> **Why not just ask the LLM for a nice summary?** An extra call, extra latency, extra cost, and a fresh opportunity to hallucinate — to say "4-day" over a 3-day plan. The facts are already in the object. Read them. This is the project's core principle applied to a cosmetic feature, and that consistency is worth pointing out.

---

## 7. Data / Persistence Flow

```mermaid
graph LR
    subgraph "Write path"
        T[Turn completes] --> P[_persist_turn]
        P --> C1{trip_id a valid UUID?}
        C1 -->|no| X[no-op — ad-hoc test thread]
        C1 -->|yes| C2{conversation exists?}
        C2 -->|no| X
        C2 -->|yes| M1[INSERT user message]
        M1 --> C3{assistant text?}
        C3 -->|yes| M2[INSERT assistant message<br/>+ agent_events JSONB]
        C3 -->|no| S
        M2 --> S[UPDATE trips.itinerary JSONB]
        S --> CM[COMMIT — one transaction]
    end

    subgraph "Read path"
        R1[GET /trips/id] --> R2[trips.itinerary JSONB]
        R3[GET /trips/id/messages] --> R4[messages by conversation]
        R5[WS reconnect] --> R6[LangGraph checkpoint tables]
    end
```

**Three separate persistence concerns — say this clearly:**

1. **`trips.itinerary`** (JSONB) — the *result*. Read by the REST API and the PDF exporter.
2. **`messages`** — the *transcript*, with the streamed agent events stored per assistant turn in `agent_events` JSONB.
3. **LangGraph checkpoints** — the *agent's working memory*, keyed by `thread_id == trip.id`.

The third is what lets a conversation resume after a restart. Without it, a free-tier spindown would leave the user's chat history visible but the agent amnesiac — it would have no idea a plan already existed and would treat "make day 3 a beach day" as a fresh planning request. That's why `CHECKPOINTER=postgres` is set in `render.yaml`, and why the empty-guard at `chat.py:162` uses graph state (not the messages table) to decide whether a thread is fresh.

**One transaction.** All three writes commit together at `chat.py:107`. A crash mid-turn leaves nothing half-written — no assistant message referencing an itinerary that wasn't saved.

**The `_persist_turn` no-op guards** exist so WebSocket tests can use ad-hoc thread IDs without a database. A non-UUID trip id returns early; an unknown conversation returns early. Testability designed into production code, cheaply.

---

## 8. Error Handling Flow

```mermaid
flowchart TD
    A[Error occurs] --> B{Where?}

    B -->|MCP tool call| C[call_tool catches Exception<br/>returns None]
    C --> C1[Researcher skips that source]
    C1 --> C2[Plan is less grounded<br/>but still produced]

    B -->|OpenAI call| D[parse_structured returns None]
    D --> D1[Node falls back:<br/>manager → clarify<br/>synth → empty Itinerary<br/>refiner → keeps original]

    B -->|Validation fails| E[Not an error — a signal]
    E --> E1[Refine loop, max 2]
    E1 --> E2[Then ship with warnings]

    B -->|Auth fails REST| F[401 + WWW-Authenticate]
    B -->|Auth fails WS| G[close 4401 before accept]
    B -->|Not your resource| H[404 — never 403]
    B -->|Bad request body| I[422 from Pydantic<br/>field-level detail]
    B -->|PDF, no itinerary| J[409 Conflict]

    B -->|Anything in a turn| K[except Exception in _run_turn]
    K --> K1[send error event]
    K1 --> K2[Socket stays OPEN<br/>user can retry]
    K --> K3[return — turn NOT persisted]

    B -->|Checkpoint delete fails| L[try/except pass]
    L --> L1[DB delete still proceeds]
```

### The design principle: degrade, don't crash

| Failure | Behaviour | Rationale |
|---|---|---|
| One MCP server down | That data is missing; plan still produced | A weather outage shouldn't block trip planning |
| All MCP servers down | Ungrounded plan — LLM-only | Degraded but alive. **Honest gap: the user isn't told.** |
| OpenAI down | Nodes return fallbacks | No crash. **Honest gap: no user-visible "AI unavailable" state.** |
| Still invalid after 2 refines | Ships with warnings visible | Liveness over perfection |
| Checkpoint delete fails | Swallowed; DB delete proceeds | Orphaned checkpoint > failed user-facing delete |
| Exception mid-turn | Error event, socket open, no persist | Turn is atomic — partial state is never saved |

> **Volunteer the weaknesses.** *"The degradation is silent, and that's the flaw. If Places is down the user gets a worse plan with no indication why. The fix is a `degraded` field on the ResearchBundle that the Synthesizer surfaces — 'I couldn't reach live place data, so these are general suggestions.' Silent degradation is worse than a visible error because the user can't calibrate their trust."*

Interviewers reward engineers who can criticise their own system precisely. This one line does more for you than three paragraphs of what works.

---

## 9. Caching Flow

```mermaid
flowchart LR
    subgraph "Built"
        A[TanStack Query<br/>client-side server cache]
        B[Vercel edge CDN<br/>static assets]
        C[lru_cache on get_settings<br/>get_engine, get_sessionmaker]
        D[SQLAlchemy connection pool<br/>pool_pre_ping=True]
        E[MCP client singleton]
        F[Graph built once per process<br/>app.state.graph]
    end

    subgraph "NOT BUILT"
        G[Redis: MCP response cache]
        H[Redis: session store]
        I[Semantic LLM cache]
    end
```

**Built.** `lru_cache` on `get_settings`, `get_engine`, `get_sessionmaker` — process-level singletons, avoiding a re-parse of settings or a second connection pool per request. The graph is compiled once in `lifespan` rather than per-connection (compiling per WebSocket would be a serious waste). TanStack Query holds server truth client-side with 401-aware retry.

**Not built: Redis.** The obvious candidate is caching MCP responses — weather for "Munnar" is identical for every user that day, and Places results for "waterfalls in Munnar" change on a scale of months. A one-hour TTL on weather and a one-day TTL on places would cut both latency and API spend meaningfully.

> **Why it isn't there:** *"At current traffic there is no cache-hit population — single-digit concurrent users, mostly distinct destinations. Adding Redis buys near-zero hit rate in exchange for a second stateful dependency, a connection pool, an eviction policy, and a new failure mode. The trigger to build it is measurable repeat queries or p95 latency dominated by tool calls. When it does go in, the insertion point is already isolated: `client_pool.call_tool` is the single choke point every tool call passes through, so it's a decorator, not a refactor."*

That last sentence is the strongest part of the answer. It shows the *absence* of a cache was designed for, not overlooked.

---

## 10. Architectural Trade-offs

| Decision | Chosen | Alternative | Why | Cost |
|---|---|---|---|---|
| Agent runtime location | In the API process | Celery/queue worker | One deployable, no broker, no serialization. Streaming is trivial when the graph runs in the same process as the socket. | A long turn occupies a worker. **First thing to break at scale (§13).** |
| Tool integration | MCP subprocesses | Direct HTTP in agents | Process isolation, per-server secrets, swappable transport, independently testable | ~50 MB per subprocess — the OOM incident |
| Streaming transport | WebSocket | SSE | Bidirectional — user sends turns on the same connection | Stateful; complicates horizontal scaling (sticky sessions) |
| Validation | Deterministic Python | LLM-as-judge | Testable, free, instant, no hallucination | Only catches rules you wrote |
| Itinerary storage | JSONB column | Normalized `days`/`blocks` tables | Read in one query; schema evolves without migration; matches the Pydantic SSOT exactly | Can't query "all trips visiting X" efficiently |
| Checkpoint store | Same Postgres | Separate Redis | One dependency; free tier; durable across spindowns | Checkpoint writes contend with app queries |
| Auth token | JWT in localStorage | httpOnly cookie | Simple cross-origin (Vercel ↔ Render), no CSRF surface | XSS-readable. Accepted per §01 A8. |
| Frontend state | Zustand + TanStack | Redux Toolkit / one tool | Right tool per job: cache vs ephemeral stream | Two mental models to learn |

---

## Common Mistakes

| Mistake | Reality |
|---|---|
| "Microservices architecture" | It's a **modular monolith** with subprocess tool servers. Say that — it's more accurate *and* more defensible. |
| "The agents run in parallel" | The pipeline is **linear**. Parallelism lives *inside* the Researcher via `asyncio.gather`. |
| "LangGraph handles retries" | It doesn't, here. Retry/fallback is manual — `parse_structured` returns `None` and each node has its own fallback. |
| "Postgres stores the conversation" | Two stores: `messages` (transcript, for the UI) and checkpoints (agent state, for resumption). Different consumers. |
| "WebSocket is authenticated by a header" | It cannot be. Query param, and know the trade-off. |
| Drawing the graph without the loop | The validator→refiner→validator loop *is* the architecture. Never omit it. |

---

## Interview Questions

### Q: "Walk me through your architecture." (2–3 min, whiteboard)

Draw in this order — the order is the answer:

1. **Three boxes:** Browser → FastAPI → Postgres. "Standard three-tier."
2. **Split the client arrow:** "Two transports. REST for CRUD, WebSocket for planning — because a plan takes 30 to 90 seconds and the user needs to watch it happen."
3. **Open the FastAPI box:** routers, repository layer, and *the LangGraph runtime in the same process*. "That's an MVP decision with a known breaking point — I'll come back to it."
4. **Draw the graph:** 7 nodes, the router's conditional fan-out, the linear pipeline, and **the validator→refiner loop**. "This loop is the heart of it."
5. **Add the MCP servers** hanging off the Researcher. "Four tool servers, stdio subprocesses, one external API each."
6. **Circle the Researcher and Validator:** "These two have no LLM. Facts come from tools, feasibility comes from Python."
7. **Return to the breaking point:** "The graph running in-process means a long turn occupies a worker. First fix at scale is moving turns to a queue with a Redis pub/sub relay back to the socket."

Ending on your own architecture's limit is what separates a mid-level answer from a senior one.

### Q: "Why is the agent runtime in the API process?"
> "Simplicity, and streaming. The graph yields updates as an async generator and the WebSocket is right there to forward them — no broker, no serialization, no correlation IDs. If I put it behind Celery I'd need a message bus *back* to the socket, which means Redis pub/sub plus sticky sessions.
>
> The cost is real: a 60-second turn occupies an async worker for 60 seconds. Since the work is I/O-bound — OpenAI and MCP calls — asyncio handles many concurrent turns fine, but memory doesn't: each turn holds MCP subprocesses. That's the actual ceiling, and it's why the semaphore is set to 2. At roughly 20–30 concurrent planning turns I'd move to a queue with pub/sub streaming."

### Q: "How does the frontend know a turn finished?"
> "The `complete` event. It carries the final itinerary, flips the store status back to idle, and invalidates both the trip and messages TanStack caches so persisted truth refreshes. That last part fixed a real bug — the trip view was reseeding chat from stale server history on every refetch and clobbering messages streamed that session. The fix was seeding once per trip with a ref guard, and invalidating messages too so a later remount reseeds correctly."

### Q: "What's the single biggest weakness?"
> "No observability. I have platform logs and nothing else — no structured logging, no request IDs, no tracing, no metrics. When the OOM happened in production I diagnosed it by *reasoning* about the code and then reproducing it locally with a measurement script. That worked, but it doesn't scale and it isn't repeatable. With structured logs carrying a trace ID through the graph, plus per-node duration and token metrics, I'd have seen the subprocess count directly. That's the next thing I'd build — ahead of any feature."

### Follow-ups
1. "How would you add a second LLM provider?" → `parse_structured` in `core/llm.py` is the only OpenAI boundary. One function.
2. "What if two browser tabs open the same trip?" → Two sockets, one `thread_id`. LangGraph checkpoints would interleave. **Not handled.** Fix: advisory lock per thread, or last-writer-wins with a version field.
3. "How do you deploy without dropping connections?" → You don't, currently. Free tier, no zero-downtime. Real fix: `SIGTERM` handling that drains sockets with a close frame the client reconnects on. `exec` in the entrypoint at least ensures uvicorn is PID 1 and *receives* the signal.
4. "Why Singapore?" → Latency to Indian users and to the Google APIs called. Mumbai would be better; Render doesn't offer it on the free tier.

---

## References
- Node-by-node detail: [`09-AI-System.md`](./09-AI-System.md)
- Patterns and class design: [`03-Low-Level-Design.md`](./03-Low-Level-Design.md)
- Deploy specifics: [`10-Deployment-and-DevOps.md`](./10-Deployment-and-DevOps.md)
- Scale evolution: [`13-Scalability.md`](./13-Scalability.md)
- All diagrams: [`assets/mermaid-diagrams.md`](./assets/mermaid-diagrams.md)
