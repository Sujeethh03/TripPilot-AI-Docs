# 17 — Interview Questions, Part 1

> **Executive summary.** Nine core questions — project, architecture, stack, database, normalization, authentication, JWT, OAuth, API design — each answered in the full nine-part format: beginner, intermediate, and advanced answers; what the interviewer is really evaluating; common mistakes; follow-ups with answers; the rehearsed 2–5 minute version; the whiteboard explanation; and the production perspective.
>
> **How to use this.** Do not memorise the advanced answers first. Learn the beginner answer until it's automatic, then layer up. In a real interview you start at intermediate and let their follow-ups pull you to advanced — **volunteering the advanced answer to an easy question reads as rehearsed, not as competent.**
>
> **The one rule that overrides everything here:** never claim more than you built. Every "NOT BUILT" label in this knowledge base is there to be said out loud.
>
> **Part 2:** [`18-Interview-Questions-Part-2.md`](./18-Interview-Questions-Part-2.md) covers the remaining 27 questions.

---

## Q1 — "Walk me through your project."

### 1. Beginner answer

TripPilot is an AI travel planner for trips in India. You describe your trip in plain English — "5 days in Kerala, ₹20,000, I like waterfalls and street food" — and it asks clarifying questions, looks up real places and weather, and builds an hour-by-hour itinerary you can refine by chatting with it.

### 2. Intermediate answer

It's a FastAPI backend with a Next.js frontend. The interesting part is the backend: a LangGraph state machine with seven agent nodes. A conversation manager classifies what you want, a researcher pulls real data from external APIs, a synthesizer builds the itinerary, and a validator checks it. If validation fails, it loops back to a refiner — at most twice — and then responds. Everything streams to the browser over a WebSocket so you watch it work instead of waiting.

Two design choices carry the project: **every external API is wrapped in an MCP server** so agents never make HTTP calls directly, and **the validator is plain Python, not an LLM**, because you should never ask a language model for a fact you can compute.

### 3. Advanced answer

The core problem is that itinerary planning is a **constraint satisfaction problem with fuzzy inputs**. Users express preferences in natural language, but feasibility is hard arithmetic — does this fit the budget, are there enough hours in the day, are the activities in time order. LLMs are good at the fuzzy half and unreliable at the hard half. So the architecture splits along that seam.

The LLM generates *structure and content*: it produces an `Itinerary` object through OpenAI structured outputs, which is grammar-constrained decoding — non-conforming output is unreachable at the sampling level, not just discouraged by the prompt. But structured outputs guarantee *shape*, not *semantics*. I get an array of days; I don't get five of them.

So facts are handled deterministically in two places. The synthesizer overwrites weather and place grounding from real MCP data *after* generation, so attachment always wins. And the validator runs six pure-Python rules and emits typed issues; `error` severity routes the graph back to the refiner with the specific complaint attached, bounded at two iterations by `MAX_REFINEMENTS`.

The whole thing runs on a 512 MB free tier, which produced the most interesting engineering problem in the project — MCP uses stdio transport, so every tool call spawns a subprocess, and unbounded fan-out across five registered servers was allocating about 1.5 GB. Scoping calls to one server and adding a semaphore took peak from ~30 processes to 3.

### 4. What the interviewer is evaluating

| Signal | How they read it |
|---|---|
| Can you compress? | If you can't do 60 seconds, you don't understand your own system |
| Do you lead with the problem? | Engineers who lead with tech stack are describing a tutorial, not a product |
| Is there one interesting thing? | They're deciding what to drill into next — **give them the hook you want** |
| Scope honesty | Wildly oversold scope is checkable in five follow-ups |

### 5. Common mistakes

- **Starting with "so I used FastAPI, PostgreSQL, Redis..."** — nobody asked for the stack. Lead with what it does and who it's for.
- **Going nine minutes.** Two minutes maximum unless invited longer.
- **Listing every feature** instead of naming the one architectural idea worth discussing.
- **Claiming users.** You have one user. Say "portfolio project" and move on; it costs you nothing and lying costs you everything.
- **Not planting a hook.** End on the thing you *want* the next question to be about.

### 6. Follow-up questions you will get

**"Why agents instead of one big prompt?"**
Because the steps have different reliability requirements and different failure modes. Research needs real data, synthesis needs creativity, validation needs determinism. One prompt means one failure mode for all three, and no way to retry just the broken part. Separate nodes let me put an LLM where judgment helps and plain Python where it doesn't.

**"What does the validator actually check?"**
Six rules: not empty, day count matches the request, budget within a 10% buffer, no more than 5 activities per day, blocks in time order, and meals present. Each returns a list of typed issues with a severity. `is_valid` keys only off `error`, so warnings inform without triggering a loop.

**"Is it live?"**
Yes — backend on Render, frontend on Vercel, with one user, me. It works end to end and I can demo it.

**"What's the hardest part?"**
The out-of-memory incident. [`14-Project-Challenges.md`](./14-Project-Challenges.md) § Challenge 1.

### 7. Best interview answer (2 minutes, rehearsed)

> "TripPilot is a conversational travel planner for Indian trips. You say something like '5 days in Kerala, 20,000 rupees, waterfalls and street food,' and it asks a clarifying question or two, researches real places and weather, and builds an hour-by-hour itinerary you can then refine by just talking to it.
>
> Architecturally it's a LangGraph state machine with seven nodes. A conversation manager decides whether it has enough information or needs to ask; a researcher fans out to external data sources; a synthesizer builds the itinerary; a validator checks it's actually feasible; and if it isn't, it loops to a refiner, at most twice, before responding. It all streams over a WebSocket so the user watches the agent work rather than waiting on a spinner.
>
> The two decisions I'd defend hardest: first, the validator is plain Python, not an LLM. Day counts, budget totals, time ordering — those are arithmetic, and asking a model to check arithmetic is asking the unreliable component to grade itself. Second, every external API is wrapped in its own MCP server, so agents call tools rather than making HTTP calls. That gives me per-server secret scoping and lets me swap a data provider without touching agent code.
>
> It's deployed and working — backend on Render, frontend on Vercel — with one user, me. It's a portfolio project. The most interesting engineering problem was that it kept getting OOM-killed on a 512 meg instance, which turned out to be a subprocess-multiplication problem I'm happy to walk through."

**That last sentence is the hook.** It hands them the question you most want to answer.

### 8. Whiteboard explanation

Draw exactly this, left to right, while talking:

```
Browser ──WebSocket──> FastAPI ──> LangGraph
                                      │
              ┌───────────────────────┼───────────────────────┐
              │                       │                       │
        Conversation             Researcher              Synthesizer
         Manager  ──clarify──> (MCP servers)                  │
              │                       │                       ▼
              └───────────────────────┘                  Validator
                                                              │
                                              invalid & <2 ───┴─── valid
                                                    │              │
                                                 Refiner ──────> Responder
                                                                   │
                                                          Postgres ┘
```

**Narration order:** the box (browser → API), the pipeline (left to right), then the loop back from validator to refiner — and say "bounded at two" as you draw that arrow. The bound is what makes it an engineered cycle rather than an infinite one, and drawing it unprompted is a strong signal.

### 9. Production perspective

At real scale the shape changes in three ways. The agent run moves out of the request process into a queue with workers, because a 30-second in-process turn doesn't survive deploys or autoscaling. WebSocket fan-out needs Redis pub/sub, because a socket on instance A can't receive events produced on instance B. And I'd need evals — a regression suite of prompts scored against expected properties — because right now I have no automated way to know if a prompt change made itineraries worse. All three are covered in [`13-Scalability.md`](./13-Scalability.md).

