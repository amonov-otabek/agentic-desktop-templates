# Feature 02 — Identity & Auth (Desktop)

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01 (shell: core HTTP client, token store, typed IPC wrapper, providers, HashRouter, layouts, theme, i18n)
- App: `rust-tauri`
- Prototype: pending

> Build it with "build FEAT-02"; `/review 02` records what works.

## Goal

Make sign-in / sign-up and the full identity surface work end-to-end against the backend
`/api/v1` identity API: access token in core memory + refresh token in the OS credential
store with silent rotation, guarded dashboard routes, email verification, password
reset, 2FA, profile/settings, and a role-gated admin user-management surface.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Sign-up and sign-in work against the live API through `auth_*` commands; access token
      in core memory, refresh token in the OS credential store (`keyring`), and the session
      is rehydrated by `auth_load_session` on startup.
- [ ] Refresh rotation works: expired access → silent refresh in the core; revoked/invalid
      refresh → cleared session + credential store, `auth:session-expired` event, redirect to
      `/sign-in`.
- [ ] On `requires_two_fa`, the pending token is kept in core memory (the UI receives only
      the flag) and `/two-factor` completes auth.
- [ ] Protected dashboard routes redirect unauthenticated users to `/sign-in`; authenticated
      users skip the auth group.
- [ ] Email-link verification, forgot → reset, and change-password flows work.
- [ ] 2FA full cycle: status → setup (QR) → enable (backup codes) → sign-in challenge verify
      → disable.
- [ ] Settings page edits profile, lists + revokes sessions (single + all), and manages 2FA.
- [ ] Admin users page lists (paginated), shows detail, toggles active, assigns a role, and
      deletes — gated by `usePermission`; non-admins cannot reach it.
- [ ] Server field errors (`error.fields`) map onto the right form inputs; assertions branch on
      `error.code`, never message text.
- [ ] All copy + validation errors localized (en/ru/uz); auth state in the Zustand store;
      mutations invalidate query keys; no `invoke` or `fetch` in components; no token ever
      returned to the webview, written to web storage or logged.
