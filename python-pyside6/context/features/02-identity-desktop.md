# Feature 02 — Identity & Auth (Desktop)

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01 (shell: API client, token store, worker, navigator, main window, theme, i18n)
- App: `python-pyside6`
- Prototype: pending

> Build it with "build FEAT-02"; `/review 02` records what works.

## Goal

Make sign-in / sign-up and the full identity surface work end-to-end against the backend
`/api/v1` identity API: access token in memory + refresh token in the OS credential
store with silent rotation, guarded main screens, email verification, password
reset, 2FA, profile/settings, and a role-gated admin user-management surface.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Sign-up and sign-in work against the live API; access token in memory, refresh
      token in the OS credential store (`keyring` through the token store) and rehydrated by
      `load_session()` on startup without blocking the window from showing.
- [ ] Refresh rotation works: expired access → silent refresh via the stored refresh token;
      revoked/invalid refresh → forced sign-out, cleared credential store, back to `sign_in`.
- [ ] On `requires_two_fa`, the pending token is stashed (in memory) and the `two_factor`
      screen completes auth.
- [ ] Guarded main screens send unauthenticated users to `sign_in`; authenticated
      users skip the auth screens.
- [ ] Email-link verification, forgot → reset, and change-password flows work.
- [ ] 2FA full cycle: status → setup (QR) → enable (backup codes) → sign-in challenge verify
      → disable.
- [ ] Settings screen edits profile, lists + revokes sessions (single + all), and manages 2FA.
- [ ] Admin users screen lists (paginated), shows detail, toggles active, assigns a role, and
      deletes — gated by the role check; non-admins cannot reach it.
- [ ] Server field errors (`error.fields`) map onto the right form inputs; assertions branch on
      `error.code`, never message text.
- [ ] All copy + validation errors localized (en/ru/uz); auth state lives in the auth session
      object and reaches views by signal; lists reload after a mutation; no HTTP in views or
      viewmodels; no token ever written to `QSettings`, a file or a log.
- [ ] Tokens-only styling, a11y, GUI thread never blocked, lint, typecheck, build, and tests
      pass.

## Contract

### Consumed API

Base `/api/v1`, envelope `{ success, data, meta? }`. Branch on `error.code` / `error.fields`.
Secure token persistence is local via the token store, not an HTTP endpoint.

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

### UI / components used

- `features/identity/views/*`: `sign_in_form`, `sign_up_form`, `two_factor_form`,
  `forgot_password_form`, `reset_password_form`, `verify_email_panel`, `auth_banner`,
  `profile_form`, `password_form`, `two_factor_card`, `sessions_table`, `users_table`,
  `roles_table`, `user_detail_dialog`.
- `shared/widgets/*` (button variants, card, text field with error line, code input, tabs,
  table view styling, confirm dialog, badge, pager, toast), `core/navigation/guard.py`
  (role check), the auth and main shells of the main window, icons from the chosen set.

## Notes

### Scope

- **Auth screens** (auth shell, `features/identity/views/*_view.py`):
  - `sign_in_view` — identifier (email/phone) + password, `remember_me`, `trust_device`;
    on `requires_two_fa` stash the pending token and navigate to `two_factor`.
  - `sign_up_view` — email/phone + password + names, terms/privacy acceptance.
  - `verify_email_view` — consume an email-link token (`/auth/verify-email-link`), pasted or
    delivered by deep link when the scheme is registered.
  - `forgot_password_view` — request a reset email.
  - `reset_password_view` — submit token + new password.
  - `two_factor_view` — complete the 2FA challenge with the pending token.
- **Settings screen** (`features/identity/views/settings_view.py`, screen `settings` in the
  main shell) — profile edit, password change, 2FA setup/enable/disable, active-session
  list + revoke / revoke-all.
- **Admin users screen** (`features/identity/views/users_view.py`, screen `users`) — paginated
  user list, detail, toggle-active, role assignment, delete; roles list. Gated by role via
  `core/navigation/guard.py`.
- **Session / token handling** (`services/auth_service.py`) — access token in
  memory (`core/network/auth_session.py`); refresh token persisted via the FEAT-01 token store
  (`keyring`); `load_session()` hydrates on startup on a worker by reading the stored refresh
  token and minting an access token; silent refresh-rotation; forced sign-out (clear stored
  token, then `session_expired` → the main window navigates to `sign_in`) only when the refresh
  fails — a `403` is a typed `ApiError` shown in place, never a sign-out; pending-2FA token
  kept in memory only.
- **Client auth state** — the auth session holds `user` and `status` and emits
  `session_changed`; `load_me()` fills it after sign-in and on startup; the auth gate reads
  `is_authenticated`.
- **Models** (`models/*.py`, pydantic v2) — DTOs (`User`, `TokenPair`, `Session`, `Role`,
  `TwoFactorStatus`) and form models (sign-in/up, forgot/reset, 2FA, profile,
  change-password); server field errors (`error.fields`) map onto inputs.
- **2FA QR** — show the QR image the backend returns (`QPixmap.loadFromData`); if the backend
  returns only the `otpauth://` URI, show the secret for manual entry — adding a QR library is
  a developer decision.
- **Viewmodels** (`viewmodels/*_viewmodel.py`) — one per screen / form (`SignInViewModel`,
  `SignUpViewModel`, `TwoFactorViewModel`, `ForgotPasswordViewModel`, `ResetPasswordViewModel`,
  `VerifyEmailViewModel`, `SettingsViewModel`, `UsersViewModel`) plus `UsersTableModel` and
  `SessionsTableModel` (`QAbstractTableModel`); every call runs on a worker and lists reload
  after a mutation.
- **Repositories** (`repositories/{auth,profile,admin}_repository.py`) — the only callers of
  the API client for this feature.
- Out of scope: OAuth providers, devices/security center, address book (add as token
  follow-ups only if the backend exposes them — not in the base template).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
