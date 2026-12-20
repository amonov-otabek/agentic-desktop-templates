# Architecture Context

HARD CONTRACT: file placement, stack choices, and boundary rules here are
non-negotiable for agents — the gates reject violations. Sibling to the
`typescript-electron` template (same web UI, different shell); keep it locked.

## Stack

| Layer                 | Technology                                              | Role               |
| --------------------- | ------------------------------------------------------- | ------------------ |
| Desktop runtime       | Tauri 2 (system webview + Rust core) — Windows, macOS, Linux | app shell, OS access |
| Core language         | Rust — stable toolchain pinned in `rust-toolchain.toml`, edition 2024 | everything in `src-tauri/` |
| Core runtime          | Tauri's Tokio runtime (`tauri::async_runtime`)          | async commands     |
| Core IPC              | `#[tauri::command]` (thin) → service function; `serde` DTOs | UI ↔ core      |
| Core HTTP             | `reqwest` (rustls TLS)                                  | every backend call |
| Token storage         | `keyring` crate (macOS Keychain, Windows Credential Manager, Linux Secret Service) | refresh token |
| Core errors           | `thiserror` enum `AppError`, serialises to `{ code, message, fields? }` | error flow |
| Core logging          | `tracing` + `tracing-subscriber`                        | structured logs    |
| UI language           | TypeScript ~6.0 — strict                                | everything in `src/` |
| Bundler / dev         | Vite 7 (`@vitejs/plugin-react`), run by the Tauri CLI   | UI build + HMR     |
| UI framework          | React 19 (`react-jsx`, StrictMode)                      | UI                 |
| Routing               | react-router-dom 7 — **HashRouter** (`createHashRouter`) | UI routing        |
| Data fetching         | TanStack Query 5 (`@tanstack/react-query`)              | server-state cache |
| Client state          | Zustand 5                                               | local/UI state     |
| Validation            | Zod                                                     | forms + command results |
| i18n                  | i18next + react-i18next                                 | every user-facing string |
| Styling               | Tailwind CSS v4 (`@tailwindcss/vite`, `@import "tailwindcss"`) | tokens + utilities |
| Class utility         | `clsx` + `tailwind-merge` (`cn` in `shared/libs/utils.ts`) | conditional classes |
| Icons                 | `lucide-react`                                          | iconography        |
| UI primitives         | **TBD — decided at `/setup`** (options: hand-written primitives on native elements such as `<dialog>`; a headless library such as Radix UI / Base UI / React Aria; recommended: the smallest headless library that injects no `<style>` at run time) | dialog, tabs, select, OTP input, toast |
| Charts                | **TBD — decided at `/setup`** (options: a small hand-written SVG chart component; a chart library such as Recharts / visx; recommended: hand-written SVG while charts stay simple time series) | `Chart` primitive (FEAT-03) |
| UI ↔ core bridge      | `@tauri-apps/api` (`invoke`, `listen`) — used only inside `src/shared/ipc/` | typed IPC |
| Plugins               | official `tauri-plugin-*` only, one per need, each with its capability entry | OS features |
| Packaging             | `tauri build` (Tauri bundler, `bundle` in `tauri.conf.json`) | `.dmg` / NSIS / AppImage + `.deb` |
| UI quality            | ESLint 10 + typescript-eslint, Prettier, Husky + lint-staged | lint/format/hooks |
| Core quality          | `cargo fmt`, `cargo clippy -- -D warnings`              | lint/format        |
| Tests                 | Vitest + React Testing Library + `@tauri-apps/api/mocks` (UI); `cargo test` + `tauri::test` (core); WebdriverIO + `tauri-driver` (e2e) | see Test structure |

Versions: the major lines above; exact versions are latest stable, pinned by `pnpm-lock.yaml`
and `src-tauri/Cargo.lock` at `/setup`. Both lockfiles are committed.

Package manager: **pnpm** is canonical for the UI and the Tauri CLI (`@tauri-apps/cli`,
`pnpm-lock.yaml`, `.npmrc`). Do not introduce a second JS lockfile or mix package managers.
The core is one Cargo crate in `src-tauri/`: `src/lib.rs` holds the application (library
`app_lib`, renamed at `/setup`), `src/main.rs` is a thin binary.

