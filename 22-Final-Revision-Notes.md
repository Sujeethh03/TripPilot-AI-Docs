# 22 — Final Revision Notes

> **Executive summary.** Four rehearsed explanations at increasing length (30 seconds, 2 minutes, 5 minutes, 10 minutes), the questions you are most likely to be asked, the hard cross-questions designed to break you, and two revision sheets — one page and five pages.
>
> **How to rehearse.** Say the 30-second and 2-minute versions out loud until they're automatic. Do not memorise the 5- and 10-minute versions word for word — memorise their *structure*, because you'll be interrupted, and a memorised paragraph collapses when interrupted while a structure doesn't.

---

# Part A — The four explanations

## A1. The 30-second version

Used when: "tell me about a project," early in a screen, or as an opener.

> "TripPilot is a conversational AI travel planner for trips in India. You describe what you want in plain language and a team of agents asks clarifying questions, researches real places and weather, builds an hour-by-hour itinerary, and validates it — with deterministic Python rules, not the LLM — before streaming it back to you live. FastAPI and LangGraph on the backend, Next.js on the frontend, deployed on Render and Vercel. It's a portfolio project with one user, and the most interesting problem in it was a memory bug that only appeared in production."

**Structure:** what it does → how it's built → what's interesting. **The last clause is a hook** — it hands them the question you most want.

---

## A2. The 2-minute version

Used when: "walk me through your project."

> "TripPilot is a conversational travel planner for Indian trips. You say something like '5 days in Kerala, 20,000 rupees, waterfalls and street food,' and it asks a clarifying question or two, researches real options, and builds an hour-by-hour itinerary you can refine by just talking to it.
>
> Architecturally it's a LangGraph state machine with seven nodes. A conversation manager decides whether it has enough information or needs to ask. A researcher fans out to external data sources. A synthesizer builds the itinerary. A validator checks it's actually feasible, and if it isn't, it loops back to a refiner — at most twice — before responding. Everything streams over a WebSocket so the user watches the agent work instead of staring at a spinner for thirty seconds.
>
> Two decisions I'd defend hardest. First, the validator is plain Python, not an LLM. Day counts, budget totals, time ordering — that's arithmetic, and asking a language model to check arithmetic is asking the unreliable component to grade itself. Second, every external API is wrapped in its own MCP server, so agents call tools rather than making HTTP calls. That gives me per-server secret scoping and lets me swap a data provider without touching agent code.
>
> It's deployed and working — Render for the backend, Vercel for the frontend — with one user, me. The most interesting engineering problem was that it kept getting OOM-killed on a 512 meg instance, which turned out to be a subprocess multiplication problem I'm happy to walk through."

**Structure:** product → architecture → two defensible decisions → honest status + hook.

---

## A3. The 5-minute version

Used when: they want depth, or it's the main project on your CV.

**Structure — five beats, roughly a minute each:**

**1. The problem.** Itinerary planning is a constraint satisfaction problem with fuzzy inputs. Users express preferences in natural language; feasibility is hard arithmetic. LLMs are good at the fuzzy half and unreliable at the hard half. Existing tools are either static listicles or booking engines that assume you already know what you want.

**2. The architecture.** Seven-node LangGraph state machine. Conversation manager routes; clarifier asks; researcher fans out to MCP tool servers; synthesizer generates; validator checks deterministically; refiner fixes, bounded at two iterations; responder writes the user-facing message. State is a typed `TypedDict` with an `add_messages` reducer, and a checkpointer makes conversations resumable — `MemorySaver` locally, Postgres in production, selected at startup.

**3. The two principles.** *Never ask an LLM for a fact you can compute* — hence six pure-Python validation rules, and hence weather and place grounding being attached deterministically *after* generation, so attachment always overwrites whatever the model wrote. And *one boundary per kind of unreliability* — one `parse_structured` function for all LLM calls, one `call_tool` function for all external APIs. That second property is also why there are only four things to mock in the entire test suite, and why 102 tests were affordable.

