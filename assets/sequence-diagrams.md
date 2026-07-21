# Assets — Sequence Diagrams

> Every interaction traced over time. Structural diagrams live in [`mermaid-diagrams.md`](./mermaid-diagrams.md); the data model lives in [`er-diagram.md`](./er-diagram.md).
>
> **Sequence diagrams are the right tool when the question is "in what order, and who talks to whom."** They're what you draw for "walk me through a request" — and the ordering is usually the answer, because most subtle bugs are ordering bugs.

---

## 1. REST — `POST /api/v1/trips`

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant M as CORS middleware
    participant R as Router
    participant D as Dependencies
    participant H as Handler
    participant Rep as Repository
    participant DB as Postgres

    C->>M: POST /api/v1/trips<br/>Authorization: Bearer …
    M->>M: origin in allowlist?
    M->>R: pass
    R->>R: match path + method
    R->>D: resolve SessionDep, CurrentUser
    D->>D: HTTPBearer extracts token
    D->>D: jwt.decode(algorithms=["HS256"])
    alt invalid token
        D-->>C: 401
    end
    D->>DB: SELECT user WHERE id = sub
    DB-->>D: User
    D->>H: inject session, user
    H->>H: Pydantic validates TripCreate
    alt validation fails
        H-->>C: 422 + field-level errors
    end
    H->>Rep: create(session, user.id, payload)
    Rep->>DB: INSERT … RETURNING (parameterised)
    DB-->>Rep: Trip row
    Rep-->>H: Trip ORM object
    H->>DB: COMMIT
    H->>H: serialise via TripRead
    H-->>C: 201 Created
```

**The point to make:** auth resolves at step 5–9, *before* the handler body exists. That's the structural guarantee of dependency-injected auth over an `if` statement at the top of each function — you can't forget to write it, and an endpoint's type signature documents whether it's public.

---

## 2. WebSocket — a full planning turn

The centrepiece diagram. This is the whole system in one flow.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant WS as chat.py
    participant G as LangGraph
    participant MCP as MCP pool
    participant AI as OpenAI
    participant DB as Postgres

    C->>WS: connect + token
    WS->>WS: _authorize()
    alt auth fails
        WS-->>C: close 4401
    end
    WS->>DB: load conversation, _trip_context, _plan_summary
    DB-->>WS: state
    WS-->>C: connected

    C->>WS: {"message": "5 days Kerala, ₹20k"}
    WS->>G: astream(state, stream_mode="updates")

    G->>AI: conversation_manager (gpt-4o-mini, RouteDecision)
    AI-->>G: route=plan, refinement_count=0
    G-->>WS: update
    WS->>WS: node_events() → events
    WS-->>C: node_start

    G->>MCP: researcher: gather(places×5, weather, directions)
    Note over MCP: Semaphore(2) — at most 2 subprocesses
    MCP-->>G: results (failures → None)
    G-->>WS: update
    WS-->>C: research_done

    G->>AI: synthesizer (gpt-4o, Itinerary schema)
    AI-->>G: Itinerary
    G->>G: _attach_weather() — deterministic overwrite
    G->>G: _attach_grounding() — deterministic overwrite
    G-->>WS: update
    WS-->>C: itinerary

    G->>G: validator — 6 pure rules, NO LLM
    alt invalid AND refinement_count < 2
        G->>AI: refiner (gpt-4o)
        AI-->>G: revised Itinerary
        G->>G: _carry_facts(old, new)
        G->>G: re-validate
    end
    G-->>WS: validation

    G->>AI: responder (gpt-4o-mini)
    AI-->>G: user-facing message
    G-->>WS: complete_event
    WS->>DB: _persist_turn — ONE transaction
    WS-->>C: complete
```

**Four things to point at while narrating:**

1. **Auth at handshake** (steps 2–4). Close code 4401 lets the client distinguish auth failure from a network drop.
2. **The semaphore note.** This is where the OOM story attaches.
3. **`_attach_weather` and `_attach_grounding` come *after* synthesis.** Order is the design — attachment overwrites whatever the model invented.
4. **Persist once at the end.** Seven events per turn; one write.

---

## 3. Registration

```mermaid
sequenceDiagram
    participant C as Client
    participant A as auth.py
    participant S as security.py
    participant DB as Postgres

    C->>A: POST /auth/register {email, password}
    A->>DB: SELECT user WHERE email = ?
    alt exists
        A-->>C: 400 (already registered)
    end
    A->>S: hash_password(password)
    Note over S: bcrypt cost 12 ≈ 250 ms<br/>salt generated + embedded in hash<br/>⚠ blocks the event loop
    S-->>A: hash
    A->>DB: INSERT user (hashed_password = hash, google_sub = NULL)
    A->>S: create_access_token(sub=user.id)
    S-->>A: JWT (HS256)
    A-->>C: 201 {access_token}
```

