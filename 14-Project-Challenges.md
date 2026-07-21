# 14 — Project Challenges

> **Executive summary.** This file contains six real incidents from building TripPilot, each written as: symptom → investigation → root cause → fix → lesson → what I'd do differently. These are your behavioural-round ammunition. Nothing here is invented; every one of them cost real hours and left a real commit. The most valuable is the MCP out-of-memory incident, because it is the only one that involved measuring, forming a hypothesis, and being wrong once before being right.
>
> **Read this with:** [`09-AI-System.md`](./09-AI-System.md) (the OOM in AI context), [`10-Deployment-and-DevOps.md`](./10-Deployment-and-DevOps.md) (the deploy failures), [`12-Performance-Optimization.md`](./12-Performance-Optimization.md) (the measurements), [`15-Design-Decisions.md`](./15-Design-Decisions.md) (the decisions these incidents forced).

---

## 0. Why interviewers ask this question

"Tell me about a hard bug" is not a trivia question. The interviewer is checking four things at once:

| What they're checking | What a weak answer looks like | What a strong answer looks like |
|---|---|---|
| Do you debug or guess? | "I tried a few things and it started working." | "I measured X, which ruled out Y, so the cause had to be Z." |
| Do you understand the system? | Blames the framework or the cloud provider. | Explains the mechanism precisely, including the part they got wrong first. |
| Do you fix causes or symptoms? | "I bumped the instance size." | "I bumped the instance size to unblock, then fixed the leak, then reverted the size." |
| Are you honest? | Every story ends in triumph. | At least one story includes "my first hypothesis was wrong." |

Every story below is structured to hit all four. When you tell them out loud, **lead with the symptom, not the cause.** The interviewer wants to follow your reasoning, not receive your conclusion.

---

## Challenge 1 — The MCP out-of-memory crash

**This is your headline story.** If you only rehearse one, rehearse this one.

### Symptom

The backend on Render's free tier (512 MB RAM) died mid-conversation. Not a slow degradation — a hard kill. The container restarted, the WebSocket dropped, and the user's planning turn was lost. It only happened during *planning* turns, never during clarification turns, and never locally.

### Investigation

Three observations narrowed it fast:

1. **Only planning turns.** Clarification turns never crashed. The difference between the two is the Researcher node — clarification turns route straight back to the user without touching MCP.
2. **Never locally.** My laptop has 32 GB. Render's free instance has 512 MB. So it was not a logic bug; it was a resource bug that my machine was hiding.
3. **The process count.** I looked at what the Researcher actually does. It fans out with `asyncio.gather` over up to `_MAX_PLACE_QUERIES = 5` place queries, plus weather, plus directions. Each of those calls went through the MCP client pool. And each MCP call spawned a **fresh Python subprocess** over stdio.

That last point is the whole bug. `MultiServerMCPClient` connects to servers over stdio transport — meaning the "server" is a child process. My pool was creating a client per call *and* connecting to **every registered server**, not just the one the call needed. With 5 servers registered and ~6 concurrent calls in flight, the arithmetic was roughly:

```
6 concurrent calls × 5 servers connected per call ≈ 30 Python subprocesses
30 × ~50 MB per interpreter                      ≈ 1.5 GB
```

Against a 512 MB cap. The kernel's OOM killer was doing exactly its job.

### My first hypothesis was wrong

I initially thought it was the LLM response buffering — that holding several large itinerary JSON strings in memory at once was the problem. I checked: the itinerary payloads are single-digit kilobytes. That accounts for essentially nothing. **Ruling that out is what forced me to look at process count instead of heap size**, and that's the real lesson — I was looking for a memory *leak* when the problem was memory *multiplicity*.

### Root cause

Two independent amplifiers, multiplying:

| Amplifier | Effect |
|---|---|
| Each `call_tool` connected to **all** registered MCP servers | 5× more subprocesses than needed |
| Unbounded `asyncio.gather` fan-out | ~6× concurrent calls |

5 × 6 = 30× the memory of a single call. Either one alone would have fit in 512 MB. Together they did not.

### Fix

Two changes, in `backend/app/mcp/client_pool.py`:

**1. Scope each call to exactly one server.** If the call is `places.search`, connect only to the `places` server. This drops the multiplier from 5 to 1.

**2. Cap concurrency with a semaphore.**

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

**The subtle part — and the part interviewers probe — is the semaphore's scope.** It is held across *both* `get_tools` (discovery) *and* `tool.ainvoke` (invocation), then released. That's deliberate: the subprocess exists for that entire window. If I released after discovery and re-acquired for invocation, subprocesses from up to N calls would overlap in the gap and the cap would be meaningless. **The lock must cover the resource's whole lifetime, not just the moment you use it.**

