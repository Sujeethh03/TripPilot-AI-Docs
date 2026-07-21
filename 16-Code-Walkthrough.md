# 16 — Code Walkthrough

> **Executive summary.** This file walks the actual codebase file by file, function by function, and then traces two complete request lifecycles end to end: a REST request (`POST /api/v1/trips`) and a WebSocket planning turn. Every claim here points at a real file. If an interviewer says "show me how a request flows through your system," this file is the script.
>
> **How to use it:** read § 8 and § 9 (the two lifecycle traces) first. Those are what get asked. The file-by-file sections are reference material for when they pick a specific component and drill.
>
> **Companion files:** [`05-Backend-Architecture.md`](./05-Backend-Architecture.md) (layer theory), [`09-AI-System.md`](./09-AI-System.md) (agent detail), [`15-Design-Decisions.md`](./15-Design-Decisions.md) (why each shape).

---

## 1. Repository map

```
TripPilot/
├── backend/
│   ├── app/
│   │   ├── main.py              # app factory, lifespan, CORS
│   │   ├── config.py            # Settings singleton
│   │   ├── api/
│   │   │   ├── deps.py          # DI: SessionDep, CurrentUser
│   │   │   └── v1/
│   │   │       ├── auth.py      # register, login, google, me
│   │   │       ├── trips.py     # CRUD + PDF export
│   │   │       └── chat.py      # WebSocket endpoint
│   │   ├── agents/
│   │   │   ├── graph.py         # the StateGraph
│   │   │   ├── state.py         # ConversationState TypedDict
│   │   │   ├── validation.py    # deterministic rules
│   │   │   ├── streaming.py     # state updates → wire events
│   │   │   └── nodes/           # 7 node implementations
│   │   ├── mcp/
│   │   │   ├── client_pool.py   # the semaphore-bounded pool
│   │   │   └── config.py        # server registry + secret scoping
│   │   ├── models/              # SQLAlchemy ORM
│   │   ├── schemas/
│   │   │   └── itinerary.py     # SSOT
│   │   ├── repositories/
│   │   ├── core/security.py     # bcrypt + JWT, pure functions
│   │   └── db/                  # engine, session, base
│   ├── mcp_servers/             # FastMCP servers (separate processes)
│   ├── tests/                   # 102 tests
│   ├── Dockerfile
│   └── docker-entrypoint.sh
├── frontend/
│   ├── app/                     # Next.js App Router
│   ├── components/
│   ├── hooks/use-chat-socket.ts
│   ├── store/chat.ts            # Zustand
│   └── lib/api.ts               # typed fetch wrapper
├── render.yaml
└── docker-compose.yml
```

**The reading order that makes the architecture click:** `config.py` → `main.py` → `deps.py` → `trips.py` → `graph.py` → `client_pool.py`. Configuration, composition, injection, a simple endpoint, the complex one, the resource boundary.

---

## 2. Bootstrap: configuration and composition

### `app/config.py` — the Settings singleton

```python
@field_validator("database_url")
@classmethod
def _use_asyncpg_driver(cls, value: str) -> str:
    for prefix in ("postgresql://", "postgres://"):
        if value.startswith(prefix):
            return "postgresql+asyncpg://" + value[len(prefix):]
    return value

@property
def postgres_dsn(self) -> str:
    return self.database_url.replace("+asyncpg", "")
```

**Line by line, and why each line exists:**

- `@field_validator("database_url")` — pydantic-settings runs this at load time, so a bad value fails at **startup**, not at the first query. Fail fast; a config error should never become a 500 an hour later.
- The loop over both prefixes — managed providers are inconsistent. Render emits `postgres://`, others emit `postgresql://`. SQLAlchemy's async engine needs the driver named explicitly as `postgresql+asyncpg://`. **This validator exists so nobody has to remember to hand-edit a connection string in a dashboard.** That's a small thing that prevents a whole class of deploy failure.
- `postgres_dsn` strips the driver back off — because **Alembic and `AsyncPostgresSaver` want a plain libpq DSN, not a SQLAlchemy URL.** One env var, two consumers with different format requirements, reconciled in one place.

