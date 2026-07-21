# 09 — AI System

> **The file that differentiates you.** Everyone has CRUD. Almost nobody can explain how they made an LLM safe to depend on in production. This is your strongest material — know it cold.

---

## Executive Summary

TripPilot's AI system is a **LangGraph state machine of seven nodes**, of which **two use no LLM at all**. That ratio is the design.

The governing principle, from `CLAUDE.md`:

> **"Feasibility is deterministic. Never trust the LLM for facts."**

Concretely, this means three enforced layers:

1. **Constrain the shape** — every LLM call uses OpenAI structured outputs against a Pydantic model. Malformed output is impossible.
2. **Verify with code** — feasibility is six plain Python functions, not an LLM judging its own work.
3. **Overwrite the facts** — weather, hotels, travel legs, and origin are attached from MCP tool output *after* synthesis, overwriting whatever the model produced.

Layer 3 is the one to lead with. The Synthesizer's prompt *asks* the model to leave `weather` null — and then `_attach_weather` overwrites it regardless. **A prompt is a request; code is a guarantee.**

---

## 1. The Graph

```mermaid
stateDiagram-v2
    [*] --> conversation_manager
    conversation_manager --> intake: route=plan
    conversation_manager --> refiner: route=refine
    conversation_manager --> [*]: chit_chat / clarify

    intake --> planner
    planner --> researcher
    researcher --> synthesizer
    synthesizer --> validator

    validator --> refiner: invalid AND count < 2
    validator --> [*]: valid OR count >= 2
    refiner --> validator
```

### Why a graph and not a loop or a chain

| Approach | Why not |
|---|---|
| **Single mega-prompt** | One call doing routing, extraction, planning, research, and validation. Untestable, unobservable, no place to insert tool calls or deterministic checks. |
| **Sequential chain** (LangChain LCEL) | Chains are DAGs. **The validator→refiner→validator cycle is not a DAG.** Cycles are the entire point. |
| **ReAct agent loop** | The model decides each next step. Non-deterministic control flow, unbounded iteration, and unpredictable cost — for a workflow whose steps are known in advance. |
| **LangGraph** ✅ | Explicit nodes, explicit edges, **cycles**, typed state, and checkpointing for free. |

> **The interview answer:** *"The pipeline needs a cycle — validate, and if it's infeasible, refine and validate again. That's not expressible as a chain, because chains are DAGs. I also wanted the control flow to be *mine*, not the model's. A ReAct agent decides its own next step, which means non-deterministic flow and unbounded cost for a workflow where I already know the steps. LangGraph gives explicit edges, a typed state object, cycles, and checkpointing — and the checkpointing turned out to matter more than I expected, because it's what lets a conversation survive a free-tier spindown."*

### The state object

```python
class ConversationState(TypedDict, total=False):
    messages: Annotated[list[AnyMessage], add_messages]   # APPEND
    route: str                                            # replace
    trip_request: TripRequest | None                      # replace
    day_skeletons: list[DaySkeleton] | None               # replace
    research: ResearchBundle | None                       # replace
    itinerary: Itinerary | None                           # replace
    validation: ValidationReport | None                   # replace
    refinement_count: int                                 # replace
```

**Two update semantics in one object.** `messages` uses the `add_messages` reducer, so node updates *append* and deduplicate by ID. Everything else *replaces*. That's exactly right: the transcript accumulates, the current itinerary supersedes.

Forget the `Annotated` reducer and every node returning `messages` wipes the history. It's a one-word bug with total data loss.

**Structured state, not message soup.** Many agent frameworks thread everything as chat messages, forcing each node to re-parse prose. Here `trip_request` is a validated `TripRequest`. The Planner receives an object, not a paragraph to interpret.

---

## 2. The Seven Nodes

### 2.1 Conversation Manager — the router (`gpt-4o-mini`)

```python
class RouteDecision(BaseModel):
    route: Route                  # StrEnum: chit_chat|clarify|plan|refine
    message: str | None = None

async def conversation_manager(state) -> dict[str, Any]:
    decision = await _route(state.get("messages", []),
                            has_itinerary=state.get("itinerary") is not None)
    update = {"route": decision.route.value, "refinement_count": 0}
    if decision.message:
        update["messages"] = [{"role": "assistant", "content": decision.message}]
    return update
```