### Result

| | Before | After |
|---|---|---|
| Peak subprocesses | ~30 | 3 |
| Peak RSS (measured) | ~1.6 GB | 174 MB |
| App idle RSS | — | 152 MB |
| Estimated peak under load | — | ~420 MB (vs 512 MB cap) |
| Crashes | Every planning turn | Zero |

### Bonus fix found on the way

While in the file I deleted `from app.mcp.weather import _extract_text` — a cross-module import of another module's **private** helper (leading underscore). It worked, but it coupled the pool to the weather server's internals; any refactor of `weather.py` would have silently broken the pool. I moved the helper into the pool where it belonged. Small, but it's the kind of thing an interviewer likes hearing you noticed unprompted.

### Lesson

> **Concurrency limits are not optional when each unit of work owns an OS-level resource.** With pure async I/O, unbounded `gather` is usually fine — coroutines are cheap. The moment a coroutine owns a subprocess, a file handle, or a database connection, "cheap" stops being true and you need a bound. And bound it at the *resource*, not at the request.

### What I'd do differently

Set a memory alert *before* deploying, not after the crash. I found this by reading a crash log; I should have found it by watching a graph. See [`10-Deployment-and-DevOps.md`](./10-Deployment-and-DevOps.md) § monitoring gaps.

### The 90-second spoken version

> "My backend kept getting OOM-killed on a 512 MB instance, but only during planning turns and never locally. Planning turns are the only ones that hit the research node, which fans out about six concurrent tool calls. Those calls go through MCP over stdio — so every call was spawning subprocesses. Two things were multiplying: each call was connecting to all five registered servers instead of just the one it needed, and the fan-out was unbounded. Five times six is thirty Python interpreters at roughly fifty megs each — about 1.5 gig against a 512 meg cap.
>
> I fixed both. Scoped each call to a single server, and added a semaphore capping concurrent calls at two. The important detail is that I hold the semaphore across both tool discovery and invocation, because that's the entire window the subprocess is alive — releasing early would make the cap meaningless.
>
> Peak went from about thirty processes to three, and measured RSS from around 1.6 gig to 174 megs. What I took from it is that unbounded async fan-out is fine when coroutines are cheap, and a real bug the moment each coroutine owns an OS resource."

---

## Challenge 2 — Five failed deploys in a row

### Symptom

Five consecutive Render deploys failed before one succeeded. Each failed differently, which was itself the useful signal — a single repeated failure means one bug; five distinct failures means the local and production environments differ along five axes.

### The five, in order

| # | Failure | Root cause | Fix | Lesson |
|---|---|---|---|---|
| 1 | Build couldn't find the Dockerfile | `dockerfilePath` in `render.yaml` was relative to the wrong root | Corrected the path, then later reverted to the simpler default | Read the provider's docs on path resolution; don't assume it matches your shell's cwd |
| 2 | Container exited immediately at boot | CORS origins env var was unset; config parsing raised on startup | Gave the setting a safe default and validated at load | **A config error should fail loudly at startup with a clear message — which it did. The bug was the missing value, not the crash.** |
| 3 | `ModuleNotFoundError` for the MCP servers | `mcp_servers/` was excluded by `.dockerignore`, so it never made it into the image | Fixed the ignore file | The image is not your working directory. Anything not explicitly copied doesn't exist. |
| 4 | Database connection timeouts | The Postgres instance and the web service were in **different regions**; the internal hostname didn't resolve across them | Recreated the DB in the API's region | Managed-provider internal networking is region-scoped. Cross-region means public internet, extra latency, and often no route at all. |
| 5 | Migrations not applied on first boot | Entrypoint ran the app without running Alembic | Added `alembic upgrade head` to `docker-entrypoint.sh` before `exec`-ing the server | Schema migration is part of deployment, not a manual step you remember to do |

### Two more bugs caught *before* deploying

Worth mentioning because it shows you read your own config rather than only reacting to failures:

- **`exec` in the entrypoint.** Without `exec`, the shell stays as PID 1 and the Python process is a child — so Docker's `SIGTERM` on shutdown goes to the shell, which ignores it, and the container gets `SIGKILL`ed after the grace period. With `exec "$@"`, the app *becomes* PID 1 and receives signals directly, enabling graceful shutdown.
- **`PYTHONUNBUFFERED=1`.** Python buffers stdout when it isn't a TTY. In a container, that means logs sit in a buffer and are lost if the process is killed — precisely the situation where you need them most. This is why I had *any* crash log for Challenge 1.

### Lesson

> **The gap between "works locally" and "works deployed" is a list of environment differences, and the fastest way to shrink it is to enumerate them explicitly: filesystem contents, environment variables, network topology, process supervision, and startup ordering.** Four of my five failures fall into that list. If I'd written the list first I'd have caught three of them.

