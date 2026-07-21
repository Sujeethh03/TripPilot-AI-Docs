# 12 — Performance Optimization

> One real, measured production incident beats ten hypothetical optimizations. This file is built around it.

---

## Executive Summary

TripPilot has **one genuine performance story**, and it's a good one: a production out-of-memory incident where every planning turn spawned ~32 MCP subprocesses consuming ~1.6 GB against a 512 MB limit. Root-caused to unscoped tool discovery, fixed with two changes, and **measured**: peak fell to 3 subprocesses and 174 MB.

Elsewhere the honest position is: **no profiling has been done, because nothing is measurably slow.** The dominant latency is external — OpenAI and Google API calls — and that is addressed with **concurrency and perceived-latency design**, not micro-optimization.

> **The framing that wins:** *"I have one real optimization with before-and-after numbers, and a clear position on why I haven't done others. Optimizing without measurement is how you make code worse for no gain."*

---

## 1. The MCP Memory Incident

### Timeline

| Stage | What happened |
|---|---|
| Deploy | Backend live. Auth, trips, WebSocket connections all verified working via the request log. |
| First planning turn | **OOM-killed.** Every single turn. |
| Tempting fix | "512 MB is too small for a Python app running an LLM pipeline." Upgrade the tier. |
| Actual response | Measure first. |

### The measurement

MCP servers run as subprocesses, so subprocess count is directly observable. During a single planning turn: **~32 Python interpreters alive, ~50 MB each.**

### The root cause

```python
# BEFORE — in all four app/mcp/*.py helpers
tools = await get_tools()          # ← no server name
```

`MultiServerMCPClient.get_tools()` with **no argument spawns every registered server** to enumerate their tools. Four servers registered → **four interpreters started to reach one tool**.

The Researcher fans out:

```python
forecast, candidate_places, hotels, travel_leg = await asyncio.gather(
    fetch_forecast(...),          # 1 call
    _gather_places(...),          # itself gathers up to 5
    _gather_hotels(...),          # 1 call
    _travel_leg(...),             # 1 call
)
```

**~8 concurrent calls × 4 spawned servers each ≈ 32 interpreters ≈ 1.6 GB.**

### Why it was invisible locally

A dev machine has 16+ GB. The behaviour was *identical* — the same 32 processes spawned every time. It simply never hit a ceiling.

It presented as **"planning feels a bit slow."**

> **This is the most important lesson in the incident:** *"The bug wasn't hidden. It was running the whole time on my laptop, doing exactly the same thing. It just had headroom, so it manifested as mild slowness — which is the easiest symptom in the world to misattribute. I'd have blamed the LLM, because a 30-to-90-second turn already feels slow and one more second doesn't stand out. The 512 MB constraint didn't cause the bug; it *revealed* it. That's a strong argument for developing against production-like resource limits."*

### The fix

```python
# app/mcp/client_pool.py

_MAX_CONCURRENT_CALLS = 2
_slot = asyncio.Semaphore(_MAX_CONCURRENT_CALLS)

async def get_tools(server_name: str | None = None) -> list[BaseTool]:
    return await get_client().get_tools(server_name=server_name)   # ← FIX 1: scoped

async def call_tool(server_name: str, tool_name: str, args: dict[str, Any]) -> str | None:
    async with _slot:                                              # ← FIX 2: capped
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

**Fix 1 — scope discovery.** `get_tools(server_name)` spawns *one* server. The adapter always supported this; the code just wasn't using it. **4× reduction immediately.**

**Fix 2 — cap concurrency.** A semaphore at 2 bounds how many calls are in flight, and therefore how many subprocesses are alive. **Another ~4× reduction.**

**The semaphore's scope is the detail worth pointing at:**

```python
async with _slot:
    tools = ...          # discovery — subprocess spawns here
    raw = await tool.ainvoke(args)   # invocation — subprocess still alive