> The two TBD rows are developer decisions (Open questions in `context/progress-tracker.md`): no
> agent installs a primitive or chart library before they are answered, and every candidate is
> checked against the production CSP first (a library that injects `<style>` elements at run
> time does not work under `style-src 'self'` — see CSP baseline).
>
> No plugin is installed by default. FEAT-01 adds `tauri-plugin-opener` (external links);
> every other plugin (store, updater, notification, deep-link, single-instance, window-state,
> dialog, …) is added only when a feature needs it — a developer decision, recorded in the
> feature file, with its capability entry in the same change.

## Commands

| Action | Command |
| --- | --- |
| Dev (Vite HMR + core, rebuilds on Rust changes) | `pnpm tauri dev` |
| Build (release binary + installers for the host OS) | `pnpm tauri build` |
| Build check (release binary, no installers — native gate) | `pnpm tauri build --no-bundle` |
| UI typecheck | `pnpm typecheck` (`tsc --noEmit`) |
| UI lint | `pnpm lint` (`eslint .`) |
| UI format check | `pnpm format:check` |
| UI tests | `pnpm test` (`vitest run`) |
| Core format check | `cargo fmt --manifest-path src-tauri/Cargo.toml --check` |
| Core lint | `cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings` |
| Core tests | `cargo test --manifest-path src-tauri/Cargo.toml --test spec` |
| E2E (Linux and Windows only) | `pnpm tauri build --debug --no-bundle`, then `pnpm test:e2e` (`wdio run wdio.conf.ts`) |
| Package one format | `pnpm tauri build --bundles <dmg\|nsis\|appimage\|deb>` (on that OS) |
| Design lint (UI gate 8) | `python3 .claude/skills/feature-build/scripts/design_lint.py` (changed files; `--all` for every UI file) |

The UI and core test rows work from FEAT-01 (it wires both runners and the fixed root test
files); the E2E row works from FEAT-08.

Build, `/review` and `/solve` run exactly these — keep them accurate. `pnpm typecheck && pnpm lint`
then core format check, core lint, and `pnpm tauri build --no-bundle` is the native
verification gate. A change that touches only `src/` skips the cargo rows; a change that
touches only `src-tauri/` skips the UI rows; the build check always runs.

`tauri build` does not cross-compile: each OS is built on its own machine or CI runner.
`tauri.conf.json` → `build` wires the UI: `beforeDevCommand: "pnpm dev:ui"` (`vite`),
`devUrl` (the Vite dev server), `beforeBuildCommand: "pnpm build:ui"` (`vite build`),
`frontendDist: "../dist"`.

## Folder structure

Path alias (UI only, `tsconfig.json` + `vite.config.ts`): `@/*` → `src/*`. The core uses
normal Rust module paths (`crate::…`).

```
src/                          ← web UI (runs in the webview; no OS access of its own)
├── main.tsx                  ← React root: StrictMode → Providers → RouterProvider
├── app/
│   ├── router.tsx            ← createHashRouter route tree
│   └── HomePage.tsx          ← placeholder landing page
├── layout/
│   └── AppShell.tsx          ← <Outlet/> chrome (the desktop frame)
├── features/<name>/          ← one folder per domain feature (see Feature shape)
├── shared/
│   ├── components/
│   │   ├── provider/         ← Providers (i18n → theme → TanStack Query → toaster)
│   │   ├── ui/               ← design-system primitives (tokens-only)
│   │   └── widgets/          ← cross-feature composite components
│   ├── hooks/                ← shared React hooks
│   ├── i18n/                 ← localization (i18next, messages/{en,ru,uz}.json)
│   ├── ipc/                  ← the ONLY caller of `invoke` / `listen`
│   │   ├── invoke.ts         ← typed call(): invoke + error mapping to IpcError
│   │   ├── events.ts         ← typed on(): core → UI events
│   │   ├── errors.ts         ← IpcError { code, message, fields? }
│   │   └── <group>.ts        ← one exported function per core command (identity.ts, …)
│   └── libs/                 ← utils.ts (cn)
└── styles/
    └── globals.css           ← Tailwind v4 entry (@import "tailwindcss"); @theme tokens

src-tauri/                    ← Rust core (privileged: OS, network, secrets)
├── Cargo.toml                ← autotests = false; [[test]] spec (see Test structure)
├── Cargo.lock                ← committed
├── rust-toolchain.toml
├── tauri.conf.json           ← identifier, windows, build, bundle, security.csp
├── build.rs                  ← tauri_build with AppManifest::commands (the command allowlist)
├── capabilities/
│   └── main.json             ← permissions of the `main` window — nothing else
├── icons/                    ← app icons (generated by `pnpm tauri icon`)
├── src/
│   ├── main.rs               ← thin: app_lib::run(), the only place a failure becomes a process exit
│   ├── lib.rs                ← build_app(builder): plugins, state, invoke_handler; run() -> tauri::Result<()>
│   ├── commands/             ← mod.rs + <group>.rs — #[tauri::command] fns, thin
│   ├── services/             ← mod.rs + <group>.rs — logic: validate, orchestrate, map
│   ├── http/                 ← client.rs (reqwest, base URL, bearer, refresh-once),
│   │                           envelope.rs (unwrap), <group>.rs (endpoints + serde DTOs)
│   ├── storage/              ← token_store.rs (TokenStore trait + keyring implementation)
│   ├── error.rs              ← AppError + ErrorCode, impl Serialize
│   └── state.rs              ← AppState (config, http client, session, token store)
└── test/                     ← mirrors src-tauri/src/ (see Test structure)

test/                         ← mirrors src/ (see Test structure)
index.html                    ← UI entry HTML (Vite)
vite.config.ts                ← Vite: React, Tailwind, `@` alias, fixed dev port
vitest.config.ts              ← UI test runner
wdio.conf.ts                  ← e2e runner (WebdriverIO + tauri-driver)
tsconfig.json                 ← UI project (+ tsconfig.node.json for the config files)
.github/workflows/            ← ci-checking.yml, cd-release.yml
```

