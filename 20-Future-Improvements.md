# 20 — Future Improvements

> **Executive summary.** A prioritised roadmap for TripPilot, ordered by value per unit of effort rather than by what's most interesting to build. Each item has a reason, a rough effort estimate, and — critically — a **trigger**: the condition that makes it worth doing. An improvement without a trigger is a wish list item.
>
> **Why this file matters in an interview.** "What would you do next?" is a real question, and the answer reveals your priorities. A candidate whose roadmap starts with a new feature is thinking like a hobbyist; one whose roadmap starts with observability and CI is thinking like an engineer. **The order is the answer.**

---

## 0. The prioritisation principle

I rank by two axes:

- **Value:** does this reduce risk, unblock something, or improve the product for a real user?
- **Cost:** effort, plus the ongoing complexity it adds forever.

And I apply one filter over the top: **feedback loops before features.** Instrumentation, CI, and evals are what tell you whether anything else works. I built this project the other way around — features first, feedback loops second — and that's the single thing I'd change (see [`18-Interview-Questions-Part-3.md`](./18-Interview-Questions-Part-3.md) Q32).

---

## Tier 1 — Do these before anything else

These are cheap, and each one changes what I *know* about the system.

### 1.1 CI pipeline

**What:** GitHub Actions running `ruff`, `mypy --strict`, and `pytest` against a Postgres service container on every push, blocking the deploy on failure.

**Why:** I currently have continuous deployment without continuous integration — automatic deploys with no automated check that the commit is deployable. That's backwards. 102 tests exist and nothing runs them before production.

**Effort:** an afternoon. **Trigger:** now.

### 1.2 Error tracking

**What:** Sentry (or equivalent) on backend and frontend.

**Why:** Today an exception in production is invisible unless I happen to be reading logs. This is the difference between discovering a bug and being told about one.

**Effort:** an hour. **Trigger:** now.

### 1.3 Log the swallowed exceptions

**What:** in `mcp/client_pool.py`, log with context before returning `None`.

```python
except Exception:
    logger.warning("mcp_call_failed", extra={"server": server_name, "tool": tool_name})
    return None
```

**Why:** the bare `except Exception: return None` is correct in intent — a dead provider shouldn't kill a turn — but it also silently swallows my own bugs. This is the worst code in the project and it's a three-line fix.

**Effort:** 15 minutes. **Trigger:** now.

### 1.4 Validation failure rate as a metric

**What:** emit the validation result of every turn as a counter, split by which rule failed.

**Why:** **this is the highest value-to-effort item on the entire list.** I already compute it every single turn and throw it away. It's a direct measure of output quality with zero new instrumentation — a spike means a prompt or model regression, which is currently a failure with no detector anywhere in my system.

**Effort:** under an hour. **Trigger:** now.

### 1.5 Move bcrypt off the event loop

**What:** `await asyncio.to_thread(bcrypt.hashpw, ...)`.

**Why:** bcrypt at cost 12 blocks for ~250 ms inside an `async def`, stalling every concurrent request on that worker. Invisible at one login a day; a hard throughput ceiling at any real rate.

**Effort:** 20 minutes. **Trigger:** now — it's a one-line change with a known consequence.

---

## Tier 2 — Before any real users

### 2.1 Rate limiting

**What:** per-IP and per-user limits, strictest on auth endpoints. Redis token bucket, or a middleware library.

**Why:** **the most exploitable gap in the project.** Nothing stops credential stuffing on `/auth/login`, and nothing stops a single user driving unbounded LLM spend. The second one is a financial risk, not just a security one.

**Effort:** half a day. **Trigger:** the moment the URL is public.

### 2.2 Security headers

**What:** CSP, HSTS, X-Frame-Options, X-Content-Type-Options as middleware.

**Why:** defence in depth. CSP in particular turns a hypothetical XSS from "attacker runs arbitrary JS and steals the token from localStorage" into "inline script blocked." Given my token storage choice, that's exactly the failure mode CSP mitigates.

**Effort:** two hours. **Trigger:** public exposure.

### 2.3 Timeouts on every external call

**What:** explicit timeouts on MCP calls and OpenAI calls.

**Why:** many HTTP clients default to **no timeout at all**, which means a hung connection hangs the request forever. Worse in my case: a hanging MCP call holds a semaphore slot and starves every other research call. A hanging dependency is more damaging than a failing one.

