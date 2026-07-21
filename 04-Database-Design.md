# 04 — Database Design

> **The highest-yield file for Indian service-company interviews.** TCS, Infosys, Cognizant, Capgemini, and Accenture rounds are DBMS-heavy: normalization, indexes, joins, transactions, isolation levels. This file gives you both the *project answer* and the *fundamentals answer* for each.

---

## Executive Summary

TripPilot uses **PostgreSQL 16** with four tables — `users`, `trips`, `conversations`, `messages` — plus LangGraph's own checkpoint tables in the same database. The schema is in **3NF for relational data**, with one deliberate denormalization: the itinerary is stored as a **JSONB column** rather than normalized `days`/`blocks` tables.

That JSONB decision is the interesting one and you will be asked about it. The short version: the itinerary is a **document with a single owner, read whole, written whole, never queried by its internals** — which is the exact profile where JSONB beats normalization.

Access is **async SQLAlchemy 2.0** with `asyncpg`, connection-pooled, with **ownership enforced inside every query** rather than checked afterwards.

---

## 1. ER Diagram

```mermaid
erDiagram
    USERS ||--o{ TRIPS : "owns"
    TRIPS ||--o| CONVERSATIONS : "has one"
    CONVERSATIONS ||--o{ MESSAGES : "contains"

    USERS {
        uuid id PK
        varchar(320) email UK "indexed"
        varchar(64) google_id UK "nullable"
        varchar(255) name "nullable"
        varchar(255) hashed_password "NULL for Google-only"
        jsonb preferences "default {}"
        timestamp created_at
    }

    TRIPS {
        uuid id PK
        uuid user_id FK "indexed, ON DELETE CASCADE"
        varchar(255) title
        varchar(255) destination
        varchar(255) origin "starting point"
        varchar(32) transport_mode "driving|transit"
        date start_date
        date end_date
        int budget_inr "CHECK > 0"
        varchar(32) status "default draft"
        jsonb itinerary "THE denormalization"
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at "soft delete"
    }

    CONVERSATIONS {
        uuid id PK
        uuid trip_id FK "indexed, ON DELETE CASCADE"
        uuid thread_id UK "LangGraph checkpoint key"
        timestamp created_at
        timestamp deleted_at
    }

    MESSAGES {
        uuid id PK
        uuid conversation_id FK "indexed, ON DELETE CASCADE"
        varchar(16) role "user|assistant|system"
        text content
        jsonb agent_events "streamed event log"
        timestamp created_at
    }
```

### Relationship cardinalities and why

| Relationship | Cardinality | Reasoning |
|---|---|---|
| `users → trips` | 1:N | A user plans many trips. Obvious. |
| `trips → conversations` | 1:0..1 | Created together in `create_trip`, so effectively 1:1. Modelled as a separate table because the conversation has its own lifecycle key (`thread_id`) and its own children. Also leaves room for multiple conversations per trip (e.g. a "replan from scratch" thread) without a migration. |
| `conversations → messages` | 1:N | The transcript. |

> **Anticipate this:** *"Why isn't `thread_id` just a column on `trips`?"*
>
> *"It could be, and for the MVP it would work — `thread_id` currently equals `trip.id`. I kept `conversations` separate because it owns the messages and because collapsing it would mean a trip can only ever have one conversation thread. The cost is one join to get messages by trip, which is exactly what `MessageRepository.list_by_trip` does. It's a small bet on a plausible future requirement — 'start a fresh plan for this trip, keep the old one' — that costs one indexed join today."*

---

## 2. Full DDL

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY,
    email           VARCHAR(320) NOT NULL UNIQUE,
    google_id       VARCHAR(64) UNIQUE,
    name            VARCHAR(255),
    hashed_password VARCHAR(255),
    preferences     JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMP NOT NULL DEFAULT now(),
    CONSTRAINT pk_users PRIMARY KEY (id)
);
CREATE INDEX ix_users_email ON users (email);

CREATE TABLE trips (
    id             UUID PRIMARY KEY,
    user_id        UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title          VARCHAR(255),
    destination    VARCHAR(255),
    origin         VARCHAR(255),
    transport_mode VARCHAR(32),
    start_date     DATE,
    end_date       DATE,
    budget_inr     INTEGER,
    status         VARCHAR(32) NOT NULL DEFAULT 'draft',
    itinerary      JSONB,
    created_at     TIMESTAMP NOT NULL DEFAULT now(),
    updated_at     TIMESTAMP NOT NULL DEFAULT now(),
    deleted_at     TIMESTAMP,
    CONSTRAINT ck_trips_budget_positive CHECK (budget_inr > 0),
    CONSTRAINT ck_trips_dates_ordered   CHECK (start_date <= end_date)
);
CREATE INDEX ix_trips_user_id ON trips (user_id);

