# 06 — Frontend Architecture

> Next.js 14 App Router, TypeScript, Tailwind, shadcn/ui, TanStack Query, Zustand. The headline decision — and the one you'll be asked about — is the **two-store state split**.

---

## Executive Summary

The frontend is a **Next.js 14 App Router** application in TypeScript strict mode, styled with Tailwind and shadcn/ui (classic Radix variant), deployed on Vercel.

The defining decision is **two state managers with a clean boundary**:

- **TanStack Query** owns *server truth* — trips, messages, the current user. Anything that came from a REST endpoint and can go stale.
- **Zustand** owns *the live turn* — streaming messages, agent activity lines, the partial itinerary, validation status. Anything that arrives over the WebSocket and exists only for this session.

Beneath both sits a **contract layer**: Zod schemas mirroring the backend's Pydantic models, a typed fetch client that validates every response, and centralized query keys. Every piece of data entering the app is parsed before it's used.

---

## 1. Folder Structure

```
frontend/
├── app/                          # App Router
│   ├── layout.tsx                # Root layout, providers
│   ├── providers.tsx             # QueryClientProvider, 401-aware retry
│   ├── page.tsx                  # Landing
│   ├── globals.css               # Tailwind + shadcn CSS variables
│   ├── (auth)/                   # Route group — no URL segment
│   │   ├── login/page.tsx
│   │   └── register/page.tsx
│   ├── dashboard/page.tsx        # Trip list (auth-guarded)
│   └── trip/[id]/page.tsx        # THE screen — chat + itinerary
│
├── components/
│   ├── auth/                     # AuthGuard, GoogleSignInButton
│   ├── trips/                    # TripCard, NewTripDialog
│   ├── chat/                     # MessageList, Composer, AgentActivity
│   ├── itinerary/                # ItineraryTimeline, RouteMap, TravelBanner, HotelList
│   ├── budget/                   # BudgetSummary
│   └── ui/                       # shadcn primitives
│
├── lib/
│   ├── schemas.ts                # Zod mirrors of the backend contract
│   ├── api.ts                    # Typed fetch client
│   ├── auth.ts                   # Token storage
│   ├── query.ts                  # Query keys + hooks
│   ├── ws.ts                     # WebSocket URL construction
│   ├── forms.ts                  # React Hook Form + Zod resolver helpers
│   ├── format.ts                 # formatDuration, currency, weatherEmoji
│   └── utils.ts                  # cn() — clsx + tailwind-merge
│
├── hooks/
│   ├── use-chat-socket.ts        # THE WebSocket hook
│   └── use-callback-ref.ts       # Stable callback identity
│
├── store/
│   └── chat.ts                   # Zustand — live turn state
│
└── types/google.d.ts             # Ambient types for Google Identity Services
```

### Organising principles

| Principle | Reasoning |
|---|---|
| **`lib/` is framework-agnostic** | `api.ts`, `schemas.ts`, `auth.ts` are plain TypeScript with no React. Testable without a renderer, reusable from a React Native client. |
| **Components grouped by feature, not type** | `components/chat/` beats `components/lists/`. When you change chat, everything is in one folder. |
| **`(auth)` route group** | Parentheses create a folder without a URL segment. `/login` and `/register` share a layout without becoming `/auth/login`. |
| **shadcn primitives are vendored, not a dependency** | `components/ui/*` are files you own. Customizing a button is an edit, not a wrapper fighting library defaults. |

> **A defensible tooling choice worth mentioning:** *"The current shadcn CLI defaults to base-ui and Tailwind v4 — very new. I reset to the classic Radix + Tailwind v3 setup, because for a project I need to defend end to end, well-documented and stable beats bleeding-edge. I pinned `shadcn@2` for future components so that stays consistent."*

---

## 2. The State Split — the headline decision

```mermaid
graph TB
    subgraph "TanStack Query — server truth"
        A[useTrips → GET /trips]
        B[useTrip id → GET /trips/id]
        C[useMessages id → GET /trips/id/messages]
        D[useCurrentUser → GET /me]
    end

    subgraph "Zustand — live turn"
        E[messages: streamed thread]
        F[route: current decision]
        G[activity: agent lines]
        H[liveItinerary: partial]
        I[validation: report]
        J[status: idle | streaming]
    end

    WS[WebSocket events] --> E & F & G & H & I & J
    E -.seeded once from.-> C
    H -.seeded once from.-> B
    J -.on complete, invalidates.-> B
    J -.on complete, invalidates.-> C
```

