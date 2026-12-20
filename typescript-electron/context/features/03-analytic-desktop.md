# Feature 03 — Analytics Dashboard (Desktop)

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-01 (shell), FEAT-02 (auth — this is a guarded dashboard surface)
- App: `typescript-electron`
- Prototype: pending

> Build it with "build FEAT-03"; `/review 03` records what works.

## Goal

Give authenticated users an analytics overview on `/analytics`: headline stat cards, a
time-series chart of events, and a paginated event list — all read through TanStack Query
against the backend analytic API via the typed client.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `/analytics` renders behind the auth guard (unauthenticated → `/sign-in`) and is
      role-gated via `usePermission` (the dashboard endpoint is `admin`-only on the backend).
- [ ] Stat cards render headline metrics from `GET /analytics/dashboard`.
- [ ] The events chart renders a time series using only chart tokens (`--chart-1…5`) — no
      hardcoded colors.
- [ ] The event list paginates via `?page&limit` and reads counts from `meta`
      (`total/page/limit`); the pager reflects `totalPages`.
- [ ] Loading (skeleton), error, and empty states render on every panel.
- [ ] Data flows through `queries/analyticsQueries` + `api/analyticsApi` only — no `fetch`
      in components; responses typed via `types/analyticsTypes`.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only styling, a11y, secure IPC (contextIsolation on / nodeIntegration off), lint,
      typecheck, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1/analytics`, envelope `{ success, data, meta? }`; access token attached by the
client (Bearer in memory).

- `GET /analytics/dashboard` → `DashboardSummary` (headline metrics). **`admin`-only on the
  backend** — the page is role-gated client-side via `usePermission` (UX only; the backend
  enforces and returns `403` for non-admins).
- `GET /analytics/events?page&limit` → paginated `AnalyticsEvent[]` with `meta`.

### UI / components used

- `features/analytic/components/{StatCards,EventsChart,EventList}`.
- `shared/components/ui/*` (`Card`, `Chart`, `Table`, `Skeleton`, `Empty`, `Badge`); widgets
  `Pager`; `shared/hooks/usePagination`; `shared/hooks/usePermission` (gating);
  `DashboardLayout`; `lucide-react` icons.

## Notes

### Scope

- **Analytics page** (`features/analytic/pages/AnalyticsPage`, route `/analytics` under
  `DashboardLayout`) — orchestrates the summary + chart + event list and owns data fetching.
- **Summary stat cards** (`components/StatCards`) — headline counts from the dashboard summary.
- **Events chart** (`components/EventsChart`) — built with the chart approach decided at
  `/setup` (`context/architecture.md` → Stack → Charts is TBD; blocked until answered);
  time-series visualization using the chart
  token ramp (`--chart-1…5`); presentational, receives series via props.
- **Event list** (`components/EventList`) — paginated table of analytics events
  (`?page&limit`) using `shared/hooks/usePagination` + the `Pager` widget.
- **Queries** (`queries/analyticsQueries`) — `useDashboard` (summary) and `useEvents`
  (paginated); typed via `types/analyticsTypes` (`DashboardSummary`, `AnalyticsEvent`,
  `EventListQuery`); data fetched via `api/analyticsApi`.
- Every panel handles loading (skeleton) / error / empty / success states.
- Out of scope: writing/emitting analytics events (server-side), CSV export, custom date-range
  pickers, OS-native export dialogs.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