CREATE TABLE conversations (
    id         UUID PRIMARY KEY,
    trip_id    UUID NOT NULL REFERENCES trips(id) ON DELETE CASCADE,
    thread_id  UUID NOT NULL UNIQUE,
    created_at TIMESTAMP NOT NULL DEFAULT now(),
    deleted_at TIMESTAMP
);
CREATE INDEX ix_conversations_trip_id ON conversations (trip_id);

CREATE TABLE messages (
    id              UUID PRIMARY KEY,
    conversation_id UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    role            VARCHAR(16) NOT NULL,
    content         TEXT NOT NULL,
    agent_events    JSONB,
    created_at      TIMESTAMP NOT NULL DEFAULT now()
);
CREATE INDEX ix_messages_conversation_id ON messages (conversation_id);
```

### Key column decisions

| Decision | Why | Trade-off |
|---|---|---|
| **UUID primary keys** | Generated client-side (`default=uuid4`) so the app knows the ID before INSERT — which is what lets `create_trip` set `thread_id = trip.id` without a round trip. Also non-enumerable: `/trips/1`, `/trips/2` would let anyone probe for existence. | 16 bytes vs 4; random UUIDv4 causes B-tree index fragmentation. At this scale, irrelevant. UUIDv7 (time-ordered) would fix it if it ever mattered. |
| **`VARCHAR(320)` email** | RFC 5321 max: 64 local + @ + 255 domain | None |
| **`hashed_password` nullable** | Google-only accounts have no password. Drives the `is None` check at `auth.py:39`. | A nullable column encoding two account types. A `CHECK (hashed_password IS NOT NULL OR google_id IS NOT NULL)` would enforce "at least one auth method" — a genuine improvement I'd add. |
| **`preferences` JSONB, default `{}`** | Free-form user prefs without a migration per key | Unqueryable without GIN. Currently unused — honest: it's scaffolding for future cross-trip memory. |
| **`TIMESTAMP` not `TIMESTAMPTZ`** | Simplicity | **A real weakness.** It caused a bug: `soft_delete` had to write `datetime.now(UTC).replace(tzinfo=None)` to match the column type. `TIMESTAMPTZ` is the correct choice and I'd migrate to it. |
| **CHECK constraints** | `budget_inr > 0`, `start_date <= end_date` — invariants enforced by the database, not just Pydantic | Application validation can be bypassed (a migration script, a psql session). Database constraints cannot. **Defence in depth.** |
| **`ON DELETE CASCADE` everywhere** | Deleting a trip removes its conversation and messages atomically, in the database | Cascades can surprise. Deliberate here: `hard_delete` relies on it, tested by `test_delete_purges_all_trip_data`. |

> **The `TIMESTAMP` admission is worth volunteering.** *"I used `TIMESTAMP WITHOUT TIME ZONE` and it was a mistake. It bit me in `soft_delete`, where I had to strip tzinfo off a UTC datetime to match the column. `TIMESTAMPTZ` stores an absolute instant and converts on the way out; `TIMESTAMP` stores a wall-clock reading with no context, so it's only correct if every writer agrees on a zone by convention. Convention isn't a constraint. It's a one-line Alembic migration and I'd do it."*

Self-criticism with a specific fix is one of the highest-scoring things you can say.

---

## 3. Normalization

### The theory (they will ask you to define these)

| Form | Rule | Plain English |
|---|---|---|
| **1NF** | Atomic values, no repeating groups | No comma-separated lists in a column |
| **2NF** | 1NF + no partial dependency on a composite key | Every non-key column depends on the *whole* key |
| **3NF** | 2NF + no transitive dependency | Non-key columns depend on the key, *nothing but the key* |
| **BCNF** | Every determinant is a candidate key | Stricter 3NF; fixes rare overlapping-key anomalies |

### TripPilot's relational tables: 3NF

Take `trips`. Primary key `id`. Every other column — `user_id`, `title`, `destination`, `budget_inr`, `status` — depends on `id` directly. No partial dependencies (single-column key, so 2NF is automatic). No transitive dependencies: no column is determined by another non-key column.

`users`, `conversations`, and `messages` are 3NF by the same argument.

> **Watch for the trick question:** *"Is `end_date` transitively dependent on `start_date` and duration?"*
>
> *"No. There's no `duration` column — duration is derived at read time (`chat.py:120` computes `(end_date - start_date).days + 1`). If I stored `duration_days` alongside both dates, *that* would be a 3NF violation, because duration would be determined by two other non-key columns. Deriving it is the normalized choice."*

### The JSONB denormalization

`trips.itinerary` stores an entire nested document. Strictly, this violates 1NF — the value is not atomic.

**The normalized alternative:**

```sql
CREATE TABLE itinerary_days (
    id UUID PRIMARY KEY,
    trip_id UUID REFERENCES trips(id) ON DELETE CASCADE,
    day_number INT NOT NULL,
    weather_min_c REAL, weather_max_c REAL, weather_condition VARCHAR(64)
);
CREATE TABLE itinerary_blocks (
    id UUID PRIMARY KEY,
    day_id UUID REFERENCES itinerary_days(id) ON DELETE CASCADE,
    time VARCHAR(5), activity TEXT, location TEXT,
    cost_inr INT, notes TEXT, sort_order INT
);
CREATE TABLE itinerary_hotels (...);
CREATE TABLE itinerary_travel_legs (...);
```

**Four extra tables. Now compare the operations that actually happen:**

| Operation | JSONB | Normalized |
|---|---|---|
| Read a trip for display | 1 row, 1 query | 1 + 4 joins, or 5 queries |
| Save a plan after a turn | 1 `UPDATE` | DELETE all children + re-INSERT ~20 rows, in a transaction |
| **Replace on refinement** | 1 `UPDATE` | Full delete-and-rebuild — the itinerary is regenerated wholesale, not patched |
| Add a field (e.g. `hotels`) | Zero migrations | 1 new table + migration + model + repo methods |
| PDF export | Parse one document | 5 queries, reassemble in memory |
| "All trips visiting Munnar" | Slow without a GIN index | Fast, indexed |
| Aggregate "average cost per day across users" | Painful | Trivial SQL |

**The decisive argument:** the itinerary is **never partially updated**. Every refinement produces a *whole new itinerary* from the LLM and replaces the previous one (`refiner.py:63` returns a complete `Itinerary`). Normalization's core benefit — updating one field without touching others — is worth nothing when there are no partial updates. Meanwhile every read is a whole-document read.

**And the schema is already defined elsewhere.** `app/schemas/itinerary.py` is the SSOT (§03). Normalized tables would be a *second* definition of the same structure, which must be kept in sync manually. JSONB means Postgres stores exactly what Pydantic validated.

> **The full answer to "isn't JSONB just being lazy?":**
>
> *"It's a document with a single owner, read whole, written whole, and never queried by its internals — that's the exact profile where JSONB wins. The itinerary is regenerated wholesale on every refinement, so normalization's main benefit, partial update, buys nothing. And I already have a canonical definition of the shape as a Pydantic model, so normalized tables would be a second definition to keep in sync.*
>
> *The cost is real and I know what it is: I can't efficiently answer 'which trips include Munnar' or 'what's the average day-1 spend'. Those are analytics queries. If they became a product requirement I'd have two options — a GIN index on the JSONB for the search case, which handles containment queries fine, or an ETL job into a proper analytics schema, which is where that workload belongs anyway. What I wouldn't do is normalize the transactional path to serve an analytics need."*

That last sentence — *don't reshape OLTP for OLAP* — is a genuinely senior instinct.

---

## 4. Indexes

### Current indexes

| Index | Table | Column | Type | Purpose |
|---|---|---|---|---|
| `pk_users` | users | id | B-tree unique | PK |
| `uq_users_email` | users | email | B-tree unique | Uniqueness constraint |
| `ix_users_email` | users | email | B-tree | Login lookup |
| `uq_users_google_id` | users | google_id | B-tree unique | OAuth lookup |
| `pk_trips` | trips | id | B-tree unique | PK |
| `ix_trips_user_id` | trips | user_id | B-tree | **Every trip query filters on this** |
| `pk_conversations` | conversations | id | B-tree unique | PK |
| `uq_conversations_thread_id` | conversations | thread_id | B-tree unique | LangGraph thread lookup |
| `ix_conversations_trip_id` | conversations | trip_id | B-tree | Trip → conversation |
| `pk_messages` | messages | id | B-tree unique | PK |
| `ix_messages_conversation_id` | messages | conversation_id | B-tree | **Transcript fetch** |

**The rule applied:** index every foreign key. Postgres does *not* create FK indexes automatically (unlike some engines), and every FK here is a join or filter predicate on a hot path.

> **`ix_users_email` is technically redundant** — `UNIQUE` already builds a B-tree index that a lookup can use. Say so if asked; it's a small, honest observation that shows you understand what a unique constraint physically is.

### The index I would add next

Look at the real query in `list_for_user`:

```sql
SELECT * FROM trips
WHERE user_id = $1 AND deleted_at IS NULL
ORDER BY created_at DESC
LIMIT $2 OFFSET $3;
```

`ix_trips_user_id` handles the filter, but Postgres must then **sort** the matching rows. A composite covering both would let the index satisfy the ordering too:

```sql
CREATE INDEX ix_trips_user_created
    ON trips (user_id, created_at DESC)
    WHERE deleted_at IS NULL;