- [ ] Tokens-only styling, a11y, secure IPC (`shared/ipc` only, every command listed in
      `build.rs` + `capabilities/main.json`, strict CSP, no `dangerous*` key), UI lint +
      typecheck, `cargo fmt --check` + `cargo clippy -- -D warnings`, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1`, envelope `{ success, data, meta? }`. Branch on `error.code` / `error.fields`.
Called by the core only (`src-tauri/src/http/identity.rs`). Token persistence is local
(`storage/token_store.rs`), not an HTTP endpoint.

- **Auth:** `POST /auth/sign-in` (2FA → `requires_two_fa` + `pending_token`, else `tokens`)
  · `POST /auth/sign-up` · `POST /auth/refresh` (rotate pair) · `POST /auth/logout`.
- **Verify / password:** `POST /auth/verify-email-link` · `POST /auth/forgot-password`
  · `POST /auth/reset-password` · `PATCH /auth/password`.
- **2FA:** `GET /2fa/status` · `POST /2fa/setup` (secret + QR) · `POST /2fa/enable`
  (backup codes) · `POST /2fa/verify` (challenge → tokens) · `DELETE /2fa/disable`.
- **Profile:** `GET /profile/me` · `PATCH /profile/me`.
- **Sessions:** `GET /sessions` · `DELETE /sessions/:id` · `DELETE /sessions`.
- **Admin (role-gated):** `GET /admin/users` (paginated) · `GET /admin/users/:id`
  · `PATCH /admin/users/:id/toggle-active` · `PATCH /admin/users/:id/role` ·
  `DELETE /admin/users/:id` · `GET /admin/roles`.

### Core commands

One command per endpoint above, in `commands/identity.rs` → `services/identity.rs`, typed in
`src/shared/ipc/identity.ts`. No command returns a token.

- **Auth:** `auth_sign_in` → `{ status: "authenticated", user } | { status: "requires_two_fa" }`
  · `auth_sign_up` · `auth_sign_out` · `auth_load_session` → `{ user } | null`
  · `auth_verify_two_factor` → `{ user }`.
- **Verify / password:** `auth_verify_email_link` · `auth_forgot_password`
  · `auth_reset_password` · `auth_change_password`.
- **2FA:** `two_fa_status` · `two_fa_setup` · `two_fa_enable` · `two_fa_disable`.
- **Profile / sessions:** `profile_get` · `profile_update` · `sessions_list`
  · `sessions_revoke` · `sessions_revoke_all`.
- **Admin:** `admin_users_list` · `admin_users_get` · `admin_users_toggle_active`
  · `admin_users_set_role` · `admin_users_delete` · `admin_roles_list`.
- **Event:** `auth:session-expired`.

### UI / components used

- `features/identity/components/*`: `SignInForm`, `SignUpForm`, `TwoFactorForm`,
  `ForgotPasswordForm`, `ResetPasswordForm`, `VerifyEmailView`, `AuthBanner`,
  `ProfileForm`, `PasswordForm`, `TwoFactorCard`, `SessionsTable`, `UsersTable`,
  `RolesTable`.
- `shared/components/ui/*` primitives (Button, Card, Input, Field, Label, Tabs, Table,
  Dialog, AlertDialog, Badge, InputOtp, Pagination, Toaster), `shared/hooks`
  (`usePermission`, `usePagination`, `useToast`), `AuthLayout` / `DashboardLayout`,
  `lucide-react` icons.

## Notes

### Scope

- **Auth pages** (`AuthLayout` group, `features/identity/pages/*`):
  - `SignInPage` — identifier (email/phone) + password, `remember_me`, `trust_device`;
    on `requires_two_fa` route to `/two-factor` (the pending token stays in the core).
  - `SignUpPage` — email/phone + password + names, terms/privacy acceptance.
  - `VerifyEmailPage` — consume an email-link token (`/auth/verify-email-link`); the token
    is pasted or typed (opening the app from the link needs the deep-link plugin — out of scope).
  - `ForgotPasswordPage` — request a reset email.
  - `ResetPasswordPage` — submit token + new password.
  - `TwoFactorPage` — complete the 2FA challenge.
- **Settings page** (`features/identity/pages/SettingsPage`, `/settings` under
  `DashboardLayout`) — profile edit, password change, 2FA setup/enable/disable, active-session
  list + revoke / revoke-all.
- **Admin users page** (`features/identity/pages/UsersPage`, `/users`) — paginated user
  list, detail, toggle-active, role assignment, delete; roles list. Gated by role via
  `shared/hooks/usePermission`.
- **Session / token handling** (core, `services/identity.rs` + `state.rs`) — access token and
  pending-2FA token in `AppState` memory; refresh token persisted via the FEAT-01
  `TokenStore` (`keyring`); `auth_load_session` hydrates on startup by reading the stored
  refresh token, minting an access token and returning the user; silent refresh-rotation
  under a lock so parallel requests refresh once; forced sign-out (clear stored token, emit
  `auth:session-expired`) on a failed refresh only — a `403` is a typed `FORBIDDEN` error and
  never ends the session. If the developer chose "several instances" in FEAT-01 (Single
  instance — TBD), a failed refresh first re-reads the stored refresh token and retries once
  before clearing (another instance may have rotated it). Passwords and codes pass through command
  arguments and are never logged.
- **Client auth state** (`store/authStore.ts`, Zustand) — `user`, `status`, `setUser`,
  `clear`; `status` is `restoring | authenticated | anonymous` and starts as `restoring`;
  `useMe` hydrates the store on load through `auth_load_session` and settles the status; the
  route guards wait for a settled status before any redirect (a cold start with a valid
  session never flashes `/sign-in` and keeps the requested hash route);
  a `shared/ipc/events` listener for `auth:session-expired` clears the store and the query
  cache and routes to `/sign-in`.
- **Validators** (`validators/authValidator.ts`, Zod) — sign-in/up, forgot/reset, 2FA,
  profile, change-password; server field errors (`error.fields`) map onto inputs. The core
  service re-checks required fields and lengths before calling the backend.
- **Queries** (`queries/{auth,settings,admin}Queries.ts`) — `useMe`, `useSignIn`,
  `useSignUp`, `useSignOut`, `useVerifyTwoFactor`, `useForgotPassword`, `useResetPassword`,
  `useVerifyEmail`, profile/password/2FA/session hooks, admin user hooks; mutations
  invalidate the relevant query keys.
- Out of scope: OAuth providers, devices/security center, address book (add as token
  follow-ups only if the backend exposes them — not in the base template).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
and `src-tauri/test/` (§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