**4. The war story.** The OOM. Only planning turns, never locally. MCP uses stdio, so tool calls spawn subprocesses. Two multipliers: each call connected to all five registered servers, and the fan-out was unbounded at ~6. 5×6 = 30 interpreters at ~50 MB ≈ 1.5 GB against a 512 MB cap. My first hypothesis was heap — I measured the itinerary payloads, found kilobytes, and that redirected me to process count. Fixed by scoping calls to one server and adding a semaphore at 2, held across both discovery and invocation because that's the subprocess's whole lifetime. 30→3 processes, 1.6 GB→174 MB.

**5. Honest status.** One user, portfolio project, deployed and working. No rate limiting, no observability, no CI gate, no evals — each with a trigger that would make me build it. The thing I'd change if I started again: I built the features first and the feedback loops second.

---

## A4. The 10-minute version

Used when: it's the centrepiece of the interview, or a system-design-adjacent conversation.

**Structure — eight beats. Pause after each; expect to be interrupted, and let the interruptions steer you.**

| # | Beat | Content |
|---|---|---|
| 1 | Problem & scope | CSP with fuzzy inputs. What's in scope, what's deliberately not (no booking, no payments). |
| 2 | User flow | Message → clarify → research → synthesize → validate → refine → respond, streaming throughout. |
| 3 | Architecture | Three tiers; the seven-node graph; state and checkpointing; MCP tool tier. Draw it. |
| 4 | Data model | Four tables, UUIDs, cascades at the DB level. **Relational at the edges, document in the middle** — and defend the JSONB. |
| 5 | The AI layer | Structured outputs = grammar-constrained decoding, guarantees shape not semantics. Deterministic attachment. Six validation rules. Model routing (mini for classification, 4o for synthesis). Seven-layer hallucination prevention. |
| 6 | Reliability | `return_exceptions=True`, `str \| None` from tools, bounded refinement, `result or itinerary` fallback. **Degrade, don't fail.** |
| 7 | The war story | The OOM, full version with the wrong hypothesis. |
| 8 | Gaps and next steps | Named, with triggers. CI, error tracking, validation-rate metric, rate limiting, evals. |

**Timing discipline:** if you reach beat 5 at eight minutes, skip to 7 and 8. **Never run out of time before the war story and the gaps** — those two carry more signal than beats 2–6 combined.

---

# Part B — Most likely questions

Ranked by probability. If you're short on prep time, prepare in this order.

| # | Question | Where |
|---|---|---|
| 1 | Walk me through your project | [`17`](./17-Interview-Questions-Part-1.md) Q1 |
| 2 | Tell me about the hardest bug | [`14`](./14-Project-Challenges.md) Ch.1 |
| 3 | Why this tech stack | [`17`](./17-Interview-Questions-Part-1.md) Q3 |
| 4 | Explain your database schema | [`17`](./17-Interview-Questions-Part-1.md) Q4 |
| 5 | How does authentication work | [`17`](./17-Interview-Questions-Part-1.md) Q6 |
| 6 | What is a JWT | [`17`](./17-Interview-Questions-Part-1.md) Q7 |
| 7 | How would you scale this | [`18-3`](./18-Interview-Questions-Part-3.md) Q24 |
| 8 | How did you test it | [`18-2`](./18-Interview-Questions-Part-2.md) Q19 |
| 9 | SQL injection / XSS / CSRF | [`18-2`](./18-Interview-Questions-Part-2.md) Q16 |
| 10 | Explain normalization | [`17`](./17-Interview-Questions-Part-1.md) Q5 |
| 11 | How do you handle concurrency | [`18-2`](./18-Interview-Questions-Part-2.md) Q12 |
| 12 | Do you use caching / Redis | [`18-2`](./18-Interview-Questions-Part-2.md) Q15 |
| 13 | What would you do differently | [`18-3`](./18-Interview-Questions-Part-3.md) Q32 |
| 14 | Explain your architecture | [`17`](./17-Interview-Questions-Part-1.md) Q2 |
| 15 | How do you deploy | [`18-3`](./18-Interview-Questions-Part-3.md) Q21 |

---

# Part C — Hard cross-questions

These are designed to break you. Each has a real answer.

### C1. "You said the validator is deterministic. So what happens when it's wrong?"