File names follow `context/ui-rules.md` → File naming: `SignInForm.tsx`, `SignInPage.tsx`,
`queries/authQueries.ts`, `api/analyticsApi.ts`, `types/analyticsTypes.ts`,
`validators/authValidator.ts`, `store/authStore.ts`; shared primitives and widgets are
PascalCase too (`Button.tsx`, `Pager.tsx`).

`<group>` is the feature name in snake_case for Rust (`commands/payment.rs`,
`services/payment.rs`, `http/payment.rs`) and camelCase for the UI (`shared/ipc/payment.ts`).
Build output: UI → `dist/`, core → `src-tauri/target/` (both gitignored).

### Feature shape (every `features/<name>/`)

```
pages/         ← route-level screens; orchestrate sections, own data fetching
components/    ← presentational components for this feature (render only)
queries/       ← TanStack Query hooks (useXxxQuery / useXxxMutation)
api/           ← this feature's data calls: call `shared/ipc/<group>.ts`, parse with validators
types/         ← TS interfaces for this feature's models / DTOs
validators/    ← input/output schemas (form + command result shapes)
store/         ← Zustand stores for this feature's local/UI state (only when the feature needs one)
```

A feature that talks to the backend also owns three core files — `commands/<group>.rs`,
`services/<group>.rs`, `http/<group>.rs` — plus its commands in `build.rs` and
`capabilities/main.json`.

Every file an agent creates must fit this tree; test files follow
**Test structure** below. New top-level folders require
developer approval first.

## Test structure (HARD)

Every project built from this template uses this exact test layout. Gate 4 fails any change whose test files break any rule below.

Two roots, one per language: `test/` for the UI, `src-tauri/test/` for the core.

```
test/                          ← UI (Vitest, jsdom)
├── main.spec.tsx              ← UI entry: src/main.tsx mounts the root once
├── app.spec.tsx               ← UI shell: Providers, router, app-shell
├── setup.ts                   ← self-contained test env (runner setup file)
├── helpers.tsx                ← render-with-providers, fixtures, mocks
├── app/  layout/  features/<name>/  shared/   ← mirror src/
└── e2e/                       ← <flow>.e2e-spec.ts

src-tauri/test/                ← core (cargo test --test spec)
├── main_spec.rs               ← test crate root: declares every module below + lifecycle tests
├── app_spec.rs                ← IPC surface: commands through the mock runtime, error shape
├── setup.rs                   ← self-contained test env (test config, tracing, fakes)
├── helpers.rs                 ← fixtures, mock app builder, backend stubs (no assertions)
├── commands/                  ← mod.rs + <group>_spec.rs
├── services/                  ← mod.rs + <group>_spec.rs
├── http/                      ← mod.rs + client_spec.rs, envelope_spec.rs, <group>_spec.rs
├── storage/                   ← mod.rs + token_store_spec.rs
├── error_spec.rs
└── state_spec.rs
```