### Why two, not one

| Aspect | Server state | Live turn state |
|---|---|---|
| Origin | REST responses | WebSocket events |
| Ownership | Server | Client session |
| Staleness | Yes — needs refetch/invalidation | N/A — it's the present moment |
| Persistence | Survives reload (refetch) | Vanishes on reload |
| Access pattern | Read-mostly, cached by key | High-frequency append |
| Right tool | TanStack Query | Zustand |

**Forcing the stream into TanStack** would mean `setQueryData` on every event — abusing a cache as a mutable store, defeating its staleness model, and fighting its invalidation.

**Forcing server data into Zustand** would mean hand-writing caching, deduplication, refetch-on-focus, and retry — reimplementing TanStack Query, badly.

> **The interview answer:**
>
> *"Two state managers, and the boundary is 'who owns this data'. TanStack Query owns anything the server owns — trips, messages, the user — because that data goes stale and needs caching, invalidation, and retry, which is exactly what TanStack is for. Zustand owns the live turn: streamed messages, agent activity, the partial itinerary. That data isn't a query result, it's an event stream — there's no key, no staleness, no refetch. Pushing it through a query cache would mean calling `setQueryData` on every WebSocket frame, which uses a cache as a mutable store and defeats everything it's for.*
>
> *The boundary is crossed in exactly two places: the store is seeded once from server history when a trip opens, and the `complete` event invalidates the trip and messages caches so persisted truth refreshes. Both crossings are explicit and both caused bugs before I got them right."*

### The bug this split caused (tell this story)

The trip view seeded Zustand from server history in an effect keyed on `[messages, trip]`. After a planning turn:

1. Turn completes → `complete` event → invalidate trip cache
2. Trip refetches → **new object reference**
3. Effect re-runs → `seed(...)` → **clobbers every message streamed this session**

The user watched their conversation vanish the moment the plan finished.

**Fix:** seed **once per trip** using a `seeded` ref, reset on trip change and unmount alongside the store `reset` and the kickoff guard. And invalidate the *messages* cache too on complete, so a later remount reseeds from correct data.

> *"That's the classic hazard of mixing two state systems: an effect that syncs one into the other will re-run whenever either reference changes. The fix wasn't a dependency-array tweak — it was making the sync explicitly once-per-trip with a ref guard, because 'seed' is a lifecycle event, not a derived value. If it's a lifecycle event, an effect keyed on data is the wrong shape."*

---

## 3. The Contract Layer

Built **before any UI** — a deliberate sequencing choice. The whole backend contract was mirrored in Zod, wrapped in a typed client, and given query keys, with zero components on screen.

### 3.1 Zod schemas

```typescript
// lib/schemas.ts — mirrors app/schemas/itinerary.py
export const blockSchema = z.object({
  time: z.string(),
  activity: z.string(),
  location: z.string(),
  cost_inr: z.number(),
  notes: z.string(),
});

export const daySchema = z.object({
  day: z.number(),
  blocks: z.array(blockSchema),
  weather: weatherSchema.nullable().optional(),
});

export const itinerarySchema = z.object({
  destination: z.string(),
  origin: z.string().nullable().optional(),
  travel: travelLegSchema.nullable().optional(),
  hotels: z.array(hotelOptionSchema),
  days: z.array(daySchema),
  total_cost_inr: z.number(),
});

export type Itinerary = z.infer<typeof itinerarySchema>;
```

**`z.infer` means the TypeScript type is derived from the runtime validator.** One definition produces both. They cannot disagree.

### 3.2 The WebSocket discriminated union

```typescript
export const wsEventSchema = z.discriminatedUnion("type", [
  z.object({ type: z.literal("route_decision"), route: routeSchema }),
  z.object({ type: z.literal("assistant_message"), content: z.string() }),
  z.object({ type: z.literal("agent_update"), agent: z.string(), detail: z.string() }),
  z.object({ type: z.literal("partial_itinerary"), agent: z.string(),
             data: itinerarySchema.nullable() }),
  z.object({ type: z.literal("validation_report"), is_valid: z.boolean(),
             issues: z.array(validationIssueSchema) }),
  z.object({ type: z.literal("complete"), itinerary: itinerarySchema.nullable() }),
  z.object({ type: z.literal("error"), message: z.string() }),
]);
```

