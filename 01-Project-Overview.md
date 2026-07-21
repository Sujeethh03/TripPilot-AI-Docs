# 01 — Project Overview

> **Read this first.** Everything else in the knowledge base assumes you can explain *what* TripPilot is and *why it exists* without hesitating. Interviews are lost in the first 90 seconds, on this file's content, not on the clever parts.

---

## Executive Summary

**TripPilot AI** is a conversational, agentic travel planner for trips within India. Instead of filling forms, the user talks:

> *"5 days, ₹20k, Kerala, waterfalls and street food"*

A team of seven LangGraph-orchestrated agent nodes then: routes the turn, extracts structured intent, drafts a per-day skeleton, researches **real** data through four MCP tool servers (Google Places, OpenWeather, Google Directions, Frankfurter FX), synthesizes an hour-by-hour itinerary, and validates it with a **deterministic Python rule chain**. If the plan is infeasible, a bounded refine loop repairs it and revalidates — at most twice, then it ships with warnings. Every step streams live to the browser over a WebSocket.

**The one-line differentiator:** the LLM writes the *plan*; it is never trusted for *facts*. Weather, hotels, distances, and durations are attached deterministically from tool output after the LLM has spoken, and feasibility is decided by plain Python that an interviewer can read in 90 seconds.

**Status:** MVP feature-complete. Backend live at `https://trippilot-api.onrender.com`. 102 backend tests green, mypy strict, ruff clean.

---

## 1. Problem Statement

### 1.1 The user's problem

Planning a domestic Indian trip is a research problem disguised as a leisure activity. To plan five days in Kerala on ₹20,000, a person must:

1. Decide *where* — Kochi? Munnar? Alleppey? A mix?
2. Find out what's actually *there* — and whether it's worth it
3. Work out how long it takes to get *between* those places
4. Check whether it will be *raining* (in Kerala, this is not optional)
5. Find somewhere to *stay* in each place
6. Sequence it into days that a human can physically do
7. Keep a running total against ₹20,000
8. Redo steps 1–7 every time one assumption changes

Steps 1–7 take three to six hours across a dozen browser tabs — Google Maps, TripAdvisor, a weather site, three hotel aggregators, a couple of blogs, a spreadsheet. Step 8 is the killer: the work is **not incremental**. Changing "5 days" to "4 days" invalidates the sequencing, the budget, and half the bookings. Most people do it once, badly, and accept the result.

### 1.2 Why it is genuinely hard (the technical framing)

This is a **constraint satisfaction problem with a fuzzy objective function and unreliable inputs**:

| Dimension | Detail |
|---|---|
| **Hard constraints** | Budget, trip duration, physical travel time, opening hours |
| **Soft preferences** | "waterfalls", "street food", "not too rushed" — unquantified |
| **Objective** | "A good trip" — genuinely subjective, no closed-form scoring |
| **Inputs** | Live, external, rate-limited, occasionally wrong, occasionally down |
| **Interaction** | Iterative — the user's real preferences only emerge by reacting to a draft |

Classical optimization fails at the *soft preferences* and the *objective*. Pure LLMs fail at the *hard constraints* and the *inputs*. TripPilot's architecture is a direct answer to that split — and this framing is your best possible answer to "why is this project interesting?"

### 1.3 Why a pure LLM is not the answer

Ask GPT-4o directly for a Kerala itinerary and you get something that *looks* correct and is quietly wrong:

| Failure mode | Concrete example | TripPilot's answer |
|---|---|---|
| **Hallucinated places** | Recommends a waterfall that does not exist | Places come from the Google Places MCP; the Synthesizer is instructed to prefer researched candidates |
| **Impossible geography** | Munnar breakfast → Alleppey lunch (4.5h apart) | Directions MCP supplies real distance/duration |
| **Budget drift** | Line items sum to ₹31,000 for a ₹20,000 trip | `check_budget` — deterministic Python, +10% buffer, hard error |
| **Wrong day count** | Asked for 5 days, produced 3 | `check_day_count` — deterministic, hard error (this bug was **real**; see §14) |
| **Stale facts** | Confidently states a price from its training data | Prices are never LLM-sourced; hotels ship without price and this limitation is stated in the UI |
| **Invented weather** | "Sunny throughout!" in monsoon Kerala | `_attach_weather` **overwrites** any LLM weather with the real forecast |

