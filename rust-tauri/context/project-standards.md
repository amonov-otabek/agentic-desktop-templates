# Project Standards

Implementation rules for all code. Sibling to the `typescript-electron` template.
Tauri 2 desktop project: React UI + Rust core. Treat as locked.

## Engineering mindset

1. **Think first** — read the feature file and relevant context before writing code.
2. **Scope is sacred** — build what the capability says; nothing more, nothing less.
3. **Every change is verifiable** — if it can't be tested or observed, it isn't done.
4. **Clean over clever** — boring, readable code wins.
5. **One thing at a time** — never mix refactoring with feature work.
6. **Failures are expected** — handle errors as first-class flow (network, commands, auth).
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

## TypeScript (`src/`)

- **File names (HARD):** PascalCase for pages, components, layouts and providers; camelCase for hooks (`useX.ts`) and every other module; lowercase/kebab-case folders; generated and framework-reserved files keep their names — full table in `context/ui-rules.md` → File naming.
- Strict mode (`strict: true`), `noUnusedLocals`, `noUnusedParameters`,
  `verbatimModuleSyntax`, `isolatedModules` all on.
- No `any` — use precise types or `unknown` + narrowing. No `as` to silence errors.
- Use the `@/*` alias (→ `src`) — not deep `../../..` chains.
- Use `import type { … }` for type-only imports (`verbatimModuleSyntax` requires it).
- Explicit return types on exported functions and hooks.
- Validate all external input (command results, event payloads, form input) at the boundary.

## Rust (`src-tauri/`)

- **File names (HARD):** snake_case files and folders; `mod.rs` per folder.
- Edition 2024, stable toolchain pinned in `rust-toolchain.toml`.
- `cargo clippy -- -D warnings` clean; `#![deny(unsafe_code)]` in `lib.rs`. Any `#[allow(...)]`
  carries a comment saying why.
- No `unwrap()` / `expect()` / `panic!` outside `main.rs` and tests — propagate with `?`.
  `run()` in `lib.rs` returns `tauri::Result<()>` (no `.expect(...)` on the builder there);
  `main.rs` handles the error.
- Errors: one `AppError` enum (`thiserror`) with an `ErrorCode`; it implements `Serialize`
  as `{ code, message, fields? }`. Every command returns `Result<T, AppError>`.
- DTOs are `serde` structs with `#[serde(rename_all = "camelCase")]` towards the UI; backend
  DTOs in `http/` follow the backend's field names. Enums for statuses, never stringly-typed.
- Ownership over cloning: borrow (`&str`, `&[T]`) in function signatures; clone `Arc` handles,
  not data.
- Async: commands that do I/O are `async fn`. Never block the runtime — `keyring` calls and
  CPU-heavy work go through `tauri::async_runtime::spawn_blocking`. Never hold a `std::sync`
  lock across an `.await`. The one exception is the token refresh: it is single-flight under a
  `tokio::sync::Mutex` held across the refresh call; a waiter re-checks the access token after
  it gets the lock and skips the refresh when another request already replaced it.
- Commands that take `AppHandle` / `WebviewWindow` are generic over `R: tauri::Runtime`, so
  specs can drive them on the mock runtime.
- Logs go through `tracing` macros with fields — no `println!` / `dbg!`.

## Core / UI separation (Tauri)

- **Core** (`src-tauri/src`) owns the OS, the network, windows, secrets and commands. It is
  the only place `reqwest`, `keyring`, `std::fs` and plugin APIs are used.
- **Commands** (`commands/`) are the single door into the core: thin, typed, each one
  listed in `build.rs` and allowed in `capabilities/main.json`.
- **UI** (`src/`) is an unprivileged web page. It reaches the core only through the typed
  functions in `src/shared/ipc/`.
- Never import `@tauri-apps/api` or a `@tauri-apps/plugin-*` package outside
  `src/shared/ipc/`. Never set `withGlobalTauri: true` or any `dangerous*` config key.

## Secure IPC

- Every capability the UI needs is one named command with one typed function in
  `shared/ipc/<group>.ts`. No generic "run anything" command (no pass-through of URLs,
  paths, shell commands or SQL).
