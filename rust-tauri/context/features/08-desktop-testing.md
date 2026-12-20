# Feature 08 — Desktop Testing & QA

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-01, FEAT-02, FEAT-03, FEAT-04, FEAT-05, FEAT-06, FEAT-07
- App: `rust-tauri`
- Prototype: not needed (no screens — test suite)

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

Stand up a working test suite for the desktop app: Vitest + React Testing Library for
UI component/unit tests (mocked query hooks and IPC mocked with `mockIPC` from
`@tauri-apps/api/mocks`), `cargo test` specs for the Rust core (HTTP client, auth service,
token store, the command surface on Tauri's mock runtime), WebdriverIO + `tauri-driver` e2e
for critical flows against the built app on Linux and Windows (with a stub backend), and
automated a11y assertions — all wired to pnpm scripts and cargo.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Test layout matches `context/architecture.md` → Test structure: every spec sits at its mirrored path with the stack suffix (`.spec.ts(x)` in `test/`, `_spec.rs` in `src-tauri/test/`); nothing test-related lives under a source root (no inline `#[cfg(test)]`); runner config (globs, setup file, e2e dir, coverage root, the `spec` target) points at the test folders.
- [ ] On top of the FEAT-01 runners (Vitest, the core `spec` target), WebdriverIO,
      `tauri-driver`, axe and `@vitest/coverage-v8` are installed and configured; `test` /
      `test:watch` / `test:coverage` / `test:e2e` scripts run.
- [ ] `renderWithProviders` (i18n + Query + router + mocked IPC) and `test/setup.ts` (both from
      FEAT-01) are used by every component test; every source file with logic has its spec.
- [ ] The core HTTP client is tested against a local stub server (envelope, `AppError`, 204,
      `meta`, 401-refresh-once) and the auth service against an in-memory `TokenStore` (no
      real credential store).
- [ ] The IPC contract is tested on both sides: `src-tauri/test/app_spec.rs` drives commands on
      the mock runtime and asserts the `{ code, message, fields? }` error shape;
      `test/shared/ipc/*.spec.ts` assert each wrapper sends the expected command name + args
      and maps rejections to `IpcError`; `main_spec.rs` reads the command names from `build.rs` and the
      `allow-*` entries of `capabilities/main.json` (`include_str!`), asserts both sets are equal
      (underscores ↔ hyphens) and that each name answers through `get_ipc_response` with
      something other than "command not found".
- [ ] At least one component test per feature (identity, analytic, audit, payment,
      notification, message) runs against mocked hooks/IPC.
- [ ] WebdriverIO + `tauri-driver` launches the built app on Linux (CI) and covers: launch +
      mount, route-guard redirect, sign-in → dashboard + sign-out, locale/theme persistence —
      backend stubbed. Not run on macOS (no WebDriver for WKWebView) — the report says so.
- [ ] Axe runs on at least the main screen (no serious/critical violations).
- [ ] Coverage is wired via `test:coverage` for `src/` (threshold target ≥80%; note in the build report whether it is
      enforced or measured only); core coverage is not measured unless the developer adds a tool.
- [ ] Tokens-only styling, a11y, secure IPC (`shared/ipc` only, every command listed in
      `build.rs` + `capabilities/main.json`, strict CSP, no `dangerous*` key), UI lint +
      typecheck, `cargo fmt --check` + `cargo clippy -- -D warnings`, build, and tests pass.

## Contract

### Consumed API

- None live. Component tests mock query hooks and IPC (`mockIPC`); core specs and e2e answer
  with the `{ success, data, meta? }` envelope from a local stub server.

### UI / components used

- Test utilities in `test/setup.ts` + `test/helpers.tsx` (`renderWithProviders` wrapping i18n / Query / router /
  mocked IPC); core utilities in `src-tauri/test/setup.rs` + `helpers.rs`; e2e helpers in
  `test/e2e/helpers.ts`; existing feature components/pages, the `shared/ipc` wrappers and the
  core modules as units under test.

## Notes

### Test layout (HARD)

All tests in this feature follow `context/architecture.md` → **Test structure**: `test/` — `main.spec.tsx`, `app.spec.tsx`, `setup.ts`, `helpers.tsx`, folders mirroring `src/` (`*.spec.ts(x)`), `e2e/` (`*.e2e-spec.ts`, own `helpers.ts` allowed); `src-tauri/test/` — `main_spec.rs` (crate root), `app_spec.rs`, `setup.rs`, `helpers.rs`, folders mirroring `src-tauri/src/` (`*_spec.rs`, a `mod.rs` per folder).

### Scope

#### Tooling & config to install

FEAT-01 already wired Vitest, the core `spec` target and the fixed root files of both test
roots (`setup`, `helpers`, `main`, `app`). The items below that exist are verified and extended
here — not created a second time; new in this feature: coverage, WebdriverIO + `tauri-driver`,
axe and the e2e folder.

- `vitest` (`jsdom` env) + `@vitest/coverage-v8`.
- `@testing-library/react`, `@testing-library/user-event`, `@testing-library/jest-dom`.
- `@wdio/cli` with the local runner, the Mocha framework and the spec reporter (exact
  packages per the WebdriverIO version installed) + `tauri-driver`
  (`cargo install tauri-driver --locked`) + the native driver: `WebKitWebDriver` on Linux
  (the distro's `webkit2gtk-driver` package), Microsoft Edge Driver matching the installed
  WebView2 on Windows; an axe integration for WebdriverIO for a11y.
- `vitest.config.ts` (`include: test/**/*.spec.{ts,tsx}`, exclude `test/e2e/**`,
  `setupFiles: test/setup.ts`, coverage over `src/`); `wdio.conf.ts` (starts `tauri-driver`
  before the session and stops it after; `tauri:options.application` points at the debug
  binary in `src-tauri/target/debug/` built by `pnpm tauri build --debug --no-bundle`).
- `src-tauri/Cargo.toml` — `autotests = false`, `[[test]] name = "spec" path = "test/main_spec.rs"`,
  dev-dependencies: `tauri` with the `test` feature, `tokio` (test macros), and one HTTP stub
  crate (`wiremock` recommended — a new dev-dependency, so a developer decision).
- `test/setup.ts` — registers `@testing-library/jest-dom`, clears storage and calls
  `clearMocks()` between tests, polyfills `matchMedia` and `crypto.getRandomValues` (jsdom),
  and installs a default `mockIPC` handler that fails on any command a test did not mock —
  so UI components run under jsdom without a core.
- `test/helpers.tsx` — `renderWithProviders` mounting components with i18n, React Query
  (fresh client, retries off), an in-memory `MemoryRouter`; `mockCommands({ … })` built on
  `mockIPC`; fixtures.
- `src-tauri/test/setup.rs` — test config (stub base URL), tracing to the test writer, the
  in-memory `TokenStore`. `src-tauri/test/helpers.rs` — `mock_app()` built from `build_app`
  on `tauri::test::mock_builder()`, stub-server builders, envelope fixtures.

#### Scripts (`package.json`)

`test` (Vitest run), `test:watch`, `test:coverage`, `test:e2e` (`wdio run wdio.conf.ts`) —
added alongside the existing `typecheck` / `lint` / build gate. Core:
`cargo test --manifest-path src-tauri/Cargo.toml --test spec`.

#### API & IPC mocking

- Component tests mock the feature query hooks (`vi.mock("@/features/<name>/queries/<name>Queries")`) and the
  toast hook, asserting on rendered data and on `IpcError.fields` without a core or backend.
- `shared/ipc` wrappers are unit-tested with `mockIPC` (command name, argument shape,
  rejection → typed `IpcError`); `events.ts` with `mockIPC(..., { shouldMockEvents: true })`.
- The core HTTP client is tested against the stub server (envelope unwrap, typed
  `AppError`, 204, pagination `meta`, 401-refresh-then-retry, failed refresh clears the
  session).
- The auth service is tested with the **in-memory `TokenStore`** (set/get/clear refresh
  token; rotation; pending-2FA in memory) — no real credential store. The `keyring`
  implementation itself is covered only by its trait contract; it is not exercised in CI
  (headless Linux has no Secret Service).
- The command surface is tested on the mock runtime (`tauri::test::get_ipc_response`):
  success payloads serialise in camelCase, failures as `{ code, message, fields? }`, and no
  payload contains a token.
- E2E stubs the backend with a local HTTP server started in `test/e2e/helpers.ts` (the app
  under test is built with `API_BASE_URL` pointing at it) returning the
  `{ success, data, meta? }` envelope.

#### Unit / component tests (Vitest)

- `shared/ipc/invoke.spec.ts`, `shared/ipc/events.spec.ts`, `shared/ipc/identity.spec.ts` —
  wrapper contract.
- Zod validators: `identity/validators/authValidator.spec.ts`,
  `message/validators/messageValidator.spec.ts`,
  `payment/validators/paymentValidator.spec.ts`.
- One+ representative component per feature domain (identity sign-in/sign-up forms; analytic
  StatCards; audit AlertTable resolve; payment PaymentList refund; notification list
  mark-read; message compose/list) against mocked hooks/IPC.

#### Core specs (cargo)

- `http/client_spec.rs`, `http/envelope_spec.rs` — envelope unwrap, typed `AppError`, 204,
  pagination `meta`, 401 → refresh → retry.
- `services/identity_spec.rs` — token persist/clear via the in-memory store, refresh
  rotation, pending-2FA, session-expired event.
- `storage/token_store_spec.rs` — the `TokenStore` contract.
- `error_spec.rs` — `AppError` serialises to `{ code, message, fields? }`.
- `services/app_spec.rs` — `open_external` rejects non-`https` and non-allowlisted URLs.
- `app_spec.rs` — command surface; `main_spec.rs` — lifecycle + command allowlist.

#### E2E (WebdriverIO + tauri-driver, Linux / Windows)

- `test/e2e/launch.e2e-spec.ts` — the app launches, the main window appears, and the UI mounts
  (HashRouter `#/`) + axe (no serious/critical violations).
- `test/e2e/route-guard.e2e-spec.ts` — unauthenticated navigation to a dashboard route redirects to
  `/sign-in` (hash route).
- `test/e2e/auth-flow.e2e-spec.ts` — sign-in happy path lands on `/dashboard`; sign-out returns to
  `/sign-in`. Backend stubbed. The CI job provides a Secret Service (e.g. `gnome-keyring`
  under `dbus-run-session`) so the real token store works.
- `test/e2e/preferences.e2e-spec.ts` — locale switch persists across relaunch; theme toggle persists
  across relaunch.
- CI: the e2e job runs on Linux under `xvfb-run`; macOS is skipped with a stated reason.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
and `src-tauri/test/` (§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