**Effort:** two hours. **Trigger:** now — this is a latent outage.

### 2.4 Structured logging with request IDs

**What:** JSON logs, a request ID generated at the edge and propagated through the agent nodes into MCP calls.

**Why:** currently I cannot reconstruct a single user's turn from interleaved log lines. Request IDs are the single most useful debugging investment available.

**Effort:** a day. **Trigger:** more than one concurrent user.

### 2.5 Evals for itinerary quality

**What:** a fixed set of ~50 representative prompts, run against the graph, scored on measurable properties: day count correct, budget respected, grounding present, validation passes first try, no fabricated places.

**Why:** **for an AI product this is the most important missing test category.** I have 102 tests and none of them tell me whether a prompt change made itineraries worse. That regression produces no failing test anywhere — it just quietly degrades the product.

**Effort:** two to three days, mostly building the harness. **Trigger:** before any prompt change I care about.

---

## Tier 3 — Product improvements

### 3.1 Complete the deferred validation rules

**What:** the TODOs at `validation.py:158` — opening-hours checking and drive-time feasibility.

**Why:** these are the two rules that would most improve itinerary realism. An itinerary that sends you to a museum at 7pm when it closes at 5, or allocates 30 minutes for a 2-hour drive, is *technically* valid and practically useless.

**The blocker is real:** both need MCP data threaded into the validator, which currently only sees the itinerary and the trip. That's a signature change and a design decision about how the validator gets access to grounded facts without becoming impure.

**Effort:** two to three days. **Trigger:** it's the top product-quality item.

### 3.2 Refresh tokens and proper logout

**What:** short access tokens (~15 min) plus longer refresh tokens stored server-side, with rotation and reuse detection.

**Why:** today logout is client-side only — a stolen token is valid until expiry, and there's no revocation path at all.

**Effort:** two days. **Trigger:** real user accounts.

### 3.3 httpOnly cookies

**What:** move the token from `localStorage` to an `httpOnly`, `SameSite=Lax`, `Secure` cookie, with a short-lived ticket for the WebSocket handshake. Add CSRF tokens on state-changing requests.

**Why:** [`15-Design-Decisions.md`](./15-Design-Decisions.md) ADR-7 — the weakest decision in the project. XSS currently means token theft.

**Effort:** two days, and it touches auth on both sides. **Trigger:** real user data. Best done alongside 3.2.

### 3.4 Pagination

**What:** keyset pagination on `GET /trips` and message history — `WHERE (created_at, id) < (:last, :last_id) ORDER BY created_at DESC LIMIT 20`.

**Why:** currently unbounded. Keyset rather than OFFSET because OFFSET scans and discards every skipped row, and it skips or duplicates rows when data shifts mid-pagination.

**Effort:** half a day. **Trigger:** any user with more than ~50 trips.

### 3.5 Generated TypeScript types

**What:** generate frontend types from the backend's OpenAPI schema in CI.

**Why:** Pydantic and Zod definitions are maintained by hand in parallel. Low drift risk with two consumers and one developer; unacceptable with a third consumer or a second developer.

**Effort:** half a day. **Trigger:** a second frontend developer, or a mobile client.

### 3.6 Accessibility pass

**What:** keyboard navigation through the chat, ARIA live regions announcing streamed messages, focus management, contrast audit.

**Why:** a streaming chat interface is genuinely hostile to screen readers without live regions — content appears with no announcement. This is a real gap, not a checkbox.

**Effort:** two days. **Trigger:** any public product.

---

## Tier 4 — Scaling work

Each of these is covered in depth in [`13-Scalability.md`](./13-Scalability.md) and [`19-System-Design-Expansion.md`](./19-System-Design-Expansion.md). Listed here with triggers only.

| Item | Trigger | Why |
|---|---|---|
| **Caching MCP results** | Measured repeat-query rate > ~20% | Latency and external quota, not correctness |
| **Long-lived MCP servers over HTTP** | Memory pressure, or latency budget | Removes the subprocess failure mode rather than bounding it |
| **Circuit breakers per provider** | Any provider showing intermittent failure | A hanging provider starves the semaphore |
| **Retries with jitter** | Observed transient failure rate | Cheap resilience; needs the timeouts from 2.3 first |
| **Queue + workers** | Real users, or turns lost to deploys | **Durability, not throughput** — a turn shouldn't die on deploy |
| **Redis pub/sub relay** | The second backend instance | Correctness, not performance — sockets stop receiving events silently |
| **Checkpoints to Redis** | Postgres write pressure | One-line change; the checkpointer is already a strategy |
| **Read replicas** | Read load on the primary | Needs read-your-writes routing to avoid users missing their own writes |
| **Sharding by `user_id`** | Single-primary write ceiling | Clean because every query is user-scoped |