**Four things to say about this node:**

1. **The route is a `StrEnum`, so the model must pick from a closed set.** Structured outputs make the enum a hard constraint — the model *cannot* return "maybe_plan". Invalid routes aren't handled because they're unrepresentable.

2. **`has_itinerary` is passed into the prompt.** The same user message means different things depending on state: "make it cheaper" is a `plan` request with no itinerary and a `refine` with one. Injecting that state is what makes routing correct.

3. **The LLM decides; code dispatches.** `_route_after_manager` is a plain function reading `state["route"]`. The model chooses a *label*; a `if/elif` chooses the *path*. This is the pattern for every LLM-driven branch — never let the model choose a code path directly.

4. **`refinement_count: 0` resets here, on every turn.** So the cap is 2 *per turn*, not per conversation. Reset it in the wrong place and either a long conversation exhausts its refinement budget permanently, or the loop never terminates.

**The fallback** when the LLM fails:
```python
return result or RouteDecision(route=Route.CLARIFY,
                               message="Could you tell me more about your trip?")
```
Falling back to `clarify` and asking the user is right: it degrades to a conversation rather than launching an expensive pipeline on an unparsed request.

### 2.2 Intake — extraction (`gpt-4o-mini`)

Converts natural language to a validated `TripRequest`: destination, origin, transport mode, duration, budget, party size, interests.

**Why `gpt-4o-mini`:** extraction is a comparatively easy task with a rigid output schema. Using `gpt-4o` here would cost roughly 15× more for output that's essentially identical. Model selection per task is the primary cost lever (§8).

**The form-context merge.** On the first turn of a fresh thread, `chat.py` injects a system message with the details the user already typed into the create-trip form. Intake merges it with their text rather than re-asking. Live result: a user typing only "Let's plan my trip." got a correct 4-day Goa itinerary with zero clarifying questions.

### 2.3 Planner — day skeletons (`gpt-4o`)

Produces `list[DaySkeleton]` — a theme and target areas per day. *"Day 1: tea plantations, Munnar town. Day 2: waterfalls, Pallivasal."*

**Why this node exists at all, and why it runs before research** — this is the non-obvious sequencing decision and it's worth volunteering:

> *"The Planner exists so the Researcher knows what to search for. Day themes become search queries — the Researcher builds 'tea plantations in Munnar' from the skeleton, which is a far better Places query than 'things to do in Kerala'. So the order is: plan the shape first, then research to fill it. The cost is a serial LLM call before any I/O starts. The alternative — research first, plan second — gives you generic searches and much weaker grounding."*

**Why `gpt-4o` not mini:** this requires actual geographic and cultural knowledge — knowing that Munnar and Alleppey are a sensible pairing but Munnar and Goa are not for a 4-day trip. Quality here propagates to everything downstream.

### 2.4 Researcher — **NO LLM**

```python
forecast, candidate_places, hotels, travel_leg = await asyncio.gather(
    fetch_forecast(trip.destination, days=5),
    _gather_places(trip.destination, skeletons),
    _gather_hotels(trip.destination),
    _travel_leg(trip),
)
```

**This node has no intelligence and that's the point.** It's an I/O orchestrator: fan out MCP calls, aggregate results, hand a `ResearchBundle` to the Synthesizer.

**Query construction is deterministic** (`_place_queries`): one query per day theme, de-duplicated, capped at 5. `_MAX_PLACE_QUERIES = 5` and `_RESULTS_PER_QUERY = 4` are explicit cost controls — Google Places charges per request.

**De-duplication by `place_id` or name** across queries, because "waterfalls in Munnar" and "nature in Munnar" will overlap.

**Every failure degrades silently:**
```python
results = await asyncio.gather(*tasks, return_exceptions=True)
for result in results:
    if not result or isinstance(result, BaseException):
        continue
```
`return_exceptions=True` is essential — without it, one failed search cancels its siblings and raises, sinking the whole turn.

**Fan-out shape:** 4 branches, one of which fans to 5 — up to **8 concurrent MCP calls**. This is precisely what caused the production OOM (§4).

