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
- [ ] `pyproject.toml` has a `[build-system]` (hatchling, wheel `packages = ["src/app"]`) so
      `uv sync` installs `app`, and holds the ruff, mypy (`strict = true`) and pytest config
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
      store — or one that is locked or fails (any `keyring.errors.KeyringError`) — degrades to a
      session-only sign-in with a visible notice.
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
- [ ] The test runner is wired per `context/architecture.md` → Test structure: pytest,
      pytest-qt and pytest-cov in the dev group; `test/__init__.py`, `test/setup.py`,
      `test/helpers.py`, `test/main_spec.py` and `test/app_spec.py` exist;
      `uv run pytest test --ignore=test/e2e` collects more than zero specs on a clean checkout.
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
  package installed by `uv sync` through `[build-system]` = hatchling with
  `[tool.hatch.build.targets.wheel] packages = ["src/app"]`, uv canonical (`pyproject.toml`, `uv.lock`, no second lockfile), ruff (lint +
  format), `mypy --strict`, pytest + pytest-qt + pytest-cov. Versions: latest stable, pinned
  by the lockfile.
- **Config** (`core/config/settings.py`) — `pydantic-settings`: `APP_API_BASE_URL` (default
  `http://localhost:3000`), `APP_ENV`, request timeouts. Dev reads env / `.env` (gitignored;
  `.env.example` committed); a release reads the bundled defaults in `resources/config/`.
  A frozen / production build ignores `.env` and the process environment for the base URL and
  accepts only `https://`; dev resolves `.env` from the project root, not the working directory
  (a packaged app must not pick up a stray `.env` from the folder it was started in).
  Invalid config fails fast at start with a readable message. No secrets in config.
- **Bootstrap** (`src/app/main.py`) — two functions. `main()` only creates `QApplication`
  (organization / application name for `QSettings`), calls `bootstrap(app)`, shows the window
  and runs `app.exec()`. `bootstrap(app, *, settings=None, transport=None,
  instance_name=None) -> MainWindow` does everything else: sets the Fusion style, installs the
  exception hook, loads config, registers fonts, installs translators, applies the theme,
  builds the container (settings → stores → API client → auth session → navigator), enforces
  single instance and returns the main window. The keyword arguments are the test seam
  (`main_spec.py` and e2e pass a fake config, an `httpx.MockTransport` and a unique instance
  name — pytest-qt already owns the one `QApplication`). `__main__.py` only calls `main()`.
- **Single instance** — `QLocalServer` / `QLocalSocket`: a second launch sends its arguments to
  the first, which raises its window; the second exits. Server name `<app-id>-<user name>`
  (overridable through `bootstrap(instance_name=…)`); connect first, on failure
  `QLocalServer.removeServer(name)` then `listen` (stale socket after a crash), socket option
  `UserAccessOption`; incoming arguments are size-limited and validated as untrusted input.
- **Worker** (`core/worker.py`) — a `QRunnable` wrapper with a signals object
  (`succeeded(object)`, `failed(object)`, `finished()`); a small helper lets a viewmodel run a
  callable and receive the result in a slot. Results for a destroyed owner are dropped.
- **Secure token storage** (`core/storage/token_store.py`) — `keyring` get / set / delete of the
  **refresh token** under the app's service name. The **access token** lives in
  `core/network/auth_session.py` memory only. Any `keyring.errors.KeyringError` on get / set /
  delete (`NoKeyringError`, `KeyringLocked`, `InitError`, `PasswordSetError`, …) → session-only
  mode with a notice; deleting an entry that does not exist is not an error.
- **Preferences** (`core/storage/settings_store.py`) — typed wrapper over `QSettings`: locale,
  theme mode, window geometry / state. Never a secret.
