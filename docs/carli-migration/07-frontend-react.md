# 07 — Frontend: VBCS → React (Abstract)

> Deliberately lighter than the backend documents, per your instruction. The
> goal is the *mapping model* and the *data-flow contract* — enough to plan and
> estimate, not a component-by-component spec.

---

## 7.1 The fortunate correspondence

VBCS is already component-oriented, and its unit of composition maps almost
one-to-one onto React:

| VBCS concept | React equivalent | Notes |
|---|---|---|
| **Fragment** (22 of them) | Feature folder: component + hooks + queries | The natural migration unit |
| **Flow** / **Page** (2 flows, 3 pages) | Route (React Router) | `vehicle-summary`, `vehicle-workflow`, `print-sheet` |
| **Action Chain** (48) | Custom hook / mutation handler | Most are "call endpoint → set variable → notify" |
| **Page/Fragment variable** | `useState` / TanStack Query cache | Most VBCS variables are *server* state, not client state |
| **Service Connection** (`ORDS`, `FUSS`, `Location`) | Typed API client from OpenAPI | Generated, not hand-written |
| **Variable of type ServiceDataProvider** | `useQuery` result | Same fetch-and-bind role |
| **Event listener** (`vbEnter`, `vbBeforeExit`) | `useEffect` / route loader | — |
| **User roles** (7) | `useAuth()` + `<RequireRole>` | Now backed by a JWT (§5) |

**The single most important insight for this migration:** the majority of VBCS
"variables" are *server state* — data fetched from ORDS, cached in a page
variable, and manually refreshed. Reproducing that as `useState` +
`useEffect` + manual refresh is the standard way React migrations go wrong. It
is server state, so it belongs in a server-state library.

```
VBCS:    ServiceDataProvider ──► page variable ──► component binding
                                 (manual refresh, manual staleness, manual loading flags)

React:   TanStack Query ──► useQuery ──► component
                            (automatic caching, deduplication, background refetch,
                             stale-while-revalidate, retry, loading/error states)
```

---

## 7.2 Target stack

| Concern | Choice | Why |
|---|---|---|
| Build | **Vite** | Fast HMR; ESM-native |
| Language | **TypeScript, `strict`** | The API surface is 83 endpoints — types are the only tractable way to keep the client honest |
| Server state | **TanStack Query** | Replaces the ServiceDataProvider role; handles caching/retry/dedup |
| Client state | **Zustand** (sparingly) | Only genuine UI state: filters, panel open/closed, wizard step |
| Forms | **React Hook Form + Zod** | Inspection forms are large; uncontrolled inputs avoid per-keystroke re-render |
| Routing | **React Router** | — |
| API client | **openapi-typescript + openapi-fetch**, generated from the backend spec | Contract stays in sync by construction |
| Tables | **TanStack Table** | The vehicle summary grid (screenshot) is dense, sortable, virtualizable |
| Components | Design system of choice (MUI / Radix + Tailwind) | Not architecturally significant |
| Testing | Vitest + RTL + Playwright + MSW | — |

**Why TanStack Query rather than Redux/RTK Query?** Both work. TanStack Query
wins here because the app is overwhelmingly server-state with very little
genuine client state — Redux's store/reducer machinery would be ceremony around
what is fundamentally a cache. If the app had complex cross-cutting client state
(collaborative editing, undo stacks), the calculus would change.

---

## 7.3 Structure

```
src/
├── app/
│   ├── router.tsx
│   ├── providers.tsx              QueryClient, Auth, Theme
│   └── layout/AppShell.tsx
├── features/                      ← one folder per VBCS fragment
│   ├── inspection/
│   │   ├── components/
│   │   │   ├── InspectionStepList.tsx
│   │   │   ├── InspectionStepRow.tsx
│   │   │   └── CompleteInspectionButton.tsx
│   │   ├── hooks/
│   │   │   ├── useInspectionDetails.ts      → GET /inspections/{stockNo}
│   │   │   ├── useSaveInspection.ts         → POST .../details
│   │   │   └── useCompleteInspection.ts     → POST .../complete
│   │   ├── api/inspectionApi.ts             thin wrapper over generated client
│   │   ├── types.ts
│   │   └── index.ts                         public surface of the feature
│   ├── estimate/
│   ├── issues/
│   ├── diagnostics/
│   ├── parts/
│   └── ... (22 total, mirroring the fragments)
├── shared/
│   ├── api/
│   │   ├── generated/             openapi-typescript output — do not edit
│   │   ├── client.ts              auth, tracing, idempotency-key interceptors
│   │   └── errors.ts              maps RFC 9457 ProblemDetail → typed errors
│   ├── auth/
│   │   ├── AuthProvider.tsx
│   │   ├── useAuth.ts
│   │   └── RequireRole.tsx
│   ├── components/                Button, Table, Modal, ...
│   └── hooks/
└── main.tsx
```

**Rule: features never import from each other.** Anything shared moves to
`shared/`. Without this, 22 features become one tangle within a year — which is
roughly what happened to the 5,397-line `wc-operation-rv` fragment.

---

## 7.4 Data flow, and the three backend contracts the UI must honour

```
Component
   │ useInspectionDetails(stockNo, org)
   ▼
TanStack Query ── cache hit? ──► render immediately (stale-while-revalidate)
   │ miss / stale
   ▼
openapi-fetch client
   │ interceptors: Authorization, traceparent, Idempotency-Key, If-Match
   ▼
Spring Boot API
```

The interceptors are where the frontend meets the backend design:

