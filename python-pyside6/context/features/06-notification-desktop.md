# Feature 06 — Notifications (Desktop)

- Feature ID: FEAT-06
- Status: todo
- Depends on: FEAT-01 (shell), FEAT-02 (auth — guarded main screen)
- App: `python-pyside6`
- Prototype: pending

> Build it with "build FEAT-06"; `/review 06` records what works.

## Goal

Give authenticated users a notifications surface on the `notifications` screen: read the
feed, see the unread count, mark one or all read, manage delivery preferences, and
(optionally) surface new notifications as native OS notifications from a tray icon — all
loaded on worker threads from the backend notification API via the typed client.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The `notifications` screen opens behind the auth gate (unauthenticated → `sign_in`).
- [ ] The feed (`QListView` / `QTableView` over a Qt item model) paginates, supports an
      `unread_only` filter, and shows read/unread state (not by colour alone).
- [ ] The unread-count badge reflects `GET /notifications/unread-count` and updates after
      mark-read / mark-all-read.
- [ ] Mark-read and mark-all-read call their endpoints and reload the feed + unread count.
- [ ] The preferences form loads current prefs and persists via `PUT`; success/error feedback;
      optimistic update reverts on error.
- [ ] If native notifications are scoped: a new unseen notification shows a native OS
      notification through `QSystemTrayIcon.showMessage`; clicking it raises the window on the
      `notifications` screen; it degrades silently when the tray or messages are unsupported.
- [ ] Loading, error, and empty states render.
- [ ] All HTTP flows through `repositories/notification_repository.py` via the service and
      viewmodel; responses typed via `models/notification.py`; no HTTP in views or viewmodels.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only styling, a11y, GUI thread never blocked, lint, typecheck, build, and tests
      pass.

## Contract

### Consumed API

Base `/api/v1/notifications`, envelope `{ success, data, meta? }`; Bearer access token
attached by the client. Native-notification display is a local Qt call, not an HTTP call.

- `GET /notifications?page&limit&unread_only` → paginated `AppNotification[]` with `meta`.
- `GET /notifications/unread-count` → `{ unread }`.
- `GET /notifications/preferences` → `NotificationPreferences`.
- `PUT /notifications/preferences` → `NotificationPreferences`.
- `PATCH /notifications/:id/read` → `AppNotification`.
- `PATCH /notifications/read-all` → `{ updated }`.

### UI / components used

- `features/notification/views/{notification_list,preferences_form}.py`.
- `shared/widgets/*` (card, list / table view styling, toggle / check box, badge, button
  variants, tabs, loading / empty / error placeholders, toast, pager); the main shell;
  `QSystemTrayIcon`; icons from the chosen set.

## Notes

### Scope

- **Notifications screen** (`features/notification/views/notifications_view.py`, screen
  `notifications` in the main shell) — composes the feed + preferences and binds them to
  the viewmodel.
- **Notification list** (`views/notification_list.py`) — paginated feed with an unread-only
  filter; per-item Mark-read and a Mark-all-read action; visual read/unread state.
- **Unread count** — the viewmodel's `unread_changed(int)` signal drives a badge (sidebar
  item / content header) and refreshes after mark-read. Periodic refresh uses a `QTimer` that
  starts a worker — never a blocking loop; the interval is a config value.
- **Preferences form** (`views/preferences_form.py`) — channel/category toggles; loads
  current preferences and persists via PUT (optimistic where safe).
- **Native notifications (optional, if scoped)** — `shared/widgets/tray_notifier.py`
  (`TrayNotifier`, a GUI-thread `QObject` created by the main window — not a service: services
  are plain Python without Qt widgets and run on workers) owns one
  `QSystemTrayIcon` (created on the GUI thread, icon from `resources/icons/`, a small context
  menu: open, quit). The notifications viewmodel emits `notify_requested(title, body)` when an
  unseen notification arrives; the main window connects it to the notifier, which calls
  `showMessage(title, body)`;
  `messageClicked` raises the main window and navigates to `notifications`. Guarded by
  `QSystemTrayIcon.isSystemTrayAvailable()` and `supportsMessages()`; falls back silently.
  The HTTP feed remains the source of truth; native banners are a presentation layer only.
  Whether closing the window keeps the app in the tray is a developer decision (default: no).
- **Viewmodel** (`viewmodels/notifications_viewmodel.py`) — `load_feed(query)`,
  `load_unread_count()`, `load_preferences()`, `update_preferences(prefs)`, `mark_read(id)`,
  `mark_all_read()`; mutations reload the feed + unread count; item model
  `NotificationListModel`.
- **Service / repository / models** — `services/notification_service.py`,
  `repositories/notification_repository.py`, `models/notification.py`
  (`AppNotification`, `NotificationPreferences`, `NotificationListQuery`).
- Loading / error / empty / success states.
- Out of scope: real-time push/socket delivery (not wired in this template), per-notification
  deep links, badge counts on the OS dock/taskbar.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
