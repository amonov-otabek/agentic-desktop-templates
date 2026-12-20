# Feature 08 — Desktop Testing & QA

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-01, FEAT-02, FEAT-03, FEAT-04, FEAT-05, FEAT-06, FEAT-07
- App: `typescript-electron`
- Prototype: not needed (no screens — test suite)

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

Stand up a working test suite for the desktop app: Vitest + React Testing Library for
renderer component/unit tests (mocked API client + mocked query hooks, and a mocked
`window.api` IPC bridge), Vitest unit tests for the typed API client / auth service / preload
bridge contract, Playwright-for-Electron e2e for critical flows against the built app (with
intercepted backend responses), and automated a11y assertions — all wired to pnpm scripts.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Test layout matches `context/architecture.md` → Test structure: every spec sits at its mirrored path with the stack suffix; nothing test-related lives under the source root; runner config (globs, setup file, e2e dir, coverage root) points at the test folder.
- [ ] On top of the FEAT-01 runner (Vitest + React Testing Library), Playwright-for-Electron,
      axe and `@vitest/coverage-v8` are installed and configured; `test` / `test:watch` / `test:coverage` / `test:e2e` / `test:e2e:ui` scripts
      run.
- [ ] `renderWithProviders` (i18n + Query + router + stubbed `window.api`) and
      `test/setup.ts` (both from FEAT-01) are used by every component test.
- [ ] `shared/libs/api.ts` is unit-tested (envelope, `ApiError`, 204, `meta`, 401-refresh) and
      the auth service is tested against a mocked token bridge (no real `safeStorage`).
- [ ] The preload bridge contract test asserts the exposed `api` shape matches `index.d.ts`
      and forwards to the expected IPC channels.
- [ ] At least one component test per feature (identity, analytic, audit, payment,
      notification, message) runs against mocked hooks/client.
- [ ] Playwright-for-Electron launches the built app and covers: launch + mount, route-guard
      redirect, sign-in → dashboard + sign-out, locale/theme persistence — backend mocked.
- [ ] Axe runs on at least the launched main window (no serious/critical violations).
- [ ] Coverage is wired via `test:coverage` (threshold target ≥80%; note in the build report whether it is
      enforced or measured only).
- [ ] Tokens-only styling, a11y, secure IPC (contextIsolation on / nodeIntegration off), lint,
      typecheck, build, and tests pass.

## Contract

### Consumed API

- None live. Component tests mock query hooks + `shared/libs/api.ts` and stub `window.api`;
  e2e intercepts the `{ success, data, meta? }` envelope at the network layer.

### UI / components used

- Test utilities in `test/setup.ts` + `test/helpers.tsx` (`renderWithProviders` wrapping i18n / Query / router /
  stubbed IPC bridge); e2e helpers in `test/e2e/helpers.ts`; existing feature components/pages
  and the preload bridge as units under test.

## Notes

### Test layout (HARD)

All tests in this feature follow `context/architecture.md` → **Test structure**: `test/` — `main.spec.ts(x)`, `app.spec.ts(x)`, `setup.ts`, `helpers.ts(x)`, folders mirroring `src/` (`*.spec.ts(x)`), `e2e/` (`*.e2e-spec.ts`, own `helpers.ts` allowed).

### Scope

#### Tooling & config to install

FEAT-01 already wired Vitest and the fixed root files (`setup`, `helpers`, `main`, `app`). The
items below that exist are verified and extended here — not created a second time; new in this
feature: coverage, Playwright, axe and the e2e folder.

- `vitest` (`jsdom` env for renderer; `node` env for main/preload unit tests) +
  `@vitest/coverage-v8`.
- `@testing-library/react`, `@testing-library/user-event`, `@testing-library/jest-dom`.
- `@playwright/test` (drives Electron via `_electron.launch({ args: ["."] })`) +
  `@axe-core/playwright` for a11y.
- `vitest.config.ts` (jsdom project for `test/app.spec.tsx` + `test/renderer`, node project for `test/main.spec.ts` +
  `test/preload`, `setupFiles: test/setup.ts`); `playwright.config.ts` (single Electron
  project; builds the app with `pnpm build` then launches the packaged `out/main/index.js`).
- `test/setup.ts` — registers `@testing-library/jest-dom`, clears storage between tests,
  polyfills `matchMedia`, and stubs `window.api` + `window.electron` (the preload bridge) so
  renderer components run under jsdom without a real main process.
- `test/helpers.tsx` — `renderWithProviders` mounting components with i18n, React Query
  (fresh client, retries off), an in-memory `MemoryRouter`, and the stubbed IPC bridge.

#### Scripts (`package.json`)

`test` (Vitest run), `test:watch`, `test:coverage`, `test:e2e` (Playwright-for-Electron),
`test:e2e:ui` — added alongside the existing `typecheck` / `lint` / `build` gate.

#### API & IPC mocking

- Component tests mock the feature query hooks (`vi.mock("@/features/<name>/queries/<name>Queries")`) and the
  toast hook, asserting on rendered envelope-shaped data and on `ApiError.fields` without a
  live backend.
- `shared/libs/api.ts` is unit-tested directly against a mocked `fetch` (envelope unwrap,
  typed `ApiError`, 204, pagination `meta`, 401-refresh-then-retry path).
- The auth service is unit-tested with a **mocked `window.api.token.*` bridge** (set/get/clear
  refresh token; rotation; pending-2FA in memory) — no real `safeStorage`.
- The preload bridge contract is unit-tested: the exposed `api` shape matches
  `src/preload/index.d.ts` and each method forwards to the expected `ipcRenderer.invoke`
  channel name.
- E2E mocks the backend at the network layer (Playwright route interception) returning the
  `{ success, data, meta? }` envelope (`test/e2e/helpers.ts`).

#### Unit / component tests (Vitest)

- `test/renderer/src/shared/libs/api.spec.ts` — envelope unwrap, typed `ApiError`, 204,
  pagination `meta`, 401 → refresh → retry, two parallel 401s → one refresh, 403 keeps the session.
- `identity/services/authService.spec.ts` — token persist/clear via mocked bridge, refresh
  rotation, pending-2FA.
- `test/preload/index.spec.ts` — exposed `api` surface matches the declared types + channel names.
- Zod validators: `identity/validators/authValidator.spec.ts`,
  `message/validators/messageValidator.spec.ts`,
  `payment/validators/paymentValidator.spec.ts`.
- One+ representative component per feature domain (identity sign-in/sign-up forms; analytic
  StatCards; audit AlertTable resolve; payment PaymentList refund; notification list
  mark-read; message compose/list) against mocked hooks/client.

#### E2E (Playwright-for-Electron)

- `test/e2e/launch.e2e-spec.ts` — the app launches, the main window appears, and the renderer mounts
  (HashRouter `#/`) + axe (no serious/critical violations).
- `test/e2e/route-guard.e2e-spec.ts` — unauthenticated deep link to a dashboard route redirects to
  `/sign-in` (hash route).
- `test/e2e/auth-flow.e2e-spec.ts` — sign-in happy path lands on `/dashboard` and persists the refresh
  token through the bridge; sign-out returns to `/sign-in` and clears it. Backend mocked via
  route interception.
- `test/e2e/preferences.e2e-spec.ts` — locale switch persists across relaunch; theme toggle persists
  across relaunch.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
