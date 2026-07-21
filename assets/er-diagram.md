# Assets — ER Diagram and Schema Reference

> The data model in one place: ER diagram, DDL, index plan, and the queries the schema actually serves. Full discussion in [`04-Database-Design.md`](../04-Database-Design.md); the JSONB decision is [`15-Design-Decisions.md`](../15-Design-Decisions.md) ADR-4.

---

## 1. ER diagram

```mermaid
erDiagram
    USERS ||--o{ TRIPS : owns
    TRIPS ||--o{ CONVERSATIONS : has
    CONVERSATIONS ||--o{ MESSAGES : contains

    USERS {
        uuid id PK
        string email UK "unique — the account-linking key"
        string hashed_password "NULL for Google-only accounts"
        string google_sub UK "NULL for password-only; stable id"
        timestamp created_at
        timestamp updated_at
    }

    TRIPS {
        uuid id PK
        uuid user_id FK "ON DELETE CASCADE"
        string destination
        date start_date
        date end_date
        int budget
        string status
        jsonb itinerary "NULL until synthesised"
        timestamp created_at
        timestamp updated_at
    }

    CONVERSATIONS {
        uuid id PK
        uuid trip_id FK "ON DELETE CASCADE"
        string thread_id "LangGraph checkpointer key"
        timestamp created_at
    }

    MESSAGES {
        uuid id PK
        uuid conversation_id FK "ON DELETE CASCADE"
        string role "user | assistant"
        text content
        timestamp created_at
    }
```

**One straight hierarchy, no many-to-many, no join tables.** That's not an accident — it's what makes sharding by `user_id` tractable later, because every row in the graph belongs to exactly one user.

---

## 2. DDL

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    hashed_password VARCHAR(255),              -- NULL: Google-only account
    google_sub      VARCHAR(255) UNIQUE,       -- NULL: password-only account
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT users_has_credential
        CHECK (hashed_password IS NOT NULL OR google_sub IS NOT NULL)
);

CREATE TABLE trips (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    destination VARCHAR(255) NOT NULL,
    start_date  DATE,
    end_date    DATE,
    budget      INTEGER,
    status      VARCHAR(32) NOT NULL DEFAULT 'draft',
    itinerary   JSONB,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT trips_dates_ordered
        CHECK (start_date IS NULL OR end_date IS NULL OR start_date <= end_date),
    CONSTRAINT trips_budget_positive
        CHECK (budget IS NULL OR budget > 0)
);

CREATE TABLE conversations (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id    UUID NOT NULL REFERENCES trips(id) ON DELETE CASCADE,
    thread_id  VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE messages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    role            VARCHAR(16) NOT NULL,
    content         TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT messages_role_valid CHECK (role IN ('user', 'assistant', 'system'))
);
```

**Note:** the `users_has_credential` CHECK is a constraint I'd *add* — it encodes the invariant that an account must be reachable by at least one auth method. Without it, an account with both columns NULL is unreachable and undeletable-by-the-user. Worth mentioning as a gap you spotted.

---

## 3. Indexes

**Created automatically:**

| Index | Source |
|---|---|
| `users_pkey` | PK |
| `users_email_key` | UNIQUE |
| `users_google_sub_key` | UNIQUE |
| `trips_pkey`, `conversations_pkey`, `messages_pkey` | PKs |

**Explicitly needed** — Postgres does **not** index foreign keys automatically, which surprises people:

```sql
CREATE INDEX idx_trips_user_id            ON trips(user_id);
CREATE INDEX idx_conversations_trip_id    ON conversations(trip_id);
CREATE INDEX idx_messages_conversation_id ON messages(conversation_id);
```

**The one I'd add next:**

```sql
CREATE INDEX idx_trips_user_created
    ON trips(user_id, created_at DESC);
```

Serves the dashboard query — "this user's trips, newest first" — with **one index doing both the filter and the sort**, so no separate sort step. Column order matters: equality predicate first, range/sort second.

**At message scale:**

```sql
CREATE INDEX idx_messages_conv_created
    ON messages(conversation_id, created_at DESC);