> **Interview gold.** That last row is the crispest possible demonstration of the principle. The Synthesizer's prompt says "leave `weather` null" — and then the code overwrites it anyway (`synthesizer.py:45`). Prompt instructions are a *request*; code is a *guarantee*. Never rely on a request when a guarantee is available.

---

## 2. Existing Solutions

| Category | Examples | Strength | Why it doesn't solve this |
|---|---|---|---|
| **OTAs** | MakeMyTrip, Booking.com, Goibibo | Real inventory, real prices, real bookings | They sell *components* (a flight, a hotel). They don't *plan*. You still sequence the days yourself. |
| **Curated content** | TripAdvisor, Lonely Planet, travel blogs | Human judgement, trustworthy recommendations | Static and generic. Not personalized to *your* budget, *your* dates, *your* interests. No feasibility check. |
| **Packaged tours** | Thomas Cook, Veena World | Zero effort, fully feasible | Zero flexibility, high margin, fixed departures. The opposite of personalized. |
| **Raw ChatGPT** | GPT-4o, Claude, Gemini | Superb at conversation and personalization | Hallucinates places, invents distances, drifts over budget, no live data, no verification |
| **AI trip startups** | Layla, Mindtrip, Wonderplan | Conversational + some live data | Closest competitors. Generally weak on *deterministic verification* and thin on India-specific coverage (regional transport, INR budgets, monsoon) |

### The gap TripPilot occupies

```mermaid
quadrantChart
    title Personalization vs. Verified Feasibility
    x-axis "Generic" --> "Personalized"
    y-axis "Unverified" --> "Verified Feasible"
    quadrant-1 "The gap: TripPilot"
    quadrant-2 "Packaged tours"
    quadrant-3 "Blogs & guides"
    quadrant-4 "Raw ChatGPT"
    "Packaged tours": [0.2, 0.85]
    "TripAdvisor": [0.25, 0.35]
    "Raw ChatGPT": [0.85, 0.2]
    "MakeMyTrip": [0.4, 0.6]
    "TripPilot AI": [0.85, 0.8]
```

**The thesis:** conversational personalization *and* machine-verified feasibility. Everything else picks one.

---

## 3. Why This Project Exists

Two honest reasons — give both, in this order.

### 3.1 The product reason
A real, felt problem (§1.1) that current tools genuinely don't solve, in a market — Indian domestic travel — that is large, growing, and underserved by the AI-planning wave, which is overwhelmingly Europe/US-focused.

### 3.2 The engineering reason (say this one)

> "I wanted to build a system where an LLM does real work in production, and confront the thing everyone hand-waves: **LLMs are unreliable, and production systems can't be.** The interesting engineering isn't the prompt — it's the architecture that makes an unreliable component safe to depend on."

That architecture is three ideas:

1. **Constrain the output shape** — OpenAI structured outputs against Pydantic models, so the LLM cannot return malformed data.
2. **Verify with deterministic code** — feasibility is decided by six plain Python functions, not by asking the model "is this good?"
3. **Ground facts in tools, then overwrite** — the LLM never supplies weather, distance, hotels, or coordinates. Those are attached from MCP tool output *after* synthesis, overwriting whatever the model said.

**Portfolio constraint (from `CLAUDE.md`):** every line must be defensible end to end. This drove real decisions — no unexplained abstractions, no copy-pasted framework magic, KISS and YAGNI enforced. It is also why "not built" appears throughout this KB rather than aspirational hand-waving.

---

## 4. Features

### 4.1 Shipped and live-verified

| Feature | What it does | Where it lives |
|---|---|---|
| **Email/password auth** | Register, login, bcrypt hashing, JWT access tokens | `app/api/v1/auth.py`, `app/core/security.py` |
| **Google Sign-In** | ID-token verification, links to existing email account or creates a Google-only user | `app/core/google_oauth.py`, `auth.py:46` |
| **Trip CRUD** | Create/list/get/update/delete trips, ownership-enforced, paginated | `app/api/v1/trips.py` |
| **Conversational planning** | 7-node LangGraph pipeline, multi-turn, checkpointed per trip | `app/agents/graph.py` |
| **Live streaming** | WebSocket streams every agent step as it happens | `app/api/v1/chat.py`, `app/agents/streaming.py` |
| **Grounded research** | Real places, weather, hotels, driving legs via 4 MCP servers | `app/agents/nodes/researcher.py` |
| **Deterministic validation** | 6 rules; errors block, warnings ship | `app/agents/validation.py` |
| **Self-correction** | Bounded refine loop (max 2), then ship with warnings | `graph.py:47` |
| **Conversational refinement** | "swap day 3 for a beach day" → keeps days 1–2, rebuilds day 3 | `app/agents/nodes/refiner.py` |
| **Weather per day** | Real forecast attached to each day, overwriting the LLM | `synthesizer.py:45` |
| **Hotels** | 4 lodging options per destination (name/area/rating; **no prices**) | `mcp/places.py::search_hotels` |
| **Travel leg** | Origin → destination distance and duration, drive or transit | `researcher.py::_travel_leg` |
| **Route map** | Numbered markers in visiting order, client-side geocoded | `components/itinerary/RouteMap.tsx` |
| **PDF export** | Server-rendered itinerary PDF | `app/services/pdf.py` |
| **Conversation persistence** | Messages + agent event log + itinerary survive reload and restart | `chat.py::_persist_turn` |
| **Full purge delete** | Trip + conversation + messages + LangGraph checkpoint | `trips.py:84` |

