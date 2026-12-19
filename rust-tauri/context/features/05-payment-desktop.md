# Feature 05 — Payments & Invoices (Desktop)

- Feature ID: FEAT-05
- Status: todo
- Depends on: FEAT-01 (shell), FEAT-02 (auth — guarded dashboard surface)
- App: `rust-tauri`
- Prototype: pending

> Build it with "build FEAT-05"; `/review 05` records what works.

## Goal

Give authenticated users a payments surface on `/payments`: list payments (filter by
status), create a payment, refund a payment, and list + pay invoices — all through
TanStack Query against the backend payment API through typed core commands.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `/payments` renders behind the auth guard (unauthenticated → `/sign-in`).
- [ ] The payment list paginates and filters by `status` (counts from `meta`).
- [ ] Creating a payment validates with Zod, calls `payment_create` (`POST /payments`), invalidates the list,
      and shows success/error via toast; server field errors map onto inputs.
- [ ] Refunding a payment confirms, calls `payment_refund` (`POST /payments/:id/refund`), and
      refetches; the core rejects a non-positive amount before any HTTP call.
- [ ] The invoice list paginates/filters by `status`; Pay calls `invoice_pay`
      (`PATCH /invoices/:id/pay`) and refetches.
- [ ] Loading, error, and empty states render on every list/form.
- [ ] All data flows through `queries/payment.queries` → `api/payment.api` →
      `shared/ipc/payment.ts`; results typed via `types/payment.types`; no `invoke` or `fetch`
      in components.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only styling, a11y, secure IPC (`shared/ipc` only, every command listed in
      `build.rs` + `capabilities/main.json`, strict CSP, no `dangerous*` key), UI lint +
      typecheck, `cargo fmt --check` + `cargo clippy -- -D warnings`, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1`, envelope `{ success, data, meta? }`; called by the core, which attaches the
Bearer access token.

- `GET /payments?page&limit&status` → paginated `Payment[]` with `meta`.
- `POST /payments` → `Payment`.
- `POST /payments/:id/refund` (`{ amount }`) → `Payment`.
- `GET /invoices?page&limit&status` → paginated `Invoice[]`.
- `PATCH /invoices/:id/pay` → `Invoice`.

### Core commands

`commands/payment.rs` → `services/payment.rs` → `http/payment.rs`, typed in `src/shared/ipc/payment.ts`; each
listed in `build.rs` and `capabilities/main.json`.

- `payments_list { page, limit, status? }` → `Paginated<Payment>`.
- `payment_create { amount, currency, description? }` → `Payment`.
- `payment_refund { id, amount }` → `Payment`.
- `invoices_list { page, limit, status? }` → `Paginated<Invoice>`.
- `invoice_pay { id }` → `Invoice`.

### UI / components used

- `features/payment/components/{payment-list,payment-create-form,invoice-list}`.
- `shared/components/ui/*` (`table`, `card`, `input`, `field`, `select`, `button`,
  `dialog`/`alert-dialog` for refund/pay confirm, `badge`, `skeleton`, `empty`, `toaster`);
  widgets `pager`; `shared/hooks/usePagination`; `DashboardLayout`; `lucide-react` icons.

## Notes

### Scope

- **Payments page** (`features/payment/pages/payments-page`, route `/payments` under
  `DashboardLayout`) — orchestrates the payments list, the create form, and the invoices
  list; owns data fetching.
- **Payment list** (`components/payment-list`) — paginated, filterable by `status`; per-row
  refund action.
- **Payment create form** (`components/payment-create-form`) — Zod-validated
  (`validators/payment.validator`) amount/currency/description; create mutation.
- **Invoice list** (`components/invoice-list`) — paginated, filterable by `status`; per-row
  Pay action.
- **Queries** (`queries/payment.queries`) — `usePayments`, `useCreatePayment`,
  `useRefundPayment`, `useInvoices`, `usePayInvoice`; mutations invalidate the relevant
  lists. Typed via `types/payment.types` (`Payment`, `Invoice`, `CreatePaymentDto`,
  `PaymentListQuery`, `InvoiceListQuery`); fetched via `api/payment.api`
  (→ `shared/ipc/payment.ts`).
- **Core** — `commands/payment.rs`, `services/payment.rs` (validates amount, currency and
  status enums; money is an integer in minor units, never a float), `http/payment.rs`.
- Loading / error / empty / success states; status badges via existing semantic tokens.
- Out of scope: a real payment-gateway integration, checkout/redirect flows (any external
  redirect opens in the OS browser via the validated `open_external` command), webhooks
  (server-side).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
and `src-tauri/test/` (§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