- **Typed API client** (`core/network/api_client.py`) — `get / get_paginated / post / put /
  patch / delete` on one `httpx.Client`; prepends the base URL, attaches the bearer token,
  parses the `{ success, data, meta? }` envelope into pydantic models, and raises a typed
  `ApiError(status, code, message, fields)` on non-2xx / `{ success: false }` / parse failure;
  network failures and timeouts become a typed `NetworkError`. `204` → `None`. Pagination via
  `?page&limit` → `meta`. On `401` it refreshes once (lock-guarded, using the stored refresh
  token) and retries once; a failed refresh clears the tokens and raises `SessionExpiredError`.
  The client runs on worker threads, so it never touches the navigator or a widget:
  `core/network/auth_session.py` is a `QObject` living on the GUI thread, it emits
  `session_expired` (queued), and the main window's slot navigates to `sign_in`. A `403` is an
  `ApiError` with the backend's forbidden code — it never ends the session. Defines the
  contract identity (FEAT-02) consumes; makes no real calls itself.
- **Errors** (`core/error/*`) — `AppError` hierarchy, `error_mapper.py` (error code → localized
  message), `excepthook.py`.
- **i18n** (`src/app/i18n`) — `translator.py` loads `resources/i18n/app_<locale>.qm` plus Qt's
  own translations; English is the source language in code, `app_ru.ts` / `app_uz.ts` are
  maintained with `pyside6-lupdate` and compiled with `pyside6-lrelease`; `app_en.ts` holds
  only the `%n` plural forms (`-pluralonly`) and is compiled and loaded like the others, so
  English shows "1 item" / "2 items". Qt ships no base translation for every locale (none for
  `uz`): a missing `qtbase_<locale>.qm` falls back to English silently. Views retranslate on
  `QEvent.Type.LanguageChange`.
- **Theme / tokens** — `theme/tokens.py`, `theme/app.qss` and `theme/theme.py` from
  `context/ui-context.md`; mode light / dark / follow OS (`styleHints().colorScheme()` and its
  change signal), persisted in settings. `theme.py` sets the colour scheme
  (`styleHints().setColorScheme`) and a token-built `QPalette` before the stylesheet, so
  dialogs, menus and tooltips follow the chosen mode too.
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
  UX-only — the backend remains the authz source of truth: a `401` whose refresh fails ends
  the session; a `403` is shown in place as a "not allowed" error and the session stays.
- **Packaging** — `packaging/app.spec` (one-folder; entry `src/app/__main__.py`; data files
  from `resources/`; app icon per OS); `dist/` and `build/` gitignored;
  **verify at first build:** PyInstaller must resolve `app.*` from the entry inside the
  package — the spec likely needs `pathex=["src"]` (or a tiny top-level launcher script that
  calls `app.main.main()`); record which one worked in `context/memory/patterns.md`;
  `.github/workflows/` runs the checks and a per-OS build matrix. Signing / notarization is not
  configured here — the secrets are developer-provided.
- **Test wiring** — `uv add --dev pytest pytest-qt pytest-cov`; `[tool.pytest.ini_options]` as
  in the capability above (plus `testpaths = ["test"]`). Because `addopts = "-p test.setup"`
  makes every pytest run import `test/setup.py`, that file is created in the same change:
  `test/__init__.py`, `test/setup.py` (fake `APP_API_BASE_URL` set before `app` is imported,
  temp `QSettings`, in-memory keyring via `keyring.set_keyring`, the `httpx.MockTransport`
  fixture, `QT_QPA_PLATFORM` defaulting to `offscreen`), `test/helpers.py` (`InMemoryKeyring`,
  envelope factories, `wait_for_workers`), `test/main_spec.py` and `test/app_spec.py`. From
  here on every capability ships with its spec at the mirrored path.
- Out of scope: any auth/business logic, feature data wiring, the breadth test suite, e2e,
  accessibility sweep and coverage (FEAT-08),
  tray icon and native notifications (FEAT-06), deep-link scheme registration and the update
  path (both decided at `/setup`).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