### 4.2 Deliberately not built (and why)

Be ready to defend each of these. The *reason* is the answer, not the gap.

| Not built | Why | What would trigger it |
|---|---|---|
| **Redis caching** | Traffic doesn't justify the operational surface. Would add a second stateful dependency for a system with single-digit concurrent users. | Repeated identical MCP queries, or p95 latency dominated by tool calls |
| **Vector search / pgvector** | The DB extension is enabled in `docker-compose.yml`, but no corpus exists worth embedding. RAG over three blog posts is theatre. | A real corpus of curated place descriptions or user trip history |
| **Bus/train search** | Rome2Rio API access is gated/paid | Funding, or a keyless alternative |
| **Live hotel prices** | Requires paid inventory API. Shipping fake prices would be worse than shipping none. | Booking-partner API access |
| **Rate limiting** | Single-tenant portfolio deployment; would be first thing added for real users | Any public traffic |
| **E2E tests** | Playwright suite deferred; backend integration tests cover the contract | Team growth, or a second frontend dev |
| **Opening-hours validation** | Blocked on per-block coordinates in the `Itinerary` schema | Schema change to carry `place_id` per block |
| **Drive-time validation** | Same blocker — directions MCP is *ready*, the schema isn't | Same as above |

> **Interview line:** *"Two validator rules are written down as TODOs at `validation.py:158` because they're blocked on a schema change, not on the tool. The directions MCP already works. I chose not to bolt coordinates on hastily — that's a Single-Source-of-Truth change and it needs a migration, so it goes in the next slice."*

---

## 5. User Flow

### 5.1 The happy path, end to end

```mermaid
flowchart TD
    A[Landing page] --> B{Account?}
    B -- No --> C[Register: email + password<br/>or Google Sign-In]
    B -- Yes --> D[Login → JWT stored]
    C --> D
    D --> E[Dashboard: trip list]
    E --> F[New Trip dialog:<br/>destination, origin, dates,<br/>budget, transport mode]
    F --> G[POST /trips → trip + conversation created<br/>thread_id = trip.id]
    G --> H[Navigate to /trip/id?start=1]
    H --> I[WebSocket connects<br/>wss://…/ws/trips/id/chat?token=JWT]
    I --> J[Auto-kickoff turn:<br/>'Let's plan my trip.']
    J --> K[Agents run — events stream live]
    K --> L[Itinerary renders on the right<br/>chat acknowledgment on the left]
    L --> M{Happy?}
    M -- No --> N['Swap day 3 for a beach day']
    N --> O[Router → refine → Refiner → Validator]
    O --> L
    M -- Yes --> P[Download PDF]
    P --> Q[Trip persisted; reload restores everything]
```

### 5.2 What the user actually sees during a planning turn

This is the demo moment. Live-verified event sequence from a real Goa run:

```
route_decision      route=plan
agent_update        intake: understood the request
agent_update        planner: drafted 3 day(s)
agent_update        researcher: gathered live data
partial_itinerary   synthesizer → 1 day        ← LLM got it wrong
validation_report   is_valid=false
                    [day_count_mismatch] Itinerary has 1 day(s) but the trip is 3 day(s)
partial_itinerary   refiner → 3 days           ← self-corrected
validation_report   is_valid=true
assistant_message   "I've put together a 3-day Goa itinerary for around ₹7,500…"
complete            total_cost_inr=7500
```

> **Demo this.** The visible self-correction — model errs, deterministic validator catches it, refiner fixes it, revalidation passes — is the single most compelling 20 seconds of the project. It proves the architecture works rather than describing it.

