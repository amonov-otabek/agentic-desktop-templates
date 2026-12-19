# Project Overview

A concise, high-level summary of this project. Every agent reads this before any
feature work. Sibling to the `typescript-electron` template — a cross-platform
desktop client that consumes the backend monolith API.

## What we are building

A production-grade **Tauri 2 desktop application**: a **React + Vite + Tailwind** UI in
the system webview and a **Rust core** that owns the OS, the network and secrets. A single
packaged app that runs on macOS, Windows, and Linux, talks to the shared backend HTTP API
over the network, and presents the same domain modules (identity, message, audit,
notification, payment, analytic) as the web and mobile clients — through a native desktop
shell with a locked-down webview.

## Goals

1. Ship a hardened desktop shell first: least-privilege capabilities, a strict CSP, a typed
   IPC wrapper (`src/shared/ipc/`), backend HTTP and tokens kept in the Rust core, routing,
   data-fetching, and a tokens-driven design system — production-grade from the first commit.
2. Build feature areas (identity, message, …) one at a time against the backend API,
   keeping each feature isolated under `src/features/<name>` (UI) and its
   `commands/` · `services/` · `http/` files (core) so they can be developed, tested, and
   reasoned about independently while shipping as one app.

## Platforms

| Surface | Tech | Who uses it |
| --- | --- | --- |
| macOS | Tauri 2 (WKWebView) → `.app` / `.dmg` | desktop end users |
| Windows | Tauri 2 (WebView2) → NSIS installer | desktop end users |
| Linux | Tauri 2 (WebKitGTK) → AppImage / `.deb` | desktop end users |
| Backend API | consumed over HTTPS (`/api/v1`) | the app, via the Rust core's HTTP client |

## Core flows

1. A user opens the app; the Rust core starts, creates the `main` window from
   `tauri.conf.json` and loads the bundled UI (the Vite dev server in dev, the built
   `dist/` over Tauri's custom protocol in a packaged app).
2. The UI collects credentials and calls an auth command; the core authenticates against
   the backend (email/phone + password, OAuth, or 2FA), receives a JWT access + refresh
   token pair, keeps the access token in memory and the refresh token in the OS credential
   store, and returns only the user and the session status.
3. Authenticated views fetch data through typed commands (TanStack Query →
   `features/<name>/api` → `shared/ipc`); the core calls the backend, unwraps the response
   envelope (`{ success, data, meta? }`) and returns typed models.
4. App-specific OS capabilities (window controls, native dialogs, file access,
   notifications) are reached only through commands and official plugins listed in
   `src-tauri/capabilities/` — never by widening what the webview may do.

## Roles

| Role | Description |
| --- | --- |
| user | standard authenticated account |
| admin | elevated views (admin/audit features) gated by backend role |
| _(RBAC)_ | the backend owns roles/permissions; the UI hides/disables controls by role |

## Key constraints

- **Security first:** least-privilege capabilities scoped per window, a strict CSP, no
  remote content in the main window, no `dangerous*` config key; the webview has no OS or
  network access of its own — only the commands it is allowed to call.
- External links open in the OS browser (one validated `open_external` command),
  never inside an app window.
- Tokens stay in the Rust core: refresh token in the OS credential store (`keyring`),
  access token in memory — never in `localStorage`, never sent to the webview.
- All visual values come from design tokens; no hardcoded colors/spacing.
- Works on the three webviews (WebView2, WKWebView, WebKitGTK): no API that only one of
  them has without a fallback.

## Build order

- **Shell first (FEAT-01):** Rust core (`src-tauri/src/lib.rs`, `error.rs`, `state.rs`,
  HTTP client, token store), capabilities + CSP, the typed IPC wrapper (`src/shared/ipc/`),
  UI entry, HashRouter, `AppShell` layout, the `Providers` tree, and Tailwind v4 tokens.
- **Then the six feature modules**, each in `src/features/<name>/` with
  `api/ components/ pages/ queries/ types/ validators/` plus its core command group.
- The first feature area becomes `context/features/01-<name>.md`; auth/identity is
  the natural first build against the backend API.

## Out of scope

- The backend itself (a separate project — this app only consumes its API; see
  `context/api-context.md`).
- Auto-update infrastructure (`tauri-plugin-updater`) and code signing / notarization
  beyond unsigned `tauri build` bundles — both need developer-provided keys and are added
  as their own feature.
- Mobile targets (Tauri iOS / Android).
