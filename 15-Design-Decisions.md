# 15 — Design Decisions (ADRs)

> **Executive summary.** This file records every significant architectural decision in TripPilot in ADR (Architecture Decision Record) format: context, options considered, decision, consequences, and what would make me revisit it. An ADR is not a defence of a choice — it's an honest record of a trade-off made under constraints. The constraints here were: solo developer, portfolio project, free-tier hosting (512 MB RAM), and a hard requirement that I be able to explain every line.
>
> **Interview value:** this is the highest-leverage file in the knowledge base. Interviewers rarely ask "what did you build"; they ask "why did you build it that way" and then push on the alternative you rejected. Every ADR below names the alternative and states honestly when it would have been better.

---

## 0. What an ADR is, and why use them

An ADR captures a decision *at the moment it was made*, including the information you didn't have. The format matters because it forces you to write down the rejected options — which is exactly the part interviewers probe and the part you forget six months later.

**The template used here:**

| Section | Purpose |
|---|---|
| Context | The forces at play. Constraints, requirements, what was already true. |
| Options | What was genuinely considered, not a strawman list. |
| Decision | What was chosen. |
| Consequences | Both good and bad. **An ADR with no negative consequences is a sales pitch, not an ADR.** |
| Revisit when | The concrete trigger that would change the answer. |

**The single most important habit:** every ADR names a condition under which the decision is wrong. A decision without a reversal condition is dogma.

---

## ADR-1 — LangGraph for orchestration

**Status:** Accepted

### Context

The system needs multiple specialised steps (understand the request → research real options → build an itinerary → validate it → fix problems) with **conditional routing** between them, **state carried across steps**, and **the ability to resume a conversation later**. A user says "5 days in Kerala," the system may need to ask a clarifying question and come back, then plan, then refine.

### Options considered

| Option | Assessment |
|---|---|
| **A plain `while` loop with if/else** | Simplest. Zero dependencies. But conversation state becomes an ad-hoc dict I hand-thread through every function, and resumption means I write my own serialisation. Routing logic ends up tangled with business logic. |
| **LangChain agents (AgentExecutor)** | Higher-level, less code. But control flow is implicit — the agent decides the sequence. I wanted the *topology* fixed and only the *routing decisions* dynamic. Hard to reason about, harder to test. |
| **LangGraph StateGraph** | Explicit nodes and edges. State is a typed `TypedDict`. Conditional edges are plain Python functions I can unit-test. Checkpointing is built in. |
| **A workflow engine (Temporal, Prefect)** | Genuinely better durability guarantees. Massively disproportionate for a solo portfolio project — an extra service to run, deploy, and explain. |

### Decision

LangGraph `StateGraph`, 7 nodes, with routing in pure functions.

### Why it earned its place

Three things I'd otherwise have built badly myself:

1. **Typed state with reducers.** `Annotated[list[AnyMessage], add_messages]` means message accumulation is declarative — nodes return partial updates and the framework merges them. Hand-rolled, this is where the mutation bugs live.
2. **Checkpointing as a strategy.** `MemorySaver` locally, `AsyncPostgresSaver` in production, selected at startup. Conversation resumption came nearly free, and swapping the backing store is a one-line change (see ADR-9).
3. **Testable routing.** `_route_after_validator` is a pure function of state:

```python
def _route_after_validator(state: ConversationState) -> str:
    report = state.get("validation")
    count = state.get("refinement_count", 0)
    if report is not None and not report.is_valid and count < MAX_REFINEMENTS:
        return "refine"
    return "end"
```

No LLM, no I/O, fully unit-testable, and the loop bound is visible in three lines.

### Consequences

**Good:** explicit topology I can draw on a whiteboard; per-node streaming via `astream(stream_mode="updates")` fell out naturally; state shape is type-checked.

**Bad:**
- A real dependency with its own release cadence and API churn.
- The state `TypedDict` is a shared mutable-ish surface — every node can read every field, so there's no enforced encapsulation between nodes. Discipline, not compiler.
- Debugging a graph is harder than debugging a call stack. The stack trace tells you which node, not how you got there.