```

Two techniques worth naming:

1. **Composite column order matters.** `(user_id, created_at)` serves `WHERE user_id = ?` and `WHERE user_id = ? ORDER BY created_at`. Reversed, `(created_at, user_id)` serves neither well — the leftmost-prefix rule. This is a classic interview question and you now have a project example.
2. **Partial index** (`WHERE deleted_at IS NULL`) — smaller index, and it only contains rows the query can return.

**Why it isn't there:** with a handful of trips per user, the sort is on a few rows and free. Adding an index costs write throughput and disk for zero measured gain. The honest answer is *"I know the query, I know the index, and I'd add it when `EXPLAIN ANALYZE` shows the sort mattering."*

### Index types you should be able to name

| Type | Use | Relevant here? |
|---|---|---|
| **B-tree** | Equality, range, sorting. The default. | All current indexes |
| **Hash** | Equality only, no ranges | No — B-tree does equality fine and more |
| **GIN** | Containment inside JSONB/arrays/full-text | **The one I'd add for JSONB search**: `CREATE INDEX ON trips USING GIN (itinerary)` enables `itinerary @> '{"destination":"Munnar"}'` |
| **GiST** | Geometric, ranges, nearest-neighbour | If per-block coordinates land, for "places near X" |
| **BRIN** | Huge naturally-ordered tables | `messages(created_at)` at scale — tiny index, sequential data |
| **HNSW/IVFFlat** | Vector similarity (pgvector) | If embeddings are ever added |

---

## 5. Transactions

### How they're actually used

**Session-per-request.** `get_session` yields one `AsyncSession` per HTTP request. Repositories share it. The endpoint commits.

```python
async def get_session() -> AsyncIterator[AsyncSession]:
    async with get_sessionmaker()() as session:
        yield session