This is the single best piece of TypeScript in the project. In the store's reducer:

```typescript
switch (event.type) {
  case "route_decision":     return { route: event.route };
  case "assistant_message":  return { messages: [...s.messages, {...}] };
  case "validation_report":  return { validation: { is_valid: event.is_valid,
                                                     issues: event.issues } };
}
```

TypeScript **narrows** `event` inside each case. `event.route` exists only in the first branch; `event.issues` only in the fifth. Accessing the wrong field is a compile error, and a missing case is caught by exhaustiveness checking.

> *"The WebSocket protocol is a discriminated union on `type`, which means the compiler enforces the protocol. If the backend adds an event type, the Zod parse fails loudly in development rather than producing `undefined` in production. And inside the reducer, TypeScript narrows on the discriminant, so I can't read a field that doesn't exist on that event. That's the protocol contract enforced at compile time and runtime from one definition."*

### 3.3 The typed API client

```typescript
async function request<T>(path: string, opts: RequestOptions = {}): Promise<T> {
  const { method = "GET", body, auth = true, schema } = opts;
  const headers: Record<string, string> = {};
  if (body !== undefined) headers["Content-Type"] = "application/json";
  if (auth) {
    const token = getToken();
    if (token) headers["Authorization"] = `Bearer ${token}`;
  }

  const res = await fetch(`${API_URL}${PREFIX}${path}`, { method, headers,
    body: body !== undefined ? JSON.stringify(body) : undefined });

  if (res.status === 401) {
    clearToken();                                    // stale token — force re-auth
    throw new ApiError(401, "Not authenticated");
  }
  if (!res.ok) throw new ApiError(res.status, await extractError(res));
  if (res.status === 204) return undefined as T;

  const json = await res.json();
  return (schema ? schema.parse(json) : json) as T;
}
```

Five responsibilities, one function: token injection, typed errors, **401 → clear token** (a stale token is worse than none, because it produces confusing failures everywhere), 204 handling, and **Zod validation of every response**.

> **The 401 handling is a small design point worth making:** *"A 401 clears the stored token immediately. Without that, an expired token sits in localStorage producing 401s on every subsequent request, and the UI shows 'something went wrong' instead of 'please log in'. Clearing it makes the AuthGuard's `/me` check fail cleanly and redirect."*

`fetch` is used directly rather than axios — the native API covers everything needed, and one fewer dependency in a bundle shipped to users is a real win.

### 3.4 Centralized query keys

```typescript
export const queryKeys = {
  trips:    ["trips"] as const,
  trip:     (id: string) => ["trips", id] as const,
  messages: (id: string) => ["trips", id, "messages"] as const,
  me:       ["me"] as const,
};
```

Query keys are TanStack's cache identity. Typo one in an `invalidateQueries` call and the invalidation silently does nothing — no error, just stale UI. Centralizing them makes that class of bug impossible.

The hierarchy is meaningful: invalidating `["trips"]` invalidates `["trips", id]` and `["trips", id, "messages"]` by prefix match.

---

## 4. Routing and Rendering

### App Router structure

| Route | File | Rendering | Guard |
|---|---|---|---|
| `/` | `app/page.tsx` | Server Component | None |
| `/login` | `app/(auth)/login/page.tsx` | Client | None |
| `/register` | `app/(auth)/register/page.tsx` | Client | None |
| `/dashboard` | `app/dashboard/page.tsx` | Client | AuthGuard |
| `/trip/[id]` | `app/trip/[id]/page.tsx` | Client | AuthGuard |

### Why most pages are Client Components

Honest reasoning:

> *"The landing page is a Server Component — static marketing content, no interactivity. Everything else is client-side, and the reason is the auth model: the JWT lives in `localStorage`, which the server cannot read. Server Components can't know whether a user is authenticated, so they can't fetch that user's trips.*
>
> *That's a direct consequence of choosing localStorage over an httpOnly cookie. With a cookie, the server would have the token and I could fetch trips in a Server Component — better first paint, less client JS. The trade-off I made was cross-origin simplicity: the frontend is on Vercel and the API is on Render, so cookies would need `SameSite=None; Secure` plus CSRF protection. For an MVP, a bearer token in localStorage was simpler. If I were optimizing first paint or handling sensitive data, I'd switch to httpOnly cookies and move data fetching server-side — and I'd get CSRF protection to write as part of the deal."*

