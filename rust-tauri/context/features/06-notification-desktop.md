# Feature 06 — Notifications (Desktop)

- Feature ID: FEAT-06
- Status: todo
- Depends on: FEAT-01 (shell), FEAT-02 (auth — guarded dashboard surface)
- App: `rust-tauri`
- Prototype: pending

> Build it with "build FEAT-06"; `/review 06` records what works.

## Goal

Give authenticated users a notifications surface on `/notifications`: read the feed, see the
unread count, mark one or all read, manage delivery preferences, and (optionally) surface
new notifications as native OS notifications — all through TanStack Query against the backend
notification API through typed core commands.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `/notifications` renders behind the auth guard (unauthenticated → `/sign-in`).
- [ ] The feed paginates, supports an `unread_only` filter, and shows read/unread state.
- [ ] The unread-count badge reflects `GET /notifications/unread-count` and updates after
      mark-read / mark-all-read.
- [ ] Mark-read and mark-all-read call their endpoints and invalidate the feed + unread count.
- [ ] The preferences form loads current prefs and persists via `PUT`; success/error toast;
      optimistic update reverts on error.
- [ ] If native notifications are scoped: a new unseen notification triggers a native OS
      notification via the typed `notification_show` command (`tauri-plugin-notification`,
      payload validated in the core); it degrades gracefully when permission is denied or the
      OS has no notification service; the UI never imports the plugin package.
- [ ] Loading, error, and empty states render.
- [ ] All data flows through `queries/notification.queries` → `api/notification.api` →
      `shared/ipc/notification.ts`; results typed via `types/notification.types`; no `invoke`
      or `fetch` in components.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only styling, a11y, secure IPC (`shared/ipc` only, every command listed in
      `build.rs` + `capabilities/main.json`, strict CSP, no `dangerous*` key), UI lint +
      typecheck, `cargo fmt --check` + `cargo clippy -- -D warnings`, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1/notifications`, envelope `{ success, data, meta? }`; called by the core, which
attaches the Bearer access token. Native-notification display is a local command, not an
HTTP call.

- `GET /notifications?page&limit&unread_only` → paginated `AppNotification[]` with `meta`.
- `GET /notifications/unread-count` → `{ unread }`.
- `GET /notifications/preferences` → `NotificationPreferences`.
- `PUT /notifications/preferences` → `NotificationPreferences`.
- `PATCH /notifications/:id/read` → `AppNotification`.
- `PATCH /notifications/read-all` → `{ updated }`.

### Core commands

`commands/notification.rs` → `services/notification.rs` → `http/notification.rs`, typed in `src/shared/ipc/notification.ts`; each
listed in `build.rs` and `capabilities/main.json`.

- `notifications_list { page, limit, unreadOnly? }` → `Paginated<AppNotification>`.
- `notifications_unread_count` → `{ unread }`.
- `notification_preferences_get` → `NotificationPreferences`.
- `notification_preferences_update { … }` → `NotificationPreferences`.
- `notification_mark_read { id }` → `AppNotification`.
- `notifications_mark_all_read` → `{ updated }`.
- `notification_show { title, body }` → `()` (only if native notifications are scoped).

### UI / components used

- `features/notification/components/{notification-list,preferences-form}`.
- `shared/components/ui/*` (`card`, `table`/`item`, `switch`, `checkbox`, `badge`, `button`,
  `tabs`, `skeleton`, `empty`, `toaster`); widgets `pager`; `shared/hooks/usePagination`;
  `DashboardLayout`; `lucide-react` icons.

## Notes

### Scope

- **Notifications page** (`features/notification/pages/notifications-page`, route
  `/notifications` under `DashboardLayout`) — orchestrates the feed + preferences; owns
  data fetching.
- **Notification list** (`components/notification-list`) — paginated feed with an unread-only
  filter; per-item Mark-read and a Mark-all-read action; visual read/unread state.
- **Unread count** — `useUnreadCount` drives a badge (dashboard header / user nav) and
  refreshes after mark-read.
- **Preferences form** (`components/preferences-form`) — channel/category toggles; loads
  current preferences and persists via PUT (optimistic where safe).
- **Native notifications (optional, if scoped)** — adding `tauri-plugin-notification` is a
  developer decision recorded in this file. When an unseen notification arrives, the UI
  calls `showNotification({ title, body })` in `shared/ipc/notification.ts` → the
  `notification_show` command, which validates the payload (length limits, plain text) and
  shows it from the core through the plugin's `NotificationExt` builder. The plugin is
  registered in `lib.rs` and used from the core only, so the webview gets no
  `notification:*` permission; the core checks the plugin's permission state before
  showing. Falls back silently when denied or unsupported. The HTTP feed remains the source of
  truth; native banners are a presentation layer only.
- **Queries** (`queries/notification.queries`) — `useNotifications`, `useUnreadCount`,
  `usePreferences`, `useUpdatePreferences`, `useMarkRead`, `useMarkAllRead`; mutations
  invalidate the feed + unread count. Typed via `types/notification.types`
  (`AppNotification`, `NotificationPreferences`, `NotificationListQuery`); fetched via
  `api/notification.api` (→ `shared/ipc/notification.ts`).
- **Core** — `commands/notification.rs`, `services/notification.rs`, `http/notification.rs`.
- Loading / error / empty / success states.
- Out of scope: real-time push/socket delivery (not wired in this template), per-notification
  deep links, click-to-focus on a native banner, badge counts on the OS dock/taskbar.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
and `src-tauri/test/` (§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
