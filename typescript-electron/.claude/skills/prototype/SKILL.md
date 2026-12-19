---
name: prototype
description: Decide a UI feature visually before any code. Use when the developer runs /prototype NN (draw the feature's screens, modals, states and click flows per role on the project's design canvas), /prototype design (create or revise the Components page that becomes the design system), or /prototype NN lock (write the decided screens and flows into the feature file so build can start). Also use when the developer asks to build a UI feature whose Prototype line is still pending. Never writes application code.
argument-hint: "NN | NN lock | design"
---

# Prototype

Code is the slowest place to decide what a screen does. This stage decides it on a canvas:
the developer sees every screen, modal and click per role, changes what is wrong, and only
then is it locked into the feature file for `build`. You never write application code here,
and you never decide a flow alone — you draw options, the developer chooses.

Arguments: `$ARGUMENTS` — `NN` (draw / revise feature NN), `NN lock`, or `design`.

## 0. Where the prototype lives

- **Design canvas (preferred):** when this session has a design-canvas artifact tool, the
  project has ONE canvas. Its link is recorded in `context/design.md` → `## Prototype canvas`.
  No link yet → create the canvas (named after the project), record the link, tell the
  developer. Follow the canvas tool's own instructions for how to write artboards.
- **Fallback (no canvas tool):** static, clickable HTML in `prototype/<role>/<screen>.html`
  (plain HTML + one shared `prototype/tokens.css`; real `<a href>` links between screens; one
  file per modal or state where it matters). Say that this is the fallback and why.

Canvas layout, the same in every project:

- One **page per role** (`Public`, `Admin`, …) plus one **Components** page.
- One **artboard per screen**, named `<Role><Screen>` (`AdminBookings`, `AdminBookingDetail`).
  A modal, drawer or important state (empty, error, loading, success) gets its own artboard
  or a clearly labelled variant beside its screen.
- A **title note per flow group** above its row of artboards ("Tours, requests and bookings").
- Click targets link to the artboard they lead to where the canvas supports prototype links.

## 1. `/prototype design` — the design system, once per project

Read `context/design.md` and `context/ui-context.md`. On the Components page draw:
**Foundations** (colours, type scale, spacing, radius, shadow, icons), **Controls** (buttons,
inputs, selects, toggles — every state), **Patterns** (table, card, form section, modal,
empty state, toast). If §1 Design direction is TBD, draw **three directions** side by side
on one sample screen and let the developer pick or mix — never ask for adjectives when you
can show options. Avoid everything in `design.md` §2 Banned patterns.

Before asking the developer to choose, run the craft pass in `references/craft.md` on these
boards (audit, then fix in its order).

When the developer approves: write §1 Design direction in `context/design.md` (no TBD left)
and the token values in `context/ui-context.md` from the Foundations board, and note in the
report that the tokens now come from the canvas.

## 2. `/prototype NN` — draw the feature

1. Read the feature file (Goal, Capabilities, Notes), `context/design.md`,
   `context/ui-context.md`, `context/api-context.md` (what data exists; if the backend feature has a
   locked `## Contract`, use its fields and errors — do not invent data the API will not return), and the feature's
   existing artboards if any. If the Components page does not exist, do step 1 first.
2. List, before drawing, what you are about to draw: screens per role, modals, states, and
   every click with where it goes. Anything the feature file does not settle becomes a
   **question with 2–3 drawn or described options** — do not pick silently. Ask them as
   `AGENTS.md` §6 → How to ask says (one at a time, at most five, recommended option first).
3. Draw it with the Components page's tokens and patterns only — real labels and realistic
   data from the domain, no lorem ipsum, no invented metrics. Every data screen shows its
   empty, loading and error states at least as labelled variants.
4. Run the craft pass (`references/craft.md`) on this feature's artboards: apply what agrees
   with `design.md`, list anything that would change the look as an option.
5. Report: links to each artboard grouped by role, the flow list, the open questions, and
   "review on the canvas, tell me what to change, then run `/prototype NN lock`".
   Set the feature header to `- Prototype: in review <canvas link>`. Stop.

Revisions: the developer may edit artboards by hand — re-read them before changing anything
and keep their edits. Change only what they asked.

## 3. `/prototype NN lock` — make it the contract

1. Re-read the artboards as they are now (the developer may have changed them).
2. Every open question must have an answer; unanswered → ask, do not lock.
3. Write `## Screens & flows` in the feature file (replace the placeholder), exactly:

```markdown
## Screens & flows

Locked YYYY-MM-DD · canvas: <link>

### Screens

| Screen | Role | Route | Artboard | States shown |
| --- | --- | --- | --- | --- |

### Flows

1. <Role> — <start> → <click / action> → <what happens> → <end> (artboards in order)

### Modals and shared components

- <name> — opened by <trigger>; actions: <confirm / cancel result>; artboard

### Decisions

- <question> → <answer> (date)
```

4. Set the header line to `- Prototype: locked YYYY-MM-DD`.
5. Compare with `## Capabilities`: propose added, changed or removed capability lines so the
   checklist matches what was decided. Capability wording is the developer's — apply only
   what they approve, then fix the tracker count.
6. Register new shared components in `context/ui-context.md` as "planned (from prototype)".
7. Run `python3 .claude/skills/feature-build/scripts/kit_check.py --feature NN`, update
   `context/progress-tracker.md` (`## Next`: `build FEAT-NN`), run the forge sync
   (`python3 .claude/skills/feature-build/scripts/forge_sync.py`), report, stop.

## Rules

- A feature with no screens (tests, tooling) gets `- Prototype: not needed (<reason>)` —
  the developer confirms.
- After lock, a change to a screen or flow goes back through this skill (unlock by setting
  `in review`, change, lock again) — never by editing code first.
- Cost: draw once per feature; revise only what the developer points at.
