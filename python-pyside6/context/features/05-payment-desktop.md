# Feature 05 — Payments & Invoices (Desktop)

- Feature ID: FEAT-05
- Status: todo
- Depends on: FEAT-01 (shell), FEAT-02 (auth — guarded main screen)
- App: `python-pyside6`
- Prototype: pending

> Build it with "build FEAT-05"; `/review 05` records what works.

## Goal

Give authenticated users a payments surface on the `payments` screen: list payments (filter
by status), create a payment, refund a payment, and list + pay invoices — all loaded on
worker threads from the backend payment API via the typed client.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The `payments` screen opens behind the auth gate (unauthenticated → `sign_in`).
- [ ] The payment list (`QTableView` + `QAbstractTableModel`) paginates and filters by
      `status` (counts from `meta`).
- [ ] Creating a payment validates with a pydantic form model, posts to `POST /payments`,
      reloads the list, and shows success/error feedback; server field errors map onto inputs.
- [ ] Refunding a payment confirms in a dialog, calls `POST /payments/:id/refund`, and reloads.
- [ ] The invoice list paginates/filters by `status`; Pay confirms, calls
      `PATCH /invoices/:id/pay` and reloads.
- [ ] Loading, error, and empty states render on every list/form; submit and row actions are
      disabled while their request runs (no double submit).
- [ ] All HTTP flows through `repositories/payment_repository.py` via the service and
      viewmodel; responses typed via `models/payment.py`; no HTTP in views or viewmodels.
- [ ] All labels localized (en/ru/uz); money formatted with `QLocale`, never by hand.
- [ ] Tokens-only styling, a11y, GUI thread never blocked, lint, typecheck, build, and tests
      pass.

## Contract

### Consumed API

Base `/api/v1`, envelope `{ success, data, meta? }`; Bearer access token attached by the client.

- `GET /payments?page&limit&status` → paginated `Payment[]` with `meta`.
- `POST /payments` → `Payment`.
- `POST /payments/:id/refund` (`{ amount }`) → `Payment`.
- `GET /invoices?page&limit&status` → paginated `Invoice[]`.
- `PATCH /invoices/:id/pay` → `Invoice`.

### UI / components used

- `features/payment/views/{payment_list,payment_create_form,invoice_list,refund_dialog}.py`.
- `shared/widgets/*` (table view styling, card, text field with error line, combo box, button
  variants, confirm dialog for refund/pay, badge, loading / empty / error placeholders, toast,
  pager); the main shell; icons from the chosen set.

## Notes

### Scope

- **Payments screen** (`features/payment/views/payments_view.py`, screen `payments` in the
  main shell) — composes the payments list, the create form, and the invoices
  list and binds them to the viewmodel.
- **Payment list** (`views/payment_list.py`) — paginated, filterable by `status`; per-row
  refund action.
- **Payment create form** (`views/payment_create_form.py`) — amount/currency/description
  validated by `CreatePaymentForm` (pydantic, `models/payment.py`); amounts are `Decimal`,
  never `float`.
- **Refund dialog** (`views/refund_dialog.py`) — amount (≤ the refundable amount) + confirm.
- **Invoice list** (`views/invoice_list.py`) — paginated, filterable by `status`; per-row
  Pay action.
- **Viewmodel** (`viewmodels/payments_viewmodel.py`) — `load_payments(query)`,
  `create_payment(form)`, `refund_payment(id, amount)`, `load_invoices(query)`,
  `pay_invoice(id)`; mutations reload the relevant list; item models `PaymentTableModel` and
  `InvoiceTableModel`.
- **Service / repository / models** — `services/payment_service.py`,
  `repositories/payment_repository.py`, `models/payment.py` (`Payment`, `Invoice`,
  `CreatePaymentDto`, `PaymentListQuery`, `InvoiceListQuery`).
- Loading / error / empty / success states; status badges via existing semantic tokens.
- Out of scope: a real payment-gateway integration, checkout/redirect flows (any external
  redirect opens in the OS browser via `QDesktopServices.openUrl`), webhooks (server-side).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