The Settings object itself is a singleton via `lru_cache`, so it's parsed once per process. That's the Singleton pattern where it genuinely earns its place: config is immutable, global, and expensive to re-parse.

### `app/main.py` — the composition root

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    async with AsyncExitStack() as stack:
        checkpointer = await _make_checkpointer(stack)
        app.state.graph = build_graph(checkpointer)
        yield
```

**Why this shape:**

- `lifespan` replaces the deprecated `@app.on_event("startup"/"shutdown")`. One function, both phases, with `yield` as the boundary — everything before is startup, everything after (here, the `async with` unwinding) is shutdown.
- `AsyncExitStack` is the key detail. The checkpointer is an async context manager whose concrete type differs by environment (`MemorySaver` vs `AsyncPostgresSaver`, see [`15-Design-Decisions.md`](./15-Design-Decisions.md) ADR-9). The stack registers whichever one was created and unwinds it correctly on shutdown **without any branching in the teardown path.** Without it, I'd need an if/else in shutdown mirroring the if/else in startup — two places to keep in sync.
- The compiled graph is built **once** and stored on `app.state`. Graph compilation is not free; doing it per request would add latency to every turn. This is the composition root: dependencies are wired here and nowhere else.

CORS middleware is added here too, reading allowed origins from settings — which is what deploy failure #2 in [`14-Project-Challenges.md`](./14-Project-Challenges.md) was about.

### `app/api/deps.py` — dependency injection

```python
SessionDep = Annotated[AsyncSession, Depends(get_session)]
CurrentUser = Annotated[User, Depends(get_current_user)]
```

**Why the `Annotated` aliases matter.** Without them, every endpoint signature carries `session: AsyncSession = Depends(get_session)` — noisy, and easy to get subtly wrong. With them, an endpoint reads:

```python
async def create_trip(payload: TripCreate, session: SessionDep, user: CurrentUser) -> TripRead:
```

Three things are visible at a glance: what the endpoint accepts, that it needs a database, and that it requires authentication. **The type signature is the security documentation** — an endpoint without `CurrentUser` is public, and that's greppable.

`get_current_user` extracts the bearer token via `HTTPBearer`, decodes it, and loads the user. The decode step is the one to know cold:

```python
jwt.decode(token, settings.jwt_secret, algorithms=["HS256"])
```

`algorithms=["HS256"]` is an **allowlist, and it's a security control, not a formality.** Without it, a library may honour the `alg` header in the token itself — including `alg: none`, which means an attacker forges any token they like. Pinning the algorithm server-side defeats that entire attack class.

---

## 3. Security primitives — `app/core/security.py`

Pure functions, no I/O, no framework imports. That's deliberate: it makes them trivially unit-testable and reusable from anywhere.

| Function | What it does | The detail worth knowing |
|---|---|---|
| `hash_password` | bcrypt, cost factor 12 | The salt is generated per-call and **embedded in the output hash** — there's no separate salt column. Cost 12 ≈ 250 ms, deliberately slow to make offline brute force expensive. |
| `verify_password` | bcrypt compare | Constant-time comparison internally, so it doesn't leak information through timing. |
| `create_access_token` | PyJWT HS256 | Sets `sub`, `exp`, `iat`. Symmetric HS256 is fine because one service both signs and verifies; RS256 would matter if a separate service needed to verify without the signing key. |
| `decode_access_token` | PyJWT decode | The `algorithms` allowlist above. |

**The known async violation, stated honestly:** bcrypt at cost 12 blocks for ~250 ms, and it's called directly inside an `async def` handler. That blocks the **entire event loop** — every other concurrent request on that worker stalls for a quarter second. The correct fix is `await asyncio.to_thread(bcrypt.hashpw, ...)` so it runs on the thread pool. At one user this is invisible; at any real login rate it's the first thing that would bite. Naming this unprompted in an interview demonstrates you understand what `async` actually guarantees — and what it doesn't.

---

## 4. Data layer

### `app/db/session.py`

```python
engine = create_async_engine(settings.database_url, pool_pre_ping=True)
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)
```

Two flags, both load-bearing:

- **`pool_pre_ping=True`** — issues a cheap `SELECT 1` before handing out a pooled connection. Managed Postgres and intermediate proxies drop idle connections; without pre-ping the first query after an idle period fails with a stale-connection error. Costs one round trip, prevents a whole class of intermittent 500s.
- **`expire_on_commit=False`** — by default SQLAlchemy expires all attributes after commit, so touching any attribute triggers a **lazy reload**. In async code that reload is an implicit `await` in a place you didn't write one, and it raises `MissingGreenlet`. Turning it off means committed objects stay usable for building the response. **This is the single most common async-SQLAlchemy trap.**

`get_session` is an async generator dependency — it yields a session and closes it in a `finally`, so FastAPI guarantees cleanup even when the handler raises.

### `app/models/` — the ORM

Four models: `User`, `Trip`, `Conversation`, `Message`, all using SQLAlchemy 2.0 typed style:

```python
class Trip(Base):
    __tablename__ = "trips"
    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    user_id: Mapped[uuid.UUID] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"))
    itinerary: Mapped[dict | None] = mapped_column(JSONB, nullable=True)