**The ⚠ is worth volunteering.** bcrypt at cost 12 blocks for ~250 ms inside an `async def`, stalling every concurrent request on that worker. Invisible at one user; a throughput ceiling at any real login rate. Fix: `asyncio.to_thread`.

---

## 4. Login, including the Google-only guard

```mermaid
sequenceDiagram
    participant C as Client
    participant A as auth.py
    participant S as security.py
    participant DB as Postgres

    C->>A: POST /auth/login {email, password}
    A->>DB: SELECT user WHERE email = ?
    DB-->>A: user or None

    alt user is None
        A-->>C: _invalid_credentials()
    end
    alt user.hashed_password is None
        Note over A: Google-only account —<br/>must guard, else comparing<br/>a password against nothing
        A-->>C: _invalid_credentials()
    end

    A->>S: verify_password(password, hash)
    alt mismatch
        A-->>C: _invalid_credentials()
    end
    A->>S: create_access_token(sub=user.id)
    A-->>C: 200 {access_token}
```

**All four failure paths return the identical response.** Different responses for "no such email" and "wrong password" is a user-enumeration oracle — an attacker learns which addresses are registered.

---

## 5. Google sign-in and account linking

```mermaid
sequenceDiagram
    participant C as Client
    participant GO as Google
    participant A as auth.py
    participant DB as Postgres

    C->>GO: consent flow
    GO-->>C: ID token (JWT: sub, email, email_verified, aud)
    C->>A: POST /auth/google {id_token}

    A->>GO: fetch JWKS (public keys)
    A->>A: verify signature
    A->>A: verify aud == MY_CLIENT_ID
    Note over A: ★ Without this, a token issued<br/>to ANY other Google app is accepted<br/>= full authentication bypass
    A->>A: verify email_verified == true

    A->>DB: SELECT user WHERE google_sub = ?
    alt found
        DB-->>A: user
    else not found
        A->>DB: SELECT user WHERE email = ?
        alt found
            A->>DB: UPDATE user SET google_sub = ?
            Note over A: linking — safe ONLY because<br/>Google verified the email
        else not found
            A->>DB: INSERT user (hashed_password = NULL)
        end
    end
    A->>A: create_access_token(sub=user.id)
    A-->>C: 200 {access_token}
    Note over GO: Google is now out of the picture
```

**Key on `google_sub`, not email.** `sub` is stable for the life of the account; email can change.

---

## 6. MCP call under the semaphore

```mermaid
sequenceDiagram
    participant R as researcher
    participant P as client_pool
    participant SEM as Semaphore(2)
    participant SP as subprocess
    participant EXT as External API

    R->>P: call_tool("places", "search", {...})
    P->>SEM: acquire
    Note over SEM: blocks if 2 already held
    SEM-->>P: slot

    rect rgb(255, 245, 230)
        Note over P,SP: ★ subprocess lifetime =<br/>exactly the semaphore's hold
        P->>SP: get_tools("places") — spawn ONE server
        SP-->>P: tool list
        P->>SP: tool.ainvoke(args)
        SP->>EXT: HTTP
        EXT-->>SP: response
        SP-->>P: raw result
    end

    P->>SEM: release
    P->>P: _extract_text(raw) — outside the lock
    P-->>R: str

    Note over P: on exception → return None<br/>(⚠ also swallows my own bugs)
```

**The shaded region is the answer to the follow-up question.** The semaphore is held across *both* discovery and invocation because the subprocess exists for that whole window. Release after discovery and subprocesses from many calls overlap in the gap — the cap becomes decorative.

`_extract_text` sits deliberately *outside* the lock: pure parsing, no subprocess, so holding the slot for it would waste capacity.

---

## 7. Validation and the bounded refinement loop

```mermaid
sequenceDiagram
    participant S as synthesizer
    participant V as validator
    participant RU as 6 rules
    participant RT as _route_after_validator
    participant RF as refiner

    S->>V: Itinerary
    V->>RU: run ALL six (aggregating, not short-circuiting)
    Note over RU: not_empty · day_count · budget(±10%)<br/>pacing(≤5/day) · time_ordering · meals
    RU-->>V: list[Issue] with severities
    V->>V: is_valid = no issue has severity "error"
    Note over V: warnings surface to the user<br/>WITHOUT triggering the loop
    V->>RT: state

    alt not valid AND refinement_count < 2
        RT->>RF: "refine"
        RF->>RF: LLM revises the itinerary
        RF->>RF: _carry_facts(old, new) — preserve grounding
        RF->>RF: return result or itinerary — never None
        RF->>V: revised Itinerary
    else valid OR budget exhausted
        RT->>RT: "end" — best effort + warnings
    end
```

