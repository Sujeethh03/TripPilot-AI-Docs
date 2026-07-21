# 05 — Backend Architecture

> FastAPI, async SQLAlchemy, dependency injection, the repository layer, validation, error handling, WebSockets, and streaming. This is the "explain your backend" file.

---

## Executive Summary

The backend is a **modular monolith**: one FastAPI process containing the REST API, the WebSocket handler, and the LangGraph agent runtime. It is **async end to end** — asyncpg for the database, httpx for external APIs, async OpenAI, async MCP — because essentially every operation is I/O-bound.

Layering is deliberately thin: **Router → Repository → Database**, with no service layer for CRUD (there's nothing to put in it) and a `services/` package only where real logic exists. Dependency injection is FastAPI's `Depends`, expressed as two reusable type aliases (`SessionDep`, `CurrentUser`) that make every protected endpoint a one-line declaration.

---

## 1. Folder Structure and Layering

```
Request
   ↓
CORS middleware                       app/main.py
   ↓
Dependency resolution                 app/api/deps.py
   ├── get_session   → AsyncSession
   └── get_current_user → User (401 if not)
   ↓
Router / endpoint                     app/api/v1/*.py
   ├── Pydantic validates the body    app/schemas/*.py
   └── ownership check                _get_owned_trip
   ↓
Repository                            app/repositories/*.py
   ↓
SQLAlchemy ORM → asyncpg → Postgres
   ↓
Response model serialization          TripResponse.model_validate
   ↓
JSON
```

### Where does business logic live?

An honest answer, because interviewers push on this:

| Logic | Location | Why there |
|---|---|---|
| Ownership enforcement | Repository query | Structural — can't be forgotten |
| HTTP status mapping | Router | It's an HTTP concern |
| Input shape validation | Pydantic schemas | Declarative, automatic |
| Feasibility rules | `agents/validation.py` | Pure domain logic, no I/O |
| PDF rendering | `services/pdf.py` | Real logic, no data access |
| Agent orchestration | `agents/graph.py` + nodes | The actual domain |
| Trip creation orchestration | Router (4 lines) | Too thin to extract |

> **"Isn't logic in the router bad practice?"**
>
> *"It would be if there were logic. `create_trip` is: call the repo, create the conversation, commit, return. That's orchestration, not business logic. A `TripService` wrapping it would be a file whose every method is a one-line delegation — the classic anemic service layer, which adds a hop and a name without adding a concept.*
>
> *Where there IS logic, it's extracted: `services/pdf.py` for rendering, `agents/validation.py` for the rule chain, `core/security.py` for crypto. The rule is that a layer exists when it has something to hold. My trigger for adding `TripService` would be the first piece of trip logic that isn't data access and isn't HTTP — say, a quota check or a trip-templating feature."*

---

## 2. Dependency Injection

FastAPI's `Depends` is a full DI system: it resolves a dependency graph per request, caches results within a request, and handles async setup/teardown.

### The two aliases that do most of the work

```python
# app/api/deps.py
SessionDep  = Annotated[AsyncSession, Depends(get_session)]
CurrentUser = Annotated[User, Depends(get_current_user)]
```

Used as:

```python
@router.get("/{trip_id}", response_model=TripResponse)
async def get_trip(trip_id: UUID, user: CurrentUser, session: SessionDep) -> TripResponse:
    trip = await _get_owned_trip(trip_id, user, session)
    return TripResponse.model_validate(trip)
```

That signature declares, in one line each: this endpoint requires authentication, needs a database session, and takes a UUID path parameter — all validated, all injected, all documented in OpenAPI automatically.

**Nested dependencies resolve automatically.** `get_current_user` itself depends on `SessionDep` and `HTTPBearer`. FastAPI builds the graph and — importantly — **caches per request**, so `session` is the *same* `AsyncSession` object in both `get_current_user` and the endpoint body. That's what makes the "one unit of work per request" model work.

### Generator dependencies and cleanup

```python
async def get_session() -> AsyncIterator[AsyncSession]:
    async with get_sessionmaker()() as session:
        yield session
```

Everything before `yield` is setup; everything after (here, the `async with` exit) is teardown that runs **after the response is sent**, including when the endpoint raised. This is why connections always return to the pool.

### Why DI matters beyond convenience

**Testability.** `app.dependency_overrides[get_session] = lambda: test_session` swaps the database for tests with no production code change. The test suite uses exactly this to point at a `trippilot_test` database with a fresh schema per test.

**Composability.** Adding "user must be an admin" is a new dependency wrapping `get_current_user`, applied per route — not an `if` in every handler.

> **Interview framing:** *"Dependency injection here isn't a framework I bolted on — it's how FastAPI works. The valuable part was recognising that `Annotated[User, Depends(get_current_user)]` should be a named alias. `CurrentUser` reads as documentation, and it means the auth requirement is visible in the signature rather than buried in a decorator or a middleware I'd have to go look up."*

---

## 3. The Repository Layer

Covered structurally in §03. Here's what matters operationally.

### Three repositories, no base class

```python
class TripRepository:
    def __init__(self, session: AsyncSession) -> None:
        self._session = session
```

Constructor-injected session. Repositories are **cheap, per-request objects**, not singletons — they hold no state beyond the session.

### The ownership invariant

```python
async def get_for_user(self, trip_id: UUID, user_id: UUID) -> Trip | None:
    result = await self._session.execute(
        select(Trip).where(
            Trip.id == trip_id,
            Trip.user_id == user_id,
            Trip.deleted_at.is_(None),
        )
    )
    return result.scalar_one_or_none()
```

Three predicates: identity, ownership, not-deleted. **There is no method to fetch a trip by ID alone.** The unsafe operation doesn't exist in the API surface.

`scalar_one_or_none()` vs alternatives:
- `scalar_one()` — raises if 0 or >1 rows
- `scalars().first()` — takes the first, silently ignoring extras
- `scalar_one_or_none()` — **exactly 0 or 1, raises on >1**

The last is right: `id` is a primary key, so >1 row means database corruption, and that should be loud, not silently truncated.

### `flush()` not `commit()`

```python
async def create(self, *, user_id: UUID, **fields: object) -> Trip:
    trip = Trip(user_id=user_id, **fields)
    self._session.add(trip)
    await self._session.flush()      # SQL sent, transaction still open
    return trip
```

Repositories never commit. The caller owns the transaction boundary (§04 §5). This is the difference between a repository you can compose into a multi-write transaction and one you can't.

### Soft delete vs hard delete — both exist, deliberately

```python
async def soft_delete(self, trip: Trip) -> None:
    trip.deleted_at = datetime.now(UTC).replace(tzinfo=None)

async def hard_delete(self, trip: Trip) -> None:
    await self._session.delete(trip)     # cascades to conversation + messages
```

The endpoint calls **`hard_delete`**. The soft-delete method remains because `deleted_at` is still filtered in every read — a belt-and-braces position while the delete semantics settled.

> **Be ready for:** *"Why did you switch from soft to hard delete?"*
>
> *"User expectation. 'Delete my trip' should mean the data is gone, not hidden behind a flag. The old soft delete left messages and the LangGraph checkpoint alive indefinitely — conversation content the user believed they'd deleted. So `DELETE /trips/{id}` now purges the trip row, cascades to the conversation and messages via the FK, and separately deletes the graph checkpoint keyed on `thread_id`.*
>
> *The checkpoint delete is best-effort in a `try/except pass` — if it fails, the database delete still proceeds. An orphaned checkpoint is garbage; a failed user-facing delete is a broken promise. There's a test, `test_delete_purges_all_trip_data`, that asserts the trip, conversation, and message rows are all gone, because 'delete really deletes' is exactly the kind of thing that silently regresses."*

---

## 4. Pydantic and Validation

### Three layers of validation

| Layer | Where | Catches |
|---|---|---|
| **Request schemas** | `TripCreate`, `LoginRequest` | Malformed input → 422 with field detail |
| **Query params** | `Annotated[int, Query(ge=1, le=100)]` | Out-of-range pagination → 422 |
| **Database constraints** | CHECK, FK, UNIQUE | Anything that bypassed the above |

Plus a fourth that's unusual and worth highlighting: **LLM output validation**. `parse_structured` passes a Pydantic model as OpenAI's `response_format`, so the model's output is schema-constrained *and* validated on arrival. The LLM is treated as untrusted input, exactly like a user.

### Constrained query parameters

```python
Limit  = Annotated[int, Query(ge=1, le=100)]
Offset = Annotated[int, Query(ge=0)]

async def list_trips(user: CurrentUser, session: SessionDep,
                     limit: Limit = 20, offset: Offset = 0) -> list[TripResponse]:
```

`le=100` is a **denial-of-service control**, not cosmetic. Without it, `?limit=1000000` asks Postgres to serialize a million rows into JSON. The cap makes it a 422 before any query runs.

### `from_attributes` — ORM to DTO

```python
class TripResponse(BaseModel):
    model_config = ConfigDict(from_attributes=True)
```

Lets `TripResponse.model_validate(trip_orm_object)` read attributes rather than dict keys. Why not return the ORM object directly? Because the DTO is a **contract boundary**: `hashed_password` exists on `User` and *must never* be serializable. `UserResponse` has three fields — id, email, name. Adding a sensitive column to a model can't accidentally expose it, because the response schema is an explicit allowlist.

> **This is a strong security point to volunteer:** *"Response models are an allowlist, not a filter. If I return the ORM object and rely on remembering to exclude fields, one new column is one accidental leak. With an explicit response schema, a new column is invisible until someone deliberately adds it to the DTO."*

### Settings validation at boot

```python
@field_validator("database_url")
@classmethod
def _use_asyncpg_driver(cls, value: str) -> str:
    for prefix in ("postgresql://", "postgres://"):
        if value.startswith(prefix):
            return "postgresql+asyncpg://" + value[len(prefix):]
    return value
```

Managed hosts (Render, Neon, Heroku) hand out driver-less URLs. The engine needs `postgresql+asyncpg://`. Normalizing here means the platform's connection string is wired straight through with no hand-editing — and no chance of a stale hand-edited copy.

The mirror property:

```python
@property
def postgres_dsn(self) -> str:
    return self.database_url.replace("+asyncpg", "")
```

Because the LangGraph checkpointer uses **psycopg**, not asyncpg. Two libraries, one URL, one place that knows the difference.

**The empty-string trap** (§14): `cors_origins: list[str]` makes pydantic-settings JSON-parse the env var. An empty `CORS_ORIGINS=""` is not "unset" — it's invalid JSON, and it raises `SettingsError` at import time, crashing the boot.

> *"That crashed my first Render deploy, and after thinking about it I decided it's correct. A malformed CORS config that silently falls back to a default produces opaque browser errors an hour later, in a different system, with no stack trace. Failing loudly at boot is the better failure. Fail-fast on configuration is worth defending even when it's inconvenient."*

---

## 5. Exception Handling

### The strategy: HTTP semantics at the boundary, degradation inside

| Situation | Status | Where |
|---|---|---|
| No/invalid token | 401 + `WWW-Authenticate: Bearer` | `get_current_user` |
| Not your resource | **404** (never 403) | `_get_owned_trip` |
| Duplicate email | 409 | `register` |
| PDF with no itinerary | 409 | `export_trip_pdf` |
| Malformed body | 422 (automatic) | Pydantic |
| WebSocket auth failure | close 4401 before accept | `chat_ws` |
| MCP tool failure | *silent* — returns `None` | `call_tool` |
| LLM failure | *silent* — returns `None` | `parse_structured` |
| Anything mid-turn | `error` event, socket stays open | `_run_turn` |

### Two philosophies, applied by layer

**At the HTTP boundary: be precise and loud.** Correct status codes, actionable messages, no leaked internals.

**Inside the agent pipeline: degrade quietly.** A dead weather API must not fail a trip plan.

```python
try:
    raw = await tool.ainvoke(args)
except Exception:
    return None
```

A bare `except Exception` is normally a code smell. Here it's the contract: *any* failure of a supplementary data source yields "no data" rather than propagating.

> **Defend it precisely:** *"Bare `except Exception` is usually wrong, and I'd flag it in review. It's right in exactly one place — `call_tool` — because that function's contract is 'return data or None, never raise'. The caller is a research aggregator where every source is optional. The alternative is every one of eight call sites wrapping its own try/except, which is worse: more code, and one missed site takes down a whole planning turn.*
>
> *What I'd add is logging. Right now the exception is swallowed silently — I can't tell 'the API returned nothing' from 'the API is down'. That's the observability gap I'd close first."*

Naming the flaw in your own defence is what makes the defence credible.

### The WebSocket error boundary

```python
except Exception as exc:
    await ws.send_json({"type": "error", "message": str(exc)})
    return
```

Three properties: the client is *told*; the socket stays **open** so the user can retry without reconnecting; and the early `return` skips `_persist_turn`, so a failed turn writes nothing — turns are atomic.

**The flaw:** `str(exc)` may leak internals — a database error string, a file path. In production that should be a generic message plus a server-side log with a correlation ID. Say this before they find it.

### What's missing

**No global exception handler.** An unhandled exception in a REST endpoint returns FastAPI's default 500. With `debug=True` locally that includes a traceback. `DEBUG=false` is set in `render.yaml`, so production doesn't leak — but the right thing is an explicit `@app.exception_handler(Exception)` that logs with a request ID and returns a generic body. **Not built.** Listed in §20.

---

## 6. Middleware

Only one is registered:

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins,   # explicit list, never "*"
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

**`allow_origins` + `allow_credentials=True` interact.** The spec forbids `Access-Control-Allow-Origin: *` together with credentials; browsers reject it. An explicit allowlist is required, not just preferred.

### Middleware I would add, in order

| Middleware | Purpose | Priority |
|---|---|---|
| **Request ID** | Generate/propagate `X-Request-ID`, bind to logging context | **First** — everything else depends on correlation |
| **Structured logging** | Method, path, status, duration, user id, request id as JSON | Second |
| **Rate limiting** | Per-user and per-IP quotas | Third — the auth endpoints especially |
| **GZip** | `GZipMiddleware(minimum_size=1000)` — itinerary JSON compresses well | Cheap win |
| **Security headers** | HSTS, `X-Content-Type-Options`, CSP | Cheap win |

> **Say why order matters:** *"Request ID goes first because it's the foundation. Without a correlation ID, structured logs are just a faster way to read noise — you can't follow one request through the graph. With one, I can trace a planning turn across seven nodes and eight tool calls."*

**Note middleware doesn't cover WebSockets.** Starlette middleware runs on the HTTP path; the WS handler does its own auth explicitly. Worth knowing — people assume middleware protects everything.

---

## 7. WebSockets

The most technically interesting endpoint in the backend.

```python
@router.websocket("/ws/trips/{trip_id}/chat")
async def chat_ws(ws: WebSocket, trip_id: str,
                  token: Annotated[str | None, Query()] = None) -> None:
    trip = await _authorize(trip_id, token)
    if trip is None:
        await ws.close(code=WS_UNAUTHORIZED)   # 4401, BEFORE accept
        return
    trip_context = _trip_context(trip)          # snapshot while attrs loaded
    await ws.accept()
    config: RunnableConfig = {"configurable": {"thread_id": trip_id}}
    try:
        while True:
            data = await ws.receive_json()
            if data.get("type") != "user_message":
                await ws.send_json({"type": "error", "message": "expected type=user_message"})
                continue
            await _run_turn(ws, data.get("content", ""), config, trip_id, trip_context)
    except WebSocketDisconnect:
        return
```

### Six details, each defensible

1. **Authorize before `accept()`.** Never complete a handshake for an unauthorized client. No socket allocated, no resources held.
2. **App-defined close code 4401.** The 4000–4999 range is reserved for applications. 4401 deliberately echoes HTTP 401. The frontend checks `e.code === 4401` and stops retrying — reconnecting on an auth failure is an infinite loop.
3. **`_trip_context` snapshot before accept.** The session inside `_authorize` closes when it returns. Reading ORM attributes afterwards would be a detached-instance error. The comment in the code says exactly this.
4. **`thread_id = trip_id`.** The graph's conversation identity *is* the trip. Reconnecting resumes the same checkpointed conversation.
5. **Protocol validation on every frame.** A frame without `type: "user_message"` gets an error and `continue` — the socket survives malformed input.
6. **`WebSocketDisconnect` is normal.** Caught and returned cleanly. Users closing tabs is not an error condition.

### Why not SSE?

| | WebSocket | SSE |
|---|---|---|
| Direction | Bidirectional | Server→client only |
| Reconnection | Manual | Automatic (`Last-Event-ID`) |
| Proxy friendliness | Occasional issues | Plain HTTP |
| Scaling | Sticky sessions needed | Same problem |
| Fit here | User sends turns on the same connection | Would need a separate POST per turn |

> *"WebSocket, because the conversation is genuinely bidirectional — the user sends each turn on the same connection the agents stream back over. SSE would mean POST the message, then correlate a separate event stream, which is more moving parts for the same result. The cost is that WebSockets are stateful, so horizontal scaling needs sticky sessions or a pub/sub fan-out layer. That's a known scaling item, not a surprise."*

### Reconnection

`use-chat-socket.ts` retries up to 3 times with linear backoff (1s, 2s, 3s), and **never** retries on 4401. Because the graph is checkpointed, a reconnect resumes the conversation with full state — the user loses the in-flight turn's streamed events but not the conversation.

**The gap:** if the socket drops *mid-turn*, the backend keeps running the turn and persists it, but the client never receives `complete`. On reconnect, the trip refetch shows the new itinerary — so it self-heals via the REST cache, somewhat by accident. A deliberate fix would replay missed events from `agent_events`.

---

## 8. Streaming

```python
async for chunk in graph.astream({"messages": inputs}, config=config,
                                 stream_mode="updates"):
    for node, update in chunk.items():
        for event in node_events(node, update):
            events_log.append(event)
            if event["type"] == "assistant_message":
                assistant_texts.append(event["content"])
            await ws.send_json(event)
```

**`stream_mode="updates"`** yields `{node_name: partial_state_update}` as each node finishes — not the full state. Smaller payloads, and it maps directly onto "which agent just did something".

**The translation layer is pure.** `node_events(node, update) -> list[dict]` has no FastAPI import, no socket. That makes the entire event protocol unit-testable without a network, and it's the seam where SSE could be added as a second transport.

**Events are simultaneously sent and logged.** `events_log` accumulates everything, and after the turn it's persisted into `messages.agent_events` as JSONB. So the agent trace is replayable after the fact — the "how did we get this plan" audit trail.

### What's NOT streamed: LLM tokens

Individual tokens are not streamed. Each node completes, then emits. So `partial_itinerary` arrives as a whole itinerary, not word by word.

> **Defend the choice:** *"Node-level, not token-level, and that's deliberate. The Synthesizer uses structured outputs — a partial JSON object isn't valid and can't be rendered, so token streaming would buy nothing but a progress bar. Node-level events carry more information: 'the researcher gathered live data' is more useful than watching a JSON brace appear. Where token streaming would genuinely help is the conversational replies from the manager, which are prose. That's a reasonable enhancement — and `parse_structured` is the single place it would go."*

---

## 9. Background Tasks

**Not used.** FastAPI's `BackgroundTasks` runs work after the response is sent, in the same process.

The natural candidate — running a planning turn in the background — doesn't fit, because the user needs *streamed* progress, which is the opposite of fire-and-forget.

Where I'd use it: sending a "your trip is ready" email, or writing analytics events. Neither exists.

**The real scaling answer isn't `BackgroundTasks` anyway** — it's an external queue (§13), because in-process background tasks die with the process and don't survive a deploy.

---

## 10. Pagination, Filtering, Sorting

| Feature | Status |
|---|---|
| Pagination | ✅ `limit`/`offset`, bounded 1–100 |
| Sorting | ⚠️ Fixed: `created_at DESC` for trips, ascending for messages |
| Filtering | ❌ Not implemented |

**No `total` count in list responses.** A `COUNT(*)` per page request is an extra query, and the UI doesn't render "page 3 of 47". Adding it later is additive: a `{items, total, limit, offset}` envelope. Deliberately deferred, not overlooked.

**No filtering** because there's no use case — a user has a handful of trips and can see them all. The first real requirement would be `?status=planned`, which is one indexed predicate.

**Fixed sort order** because "newest first" is the only sensible default for a trip list. User-controlled `?sort=` needs an allowlist of sortable columns — never interpolate a column name from user input, which is a SQL injection vector even through an ORM if you use `text()`.

---

## 11. Async Discipline

**Everything is async**, and correctly so: asyncpg, httpx, AsyncOpenAI, async MCP.

### The rule that matters

**One blocking call in an async handler blocks the entire event loop** — every concurrent request, not just yours.

The obvious violation here would be **bcrypt**, which is deliberately CPU-expensive (~250 ms):

```python
def hash_password(password: str) -> str:
    return bcrypt.hashpw(password.encode(), bcrypt.gensalt()).decode()
```

This is a **synchronous, CPU-bound call inside an async endpoint**. For 250 ms, no other request progresses.

> **Volunteer this before they find it:** *"There's one real async violation and it's bcrypt. It's synchronous and CPU-bound by design — about 250 milliseconds — and it's called directly inside an async endpoint, so it blocks the event loop for that whole time. At current traffic it's invisible. Under load it's a bottleneck on exactly the endpoints an attacker would hammer, which makes it a DoS amplifier: cheap requests to send, expensive to serve.*
>
> *The fix is `await asyncio.to_thread(bcrypt.hashpw, ...)` or `run_in_executor`, moving it to a thread pool so the loop stays free. It's a two-line change and it's on my list. The general rule is that CPU-bound work in an async handler needs a thread or process pool — async only helps I/O."*

That answer demonstrates you understand *why* async exists, not just how to type the keyword. It's one of the strongest things in this document.

### Where async genuinely pays

```python
forecast, places, hotels, travel = await asyncio.gather(
    fetch_forecast(...), _gather_places(...), _gather_hotels(...), _travel_leg(...))
```

Four network operations concurrently. Serially: ~8 s. Concurrently: ~2 s. That's the whole argument for async in one call.

Note `return_exceptions=True` in `_gather_places` — without it, one failed search cancels the sibling tasks and raises, sinking the turn.

---

## 12. Common Mistakes

| Mistake | Consequence |
|---|---|
| Blocking call in an async handler | Entire event loop stalls |
| `commit()` in a repository | Caller loses transaction control |
| Returning ORM objects as responses | Leaks new columns automatically |
| Unbounded `limit` | Trivial DoS |
| Assuming middleware covers WebSockets | It doesn't; WS auth must be explicit |
| Accessing ORM attrs after session close | Async lazy load raises |
| 403 instead of 404 for wrong owner | Existence oracle |
| Accepting a WS then checking auth | Wasted socket, DoS vector |
| Bare `except` outside a documented degradation boundary | Hides real bugs |

---

## 13. Interview Questions

### Q: "Explain your backend architecture."

**Advanced answer:**
> "One FastAPI process — a modular monolith holding the REST API, the WebSocket handler, and the LangGraph agent runtime. Async end to end, because everything is I/O-bound: asyncpg, httpx, async OpenAI, async MCP.
>
> Layering is thin on purpose: router → repository → database. There's no service layer for CRUD because there's no logic to put in it — trip creation is four lines of orchestration. Where there is logic, it's extracted: `services/pdf.py`, `agents/validation.py`, `core/security.py`. A layer should exist when it has something to hold.
>
> DI is FastAPI's `Depends`, expressed as two aliases — `SessionDep` and `CurrentUser` — so a protected endpoint declares its requirements in its signature. FastAPI caches dependencies per request, which is what gives me one session per request as a unit of work: repositories share it, the endpoint commits it.
>
> The security-relevant design is that ownership lives in the SQL. `get_for_user` filters on trip id and user id together, so no query can return another user's row, and there's no method that fetches a trip by id alone."

### Q: "How does your WebSocket authentication work, and what's wrong with it?"
Cover the flow (§7), then: *"The weakness is the query parameter. Tokens can land in access logs and proxy logs. It's TLS-protected in transit and tokens expire in 24 hours, and the data isn't sensitive, so I accepted it. For payment or health data I'd accept the socket and require an auth frame within five seconds — that keeps the token in a message body, which is never logged."*

### Q: "How do you handle failures in the agent pipeline?"
> "Degrade rather than crash, layered. MCP tool failures return `None` from `call_tool` — one bare `except Exception`, and it's the only one, because that function's contract is 'data or None, never raise' with eight optional callers. LLM failures return `None` from `parse_structured`, and each node chooses its own fallback: the router falls back to asking a clarifying question, the synthesizer to an empty itinerary the validator then flags, and the refiner to *returning the original plan unchanged* — a failed refinement must never destroy a working itinerary.
>
> Validation failure isn't an error at all, it's a signal: it drives the bounded refine loop, and after two attempts the plan ships with warnings visible.
>
> The gap is that degradation is silent. If Places is down, the user gets a worse plan with no indication why. I'd add a `degraded` flag on the research bundle that the Synthesizer surfaces in the reply. Silent degradation is worse than a visible error, because the user can't calibrate how much to trust the output."

### Q: "Why no service layer?" / "Where's your business logic?"
See §1. The key line: *"A layer exists when it has something to hold."*

### Q: "How would you add rate limiting?"
> "Two tiers. Cheap in-process token buckets on auth endpoints keyed by IP, to blunt credential stuffing — `slowapi` does this in a few lines. Then a Redis-backed sliding window on planning turns keyed by user, because each turn costs real money in OpenAI and Google API calls. Roughly 10 plans per hour per user.
>
> The enforcement point for the expensive one is the WebSocket, before `_run_turn` — that's where the cost is incurred, so that's where the check belongs. Rate-limiting the connection instead would be wrong: one connection can send many turns."

### Follow-ups
- "What if the LLM returns valid JSON with nonsense content?" → structured outputs guarantee *shape*, not *sense*. The validator catches nonsense: wrong day count, over budget, out-of-order times.
- "How do you version the API?" → `/api/v1` prefix from settings. v2 is a new router package. No versioning strategy for the WS event protocol — an honest gap; adding events is backwards-compatible, changing one isn't.
- "How do you test the WebSocket?" → `TestClient.websocket_connect`, with `_authorize` monkeypatched in a fixture. See §11.

---

## References
- Patterns: [`03-Low-Level-Design.md`](./03-Low-Level-Design.md)
- Data layer: [`04-Database-Design.md`](./04-Database-Design.md)
- Endpoint reference: [`08-API-Documentation.md`](./08-API-Documentation.md)
- Line-by-line: [`16-Code-Walkthrough.md`](./16-Code-Walkthrough.md)
