# 03 — Low-Level Design

> **What this covers.** Module structure, the design patterns actually used (and the ones deliberately *not* used), the SSOT schema design, and the class-level contracts. This is where "why is your code shaped like this?" gets answered.

---

## Executive Summary

TripPilot's low-level design follows one rule from `CLAUDE.md`:

> **"Don't add abstractions until the second use case appears."**

The result is a codebase with **six patterns that earn their place** and a conspicuous absence of the ones that don't (no service layer for CRUD, no DI container, no generic base repository, no provider abstraction). Every abstraction present can be justified by pointing at a second caller.

The design's centre of gravity is the **Single Source of Truth schema**: `app/schemas/itinerary.py`. One Pydantic model defines the itinerary shape, and *every* consumer — the LLM's structured output, the WebSocket wire format, the JSONB column, the PDF renderer, the validator, and (mirrored in Zod) the frontend — derives from it.

---

## 1. Module Structure

```
backend/
├── app/
│   ├── main.py              # App factory + lifespan (graph construction)
│   ├── config.py            # pydantic-settings, lru_cached singleton
│   │
│   ├── api/
│   │   ├── deps.py          # get_current_user, SessionDep, CurrentUser
│   │   └── v1/
│   │       ├── health.py    # liveness
│   │       ├── auth.py      # register/login/google/me
│   │       ├── trips.py     # CRUD + messages + PDF
│   │       └── chat.py      # THE WebSocket
│   │
│   ├── schemas/             # ← Pydantic DTOs (the SSOT lives here)
│   │   ├── itinerary.py     # Block, Weather, Day, TravelLeg, HotelOption, Itinerary
│   │   ├── trip.py          # TripRequest (agent-facing)
│   │   ├── trip_api.py      # TripCreate/Update/Response, MessageResponse (HTTP-facing)
│   │   ├── planning.py      # DaySkeleton, ResearchBundle, ValidationIssue/Report
│   │   └── auth.py          # Register/Login/Google/Token/User
│   │
│   ├── models/              # SQLAlchemy ORM — persistence shape only
│   │   ├── user.py  trip.py  conversation.py  message.py
│   │
│   ├── repositories/        # ALL data access
│   │   ├── user_repository.py
│   │   ├── trip_repository.py
│   │   └── conversation_repository.py   # ConversationRepository + MessageRepository
│   │
│   ├── db/
│   │   ├── base.py          # DeclarativeBase + naming convention
│   │   ├── session.py       # engine, sessionmaker, get_session dep
│   │   └── migrations/      # Alembic
│   │
│   ├── core/                # framework-free primitives
│   │   ├── security.py      # bcrypt + JWT — pure functions
│   │   ├── llm.py           # parse_structured — the ONE OpenAI boundary
│   │   ├── openai_client.py # client singleton
│   │   └── google_oauth.py  # ID-token verification (mockable seam)
│   │
│   ├── agents/
│   │   ├── state.py         # ConversationState, Route, MAX_REFINEMENTS
│   │   ├── graph.py         # StateGraph assembly + routing functions
│   │   ├── checkpointer.py  # checkpointer factory
│   │   ├── validation.py    # 6 rules + validate() — NO LLM
│   │   ├── streaming.py     # node updates → WS events (pure)
│   │   ├── nodes/           # the 7 nodes
│   │   └── prompts/         # versioned prompt constants
│   │
│   ├── mcp/                 # agent-side MCP CLIENT
│   │   ├── config.py        # server registry + env least-privilege
│   │   ├── client_pool.py   # singleton client, semaphore, call_tool
│   │   └── weather.py places.py directions.py currency.py   # typed helpers
│   │
│   └── services/
│       └── pdf.py           # render_itinerary_pdf — pure function
│
└── mcp_servers/             # MCP SERVERS (separate processes)
    ├── weather/     {schemas, openweather.py, server.py, __main__.py}
    ├── places/      {schemas, google_places.py, server.py, __main__.py}
    ├── directions/  {schemas, google_directions.py, server.py, __main__.py}
    └── currency/    {schemas, frankfurter.py, server.py, __main__.py}
```

