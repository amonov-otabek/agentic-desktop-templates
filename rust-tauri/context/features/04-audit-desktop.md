# Feature 04 — Audit Log & Alerts (Desktop)

- Feature ID: FEAT-04
- Status: todo
- Depends on: FEAT-01 (shell), FEAT-02 (auth — guarded dashboard surface)
- App: `rust-tauri`
- Prototype: pending

> Build it with "build FEAT-04"; `/review 04` records what works.

## Goal

Give authenticated (admin) users an audit surface on `/audit`: browse the paginated audit
log with filters, review security alerts by severity/resolution, and resolve open alerts —
all through TanStack Query against the backend audit API through typed core commands.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `/audit` renders behind the auth guard (unauthenticated → `/sign-in`) and is role-gated
      via `usePermission`.
- [ ] The audit-log table paginates and filters by `userId` / `action` / `entity`.
- [ ] The alert table paginates and filters by `severity` / `resolved`.
- [ ] Resolving an alert calls `audit_alert_resolve` (`PATCH /audit/alerts/:id/resolve`), invalidates the alerts
      query, and surfaces success/error via toast.
- [ ] Loading (skeleton), error, and empty states render on both tables.
- [ ] All data flows through `queries/audit.queries` → `api/audit.api` →
      `shared/ipc/audit.ts`; results typed via `types/audit.types`; no `invoke` or `fetch` in
      components.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only styling, a11y, secure IPC (`shared/ipc` only, every command listed in
      `build.rs` + `capabilities/main.json`, strict CSP, no `dangerous*` key), UI lint +
      typecheck, `cargo fmt --check` + `cargo clippy -- -D warnings`, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1/audit`, envelope `{ success, data, meta? }`; called by the core, which attaches
the Bearer access token.

- `GET /audit?page&limit&userId&action&entity` → paginated `AuditLog[]` with `meta`.
- `GET /audit/alerts?page&limit&severity&resolved` → paginated `SecurityAlert[]`.
- `PATCH /audit/alerts/:id/resolve` → updated `SecurityAlert`.

### Core commands

`commands/audit.rs` → `services/audit.rs` → `http/audit.rs`, typed in `src/shared/ipc/audit.ts`; each
listed in `build.rs` and `capabilities/main.json`.

- `audit_logs_list { page, limit, userId?, action?, entity? }` → `Paginated<AuditLog>`.
- `audit_alerts_list { page, limit, severity?, resolved? }` → `Paginated<SecurityAlert>`.
- `audit_alert_resolve { id }` → `SecurityAlert`.

### UI / components used

- `features/audit/components/{audit-log-table,alert-table}`.
- `shared/components/ui/*` (`table`, `card`, `tabs`, `badge`, `select`, `button`,
  `skeleton`, `empty`, `toaster`); widgets `pager`; `shared/hooks/usePagination`;
  `shared/hooks/usePermission` (gating); `DashboardLayout`; `lucide-react` icons.

## Notes

### Scope

- **Audit page** (`features/audit/pages/audit-page`, route `/audit` under `DashboardLayout`)
  — orchestrates the log table and the alerts panel (e.g. via tabs); owns data fetching.
- **Audit-log table** (`components/audit-log-table`) — paginated log with filters
  (`userId`, `action`, `entity`); columns for actor, action, entity, timestamp.
- **Alert table** (`components/alert-table`) — paginated security alerts with `severity` +
  `resolved` filters and a per-row Resolve action.
- **Queries** (`queries/audit.queries`) — `useAuditLogs`, `useAlerts`, `useResolveAlert`
  (mutation invalidates the alerts list); typed via `types/audit.types` (`AuditLog`,
  `SecurityAlert`, `AuditListQuery`, `AlertListQuery`); fetched via `api/audit.api`
  (→ `shared/ipc/audit.ts`).
- **Core** — `commands/audit.rs`, `services/audit.rs` (validates paging, filters and the
  `severity` enum), `http/audit.rs` (the three endpoints + `serde` DTOs).
- Loading / error / empty states on both tables; resolve gives toast feedback.
- Out of scope: writing audit entries (server-side), CSV export, alert-rule configuration.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
and `src-tauri/test/` (§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