```

- `Mapped[...]` gives mypy real types on ORM attributes — `trip.user_id` is a `UUID`, not `Any`.
- `ondelete="CASCADE"` is enforced **by Postgres**, not by the ORM. Deleting a user removes their trips even if the deletion came from a psql session. Integrity belongs in the database.
- `itinerary` as JSONB — [`15-Design-Decisions.md`](./15-Design-Decisions.md) ADR-4.

UUID primary keys rather than serial integers: they're generatable client-side, they don't leak row counts, and they don't collide if data is ever merged across environments.

### `app/repositories/trip_repository.py`

Thin data-access functions returning ORM objects, no HTTP concepts. The layering rule: **repositories know SQL, services know business rules, routers know HTTP.** A repository never raises `HTTPException` — that would couple the data layer to the web framework and make it unusable from, say, a CLI script.

---

## 5. The SSOT — `app/schemas/itinerary.py`

```python
class Block(BaseModel):    # one activity: time, title, description, cost
class Weather(BaseModel):  # attached deterministically, never LLM-authored
class Day(BaseModel):      # date + blocks + weather
class TravelLeg(BaseModel)
class HotelOption(BaseModel)
class Itinerary(BaseModel): # days + legs + hotels + totals
```

This file has **seven consumers**: the Synthesizer (produces), the Refiner (transforms), the Validator (checks), the trips API (serialises), the PDF exporter (renders), the frontend Zod contract (mirrors), and the OpenAI `response_format` (constrains generation).

**Why that matters more than it looks.** Because `Itinerary` is passed to OpenAI as the structured-output schema, the *same definition* that types the Python code also constrains the model's decoding grammar. Add a field here and the model can emit it, the validator can check it, and the API can serialise it — with no drift possible between those three. That's what "single source of truth" buys concretely: not tidiness, but the elimination of a category of bug.

---

## 6. The agent system

### `app/agents/state.py`

```python
class ConversationState(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]
    trip: Trip | None
    itinerary: Itinerary | None
    validation: ValidationReport | None
    refinement_count: int
    route: Route

MAX_REFINEMENTS = 2
```

`Annotated[list[AnyMessage], add_messages]` is the piece to explain well. LangGraph merges each node's returned partial state into the running state. For most fields, merging means *replace*. For `messages`, replace would be wrong — you'd lose history. `add_messages` is a **reducer**: it tells the framework to append (and to deduplicate by message id). So nodes return `{"messages": [new_message]}` and the framework handles accumulation. Declarative, and it removes the mutation bugs you'd write by hand.

`MAX_REFINEMENTS = 2` is a named constant, not a magic number, because it's the loop bound that makes the cycle safe.

### `app/agents/graph.py` — the topology

Seven nodes. The routing functions are pure:

```python
def _route_after_validator(state: ConversationState) -> str:
    report = state.get("validation")
    count = state.get("refinement_count", 0)
    if report is not None and not report.is_valid and count < MAX_REFINEMENTS:
        return "refine"
    return "end"
