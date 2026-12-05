# Design System — Screens

How screens are composed in this app. Tokens, typography and the component registry live
in `ui-context.md`; the rules live in `ui-rules.md`. This file adds the layer on top:
recipes every screen of the same kind follows, so agents never improvise layout.

> Fill the TBD parts before the first UI feature is built. `/review` checks screens against
> this file (gate 7).

## 1. Principles

- Every colour, radius, shadow and spacing value comes from tokens; never hard-coded.
- One density for the whole app (TBD: compact | comfortable), on an 8 px rhythm.
- Every data screen has loading, empty, error and success states.
- Works from 360 px wide, light and dark, and in RTL if an RTL locale is supported.

## 2. Layout shells

TBD: which shells exist (public, auth, dashboard/admin), what each contains (header,
sidebar, breadcrumb, footer), and where they live (per `architecture.md`).

## 3. List page recipe

TBD: filters/search bar → table or cards → pagination; page size; empty state copy;
row actions; fixed table height or not.

## 4. Detail page recipe

TBD: header (title, status badge, primary actions) → sections/cards → related lists.

## 5. Forms

TBD: field layout (1 or 2 columns), label and help text placement, validation timing,
inline vs toast errors, submit/cancel placement, destructive-action confirmation.

## 6. Feedback

TBD: toasts (when, where, how long), confirmation dialogs, skeletons vs spinners.

## 7. Components

Shared screen-level components (beyond the primitives in `ui-context.md`) and when to use
each: TBD.