**Note the ordering principle:** the queue and the pub/sub relay come before caching and replicas, because they fix *correctness and durability* problems while the others fix *performance* problems. Performance problems annoy users; durability problems lose their work.

---

## Tier 5 — Things I'd consider and probably reject

Worth having opinions on, because interviewers ask.

| Idea | Verdict |
|---|---|
| **Vector search over past itineraries** | Interesting, and pgvector is already available. But it's a solution looking for a problem — I have no evidence users want "trips like this one." Would build it after seeing the demand, not before. |
| **Microservices** | No. My natural boundaries share a database and schema; splitting buys distributed transactions to get independent deploys I don't need. **I'd extract the agent workers only, because they have a genuinely different resource profile.** |
| **Multi-provider LLM** | Valuable for outage resilience, and the `parse_structured` boundary makes it feasible. But structured outputs are OpenAI-specific, so this is more work than it appears, and `CLAUDE.md` fixes the provider. |
| **Mobile app** | The API is ready. It's a product decision, not an engineering one. |
| **Real-time collaborative editing** | Enormous complexity — CRDTs or OT, presence, conflict resolution — for a use case nobody has asked for. |
| **Fine-tuned model for synthesis** | The largest possible cost saving and the largest quality risk. Only worth it at a scale where inference cost dominates, and only with evals in place first to detect the quality regression. |

**The pattern in this table is the useful part:** each rejection is on a specific ground — no evidence of demand, wrong problem shape, disproportionate complexity — not "we didn't have time."

---

## The roadmap as one picture

```mermaid
flowchart LR
    subgraph T1["Tier 1 — now (< 1 day total)"]
        A[CI pipeline]
        B[Error tracking]
        C[Log swallowed excs]
        D[Validation rate metric]
        E[bcrypt off event loop]
    end
    subgraph T2["Tier 2 — before users"]
        F[Rate limiting]
        G[Security headers]
        H[Timeouts]
        I[Structured logs + req IDs]
        J[Evals]
    end
    subgraph T3["Tier 3 — product"]
        K[Opening hours + drive time]
        L[Refresh tokens]
        M[httpOnly cookies]
        N[Pagination]
        O[Generated types]
        P[Accessibility]
    end
    subgraph T4["Tier 4 — scale"]
        Q[Queue + workers]
        R[Redis pub/sub]
        S[Caching]
        T[Replicas / sharding]
    end
    T1 --> T2 --> T3 --> T4
```

---

## Interview questions on this file

**Q: What would you build next?**
CI and error tracking, in that order, and both today. I have automatic deploys with no automated check that the commit is deployable, and exceptions in production are currently invisible. Neither is interesting work and both change what I *know* about the system, which everything else depends on.

**Q: That's not a feature. Don't you want to improve the product?**
The top product item is finishing the deferred validation rules — opening hours and drive-time feasibility — because an itinerary that sends you somewhere closed is technically valid and practically useless. But I'd want the validation-failure-rate metric first, because otherwise I have no way to know whether the change helped.

**Q: How do you decide what to build?**
Value over cost, with a bias toward feedback loops before features. And every item needs a trigger — the specific condition that makes it worth doing. An improvement without a trigger is a wish, and a roadmap of wishes gets prioritised by whatever seems fun that week.

**Q: What's the cheapest high-value thing on your list?**
Emitting validation failure rate as a metric. Under an hour, and it's a direct measure of AI output quality that I already compute every turn and discard. A prompt regression currently produces no signal anywhere in my system; that one counter changes it.

**Q (follow-up): You keep saying "not built." Doesn't that undersell the project?**
The opposite, I think. Everything on this list has a reason it isn't built and a trigger that would change that. That's a more useful thing to show than a longer feature list — it demonstrates I know where the edges are. **The alternative is claiming a cache I don't have and losing the room on the follow-up.**

---

**Next:** [`21-Interview-Cheat-Sheet.md`](./21-Interview-Cheat-Sheet.md) — one page of numbers, names, and one-liners.