```

The `async with` guarantees the session closes and the connection returns to the pool, even if the endpoint raises.

**Multi-write transaction — trip creation:**

```python
trip = await TripRepository(session).create(...)          # INSERT, flushed
await ConversationRepository(session).create(
    trip_id=trip.id, thread_id=trip.id)                    # INSERT
await session.commit()                                     # BOTH, atomically
```

A trip without a conversation would be unusable — the WebSocket would connect and `_persist_turn` would silently no-op at `chat.py:83`. One transaction makes that state unrepresentable.

**`flush()` vs `commit()` — a favourite interview distinction:**

| | `flush()` | `commit()` |
|---|---|---|
| Sends SQL to the DB | Yes | Yes |
| Makes it visible to *this* transaction | Yes | Yes |
| Makes it visible to *others* | **No** | Yes |
| Can be rolled back | **Yes** | No |
| Populates DB-generated values | Yes | Yes |

`TripRepository.create` calls `flush()`, not `commit()`. The repository writes; the **caller decides the transaction boundary**. If the conversation INSERT failed, the trip INSERT rolls back with it. A repository that commits robs its caller of that choice — a genuine design point worth making.

**The turn-persistence transaction** (`_persist_turn`, `chat.py:81`) writes the user message, the assistant message, *and* the trip's itinerary, then commits once at line 107. A crash mid-turn leaves nothing: no assistant message pointing at an itinerary that was never saved.

### ACID, with a project example each

| Property | Definition | Here |
|---|---|---|
| **Atomicity** | All or nothing | Trip + conversation commit together |
| **Consistency** | Constraints always hold | `budget_inr > 0` CHECK; FKs; `hard_delete` cascade |
| **Isolation** | Concurrent transactions don't interfere | Postgres default Read Committed |
| **Durability** | Committed = survives crash | WAL. This is why `CHECKPOINTER=postgres` matters on a spinning-down free tier. |

---

## 6. Isolation Levels

The canonical table — memorize it:

| Level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| Read Uncommitted | Possible* | Possible | Possible |
| **Read Committed** ← Postgres default | No | Possible | Possible |
| Repeatable Read | No | No | Possible* |
| Serializable | No | No | No |

*Two Postgres-specific facts that impress: **Postgres has no true Read Uncommitted** — it silently behaves as Read Committed, because MVCC never exposes uncommitted tuples. And **Postgres's Repeatable Read prevents phantoms too** (unlike the SQL standard's requirement), because it's snapshot-based.

**The anomalies, defined:**
- **Dirty read** — you read data another transaction hasn't committed and may roll back.
- **Non-repeatable read** — you read a row twice in one transaction and get different values because someone committed in between.
- **Phantom read** — you run the same *range* query twice and get different *row counts* because someone inserted matching rows.

**TripPilot uses Postgres's default, Read Committed**, unchanged. Justified because there are no read-modify-write races: transactions are short, and no operation reads a value, computes from it, and writes it back with correctness depending on the value not having changed.

> **The question you'll be asked:** *"Where would you need a stronger level?"*
>
> *"If I added a per-user trip quota. Today the flow would be: `SELECT COUNT(*)` → check limit → `INSERT`. Under Read Committed, two concurrent creates both read a count of 9 against a limit of 10, both pass, both insert, and the user has 11. That's a classic lost-update-shaped race.*
>
> *Three fixes, in increasing order of how much I'd like them: Serializable isolation and retry on serialization failure; `SELECT ... FOR UPDATE` on the user row to serialize the check; or — best — make the database enforce it so no isolation reasoning is needed at all. A partial unique index or an exclusion constraint turns a race into a constraint violation you catch and translate to a 429. My general rule is that if a correctness invariant can be expressed as a constraint, it should be, because constraints hold regardless of what the application does."*

### MVCC — know this for Postgres interviews

Postgres implements isolation via **Multi-Version Concurrency Control**: an `UPDATE` writes a *new* row version rather than overwriting, and each transaction sees the versions valid as of its snapshot.

Consequences worth knowing:
- **Readers never block writers; writers never block readers.** The headline benefit.
- **Dead tuples accumulate**, requiring `VACUUM` (autovacuum handles it normally).
- **Table bloat** on update-heavy tables.
- Relevant here: `trips.itinerary` is rewritten on *every* refinement, and JSONB values are large. A trip refined 20 times leaves 20 dead versions of a multi-KB column. Autovacuum reclaims them; at scale I'd watch bloat on that table specifically.

That last point — knowing *your* table's MVCC profile — is a strong, specific thing to say.

---

## 7. Locking

**No explicit locks in the codebase.** All locking is implicit:

| Lock | When | Effect |
|---|---|---|
| `ROW EXCLUSIVE` | INSERT/UPDATE/DELETE | Blocks concurrent writes to the *same row* only |
| `ACCESS SHARE` | SELECT | Blocks only DDL |
| `ACCESS EXCLUSIVE` | `ALTER TABLE` in migrations | Blocks everything on the table — **the migration risk** |

**Where I'd need explicit locking:** two browser tabs open on the same trip. Both hold WebSockets, both drive the same LangGraph `thread_id`. Two concurrent turns would interleave checkpoint writes and both write `trips.itinerary`. Last writer wins, and the graph state could interleave incoherently.

This is **not handled**. Say so, then give the fix:

> *"A Postgres advisory lock keyed on the trip UUID — `pg_try_advisory_lock` — taken when a turn starts and released when it ends. Second tab gets a 'planning already in progress' message instead of a corrupted plan. Advisory locks are the right primitive because the thing I'm serializing isn't a row, it's a *business operation*: one planning turn per trip at a time. A row lock on `trips` would be held for 30 to 90 seconds, which is far too long for a row that other queries read."*

**The migration lock hazard** — worth mentioning under DevOps too. `alembic upgrade head` runs at container start (`docker-entrypoint.sh`). An `ALTER TABLE` taking `ACCESS EXCLUSIVE` on a large `trips` table blocks all reads and writes for its duration. At current size it's instantaneous. At scale, `ADD COLUMN` with a non-volatile default is safe in modern Postgres, but adding a constraint or an index needs `CREATE INDEX CONCURRENTLY` and `ADD CONSTRAINT ... NOT VALID` followed by `VALIDATE`.

---

## 8. Connection Pooling

```python
@lru_cache
def get_engine() -> AsyncEngine:
    return create_async_engine(get_settings().database_url, pool_pre_ping=True)
