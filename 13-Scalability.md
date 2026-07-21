# 13 — Scalability

> "What happens at 1 million users?" is the single most-asked senior interview question. The winning answer is never a list of technologies — it's **what breaks first, why, and the smallest fix**, at each tier.

---

## Executive Summary

TripPilot's current architecture is **one FastAPI process containing both the API and the agent runtime**, with a free-tier Postgres. It handles the current load comfortably and has a **clearly identified breaking point**.

The scaling path in one line each:

| Users | Breaks first | Fix |
|---|---|---|
| 100 | Nothing (cold starts annoy) | Paid tier, no spin-down |
| 1,000 | **Memory** — concurrent turns hold MCP subprocesses | Bigger instance; MCP over HTTP |
| 10,000 | **In-process agent runtime** | Queue + workers; Redis pub/sub for streaming |
| 100,000 | **Database writes + external API quotas** | Read replicas, PgBouncer, aggressive caching |
| 1,000,000 | **Everything** — costs, single-region latency, Postgres writes | Sharding, multi-region, event-driven, tiered LLM strategy |

> **The framing that scores:** *"The first thing to break is memory, not CPU, and that's unusual — it's because each in-flight planning turn holds MCP subprocesses. That's a direct consequence of a design decision I made, and it has a known fix that doesn't require rearchitecting."*

Knowing your *own* bottleneck precisely beats reciting a generic scaling playbook.

---

## 1. Current Capacity

### The load profile

Two workloads with **wildly different characteristics** — this is the key insight the whole file rests on:

| | REST (CRUD) | Planning turn |
|---|---|---|
| Duration | < 100 ms | **30–90 s** |
| Resources | One DB connection | LLM calls, MCP subprocesses, a held WebSocket |
| Cost | Free | **Real money** — OpenAI + Google APIs |
| Concurrency limit | Connection pool (~15) | **Memory** (~2–3 subprocesses at a time) |
| Failure impact | One request | A held socket and a wasted minute |

> *"These two workloads want completely different infrastructure and they currently share a process. That's the fundamental scaling tension. CRUD is cheap, fast, and stateless — perfect for horizontal scaling. A planning turn is a long-running, memory-hungry, expensive job — that's a queue workload. Sharing a process means the CRUD path inherits the planning path's constraints."*

### Measured limits

| Resource | Limit | Current |
|---|---|---|
| Memory | 512 MB | ~152 MB idle, **~420 MB peak** — thin |
| CPU | 0.1 core | Fine — everything is I/O-bound |
| DB connections | ~20 (free tier) | Pool: 5 + 10 overflow |
| MCP concurrency | `_MAX_CONCURRENT_CALLS = 2` | Hard cap by design |

**The binding constraint is memory during a planning turn**, and it's within ~90 MB of the ceiling.

---

## 2. At 100 Users

**Roughly 5–10 concurrent, ~1 concurrent planning turn.**

**What breaks:** essentially nothing functional. The problems are experiential:

| Problem | Cause | Fix |
|---|---|---|
| ~30 s cold start | Free tier spins down when idle | Paid tier ($7/mo) — no spin-down |
| Occasional slow first request | Stale connections | Already handled by `pool_pre_ping=True` |
| Conversation state after spindown | — | Already handled by `CHECKPOINTER=postgres` |

**Actions:** upgrade off the free tier; add uptime monitoring; add structured logging and error tracking (Sentry).

> *"The first thing I'd spend money on isn't capacity, it's the paid tier to stop spin-downs, and the first thing I'd build isn't a feature, it's observability. At 100 users I still can't answer 'why was that turn slow' or 'what did that cost', and I'd want those answers before the next tier makes them urgent."*

---

## 3. At 1,000 Users

**Roughly 50 concurrent, ~5 concurrent planning turns.**

### What breaks first: memory

**Not CPU. Memory.** Each planning turn holds MCP subprocesses; the semaphore caps them at 2 *globally per process*, so five concurrent turns **serialize on tool access** — turns get slower, then queue, then time out.

Raising the semaphore raises memory linearly and reintroduces the OOM.

### Fix A — vertical scaling (immediate)

2 GB instance → semaphore can go to 8. Fastest path, buys a lot of headroom.