### The organising principles

| Principle | Evidence |
|---|---|
| **Layer by responsibility, not by feature** | `schemas/`, `models/`, `repositories/` are horizontal. At this size, vertical slicing would scatter four files per feature with no payoff. |
| **`core/` is framework-free** | `security.py` imports `bcrypt`, `jwt`, and settings. No FastAPI, no SQLAlchemy. That's why its tests need no fixtures. |
| **`app/mcp/` (client) vs `mcp_servers/` (server)** | Genuinely different processes. Co-locating them would hide that MCP servers ship as separate entry points — a distinction that caused a real Docker bug (§14). |
| **Schemas split by audience** | `trip.py` is what *agents* see; `trip_api.py` is what *HTTP* sees. Merging them would couple the LLM's extraction shape to the REST contract. |
| **Every MCP server has the same four files** | `schemas.py` (contract), `<api>.py` (adapter), `server.py` (tool defs), `__main__.py` (entry). Adding a fifth server is mechanical. |

---

## 2. The SSOT Schema — the design's keystone

```python
# app/schemas/itinerary.py
class Block(BaseModel):
    time: str                                    # "HH:MM" local, 24h
    activity: str
    location: str
    cost_inr: int = Field(default=0, ge=0)
    notes: str = ""

class Weather(BaseModel):
    min_temp_c: float | None = None
    max_temp_c: float | None = None
    condition: str = ""

class Day(BaseModel):
    day: int = Field(ge=1)
    blocks: list[Block] = Field(default_factory=list)
    weather: Weather | None = None

class TravelLeg(BaseModel):
    origin: str
    destination: str
    mode: str = "driving"
    distance_km: float | None = None
    duration_min: float | None = None

class HotelOption(BaseModel):
    name: str
    area: str = ""
    rating: float | None = None

class Itinerary(BaseModel):
    destination: str
    origin: str | None = None
    travel: TravelLeg | None = None
    hotels: list[HotelOption] = Field(default_factory=list)
    days: list[Day] = Field(default_factory=list)
    total_cost_inr: int = Field(default=0, ge=0)
```

### Seven consumers, one definition

```mermaid
graph LR
    SSOT[Itinerary<br/>schemas/itinerary.py]
    SSOT --> A[OpenAI structured output<br/>parse_structured response_format]
    SSOT --> B[WebSocket wire<br/>model_dump mode=json]
    SSOT --> C[JSONB column<br/>trips.itinerary]
    SSOT --> D[PDF renderer<br/>services/pdf.py]
    SSOT --> E[Validator rules<br/>agents/validation.py]
    SSOT --> F[REST response<br/>TripResponse.itinerary]
    SSOT --> G[Zod mirror<br/>frontend lib/schemas.ts]
```

**What this buys you.** Add `hotels` to the Itinerary and it simultaneously becomes: a field GPT-4o is asked to produce, a field on the wire, a field in the JSONB, a field the PDF can render, a field validators can inspect. One edit, six propagations. When hotels and the travel leg were added, that is exactly what happened.

**The one seam that isn't automatic:** the frontend Zod mirror in `lib/schemas.ts` is hand-maintained. That's a real duplication and a real drift risk.

> **Be ready for this:** *"The Zod schemas duplicate the Pydantic ones. In a bigger team I'd generate them — FastAPI already emits an OpenAPI spec, so `openapi-typescript` or `datamodel-code-generator` would derive the frontend types from the backend. I didn't, because for a solo project the generation pipeline is more moving parts than the drift risk it removes. The mitigation is that Zod parses every API response at runtime (`lib/api.ts:69`), so drift surfaces as a loud parse failure in development rather than a silent `undefined` in production."*

That's the ideal shape of an answer about a known imperfection: name it, price the fix, explain the mitigation.

### Design choices inside the schema

