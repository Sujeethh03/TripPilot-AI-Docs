# 18 — Interview Questions, Part 2 (Engineering)

> **Executive summary.** Ten engineering questions in the full nine-part format: state management, performance bottlenecks, concurrency, validation, third-party APIs, caching and Redis, security (SQL injection, XSS, CSRF), asynchronous processing, ORM versus raw SQL, and testing. Part 1 covered project, architecture, stack, database, auth, JWT, OAuth, and API design. Part 3 covers process and behavioural questions.
>
> **Continues:** [`17-Interview-Questions-Part-1.md`](./17-Interview-Questions-Part-1.md)
> **Next:** [`18-Interview-Questions-Part-3.md`](./18-Interview-Questions-Part-3.md)
>
> **The rule, again:** several answers here end in "NOT BUILT." Say it. A candidate who names their gaps with a trigger metric outperforms one who claims a cache they don't have and gets caught in the follow-up.

---

## Q10 — "How do you manage state in your frontend?"

### 1. Beginner answer

Two libraries. TanStack Query for data that comes from the server — trips, conversations, message history. Zustand for state that only exists in the browser — the message currently streaming in, whether the socket is connected.

### 2. Intermediate answer

The split is by **ownership**, and the rule is written down because I got it wrong once:

| Store | Owns | Refetches? |
|---|---|---|
| TanStack Query | Server-persisted resources | Yes — on mount, on focus, on invalidation |
| Zustand | The live turn: streaming tokens, connection status, in-flight flag | **Seeded once on mount, never re-seeded** |

Query keys are hierarchical — `['trips']`, `['trips', id]`, `['trips', id, 'messages']` — so a mutation can invalidate a subtree with one call. The API wrapper in `lib/api.ts` converts a 401 into a logout rather than a retry, because retrying an expired token forever is pointless.

### 3. Advanced answer

The reason two libraries is correct rather than lazy is that **server state and client state have genuinely different lifecycles.** Server state is a *cache of something you don't own*: it can be stale, it needs invalidation, it needs refetching, it can be updated by someone else. Client state is *authoritative and synchronous*: nothing else can change it, and there's no such thing as it being stale. Using one tool for both means either hand-writing caching and staleness for your local state (waste) or treating your local state as if it might be stale (bugs).

I learned that the hard way. Query's default refetch-on-window-focus re-seeded the Zustand store from a server snapshot that predated the current turn, so messages the user had just watched stream in silently reverted. The bug wasn't the two-library architecture — it was that the boundary was implicit. Fixed by making the seeding one-directional and once-only.

The other detail I'd raise: Zustand subscribes by **selector**, so a component reading `useChatStore(s => s.status)` re-renders only when `status` changes, not on every token append. With Context, any value change re-renders every consumer, which for a token stream arriving 30 times a second is a visible performance problem. That's the concrete reason Context isn't the right tool here — Context is a dependency-injection mechanism that people use as a state manager, and it lacks the one feature a state manager needs, which is granular subscription.

### 4. What the interviewer is evaluating

Whether you chose your tools or copied a starter template. The tell is whether you can articulate what *kind* of state each holds — candidates who say "Redux for global state" without defining global are describing a habit, not a design.

### 5. Common mistakes

- Putting server data in a client store and hand-writing caching.
- Using Context for high-frequency updates and not knowing why it's slow.
- "I used Redux because it's the standard" — for what problem?
- Not knowing what a query key is for.
- Claiming a state architecture without being able to name the boundary.

### 6. Follow-ups

**"Why not Redux Toolkit for both?"**
It would work. RTK Query handles server state well. It's more boilerplate than this project justifies, and I'd still be learning two concepts (RTK and RTK Query), so the "one library" benefit is partly illusory.

**"Why not just Context?"**
Context has no granular subscription — every consumer re-renders when the value changes. For a token stream that's dozens of re-renders per second across the whole tree. Context is fine for low-frequency values like theme or the current user.

**"How do you keep the two in sync?"**
I don't sync them — I make them non-overlapping. Query owns persisted data, Zustand owns the live turn, and the seeding is one-directional and happens once. Bidirectional sync is what caused the bug.

**"What happens on reconnect mid-turn?"**
The server-side turn continues to completion regardless, because state lives in the LangGraph checkpointer, and it persists at the end. On reconnect the client refetches history from Query and picks up the completed turn. The live store starts fresh.

### 7. Best answer (2.5 minutes)

> "Two libraries, split by ownership. TanStack Query owns anything the server persists — trips, conversation history. Zustand owns the live turn: streaming tokens, connection status.
>
> The reason that's the right split rather than an arbitrary one is that server state and client state have different lifecycles. Server state is a cache of something I don't own — it can go stale, it needs invalidation and refetching, someone else can change it. Client state is authoritative and synchronous; there's no such thing as it being stale. One tool for both means either hand-writing caching for local state or treating local state as potentially stale.
>
> I learned that from a bug. Query refetches on window focus by default, and that re-seeded my Zustand store from a server snapshot that predated the current turn — so messages the user had just watched stream in would silently revert to an older version. The architecture wasn't wrong; the boundary was implicit. The fix was making the seeding one-directional and once-only on mount, and writing the rule down.
>
> The other reason Zustand specifically is that it subscribes by selector, so a component watching connection status doesn't re-render on every token. Context would re-render every consumer on every change, which for a token stream is dozens of full-tree re-renders a second."

### 8. Whiteboard explanation

```
        SERVER STATE                    CLIENT STATE
      (TanStack Query)                   (Zustand)
     ───────────────────               ──────────────
      trips                             streaming tokens
      conversation list                 socket status
      message history                   turn in flight
           │                                  ▲
           │  seed ONCE on mount              │
           └──────────────────────────────────┘
                (one direction, one time)  ★

     ✗ the bug: refetch-on-focus re-seeded → newer state lost
```

### 9. Production perspective

At scale I'd add optimistic updates on mutations so the UI responds instantly and rolls back on failure, and I'd generate the TypeScript types from the backend's OpenAPI schema so the Pydantic and Zod definitions can't drift — right now they're maintained by hand in parallel, which is a real risk when the two halves deploy independently.

---

## Q11 — "What was your biggest performance bottleneck and how did you fix it?"

### 1. Beginner answer

Memory, not speed. The backend kept getting killed on a 512 MB instance during planning turns. Each external tool call was spawning a Python subprocess, and too many were running at once. I limited concurrency with a semaphore and scoped each call to one server instead of all of them.

### 2. Intermediate answer

Symptom: hard OOM kills, only on planning turns, never locally.

Cause: MCP uses stdio transport, so each tool call spawns a subprocess. Two multipliers compounded — every call connected to **all five** registered servers instead of the one it needed, and the researcher's `asyncio.gather` fan-out was unbounded at roughly six concurrent calls. 5 × 6 ≈ 30 Python interpreters at ~50 MB each ≈ 1.5 GB against a 512 MB cap.

Fix: scope each call to a single server, and add `asyncio.Semaphore(2)`.

Result: ~30 processes → 3. Measured RSS ~1.6 GB → 174 MB.

### 3. Advanced answer

Three things about this are worth more than the fix itself.

**My first hypothesis was wrong.** I assumed it was heap — holding several large itinerary JSONs in memory. I measured the payloads: single-digit kilobytes, accounting for essentially nothing. Ruling that out is what redirected me from looking for a memory *leak* to looking for memory *multiplicity*. That's the actual debugging lesson: I was measuring the wrong dimension.

**The semaphore's scope is the subtle part.** It's held across both `get_tools` (discovery) and `tool.ainvoke` (invocation), then released — because that's the entire window during which the subprocess exists. Releasing after discovery and re-acquiring for invocation would let subprocesses from many calls overlap in the gap, and the cap would be decorative. **A concurrency bound must cover the resource's whole lifetime, not just the moment you use it.**

**The generalisation.** Unbounded `asyncio.gather` is fine when coroutines are cheap — that's the whole premise of async. It becomes a bug the instant each coroutine owns an OS-level resource: a subprocess, a file handle, a database connection. And the bound belongs at the resource, not at the request, because the request doesn't know how many resources it's about to acquire.

