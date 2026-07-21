# 11 — Testing

> 102 backend tests, green, running with **no API keys and no network**. That last property is a design achievement, not an accident — and it's the interesting thing to talk about.

---

## Executive Summary

The backend has **102 tests** across unit, integration, and contract levels, plus mypy `strict` and ruff in CI. They run with **no OpenAI key, no Google key, and no network access**, because every LLM and tool boundary was deliberately designed as a single mockable function.

Database tests are **genuine integration tests against real Postgres** with a fresh schema per test — not SQLite, not mocks.

**The honest gaps:** no E2E tests, no LLM output evals, no load tests, no coverage measurement, and the Docker image is never built in CI.

---

## 1. The Test Suite

```
tests/
├── conftest.py                    # THE fixtures
├── test_health.py                 # smoke
├── test_config.py                 # settings, URL coercion (4)
├── test_security.py               # bcrypt + JWT, pure unit
├── test_auth.py                   # register/login/me, integration (5)
├── test_google_auth.py            # OAuth, verifier mocked (3)
├── test_trips.py                  # CRUD + ownership, integration (6+)
├── test_validation.py             # the rule chain (11)
├── test_graph.py                  # routing + loop
├── test_intake.py  test_planner.py  test_synthesizer.py
├── test_refiner.py  test_researcher.py  test_conversation_manager.py
├── test_streaming.py              # node updates → WS events
├── test_chat_ws.py                # WebSocket integration
├── test_chat_ws_auth.py           # the 4401 gate (5+1)
├── test_chat_persistence.py       # turn persistence (2)
├── test_pdf.py                    # PDF rendering (4)
├── test_mcp_pool.py               # pool spawns servers, discovers tools
└── mcp/
    ├── test_openweather.py  test_weather_server.py
    ├── test_google_places.py  test_places_server.py
    ├── test_google_directions.py  test_directions_server.py
    └── test_frankfurter.py  test_currency_server.py
```

### The testing pyramid, as actually built

```
        /\
       /E2E\          ❌ NONE — honest gap
      /------\
     /  API   \       ✅ ~20 — real Postgres, real HTTP
    /----------\
   / Contract   \     ✅ ~8 — in-memory MCP tool contracts
  /--------------\
 /      Unit      \   ✅ ~70 — validation, security, adapters, streaming
/------------------\
```

**Heavier at the integration layer than a classic pyramid**, and that's deliberate:

> *"The API tests run against real Postgres with a fresh schema per test, not SQLite and not mocks. That's slower, but the alternative doesn't test what I need it to. My ownership enforcement lives in SQL predicates, my constraints are CHECK constraints, and my itinerary is a JSONB column. SQLite has no JSONB and different constraint semantics — a test suite that passes on SQLite tells me almost nothing about whether my actual security boundary works. If the thing you're testing is a database behaviour, you have to test it against that database."*

---

## 2. The Mocking Seam — the design achievement

### Every node isolates its LLM call

```python
async def _route(messages, *, has_itinerary: bool) -> RouteDecision:   # ← the seam
    ...await parse_structured(...)

async def conversation_manager(state) -> dict[str, Any]:               # ← the logic
    decision = await _route(...)
    ...
```

This split exists **for testability**, decided at design time. The node's logic — building the update dict, resetting the counter, appending a message — is fully exercised while `_route` is a stub.

| Node | Seam |
|---|---|
| conversation_manager | `_route` |
| intake | `_extract` |
| planner | `_plan` |
| synthesizer | `_synthesize` |
| refiner | `_refine` |
| researcher | `fetch_forecast`, `search_places`, `_gather_hotels`, `_travel_leg` |

### The `mock_agent_llms` fixture

```python
@pytest.fixture
def mock_agent_llms(monkeypatch) -> Callable[[], Itinerary]:
    """Stub every LLM/tool boundary so the graph runs with no key/network."""
    async def _route(messages, *, has_itinerary: bool) -> RouteDecision:
        return RouteDecision(route=Route.REFINE if has_itinerary else Route.PLAN)
    async def _extract(messages) -> IntakeExtraction:
        return IntakeExtraction(destination="Kerala", duration_days=1, budget_inr=20000)
    ...
    monkeypatch.setattr(_cm, "_route", _route)
    monkeypatch.setattr(_intake, "_extract", _extract)
    monkeypatch.setattr(_planner, "_plan", _plan)
    monkeypatch.setattr(_researcher, "fetch_forecast", _fetch)
    monkeypatch.setattr(_researcher, "search_places", _search)
    monkeypatch.setattr(_researcher, "_gather_hotels", _hotels)
    monkeypatch.setattr(_researcher, "_travel_leg", _leg)
    monkeypatch.setattr(_synth, "_synthesize", _synthesize)
    monkeypatch.setattr(_refiner, "_refine", _refine)
    return valid_itinerary
```