### 2.5 Synthesizer — assembly (`gpt-4o`) + the overwrite

```python
async def synthesizer(state) -> dict[str, Any]:
    trip = state.get("trip_request")
    if trip is None:
        return {}
    research = state.get("research")
    itinerary = await _synthesize(trip, state.get("day_skeletons") or [], research)
    _attach_weather(itinerary, research)      # ← overwrite
    _attach_grounding(itinerary, trip, research)  # ← overwrite
    return {"itinerary": itinerary}
```

**The two lines after `_synthesize` are the most important lines in the AI system.**

```python
def _attach_weather(itinerary, research) -> None:
    """Overwrite each day's weather from the researched forecast (a fact), never
    the LLM."""
    forecasts = list((research.weather_by_day if research else {}).values())
    for i, day in enumerate(itinerary.days):
        f = forecasts[i] if i < len(forecasts) else None
        day.weather = Weather(...) if f else None
```

```python
def _attach_grounding(itinerary, trip, research) -> None:
    itinerary.origin = trip.origin
    leg = research.travel_leg if research else None
    itinerary.travel = TravelLeg.model_validate(leg) if leg else None
    itinerary.hotels = [HotelOption(...) for h in (research.hotels if research else [])
                        if h.get("name")]
```

> **The line to deliver in an interview:**
>
> *"The Synthesizer's prompt tells the model to leave `weather` null. Then the code overwrites it anyway. That's not redundancy — it's the whole philosophy. A prompt is a request the model can ignore, silently, in a way I'd never notice. Code is a guarantee. Weather, hotels, the travel leg, and the origin are facts that came from tools, and the model doesn't get a vote on them. It writes the *plan*; it doesn't get to write the *facts*.*
>
> *Note the third line of `_attach_weather` too: days beyond the 5-day forecast window get `None`, not a guess. 'I don't know' is a valid and honest answer, and it's better than a plausible fabrication."*

**One more detail:** `total_cost_inr` is reported by the model, but `check_budget` in the validator **ignores it** and sums the blocks independently (`validation.py:59`). Never let the thing being checked supply the number used to check it.

### 2.6 Validator — **NO LLM**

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

| Rule | Checks | Severity | Notes |
|---|---|---|---|
| `check_not_empty` | Has days | warning | An empty plan is useless but not infeasible |
| `check_day_count` | `len(days) == duration_days` | **error** | Caught a real, repeated GPT-4o failure |
| `check_budget` | Sum of blocks ≤ budget × 1.10 | **error** | +10% `BUDGET_BUFFER`; sums independently |
| `check_pacing` | ≤ 5 activities/day | warning | Taste, not feasibility |
| `check_time_ordering` | Times parse and increase | **error** | `parse_hhmm` returns `None` → `bad_time` issue, never a crash |
| `check_meals` | Keyword scan for a meal slot | warning | Deliberately crude — see below |

**Why not an LLM-as-judge?**

| | Deterministic | LLM judge |
|---|---|---|
| Cost | Free | Another API call per validation |
| Latency | Microseconds | 1–3 s |
| Reproducibility | Identical every time | Varies run to run |
| Testable | 11 unit tests | Cannot unit-test reliably |
| Hallucination | Impossible | Possible — *judging* hallucination |
| Coverage | Only rules you wrote | Open-ended |

> *"An LLM judging an LLM inherits every failure mode of the thing it's judging, and adds cost and latency. Deterministic rules are free, instant, reproducible, and testable — I have 11 tests pinning exact behaviour, which means I know what my validator does. Nobody can say that about a prompt.*
>
> *The trade-off is real: my rules only catch what I wrote. They can't catch 'this itinerary is boring'. That's a taste judgement and I'd rather the user make it — which is exactly what the refine conversation is for. Feasibility is machine-checkable; quality isn't."*

**The severity split matters.** `dense_pacing` is a warning, so a 6-activity day ships with a note. `over_budget` is an error, so it blocks. Feasibility blocks; taste informs.

**`check_meals` is deliberately crude** — a keyword scan over activity text for "breakfast", "lunch", "dinner", "eat", "food". It will false-negative on "sample the local cuisine". That's why it's a *warning*: a crude heuristic must not block shipping. Choosing severity to match confidence is a small but real piece of design.