### 5.3 The form-context flow (a subtle, good detail)

The user has already typed the destination, dates, and budget into the create-trip form. Re-asking for them in chat is infuriating. So on the **first turn of a fresh thread only**, `chat.py::_trip_context` (line 110) builds a one-line system message:

```
The traveller already provided these trip details in the booking form; treat
them as their stated request and do not ask for them again unless they change.
Destination: Goa; Dates: 2026-08-10 to 2026-08-13 (4 days); Budget: ₹18000.
```

The Intake node merges this with the user's text. Live result: a user typing only *"Let's plan my trip."* got a correct 4-day Goa itinerary with **zero clarifying questions**.

Note the guard at `chat.py:162` — `not snapshot.values.get("messages")`. Injected once per thread, never again. Re-injecting stale form data every turn would fight the user's later corrections.

---

## 6. Functional Requirements

| ID | Requirement | Status | Implementation |
|---|---|---|---|
| FR-1 | Register with email + password | ✅ | `POST /api/v1/auth/register` |
| FR-2 | Log in and receive a bearer token | ✅ | `POST /api/v1/auth/login` |
| FR-3 | Sign in with Google | ✅ | `POST /api/v1/auth/google` |
| FR-4 | Create a trip with destination/origin/dates/budget/transport | ✅ | `POST /api/v1/trips` |
| FR-5 | List own trips, paginated | ✅ | `GET /api/v1/trips?limit&offset` |
| FR-6 | Never see another user's trip | ✅ | Ownership in the repo query → 404 |
| FR-7 | Converse in natural language to plan | ✅ | `WS /ws/trips/{id}/chat` |
| FR-8 | See agent progress live | ✅ | 7 streamed event types |
| FR-9 | Ground the plan in real place data | ✅ | places MCP → `candidate_places` |
| FR-10 | Show real weather per day | ✅ | weather MCP → `_attach_weather` |
| FR-11 | Show real travel distance/duration | ✅ | directions MCP → `_travel_leg` |
| FR-12 | Suggest accommodation | ✅ | places MCP `includedType=lodging` |
| FR-13 | Verify feasibility without an LLM | ✅ | `validation.py`, 6 rules |
| FR-14 | Self-correct infeasible plans | ✅ | Bounded loop, cap 2 |
| FR-15 | Refine conversationally | ✅ | `refine` route → Refiner |
| FR-16 | Persist itinerary + conversation | ✅ | `_persist_turn` |
| FR-17 | Resume a conversation after restart | ✅ | `AsyncPostgresSaver` checkpoints |
| FR-18 | Export the itinerary as PDF | ✅ | `GET /trips/{id}/pdf` |
| FR-19 | Delete a trip and all its data | ✅ | Hard delete + cascade + checkpoint purge |
| FR-20 | Show the route on a map | ✅ | `RouteMap.tsx` (needs Maps key) |
| FR-21 | Book anything | ❌ | Out of scope — no inventory partner |
| FR-22 | Search buses/trains | ❌ | Rome2Rio gated |

---

## 7. Non-Functional Requirements

| ID | Category | Target | Status |
|---|---|---|---|
| NFR-1 | **Latency** — REST reads | p95 < 300 ms | Met (simple indexed queries) |
| NFR-2 | **Latency** — planning turn | 30–90 s acceptable, streamed | Met — *streaming is the mitigation*, not the fix |
| NFR-3 | **Latency** — first visible event | < 3 s | Met — `route_decision` fires after one `gpt-4o-mini` call |
| NFR-4 | **Memory** | Fit in 512 MB | Met, tightly: ~420 MB peak. See §12 |
| NFR-5 | **Availability** | Best-effort | Free tier spins down; cold start ~30 s |
| NFR-6 | **Durability** | Conversations survive restarts | Met — `CHECKPOINTER=postgres` |
| NFR-7 | **Security** | No cross-user data access | Met — ownership in every repo query |
| NFR-8 | **Security** | Secrets never in git | Met — `sync: false`, `.dockerignore` |
| NFR-9 | **Correctness** | No LLM-sourced facts | Met — deterministic overwrite |
| NFR-10 | **Resilience** | A dead tool degrades, never crashes | Met — `call_tool` returns `None` on any failure |
| NFR-11 | **Cost** | Cheap model for cheap work | Met — `gpt-4o-mini` routing/intake |
| NFR-12 | **Maintainability** | mypy strict, ruff, 102 tests | Met, CI-enforced |
| NFR-13 | **Observability** | Structured logs, tracing | ❌ **NOT BUILT** — platform logs only. Honest gap. |
| NFR-14 | **Rate limiting** | Per-user quotas | ❌ **NOT BUILT** |