### Revisit when

If the graph ever needed durable execution across process restarts *mid-node* (not just between turns), LangGraph's checkpointing isn't enough and a real workflow engine becomes correct.

---

## ADR-2 — MCP for every external API

**Status:** Accepted

### Context

The system needs Places, Weather, Directions, Buses, and Currency data. The obvious approach is an `httpx` call in a service function.

### Options considered

| Option | Assessment |
|---|---|
| **Direct HTTP calls from agent nodes** | Fewest moving parts. But every node needs API keys, every node needs its own retry/parse/error handling, and swapping a provider means editing agent logic. |
| **A thin internal client layer** | Better — one module per API, agents call the module. Standard, boring, works. |
| **MCP servers (FastMCP over stdio)** | Each API becomes a separate process exposing typed tools. Agents call tools by name through one pool. |

### Decision

MCP servers, one per external API, accessed only through `app/mcp/client_pool.py`. **Agents never call external APIs directly** — this is a hard rule in `CLAUDE.md`.

### Why

- **A uniform tool interface.** The LLM sees tools, not HTTP. Adding a provider means adding a server, not touching agent code.
- **Least-privilege secrets.** `app/mcp/config.py` defines `_SAFE_ENV_KEYS` and injects only the secrets a given server needs. The weather server never sees the Places key. In a monolith every module can read every key.
- **Process isolation.** A crashing or hanging provider client takes down a subprocess, not the API.
- **It's the emerging standard.** Portfolio value: MCP is what the ecosystem is converging on for tool interfaces.

### Consequences

**Good:** clean boundary, per-server secret scoping, provider swaps are local.

**Bad — and I'd lead with this in an interview:**
- **Stdio transport means subprocesses, and subprocesses cost ~50 MB each.** This directly caused the OOM incident in [`14-Project-Challenges.md`](./14-Project-Challenges.md) § Challenge 1. A thin HTTP client layer would never have had that failure mode.
- Latency overhead per call — process spawn is not free.
- More surface area to explain and deploy.

**Would I choose it again?** For a portfolio project demonstrating agentic architecture: yes, and the OOM story is genuinely more valuable than the bug cost. For a product optimising cost per request on constrained hardware: no — I'd use the thin client layer and keep the tool abstraction purely in-process. **That honest split is the answer interviewers want.**

### Revisit when

If per-call latency or memory becomes the binding constraint, the fix isn't abandoning MCP — it's switching stdio for a long-lived transport (HTTP/SSE) so servers are persistent processes rather than per-call spawns.

---

## ADR-3 — Deterministic validation, never LLM validation

**Status:** Accepted — **and the decision I'd defend hardest**

### Context

Generated itineraries must be *feasible*: right number of days, within budget, activities in time order, not overpacked, meals present. Something must check this.

### Options considered

| Option | Assessment |
|---|---|
| **Ask the LLM to self-check** | One extra call, no new code. But it's asking the unreliable component to grade itself, non-deterministic, untestable, and costs tokens. |
| **A second LLM as critic** | Better than self-check. Still non-deterministic, still costs money, still can't be unit-tested. |
| **Plain Python rules** | Deterministic, free, instant, trivially unit-testable. Only catches rules I write. |

### Decision

Plain Python. `app/agents/validation.py`, six rules, no LLM anywhere in the file.

```python
RULES: list[Rule] = [
    check_not_empty, check_day_count, check_budget,
    check_pacing, check_time_ordering, check_meals,
]

def validate(itinerary, trip=None) -> ValidationReport:
    issues = [issue for rule in RULES for issue in rule(itinerary, trip)]
    is_valid = not any(issue.severity == "error" for issue in issues)
    return ValidationReport(is_valid=is_valid, issues=issues)
```

### The design detail worth pointing out

This is a **Chain of Responsibility, but aggregating rather than short-circuiting.** The classic pattern stops at the first handler that handles the request. Here every rule runs and all issues are collected, because a user fixing their trip wants the full list, not one problem at a time. Deviating from the textbook pattern *for a stated reason* is a strong signal in an interview — it shows you know the pattern well enough to know when to bend it.