**One fixture makes the entire seven-node graph runnable offline.** A test using it exercises real routing logic, real state merging, real validation, and the real refine loop — with only the network boundaries stubbed.

**Note `_route`'s stub is stateful-ish:** `Route.REFINE if has_itinerary else Route.PLAN`. It mirrors the real routing decision, so a two-turn test naturally plans then refines.

### The `importlib` subtlety — a genuinely good detail

```python
# Node functions are re-exported on the package, shadowing their submodules —
# fetch the real modules to monkeypatch the LLM/tool boundaries.
_cm = importlib.import_module("app.agents.nodes.conversation_manager")
```

`app/agents/nodes/__init__.py` does `from .conversation_manager import conversation_manager`, which binds the **function** to the name `app.agents.nodes.conversation_manager` — shadowing the module of the same name. `monkeypatch.setattr` on the shadowed attribute would patch the wrong object.

> *"This is the kind of thing that costs an hour of confusion. The package re-exports each node function under the same name as its module, so the attribute lookup gives you the function, not the module — and patching an attribute on a function does nothing useful. `importlib.import_module` fetches the actual module object. It's three lines with a comment explaining why, which is exactly what that code needs, because the next person to read it will otherwise assume it's redundant and delete it."*

---

## 3. Database Testing

```python
@pytest_asyncio.fixture
async def db_sessionmaker() -> AsyncIterator[async_sessionmaker]:
    """Fresh schema per test against the test database."""
    engine = create_async_engine(TEST_DATABASE_URL)
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
        await conn.run_sync(Base.metadata.create_all)
    yield async_sessionmaker(engine, expire_on_commit=False)
    await engine.dispose()
```

**Drop and recreate the entire schema per test.** Slower than a transaction rollback, but absolutely deterministic — no leakage, no ordering dependencies, no "passes alone, fails in the suite."

> **Discuss the trade-off:** *"Drop-and-create per test is the slow option. The faster pattern is to wrap each test in a transaction and roll it back, which is dramatically quicker. I chose drop-and-create because it's bulletproof — there's no possibility of state leaking between tests and no ordering dependency. At 102 tests the runtime is acceptable. At 1000 it wouldn't be, and I'd move to transactional rollback, accepting the caveat that it can't test code which commits its own transactions."*

**Dependency override for the app:**

```python
@pytest_asyncio.fixture
async def client(db_sessionmaker) -> AsyncIterator[AsyncClient]:
    async def _get_session():
        async with db_sessionmaker() as session:
            yield session
    app.dependency_overrides[get_session] = _get_session
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as ac:
        yield ac
    app.dependency_overrides.clear()
```

**`ASGITransport`** calls the app in-process — no server, no socket, no port. Full HTTP semantics (routing, middleware, dependencies, status codes, serialization) at unit-test speed.

**`app.dependency_overrides.clear()`** in teardown. Forgetting this leaks the override into every subsequent test — a classic and confusing source of failures.

### The auth helper

```python
async def register_and_auth(client, email: str) -> dict[str, str]:
    await client.post("/api/v1/auth/register", json={"email": email, "password": "password123"})
    resp = await client.post("/api/v1/auth/login", json={"email": email, "password": "password123"})
    return {"Authorization": f"Bearer {resp.json()['access_token']}"}
```

Real registration, real bcrypt, real JWT issuance. **Not a fake token.** So the tests exercise the actual auth path every time, and a second user is one call away — which is what makes ownership tests trivial to write.

---

## 4. What Each Test Layer Proves

### Unit — `test_validation.py` (11 tests)

The most valuable unit tests in the project, because the validator is the correctness guarantee.