---

## Challenge 3 — The frontend reseeding bug

### Symptom

Mid-conversation, older assistant messages would occasionally revert to a previous version — the UI appearing to "forget" a refinement the user had just seen stream in.

### Root cause

Two sources of truth for the same data, with no clear ownership boundary.

- **TanStack Query** owned the conversation history fetched from the server.
- **Zustand** owned the live message list being appended to by WebSocket events.

When a Query refetch fired (on window focus, by default), it re-seeded the Zustand store from the server snapshot. If the server hadn't yet persisted the most recent turn, the seed **overwrote newer local state with older server state**.

### Fix

Draw the boundary explicitly and make it one-directional:

| Store | Owns | Seeds from server |
|---|---|---|
| TanStack Query | Server-persisted resources: trips, conversation list, historical messages | Always |
| Zustand | The *live turn* only: streaming tokens, in-flight status, connection state | **Once, on mount** — never again |

The store is seeded on mount and then treated as append-only for the session. Refetches update the Query cache without touching live state.

### Lesson

> **"Which store owns this?" must have exactly one answer for every piece of state.** Server state and client state are genuinely different things with different lifecycles — caching, invalidation, and staleness for one; synchronous local mutation for the other. Using one library for both, or blurring which owns what, produces bugs that look like race conditions but are actually ownership bugs. This is why the split exists at all — see [`06-Frontend-Architecture.md`](./06-Frontend-Architecture.md).

---

## Challenge 4 — The LLM getting day counts wrong

### Symptom

Ask for a 5-day trip, occasionally get an itinerary with 4 or 6 days. Not often — maybe one in ten — which is the worst failure frequency, because it survives casual testing.

### Root cause

I was trusting the model for something arithmetic. Even with structured outputs constraining the *shape* of the response, nothing constrains the *count* of array elements to match a number stated in the prompt. Structured outputs guarantee schema conformance, not semantic correctness.

### Fix

A deterministic rule in the Validator:

```python
RULES: list[Rule] = [
    check_not_empty, check_day_count, check_budget,
    check_pacing, check_time_ordering, check_meals,
]
```

`check_day_count` compares `len(itinerary.days)` against the trip's requested duration and emits an `error`-severity issue on mismatch. An error routes the graph to the Refiner with the specific complaint attached, and the Refiner fixes it. Bounded at `MAX_REFINEMENTS = 2` so a persistently confused model can't loop forever.

### Why this is the right shape of fix

I could have prompt-engineered it — "IMPORTANT: you MUST return exactly N days." That reduces the failure rate. It doesn't eliminate it, and it's untestable: you can't write a unit test asserting a prompt works. The deterministic check is a pure function over the itinerary, so it is trivially unit-testable and its failure rate is exactly zero.

### Lesson

> **Never ask an LLM for a fact you can compute.** Counting, arithmetic, date math, budget sums, time ordering — all deterministic. The model's job is generating plausible *content*; verification is Python's job. This principle produced the entire Validator node and is the single most defensible architectural choice in the project. See [`15-Design-Decisions.md`](./15-Design-Decisions.md) ADR-3.

---

## Challenge 5 — Grounded facts being destroyed by refinement

### Symptom

An itinerary would come out of the Synthesizer with real weather data and real place references attached. After a refinement pass, those facts were gone or replaced with plausible-sounding fabrications.

### Root cause

The Refiner asks the LLM to produce a *revised itinerary*. The model returns a complete object — and in regenerating it, it regenerates the fields it should have left alone. It doesn't know which fields came from a real API call and which it invented.

### Fix

Two mechanisms working together:

**1. Deterministic attachment after synthesis.** The Synthesizer does not ask the LLM to fill in weather or grounding. It generates the itinerary, then overwrites those fields from real MCP data:

```
_synthesize(...)      # LLM produces the itinerary shape
_attach_weather(...)  # deterministic overwrite from the weather MCP server
_attach_grounding(...) # deterministic overwrite with real place references
```

The order matters. Attachment is last, so it always wins over whatever the model wrote.

**2. Fact carry-over in the Refiner.** `_carry_facts(old, new)` copies grounded fields from the pre-refinement itinerary onto the post-refinement one, so the model's regeneration can't clobber them. And a defensive fallback:

```python
return result or itinerary
```

If refinement produces nothing usable, return the original rather than `None`. A slightly-invalid itinerary beats a crash.

### Lesson

> **Separate generated content from verified facts, and make the verified facts overwrite the generated ones at a deterministic point in the pipeline.** Any stage that regenerates a whole object will regenerate the parts you wanted preserved — so preservation has to be explicit and mechanical, not requested in a prompt.

