# Assets — Mermaid Diagrams

> Every structural diagram in the knowledge base, collected in one file so you can copy the source, paste it into [mermaid.live](https://mermaid.live), and export a PNG if you need one.
>
> **Why Mermaid rather than the PNGs the original spec asked for:** you can *redraw* a Mermaid diagram on a whiteboard because you understand its structure. You cannot redraw a PNG you didn't draw. For interview preparation the source is strictly more useful than the image.
>
> **Sequence diagrams** live in [`sequence-diagrams.md`](./sequence-diagrams.md). **The ER diagram and DDL** live in [`er-diagram.md`](./er-diagram.md).

---

## 1. High-level architecture

```mermaid
flowchart TB
    subgraph Client["Client — Vercel"]
        UI[Next.js 14 App Router]
        TQ[TanStack Query<br/>server state]
        ZS[Zustand<br/>live turn]
        UI --- TQ
        UI --- ZS
    end

    subgraph Server["Backend — Render"]
        R[FastAPI routers]
        D[Dependencies<br/>auth · session]
        G[LangGraph<br/>7 nodes]
        REP[Repositories]
        R --> D --> G
        D --> REP
    end

    subgraph Tools["MCP tier — stdio subprocesses"]
        M1[places]
        M2[weather]
        M3[directions]
        M4[buses]
        M5[currency]
    end

    DB[(PostgreSQL 16<br/>+ pgvector)]
    AI[OpenAI<br/>gpt-4o / gpt-4o-mini]

    UI -->|REST| R
    UI <-->|WebSocket| R
    G -->|call_tool| M1 & M2 & M3 & M4 & M5
    G -->|parse_structured| AI
    REP --> DB
    G -->|checkpoints| DB
```

**Narration:** two arrows leave the client — REST for CRUD, WebSocket for the conversation. Inside the server, everything passes through dependencies before reaching logic. Two arrows leave the server to things it doesn't control, and **each has exactly one function guarding it**: `call_tool` and `parse_structured`.

---

## 2. The agent graph

```mermaid
flowchart TD
    START([user message]) --> CM[conversation_manager<br/>gpt-4o-mini]
    CM -->|route: clarify| CL[clarifier<br/>gpt-4o-mini]
    CM -->|route: plan| RS[researcher<br/>NO LLM — MCP fan-out]
    CL --> RESP
    RS --> SY[synthesizer<br/>gpt-4o + deterministic attach]
    SY --> VA[validator<br/>NO LLM — 6 pure rules]
    VA -->|invalid AND count < 2| RF[refiner<br/>gpt-4o]
    RF --> VA
    VA -->|valid OR count = 2| RESP[responder<br/>gpt-4o-mini]
    RESP --> END([stream + persist])

    style RS fill:#d4edda,stroke:#28a745
    style VA fill:#d4edda,stroke:#28a745
    style SY fill:#fff3cd,stroke:#ffc107
    style RF fill:#fff3cd,stroke:#ffc107
```

**Green = no LLM.** The researcher orchestrates tool calls; the validator is six pure Python functions. **The refinement cycle is bounded at `MAX_REFINEMENTS = 2`** — say that out loud when you draw the loop-back arrow, because an unbounded cycle in an agent graph is an unbounded invoice.

---

## 3. Deployment

```mermaid
flowchart TB
    U([User browser])

    subgraph V["Vercel"]
        NX[Next.js<br/>NEXT_PUBLIC_* baked at build]
    end

    subgraph RN["Render — single region"]
        direction TB
        DK[Docker container<br/>entrypoint: alembic upgrade head<br/>then exec uvicorn]
        PG[(Managed Postgres<br/>same region ★)]
        DK --> PG
    end

    EXT[External APIs]
    OAI[OpenAI]

    U -->|HTTPS| NX
    U -->|HTTPS + WSS| DK
    DK --> EXT
    DK --> OAI
```

**★ Same region is not cosmetic.** Render's internal hostnames are region-scoped; a cross-region database doesn't resolve. That was deploy failure #4.

---

## 4. Request flow — REST

```mermaid
flowchart LR
    A[Client] --> B[CORS middleware]
    B --> C[Router match]
    C --> D[HTTPBearer<br/>extract token]
    D --> E[jwt.decode<br/>algorithms=HS256 ★]
    E --> F[Load user]
    F --> G[Pydantic validate body<br/>→ 422 with field errors]
    G --> H[Handler]
    H --> I[Repository → SQL<br/>parameterised ★]
    I --> J[(Postgres)]
    J --> K[Commit]
    K --> L[Serialise via response model<br/>→ filters what can leak ★]
    L --> A
```

**Three ★ points:** the algorithm allowlist defeats `alg:none`; parameterisation makes SQL injection structurally impossible; the response model is a filter as much as a formatter, which is why a password hash can't accidentally appear in a response.

---

## 5. Authentication flows

```mermaid
flowchart TB
    subgraph REG["Register"]
        R1[email + password] --> R2[bcrypt cost 12<br/>salt embedded]
        R2 --> R3[INSERT user] --> R4[JWT]
    end
    subgraph LOG["Login"]
        L1[email + password] --> L2[find by email]
        L2 --> L3{hashed_password<br/>is None? ★}
        L3 -->|yes → Google-only| L4[uniform error ★]
        L3 -->|no| L5[bcrypt verify]
        L5 -->|fail| L4
        L5 -->|ok| L6[JWT]
    end
    subgraph GOO["Google"]
        G1[Google ID token] --> G2[verify signature]
        G2 --> G3[verify aud == my client_id ★★]
        G3 --> G4{find by google_sub}
        G4 -->|hit| G7[JWT]
        G4 -->|miss| G5{find by verified email}
        G5 -->|hit| G6[LINK google_sub]
        G5 -->|miss| G8[CREATE user<br/>hashed_password NULL]
        G6 --> G7
        G8 --> G7
    end
```

**★★ is the one that matters most.** The signature only proves *Google* issued the token; every Google-integrated app holds tokens signed by the same keys. Without the audience check, a token issued to any other application would be accepted — a complete authentication bypass.

**★ uniform error:** unknown email, wrong password, and Google-only account all return the same response. Different responses are a user-enumeration oracle.

---

## 6. WebSocket streaming

```mermaid
flowchart TD
    C[Client connects + token] --> A{_authorize}
    A -->|fail| X[close 4401 ★]
    A -->|ok| CTX[load trip context<br/>+ plan summary]
    CTX --> MSG[receive message]
    MSG --> ST["graph.astream(stream_mode='updates')"]
    ST --> EV["node_events(node, update)<br/>PURE FUNCTION ★"]
    EV --> SEND[send typed event]
    SEND --> ST
    ST -->|graph done| CP[complete_event]
    CP --> P["_persist_turn — ONE transaction ★"]
    P --> C
```

**★ 4401** is a custom close code in the application range — WebSocket has no status codes, so the client needs it to distinguish "auth failed, go log in" from "network dropped, retry."

**★ `node_events` is pure**, so the entire wire protocol is unit-testable without opening a socket.

**★ Persist once at the end**, not per event — the intermediate states have no value once the turn completes.

---

## 7. Error handling

```mermaid
flowchart TD
    E{Error origin}
    E -->|MCP call fails| M["except → return None<br/>gather(return_exceptions=True)"]
    M --> M2[Thinner itinerary,<br/>turn continues ★]
    E -->|LLM call fails| L[Turn fails,<br/>error event, socket stays open]
    E -->|Validation fails| V{count < 2?}
    V -->|yes| V1[refine]
    V -->|no| V2["return best effort<br/>+ warnings ★"]
    E -->|Refinement returns nothing| RF["`result or itinerary`<br/>return the original ★"]
    E -->|Auth fails| A[401 REST / 4401 WS]
    E -->|Not owned| N[404, not 403 ★]
    E -->|Bad input| B[422 + field errors]
    E -->|Config invalid| C[Crash at STARTUP ★]
```

**The pattern: degrade inside, fail loudly at the boundary.** External failures become missing data; input and config failures fail immediately and visibly.

---

## 8. Memory — the OOM, before and after

```mermaid
flowchart LR
    subgraph B["BEFORE — ~1.6 GB, OOM at 512 MB"]
        B1[researcher<br/>gather ~6 calls] --> B2[each call connects<br/>to ALL 5 servers]
        B2 --> B3["≈30 subprocesses<br/>× ~50 MB ≈ 1.5 GB ✗"]
    end
    subgraph A["AFTER — 174 MB measured"]
        A1[researcher<br/>gather ~6 calls] --> A2["Semaphore(2) ★"]
        A2 --> A3[each call connects<br/>to ONE server ★]
        A3 --> A4[3 subprocesses<br/>174 MB ✓]
    end
```

**Semaphore scope:** held across `get_tools` **and** `tool.ainvoke`, because that's the subprocess's entire lifetime. Releasing after discovery would let subprocesses overlap in the gap and the cap would be decorative.

---

## 9. Scaling tiers

```mermaid
flowchart LR
    T1["100 users<br/>─────<br/>breaks: cold starts<br/>fix: paid tier"]
    T2["1,000<br/>─────<br/>breaks: MEMORY<br/>MCP subprocesses<br/>fix: long-lived HTTP servers"]
    T3["10,000<br/>─────<br/>breaks: IN-PROCESS<br/>AGENT RUNTIME<br/>fix: queue + workers<br/>+ Redis pub/sub"]
    T4["100,000<br/>─────<br/>breaks: DB writes<br/>+ API quotas<br/>fix: replicas, checkpoints→Redis"]
    T5["1,000,000<br/>─────<br/>breaks: single-DB ceiling<br/>fix: shard by user_id"]
    T1 --> T2 --> T3 --> T4 --> T5
```

**Tier 3 is the real architectural boundary** — and note the reason is *durability*, not throughput: a 25-second turn coupled to a web process dies on every deploy.

---

## 10. Target architecture at scale

```mermaid
flowchart TB
    LB[Load balancer]
    subgraph API["API tier — stateless"]
        A1[instance]
        A2[instance]
    end
    WSG[WebSocket gateway tier]
    Q[(Queue)]
    subgraph W["Agent workers"]
        W1[worker]
        W2[worker]
    end
    PUB[(Redis pub/sub)]
    TC[(Tool cache)]
    TS[Tool services — long-lived HTTP]
    PGP[(Postgres primary<br/>sharded by user_id)]
    PGR[(Read replicas)]
    RD[(Redis: checkpoints)]
    LLM[LLM provider]

    LB --> A1 & A2 & WSG
    A1 --> Q
    Q --> W1 & W2
    W1 & W2 --> PUB --> WSG
    W1 & W2 --> TS <--> TC
    W1 & W2 --> LLM
    W1 & W2 --> RD
    A1 --> PGP
    A1 --> PGR
```

**Three changes from what I built:** agents move to workers (durability), the WebSocket gateway splits out (sockets can't be drained like HTTP requests), and MCP servers become long-lived HTTP services (removes the subprocess failure mode rather than bounding it).

---

## 11. Frontend state ownership

```mermaid
flowchart TB
    subgraph SS["TanStack Query — server state"]
        Q1[trips]
        Q2[conversation list]
        Q3[message history]
    end
    subgraph CS["Zustand — client state"]
        Z1[streaming tokens]
        Z2[socket status]
        Z3[turn in flight]
    end
    API[(Backend)]
    WS[WebSocket events]

    API --> SS
    SS -.->|seed ONCE on mount ★| CS
    WS --> CS

    style SS fill:#cfe2ff
    style CS fill:#f8d7da
```

**The dotted arrow is one-directional and fires once.** Making it bidirectional — or letting refetch-on-focus re-fire it — is the bug that silently reverted streamed messages.

---

## 12. Layered backend

```mermaid
flowchart TB
    H[HTTP / WebSocket] --> R[Routers<br/>status codes, serialisation]
    R --> D[Dependencies<br/>SessionDep · CurrentUser]
    D --> L[Logic<br/>agent graph · handlers]
    L --> RP[Repositories<br/>SQL only, no HTTPException ★]
    RP --> DB[(Postgres)]
    L --> MCP[call_tool ★]
    L --> AI[parse_structured ★]
```

**★ Repositories never raise `HTTPException`** — that would couple the data layer to the web framework and make it unusable from a CLI or a worker. **★ The two outbound functions are the only places the system talks to something it doesn't control.**

---

## 13. Existing solutions positioning

```mermaid
quadrantChart
    title Travel planning tools
    x-axis "Static content" --> "Personalised"
    y-axis "Manual effort" --> "Automated"
    quadrant-1 "Automated + personalised"
    quadrant-2 "Automated, generic"
    quadrant-3 "Manual, generic"
    quadrant-4 "Manual, personalised"
    "Travel blogs": [0.15, 0.15]
    "Booking engines": [0.30, 0.60]
    "Generic ChatGPT": [0.70, 0.75]
    "Human travel agent": [0.90, 0.20]
    "TripPilot": [0.85, 0.85]
```

**The honest framing when you present this:** generic ChatGPT gets you most of the way. What TripPilot adds is *grounding* (real place and weather data instead of plausible fabrication) and *deterministic feasibility checking*. That's the differentiator, and it's worth stating rather than overselling.

---

## Quick copy list

| Diagram | Use it for |
|---|---|
| 1 | "Explain your architecture" |
| 2 | "Walk me through your project" — **draw this one** |
| 3 | "How do you deploy" |
| 4 | "Walk me through a request" |
| 5 | "How does auth work" |
| 6 | "How does streaming work" |
| 7 | "How do you handle errors" |
| 8 | "Tell me about a hard bug" — **draw this one** |
| 9, 10 | "How would you scale this" |
| 11 | "How do you manage state" |
| 12 | "Explain your layers" |
| 13 | "Why does this project exist" |

**If you only rehearse drawing two, make them #2 and #8** — the graph and the OOM before/after. Those are the two you'll be asked for most.
