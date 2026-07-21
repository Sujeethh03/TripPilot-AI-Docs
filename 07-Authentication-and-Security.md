# 07 — Authentication and Security

> Security questions are the easiest place to sound junior and the easiest place to sound senior. The difference is whether you can name your own weaknesses before the interviewer does. This file gives you both the implementation and the honest threat model.

---

## Executive Summary

TripPilot uses **stateless JWT bearer authentication** (HS256, 24-hour expiry) with **bcrypt** password hashing, plus **Google Sign-In** via ID-token verification. Authorization is **ownership-based and enforced inside SQL queries**, with 404-not-403 to avoid existence leaks. The WebSocket authenticates via a query-param token, closing with code 4401 **before** the handshake completes.

**Known weaknesses, stated up front:** no refresh tokens, no token revocation, JWT in `localStorage` (XSS-readable), token in the WebSocket URL (log-readable), no rate limiting, and bcrypt blocking the async event loop. Each is a conscious trade-off with a documented fix.

> **The framing that wins security rounds:** *"Here's what I built, here's the threat model I built it against, and here are the four things that are wrong with it and what I'd do."* Interviewers assume a portfolio project has gaps. Naming them converts a weakness into evidence of judgement.

---

## 1. Password Hashing — bcrypt

```python
def hash_password(password: str) -> str:
    return bcrypt.hashpw(password.encode(), bcrypt.gensalt()).decode()

def verify_password(password: str, hashed: str) -> bool:
    try:
        return bcrypt.checkpw(password.encode(), hashed.encode())
    except ValueError:
        return False
```

### The concepts, in the order they'll be asked

**Why not store plaintext?** A database breach hands over every account — and, because people reuse passwords, their email and bank accounts too.

**Why not encrypt?** Encryption is reversible. The key must live somewhere the app can reach, which is somewhere an attacker who has your database can often reach too. Passwords should be verifiable, not recoverable.

**Why not SHA-256?** SHA-256 is designed to be *fast* — billions of hashes per second on a GPU. That speed is exactly what an attacker wants. Password hashing needs to be *slow*.

**Why bcrypt specifically?**

| Property | Effect |
|---|---|
| **Deliberately slow** | ~250 ms per hash at default cost 12. An attacker managing 4 guesses/second instead of 4 billion. |
| **Automatic per-password salt** | `gensalt()` generates a random salt embedded in the output. Two identical passwords produce different hashes — so **rainbow tables are useless** and a breach can't reveal which users share a password. |
| **Tunable cost factor** | Cost 12 = 2¹² iterations. As hardware improves, raise it. Future-proof by parameter. |
| **Battle-tested** | 1999, extensively cryptanalyzed. |

**The bcrypt output format** — worth knowing, it's a common question:

```
$2b$12$N9qo8uLOickgx2ZMRZoMye  IjZAgcfl7p92ldGxad68LJZdL17lhWy
 |  |  |__________________/    \_________________________/
 |  |         salt (22 chars)          hash (31 chars)
 |  cost factor (2^12 iterations)
 algorithm identifier
```

The salt is *in* the hash, which is why `checkpw` needs only the password and the stored hash — it extracts the salt and cost, recomputes, and compares.

**Why not Argon2?** Argon2id won the 2015 Password Hashing Competition and is the current recommendation — it's *memory*-hard as well as CPU-hard, which resists GPU and ASIC attacks better than bcrypt.

> *"Argon2id is the better choice today and I'd use it for anything new. I used bcrypt because it's mature, universally available, and has no tuning subtleties — Argon2 has three parameters (memory, iterations, parallelism) and getting them wrong quietly weakens it. bcrypt with the default cost is hard to misconfigure. That said, 'harder to misconfigure' is a weaker argument than 'memory-hard', so it's a defensible choice rather than the optimal one."*

### The event-loop problem (volunteer this)