---

## Q2 — "Explain your architecture."

### 1. Beginner answer

Three tiers. A Next.js frontend on Vercel, a FastAPI backend on Render, and PostgreSQL for storage. The frontend talks to the backend over REST for normal operations and a WebSocket for the chat, and the backend runs the AI agents and talks to external APIs.

### 2. Intermediate answer

Layered backend: routers handle HTTP, dependencies handle auth and database sessions, services hold business logic, repositories hold data access. The agent system sits alongside as a LangGraph state machine that the WebSocket endpoint drives.

External APIs are behind MCP servers — separate processes exposing typed tools, accessed through one client pool. The rule is that agents never make HTTP calls; they call `call_tool(server, tool, args)`.

State lives in three places: PostgreSQL for users, trips, conversations, and messages; a LangGraph checkpointer for in-flight conversation state; and the browser for UI state.

### 3. Advanced answer

The architecture is organised around **one boundary per kind of unreliability.**

External APIs are unreliable, so they're behind MCP — process-isolated, with per-server secret scoping via `_SAFE_ENV_KEYS`, and every call returning `str | None` so a failure is missing data rather than an exception. The researcher uses `asyncio.gather(..., return_exceptions=True)` so one dead provider degrades the itinerary instead of killing the turn.

LLMs are unreliable, so every call goes through one `parse_structured` function with a Pydantic `response_format`, and every LLM-produced fact that *can* be computed is overwritten by Python afterwards. That single boundary is also the testing seam — mock one function, mock all model behaviour.

The database is a shared mutable resource, so it's behind an async session dependency with one transaction per request, `pool_pre_ping` for stale connections, and `expire_on_commit=False` because the default triggers implicit lazy loads that raise `MissingGreenlet` in async code.

The composition root is `main.py`'s `lifespan`, using `AsyncExitStack` so the checkpointer strategy — `MemorySaver` locally, `AsyncPostgresSaver` in production — unwinds correctly without branching in the teardown path.

What I'd call out as *not* done: there's no service layer worth the name for the trip endpoints, because the logic is thin enough that a service would be a pass-through. Adding one before it earns its place would be ceremony.

### 4. What the interviewer is evaluating

Whether you can hold the whole system in your head; whether the layers are real or cargo-culted; and whether you can name the boundaries and say what each protects against. **Anyone can say "layered architecture." The signal is being able to say what breaks if you remove a layer.**

### 5. Common mistakes

- Reciting layer names without saying what each *prevents*.
- Claiming patterns you didn't use ("we have a service layer") — one follow-up exposes it.
- Not being able to explain a data flow end to end.
- Describing an aspirational architecture instead of the one in the repo.
- Missing the AI layer entirely, which is the part they actually want to hear about.

### 6. Follow-ups

**"Why layers at all for a project this size?"**
Testability, mostly. Repositories that don't raise `HTTPException` can be tested without a web framework. Pure functions like `validate` and `node_events` can be tested without any infrastructure. The layering is what got me to 102 tests.

**"Where's your service layer?"**
Thin to absent for trips, because the logic is CRUD plus an ownership check. The agent nodes *are* the service layer for the interesting path. I'd rather have an honest missing layer than a pass-through one.

**"How do frontend and backend stay in sync?"**
They don't automatically, and that's a real gap. The Pydantic schemas and the Zod contracts are maintained in parallel by hand. Generating TypeScript types from the OpenAPI schema would remove the drift risk — it's on the improvements list.

### 7. Best answer (3 minutes)

> "It's three tiers, but the interesting structure is inside the backend, and the organising idea is one boundary per kind of unreliability.
>
> External APIs are unreliable, so they're behind MCP servers — separate processes exposing typed tools, with each server getting only the secrets it needs. Agents never call HTTP directly; they call `call_tool` and get back a string or None. A dead provider means a thinner itinerary, not a failed turn.
>
> LLMs are unreliable, so every model call goes through one function using structured outputs, and anything the model says that I can compute myself gets overwritten by Python. That's why the validator exists and why it has no LLM in it.
>
> Then normal web layering: routers for HTTP, dependency injection for auth and sessions, repositories for data access. Auth is a dependency, not an if-statement in the handler, so an endpoint is either typed as requiring a user or it isn't — which makes the security posture greppable.
>
> Everything is wired in one composition root, in the FastAPI lifespan, including the LangGraph checkpointer, which is a strategy — in-memory locally, Postgres in production.
>
> What I don't have is a real service layer for the CRUD endpoints, because the logic is thin enough that it'd be a pass-through. I'd add it when there's a second consumer."

### 8. Whiteboard explanation

Three columns, then the boundaries as vertical lines:

```
  CLIENT           │        SERVER            │      EXTERNAL
──────────────────┼──────────────────────────┼─────────────────
  Next.js          │  FastAPI routers          │  OpenAI
  TanStack Query   │    ↓ deps (auth, session) │    ↑ parse_structured
  Zustand          │  LangGraph (7 nodes)      │  MCP servers
                   │    ↓ repositories         │    ↑ call_tool
                   │  PostgreSQL               │  (subprocesses)
```

Then point at the two `↑` arrows and say: "these are the only two places the system talks to something it doesn't control, and each has exactly one function guarding it."

### 9. Production perspective

The layering survives scale; the process model doesn't. In production the agent runtime moves to workers behind a queue, MCP servers become long-lived HTTP services rather than per-call subprocesses, and the WebSocket layer needs a pub/sub relay. The boundaries stay in the same places — which is the point of putting them there.

---

## Q3 — "Why did you choose this tech stack?"

### 1. Beginner answer

Python for the backend because the AI ecosystem is Python. FastAPI because it's async and gives me automatic validation and API docs. Next.js and TypeScript on the frontend. PostgreSQL because it's the reliable default.

### 2. Intermediate answer

Each choice for a specific reason:

| Choice | Reason |
|---|---|
| **FastAPI** | Async-native (the workload is I/O-bound), Pydantic validation built in, native WebSocket support, dependency injection I use for auth |
| **LangGraph** | Explicit graph topology with typed state and free checkpointing — versus a hand-rolled loop where I'd write serialisation myself |
| **PostgreSQL** | Relational integrity where I need it, JSONB where I don't, and pgvector available if I add semantic search |
| **Next.js** | App Router, server components, and Vercel deploys it natively |
| **MCP** | Uniform tool interface, per-server secret scoping, provider swaps without touching agents |

### 3. Advanced answer

The stack follows from one property of the workload: **it is almost entirely I/O-bound waiting on other people's services.** A planning turn is maybe 200ms of my CPU and 25 seconds of waiting on OpenAI and external APIs. That makes async the right concurrency model — one process handles many concurrent turns because they're all parked on `await`. A thread-per-request framework would need a thread per waiting turn, and threads are ~8 MB of stack each, which on a 512 MB box is a hard ceiling.

FastAPI over Flask is therefore not a preference, it's a match to the workload. Over Django, the trade is real: Django would have given me an admin, an auth system, and an ORM for free, and I gave those up because Django's async story is still partial and the request/response model fits a WebSocket-driven agent loop poorly.

PostgreSQL over MongoDB is the one people expect me to justify given I'm storing a JSON document. The answer is that I have **both** shapes of data: users and trips are relational with foreign keys and cascades, and the itinerary is a document. Postgres does both; Mongo does one well. Choosing Mongo would mean giving up FK integrity to gain a document store I already have in JSONB.

