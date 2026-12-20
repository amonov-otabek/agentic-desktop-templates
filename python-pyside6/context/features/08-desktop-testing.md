# Feature 08 — Desktop Testing & QA

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-01, FEAT-02, FEAT-03, FEAT-04, FEAT-05, FEAT-06, FEAT-07
- App: `python-pyside6`
- Prototype: not needed (no screens — test suite)

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

Stand up a working test suite for the desktop app: pytest + pytest-qt for viewmodel, view
and widget tests (fake repositories, an `httpx.MockTransport` backend, an in-memory
keyring), unit tests for the typed API client / worker / auth service / token store,
offscreen end-to-end flows that drive the full main window (with canned backend responses),
and automated accessibility assertions — all run through `uv run pytest`.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Test layout matches `context/architecture.md` → Test structure: every spec sits at its mirrored path with the stack suffix; nothing test-related lives under the source root; runner config (globs, setup file, e2e dir, coverage root) points at the test folder.
- [ ] The FEAT-01 runner wiring (pytest, pytest-qt, pytest-cov, `pyproject.toml` config) is
      verified and still matches Test structure; the unit, coverage and e2e commands from `context/architecture.md` →
      Commands run and collect more than zero specs.
- [ ] `test/setup.py` (pytest plugin: fake config, in-memory keyring, temp `QSettings`,
      `httpx.MockTransport`) and `test/helpers.py` (fakes, builders, envelope factories), both
      from FEAT-01, are extended here and used by every spec; the suite passes on a clean checkout with no `.env`.
- [ ] `core/network/api_client.py` is unit-tested (envelope, `ApiError`, 204, `meta`,
      401-refresh single-flight, timeout → `NetworkError`) and the auth service is tested
      against the in-memory keyring (no real credential store).
- [ ] `core/worker.py` is tested: result and error arrive by signal on the GUI thread, and a
      destroyed owner receives nothing.
- [ ] At least one view test and one viewmodel test per feature (identity, analytic, audit,
      payment, notification, message) run against fake repositories.
- [ ] Offscreen e2e drives the full main window and covers: launch + first screen, auth-gate
      redirect, sign-in → dashboard + sign-out, locale/theme persistence — backend mocked.
- [ ] An accessibility sweep runs on at least the main window and the sign-in screen: every
      interactive widget has an accessible name and is reachable by Tab.
- [ ] Coverage is wired via `--cov=app` (threshold target ≥80%; note in the build report whether it is
      enforced or measured only).
- [ ] Tokens-only styling, a11y, GUI thread never blocked, lint, typecheck, build, and tests
      pass.

## Contract

### Consumed API

- None live. View tests use fake repositories / viewmodel state; client and e2e tests answer
  with the `{ success, data, meta? }` envelope from an `httpx.MockTransport`.

### UI / components used

- Test utilities in `test/setup.py` + `test/helpers.py` (fake config, in-memory keyring, fake
  repositories, envelope factories, a synchronous thread-pool wait helper); e2e helpers in
  `test/e2e/helpers.py`; existing feature views, viewmodels and `core/` modules as units
  under test.

## Notes

### Test layout (HARD)

All tests in this feature follow `context/architecture.md` → **Test structure**: `test/` — `main_spec.py`, `app_spec.py`, `setup.py`, `helpers.py`, folders mirroring `src/app/` (`*_spec.py`), `e2e/` (`*_e2e_spec.py`, own `helpers.py` allowed).

### Scope

#### Tooling & config (wired in FEAT-01 — verified and extended here)

FEAT-01 created the runner config and the fixed root files; nothing below is created a second
time. New in this feature: fake repositories, the accessibility helper, the e2e folder and the
breadth specs.

- `pytest`, `pytest-qt`, `pytest-cov` in the dev dependency group (`uv add --dev …`).
- `pyproject.toml` `[tool.pytest.ini_options]`: `testpaths = ["test"]`,
  `python_files = ["*_spec.py"]`, `pythonpath = ["src", "."]`, `qt_api = "pyside6"`,
  `addopts = "-p test.setup"`; coverage source `app`.
