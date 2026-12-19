# API Context — Backend Surface (Consumed)

Machine-readable contract for the **backend API this desktop app consumes**: the
envelope it must unwrap, the auth model it implements, shared conventions, and the
living registry of endpoints the app actually calls. `context/api-rules.md` says how to
talk to the backend; this file IS the contract. This app does not own the backend —
it is a client. Keep this consistent with `context/architecture.md`.

> Tauri commands (`#[tauri::command]`, called through `src/shared/ipc/`) are a **separate
> internal surface** between the UI and the Rust core — they are not this HTTP contract.
> The command surface is `src-tauri/build.rs` + `src-tauri/capabilities/main.json` (what
> exists and what is allowed) and `src/shared/ipc/` (its types); the registry below maps
> each endpoint to the command that calls it.

## Response envelope (every endpoint, no exceptions)

The backend returns this envelope; the core's HTTP layer (`src-tauri/src/http/envelope.rs`)
unwraps it, and the UI only ever sees typed `data` or a rejected typed error.

```rust
// success: { "success": true, "data": …, "meta": … }
#[derive(Deserialize)]
struct SuccessResponse<T> {
    data: T,
    meta: Option<PaginationMeta>,   // present on paginated lists
}

// error: { "success": false, "error": { … } }
#[derive(Deserialize)]
struct ErrorBody {
    code: String,
    message: String,
    fields: Option<HashMap<String, Vec<String>>>,
}

// field names as the backend sends them
#[derive(Deserialize, Serialize)]
#[serde(rename_all = "camelCase")]
struct PaginationMeta { page: u32, limit: u32, total: u64, total_pages: u32 }
```

What a command hands to the UI (`src/shared/ipc/`):

```ts
// resolved: typed data; lists resolve as Paginated<T>
interface Paginated<T> { items: T[]; meta: PaginationMeta }
interface PaginationMeta { page: number; limit: number; total: number; totalPages: number }

// rejected: AppError serialised by the core, rethrown as IpcError
interface IpcErrorShape { code: string; message: string; fields?: Record<string, string[]> }
```

The error is an **object** (`{ code, message, fields? }`), not a bare string. UI
copy/branching keys off `error.code`, not the message text (messages are i18n). Errors the
core raises itself (network down, timeout, invalid argument, credential store unavailable)
use the same shape with their own codes (`NETWORK_ERROR`, `TIMEOUT`, `VALIDATION_ERROR`,
`STORAGE_ERROR`, `UNAUTHENTICATED`).

## Auth model

- Mechanism: **JWT** — the core sends the access token as a **Bearer** token in the
  `Authorization` header. Access token is short-lived; a refresh token mints new
  access tokens. Login supports email/phone + password, OAuth, and 2FA (the backend
  drives the flow; the UI renders the steps).
- **Secure token storage:** the refresh token is stored in the OS credential store through
  the `keyring` crate (`src-tauri/src/storage/token_store.rs`), **not** in
  `localStorage`/`sessionStorage`, a plain file or a plugin store. The access token and a
  pending 2FA token live in core memory (`AppState`). No token is ever passed to the webview.
- **Refresh handling:** the core's HTTP client intercepts `401` (expired access token),
  refreshes once, and retries; a failed refresh clears the session and the stored token and
  emits the `auth:session-expired` event, on which the UI routes to login.
- **Authorization:** the backend enforces roles/permissions. The UI hides or
  disables controls by role for UX only — it never relies on the client for enforcement.

## Pagination convention

- Query params: `?page=1&limit=20`. `page` ≥ 1 (default 1), `limit` 1–100 (default 20).
  List commands take `{ page, limit, …filters }` and validate them in the service.
  List screens extend this with their own validated filters.
- Response: `meta: { page, limit, total, totalPages }`. Query hooks page from day one
  (infinite or paged), never load-all.

## Validation convention

- The UI validates **form input before calling a command** and **command results on
  receipt** (defensive parsing into the feature's `types`). Schemas live in
  `features/<name>/validators`.
- The core validates **every command argument** in the service (the webview is untrusted)
  and deserialises backend responses into typed DTOs; a body that does not parse is an
  `AppError`, never passed through.
- On a `400`, surface field errors from `error.fields` next to the matching form
  fields, and `error.message` as the summary.

## Networking conventions

- Base URL comes from core config (`API_BASE_URL`, read once in `src-tauri/src/state.rs`),
  never hardcoded per call and never taken from the webview.
- All calls go through the core's shared HTTP client (`src-tauri/src/http/client.rs`) — no
  `fetch` in the UI, no second `reqwest::Client`.
- Requests carry a timeout; `https` only in release builds.
- Standard status handling: `200/201` success, `400` validation, `401` re-auth,
  `403` forbidden, `404` not found, `409` conflict, `5xx` generic retry/toast.

## Consumed-endpoint registry (living document)

Updated by the build with every backend endpoint the app calls; checked before adding
a new call (reuse the existing `http/` function > duplicate); audited by /review. One
row per backend `/api/v1` endpoint this app consumes.

| Method | Path | Auth | Feature | Used by (command → query/page) |
| --- | --- | --- | --- | --- |
| _(empty — first row added by the first feature that calls the API)_ |

## Invariants

1. No backend call outside the core's HTTP client; no call that isn't in this registry.
2. No UI code consumes the raw envelope — the core unwraps to typed `data`
   or returns a typed error.
3. Types shared between the api / queries / pages layers are defined once in the
   feature's `types/` and imported — never duplicated by hand. The Rust DTO in `http/` and
   the TS type describe the same shape; change both in the same commit.
4. Auth tokens are never logged, never returned by a command, and never touch web storage.