The honest caveat: 174 MB is the highest I measured on a synthetic turn, not a proven ceiling. My estimate under fuller load is ~420 MB against a 512 MB cap, which has headroom but not much. What I actually need is a memory metric with alerting, which is **NOT BUILT** — I found this by reading a crash log rather than watching a graph.

### 4. What the interviewer is evaluating

Do you measure or guess. The whole question is a test for whether you can describe a hypothesis, the evidence that refuted it, and the evidence that confirmed the real cause. **Numbers are the currency here** — an answer without before/after figures is unfalsifiable.

### 5. Common mistakes

- No numbers.
- Never being wrong — a story with no failed hypothesis reads as rehearsed.
- "I optimised the database queries" as a generic answer with no specific query.
- Confusing latency with throughput with memory. Know which one you fixed.
- Blaming the framework rather than explaining the mechanism.

### 6. Follow-ups

**"Why a semaphore and not a worker pool?"**
Smallest thing that solved it — three lines, no new infrastructure. A pool that reuses long-lived subprocesses is strictly better on latency and is the right move at real traffic. It wasn't warranted at one user.

**"How did you measure?"**
Process count and RSS under a synthetic planning turn, before and after. That's adequate for a 10× difference and inadequate for tuning — for that I'd want continuous memory metrics.

**"What's your latency bottleneck, as opposed to memory?"**
OpenAI. A planning turn is roughly 20–30 seconds, and almost all of it is model inference across the synthesis and refinement calls. My own CPU time is a couple hundred milliseconds. That's why streaming matters more than optimising my code — I can't make the model faster, but I can make the wait legible.

**"Would caching have helped?"**
Not with the OOM — that was concurrency, not repetition. It would help latency and cost on repeated place lookups, and that's the first thing I'd cache when I have data showing repeat rates. **NOT BUILT** today.

### 7. Best answer (2.5 minutes)

> "It was memory, not speed, which surprised me. The backend kept getting OOM-killed on a 512 meg instance — but only during planning turns, and never locally on a 32 gig laptop.
>
> Those two facts narrowed it fast. Planning turns are the only ones that hit the research node, which fans out about six concurrent tool calls. And 'never locally' meant it was a resource problem my machine was hiding, not a logic bug.
>
> My first guess was wrong — I assumed it was heap, holding large itinerary JSONs in memory. I measured them: single-digit kilobytes. That's what pushed me from looking for a leak to looking for multiplicity.
>
> The real cause was that MCP uses stdio transport, so every tool call spawns a subprocess. Two things were multiplying: each call was connecting to all five registered servers instead of just the one it needed, and the fan-out was unbounded. Five times six is about thirty Python interpreters at roughly fifty megs each — call it 1.5 gig against a 512 meg cap.
>
> Two fixes. Scope each call to a single server, and cap concurrency with a semaphore at two. The detail I'd point out is that I hold the semaphore across both tool discovery and invocation, because that's the entire window the subprocess is alive — releasing early would make the cap meaningless.
>
> Peak went from about thirty processes to three, and measured RSS from 1.6 gig to 174 megs. The generalisation I took away is that unbounded async fan-out is free when coroutines are cheap, and a real bug the moment each coroutine owns an OS resource."

### 8. Whiteboard explanation

```
BEFORE                              AFTER
──────                              ─────
gather(6 calls)                     gather(6 calls)
   │  each → connect ALL 5 servers     │  semaphore(2) ★
   ▼                                   ▼  each → connect 1 server ★
6 × 5 = 30 subprocesses             max 2-3 subprocesses
30 × 50MB ≈ 1.5 GB                  174 MB measured
  ✗ OOM at 512 MB                     ✓ fits

semaphore held: ──[ get_tools ── ainvoke ]── release
                   └─ subprocess lifetime ─┘  ★ must match
```

### 9. Production perspective

Three things I'd want before trusting this under load: a memory metric with an alert at 70% of cap (so I see it before the kill); long-lived MCP servers over HTTP rather than per-call subprocesses, which removes the failure mode entirely rather than bounding it; and a circuit breaker per provider, so a hanging server doesn't hold semaphore slots and starve everything else. That last one is a real gap — a slow server currently degrades all research, not just its own.

---

## Q12 — "How do you handle concurrency?"

### 1. Beginner answer

The backend is async — FastAPI and `asyncio`. Because most of the work is waiting on external APIs, one process can handle many requests at once by switching between them whenever one is waiting.

### 2. Intermediate answer

Three layers:

- **Request concurrency:** async handlers. A request waiting on OpenAI yields the event loop to others. No threads per request.
- **Within a turn:** `asyncio.gather` in the researcher fans out independent tool calls in parallel, with `return_exceptions=True` so one failure doesn't cancel the batch.
- **Resource concurrency:** `asyncio.Semaphore(2)` in the MCP pool bounds subprocess count, and the SQLAlchemy connection pool bounds database connections with `pool_pre_ping` to handle dropped idle connections.

### 3. Advanced answer

The thing to be precise about is that **`async` gives you concurrency, not parallelism.** There is one thread and one Python bytecode interpreter. Tasks interleave at `await` points. That's ideal for I/O-bound work — my turn is ~200 ms of CPU and ~25 s of waiting — and useless for CPU-bound work, which is why the GIL is irrelevant to my bottleneck and would be fatal to a different one.

The corollary is that **any blocking call inside `async def` stalls every concurrent request on that worker.** I have exactly one violation and I know where it is: bcrypt at cost 12 blocks for ~250 ms in the auth handlers. At one user it's invisible; under any real login rate it's a throughput ceiling, and every unrelated in-flight request pays it. The fix is `await asyncio.to_thread(...)` so it runs on the thread pool executor.

On the data side, concurrency creates the usual hazards and I handle them structurally rather than with locks. Each request gets its own `AsyncSession` from the dependency, so sessions are never shared across tasks — sharing one is a classic async-SQLAlchemy bug that produces baffling interleaving errors. `expire_on_commit=False` is set because the default triggers a lazy reload on attribute access after commit, which in async code is an implicit `await` you didn't write and raises `MissingGreenlet`.

For write conflicts: I have essentially none, because every write is scoped to a single owning user and there's no shared mutable row. If two turns could write the same trip, I'd need optimistic locking — a `version` column with a compare-and-set on update — rather than pessimistic `SELECT FOR UPDATE`, because the conflict rate would be low and the transaction would otherwise be held open across a 25-second LLM call, which is exactly what you must never do.

### 4. What the interviewer is evaluating

Whether you know the difference between concurrency and parallelism, and whether you know what breaks async. The single best discriminator is asking someone to name a blocking call in their own codebase — most candidates can't, because they've never thought about it.

### 5. Common mistakes

- Saying async makes things "faster." It improves *throughput* on I/O-bound work; a single request is not faster.
- Not knowing the GIL exists, or thinking async avoids it (it doesn't — it's irrelevant to it).
- Claiming async without being able to name a blocking call that would ruin it.
- Sharing a database session across tasks.
- Holding a database transaction open across a network call.

### 6. Follow-ups

**"What happens if you call a blocking function in an async handler?"**
The event loop stops. Every other in-flight request on that worker waits. It's not slow — it's *serialised*, and it looks like random latency spikes under load.

**"How would you handle a CPU-bound task?"**
Not on the event loop. Either `run_in_executor` with a process pool, or push it to a separate worker via a queue. Async is the wrong tool for CPU work entirely.

**"How do you avoid race conditions on the database?"**
Structurally — every write is owned by one user, so there's no contended row. If there were, optimistic locking with a version column, because the alternative would mean holding a transaction across an LLM call.

**"How many concurrent turns can you support?"**
Memory-bound, not CPU-bound. With the semaphore at 2 and ~420 MB estimated peak, a 512 MB instance handles a small handful. Scaling is more instances, not more threads — and past that it's a queue with workers.

### 7. Best answer (2.5 minutes)