> *"Vertical scaling gets a bad reputation, but it's often the correct first move. It's a config change, it doesn't add a failure mode, and it buys time to do the structural work properly. The mistake is treating it as the *only* move — it has a ceiling and you should know where yours is."*

### Fix B — MCP over HTTP (structural, better)

The real fix:

```python
# app/mcp/config.py — the ONLY file that changes
"weather": {"transport": "streamable_http", "url": "http://mcp-weather:8080/mcp"}
```

Long-running MCP servers as separate services. **No per-call subprocess spawning at all** — the memory constraint disappears entirely, and so does the spawn latency.

> *"This is why the registry exists as a separate file. Swapping stdio for HTTP is a config change in one place — no agent code, no helper code, no tests. I designed for that specific swap because subprocess-per-call was obviously not going to scale; I just didn't expect the constraint to bite at 512 MB rather than at load."*

### Also at this tier

- **Rate limiting becomes mandatory** — not for load, for **cost**. A user in a loop is unbounded OpenAI spend.
- **Redis caching starts paying**: with 1,000 users there's genuine query overlap on popular destinations. Weather for Goa is the same for everyone that day.
- **Connection pool tuning** as the instance grows.

---

## 4. At 10,000 Users

**Roughly 500 concurrent, ~50 concurrent planning turns.**

### What breaks: the in-process agent runtime

Fifty concurrent 60-second turns each holding a WebSocket, LLM calls in flight, and MCP connections. The process can't hold it, and **horizontal scaling doesn't fix it directly** — WebSockets are stateful, so a user's socket is pinned to one instance.

### The architecture shift

```mermaid
graph TB
    LB[Load balancer<br/>sticky sessions] --> A1[API instance 1]
    LB --> A2[API instance 2]
    LB --> A3[API instance 3]

    A1 & A2 & A3 --> Q[Redis / SQS<br/>planning job queue]
    Q --> W1[Agent worker 1]
    Q --> W2[Agent worker 2]
    Q --> W3[Agent worker N]

    W1 & W2 & W3 --> PS[Redis pub/sub<br/>channel per trip]
    PS --> A1 & A2 & A3

    A1 & A2 & A3 --> PG[(Postgres primary)]
    W1 & W2 & W3 --> PG
    A1 & A2 & A3 --> RR[(Read replica)]

    W1 & W2 & W3 --> MCP[MCP servers<br/>HTTP, autoscaled]
```

**The flow:**
1. User sends a turn over the WebSocket
2. API instance enqueues a job and **subscribes to `trip:{id}` on Redis pub/sub**
3. A worker picks up the job, runs the graph, **publishes each event** to that channel
4. The API instance relays events to the socket

> *"The API layer becomes stateless request handling plus an event relay, and the expensive work moves to workers that scale independently. That matters because the two workloads scale on completely different signals: API instances scale with connection count, workers scale with planning-turn throughput. Coupling them means over-provisioning one to serve the other."*

**Why sticky sessions are still needed:** the socket lives on one instance, so the *same* instance must receive that trip's pub/sub events. Alternatively, every instance subscribes to every channel — simpler, but it doesn't scale past a point.

### Also at this tier

| Change | Reason |
|---|---|
| **Read replicas** | Trip lists and message history are read-heavy; route reads to a replica |
| **PgBouncer** | N instances × 15 connections exceeds Postgres `max_connections` fast |
| **Aggressive Redis caching** | Real hit rates now; also protects against external API quotas |
| **CDN for the PDF** | Generated once, downloaded repeatedly |

**Replica lag is the trap.** Create a trip on the primary, immediately read it from a replica, get a 404. Fix: read-your-own-writes routing — reads within N seconds of a user's write go to the primary.

> *"Read replicas are the classic 'obvious' fix that introduces a subtle bug. Eventual consistency means a user can create a trip and immediately not see it. You need read-your-own-writes routing, and the cheapest version is a short session flag after any write that pins that user's reads to the primary."*

---

## 5. At 100,000 Users

**Roughly 5,000 concurrent, ~500 concurrent planning turns.**

### What breaks: database writes and external API quotas

**Postgres writes.** Every turn writes 2 messages, an itinerary UPDATE, and ~7 LangGraph checkpoints. At 500 concurrent turns that's thousands of writes per second — and **replicas don't help writes**.

