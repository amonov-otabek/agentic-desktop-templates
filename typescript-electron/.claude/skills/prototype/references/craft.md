# Design craft pass

Adapted from **unslop** by Damir Sokolovsky (@heydamir) — https://github.com/heydamir/unslop —
licensed CC BY 4.0 (source commit `896748a`). Changes: condensed, reworded, the story-video,
image-generation, RTL / CJK and token-value parts left out, and made subordinate to this
project's own files. **`context/design.md` and `context/ui-context.md` always win over
anything here**; where they are silent, use this.

Use it in `/prototype` (on the artboards, before the developer chooses) and in `/review`
(design judgement on built screens). It fixes craft and keeps the product: features, content
and section order stay.

## How much to change

- **Many signs** across colour, type, icons and copy → run every pass below, in order.
- **Mostly designed** → fix only what the audit found; keep palette, type and layout.
- **No signs** → say so; suggest at most three small refinements with exact values.
  Never change a good screen just to make it different.

## Direction (five lines, from the product, never from trends)

`context/design.md` §1 is the direction. If it is thin, propose these five lines for it:
product (what it does, for whom) · character (two or three concrete words — not "clean",
"modern", "minimal", "premium") · world (the place or material it belongs to; sets the
neutral tint and accent) · moments (one or two places allowed rich colour and detail) ·
signature (one small detail only this product would have). Test: would the screen still fit
if the product name were swapped? If yes, it is a template.

## Audit, then fix in this order

Finish each pass across the whole screen before the next. List findings one line each with
their location.

1. **Spacing** — a 4 px grid; equal things get equal sizes; less space inside a group than
   between groups; icons, labels and numbers aligned in columns (numbers right-aligned); no
   one-off values (`mt-[13px]`).
2. **Colour** — one neutral ramp for backgrounds, surfaces, borders and text; three text
   roles (primary, secondary, muted); one accent, used rarely (primary action, selection,
   the one key number); app surfaces stay neutral — content carries colour; no hue gradients,
   gradient text, glows, coloured shadows or blobs; borders are quiet hairlines; semantic
   colours only carry meaning; accent text and button text reach 4.5:1.
3. **Icons** — no emoji as icons; one icon set, one size and stroke; icons take a text-role
   colour; fixed icon box so labels align; drop icons that add nothing.
4. **Copy** — headlines say what it does for whom, from facts already on the page; no
   exclamation marks, greeting headlines or hype words; short labels ("Search"); changes
   state their comparison ("vs last month"); no trailing period on short strings; no
   unverifiable claims — ask, never invent; mock data looks real; decorative "New" / "PRO"
   badges go.
5. **Type** — the project's chosen fonts; one family plus at most one partner; few sizes, two
   weights (hierarchy from size and colour, not weight); sentence case, no wide-tracked
   uppercase labels; tabular figures in one number format; no italics for emphasis.
6. **Layout** — sections and their order stay; apps keep app proportions (full-width shell,
   sidebar, fluid content — never a narrow centred column); one primary and at most one
   secondary action per view; long headings align left; no dead empty band; on mobile stack
   in reading order and simplify dense views, never zoom them.
7. **Details** — nested radii add up (inner = outer − padding), not everything is a pill;
   counts and meta are quiet text, not glowing pills; charts: muted grid, one accent, the
   type fits the data (trend = line, comparison = bars, share = stacked bar or list), one
   main chart; stat cards: label, figure, change with comparison — no decorative sparklines;
   visible focus ring; hover and active states stay in the palette.
8. **Visuals** — remove decorative filler (orbs, blobs, floating shapes); in apps the rich
   moments come from the product itself (a well-drawn chart, real figures, a real object);
   show the product with plausible data; never invent a feature to illustrate.
9. **Motion** — no looping motion without a reason, no `transition-all`, bouncy springs or
   cards that scale on hover; keep motion that explains (hover colour change, a menu fading
   in, a number tweening); one easing curve, a few durations, at most one entrance on load.

## Never

Rename the product or redraw a real logo · change features, content or section order ·
replace removed decoration with new decoration (glass, grain, neon) · invent features,
claims or data · apply one look to every product.