# released here — subprocess has exited
```

It's held across **both** discovery and invocation, because that's the entire window during which the subprocess exists. Releasing after discovery would let a second call spawn while the first is still running — the semaphore would count the wrong thing.

### The measured result

| Metric | Before | After |
|---|---|---|
| Peak subprocesses | ~32 | **3** |
| Peak MCP memory | ~1.6 GB | **174 MB** |
| App idle under uvicorn | — | 152 MB |
| Estimated peak total | — | **~420 MB** vs 512 MB cap |
| Concurrent calls verified | — | 8/8 returning real data |
| Latency | — | **Improved** |

**Latency improved too**, because on 0.1 CPU, process spawning was what burned the CPU budget. Spawning 32 interpreters on a tenth of a core is expensive in wall-clock time, not just memory.

**Headroom is thin.** ~420 MB against 512 MB. Documented mitigation: **drop the semaphore to 1** if it OOMs again. Serial tool calls, slower turns, but alive.

### The bonus fix

The same refactor deleted the worst import in the codebase. Before, `directions.py` did `from app.mcp.weather import _extract_text` — a **private cross-import between sibling modules**. All four helpers also duplicated the discover/invoke/parse block.

Consolidating into `call_tool` fixed the memory bug *and* the smell in one change.

> *"The memory bug and the code smell had the same root cause: nothing owned the operation 'call one MCP tool'. Four helpers each half-implemented it, which is why they all made the same mistake and why one of them was reaching into another's privates. Once a single function owned it, the semaphore had an obvious home — there was exactly one place to put it. That's usually the shape of it: a duplication smell and a correctness bug are often the same problem wearing different clothes."*

---

## 2. Latency

### Where the time actually goes

| Operation | Approx. | Nature |
|---|---|---|
| Health check | < 10 ms | Trivial |
| Trip list (indexed) | < 50 ms | Database |
| Login | **~250 ms** | **bcrypt — deliberately slow** |
| Route decision (4o-mini) | ~1 s | External |
| Intake (4o-mini) | ~1–2 s | External |
| Planner (4o) | ~3–5 s | External |
| Researcher (8 calls, capped at 2) | ~5–15 s | External + subprocess spawn |
| Synthesizer (4o, large output) | ~10–20 s | External — **the bulk** |
| Validator | **< 1 ms** | Pure Python |
| Refiner (if triggered) | ~10–20 s | External |
| **Full turn** | **30–90 s** | Dominated by OpenAI |

### The conclusion this leads to

**Over 95% of a planning turn is waiting on external APIs.** No amount of Python optimization moves that number.

> *"There's no point profiling my code when 95% of the time is spent waiting on OpenAI. The optimizations that matter are structural: concurrency, so waits overlap; model routing, so easy tasks use a fast cheap model; bounding the refine loop, so the most expensive path can't run away; and streaming, so the user doesn't experience the wait as a blank screen."*

### Concurrency — the one that matters

```python
forecast, candidate_places, hotels, travel_leg = await asyncio.gather(...)
```

Four independent network operations. Serially ~8 s, concurrently ~2 s. Inside `_gather_places`, five searches run concurrently too.

**But the semaphore now caps it at 2.** A deliberate trade: memory safety over raw speed.

> *"There's a real tension here. `asyncio.gather` says 'do these eight things at once' and the semaphore says 'no, two at a time'. I chose memory safety, because the failure mode of running out is a killed container and the failure mode of being slower is a few more seconds on a turn that already takes a minute. On a bigger instance I'd raise the cap — it's a constant, not a design. The right way to think about it is that the semaphore isn't limiting *concurrency*, it's limiting *subprocesses*, and the two are only coupled because of the transport choice."*

### Perceived vs. actual latency

This is the product-level answer, and it's the more interesting one:

> *"A 30-to-90-second response is unacceptable by normal web standards. The architecture doesn't make it faster — it makes it **legible**. The user watches route_decision, then intake, then planner drafting 3 days, then researcher gathering live data, then a partial itinerary appearing, then validation, then a refinement fixing it. Every few seconds something happens.*
>
> *Perceived latency collapses even though wall-clock latency doesn't move at all. That's a product answer to a systems constraint, and it's why the WebSocket exists — if I'd built this as a request/response POST, the identical backend would feel broken."*

### First-event latency

The `route_decision` event fires after one `gpt-4o-mini` call — **under 3 seconds**. That's the number that actually matters for perceived responsiveness. Getting *something* on screen fast is worth more than making the whole thing 20% faster.

---

## 3. Caching

### What exists

| Cache | Where | Effect |
|---|---|---|
| `lru_cache(get_settings)` | Process | Settings parsed once, not per request |
| `lru_cache(get_engine)` | Process | **One connection pool**, not one per request |
| `lru_cache(get_sessionmaker)` | Process | One factory |
| MCP client singleton | Process | One client object |
| Graph built once in `lifespan` | Process | Compiled once, not per connection |
| TanStack Query | Browser | Server data cached, invalidated on `complete` |
| Vercel edge CDN | Global | Static assets |

**`lru_cache(get_engine)` is the load-bearing one.** An engine per request means a pool per request — connection exhaustion on a free-tier Postgres within seconds.

**Graph-once-per-process matters too.** Compiling a LangGraph state machine per WebSocket connection would be pure waste; `lifespan` builds it once and stores it on `app.state.graph`.

### What doesn't exist: Redis

The obvious candidates:

| Cacheable | Why | TTL |
|---|---|---|
| Weather by city | Identical for every user that day | 1 hour |
| Places by query | "waterfalls in Munnar" changes on a scale of months | 1 day |
| Directions by origin/destination | Roads don't move | 1 week |
| FX rates | ECB publishes daily | 1 day |

> **The full answer:** *"Not built, and the reason is cache-hit population. At current traffic there is essentially none — single-digit concurrent users, mostly distinct destinations. Adding Redis buys a near-zero hit rate in exchange for a second stateful dependency, a connection pool, an eviction policy, and a new failure mode where a Redis outage has to degrade gracefully rather than break planning.*
>
> *The trigger to build it is measurable: repeated identical MCP queries, or p95 latency dominated by tool calls rather than by OpenAI. Right now OpenAI dominates, so caching tool results would shave seconds off a minute-long operation — real, but not the bottleneck.*
>
> *What matters is that the insertion point is already isolated. `client_pool.call_tool` is the single choke point every tool call passes through, so caching is a decorator on one function, not a refactor. That's not luck — it's the same consolidation that fixed the memory bug. When I did that refactor I got a natural place for the semaphore, and I got a natural place for a future cache for free."*

**Semantic LLM caching** — caching by embedding similarity rather than exact match — would be the more interesting version, but it's actively dangerous here: two similar trip requests should *not* return the same itinerary. Personalization is the product.

---

## 4. Database Performance

**No measured problems**, and the reasons are structural:

| Property | Effect |
|---|---|
| Every FK indexed | No sequential scans on joins |
| Ownership queries hit the PK | Index scan, single row |
| **JSONB itinerary** | **N+1 is structurally impossible on the read path** |
| Bounded pagination | No unbounded result sets |
| `pool_pre_ping=True` | No 500s from stale connections after a spindown |

> **On N+1:** *"I don't have one, and it's not because I was careful with eager loading — it's because the JSONB decision made the whole class of problem impossible on the read path. Displaying a trip with 5 days and 20 blocks is one row. Normalized, a naive `for day in trip.days: day.blocks` would be 6 queries per trip and 120 for a 20-trip dashboard."*

### What I'd optimize when it mattered

```sql
CREATE INDEX ix_trips_user_created
    ON trips (user_id, created_at DESC)
    WHERE deleted_at IS NULL;