### 2.7 Refiner — repair (`gpt-4o`)

Entered from two places: the validation loop (fix issues) or the router (user asked for a change).

```python
async def refiner(state) -> dict[str, Any]:
    count = state.get("refinement_count", 0) + 1
    itinerary = state.get("itinerary")
    if itinerary is None:
        return {"refinement_count": count}
    revised = await _refine(itinerary, state.get("validation"), state.get("messages", []))
    _carry_facts(itinerary, revised)
    return {"itinerary": revised, "refinement_count": count}
```

**`_carry_facts` is the Refiner's version of the overwrite principle:**

```python
def _carry_facts(old: Itinerary, new: Itinerary) -> None:
    new.origin = old.origin
    new.travel = old.travel
    new.hotels = old.hotels
    for i, day in enumerate(new.days):
        day.weather = old.days[i].weather if i < len(old.days) else None
```

> *"A refined plan can't drop or invent grounded facts. If the model rewrites the itinerary and quietly omits the travel leg, or hallucinates a different driving time, `_carry_facts` copies the real values forward regardless. Same principle as the Synthesizer's overwrite, applied across a revision."*

**The fallback is the best one in the system:**
```python
result = await parse_structured(...)
return result or itinerary       # ← failed refinement returns the ORIGINAL
```
A failed LLM call is a **no-op**, not data loss. The user keeps their working plan.

**The prompt gets both the issues and the user's message**, so a refinement can address a validation error and a user request in one pass.

---

## 3. Prompt Flow and Structured Outputs

### The single LLM boundary

```python
# app/core/llm.py
async def parse_structured(model: str, messages: list[dict], schema: type[T]) -> T | None
```

**Every LLM call in the entire system goes through this one function.** That makes it the single insertion point for retries, timeouts, token accounting, cost logging, semantic caching, or a provider swap.

**Returning `None` rather than raising** is the deliberate contract — each caller picks its own fallback (§2).

### Structured outputs

OpenAI's structured outputs feature takes a JSON Schema (derived from the Pydantic model) and **constrains generation** so the output must conform. This is not "ask nicely and parse" — it's a grammar constraint during decoding.

| Approach | Reliability |
|---|---|
| "Return JSON" in the prompt | Model may add prose, markdown fences, trailing commas |
| JSON mode | Valid JSON, but arbitrary shape |
| **Structured outputs** ✅ | Valid JSON **matching your schema** |

> *"This eliminates an entire category of bug. I never write JSON-repair code, never strip markdown fences, never handle a missing required field. The schema *is* the contract, and it's the same Pydantic model that defines my database column, my WebSocket payload, and my PDF input. One definition, enforced at generation time.*
>
> *What it guarantees is shape, not sense. The model can return a perfectly-shaped itinerary with three days when I asked for five. That's exactly what the validator is for — structured outputs handle syntax, deterministic rules handle semantics."*

That last distinction — **syntax vs. semantics, handled by different mechanisms** — is a genuinely sharp way to frame it.

### Prompts are versioned constants

`app/agents/prompts/{conversation_manager,intake,planner,synthesizer,refiner}.py` — module-level string constants, in git, reviewed and diffed like code.

> *"Prompts are code. They're in version control, they're diffable, and a prompt change shows up in review. The alternative — prompts in a database or a config UI — means a behaviour change with no code review and no history. That's fine at scale with a proper prompt-management platform and evals; it's a bad idea for a codebase where the prompt is the behaviour."*

**The gap:** no eval suite. Changing a prompt is untested — the tests mock the LLM, so they verify wiring, not prompt quality. See §7.

---

## 4. Tool Calling via MCP

### Why MCP instead of direct API calls

| Aspect | MCP | Direct HTTP in agents |
|---|---|---|
| Isolation | Separate process per tool | One crash surface |
| Secrets | Per-server env, least privilege | All keys in the app process |
| Testing | Adapter + in-memory tool contract | Requires mocking HTTP |
| Swappable transport | stdio → HTTP is a registry edit | Rewrite |
| Interop | Standard protocol; any MCP client works | Bespoke |
| **Cost** | **~50 MB per subprocess** | Free |