> "Async at the request layer, because the workload is almost entirely waiting. A planning turn is roughly two hundred milliseconds of my CPU and twenty-five seconds waiting on OpenAI and external APIs. So one process holds many concurrent turns that are all parked on await.
>
> I'd be precise that async gives concurrency, not parallelism — one thread, one interpreter, tasks interleaving at await points. That's perfect for I/O-bound work and useless for CPU-bound work.
>
> Which means the failure mode is blocking calls. Any blocking call inside an async handler stalls every concurrent request on that worker. I have exactly one and I know where it is: bcrypt at cost twelve blocks for about 250 milliseconds in my auth endpoints. At one user it's invisible; at any real login rate it's a hard throughput ceiling and every unrelated request pays it. The fix is asyncio.to_thread so it runs on the thread pool.
>
> Within a turn I use gather to fan out independent tool calls, with return_exceptions so one dead provider doesn't cancel the batch. And that fan-out is bounded by a semaphore, because each of those calls owns a subprocess — unbounded fan-out is free when coroutines are cheap and a real bug when they own OS resources.
>
> On the database side, each request gets its own session from the dependency — sharing a session across tasks is a classic async bug. And I set expire_on_commit to false, because the default triggers a lazy reload on attribute access after commit, which in async code is an implicit await you didn't write and blows up with MissingGreenlet."

### 8. Whiteboard explanation

```
CONCURRENCY (mine)              PARALLELISM
──────────────────              ───────────
one thread                      many cores
tasks interleave at await       tasks run simultaneously
great for I/O-bound  ✓          needed for CPU-bound
GIL irrelevant                  GIL is the obstacle

  Task A ──await OpenAI────────────────► resume
  Task B      ──await MCP──► resume
  Task C          ──await DB──► resume
       └── one thread, switching at every await ──┘

  ★ one blocking call here = all three stop
```

### 9. Production perspective

The production shape moves the agent turn out of the request process entirely — a queue and workers, so a 25-second turn doesn't tie up a web process and doesn't die on deploy. It also fixes a subtler problem: today a turn's lifetime is coupled to a process that autoscaling might kill. Plus per-provider circuit breakers, so a hanging external service doesn't hold semaphore slots indefinitely.

---

## Q13 — "How do you validate input?"

### 1. Beginner answer

Pydantic on the backend. Every request body is a Pydantic model, so FastAPI parses and validates before my handler runs — a bad payload returns 422 with field-level errors automatically. Zod on the frontend for forms and for parsing WebSocket events.

### 2. Intermediate answer

Validation happens at every boundary, and each boundary validates for a different reason:

| Boundary | Tool | Purpose |
|---|---|---|
| Browser form | Zod + React Hook Form | Fast feedback — UX, not security |
| HTTP request | Pydantic | The real gate. Type coercion, constraints, 422 on failure |
| Config at startup | pydantic-settings + `field_validator` | Fail fast on bad deployment config |
| LLM output | Structured outputs + Pydantic | Shape guarantee |
| Itinerary semantics | `validation.py`, six pure rules | Feasibility — the thing schemas can't check |
| Database | FK, NOT NULL, CHECK, UNIQUE | Last line, enforced even outside the app |

### 3. Advanced answer

The organising principle is **never trust the client, and treat the LLM as a client.**

Frontend validation is purely a UX affordance. It can be bypassed with `curl` in two seconds. Its job is to tell the user about a problem before a round trip, not to protect anything.

The Pydantic layer is the actual gate, and it's valuable because it's *declarative*. The 422 responses with field-level detail are generated from the model; I never wrote error-response code. That means validation and documentation and the error contract can't drift apart, because they're the same artifact.

The layer people miss is the fifth row. **Schema validation and semantic validation are different problems.** Structured outputs guarantee I get an `Itinerary` with a `days` array. Nothing in a schema can guarantee that array has five elements when the user asked for five days, or that the costs sum under budget, or that blocks are in time order. Those are semantic constraints requiring domain logic, and that's the entire reason `validation.py` exists as six pure Python functions rather than a prompt instruction. It's the same insight as "never trust user input," applied to a component most people implicitly trust.

The `BUDGET_BUFFER = 0.10` constant is worth mentioning as a validation design decision: prices from external sources are estimates, so exact-match budget checking would fail constantly on rounding. A 10% tolerance makes the rule useful rather than noisy. **A validation rule that fires on correct data is worse than no rule**, because people learn to ignore it.

### 4. What the interviewer is evaluating

Whether you understand that client-side validation isn't security, and whether you validate at boundaries or scatter checks through business logic. The AI angle — validating model output — is a differentiator few candidates raise.

### 5. Common mistakes

- Treating frontend validation as a security control.
- Validating deep inside business logic instead of at the boundary, so every caller must remember.
- Hand-writing error responses instead of letting the framework generate them.
- Trusting LLM output because it's typed. **Typed is not correct.**
- No validation of configuration, so a bad env var becomes a 500 an hour after deploy instead of a crash at startup.

### 6. Follow-ups

**"Why validate on both client and server?"**
Different jobs. Client validation is latency — telling the user immediately. Server validation is correctness and security. Neither replaces the other, and only the server one is a control.

**"What's the difference between validation and sanitization?"**
Validation rejects bad input. Sanitization transforms input to make it safe. I prefer validation — rejecting is unambiguous, whereas sanitization silently changes data and is easy to get subtly wrong. For output, escaping at render time is better than sanitizing at write time, because escaping depends on the destination context.

**"How do you validate the LLM's output?"**
Two layers. Structured outputs constrain the shape at decode time — non-conforming output is literally unreachable. Then six deterministic rules check semantics: day count, budget, pacing, time ordering, meals, non-empty. The second layer exists because shape guarantees say nothing about correctness.

**"Where does 422 come from versus 400?"**
422 means the request was syntactically valid JSON but semantically wrong — the right shape, wrong values. 400 means malformed. FastAPI returns 422 for Pydantic failures, which is the more precise code.

### 7. Best answer (2.5 minutes)

> "Validation at every boundary, with a different purpose at each.
>
> The browser has Zod on forms, but I'd be clear that's a UX affordance, not a security control — anyone can bypass it with curl. Its only job is telling the user about a problem before a round trip.
>
> The real gate is Pydantic on every request body. FastAPI parses and validates before my handler runs, so a bad payload returns 422 with field-level detail that's generated from the model. I never wrote error-response code, which means the validation, the API docs, and the error contract can't drift apart — they're the same artifact.
>
> The layer I think is most interesting is validating the LLM. I treat the model as an untrusted client. Structured outputs give me a shape guarantee at decode time — the model literally can't emit non-conforming JSON. But shape isn't semantics. Structured outputs guarantee I get an array of days; they don't guarantee there are five of them when the user asked for five. So there's a second layer: six pure Python rules checking day count, budget, pacing, time ordering, and meals.
>
> One design detail I like there — the budget rule has a ten percent buffer, because prices from external sources are estimates and exact matching would fail on rounding constantly. A validation rule that fires on correct data is worse than no rule, because people learn to ignore it.
>
> And config is validated at startup with pydantic-settings, so a bad environment variable crashes the deploy with a clear message rather than becoming a 500 an hour later."

### 8. Whiteboard explanation

```
  BROWSER          HTTP            LLM OUTPUT         DATABASE
  ───────          ────            ──────────         ────────
  Zod forms   →   Pydantic    →   structured out  →  FK/NOT NULL
  (UX only)       (the gate)      (shape)            CHECK/UNIQUE
   bypassable      422 auto            ↓              last line
       ✗            ✓              validation.py
    not a                          6 rules ★
   control                        (semantics)

  ★ shape ≠ semantics: "an array of days" ≠ "five days"
```

### 9. Production perspective

What I'd add: request size limits (nothing stops a huge body today), rate limiting per endpoint, and a CHECK constraint on the JSONB requiring top-level keys — cheap insurance given that a malformed document currently isn't discovered until read. Plus logging validation failures with enough context to spot a client that's systematically sending bad data, which usually means a version mismatch rather than an attack.

---

## Q14 — "How do you integrate with third-party APIs?"

### 1. Beginner answer

Every external API — places, weather, directions, buses, currency — is wrapped in its own MCP server. The agents never call an external API directly; they call a tool through a client pool. That way adding or swapping a provider doesn't touch agent code.

### 2. Intermediate answer

The rule in `CLAUDE.md` is absolute: **agents never touch external APIs directly.** Everything goes through `app/mcp/client_pool.py`.

```python
async def call_tool(server_name: str, tool_name: str, args: dict[str, Any]) -> str | None:
```

Three properties fall out of that signature:

- **Returns `str | None`** — a failure is missing data, not an exception. Callers handle absence, which they'd have to do anyway.
- **One function, one seam** — mock it and you've mocked every external dependency in the test suite.
- **Server named explicitly** — the call connects to one server, not all of them, which was the OOM fix.