```

**Why pool at all:** a Postgres connection costs a TCP handshake, TLS, authentication, and a backend *process* on the server — roughly 5–10 ms and several MB each. Per-request connections would dominate the latency of a 5 ms query.

**Defaults in play:** SQLAlchemy's async engine uses `AsyncAdaptedQueuePool` with `pool_size=5` and `max_overflow=10` — 5 persistent, up to 15 total.

**`pool_pre_ping=True` is the important flag.** Before handing out a pooled connection, it issues a cheap liveness check. Without it, a connection killed server-side — by an idle timeout, a failover, or a free-tier restart — is handed to your code as a live connection and fails on first use. This matters *specifically* here: Render's free tier spins services down and restarts them, so stale connections are routine rather than exotic. The cost is a tiny round trip per checkout; the benefit is not serving 500s after every platform hiccup.

**`lru_cache` is load-bearing.** One engine per process means one pool. Creating an engine per request would create a pool per request — connection exhaustion within seconds on a free-tier Postgres capped near 20 connections.

**`expire_on_commit=False`** on the sessionmaker: by default SQLAlchemy expires all ORM attributes after commit, so touching any attribute triggers a fresh SELECT. In async code that lazy load *raises* rather than silently querying. Disabling expiry is why `TripResponse.model_validate(trip)` works after `session.commit()`.

> **A subtle related detail worth pointing at:** `chat.py:209` snapshots `_trip_context(trip)` *before* `ws.accept()`, with the comment "while the trip's attributes are loaded." The session that loaded the trip closes when `_authorize` exits. Reading attributes after that would be a detached-instance error. Knowing where your ORM objects' sessions end is exactly the kind of async-ORM discipline interviewers probe for.

### Pooling at scale

With `N` app instances × 15 connections, you hit Postgres's `max_connections` fast. The standard answer is **PgBouncer** in transaction-pooling mode, multiplexing many client connections onto few server connections. The catch: transaction pooling breaks session-level features — prepared statements, `SET` locals, advisory locks held across statements. With asyncpg you'd need `statement_cache_size=0`. Knowing the *caveat*, not just the tool, is the differentiator.

---

## 9. Query Optimization

### Every query the app runs

```sql
-- 1. Login / auth dependency (hottest query in the system)
SELECT * FROM users WHERE email = $1;              -- Index Scan, ix_users_email
SELECT * FROM users WHERE id = $1;                 -- Index Scan, PK

