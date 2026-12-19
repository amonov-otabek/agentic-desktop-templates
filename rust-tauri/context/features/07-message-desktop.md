# Feature 07 — Messages (Desktop)

- Feature ID: FEAT-07
- Status: todo
- Depends on: FEAT-01 (shell), FEAT-02 (auth — guarded dashboard surface)
- App: `rust-tauri`
- Prototype: pending

> Build it with "build FEAT-07"; `/review 07` records what works.

## Goal

Give authenticated users a messages surface on `/messages`: compose a message to a chosen
channel and watch its delivery status in a paginated list — all through TanStack Query
against the backend message API through typed core commands.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `/messages` renders behind the auth guard (unauthenticated → `/sign-in`).
- [ ] The compose form validates with Zod, calls `message_create` (`POST /messages`) with the
      chosen channel,
      invalidates the list, and shows success/error via toast; server field errors map onto
      inputs.
- [ ] The message list paginates and filters by `status` (counts from `meta`) and renders
      channel + delivery-status badges.
- [ ] Loading, error, and empty states render on the form and list.
- [ ] All data flows through `queries/message.queries` → `api/message.api` →
      `shared/ipc/message.ts`; results typed via `types/message.types`; no `invoke` or `fetch`
      in components.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only styling, a11y, secure IPC (`shared/ipc` only, every command listed in
      `build.rs` + `capabilities/main.json`, strict CSP, no `dangerous*` key), UI lint +
      typecheck, `cargo fmt --check` + `cargo clippy -- -D warnings`, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1/messages`, envelope `{ success, data, meta? }`; called by the core, which
attaches the Bearer access token.

- `GET /messages?page&limit&status` → paginated `Message[]` with `meta`.
- `GET /messages/:id` → `Message`.
- `POST /messages` → `Message` (enqueues `email.jobs` / `sms.jobs` server-side).

### Core commands

`commands/message.rs` → `services/message.rs` → `http/message.rs`, typed in `src/shared/ipc/message.ts`; each
listed in `build.rs` and `capabilities/main.json`.

- `messages_list { page, limit, status? }` → `Paginated<Message>`.
- `message_get { id }` → `Message`.
- `message_create { channel, recipient, subject?, body }` → `Message`.

### UI / components used

- `features/message/components/{message-compose-form,message-list}`.
- `shared/components/ui/*` (`card`, `table`, `input`, `textarea`, `field`, `select`,
  `button`, `badge`, `skeleton`, `empty`, `toaster`); widgets `pager`;
  `shared/hooks/usePagination`; `DashboardLayout`; `lucide-react` icons.

## Notes

### Scope

- **Messages page** (`features/message/pages/messages-page`, route `/messages` under
  `DashboardLayout`) — orchestrates the compose form + message list; owns data fetching.
- **Compose form** (`components/message-compose-form`) — Zod-validated
  (`validators/message.validator`): channel (`email` | `sms`), recipient, subject/body;
  create mutation enqueues an async delivery job server-side.
- **Message list** (`components/message-list`) — paginated, filterable by `status`; shows
  channel, recipient, and delivery status (queued/sent/failed) badges.
- **Queries** (`queries/message.queries`) — `useMessages` (paginated), `useMessage` (detail),
  `useCreateMessage` (invalidates the list). Typed via `types/message.types` (`Message`,
  `CreateMessageDto`, `MessageListQuery`); fetched via `api/message.api`
  (→ `shared/ipc/message.ts`).
- **Core** — `commands/message.rs`, `services/message.rs` (validates the `channel` enum,
  recipient and body length), `http/message.rs`.
- Loading / error / empty / success states; status badges via existing semantic tokens.
- Out of scope: live status streaming, provider/template configuration (server-side),
  threaded conversations.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
and `src-tauri/test/` (§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