> "It's wrong in exactly one way: it only catches rules I encoded. It can't be wrong about a rule it has — `check_day_count` comparing two integers is not going to disagree with itself. The gap is coverage, not correctness, and I know where it is: `validation.py:158` has TODOs for opening hours and drive times. Those are the two rules that would most improve realism, and they're blocked on threading MCP data into the validator, which is a signature change I haven't made."

### C2. "Isn't MCP over-engineering for five API calls?"

> "For a product optimising cost per request on constrained hardware, yes — a thin in-process client layer would be correct, and I'd have avoided my worst bug. For this project, no, and the deciding factor is per-server secret scoping. The weather server never sees the Places key, which a monolith can't give you. I'd rather have the memory cost and that boundary than neither. But I'd concede the point about it being disproportionate to five endpoints."

### C3. "You have Redis in your compose file and don't use it. Why is it there?"

> "Because I set up the infrastructure expecting to need caching and then didn't measure a hot path to justify it. Leaving it wired and unused is the honest state. I'd rather say that than describe a cache I don't have. The thing that would actually make me use Redis first isn't caching at all — it's pub/sub, the moment I have a second backend instance, because a socket on one instance can't receive events from a turn on another. That's a correctness requirement, not a performance one."

### C4. "One user isn't a real system. Why should I be impressed?"

> "You shouldn't be impressed by the scale, and I wouldn't claim it. What I'd claim is that the constraints were real, and constraints found real bugs — running on 512 megs turned a latent design flaw into a hard failure I had to diagnose and fix, and on a 32-gig machine that code would have shipped. And I can defend every decision including the bad ones. I'd rather be asked hard questions about a small system I fully understand than easy questions about a large one I don't."

### C5. "Your token is in localStorage. Isn't that a beginner mistake?"

> "It's the weakest decision in the project and I'd change it for real user data. It's a beginner mistake if you don't know the trade; I made it knowing it. localStorage means an XSS becomes token theft. httpOnly cookies would fix that at the cost of CSRF exposure and cross-origin cookie configuration, which is more moving parts. I chose the risk I could reason about, and the mitigations are real — React escapes by default, no dangerouslySetInnerHTML including on LLM output, short expiry. But the honest answer is that the right production shape is httpOnly cookies with refresh rotation, and I'd do that before real users."

### C6. "How much of this did you actually write versus AI?"

> "I made every architectural decision and I can defend each one, including the ones I'd change. I use AI the way you'd use a strong pair — to argue about trade-offs and review a design before I write it. What I don't do is ship code I can't explain, and the test of that is this conversation: open any file and I'll walk you through it line by line. The OOM diagnosis is a good example — that came from noticing only planning turns crashed and only in production, which is reasoning, not typing."

### C7. "Your validator only has six rules. Isn't that trivially easy to fool?"

> "Yes, if you're trying to fool it. But the adversary here isn't a person, it's a language model producing plausible errors, and those cluster in predictable places — miscounting days, overpacking a day, misordering times, missing meals, blowing the budget. The six rules cover the observed failure modes. If a seventh appeared I'd add it, and adding one is appending a pure function to a list, which is a two-minute change plus a test. That's the design property that matters more than the rule count."

### C8. "Why not just use a bigger prompt and skip the whole graph?"

> "Because the steps have different reliability requirements and different failure modes. Research needs real data, synthesis needs creativity, validation needs determinism. With one prompt you get one failure mode for all three, and no way to retry just the broken part. The graph is what lets me put an LLM where judgment helps and plain Python where it doesn't. And when validation fails, I refine only the itinerary rather than regenerating the whole conversation — which is both cheaper and more reliable."

### C9. "You've got 102 tests but no end-to-end tests. So what do they actually prove?"

> "They prove each layer behaves correctly in isolation and that the boundaries are honoured — every validation rule, every routing branch, every endpoint's auth and ownership behaviour, and cascade deletes against real Postgres. What they don't prove is that the pieces compose, which is exactly what an end-to-end test would cover, and it's the first thing I'd add with a spare day. And they prove nothing at all about output quality — a prompt change that makes itineraries worse produces no failing test anywhere. That's the evals gap, and for an AI product it's the most important missing category."