The researcher fans out with `asyncio.gather(..., return_exceptions=True)`, bounded at `_MAX_PLACE_QUERIES = 5` and `_RESULTS_PER_QUERY = 4`.

### 3. Advanced answer

The design question is **what happens when a third party fails**, and I answer it at three levels.

**Failure isolation.** Every call is wrapped so an exception becomes `None`. Combined with `return_exceptions=True` in the gather, one dead provider means a thinner itinerary rather than a failed turn. That's a deliberate product decision: partial research beats no result. The cost, which I'd name unprompted, is that the bare `except Exception` also swallows my own bugs — the correct version logs with context before returning `None`.

**Resource isolation.** Each MCP server is a separate process receiving only the environment keys it needs, via `_SAFE_ENV_KEYS` in `mcp/config.py`. The weather server never sees the Places key. That's least privilege at the process boundary, and it's the concrete security benefit that an in-process client layer can't give you — in a monolith, every module can read every secret.

**Bounded cost.** `_MAX_PLACE_QUERIES = 5` and `_RESULTS_PER_QUERY = 4` are not arbitrary; they cap external API spend per turn *and* cap how much text goes into the synthesis prompt. Twenty places is enough to build a good itinerary and small enough not to blow the context window or the token bill. **An unbounded fan-out to a paid API is an unbounded invoice.**

What's missing and I'd name it: **no retries, no circuit breaker, no timeouts.** A transient network blip currently means permanently missing data for that turn, when one retry with jitter would fix most of them. And a *hanging* server is worse than a failing one — it holds a semaphore slot indefinitely and starves everything else. A circuit breaker that trips a provider open after N consecutive failures is the single highest-value addition.

### 4. What the interviewer is evaluating

Whether you think about failure. Anyone can call an API; the question is what you do when it's slow, down, rate-limited, or returning garbage. **Timeouts and retries are the two words they're waiting for.**

### 5. Common mistakes

- Assuming the API always works.
- No timeout — the default in many HTTP clients is *no timeout at all*, which means a hung connection hangs your request forever.
- Retrying without backoff or jitter, which turns a blip into a self-inflicted DDoS on a recovering service.
- Retrying non-idempotent operations.
- Hardcoding API keys, or giving every component every key.
- Not bounding calls to a paid API.

### 6. Follow-ups

**"What happens when a provider is down?"**
The call returns `None`, the gather continues, and the itinerary is built from what succeeded. The user gets a result with less grounding rather than an error.

**"How would you add retries?"**
Exponential backoff with jitter, capped at two or three attempts, and only on transient classes — timeouts, 5xx, 429 — never on 4xx, which won't succeed on retry. Jitter matters because synchronised retries from many clients hit a recovering service simultaneously.

**"What about rate limits?"**
Not handled today, which is a real gap. The right shape is respecting `Retry-After` on 429, a token bucket per provider client-side, and caching to reduce call volume in the first place.

**"Why MCP rather than just an HTTP client module?"**
Uniform tool interface for the LLM, per-server secret scoping, and process isolation. And I'd be honest that it cost me — stdio transport means subprocesses, which caused my OOM. For a cost-sensitive production service I'd use a thin client layer; for demonstrating agentic architecture MCP was the right call. [`15-Design-Decisions.md`](./15-Design-Decisions.md) ADR-2.

### 7. Best answer (2.5 minutes)

> "Every external API is wrapped in its own MCP server, and there's a hard rule that agents never make HTTP calls — they call `call_tool(server, tool, args)` through one pool.
>
> The signature is the design. It returns a string or None, which means a failure is missing data rather than an exception. Combined with return_exceptions in the fan-out, one dead provider gives you a thinner itinerary instead of a failed turn. That's a deliberate product call: partial research beats no result.
>
> Each server is a separate process that only receives the environment keys it needs — the weather server never sees the Places key. That's least privilege at a process boundary, and it's the thing an in-process client module can't give you, because in a monolith every module can read every secret.
>
> The fan-out is bounded at five queries with four results each. That's not arbitrary — it caps external API spend per turn and caps how much text goes into the synthesis prompt. An unbounded fan-out to a paid API is an unbounded invoice.
>
> What I don't have, and I'd rather say it than have you find it: no retries, no timeouts, no circuit breaker. A transient blip means permanently missing data for that turn when one retry with jitter would fix it. And a hanging provider is actually worse than a failing one, because it holds a concurrency slot and starves the others. The circuit breaker is the highest-value thing I'd add."

### 8. Whiteboard explanation

```
     Researcher
         │  gather(..., return_exceptions=True)
         ▼
   ┌─────────────────────────┐
   │  call_tool()            │  ← ONE function, ONE seam
   │  semaphore(2)  ★        │
   │  except → None ★        │
   └───┬─────┬─────┬─────────┘
       ▼     ▼     ▼
    places weather directions   ← separate processes
     KEY_A  KEY_B   KEY_C       ← scoped secrets ★

  MISSING: timeout, retry+jitter, circuit breaker
```

### 9. Production perspective

Priority order for production: timeouts on everything (non-negotiable — a call with no timeout is a latent outage), then a circuit breaker per provider, then retries with jitter, then caching to cut volume, then per-provider metrics so I can see which one is degrading. Also worth having: a fallback provider for anything critical, and a documented decision about which data is *required* versus *nice to have*, because that determines whether a failure degrades or fails.

---

## Q15 — "Do you use caching? Tell me about Redis."

### 1. Beginner answer

Redis is in my docker-compose and can be wired in production, but **the application code doesn't use it.** I haven't built caching, because I don't have a measured hot path to justify it yet.

### 2. Intermediate answer

Being straight about this matters more than having a cache. What I *know* about caching:

Redis is an in-memory key-value store — sub-millisecond reads because there's no disk in the path. Common uses: caching expensive computations or API responses, session storage, rate limiting via counters with TTL, distributed locks, and pub/sub.

What I *would* cache here, in priority order:

| # | Candidate | Why | Trigger to build it |
|---|---|---|---|
| 1 | MCP place-search results | Same destination queried across users, stable for hours | Repeat-query rate > ~20% |
| 2 | Weather lookups | Same city+date across users, upstream quota pressure | Any external quota pressure |
| 3 | **Pub/sub for WebSocket fan-out** | Not a cache — needed for correctness with >1 instance | The second backend instance |

### 3. Advanced answer

I'd frame the decision rather than apologise for it. `CLAUDE.md` says KISS and YAGNI, and a cache with no measured hit rate is speculative complexity that buys an unmeasured benefit in exchange for a guaranteed new failure mode: staleness. Phil Karlton's line about cache invalidation being one of the two hard problems is not a joke — every cache is a second source of truth that can disagree with the first.

The three invalidation strategies and when each fits:

| Strategy | Mechanism | Fits |
|---|---|---|
| **TTL** | Expire after N seconds | Data with a natural staleness tolerance — weather at 1 hour, place details at 24 hours |
| **Write-through / explicit invalidation** | Delete or update the key on write | Data you own and mutate — a trip after an update |
| **Versioned keys** | Include a version in the key; bump to invalidate a whole class | Bulk invalidation without scanning |

For my top candidate — place search — TTL is right, because I don't own the data and can't know when it changes. Key would be a normalised query string plus destination; TTL a few hours.

The **third row of that table is the one that actually matters**, and it's worth being clear it isn't caching at all. Today a WebSocket connects to one process, and the agent turn runs in that same process, so events reach the socket by a function call. With two instances, a socket on instance A cannot receive events from a turn running on instance B. That's a correctness failure, not a performance one, and it requires either sticky sessions (fragile — a deploy breaks every session) or a pub/sub relay where the worker publishes to a channel and whichever instance holds the socket subscribes and forwards. That's the real reason Redis appears in my scaling plan.

There's also a caching decision I made by *not* making it: I didn't put sessions in Redis, because JWTs are stateless by design and adding Redis sessions would throw away that property for no current benefit. The interesting version of that trade is that stateless is exactly what makes revocation impossible — so the day I need real logout, Redis session state is how I'd get it, and I'd be *choosing* to give up statelessness deliberately.

### 4. What the interviewer is evaluating