The stack's genuine weakness is Python's CPU story. If I ever needed real computation per request — routing optimisation, for instance — the GIL becomes the constraint and I'd push that work out to a different runtime rather than fight it.

### 4. What the interviewer is evaluating

Whether choices were reasoned or copied from a tutorial. **The tell is whether you can name what you gave up.** Anyone can list advantages; only someone who actually chose can list the cost.

### 5. Common mistakes

- "It's popular" / "It's what I know." Both may be true and neither is an engineering reason — though "it's what I know, and for a solo project shipping matters more than optimality" is a *legitimate* answer if you say it that way.
- Not knowing the alternative. If you say "FastAPI over Django," expect to explain Django.
- Claiming benefits you don't use — "FastAPI is fast" when your bottleneck is a 25-second LLM call.
- Overselling. It's fine to say "Postgres because it's the boring correct default and I had no reason to deviate."

### 6. Follow-ups

**"Why not Django?"**
Batteries I'd have used: admin, auth, migrations. Batteries I'd have fought: partial async support and a request/response model that doesn't fit long-lived WebSocket agent turns. For a CRUD-heavy product I'd probably pick Django.

**"Why not MongoDB, since you store JSON?"**
Because I store both shapes. Users and trips need foreign keys and cascade deletes; the itinerary needs a document. Postgres gives me JSONB *and* relational integrity in one system. Mongo would cost me the integrity.

**"Why not Node for the backend?"**
The AI ecosystem — LangGraph, MCP adapters, the OpenAI tooling — is Python-first. Node would mean fighting for parity.

**"Would you use LangGraph again?"**
For a multi-step agent with conditional routing and resumable state, yes. For a single tool-calling loop it's overkill — that's a `while` loop and an OpenAI client.

### 7. Best answer (2.5 minutes)

> "The workload drove it. A planning turn is a couple hundred milliseconds of my CPU and twenty-plus seconds waiting on OpenAI and external APIs — it's almost purely I/O-bound. That makes async the right model, because one process can hold many concurrent turns that are all parked on await. A thread-per-request framework would need a thread per waiting turn, and on a 512 meg instance that's a hard ceiling.
>
> So FastAPI: async-native, Pydantic validation built in, native WebSockets, and dependency injection I use to make auth structural rather than an if-statement. Django would have given me an admin and an auth system for free, and I gave that up because its async story is still partial and its request model fits long-lived agent turns badly.
>
> Postgres because I have two shapes of data — relational users and trips with foreign keys and cascades, and the itinerary as a document. JSONB means one database does both. People ask why not Mongo; the answer is that Mongo would cost me referential integrity to give me a document store I already have.
>
> LangGraph because the agent flow has conditional routing and needs to resume across turns, and it gave me typed state and checkpointing rather than me hand-rolling serialisation.
>
> The honest weakness is Python's CPU story. If I needed real computation per request I'd be fighting the GIL, and I'd move that work to a different runtime rather than pretend Python was the answer."

### 8. Whiteboard explanation

Draw a two-column table live: **Chose** | **Gave up**.

| Chose | Gave up |
|---|---|
| FastAPI | Django's admin + batteries |
| Postgres JSONB | Mongo's native document ergonomics |
| LangGraph | Simplicity of a plain loop |
| MCP | ~50 MB per concurrent call |
| Render free tier | Cold starts, 512 MB |

**The right column is the whole point.** Filling it in unprompted is worth more than anything in the left.

### 9. Production perspective

Most of the stack survives. The parts that would change: Render's free tier is a portfolio decision, not a production one; MCP over stdio becomes MCP over HTTP with long-lived servers; and I'd add the observability layer that doesn't exist yet — structured logging, metrics, tracing — before I'd trust any of it with real traffic.

---

## Q4 — "Explain your database schema."

### 1. Beginner answer

Four tables. `users` holds accounts. `trips` belong to a user and hold the itinerary. `conversations` belong to a trip, and `messages` belong to a conversation. All the relationships are one-to-many, and deleting a user cascades to everything below.

### 2. Intermediate answer

```
users ──1:N──> trips ──1:N──> conversations ──1:N──> messages
```

- **`users`** — `id` (UUID PK), `email` (unique), `hashed_password` (nullable), `google_sub` (nullable, unique), timestamps
- **`trips`** — `id`, `user_id` (FK, ON DELETE CASCADE), destination, dates, budget, `status`, `itinerary` (JSONB, nullable)
- **`conversations`** — `id`, `trip_id` (FK cascade), `thread_id` for the LangGraph checkpointer
- **`messages`** — `id`, `conversation_id` (FK cascade), `role`, `content`, `created_at`

UUID primary keys throughout. `hashed_password` is nullable because Google-only accounts have no password, which is exactly the case the login endpoint has to guard.

### 3. Advanced answer

The schema is deliberately **relational at the edges, document in the middle.**

Anything I filter, join, or constrain on is a real column: `user_id`, `status`, `budget`, `created_at`. Anything read and written as an atomic whole is JSONB: the itinerary. There is no access pattern in the system that reads one `Block` without its `Day`, so normalising the itinerary into five or six tables would add joins to every read to buy a capability I never use. [`15-Design-Decisions.md`](./15-Design-Decisions.md) ADR-4 covers the trade.

The schema guarantee isn't lost, it moved: `app/schemas/itinerary.py` is the source of truth and every read validates through Pydantic. That's acceptable **because there is exactly one writer.** With multiple writers I'd want the database enforcing it.

Cascades are declared with `ondelete="CASCADE"` at the database level, not just in the ORM relationship. That matters because ORM-level cascades only apply when the deletion goes through the ORM — a `DELETE` from psql or a data migration would orphan rows. Integrity constraints belong in the database.

The `users` table encodes the account-linking model: `hashed_password` and `google_sub` are both nullable and independent, so an account can be password-only, Google-only, or both. A Google login for an existing email links rather than creating a duplicate, which is why `email` is unique and is the linking key.

### 4. What the interviewer is evaluating

Whether you designed the schema or accepted whatever the ORM produced. They're checking for: sensible keys, correct cardinality, deliberate nullability, and whether you can justify any denormalisation. **Nullable columns are the tell** — a candidate who can explain why `hashed_password` is nullable has thought about their auth model.

### 5. Common mistakes

- Not being able to explain a nullable column.
- Saying "I used JSONB because it's flexible" — flexibility is the *cost*, not the reason.
- Claiming 3NF while storing a JSON blob, without addressing it.
- Not knowing whether cascades are enforced by the ORM or the database. **This is a favourite follow-up.**
- Forgetting indexes exist.

### 6. Follow-ups

**"Why UUIDs over auto-increment integers?"**
Generatable client-side without a round trip, no row-count leakage in URLs, and no collisions when merging data across environments. The cost is 16 bytes versus 4, and worse index locality for random UUIDs — UUIDv7 would fix the locality by being time-ordered.

**"What indexes do you have?"**
Primary keys and the unique constraint on `email` give me B-trees automatically, and foreign keys are indexed. The one I'd add next is a composite `(user_id, created_at DESC)` on `trips`, because the dashboard query is "this user's trips, newest first" and that index serves both the filter and the sort from one structure.

**"What happens when you delete a user?"**
Postgres cascades to trips, then conversations, then messages. The LangGraph checkpoint rows are purged best-effort in application code, because they're not under my FK graph — that's a genuine loose end.

**"How would you query 'all trips that include a beach'?"**
Today: a GIN index on the JSONB and a containment query — works, but slower than relational. If that became a real feature I'd add a generated column or project into a normalised search table, keeping JSONB as the source of truth.