```

Serves both the filter and the `ORDER BY`, eliminating a sort. Partial, so it only contains rows the query can return.

**Not added**, because with a dozen trips per user the sort is free and the index costs write throughput for zero measured gain.

### The MVCC consideration

Worth raising, because it's specific to this schema:

> *"One thing I'd watch at scale is bloat on `trips`. Postgres uses MVCC, so an UPDATE writes a new row version rather than overwriting. `trips.itinerary` is a multi-KB JSONB column that gets **completely rewritten on every refinement**. A trip refined twenty times leaves twenty dead versions of a large column. Autovacuum reclaims them, but that table has an unusual update profile — large values, high rewrite rate — so it's the one I'd monitor for bloat and possibly tune autovacuum on specifically."*

---

## 5. Frontend Performance

### Built in

| Technique | Where |
|---|---|
| Route-based code splitting | Automatic in App Router — the Maps bundle only loads on the trip page |
| Server Component landing page | Zero JS for the marketing shell |
| Uncontrolled forms (RHF) | No re-render per keystroke |
| Zustand selector subscriptions | A component reading `status` doesn't re-render when `messages` changes |
| TanStack caching | Navigating back doesn't refetch |
| Conditional map render | No Maps key or no stops → the SDK never loads |

### The known bottleneck

**The message list is unbounded and re-renders fully on every append.** During a planning turn, `partial_itinerary` events also re-render the whole timeline.

Fixes, in order: `React.memo` on `ItineraryTimeline` with stable keys; `react-window` virtualization for the message list; debouncing streamed renders to ~100 ms batches.

> **Honest framing:** *"I haven't profiled the frontend and nothing is visibly slow. What I can identify from structure rather than measurement is that the message list will be the first problem, because it's unbounded and re-renders fully on every append. I'd reach for React DevTools Profiler before changing anything, though — 'this looks like it re-renders a lot' is a hypothesis, not a measurement, and I've been wrong about that kind of guess before."*

---

## 6. Cost as a Performance Metric

An unusual but strong framing for an AI system:

| Lever | Implementation |
|---|---|
| **Model routing** | `gpt-4o-mini` for routing/intake, `gpt-4o` for planning/synthesis — ~15–20× cheaper on the easy tasks |
| Bounded refine loop | `MAX_REFINEMENTS = 2` caps the most expensive path |
| Capped Places queries | `_MAX_PLACE_QUERIES = 5`, `_RESULTS_PER_QUERY = 4` |
| Minimal Places field mask | Google bills by field tier — photos and reviews multiply cost |
| Keyless FX | Frankfurter instead of a paid API |
| Researcher has no LLM | Aggregation is code, not a model call |

> *"For an LLM system, cost per operation is a performance metric — it just has a different unit. The single biggest lever is model routing, and it's free to implement: routing and extraction are easy tasks with rigid output schemas, so `gpt-4o-mini` produces indistinguishable output at a fraction of the price. Using `gpt-4o` there would be paying 15× for the same result.*
>
> *The gap is that I'm not measuring it. `parse_structured` is the one function every LLM call goes through, so token accounting belongs there — one change, all callers instrumented. Not measuring cost in a system that spends money per request is a real gap, and it's worse because there's no rate limiting either, so a user in a loop is unbounded spend I wouldn't even see."*

---

## 7. Profiling — what I'd actually use

| Tool | For |
|---|---|
| `py-spy` | **First choice.** Sampling profiler, attaches to a running process, no code change, negligible overhead — safe on production. |
| `EXPLAIN (ANALYZE, BUFFERS)` | Query plans |
| `cProfile` + `snakeviz` | CPU-bound Python — but almost nothing here is CPU-bound |
| React DevTools Profiler | Render waterfalls |
| Chrome Performance panel | Frontend main-thread work |
| `k6` / `locust` | Load — concurrent planning turns is the real question |
| `memray` | Memory — **what I'd have reached for during the OOM** |

> *"For the OOM I used process counting and RSS measurement, which was enough because the culprit was subprocesses rather than heap. If it had been in-process memory growth, `memray` is the right tool. For latency I'd start with `py-spy` because it attaches to a running process without a code change or a restart — which means I can profile production rather than trying to reproduce production locally, and reproducing production locally is exactly what failed me in the OOM case."*

---

## 8. Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| Optimizing without measuring | Makes code worse for no gain |
| Micro-optimizing Python when 95% is network wait | Wrong bottleneck entirely |
| Upgrading the instance instead of finding the leak | Costs money, hides the bug, resurfaces later |
| Assuming dev-machine behaviour matches production | The OOM was present locally the whole time |
| Adding a cache before there's a hit rate | Complexity and a new failure mode for nothing |
| Engine per request | Pool per request, connection exhaustion |
| Releasing a semaphore before the resource is freed | It counts the wrong thing |
| Ignoring perceived latency | Streaming made a 60-second operation usable |
| Not measuring cost in an LLM system | Unbounded spend, invisible |

---

## 9. Interview Questions

### Q: "Tell me about a performance problem you solved."

**This is the MCP OOM. Rehearse it — 90 seconds:**

> "The backend deployed fine and auth and CRUD worked, but every planning turn OOM-killed the 512 MB instance. The tempting conclusion was that 512 MB is just too small for a Python app running an LLM pipeline, and the tempting fix was to upgrade the tier.
>
> Instead I measured. The MCP tool servers run as subprocesses, so I could count them directly — about 32 alive during one turn, at roughly 50 MB each. Reading the adapter source explained it: `get_tools()` with no server name spawns *every* registered server to enumerate its tools. All four of my helpers called it that way, so a single tool call started four interpreters. And my Researcher fans out about eight concurrent calls. Eight times four is thirty-two.
>
> Two changes, both in the client pool. First, scope discovery to one server — `get_tools(server_name)`, which the adapter already supported and I just wasn't using. That's a 4× cut. Second, a semaphore capping concurrent calls at two, because each in-flight call costs a subprocess. Held across both discovery and invocation, since that's the whole window the subprocess is alive.
>
> Peak went from about 32 processes and 1.6 GB to 3 processes and 174 MB, measured, with all 8 calls still returning real data. Latency improved too, because on 0.1 CPU the spawning was what burned the budget.
>
> Two things I took from it. The bug was running identically on my laptop the whole time — it just had headroom, so it manifested as 'planning feels a bit slow', which I'd have blamed on the LLM. The constraint revealed the bug rather than causing it. And the same refactor deleted a private cross-import between two modules, because both problems had the same root cause: nothing owned 'call one MCP tool'."

**What they're evaluating:** Did you measure or guess? Did you find the root cause or treat the symptom? Can you quantify? Did you learn something transferable?

**Follow-ups:**
- "Why 2 and not 4?" → *"512 MB minus about 250 for the app leaves room for roughly 2 to 3 subprocesses at 50 MB. Two leaves headroom. It's a constant, not a design — on a bigger instance I'd raise it, and the documented mitigation if it OOMs again is to drop it to 1."*
- "How would you avoid this next time?" → *"Develop against production-like resource limits, and be suspicious of 'it's just slow' as an explanation — slow is often a symptom of something structurally wrong that happens to have headroom."*
- "Why not HTTP transport instead of stdio?" → *"That's the real long-term fix. Long-lived HTTP MCP servers mean no per-call spawning at all, and the registry in `app/mcp/config.py` is the only file that would change. I stayed on stdio because it needs no separate deployment on a free tier."*

### Q: "How do you handle a 60-second response time?"
§2, perceived vs. actual. Key line: *"The architecture doesn't make it faster — it makes it legible."*

### Q: "Would you add Redis?"
§3. Key line: *"The trigger is measurable repeat queries or p95 dominated by tool calls. And the insertion point is already one function, so it's a decorator, not a refactor."*

### Q: "How do you know your database is fast?"
> "I know the query shapes and I know they're indexed — every foreign key has an index, ownership lookups hit the primary key, pagination is bounded. And N+1 is structurally impossible on the read path because the itinerary is JSONB, so a full trip is one row.
>
> But 'I know the shapes' isn't the same as 'I measured'. If I wanted to say it's fast, I'd run `EXPLAIN ANALYZE` on the trip list with realistic row counts and check whether the sort shows up. I already know what the fix would be — a composite partial index on `(user_id, created_at DESC) WHERE deleted_at IS NULL` — I just don't have evidence it's needed yet."

---

## References
- The pool: `app/mcp/client_pool.py`
- The AI-side account: [`09-AI-System.md`](./09-AI-System.md) §4
- Deploy context: [`10-Deployment-and-DevOps.md`](./10-Deployment-and-DevOps.md) §3
- Scaling: [`13-Scalability.md`](./13-Scalability.md)