> **NFR-2 is the interesting one.** A 30–90 second response is unacceptable by normal web standards. The architecture doesn't make it faster — it makes it *legible*. The user watches intake → planner → researcher → synthesizer → validator → refiner tick past. Perceived latency collapses even though wall-clock latency doesn't move. That's a **product** answer to a **systems** constraint, and interviewers notice when you have one.

---

## 8. Constraints

### 8.1 Technical

| Constraint | Consequence |
|---|---|
| **512 MB RAM** (Render free) | Directly caused the MCP memory redesign (§12). Forced `_MAX_CONCURRENT_CALLS = 2`. |
| **0.1 CPU** (Render free) | Process spawning was disproportionately expensive — the memory fix also cut latency. |
| **Service spins down** | Cold start ~30 s; `CHECKPOINTER=postgres` is mandatory, not optional. |
| **One free Postgres per workspace** | The region-mismatch fix required *deleting and recreating* the DB. Region is immutable. |
| **WebSockets can't set headers** | JWT goes in `?token=` query param — a real security trade-off (§07). |
| **MCP stdio sanitizes env** | Every secret must be passed explicitly per server (`mcp/config.py`) — which turned into a least-privilege win. |
| **fpdf2 core fonts are latin-1** | ₹ and emoji crash the encoder; PDF renders "Rs." defensively. |
| **Google Places has no free prices** | Hotels ship without prices, stated openly in the UI. |

### 8.2 Product & process

- **Solo developer** — scope is what one person can build and *defend*.
- **Portfolio project** — defensibility outranks feature count. Directly caused the "no abstraction until the second use case" rule from `CLAUDE.md`.
- **India-first** — INR everywhere, monsoon-aware, domestic distances.
- **OpenAI only** — a stated project constraint; no multi-provider abstraction (YAGNI).
- **No Docker on the dev machine** — the image was never built locally. Render's first build was its first real test. This is *why* the missing-`mcp_servers/` bug survived to deploy time (§14).

---

## 9. Assumptions

Stating assumptions explicitly is a senior-engineer tell. Each one below is a load-bearing bet.

| # | Assumption | If wrong |
|---|---|---|
| A1 | Users tolerate 30–90 s for a full plan **if they can watch it work** | The whole UX premise collapses; would need speculative pre-planning or a much smaller model |
| A2 | Google Places coverage of Indian tourist spots is adequate | Plans degrade toward generic; would need a curated India corpus (this is the real pgvector use case) |
| A3 | GPT-4o's structured output is reliable enough *given* deterministic validation | It is — because validation is the safety net, not the model |
| A4 | A 5-day weather forecast is enough | Trips planned >5 days ahead show `weather: null` for later days. Handled, not hidden. |
| A5 | One trip = one conversation thread | Cross-trip memory ("I hate early mornings") is impossible. Accepted for MVP. |
| A6 | Budget is one number in INR | No per-category budgets, no multi-currency trips. The currency MCP exists for conversion only. |
| A7 | Users travel with their own transport or arrange it themselves | No bus/train booking; `transport_mode` is driving/transit only |
| A8 | Trip data is not highly sensitive | Justifies localStorage JWT and the `?token=` WebSocket param. **Would not hold for payment data.** |
| A9 | Two refine iterations are enough | Live runs converge in one. If a plan is still invalid after two, it ships **with warnings** rather than looping forever — a deliberate liveness-over-perfection choice. |

> **A9 is a trap-question magnet.** *"What if it's still invalid after two rounds?"* → *"It ships, with the warnings attached and visible. That's a deliberate choice: an unbounded loop is an availability and cost incident, and a slightly-imperfect plan the user can see flaws in beats a spinner that never stops. The cap is a constant, `MAX_REFINEMENTS`, so it's one line to tune once I have data on convergence rates."*

---

## 10. Scope Boundaries

**In scope:** conversational planning, grounded research, deterministic feasibility, self-correction, live streaming, persistence, PDF export, auth.

**Out of scope:** booking/payments, flights, multi-city international trips, group collaboration, mobile apps, social features, offline mode.