Worse, `trips.itinerary` is a large JSONB column **rewritten completely on every refinement**. Under MVCC that means a new multi-KB row version per rewrite, and serious table bloat.

**External API quotas.** Google Places has per-project rate limits. 500 concurrent turns × 5 searches = 2,500 requests in a burst. You'll be throttled regardless of your own capacity.

### Fixes

| Problem | Fix |
|---|---|
| Checkpoint write volume | **Move checkpoints to Redis.** They're hot, ephemeral, and don't need ACID durability the way trip data does. |
| Itinerary rewrite bloat | Separate `itineraries` table with versioned rows (append, don't UPDATE) — turns a bloating UPDATE into a clean INSERT, and gives revision history for free |
| Message write volume | Batch writes; or move the transcript to a store built for append-heavy workloads |
| Google quotas | Aggressive caching + request quota increases + a fallback provider |
| OpenAI rate limits | Multiple keys, request queueing with backoff, per-user quotas |
| Read scaling | More replicas, geographic distribution |

> **The checkpoint insight is worth leading with:** *"The first database fix isn't sharding, it's noticing that not all my writes deserve the same durability. LangGraph checkpoints are hot, ephemeral, and keyed by thread — losing one costs a user their in-progress turn, which is annoying but recoverable. Trip data losing a write is unacceptable. Putting checkpoints in Redis removes the majority of my write volume from Postgres, and it's a config change because the checkpointer is already a Strategy pattern selected from settings."*

That's a fix that comes from your own architecture rather than a playbook, and it's cheap because you built the seam already.

### Cost becomes the dominant constraint

At this scale, OpenAI spend likely exceeds infrastructure spend by a wide margin. Levers:

- **Tiered model strategy** — a small fine-tuned model for common destinations, `gpt-4o` only for unusual requests
- **Semantic caching** for genuinely similar requests (carefully — personalization is the product)
- **Prompt compression** — per-node context scoping (§09 §5) cuts tokens meaningfully
- **Usage-based pricing** — free tier limited to N plans/month

> *"At 100,000 users this stops being an engineering problem and becomes a unit-economics problem. If a plan costs me more than the user is worth, no amount of scaling helps — I'd be scaling losses. The engineering response is tiered models and caching; the product response is pricing. Both matter, and I'd want the cost instrumentation from tier one to make either decision with data."*

---

## 6. At 1,000,000 Users

Honest framing first:

> *"This is where I'd stop claiming certainty. I've operated this system at one user. I can reason about the architecture and I know the standard playbook, but there's a real difference between knowing sharding is the answer and having sharded a live database. I'd rather tell you how I'd think about it than pretend I've done it."*

That sentence buys enormous credibility. Then reason well:

### Sharding

Shard by `user_id` — the natural key, since virtually every query is already user-scoped (`get_for_user`, `list_for_user`). Cross-shard queries would be rare.

**What sharding costs you:** cross-shard joins, global uniqueness (email would need a separate lookup service or a global index), distributed transactions, and rebalancing. The application currently assumes one database.

> *"The good news is my access patterns are already shard-friendly — nearly every query filters by user. The bad news is that global email uniqueness stops being a UNIQUE constraint and becomes a separate service, and that's the kind of thing that looks small and isn't."*

### Multi-region

Users in India, the US, and Europe. Single-region means 200–300 ms of avoidable latency for two of the three.

Regional deployments with regional databases, plus a global routing layer. Introduces data residency questions (GDPR) and cross-region consistency problems.

### Event-driven

Message bus (Kafka/Kinesis) between services. Trip creation publishes an event; analytics, notifications, and recommendations consume independently. Decouples the write path from every downstream concern.

### Microservices — with the caveat

Split by the boundaries that already exist: auth, trips, the agent runtime, MCP tools.

> *"I'd split reluctantly and late. My current modular monolith has clean seams already — the repository layer, the agent graph, the MCP client pool. Microservices buy independent scaling and deployment; they cost network calls where function calls used to be, distributed transactions, and a much harder debugging story. The trigger should be team structure as much as load — Conway's Law is real, and the usual reason to split is that multiple teams are contending on one deploy pipeline, not that the code is too big."*

### Other things at this tier
- CDN for all static and generated assets
- Dedicated vector database if RAG is real by now
- ML-driven caching and pre-computation for popular destinations
- SRE practices: SLOs, error budgets, on-call, chaos testing

---

## 7. The Scaling Summary Table

| Users | Concurrent turns | Breaks first | Fix | Cost tier |
|---|---|---|---|---|
| 100 | ~1 | Cold starts | Paid tier | $ |
| 1,000 | ~5 | **Memory / MCP subprocesses** | 2 GB instance; MCP over HTTP; rate limiting | $$ |
| 10,000 | ~50 | **In-process agent runtime** | Queue + workers; Redis pub/sub; read replicas; PgBouncer | $$$ |
| 100,000 | ~500 | **DB writes; API quotas; LLM cost** | Checkpoints→Redis; versioned itineraries; tiered models | $$$$ |
| 1,000,000 | ~5,000 | Everything | Sharding; multi-region; event-driven; selective microservices | $$$$$ |

---

## 8. Scaling Concepts — with a project example each

Interviewers ask these as standalone questions. Having a *project* example for each beats a textbook definition.

| Concept | Definition | In this project |
|---|---|---|
| **Vertical scaling** | Bigger machine | 512 MB → 2 GB is my genuine first move, because the constraint is memory |
| **Horizontal scaling** | More machines | Blocked today by stateful WebSockets — needs sticky sessions or pub/sub |
| **Load balancer** | Distributes traffic | Would need sticky sessions for WS, or an every-instance-subscribes pub/sub relay |
| **Read replica** | Read-only DB copy | Trip lists and messages are read-heavy. Trap: replica lag breaks read-your-own-writes. |
| **Sharding** | Horizontal data partitioning | By `user_id` — my queries are already user-scoped |
| **Queue** | Async job decoupling | **The key shift at 10k** — planning turns become jobs |
| **Pub/sub** | Event fan-out | How workers stream events back to the socket-holding API instance |
| **CDN** | Edge-cached static content | Vercel already does this for the frontend |
| **Caching** | Avoid repeated work | Not built — trigger is measurable repeat queries (§12) |
| **Connection pooling** | Reuse DB connections | Built (`pool_pre_ping=True`); PgBouncer at multi-instance scale |
| **Stateless services** | No per-instance state | REST layer is; **the WebSocket layer isn't** — that's the constraint |
| **Circuit breaker** | Stop calling a failing dependency | **Not built.** Would go in `call_tool` — one function, all tools. |
| **Bulkhead** | Isolate resource pools | The MCP semaphore is a crude one — it stops tool calls exhausting the whole process |

> **The circuit breaker point is worth volunteering:** *"There's no circuit breaker. If Google Places goes down, every planning turn still tries five searches, waits for five timeouts, and fails five times — burning latency and a semaphore slot on a dependency I already know is dead. The fix belongs in `call_tool`, because that's the one function every tool call passes through: track failures per server, open the circuit after N, skip calls entirely while open, half-open to probe. Same single choke point that got the semaphore and would get the cache. That consolidation keeps paying."*

---

## 9. What I'd Refuse to Do

Knowing what *not* to build is as important as knowing what to build.

| Wouldn't do | Why |
|---|---|
| Microservices at 1,000 users | Distributed-systems complexity for a problem that doesn't exist. Conway's Law says split when teams contend, not when code grows. |
| Kubernetes early | An enormous operational surface. Render/Fly/ECS handle this scale fine. |
| Sharding before replicas + caching | Sharding is close to irreversible; exhaust the cheaper options first |
| Multi-region before single-region is saturated | Doubles the operational surface for latency users may not notice |
| A custom queue | SQS/Redis/Celery are solved. Writing one is a distraction with subtle bugs. |
| Rewriting in Go/Rust "for performance" | 95% of the time is network wait. A faster language optimizes the 5%. |

> *"The most common scaling mistake I see is solving tier-4 problems at tier-1 scale. Every one of these costs complexity immediately and pays off conditionally — and the condition often never arrives. The discipline is to know the trigger metric for each and wait for it."*

---

## 10. Interview Questions

### Q: "What happens when you get 1 million users?"

**Don't jump to a million. Walk the tiers — that's the answer they want.**

> "Let me walk it up, because each tier breaks somewhere different.
>
> **At 1,000**, memory breaks first — and that's unusual, it's normally CPU or the database. It's memory because each planning turn holds MCP tool subprocesses, capped at two concurrently by a semaphore I added after a production OOM. Five concurrent turns serialize on tool access. Two fixes: a bigger instance immediately, and structurally, moving the MCP servers to HTTP so there's no per-call spawning at all. That second one is a config change in one file, because I isolated the transport in a registry.
>
> **At 10,000**, the in-process agent runtime breaks. Fifty concurrent 60-second turns holding WebSockets don't fit in one process, and horizontal scaling doesn't fix it directly because WebSockets are stateful. The shift is to a queue: API instances enqueue planning jobs and subscribe to a Redis pub/sub channel per trip; workers run the graph and publish events; the API relays them to the socket. That separates two workloads that scale on completely different signals — API instances scale with connections, workers with turn throughput.
>
> **At 100,000**, database writes break. Every turn writes two messages, an itinerary update, and about seven LangGraph checkpoints. The first fix isn't sharding, it's noticing that not all writes deserve the same durability — checkpoints are hot and ephemeral, so they go to Redis, which removes most of my write volume. And that's a config change, because the checkpointer is already a Strategy selected from settings. Also, the itinerary column is large JSONB rewritten on every refinement, which bloats badly under MVCC — I'd move it to a versioned append-only table, which fixes bloat and gives revision history.
>
> **At a million**, I'd shard by user ID, since my queries are already user-scoped, and go multi-region for latency. But I'll be straight with you: I've operated this at one user. I can reason about the architecture and I know the playbook, but there's a real gap between knowing sharding is the answer and having sharded a live database."

### Q: "What's your current bottleneck?"
> "Memory during a planning turn. About 420 MB peak against a 512 MB cap — roughly 90 MB of headroom. It's memory rather than CPU because MCP tool servers are subprocesses at about 50 MB each, and I cap concurrent tool calls at two specifically to bound that. That cap came from a real OOM where unscoped tool discovery was spawning about 32 subprocesses per turn. The documented mitigation if it happens again is to drop the semaphore to one — slower, but alive."

### Q: "How would you make this horizontally scalable?"
> "The REST layer already is — it's stateless, JWTs need no shared session store. The WebSocket layer isn't, and that's the actual work.
>
> Two options. Sticky sessions pin a user's socket to one instance, which is simple but makes deploys and instance failures user-visible. Better: decouple entirely. The socket holder just subscribes to a pub/sub channel for that trip and relays whatever arrives; the graph runs on a worker that publishes to the same channel. Then any instance can hold any socket, and the agent work scales independently. That's the same queue architecture I'd need at 10,000 users anyway, so it's one change that solves both."

### Q: "Would you use microservices?"
> "Eventually and reluctantly. My seams are already clean — the repository layer, the agent graph, the MCP pool — so extraction wouldn't be painful when it's warranted. But microservices buy independent scaling and deployment at the cost of network calls where function calls were, distributed transactions, and a much harder debugging story.
>
> The trigger I'd actually watch is team structure, not load. Conway's Law is real: the usual reason to split is that multiple teams are contending on one deploy pipeline. With one developer, a modular monolith with good boundaries is strictly better — and if the boundaries are good, the split stays cheap for later."

### Q: "What breaks that most people wouldn't think of?"
> "Two things. First, external API quotas. I can scale my infrastructure all I like — Google Places has per-project rate limits, and at 500 concurrent turns doing five searches each, I'm throttled by someone else's capacity regardless of mine. That needs caching and quota negotiation, not servers.
>
> Second, cost per operation. At 100,000 users, OpenAI spend probably exceeds infrastructure spend by a lot. That stops being an engineering problem and becomes unit economics — if a plan costs more than the user is worth, scaling just scales losses. The engineering answers are tiered models and semantic caching; the product answer is pricing. And I'd want the cost instrumentation in place long before that, which is why I'd add it at 100 users, not 100,000."

---

## References
- The memory constraint: [`12-Performance-Optimization.md`](./12-Performance-Optimization.md)
- Architecture and its limits: [`02-System-Architecture.md`](./02-System-Architecture.md) §10
- Deep-dive system design: [`19-System-Design-Expansion.md`](./19-System-Design-Expansion.md)
- Roadmap: [`20-Future-Improvements.md`](./20-Future-Improvements.md)
