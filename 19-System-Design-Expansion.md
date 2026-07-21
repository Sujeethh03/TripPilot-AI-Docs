# 19 — System Design Expansion

> **Executive summary.** This is the whiteboard round: "design TripPilot for 10 million users." It's a different exercise from [`13-Scalability.md`](./13-Scalability.md), which reasons forward from what I actually built. Here you're designing from scratch at scale, and the interviewer is watching your *process* — requirements, estimation, high-level design, deep dives, bottlenecks, trade-offs — more than your answer.
>
> **The single biggest scoring move in this round is to start by asking questions.** A candidate who draws boxes in the first 30 seconds has failed the part that matters most. Requirements gathering is not a formality; it's the evaluation.

---

## 0. How to run the 45 minutes

| Phase | Time | What you do |
|---|---|---|
| 1. Requirements | 5–8 min | Functional, non-functional, explicitly out of scope. **Ask, don't assume.** |
| 2. Estimation | 3–5 min | QPS, storage, bandwidth, cost. Round aggressively. |
| 3. API + data model | 5 min | The contract and the entities |
| 4. High-level design | 10 min | Boxes and arrows, happy path first |
| 5. Deep dive | 10–15 min | Whatever they push on |
| 6. Bottlenecks & trade-offs | 5 min | What breaks, what you'd give up |

**The most common failure is skipping straight to phase 4.** Second most common is designing for a scale nobody asked for.

---

## 1. Requirements

### Questions to ask out loud

- Is this planning-only, or does it include booking? *(Booking changes everything — payments, inventory, consistency, refunds.)*
- Global or single region?
- Do users collaborate on a trip, or is it single-owner?
- How fresh must place and price data be?
- Is the AI cost a constraint, or assume unlimited budget?
- Mobile app, web, or both?

**Assume for this exercise:** planning only, global, single-owner trips, data fresh within a day, cost matters, web plus mobile API.

### Functional requirements

| # | Requirement |
|---|---|
| FR-1 | Conversational trip planning in natural language |
| FR-2 | Clarifying questions when the request is underspecified |
| FR-3 | Research real places, weather, routes |
| FR-4 | Generate an hour-by-hour itinerary |
| FR-5 | Validate feasibility deterministically |
| FR-6 | Refine by conversation |
| FR-7 | Persist and retrieve trips |
| FR-8 | Export to PDF |
| FR-9 | Auth: email/password and social |

### Non-functional requirements

| # | Requirement | Target |
|---|---|---|
| NFR-1 | Time to first streamed event | < 2 s p95 |
| NFR-2 | Full turn completion | < 30 s p95 |
| NFR-3 | Availability | 99.9% |
| NFR-4 | Durability of saved trips | No loss |
| NFR-5 | A turn survives a deploy | Required |
| NFR-6 | Cost per turn | Bounded and measured |
| NFR-7 | Data residency | Per-region storage where required |

**NFR-1 versus NFR-2 is the interesting one to raise.** Total turn time is dominated by LLM inference, which I don't control. Time-to-first-event I *do* control, and it's what the user actually perceives as responsiveness. **Optimising the metric you control over the one you don't is a real design insight, and stating it early is worth a lot.**

### Explicitly out of scope

Booking and payments, multi-user collaborative editing, offline mode, real-time flight pricing. Say these out loud — scoping is a skill being evaluated.

---

## 2. Estimation

Round hard. Precision is not the point; **the point is showing which number drives the design.**

**Traffic**

```
10M registered users
10% monthly active            = 1M MAU
Each plans ~2 trips/month      = 2M trips/month
Each trip ≈ 6 conversational turns = 12M turns/month
12M / (30 × 86,400)            ≈ 5 turns/second average
Peak = 5× average              ≈ 25 turns/second
```

**Compute — the number that matters**

```
Each turn ≈ 25 s of mostly-waiting work
25 turns/s × 25 s              = 625 concurrent turns at peak
```

625 concurrent long-running tasks is the design driver. It immediately tells you these cannot live in web processes.

**Storage**

```
Itinerary JSON        ≈ 20 KB
2M trips/month × 20KB ≈ 40 GB/month → ~500 GB/year
Messages: 12M turns × 2 msgs × 1 KB ≈ 24 GB/month
Checkpoints: highest write volume, but ephemeral (TTL)
```