> *"MCP is a standard protocol for exposing tools to LLM systems — think of it as a USB port for capabilities. The practical benefits I actually got: each server is its own process, so a bad parse in the weather adapter can't take down the app; each gets only the secrets it needs, so the currency server has no API keys at all and the weather server can't see the Google Maps key; and each is independently testable with fixture JSON.*
>
> *The cost is that every server is a Python interpreter, which is about 50 MB. That constraint drove a real production incident and I ended up designing around it."*

### The four servers

| Server | Tool(s) | API | Secret |
|---|---|---|---|
| `weather` | `get_forecast` | OpenWeatherMap | `OPENWEATHER_KEY` |
| `places` | `search_places`, `search_hotels` | Google Places (New) Text Search | `GOOGLE_MAPS_KEY` |
| `directions` | `get_directions` | Google Directions | `GOOGLE_MAPS_KEY` |
| `currency` | `convert_currency` | Frankfurter (ECB) | **none** — keyless |

**`places` has two tools, not two servers.** `search_hotels` is Text Search with `includedType=lodging` — same API, same key, same adapter. One server, two tools. KISS applied.

**Cost control in the field mask:** the Places adapter requests a minimal field mask (name, address, location, rating, place_id). Google Places bills by field tier — asking for photos or reviews multiplies the cost per request. Explicitly narrowing the mask is a real, measurable saving.

### The memory incident — your best engineering story

**Symptom:** every planning turn OOM-killed the 512 MB Render instance. Auth, trips, and WebSocket connections all worked fine. Invisible locally — just slow.

**Root cause:** all four `app/mcp/*` helpers called `get_tools()` **with no server name**. `MultiServerMCPClient.get_tools()` with no argument spawns **every registered server** to enumerate their tools — so reaching one tool started four Python interpreters at ~50 MB each. The Researcher fans out ~8 concurrent calls. Peak: **~32 interpreters, ~1.6 GB**.

**Why it was invisible locally:** a dev machine has 16+ GB. The behaviour was identical — it just never hit a ceiling. It presented as "planning feels slow", which is easy to blame on the LLM.

**The fix — two changes in `client_pool.py`:**