```

**Read the conditions in order — each guards something specific:**

1. `report is not None` — the validator may not have run at all on this path.
2. `not report.is_valid` — only `error`-severity issues set this false; warnings don't trigger a refinement loop.
3. `count < MAX_REFINEMENTS` — **the termination guarantee.** A model that can't satisfy the rules loops twice and stops, returning the best available itinerary rather than burning tokens forever. Any cyclic agent graph needs a bound like this; without it a bad model is a runaway cost incident.

`.get()` with defaults throughout, because LangGraph state is partial — a key may legitimately be absent early in a run.

`_route_after_manager` dispatches on the `Route` enum the conversation manager produced, sending clarification requests straight back to the user and planning requests into the research→synthesise→validate pipeline.

### The seven nodes

| Node | Job | Uses LLM? |
|---|---|---|
| `conversation_manager` | Classify intent, extract trip params, decide route | Yes (gpt-4o-mini) |
| `clarifier` | Ask a targeted follow-up question | Yes (mini) |
| `researcher` | Fan out MCP calls for places, weather, directions | No — orchestration only |
| `synthesizer` | Build the itinerary, then attach real facts | Yes (gpt-4o) |
| `validator` | Run the six deterministic rules | **No — this is the point** |
| `refiner` | Fix the itinerary given validation issues | Yes (gpt-4o) |
| `responder` | Produce the user-facing message | Yes (mini) |

### `nodes/conversation_manager.py`

Returns a `RouteDecision` via structured output. One detail that looks trivial and isn't: it resets `refinement_count: 0`. **Every new user turn starts the refinement budget fresh.** Without that reset, a long conversation would exhaust the budget permanently and later turns would silently stop refining. A one-line state reset preventing a bug that would be very hard to reproduce.

### `nodes/researcher.py`

```python
_MAX_PLACE_QUERIES = 5
_RESULTS_PER_QUERY = 4
results = await asyncio.gather(*tasks, return_exceptions=True)
```

- Both constants are **cost and context bounds.** 5 × 4 = 20 places max — enough to build an itinerary, small enough to fit comfortably in the synthesis prompt without blowing the context window or the token bill.
- `return_exceptions=True` is the resilience decision: without it, one failing MCP call cancels the whole gather and the turn dies. With it, failures come back as exception *objects* to be filtered out, and the itinerary is built from whatever succeeded. **Partial research beats no itinerary** — degrade, don't fail.
- This fan-out is what the semaphore in the client pool bounds. See § 7.

### `nodes/synthesizer.py` — the ordering that matters

```python
itinerary = await _synthesize(...)   # 1. LLM generates the shape
itinerary = _attach_weather(...)     # 2. deterministic overwrite
itinerary = _attach_grounding(...)   # 3. deterministic overwrite
```

The LLM never authors weather or place references. It produces structure; steps 2 and 3 **overwrite** those fields with real MCP data. Attachment is last so it always wins. This is the mechanism behind "never trust the LLM for facts" — see [`15-Design-Decisions.md`](./15-Design-Decisions.md) ADR-3 and the failure it prevents in [`14-Project-Challenges.md`](./14-Project-Challenges.md) § Challenge 5.

### `nodes/validator.py` and `agents/validation.py`

```python
RULES: list[Rule] = [check_not_empty, check_day_count, check_budget,
                     check_pacing, check_time_ordering, check_meals]

def validate(itinerary, trip=None) -> ValidationReport:
    issues = [issue for rule in RULES for issue in rule(itinerary, trip)]
    is_valid = not any(issue.severity == "error" for issue in issues)
    return ValidationReport(is_valid=is_valid, issues=issues)