Two things at once: do you know caching, and are you honest. **A candidate who says "yes we use Redis for caching" and then can't describe their invalidation strategy fails harder than one who says "I haven't built it, here's what I'd cache and why."** Honesty plus a plan reads as senior.

### 5. Common mistakes

- Claiming a cache you don't have. It takes one follow-up.
- Not having an invalidation story.
- Caching everything, including cheap or rapidly-changing data.
- Not knowing what happens on a cache miss under load — the thundering herd, where a popular key expires and a thousand requests all hit the origin simultaneously.
- Treating Redis as a database. It's memory; without persistence configured, a restart is data loss.

### 6. Follow-ups

**"Why haven't you added it?"**
No measurement to justify it. I have one user, so I don't know my repeat-query rate. Adding a cache blind means adding staleness bugs to solve a problem I haven't demonstrated exists.

**"What would you cache first, and what TTL?"**
Place search results. Key on normalised query plus destination, TTL a few hours — long enough for real reuse, short enough that a closed restaurant falls out within a day.

**"How do you prevent a thundering herd?"**
Either a lock so one request recomputes while others wait or serve stale, or probabilistic early expiry where a request near TTL refreshes with small probability, which spreads the refresh out. Serving stale-while-revalidate is usually the best user experience.

**"Cache-aside vs write-through vs write-behind?"**
Cache-aside: app checks the cache, misses go to the database and populate it. Simple, and the cache can be cold safely. Write-through: writes go to both, so the cache is always warm but every write pays cache latency. Write-behind: write to cache, flush to database asynchronously — fastest, and you can lose data if it crashes before the flush. I'd use cache-aside.

**"What eviction policy?"**
`allkeys-lru` for a pure cache. If Redis held anything I couldn't recompute, `noeviction` with monitoring instead — silently evicting non-cache data is a nasty bug.

### 7. Best answer (2.5 minutes)

> "I'll be straight: Redis is in my docker-compose and I haven't used it in application code. I don't have caching.
>
> That's deliberate. I have one user, so I have no measured hot path — and a cache with no measured hit rate is speculative complexity that buys an unmeasured benefit in exchange for a guaranteed new failure mode, which is staleness. Every cache is a second source of truth that can disagree with the first.
>
> What I'd cache first is MCP place-search results. Same destination gets queried across users and the data's stable for hours. Key on normalised query plus destination, TTL of a few hours — long enough for real reuse, short enough that a closed restaurant falls out within a day. TTL is right there specifically because I don't own that data and can't know when it changes; for data I own I'd invalidate explicitly on write.
>
> But the more important use isn't caching at all — it's pub/sub, and it's a correctness requirement rather than a performance one. Right now a WebSocket connects to one process and the agent turn runs in that same process, so events reach the socket by a function call. The moment there are two instances, a socket on instance A can't receive events from a turn on instance B. You either need sticky sessions, which break on every deploy, or a pub/sub relay. That's the actual reason Redis is in my scaling plan, and it's triggered by the second instance, not by traffic."

### 8. Whiteboard explanation

```
TODAY (1 instance)              WITH 2 INSTANCES (broken)
─────────────────               ─────────────────────────
  socket ──┐                      socket → instance A
  turn   ──┴─ same process        turn   → instance B
  events by function call         events go nowhere ✗

FIX: pub/sub relay
  worker ──publish──> Redis channel ──> instance A ──> socket ✓

CACHE (later, when measured)
  call_tool → [ Redis? ] ─hit──> return
                  └────miss──> MCP → store TTL 4h → return
```

### 9. Production perspective

If I were adding it for real: Redis with persistence configured (AOF) if anything non-recomputable lives there, `allkeys-lru` eviction for pure cache, a hit-rate metric from day one — **a cache you can't measure is a cache you can't tune** — and stale-while-revalidate on the hot keys. And I'd want the pub/sub relay before I'd allow a second instance, because that failure is silent: sockets just stop receiving events, with no error anywhere.

---

## Q16 — "How do you handle security? Explain SQL injection, XSS, and CSRF."

### 1. Beginner answer

- **SQL injection** — attacker inputs SQL that becomes part of a query. Prevented by parameterised queries, which I get from SQLAlchemy.
- **XSS** — attacker injects JavaScript that runs in another user's browser. Prevented by escaping output, which React does by default.
- **CSRF** — a malicious site makes an authenticated request on the user's behalf using their cookies. I'm not exposed, because I use bearer tokens rather than cookies.

### 2. Intermediate answer

| Attack | Mechanism | My defence |
|---|---|---|
| **SQL injection** | Input concatenated into SQL, changing its structure | SQLAlchemy sends SQL and parameters separately — the database never parses my data as code. **Structurally impossible, not carefully avoided.** |
| **XSS** | Untrusted content rendered as HTML/JS | React escapes by default. No `dangerouslySetInnerHTML` anywhere — including on LLM output, which is the highest-risk path in an AI app. |
| **CSRF** | Browser auto-attaches cookies to cross-site requests | Not exposed: auth is an explicit `Authorization` header, which browsers never attach automatically. **The defence is a side effect of my token storage choice, not a control I added.** |

Plus: bcrypt for passwords, an algorithm allowlist on JWT decode, CORS restricted to known origins, secrets never in git, HTTPS everywhere.

### 3. Advanced answer

Taking them one at a time with the detail that matters:

**SQL injection.** The root cause is mixing code and data in one string. Parameterised queries fix it by sending them on separate channels — the query is parsed and planned *before* the parameters arrive, so a parameter can never change the query's structure. This is why it's a structural guarantee rather than a discipline. The remaining risk in any ORM codebase is raw SQL with f-strings, and the one place ORMs *don't* protect you is identifiers — you can't parameterise a table or column name, so dynamic `ORDER BY` from user input needs an allowlist, not escaping. I have no raw SQL.

**XSS**, and here's the part specific to this project. The classic vectors are reflected, stored, and DOM-based. React escapes interpolated content by default, so I'm covered on the normal paths. But **an AI application has a vector most apps don't: the model's output is untrusted input.** If a user's message contains a prompt injection and the model echoes back a `<script>` tag, and I rendered that as HTML, the LLM becomes an XSS delivery mechanism. The defence is exactly the same — never render model output as HTML — but the *threat model* is different, because the attacker's input passes through a component that people instinctively trust. If I ever wanted rich formatting from the model, I'd render Markdown through a sanitizing renderer with a strict allowlist, never raw HTML.

**CSRF.** Worth being precise that CSRF requires *ambient authority* — credentials the browser attaches automatically, which means cookies (or HTTP basic auth). A bearer token in a header is never attached automatically; the attacker's page can't read my `localStorage` due to same-origin policy and can't set my `Authorization` header. So I'm immune, but I should be clear that **this is a consequence of a decision I made for other reasons, not a defence I designed.** The moment I move to `httpOnly` cookies — which I said I would for real user data — CSRF becomes live and I need `SameSite=Lax` plus CSRF tokens on state-changing requests. That's the honest framing: I traded CSRF exposure for XSS-token-theft exposure, and I know which trade I made.

**What's not built, in priority order:** rate limiting (the most exploitable gap — nothing stops credential stuffing on my login endpoint), security headers (CSP, HSTS, X-Frame-Options), auth event logging, and dependency scanning.

### 4. What the interviewer is evaluating

Whether you understand the *mechanism* or memorised three acronyms. The discriminator is being asked "why does parameterisation work?" — the answer is that parsing happens before parameters arrive, and most candidates say "it escapes the input," which is wrong and reveals the gap.

### 5. Common mistakes

- "The ORM handles it" without knowing why.
- Thinking escaping and parameterisation are the same thing.
- Claiming CSRF protection you get for free from bearer tokens as if you designed it.
- Not knowing CSRF requires ambient credentials, so recommending CSRF tokens for a header-based API.
- Saying "we sanitize input" for XSS — **escaping belongs at output, because the correct escaping depends on the destination context** (HTML body vs attribute vs URL vs JS).
- Not mentioning rate limiting.

### 6. Follow-ups

**"Show me how you'd write a vulnerable query and then fix it."**
Vulnerable: `f"SELECT * FROM users WHERE email = '{email}'"` — input `' OR '1'='1` returns every row. Fixed: `text("SELECT * FROM users WHERE email = :email"), {"email": email}` — the parameter is bound after parsing and can never be interpreted as SQL.

