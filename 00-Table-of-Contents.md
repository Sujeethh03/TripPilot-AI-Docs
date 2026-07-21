# TripPilot AI — Complete Knowledge Base

> **Purpose.** This is not project documentation. It is a *textbook about your own project*, written so you can defend every line of it in a technical interview — from a TCS/Infosys fundamentals round to an Amazon/Google system-design loop.
>
> **Ground rule followed throughout:** every claim here is traced to real code in this repo. Where something is *not* built (Redis, sharding, E2E tests), it is labelled **NOT BUILT** and framed as "here is what I would do and why" — because claiming unbuilt work in an interview is the fastest way to fail it.

---

## How to use this knowledge base

| If you have… | Read this |
|---|---|
| 10 minutes before a call | `21-Interview-Cheat-Sheet.md` |
| 1 hour | `22-Final-Revision-Notes.md` → `01` → `02` |
| An architecture round tomorrow | `02`, `03`, `09`, `13`, `19` |
| A DBMS-heavy round (TCS/Infosys/Cognizant) | `04`, then `17` Q4–Q7 |
| A backend round | `05`, `08`, `16` |
| A frontend round | `06` |
| A security round | `07` |
| An AI/GenAI round | `09` |
| A DevOps round | `10` |
| A behavioural / "tell me about a hard bug" round | `14`, `15`, `18-Part-3` |
| A system-design round | `19`, then `13` |
| Full prep, cover to cover | `01` → `22` in order |

**The 36 interview questions** from the original brief are numbered Q1–Q32 across `17`, `18-Part-2`, and `18-Part-3`. Each one has all nine elements: beginner / intermediate / advanced answers, what the interviewer is evaluating, common mistakes, follow-ups *with answers*, the rehearsed 2–5 minute version, the whiteboard explanation, and the production perspective.

---

## File index

### Part I — The project
| # | File | What it covers |
|---|---|---|
| 00 | `00-Table-of-Contents.md` | This file. Navigation, reading paths, conventions. |
| 01 | `01-Project-Overview.md` | Problem statement, existing solutions, why this exists, features, user flows, functional + non-functional requirements, constraints, assumptions. |
| 02 | `02-System-Architecture.md` | High-level architecture, deployment topology, request flow, auth flow, agent flow, error-handling flow. Every arrow explained. |
| 03 | `03-Low-Level-Design.md` | Class/module design, design patterns actually used (Repository, Chain of Responsibility, Strategy, Singleton, Factory, Adapter), SSOT schema design. |

### Part II — The layers
| # | File | What it covers |
|---|---|---|
| 04 | `04-Database-Design.md` | ER diagram, schema, relationships, indexes, normalization, transactions, isolation levels, locking, connection pooling, query optimization, JSONB trade-off. |
| 05 | `05-Backend-Architecture.md` | Folder structure, DI, repository + service layers, Pydantic validation, exception handling, middleware, WebSockets, streaming, pagination. |
| 06 | `06-Frontend-Architecture.md` | Next.js App Router, RSC vs client components, the Zustand-vs-TanStack state split, forms, the WebSocket hook, performance, a11y. |
| 07 | `07-Authentication-and-Security.md` | JWT, Google OAuth ID-token flow, bcrypt, WebSocket auth, CORS, XSS/CSRF/SQLi, secrets management, rate limiting (NOT BUILT). |
| 08 | `08-API-Documentation.md` | Every REST endpoint, the WebSocket event protocol, status codes, error contracts, curl examples. |

### Part III — The interesting part
| # | File | What it covers |
|---|---|---|
| 09 | `09-AI-System.md` | LangGraph graph, the 7 nodes, prompt flow, structured outputs, model routing, the deterministic-validator principle, hallucination prevention, MCP tool calling, cost optimization, context window, vector search (NOT BUILT). |
| 10 | `10-Deployment-and-DevOps.md` | Docker, the entrypoint, Render blueprint, Vercel, CI, env vars, the five failed deploys, monitoring. |
| 11 | `11-Testing.md` | The 102-test suite, pytest fixtures, the LLM-mocking seam, integration tests against real Postgres, what's missing. |
| 12 | `12-Performance-Optimization.md` | The MCP memory incident (32 procs/1.6 GB → 3 procs/174 MB), latency budget, N+1, pooling, caching (NOT BUILT). |
| 13 | `13-Scalability.md` | 100 → 1M users, what breaks first at each tier and the fix. The single most-asked senior question. |

### Part IV — Judgement
| # | File | What it covers |
|---|---|---|
| 14 | `14-Project-Challenges.md` | Six real war stories with root cause + fix + lesson. Your behavioural-round ammunition. |
| 15 | `15-Design-Decisions.md` | ADR-style records: why LangGraph, why MCP, why JSONB, why deterministic validation, why Render over Replit, why no Redis yet. |
| 16 | `16-Code-Walkthrough.md` | File-by-file, function-by-function. Full request lifecycle traced end to end. |

