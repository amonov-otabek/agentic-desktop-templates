# Feature 03 — Analytics Dashboard (Desktop)

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-01 (shell), FEAT-02 (auth — this is a guarded main screen)
- App: `python-pyside6`
- Prototype: pending

> Build it with "build FEAT-03"; `/review 03` records what works.

## Goal

Give authenticated users an analytics overview on the `analytics` screen: headline stat
cards, a time-series chart of events, and a paginated event list — all loaded on worker
threads from the backend analytic API via the typed client.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The `analytics` screen opens behind the auth gate (unauthenticated → `sign_in`) and is
      role-gated via the role check (the dashboard endpoint is `admin`-only on the backend).
- [ ] Stat cards render headline metrics from `GET /analytics/dashboard`.
- [ ] The events chart (chart library per `context/architecture.md` → Stack → Charts) renders a time series using only the chart tokens
      (`chart[0…4]` through the theme) — no hardcoded colors — and follows a theme switch.
- [ ] The event list is a `QTableView` over a `QAbstractTableModel`, paginates via
      `?page&limit` and reads counts from `meta` (`total/page/limit`); the pager reflects
      `total_pages`.
- [ ] Loading, error (with retry), and empty states render on every panel.
- [ ] Data flows view → viewmodel → service → `repositories/analytics_repository.py` only — no
      HTTP in views or viewmodels; responses typed via `models/analytics.py`.
- [ ] All labels localized (en/ru/uz); numbers and dates formatted with `QLocale`.
- [ ] Tokens-only styling, a11y, GUI thread never blocked, lint, typecheck, build, and tests
      pass.

## Contract

### Consumed API

Base `/api/v1/analytics`, envelope `{ success, data, meta? }`; access token attached by the
client (Bearer in memory).

- `GET /analytics/dashboard` → `DashboardSummary` (headline metrics). **`admin`-only on the
  backend** — the screen is role-gated client-side via the role check (UX only; the backend
  enforces and returns `403` for non-admins).
- `GET /analytics/events?page&limit` → paginated `AnalyticsEvent[]` with `meta`.

### UI / components used

- `features/analytic/views/{stat_cards,events_chart,event_list}.py`.
- `shared/widgets/*` (card, table view styling, loading / empty / error placeholders, badge,
  pager); `core/navigation/guard.py` (gating); the main shell; the chart library decided at `/setup`; icons from
  the chosen set.

## Notes

### Scope

- **Analytics screen** (`features/analytic/views/analytics_view.py`, screen `analytics` in the
  main shell) — composes the summary + chart + event list and binds them to the viewmodel.
- **Summary stat cards** (`views/stat_cards.py`) — headline counts from the dashboard summary.
- **Events chart** (`views/events_chart.py`) — a time-series chart widget built with the
  library decided at `/setup` (Stack → Charts is TBD: Qt Charts is GPLv3 / commercial, so this
  capability is blocked until the developer answers the Open question), using the chart
  token ramp, colours taken from the theme; receives its series from the viewmodel.
- **Event list** (`views/event_list.py`) — paginated table of analytics events
  (`?page&limit`) using `EventsTableModel` + the shared pager.
- **Viewmodel** (`viewmodels/analytics_viewmodel.py`) — `load_dashboard()` (summary) and
  `load_events(page)`; each panel has its own state (`loading | empty | error | ready`) and
  signal; `viewmodels/events_table_model.py` holds the current page.
- **Service / repository / models** — `services/analytics_service.py`,
  `repositories/analytics_repository.py`, `models/analytics.py` (`DashboardSummary`,
  `AnalyticsEvent`, `EventListQuery`).
- Every panel handles loading / error / empty / success states.
- Out of scope: writing/emitting analytics events (server-side), CSV export, custom date-range
  pickers, native export dialogs.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