**"Can an ORM still be vulnerable?"**
Yes — raw SQL with string formatting, and dynamic identifiers. You cannot parameterise a column name, so a user-supplied sort column must be validated against an allowlist.

**"What's second-order SQL injection?"**
Malicious input stored safely, then later concatenated into a query by different code that assumes stored data is trustworthy. It defeats input-validation-only defences, which is why parameterisation everywhere beats sanitising at the door.

**"How would CSP help you?"**
A Content-Security-Policy header restricting script sources turns XSS from "attacker runs arbitrary JS" into "attacker's inline script is blocked." It's defence in depth for exactly the case where escaping fails. **NOT BUILT**, and it's the cheapest security win available to me.

**"Your token is in localStorage — isn't that the vulnerability you just defended against?"**
Yes, and that's the honest answer. XSS becomes token theft because JavaScript can read `localStorage`. `httpOnly` cookies would make the token unreadable to script, at the cost of reintroducing CSRF. I chose the trade knowingly, and for real user data I'd choose the other way.

### 7. Best answer (3 minutes)

> "Three different mechanisms, so three different defences.
>
> SQL injection is mixing code and data in one string. Parameterised queries fix it by sending them on separate channels — the database parses and plans the query before the parameters arrive, so a parameter can't change the query's structure. That's why it's a structural guarantee, not a discipline. SQLAlchemy does this for me and I have no raw SQL. The one place ORMs don't protect you is identifiers — you can't parameterise a column name, so a dynamic ORDER BY from user input needs an allowlist.
>
> XSS is untrusted content rendered as executable markup. React escapes by default and I never use dangerouslySetInnerHTML. But there's a vector specific to AI apps that I think is worth calling out: the model's output is untrusted input. If a prompt injection gets the model to echo a script tag and I rendered that as HTML, the LLM becomes an XSS delivery mechanism. Same defence, different threat model — the danger is that people instinctively trust their own model's output.
>
> CSRF needs ambient authority — credentials the browser attaches automatically, which means cookies. I use a bearer token in a header, which browsers never attach on their own, so I'm not exposed. But I'd be clear that's a side effect of my token storage choice, not a control I designed. And it's a trade: localStorage means an XSS becomes token theft. If I move to httpOnly cookies for real user data, CSRF becomes live and I'd need SameSite plus CSRF tokens.
>
> What I don't have: rate limiting, which is my most exploitable gap since nothing stops credential stuffing on login; security headers like CSP; and auth event logging. CSP is the cheapest of those and I'd do it first."

### 8. Whiteboard explanation

```
SQL INJECTION                  XSS                        CSRF
─────────────                  ───                        ────
code + data in                 untrusted content          browser auto-sends
one string                     rendered as markup         credentials
      ↓                              ↓                          ↓
parameterise:                  escape at OUTPUT           needs COOKIES
parse THEN bind ★              React default              I use headers → immune
                               + LLM output is                    ↓
no raw SQL                     untrusted too ★            (side effect, not
allowlist identifiers          no dangerouslySetInnerHTML  a designed control) ★

MY TRADE: localStorage → no CSRF, but XSS = token theft
NOT BUILT: rate limiting, CSP, HSTS, auth logging
```

### 9. Production perspective

Order I'd fix things: rate limiting on auth endpoints first, because credential stuffing needs no skill and my endpoints are wide open. Then security headers — CSP, HSTS, X-Frame-Options, X-Content-Type-Options — which are a middleware and an afternoon. Then auth event logging, because right now a brute-force attempt leaves no trace I could investigate. Then dependency scanning in CI. Then the cookie migration with refresh-token rotation, which is the biggest change and the one that actually moves my threat model.

---

## Q17 — "How would you handle a long-running task asynchronously?"

### 1. Beginner answer

Right now the agent turn runs inside the WebSocket connection — it takes 20 to 30 seconds and streams progress as it goes, so the user sees it working. For a truly long task you'd push it to a background queue and let the client poll or subscribe for results.

### 2. Intermediate answer

Three options, and I chose the middle one:

| Approach | Fit here |
|---|---|
| **Synchronous request/response** | Wrong — 30 seconds blocks the client and times out at proxies |
| **In-process with streaming (mine)** | Right at this scale: the user sees intermediate progress, one connection, no infrastructure |
| **Queue + workers** | Right at scale: survives deploys, decouples turn lifetime from connection lifetime |

The streaming approach works because LangGraph's `astream(stream_mode="updates")` yields each node's partial state as it completes, and a pure function translates that into wire events. The user gets "researching," "building itinerary," "checking feasibility" instead of a spinner.

### 3. Advanced answer

The thing to be precise about is *why* in-process is wrong at scale, because "it doesn't scale" is not an answer.

**The turn's lifetime is coupled to the process's lifetime.** A deploy, an autoscale-down, or an OOM kills every in-flight turn. Users lose 25 seconds of work and there's no resumption path from the client's perspective. That's not a throughput problem — it's a durability problem, and it exists at any traffic level. It's just tolerable when the only user is me.

**Second: it couples the socket to the compute.** The socket must live on the same process as the agent run. That's what makes horizontal scaling break — see Q15 — because a socket on instance A can't receive events from a turn on instance B.

The production shape decouples both:

```
Client ──WS──> API instance (holds socket, subscribes to Redis channel)
Client ──POST──> API ──enqueue──> Queue ──> Worker (runs the graph)
                                              │
                                              └─publish──> Redis channel
```

The worker publishes events to a per-conversation channel; whichever API instance holds that socket forwards them. Now the turn survives an API deploy, workers scale independently of the web tier, and a crashed worker can retry from the LangGraph checkpoint — which already exists, because checkpointing is how the graph resumes conversations.

**Idempotency becomes mandatory the moment you add a queue**, and that's the part people forget. Queues deliver at-least-once, so a worker that crashes after calling OpenAI but before acknowledging will re-run the turn — paying twice and possibly producing two assistant messages. You need a deduplication key per turn and either idempotent writes or a check on the key before doing the expensive work.

I'd also distinguish **background tasks** from this. FastAPI's `BackgroundTasks` runs after the response in the *same process* — fine for fire-and-forget work you're willing to lose, like sending an email, and completely unsuitable for anything that must not be lost. Choosing `BackgroundTasks` for durable work is a common and expensive mistake.

### 4. What the interviewer is evaluating

Whether you know the spectrum from synchronous to queued, and whether you can say what each buys. The strong signal is naming durability as the reason for a queue rather than throughput — most candidates say "so it doesn't block," which is the beginner reason.

### 5. Common mistakes

- Jumping straight to Celery without asking whether it's needed.
- Not knowing `BackgroundTasks` is in-process and lost on restart.
- Forgetting idempotency with at-least-once delivery.
- No dead-letter queue, so a poison message retries forever.
- Not considering that the user needs to *see* progress — a queue with no feedback channel is a worse UX than a 30-second stream.

### 6. Follow-ups

**"Why haven't you built the queue?"**
It solves a durability problem I have and a scaling problem I don't. At one user, a lost turn on deploy costs me one retry. The complexity — a broker, workers, a pub/sub relay, idempotency keys, a DLQ — is a lot of moving parts to protect one user from a rare inconvenience. The trigger is real users, and it's the first thing on my scaling list.

**"Celery or something else?"**
Celery is the default and heavy. For this I'd look at ARQ or Dramatiq — both async-native, which matters because my whole codebase is async and Celery's async story is awkward.

**"How does the client find out it's done?"**
Same WebSocket. The worker publishes a completion event, the API instance holding the socket forwards it. If the socket is gone, state is already persisted, so a reconnect refetches and sees the finished turn.

**"What if the worker crashes mid-turn?"**
The message returns to the queue and is retried. Because LangGraph checkpoints state per node, retry could resume from the last completed node rather than restarting — that's a real benefit of having checkpointing already, and it's why the checkpointer being a swappable strategy matters.

### 7. Best answer (3 minutes)