```

**If cross-trip JSONB search ever becomes a feature:**

```sql
CREATE INDEX idx_trips_itinerary_gin ON trips USING GIN (itinerary);
-- or, cheaper, for containment queries only:
CREATE INDEX idx_trips_itinerary_gin ON trips USING GIN (itinerary jsonb_path_ops);
```

**Partial index example** — if most trips are drafts and you only query completed ones:

```sql
CREATE INDEX idx_trips_completed ON trips(user_id, created_at DESC)
    WHERE status = 'completed';
```

Smaller index, faster scans, and it only costs writes on rows matching the predicate.

---

## 4. Index type cheat sheet

| Type | Use for | In this schema |
|---|---|---|
| **B-tree** | Equality, ranges, sorting — the default | Everything relational |
| **GIN** | Containment in JSONB, arrays, full-text | Would index `itinerary` if searched |
| **GiST** | Geometric, nearest-neighbour | Not used; would matter for geo-search |
| **BRIN** | Huge tables with natural physical ordering | Would suit `messages(created_at)` at scale |
| **Hash** | Equality only | Rarely worth it over B-tree |

---

## 5. Queries the schema serves

```sql
-- Dashboard: a user's trips, newest first
-- → idx_trips_user_created serves filter AND sort
SELECT id, destination, status, budget, created_at
FROM trips
WHERE user_id = $1
ORDER BY created_at DESC
LIMIT 20;

-- Ownership check — this IS the 404-not-403 mechanism.
-- "not yours" and "doesn't exist" are indistinguishable by construction.
SELECT * FROM trips WHERE id = $1 AND user_id = $2;

-- Conversation history, recent first
SELECT role, content, created_at
FROM messages
WHERE conversation_id = $1
ORDER BY created_at DESC
LIMIT 50;

-- Keyset pagination — NOT OFFSET.
-- OFFSET scans and discards every skipped row (page 500 is slow) and
-- skips/duplicates rows when data shifts mid-pagination.
SELECT * FROM trips
WHERE user_id = $1
  AND (created_at, id) < ($2, $3)
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- JSONB containment (needs the GIN index) — not a current feature
SELECT id, destination
FROM trips
WHERE itinerary @> '{"days":[{"blocks":[{"category":"beach"}]}]}';