bcrypt is **synchronous and CPU-bound**, called directly inside an async endpoint. For ~250 ms, the entire event loop is blocked — every concurrent request stalls, not just this one.

> *"This is the one real async bug in the backend. It's invisible at current traffic, but under load it's a bottleneck on exactly the endpoints an attacker would target, which makes it a DoS amplifier — cheap to send, expensive to serve. The fix is `await asyncio.to_thread(bcrypt.hashpw, ...)` so it runs in a thread pool and the loop stays free. Two lines. The general principle is that async only helps I/O; CPU-bound work in an async handler needs a thread or process pool."*

### The null-password branch

```python
if user is None or user.hashed_password is None:
    raise _invalid_credentials()
```

Google-only accounts have `hashed_password IS NULL`. Without this check, `verify_password(pw, None)` would crash — or, depending on library behaviour, potentially not fail closed. Explicitly rejecting is the safe path.

### User enumeration

Both branches raise the **identical** error: `"Invalid email or password"`. Distinct messages ("no such user" vs "wrong password") let an attacker enumerate valid emails — useful for credential stuffing and phishing.

> **The honest caveat:** *"The messages are identical, but the *timing* isn't. A nonexistent email returns immediately; a real one runs bcrypt for 250 ms. That's a timing oracle. The proper fix is to always run a bcrypt verify against a dummy hash when the user isn't found, so both paths cost the same. I haven't done that — it's a real, if low-severity, gap."*

Knowing about timing side channels is a strong senior signal, and admitting the gap is stronger than claiming you closed it.

---

## 2. JWT

```python
def create_access_token(subject: str) -> str:
    expire = datetime.now(UTC) + timedelta(minutes=settings.access_token_expire_minutes)
    payload = {"sub": subject, "exp": expire}
    return jwt.encode(payload, settings.jwt_secret, algorithm=settings.jwt_algorithm)

def decode_access_token(token: str) -> str | None:
    try:
        payload = jwt.decode(token, settings.jwt_secret,
                             algorithms=[settings.jwt_algorithm])
    except jwt.PyJWTError:
        return None
    subject = payload.get("sub")
    return subject if isinstance(subject, str) else None
```

### Structure

```
header.payload.signature

header:    {"alg":"HS256","typ":"JWT"}
payload:   {"sub":"<user-uuid>","exp":1753027200}
signature: HMAC-SHA256(base64(header) + "." + base64(payload), secret)
```

**Base64 is encoding, not encryption.** Anyone can read a JWT payload — paste one into jwt.io. Never put secrets in it. This one holds only a user ID and an expiry, both non-sensitive.

The signature is what makes it trustworthy: modify the payload and the signature no longer verifies. **Integrity, not confidentiality.**

### Three implementation details that matter

**1. `algorithms=[...]` as a list is a security control.** The classic JWT attack is `alg: none` — an attacker strips the signature and sets the header algorithm to "none". A naive verifier that trusts the header's `alg` accepts it. Passing an explicit allowlist means the header's claim is ignored. A related attack is confusing HS256 with RS256 to make the public key serve as an HMAC secret.

> *"`jwt.decode(token, secret, algorithms=["HS256"])` — passing the algorithm explicitly rather than reading it from the token header is what defeats the `alg: none` and RS256-to-HS256 confusion attacks. Library defaults handle this now, but it's the single most famous JWT vulnerability class and it's worth being explicit about."*

**2. `except jwt.PyJWTError` is the right catch.** It's the base class for expiry, invalid signature, malformed token, and wrong algorithm. Every one of them means the same thing to the caller: not authenticated. Returning `None` rather than raising lets `get_current_user` map them all to a clean 401.

**3. Expiry is verified automatically.** PyJWT checks `exp` during `decode` and raises `ExpiredSignatureError`. There's no manual comparison to get wrong.

### HS256 vs RS256

| | HS256 (used) | RS256 |
|---|---|---|
| Key | One shared secret | Private signs, public verifies |
| Who can issue | Anyone with the secret | Only the private-key holder |
| Fits | Single service issuing and verifying | Multiple services verifying, one issuing |