- Adding a command = four places in one change: `commands/<group>.rs`, `invoke_handler` in
  `lib.rs`, `AppManifest::commands` in `build.rs`, `allow-<command-name-with-hyphens>` in
  `capabilities/main.json` (`auth_sign_in` → `allow-auth-sign-in`) — plus the `shared/ipc` function.
- Validate every command argument in the service before acting on it — treat the webview
  as untrusted.
- Prefer commands (request/response). Use a core → UI event only when the core must speak
  first (session expired, a pushed update); event payloads are typed and never carry secrets.
- A plugin is used from the core where possible; grant a plugin permission to the webview
  only when the UI must call the plugin itself, and list each permission by name.

## UI component structure

- **Pages** (`features/<name>/pages`) are route-level: they compose sections, own data
  fetching via query hooks, and handle loading/empty/error/success states.
- **Components** (`features/<name>/components`, `shared/components`) render from props.
  No data fetching, no business logic in leaf components.
- Shared primitives live in `shared/components/ui` (tokens-only); cross-feature
  composites in `shared/components/widgets`.
- No business logic in components — derive/transform in hooks, services, or the
  query/api layer.

## Data fetching

- Server state goes through **TanStack Query** (`features/<name>/queries`):
  `useXxxQuery` / `useXxxMutation` hooks wrapping `features/<name>/api` calls, which call
  the feature's commands through `shared/ipc`.
- The core's HTTP client unwraps the response envelope (`{ success, data }`) and returns a
  typed `AppError` on `{ success: false }`; `shared/ipc` rethrows it as a typed `IpcError`.
  Raw `unknown` never reaches the UI.
- Local/UI state goes through **Zustand** stores or React state — never duplicate
  server state into a Zustand store.
- Handle every async UI state explicitly: loading, empty, error, success.

## Styling

- **Tokens only.** Every color/spacing/radius/font value comes from a token in
  `context/ui-context.md` (Tailwind `@theme` in `styles/globals.css`). No raw hex/px.
- Compose conditional classes with `cn()` (`shared/libs/utils.ts`) — `clsx` +
  `tailwind-merge`. Do not hand-concatenate class strings.
- Icons come from `lucide-react`; do not add another icon set.

## Accessibility

- Semantic HTML first; labels on inputs; visible focus styles; full keyboard reach.
- Text contrast ≥ 4.5:1; respect `prefers-reduced-motion`.
- Interactive controls disabled while their async action runs.

## Errors

- Network/API failures, command failures, and auth expiry are expected flow — handle
  them, surface a user-friendly message, never a stack trace.
- No empty catch blocks and no discarded `Result`; log full context through `tracing` in
  the core; show the user a localized, friendly message keyed off `error.code`.
- Never leak tokens, secrets, or raw error internals into the UI.

## Testing

- **Where tests live (HARD):** UI tests go in `test/`, core tests in `src-tauri/test/` (each with
  `main`, `app`, `setup`, `helpers`; `e2e/` in `test/`), at the path that
  mirrors the source file — see `context/architecture.md` → **Test structure**. Never beside a
  source file, never inside a module/feature folder, no inline `#[cfg(test)]`. `setup` keeps the
  suite self-contained: tests run on a clean checkout with no developer `.env`, no OS keychain
  and no network.
- FEAT-01 wires both runners: Vitest + React Testing Library for the UI (IPC mocked with
  `mockIPC` from `@tauri-apps/api/mocks`) and the `spec` target for the core (`tauri` `test`
  feature), with the fixed root files of each test root. FEAT-08 adds e2e, axe and coverage.
  Note new test dependencies in the build report.
- Core specs never touch the real credential store or the real backend: an in-memory
  `TokenStore` and a local stub server stand in.
- New behavior ships with a happy-path test plus at least one edge/error case;
  pre-existing tests stay green.

## Comments, TODOs, dependencies

- Comments explain *why*, where the code can't. No TODO/FIXME/HACK without a linked bug or feature.
- Prefer existing dependencies; a new one requires developer approval (note it in the build report).
- Before using any third-party library, load its installed skill if present or verify
  against the installed version's docs — APIs drift, training data goes stale.
- pnpm is the JS package manager and Cargo the Rust one (see `context/architecture.md`); do not
  introduce a second JS lockfile. A new crate or Tauri plugin needs developer approval like any
  dependency; a plugin also needs its capability entry.