Storage is unremarkable. **Say so** — knowing which number *isn't* a problem is as valuable as knowing which is.

**Cost — the number that dominates**

```
Per turn: ~1 synthesis call (gpt-4o) + 2-3 cheap calls
       ≈ 15K tokens ≈ $0.05-0.15
12M turns/month × $0.10        ≈ $1.2M/month
```

**Infrastructure at this scale is maybe $50–100K/month. LLM inference is over ten times that.** That reframes the entire design: the primary optimisation target is tokens, not servers. Any senior interviewer is waiting for a candidate to notice this, and most don't.

---

## 3. API and data model

### API

```
POST   /v1/auth/register | /login | /oauth/{provider}
GET    /v1/trips?cursor=<opaque>&limit=20        ← keyset pagination
POST   /v1/trips
GET    /v1/trips/{id}
DELETE /v1/trips/{id}
POST   /v1/trips/{id}/export                     ← async job at this scale
POST   /v1/conversations/{id}/turns              ← enqueue a turn, returns turn_id
WS     /v1/conversations/{id}/stream             ← subscribe to events
```

**Note the split at the bottom.** At this scale, sending a message and receiving events are separate operations: a POST enqueues work, a WebSocket subscribes to results. That decouples the turn's lifetime from the connection's lifetime — a client can disconnect and reconnect mid-turn without losing anything.

PDF export becomes an async job too, because a synchronous render under load ties up a request thread for seconds.

### Data model

```
users(id, email UNIQUE, ...)
trips(id, user_id, status, budget, itinerary JSONB, created_at)
conversations(id, trip_id, thread_id)
messages(id, conversation_id, role, content, created_at)
turns(id, conversation_id, idempotency_key UNIQUE, status, created_at)  ← new
```

**`turns` is the addition scale forces.** A queue delivers at-least-once, so a worker that crashes after calling OpenAI but before acknowledging will re-run the turn — paying twice and possibly writing two assistant messages. The unique idempotency key makes the retry a no-op. Raising this unprompted is one of the strongest signals available in this round.

**Sharding key: `user_id`.** Every query is already user-scoped, so there are no cross-shard joins. That's a property worth pointing at explicitly — it's why sharding is tractable here and painful in systems where entities are shared.

---

## 4. High-level design

```mermaid
flowchart TB
    subgraph Edge
        CDN[CDN / static assets]
        LB[Load balancer]
    end

    subgraph API["API tier (stateless, autoscaled)"]
        A1[API instance]
        A2[API instance]
        WSG[WebSocket gateway]
    end

    subgraph Async
        Q[(Queue)]
        W1[Agent worker]
        W2[Agent worker]
        PUB[(Redis pub/sub)]
    end

    subgraph Tools["Tool tier"]
        T1[Places service]
        T2[Weather service]
        T3[Directions service]
        TC[(Tool cache)]
    end

    subgraph Data
        PGP[(Postgres primary<br/>sharded by user_id)]
        PGR[(Read replicas)]
        RD[(Redis: checkpoints, sessions)]
        OBJ[(Object store: PDFs)]
    end

    LLM[LLM provider]

    CDN --> LB --> A1 & A2 & WSG
    A1 --> Q
    Q --> W1 & W2
    W1 & W2 --> PUB --> WSG
    W1 & W2 --> T1 & T2 & T3
    T1 & T2 & T3 <--> TC
    W1 & W2 --> LLM
    W1 & W2 --> RD
    A1 & A2 --> PGP
    A1 & A2 --> PGR
    W1 --> OBJ
```

### Walk it in this order

1. **Request arrives** at the load balancer, routed to any stateless API instance.
2. **Send a message:** the API writes a `turns` row with the idempotency key and enqueues the job. Returns immediately with a `turn_id`. **The API never runs the agent.**
3. **Worker picks it up**, loads state from the checkpointer, runs the graph.
4. **Worker publishes events** to a per-conversation channel as each node completes.
5. **The WebSocket gateway** holding that user's socket is subscribed to the channel and forwards events. The gateway holds no application logic — it's a relay.
6. **Tool tier:** long-lived HTTP services, not per-call subprocesses, fronted by a shared cache.
7. **Persistence** at turn completion, sharded by `user_id`.

### The three changes from my actual architecture, and why each