> "Today the turn runs in-process on the WebSocket connection and streams progress — the user sees 'researching', 'building itinerary', 'checking feasibility' rather than a spinner. That's the right call at this scale because the alternative to streaming isn't a queue, it's a thirty-second blocking request that times out at every proxy in between.
>
> But I'd be clear about why in-process is wrong at scale, because 'it doesn't scale' isn't an answer. The real problem is that the turn's lifetime is coupled to the process's lifetime. A deploy or an autoscale-down kills every in-flight turn, and the user loses twenty-five seconds of work. That's a durability problem, and it exists at any traffic level — it's just tolerable when I'm the only user. The second problem is that the socket has to live on the same process as the compute, which is exactly what breaks horizontal scaling.
>
> The production shape decouples both: the API enqueues the turn, a worker runs the graph, and the worker publishes events to a per-conversation Redis channel that whichever API instance holds the socket subscribes to. Now turns survive deploys, workers scale independently of the web tier, and a crashed worker can retry from the LangGraph checkpoint — which I already have, because checkpointing is how conversations resume.
>
> The part people forget is that a queue makes idempotency mandatory. Delivery is at-least-once, so a worker that crashes after calling OpenAI but before acknowledging will re-run the turn — paying twice and potentially writing two assistant messages. You need a dedup key per turn and a check before the expensive work.
>
> And I'd distinguish this from FastAPI's BackgroundTasks, which runs in the same process after the response. That's fine for fire-and-forget work you can afford to lose, and completely wrong for anything durable."

### 8. Whiteboard explanation

```
NOW                                    AT SCALE
───                                    ────────
Client ─WS─> API ─runs graph─┐         Client ─WS──> API (holds socket)
              │  in-process   │                        ▲ subscribe
              └─ streams ─────┘         Client ─POST─> API ─enqueue─> Queue
                                                                        │
  ✗ deploy kills in-flight turn                                      Worker
  ✗ socket must share process                                     runs graph
                                                                        │
                                                        Redis ch <─publish

  ★ queue ⇒ at-least-once ⇒ idempotency key required
  ★ retry resumes from LangGraph checkpoint
```

### 9. Production perspective

Beyond the above: a dead-letter queue with alerting, because a poison message that retries forever is a silent money fire when each retry calls a paid API; visibility timeouts longer than the worst-case turn, otherwise the queue redelivers a turn that's still running; per-turn cost tracking; and a hard cap on retries. And I'd want the queue depth as a metric, because it's the earliest signal that workers are undersized.

---

## Q18 — "ORM or raw SQL?"

### 1. Beginner answer

I use SQLAlchemy 2.0's ORM. It maps Python classes to tables, generates SQL for me, and protects against SQL injection through parameterisation. For complex reporting queries I'd drop to raw SQL.

### 2. Intermediate answer

| | ORM | Raw SQL |
|---|---|---|
| Speed of development | Faster | Slower |
| Type safety | `Mapped[...]` gives real mypy types | Strings, no checking |
| Injection safety | Parameterised by default | Safe *if* parameterised |
| Complex queries | Awkward — window functions, CTEs, recursive queries | Natural |
| Performance transparency | Hidden — N+1 is easy to write accidentally | Exactly what you wrote |
| Portability | Across databases | Dialect-specific |

I use the ORM because my queries are simple: get by ID, list by user, insert, delete. There is no query in the project complex enough to be awkward.

### 3. Advanced answer

The real answer is that it isn't a binary. SQLAlchemy is two layers — Core (a SQL expression language) and ORM (identity map and unit of work on top). You can drop from ORM to Core to `text()` per query without changing frameworks, so "ORM or raw SQL" is a per-query decision, not an architectural commitment.

**What the ORM actually buys me** beyond convenience: the identity map means the same row loaded twice in a session is the same Python object, so you can't have two divergent copies; the unit of work batches changes and flushes them in dependency order, so I don't hand-order inserts to satisfy foreign keys; and `Mapped[uuid.UUID]` gives mypy a real type, so `trip.user_id` is checked rather than `Any`.

**What it costs, and where the sharp edges are.** The N+1 problem is the classic: iterating a collection and touching a relationship fires one query per item. The fix is eager loading — `selectinload` for collections, `joinedload` for many-to-one. In async SQLAlchemy this is more than a performance issue: lazy loading requires implicit I/O, which raises `MissingGreenlet` rather than being merely slow. **Async turns a silent performance bug into a loud error, which is arguably better.** Related: `expire_on_commit=False` is set precisely because the default expires attributes after commit, making the next attribute access a lazy load.

I'd also say: `flush()` versus `commit()` is worth knowing. `flush` sends pending SQL and populates server-generated values like IDs, without ending the transaction. `commit` ends it. If you need an ID to build a related row, you flush; committing there would break atomicity across the two writes.

**Where I'd use raw SQL:** analytics and reporting — window functions, CTEs, `GROUP BY` rollups. Bulk operations, where the ORM's per-object overhead is real. And anything where I need to see and control the exact plan. The rule I'd state is: **use the ORM for the transactional path where correctness and development speed matter, and raw SQL for the analytical path where the shape of the query is the point.**

### 4. What the interviewer is evaluating

Whether you know what the ORM is hiding. A candidate who can't explain N+1 is using an ORM they don't understand — and that's the follow-up in essentially every interview that asks this question.

### 5. Common mistakes

- Not knowing what N+1 is, or knowing the name but not the fix.
- Believing ORMs are always slower — for simple queries the generated SQL is fine; the problem is query *count*, not query quality.
- Treating it as an either/or religious choice.
- Not knowing your ORM's lazy-loading behaviour.
- Using an ORM for a complex analytical query and producing something unreadable that a five-line SQL statement would express clearly.

### 6. Follow-ups

**"Explain N+1 and show me the fix."**
Load 10 trips, then loop and access `trip.conversations` on each — that's 1 query for the trips plus 10 for the relationships. Fix: `select(Trip).options(selectinload(Trip.conversations))`, which issues 2 queries total. `selectinload` for collections, `joinedload` for many-to-one.

**"How would you find an N+1 in production?"**
Echo SQL in development and count queries per request. In production, a query-count metric per endpoint, or APM tracing that shows the repeated statement. Best is a test that asserts a query count for a known endpoint — it catches the regression at commit time rather than at 3am.

**"When does the ORM genuinely hurt performance?"**
Bulk operations. Inserting 100,000 rows through ORM objects means 100,000 Python object constructions and change-tracking. `bulk_insert_mappings` or Core `insert()` is orders of magnitude faster.

**"How do you know what SQL your ORM generates?"**
`echo=True` on the engine in development, or `print(query.compile())`. If you can't answer this, you don't know what your application does — and I'd say that's the strongest argument for reading the generated SQL at least once for every query shape you write.

### 7. Best answer (2.5 minutes)

> "I use SQLAlchemy 2.0's ORM, but I'd push back slightly on the framing — it isn't a binary. SQLAlchemy is two layers, Core and ORM, and you can drop from one to the other to raw text per query without changing frameworks. So it's a per-query decision, not an architectural commitment.
>
> For my transactional path the ORM is clearly right. My queries are get-by-id, list-by-user, insert, delete — nothing complex enough to be awkward. And I get real things from it: the identity map means the same row loaded twice in a session is the same object, so I can't have two divergent copies; the unit of work orders my inserts to satisfy foreign keys; and Mapped types give mypy actual types instead of Any.
>
> What it costs is transparency, and the classic case is N+1 — loop over ten trips, touch a relationship on each, and you've fired eleven queries instead of two. The fix is eager loading, selectinload for collections. What's interesting in async SQLAlchemy is that lazy loading needs implicit I/O, so instead of being quietly slow it raises MissingGreenlet — async converts a silent performance bug into a loud error, which I'd argue is better.
>
> Where I'd reach for raw SQL is analytics — window functions, CTEs, group-by rollups — and bulk operations, where per-object overhead is real. The rule I'd state is: ORM for the transactional path where correctness and speed of development matter, raw SQL for the analytical path where the shape of the query is the whole point.
>
> And regardless of which, I'd want to have read the generated SQL at least once for every query shape in the codebase. If you don't know what SQL your app emits, you don't know what your app does."

### 8. Whiteboard explanation

```
    SQLAlchemy
    ├── ORM      ← identity map, unit of work, Mapped types
    ├── Core     ← SQL expression language, no objects
    └── text()   ← raw SQL, still parameterised

  transactional path → ORM      analytical path → Core / raw

  N+1:                          FIX:
  select(Trip)          1 q     select(Trip).options(
  for t in trips:               　selectinload(Trip.conversations))
     t.conversations   N q      → 2 queries total
                       ────
                       N+1      async bonus: lazy load = MissingGreenlet
                                (loud error, not silent slowness) ★
```

