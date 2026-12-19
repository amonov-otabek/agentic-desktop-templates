# Project Standards

Implementation rules for all code. Sibling to the `typescript-electron` template.
Python + PySide6 (Qt Widgets) desktop project. Treat as locked.

## Engineering mindset

1. **Think first** — read the feature file and relevant context before writing code.
2. **Scope is sacred** — build what the capability says; nothing more, nothing less.
3. **Every change is verifiable** — if it can't be tested or observed, it isn't done.
4. **Clean over clever** — boring, readable code wins.
5. **One thing at a time** — never mix refactoring with feature work.
6. **Failures are expected** — handle errors as first-class flow (network, storage, auth).
7. **Fix root causes** — never patch symptoms or wrap broken code.

## Write the smallest complete change

Adapted from Ponytail by DietrichGebert (MIT) — https://github.com/DietrichGebert/ponytail.

Before writing, list every place the change must reach (callers, tests, fixtures, config,
exports). Then take the first option that fully works:

1. Does it need to exist? Skip features, options and flexibility nobody asked for — and name
   what you skipped in one line.
2. Already in this codebase (a helper, component, service, pattern)? Use it the way the
   surrounding code does.
3. The standard library or a platform feature? Use it — unless the project has its own.
4. An installed dependency? Use it. Never add a dependency for a few lines.
5. Otherwise: the minimum code that works — no wrapper, abstraction, config or "for later"
   code nobody asked for. Deleting beats adding.

Be lazy about the solution, never about the change itself. **Never cut:** validation at trust
boundaries, error handling that prevents data loss, security, accessibility, tests for
non-trivial logic, anything the developer asked for.

A known limit taken on purpose gets one comment where it lives:
`shortcut: <the limit>, <when to upgrade>` (e.g. `// shortcut: no rate limit, add before public
launch`). `kit_check.py --debt` lists them all.

## Python

- **File names (HARD):** snake_case modules and packages, PascalCase classes, one main widget
  class per module, named after it (`sign_in_view.py` → `SignInView`) — full table in
  `context/ui-rules.md` → File naming.
- PEP 8 through ruff: ruff config in `pyproject.toml` is the single source of lint truth and
  `ruff format` owns formatting.
- **Type hints everywhere** — every function signature (params + return) is typed.
  `mypy --strict` (`strict = true` in `pyproject.toml`) is a gate; no untyped defs, no implicit `Any`.
- No bare `# type: ignore` to silence errors — fix the type or narrow with `cast` / guards;
  a remaining ignore carries the error code and a why-comment.
- Absolute imports rooted at `app` (`from app.core...`); no deep `..`-relative chains.
- Qt method overrides keep Qt's names (`closeEvent`, `rowCount`, `paintEvent`); the naming
  lint is silenced for those overrides only. Everything the project defines is snake_case.
- Use fully qualified Qt enums (`Qt.AlignmentFlag.AlignLeft`, `QSettings.Format.IniFormat`).
- Validate all external input (API responses, form input, deep-link URLs, CLI arguments) with
  pydantic v2 at the boundary.

## Layers (views → viewmodels → services → repositories)

- **Views** (`features/<name>/views`, `shared/widgets`) are `QWidget` classes: build the
  layout, connect signals, render the viewmodel's state, handle loading / empty / error /
  success. No HTTP, no storage, no business logic, no data transformation.
- **Viewmodels** (`features/<name>/viewmodels`) are `QObject`s: typed `Signal`s, frozen-
  dataclass state, slots for user intents. They import `PySide6.QtCore` only — never
  `PySide6.QtWidgets` — and start background work through `core/worker.py`.
- **Services** (`features/<name>/services`) hold use cases as plain Python: orchestrate
  repositories, apply rules, return models. No Qt widgets, no signals.
- **Repositories** (`features/<name>/repositories`) are the only code that calls the API
  client or local storage. They return pydantic models and raise typed `AppError`s.
- **Models** (`features/<name>/models`) are pydantic v2 DTOs / form models and frozen
  dataclasses — no behaviour beyond validation.
- Dependencies are passed in through constructors from the container built in `main.py` —
  no module-level singletons, no service lookups inside widgets.

## Threading (HARD)

- The GUI thread never blocks: every network, disk or CPU-heavy call runs on a worker
  (`QThreadPool` + `core/worker.py`), which reports result / error by signal.
- No `time.sleep`, no synchronous HTTP in a slot, no `QApplication.processEvents()`, no nested
  `QEventLoop` to wait for a result. Delays use `QTimer`.
- Widgets, pixmaps and Qt item models are touched only from the GUI thread; worker functions
  take and return plain data.
- Connect signals with typed signatures (`Signal(int)`, `Signal(object)`), and decorate slots
  with `@Slot(...)`.