Also note the severity split: `is_valid` depends only on `error`-severity issues. `warning`s surface to the user without blocking. That's what lets the graph distinguish "must refine" from "worth mentioning."

### Consequences

**Good:** zero cost, zero latency, 100% reproducible, unit-testable as a pure function, and the loop bound (`MAX_REFINEMENTS = 2`) is explicit.

**Bad:** it only catches what I encoded. `validation.py:158` has TODOs for opening-hours and drive-time rules that need real MCP data threaded into the validator — genuine, acknowledged gaps. A critic LLM would catch fuzzier problems ("this itinerary is boring") that no rule of mine will.

### Revisit when

Never for factual constraints. If I wanted *qualitative* assessment — coherence, interest, theme fit — an LLM critic is the right tool, added **alongside** the deterministic rules, never replacing them.

---

## ADR-4 — JSONB for itinerary storage

**Status:** Accepted

### Context

An `Itinerary` is a deep nested structure: days → blocks, plus travel legs, hotel options, weather. Fully normalised it's roughly 5–6 tables. It is always read whole and always written whole.

### Options considered

| Option | Assessment |
|---|---|
| **Full normalisation** | Textbook-correct. Enables querying "all trips with a beach activity." Costs 5–6 tables, joins on every read, and a migration for every schema tweak. |
| **JSONB column** | One column. Read and write are single-row operations. Schema evolves without migrations. Loses column-level constraints and cheap cross-itinerary querying. |
| **A document store alongside Postgres** | Natural fit for the document. A second database to run, back up, and keep consistent — for one column. |

### Decision

JSONB on the `trips` table. Relational columns for everything queried or constrained (`user_id`, `status`, `budget`, `created_at`); JSONB for the itinerary document.

### Why this is defensible, not lazy

The honest interview framing: **normalisation optimises for querying parts independently; I never do that.** The itinerary is written whole by the Synthesizer and read whole by the API and the PDF exporter. There is no access pattern that reads one `Block` without its `Day`. Normalising would add joins to buy a capability I don't use.

**Crucially, the schema isn't lost — it's just enforced in a different place.** `app/schemas/itinerary.py` is the single source of truth, and every read validates through Pydantic. The guarantee moved from the database to the application boundary. That's a real trade-off (the DB will now accept garbage written by any other client), and it's acceptable because there is exactly one writer.

### Consequences

**Good:** no joins, no migration per schema tweak, the Pydantic model *is* the schema, `Itinerary` imported by all consumers (SSOT).

**Bad:**
- No FK integrity or CHECK constraints inside the document.
- Cross-trip queries into the JSON need GIN indexes and are slower than a relational equivalent.
- A malformed write is only caught on read.
- Analytics ("most popular destinations") is awkward.

### Revisit when

The trigger is concrete: **if I need to query across itinerary internals for analytics or search.** At that point I'd keep JSONB as the source of truth and add a projection — either generated columns with indexes for a few hot fields, or an ETL into a normalised analytics table. Not a rewrite.

---

## ADR-5 — Render over Replit / Heroku / raw cloud

**Status:** Accepted

### Context

Needed to host a Dockerised FastAPI app plus a managed Postgres, for free, with the least operational overhead.

### Options considered

| Option | Assessment |
|---|---|
| **Replit** | Fastest to a URL. But the runtime model fought the Docker image and the persistent-process requirements, and it reads as a prototype host. |
| **Heroku** | Mature, well-understood. No meaningful free tier any more. |
| **AWS ECS / GCP Cloud Run** | Most control, best CV keywords. Also VPCs, IAM, load balancers, and a week of work for one container. Disproportionate. |
| **Render** | Docker-native, free Postgres, `render.yaml` as infrastructure-as-code, one commit to deploy. |

### Decision

Render for the backend and database, Vercel for the Next.js frontend.

### Why the split