| Change | Reason |
|---|---|
| Agent runs on workers, not in the request process | A 25-second turn coupled to a web process dies on every deploy and blocks autoscaling. **Durability, not throughput.** |
| WebSocket gateway separated from API | Sockets are long-lived and stateful; API instances should be disposable. Different scaling and deploy characteristics. |
| MCP servers → long-lived HTTP services | Per-call subprocess spawn is ~50 MB and real latency. This is my OOM incident, solved structurally rather than bounded. |

---

## 5. Deep dives

### Deep dive A — how a turn survives everything

This is the highest-value dive because it's where most designs are quietly broken.

```mermaid
sequenceDiagram
    participant C as Client
    participant API
    participant Q as Queue
    participant W as Worker
    participant R as Redis
    participant G as WS Gateway

    C->>API: POST /turns {msg, idempotency_key}
    API->>API: INSERT turns (unique key) — dup? return existing
    API->>Q: enqueue(turn_id)
    API-->>C: 202 {turn_id}
    C->>G: WS subscribe(conversation_id)

    Q->>W: deliver(turn_id)
    W->>R: load checkpoint
    loop each graph node
        W->>W: run node
        W->>R: save checkpoint
        W->>R: publish(conv_id, event)
        R->>G: event
        G-->>C: event
    end
    W->>W: persist turn (single txn)
    W->>Q: ack
```

**What each failure does:**

| Failure | Result |
|---|---|
| Client disconnects mid-turn | Worker continues. On reconnect, client refetches and sees the completed turn. |
| Worker crashes mid-turn | Message is redelivered. Resumes **from the last checkpoint**, not from scratch — so you don't pay for completed LLM calls twice. |
| API instance dies after enqueue | Irrelevant — it holds no state. |
| Gateway dies | Client reconnects to another gateway and resubscribes. Events during the gap are recovered by refetching state. |
| Duplicate delivery | Idempotency key makes it a no-op. |

**The per-node checkpoint is the detail that makes retry cheap.** Without it, a crash 20 seconds into a 25-second turn means paying for the whole thing again — which at $0.10 a turn and a bad day of retries is real money.

### Deep dive B — cost, which is the actual scaling problem

At $1.2M/month in inference, this is where the design earns or loses.

| Lever | Mechanism | Expected saving |
|---|---|---|
| **Model routing** | Cheap model for classification/routing, frontier only for synthesis | 40–60% of calls move to a model ~15× cheaper |
| **Prompt caching** | Providers cache repeated prefixes; put the static system prompt and schema first, variable content last | Large, on the biggest calls |
| **Semantic caching** | Similar requests ("3 days Goa, mid budget") reuse a prior itinerary as a starting point rather than generating cold | 10–30% depending on query distribution |
| **Bounded research context** | Cap places at 5 queries × 4 results — fewer input tokens to synthesis | Directly reduces the most expensive call |
| **Fine-tuned small model** | Distil synthesis onto a smaller model trained on accepted itineraries | Largest possible saving, largest quality risk |
| **Refinement bound** | Cap at 2 — an unbounded loop is an unbounded invoice | Bounds worst case |

**The prompt-ordering point is worth saying explicitly** because it's non-obvious and cheap: caching works on prefixes, so anything static must come first. Putting the user's message before the system prompt silently disables it.

### Deep dive C — sharding and the database

Shard `users`, `trips`, `conversations`, `messages` by `user_id`. Consistent hashing so adding shards moves a fraction of keys rather than remapping everything.

**Why it's clean here:** every query in the product is "this user's data." No cross-shard joins, no distributed transactions.

**Where it hurts:** analytics. "Most popular destinations this month" now spans every shard. The answer is not to try — that query moves to a separate analytics store fed by change data capture, where it's a single scan on a columnar store. **Keeping the transactional and analytical paths separate is the whole point.**

Read replicas serve trip lists and history. **Replica lag is the trap:** write a trip, immediately read the list from a replica, and it's missing. Fix by routing reads to the primary within a short window after a user's write — read-your-writes consistency, which is what users actually notice — while everything else reads replicas.

### Deep dive D — the WebSocket tier

At 625 concurrent turns and many more idle connections, sockets are the awkward resource: long-lived, stateful, and expensive to move.

