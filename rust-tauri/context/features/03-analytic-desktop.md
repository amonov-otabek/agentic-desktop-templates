# Feature 03 — Analytics Dashboard (Desktop)

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-01 (shell), FEAT-02 (auth — this is a guarded dashboard surface)
- App: `rust-tauri`
- Prototype: pending

> Build it with "build FEAT-03"; `/review 03` records what works.

## Goal

Give authenticated users an analytics overview on `/analytics`: headline stat cards, a
time-series chart of events, and a paginated event list — all read through TanStack Query
against the backend analytic API through typed core commands.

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
- [ ] Data flows through `queries/analytics.queries` → `api/analytics.api` →
      `shared/ipc/analytic.ts` only — no `invoke` or `fetch` in components; results typed via
      `types/analytics.types`.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only styling, a11y, secure IPC (`shared/ipc` only, every command listed in
      `build.rs` + `capabilities/main.json`, strict CSP, no `dangerous*` key), UI lint +
      typecheck, `cargo fmt --check` + `cargo clippy -- -D warnings`, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1/analytics`, envelope `{ success, data, meta? }`; called by the core, which
attaches the access token (Bearer, core memory).

- `GET /analytics/dashboard` → `DashboardSummary` (headline metrics). **`admin`-only on the
  backend** — the page is role-gated client-side via `usePermission` (UX only; the backend
  enforces and returns `403` for non-admins).
- `GET /analytics/events?page&limit` → paginated `AnalyticsEvent[]` with `meta`.

### Core commands

`commands/analytic.rs` → `services/analytic.rs` → `http/analytic.rs`, typed in `src/shared/ipc/analytic.ts`; each
listed in `build.rs` and `capabilities/main.json`.

- `analytic_dashboard` → `DashboardSummary`.
- `analytic_events_list { page, limit }` → `Paginated<AnalyticsEvent>`.

### UI / components used

- `features/analytic/components/{stat-cards,events-chart,event-list}`.
- `shared/components/ui/*` (`card`, `chart`, `table`, `skeleton`, `empty`, `badge`); widgets
  `pager`; `shared/hooks/usePagination`; `shared/hooks/usePermission` (gating);
  `DashboardLayout`; `lucide-react` icons.

## Notes

### Scope

- **Analytics page** (`features/analytic/pages/analytics-page`, route `/analytics` under
  `DashboardLayout`) — orchestrates the summary + chart + event list and owns data fetching.
- **Summary stat cards** (`components/stat-cards`) — headline counts from the dashboard summary.
- **Events chart** (`components/events-chart`) — time-series visualization using the chart
  token ramp (`--chart-1…5`); presentational, receives series via props.
- **Event list** (`components/event-list`) — paginated table of analytics events
  (`?page&limit`) using `shared/hooks/usePagination` + the `pager` widget.
- **Queries** (`queries/analytics.queries`) — `useDashboard` (summary) and `useEvents`
  (paginated); typed via `types/analytics.types` (`DashboardSummary`, `AnalyticsEvent`,
  `EventListQuery`); data fetched via `api/analytics.api` (→ `shared/ipc/analytic.ts`).
- **Core** — `commands/analytic.rs`, `services/analytic.rs` (validates `page` / `limit`),
  `http/analytic.rs` (the two endpoints + `serde` DTOs).
- Every panel handles loading (skeleton) / error / empty / success states.
- Out of scope: writing/emitting analytics events (server-side), CSV export, custom date-range
  pickers, OS-native export dialogs (would need the dialog plugin — a developer decision).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
and `src-tauri/test/` (§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