### 9. Production perspective

What I'd add in production: `echo` off but slow-query logging on, `EXPLAIN ANALYZE` on anything that appears in a slow-query log, a query-count assertion in tests for hot endpoints so N+1 regressions fail CI, and connection-pool metrics — pool exhaustion presents as mysterious latency, not as an error, and it's one of the harder production problems to diagnose without the metric.

---

## Q19 — "How did you test this?"

### 1. Beginner answer

102 tests with pytest. Unit tests for pure logic like the validator, integration tests that hit the API through an ASGI transport with a real Postgres database, and mocking for the LLM and external tool calls so tests are fast, free, and deterministic.

### 2. Intermediate answer

| Layer | What it proves | How |
|---|---|---|
| **Pure functions** | Validation rules, streaming event translation | Direct calls, no infrastructure |
| **Agent nodes** | Routing, refinement, fact carry-over | `monkeypatch` on `parse_structured` and `call_tool` |
| **API endpoints** | Auth, status codes, ownership | `httpx` + `ASGITransport`, `dependency_overrides` for the session |
| **Database** | Cascades, constraints, queries | Real Postgres, not SQLite |
| **Static** | Types, style | `mypy --strict`, `ruff` |

### 3. Advanced answer

The reason I got to 102 tests isn't discipline — it's that **there are only four things to mock**, and that's a design property rather than a testing technique.

Every LLM call goes through one `parse_structured` function. Every external API call goes through one `call_tool`. The database comes through one FastAPI dependency. HTTP goes through `ASGITransport`. Mock four things and the entire external world is controlled. A codebase that calls `openai.chat.completions.create` from six places has six seams and is effectively untestable — the cost of that decision shows up in the test suite, not in the application code.

The corollary is that **pure functions need no seam at all.** `validate()` is `(itinerary, trip) -> ValidationReport` with no I/O, so testing all six rules is trivial. `node_events(node, update) -> list[dict]` means the entire WebSocket protocol is testable without opening a socket. Extracting logic into pure functions is the cheapest testability move available, and it's why those two files are shaped the way they are.

**On the database, I use real Postgres rather than SQLite.** SQLite is faster and would be a mistake: I use JSONB, UUID types, and `ON DELETE CASCADE`, and SQLite's semantics differ on all three — it doesn't even enforce foreign keys unless you turn them on per-connection. A test suite that passes on a database you don't deploy to is testing a different application.

One implementation subtlety worth mentioning because it shows real debugging: one test module needs `importlib.import_module` rather than a plain import, because a module name was shadowed. Python resolves imports by name against `sys.path` order, so a local module can shadow a package; the explicit fully-qualified import sidesteps the ambiguity.

**What isn't tested, and I'd say it before being asked:** no end-to-end browser tests, so I've never automatically verified the full user journey. No load tests, so my ~420 MB peak estimate is an extrapolation from a synthetic turn, not a measurement under concurrency. And **no evals** — no regression suite scoring itinerary quality — which means I have no automated way to know whether a prompt change made outputs worse. For an AI product that's the most important missing test category, because it's the one where the regression is invisible.

### 4. What the interviewer is evaluating

Whether you test meaningfully or chase a coverage number. The best signal available is being able to say what your tests *don't* prove — a candidate who says "80% coverage" and can't name an untested risk is reporting a metric, not a strategy.

### 5. Common mistakes

- Coverage as the goal. **100% coverage of code with no assertions about behaviour proves nothing.**
- Mocking so much the test only verifies the mocks.
- Testing implementation details, so refactoring breaks tests that should pass.
- SQLite for tests, Postgres in production.
- No test for the failure paths — which is where the bugs are.

### 6. Follow-ups

**"What's your coverage?"**
I don't optimise for the number. What I'd rather say is what's covered: every validation rule, every routing branch, every endpoint's auth and ownership behaviour, and the cascade deletes. What's not covered: the browser journey, behaviour under concurrency, and output quality.

**"How do you test something non-deterministic like an LLM?"**
You don't test the model, you test your handling of it. Mock `parse_structured` to return a known object and assert the node does the right thing. For the model's actual quality you need evals — a fixed prompt set scored against expected properties, run on prompt changes. **NOT BUILT**, and it's the gap I'd close first.

**"What would you test first if you had one day?"**
An end-to-end test of the full planning flow, because it's the only path that proves the pieces compose. Every unit can pass while the system is broken at the seams.

**"How do you test the WebSocket?"**
The protocol is a pure function, so I test `node_events` directly with sample state updates and assert on the emitted dicts. The socket handler itself is a thin loop with little logic to test.

### 7. Best answer (2.5 minutes)

> "102 tests across four layers: pure functions, agent nodes with mocked boundaries, API endpoints through an ASGI transport, and database behaviour against real Postgres.
>
> The thing I'd emphasise is that the test count is a design outcome, not a discipline outcome. There are only four things in the whole system to mock, because every LLM call goes through one function, every external API call goes through one function, the database comes through one dependency, and HTTP goes through the ASGI transport. Mock four things and you control the entire outside world. A codebase that calls the OpenAI client from six different places has six seams and is effectively untestable — that cost shows up in the test suite, not the application code.
>
> And the pure functions need no mocking at all. The validator is a pure function from itinerary to report, so all six rules test trivially. The WebSocket protocol is a pure function from a state update to a list of events, so I test the whole protocol without opening a socket.
>
> I use real Postgres rather than SQLite, deliberately. I rely on JSONB, UUID types, and cascade deletes, and SQLite differs on all three — it doesn't even enforce foreign keys by default. A suite that passes on a database you don't deploy to is testing a different application.
>
> What I don't have: no end-to-end browser tests, no load tests, so my memory headroom figure is an extrapolation rather than a measurement. And no evals — no regression suite scoring itinerary quality against a fixed prompt set. For an AI product that's the most important missing category, because a prompt change that makes outputs worse produces no failing test anywhere."

### 8. Whiteboard explanation

```
  ONLY 4 SEAMS  ← this is why 102 tests were affordable
  ────────────
  parse_structured()  → all LLM behaviour
  call_tool()         → all external APIs
  SessionDep          → database (dependency_overrides)
  ASGITransport       → HTTP without a socket

  NO SEAM NEEDED (pure)
  validate(itinerary, trip) → ValidationReport
  node_events(node, update) → list[dict]     ← WS protocol, no socket

  REAL POSTGRES, not SQLite ★ (JSONB, UUID, CASCADE differ)

  NOT TESTED: e2e browser · load · evals ★ (the AI one that matters)
```

### 9. Production perspective

In priority order: evals first, because for an AI product that's the regression suite that actually protects the user experience; then an end-to-end smoke test running against the deployed environment after every deploy; then load testing to replace my estimated memory ceiling with a measured one; then query-count assertions on hot endpoints so N+1 regressions fail in CI. And coverage reporting as *information*, never as a gate — a coverage gate produces tests written to satisfy the gate.

---

## Part 2 summary

| Q | Topic | The line that lands |
|---|---|---|
| 10 | State management | "Server state can be stale; client state can't. Different lifecycles, different tools." |
| 11 | Performance | "Unbounded fan-out is free until each coroutine owns an OS resource" |
| 12 | Concurrency | "Async is concurrency, not parallelism — and one blocking call stalls everything" |
| 13 | Validation | "Structured outputs guarantee shape, not semantics" |
| 14 | Third-party APIs | "An unbounded fan-out to a paid API is an unbounded invoice" |
| 15 | Caching / Redis | "I haven't built it — here's what I'd cache, and the trigger" |
| 16 | Security | "Parameterisation works because parsing happens before binding" |
| 17 | Async processing | "A queue is about durability, not throughput" |
| 18 | ORM vs SQL | "Async turns a silent N+1 into a loud error" |
| 19 | Testing | "102 tests because there are only four things to mock" |

---

**Next:** [`18-Interview-Questions-Part-3.md`](./18-Interview-Questions-Part-3.md) — Git workflow, CI/CD, deployment lifecycle, environment variables, logging, scalability, JSON vs XML, and the behavioural questions.