Vercel builds Next.js better than anything else — it's the framework's own platform, so App Router features, edge caching, and preview deployments work without configuration. Render handles the long-lived stateful backend that Vercel's serverless model is a poor fit for (WebSockets, in-process agent runtime). **Each platform runs the workload it's shaped for.**

### The IaC detail

`render.yaml` declares the whole stack. Worth knowing the three env-var forms:

| Form | Meaning |
|---|---|
| `sync: false` | Secret, set manually in the dashboard, never in git |
| `generateValue: true` | Render generates it (e.g. `JWT_SECRET`) — no human ever sees or leaks it |
| `fromDatabase:` | Wired from the managed DB's own connection string |

That means the repo contains a complete, reproducible description of the infrastructure with zero secrets in it.

### Consequences

**Good:** infrastructure in version control, deploy on push, free tier sufficient for a portfolio.

**Bad:** 512 MB RAM directly caused ADR-2's OOM incident; free instances cold-start after inactivity (first request ~30–50s); region-scoped internal networking bit me (deploy failure #4); and there's real vendor lock-in in `render.yaml`. The Docker image itself is portable, which limits the damage.

### Revisit when

Real users with real latency requirements. Cold starts alone would force a paid tier or a different host.

---

## ADR-6 — No Redis (yet), despite it being in the stack

**Status:** Accepted, with a known trigger

### Context

`docker-compose.yml` runs Redis and `render.yaml` can wire `REDIS_URL`. It is **not used in the application code.**

This is an important thing to be straight about in an interview. Do not claim caching you didn't build.

### Options considered

| Option | Assessment |
|---|---|
| **Add caching now** | Would look good. But no measured cache-worthy hot path exists at one user, and every cache adds an invalidation problem. |
| **Use it for sessions** | JWTs are stateless by design; adding Redis sessions would remove that property for no current benefit. |
| **Leave it wired but unused** | Honest, zero complexity, and the infrastructure is ready when the need is measured. |

### Decision

Leave it unused. Say so plainly.

### Why this is the right call under YAGNI

`CLAUDE.md` says "KISS and YAGNI win. Don't add abstractions until the second use case appears." A cache with no measured hit rate is speculative complexity that introduces staleness bugs in exchange for an unmeasured benefit.

### What I *would* cache, in priority order, once measured

| # | Candidate | Why | Trigger |
|---|---|---|---|
| 1 | MCP place-search results | Same destination queried repeatedly across users; results are stable for hours | Repeat query rate > ~20% |
| 2 | Weather lookups | Same city+date across users; upstream rate limits | Any external quota pressure |
| 3 | Redis pub/sub for WebSocket fan-out | **Not a cache** — needed the moment there's more than one backend instance | Second instance |

Note that #3 is the real one. It isn't performance, it's correctness: with two instances, a WebSocket connected to instance A can't receive events produced on instance B without a relay. See [`13-Scalability.md`](./13-Scalability.md).

### Consequences

**Good:** less to break, no invalidation bugs, honest.

**Bad:** repeated MCP calls cost latency and API quota that a cache would save today; and "we have Redis in compose but don't use it" needs explaining rather than being self-evident.

---

## ADR-7 — JWT in localStorage

**Status:** Accepted with reservations — **this is the weakest decision in the project and I say so**

### Context

The SPA needs to authenticate REST calls and a WebSocket connection against a separate-origin API.

### Options considered

| Option | XSS exposure | CSRF exposure | Works cross-origin | Works for WebSocket |
|---|---|---|---|---|
| **`localStorage` + `Authorization` header** | **Yes — readable by any injected script** | No (no ambient credentials) | Yes | Yes, token passed explicitly |
| **`httpOnly` cookie** | No — JS cannot read it | **Yes — needs SameSite + CSRF tokens** | Needs careful `SameSite=None; Secure` | Yes, sent automatically |
| **In-memory only** | Minimal — dies with the tab | No | Yes | Yes |

### Decision

`localStorage`, with the token attached as a bearer header by `frontend/lib/api.ts`.

### Honest reasoning

It's the simplest thing that works across a Vercel frontend and a Render backend on different origins, and it makes WebSocket auth explicit rather than relying on cookie behaviour that varies by browser and proxy.

