# Design System — Screens

How screens look and are composed in this app. Tokens, typography and the component
registry live in `ui-context.md`; the rules live in `ui-rules.md`. This file adds the layer
on top: the design direction, the patterns that are banned, and the recipes every screen of
the same kind follows — so agents never improvise a look.

> **§1 Design direction must be filled before the first UI build** (`/prototype design` draws
> the options and fills it from your choice) — agents refuse to build UI while it says TBD. The build, `/review` and the `design-check` skill check every screen
> against this file (gate 7 + gate 8).

## Prototype canvas

- Link: TBD (created by the first `/prototype` run; one canvas per project)
- Pages: one per role + `Components` (foundations, controls, patterns)

## 1. Design direction (HARD — developer fills before the first UI build)

Agents never invent the look. Every line below is a decision; "system default" is allowed
only when written here on purpose.

- Product feel: TBD (3 adjectives, e.g. calm, precise, editorial)
- References: TBD (1–3 real products and what to take from each: "Linear — density and
  keyboard focus", "Stripe Dashboard — tables and empty states")
- Fonts: TBD (display, body — e.g. `Fraunces, Geist`; the design lint reads this line)
- Colour: TBD (neutral base + one accent; where the accent is allowed: primary action,
  focus, active nav — never large backgrounds)
- Density: TBD (compact | comfortable), on an 8 px rhythm
- Radius: TBD (one scale, e.g. 4 / 8 / 12; which components use which)
- Shadow: TBD (none | subtle borders | one elevation level)
- Icons: TBD (one set, e.g. Lucide; stroke width; never emoji as icons)
- Motion: TBD (what animates, duration, easing; `prefers-reduced-motion` respected)
- Imagery: TBD (illustrations, photos, or none)
- Gradients / glass effects: TBD (allowed where, or never)

## 2. Banned patterns (the generic "AI-made" look)

Each one is a finding for `/review` unless §1 explicitly allows it.

- Default fonts nobody chose (Inter, Roboto, Arial, system UI) — `design-lint: default-font`.
- Purple / indigo / violet gradients, gradient text, glowing blobs, glassmorphism by default.
- Framework default palette colours instead of tokens (Tailwind `indigo-500`, Material
  `Colors.blue`) and raw hex / rgb values — `design-lint: tw-palette, hex-color`.
- The landing-page template on app screens: centred hero → 3 feature cards → CTA.
- Everything centred; no left alignment or grid for scanning.
- The same card with the same shadow and big radius for every block; cards inside cards.
- Every button primary; more than one primary action per view; no visual hierarchy.
- Emoji as icons, or icons mixed from several sets.
- Pill shapes and `rounded-2xl` on everything regardless of the radius scale.
- Placeholder or hype copy: "Welcome back!", "Unlock the power of…", lorem ipsum, fake stats.
- Decorative motion: everything fades / slides in; cards that scale on hover.
- Off-scale spacing (13 px, 22 px) and arbitrary values — `design-lint: tw-arbitrary-size`.
- Grey text on grey backgrounds, contrast below 4.5:1.
- A dashboard of 4 KPI cards with sparklines when the feature did not ask for metrics.

## 3. Principles

- Every colour, radius, shadow and spacing value comes from tokens; never hard-coded.
- One density for the whole app (§1), on an 8 px rhythm.
- Every data screen has loading, empty, error and success states.
- Works from 360 px wide, light and dark, and in RTL if an RTL locale is supported.
- Looks right in all three system webviews (WebView2, WKWebView, WebKitGTK): no CSS that only
  one engine supports without a fallback.

## 4. Layout shells

TBD: which shells exist (public, auth, dashboard/admin), what each contains (header,
sidebar, breadcrumb, footer), and where they live (per `architecture.md`).

## 5. List page recipe

TBD: filters/search bar → table or cards → pagination; page size; empty state copy;
row actions; fixed table height or not.

## 6. Detail page recipe

TBD: header (title, status badge, primary actions) → sections/cards → related lists.

## 7. Forms

TBD: field layout (1 or 2 columns), label and help text placement, validation timing,
inline vs toast errors, submit/cancel placement, destructive-action confirmation.

## 8. Feedback

TBD: toasts (when, where, how long), confirmation dialogs, skeletons vs spinners.

## 9. Components

Shared screen-level components (beyond the primitives in `ui-context.md`) and when to use
each: TBD.