That answer shows you know App Router's actual value proposition *and* why you didn't take it — which is much stronger than either using it blindly or not knowing about it.

### AuthGuard

```typescript
// Conceptual shape
export function AuthGuard({ children }: { children: React.ReactNode }) {
  const router = useRouter();
  const { data, isLoading, isError } = useCurrentUser();   // GET /me
  useEffect(() => { if (isError) router.replace("/login"); }, [isError, router]);
  if (isLoading) return <Spinner />;
  if (!data) return null;
  return <>{children}</>;
}
```

**It validates against the server, not just token presence.** A token in localStorage may be expired or revoked. Calling `/me` is the only way to know it's still good. A local `exp` check would be a fast path worth adding — but it can never *replace* server validation.

`router.replace` not `push`: a redirected-away page shouldn't be in the back-button history.

---

## 5. The WebSocket Hook

```typescript
export function useChatSocket(tripId: string) {
  const queryClient = useQueryClient();
  const [connected, setConnected] = useState(false);
  const wsRef = useRef<WebSocket | null>(null);
  const retriesRef = useRef(0);
  const closedRef = useRef(false);
  const applyEvent = useChatStore((s) => s.applyEvent);

  const onEvent = useCallbackRef((raw: string) => {
    let parsed: unknown;
    try { parsed = JSON.parse(raw); } catch { return; }
    const result = wsEventSchema.safeParse(parsed);
    if (!result.success) return;
    applyEvent(result.data);
    if (result.data.type === "complete" || result.data.type === "error") {
      queryClient.invalidateQueries({ queryKey: queryKeys.trip(tripId) });
      queryClient.invalidateQueries({ queryKey: queryKeys.messages(tripId) });
    }
  });

  useEffect(() => {
    closedRef.current = false;
    retriesRef.current = 0;
    function connect() {
      const token = getToken();
      if (!token) return;
      const ws = new WebSocket(chatSocketUrl(tripId, token));
      wsRef.current = ws;
      ws.onopen = () => { retriesRef.current = 0; setConnected(true); };
      ws.onmessage = (e) => onEvent(String(e.data));
      ws.onclose = (e) => {
        setConnected(false);
        if (closedRef.current || e.code === 4401) return;
        if (retriesRef.current < MAX_RETRIES) {
          retriesRef.current += 1;
          setTimeout(connect, 1000 * retriesRef.current);
        }
      };
    }
    connect();
    return () => { closedRef.current = true; wsRef.current?.close(); wsRef.current = null; };
  }, [tripId, onEvent]);

  function send(content: string): boolean {
    const ws = wsRef.current;
    if (!ws || ws.readyState !== WebSocket.OPEN) return false;
    ws.send(JSON.stringify({ type: "user_message", content }));
    return true;
  }
  return { connected, send };
}
```

### Six things to be able to explain

1. **`useCallbackRef` solves a real React problem.** The effect must not re-run when `applyEvent` changes identity, or every render would tear down and rebuild the socket. `useCallbackRef` returns a *stable* function that internally calls the latest closure. Putting `applyEvent` directly in the dependency array would reconnect on every render; omitting it would capture a stale closure. This hook is the correct third option.

2. **Refs, not state, for socket bookkeeping.** `wsRef`, `retriesRef`, `closedRef` are all refs because changing them must not trigger a render. Only `connected` is state, because the UI renders it.

3. **`closedRef` distinguishes intentional from abnormal close.** On unmount, `closedRef.current = true` prevents the close handler from reconnecting to a socket for a page the user has left.

4. **`4401` stops retrying.** Auth failure is not transient. Retrying would be an infinite loop against a server that will keep refusing.

5. **`safeParse`, not `parse`.** An unrecognized event is ignored, not thrown. A backend that adds an event type doesn't crash an older client — graceful forward compatibility.

6. **Cache invalidation on `complete`.** Both trip and messages. The messages half was added specifically to fix the reseeding bug (§2).

---

## 6. Forms and Validation

React Hook Form + Zod via `@hookform/resolvers`:

```typescript
const form = useForm<LoginValues>({
  resolver: zodResolver(loginSchema),
  defaultValues: { email: "", password: "" },
});
```