-- 2. Ownership-checked trip fetch (every trip endpoint + WS connect)
SELECT * FROM trips
WHERE id = $1 AND user_id = $2 AND deleted_at IS NULL;   -- Index Scan, PK

-- 3. Trip list (paginated)
SELECT * FROM trips
WHERE user_id = $1 AND deleted_at IS NULL
ORDER BY created_at DESC LIMIT $2 OFFSET $3;       -- ix_trips_user_id + Sort

-- 4. Transcript
SELECT m.* FROM messages m
JOIN conversations c ON m.conversation_id = c.id
WHERE c.trip_id = $1
ORDER BY m.created_at LIMIT $2 OFFSET $3;          -- both FK indexes

-- 5. Turn persistence
INSERT INTO messages (...) VALUES (...);           -- ×2
UPDATE trips SET itinerary = $1 WHERE id = $2;     -- PK
```

**No N+1 problems exist**, and the reason is structural: the itinerary is JSONB, so displaying a trip with 5 days × 4 blocks is **one row**. In a normalized schema, a naive `for day in trip.days: day.blocks` would fire 6 queries per trip and 120 for a 20-trip list.

> **Say this when N+1 comes up:** *"I don't have one, and it's not because I was careful with eager loading — it's because the JSONB decision made the whole class of problem structurally impossible on the read path. If I'd normalized, the trip list would need `selectinload(Trip.days).selectinload(Day.blocks)` and I'd be one forgotten option away from 120 queries."*

Then prove you know the general fix:

| Strategy | SQL | Use when |
|---|---|---|
| `selectinload` | Second query with `WHERE id IN (...)` | Collections. Usually best in async. |
| `joinedload` | Single LEFT JOIN | Many-to-one, small results |
| `subqueryload` | Correlated subquery | Legacy; `selectinload` supersedes it |
| `lazy="raise"` | Turns accidental lazy loads into errors | **Excellent async default** — makes N+1 impossible to write by accident |

### `EXPLAIN ANALYZE` — read this fluently

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM trips WHERE user_id = '...' AND deleted_at IS NULL
ORDER BY created_at DESC LIMIT 20;
```