Coverage: each rule in isolation; severity classification; the budget buffer boundary; malformed times (`parse_hhmm` returning `None`); empty itineraries; the aggregate `is_valid` logic.

> *"Eleven exhaustive tests on six rules means I know precisely what my validator does. That's the argument for deterministic validation over LLM-as-judge in one sentence — nobody can write eleven tests pinning the behaviour of a prompt."*

### Unit — `test_security.py`

Pure functions, no fixtures needed, because `core/security.py` has no framework or database dependency. Covers hash-then-verify round trips, wrong-password rejection, malformed-hash handling, token round trips, and invalid-token rejection.

### Unit — `test_streaming.py`

`node_events(node, update) -> list[dict]` is pure, so the entire WebSocket event protocol is testable without a socket. This is the payoff for keeping the translation layer separate from the transport.

### Contract — `tests/mcp/`

**Two seams per MCP server:**

1. **Adapter tests** (`test_openweather.py`) — fixture JSON in, contract object out. Covers parsing, aggregation (OpenWeather's 3-hourly readings → daily min/max), missing keys, and malformed payloads. No network.
2. **Tool contract tests** (`test_weather_server.py`) — call the tool **in-memory** against the FastMCP server. Verifies the tool exists, its signature, and its return shape. No subprocess.

> *"Two seams because they fail differently. The adapter breaks when the external API changes its response shape. The tool contract breaks when I change the tool's signature and forget a caller. Testing them separately means a failure tells me which one happened."*

### Integration — `test_mcp_pool.py`

The one test that **actually spawns subprocesses**, verifying the pool starts servers and discovers all four tools. Slow, but it's the only test proving the stdio transport, the `python -m` entrypoints, and the registry configuration work together.

**This is the test that would have caught the missing-`mcp_servers/`-in-Docker bug — if it ran inside the image.** It doesn't, because CI never builds the image. That's the gap.

### Integration — `test_trips.py`

CRUD, plus the security-critical ones:

- **Ownership**: user A creates a trip, user B gets 404 (not 403, not 200)
- **Auth required**: no token → 401
- **Full purge**: `test_delete_purges_all_trip_data` asserts the trip, conversation, and message rows are all gone

> *"The ownership test is the most important integration test in the suite. It's the one that would catch the highest-severity bug I could plausibly ship — cross-user data access. And it's cheap to write because `register_and_auth` makes a second user one line."*

### Integration — `test_chat_ws_auth.py`

Five focused cases on the 4401 gate: owner OK, missing token, empty token, bad token, non-UUID trip, non-owner. Plus a `TestClient` rejection test.

Streaming tests bypass auth via a `_authorize` monkeypatch fixture, so they can focus on the streaming protocol without re-testing the gate.

> *"Separating the auth gate tests from the streaming tests means each failure is unambiguous. If the gate breaks, five tests fail and none of the streaming ones do. Mixing them would mean an auth regression looks like a streaming regression."*

### Integration — `test_chat_persistence.py`

Two tests: a happy path writing messages and the itinerary to the test database, and an unknown-thread no-op. The second one exists because `_persist_turn`'s guards are load-bearing — they're what let the WebSocket tests use ad-hoc thread IDs without a database.

---

## 5. Type Checking as Testing

```toml
[tool.mypy]
python_version = "3.11"
strict = true
plugins = ["pydantic.mypy"]
```

**`strict = true`** enables: no implicit `Any`, no untyped defs, no untyped calls, strict optional, no implicit re-export, warn on unreachable code and unused ignores.

> *"mypy strict catches an entire class of bug that tests can't practically reach — every `None` path, every wrong-type argument, every unhandled union branch, across every code path including the ones no test exercises. It's not a substitute for tests, but the coverage characteristics are complementary: tests verify behaviour on paths you thought of, types verify consistency on all paths.*
>
> *It also had a design effect. `parse_structured` returns `T | None`, so mypy *forces* every caller to handle the None case. That's why every node has an explicit fallback — the type checker wouldn't let me forget. A type system that makes the safe thing mandatory is doing more than checking types."*

That last observation — types shaping design, not just catching bugs — is a strong point.

**`plugins = ["pydantic.mypy"]`** teaches mypy about Pydantic's generated `__init__` signatures, so model construction is type-checked too.

**Ruff** with `select = ["E", "F", "I", "UP", "B"]`: pycodestyle, pyflakes, import sorting, pyupgrade (modern syntax), and flake8-bugbear (likely-bug patterns — mutable default arguments, and so on).

---

## 6. What's NOT Tested

Say all of these before being asked.

| Gap | Impact | What I'd do |
|---|---|---|
| **E2E** | No test covers the browser flow | Playwright: register → create trip → chat → itinerary → PDF. One happy path is worth a lot. |
| **LLM output quality** | Prompt changes are untested | Golden set + first-pass validation rate (§09 §7) |
| **The Docker image** | Never built in CI — **shipped broken once** | `docker build` + run + smoke test in CI |
| **Load / concurrency** | Never load-tested | `locust` or `k6`; concurrent planning turns is the real question |
| **Coverage measurement** | Unknown | `pytest-cov` — but as a signal, not a target |
| **Frontend unit tests** | None; only tsc + lint + build | Vitest for `lib/` — `api.ts` and the store reducer are pure and easy |
| **Migration testing** | Never tested against realistic data | Run migrations against a seeded database in CI |
| **Dependency vulnerabilities** | Unmonitored | `pip-audit`, `pnpm audit`, Dependabot |

> **On coverage specifically:** *"I don't measure coverage, and I have mixed feelings about adding it as a gate. Coverage measures execution, not verification — a test that calls a function and asserts nothing shows as covered. I'd add `pytest-cov` for the diagnostic value of finding *uncovered* code, which is genuinely useful, but I wouldn't set a percentage target, because targets get gamed with assertion-free tests. The question 'is this tested' is better answered by 'what would break if I deleted this test' than by a number."*

**On E2E, the honest framing:** *"No E2E tests, and the reason is that the backend integration tests cover the contract the frontend consumes — every endpoint, the ownership rules, the WebSocket protocol. That covers the risk of the *backend* breaking. What it doesn't cover is the frontend breaking against a working backend, and I verified those flows manually instead. Manual verification doesn't regress-protect, so one Playwright happy path would be a real improvement — and it's genuinely the highest-value single test I could add."*

---

## 7. Testing Philosophy

### What I test, and what I don't

| Test | Don't test |
|---|---|
| Business rules (validation) | Framework behaviour (FastAPI routing) |
| Security boundaries (ownership, auth) | Library behaviour (bcrypt's correctness) |
| Contracts (API shapes, MCP tools) | Getters and setters |
| Failure paths (bad tokens, dead tools) | The LLM's output quality — *can't*, deterministically |
| State transitions (the graph, the loop) | Pydantic's own validation |

### Mocking at boundaries, not internals

Mocks are at **network boundaries only** — LLM calls, MCP tool calls, the Google token verifier. Never internal function calls between my own modules.

> *"Mocking internals couples tests to implementation, so a refactor breaks tests even when behaviour is unchanged — which trains people to distrust the suite. Mocking at network boundaries means my tests exercise all of *my* code and none of the network. That's why the graph tests run the real router, the real state merging, the real validator, and the real refine loop, with only the four external calls stubbed."*

### Tests as documentation

`test_validation.py` is the readable specification of what makes an itinerary feasible. `test_chat_ws_auth.py` is the specification of the connection contract. That's a real, underrated benefit — and it's why test names read as sentences: `test_delete_purges_all_trip_data`, `test_persist_turn_skips_empty_assistant`, `test_search_hotels_uses_lodging_type`.

### Tests written *because of* bugs

Several tests exist because something broke first — the strongest kind:

| Test | The bug it prevents |
|---|---|
| `test_persist_turn_skips_empty_assistant` | Empty assistant rows rendering as blank chat bubbles |
| `test_plan_summary_uses_itinerary_facts` | The acknowledgment inventing a day count |
| `test_synthesizer_attaches_weather_from_research` | The LLM's weather surviving the overwrite |
| `test_delete_purges_all_trip_data` | Delete silently leaving conversation data |
| 4 tests in `test_config.py` | The URL coercion silently breaking one of two drivers |

> *"A test written after a bug is worth more than one written before, because you know it catches something real — it failed once. When I fix a bug, writing the test that would have caught it is how the fix becomes permanent instead of temporary."*

---

## 8. Common Mistakes

| Mistake | Consequence |
|---|---|
| SQLite for tests, Postgres in prod | JSONB, CHECK semantics, and constraint behaviour differ — tests prove nothing |
| Forgetting `dependency_overrides.clear()` | Overrides leak into every later test |
| Mocking internal functions | Refactors break tests without behaviour changing |
| Testing the framework | Slow tests, zero information |
| Coverage as a target | Assertion-free tests that look green |
| Shared mutable fixture state | Order-dependent failures |
| No test for the failure path | The error handler is the least-tested and most-important code |
| Only mocking the happy path | Never exercising the fallbacks |

---

## 9. Interview Questions

### Q: "How do you test an AI system?"

**This is the differentiating question. Answer in layers:**

> "Three separate problems, and conflating them is the mistake.
>
> **First, the plumbing.** Every node isolates its LLM call in a single private function — `_route`, `_extract`, `_synthesize`. One fixture patches all of them, so the entire seven-node graph runs with no API key and no network. Those tests exercise real routing, real state merging, real validation, and the real refine loop. That's most of my 102 tests, and it proves the system *works* — just not that the model is good.
>
> **Second, the deterministic parts.** The validator has no LLM, so it's testable like any pure function — 11 exhaustive tests. That's the argument for deterministic validation stated as a testing fact: I know exactly what my feasibility check does, and nobody can say that about a prompt.
>
> **Third, output quality — and I haven't built this.** It needs evals: a golden set of 20 to 30 representative requests run against the real pipeline. The clever part is that I already have a free automatic metric: what fraction pass validation on the *first* attempt, before any refinement? That's a strong proxy for synthesis quality and it costs nothing, because the validator already exists. Beyond that, cost and latency per run, and LLM-as-judge for subjective dimensions — treated as a noisy regression signal, not as ground truth.
>
> Right now, changing a prompt is an untested change. That's the biggest gap in the AI system."

### Q: "Why real Postgres instead of SQLite?"
> "Because the things I need to test are Postgres behaviours. Ownership is enforced by SQL predicates, my constraints are CHECK constraints, and the itinerary is a JSONB column. SQLite has no JSONB and different constraint semantics — a green SQLite suite would tell me almost nothing about whether my actual security boundary works. Tests should run against the database you deploy against, or they're testing a different system."

### Q: "What's your test coverage?"
> "I don't measure it, deliberately — and I'd rather explain that than quote a number I'd be guessing at. Coverage measures execution, not verification; a test that calls a function and asserts nothing counts as covered. I'd add `pytest-cov` for the diagnostic value of finding *uncovered* code, which is genuinely useful, but I wouldn't set a percentage gate, because gates get met with assertion-free tests.
>
> What I can tell you concretely: every business rule is tested, every security boundary is tested, every failure path in the agent pipeline has a test for its fallback, and mypy strict covers type consistency on every path including ones no test reaches."

### Q: "What would you add first?"
> "One Playwright E2E happy path — register, create a trip, run a planning turn, see the itinerary, download the PDF. It's the single highest-value test missing, because it's the only one that would catch a frontend regression against a working backend, and I currently verify that manually.
>
> Second, `docker build` plus a container smoke test in CI. My image once shipped without the `mcp_servers` directory while CI was completely green, because CI never built the image. Every tool server would have failed to spawn and the agents would have silently degraded to ungrounded output — no crash, just quietly worse answers. That's the failure mode my whole architecture exists to prevent, and it was hiding in my build config."

### Q: "How do you test the WebSocket?"
> "`TestClient.websocket_connect` for the integration tests, with `_authorize` monkeypatched in a fixture so streaming tests don't re-test the auth gate. The gate itself gets five focused tests — owner OK, missing token, empty token, bad token, non-UUID trip, non-owner — so an auth regression fails those five and nothing else.
>
> The event protocol itself is tested separately and more cheaply, because `node_events` is a pure function mapping a node update to a list of events. No socket needed. Keeping the translation layer separate from the transport is what makes that possible — it was a design decision that paid off in testing."

---

## References
- Fixtures: `backend/tests/conftest.py`
- Validator tests: `backend/tests/test_validation.py`
- CI: `.github/workflows/backend-ci.yml`, `frontend-ci.yml`
- Evals plan: [`09-AI-System.md`](./09-AI-System.md) §7
