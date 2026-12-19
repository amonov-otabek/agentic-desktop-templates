# Project Overview

A concise, high-level summary of this project. Every agent reads this before any
feature work. Sibling to the `typescript-electron` template — a cross-platform
desktop client that consumes the backend monolith API.

## What we are building

A production-grade **Python desktop application** built with **PySide6 (Qt 6 Widgets)**.
A single packaged app that runs on Windows, macOS, and Linux, talks to the shared backend
HTTP API over the network, and presents the same domain modules (identity, message, audit,
notification, payment, analytic) as the web and mobile clients — through native desktop
windows, dialogs and OS integration. No web technology is used inside the app.

## Goals

1. Ship a hardened desktop shell first: a responsive GUI thread (all I/O on workers), a
   typed API client, navigation with an auth gate, secure token storage, and a tokens-driven
   design system — production-grade from the first commit.
2. Build feature areas (identity, message, …) one at a time against the backend API,
   keeping each feature isolated under `src/app/features/<name>` so they can
   be developed, tested, and reasoned about independently while shipping as one app.

## Platforms

| Surface | Tech | Who uses it |
| --- | --- | --- |
| Windows | PySide6 → PyInstaller one-folder build (installer wrapping is a `/setup` decision) | desktop end users |
| macOS | PySide6 → PyInstaller `.app` bundle (signing / notarization with developer-provided secrets) | desktop end users |
| Linux | PySide6 → PyInstaller one-folder build + `.desktop` file | desktop end users |
| Backend API | consumed over HTTPS (`/api/v1`) | the app, via the typed API client |

## Core flows

1. A user opens the app; the bootstrap (`src/app/main.py`) creates the `QApplication`, loads
   config, applies the theme and translations, and shows the main window with its last
   geometry. A second launch focuses the running instance instead.
2. The user authenticates against the backend (email/phone + password, OAuth,
   or 2FA) and receives a JWT access + refresh token pair; the refresh token goes to the OS
   credential store.
3. Authenticated screens load data through the typed API client on a worker thread;
   the response envelope (`{ success, data, meta? }`) is unwrapped into typed models and
   delivered to the viewmodel by signal.
4. OS capabilities (tray icon, native notifications, deep links, file dialogs) are reached
   through Qt classes — checked for availability first and degrading silently when the
   platform lacks them.

## Roles

| Role | Description |
| --- | --- |
| user | standard authenticated account |
| admin | elevated views (admin/audit features) gated by backend role |
| _(RBAC)_ | the backend owns roles/permissions; the app hides/disables UI by role |

## Key constraints

- **The GUI thread never blocks:** every network, disk or CPU-heavy call runs on a worker;
  widgets are touched only from the GUI thread.
- External links open in the OS browser (`QDesktopServices.openUrl`), never inside an app window.
- Tokens stored in the OS credential store via `keyring`, never in `QSettings`, files or logs.
- All visual values come from design tokens; no hardcoded colors/spacing.
- Every user-facing string goes through `tr()`.

## Build order

- **Shell first (FEAT-01):** bootstrap (`src/app/main.py`), main window (`src/app/app.py`),
  `core/` (config, API client, token store, settings store, worker, navigation, errors),
  theme tokens + stylesheet, translations, and the PyInstaller spec.
- **Then the six feature modules**, each in `src/app/features/<name>/` with
  `views/ viewmodels/ services/ repositories/ models/`.
- The first feature area becomes `context/features/01-<name>.md`; auth/identity is
  the natural first build against the backend API.

## Out of scope

- The backend itself (a separate project — this app only consumes its API; see
  `context/api-context.md`).
- Auto-update infrastructure (not built into Qt — the update path is decided at `/setup`),
  installers and code signing beyond the committed PyInstaller spec.