| Choice | Why | Alternative rejected |
|---|---|---|
| `time: str` not `datetime.time` | LLMs emit "09:00" naturally; JSON has no time type; timezone is implicitly destination-local | `time` would force parse/serialize on every hop for zero gain — and `parse_hhmm` in the validator already handles malformed input as a *validation issue* rather than a crash |
| `cost_inr: int` not `Decimal` | Whole rupees. Trip budgets don't need paise. | `Decimal` — correct for money generally, overkill for ±₹100 estimates |
| `weather: Weather \| None` | Forecast covers 5 days; longer trips have unknown later days | Defaulting to empty would imply "we know it's blank" rather than "we don't know" |
| `total_cost_inr` stored, not computed | It's what the LLM asserts; the validator independently recomputes from blocks and compares | A computed property would hide the discrepancy the validator exists to catch |
| Everything defaults | A partial itinerary must still validate, so streaming can render mid-flight | Required fields would break `partial_itinerary` events |

> **`total_cost_inr` is a great detail to volunteer.** The model reports a total *and* itemises blocks. `check_budget` ignores the reported total and sums the blocks itself (`validation.py:59`). If the LLM's arithmetic is wrong, the sum is what governs. Never let the thing being checked supply the number used to check it.

---

## 3. Design Patterns — used, and why

### 3.1 Repository Pattern ✅

```python
class TripRepository:
    def __init__(self, session: AsyncSession) -> None:
        self._session = session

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

**Why it earns its place — and it's not the textbook reason.** The usual justification ("swap the database later") is nonsense; nobody swaps Postgres for Mongo. The real reasons here:

1. **Security is structural.** `user_id` is a *predicate in the WHERE clause*. There is no method that returns a trip without an owner check, so forgetting the check isn't a bug you can write — you'd have to write a new method.
2. **Two callers.** `trips.py` (REST) and `chat.py` (WebSocket) both need ownership-checked trip access. That's the second use case that justifies the abstraction.
3. **`deleted_at IS NULL` in one place.** Soft-delete filtering can't be forgotten because it lives in the query, not the caller.

**Deliberately NOT generic.** No `BaseRepository[T]` with `get/create/update/delete`. Three repositories, each with exactly the methods its callers need. A generic base would force `get_by_id(id)` — a method with *no ownership check* — into existence, which is precisely the footgun the pattern is here to prevent.

> **Interview question you will get:** *"Isn't the repository pattern redundant over an ORM? SQLAlchemy is already an abstraction."*
>
> **Answer:** *"Over a generic ORM, often yes — you get an abstraction over an abstraction. Here it's carrying a different job: enforcing ownership and soft-delete inside the query. My repositories aren't 'swap the DB' shims, they're the layer where a security invariant lives. That's also why I didn't write a generic base class — a generic `get_by_id` would be a method with no ownership check, and its existence is the vulnerability."*

### 3.2 Chain of Responsibility ✅ — the Validator

```python
Rule = Callable[[Itinerary, TripRequest | None], list[ValidationIssue]]

RULES: list[Rule] = [
    check_not_empty, check_day_count, check_budget,
    check_pacing, check_time_ordering, check_meals,
]

def validate(itinerary, trip=None) -> ValidationReport:
    issues = [issue for rule in RULES for issue in rule(itinerary, trip)]
    is_valid = not any(issue.severity == "error" for issue in issues)
    return ValidationReport(is_valid=is_valid, issues=issues)
```

**Why it fits.** Each rule is an independent, pure, individually testable function over the same signature. Adding a rule is appending to a list. The two deferred rules are already sketched as TODOs at line 158 and will be a one-line registration each.

**Note the variant.** Classic Chain of Responsibility *stops* at the first handler. This one runs **every** rule and aggregates. That's deliberate: the user should see all problems at once, and — more importantly — the Refiner gets the complete issue list in a single pass. Early exit would mean fixing one problem per refinement, and with a cap of 2 you'd never converge.

**Severity as a first-class concept.** `error` blocks; `warning` ships. `dense_pacing` (6 activities in a day) is a taste judgement, not an infeasibility — surfacing it while still shipping is right. `over_budget` is an actual constraint violation — that blocks.

### 3.3 Strategy ✅ — the checkpointer

```python
# main.py lifespan
if settings.checkpointer == "postgres" and settings.database_url:
    saver = await stack.enter_async_context(
        AsyncPostgresSaver.from_conn_string(settings.postgres_dsn))
    await saver.setup()
    app.state.graph = build_graph(saver)