`src-tauri/Cargo.toml`:

```toml
[package]
autotests = false

[[test]]
name = "spec"
path = "test/main_spec.rs"

[dev-dependencies]
tauri = { version = "2", features = ["test"] }
```

Source → spec mapping:

```
src/main.tsx                                       → test/main.spec.tsx
src/app/router.tsx                                 → test/app/router.spec.tsx
src/shared/ipc/identity.ts                         → test/shared/ipc/identity.spec.ts
src/features/payment/components/PaymentList.tsx    → test/features/payment/components/PaymentList.spec.tsx
src-tauri/src/main.rs + src-tauri/src/lib.rs       → src-tauri/test/main_spec.rs
src-tauri/src/services/identity.rs                 → src-tauri/test/services/identity_spec.rs
src-tauri/src/storage/token_store.rs               → src-tauri/test/storage/token_store_spec.rs
```

1. **One location only.** Every UI test file lives under `test/` at the project root; every core test lives under `src-tauri/test/`. Never next to a source file, never inside a module/feature folder, never in a third test folder. No `#[cfg(test)] mod tests` inside `src-tauri/src/`, no Cargo-default `src-tauri/tests/` folder.
2. **Fixed root files — nothing else at the root.** UI: `main.spec.tsx` covers the entry only (`src/main.tsx` mounts the root once, inside the providers); `app.spec.tsx` covers the shell only: providers, hash router, `app-shell`; `setup.ts` makes the suite self-contained: `mockIPC` / `mockWindows` / `clearMocks` from `@tauri-apps/api/mocks`, the `crypto` polyfill jsdom needs for them, and DOM matchers; `helpers.tsx` holds render-with-providers (router, query client, i18n, theme), fixtures and IPC mocks — no assertions. Core: `main_spec.rs` is the test crate root (it declares `mod setup; mod helpers; mod app_spec; mod commands; mod services; …`) and holds lifecycle tests only: `build_app()` builds, state is managed, and the command allowlist is consistent — the command names in `build.rs` and the `allow-*` entries of `capabilities/main.json` (both read with `include_str!`, underscores ↔ hyphens) are the same set, and each name answers through `get_ipc_response` with something other than "command not found"; `app_spec.rs` covers the IPC surface only, driving commands through `tauri::test` (`mock_builder`, `get_ipc_response`): success shape, the `{ code, message, fields? }` error shape, rejected input; `setup.rs` makes the suite self-contained: test config (stub backend URL), tracing to the test writer, an in-memory `TokenStore` — no developer `.env`, no real OS keychain, no network; `helpers.rs` holds fixtures, the mock app builder and backend stubs — no assertions. Besides these four, each root holds only mirrored folders (and `e2e/` in `test/`).
3. **Mirror the source tree.** Every other spec sits at the path of the file it tests: same folder names, same file name, plus the `.spec.ts` / `.spec.tsx` suffix in `test/` (`*.test.*` is not used) and the `_spec.rs` suffix in `src-tauri/test/`. Each core test folder has a `mod.rs` that only declares its specs (no tests in `mod.rs`).
4. **One spec per source file.** Moving or renaming a source file moves or renames its spec in the same change.
5. **No catch-all spec.** Logic shared across the app is tested at the mirrored path of the file that owns it — never in a "global" / "misc" / "utils" spec.
6. **Specs import only source code and the helpers file** — never another spec, never a fixture defined inside another spec. Core specs test the public API of the `app_lib` crate and import only that crate plus `crate::helpers` / `crate::setup`; a private function is tested through its public caller — never make something `pub` only for a test without saying so in the build report.
7. **End-to-end tests** live only in `test/e2e/` (WebdriverIO + `tauri-driver`, launching the built app), named `<flow>.e2e-spec.ts`. Unit/integration specs never go there; the e2e folder may hold one `helpers` file of its own (backend stub server, launch fixtures). `tauri-driver` works on **Linux** (`WebKitWebDriver`) and **Windows** (Microsoft Edge Driver) only — there is no WebDriver for macOS WKWebView, so e2e does not run on a Mac. E2E runs in CI on Linux (under `xvfb-run`); on macOS it is reported as "not run", never faked. There is no core e2e target.
8. **Runner config follows the folder.** FEAT-01 wires both runners (the e2e runner comes with FEAT-08): Vitest with the `jsdom` environment, `include: ['test/**/*.spec.{ts,tsx}']`, `setupFiles: ['test/setup.ts']`, exclude `test/e2e/**`, coverage measures `src/`; `wdio.conf.ts` with `specs: ['test/e2e/**/*.e2e-spec.ts']`; only the `spec` target in `src-tauri/Cargo.toml`. Then keep the commands in the table above true. If the config disagrees with this section, fix the config in the same change.
9. **Same tree in every template.** The root file names (`main`, `app`, `setup`, `helpers`, `e2e/`) are identical across all stacks, so a developer moving between a TS and a Python API finds the same layout. Here they exist once per root, with each language's suffix. A change to this rule is applied to every template at once.
10. **Legacy layout is drift, not precedent.** If existing code or a feature spec places tests elsewhere (e.g. a module's own `tests/` folder, `*.test.ts` files, inline `#[cfg(test)]` modules), new and modified tests still follow this section; moving the old ones is its own change — surface the drift to the developer, never silently mass-move files.

## Boundary rules (HARD)

1. **Core and UI are separate worlds.** Code that touches the OS, the network, the file
   system or a secret lives only under `src-tauri/src`. UI code (`src/`) reaches them only
   through core commands. The UI never calls `fetch`, `XMLHttpRequest` or `WebSocket` for
   backend data — the CSP blocks it.
2. **One IPC door.** `invoke` and `listen` are imported only inside `src/shared/ipc/`.
   Components, hooks, queries and stores call the typed functions exported there — one
   function per command, typed arguments and result, errors mapped to `IpcError`. Core → UI
   events go through `shared/ipc/events.ts`. `withGlobalTauri` stays `false`.
3. **Thin commands.** A `#[tauri::command]` function takes typed `serde` arguments and
   `State<AppState>`, calls one service function and returns `Result<T, AppError>`. No
   logic, no HTTP, no storage in `commands/`. Logic lives in `services/`; every backend URL
   lives in `http/`; every secret read/write lives in `storage/`.
4. **Least privilege, listed on purpose.** Every command is named in `build.rs`
   (`AppManifest::commands`) and allowed in `src-tauri/capabilities/main.json` as
   `allow-<command-name-with-hyphens>` — Tauri turns the underscores of the command name into
   hyphens (`auth_sign_in` → `allow-auth-sign-in`). The file is scoped to the `main` window. Every plugin
   permission is listed there one by one — no `*:default` set taken without reading what it
   grants. A second window gets its own capability file. No capability has `remote` URLs.
5. **Locked webview.** A strict `app.security.csp` in `tauri.conf.json`; the main window
   loads only the bundled UI — never a remote page; no config key that starts with
   `dangerous` is ever set; no URL is opened without validation (rule in Cross-cutting
   invariants).
6. **The webview never sees a token.** Access and refresh tokens exist only in the core:
   the access token in `AppState` memory, the refresh token in the OS credential store via
   `keyring`. No command returns one; no event carries one; none is logged.
7. **Pages orchestrate, components render.** A page composes sections and owns data
   fetching (queries); presentational components receive props and render — no inline
   section JSX in pages, no fetching inside leaf components.
8. **Tokens-only styling.** Every visual value comes from a token defined in
   `context/ui-context.md` (Tailwind `@theme`). No hardcoded hex/px/magic spacing.
9. **Typed boundaries.** The core unwraps the backend envelope into `serde` DTOs; the UI
   parses command results into models in `features/<name>/types`; never pass raw
   `unknown`/`any` payloads into the UI, never return `serde_json::Value` from a command.
10. **Immutability everywhere (UI).** Never mutate state objects — return new copies
    (React state, Zustand stores, query data).
11. **Features are isolated.** A feature does not import another feature's internals;
    shared building blocks live in `shared/`. A core service does not call another group's
    `http/` file.
12. **No panics in the core.** No `unwrap()` / `expect()` / `panic!` outside `main.rs` and
    tests; errors propagate with `?` into `AppError`. `run()` in `lib.rs` returns
    `tauri::Result<()>`; `main.rs` is the only place that turns it into a process exit. Shared state is `AppState`
    (`app.manage`) — no global mutable statics.

## Cross-cutting invariants

- **UI routing is hash-based** (`createHashRouter`): the packaged UI is served from Tauri's
  custom protocol, and hash routes resolve the same way in dev, in the bundle and on every OS.
- **External navigation** always goes to the OS browser through one core command
  (`open_external`, `tauri-plugin-opener`): the core accepts only `https:` URLs whose host is
  on its allowlist and rejects everything else. The UI never opens a window or navigates the
  main window to a remote URL.
- **Backend calls are made by the core.** The UI calls a command; the service calls
  `http/`, which attaches the bearer token, refreshes once on `401`, and unwraps the
  envelope. The base URL is compile-time config in `state.rs` (`option_env!("API_BASE_URL")`,
  dev default `http://localhost:3000`). `API_BASE_URL` is an environment variable of the
  **build process** (shell, CI job env, or a gitignored `src-tauri/.cargo/config.toml` `[env]`
  table) — Cargo and `tauri build` do not read `.env*` files. `build.rs` emits
  `cargo:rerun-if-env-changed=API_BASE_URL` and fails a release build when the variable is
  unset or not `https://`; a debug build may use `http://localhost`.
- **Response envelope** the core consumes (from the backend, see
  `context/api-context.md`):
  - success: `{ success: true, data, meta? }`
  - error: `{ success: false, error: { code, message, fields? } }`
- **Command result shape** the UI consumes: a command resolves with typed `data` (lists
  resolve with `{ items, meta }`) or rejects with `{ code, message, fields? }`.
- **CSP baseline** (`tauri.conf.json` → `app.security.csp`): `default-src 'self'`;
  `script-src 'self'`; `style-src 'self'`; `img-src 'self' data:`; `font-src 'self'`;
  `connect-src ipc: http://ipc.localhost`. `devCsp` is the baseline plus what Vite needs in
  dev only: `style-src 'self' 'unsafe-inline'` (Vite injects CSS as `<style>` tags) and the dev
  server in `connect-src` (`ws://localhost:<port> http://localhost:<port>`). In production
  `style-src 'self'` stays, so a UI library that injects `<style>` elements at run time does
  not work. **TBD — decided at `/setup`:** keep `style-src 'self'` and use only primitives /
  charts that need no injected styles (recommended), or allow `'unsafe-inline'` for styles in
  production. Loosening either CSP beyond this is a developer decision.
- **Blocking work stays off the runtime.** `keyring` calls and any CPU-heavy work run in
  `tauri::async_runtime::spawn_blocking`.
- **Signing.** Code-signing certificates and the updater signing key are developer-provided
  secrets, read from CI secrets or the local environment at build time — never committed,
  never written into `tauri.conf.json`.

## Decisions log

Locked decisions agents must not re-litigate.

- **Tauri (web UI + Rust core) over a pure-Rust UI** — for a pure-Rust UI see the
  `rust-dioxus` frontend template, which can also target desktop.
- **Same web UI stack as the `typescript-electron` sibling** — React, Vite, TanStack Query,
  Zustand, Tailwind v4, i18next; only the shell differs, so screens and tokens move between
  the two.
- **Backend HTTP in the core (`reqwest`), not in the webview** — tokens never enter the
  webview, the CSP needs no backend origin, and there is no CORS to configure.
- **Tokens in the OS credential store (`keyring`)** — refresh token at rest in the
  platform store, access token in core memory only; never in web storage or a plain file.
- **Typed `shared/ipc` wrapper is the only `invoke` caller** — one function per command;
  the command surface is readable in one folder and mockable in one place.
- **Commands allowlisted in `build.rs` + per-window capabilities** — a registered command
  that is not listed cannot be called from the webview.
- **HashRouter, not BrowserRouter** — works under the custom protocol on every OS without
  depending on a history fallback.
- **TanStack Query for server state, Zustand for local state** — Query owns the
  cache/refetch lifecycle for backend data (fetched through commands); Zustand holds
  ephemeral UI/app state. Do not duplicate server state into Zustand.
- **Tailwind v4 with `@theme` tokens** — the single source of truth for visual values.
- **E2E on Linux and Windows only** — `tauri-driver` has no macOS support; CI runs e2e on
  Linux.
- **Official Tauri plugins only, added per feature** — each is a developer decision with a
  capability entry; no community plugin without approval.
