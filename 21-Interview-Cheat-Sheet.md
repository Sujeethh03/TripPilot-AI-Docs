# 21 — Interview Cheat Sheet

> **This is the file you read in the twenty minutes before the interview.** Numbers, names, one-liners. No explanations — those are in the other files. If something here doesn't immediately unfold into a full answer in your head, go back and reread the source file before the interview, not during it.

---

## The 30-second pitch

> "TripPilot is a conversational AI travel planner for Indian trips. You describe your trip in plain language and a LangGraph agent team asks clarifying questions, researches real places and weather through MCP tool servers, builds an hour-by-hour itinerary, and validates it with deterministic Python rules — never the LLM — before streaming it to you over a WebSocket. FastAPI backend on Render, Next.js frontend on Vercel. Portfolio project, one user, deployed and working."

---

## Numbers to know cold

| Number | What it is |
|---|---|
| **7** | Agent nodes in the graph |
| **6** | Deterministic validation rules |
| **2** | `MAX_REFINEMENTS` — the loop bound |
| **2** | `_MAX_CONCURRENT_CALLS` — the MCP semaphore |
| **5** | `_MAX_PLACE_QUERIES` |
| **4** | `_RESULTS_PER_QUERY` (so 20 places max) |
| **5** | `MAX_ACTIVITIES_PER_DAY` (pacing rule) |
| **10%** | `BUDGET_BUFFER` |
| **12** | bcrypt cost factor (~250 ms) |
| **102** | Tests |
| **4** | Database tables |
| **4** | Things to mock in tests |
| **512 MB** | Render free tier cap |
| **~30 → 3** | Subprocesses, before → after the OOM fix |
| **~1.6 GB → 174 MB** | Measured RSS, before → after |
| **152 MB** | App idle RSS |
| **~420 MB** | Estimated peak under load |
| **5** | Failed deploys before one succeeded |
| **4401** | WebSocket close code for auth failure |
| **7** | WebSocket event types |
| **20–30 s** | Planning turn duration |
| **~200 ms** | Actual CPU time per turn (the rest is waiting) |

---

## File → what lives there

| File | Contains |
|---|---|
| `app/config.py` | Settings singleton, `_use_asyncpg_driver`, `postgres_dsn` |
| `app/main.py` | `lifespan`, `AsyncExitStack`, checkpointer strategy, CORS |
| `app/api/deps.py` | `SessionDep`, `CurrentUser`, `get_current_user` |
| `app/core/security.py` | bcrypt + PyJWT, pure functions |
| `app/agents/graph.py` | The 7-node StateGraph, `_route_after_validator` |
| `app/agents/state.py` | `ConversationState`, `add_messages`, `MAX_REFINEMENTS` |
| `app/agents/validation.py` | `RULES` list, `validate()` — **no LLM** |
| `app/agents/streaming.py` | `node_events()` — pure function |
| `app/mcp/client_pool.py` | **The semaphore. The OOM fix.** |
| `app/mcp/config.py` | Server registry, `_SAFE_ENV_KEYS` |
| `app/schemas/itinerary.py` | **The SSOT** — 7 consumers |
| `app/db/session.py` | `pool_pre_ping`, `expire_on_commit=False` |
| `frontend/hooks/use-chat-socket.ts` | WS lifecycle, 4401 handling, Zod `safeParse` |
| `frontend/store/chat.ts` | Zustand — live turn only, seeded once |

---

## The seven nodes

```
conversation_manager → (clarifier | researcher)
researcher → synthesizer → validator
validator → (refiner ⟲ max 2 | responder)
```

| Node | LLM? |
|---|---|
| conversation_manager | gpt-4o-mini |
| clarifier | gpt-4o-mini |
| researcher | **no** — MCP orchestration |
| synthesizer | gpt-4o |
| validator | **no — this is the point** |
| refiner | gpt-4o |
| responder | gpt-4o-mini |

---

## The six validation rules

`check_not_empty` · `check_day_count` · `check_budget` · `check_pacing` · `check_time_ordering` · `check_meals`

**Aggregating Chain of Responsibility** — every rule runs, all issues collected. `is_valid` keys only off `error` severity; warnings don't trigger the loop.

---

## One-liners that land

| Topic | Line |
|---|---|
| Core principle | "Never ask an LLM for a fact you can compute." |
| Architecture | "One boundary per kind of unreliability." |
| Structured outputs | "They guarantee shape, not semantics." |
| The OOM | "Unbounded fan-out is free until each coroutine owns an OS resource." |
| Semaphore scope | "The bound must cover the resource's lifetime, not just its use." |
| Schema | "Relational at the edges, document in the middle." |
| Normalization | "Its value is proportional to the redundancy it removes." |
| JWT | "Stateless buys scale and costs revocation." |
| OAuth | "The signature proves Google issued it; the audience proves it was for me." |
| CSRF | "I'm immune, but that's a side effect of my token storage, not a control I designed." |
| SQL injection | "Parameterisation works because parsing happens before binding." |
| Async | "Concurrency, not parallelism — and one blocking call stalls everything." |
| Queue | "It's about durability, not throughput." |
| Testing | "102 tests because there are only four things to mock." |
| Monitoring | "Logs told me what happened; a metric would have told me it was going to." |
| Git | "Atomic commits aren't tidiness — they're what makes bisect work." |
| Deployment | "Code rolls back; migrations don't." |
| Secrets | "You can't leak what you never held." |
| Constraints | "YAGNI is easier when the alternative doesn't fit in memory." |
| Extensibility | "Speculative extensibility is the most expensive complexity." |
| Retrospective | "I built the features first and the feedback loops second." |
| System design | "Infrastructure is $80K a month; inference is over a million." |