else:
    app.state.graph = build_graph()      # MemorySaver
```

Two interchangeable implementations behind LangGraph's `BaseCheckpointSaver`, selected by config. `MemorySaver` keeps tests hermetic and local dev dependency-free; `AsyncPostgresSaver` gives production durability across free-tier spindowns. The graph code is identical in both cases.

**`AsyncExitStack` is the detail to point at.** The Postgres saver is an async context manager whose lifetime must equal the app's. `AsyncExitStack` lets one `async with` conditionally own a resource that may or may not exist — without duplicating the whole lifespan body in an if/else.

### 3.4 Singleton ✅ — via `lru_cache`

```python
@lru_cache
def get_settings() -> Settings: return Settings()

@lru_cache
def get_engine() -> AsyncEngine:
    return create_async_engine(get_settings().database_url, pool_pre_ping=True)
```

Idiomatic Python: `lru_cache` on a zero-arg factory *is* a singleton, without a metaclass or a global. Critical for the engine — a second engine means a second connection pool, and on a free-tier Postgres with a small connection cap that's an outage.

The MCP client uses the classic module-global form (`client_pool.py:28`) because it's created lazily inside an async context.

**Testability note:** `get_settings.cache_clear()` resets the singleton between tests. A hand-rolled global wouldn't offer that.

### 3.5 Adapter ✅ — MCP servers

Each MCP server is an adapter between an external API's shape and our contract:

```
OpenWeatherMap 3-hourly forecast  →  openweather.py  →  Forecast{days:[DayForecast]}
Google Places (New) Text Search   →  google_places.py →  PlacesResult{places:[Place]}
Google Directions legs/steps      →  google_directions.py → DirectionsResult
Frankfurter ECB rates             →  frankfurter.py  →  ConversionResult
```

The adapter absorbs the ugliness — OpenWeather returns 3-hourly readings that must be aggregated into daily min/max; Google Directions buries distance in `routes[0].legs[0].distance.value`. Agents never see any of it. Swapping OpenWeather for Tomorrow.io is one file.

**Defensive parsing throughout.** Every adapter tolerates missing or malformed fields and returns a partial or empty result rather than raising. A third-party API changing a field name should degrade the trip, not crash the server.

### 3.6 Factory ✅ — `create_app`

```python
def create_app() -> FastAPI: ...
app = create_app()
```

Not decoration. It means tests can build an app with different settings, and it keeps import-time side effects to a single explicit line.

### 3.7 Facade ✅ — `call_tool`

```python
async def call_tool(server_name: str, tool_name: str, args: dict) -> str | None:
    async with _slot:
        tools = {t.name: t for t in await get_tools(server_name)}
        tool = tools.get(tool_name)
        if tool is None:
            return None
        try:
            raw = await tool.ainvoke(args)
        except Exception:
            return None
    return _extract_text(raw)