What to look for:

| Signal | Meaning |
|---|---|
| `Seq Scan` on a large table | Missing index (fine on small tables — the planner is right to prefer it) |
| `rows=1000` estimated vs `actual rows=100000` | Stale statistics → `ANALYZE` |
| `Sort` with `external merge Disk` | `work_mem` too small |
| Large `Buffers: read=` vs `hit=` | Poor cache locality |
| `Nested Loop` over many rows | Often wants a Hash Join |

### Pagination: OFFSET's flaw

`LIMIT/OFFSET` is used throughout, and it degrades: `OFFSET 100000` makes Postgres fetch and discard 100,000 rows. It also **skips or duplicates rows** if data is inserted while a user pages.

**Keyset (cursor) pagination** is the fix:

```sql
SELECT * FROM trips
WHERE user_id = $1 AND deleted_at IS NULL AND created_at < $2  -- last seen
ORDER BY created_at DESC LIMIT 20;
```

Constant time at any depth, and stable under concurrent inserts.

> **Why OFFSET is still correct here:** *"A user has maybe a dozen trips; page 5000 doesn't exist. OFFSET is simpler and lets the UI jump to an arbitrary page. I'd switch to keyset for the messages endpoint first, since a long conversation genuinely grows — and message pagination is a feed, where 'load more' matches keyset semantics anyway."*

---

## 10. Migrations (Alembic)

**Async `env.py`**, running against the same `AsyncEngine`.

**Naming convention** (`db/base.py`) is the detail to highlight:

```python
_NAMING_CONVENTION = {
    "ix": "ix_%(column_0_label)s",
    "uq": "uq_%(table_name)s_%(column_0_name)s",
    "ck": "ck_%(table_name)s_%(constraint_name)s",
    "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
    "pk": "pk_%(table_name)s",
}
```

Without it, Postgres auto-names constraints and Alembic's autogenerate can't reliably match existing objects to model definitions — producing spurious drop/create pairs in generated migrations, and `op.drop_constraint()` calls that fail on SQLite or a differently-named production DB. Deterministic names make autogenerate *diffable*. This is a small thing that separates people who've run Alembic in anger from people who've read the tutorial.

**Migrations run at container start**, not at build:

```sh
alembic upgrade head
exec uvicorn app.main:app --host 0.0.0.0 --port "${PORT:-8000}" ...
```

`exec` matters: uvicorn replaces the shell as PID 1, so Render's `SIGTERM` reaches uvicorn directly and WebSockets close cleanly. Without `exec`, the shell is PID 1, swallows the signal, and the container is eventually SIGKILLed with sockets still open.

**The multi-instance caveat:** with N replicas, N containers run `alembic upgrade head` simultaneously. Alembic takes a lock on `alembic_version`, so it's *safe* — one wins, the rest no-op — but it's not *good practice*. The correct pattern is a separate migration job (a Render pre-deploy command or a Kubernetes init job) that runs once before the new version rolls out.

---

## 11. Common Mistakes

| Mistake | Consequence |
|---|---|
| Ownership checked in Python after fetching | One forgotten check = cross-user leak. Put it in the WHERE clause. |
| Creating an engine per request | Pool per request → connection exhaustion |
| `pool_pre_ping=False` on a spin-down platform | Random 500s after every restart |
| `commit()` inside a repository | Caller loses transaction control; multi-write atomicity impossible |
| Missing FK indexes | Postgres doesn't create them; joins go sequential |
| `TIMESTAMP` for instants | Wall-clock without a zone — correct only by convention |
| `OFFSET` for deep pagination | O(offset) scans; skipped/duplicated rows under concurrent writes |
| Accessing ORM attributes after session close | Async lazy load raises. See `chat.py:209`. |
| Assuming JSONB is always wrong | It's right for owned, whole-read, whole-written documents |

---

## 12. Interview Questions

### Q: "Explain your database schema."

**Beginner:** "Four tables — users, trips, conversations, messages. Users have many trips, each trip has a conversation, each conversation has many messages. UUID primary keys, foreign keys with cascade delete."