**The trade is real: an XSS vulnerability becomes token theft.** `httpOnly` cookies would neutralise that at the cost of CSRF defence and cross-origin cookie configuration. I chose the risk I could reason about over the one requiring more moving parts.

**Mitigations actually in place:** React escapes by default; there is no `dangerouslySetInnerHTML` on LLM output (which is the highest-risk injection path in an AI app — the model can emit anything, so its output is untrusted input); tokens are short-lived; HTTPS everywhere.

**What's missing:** no refresh-token rotation, no revocation list. A stolen token is valid until expiry. For a real product with real user data, that's not acceptable.

### Revisit when

Any real user data. The production shape is `httpOnly` `SameSite=Lax` cookies for the REST API plus a short-lived ticket for the WebSocket handshake, with refresh-token rotation.

---

## ADR-8 — Zustand for client state, TanStack Query for server state

**Status:** Accepted, after a bug

### Context

The frontend has two genuinely different kinds of state: data owned by the server (trips, conversations, history) and data owned by the browser session (streaming tokens, connection status, in-flight turn).

### Options considered

| Option | Assessment |
|---|---|
| **React Query only** | Great for server state, wrong shape for a token stream arriving over a WebSocket |
| **Zustand only** | Great for local state, means hand-writing caching, refetching, staleness, invalidation |
| **Redux Toolkit** | Handles both. Considerable boilerplate for a project of this size, and RTK Query is still a separate concept to learn. |
| **Both, with a strict boundary** | Each library does what it's best at. Requires a clear ownership rule. |

### Decision

Both — with the ownership rule stated explicitly:

| Store | Owns | Refetches? |
|---|---|---|
| TanStack Query | Server-persisted resources | Yes, normally |
| Zustand | The live turn only | **Seeded once on mount, never re-seeded** |

### Why the rule is written down

Because I got it wrong first. Query refetch-on-focus re-seeded the Zustand store from a server snapshot that predated the current turn, silently reverting messages the user had just watched stream in. Full story in [`14-Project-Challenges.md`](./14-Project-Challenges.md) § Challenge 3.

The lesson generalises: **using two state libraries is fine; leaving the boundary implicit is not.** The bug wasn't the architecture, it was the undocumented overlap.

### Consequences

**Good:** each library used idiomatically; server caching for free; live streaming stays synchronous and simple.

**Bad:** two mental models for a new contributor; the boundary is convention, not compiler-enforced — nothing stops someone writing server data into Zustand tomorrow.

---

## ADR-9 — Checkpointer as a swappable strategy

**Status:** Accepted

### Context

LangGraph needs somewhere to persist conversation state. Local development wants zero setup; production needs durability across restarts.

### Decision

Select the checkpointer at startup in `main.py`'s `lifespan`, managed by an `AsyncExitStack`:

- `MemorySaver` when no database is configured (local, tests)
- `AsyncPostgresSaver` in production

### Why this is worth a whole ADR

Two things fall out of it:

1. **`AsyncExitStack` handles cleanup uniformly** regardless of which checkpointer was chosen. Both are async context managers; the stack unwinds them on shutdown without branching in the teardown path.
2. **It is the Strategy pattern at the exact granularity where it earns its place** — one interface, two implementations, chosen once at composition root. When scaling pressure arrives, moving checkpoints to Redis is a third implementation and a one-line change, not a refactor. That's the payoff, and it's why [`13-Scalability.md`](./13-Scalability.md) can propose that move so casually.

**Consequence (bad):** tests running against `MemorySaver` don't exercise the Postgres serialisation path, so a serialisation bug could reach production untested.

---

## ADR-10 — Structured outputs as the only LLM boundary

**Status:** Accepted

### Context

Every LLM call must return parseable, schema-conforming data. Free-text-plus-JSON-parsing is the classic failure source.

### Decision

Every LLM call goes through a single `parse_structured` function using OpenAI structured outputs with a Pydantic model as `response_format`.

### Why