> *"HS256 because one service both issues and verifies. RS256's benefit is that verifiers only need the public key, so a compromised verifier can't mint tokens — that matters in a microservices estate with an auth service and many consumers. Here there's one service, so RS256 would add key management for no security gain."*

### The stateless trade-off — and the real weakness

**Stateless means no database lookup to validate.** Signature plus expiry is sufficient. That's the scaling benefit: any instance can validate any token with no shared session store.

**It also means tokens cannot be revoked.** Log out, change your password, get your account disabled — an already-issued token stays valid until it expires. With a 24-hour expiry, that's a 24-hour window.

**The standard fix is refresh tokens:**

| Token | Lifetime | Stored | Revocable |
|---|---|---|---|
| Access | 15 min | Memory | No — but expires fast |
| Refresh | 7–30 days | httpOnly cookie / DB | **Yes** — delete the row |

Short access tokens bound the damage window; the refresh token is checked against the database on each renewal, so revoking it takes effect within 15 minutes.

> **The full answer:** *"Not built, and it's the biggest auth gap. A 24-hour non-revocable token means logout is client-side only — clearing localStorage doesn't invalidate anything. If someone stole the token, logging out doesn't help.*
>
> *The fix is the standard pair: a 15-minute access token and a long-lived refresh token stored in the database, so revocation is deleting a row and takes effect within 15 minutes. I chose a long-lived single token because it's one endpoint instead of three plus rotation logic, and because trip data isn't sensitive enough for a 24-hour window to be a serious risk. For anything with payment or health data that calculus reverses immediately.*
>
> *There's a middle option I'd take first if I needed revocation without full refresh-token machinery: a `token_version` integer on the user row, included in the JWT and checked on decode. Bumping it invalidates every existing token for that user. It costs one database read per request — giving up statelessness — but it's a fraction of the complexity."*

Offering a *graduated* set of options, not just the textbook one, is what separates a memorized answer from an engineered one.

### Storage: localStorage

| Option | XSS | CSRF | Cross-origin |
|---|---|---|---|
| **localStorage** (used) | ❌ Readable by any JS | ✅ Immune | ✅ Trivial |
| httpOnly cookie | ✅ JS can't read | ❌ Needs protection | ⚠️ SameSite=None; Secure |
| In-memory only | ✅ Best | ✅ Immune | ✅ | Lost on refresh |

> *"localStorage, and the risk is XSS — any injected script can read it. I accepted that for three reasons: the frontend is on Vercel and the API is on Render, so cookies need `SameSite=None; Secure` plus CSRF tokens; React escapes by default so the XSS surface is small; and trip data isn't sensitive. The mitigation is that the XSS surface is genuinely narrow — no `dangerouslySetInnerHTML` anywhere in the codebase.*
>
> *For sensitive data I'd use the pattern that actually wins: access token in memory only, refresh token in an httpOnly `SameSite=Strict` cookie. XSS can't read either — the access token dies with the page, the refresh token is invisible to JS."*

---

## 3. Google OAuth

Full sequence diagram in [`02-System-Architecture.md`](./02-System-Architecture.md) §4.2.

```python
identity = verify_google_token(body.id_token)
if identity is None:
    raise HTTPException(401, "Invalid Google token")

user = await repo.get_by_google_id(identity.google_id)
if user is None:
    user = await repo.get_by_email(identity.email)
    if user is not None:
        user.google_id = identity.google_id      # link
    else:
        user = await repo.create_google(...)     # create
return TokenResponse(access_token=create_access_token(str(user.id)))
```

### This is the ID-token flow, not the authorization-code flow

Know the difference cold — it's a standard interview question:

