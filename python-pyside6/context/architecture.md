# Architecture Context

HARD CONTRACT: file placement, stack choices, and boundary rules here are
non-negotiable for agents — the gates reject violations. Sibling to the
`typescript-electron` template; keep it locked.

## Stack

| Layer                 | Technology                                              | Role               |
| --------------------- | ------------------------------------------------------- | ------------------ |
| Runtime / language    | Python 3.12+ — full type hints                          | all source         |
| GUI toolkit           | PySide6 (Qt 6) — **Qt Widgets** (not QML)               | windows, dialogs, widgets, OS integration |
| Dependency manager    | `uv` (`pyproject.toml` + `uv.lock`)                     | install, lock, run |
| Presentation          | `views` (QWidget) + `viewmodels` (QObject, typed `Signal`s) | UI and UI state |
| Background work       | `QThreadPool` + `core/worker.py` (`QRunnable` reporting by signal) | keeps the GUI thread free |
| HTTP client           | `httpx` behind `core/network/api_client.py`             | backend calls      |
| Models / validation   | `pydantic` v2                                           | DTOs, form input, envelope parsing |
| Config                | `pydantic-settings`                                     | typed config (env / `.env` in dev, bundled defaults in release) |
| Secret storage        | `keyring` (OS credential store)                         | tokens             |
| Preferences           | `QSettings`                                             | non-secret prefs, window state |
| Offline cache         | SQLite (stdlib `sqlite3`) — only where a feature needs it | local cache      |
| Theming               | `theme/tokens.py` + `theme/app.qss` (Qt Style Sheet rendered from the tokens) | light + dark |
| Charts                | **TBD — decided at `/setup`** (options: Qt Charts `PySide6.QtCharts` — GPLv3 or commercial Qt licence, not LGPL; `pyqtgraph` — MIT; a small `QPainter` chart widget in `shared/widgets/`; recommended: the `QPainter` widget or `pyqtgraph` when the app ships closed-source) | data visualisation |
| i18n                  | Qt translation system — `tr()`, `.ts` → `.qm` (`pyside6-lupdate`, `pyside6-lrelease`) | localization |
| Icons                 | one icon set chosen in `context/design.md` §1, bundled as SVG in `resources/icons/` | iconography |
| Packaging             | PyInstaller (one-folder build per OS, spec file committed) | distributables  |
| Quality               | `ruff` (lint + format), `mypy --strict`                 | lint/format/types  |
| Testing               | `pytest` + `pytest-qt` + `pytest-cov`                   | unit, widget, e2e  |

Versions: latest stable of each, pinned by `uv.lock` at `/setup`. Dependency manager:
**uv** is canonical (`uv.lock`, `uv sync`, `uv run`). Do not introduce `requirements*.txt`,
a second lockfile or another package manager.

> This template has no web technology: no embedded browser, no HTML/JS, no `QtWebEngine`.
> Adding one is a developer decision.

## Commands

| Action | Command |
| --- | --- |
| Install | `uv sync` |
| Run (dev) | `uv run python -m app` |
| Lint | `uv run ruff check .` |
| Format check | `uv run ruff format --check .` |
| Typecheck (native gate) | `uv run mypy src` |
| Tests (unit + widget) | `uv run pytest test --ignore=test/e2e` |
| Coverage | `uv run pytest test --ignore=test/e2e --cov=app --cov-report=term-missing` |
| E2E (offscreen) | `QT_QPA_PLATFORM=offscreen uv run pytest test/e2e` |
| Translations: update sources | `uv run pyside6-lupdate -extensions py src/app -ts src/app/i18n/app_ru.ts src/app/i18n/app_uz.ts`, then `uv run pyside6-lupdate -extensions py -pluralonly src/app -ts src/app/i18n/app_en.ts` (English plural forms) |
| Translations: compile | `uv run pyside6-lrelease src/app/i18n/app_ru.ts -qm resources/i18n/app_ru.qm` (one call per locale: `en`, `ru`, `uz`) |
| Build (package for the current OS) | `uv run pyinstaller packaging/app.spec --noconfirm` |
| Design lint (UI gate 8) | `python3 .claude/skills/feature-build/scripts/design_lint.py` (changed files; `--all` for every UI file) |