- **Separate gateway tier**, because sockets can't be drained like HTTP requests. A deploy of the API shouldn't disconnect everyone.
- **Redis pub/sub for fan-out**, not sticky sessions. Sticky sessions break on every deploy and produce uneven load.
- **Auth at handshake**, with a short-lived ticket rather than the long-lived token, so a token in a URL doesn't end up in access logs.
- **Backpressure:** if a client is slow, buffer bounded and then drop intermediate progress events — but never the terminal one. **Progress events are disposable; completion events are not.** That distinction is what lets you shed load safely.

---

## 6. Bottlenecks and trade-offs

| Bottleneck | Symptom | Mitigation |
|---|---|---|
| **LLM cost** | Margin collapses | Model routing, prompt caching, distillation |
| **LLM latency** | 25 s turns | Can't fix — stream progress instead. Optimise time-to-first-event. |
| **LLM provider outage** | Total product outage | Multi-provider with a fallback, behind the `parse_structured` boundary |
| **External API quotas** | Research degrades | Aggressive caching, multiple providers per data type |
| **Queue depth** | Turns queue up | Autoscale workers on depth, not CPU |
| **Replica lag** | Users don't see their own writes | Read-your-writes routing |
| **Hot shard** | One shard saturates | Consistent hashing + rebalancing |

### Trade-offs I'd state explicitly

| Chose | Gave up |
|---|---|
| Async turns via queue | Simplicity; now need idempotency, DLQ, visibility timeouts |
| Eventual consistency on reads | Read-your-writes needs special handling |
| Sharding by `user_id` | Cross-user analytics from the transactional store |
| Caching tool results | Freshness — a closed restaurant persists until TTL |
| Bounded refinement | Some itineraries ship with warnings rather than perfect |
| Separate gateway tier | One more service to operate |

---

## 7. What I'd say about my actual system

Have this ready, because it's the bridge question:

> "What I built is the single-instance version of this. Same shape — the graph, the deterministic validator, the tool abstraction, the checkpointer — but everything runs in one process. The three changes to get from mine to this are: move the agent runtime to workers behind a queue, split the WebSocket gateway out, and turn the MCP servers into long-lived services instead of per-call subprocesses.
>
> Two of those are cheap because of decisions I already made. The checkpointer is a swappable strategy selected at startup, so moving it to Redis is a one-line change. And the tool layer is already behind a single `call_tool` function, so changing the transport underneath doesn't touch a single agent node.
>
> The one that isn't cheap is the queue, because at-least-once delivery means I'd need idempotency keys on turns, which I don't have today."

**That's the answer that shows you understand your own architecture's seams** — which is what the whole interview is really testing.

---

## 8. Common mistakes in this round

| Mistake | Why it costs you |
|---|---|
| Drawing boxes before asking questions | The requirements phase *is* the evaluation |
| Not estimating | You can't justify any decision without a number |
| Missing that LLM cost dominates | It's a 10× factor over infrastructure — the biggest thing on the board |
| Microservices everywhere | Splitting by noun rather than by scaling profile |
| Forgetting idempotency with a queue | The single most common correctness hole in this design |
| No failure analysis | "What if the worker dies?" should already be answered |
| Silence while thinking | Narrate. They're evaluating reasoning, not answers. |
| Defending a choice they've questioned | "That's a fair point, here's the trade" beats digging in |

---

## 9. The one-minute version

If you're short on time or they ask for the summary:

> "Stateless API tier behind a load balancer. Sending a message enqueues a turn with an idempotency key and returns immediately — the API never runs the agent, because a 25-second task in a web process dies on every deploy. Workers consume the queue, run the graph, checkpoint per node so a crash resumes rather than restarts, and publish events to a per-conversation Redis channel. A separate WebSocket gateway tier subscribes and forwards to clients, so sockets aren't coupled to disposable API instances. Tools are long-lived HTTP services behind a shared cache. Postgres sharded by user_id, which is clean because every query is user-scoped, with read replicas and read-your-writes routing.
>
> The thing I'd flag as the real design driver is cost: infrastructure at this scale is maybe eighty thousand a month and LLM inference is over a million. So the primary optimisation target is tokens — model routing, prompt caching with static prefixes first, and bounding the research context that feeds the expensive synthesis call."

---

**Next:** [`20-Future-Improvements.md`](./20-Future-Improvements.md) — the prioritised roadmap for the real system.