**Why RHF over controlled state:** RHF is uncontrolled by default — inputs hold their own values, and typing doesn't re-render the form. A controlled form re-renders on every keystroke. On a small login form that's invisible; on the trip creation dialog with seven fields it's real.

**Why Zod again:** the *same* schema validates the form and the API response. One definition of "what a valid trip looks like", used on both sides of the request.

**Validation is defence in depth**: Zod client-side for UX (instant feedback), Pydantic server-side for security, CHECK constraints in Postgres for integrity. Client validation is never a security control — it's a convenience for honest users.

---

## 7. Performance

### What's done

| Technique | Where |
|---|---|
| **Route-based code splitting** | Automatic in App Router — the map bundle only loads on the trip page |
| **Server Component for the landing page** | Zero JS for the marketing shell |
| **TanStack caching** | Navigating back to the dashboard doesn't refetch |
| **Uncontrolled forms** | No re-render per keystroke |
| **Zustand selector subscriptions** | `useChatStore((s) => s.applyEvent)` subscribes to one slice; a component reading only `status` doesn't re-render when `messages` changes |
| **Conditional map render** | `RouteMap` returns null without a key or stops — the Maps SDK never loads |

### What I'd do next

| Optimization | Why | Priority |
|---|---|---|
| **Virtualize the message list** | A 200-message conversation renders 200 DOM nodes. `react-window` fixes it. | High if conversations grow |
| **Memoize `ItineraryTimeline`** | It re-renders on every `partial_itinerary`. `React.memo` + stable keys. | Medium |
| **Debounce streamed renders** | Events can arrive in bursts; batching to ~100 ms would cut renders | Medium |
| **`next/image`** | Not currently used | Low — few images |
| **Bundle analysis** | `@next/bundle-analyzer` — `@vis.gl/react-google-maps` is likely the largest dep | Low |

> **Honest framing:** *"I haven't profiled it. The app is small enough that nothing is visibly slow, and optimizing without measurement is how you make code worse for no gain. What I can identify from structure rather than measurement is that the message list will be the first problem, because it's unbounded and re-renders fully on every append."*

---

## 8. Accessibility

**What comes free:** shadcn/ui is built on Radix primitives, which handle focus trapping in dialogs, keyboard navigation in dropdowns, correct ARIA roles, and Escape-to-close. Using Radix is itself an accessibility decision.

**What's explicit:** semantic HTML, labelled inputs via shadcn `Label` (which wires `htmlFor`), Enter-to-send in the composer, visible focus rings from Tailwind defaults.

**What's missing — say this honestly:**

| Gap | Fix |
|---|---|
| No `aria-live` on the streaming region | Screen readers don't announce agent progress — the core UX is invisible to them. `aria-live="polite"` on the activity list. |
| Auto-scroll may fight screen readers | Should respect `prefers-reduced-motion` |
| Colour-only validation status | Green/red badges need text or icon reinforcement for colour blindness |
| No skip-to-content link | Standard for keyboard users |
| Never tested with a screen reader | The real gap — VoiceOver/NVDA testing |

> *"Radix gives me correct keyboard and ARIA behaviour for free, which covers most of the component-level work. The gap is application-level: the streaming activity region has no `aria-live`, so a screen reader user gets none of the progress feedback that is the entire point of the streaming UX. And I've never actually tested with a screen reader, which is the honest answer — accessibility you haven't verified is accessibility you're guessing at."*

---

## 9. Responsive Design

The trip page is the hard case: chat and itinerary side by side on desktop, but both need full width on mobile.

**Solution:** a mobile tab toggle. Below `md`, a Chat/Itinerary switch shows one pane at a time; at `md` and above, both render in a split layout. Tailwind's mobile-first breakpoints (`md:grid-cols-2`) express this declaratively.

**Why tabs, not stacking:** stacked, the user would scroll past a long conversation to reach the itinerary, and the itinerary is the payload. Tabs keep both one tap away.

---

## 10. Common Mistakes

| Mistake | Consequence |
|---|---|
| Putting WebSocket state in TanStack | Abuses the cache; fights invalidation |
| Syncing server → local state in an effect keyed on data | Re-runs on every refetch and clobbers local state — **the real bug** |
| `applyEvent` in the socket effect's deps | Reconnects every render |
| `parse` instead of `safeParse` on WS frames | One unknown event crashes the handler |
| Retrying on a 4401 | Infinite reconnect loop |
| Trusting client validation for security | It's a UX feature; the server is the control |
| Reading the JWT in a Server Component | localStorage doesn't exist server-side |
| Forgetting `"use client"` on a hook-using component | Build error, or subtle hydration bugs |