```

One function hiding: server scoping, concurrency limiting, tool discovery, invocation, error absorption, and content-block extraction. The four helpers in `app/mcp/*.py` each became a handful of lines.

**This facade was born from the OOM fix.** Before it, all four helpers duplicated the discover/invoke/parse block, and `directions.py` imported `_extract_text` from `weather.py` — a private cross-import between sibling modules, a genuine code smell. Consolidating fixed the memory bug *and* the smell in one change.

> **Great story to tell:** *"The refactor that fixed a production OOM also deleted the worst import in the codebase. That's usually how it goes — the memory bug and the smell had the same root cause, which was that nobody owned 'call one MCP tool'. Once something owned it, the semaphore had an obvious home."*

---

## 4. Patterns deliberately NOT used

Being able to justify an *absence* is a stronger signal than naming patterns you used.

| Pattern | Why not |
|---|---|
| **Service layer for CRUD** | `create_trip` is: call repo, create conversation, commit, return. A `TripService` wrapping that adds a file and a hop for zero logic. `pdf.py` *is* in `services/` — because it has real logic (rendering) and no data access. Services exist where there's something to put in them. |
| **DI container** | FastAPI's `Depends` is dependency injection. `SessionDep` and `CurrentUser` are injected type aliases. A container would duplicate the framework. |
| **Unit of Work** | `AsyncSession` is one. `get_session` yields one per request; repositories share it; the endpoint commits. Wrapping it adds a name, not a capability. |
| **Generic `BaseRepository[T]`** | Would force an ownership-free `get_by_id` into existence. Actively harmful here. |
| **Provider abstraction over OpenAI** | `CLAUDE.md`: "This is an OpenAI project." One provider, one implementation. `core/llm.py::parse_structured` is already the single seam if that changes. |
| **Event bus / domain events** | One process, one flow. A bus buys decoupling nobody needs and costs traceability everyone does. |
| **CQRS** | Reads and writes have the same shape and volume. |

> **Interview line:** *"I can point at the second caller for every abstraction in this codebase. Where I can't, I didn't build it. The service layer is the clearest example — `services/pdf.py` exists because rendering is real logic, and there's no `TripService` because trip creation is four lines of orchestration that would only get harder to read behind another hop."*

---

## 5. Key Class Contracts

### 5.1 `ConversationState`

```python
class ConversationState(TypedDict, total=False):
    messages: Annotated[list[AnyMessage], add_messages]
    route: str
    trip_request: TripRequest | None
    day_skeletons: list[DaySkeleton] | None
    research: ResearchBundle | None
    itinerary: Itinerary | None
    validation: ValidationReport | None
    refinement_count: int
```

**`TypedDict`, not a Pydantic model** — LangGraph's state must be dict-like for its update-merging. `total=False` means every key is optional, which is required because state fills in progressively.

**`Annotated[..., add_messages]` is the important line.** LangGraph merges each node's returned partial update into state. Default behaviour is *replace*. `add_messages` is a **reducer** that *appends* instead, deduplicating by message id. Without it, every node returning `messages` would wipe the conversation history.

So there are two update semantics in one state object:
- `messages` → append (reducer)
- everything else → replace (default)

That is exactly right: the transcript accumulates; the current itinerary supersedes.

**Structured state, not a message soup.** Many agent frameworks thread everything as chat messages, forcing each node to re-parse prose. Here `trip_request` is a typed `TripRequest`. The Planner receives a validated object, not a paragraph to interpret.

### 5.2 `parse_structured` — the single LLM boundary

```python
# app/core/llm.py (conceptual shape)
async def parse_structured(model: str, messages: list[dict], schema: type[T]) -> T | None
```

Every LLM call in the system goes through this one function. That makes it the single place to add: retries, timeouts, token accounting, cost logging, semantic caching, or a provider swap.

**Returning `None` rather than raising** is the deliberate contract. Each caller decides its own fallback:

| Node | Fallback on `None` |
|---|---|
| `conversation_manager` | `RouteDecision(route=CLARIFY, message="Could you tell me more about your trip?")` — asks the user rather than guessing |
| `synthesizer` | `Itinerary(destination=trip.destination or "TBD")` — empty but valid; the validator then flags `empty_itinerary` |
| `refiner` | Returns the **original** itinerary unchanged — a failed refinement must never destroy a working plan |

The refiner's fallback is the one to highlight. `result or itinerary` (line 42) means a failed LLM call is a no-op, not data loss.

### 5.3 The node contract

Every node is `async def node(state: ConversationState) -> dict[str, Any]`.

Three invariants, all load-bearing:

1. **Return a partial update, never mutate state.** Enables checkpointing and time travel.
2. **Guard on missing prerequisites.** `synthesizer` returns `{}` if `trip_request` is None. A node that can't do its job does nothing rather than crashing the graph.
3. **Isolate the LLM call in a private `_`-prefixed function.** `_route`, `_extract`, `_plan`, `_synthesize`, `_refine`. This is the mocking seam — tests patch one function and exercise the whole node without network or API keys.

> **That third invariant is a testability decision made at design time, and it's worth saying so.** The 102-test suite runs with no OpenAI key and no network. That is only possible because every node was written with a single, deliberate, mockable boundary.

### 5.4 The MCP server contract

Four files, always:

| File | Role |
|---|---|
| `schemas.py` | Pydantic contract — what the tool returns |
| `<provider>.py` | Adapter — external API → contract, defensive parsing |
| `server.py` | FastMCP tool definitions (`@mcp.tool`) |
| `__main__.py` | stdio entrypoint so `python -m mcp_servers.<name>` works |

Two independently valuable test seams: the adapter is tested against fixture JSON (no network), and the tool is tested in-memory against the FastMCP server (no subprocess).

---

## 6. Sequence: one full planning turn

```mermaid
sequenceDiagram
    autonumber
    participant WS as chat.py
    participant G as LangGraph
    participant CM as conversation_manager
    participant IN as intake
    participant PL as planner
    participant RS as researcher
    participant Pool as MCP pool
    participant SY as synthesizer
    participant VA as validator
    participant RF as refiner

    WS->>G: astream({messages:[system?, user]})
    G->>CM: state
    CM->>CM: _route() → gpt-4o-mini
    CM-->>G: {route:"plan", refinement_count:0}
    G-->>WS: route_decision

    G->>IN: state
    IN->>IN: _extract() → gpt-4o-mini → IntakeExtraction
    IN-->>G: {trip_request: TripRequest}
    G-->>WS: agent_update intake

    G->>PL: state
    PL->>PL: _plan() → gpt-4o → DaySkeletonPlan
    PL-->>G: {day_skeletons: [...]}
    G-->>WS: agent_update planner (n days)

    G->>RS: state
    RS->>Pool: gather(weather, places×5, hotels, directions)
    Note over Pool: semaphore caps at 2 in flight
    Pool-->>RS: results (failures → None)
    RS-->>G: {research: ResearchBundle}
    G-->>WS: agent_update researcher

    G->>SY: state
    SY->>SY: _synthesize() → gpt-4o → Itinerary
    SY->>SY: _attach_weather()   ← overwrites LLM
    SY->>SY: _attach_grounding()  ← overwrites LLM
    SY-->>G: {itinerary}
    G-->>WS: partial_itinerary

    G->>VA: state
    VA->>VA: validate() — 6 rules, no LLM
    VA-->>G: {validation: ValidationReport}
    G-->>WS: validation_report

    alt invalid AND refinement_count < 2
        G->>RF: state
        RF->>RF: _refine() → gpt-4o
        RF->>RF: _carry_facts(old, new)  ← preserves grounding
        RF-->>G: {itinerary, refinement_count+1}
        G-->>WS: partial_itinerary (refiner)
        G->>VA: revalidate
    end

    WS->>WS: _plan_summary if no chat text
    WS-->>WS: complete + _persist_turn
```

**The two `_attach_*` calls after `_synthesize` are the design in miniature.** The LLM produces the itinerary; then code *overwrites* its factual fields. `_carry_facts` in the Refiner does the same job across a revision — a refined plan cannot drop or invent the travel leg, hotels, origin, or per-day weather, because those get copied forward from the previous itinerary regardless of what the model returned.

---

## 7. Common Mistakes

| Mistake | Consequence |
|---|---|
| Adding a field to the Itinerary without updating the Zod mirror | Runtime Zod parse failure. Loud in dev — which is the point. |
| Returning full state from a node instead of a partial | Clobbers concurrent updates; breaks checkpoint diffing |
| Forgetting `Annotated[..., add_messages]` on a list field | Silent history loss on every node |
| Calling `get_tools()` with no server name | Spawns **all four** MCP servers. This was the OOM. |
| Adding a repository method without an ownership predicate | Cross-user data leak |
| Putting the LLM call inline in the node body | Node becomes untestable without network |
| Letting `check_budget` trust `total_cost_inr` | The checker would depend on the thing being checked |
| Mutating state in a node | Breaks LangGraph's update model |

---

## 8. Interview Questions

### Q: "What design patterns did you use?"

**Beginner:** "Repository for data access, Chain of Responsibility for validation, Strategy for the checkpointer, Singleton for shared clients, Adapter for external APIs, Facade over MCP calls."

**Intermediate:** Add *why each earns its place* — the repository is where the ownership invariant lives; the validator chain aggregates rather than short-circuits so the refiner gets every issue at once.

**Advanced (say this):**
> "Six patterns, and I'd rather talk about the ones I left out. There's no service layer for CRUD because trip creation is four lines of orchestration and a `TripService` would add a hop with nothing in it — but `services/pdf.py` exists, because rendering is real logic. There's no generic `BaseRepository` because a generic `get_by_id` is a method with no ownership check, and its existence is exactly the vulnerability the repository layer is there to prevent. There's no DI container because FastAPI's `Depends` already is one. The rule from my project guidelines is 'no abstraction until the second use case', and I can point at the second caller for every one that's there."

**What they're evaluating:** whether you apply patterns or cargo-cult them. Naming ten patterns scores *lower* than naming six and justifying three omissions.

**Common mistakes:** claiming patterns you didn't use; describing the textbook version when your implementation differs (the validator chain does *not* short-circuit — say so).

**Follow-ups:**
- "Isn't Repository redundant over an ORM?" → §3.1
- "Why aggregate instead of short-circuit?" → the Refiner needs all issues in one pass; with a cap of 2 you'd never converge otherwise
- "How would you add a validation rule?" → write the function, append to `RULES`, add a test. Live demo material.

### Q: "How would you add a new MCP tool server?"
> "Four files, mechanically: `schemas.py` for the return contract, an adapter that maps the external API into it with defensive parsing, `server.py` with the FastMCP tool definition, and `__main__.py` for the stdio entrypoint. Then register it in `app/mcp/config.py` with its `python -m` command and **only** the secrets it needs — the stdio transport sanitizes the environment, so every key is passed explicitly, which turned a constraint into least-privilege by accident. Then a typed helper in `app/mcp/` that calls `call_tool(server, tool, args)`. Two tests: the adapter against fixture JSON, and the tool in-memory against the FastMCP server. Roughly an hour, and I'd know within it whether the API's shape fights the contract."

### Q: "Why is the itinerary schema so central?"
> "Because it's consumed seven ways: it's the response format for GPT-4o's structured output, the WebSocket wire format, the JSONB column shape, the PDF renderer's input, the validator's input, part of the REST response, and — mirrored — the frontend's Zod schema. Defining it twice means they drift, and drift between 'what the LLM produces' and 'what the validator checks' is a silent correctness bug. So one file owns it and everything imports from there. When I added hotels and the travel leg, it was one schema edit and five automatic propagations."

### Q: "Walk me through adding a new validation rule."
> "Say I want 'no day should start before 07:00'. Write a pure function taking `(Itinerary, TripRequest | None)` returning `list[ValidationIssue]`, decide severity — that's a warning, not an infeasibility — append it to `RULES`, and write a test. Nothing else changes: it's picked up by `validate()`, it flows into the `validation_report` WebSocket event, the frontend renders it from the generic issue list, and the Refiner sees it in the issues payload and tries to fix it. The extensibility is real, which is why the two deferred rules are sitting as TODOs — they're blocked on per-block coordinates in the schema, not on the rule chain."

---

## References
- Architecture context: [`02-System-Architecture.md`](./02-System-Architecture.md)
- Line-by-line code: [`16-Code-Walkthrough.md`](./16-Code-Walkthrough.md)
- Why each decision: [`15-Design-Decisions.md`](./15-Design-Decisions.md)
- Backend layers: [`05-Backend-Architecture.md`](./05-Backend-Architecture.md)