```

**Every rule runs** — aggregating, not short-circuiting. `is_valid` keys only off `error` severity, so warnings inform the user without triggering a refinement cycle. Adding a rule is appending to a list; no other file changes.

Supporting constants: `BUDGET_BUFFER = 0.10` (10% tolerance — real prices are estimates, so exact-match budget checking would fail constantly), `MAX_ACTIVITIES_PER_DAY = 5` (the pacing rule), and `parse_hhmm` for time-ordering comparisons.

`validation.py:158` carries TODOs for opening-hours and drive-time rules. Those need real MCP data threaded into the validator, which is the next meaningful piece of work. Say so — an acknowledged gap with a reason reads far better than an unmentioned one discovered by the interviewer.

### `nodes/refiner.py`

```python
_carry_facts(old, new)     # preserve grounded fields across regeneration
return result or itinerary # never return None
```

The LLM regenerates the whole object, so grounded facts must be copied forward explicitly. And `result or itinerary` means a failed refinement returns the original — degraded, not broken.

### `agents/streaming.py`

```python
def node_events(node: str, update: dict) -> list[dict]: ...
def complete_event(...) -> dict: ...
```

**Pure functions.** Given a node name and a state update, return the wire events to send. No sockets, no I/O. This is a deliberate seam: the entire streaming protocol is unit-testable without a WebSocket, and the transport code in `chat.py` becomes a trivial loop. **Extracting logic into pure functions is how you make hard-to-test code testable** — see [`11-Testing.md`](./11-Testing.md).

---

## 7. The MCP boundary — `app/mcp/client_pool.py`

```python
_MAX_CONCURRENT_CALLS = 2
_slot = asyncio.Semaphore(_MAX_CONCURRENT_CALLS)

async def call_tool(server_name: str, tool_name: str, args: dict[str, Any]) -> str | None:
    async with _slot:
        tools = {tool.name: tool for tool in await get_tools(server_name)}
        tool = tools.get(tool_name)
        if tool is None:
            return None
        try:
            raw = await tool.ainvoke(args)
        except Exception:
            return None
    return _extract_text(raw)
```

**Line by line:**

- `async with _slot` — acquire before anything else. At most 2 calls in flight.
- `get_tools(server_name)` — **one** server, not all registered servers. This is the 5× fix from the OOM incident.
- `tools.get(tool_name)` returning `None` — an unknown tool is a `None` return, not an exception. The caller treats a missing result as missing data and continues.
- `except Exception: return None` — broad, and deliberately so. An external API failure must never kill a planning turn. **This is a considered choice with a real cost: it also swallows my own bugs.** The correct production form logs the exception with context before returning `None`, and that's a genuine gap.
- The semaphore releases at the end of the `with` block, *after* invocation. As covered in [`14-Project-Challenges.md`](./14-Project-Challenges.md) § Challenge 1, that scope is the whole point — the subprocess lives for that entire window, so releasing after discovery would make the cap meaningless.
- `_extract_text(raw)` sits **outside** the semaphore. Pure parsing, no subprocess, so holding the slot for it would waste capacity.

### `app/mcp/config.py`

The server registry, with `_SAFE_ENV_KEYS` gating which environment variables each server process receives. The weather server gets the weather key and nothing else. **Least privilege at the process boundary** — a compromised or buggy server can't exfiltrate credentials it was never handed. This is the concrete security payoff of ADR-2 that a thin in-process client layer could not provide.

---

## 8. Lifecycle trace 1 — `POST /api/v1/trips`

The classic "walk me through a request" answer. Nine stops:

```mermaid
sequenceDiagram
    participant C as Client
    participant M as CORS Middleware
    participant R as Router
    participant D as Dependencies
    participant H as Handler
    participant Rep as Repository
    participant DB as Postgres

    C->>M: POST /api/v1/trips + Bearer token
    M->>R: preflight passed, headers set
    R->>D: match route, resolve deps
    D->>D: HTTPBearer extracts token
    D->>D: jwt.decode(algorithms=["HS256"])
    D->>DB: SELECT user WHERE id = sub
    DB-->>D: User
    D->>H: session, current_user injected
    H->>H: Pydantic validates TripCreate
    H->>Rep: create(session, user.id, payload)
    Rep->>DB: INSERT ... RETURNING
    DB-->>Rep: Trip row
    Rep-->>H: Trip ORM object
    H->>DB: commit
    H-->>C: 201 + TripRead JSON