---

## 11. Interview Questions

### Q: "Explain your frontend state management."

**Beginner:** "TanStack Query for server data, Zustand for the live chat stream."

**Intermediate:** Add the reasoning — server data needs caching/staleness/invalidation; stream data is ephemeral and append-heavy.

**Advanced (target):**
> "Two managers with a boundary drawn on ownership. TanStack Query owns anything the server owns — trips, messages, the current user — because that data goes stale and needs caching, invalidation, refetch-on-focus, and retry. Zustand owns the live turn: streamed messages, agent activity, the partial itinerary, validation status. That's an event stream, not a query result — no key, no staleness, no refetch.
>
> Collapsing them either way is worse. Stream events in TanStack means `setQueryData` per frame, using a cache as a mutable store. Server data in Zustand means reimplementing TanStack badly.
>
> The boundary is crossed twice, deliberately: the store is seeded once from server history when a trip opens, and the `complete` event invalidates the trip and messages caches. Both crossings caused bugs. The seeding effect was keyed on `[messages, trip]`, so after a turn completed, invalidation gave a new trip reference, the effect re-ran, and it wiped every message streamed that session. The fix was a `seeded` ref making it once-per-trip — because seeding is a lifecycle event, not a derived value, and lifecycle events shouldn't live in effects keyed on data."

**Evaluating:** whether you can justify tool choices from data characteristics rather than familiarity. The bug story proves you've actually run this.

### Q: "Why Zustand over Redux or Context?"
> "Context would re-render every consumer on every WebSocket event, because Context has no selector mechanism — one update, everything under the provider re-renders. During a planning turn that's dozens of events.
>
> Redux Toolkit would work correctly and gives good devtools, but it's a lot of ceremony for one store with one reducer. Zustand gives me selector-based subscriptions — `useChatStore((s) => s.status)` re-renders only on status changes — in about 90 lines with no provider and no boilerplate. It also works outside React, which matters because the socket hook needs to call `applyEvent` from a WebSocket callback.
>
> If the app grew to five or six interacting stores with complex cross-cutting logic, Redux's structure would start earning its overhead. At one store, it doesn't."

### Q: "How do you handle a dropped WebSocket?"
> "Up to three reconnects with linear backoff — one, two, three seconds — but never on close code 4401, because auth failure isn't transient and retrying is an infinite loop. Intentional closes are tracked with a `closedRef` so unmounting doesn't trigger a reconnect to a page the user left.
>
> Because the graph is checkpointed server-side on `thread_id`, reconnecting resumes the same conversation with full agent state. The gap is a drop *mid-turn*: the backend finishes the turn and persists it, but the client never gets `complete`. It self-heals somewhat by accident, because the trip refetch shows the new itinerary — but a deliberate fix would replay missed events from the stored `agent_events` log on reconnect."

### Q: "Why is most of your app client-rendered? Isn't that the point of App Router?"
See §4. The key move is naming the *cause* (localStorage JWT), the *trade-off* (cross-origin cookie complexity vs. first paint), and the *condition under which you'd change it* (sensitive data, or first-paint optimization).

### Q: "How do you keep frontend and backend types in sync?"
> "Manually, via Zod mirrors in `lib/schemas.ts`, and it's the weakest seam in the project. The mitigation is that every API response is Zod-parsed at runtime, so drift surfaces as a loud parse failure in development rather than an `undefined` in production.
>
> The proper fix is generation: FastAPI already emits an OpenAPI spec, so `openapi-typescript` could derive frontend types from the backend. I didn't build it because for a solo project the pipeline is more moving parts than the drift it removes. With a second developer that calculus flips immediately, because then drift happens between *people*, not just between sessions."

---

## References
- Contract source: `../frontend/lib/schemas.ts`, `../frontend/lib/api.ts`
- Backend contract: [`08-API-Documentation.md`](./08-API-Documentation.md)
- The WS protocol: [`02-System-Architecture.md`](./02-System-Architecture.md) §6
- Frontend spec: `../FRONTEND_PLAN.md`
