# UI Rules

Human-readable constraints for everything user-facing. The machine-readable design
system (tokens, theme values, component registry) lives in `context/ui-context.md` — this
file says how to use it. Agents read both before any UI work; the gates enforce both.

## The golden rules

1. **Tokens only.** Zero hardcoded hex colors, pixel font sizes, or magic spacing
   values. Every visual value comes from a token in `context/ui-context.md`. This fails the gates —
   not a style nit.
2. **No static data as props.** Nav items, footer links, and other build-time
   lists live INSIDE the component as explicit JSX — pages pass only dynamic data.
   No `.map()` over static literal arrays.
3. **Pages orchestrate, components render.** A page composes sections; it never
   contains section JSX inline. Extract to `components/<feature>/<Concern>.tsx`.
4. **Check the registry first.** Before building any component, check the registry
   in `context/ui-context.md`. If it exists, reuse it exactly; if you build it, register it.

## File naming (HARD)

Applies to every file an agent creates or renames. Folders stay lowercase/kebab-case;
the file name follows what the file exports.

| What | Convention | Examples |
| --- | --- | --- |
| Pages (route-level components) | PascalCase + `Page` | `DashboardPage.tsx`, `PurchaseDetailsPage.tsx` |
| Components | PascalCase | `PurchaseTable.tsx`, `StatusBadge.tsx` |
| Layouts / providers | PascalCase | `DashboardLayout.tsx`, `AppProviders.tsx` |
| Hooks | camelCase, `use` prefix | `useAuth.ts`, `usePurchases.ts` |
| Utilities / services / api / validators / stores / types | camelCase | `formatMoney.ts`, `authService.ts`, `purchaseApi.ts`, `signIn.ts` |
| Tests | source name + `.spec`, at the mirrored path in `test/` | `test/features/purchase/components/PurchaseTable.spec.tsx` |
| Rust core (`src-tauri/`) | snake_case files and folders; specs `<name>_spec.rs` in `src-tauri/test/` | `token_store.rs`, `test/storage/token_store_spec.rs` |
| Folders | lowercase or kebab-case | `purchase-requests/`, `components/`, `shared/` |
| Barrel files | `index.ts` | `features/purchase/index.ts` |

Exceptions — these keep the name their tool expects, never renamed by hand:
- Entry and tool files keep tool names: `src/main.tsx`, `index.html`, `vite.config.ts`, `vitest.config.ts`, `wdio.conf.ts`, `src-tauri/tauri.conf.json`, `src-tauri/build.rs`, `src-tauri/src/main.rs`, `src-tauri/src/lib.rs`, `mod.rs`.

Existing kebab-case files are legacy drift: new files follow this table, but never rename an
existing file as a side effect of other work. Renames are their own refactor change (move the
file, update every import, move its spec), and the developer starts it.

## Layout

- _Max content width: e.g. `1440px`, centered, horizontal padding per spacing tokens._
- _Breakpoints: e.g. mobile < 640 / tablet < 1024 / desktop._
- No horizontal scroll at any breakpoint; base font ≥ 16px on mobile.

## Typography

- _Font family loaded once (bundled font files — no CDN, the CSP blocks remote fonts), exposed as a token._
- _Define the scale: heading / body / caption levels with weight and size tokens._

## Components

For each core component (buttons, cards, inputs, badges, tables, navbars), follow
the spec in `context/ui-context.md` exactly. Required interaction states for anything
interactive: default, hover, focus-visible, disabled, loading. Required data
states for anything async: loading, empty, error, success.

## Accessibility (blocking)

- Text contrast ≥ 4.5:1; visible focus styles; full keyboard reachability.
- Semantic HTML first; alt text on images; labels on inputs; aria only where
  semantics can't express it.
- Touch targets ≥ 44×44px; controls disabled while their async action runs.

## Motion and performance

- Respect `prefers-reduced-motion`.
- Images: responsive sizes, modern formats, lazy-load below the fold.
- Prevent layout shift: reserve space for async content.

## Do not

- Use raw utility color classes where a token exists.
- Introduce a new visual pattern when the registry already has one for the job.
- Add a component library or icon set not listed in `context/ui-context.md`.
- Import `@tauri-apps/api` or a plugin package outside `src/shared/ipc/`.
- Use inline `style` attributes or remote assets (fonts, images, scripts) — the CSP blocks them.