```

1. **Transport.** TLS terminated by Render's edge; HTTP/1.1 to Uvicorn.
2. **CORS middleware.** Origin checked against the configured allowlist. A browser preflight (`OPTIONS`) is answered here and never reaches the router.
3. **Routing.** FastAPI matches path and method. No match → 404 before any of your code runs.
4. **Dependency resolution.** `SessionDep` opens an `AsyncSession`; `CurrentUser` runs `get_current_user`. **Auth happens before the handler body** — the handler cannot execute unauthenticated. That's the structural guarantee of DI-based auth over an `if` at the top of each function, which you can forget to write.
5. **Validation.** The request body is parsed into `TripCreate`. A bad payload returns **422 with a field-level error list, generated automatically from the model.** No hand-written validation code.
6. **Handler.** Business logic only — at this point the user is known and the input is well-typed.
7. **Repository.** Emits SQL via SQLAlchemy. Parameters are bound, never interpolated, so **SQL injection is structurally impossible here** — see [`07-Authentication-and-Security.md`](./07-Authentication-and-Security.md).
8. **Commit.** One transaction per request; the session dependency's `finally` closes it either way.
9. **Response.** The ORM object is serialised through `TripRead` (`from_attributes=True`). **The response model is a filter as much as a formatter** — a field not on `TripRead` cannot leak, which is why a password hash can't accidentally appear in a response.

**Error paths:** invalid token → 401. Valid token, someone else's trip → **404, not 403.** That's deliberate: 403 confirms the resource exists, which is an information leak. `_get_owned_trip` in `trips.py` implements this by filtering on `user_id` in the query itself, so "not yours" and "doesn't exist" are indistinguishable by construction.

---

## 9. Lifecycle trace 2 — a WebSocket planning turn

The more impressive one. This is the whole system in a single flow.

```mermaid
sequenceDiagram
    participant C as Client
    participant WS as chat.py
    participant G as Graph
    participant MCP as MCP Pool
    participant AI as OpenAI
    participant DB as Postgres

    C->>WS: connect + token
    WS->>WS: _authorize() → close 4401 on failure
    WS->>DB: load conversation + trip context
    C->>WS: {"message": "5 days Kerala, ₹20k"}
    WS->>G: astream(state, stream_mode="updates")

    G->>AI: conversation_manager (mini, structured)
    AI-->>G: RouteDecision(route=plan)
    G-->>WS: update → node_events → send

    G->>MCP: researcher: gather(places, weather, directions)
    Note over MCP: semaphore caps at 2 concurrent
    MCP-->>G: partial results (failures → None)
    G-->>WS: update → send

    G->>AI: synthesizer (gpt-4o, Itinerary schema)
    AI-->>G: Itinerary
    G->>G: _attach_weather, _attach_grounding
    G-->>WS: update → send

    G->>G: validator (pure Python, 6 rules)
    alt invalid and refinement_count < 2
        G->>AI: refiner
        G->>G: _carry_facts, re-validate
    end

    G->>AI: responder (mini)
    G-->>WS: complete_event
    WS->>DB: _persist_turn(user msg, assistant msg, itinerary)
    WS-->>C: complete