```ts
// shared/api/client.ts
export const apiClient = createClient<paths>({ baseUrl: '/api/v1' });

apiClient.use({
  onRequest({ request }) {
    request.headers.set('traceparent', currentTraceparent());

    // Idempotency-Key on every mutation (§3.5). Generated ONCE per user
    // intent — a retry of the same intent must reuse the key, or it is
    // not a retry, it is a second request.
    if (request.method !== 'GET') {
      request.headers.set('Idempotency-Key', getOrCreateIdempotencyKey(request));
    }
    return request;
  },
});
```

### Contract 1 — Optimistic concurrency (`If-Match` → 412)

The version travels with the data and comes back on write:

```ts
export function useSaveInspection(stockNo: string, org: string) {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (body: SaveInspectionRequest) =>
      apiClient.POST('/inspections/{stockNo}/details', {
        params: {
          path: { stockNo },
          query: { org },
          header: { 'If-Match': qc.getQueryData(key)?.version },
        },
        body,
      }),
    onError: (e) => {
      if (e.status === 412) {
        // Someone else changed it. Refetch and ask the user to reapply —
        // never silently overwrite.
        qc.invalidateQueries({ queryKey: key });
        toast.warn('This inspection was updated by someone else. Reloaded.');
      }
    },
  });
}
```

### Contract 2 — Duplicate completion (409)

The user-facing half of the D-1 fix. The backend now correctly returns 409 to
the loser of a race; the UI must present that as information, not an error:

```ts
onError: (e) => {
  if (e.status === 409 && e.body.type === 'duplicate-completion') {
    toast.info('This inspection was already completed.');
    qc.invalidateQueries({ queryKey: inspectionKey });   // show the real state
    navigate(`/vehicle/${stockNo}/estimate`);            // where they wanted to go
  }
}
```

### Contract 3 — Idempotency keys and the double-click

```ts
// One key per user intent, cleared on success or on a terminal error.
// A network-timeout retry MUST reuse the key so the server replays the
// original response instead of completing twice.
const idempotencyKey = useRef<string>();
const complete = useCompleteInspection({
  onMutate: () => { idempotencyKey.current ??= crypto.randomUUID(); },
  onSettled: (_d, err) => { if (!isRetryable(err)) idempotencyKey.current = undefined; },
});
```

Plus `disabled={mutation.isPending}` on the button — cheap client-side
protection, but never the *only* protection. The server guarantees are what
actually hold, because a determined user, a flaky network, or a second browser
tab all bypass the disabled button.

---

## 7.5 The two screens

**Vehicle Summary** (the grid in the screenshot) — ~18 columns, filters on Work
Area and Vehicle Status, thousands of rows.

- Server-side pagination, sorting and filtering. Never fetch all rows and filter
  in the browser; today's ORDS `rp/vehicle-search` already takes a POST body of
  criteria, so the contract exists.
- TanStack Table + virtualization for the visible window.
- Debounce the stock-number search (300ms) and cancel in-flight requests via
  `AbortSignal`.
- Filter state in the URL query string, so a filtered view is shareable and
  survives reload — a small thing that materially improves an operations tool.

**Vehicle Workflow** — the tabbed detail view; each tab is one of the migrated
fragments (Inspection, Estimate, Issues, Parts, Diagnostics, Panels, Photos…).

- Route-level code splitting per tab (`React.lazy`) so the initial bundle is
  small; the current single-page-with-22-fragments model loads everything.
- Prefetch the adjacent tab on hover.
- `useInspectionDetails` shared across tabs via the query cache — one fetch, many
  consumers, which is what VBCS page variables were manually emulating.

---

## 7.6 Migration sequencing (mirrors the backend)

The frontend follows the backend phases from ADR-002 so each React screen has a
Spring endpoint to talk to:

| Phase | Frontend work | Backend dependency |
|---|---|---|
| 0 | Scaffold, design system, auth shell, generated API client | Okta shadow mode (§5.7) |
| 1 | App shell, routing, Vehicle Summary grid (read-only) | Master data + search endpoints |
| 2 | Inspection tab, read-only | Inspection read endpoints |
| 3 | Inspection editing + completion | Inspection writes |
| 4 | Estimate + approval | Estimate endpoints |
| 5 | Remaining tabs | Remaining endpoints |
| 6 | Decommission VBCS | — |

**Running both UIs during transition.** Two options; the second is
substantially better:

1. *Route-level split* — some URLs go to VBCS, some to React. Simple, but users
   see two visual languages and lose in-page state when crossing.
2. **Iframe-embed React fragments inside the VBCS shell**, replacing one tab at
   a time. Ugly internally, but users see one continuous application and each
   tab is independently reversible. Given VBCS's tabbed layout maps exactly onto
   fragment boundaries, this is unusually clean here — and it matches the
   strangler-fig posture of the backend.

Recommendation: (2) for phases 2–4, then flip the shell itself to React in
phase 5 and drop the iframes.

---

## 7.7 What *not* to port

Some VBCS behaviour exists because of platform constraints, not requirements:

- **Manual loading flags.** VBCS chains set `isLoading` variables by hand; TanStack Query supplies `isPending`/`isFetching`.
- **Manual ETag bookkeeping.** The v3.5 changelog notes ETag clashes between the comment APIs and inspection save. With server-side diffing (D-5 fix) and a single aggregate version, most of this disappears.
- **The 32k payload chunking** (D-6). A UI concern only because PL/SQL forced it.
- **Client-supplied `row_state`** (`'NEW'`/`'MOD'`). The server diffs now. The client sends desired state.
- **Polling for status changes.** Where the backend now emits events, consider SSE/WebSocket push for the vehicle status board rather than interval polling.

Each of these is worth an explicit decision rather than a mechanical port —
otherwise you rebuild the workarounds along with the features.

---

**Next:** [08 — Testing, Observability & Rollout](./08-testing-rollout.md)