### C10. "If I gave you the project again tomorrow, what's the first line of code you'd write differently?"

> "Not a line of code — a GitHub Actions file. I built the features first and the feedback loops second, and that ordering is why I found my worst bug by reading a crash log instead of watching a graph. Instrumentation, CI, and evals are what tell you whether the features work, and they're much cheaper before there's a system to retrofit them into."

---

# Part D — One-page revision sheet

```
TRIPPILOT — conversational AI travel planner (India). Portfolio, 1 user, deployed.

STACK   FastAPI · LangGraph · Postgres+JSONB · MCP · OpenAI · Next.js 14 · Render+Vercel

GRAPH   conversation_manager → clarifier | researcher → synthesizer → validator
                                   validator → refiner (⟲ max 2) | responder

PRINCIPLES
  1. Never ask an LLM for a fact you can compute.   → validator is pure Python
  2. One boundary per kind of unreliability.        → parse_structured, call_tool
  3. Verified facts overwrite generated ones, last. → _attach_weather / _attach_grounding
  4. Degrade, don't fail.                           → str|None, return_exceptions, `result or itinerary`

NUMBERS 7 nodes · 6 rules · 2 max refinements · 2 semaphore · 5×4 place queries
        12 bcrypt cost · 102 tests · 4 tables · 512MB cap
        OOM: 30→3 procs, 1.6GB→174MB · 5 failed deploys · 4401 WS close code

WAR STORY (lead with this)
  Symptom: OOM only on planning turns, never locally.
  MCP=stdio ⇒ subprocesses. Each call hit ALL 5 servers × ~6 unbounded fan-out
  = 30 interpreters × 50MB ≈ 1.5GB vs 512MB.
  Wrong first: assumed heap; measured payloads = kilobytes → redirected to process count.
  Fix: scope to 1 server + Semaphore(2), held across discovery AND invocation
       (= the subprocess's whole lifetime).
  Result: 30→3, 1.6GB→174MB.

SHARP DETAILS
  algorithms=["HS256"] defeats alg:none     ·  Google aud verification
  404 not 403, enforced in the query        ·  expire_on_commit=False → MissingGreenlet
  exec "$@" → PID 1 → SIGTERM works         ·  PYTHONUNBUFFERED → logs survive kill
  Zod safeParse → forward compatible         ·  queue ⇒ at-least-once ⇒ idempotency

NOT BUILT (say it, with the trigger)
  rate limiting (public) · observability (any user) · CI gate (now) · evals (prompt change)
  Redis (2nd instance) · refresh tokens (real data) · pagination (~50 trips)
  timeouts/retries/breakers (now) · e2e + load tests · opening-hours & drive-time rules

WEAKEST DECISION  JWT in localStorage → XSS = token theft. Would use httpOnly + refresh.

THE FIVE RULES
  1 Lead with the problem, not the stack.
  2 Numbers or it didn't happen.
  3 Name a gap before they find it.
  4 Include one thing you got wrong.
  5 NEVER CLAIM MORE THAN YOU BUILT.
```

---

# Part E — Five-page revision sheet

### Page 1 — Product and architecture

**Problem.** Itinerary planning = constraint satisfaction with fuzzy inputs. Users speak naturally; feasibility is arithmetic. LLMs: good at fuzzy, unreliable at arithmetic. Architecture splits on that seam.

**Flow.** Message → classify intent → (clarify | research → synthesize → validate → refine⟲2) → respond. Streams over WebSocket throughout.

**Three tiers.** Next.js/Vercel → FastAPI/Render → Postgres. MCP servers as a fourth tier of subprocesses.

**Layers in the backend.** Routers (HTTP) → dependencies (auth, session) → agent graph / repositories → database. Composition root in `main.py` `lifespan` with `AsyncExitStack`.

**Boundaries.** `parse_structured` for every LLM call. `call_tool` for every external API. `SessionDep` for the database. `ASGITransport` for HTTP in tests. **Four boundaries = four mocks = 102 affordable tests.**

**State.** Postgres (users, trips, conversations, messages) · LangGraph checkpointer (in-flight conversation; `MemorySaver` local / `AsyncPostgresSaver` prod, a Strategy chosen at startup) · browser (UI).

