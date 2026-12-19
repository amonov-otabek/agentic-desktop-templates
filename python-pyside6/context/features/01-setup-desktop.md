# Feature 01 — Desktop Shell & Scaffold

- Feature ID: FEAT-01
- Status: todo
- Depends on: none
- App: `python-pyside6`
- Prototype: pending

> Build it with "build FEAT-01"; `/review 01` records what works.

## Goal

Finish the application skeleton so feature code can be written: a strictly typed
Python 3.12+ / PySide6 (Qt Widgets) app that starts as a single instance, restores its window,
navigates between named screens behind an auth gate, themes light/dark from
`tokens.py`, talks to the backend through one typed envelope-aware API client on worker
threads, stores the refresh token in the OS credential store, localizes through the Qt
translation system, and packages with PyInstaller.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `uv sync` succeeds on a clean checkout; only one lockfile (`uv.lock`) present;
      `uv run python -m app` opens the main window.
- [ ] `pyproject.toml` holds the ruff, mypy (`strict = true`) and pytest config
      (`python_files = ["*_spec.py"]`, `pythonpath = ["src", "."]`, `qt_api = "pyside6"`,
      `addopts = "-p test.setup"`); imports are absolute from `app`.
- [ ] `core/network/api_client.py` prepends the configured base URL, attaches the in-memory
      bearer token, unwraps `{ success, data, meta? }`, raises typed `ApiError` on failure,
      resolves `204` to `None`, refreshes once on `401` (single-flight) then retries once, sets
      timeouts, and clears auth on refresh failure.
- [ ] `core/worker.py` runs a callable on `QThreadPool` and reports result / error by signal on
      the GUI thread; no view, viewmodel or slot performs blocking I/O.
- [ ] The refresh token is stored through `core/storage/token_store.py` (`keyring`); the access
      token lives only in memory; no token in `QSettings`, files or logs; a missing credential
      store degrades to a session-only sign-in with a visible notice.
- [ ] Translations load for `en/ru/uz` (`QTranslator`, compiled `.qm`), the locale switch
      persists and retranslates open screens, and every visible string resolves through `tr()`.
- [ ] Light/dark/follow-OS theme switches at run time (light default) and persists; all visual
      values come from `theme/tokens.py` through `theme/app.qss` (no hardcoded hex or sizes,
      no inline `setStyleSheet`).
- [ ] The navigator shows the screens in Scope by name in one `QStackedWidget`; the main
      window title follows the current screen's translated title.
- [ ] Guarded screens send unauthenticated users to sign-in; authenticated users are
      kept out of the auth screens.
- [ ] Desktop behaviour: a second launch focuses the running instance; window geometry and
      state are restored; external links open in the OS browser; unhandled exceptions are
      logged and shown as a localized dialog.
- [ ] `uv run pyinstaller packaging/app.spec --noconfirm` produces a runnable one-folder build
      on the current OS with resources (icons, fonts, `.qm`, default config) included.
- [ ] Tokens-only styling, a11y, GUI thread never blocked, lint, typecheck, build, and tests
      pass.

## Contract

### Consumed API

- None directly. This feature defines the **client** of the backend envelope contract
  (`/api/v1`, `{ success, data, meta? }`) consumed by every later feature, and the secure
  token store it relies on. It makes no real endpoint calls itself.

### UI / components used

- Main window (`src/app/app.py`), `core/navigation/*`, `shared/widgets/*` (tokens-only
  widgets: locale switch, theme switch, pager, sidebar navigation, toast, loading / empty /
  error placeholders), `shared/utils/*`, tokens in `src/app/theme/tokens.py`, stylesheet in
  `src/app/theme/app.qss`, icons from the set chosen in `context/design.md` §1.

## Notes

### Scope

- **Stack & tooling** — Python 3.12+, PySide6 (Qt Widgets), `src/` layout with the `app`
  package, uv canonical (`pyproject.toml`, `uv.lock`, no second lockfile), ruff (lint +
  format), `mypy --strict`, pytest + pytest-qt + pytest-cov. Versions: latest stable, pinned
  by the lockfile.
- **Config** (`core/config/settings.py`) — `pydantic-settings`: `APP_API_BASE_URL` (default
  `http://localhost:3000`), `APP_ENV`, request timeouts. Dev reads env / `.env` (gitignored;
  `.env.example` committed); a release reads the bundled defaults in `resources/config/`.
  Invalid config fails fast at start with a readable message. No secrets in config.
