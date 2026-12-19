# Feature 01 — Desktop Shell & Scaffold

- Feature ID: FEAT-01
- Status: todo
- Depends on: none
- App: `rust-tauri`
- Prototype: pending

> Build it with "build FEAT-01"; `/review 01` records what works.

## Goal

Finish the application skeleton so feature code can be written: a Tauri 2 app whose
strict-TypeScript React UI and Rust core build clean, whose UI boots through a HashRouter
with auth/dashboard layout shells, themes light/dark from `@theme` tokens, reaches the
core only through the typed `src/shared/ipc/` wrapper, whose core talks to the backend
through one envelope-aware `reqwest` client and keeps tokens in the OS credential store,
localizes through i18next, runs under least-privilege capabilities and a strict CSP, and
bundles to `.dmg` / NSIS / AppImage via `tauri build`.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `pnpm install` succeeds with one JS lockfile (`pnpm-lock.yaml`); `src-tauri/Cargo.lock`
      is committed and the toolchain is pinned in `rust-toolchain.toml`.
- [ ] `@/*` alias resolves identically in `vite.config.ts` and `tsconfig.json`;
      `tauri.conf.json` → `build` points at the Vite dev server and `../dist`.
- [ ] The core HTTP client (`src-tauri/src/http/client.rs` + `envelope.rs`) prepends
      `API_BASE_URL`, attaches the in-memory bearer token, unwraps `{ success, data, meta? }`,
      returns a typed `AppError` on failure, maps `204` to `()`, refreshes once on `401` then
      retries, and clears the session on refresh failure.
- [ ] `src/shared/ipc/` is the only importer of `@tauri-apps/api`: `invoke.ts` maps a
      rejected command to a typed `IpcError { code, message, fields? }`, `events.ts` wraps
      `listen`, and each command has one typed function (no `unknown` results).
- [ ] The refresh token is stored through `storage/token_store.rs` (`keyring`, OS credential
      store, off the async runtime); the access token lives only in `AppState` memory; no
      command or event returns a token; nothing token-like in web storage or logs.
- [ ] i18next loads `en/ru/uz`, the locale switch persists, and every visible string resolves
      through `t(...)`.
- [ ] Light/dark theme toggles via the `dark` class (light default); all visual values come
      from `globals.css` `@theme` tokens (no hardcoded hex/px); `AppShell`/`HomePage` are
      tokenized (no raw `neutral-*`).
- [ ] `createHashRouter` mounts the existing `/` plus the auth and dashboard layout groups
      with the routes in Scope; dashboard routes carry `handle.titleKey`.
- [ ] Dashboard routes redirect unauthenticated users to `/sign-in`; authenticated users are
      kept out of the auth group.
- [ ] Providers compose i18n → theme → query → toaster once and mount in `main.tsx`.
- [ ] `pnpm tauri build --no-bundle` compiles the UI to `dist/` and the core in release mode;
      `pnpm tauri build` on each OS produces `.dmg` / NSIS / AppImage.
- [ ] Tokens-only styling, a11y, secure IPC (`shared/ipc` only, every command listed in
      `build.rs` + `capabilities/main.json`, strict CSP, no `dangerous*` key), UI lint +
      typecheck, `cargo fmt --check` + `cargo clippy -- -D warnings`, build, and tests pass.

## Contract

### Consumed API

- None directly. This feature defines the **client** of the backend envelope contract
  (`/api/v1`, `{ success, data, meta? }`) — the core HTTP client every later feature calls —
  and the token store it relies on. It makes no real endpoint calls itself.

### Core commands

- `app_info` → `{ name, version }` (proves the IPC path end to end).
- `open_external { url }` → `()`; rejects anything but an allowlisted `https:` URL.
- Event `auth:session-expired` (core → UI, no payload) — declared here, emitted from FEAT-02.

### UI / components used

- Layout shells (`src/layout/*`), `shared/components/provider/Providers.tsx`,
  `shared/components/ui/*` (tokens-only primitives), `shared/components/widgets/*`
  (locale-switch, theme-toggle, pager, sidebar-nav), `shared/hooks/*`, `shared/libs/utils.ts`,
  `shared/ipc/{invoke,events,errors,app}.ts`, tokens in `src/styles/globals.css`, icons from
  `lucide-react`.

## Notes

### Scope

- **Stack & tooling** — Tauri 2 (`@tauri-apps/cli`, `@tauri-apps/api`), Vite + React
  (StrictMode), strict TS, `@/*` → `src/*` alias in `tsconfig.json` + `vite.config.ts`,
  ESLint flat + Prettier + Husky + lint-staged, pnpm canonical (`pnpm-lock.yaml`, no second
  JS lockfile); Rust stable, edition 2024, `rust-toolchain.toml`, `cargo fmt` + `clippy`.
  Versions per `context/architecture.md` → Stack.