**Intermediate:** Add the JSONB decision, the CHECK constraints, the FK indexes, and soft delete on trips.

**Advanced (target this):**
> "Four tables in 3NF plus LangGraph's checkpoint tables in the same database. The relational part is conventional: users→trips→conversations→messages, UUID PKs generated client-side so the app knows the ID before INSERT — which is what lets trip creation set `thread_id = trip.id` in one transaction without a round trip.
>
> The interesting decision is `trips.itinerary` as JSONB rather than normalized `days` and `blocks` tables. It's a denormalization I can defend from the access pattern: the itinerary is read whole, written whole, and — crucially — *replaced* wholesale on every refinement, since the LLM regenerates the entire plan rather than patching it. Normalization's main benefit is partial update, and there are no partial updates. Meanwhile every read would need four joins. The cost is that I can't efficiently query 'all trips visiting Munnar' — that's an analytics query, and if it became a requirement I'd add a GIN index or ETL to an analytics schema rather than reshape the transactional path.
>
> Constraints are in the database, not just Pydantic — `budget_inr > 0` and `start_date <= end_date` as CHECKs, cascade deletes on every FK — because application validation can be bypassed by a migration script and a database constraint can't.
>
> One thing I'd change: I used `TIMESTAMP` instead of `TIMESTAMPTZ`, which already cost me a bug in soft delete where I had to strip tzinfo to match the column."

**Evaluating:** whether you understand normalization *as a tool with trade-offs* rather than a rule to obey. Anyone can recite 3NF. Defending a deliberate violation from access patterns is the senior signal.

**Follow-ups:** "How would you query trips by destination?" (GIN index, `@>` operator) · "What if the itinerary grew to 10 MB?" (TOAST handles it transparently; at that point paginate by day) · "Why not MongoDB if you're storing documents?" (see below)

### Q: "Why Postgres and not MongoDB, given the JSONB?"
> "Because the *rest* of the data is relational and I need transactions across it. Trip creation writes a trip and a conversation atomically; turn persistence writes two messages and an itinerary atomically. Postgres gives me JSONB for the one document-shaped field *and* ACID transactions, foreign keys, CHECK constraints, and joins for everything else. Mongo would give me a better document store and I'd have to give up referential integrity and rebuild cascade deletes in application code. Postgres with JSONB is the strictly larger toolset here — I get the document capability without giving up the relational one."

### Q: "Explain normalization and where you broke it."
Cover 1NF/2NF/3NF definitions, state that the relational tables are 3NF, then the JSONB argument from §3. Finish with: *"Denormalization is a performance decision that trades write complexity and query flexibility for read speed. It should follow measurement or a clear access-pattern argument. Mine is the access-pattern argument: whole-document reads, whole-document replacement, no internal queries."*

### Q: "Walk me through a transaction in your system."
> "Trip creation. `TripRepository.create` inserts and calls `flush()` — not `commit()` — so the row exists in the transaction and gets its ID, but nothing is durable yet. Then `ConversationRepository.create` inserts a conversation with `thread_id = trip.id`. Then the endpoint commits, and both become visible together.
>
> The flush-not-commit split is deliberate: repositories write, callers own the transaction boundary. If the conversation insert failed, the trip rolls back with it — and it matters, because a trip without a conversation is a broken trip. The WebSocket would connect fine, run a whole planning turn, and then silently fail to persist it, because `_persist_turn` bails when it can't find a conversation. One transaction makes that state unrepresentable."

### Q: "How do you prevent one user reading another's trips?"
> "The ownership predicate is inside the SQL, not a check after the fetch. `get_for_user(trip_id, user_id)` filters on both, so the query physically cannot return someone else's row. There's no repository method that fetches a trip by ID alone — which is also why I didn't write a generic base repository, since a generic `get_by_id` would be exactly that unsafe method.
>
> And it returns 404, not 403, when you don't own it. A 403 confirms the resource exists, which is an enumeration oracle. The WebSocket mirrors it: close code 4401 with no distinction between a bad token and someone else's trip."

---

## References
- Repository code: [`05-Backend-Architecture.md`](./05-Backend-Architecture.md) · [`16-Code-Walkthrough.md`](./16-Code-Walkthrough.md)
- Why JSONB: [`15-Design-Decisions.md`](./15-Design-Decisions.md) ADR-4
- Scaling the data tier: [`13-Scalability.md`](./13-Scalability.md)
- ER diagram + DDL: [`assets/er-diagram.md`](./assets/er-diagram.md)