| | Authorization Code | ID Token (used here) |
|---|---|---|
| Purpose | Act on the user's behalf (read Calendar, send mail) | Just know who they are |
| Flow | Redirect → `code` → server exchanges with client secret → access + refresh tokens | Google Identity Services hands the browser a signed ID token |
| Client secret | Required | Not used |
| Refresh token | Yes | No |
| Complexity | Redirect URIs, state parameter, PKCE, token storage | One POST |

> *"Sign in with Google, not act on behalf of Google. I only need identity — email, name, a stable subject ID — so the ID-token flow is correct and much simpler. If I wanted to read the user's Calendar to check their availability, I'd need the authorization-code flow with a refresh token and the corresponding scopes, plus somewhere secure to store them. Using the auth-code flow for pure identity is over-engineering; using ID tokens when you need API access doesn't work at all."*

### Audience verification is the entire security model

`verify_google_token` verifies three things: the **signature** against Google's rotating public keys, the **issuer**, and — critically — the **audience** against our `GOOGLE_CLIENT_ID`.

> *"A Google ID token is signed by Google and readable by anyone who has it. What makes it *ours* is the `aud` claim matching our client ID. Skip that check and you accept a valid, correctly-signed Google token that was issued to a completely different application — so any other site using Google Sign-In could take its users' tokens and log them into my app as those users. It's a total authentication bypass, and it's the most common OAuth implementation bug. The signature being valid is necessary and nowhere near sufficient."*

That paragraph, delivered confidently, is worth more than any other single thing in this file.

### Account linking

Registering with `sujeeth@gmail.com` and later using Google Sign-In produces **one account**, because linking is by verified email.

**The risk:** this trusts Google's email verification. If a provider let users claim unverified emails, an attacker could register an account with your email at that provider and take over your account here. Acceptable for Google specifically — they verify. Would require checking an `email_verified` claim for a less trustworthy provider, and I'd want that check even for Google as defence in depth.

### Isolating the verification seam

`verify_google_token` lives alone in `app/core/google_oauth.py`. It's the only function doing network I/O and cryptographic verification for OAuth — which makes it a single, clean mocking seam. The three Google auth tests (create, link-existing-email, invalid-token) all run without network or a real client ID.

---

## 4. Authorization

Authentication asks *who are you*. Authorization asks *what may you touch*. TripPilot's model is **ownership**: you may touch resources whose `user_id` is yours.

### Enforcement is structural

```python
async def get_for_user(self, trip_id: UUID, user_id: UUID) -> Trip | None:
    result = await self._session.execute(
        select(Trip).where(Trip.id == trip_id,
                           Trip.user_id == user_id,
                           Trip.deleted_at.is_(None)))
    return result.scalar_one_or_none()
```

**No method fetches a trip by ID alone.** The unsafe operation isn't in the API surface. This is why there's no generic `BaseRepository` (§03) — a generic `get_by_id` would *be* the vulnerability.

### 404, never 403

```python
if trip is None:
    raise HTTPException(status_code=404, detail="Trip not found")
```

> *"403 tells you the resource exists and isn't yours, which is an enumeration oracle — you can probe IDs and map what exists. 404 leaks nothing. The WebSocket does the same thing: close code 4401 with no distinction between an invalid token and someone else's trip. Deliberately less helpful error messages, because the alternative is being helpful to attackers."*

The IDOR (Insecure Direct Object Reference) class of vulnerability — OWASP's Broken Access Control, currently #1 — is exactly what this prevents. Naming it by its OWASP category scores points.

### Missing: roles

No RBAC. Every user is a plain user; there are no admins, no sharing, no organizations. The ownership model is sufficient because there are no shared resources.

Adding trip sharing would need a permissions table (`trip_id, user_id, role`) and a repository method taking the required role — and the check would still live in the query, not in the endpoint.

---

## 5. WebSocket Security

```python
trip = await _authorize(trip_id, token)
if trip is None:
    await ws.close(code=WS_UNAUTHORIZED)   # 4401 — before accept()
    return
await ws.accept()
```