### 7. Best answer (2.5 minutes)

> "Four tables in a straight hierarchy: users own trips, trips own conversations, conversations own messages. UUID primary keys, foreign keys with database-level cascade deletes.
>
> The design principle is relational at the edges, document in the middle. Anything I filter or constrain on is a real column — user_id, status, budget, created_at. The itinerary itself is JSONB, because it's a deeply nested structure that I always read and write as a whole. There's no query in my system that fetches one activity block without its day, so normalising it into five or six tables would add joins to every read to buy a capability I never use.
>
> The trade-off is real: I lose column-level constraints inside the document. The schema didn't disappear, it moved to Pydantic at the application boundary, and that's only acceptable because there's exactly one writer.
>
> One detail I like: hashed_password is nullable, because Google-only accounts don't have one. That means the login endpoint has to explicitly guard the null case, otherwise you'd be comparing a password against nothing. And email is unique because it's the key I link accounts on — a Google login for an existing email links to that account rather than creating a duplicate.
>
> Cascades are declared at the database level, not just in the ORM relationships, so integrity holds even if a delete comes from psql rather than my application."

### 8. Whiteboard explanation

```
┌─────────┐      ┌─────────┐      ┌───────────────┐      ┌──────────┐
│  users  │1───N│  trips  │1───N│ conversations │1───N│ messages │
├─────────┤      ├─────────┤      ├───────────────┤      ├──────────┤
│ id PK   │      │ id PK   │      │ id PK         │      │ id PK    │
│ email U │      │ user_id │      │ trip_id FK    │      │ conv_id  │
│ hashed_ │      │ status  │      │ thread_id     │      │ role     │
│  pw NULL│      │ budget  │      └───────────────┘      │ content  │
│ google_ │      │itinerary│                             └──────────┘
│  sub NUL│      │  JSONB  │
└─────────┘      └─────────┘
     └──────── ON DELETE CASCADE ────────────────────────────┘
```

Then circle two things: the `NULL`s on the auth columns, and the `JSONB`. Those are the two decisions; everything else is standard.

### 9. Production perspective

At scale the first pressure is on `messages`, which grows fastest and is only ever read by recent-first slice. That wants a composite index on `(conversation_id, created_at DESC)` and eventually partitioning by time with old partitions archived. `trips` stays small per user. If I ever needed cross-trip analytics on itinerary contents, JSONB becomes the wrong shape for *that query* and I'd add a projection — not rewrite the primary store.

---

## Q5 — "Explain database normalization. Is your schema normalized?"

### 1. Beginner answer

Normalization is organising tables so each fact is stored once, to avoid duplication and update anomalies. The main forms are 1NF (atomic values, no repeating groups), 2NF (no partial dependency on part of a composite key), and 3NF (no transitive dependency — non-key columns depend only on the key).

My relational tables are in 3NF. The itinerary is deliberately denormalised into a JSONB column.

### 2. Intermediate answer

| Form | Rule | My schema |
|---|---|---|
| **1NF** | Atomic column values, no repeating groups | Relational columns yes; JSONB is intentionally non-atomic |
| **2NF** | 1NF + no partial dependency on part of a composite key | Trivially satisfied — all PKs are single-column UUIDs |
| **3NF** | 2NF + no transitive dependencies | Yes. No derived or dependent non-key columns. |
| **BCNF** | Every determinant is a candidate key | Yes, no overlapping candidate keys |

The three anomalies normalization prevents:
- **Update anomaly** — a fact stored twice, updated once, now inconsistent
- **Insert anomaly** — can't record a fact because unrelated required data is missing
- **Delete anomaly** — deleting a row destroys an unrelated fact

The itinerary JSONB doesn't create any of these, because it's owned by exactly one trip and duplicated nowhere.

### 3. Advanced answer

The important framing is that **normalization is a technique for eliminating redundancy, and its value is proportional to how much redundancy you'd otherwise have.** The itinerary is a private, singly-owned, whole-read document. It participates in no relationships. Normalising it wouldn't remove any duplication — there is none — it would only split one atomic read into six joined reads.

What normalising *would* buy is (a) column-level constraints and (b) the ability to query and index parts independently. I don't use (b) today, and (a) I get from Pydantic at the single write boundary. So the trade is: I accept losing database-enforced constraints in exchange for removing joins and removing a migration for every schema tweak.

Where I'd be wrong: if a second writer appeared — a batch job, an admin tool, another service — Pydantic at *my* boundary stops being a guarantee, and the constraint needs to live in the database. That's the trigger, and it's a design smell to watch for rather than a hypothetical.

It's also worth naming the opposite failure. Over-normalisation is a real cost, not a virtue: six tables, five joins, and an ORM that fires an N+1 query per day of the itinerary, all to store something nobody queries into. **Third normal form is a default, not a goal.**

### 4. What the interviewer is evaluating

This is a **theory + application** question, and most candidates only do one half. They can recite 1NF/2NF/3NF but can't say whether their own schema complies, or they describe their schema without the vocabulary. Doing both, and defending a *deliberate* violation, is the differentiator.

### 5. Common mistakes

- Reciting the normal forms and stopping.
- Saying "fully normalized" while storing JSON — they will notice.
- Not knowing BCNF exists.
- Treating denormalisation as a mistake to apologise for rather than a trade to justify.
- Not being able to give an example of an update anomaly.

### 6. Follow-ups

**"Give me a concrete update anomaly."**
If I stored the destination city name on every message instead of once on the trip, renaming the destination would need a write to every message row, and any missed row is now inconsistent. One fact, one place.

**"When would you deliberately denormalise?"**
Three cases: a document read and written whole (my itinerary); a read-heavy aggregate too expensive to compute per request (a cached count); and a snapshot that must not change when its source does — an invoice storing the price at purchase time, not joining to the current product price. That third one is important because it's denormalisation for *correctness*, not performance.

**"Isn't JSONB a 1NF violation?"**
Strictly, yes — the column isn't atomic. I'd argue it's atomic at the level the application cares about, since the itinerary is only ever manipulated as a unit. But I'd rather concede the point and defend the trade than pretend the column is atomic.

**"How do you enforce the itinerary's shape then?"**
Pydantic on every read and write. `app/schemas/itinerary.py` is the single definition, and the same model is passed to OpenAI as the structured-output schema — so the generation grammar, the validation, and the API serialisation can't drift apart.

### 7. Best answer (3 minutes)

> "Normalization is organising a schema so each fact lives in exactly one place. First normal form is atomic values with no repeating groups; second is no partial dependency on part of a composite key; third is no transitive dependency, so non-key columns depend on the key and nothing else. The point of all three is eliminating update, insert, and delete anomalies — the classic case being a fact stored in two rows, updated in one, and now permanently inconsistent.
>
> My relational tables are in 3NF, and trivially in 2NF because every primary key is a single UUID column, so there's no partial dependency possible.
>
> The itinerary is deliberately denormalised into JSONB, and I'd defend it this way: normalization's value is proportional to the redundancy it removes, and there is none here. The itinerary is owned by exactly one trip, duplicated nowhere, and always read and written as a whole. Normalising it into five or six tables wouldn't remove duplication — it would turn one row read into five joins to support queries I never make.
>
> What I do give up is column-level constraints inside the document. That guarantee moved to Pydantic at the write boundary, and that's only sound because there's exactly one writer. The moment a second writer exists — a batch job, an admin tool — the constraint needs to move back into the database, and that's the trigger I'd watch for.
>
> The general point is that 3NF is a sensible default, not a goal. Over-normalising is its own cost."