Build, `/review` and `/solve` run exactly these — keep them accurate.
`uv run ruff check . && uv run mypy src && uv run pytest test --ignore=test/e2e` is the native
verification gate. The build gate (gate 3) is the PyInstaller command: run it when dependencies,
`resources/`, `packaging/` or the entry point change, and before a release; for any other change
the bootstrap spec (`test/main_spec.py`, the app starts offscreen) is the build proof. PyInstaller
does not cross-compile — each OS is built on that OS (CI matrix). On Windows set the e2e variable
with `$env:QT_QPA_PLATFORM="offscreen"` first.

## Folder structure

Absolute imports rooted at the `app` package (`from app.core...`, `from app.features...`,
`from app.shared...`). No deep `..`-relative chains. `src/` layout: the package is installed
into the environment by `uv sync` — which happens only when `pyproject.toml` has a
`[build-system]` (hatchling, with `[tool.hatch.build.targets.wheel] packages = ["src/app"]`).
Without it `uv run python -m app` fails with "No module named app" while pytest still passes.

```
pyproject.toml                 ← project metadata, dependencies, ruff / mypy / pytest config
uv.lock                        ← the only lockfile
src/app/
├── __main__.py                ← `python -m app` entry: calls main() — nothing else
├── main.py                    ← main(): QApplication + exec; bootstrap(app, …): config, container, single instance, window
├── app.py                     ← main window: theme, navigation, auth gate
├── core/
│   ├── network/               ← api_client.py (httpx), envelope.py, auth_session.py
│   ├── storage/               ← token_store.py (keyring), settings_store.py (QSettings), cache.py (sqlite3, when needed)
│   ├── config/                ← settings.py (pydantic-settings)
│   ├── error/                 ← app_error.py (typed errors), error_mapper.py, excepthook.py
│   ├── navigation/            ← routes.py (screen names), navigator.py, guard.py (auth + role)
│   └── worker.py              ← QRunnable wrapper: result / error by signal
├── theme/                     ← tokens.py, app.qss, theme.py (renders + applies the stylesheet)
├── i18n/                      ← translator.py (loads .qm), app_<locale>.ts sources
├── features/<name>/           ← one package per domain feature (see Feature shape)
└── shared/
    ├── widgets/               ← design-system widgets (tokens-only), reused across features
    └── utils/                 ← small pure helpers (formatting, resource paths)

resources/                     ← icons/ (SVG), fonts/, i18n/ (compiled .qm), config/ (bundled defaults)
packaging/                     ← app.spec (PyInstaller), per-OS assets (icons, Info.plist keys, .desktop, installer notes)
test/                          ← mirrors src/app/ (see Test structure)
.github/workflows/             ← CI: checks + per-OS build matrix
```

### Feature shape (every `features/<name>/`)

```
views/         ← QWidget classes: layout and signal wiring only
viewmodels/    ← QObject classes: typed Signals + plain-Python state; Qt item models (QAbstractTableModel)
services/      ← use cases: orchestrate repositories, map DTOs to models
repositories/  ← HTTP (through the api client) and local storage access
models/        ← pydantic v2 DTOs and form models; frozen dataclasses for view state
```

Every file an agent creates must fit this tree; test files follow
**Test structure** below. New top-level folders require
developer approval first.

## Test structure (HARD)

Every project built from this template uses this exact test layout. Gate 4 fails any change whose test files break any rule below.