---

### Page 2 — Data, AI, and reliability

**Schema.** users →1:N trips →1:N conversations →1:N messages. UUID PKs. `ON DELETE CASCADE` **at the DB level, not just the ORM**. `hashed_password` nullable (Google-only accounts) → login guards `is None`. `email` UNIQUE = the account-linking key. `itinerary` JSONB.

**JSONB defence.** No query reads a Block without its Day. Normalising adds joins to buy an unused capability. Schema moved to Pydantic (`schemas/itinerary.py`, the SSOT, 7 consumers) — sound *only because there's one writer*. Trigger to revisit: cross-itinerary analytics, or a second writer.

**Normalization.** Relational tables in 3NF (trivially 2NF — single-column PKs). JSONB is a deliberate 1NF deviation. "Normalization's value is proportional to the redundancy it removes; there is none here."

**Structured outputs.** Grammar-constrained decoding — non-conforming output is *unreachable*, not just discouraged. **Guarantees shape, not semantics.** Hence the validator.

**Six rules.** not_empty · day_count · budget (10% buffer) · pacing (max 5/day) · time_ordering · meals. **Aggregating** Chain of Responsibility — all rules run, all issues collected. `is_valid` = no `error`-severity issues; warnings don't loop.

**Hallucination prevention.** structured outputs → deterministic weather/grounding attachment *after* synthesis → six validation rules → bounded refinement → `_carry_facts` preserving grounding across regeneration → `result or itinerary` fallback → MCP data as the only factual source.

**Degrade, don't fail.** `call_tool → str | None`. `asyncio.gather(return_exceptions=True)`. Partial research beats no itinerary.

**Model routing.** gpt-4o-mini for classification/routing/responding; gpt-4o for synthesis/refinement. Cost decision that's also correct engineering.

---

### Page 3 — Backend, security, and testing

**Async.** Concurrency, not parallelism. Workload = ~200 ms CPU, ~25 s waiting. **One blocking call stalls every concurrent request** — mine is bcrypt (~250 ms), fix is `asyncio.to_thread`.

**SQLAlchemy.** `pool_pre_ping=True` (stale pooled connections). `expire_on_commit=False` (else lazy reload → `MissingGreenlet` in async). `flush()` populates IDs without ending the transaction; `commit()` ends it. N+1 → `selectinload` for collections, `joinedload` for many-to-one; in async it's a loud error rather than silent slowness.

**Auth.** bcrypt cost 12, salt embedded in the hash, ~250 ms deliberately. JWT HS256, `algorithms=["HS256"]` allowlist defeats `alg:none`. Google **ID token flow** — verify signature *and audience*; audience is the step everyone skips and skipping it is a full auth bypass. Link accounts on **verified** email, key on `google_sub` (stable). Uniform credential failures (no user enumeration). **404 not 403**, enforced by filtering `user_id` in the query.

**Missing:** refresh tokens, revocation, rate limiting, security headers, auth logging.

**Injection.** SQLi impossible — parameterisation means the query is parsed *before* parameters bind. ORMs don't protect identifiers → allowlist dynamic `ORDER BY`. XSS — React escapes; **LLM output is untrusted input**, no `dangerouslySetInnerHTML`. CSRF — immune because bearer headers aren't ambient credentials; **a side effect of the localStorage choice, not a designed control**.