- **Core config** — backend origin from `API_BASE_URL` (compile-time, read once in
  `state.rs`; default `http://localhost:3000`; release builds accept only `https`). The UI
  bundle carries no backend URL and no secret; `.env.local` gitignored, `.env.example` lists
  the variable.
- **Core skeleton** (`src-tauri/src`) — `main.rs` (thin), `lib.rs` (`build_app(builder)`:
  plugins, `AppState`, `invoke_handler`; `run()`), `error.rs` (`AppError` + `ErrorCode`,
  `Serialize` as `{ code, message, fields? }`), `state.rs`, `commands/app.rs`,
  `services/app.rs`, `tracing` initialised at start-up.
- **Core HTTP client** (`http/client.rs`, `http/envelope.rs`) — one `reqwest::Client` with a
  timeout; `get / get_paginated / post / put / patch / delete`; prepends the base URL,
  attaches the in-memory bearer token, unwraps the `{ success, data, meta? }` envelope, and
  returns `AppError` on non-2xx / `{ success:false }` / parse failure. `204` → `()`.
  Pagination via `?page&limit` → `meta`. On `401` it refreshes once (using the stored
  refresh token) and retries; a failed refresh clears the session and emits
  `auth:session-expired`. Defines what identity (FEAT-02) uses; makes no real calls itself.
- **Token store** (`storage/token_store.rs`) — `TokenStore` trait (`get / set / clear`) with
  the `keyring` implementation (service = the app identifier); calls run in
  `spawn_blocking`; a missing or locked credential store is an `AppError`
  (`STORAGE_ERROR`), surfaced to the user — never a silent fallback to a file.
- **Capabilities & CSP** — `build.rs` lists the commands (`AppManifest::commands`);
  `capabilities/main.json` is scoped to the `main` window and holds only
  `core:event:allow-listen`, `core:event:allow-unlisten` and the `allow-<command>` entries;
  `tauri.conf.json` sets the CSP baseline from `context/architecture.md`, one `main` window
  (1200×800), `withGlobalTauri: false`.
- **External links** — `tauri-plugin-opener`, used from the core only (`open_external`
  command, `https:` + host allowlist); the webview gets no opener permission.
- **Typed IPC wrapper** (`src/shared/ipc/`) — `invoke.ts` (`call<T>(command, args)`: the only
  `invoke`, rejects mapped to `IpcError`), `events.ts` (`on(event, handler)` returning the
  unlisten function), `errors.ts`, `app.ts` (`getAppInfo()`, `openExternal(url)`).
- **i18n** (`src/shared/i18n`) — i18next + react-i18next; bundled
  `messages/{en,ru,uz}.json` (no browser detector — desktop reads a persisted locale);
  `routing.ts` locale list; every user-facing string resolves through `t(...)`.
- **Preferences** — locale and theme are non-secret and persist in `localStorage`; nothing
  else is stored there.
- **Theme / tokens + dark mode** — add the `@theme` token block + `.dark` overrides
  from `context/ui-context.md` to `src/styles/globals.css`; dark toggles via the `dark` class on `<html>`; window chrome
  respects OS theme. `AppShell` / `HomePage` use tokens only (no raw `neutral-*`).
- **Router** (`src/app/router.tsx`) — `createHashRouter` with
  `/` → `AppShell` → `HomePage`, plus layout groups: `AuthLayout`
  (`/sign-in`, `/sign-up`, `/forgot-password`, `/reset-password`, `/two-factor`,
  `/verify-email`) and `DashboardLayout` (`/dashboard`, `/messages`, `/users`,
  `/notifications`, `/audit`, `/analytics`, `/payments`, `/settings`). Each dashboard route
  carries a `handle.titleKey`. HashRouter is locked (see the Decisions log).
- **Layout shell** (`src/layout/*`) — `AppShell`,
  `AuthLayout`, `DashboardLayout` (sidebar + header + user nav + content),
  and a `coming-soon` placeholder for unbuilt routes.
- **Route guard** — dashboard routes check `isAuthenticated()` and redirect
  unauthenticated users to `/sign-in`; authenticated users skip the auth group. Guards are
  UX-only — the backend remains the authz source of truth (`401/403` clears the session).
- **Providers** (`src/shared/components/provider/Providers.tsx`)
  — composes in order i18n → theme → TanStack
  Query → toaster; stays mounted in `main.tsx` wrapping `<RouterProvider/>`.
- **Production build & packaging** — `pnpm tauri build` (`vite build` → `dist/`, then the
  release core and the bundles in `src-tauri/target/release/bundle/`); `tauri.conf.json` →
  `bundle` sets identifier, icons and targets (`.dmg` on macOS, NSIS on Windows, AppImage +
  `.deb` on Linux); each OS builds on its own runner;
  `.github/workflows/{ci-checking,cd-release}.yml`. Bundles are unsigned until the developer
  provides signing secrets.
- Out of scope: any auth/business logic, feature data wiring, tests (FEAT-08), updater,
  code signing.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
and `src-tauri/test/` (§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