**Two design points:** the rules aggregate rather than short-circuit, because a user fixing their trip wants the full list, not one problem at a time. And `MAX_REFINEMENTS = 2` is what makes this an engineered cycle rather than an unbounded one — in an agent graph, an unbounded loop is an unbounded invoice.

---

## 8. Deployment

```mermaid
sequenceDiagram
    participant Dev as git push main
    participant GH as GitHub
    participant RN as Render
    participant CN as Container
    participant DB as Postgres
    participant VC as Vercel

    Dev->>GH: push
    Note over GH: ⚠ NO CI GATE —<br/>tests never run before deploy

    par backend
        GH->>RN: webhook
        RN->>RN: docker build (layer cache)
        RN->>CN: start container
        CN->>DB: alembic upgrade head
        Note over CN: migrations are part of deploy,<br/>not a step you remember
        CN->>CN: exec uvicorn
        Note over CN: exec ⇒ app becomes PID 1<br/>⇒ receives SIGTERM<br/>⇒ graceful shutdown
        RN->>CN: health check
        RN->>RN: route traffic
    and frontend
        GH->>VC: webhook
        VC->>VC: next build (NEXT_PUBLIC_* baked in)
        VC->>VC: deploy
    end
```

**Without `exec`**, the shell stays PID 1, Docker's `SIGTERM` goes to the shell, the shell ignores it, and the container is `SIGKILL`ed after the grace period — killing in-flight requests. One word, real consequence.

---

## 9. Cascade delete

```mermaid
sequenceDiagram
    participant C as Client
    participant T as trips.py
    participant DB as Postgres
    participant CP as Checkpointer

    C->>T: DELETE /trips/{id}
    T->>DB: SELECT trip WHERE id = ? AND user_id = ?
    Note over T: filtering on user_id in the QUERY<br/>⇒ "not yours" and "doesn't exist"<br/>are the same code path ⇒ 404 ★
    alt not found or not owned
        T-->>C: 404
    end
    T->>DB: DELETE FROM trips WHERE id = ?
    DB->>DB: CASCADE → conversations
    DB->>DB: CASCADE → messages
    Note over DB: enforced by Postgres, not the ORM —<br/>holds even for a DELETE from psql
    T->>CP: adelete_thread(thread_id) — best effort
    Note over CP: ⚠ outside the FK graph;<br/>a genuine loose end
    T-->>C: 204
```

**★ 404 rather than 403** is structural here, not remembered. Because ownership is a `WHERE` clause, there is no code path that could accidentally return 403 and confirm the resource exists.

---

## 10. Target architecture — a turn that survives everything

```mermaid
sequenceDiagram
    participant C as Client
    participant API
    participant Q as Queue
    participant W as Worker
    participant R as Redis
    participant G as WS gateway

    C->>API: POST /turns {msg, idempotency_key}
    API->>API: INSERT turns (UNIQUE key)
    Note over API: duplicate ⇒ return existing turn_id<br/>★ at-least-once delivery makes<br/>this mandatory
    API->>Q: enqueue(turn_id)
    API-->>C: 202 {turn_id}
    C->>G: WS subscribe(conversation_id)

    Q->>W: deliver(turn_id)
    W->>R: load checkpoint
    loop per graph node
        W->>W: run node
        W->>R: save checkpoint
        W->>R: publish(conv_id, event)
        R->>G: event
        G-->>C: event
    end
    W->>W: persist turn (single txn)
    W->>Q: ack

    Note over W,Q: crash before ack ⇒ redelivery<br/>⇒ resumes from last checkpoint,<br/>not from scratch ★
```

**The per-node checkpoint is what makes retry cheap.** Without it, a crash 20 seconds into a 25-second turn means paying for every completed LLM call again.

---

## When to draw which

| Question | Diagram |
|---|---|
| "Walk me through a request" | #1 |
| "Walk me through your project" / "how does the AI work" | **#2** |
| "How does auth work" | #3–5 (pick one; #5 if they mention OAuth) |
| "Tell me about your worst bug" | **#6** |
| "How do you prevent hallucination" | #7 |
| "How do you deploy" | #8 |
| "What happens when you delete a user" | #9 |
| "Design this for scale" | #10 |

**Rehearse drawing #2 and #6 until they're automatic.** Everything else you can talk through without a diagram.