**Testing.** 102 tests. Pure functions (`validate`, `node_events`) need no mocks. Real Postgres, not SQLite (JSONB, UUID, CASCADE all differ; SQLite doesn't even enforce FKs by default). `dependency_overrides` for the session. `importlib.import_module` where a module name was shadowed. **Not tested:** e2e, load, evals.

---

### Page 4 — Frontend, deployment, and operations

**Frontend split.** TanStack Query = server state (stale, cacheable, invalidatable). Zustand = live turn (authoritative, synchronous), **seeded once on mount, never re-seeded.** The bug: refetch-on-focus re-seeded from a stale snapshot and reverted streamed messages. Zustand chosen for **selector subscriptions** — Context re-renders every consumer on every token.

**Contract.** Zod discriminated union + `safeParse` on WS events → unknown event types from a newer backend are ignored, not thrown. Forward compatibility, deliberate.

**WebSocket.** Auth at handshake, close **4401** on failure (client distinguishes auth from network). 7 event types. `node_events(node, update) -> list[dict]` is **pure**, so the whole protocol tests without a socket. Persist once at turn end, not per event.

**Docker.** `exec "$@"` → app becomes PID 1 → receives SIGTERM → graceful shutdown (without it: shell is PID 1, ignores it, SIGKILL after grace period). `PYTHONUNBUFFERED=1` → logs survive a kill (this is why the OOM log existed). `.dockerignore` excluded `mcp_servers/` → deploy failure #3.

**Render.** `render.yaml` = IaC. `sync: false` (dashboard secret) · `generateValue: true` (JWT secret — no human ever holds it) · `fromDatabase` (connection string). Migrations run in the entrypoint before `exec`. Region-scoped internal networking → deploy failure #4.

**Five failed deploys:** dockerfile path · CORS unset at boot · `.dockerignore` excluded MCP servers · DB in a different region · migrations not run. **Lesson: enumerate environment differences up front — filesystem, env vars, network, process supervision, startup order.**

**CI/CD.** CD without CI — deploys automatically, nothing runs the tests. **Code rolls back; migrations don't** → expand-contract only.

**Observability.** stdout only. No structured logs, metrics, alerts, tracing, or error tracking. "Logs told me what happened; a metric would have told me it was going to."

---

### Page 5 — Scale, decisions, gaps

**Scale tiers.** 100: cold starts. **1k: memory (MCP subprocesses).** **10k: in-process agent runtime** → queue + workers + Redis pub/sub. 100k: DB writes (checkpoints → Redis, a one-line change because it's a Strategy) + API quotas. 1M: shard by `user_id` — clean because every query is user-scoped, so no cross-shard joins.

**At 10M (design round).** 25 turns/s peak → 625 concurrent turns → cannot live in web processes. **Infra ≈ $80K/mo; LLM inference ≈ $1.2M/mo — cost is the design driver, not servers.** Levers: model routing, prompt caching (**static prefix first — caching works on prefixes**), semantic caching, bounded research context, refinement bound. Queue ⇒ at-least-once ⇒ **idempotency keys on turns** (the hole most designs have). Per-node checkpointing makes retry cheap. Separate WS gateway tier (sockets can't be drained like HTTP).

**Would refuse:** early microservices — shared DB and schema means distributed transactions bought for independent deploys nobody needs. **Would extract:** agent workers, because different resource profile. Split by scaling profile, not by noun.

**Eleven ADRs.** LangGraph · MCP · deterministic validation · JSONB · Render+Vercel · no Redis · **localStorage (weakest)** · Zustand+TanStack · swappable checkpointer · structured outputs only · model routing. Each names what it gave up.

**Six war stories.** OOM · five deploys · frontend reseeding · day counts · facts destroyed by refinement · untestable agents.

**Roadmap order.** Tier 1 (today): CI · error tracking · log swallowed exceptions · **validation-rate metric (highest value/effort — already computed, currently discarded)** · bcrypt off the loop. Tier 2 (before users): rate limiting · security headers · timeouts · structured logs + request IDs · evals. Tier 3 (product): opening-hours + drive-time rules · refresh tokens · httpOnly cookies · pagination · generated types · accessibility.

**Known bad code.** `except Exception: return None` in the pool (swallows my bugs) · bcrypt on the event loop · Pydantic/Zod hand-maintained in parallel · `ConversationState` unencapsulated · checkpoint purge outside the FK graph.

**Retrospective.** "I built the features first and the feedback loops second." Would keep: deterministic validation, the MCP boundary despite the cost, constrained hardware (it found a real bug a big machine would have hidden).

---

## The last thing to read before you walk in

You built a working system, deployed it, broke it, diagnosed it with a measurement, fixed it, and can explain every decision including the ones you'd reverse. That's the job.

**Lead with the problem. Give numbers. Name a gap before they find it. Admit the hypothesis you got wrong. And never claim more than you built.**

---

**Back to:** [`00-Table-of-Contents.md`](./00-Table-of-Contents.md)
