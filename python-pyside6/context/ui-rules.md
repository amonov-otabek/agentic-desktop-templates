# UI Rules

Human-readable constraints for everything user-facing. The machine-readable design
system (tokens, theme values, component registry) lives in `context/ui-context.md` — this
file says how to use it. Agents read both before any UI work; the gates enforce both.

## The golden rules

1. **Tokens only.** Zero hardcoded hex colors, raw font sizes, or magic spacing
   values. Every visual value comes from a token in `context/ui-context.md`. This fails the gates —
   not a style nit.
2. **No static data as arguments.** Navigation items, menu actions, and other build-time
   lists are declared INSIDE the widget that shows them — callers pass only dynamic data.
   No loop over a static literal list handed in from outside.
3. **Screens orchestrate, widgets render.** A screen view composes section widgets; it never
   builds a section's layout inline. Extract to `features/<name>/views/<concern>.py`.
4. **Check the registry first.** Before building any widget, check the registry
   in `context/ui-context.md`. If it exists, reuse it exactly; if you build it, register it.

## File naming (HARD)

Applies to every file an agent creates or renames. Modules and packages are snake_case;
classes are PascalCase; a module holds one main widget class and is named after it.

| What | Convention | Examples |
| --- | --- | --- |
| Screens (top-level views shown by the navigator) | snake_case + `_view`, class PascalCase + `View` | `dashboard_view.py` → `DashboardView` |
| Section widgets / dialogs | snake_case, class PascalCase | `payment_table.py` → `PaymentTable`, `refund_dialog.py` → `RefundDialog` |
| Shared widgets | snake_case, class PascalCase | `shared/widgets/status_badge.py` → `StatusBadge` |
| Viewmodels | snake_case + `_viewmodel`, class + `ViewModel` | `sign_in_viewmodel.py` → `SignInViewModel` |
| Qt item models | snake_case + `_table_model` / `_list_model` | `payment_table_model.py` → `PaymentTableModel` |
| Services / repositories / models / utils | snake_case | `auth_service.py`, `payment_repository.py`, `payment.py`, `format_money.py` |
| Tests | source name + `_spec`, at the mirrored path in `test/` | `test/features/payment/views/payment_table_spec.py` |
| Packages (folders) | snake_case, each with `__init__.py` | `features/payment/`, `shared/widgets/` |
| Translation sources | `app_<locale>.ts` | `src/app/i18n/app_ru.ts` |

Exceptions — these keep the name their tool expects, never renamed by hand:
- Entry and tool files: `src/app/__main__.py`, `src/app/main.py`, `src/app/app.py`, `pyproject.toml`, `uv.lock`, `packaging/app.spec`.
- Qt method overrides keep Qt's camelCase names (`closeEvent`, `rowCount`).

Existing files that break this table are legacy drift: new files follow this table, but never rename an
existing file as a side effect of other work. Renames are their own refactor change (move the
file, update every import, move its spec), and the developer starts it.

## Windows, dialogs and docks

- One main window (`QMainWindow`): menu bar, navigation, central `QStackedWidget`, status bar.
  A new top-level window is a developer decision.
- Dialogs (`QDialog`) are for short, focused tasks and confirmations. Modal only when the
  user must answer before continuing; destructive actions always confirm. Every dialog has a
  default button, closes on `Esc`, and uses `QDialogButtonBox` so button order follows the OS.
- Dock widgets (`QDockWidget`) and toolbars only where the prototype shows them; their state is
  saved and restored with the window.
- Native dialogs for files, colours and messages (`QFileDialog`, `QMessageBox`) — never a
  hand-built copy.
- Window geometry and state are restored on start; the window never opens off-screen or
  smaller than the minimum size in `context/ui-context.md`.

## Layout

- Layout managers only (`QVBoxLayout`, `QHBoxLayout`, `QGridLayout`, `QFormLayout`,
  `QSplitter`) — never `setGeometry` / `move` / fixed pixel positions.
- Margins and spacing come from the spacing tokens.
- The window is resizable; content reflows down to the minimum window size with no clipped
  text and no horizontal scroll bar outside tables.
- **High-DPI:** no pixel maths. Sizes are logical pixels, icons are SVG, images come at
  `@2x` or as vectors; check at 100 %, 150 % and 200 % scaling.

## Typography

- Font families are bundled in `resources/fonts/`, registered once at start
  (`QFontDatabase.addApplicationFont`) and exposed as tokens.
- The scale (heading / body / caption levels) is defined in `context/ui-context.md` and applied
  by the stylesheet — a widget never sets its own font size.

## Keyboard and focus

- Every action is reachable by keyboard. Main actions are `QAction`s with standard shortcuts
  (`QKeySequence.StandardKey`), so the same action serves menu, toolbar and shortcut.
- Tab order follows the visual order; set it explicitly (`setTabOrder`) when the default is wrong.
- When a screen or dialog opens, focus lands on its first input or primary control.
- Labels use mnemonics (`&Name`) with a buddy widget where the platform shows them.

## Components

For each core widget (buttons, cards, inputs, badges, tables, navigation), follow
the spec in `context/ui-context.md` exactly. Required interaction states for anything
interactive: default, hover, focus, pressed, disabled, loading. Required data
states for anything async: loading, empty, error, success — for every data view, no exceptions.

Tables and long lists use Qt model/view: a `QAbstractTableModel` / `QAbstractListModel`
subclass in `viewmodels/` shown by a `QTableView` / `QListView`. No `QTableWidget` filled by
hand, no one-widget-per-row lists. Sorting and paging are done by the backend.

## Accessibility (blocking)

- Text contrast ≥ 4.5:1; visible focus indicator; full keyboard reachability.
- Every interactive widget has an accessible name (`setAccessibleName`) or a label buddy;
  icon-only buttons also have a tooltip; informative images have `setAccessibleDescription`.
- Click targets ≥ 24×24 logical px; controls disabled while their async action runs.
- State is never shown by colour alone — add text or an icon.

## Motion and performance

- Animations (`QPropertyAnimation`) only where `context/design.md` §1 allows them; keep them
  short, and skip them when the OS asks for reduced motion.
- No work in `paintEvent` beyond painting; no loading in a constructor that blocks showing the window.
- Prevent layout jumps: reserve space for async content (placeholder of the final size).

## Do not

- Call `setStyleSheet` on a widget, build a `QColor` from a literal, or set a raw font size.
- Introduce a new visual pattern when the registry already has one for the job.
- Add a widget library or icon set not listed in `context/ui-context.md`.
- Block the GUI thread, or touch a widget from a worker.