**Why the boundary sits there:** everything in scope is *planning*. Everything out of scope is *transacting*. Transacting requires inventory partnerships, PCI compliance, and refund handling — none of which teach anything about agentic systems, and all of which would consume the entire project budget.

---

## Common Mistakes (when presenting this project)

| Mistake | Why it hurts | Do this instead |
|---|---|---|
| "It's a ChatGPT wrapper" | Undersells 90% of the work and invites dismissal | "It's an orchestration system that *uses* an LLM for the parts LLMs are good at, and deterministic code for the parts they aren't." |
| Leading with the tech stack | Nobody hires a list of nouns | Lead with the problem, then the one non-obvious decision |
| Claiming Redis/microservices/sharding | You'll be asked a follow-up and you'll fold | "Not built — here's the trigger metric and the plan" |
| Describing the self-correction loop | Weaker than showing it | Demo the day_count_mismatch → refiner → valid sequence |
| Saying "the AI validates the plan" | It's the *opposite* of what you built, and it's your best idea | "A deterministic Python rule chain validates it. Never an LLM." |
| Hiding the memory incident | It's your strongest engineering story | Volunteer it. 32 procs/1.6 GB → 3/174 MB, measured. |

---

## Interview Questions on this file

### Q: "Tell me about your project." (60–90 s)
> "TripPilot is a conversational travel planner for Indian trips. You type '5 days, ₹20k, Kerala, waterfalls and street food' and a LangGraph pipeline of seven agent nodes plans it — routing the turn, extracting structured intent, drafting day themes, researching real data through four MCP tool servers, synthesizing an hour-by-hour itinerary, and then validating it with **deterministic Python, not an LLM**.
>
> That last bit is the core idea. LLMs hallucinate distances and drift over budget, so nothing factual comes from the model. Weather, hotels, and driving times are attached from tool output *after* synthesis, overwriting whatever the model said. Feasibility is six plain rule functions. When validation fails, a bounded refine loop fixes it and revalidates — capped at two, then it ships with warnings.
>
> It's FastAPI plus async SQLAlchemy on Render, Next.js 14 on Vercel, and the whole run streams to the browser over a WebSocket so you watch the agents work. The most interesting thing I fixed was a production OOM where every planning turn was spawning about 32 MCP subprocesses; scoping tool discovery to one server and capping concurrency took peak memory from ~1.6 GB to 174 MB."

### Q: "Why would anyone use this over ChatGPT?"
> "For a *draft*, ChatGPT is fine. The difference shows the moment you act on it. ChatGPT will confidently put breakfast in Munnar and lunch in Alleppey — four and a half hours apart — and it'll sum a ₹20k budget to ₹31k without noticing. TripPilot can't, because those aren't LLM outputs. The distance comes from Google Directions and the budget is checked by a Python function with a hard error. Same conversational experience, verified output."

### Q: "What's the hardest part of the system?"
> "Making an unreliable component safe to depend on. The answer was three layers: constrain the output shape with structured outputs against Pydantic models, verify feasibility with deterministic code, and ground every fact in tool output that overwrites the model. The prompt asks the Synthesizer to leave weather null — but the code overwrites it regardless, because a prompt is a request and code is a guarantee."

### Q: "What would you do differently?"
> "Build the Docker image locally on day one. I didn't have Docker on my machine, so the image was never built until Render built it — and it shipped without the `mcp_servers/` directory. Every tool server would have failed with `ModuleNotFoundError` and the agents would have silently degraded to ungrounded LLM output. That's the worst class of bug: no crash, just quietly worse answers. I caught it reviewing the container surface before deploy, but I caught it by *reading*, not by *running*, and that's luck."

### Follow-ups you should expect
1. "Why LangGraph and not a plain loop?" → `15-Design-Decisions.md` ADR-1
2. "Why MCP and not direct API calls?" → ADR-2
3. "How do you know the validator is right?" → 11 exhaustive unit tests, `11-Testing.md`
4. "What happens if OpenAI is down?" → `parse_structured` returns `None`, nodes fall back; no crash, degraded output. Honest gap: no user-visible "AI unavailable" state.
5. "How much does a plan cost you?" → `09-AI-System.md` §Cost

---

## References
- **Next:** [`02-System-Architecture.md`](./02-System-Architecture.md)
- Design rationale: [`15-Design-Decisions.md`](./15-Design-Decisions.md)
- War stories: [`14-Project-Challenges.md`](./14-Project-Challenges.md)
- Source of truth for the spec: `../PROJECT_PLAN.md`
- Running build log: `../PROGRESS.md`
