# Feature 04 — Audit Log & Alerts (Desktop)

- Feature ID: FEAT-04
- Status: todo
- Depends on: FEAT-01 (shell), FEAT-02 (auth — guarded main screen)
- App: `python-pyside6`
- Prototype: pending

> Build it with "build FEAT-04"; `/review 04` records what works.

## Goal

Give authenticated (admin) users an audit surface on the `audit` screen: browse the paginated
audit log with filters, review security alerts by severity/resolution, and resolve open
alerts — all loaded on worker threads from the backend audit API via the typed client.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The `audit` screen opens behind the auth gate (unauthenticated → `sign_in`) and is
      role-gated via the role check.
- [ ] The audit-log table (`QTableView` + `QAbstractTableModel`) paginates and filters by
      `userId` / `action` / `entity`.
- [ ] The alert table paginates and filters by `severity` / `resolved`.
- [ ] Resolving an alert calls `PATCH /audit/alerts/:id/resolve`, reloads the alerts
      list, and surfaces success/error feedback; the action is disabled while it runs.
- [ ] Loading, error (with retry), and empty states render on both tables.
- [ ] All HTTP flows through `repositories/audit_repository.py` via the service and
      viewmodel; responses typed via `models/audit.py`; no HTTP in views or viewmodels.
- [ ] All labels localized (en/ru/uz); timestamps formatted with `QLocale`.
- [ ] Tokens-only styling, a11y, GUI thread never blocked, lint, typecheck, build, and tests
      pass.

## Contract

### Consumed API

Base `/api/v1/audit`, envelope `{ success, data, meta? }`; Bearer access token attached by
the client.

- `GET /audit?page&limit&userId&action&entity` → paginated `AuditLog[]` with `meta`.
- `GET /audit/alerts?page&limit&severity&resolved` → paginated `SecurityAlert[]`.
- `PATCH /audit/alerts/:id/resolve` → updated `SecurityAlert`.

### UI / components used

- `features/audit/views/{audit_log_table,alert_table}.py`.
- `shared/widgets/*` (table view styling, card, tabs, badge, combo box, button variants,
  loading / empty / error placeholders, toast, pager); `core/navigation/guard.py` (gating);
  the main shell; icons from the chosen set.

## Notes

### Scope

- **Audit screen** (`features/audit/views/audit_view.py`, screen `audit` in the main shell)
  — composes the log table and the alerts panel (e.g. in a `QTabWidget`) and binds them to
  the viewmodel.
- **Audit-log table** (`views/audit_log_table.py`) — paginated log with filters
  (`userId`, `action`, `entity`); columns for actor, action, entity, timestamp.
- **Alert table** (`views/alert_table.py`) — paginated security alerts with `severity` +
  `resolved` filters and a per-row Resolve action (button and context menu, keyboard reachable).
- **Viewmodel** (`viewmodels/audit_viewmodel.py`) — `load_logs(query)`, `load_alerts(query)`,
  `resolve_alert(id)` (reloads the alerts list); item models `AuditLogTableModel` and
  `AlertTableModel`.
- **Service / repository / models** — `services/audit_service.py`,
  `repositories/audit_repository.py`, `models/audit.py` (`AuditLog`, `SecurityAlert`,
  `AuditListQuery`, `AlertListQuery`).
- Loading / error / empty states on both tables; resolve gives feedback per `design.md` §8.
- Out of scope: writing audit entries (server-side), CSV export, alert-rule configuration.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
