# Feature 07 — Messages (Desktop)

- Feature ID: FEAT-07
- Status: todo
- Depends on: FEAT-01 (shell), FEAT-02 (auth — guarded main screen)
- App: `python-pyside6`
- Prototype: pending

> Build it with "build FEAT-07"; `/review 07` records what works.

## Goal

Give authenticated users a messages surface on the `messages` screen: compose a message to a
chosen channel and watch its delivery status in a paginated list — all loaded on worker
threads from the backend message API via the typed client.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The `messages` screen opens behind the auth gate (unauthenticated → `sign_in`).
- [ ] The compose form validates with a pydantic form model, posts to `POST /messages` with
      the chosen channel, reloads the list, and shows success/error feedback; server field
      errors map onto inputs; submit is disabled while the request runs.
- [ ] The message list (`QTableView` + `QAbstractTableModel`) paginates and filters by
      `status` (counts from `meta`) and renders channel + delivery-status badges.
- [ ] Loading, error, and empty states render on the form and list.
- [ ] All HTTP flows through `repositories/message_repository.py` via the service and
      viewmodel; responses typed via `models/message.py`; no HTTP in views or viewmodels.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only styling, a11y, GUI thread never blocked, lint, typecheck, build, and tests
      pass.

## Contract

### Consumed API

Base `/api/v1/messages`, envelope `{ success, data, meta? }`; Bearer access token attached by
the client.

- `GET /messages?page&limit&status` → paginated `Message[]` with `meta`.
- `GET /messages/:id` → `Message`.
- `POST /messages` → `Message` (enqueues `email.jobs` / `sms.jobs` server-side).

### UI / components used

- `features/message/views/{message_compose_form,message_list}.py`.
- `shared/widgets/*` (card, table view styling, text field with error line, multi-line text
  field, combo box, button variants, badge, loading / empty / error placeholders, toast,
  pager); the main shell; icons from the chosen set.

## Notes

### Scope

- **Messages screen** (`features/message/views/messages_view.py`, screen `messages` in the
  main shell) — composes the compose form + message list and binds them to the viewmodel.
- **Compose form** (`views/message_compose_form.py`) — validated by `CreateMessageForm`
  (pydantic, `models/message.py`): channel (`email` | `sms`), recipient, subject/body;
  creating enqueues an async delivery job server-side.
- **Message list** (`views/message_list.py`) — paginated, filterable by `status`; shows
  channel, recipient, and delivery status (queued/sent/failed) badges; a manual Refresh
  action reloads the page.
- **Viewmodel** (`viewmodels/messages_viewmodel.py`) — `load_messages(query)`,
  `load_message(id)` (detail), `create_message(form)` (reloads the list); item model
  `MessageTableModel`.
- **Service / repository / models** — `services/message_service.py`,
  `repositories/message_repository.py`, `models/message.py` (`Message`,
  `CreateMessageDto`, `MessageListQuery`).
- Loading / error / empty / success states; status badges via existing semantic tokens.
- Out of scope: live status streaming, provider/template configuration (server-side),
  threaded conversations.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