Structured outputs are **grammar-constrained decoding** — the model is prevented at sampling time from emitting tokens that would violate the schema. This is categorically stronger than prompting for JSON and parsing hopefully: it's not "the model usually complies," it's "non-conforming output is unreachable."

And the single-function boundary buys the testing seam from [`14-Project-Challenges.md`](./14-Project-Challenges.md) § Challenge 6 — mock one function, mock every LLM interaction in the project.

### Consequences

**Good:** no JSON parse errors, one mock point, schema and code can't drift.

**Bad:** OpenAI-specific (`CLAUDE.md` fixes the provider, so this is accepted rather than accidental); constrains the model's shape but **not its semantics** — which is precisely why ADR-3's deterministic validation still has to exist. Structured outputs guaranteed I'd get an array of days; only Python could guarantee there were five of them.

---

## ADR-11 — Model routing: gpt-4o-mini vs gpt-4o

**Status:** Accepted

### Context

Not every node needs the same capability. Routing a conversation is easy; synthesising a coherent multi-day itinerary is not.

### Decision

`gpt-4o-mini` for classification and routing; `gpt-4o` for synthesis and refinement.

### Why

Cost scales with model on every call, and the cheap model is *sufficient* for constrained classification tasks — especially when structured outputs already guarantee the output shape. Spending frontier-model tokens on "is this a clarification or a planning request?" is waste.

**Consequence:** routing quality is now capped by the cheaper model. A misroute sends a planning request down the clarification path. Mitigated by the fact that structured outputs constrain the decision to a `Route` enum, so the failure is a *wrong* valid choice, never an unparseable one — and the user can simply reply again.

---

## Decisions summary

| ADR | Decision | Main trade-off accepted |
|---|---|---|
| 1 | LangGraph | Dependency weight for explicit topology + free checkpointing |
| 2 | MCP everywhere | Subprocess memory cost for clean boundaries + secret scoping |
| 3 | Deterministic validation | Only catches encoded rules, for perfect reproducibility |
| 4 | JSONB itineraries | No DB-level constraints, for no joins and no migrations |
| 5 | Render + Vercel | 512 MB cap and vendor lock-in, for free IaC deploys |
| 6 | No Redis yet | Repeated MCP cost, for zero invalidation complexity |
| 7 | JWT in localStorage | XSS→token theft, for cross-origin and WebSocket simplicity |
| 8 | Zustand + TanStack | Two mental models, for idiomatic use of each |
| 9 | Swappable checkpointer | Untested Postgres path in tests, for one-line prod/dev swap |
| 10 | Structured outputs only | Provider lock-in, for zero parse errors and one mock seam |
| 11 | Model routing | Weaker routing model, for materially lower cost |

---

## Interview questions on this file

**Q: Which of these decisions do you most regret?**
ADR-7, JWT in localStorage. It's the one where I chose implementation simplicity over the more secure option, and the mitigation is "don't have an XSS," which isn't a control. For anything with real user data I'd move to `httpOnly` cookies with refresh rotation.

**Q: Which decision would you defend hardest?**
ADR-3. "Never ask an LLM for a fact you can compute" is the principle that makes the whole system trustworthy, and it's the one that generalises furthest beyond this project.

**Q: You used MCP and it caused your worst bug. Was it wrong?**
For this project's goals, no — and I'd rather have the bug and the fix than neither. For a cost-sensitive product on constrained hardware, yes, a thin in-process client layer would have been correct. The determining factor is whether process isolation and per-server secret scoping are worth ~50 MB per concurrent call, and that depends entirely on the deployment budget.

**Q (follow-up): How do you decide when to add complexity?**
When there's a measurement, not an intuition. ADR-6 is the clearest case — Redis is sitting right there, adding it would look impressive, and I didn't, because I have no measured hot path. Each of my "not built" items has a named trigger metric.

**Q (follow-up): What's the difference between an ADR and documentation?**
Documentation says what the system does. An ADR says what it *could* have done and why it doesn't. The rejected options are the content.

---

**Next:** [`16-Code-Walkthrough.md`](./16-Code-Walkthrough.md) — these decisions traced through actual code, line by line.