```
test/
├── __init__.py                ← every test folder has one (no module-name clashes)
├── main_spec.py               ← bootstrap: QApplication, config, container, single instance
├── app_spec.py                ← main window: theme, navigation, auth gate
├── setup.py                   ← self-contained env + global fixtures (pytest plugin)
├── helpers.py                 ← fixtures data, fakes, builders (no assertions)
├── core/                      ← mirrors src/app/core: network/, storage/, config/, error/, navigation/, worker_spec.py
├── theme/  i18n/              ← mirror src/app/theme, src/app/i18n
├── features/<name>/           ← mirrors the feature: views/, viewmodels/, services/, repositories/, models/
├── shared/                    ← mirrors src/app/shared: widgets/, utils/
└── e2e/                       ← <flow>_e2e_spec.py
```

Source → spec mapping:

```
src/app/main.py                                              → test/main_spec.py
src/app/app.py                                               → test/app_spec.py
src/app/core/network/api_client.py                           → test/core/network/api_client_spec.py
src/app/features/identity/viewmodels/sign_in_viewmodel.py    → test/features/identity/viewmodels/sign_in_viewmodel_spec.py
src/app/shared/widgets/pager.py                              → test/shared/widgets/pager_spec.py
```

1. **One location only.** Every test file lives under `test/` at the project root — never next to a source file, never inside a module/feature folder, never in a second test folder.
2. **Fixed root files — nothing else at the root.** `main_spec.py` covers the bootstrap only, by calling `bootstrap(qapp, settings=…, transport=…, instance_name=…)` with pytest-qt's `qapp` (a process has one `QApplication`, so `main()` itself — which only creates it, calls `bootstrap` and `exec()` — is not called from a spec): config load, container wiring, single-instance handling under a unique instance name, the window it returns. `app_spec.py` covers the main window only: theme applied, navigation, auth gate. `setup.py` makes the suite self-contained: pytest-qt configuration (`qapp` / `qtbot`), a fake config, an in-memory keyring backend, `QSettings` redirected to a temp folder, an `httpx.MockTransport` — no assertions. It is loaded as a pytest plugin (`-p test.setup`), so no `conftest.py` and no developer `.env` file are needed. `helpers.py` holds fixture data, fakes and builders — no assertions, no fixtures. Besides these four (and `__init__.py`), the root holds only mirrored folders and `e2e/`.
3. **Mirror the source tree.** Every other spec sits at the path of the file it tests under `src/app/`: same folder names, same file name, plus the `_spec.py` suffix (`api_client.py` → `api_client_spec.py`; `test_*.py` is not used). `__main__.py` has no spec of its own — it only calls `main()`, which `main_spec.py` covers.
4. **One spec per source file.** Moving or renaming a source file moves or renames its spec in the same change.
5. **No catch-all spec.** Logic shared across the app is tested at the mirrored path of the file that owns it — never in a "global" / "misc" / "utils" spec.
6. **Specs import only source code and the helpers file** — never another spec, never a fixture defined inside another spec.
7. **End-to-end tests** live only in `test/e2e/` (pytest-qt driving the full main window on the offscreen platform, backend replaced by `httpx.MockTransport`), named `<flow>_e2e_spec.py`. Unit/integration specs never go there; the e2e folder may hold one `helpers` file of its own (canned backend responses, window launch helpers).
8. **Runner config follows the folder.** `pyproject.toml` `[tool.pytest.ini_options]` must contain `testpaths = ["test"]`, `python_files = ["*_spec.py"]`, `pythonpath = ["src", "."]`, `qt_api = "pyside6"` and `addopts = "-p test.setup"`. Without `python_files`, pytest silently collects **zero** specs — a green run with 0 tests is a gate failure, not a pass. Inside a spec, test functions still start with `test_` and classes with `Test` (pytest defaults). Unit run: `uv run pytest test --ignore=test/e2e`; e2e: `QT_QPA_PLATFORM=offscreen uv run pytest test/e2e`. Coverage measures `src/app`. If the config disagrees with this section, fix the config in the same change.
9. **Same tree in every template.** The root file names (`main`, `app`, `setup`, `helpers`, `e2e/`) are identical across all stacks, so a developer moving between a TS and a Python project finds the same layout. A change to this rule is applied to every template at once.
10. **Legacy layout is drift, not precedent.** If existing code or a feature spec places tests elsewhere (e.g. a package's own `tests/` folder, `test_*.py` files or a `conftest.py`), new and modified tests still follow this section; moving the old ones is its own change — surface the drift to the developer, never silently mass-move files.

## Boundary rules (HARD)

1. **Layering is one-way:** `views` → `viewmodels` → `services` → `repositories`. Nothing
   imports upwards; a view never imports a service or a repository.
2. **Views are layout and signal wiring only.** A view builds widgets, connects signals to
   its viewmodel and renders the viewmodel's state. No HTTP, no storage, no business rules,
   no data transformation in a widget.
3. **Viewmodels have no widgets.** A viewmodel is a `QObject` that imports `PySide6.QtCore`
   only — never `PySide6.QtWidgets`. State is plain Python (frozen dataclasses), announced by
   typed `Signal`s. It is testable without showing a window.
4. **The GUI thread never blocks.** Every network, disk or CPU-heavy call runs on a worker
   (`QThreadPool` through `core/worker.py`) and reports result / error by signal. No
   `time.sleep`, no synchronous HTTP in a slot, no `QApplication.processEvents()` to fake
   responsiveness, no nested `QEventLoop`.
5. **Widgets are touched only from the GUI thread.** Worker code never reads or writes a
   widget, a `QPixmap` or a Qt item model; it returns plain data, and the connected slot
   (queued to the GUI thread) updates the UI.
6. **One network door.** All backend calls go through `core/network/api_client.py`, called
   from repositories only. No `httpx` import anywhere else.
7. **Typed boundaries.** Responses are parsed into pydantic models at the repository; failures
   become typed `AppError`s. No raw `dict` / `Any` payload reaches a viewmodel or a view.
8. **Tokens-only styling.** Every visual value comes from `theme/tokens.py`, applied through
   `theme/app.qss` once on `QApplication`. Widgets get style through `objectName` / dynamic
   properties — no inline `setStyleSheet("…")`, no `QColor("#…")`, no `Qt.red`-style global
   colours, no raw font sizes outside `theme/`.
9. **Immutability everywhere.** State objects are frozen; a change produces a new object and
   one signal — never mutate a state object in place.
10. **Features are isolated.** A feature does not import another feature's internals;
    shared building blocks live in `core/` and `shared/`.

## Cross-cutting invariants

- **Threading model:** one GUI thread plus the global `QThreadPool`. Worker signals are
  connected to `QObject`s that live on the GUI thread, so slots run there. A viewmodel that is
  destroyed while a worker runs must not be called back — workers are tied to their owner and
  late results are dropped.
- **Navigation** is one `QStackedWidget` driven by `core/navigation/navigator.py` with named
  screens (`routes.py`). Screens that need a session pass `guard.py` first; an unauthenticated
  user lands on sign-in.
- **Single instance:** a second launch hands its arguments (including a deep-link URL) to the
  running instance through `QLocalServer` / `QLocalSocket`, raises its window and exits. The
  server name is per user (`<app-id>-<user name>`); start-up connects first, and if nothing
  answers it calls `QLocalServer.removeServer(name)` (a crash leaves a stale socket file on
  Linux / macOS) and then listens with `QLocalServer.SocketOption.UserAccessOption`. What a
  second launch sends is untrusted input: size-limited, parsed and validated before use.
- **Deep links** use a custom URL scheme. Registration with the OS is per-platform and lives in
  `packaging/` (Windows: registry keys written by the installer; macOS: `CFBundleURLTypes` in
  the bundle's `Info.plist`, delivered as a `QFileOpenEvent`; Linux: a `.desktop` file with
  `MimeType=x-scheme-handler/<scheme>`). A link to a guarded screen passes the auth gate first.
- **External links** open in the OS browser via `QDesktopServices.openUrl` — the app never
  renders web content.
- **Window state** (geometry, state, last screen) is saved to `QSettings` on close and restored
  on start (`saveGeometry` / `restoreGeometry`).
- **Tray and native notifications** use `QSystemTrayIcon`; check
  `QSystemTrayIcon.isSystemTrayAvailable()` / `supportsMessages()` and degrade silently.
- **Secrets:** tokens live in the OS credential store via `keyring` — never in `QSettings`,
  files, SQLite or logs. The access token stays in memory.
- **Config:** `core/config/settings.py` (`pydantic-settings`). Dev reads env / `.env`
  (gitignored; `.env.example` committed); a release reads bundled defaults from
  `resources/config/`. In a frozen build (`getattr(sys, "frozen", False)`) or with
  `APP_ENV=production`, `env_file` is `None`, the base URL comes only from `resources/config/`
  and validation rejects any URL that is not `https://`. In dev `.env` is resolved from the
  project root, never from the current working directory. The API base URL is never
  hardcoded. No secret is ever bundled.
- **Response envelope** the app consumes (from the backend, see
  `context/api-context.md`):
  - success: `{ success: true, data, meta? }`
  - error: `{ success: false, error: { code, message, fields? } }`
- **i18n:** every user-facing string goes through `self.tr()` /
  `QCoreApplication.translate`; `.ts` sources live in `src/app/i18n/`, compiled `.qm` files in
  `resources/i18n/`, loaded by `QTranslator` at start.
- **Resources** are read through one helper (`shared/utils/resources.py`) that resolves paths
  both from a checkout and from the PyInstaller bundle.
- **Unhandled exceptions** are caught by `core/error/excepthook.py` (`sys.excepthook`): logged
  with context, shown as a localized error dialog — never a traceback on screen.
- **Updating is not built into Qt.** How the app updates is a developer decision recorded at
  `/setup` (options: a version check that sends the user to re-download the installer, or a
  platform store). Agents never add an updater library on their own.
- **Build output** lands in `dist/` (and `build/` for work files) — both gitignored. Code
  signing / notarization secrets are developer-provided through CI secrets, never committed.

## Decisions log

Locked decisions agents must not re-litigate.

- **PySide6 over PyQt6** — LGPL licence: the app can ship closed-source without a commercial
  Qt-binding licence. This holds only for the LGPL Qt modules: Qt Charts, Qt Graphs and Qt Data
  Visualization are GPLv3 / commercial, so importing one of them changes the licence terms of
  the whole app — a developer decision (Stack → Charts), never an agent's.
- **Qt Widgets, not QML** — one language, one toolchain, native desktop controls. Moving a
  screen to QML is a developer decision.
- **MVVM with one-way layering** (`views` → `viewmodels` → `services` → `repositories`) —
  widgets stay thin and everything below them is testable without a window.
- **`QThreadPool` + `QRunnable` worker, synchronous `httpx.Client`** — one simple threading
  model; no asyncio event-loop integration with Qt.
- **`keyring` for tokens, `QSettings` for preferences** — secrets in the OS credential store,
  everything non-secret in the platform's native settings store.
- **One global Qt Style Sheet rendered from `tokens.py`** — the single source of truth for
  visual values; the Fusion style as the base so the sheet renders the same on every OS.
- **Qt translation system** (`tr()`, `.ts` / `.qm`) — no second i18n library.
- **Standard Qt API names** — `from __feature__ import snake_case, true_property` is not used,
  so code matches the Qt documentation and the shipped type stubs.
- **uv + ruff + mypy --strict + pytest-qt** — one tool per job; ruff also formats (no black).
- **PyInstaller one-folder builds, per OS** — faster start than one-file, simpler signing; the
  spec file is committed.
- **No built-in auto-update** — see Cross-cutting invariants; decided by the developer at `/setup`.