- A widget that owns a viewmodel parents it (`QObject` ownership), so it is destroyed with the
  widget; late worker results for a destroyed owner are dropped, never delivered.

## Data access

- All backend calls go through `core/network/api_client.py` (`httpx`): it adds the bearer
  token, unwraps the response envelope (`{ success, data }`), raises typed errors on
  `{ success: false }`, refreshes once on `401` (single-flight) and retries once, and sets
  timeouts on every request.
- Server data is held as viewmodel state; a view never caches it. Reload after a mutation —
  do not hand-patch lists unless the feature asks for an optimistic update.
- Tables and long lists use Qt model/view (`QAbstractTableModel` / `QAbstractListModel` with a
  `QTableView` / `QListView`), never one widget per row.
- Handle every async UI state explicitly: loading, empty, error, success.

## Styling

- **Tokens only.** Every colour / spacing / radius / font value comes from
  `src/app/theme/tokens.py` (documented in `context/ui-context.md`) and reaches widgets through
  `theme/app.qss`, applied once on `QApplication`.
- Style hooks are `objectName` and dynamic properties
  (`button.setProperty("variant", "primary")`). No inline `setStyleSheet("…")`, no
  `QColor("#…")`, no `Qt.red`-style global colours, no `QFont` with a raw point size, no
  quoted hex strings outside `theme/`.
- Spacing and margins in layouts come from the spacing tokens (`tokens.SPACE_*`), not literals.
- Icons come from the one icon set chosen in `context/design.md` §1 (`resources/icons/`);
  do not add another set.

## Accessibility

- Every interactive widget has an accessible name (`setAccessibleName`, or a `QLabel` buddy);
  icon-only buttons also get a tooltip.
- Full keyboard reach: explicit tab order (`setTabOrder`) where the default is wrong, a
  default button in dialogs, `Esc` closes dialogs, mnemonics / shortcuts on main actions.
- Text contrast ≥ 4.5:1; the focus indicator stays visible in both themes.
- Interactive controls disabled while their async action runs.

## Errors

- Network / API failures, storage failures, and auth expiry are expected flow — handle
  them, surface a user-friendly message, never a traceback.
- No bare `except:` and no silent `except Exception: pass`; log full context through the
  stdlib `logging` logger; show the user a localized, friendly message.
- Never leak tokens, secrets, or raw error internals into the UI or the log file.
- An exception raised inside a slot does not stop the app on its own — `core/error/excepthook.py`
  logs it and shows the error dialog; do not rely on it for expected failures.

## Security

- Tokens only in the OS credential store via `keyring`; never in `QSettings`, files, SQLite,
  the clipboard or logs. Nothing secret is bundled into the build.
- TLS verification stays on; never pass `verify=False` to `httpx`.
- Deep-link URLs and command-line arguments are untrusted input: parse, validate, then act.
- External URLs open in the OS browser (`QDesktopServices.openUrl`) and only for `https` links.
- SQLite access uses parameterized queries only.

## i18n

- All user-facing strings go through `self.tr()` / `QCoreApplication.translate` — no literals
  outside `tr()`. After adding strings run the two translation commands in
  `context/architecture.md` → Commands and commit the `.ts` and `.qm` files.
- Use `%n` plural forms and `QLocale` for numbers, dates and currency — never hand-format.

## Testing

- **Where tests live (HARD):** every test file goes in `test/` (`main_spec.py`, `app_spec.py`, `setup.py`, `helpers.py`, `e2e/`), at the path that
  mirrors its source file — see `context/architecture.md` → **Test structure**. Never beside a
  source file, never inside a module/feature folder. `setup` keeps the suite
  self-contained: tests run on a clean checkout with no developer `.env`.
- pytest + pytest-qt: services, repositories and viewmodels are tested without a window
  (`qtbot.waitSignal` for signals); views are tested with `qtbot.addWidget` and real input
  events; the backend is an `httpx.MockTransport`, the keyring an in-memory backend. E2E
  drives the full main window on the offscreen platform. Target ≥ 80% coverage.
- Tests never sleep: wait with `qtbot.waitSignal` / `qtbot.waitUntil`.
- New behavior ships with a happy-path test plus at least one edge/error case;
  pre-existing tests stay green.

## Comments, TODOs, dependencies

- Comments explain *why*, where the code can't. No TODO/FIXME/HACK without a linked bug or feature.
- Prefer existing dependencies; a new one requires developer approval (note it in the build report).
- Before using any third-party library, load its installed skill if present or verify
  against the installed version's docs — APIs drift, training data goes stale.
- uv is the dependency manager (see `context/architecture.md`); do not introduce a second lockfile.