### 8. Whiteboard explanation

Write the two-column comparison:

```
NORMALIZED itinerary          DENORMALIZED (mine)
─────────────────────         ────────────────────
trips                         trips
  ├ days                        └ itinerary JSONB
  │   └ blocks
  ├ travel_legs               1 row read
  └ hotel_options             0 joins
                              schema in Pydantic
5 joins per read
migration per field change
constraints in DB
```

Then say the deciding line: **"no query in my system reads a block without its day."** That single sentence is the justification.

### 9. Production perspective

The production concern with JSONB is that bugs are found on read, not on write — a malformed document sits in the table until someone loads it. Mitigations: validate on write (I do), add a CHECK constraint on required top-level keys (cheap, I don't), and run a periodic job that loads and validates every document to catch drift after a schema change. For anything with real data I'd add the third.

---

## Q6 — "How does authentication work in your project?"

### 1. Beginner answer

Two ways to sign in: email and password, or Google. Either way you end up with a JWT, which the frontend stores and sends on every request as a bearer token. Passwords are hashed with bcrypt, never stored in plain text.

### 2. Intermediate answer

**Registration:** email plus password → bcrypt hash at cost factor 12 → user row → JWT returned.

**Login:** look up by email → guard `hashed_password is None` (Google-only accounts) → bcrypt verify → JWT.

**Google:** the frontend gets an ID token from Google, posts it to `/auth/google`, and the backend verifies the signature *and the audience*, then either links to an existing user by email or creates one.

**Every protected request** carries `Authorization: Bearer <jwt>`. `get_current_user` in `api/deps.py` decodes it with an algorithm allowlist and loads the user. It's a FastAPI dependency, so an endpoint that needs auth declares `user: CurrentUser` in its signature.

**WebSocket** authenticates at handshake and closes with code 4401 on failure.

### 3. Advanced answer

Four details carry the security of this design.

**bcrypt at cost 12.** The salt is generated per call and embedded in the output hash — there's no separate salt column, which is a common misconception. Cost 12 is roughly 250 ms, deliberately, because the entire point is making offline brute force expensive against a leaked database. That cost is also a live liability: it blocks the event loop, since it's called directly in an `async def`. The fix is `asyncio.to_thread`, and I know it's needed.

**The algorithm allowlist.** `jwt.decode(token, secret, algorithms=["HS256"])` — pinning this server-side defeats the `alg: none` class of attack, where an attacker rewrites the header to claim the token is unsigned. Trusting the token's own header for how to verify the token is circular, and the allowlist breaks the circle.

**Audience verification on the Google token.** Verifying the signature only proves *Google* issued it. Without checking `aud` matches my client ID, a token issued to any other Google app would be accepted — so anyone with a Google integration could authenticate as anyone. This is the single most commonly missed step in OAuth implementations.

**The uniform-failure invariant.** `_invalid_credentials()` returns the same error for unknown email, wrong password, and Google-only account. Different responses would be a user-enumeration oracle. The same principle drives 404-instead-of-403 on resource access: `_get_owned_trip` filters on `user_id` in the query, so "not yours" and "doesn't exist" are indistinguishable by construction rather than by remembering to write it that way.

What's missing, stated plainly: **no refresh-token rotation and no revocation list.** A stolen token is valid until it expires. And the token lives in `localStorage`, so an XSS becomes token theft — [`15-Design-Decisions.md`](./15-Design-Decisions.md) ADR-7 covers why, and why I'd change it for real user data.

### 4. What the interviewer is evaluating

Whether you understand auth or wired up a library. The probes are always the same: do you know hashing isn't encryption, do you know what a salt is for, do you know why JWTs can't be revoked, and can you name what your implementation is missing.

### 5. Common mistakes

- Saying passwords are "encrypted." **Encryption is reversible; hashing isn't.** This one word can end a security conversation badly.
- Not knowing where the salt lives.
- Claiming JWTs are "more secure" than sessions — they're *stateless*, which is a different property with its own costs.
- Not knowing that you can't revoke a JWT without adding state back.
- Skipping audience verification when describing OAuth.
- Not naming the localStorage risk before they do.

### 6. Follow-ups

**"Why bcrypt and not SHA-256?"**
SHA-256 is designed to be *fast*, which is exactly wrong for passwords — fast means billions of guesses per second on a GPU. bcrypt is deliberately slow with a tunable cost factor you raise as hardware improves, and it salts automatically. Argon2id is the modern preference and would be a straight upgrade.

**"How do you log someone out?"**
Client-side: delete the token. That's honest but incomplete — the token remains valid server-side until expiry. Real logout needs server state: a denylist of revoked JTIs in Redis, or short access tokens plus refresh tokens where revocation happens at refresh time. I have neither, and short expiry is the only mitigation.

**"What if the JWT secret leaks?"**
Every token becomes forgeable. Rotating the secret invalidates all sessions, which is the correct emergency response. Render generates the secret with `generateValue: true`, so no human has ever seen it and it isn't in git — that reduces leak paths but doesn't eliminate them.

**"Why 404 instead of 403?"**
403 confirms the resource exists, which leaks information — an attacker can enumerate valid IDs by response code. 404 for both cases means the response reveals nothing.

### 7. Best answer (3 minutes)

> "Two paths in, one token out. Email-password with bcrypt at cost factor 12 — the salt is generated per hash and embedded in the output, so there's no separate salt column, and the 250-millisecond cost is the point: it makes offline brute force against a leaked database expensive.
>
> The Google path takes an ID token from the frontend and verifies both the signature and the audience. The audience check is the part people skip, and it matters — verifying the signature only proves Google issued the token. Without checking it was issued to *my* client ID, a token from any other Google app would be accepted, which means anyone with a Google integration could sign in as anyone.
>
> Either path issues a JWT. It's decoded with an explicit algorithms allowlist, HS256 only, which defeats the alg-none attack where someone rewrites the header to claim the token is unsigned. Authorization is a FastAPI dependency rather than a check inside the handler, so an endpoint either declares it needs a user in its type signature or it's public — the security posture is greppable.
>
> Two invariants I'm deliberate about: every credential failure returns an identical error, so you can't enumerate registered emails; and accessing someone else's trip returns 404 rather than 403, because 403 confirms the resource exists. That one's enforced by filtering on user_id inside the query, so it's structural rather than something I have to remember.
>
> What I don't have: refresh-token rotation or revocation. A stolen token is valid until expiry, and the token's in localStorage, so an XSS is token theft. For real user data I'd move to httpOnly cookies with refresh rotation — that's the first thing I'd change."

### 8. Whiteboard explanation

```
REGISTER                    LOGIN                      GOOGLE
────────                    ─────                      ──────
email+pw                    email+pw                   Google ID token
   ↓                           ↓                             ↓
bcrypt(cost 12)             find by email              verify signature
   ↓                           ↓                        verify audience ★
INSERT user                 hashed_pw is None? ★              ↓
   ↓                           ↓ no                     link by email
   └──────────┬───────────  bcrypt verify              or create user
              │                ↓                             │
              └────────────────┴─────────────────────────────┘
                               ↓
                        JWT (HS256, exp)
                               ↓
              Authorization: Bearer  →  get_current_user
                                        decode(algorithms=["HS256"]) ★
```

The three ★ marks are the security decisions. Point at each and say one sentence. **Marking them is what separates "I drew my auth flow" from "I designed my auth flow."**

### 9. Production perspective

Production changes, in priority order: (1) move the token to an `httpOnly`, `SameSite=Lax`, `Secure` cookie with a short-lived WebSocket ticket for the handshake; (2) add refresh-token rotation with reuse detection, so a stolen refresh token is detectable; (3) rate-limit login and registration — currently **NOT BUILT**, and it's the most exploitable gap, since nothing stops credential stuffing; (4) move bcrypt off the event loop; (5) add auth event logging, because right now a brute-force attempt would leave no trace I could find.

---

## Q7 — "What is a JWT and how does it work?"

### 1. Beginner answer

A JSON Web Token is a signed token the server gives you after login. It has three base64url-encoded parts separated by dots: a header, a payload with claims like user ID and expiry, and a signature. The client sends it on each request, and the server verifies the signature to know it wasn't tampered with.

### 2. Intermediate answer

```
header.payload.signature

header:    {"alg": "HS256", "typ": "JWT"}
payload:   {"sub": "<user-uuid>", "exp": 1721568000, "iat": 1721564400}
signature: HMACSHA256(base64url(header) + "." + base64url(payload), secret)
```

**Base64url is encoding, not encryption — the payload is readable by anyone.** Never put secrets in it. The signature guarantees *integrity* (nobody altered it), not *confidentiality*.

The server doesn't store the token. It recomputes the signature with its secret; if it matches, the claims are trustworthy. That's the stateless property: any instance can verify any token with no database lookup and no shared session store.

### 3. Advanced answer

The real content of "stateless" is a trade: **you gain horizontal scalability and lose revocation.** Because there's no server-side record, there's nothing to delete. A token is valid until `exp`, full stop. Every revocation scheme works by adding state back — a denylist of JTIs, a short access token plus a refresh token where the refresh is the revocable thing, or a per-user `token_version` you bump. All three trade away some statelessness; you're choosing how much.

**HS256 versus RS256** is about who needs to verify. HS256 is symmetric — one secret both signs and verifies, so every verifier can also forge. Fine for me: one service does both. RS256 is asymmetric — an auth service holds the private key and any number of services verify with the public key, unable to mint tokens. The moment there's a second service verifying, RS256 is correct.

**The `alg: none` attack** is the classic JWT vulnerability and worth being able to explain precisely. The header declares the algorithm. A naive library reads the header to decide how to verify. Set `"alg": "none"`, strip the signature, and the library "verifies" successfully. The defence is the server-side allowlist — `algorithms=["HS256"]` — which is why that argument is not boilerplate. A related attack: if a server accepts both HS256 and RS256 and picks based on the header, an attacker can take the *public* RSA key, sign an HS256 token with it as the HMAC secret, and the server verifies it. Same root cause: trusting the token to describe how to check the token.

**Expiry is a security control with a UX cost.** Short expiry limits a stolen token's window and forces re-authentication; the refresh-token pattern exists to get both. My tokens are short-lived with no refresh, which is the honest middle: safer than long tokens, worse UX than a refresh flow.

### 4. What the interviewer is evaluating

JWT is one of the most-asked and most-misunderstood topics. They want: do you know it's signed, not encrypted; do you know revocation is the cost of statelessness; and can you name an attack. Those three answers separate "I've used JWTs" from "I understand JWTs."

### 5. Common mistakes

- **"JWTs are encrypted."** They are signed. The payload is trivially readable — decode one in front of them if you want to make the point.
- Putting sensitive data in the payload.
- "JWTs are more secure than sessions." They're stateless. Sessions are *easier to revoke*, which is a security advantage for sessions.
- Not knowing `alg: none`.
- Not knowing what `sub`, `exp`, `iat`, `aud`, `jti` mean.
- Claiming you can revoke a JWT without adding state.

### 6. Follow-ups

**"Where do you store it on the client, and why is that a risk?"**
`localStorage`, which means any injected script can read it — XSS becomes token theft. The alternative is an `httpOnly` cookie, which JS can't read, at the cost of CSRF exposure and cross-origin cookie configuration. I chose the risk I could reason about; for real user data I'd switch. ADR-7.

**"How would you implement logout properly?"**
Short access tokens (~15 min) plus a longer refresh token stored server-side. Logout deletes the refresh record, so the session dies within one access-token lifetime. Add reuse detection — if a refresh token is presented twice, assume theft and revoke the whole family.

**"What claims do you include?"**
`sub` (user id), `exp`, `iat`. Deliberately minimal — no email, no role. Anything in the payload is public, and anything in the payload is also *stale*, since it reflects state at issue time. Roles in a token mean a demoted user keeps their old role until expiry.

**"Is the signature enough to trust the payload?"**
It proves the payload wasn't modified since signing. It doesn't prove the claims were true then or now, and it doesn't prove the token belongs to the person presenting it — that's why transport security and short expiry matter.

### 7. Best answer (3 minutes)

> "A JWT is three base64url-encoded parts: header, payload, signature. The header says which algorithm, the payload holds claims like subject and expiry, and the signature is an HMAC over the first two with the server's secret.
>
> The most important thing about it is that base64url is encoding, not encryption — the payload is readable by anyone holding the token. The signature gives you integrity, not confidentiality. So no secrets in the payload; mine has just the user id, issued-at, and expiry.
>
> The server stores nothing. It recomputes the signature and if it matches, the claims are trustworthy. That's the stateless property, and it means any instance verifies any token with no shared session store — which is genuinely valuable when you scale horizontally.
>
> The cost is revocation. There's no server-side record, so there's nothing to delete — the token is valid until it expires. Every revocation scheme works by putting state back: a denylist, or short access tokens with revocable refresh tokens. You're choosing how much statelessness to trade away, and I currently trade none, which means logout is client-side only and a stolen token lives until expiry.
>
> The attack worth knowing is alg-none. The header declares the algorithm, so a library that reads the header to decide how to verify can be handed a token claiming it's unsigned, with the signature stripped — and it'll verify. The defence is pinning the algorithm server-side. In my code that's `algorithms=[\"HS256\"]` in the decode call, and it's a real control, not boilerplate. The general lesson is you never let the token tell you how to check the token."

### 8. Whiteboard explanation

```
eyJhbGciOiJIUzI1NiJ9 . eyJzdWIiOiJhYmMiLCJleHAiOjE3Mn0 . 4f3d9a...
└──── header ────┘   └────────── payload ──────────┘   └ signature ┘
      readable              readable ← NOT SECRET         verifies

server: HMAC(header + "." + payload, SECRET) == signature ?
        ↑ algorithm from ALLOWLIST, never from the header ★
```

Then write the trade underneath, which is the thing they're actually testing:

```
stateless  →  any instance verifies, no lookup  ✓
           →  cannot revoke                     ✗
```

### 9. Production perspective

The production shape is: 15-minute access tokens, refresh tokens in an `httpOnly` cookie with rotation and reuse detection, RS256 if more than one service verifies, `jti` on every token so individual revocation is possible, and auth events logged. Also worth knowing: **clock skew** between services will reject valid tokens at the boundaries, which is why libraries offer a leeway parameter — a real production bug that looks like random auth failures.

---

## Q8 — "How does OAuth work? Explain your Google login."

### 1. Beginner answer

OAuth lets a user log in with Google without giving me their Google password. Google authenticates them and hands back a token that proves who they are; I verify that token and create or find the matching account in my database.

### 2. Intermediate answer

My implementation uses the **ID token flow**, which for a pure sign-in use case is the simpler half of OpenID Connect:

1. The frontend uses Google's SDK; the user consents.
2. Google returns a signed **ID token** (a JWT) containing `sub`, `email`, and `aud`.
3. The frontend posts it to `POST /api/v1/auth/google`.
4. The backend verifies the signature against Google's public keys **and verifies `aud` matches my client ID**.
5. Look up by `google_sub`; if not found, look up by `email` and link; otherwise create a user.
6. Issue my own JWT. From that point Google is out of the picture.

**OAuth 2.0 is authorization; OpenID Connect is the authentication layer on top of it.** The ID token is OIDC's contribution — OAuth alone gives you an access token for calling APIs, not a statement about who the user is.

### 3. Advanced answer

The distinction that matters is **ID token flow versus authorization code flow.**

| | ID token flow (mine) | Authorization code flow |
|---|---|---|
| What the client receives | A signed identity assertion | A one-time code |
| Backend does | Verifies the token | Exchanges code + client secret for tokens |
| Can call Google APIs later? | No | Yes, via access + refresh tokens |
| Client secret involved? | No | Yes, server-side only |
| Right for | Pure sign-in | Sign-in plus ongoing API access |

I only need identity, so the ID token flow is correct and simpler. If I later wanted to read the user's Google Calendar to check their availability, I'd need the code flow — **with PKCE**, which exists because a public client can't keep a secret, so it proves the client redeeming the code is the one that requested it, defeating code interception.

**Audience verification is the security core.** Google's signature only proves Google issued the token. Every Google-integrated application on earth holds tokens signed by the same keys. Without checking `aud == my_client_id`, I would accept a token issued to a completely different app — meaning any developer with a Google integration could mint a session as any of my users. This is the most commonly skipped check in OAuth implementations and the one I'd raise unprompted.

**Account linking is a subtle correctness and security question.** I link by verified email. That's sound *only because Google asserts the email is verified* — linking on an unverified email from any provider is an account-takeover vector: register with someone's email at a provider that doesn't verify, then link into their existing account. So the rule is: link only on a provider-verified email, and store `google_sub` as the durable identifier, because email can change and `sub` never does.

`hashed_password` being nullable is the schema consequence of all this, and the login endpoint's `hashed_password is None` guard is the code consequence — without it you'd be comparing a submitted password against nothing.

### 4. What the interviewer is evaluating

Whether you understand the protocol or copied a tutorial. The two probes are always: what's the difference between OAuth and OpenID Connect, and what exactly do you verify on the token. Getting audience verification right is the strongest single signal available on this question.

### 5. Common mistakes

- Conflating OAuth with authentication. OAuth 2.0 is authorization; OIDC adds identity.
- Verifying the signature but not the audience.
- Trusting the email claim without checking `email_verified`.
- Linking accounts on an unverified email.
- Storing email as the identity key instead of `sub`.
- Not knowing which flow you implemented.

### 6. Follow-ups

**"Why not the authorization code flow?"**
I only need identity, not ongoing API access. The code flow's extra round trip and client-secret handling would buy me a capability I don't use. If I added calendar integration, I'd switch.

**"What is PKCE and why does it exist?"**
Proof Key for Code Exchange. A public client — SPA or mobile app — can't hold a client secret, so an intercepted authorization code could be redeemed by an attacker. PKCE has the client generate a random verifier, send its hash with the auth request, and present the verifier at redemption. Only the original requester can redeem the code.

**"What if the user's Google email changes?"**
I key on `google_sub`, which is stable for the life of the account, so the login still works. The stored email would go stale — I'd update it from the token on each login.

**"Someone has a password account and then signs in with Google. What happens?"**
Lookup by `google_sub` misses, lookup by email hits, and I link `google_sub` onto the existing user. They can now sign in either way. **That's only safe because Google verified the email** — otherwise it's account takeover.

**"What's the risk if you skip audience verification?"**
Complete authentication bypass. Anyone who can obtain a Google ID token for a user from any other application could present it to me and I'd accept it.

### 7. Best answer (3 minutes)

> "First, the terminology: OAuth 2.0 is an authorization framework — it's about delegated access to resources. OpenID Connect is the identity layer on top of it, and the ID token is what OIDC adds. For sign-in, OIDC is what you actually want.
>
> I use the ID token flow. The frontend gets a signed ID token from Google, posts it to my backend, and I verify it. That's the right flow because I only need to know who the user is — I never call Google APIs on their behalf. If I wanted to read their calendar, I'd need the authorization code flow with PKCE, which involves exchanging a code for access and refresh tokens using a client secret.
>
> The verification is where the security is. I check the signature against Google's public keys, and I check the audience matches my client ID. The audience check is the one people skip and it's the one that matters most — the signature only proves Google issued the token, and every Google-integrated app in the world holds tokens signed by the same keys. Without the audience check I'd accept a token issued to someone else's application, which means any developer with a Google integration could sign in as any of my users. That's a full authentication bypass.
>
> Then account resolution: look up by Google's subject identifier, which is stable and never changes. If that misses, look up by email and link. Linking on email is only safe because Google asserts the email is verified — if I linked on an unverified email from a provider that doesn't check, that's an account takeover vector.
>
> After that Google is out of the loop entirely. I issue my own JWT and the session is mine. That's why hashed_password is nullable in my schema, and why my login endpoint explicitly guards the null case."

### 8. Whiteboard explanation

```
Browser ──1── Google consent screen
        ←─2── ID token (JWT: sub, email, email_verified, aud)
        ──3── POST /auth/google {id_token}
                     │
              Backend verifies:
                • signature vs Google's public keys
                • aud == MY_CLIENT_ID          ★ the critical one
                • email_verified == true       ★ before linking
                     │
              find by google_sub
                 ├ hit  → that user
                 └ miss → find by email
                            ├ hit  → LINK google_sub
                            └ miss → CREATE user (hashed_password = NULL)
                     │
              issue MY jwt ──4──> Browser
```

Draw the two ★ lines in a different colour if you have one. Then say: "after step 4 Google is gone — the session is entirely mine."

### 9. Production perspective

Production hardening: cache Google's JWKS with respect to its cache headers rather than fetching per login (and handle key rotation, which will otherwise cause a mysterious outage the day Google rotates); validate `iss`, `exp`, and `nonce` in addition to `aud`; log linking events, because silent account linking is a support and security nightmare when it goes wrong; and decide deliberately whether to allow unlinking, which is a whole flow of its own — a user who unlinks Google and has no password is locked out.

---

## Q9 — "How did you design your API?"

### 1. Beginner answer

REST for normal operations — resources as nouns, HTTP verbs for actions, standard status codes. `/api/v1/trips` for the trip collection, `/api/v1/trips/{id}` for one. The chat is a WebSocket instead, because it needs to stream.

### 2. Intermediate answer

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/v1/auth/register` | Create account |
| POST | `/api/v1/auth/login` | Exchange credentials for JWT |
| POST | `/api/v1/auth/google` | Exchange Google ID token for JWT |
| GET | `/api/v1/auth/me` | Current user |
| GET | `/api/v1/trips` | List the caller's trips |
| POST | `/api/v1/trips` | Create a trip |
| GET | `/api/v1/trips/{id}` | One trip |
| DELETE | `/api/v1/trips/{id}` | Delete |
| GET | `/api/v1/trips/{id}/export` | PDF |
| WS | `/api/v1/chat/{trip_id}` | Streaming conversation |

Conventions: versioned prefix, plural nouns, 201 on create, 204 on delete, 404 for both missing and not-owned, 422 for validation errors with field-level detail generated from Pydantic, 409 when exporting a trip that has no itinerary yet.

### 3. Advanced answer

The interesting design question is **why the chat isn't REST**, and the answer is that the operation's shape doesn't fit request/response. A planning turn takes 20–30 seconds and produces meaningful intermediate state — "researching places," "building itinerary," "checking feasibility." Three options:

| Approach | Assessment |
|---|---|
| **Long-polling REST** | Client blocks 30s. No progress. Times out at every proxy in between. |
| **SSE** | Server→client streaming, simpler than WS, auto-reconnect built in. But unidirectional, and I'd need a separate POST to send each message. |
| **WebSocket** | Bidirectional, one connection for the whole conversation, natural fit for a chat |

I chose WebSocket. **Honestly, SSE would have been defensible** — the flow is mostly server→client, and SSE's automatic reconnection is genuinely nicer than the backoff logic I hand-wrote. WebSocket wins on it being one connection for a conversational interface rather than a POST plus an event stream.

The event protocol is seven typed message types, and it's built on a deliberate seam: `agents/streaming.py` exposes `node_events(node, update) -> list[dict]` as a **pure function.** The socket handler is then a trivial loop over `astream`, and the entire protocol is unit-testable without a socket.

On the client side, events are parsed with a Zod **discriminated union** using `safeParse` rather than `parse`. That means an unknown event type from a newer backend is ignored instead of throwing — the frontend degrades across deploys rather than crashing. Forward compatibility as an explicit choice, which matters when the two halves deploy independently.

The other decision worth defending is **404 rather than 403 for another user's trip.** 403 confirms existence, which is an enumeration oracle. `_get_owned_trip` filters on `user_id` inside the query, so the two cases are indistinguishable by construction rather than by remembering to write it that way each time.

**What's missing:** no pagination on `GET /trips` — fine at current scale, wrong the moment a user has hundreds, and the fix is keyset pagination on `(created_at, id)` rather than OFFSET, because OFFSET's cost grows with the offset and it skips rows when the underlying data shifts. No rate limiting. No idempotency keys on POST, so a retried create makes two trips.

### 4. What the interviewer is evaluating

Whether you know REST conventions and — more importantly — when to break them. Everyone can list HTTP verbs. The signal is justifying the WebSocket, and knowing what your API doesn't do.

### 5. Common mistakes

- Verbs in URLs — `/getTrips`, `/createTrip`.
- Returning 200 for everything, including errors.
- Not versioning, then breaking clients.
- Using WebSocket because it's exciting rather than because request/response doesn't fit.
- Not knowing what your status codes mean. **If you return 409 somewhere, know why it isn't 400.**

### 6. Follow-ups

**"Why 404 instead of 403?"**
403 leaks existence. With 404 for both cases, an attacker can't distinguish a valid ID they can't access from an invalid one.

**"Why 409 on export?"**
The request is well-formed and authorized — 400 and 403 would both be wrong. It's a conflict with the resource's current state: the trip exists but has no itinerary to export yet. 409 says "retry once the state changes," which is exactly true here.

**"REST vs GraphQL?"**
GraphQL solves over- and under-fetching across many clients with varied needs. I have one client and ten endpoints; GraphQL would add a resolver layer, an N+1 problem to solve with DataLoader, and query-complexity limiting, to solve a problem I don't have.

**"How would you version a breaking change?"**
The `/v1` prefix is already there. A breaking change means `/v2` running alongside, with `/v1` deprecated on a stated timeline. For additive changes, no new version — clients using `safeParse` ignore unknown fields, which is exactly what that choice buys.

**"How would you paginate?"**
Keyset, not OFFSET. `WHERE (created_at, id) < (:last_created, :last_id) ORDER BY created_at DESC, id DESC LIMIT 20`. OFFSET scans and discards every skipped row, so page 500 is slow, and it double-shows or skips rows when new items are inserted mid-pagination. Keyset is O(log n) via the index and stable under concurrent inserts.

### 7. Best answer (3 minutes)

> "REST for everything that's a normal operation — resources as plural nouns, HTTP verbs, standard status codes, versioned under /api/v1. Create returns 201, delete returns 204, validation errors return 422 with field-level detail that Pydantic generates from the schema, so I never hand-write validation error responses.
>
> Two status-code decisions I'd point at. Accessing someone else's trip returns 404, not 403, because 403 confirms the resource exists and lets you enumerate valid IDs. And that's enforced by filtering on user_id inside the query itself, so 'not yours' and 'doesn't exist' are the same code path rather than something I have to remember. The other is 409 when you export a trip with no itinerary — the request is valid and authorized, so 400 and 403 are both wrong; it's a conflict with the resource's current state.
>
> The chat is a WebSocket, and that's the real design decision. A planning turn takes twenty to thirty seconds and produces meaningful intermediate state — researching, synthesising, validating. Request/response would mean the client blocks for thirty seconds with no feedback and probably times out at a proxy. I considered server-sent events, and honestly SSE would have been defensible — it's simpler and has automatic reconnection I ended up hand-writing. WebSocket won because it's one connection for a bidirectional conversation.
>
> The protocol is seven typed event types, and the translation from agent state to wire events is a pure function, so I can unit-test the whole protocol without opening a socket. On the client, events are parsed with a Zod discriminated union using safeParse, so an unknown event from a newer backend gets ignored rather than crashing the page — the two halves deploy independently, so that matters.
>
> What's missing: no pagination on the trips list, no rate limiting, and no idempotency keys, so a retried create makes two trips. All three are fine at one user and wrong at a hundred."

### 8. Whiteboard explanation

```
REST (request/response)              WEBSOCKET (streaming)
───────────────────────              ─────────────────────
POST   /auth/register  201           WS /chat/{trip_id}
POST   /auth/login     200             ← auth at handshake (close 4401)
GET    /auth/me        200             → {"message": "..."}
                                       ← node_start
GET    /trips          200             ← research_done
POST   /trips          201             ← itinerary
GET    /trips/{id}     200/404 ★       ← validation
DELETE /trips/{id}     204             ← message
GET    /trips/{id}/export  200/409 ★   ← complete

★ 404 not 403: no existence oracle
★ 409: valid request, wrong resource state
```

### 9. Production perspective

Before real traffic: pagination on every collection, rate limiting per user and per IP, idempotency keys on POST, request IDs propagated through logs so a user's report maps to a trace, and generated TypeScript types from the OpenAPI schema so the Pydantic and Zod definitions can't drift. The WebSocket layer needs the most work — with more than one backend instance, sockets need sticky routing or a Redis pub/sub relay, covered in [`13-Scalability.md`](./13-Scalability.md).

---

## Part 1 summary

| Q | Topic | The one line that lands |
|---|---|---|
| 1 | Project walkthrough | "Never ask an LLM for a fact you can compute" |
| 2 | Architecture | "One boundary per kind of unreliability" |
| 3 | Tech stack | Fill in the *gave up* column |
| 4 | Schema | "Relational at the edges, document in the middle" |
| 5 | Normalization | "Normalization's value is proportional to the redundancy it removes" |
| 6 | Authentication | Uniform failures, 404-not-403, and name what's missing |
| 7 | JWT | "Stateless buys scale and costs revocation" |
| 8 | OAuth | Audience verification, unprompted |
| 9 | API design | Justify the WebSocket; name the missing pagination |

---

**Next:** [`18-Interview-Questions-Part-2.md`](./18-Interview-Questions-Part-2.md) — state management, concurrency, caching, security, testing, CI/CD, scalability, and the behavioural questions.
