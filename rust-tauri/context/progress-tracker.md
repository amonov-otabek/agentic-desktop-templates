# Progress Tracker

Single source of truth for build state. Every stage that changes state updates this file
before finishing. Sessions resume from this file, not from chat history.

---

## Next

> The single next action. Every stage updates this line as its last step.

- Run `/setup`, then `/prototype design`, then `/prototype 01` → lock → `build FEAT-01`.

---

## Features

Statuses: `todo` · `in-progress` · `done` (derived from the capability checkboxes and open bugs).

| Feature | Title | Status | Capabilities ([x]/total) | Open bugs | Updated |
| ------- | ----- | ------ | ------------------------ | --------- | ------- |
| FEAT-01 | Desktop Shell & Scaffold | todo | 0/13 | 0 | 2026-12-05 |
| FEAT-02 | Identity & Auth (Desktop) | todo | 0/11 | 0 | 2026-12-05 |
| FEAT-03 | Analytics Dashboard (Desktop) | todo | 0/8 | 0 | 2026-12-05 |
| FEAT-04 | Audit Log & Alerts (Desktop) | todo | 0/8 | 0 | 2026-12-05 |
| FEAT-05 | Payments & Invoices (Desktop) | todo | 0/9 | 0 | 2026-12-05 |
| FEAT-06 | Notifications (Desktop) | todo | 0/10 | 0 | 2026-12-05 |
| FEAT-07 | Messages (Desktop) | todo | 0/7 | 0 | 2026-12-05 |
| FEAT-08 | Desktop Testing & QA | todo | 0/10 | 0 | 2026-12-05 |

---

## Session notes

Append-only, newest first. One dated line per significant event (build, review, solve,
scope change), with the gates that ran.

- 2026-12-05: kit migrated to the build → /review → /solve workflow (`features/`, `bugs.md`).
  Capability counts are as written in the specs, not yet verified by `/review`.

---

## Open questions

Questions waiting for the developer, with the options and the recommendation.

- **UI primitives library** (blocks dialog / tabs / select / OTP input / toast in FEAT-01, FEAT-02):
  hand-written on native elements · a headless library (Radix UI / Base UI / React Aria).
  Recommendation: the smallest headless library that injects no `<style>` at run time. Answer
  goes into `context/architecture.md` → Stack.
- **Chart library** (blocks the `Chart` primitive, FEAT-03): hand-written SVG component ·
  Recharts / visx. Recommendation: hand-written SVG while charts stay simple time series.
- **Production style CSP**: keep `style-src 'self'` and use only libraries that need no injected
  styles · allow `'unsafe-inline'` for styles. Recommendation: keep `style-src 'self'`.
- **Single instance** (FEAT-01 / FEAT-02): add `tauri-plugin-single-instance` · allow several
  instances with re-read-and-retry on a failed refresh. Recommendation: the plugin.