- `test/setup.py` — loaded as a pytest plugin. Sets the test config (fake `APP_API_BASE_URL`)
  before `app` is imported, points `QSettings` at a temp folder (`QSettings.setPath`, INI
  format), installs the in-memory keyring backend (`keyring.set_keyring`), provides the
  `httpx.MockTransport` fixture, and defaults `QT_QPA_PLATFORM` to `offscreen` when it is
  unset. No assertions.
- `test/helpers.py` — `InMemoryKeyring` (a `keyring.backend.KeyringBackend`), fake
  repositories, model builders, `envelope_ok(...)` / `envelope_error(...)` response factories,
  `wait_for_workers(qtbot)` (waits until the thread pool is idle — never a sleep), and
  `unnamed_controls(widget)` which returns the interactive widgets without an accessible name.
  No assertions, no fixtures.

#### How to run

The commands in `context/architecture.md` → Commands: unit + widget
(`uv run pytest test --ignore=test/e2e`), coverage (`--cov=app --cov-report=term-missing`),
e2e (`QT_QPA_PLATFORM=offscreen uv run pytest test/e2e`) — alongside the existing
ruff / mypy gate. No extra script layer.

#### Backend & OS mocking

- View tests build the view with a viewmodel wired to fake repositories, drive it with
  `qtbot` (`keyClicks`, `mouseClick`), and assert on visible widget state and on field errors
  from `ApiError.fields` — no live backend.
- `core/network/api_client.py` is unit-tested directly against `httpx.MockTransport`
  (envelope unwrap, typed `ApiError`, 204, pagination `meta`, 401-refresh-then-retry, two
  concurrent 401s → one refresh).
- The auth service is unit-tested with the **in-memory keyring** (set/get/clear
  refresh token; rotation; pending-2FA in memory) — no real credential store.
- Signals are asserted with `qtbot.waitSignal` / `qtbot.assertNotEmitted`; waiting uses
  `qtbot.waitUntil` — never `time.sleep` or `qtbot.wait` with a fixed delay.
- Tray and native notifications are tested through a fake notifier; the real
  `QSystemTrayIcon` is not asserted on (unavailable on the offscreen platform).
- E2E mocks the backend at the transport (`httpx.MockTransport` returning the
  `{ success, data, meta? }` envelope, `test/e2e/helpers.py`).

#### Unit / widget tests (pytest-qt)

- `test/core/network/api_client_spec.py` — envelope unwrap, typed `ApiError`, 204,
  pagination `meta`, 401 → refresh → retry, timeout.
- `test/core/worker_spec.py` — result / error signals, GUI-thread delivery, dropped late result.
- `test/core/storage/token_store_spec.py`, `test/core/storage/settings_store_spec.py`.
- `test/features/identity/services/auth_service_spec.py` — token persist/clear via the
  in-memory keyring, refresh rotation, pending-2FA.
- Form models: `test/features/identity/models/auth_forms_spec.py`,
  `test/features/message/models/message_spec.py`,
  `test/features/payment/models/payment_spec.py`.
- `test/theme/theme_spec.py` — every placeholder in `app.qss` resolves to a token in both modes;
  switching mode changes the application palette and colour scheme, not only the stylesheet.
- One+ representative view and viewmodel per feature domain (identity sign-in/sign-up forms;
  analytic stat cards; audit alert table resolve; payment list refund; notification list
  mark-read; message compose/list) against fake repositories.

#### E2E (pytest-qt, offscreen)

- `test/e2e/launch_e2e_spec.py` — the app boots through the real `bootstrap(qapp, settings=…,
  transport=…, instance_name=…)` (never `main()` — the `QApplication` is pytest-qt's), the main window
  shows the sign-in screen, and the accessibility sweep finds no unnamed controls.
- `test/e2e/auth_gate_e2e_spec.py` — navigating to a guarded screen while unauthenticated
  lands on `sign_in`.
- `test/e2e/auth_flow_e2e_spec.py` — sign-in happy path lands on `dashboard` and stores the
  refresh token in the (in-memory) keyring; sign-out returns to `sign_in` and clears it.
- `test/e2e/preferences_e2e_spec.py` — locale switch persists across a second `bootstrap(...)`
  call; theme switch persists across a second `bootstrap(...)` call (same temp `QSettings`; the
  first window is closed and its single-instance server released before the second call).
- Out of scope: launching the packaged PyInstaller build (checked by hand or in the CI build
  matrix per OS), screen-reader testing with real assistive technology, visual regression.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