---

## The six war stories

| # | Story | Lesson |
|---|---|---|
| 1 | **MCP OOM** ← lead with this | Bound concurrency at the resource |
| 2 | Five failed deploys | Enumerate environment differences up front |
| 3 | Frontend reseeding | Every piece of state has one owner |
| 4 | Wrong day counts | Never ask an LLM for computable facts |
| 5 | Facts destroyed by refinement | Verified facts overwrite generated ones, last |
| 6 | Untestable agents | Testability is a design property |

**Story 1 in one breath:** stdio MCP = subprocesses; each call connected to all 5 servers; fan-out unbounded at ~6; 5×6=30 interpreters ≈ 1.5 GB vs 512 MB cap. Fixed: scope to one server + `Semaphore(2)` held across discovery *and* invocation. 30→3 procs, 1.6 GB→174 MB. **First hypothesis was wrong — I assumed heap, measured the payloads, found kilobytes.**

---

## The eleven ADRs

| # | Decision | Traded away |
|---|---|---|
| 1 | LangGraph | Dependency weight |
| 2 | MCP everywhere | ~50 MB per concurrent call |
| 3 | Deterministic validation | Only catches encoded rules |
| 4 | JSONB itineraries | DB-level constraints |
| 5 | Render + Vercel | 512 MB, cold starts, lock-in |
| 6 | **No Redis yet** | Repeated MCP cost |
| 7 | **JWT in localStorage** ← weakest | XSS = token theft |
| 8 | Zustand + TanStack | Two mental models |
| 9 | Swappable checkpointer | Postgres path untested |
| 10 | Structured outputs only | Provider lock-in |
| 11 | Model routing | Weaker routing model |

---

## NOT BUILT — say these out loud

| Missing | Trigger |
|---|---|
| Rate limiting ← **most exploitable** | Public exposure |
| Observability (metrics, alerts, tracing) | Any real user |
| CI gate | Now |
| Error tracking | Now |
| Evals for AI output quality | Before any prompt change |
| Redis (wired, unused) | Second instance (pub/sub), measured repeat rate (cache) |
| Refresh tokens / revocation | Real user data |
| Pagination | ~50 trips per user |
| E2E and load tests | Before trusting the memory ceiling |
| Timeouts, retries, circuit breakers | Now (timeouts are a latent outage) |
| Security headers (CSP, HSTS) | Public exposure |
| Opening-hours + drive-time rules (`validation.py:158`) | Top product item |

---

## Known bad code — name it before they find it

1. `except Exception: return None` in `client_pool.py` — swallows my own bugs. Needs a log line.
2. bcrypt blocking the event loop — needs `asyncio.to_thread`.
3. Pydantic and Zod schemas maintained by hand in parallel.
4. `ConversationState` is a shared surface with no enforced encapsulation.
5. Checkpoint rows purged best-effort in app code, outside the FK graph.

---

## Sharp technical details worth deploying

| Detail | Why it impresses |
|---|---|
| `algorithms=["HS256"]` defeats `alg: none` | Most people think it's boilerplate |
| Audience verification on the Google ID token | The most-skipped OAuth step |
| 404 not 403, enforced by the query filter | Structural, not remembered |
| `expire_on_commit=False` → avoids `MissingGreenlet` | The classic async-SQLAlchemy trap |
| `exec "$@"` → app is PID 1 → SIGTERM works | Almost nobody knows this |
| `PYTHONUNBUFFERED=1` → logs survive a kill | It's why I had the OOM log |
| Semaphore held across discovery **and** invocation | Shows you understand resource lifetime |
| Zod `safeParse` on WS events → forward compatible | Deliberate, not accidental |
| JSON numbers are float64 → >2^53 loses precision | Real production bug class |
| Prompt caching works on prefixes → static first | Non-obvious cost lever |
| Queue ⇒ at-least-once ⇒ idempotency keys required | The hole most designs have |
| Async turns silent N+1 into a loud error | Shows you know what async changes |

---

## Question → file

| They ask about | Read |
|---|---|
| The project, architecture, stack, DB, auth, JWT, OAuth, API | [`17`](./17-Interview-Questions-Part-1.md) |
| State, perf, concurrency, validation, APIs, caching, security, async, ORM, testing | [`18-Part-2`](./18-Interview-Questions-Part-2.md) |
| Git, CI/CD, env vars, logging, scale, JSON, behavioural | [`18-Part-3`](./18-Interview-Questions-Part-3.md) |
| "Design for 10M users" | [`19`](./19-System-Design-Expansion.md) |
| "Tell me about a hard bug" | [`14`](./14-Project-Challenges.md) |
| "Why did you choose X" | [`15`](./15-Design-Decisions.md) |
| "Show me the code" | [`16`](./16-Code-Walkthrough.md) |
| "What's next" | [`20`](./20-Future-Improvements.md) |

---

## The five rules for the room

1. **Lead with the problem, not the stack.**
2. **Numbers or it didn't happen.** 30→3, 1.6 GB→174 MB, 102 tests.
3. **Name a gap before they find it.** Every "not built" has a trigger.
4. **Include one thing you got wrong.** The heap hypothesis.
5. **Never claim more than you built.** One user. Portfolio project. Deployed and working.

---

**The single most important sentence in this entire knowledge base:**

> **There is exactly one way to fail an interview with this project: claim more than you built.**