```

**The seven stops worth narrating aloud:**

1. **Authorization at handshake.** `_authorize` validates the token before accepting the socket. Failure closes with **code 4401** — a custom code in the application range, because WebSocket has no status codes and the client needs to distinguish "auth failed, go log in" from "network dropped, retry." The frontend hook keys its behaviour off exactly that code.
2. **Context loading.** `_trip_context` and `_plan_summary` hydrate prior state so the conversation resumes rather than restarting.
3. **Streaming.** `astream(stream_mode="updates")` yields each node's partial state update as it completes. Each update goes through the pure `node_events` function and out as a typed event. **The user watches the agent think** rather than staring at a spinner for 30 seconds — which is a product decision as much as a technical one.
4. **Research.** Fan-out under the semaphore. Failures return `None` and the turn continues.
5. **Synthesis then deterministic attachment.** LLM shape, Python facts.
6. **Validation and the bounded loop.** Pure Python; at most two refinements.
7. **Persistence, once, at the end.** `_persist_turn` writes the user message, the assistant message, and the itinerary in a single transaction. Persisting per-event would multiply writes by ~7 per turn for no benefit — the intermediate states have no value once the turn completes.

**Failure modes and what each does:**

| Failure | Behaviour |
|---|---|
| Token invalid | Close 4401, client redirects to login |
| One MCP server down | `None` result, itinerary built from remaining data |
| OpenAI errors | Turn fails, error event sent, socket stays open |
| Validation never passes | Two refinements, then return best effort with warnings |
| Client disconnects mid-turn | Server-side turn continues to completion and persists; state is durable in the checkpointer, so reconnecting resumes |

---

## 10. Frontend walkthrough

### `lib/api.ts`

Typed `fetch` wrapper: injects the bearer token, parses JSON, converts non-2xx into typed errors. One place to change auth handling for the entire app. A 401 here is what triggers the logout path rather than a silent failure.

### `hooks/use-chat-socket.ts`

Owns the WebSocket lifecycle: connect on mount, parse each event, dispatch into the Zustand store, reconnect with backoff, and **special-case close code 4401 as auth failure rather than a retryable network error.** Retrying an auth failure forever is the bug this avoids.

Inbound events are parsed with a **Zod discriminated union** and `safeParse` — not `parse`. `safeParse` means an unrecognised event type from a newer backend is ignored rather than throwing, so the frontend degrades gracefully across deploys instead of crashing. Forward compatibility as an explicit design choice.

### `store/chat.ts`

Zustand, owning the live turn only. Seeded once on mount and never re-seeded — the ownership rule from [`15-Design-Decisions.md`](./15-Design-Decisions.md) ADR-8, written down because violating it caused a real bug.

---

## 11. Reading guide for an interviewer's "show me your code"

If they ask you to open one file, open one of these:

| If they want to see... | Open | Because it shows |
|---|---|---|
| Systems thinking | `mcp/client_pool.py` | Resource bounding, a real fix, a real measurement |
| Architecture | `agents/graph.py` | Explicit topology, pure routing, bounded cycles |
| Engineering judgment | `agents/validation.py` | Deterministic over LLM, a bent design pattern with a reason |
| Async competence | `db/session.py` | `pool_pre_ping`, `expire_on_commit`, and why each |
| Security | `api/deps.py` + `core/security.py` | Algorithm allowlist, DI-enforced auth, 404-not-403 |
| Honesty | `agents/validation.py:158` | Named TODOs with a stated reason |

---

## Interview questions on this file

**Q: Walk me through what happens when a user sends a message.**
§ 9, seven stops. Narrate the sequence diagram; don't recite code.

**Q: Where would you add a new external data source?**
A new FastMCP server in `mcp_servers/`, registered in `mcp/config.py` with its own scoped env keys, then called from `researcher.py` through `call_tool`. **No agent logic changes and no other node knows it exists.** That's the payoff of the MCP boundary.

**Q: Where's your transaction boundary?**
One transaction per HTTP request, managed by the session dependency. For WebSocket turns, one transaction at the end of the turn in `_persist_turn`.

**Q: What's the worst code in this project?**
The bare `except Exception: return None` in the client pool. It's correct in intent — external failures shouldn't kill a turn — but it swallows my own bugs too. It should log with context before returning `None`.

**Q (follow-up): How would you add a validation rule?**
Write a function `(itinerary, trip) -> list[Issue]`, append it to `RULES`, write a unit test. Nothing else changes. Open/closed in practice, and it's a two-minute change because the pure-function design made it one.

**Q (follow-up): Why is `node_events` a pure function?**
So the streaming protocol can be tested without a WebSocket. It turns "test an async socket handler" into "assert on a dict," which is the difference between a test I'd write and one I wouldn't.

---

**Next:** [`17-Interview-Questions-Part-1.md`](./17-Interview-Questions-Part-1.md) — the question bank, each answered at beginner, intermediate, and advanced depth.