-- Analytics: at scale this belongs in a separate store fed by CDC,
-- not served from the sharded transactional database.
SELECT destination, count(*) AS trips
FROM trips
WHERE created_at >= now() - interval '30 days'
GROUP BY destination
ORDER BY trips DESC
LIMIT 10;
```

---

## 6. The JSONB itinerary shape

Enforced by `app/schemas/itinerary.py` (the SSOT), not by the database:

```json
{
  "summary": "5 days across Kerala's backwaters and hill country",
  "total_cost": 18400,
  "currency": "INR",
  "days": [
    {
      "date": "2026-08-03",
      "weather": { "condition": "Light rain", "temp_c": 26, "source": "weather-mcp" },
      "blocks": [
        {
          "start": "09:00",
          "end": "11:30",
          "title": "Athirappilly Falls",
          "category": "sightseeing",
          "cost": 400,
          "place_ref": "places-mcp:ChIJ..."
        }
      ]
    }
  ],
  "travel_legs": [
    { "from": "Kochi", "to": "Munnar", "mode": "car", "duration_min": 240, "cost": 2800 }
  ],
  "hotel_options": [
    { "name": "…", "price_per_night": 2200, "place_ref": "places-mcp:ChIJ..." }
  ]
}
```

**`weather` and `place_ref` are never LLM-authored.** They're overwritten by `_attach_weather` and `_attach_grounding` after synthesis — which is the mechanism, not just the intention, behind "never trust the LLM for facts."

---

## 7. Normalized alternative, for the comparison

What full normalisation would look like, so you can draw both:

```mermaid
erDiagram
    TRIPS ||--o{ DAYS : has
    DAYS ||--o{ BLOCKS : has
    DAYS ||--o| WEATHER : has
    TRIPS ||--o{ TRAVEL_LEGS : has
    TRIPS ||--o{ HOTEL_OPTIONS : has
```

| | Normalized | JSONB (mine) |
|---|---|---|
| Tables | 6 | 1 |
| Reads per itinerary | 5 joins | 1 row |
| Migration per field change | Yes | No |
| Column-level constraints | Yes | No |
| Query into internals | Cheap | Needs GIN, slower |
| Schema location | Database | `schemas/itinerary.py` |

**The deciding sentence:** *no query in this system reads a Block without its Day.* Normalising adds joins to every read to buy a capability that is never used. The trade is acceptable **only because there is exactly one writer** — with a second writer, the constraint needs to move back into the database.

---

## 8. Transactions and isolation

**Boundary:** one transaction per HTTP request via the session dependency. For WebSocket turns, one transaction at the end of the turn in `_persist_turn` — seven events, one write.

**Default isolation: Read Committed.** Each statement sees a snapshot taken at statement start.

| Level | Prevents | Cost |
|---|---|---|
| Read Uncommitted | — (Postgres treats it as Read Committed) | — |
| **Read Committed** ← default | Dirty reads | Non-repeatable reads possible |
| Repeatable Read | + non-repeatable reads, phantoms (in PG) | Serialization failures to retry |
| Serializable | Everything | Highest abort rate |

Read Committed is correct here because there's no read-modify-write on a contended row — every write is scoped to one owning user.

**MVCC:** Postgres keeps multiple row versions, so **readers never block writers and writers never block readers.** The cost is dead tuples, which `VACUUM` reclaims; a table with heavy update churn and no autovacuum bloats.

**If contention appeared** — say two concurrent turns writing the same trip — I'd use **optimistic locking** (a `version` column with compare-and-set), not `SELECT FOR UPDATE`. Pessimistic locking would hold a row lock across a 25-second LLM call, which is exactly the thing you must never do.

---

## 9. Connection pooling

```python
engine = create_async_engine(settings.database_url, pool_pre_ping=True)
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)
```

| Setting | Why |
|---|---|
| `pool_pre_ping=True` | Issues `SELECT 1` before handing out a pooled connection. Managed Postgres and proxies drop idle connections; without this the first query after idle fails. Costs one round trip, prevents a class of intermittent 500s. |
| `expire_on_commit=False` | The default expires attributes after commit, so the next attribute access triggers a lazy reload — an implicit `await` you didn't write, raising `MissingGreenlet`. **The most common async-SQLAlchemy trap.** |

**At scale:** Postgres connections are ~10 MB each and the max is a few hundred, so *N app instances × pool size* hits the ceiling quickly. That's what **PgBouncer** in transaction-pooling mode solves — but transaction pooling breaks prepared statements and session-level state, so asyncpg needs `statement_cache_size=0`. Knowing that caveat is a strong signal.

---

## 10. Migrations

Alembic, async `env.py`, run in `docker-entrypoint.sh` before the app starts.

**Naming conventions** are set on the metadata so autogenerate produces deterministic constraint names — without them, generated names differ between environments and migrations become unreproducible.

**The rule that matters: expand-contract.** Never ship a destructive migration alongside the code that depends on it.

| Step | Deploy |
|---|---|
| 1. Add the new column (nullable) | Old code still works |
| 2. Deploy code writing both old and new | Both shapes valid |
| 3. Backfill | No downtime |
| 4. Deploy code reading only the new | Old column unused |
| 5. Drop the old column | Separate release |

**Code rolls back; migrations don't.** A destructive migration shipped with its dependent code makes rollback impossible — which is the failure mode that actually hurts.

**At scale:** run migrations as a separate job before any instance starts, rather than per-instance at boot. Alembic takes an advisory lock so concurrent boots are safe, but a dedicated job is clearer and lets you gate the deploy on migration success.
