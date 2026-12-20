# UI Context — Design System

Machine-readable design system: tokens, theme, and the living component registry.
`context/ui-rules.md` says how to use these values; this file IS the values. Lock this
before the first UI build is built — retrofitting a design system is how features get
rebuilt (lesson learned from previous projects).

## Theme

- Mode: **light | dark — both supported; light is the default.** The user chooses light,
  dark or "follow the OS" (`QGuiApplication.styleHints().colorScheme()`); the choice is saved
  in `QSettings` and switching re-renders and re-applies the stylesheet without a restart.
- Base style: Qt's **Fusion** style on every OS, so the stylesheet renders the same everywhere.
- The stylesheet alone does not theme everything (menus, tooltips, `QMessageBox` /
  `QFileDialog`, item-view alternates). `theme/theme.py` therefore also sets the application
  colour scheme (`QGuiApplication.styleHints().setColorScheme(...)`, Qt ≥ 6.8) and a
  `QPalette` built from the tokens, before it applies the stylesheet — on start and on every
  mode switch.
- Personality: **clean, professional, desktop-native** — calm neutrals, a single
  accent, generous whitespace, dense-enough for productivity views. Matches the web
  and mobile clients of the same backend.
- The values below are the starting point; `/prototype design` replaces them from the
  Components page, and `context/design.md` §1 decides fonts, icons and density.

## Tokens

Single source of truth. Defined once in `src/app/theme/tokens.py`, referenced everywhere by
name — widgets never restate values. `src/app/theme/app.qss` is a stylesheet template with
`$token` placeholders (stdlib `string.Template`); `src/app/theme/theme.py` renders it for the
active mode and applies it once with `QApplication.setStyleSheet`.
The first UI build adds these files before using any of them.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Palette:
    background: str           # app / window surface
    surface: str              # cards / panels
    foreground: str           # primary text
    muted: str                # subtle fills
    muted_foreground: str     # secondary text
    border: str               # borders / dividers
    accent: str               # primary actions / active nav
    accent_foreground: str    # text on accent
    success: str
    warning: str
    destructive: str
    chart: tuple[str, str, str, str, str]   # data-viz series


LIGHT = Palette(
    background="#fafafa", surface="#ffffff", foreground="#171717",
    muted="#f5f5f5", muted_foreground="#737373", border="#e5e5e5",
    accent="#4f46e5", accent_foreground="#ffffff",
    success="#16a34a", warning="#d97706", destructive="#dc2626",
    chart=("#d4d4d4", "#737373", "#525252", "#404040", "#262626"),
)

DARK = Palette(
    background="#0a0a0a", surface="#171717", foreground="#fafafa",
    muted="#262626", muted_foreground="#a3a3a3", border="#2e2e2e",
    accent="#6366f1", accent_foreground="#ffffff",
    success="#16a34a", warning="#d97706", destructive="#dc2626",
    chart=("#404040", "#525252", "#737373", "#a3a3a3", "#d4d4d4"),
)

# Typography (logical px)
FONT_SANS = "Inter"            # bundled in resources/fonts/; falls back to the system UI font
FONT_MONO = "JetBrains Mono"
FONT_H1, FONT_H2, FONT_BODY, FONT_CAPTION, FONT_MONO_SIZE = 24, 18, 14, 12, 13
WEIGHT_REGULAR, WEIGHT_MEDIUM, WEIGHT_SEMIBOLD = 400, 500, 600

# Spacing (logical px)
SPACE_1, SPACE_2, SPACE_3, SPACE_4, SPACE_6, SPACE_8, SPACE_12, SPACE_16 = 4, 8, 12, 16, 24, 32, 48, 64

# Radii (logical px)
RADIUS_SM, RADIUS_MD, RADIUS_LG = 6, 8, 12

