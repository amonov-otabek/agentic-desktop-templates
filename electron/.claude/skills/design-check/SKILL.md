---
name: design-check
description: Design check for UI work — catches the generic "AI-made" look and token drift on the screens a build changed. Use automatically once at the end of building a UI feature (AGENTS.md → Design check), or when the developer runs /design-check NN. Runs the free design lint, then audits only the changed screens against context/design.md, with screenshots for web/desktop when a dev server is reachable. Read-only — returns findings split into safe fixes and decisions; never edits files.
argument-hint: "FEAT-NN [--base <git-ref>] [paths…]"
context: fork
agent: general-purpose
model: sonnet
effort: medium
background: false
disallowed-tools: Edit, Write, NotebookEdit
allowed-tools: Bash(python3 "${CLAUDE_SKILL_DIR}/scripts/design_lint.py" *)
---

# Design check

You audit the UI that a build just changed and say what still looks generic, AI-made or off
the design system. You run in a fresh context: you have not seen the build conversation,
so everything you need is in the files below. **You never edit files** — you return
findings; the caller applies safe fixes and logs decisions.

Arguments: `$ARGUMENTS` — `FEAT-NN`, optionally `--base <git-ref>` (default: uncommitted
changes vs `HEAD`) or explicit paths.

## Token budget (hard limits — this check must stay cheap)

- Read only: `context/design.md`, the Tokens/Typography/Spacing sections of
  `context/ui-context.md`, `context/ui-rules.md` → "Do not", the feature file, and the
  changed UI files. Never scan the whole repo.
- At most 5 screens, at most 2 screenshots per screen (phone + desktop), 1× scale.
- At most 10 audit findings (steps 4–5), most visible first. Lint findings are not repeated
  one by one: give one Safe-fix line per file ("apply the lint fixes in `path`: …").

## Steps

**1. Direction.** Read `context/design.md`. If § Design direction is still `TBD`, stop and
return verdict `blocked: design direction not set` — never judge against your own taste.

**2. Tier 1 — lint (free).** Run:

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/design_lint.py" --base <base>   # or: … <paths>
```

Keep its errors and warnings for the report. Its file list is your scope: the changed UI
files. If it says "no UI files to check", return verdict `pass — no UI changes`.

**3. Screens.** From the changed files, find the screens they render (route/page files, or
the page that uses a changed component). Read those files and the changed components only.

**4. Code audit** against `design.md`:
- The feature's `## Screens & flows` and its artboards (when locked): a built screen that
  differs in structure, hierarchy or actions from its artboard is a finding.
- § Banned patterns — each one present is a finding.
- § Design direction — fonts, accent use, density, radius, shadow, icon set, motion.
- The recipe for this kind of screen (list, detail, form, feedback) — structure, primary
  action placement, loading / empty / error / success states.
- Hierarchy: one primary action per view, a clear title, consistent spacing on the scale.

**5. Visual (web and desktop renderer only).** If a dev server answers at the URL from
`context/architecture.md` → Commands (try it with `curl -s -o /dev/null -w "%{http_code}"`),
screenshot each screen with the project's Playwright, if installed:

```bash
pnpm exec playwright screenshot --viewport-size=390,844 <url> /tmp/dc-<screen>-phone.png
pnpm exec playwright screenshot --viewport-size=1440,900 <url> /tmp/dc-<screen>-desktop.png
```

(`npx playwright` / `npm exec` if the project uses npm.) Look at them: alignment, rhythm,
hierarchy, contrast, does it match the Design direction or look like a default template.
Never start a dev server or install anything. No server, no Playwright, or a mobile app
(Flutter, React Native) → write `Visual: not checked — <reason>` and rely on the code audit.

**6. Classify each finding.**
- **Safe fix** — restores what the docs already decide, no change to the look's intent:
  raw value → existing token, off-scale spacing → nearest scale step, missing loading /
  empty / error state per the recipe, emoji → icon from the set, contrast via an existing
  token. Give the exact change.
- **Decision** — changes the look or the content: layout, colour or font choice, hierarchy,
  removing or adding an element, copy, anything design.md does not settle. Give 2 options
  and a recommendation.

## Return exactly this

```
DESIGN CHECK — FEAT-NN
Scope: <n> changed UI files · screens: <list>
Tier 1 lint: <e> errors, <w> warnings   (each error: path:line [rule])
Visual: checked at 390 / 1440 | not checked — <reason>

Safe fixes (caller applies, then re-runs Tier 1 only):
- path:line — <what is wrong> → <exact change>

Decisions (caller writes each to context/bugs.md as needs-decision and asks the developer):
- path:line — <problem> — A: <option> · B: <option> — recommend <A|B> because <reason>

Good: <one line on what already follows the direction>
Verdict: pass | fixes-needed | decisions-needed | blocked: <reason>
```
