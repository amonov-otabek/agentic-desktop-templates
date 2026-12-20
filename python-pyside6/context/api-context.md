# API Context — Backend Surface (Consumed)

Machine-readable contract for the **backend API this desktop app consumes**: the
envelope it must unwrap, the auth model it implements, shared conventions, and the
living registry of endpoints the app actually calls. `context/api-rules.md` says how to
talk to the backend; this file IS the contract. This app does not own the backend —
it is a client. Keep this consistent with `context/architecture.md`.

> OS integration (credential store, tray, notifications, deep links) is a **separate local
> surface** reached through Qt and `keyring` — it is not this HTTP contract and is not listed
> in this registry.

## Response envelope (every endpoint, no exceptions)

The backend returns this envelope; the API client (`core/network`) unwraps it and
feature code only ever sees typed `data` or a raised typed error.

```python
from typing import Generic, Literal, TypeVar

from pydantic import BaseModel

T = TypeVar("T")


class PaginationMeta(BaseModel):
    page: int
    limit: int
    total: int
    total_pages: int            # the backend's key for this field is set at /setup (alias if camelCase)


class SuccessResponse(BaseModel, Generic[T]):
    success: Literal[True]
    data: T
    meta: PaginationMeta | None = None      # present on paginated lists


class ErrorBody(BaseModel):
    code: str
    message: str
    fields: dict[str, list[str]] | None = None


class ErrorResponse(BaseModel):
    success: Literal[False]
    error: ErrorBody
```

The error is an **object** (`{ code, message, fields? }`), not a bare string. UI
copy/branching keys off `error.code`, not the message text (messages are i18n).
The client raises it as `ApiError(status, code, message, fields)` (`core/error/app_error.py`).

## Auth model

- Mechanism: **JWT** — the app sends the access token as a **Bearer** token in the
  `Authorization` header. Access token is short-lived; a refresh token mints new
  access tokens. Login supports email/phone + password, OAuth, and 2FA (the backend
  drives the flow; the app shows the steps).
- **Secure token storage:** the refresh token is stored in the OS credential store via
  `keyring` (`core/storage/token_store.py`), **not** in `QSettings`, a file or SQLite. The
  access token lives in memory only. If the platform has no credential store
  or it is locked or fails (any `keyring.errors.KeyringError`, of which `NoKeyringError` is one),
  the session lasts until the app closes and the user is told.
- **Refresh handling:** the API client catches `401` (expired access token), refreshes once
  — single-flight: concurrent workers wait for the same refresh — and retries the request
  once; a failed refresh clears the tokens and raises `SessionExpiredError` — the auth session
  (a `QObject` on the GUI thread) emits `session_expired` and the main window navigates to
  sign-in. The client itself never calls the navigator (it runs on a worker). A `403` never
  ends the session.
- **Authorization:** the backend enforces roles/permissions. The app hides or
  disables UI by role for UX only — it never relies on the client for enforcement.

## Pagination convention

- Query params: `?page=1&limit=20`. `page` ≥ 1 (default 1), `limit` 1–100 (default 20).
  List screens extend this with their own validated filters.
- Response: `meta: { page, limit, total, total_pages }`. List viewmodels page from day one
  (one page in the item model at a time), never load-all.

## Validation convention

- The app validates **form input before sending** and **API responses on receipt**
  (pydantic v2 models in the feature's `models/`).
- On a `400`, surface field errors from `error.fields` next to the matching form
  fields, and `error.message` as the summary.

## Networking conventions

- Base URL comes from typed config (`APP_API_BASE_URL` through `core/config/settings.py`),
  never hardcoded per call; `https://` only in a frozen / production build.
- All calls go through the shared typed API client, from repositories, on a worker thread —
  no `httpx` call in a view, a viewmodel or a slot.
- Every request has connect / read timeouts; TLS verification is always on.
- Standard status handling: `200/201` success, `400` validation, `401` re-auth,
  `403` forbidden, `404` not found, `409` conflict, `5xx` and network failures → a typed
  error with a generic retry message.

## Consumed-endpoint registry (living document)

Updated by the build with every backend endpoint the app calls; checked before adding
a new call (reuse the existing repository method > duplicate); audited by /review. One
row per backend `/api/v1` endpoint this app consumes.

| Method | Path | Auth | Feature | Used by (repository/screen) |
| --- | --- | --- | --- | --- |
| _(empty — first row added by the first feature that calls the API)_ |

## Invariants

1. No backend call outside the typed API client; no call that isn't in this registry.
2. No feature code consumes the raw envelope — the client unwraps to typed `data`
   or raises a typed error.
3. Models shared between the repository / service / viewmodel layers are defined once in the
   feature's `models/` and imported — never duplicated by hand.
4. Auth tokens are never logged and refresh tokens never touch `QSettings`, files or SQLite.