- **Bootstrap** (`src/app/main.py`) — creates `QApplication` (organization / application name
  for `QSettings`), sets the Fusion style, installs the exception hook, loads config,
  registers fonts, installs translators, applies the theme, builds the container (settings →
  stores → API client → auth session → navigator), enforces single instance, shows the main
  window. `__main__.py` only calls `main()`.
- **Single instance** — `QLocalServer` / `QLocalSocket`: a second launch sends its arguments to
  the first, which raises its window; the second exits.
- **Worker** (`core/worker.py`) — a `QRunnable` wrapper with a signals object
  (`succeeded(object)`, `failed(object)`, `finished()`); a small helper lets a viewmodel run a
  callable and receive the result in a slot. Results for a destroyed owner are dropped.
- **Secure token storage** (`core/storage/token_store.py`) — `keyring` get / set / delete of the
  **refresh token** under the app's service name. The **access token** lives in
  `core/network/auth_session.py` memory only. `keyring.errors.NoKeyringError` → session-only
  mode with a notice.
- **Preferences** (`core/storage/settings_store.py`) — typed wrapper over `QSettings`: locale,
  theme mode, window geometry / state. Never a secret.
- **Typed API client** (`core/network/api_client.py`) — `get / get_paginated / post / put /
  patch / delete` on one `httpx.Client`; prepends the base URL, attaches the bearer token,
  parses the `{ success, data, meta? }` envelope into pydantic models, and raises a typed
  `ApiError(status, code, message, fields)` on non-2xx / `{ success: false }` / parse failure;
  network failures and timeouts become a typed `NetworkError`. `204` → `None`. Pagination via
  `?page&limit` → `meta`. On `401` it refreshes once (lock-guarded, using the stored refresh
  token) and retries once; a failed refresh clears auth and navigates to sign-in. Defines the
  contract identity (FEAT-02) consumes; makes no real calls itself.
- **Errors** (`core/error/*`) — `AppError` hierarchy, `error_mapper.py` (error code → localized
  message), `excepthook.py`.
- **i18n** (`src/app/i18n`) — `translator.py` loads `resources/i18n/app_<locale>.qm` plus Qt's
  own translations; English is the source language in code, `app_ru.ts` / `app_uz.ts` are
  maintained with `pyside6-lupdate` and compiled with `pyside6-lrelease`. Views retranslate on
  `QEvent.Type.LanguageChange`.
- **Theme / tokens** — `theme/tokens.py`, `theme/app.qss` and `theme/theme.py` from
  `context/ui-context.md`; mode light / dark / follow OS (`styleHints().colorScheme()` and its
  change signal), persisted in settings.
- **Navigation** (`core/navigation/*`) — `routes.py` screen names: auth group (`sign_in`,
  `sign_up`, `forgot_password`, `reset_password`, `two_factor`, `verify_email`) and main group
  (`dashboard`, `messages`, `users`, `notifications`, `audit`, `analytics`, `payments`,
  `settings`); `navigator.py` swaps screens in the `QStackedWidget` and exposes
  `current_changed`; each screen has a translated title.
- **Main window** (`src/app/app.py`) — `QMainWindow`: auth shell (centred form area) and main
  shell (sidebar navigation + content header with user menu + content stack + status bar), a
  "coming soon" placeholder for unbuilt screens, standard menu actions with shortcuts (quit,
  settings, about), window state restore on start and save on close.
- **Auth gate** (`core/navigation/guard.py`) — main-group screens require an authenticated
  session and send others to `sign_in`; authenticated users skip the auth group. The gate is
  UX-only — the backend remains the authz source of truth (`401/403` clears the session).
- **Packaging** — `packaging/app.spec` (one-folder; entry `src/app/__main__.py`; data files
  from `resources/`; app icon per OS); `dist/` and `build/` gitignored;
  `.github/workflows/` runs the checks and a per-OS build matrix. Signing / notarization is not
  configured here — the secrets are developer-provided.
- Out of scope: any auth/business logic, feature data wiring, the full test suite (FEAT-08),
  tray icon and native notifications (FEAT-06), deep-link scheme registration and the update
  path (both decided at `/setup`).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