```python
_MAX_CONCURRENT_CALLS = 2
_slot = asyncio.Semaphore(_MAX_CONCURRENT_CALLS)

async def get_tools(server_name: str | None = None) -> list[BaseTool]:
    return await get_client().get_tools(server_name=server_name)   # ← SCOPED

async def call_tool(server_name: str, tool_name: str, args: dict) -> str | None:
    async with _slot:                                              # ← CAPPED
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

**Measured result:**

| | Before | After |
|---|---|---|
| Peak subprocesses | ~32 | **3** |
| Peak memory | ~1.6 GB | **174 MB** |
| App idle under uvicorn | — | 152 MB |
| Estimated peak | — | ~420 MB / 512 MB cap |
| Concurrent calls verified | — | 8/8 returning real data |

**And it got faster**, because on 0.1 CPU, process spawning was what burned the budget.

**The semaphore scope is a detail worth pointing at:** it's held across *both* discovery and invocation — `async with _slot` wraps the whole block — because that's the entire window during which the subprocess is alive. Releasing it after discovery would let a second call spawn while the first is still running.

> **How to tell this story (90 seconds):**
>
> *"The backend deployed fine, auth and CRUD worked, and then every planning turn OOM-killed the instance. My first instinct was that 512 MB was just too small for a Python app with an LLM pipeline — the tempting fix was to upgrade the tier.*
>
> *Instead I measured. The MCP servers run as subprocesses, so I checked how many were alive during a turn: about 32, at 50 MB each. Reading the adapter source, `get_tools()` with no server name spawns every registered server to enumerate tools. All four of my helpers called it that way, so a single tool call started four interpreters. The Researcher fans out around eight concurrent calls.*
>
> *Two changes: scope discovery to one server, which the adapter already supported, and add a semaphore capping concurrent calls at two — because each in-flight call costs a subprocess. Peak went from about 32 processes and 1.6 GB to 3 processes and 174 MB, measured, with all 8 calls still returning real data. It also cut latency, because on 0.1 CPU the spawning was what burned the budget.*
>
> *Two things I took from it. First, the constraint was the teacher — on a 16 GB laptop this bug was invisible, it just felt slow. Second, the same refactor deleted a private cross-import between two MCP helpers, because both problems had the same root cause: nothing owned 'call one MCP tool'. Once something did, the semaphore had an obvious home."*

---

## 5. Memory and Context

### Three kinds of memory, and know the difference

| Kind | Where | Lifetime |
|---|---|---|
| **Working state** | LangGraph checkpoints, keyed on `thread_id` | Per conversation, durable |
| **Transcript** | `messages` table | Permanent, for UI |
| **Long-term / cross-trip** | ❌ **NOT BUILT** | — |

**Checkpoints** are what let a conversation resume. After every node, LangGraph writes state to Postgres. On reconnect — including after a free-tier spindown — the graph resumes with `trip_request`, `itinerary`, and `messages` intact.

> *"Without checkpointing, a spindown would leave the user's chat history visible but the agent amnesiac. It'd have no idea a plan already existed and would treat 'make day 3 a beach day' as a fresh planning request. That's why `CHECKPOINTER=postgres` is in the Render blueprint — on a free tier that spins down, it's not optional."*

**No cross-trip memory.** The system can't learn "this user always hates early mornings". Each trip is an island (assumption A5 in §01).

> *"That's where a vector store would genuinely earn its place — embed past trips and preferences, retrieve relevant ones at intake. That's real RAG with a real corpus. `pgvector` is already enabled in `docker-compose.yml` for exactly this, but I didn't build it because with one user and a handful of trips there's nothing meaningful to retrieve. Building RAG over three trips is theatre."*

### Context window management

Currently: **the whole message history is sent on every LLM call.**

`_to_openai_messages(messages)` converts the full thread. At GPT-4o's 128k context that's fine for tens of turns — but it's **unbounded growth**, and it's a real gap.

> **The honest answer with a graduated plan:** *"Unbounded, and it's a genuine flaw. Right now the full history goes to every call. At 128k context it works for a long conversation, but it's O(n) tokens per turn on a history of n turns — so cost grows quadratically over a conversation.*
>
> *Three fixes in increasing sophistication. Simplest: a sliding window of the last N turns, since routing rarely needs turn 3 of 40. Better: summarize older turns into a running summary — LangGraph supports this cleanly because state is structured, so I'd add a `summary` field and compact when the history exceeds a threshold. Best for this system specifically: notice that most nodes don't need the transcript at all. The Planner needs `trip_request` and nothing else; the Synthesizer needs the skeletons and the research bundle. Only the router and the refiner genuinely need conversational context. Passing each node only what it needs would cut token usage far more than any windowing scheme — and it's a design cleanup, not just an optimization."*

That third option is the strongest, because it comes from your own architecture rather than a generic playbook.

---

## 6. Hallucination Prevention

The complete defence stack, in order of strength:

| Layer | Mechanism | Prevents |
|---|---|---|
| **1. Structured outputs** | Schema-constrained generation | Malformed output, missing fields |
| **2. Grounding** | Real Places/weather/directions in the prompt | Invented places |
| **3. Deterministic overwrite** | `_attach_weather`, `_attach_grounding`, `_carry_facts` | Invented facts — **even if the model tries** |
| **4. Deterministic validation** | 6 rules | Wrong day count, budget drift, impossible times |
| **5. Bounded self-correction** | Refine loop, cap 2 | Persistent errors |
| **6. Honest absence** | `weather=None` beyond forecast; hotels without prices | Confident fabrication |
| **7. Independent recomputation** | `check_budget` sums blocks, ignores `total_cost_inr` | Arithmetic errors |

**Layer 6 deserves a callout.** Days beyond the 5-day forecast get `None`, not a guess. Hotels ship with name, area, and rating but **no price**, because prices need a paid API — and the UI says so.

> *"Shipping 'I don't know' is a product decision as much as a technical one. It would have been easy to let the model estimate hotel prices, and users might even prefer seeing a number. But a plausible fabricated price is worse than no price, because the user will budget against it. The whole value proposition is that you can trust the output — one invented number undermines all of it."*

**What's NOT prevented, and say so:** the LLM can still write a *bad* itinerary — boring, poorly sequenced, culturally tone-deaf, or recommending a real place that's a tourist trap. None of my rules catch taste. That's what the refine conversation is for: feasibility is machine-checkable, quality isn't.

---

## 7. Evaluation — NOT BUILT

The most significant AI-specific gap.

**What exists:** 102 tests that mock every LLM boundary. They verify *wiring* — that the graph routes correctly, that nodes handle fallbacks, that validation rules fire. They verify nothing about *output quality*.

**What's missing:** an eval suite. Changing a prompt today is a completely untested change.

> **The answer, with a concrete plan:** *"There's no eval suite, and that's the biggest gap in the AI system. My tests mock the LLM, so they prove the plumbing works and say nothing about whether the model produces good itineraries. If I reword the Synthesizer prompt and quality drops 20%, nothing tells me.*
>
> *What I'd build, in order. First, a golden set — 20 to 30 representative requests across destinations, budgets, and durations, run against the real pipeline. Then automatic metrics, which are free because the validator already exists: what fraction pass validation on the *first* attempt, before any refinement? That single number is a great proxy for synthesis quality, and I get it at zero marginal cost. Then per-run cost and latency, which I should be tracking anyway. Then, for the subjective part, LLM-as-judge on dimensions like variety and pacing — and I'd treat those scores as noisy signals for regression detection, not as ground truth, because I don't trust an LLM to be the arbiter of quality any more than I trust it to be the arbiter of feasibility.*
>
> *The key insight is that first-pass validation rate is measurable today with code I already have. That's where I'd start."*

Turning your existing deterministic validator into your primary eval metric is a genuinely clever answer, and it comes directly from your architecture.

---

## 8. Cost Optimization

### Model routing — the primary lever

| Node | Model | Why |
|---|---|---|
| conversation_manager | `gpt-4o-mini` | Classification into 4 labels |
| intake | `gpt-4o-mini` | Structured extraction |
| planner | `gpt-4o` | Needs geographic knowledge |
| synthesizer | `gpt-4o` | The hardest reasoning task |
| refiner | `gpt-4o` | Must understand issues and revise coherently |

Configured, not hardcoded: `model_router: str = "gpt-4o-mini"`, `model_planner: str = "gpt-4o"`.

> *"`gpt-4o-mini` is roughly 15 to 20 times cheaper than `gpt-4o`. Routing and extraction are easy tasks with rigid output schemas, so mini is indistinguishable in quality — I'd be paying 15× for identical output. Planning and synthesis genuinely need the bigger model. That per-task split is the single biggest cost lever, and it costs nothing to implement — it's a config value."*

### Other controls in place

| Control | Where |
|---|---|
| `_MAX_PLACE_QUERIES = 5` | Caps Google Places requests per turn |
| `_RESULTS_PER_QUERY = 4` | Caps result volume |
| Minimal Places field mask | Google bills by field tier |
| `MAX_REFINEMENTS = 2` | Bounds the most expensive loop |
| Frankfurter for FX | Keyless and free vs. paid FX APIs |
| Researcher has no LLM | Aggregation is code, not a model call |

### Rough cost per planning turn

| Item | Approx. |
|---|---|
| Router (mini) | negligible |
| Intake (mini) | negligible |
| Planner (4o) | small |
| Synthesizer (4o, large output) | the bulk |
| Refiner (4o, if triggered) | ~same as synthesizer |
| Places × 5 + hotels | Google Places pricing |
| Weather, directions, FX | negligible/free |

> **Be honest about the number:** *"I haven't instrumented it, so I can't give you a precise figure — and I'd rather say that than guess. What I can tell you is the shape: the Synthesizer dominates, because it's `gpt-4o` producing a large structured output, and a triggered refinement roughly doubles it. Token accounting belongs in `parse_structured`, which is the one function every LLM call passes through, so it's a small change I should just make. Not measuring cost in a system that spends money per request is a gap, especially since there's no rate limiting either — which means unbounded spend from any authenticated user."*

Connecting the missing cost metric to the missing rate limit shows you're thinking about the system, not the feature.

---

## 9. Common Mistakes

| Mistake | Consequence |
|---|---|
| Letting the LLM decide feasibility | Non-reproducible, untestable, hallucination judging hallucination |
| Trusting the prompt to constrain facts | Prompts are requests; use code |
| Trusting `total_cost_inr` in the budget check | The checked supplies the check |
| `get_tools()` with no server name | Spawns every server — **the OOM** |
| Unbounded refine loop | Availability and cost incident |
| Resetting `refinement_count` in the wrong node | Either never loops or never terminates |
| Forgetting `add_messages` | Silent history loss |
| Sending full history to every node | Quadratic token growth |
| Building RAG with no corpus | Complexity with no benefit |
| Shipping a fabricated price | Destroys the trust the product is built on |

---

## 10. Interview Questions

### Q: "Explain your AI architecture."
> "A LangGraph state machine with seven nodes, two of which use no LLM — and that ratio is the design.
>
> A turn enters the conversation manager, which classifies it as chit-chat, clarify, plan, or refine using `gpt-4o-mini` against a StrEnum, so the model must pick from a closed set. Planning goes intake → planner → researcher → synthesizer → validator. The researcher has no LLM at all — it's an I/O orchestrator fanning out MCP tool calls for weather, places, hotels, and directions. The validator has no LLM either — it's six plain Python functions.
>
> The critical part is what happens after synthesis. The model produces an itinerary, and then two functions **overwrite** its factual fields with real tool data — weather, hotels, travel leg, origin. The prompt asks the model to leave weather null, but the code overwrites it regardless, because a prompt is a request and code is a guarantee.
>
> Then the validator runs, and if there's an error-severity issue, a bounded loop sends it to the refiner and revalidates — capped at two, then it ships with warnings. That cycle is why it's a graph and not a chain: chains are DAGs, and this needs a cycle."

### Q: "How do you prevent hallucination?"
Walk the seven layers (§6). Lead with layer 3 — the overwrite — because it's the most distinctive. Close with what *isn't* prevented: taste.

### Q: "Why not use an LLM to validate?"
§2.6 table, then: *"An LLM judging an LLM inherits every failure mode of the thing it's judging and adds cost and latency. I have 11 unit tests pinning exactly what my validator does. Nobody can say that about a prompt."*

### Q: "How do you handle LLM failures?"
> "`parse_structured` returns `None` rather than raising, and each node picks its own fallback. The router falls back to `clarify` and asks the user a question, which degrades to conversation instead of launching an expensive pipeline on an unparsed request. The synthesizer falls back to an empty itinerary, which the validator then flags as `empty_itinerary`. The refiner falls back to returning the *original* itinerary unchanged — that one matters most, because a failed refinement must never destroy a working plan.
>
> There's no retry logic, and that's a gap. `parse_structured` is the single function every LLM call goes through, so exponential backoff on transient errors belongs there — one place, all callers."

### Q: "Tell me about a hard bug." → **The MCP memory incident, §4.** This is your best story. Rehearse the 90-second version.

### Q: "How would you evaluate whether your prompts are good?" → §7. Lead with first-pass validation rate.

### Q: "What would you build next in the AI system?"
> "Three things, in this order. First, evals — I can't safely change a prompt today, and first-pass validation rate gives me a real metric from code I already have. Second, token and cost instrumentation in `parse_structured`, because I'm spending money per request and not measuring it, and I need that data before I can set a sensible rate limit. Third, per-node context scoping — most nodes don't need the full transcript, and passing each only what it needs would cut tokens more than any windowing scheme while also being a design improvement.
>
> Notice none of those are features. The AI system works; what it lacks is the ability to *know* whether a change made it better. That's what I'd fix first."

---

## References
- Graph: `app/agents/graph.py`, `state.py` · Nodes: `app/agents/nodes/`
- Validation: `app/agents/validation.py` · MCP: `app/mcp/`, `mcp_servers/`
- The SSOT: [`03-Low-Level-Design.md`](./03-Low-Level-Design.md) §2
- The memory incident: [`14-Project-Challenges.md`](./14-Project-Challenges.md)
- Cost and performance: [`12-Performance-Optimization.md`](./12-Performance-Optimization.md)