`_authorize` checks: token present → valid signature and expiry → subject parses as UUID → trip ID parses as UUID → user exists → **user owns this trip**. Any failure returns `None`.

**Closing before `accept()`** means the handshake never completes. No socket, no resources, no opportunity for an unauthenticated client to send anything.

**The token-in-URL weakness** — covered in §02 §4.3. The summary for an interview:

> *"The token is a query parameter because browser WebSocket clients can't set headers — the constructor takes a URL and subprotocols, nothing else. The risk is that URLs land in access logs, proxy logs, and browser history. It's TLS-protected in transit, so it's not exposed on the wire, and tokens expire in 24 hours.*
>
> *The better pattern, which I'd use for sensitive data: accept the connection, then require an auth message within five seconds and close otherwise. That keeps the token in a message body, which nothing logs. It costs an accepted socket for unauthenticated clients — a cheap DoS vector — so it needs a connection rate limit alongside it. There's also a `Sec-WebSocket-Protocol` hack where you smuggle the token as a subprotocol, but that abuses the header's purpose and I'd rather not."*

**Missing on the WebSocket:** no origin check (CORS middleware doesn't cover WS — worth knowing), no connection rate limiting, no per-connection message rate limiting. All three would matter with real traffic.

---

## 6. The OWASP Top 10, applied

| Risk | Status | Detail |
|---|---|---|
| **A01 Broken Access Control** | ✅ Handled | Ownership in the query; 404 not 403 |
| **A02 Cryptographic Failures** | ⚠️ Partial | bcrypt ✅, TLS ✅, but JWT in localStorage and in the URL |
| **A03 Injection** | ✅ Handled | Parameterized queries throughout; see §7 |
| **A04 Insecure Design** | ⚠️ Partial | No rate limiting; no revocation |
| **A05 Security Misconfiguration** | ✅ Handled | `DEBUG=false` in prod, explicit CORS, generated JWT secret, `.dockerignore` excludes `.env` |
| **A06 Vulnerable Components** | ⚠️ Unmonitored | No Dependabot, no `pip-audit` in CI. **Easy fix, should do it.** |
| **A07 Auth Failures** | ⚠️ Partial | No rate limiting on login, no lockout, no MFA, timing oracle on user existence |
| **A08 Data Integrity Failures** | ✅ Handled | `uv.lock` and `pnpm-lock.yaml` committed; `--frozen-lockfile` in CI |
| **A09 Logging Failures** | ❌ **Gap** | No security logging at all. Failed logins aren't recorded. |
| **A10 SSRF** | ✅ N/A | No user-controlled URLs are fetched |

> **A09 is the one to volunteer:** *"There is no security logging. Failed login attempts aren't recorded anywhere, so I couldn't detect a credential-stuffing attack even in hindsight — there'd be no evidence it happened. That's the gap I'd close first, ahead of rate limiting, because you can't tune a control you can't measure."*

---

## 7. Injection Attacks

### SQL Injection — prevented structurally

```python
select(Trip).where(Trip.id == trip_id, Trip.user_id == user_id)
```

SQLAlchemy compiles this to a parameterized query:

```sql
SELECT ... FROM trips WHERE trips.id = $1 AND trips.user_id = $2
```

**Values are sent separately from the SQL text.** The database parses the query *before* it sees the parameters, so a parameter can never be interpreted as SQL. This isn't escaping — escaping is a filter that can be bypassed. Parameterization makes injection structurally impossible.

**The classic vulnerability, for contrast:**
```python
# NEVER
f"SELECT * FROM users WHERE email = '{email}'"
# email = "' OR '1'='1" → returns every user
# email = "'; DROP TABLE users; --" → the xkcd
```

**Where an ORM can still be injected:**
```python
session.execute(text(f"SELECT * FROM trips ORDER BY {user_column}"))   # VULNERABLE
```
`text()` with interpolation reintroduces the vulnerability. **Column and table names cannot be parameterized** — only values can. If you need dynamic ordering, use an allowlist:
```python
SORTABLE = {"created_at": Trip.created_at, "title": Trip.title}
column = SORTABLE.get(user_input)
if column is None: raise HTTPException(422, "Invalid sort field")
```

> *"No raw SQL and no `text()` anywhere in the codebase, so injection is structurally prevented rather than filtered. The one place it could return is dynamic sorting, because you can't parameterize a column name — only values. That's why the trips list has a fixed sort order rather than a `?sort=` parameter. If I added one it'd be an allowlist mapping strings to column objects, never interpolation."*

**Additional layers:** UUID path parameters are parsed by Pydantic, so a non-UUID never reaches the query at all. Pagination bounds are enforced by `Query(ge=1, le=100)`.

### XSS

**React escapes by default.** `{userContent}` in JSX is inserted as a text node, never parsed as HTML. `<script>alert(1)</script>` renders as visible text.

**The escape hatches, none of which are used:** `dangerouslySetInnerHTML`, `<a href={userInput}>` with a `javascript:` URL, and injecting into `<style>` or `<script>` tags.

> **The interesting XSS surface here is LLM output.** *"There's a non-obvious injection path: the itinerary is generated by an LLM from user input. A user could type 'name the activity `<img src=x onerror=alert(1)>`' and the model might faithfully include it. That string lands in `activity`, gets persisted, and renders in the timeline.*
>
> *React saves me — it's rendered as `{block.activity}`, so it's escaped and displays as literal text. But it saves me by default, not by design, and that's worth being clear about. If I ever wanted rich text in an itinerary — markdown, say — I'd need DOMPurify, because at that point I'd be putting model-generated HTML into the DOM. The general rule is that LLM output is untrusted input. It's derived from user input and shaped by a system I don't control."*

Treating LLM output as untrusted is a genuinely current security insight and very few candidates raise it.

**Missing:** no Content-Security-Policy header. CSP is defence in depth — it limits damage if an XSS does land. Would add `default-src 'self'` with explicit allowances for Google Maps.

### CSRF — not applicable, and know why

CSRF works because browsers attach cookies **automatically** to cross-site requests. An attacker's page can trigger a request to your API and the browser helpfully includes the session cookie.

**Bearer tokens are not automatic.** The `Authorization` header must be set explicitly by JavaScript, and an attacker's page can't read your localStorage (same-origin policy) to get the token.

> *"CSRF doesn't apply, and the reason is precise: CSRF exploits ambient authority — credentials the browser attaches automatically. A bearer token in localStorage has to be read and set explicitly by JavaScript running on my origin, which an attacker's page can't do. That's actually the main *benefit* of the localStorage approach, and it's the direct trade-off against XSS exposure. Cookies flip it: safe from XSS with httpOnly, vulnerable to CSRF without SameSite and a token. You're picking which class of attack to defend against."*

Being able to state the XSS/CSRF trade-off as a *choice between two exposures* rather than "localStorage is bad" is the mark of someone who understands it.

---

## 8. Secrets Management

| Secret | Where |
|---|---|
| `JWT_SECRET` | Render `generateValue: true` — generated once by the platform, never in git, never the dev default |
| `OPENAI_API_KEY` | Render `sync: false` — dashboard only |
| `OPENWEATHER_KEY` | `sync: false` |
| `GOOGLE_MAPS_KEY` | `sync: false` |
| `GOOGLE_CLIENT_ID` | `sync: false` |
| `DATABASE_URL` | `fromDatabase` — injected by Render |
| Local | `.env`, gitignored; `.env.example` tracked with placeholders |

**Three controls to point at:**

1. **`sync: false`** in `render.yaml` means the key is declared but its value is entered in the dashboard. The blueprint is committable; the secrets aren't in it.
2. **`generateValue: true`** for the JWT secret means production never uses the dev default in `config.py`. That default (`"dev-secret-change-me-in-production-please-32b+"`) is the single most dangerous line in the codebase if it ever reached production — anyone reading the public repo could forge tokens for any user.
3. **`.dockerignore` excludes `.env`.** Without it, `COPY` would bake local secrets into an image layer — where they persist even if a later layer deletes the file.

> *"There was a real moment early on where I put the OpenWeather key in the tracked `.env.example` while testing and had to move it to the gitignored `.env`. It's in the project log. It's a small thing, but it's why I'd want `gitleaks` or `detect-secrets` as a pre-commit hook rather than relying on remembering — secrets in git history are extremely hard to remove properly, because rewriting history doesn't help if anyone cloned or a fork exists. The only real remediation is rotation."*

### Least privilege in the MCP layer

The stdio transport sanitizes the environment, so every secret must be passed explicitly per server:

```python
"weather":   {"env": {**_base_env(), "OPENWEATHER_KEY": settings.openweather_key}},
"currency":  {"env": _base_env()},                                    # keyless
"places":    {"env": {**_base_env(), "GOOGLE_MAPS_KEY": settings.google_maps_key}},
"directions":{"env": {**_base_env(), "GOOGLE_MAPS_KEY": settings.google_maps_key}},
```

`_base_env()` passes only `PATH`, `HOME`, `LANG`, `LC_ALL`, `SSL_CERT_FILE`, `SSL_CERT_DIR`, `VIRTUAL_ENV` — interpreter discovery, locale, TLS trust. No API keys.

> *"The weather server can't see the Google Maps key and the currency server can't see any key at all. That's genuine least privilege, and it started as a constraint rather than a design — the stdio transport sanitizes the environment, so I *had* to pass secrets explicitly. Once I did, the natural thing was to pass only what each server needs. A compromise or a bug in one adapter can't exfiltrate another service's credentials. It's a nice example of a platform constraint pushing you toward the right design."*

---

## 9. Rate Limiting — NOT BUILT

The most significant missing control. Consequences:

| Attack | Cost |
|---|---|
| Credential stuffing on `/auth/login` | Unlimited attempts, no lockout, no alerting |
| Registration spam | Unlimited accounts |
| **Planning-turn abuse** | Each turn costs real money — several OpenAI calls plus Google API calls. **Unbounded financial exposure.** |
| WebSocket connection flood | Unbounded sockets |

> **The answer, with the money framing:** *"Not built, and the planning turn is the one that actually worries me — it's not a performance problem, it's a billing problem. Every turn is several GPT-4o calls plus Google Places and Directions requests. An authenticated user in a loop could run up a genuinely large OpenAI bill, and nothing stops them.*
>
> *I'd do it in two tiers. Cheap in-process token buckets on the auth endpoints keyed by IP, via `slowapi`, to blunt credential stuffing — that's a few lines. Then a Redis-backed sliding window on planning turns keyed by user ID, around ten per hour. The enforcement point matters: it goes in the WebSocket handler before `_run_turn`, because that's where the cost is incurred. Rate-limiting the *connection* would be wrong, since one connection can send many turns.*
>
> *And it needs the logging from A09 first, because I'd be picking a limit with no data on normal usage."*

---

## 10. Transport Security

**HTTPS everywhere** — Vercel and Render both terminate TLS with managed certificates. `wss://` for WebSockets.

**The deployment footgun** — worth mentioning because it's documented in the README: `NEXT_PUBLIC_WS_URL` must be `wss://`, not `ws://`. A browser on an HTTPS page refuses to open an insecure WebSocket (mixed content), and the failure is a console error most people miss.

**`--proxy-headers`** on uvicorn: Render terminates TLS at its edge and forwards HTTP internally. Without this flag, uvicorn sees the proxy's IP and thinks the scheme is `http`, which breaks any URL generation and client-IP logging.

**Missing headers:** no HSTS (platforms send it), no `X-Content-Type-Options: nosniff`, no CSP, no `X-Frame-Options`. Cheap to add with a small middleware; not done.

---

## 11. Common Mistakes

| Mistake | Consequence |
|---|---|
| Storing passwords with SHA-256 | Fast hashing = GPU-crackable |
| Skipping OAuth audience verification | **Total auth bypass** |
| Trusting the JWT header's `alg` | `alg: none` attack |
| 403 instead of 404 for wrong owner | Existence oracle |
| Different login errors for missing user vs. wrong password | User enumeration |
| Accepting a WebSocket then checking auth | Wasted socket; DoS vector |
| `dangerouslySetInnerHTML` with LLM output | XSS via the model |
| `text()` with f-strings | SQL injection through an ORM |
| Secrets in `.env.example` | Committed credentials; rotation is the only fix |
| Assuming client validation is a security control | It's UX; the server is the control |

---

## 12. Interview Questions

### Q: "Walk me through your authentication."
> "Two methods, one token format. Email and password: register hashes with bcrypt at default cost and stores it; login verifies and issues an HS256 JWT with the user ID as subject and a 24-hour expiry. Google Sign-In: the browser gets an ID token from Google Identity Services, we verify the signature against Google's public keys and — critically — the audience against our client ID, then resolve the user by Google ID, or link to an existing email account, or create a Google-only one. Either way the response is *our* JWT, so downstream there's exactly one token format.
>
> On every request, `get_current_user` decodes the token, parses the subject as a UUID, and loads the user — so a deleted user's token fails even though it's cryptographically valid. Then authorization is ownership, enforced inside the SQL query rather than checked afterwards, and it returns 404 rather than 403 so it doesn't leak existence.
>
> The main gap is no refresh tokens, which means no revocation — logout is client-side only. I'd add a 15-minute access token plus a database-backed refresh token, or, as a cheaper intermediate, a `token_version` on the user row that invalidates all existing tokens when bumped."

### Q: "How do you prevent SQL injection?" — §7. Key phrase: *"parameterized, not escaped — the query is parsed before the parameters are seen."* Then volunteer the `text()` and dynamic-column caveat.

### Q: "What's the biggest security weakness?"
> "Depends whether you mean likelihood or impact. Highest impact if exploited is the JWT in localStorage with no revocation — an XSS gives an attacker a 24-hour token I have no way to invalidate. Most likely to actually cost me something is the absence of rate limiting on planning turns, because that's unbounded OpenAI spend from any authenticated account.
>
> But the one I'd fix *first* is neither, it's the total absence of security logging. Failed logins aren't recorded anywhere. I couldn't detect credential stuffing, and I couldn't tune a rate limit because I have no data on what normal looks like. Logging is the prerequisite for the other two."

Prioritizing by *what enables the other fixes* rather than by severity is a strong systems-thinking signal.

### Q: "Is your OAuth implementation secure?"
> "The critical control is audience verification, and yes, it's there. A Google ID token is signed by Google and readable by anyone — what makes it mine is `aud` matching my client ID. Without that check I'd accept a validly-signed token issued to a completely different app, which is a total authentication bypass and the most common OAuth bug.
>
> The remaining question is account linking. I link by verified email, which trusts Google's verification. That's fine for Google specifically, but I should check the `email_verified` claim explicitly as defence in depth rather than assuming it, and I'd definitely require it before supporting a second provider."

### Q: "How would you add rate limiting?" — §9, with the billing framing.

### Q: "What's XSS and are you vulnerable?" — §7. Include the LLM-output angle; it's memorable and current.

---

## References
- Auth flows: [`02-System-Architecture.md`](./02-System-Architecture.md) §4
- `app/core/security.py`, `app/core/google_oauth.py`, `app/api/deps.py`
- Security questions: [`18-Interview-Questions-Part-2.md`](./18-Interview-Questions-Part-2.md)
- Planned fixes: [`20-Future-Improvements.md`](./20-Future-Improvements.md)