# Window
WINDOW_DEFAULT = (1200, 800)
WINDOW_MIN = (800, 560)
```

In the stylesheet template the same names appear as placeholders:

```text
QWidget#appRoot { background: $background; color: $foreground; font-family: "$font_sans"; font-size: ${font_body}px; }
QPushButton[variant="primary"] { background: $accent; color: $accent_foreground; border-radius: ${radius_md}px; }
```

### Color usage guide

| Use | Token |
| --- | --- |
| App / window background | `background` |
| Cards, panels, popups, menus | `surface` |
| Primary text | `foreground` |
| Secondary / metadata text | `muted_foreground` |
| Subtle fills, hover backgrounds | `muted` |
| Primary actions / active nav / focus indicator | `accent` (+ `accent_foreground`) |
| Borders / dividers | `border` |
| Success / warning / error states | `success` / `warning` / `destructive` |
| Chart / data-viz series | `chart[0]` … `chart[4]` |

Code that needs a colour object (chart series, custom painting) asks the theme for it
(`theme.color("accent")` returns a `QColor` built from the token) — it never builds one from a literal.

## Typography scale

Fonts are bundled, registered once at start (`QFontDatabase.addApplicationFont`), exposed as
`FONT_SANS` / `FONT_MONO` and applied by the stylesheet.

| Style | Size / weight | Use |
| --- | --- | --- |
| Heading 1 | 24 / 600 (`QLabel[role="h1"]`) | screen titles |
| Heading 2 | 18 / 600 (`QLabel[role="h2"]`) | section titles |
| Body | 14 / 400 | default desktop text |
| Body strong | 14 / 500 (`[role="strong"]`) | emphasis, labels |
| Caption | 12 / 400 (`[role="caption"]`) | metadata, hints, table meta |
| Mono | 13 / 400 (`[role="mono"]`) | ids, codes, logs |

## Spacing

Scale (logical px): **4 / 8 / 12 / 16 / 24 / 32 / 48 / 64** (`SPACE_1` … `SPACE_16`).

- Card padding: 16 (compact) / 24 (default).
- Section vertical gaps: 24.
- Grid/list item gaps: 12.
- Screen content margins: 32.
- Form field gaps: 16 (`QFormLayout` vertical spacing).

## Layout

- Window default size 1200×800, minimum 800×560 (`WINDOW_DEFAULT`, `WINDOW_MIN`); layouts
  reflow between them and above. No horizontal scroll bar outside tables.
- Primary screens use a centred content column with a maximum width; data tables use the
  full width.
- High-DPI: all sizes are logical pixels; Qt scales them. Icons are SVG.

## Style hooks

Widgets never carry style themselves. The stylesheet selects them by:

- `objectName` for unique parts (`appRoot`, `sidebar`, `contentHeader`);
- dynamic properties for variants and states (`variant="primary|secondary|destructive|ghost"`,
  `role="h1|h2|strong|caption|mono"`, `state="error|success|warning"`).

After changing a property at run time, re-polish the widget (`style().unpolish(w)` /
`style().polish(w)`) — wrapped once in `shared/widgets`.

## Component registry (living document)

Updated by the build after every new widget; checked by the build before every new
widget; audited by the build and /review. One entry per widget:

```markdown
### WidgetName
- Path: `shared/widgets/widget_name.py` (or `features/<name>/views/…`)
- Purpose: one line
- Variants/API: constructor arguments, properties, signals
- States: default / hover / focus / pressed / disabled / loading (interactive)
- Used by: screens/features using it
```

_(empty — first entry added by the first UI build.)_

## Invariants

1. No visual value outside `theme/` (no hardcoded hex, font size or magic spacing in widgets).
2. New tokens are added here and in `tokens.py` first, then used — never inline-then-backfill.
3. The registry never goes stale: building a widget and not registering it fails the
   gates .
4. Style reaches widgets only through `app.qss` and its hooks; icons come from the one set
   named in `context/design.md` §1 — no other icon set without a token-registry entry.