---

## Challenge 6 — Testing code that has no seams

### Symptom

The agent nodes were hard to test. They call an LLM, they call MCP servers over subprocesses, and they're `async`. A naive test either hits the real OpenAI API (slow, costs money, non-deterministic) or doesn't test anything meaningful.

### Root cause

Not enough *seams* — points where a real dependency can be swapped for a fake.

### Fix

Design seams deliberately, at the narrowest possible interface:

| Dependency | Seam | Why there |
|---|---|---|
| OpenAI | A single `parse_structured` function | Every LLM call in the project goes through it. Mock one function, mock all LLM behaviour. |
| MCP | `call_tool(server, tool, args)` | One function, string in / string out. Trivial to fake. |
| Database | `SessionDep` via FastAPI `Depends` | `dependency_overrides` swaps it per-test |
| HTTP | `ASGITransport` | Exercises the real app without a network socket |

Pure functions like `validate()` and `node_events()` need no seam at all — they're already testable, which is an argument for extracting logic into pure functions in the first place.

### The subtle bit

One test module needed `importlib.import_module` rather than a plain import, because a module name was shadowed. Worth knowing why: Python resolves imports by name against `sys.path` order, so a local module can shadow a package. Explicit `import_module` with a fully-qualified name sidesteps the ambiguity.

### Lesson

> **Testability is a design property, not a testing technique.** Code with one narrow boundary per external dependency is easy to test. Code that calls `openai.chat.completions.create` from six different places has six boundaries and is effectively untestable. I got 102 tests out of this project mostly because there are only four things to mock.

---

## Summary table — all six

| # | Challenge | Category | Core lesson |
|---|---|---|---|
| 1 | MCP out-of-memory | Resource management | Bound concurrency when each unit owns an OS resource; hold the bound for the resource's full lifetime |
| 2 | Five failed deploys | Environment parity | Enumerate environment differences explicitly instead of discovering them one crash at a time |
| 3 | Frontend reseeding | State ownership | Every piece of state has exactly one owner |
| 4 | Wrong day counts | LLM reliability | Never ask an LLM for a fact you can compute |
| 5 | Facts destroyed by refinement | Pipeline design | Verified facts overwrite generated ones, deterministically and last |
| 6 | Untestable agents | Design for testability | One narrow seam per external dependency |

---

## Common mistakes when telling these stories

| Mistake | Why it hurts | Do this instead |
|---|---|---|
| Starting with the fix | The interviewer can't evaluate reasoning they didn't watch | Start with the symptom, walk the investigation |
| Never being wrong | Reads as rehearsed or dishonest | Include the LLM-buffering hypothesis you ruled out |
| Blaming the tool | Suggests you don't understand the mechanism | "MCP uses stdio, so servers are subprocesses" — explain, don't blame |
| No numbers | Unfalsifiable | 30 → 3 processes, 1.6 GB → 174 MB |
| Claiming production scale | Instantly checkable and instantly fatal | "This ran on a free tier with one user, and here's what I'd measure before trusting it further" |

---

## Interview questions on this file

**Q: Tell me about the hardest bug you've fixed.**
Challenge 1, 90-second version above.

**Q: Tell me about a time you were wrong.**
The LLM-buffering hypothesis in Challenge 1. Say plainly: I assumed a heap problem, measured the payload sizes, found they were kilobytes, and that's what redirected me to process count.

**Q: How do you decide between a quick fix and a proper fix?**
Deploy failure #1 — I patched the path to unblock, then reverted to the simpler default once I understood the resolution rules. The quick fix buys time to understand; it isn't the end state.

**Q: How do you prevent bugs rather than fix them?**
Challenges 4 and 5 are both prevention: deterministic validation and deterministic fact attachment. Both replace "hope the model behaves" with "verify in Python." And Challenge 6 is prevention at the design level — seams make regressions catchable.

**Q (follow-up): Why a semaphore rather than a queue or a worker pool?**
A semaphore is the smallest thing that solves the problem — it caps concurrency in three lines with no new infrastructure. A worker pool would let me reuse subprocesses instead of respawning them, which is strictly better on latency, and it's the right move at ~1,000 users. It wasn't warranted at one user. See [`13-Scalability.md`](./13-Scalability.md).

**Q (follow-up): How do you know 174 MB is the real peak?**
I don't know it's the *peak* — it's the highest I measured under a synthetic planning turn. My estimate of ~420 MB under fuller load has headroom against 512 MB but not much. The honest answer is that I need a memory metric with alerting before I'd claim a safe margin.

---

**Next:** [`15-Design-Decisions.md`](./15-Design-Decisions.md) — the ADRs these incidents produced.