### Part V — Interview preparation
| # | File | What it covers |
|---|---|---|
| 17 | `17-Interview-Questions-Part-1.md` | **Q1–Q9.** Project walkthrough, architecture, tech stack, database schema, normalization, authentication, JWT, OAuth, API design — each in the full 9-part format. |
| 18a | `18-Interview-Questions-Part-2.md` | **Q10–Q19 (engineering).** State management, performance bottleneck, concurrency, validation, third-party APIs, caching/Redis, security (SQLi/XSS/CSRF), async processing, ORM vs raw SQL, testing. |
| 18b | `18-Interview-Questions-Part-3.md` | **Q20–Q32 (process & behavioural).** Git workflow, CI/CD, env vars, logging & monitoring, scalability, JSON vs XML, plus requirement changes, technical debt, collaboration, individual contribution, resource constraints, extensibility, what you'd do differently. |
| 19 | `19-System-Design-Expansion.md` | "Design this for 10M users" — the whiteboard version. |
| 20 | `20-Future-Improvements.md` | Roadmap with reasoning; what you'd build next and why that order. |
| 21 | `21-Interview-Cheat-Sheet.md` | One-page. Numbers, names, one-liners. |
| 22 | `22-Final-Revision-Notes.md` | 30-second / 2-min / 5-min / 10-min pitches, likely questions, hard cross-questions, one-page + five-page revision sheets. |

### Assets
| File | What it covers |
|---|---|
| `assets/mermaid-diagrams.md` | 13 structural diagrams — architecture, agent graph, deployment, auth, streaming, error handling, the OOM before/after, scaling tiers, state ownership. |
| `assets/sequence-diagrams.md` | 10 sequence diagrams — REST request, the full WebSocket turn, all three auth flows, the MCP semaphore, the validation loop, deploy, cascade delete, the at-scale turn. |
| `assets/er-diagram.md` | ER diagram, full DDL, index plan with the composite index to add next, the queries the schema serves, transactions and isolation, pooling, migrations. |

> **On `architecture.png` / `er-diagram.png`:** these are listed in the requested structure but binary images cannot be authored here. Every diagram is provided as **Mermaid source**, which renders natively on GitHub, in VS Code, and on mermaid.live — and which you can export to PNG in one click. This is strictly better for an interview: you can *redraw* a Mermaid diagram on a whiteboard, which you cannot do with a PNG you didn't draw.

---

## The project in one paragraph

TripPilot AI is a conversational travel planner for Indian trips. A user types "5 days, ₹20k, Kerala, waterfalls and street food" and a **LangGraph**-orchestrated team of seven agent nodes routes the turn, extracts structured intent, drafts a day skeleton, researches *real* data (Google Places, OpenWeather, Google Directions, Frankfurter FX) through four **MCP tool servers**, synthesizes an hour-by-hour itinerary, and validates it with a **deterministic Python rule chain** — not an LLM. If validation fails, a bounded refine loop (max 2) fixes it and re-validates. The whole run streams to the browser over a **WebSocket** as it happens. Backend is FastAPI + async SQLAlchemy + Postgres on Render; frontend is Next.js 14 + TanStack Query + Zustand on Vercel.

---

## The numbers to memorize

| Metric | Value |
|---|---|
| Backend tests | 102, green |
| Agent nodes | 7 |
| MCP tool servers | 4 (weather, places, directions, currency) |
| Refine loop cap | `MAX_REFINEMENTS = 2` |
| Validation rules | 6 deterministic |
| Concurrent MCP call cap | `_MAX_CONCURRENT_CALLS = 2` |
| Memory fix | ~32 subprocesses / ~1.6 GB → **3 / 174 MB** |
| Failed deploys before green | 5 |
| Budget tolerance | +10% (`BUDGET_BUFFER`) |
| Max activities/day | 5 (`MAX_ACTIVITIES_PER_DAY`) |
| Models | `gpt-4o-mini` (router/intake), `gpt-4o` (planner/synth/refine) |
| Type checking | mypy `strict` clean |
| Live URL | `https://trippilot-api.onrender.com` |

---

## Conventions used in this knowledge base

- **NOT BUILT** — the feature is not in the repo. Explained anyway, because interviewers ask; always framed as "not built, here's the plan and the trigger for building it."
- **Code references** are `path/to/file.py:line` and are real. Go read them.
- **Interview answers** come in three depths (Beginner / Intermediate / Advanced) so you can match the room.
- **"What they're really asking"** boxes decode the question behind the question.

---

## The single most important instruction

There is exactly one way to fail an interview with this project: **claim more than you built.**

You built a real agentic system with a genuine, measured production incident. That is a *stronger* story than a fictional microservices platform. When asked about Redis, sharding, or Kafka, the winning answer is:

> "Not built — here's why it wasn't justified yet, here's the metric that would trigger it, and here's exactly how I'd add it."

That answer demonstrates YAGNI, cost awareness, and honesty in a single breath. Senior interviewers score it higher than a yes.

---

**Next:** [`01-Project-Overview.md`](./01-Project-Overview.md)
