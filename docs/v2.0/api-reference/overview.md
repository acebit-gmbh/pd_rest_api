# API Reference Overview

## Base URL

All v2.0 API endpoints are available at:

```
https://<YOUR_SERVER>:8714/v2.0/
```

Replace `<YOUR_SERVER>` with your Password Depot Server's hostname or IP address. The default port is **8714**.

### Entry Icons

An entry or folder shows one of two kinds of icon.

**Standard icons.** The 135 icons that ship with Password Depot are served at a separate path outside the API version prefix:

```
https://<YOUR_SERVER>:8714/file/<filename>
```

Each entry and folder has an `icon` field that names one of them - always `ico0.svg` to `ico134.svg`. **No authentication is required** for these requests, and from Server 20.0.0 on the path serves nothing else: only `GET` and `HEAD`, only those 135 names (in any letter case), as `image/svg+xml`; any other name answers `404`. The files are single-colour SVG templates that take their colour from the page (`currentColor`), so a client may just as well bundle its own set and use `icon` only as the number.

**Example:** `https://<YOUR_SERVER>:8714/file/ico12.svg`

**Database icons.** *Server 20.0.0 and later.* Images that belong to one database - what the Windows client calls custom icons - are never served from `/file/`. They are per database, need a bearer token like everything else under `/v2.0/`, and travel as Base64 inside JSON; see [Database Icons](icons.md). An entry or folder that uses one names it in its `database_icon` field, and its `icon` field then names the standard icon to fall back on.

**Fallback chain.** Show the `database_icon` image when the field is not `null` and the image can be fetched; otherwise the standard icon named by `icon`; otherwise your client's own symbol for the item's `type`.

### Links to Entries and Folders

*Server 20.0.0 and later.* A link to an entry or a folder of a server database is a path outside the API version prefix, which the Password Depot client for Windows creates with its **Copy link** command:

```
https://<YOUR_SERVER>:8714/link/{database_id}/{item_id}
```

`database_id` is the `id` of the database and `item_id` the `id` of the entry or folder, each a UUID in lower case without braces. **No authentication is required** for this path.

**Example:** `https://<YOUR_SERVER>:8714/link/3f2b8c1e-5a7d-4e9b-9c21-6d0f4a8b7e12/9a4e1c77-2b3d-4f8a-b6e5-0c1d2e3f4a5b`

- **`GET`** answers `302 Found` with `Location: pd-server://<server name>:<port>/link/{database_id}/{item_id}`, an address that Password Depot opens: once the user has signed in, it selects the entry or folder, where the user has access to it. `<server name>` is the server's own name -- the server name in its settings, or the computer's DNS host name where none is set -- and `<port>` the port Password Depot clients connect to; the server builds the address from the two ids alone, whatever host name the request was sent to. The answer has no body (`Content-Length: 0`) and carries `Cache-Control: no-store` and `X-Robots-Tag: noindex`.
- **Nothing is looked up.** The server does not check whether the database or the item exists or who may see it, so its answer is the same in every case, and the request is not recorded in the audit trail. The link grants no access: Password Depot opens the database as the signed-in user, and that user's permissions decide whether the entry or folder is shown.
- **Only this exact form.** Any other path under `/link/` answers `400 Bad Request`: an id with upper-case letters or braces, a missing or an additional segment, a trailing slash, a query string (an empty `?` included) and a percent-encoded character alike.
- **`GET` only.** `POST`, `PUT`, `PATCH`, `DELETE` and `HEAD` answer `405 Method Not Allowed` with `Allow: GET`. `OPTIONS` is answered as a CORS preflight, as on every path.
- **Mirror servers** answer the same way, with their own name and port in the address.

## Authentication

All endpoints require an `Authorization: Bearer <token>` header, **except**:

- `POST /v2.0/auth/login` -- obtain a token (supports `standard`, `sspi`, `negotiate`, `oidc`, and `azure` auth methods)
- `POST /v2.0/auth/webauthn/begin` -- begin a WebAuthn/Passkey authentication
- `POST /v2.0/auth/webauthn/complete` -- complete a WebAuthn/Passkey authentication
- `GET /v2.0/auth/oidc` -- discover OIDC providers

Include the header on every authenticated request:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

The token expires after a period of inactivity, and each successful request resets the timer. From Server 20.0.0 the period is the server's **Disconnect after inactivity** policy as it applies to the user, 60 minutes by default; earlier servers use 10 minutes. See [Token Lifetime](authentication.md#token-lifetime).

From Server 20.0.0, maintained native clients must also send `X-PD-Client` on every request, for example `android; version=20.0.0; build=123`. The server checks its **Allowed client platforms** policy for that platform at login, on OIDC discovery (`GET /auth/oidc`) and on authenticated requests; new sessions retain the login platform. An Android client the policy does not allow receives `403` with `error.code: 4036`; other platforms it does not allow receive a plain `403`. The server's **Minimum client version** policy compares the declared `version` at login and on authenticated requests, for every platform but `web`: a client below it receives `403` with `error.code: 4037`. The header is allowed in CORS preflight. See [Client Identity and Supported Clients](authentication.md#client-identity-and-supported-clients) for valid platforms, the optional login-body identity and compatibility behavior.

From Server 20.0.0, an app that syncs a database through the [client channel](channel.md) also declares the protocol it speaks, as `client.protocol` in the login or WebAuthn-begin body; the sign-in's answer then carries `client_protocol` and the account's `id`. A number the server does not speak answers `403` with `error.code: 4039`. See [Client Protocol](authentication.md#client-protocol).

From Server 20.0.0, the server's **Allowed network addresses** policy is checked at login and again on every authenticated request, against the address the request comes from; a request from an address it does not allow answers `401`. See [Address Restrictions](authentication.md#address-restrictions).

## Request Format

- All request bodies must be **JSON** with `Content-Type: application/json`
- Every request body must state its size in a `Content-Length` header. A request that carries a `Transfer-Encoding` header - whether or not it also sends a `Content-Length` - is refused with `411 Length Required` before the body is read (*Server 20.0.0 and later*); see [Length required (`411`)](#http-status-codes) below
- Character encoding: **UTF-8**
- Query parameters are passed in the URL
- A change of a [policy document](policies.md), and its [preview](policies.md#preview-a-change), names the revision it is made against in an `If-Match` header (*Server 20.0.0 and later*)
- Where a database asks for the user's reason, the read of an entry's values, the read of its one-time code and a delete carry the reason in an `X-PD-Reason` header, Base64 of its UTF-8 text, which the CORS preflight allows (*Server 20.0.0 and later*); see [A Reason for Reading or Deleting](entries.md#users-reason)
- The binary content upload (`PUT .../entries/{id}/content`) handles documents and, from Server 20.0.0, certificate public/private files. A [database icon](icons.md#upload-icon) is uploaded as JSON, with the image as Base64 in the `data` field - there is no multipart or binary icon upload

## Response Format

All responses are returned as **JSON** with native types:

- Booleans: `true` / `false` (not `"1"` / `"0"` as in v1.0)
- Integers: `42` (not `"42"`)
- Dates: ISO 8601 format (e.g., `"2024-11-20T16:45:00.000Z"`)

### Cache Headers

Every API response includes the headers `Cache-Control: no-store` and `Pragma: no-cache`. This applies to all `/v2.0` and `/v1.0` endpoints, `/file` and `/temp` downloads, the [links to entries and folders](#links-to-entries-and-folders) (`GET /link/...`), `OPTIONS` preflight responses, and JSON error responses. API responses can carry plaintext secrets (entry passwords, shared-secret values, second-password-decrypted fields), so they must never be written to a shared or browser disk cache. The shared-link HTML page (`GET /shared/...`) uses the slightly stricter `Cache-Control: no-cache, no-store`. These headers do not change any status code or response body.

## Pagination

All list endpoints support pagination via query parameters:

| Parameter | Type | Default | Allowed range | Description |
|-----------|------|---------|---------------|-------------|
| `offset` | integer | `0` | `>= 0` | Number of items to skip |
| `limit` | integer | `100` | `1..1000` | Maximum number of items to return |

**Validation rules:**

- Non-integer or overflowing values (e.g., `limit=abc`, `offset=9999999999999999999`) → `400 Bad Request`.
- `offset < 0` or `limit < 1` → `400 Bad Request`.
- `limit > 1000` is **silently clamped** to `1000`. The response echoes the clamped value (e.g., `"limit": 1000`) so clients can detect it. Iterate with multiple requests for larger result sets.

**Example request:**

```
GET /v2.0/databases?offset=0&limit=100
```

**Paginated response envelope:**

```json
{
  "data": [
    { "id": "...", "name": "..." },
    { "id": "...", "name": "..." }
  ],
  "total": 125,
  "offset": 0,
  "limit": 100
}
```

| Field | Type | Description |
|-------|------|-------------|
| `data` | array | Array of resource objects for the current page |
| `total` | integer | Total number of items across all pages |
| `offset` | integer | The offset used for this request |
| `limit` | integer | The **effective** limit used for this request (may differ from the request value if clamped) |

!!! tip "Fetching All Results"
    To retrieve all items, increment `offset` by `limit` until `offset >= total`:
    ```
    GET /v2.0/admin/users?offset=0&limit=100    → items 1-100
    GET /v2.0/admin/users?offset=100&limit=100  → items 101-125
    ```

## Error Format

On error, the server returns a JSON object with a nested `error` object:

```json
{
  "error": {
    "code": 404,
    "message": "Entry not found"
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `error.code` | integer | HTTP status code, or an application sub-code (see below) |
| `error.message` | string | Human-readable error description |
| `error.word` | string | *Server 20.0.0 and later.* On the [client channel](channel.md#words), on a [client protocol](authentication.md#client-protocol) refused at sign-in, and on a read or a delete refused because the user's [reason](entries.md#users-reason) is missing: a stable English word for the reason, never localized, for example `no session`, `protocol not supported` or `reason required`. Match it, never `message`. Absent from every other answer |

Some responses add members to `error`. `459` and `460` from `POST /auth/login` carry the boolean `error.trust_device_possible` (Server 20.0.0 and later; see [Trusted Devices](authentication.md#trusted-devices)). The [policy routes](policies.md#errors) carry their reply object as `error.policy` on the answers the policies decide (Server 20.0.0 and later). The [client channel](channel.md#the-error-object) carries `error.word` and, where it asks a client to wait, `error.retry_after` in seconds beside a `Retry-After` header, and a mirror server's refusal of an editing hint `error.principal`; a sign-in refused `4039` carries `error.word` and `error.protocol` with the lowest and highest protocol the server speaks (Server 20.0.0 and later). Clients must ignore members of `error` they do not know.

!!! note "Difference from v1.0"
    v1.0 used a flat format: `{"code": 404, "error": "..."}`. v2.0 uses a nested structure: `{"error": {"code": 404, "message": "..."}}`.

!!! note "Application sub-codes in `error.code`"
    `error.code` usually equals the HTTP status, but it may carry an application sub-code (`>= 1000`) that conveys a finer, machine-readable reason. The **HTTP status is authoritative** for the response class (for example, whether a token was issued); `error.code` only refines it. Always match the numeric code, never the localized message. A client must not infer a specific reason from a sub-code it does not recognise: show a neutral message rather than the reason a plain status would imply -- an unrecognised `401` sub-code on login does not mean the password was wrong.

    | Sub-code | HTTP | Constant | Meaning |
    |:--------:|:----:|----------|---------|
    | `4001` | `400` | `PD_ERRCODE_TOTP_SECRET` | Entry `totp` write: `secret` is not strict Base32 of 16 to 128 characters, or yields no code |
    | `4002` | `400` | `PD_ERRCODE_TOTP_ALGORITHM` | Entry `totp` write: `algorithm` is not `SHA1`, `SHA256` or `SHA512` |
    | `4003` | `400` | `PD_ERRCODE_TOTP_DIGITS` | Entry `totp` write: `digits` outside `6` to `8` |
    | `4004` | `400` | `PD_ERRCODE_TOTP_PERIOD` | Entry `totp` write: `period` outside `15` to `120` |
    | `4005` | `400` | `PD_ERRCODE_TOTP_SHAPE` | Entry `totp` write: wrong shape (`{}`, an unknown member, a wrong JSON type, or no `secret` where one is required) |
    | `4006` | `400` | `PD_ERRCODE_TOTP_ENTRY_TYPE` | Entry `totp` write: the entry's type cannot carry a one-time code written over REST |
    | `4007` | `400` | `PD_ERRCODE_ICON_ASSIGNMENT` | Entry or folder `POST` / `PATCH`: `image_custom`, `image_index` and `image_name` do not name a usable icon; nothing was written |
    | `4008` | `400` | `PD_ERRCODE_ICON_IMAGE` | `POST /databases/{db}/icons`: `data` is not a usable PNG |
    | `4009` | `400` | `PD_ERRCODE_ENTRY_TYPE_NOT_ALLOWED` | Entry `POST`, or a `PATCH` that changes the entry's `type`: the database's policy **Allowed entry types** does not allow that type; nothing was written (see [Allowed Entry Types](entries.md#allowed-entry-types)) |
    | `4012` | `401` | `PD_ERRCODE_2FA_EMAIL_SEND_FAILED` | Login: e-mail two-factor authentication is required, but the server cannot send the verification e-mail |
    | `4013` | `401` | `PD_ERRCODE_2FA_EMAIL_MISSING` | Login: e-mail two-factor authentication is required, but the account has no e-mail address |
    | `4015` | `401` | `PD_ERRCODE_ALREADY_SIGNED_IN` | Login (`POST /auth/login`, `POST /auth/webauthn/complete`): the account is signed in elsewhere: the server's **Second sign-in of the same user** policy refuses another session, or the account has a Server Manager session; only after the credential, and the second factor where one is asked, was accepted. Not counted towards the IP lockout or against the account |
    | `4017` | `401`, `400` | `PD_ERRCODE_SIGN_IN_METHOD_OFF` | Login: the sign-in method is switched off on the server for every account (left out of the **Allowed sign-in methods** value enforced at server scope) -- `401` from `POST /auth/login`, `400` from `POST /auth/webauthn/begin`; the same answer for every user name. A method or an address not allowed for one account keeps `error.code = 401` |
    | `4030` | `403` | `PD_ERRCODE_SECOND_PASSWORD_READ_ONLY` | The item is protected by a second password and cannot be changed in this version, or the request sets, changes or removes a second password (`X-New-Second-Password`); nothing was written. Reading the item still works, except for an [entry of a converted database](entries.md#second-password-protection) that the server does not open, whose read answers `4030` too |
    | `4031` | `403` | `PD_ERRCODE_INVALID_SECOND_PASS` | Wrong or missing second password; a generic access-denied `403` keeps `error.code = 403` |
    | `4032` | `403` | `PD_ERRCODE_LICENSE_LIMIT` | `POST /admin/users`: the server's licensed number of users is reached |
    | `4033` | `403` | `PD_ERRCODE_TOTP_READ_REQUIRED` | Entry `PATCH` with a `totp` key: read permission on the entry is required as well; a `PATCH` without a `totp` key answers a plain `403` |
    | `4034` | `403` | `PD_ERRCODE_ICON_QUOTA` | `POST /databases/{db}/icons`: the database cannot hold another icon |
    | `4035` | `403` | `PD_ERRCODE_ITEM_LOCKED` | `DELETE`, `PATCH` or `/move` of an entry or folder, or `PUT /databases/{db}/entries/{id}/content`: the item -- on a folder `DELETE`, also something inside the folder -- is locked for editing by another user's app; nothing was deleted, moved or written |
    | `4036` | `403` | `PD_ERRCODE_ANDROID_DISABLED` | The **Allowed client platforms** policy refuses the Android client, for the whole server or for the user or one of the user's groups (the message says which); applies at login, on OIDC discovery (`GET /auth/oidc`) and on authenticated requests |
    | `4037` | `403` | `PD_ERRCODE_CLIENT_OUTDATED` | The version the client declares is below the server's **Minimum client version** policy, or it declares none where a minimum applies; at login and on authenticated requests of a session, never for the `web` platform or a long-lived API token |
    | `4038` | `403` | `PD_ERRCODE_ADMIN_PASSWORD_RULES` | Login of the built-in administrator with `auth: standard`: the right password, set with the server's key tool, does not meet the server's account password policies; replace it in the Server Manager or with `pd_keys password`. Not counted towards the IP lockout or against the account |
    | `4039` | `403` | `PD_ERRCODE_PROTOCOL` | At sign-in, a `client.protocol` the server does not speak (`error.word` `protocol not supported`, the numbers it speaks in `error.protocol`); on a [client channel](channel.md) route, a client-scope session that declared no protocol (`error.word` `protocol required`). Not counted towards the IP lockout or against the account |
    | `4041` | `404` | `PD_ERRCODE_NO_ONE_TIME_CODE` | The entry has no one-time code; a `404` for an entry that does not exist keeps `error.code = 404` |
    | `4042` | `404` | `PD_ERRCODE_ICON_NOT_FOUND` | `GET /databases/{db}/icons/{icon_id}`: no usable icon with that id in this database; a `404` for a database that does not exist keeps `error.code = 404` |
    | `4091` | `409` | `PD_ERRCODE_IDENTITY_LINKED` | `POST /admin/users` or `PATCH /admin/users/{id}`: another account already holds the identity in `idp` and `idp_user_id`; nothing was created or changed. A name conflict keeps `error.code = 409` |
    | `4131` | `413` | `PD_ERRCODE_ICON_TOO_LARGE` | `POST /databases/{db}/icons`: too many bytes, too many pixels, or too large a stored record |

    *Changed in Server 20.0.0.* `4001` to `4008`, `4012`, `4013`, `4015`, `4017`, `4030`, `4032` to `4039`, `4041`, `4042`, `4091` and `4131` are new. `4039` belongs to [Client Protocol](authentication.md#client-protocol) and the [client channel](channel.md): update the app, or sign in again with a protocol the server speaks; do not retry the same request. `4030` belongs to [Second Password Protection](entries.md#second-password-protection): treat it as "this item is read-only" -- show the item read-only, offer no action that sets a second password, do not ask for the second password again (that is `4031` alone) and do not retry. `4091` belongs to [Directory Binding](users.md#directory-binding) and is the first sub-code of the `409` family. `4035` belongs to [Delete Entry](entries.md#delete-entry), [Delete Folder](folders.md#delete-folder), [Update Entry](entries.md#update-entry), [Move Entry](entries.md#move-entry), [Update Folder](folders.md#update-folder), [Move Folder](folders.md#move-folder) and [Upload Document or Certificate Content](entries.md#upload-document-content). An item is locked for editing only by an app that locks an item while its user edits it, an older client that does not use the [client channel](channel.md); the Windows client does not lock items, so an entry or folder open for editing there does not block a REST write. `4007`, `4008`, `4034`, `4042` and `4131` belong to [Database Icons](icons.md#sub-codes); `4131` is the first sub-code of the `413` family. Earlier servers answer the two e-mail two-factor conditions with `401` and `error.code` `401`. `4001` to `4006` (see [One-Time Code Settings](entries.md#one-time-code-settings)) are the first sub-codes of the `400` family: a client that recognised a bad request by `error.code == 400` must widen that test to the HTTP status.

## Error Codes

| Code | Name | Description |
|:----:|------|-------------|
| `400` | Bad Request | Invalid request body, missing required fields, or malformed parameters or headers, for example (*Server 20.0.0 and later*) an `X-PD-Reason` that holds no reason |
| `401` | Unauthorized | Invalid credentials, expired token, or missing `Authorization` header |
| `403` | Forbidden | Insufficient permissions, a disabled client platform, a client version below the server's minimum, a built-in administrator password that does not meet the account password policies, or (*Server 20.0.0 and later*) a change to a database that accepts no changes at the moment or to an item that the database keeps read-only, with `error.code: 403` - reading it still works; Android disabled uses `error.code: 4036`, an outdated client `error.code: 4037`, a built-in administrator password to be replaced `error.code: 4038`, a change of an item protected by a second password `error.code: 4030`, a client protocol the server does not speak at sign-in, or a [client channel](channel.md) route of a client-scope session that declared none, `error.code: 4039` (*Server 20.0.0 and later*). A read of an entry's values or a delete without the reason the database asks for answers `403` with `error.code: 403` and `error.word: reason required` (*Server 20.0.0 and later*; see [A Reason for Reading or Deleting](entries.md#users-reason)). Also a change sent to a [mirror server](mirror.md), with `error.code: 403`, and (*Server 20.0.0 and later*) every request to a server that is handing over to its mirror or has been replaced by another primary server, with `error.code: 403` and a message that says so |
| `404` | Not Found | The requested resource (database, entry, folder, user, etc.) does not exist. *Server 20.0.0 and later:* also, in a client-scope session, every route under `/v2.0/databases/{db_id}` of a database an administrator has disabled (see [Disabled Databases](databases.md#disabled-databases)) |
| `409` | Conflict | Resource conflict (e.g., duplicate name, concurrent modification); a directory identity another account holds uses `error.code: 4091` |
| `410` | Gone | A `/v1.0/` path on Server 20.0.0 or later: REST API v1.0 was removed |
| `411` | Length Required | The request carries a `Transfer-Encoding` header, whether or not it also sends a `Content-Length`. Chunked request bodies are not accepted, and `411` is answered even where `413` would otherwise apply |
| `412` | Precondition Failed | A [policy change](policies.md#revisions-etag-and-if-match), or its preview, names in `If-Match` a revision that is no longer the current one; nothing was changed |
| `413` | Payload Too Large | Request body over the limit: 1 MB for JSON bodies, 64 MB for document/certificate content; `4131` for an icon upload over its own, smaller limits; 64 KiB for a [policy change](policies.md#update-server-policy) or its preview, answered as a regular JSON error; (*Server 20.0.0 and later*) document/certificate content larger than the database's own limit, [`attachment_max_size`](databases.md#attachment-size-limit), answered as a regular JSON error |
| `428` | Precondition Required | A [policy change](policies.md#revisions-etag-and-if-match), or its preview, without `If-Match`, or with `If-Match: *` |
| `459` | TFA Not Activated | Two-factor authentication needs initial setup (the path of a QR code image, relative to the server's address, is returned in `error.message`) |
| `460` | TFA Code Required | A valid 6-digit 2FA code, or a trusted-device token the server accepts, must be provided to complete login |
| `500` | Internal Server Error | Unexpected server-side error |
| `501` | Not Implemented | Operation unsupported for this entry type; for example, one-time codes on `encrypted_file` or `certificate`. These entry types otherwise support REST access from Server 20.0.0. *Server 20.0.0 and later:* also every request for the contents of a database that the server holds but has not converted to the new format, with the message "This database is not available on this server: it has not been converted to the new format."; the database is still listed by `GET /v2.0/databases`. A `501` keeps its own message. Match the status, not the message. *Server 20.0.0 and later:* also a [client channel](channel.md#features-not-served) request this server does not serve, with `error.word` `not in this version`: hide the feature |
| `503` | Service Unavailable | A [policy change](policies.md#update-server-policy) cannot be made at the moment and was not made, or cannot be previewed at the moment; the same request may succeed later. *Server 20.0.0 and later:* also a change to a database's contents that the server could not write to the database file, with `error.code: 503` and the message "The database cannot be changed at the moment. Try again later."; nothing was written. Also a request for a database that is not available at the moment -- while the server converts its permissions, after an upgrade or for a database added later from an earlier version's file, or where it could not convert them, and on a [mirror server](mirror.md) while it brings its copy of the database up to date or cannot serve it --, with `error.code: 503` and the message "This database is not available at the moment. Try again later."; a request of the client channel with the word `not served`, or `busy` while a mirror server brings its copy up to date (see [Databases Not Available at the Moment](databases.md#databases-not-available-at-the-moment) for which requests). A change the database refuses for what the request asks (an id that exists already, a move the folder tree does not allow) answers `409` |

## HTTP Methods

| Method | Usage | Typical Response |
|--------|-------|------------------|
| `GET` | Retrieve a resource or list of resources | `200 OK` |
| `POST` | Create a new resource or perform an action (login, logout, move) | `201 Created` or `200 OK` / `204 No Content` |
| `PUT` | Full replacement of a resource's content (used for binary uploads) | `200 OK` |
| `PATCH` | Partial update of an existing resource | `200 OK` |
| `DELETE` | Remove a resource | `204 No Content` |

!!! note "Unsupported methods"
    *Server 20.0.0 and later:* `HEAD /file/<icon>` answers as `GET` does -- the status, `Content-Type`, `Content-Length` and the other headers -- without the body (see [Entry Icons](#entry-icons)). `HEAD` on every `/v2.0/` route, and on `/temp/` and `/shared/` paths, answers `405 Method Not Allowed` with `Allow: GET, POST, PUT, PATCH, DELETE, OPTIONS`, before any authentication, and `HEAD` on a `/v1.0/` path answers `410`. `HEAD` on a `/link/` path answers `405` with `Allow: GET` (see [Links to Entries and Folders](#links-to-entries-and-folders)). `PUT` on `/v2.0/databases/{db}/entries` and `/v2.0/databases/{db}/entries/{id}` answers `405` with `Allow: GET, POST, DELETE, PATCH`; `PUT` is taken by [`.../entries/{id}/content`](entries.md#upload-document-content) alone.

    The server responds with `405 Method Not Allowed` for any method outside the table above, per [RFC 7231 §4.1](https://datatracker.ietf.org/doc/html/rfc7231#section-4.1). If you receive a HEAD response with `Content-Length: 0`, that is the spec-compliant result of the server returning a 405 plus Indy stripping the body (HEAD responses MUST NOT include a message body, per [RFC 7231 §4.3.2](https://datatracker.ietf.org/doc/html/rfc7231#section-4.3.2)). `OPTIONS` is supported only as a CORS preflight -- it returns `204 No Content` with an empty body and the standard CORS headers.

!!! note "Path casing"
    v2.0 URL paths are **case-sensitive** (per [RFC 3986](https://datatracker.ietf.org/doc/html/rfc3986#section-6.2.2.1) and industry convention -- GitHub, Stripe, AWS, etc.). `/v2.0/me` works; `/v2.0/ME` returns `404 Not Found`. This makes WAF/proxy allowlists deterministic and log aggregation reliable. v1.0 retains case-insensitive matching for backward compatibility. HTTP header names, JSON field names, and query parameter names are not affected by this rule.

!!! note "Path slashes"
    A **trailing slash** is accepted and treated as equivalent to the same path without it -- `/v2.0/me` and `/v2.0/me/` both reach the profile endpoint. This is the standard REST convention.

    **Empty path segments in the middle** (e.g. `/v2.0//me`, `/v2.0/admin//users`) are **not** normalized and return `404 Not Found`. Per [RFC 3986 §3.3](https://datatracker.ietf.org/doc/html/rfc3986#section-3.3) a double slash is a distinct path from a single slash; automatically collapsing them would also create a WAF-bypass vector (a proxy that allowlists `/v2.0/users` but not `/v2.0/admin/users` could be bypassed by a server that silently normalizes `/v2.0/admin//users`). Always build your URLs with exactly one slash between segments.

!!! warning "Unknown sub-resources return 404"
    The router performs **strict** sub-resource validation. Any segment past what the endpoint documents causes `404 Not Found`, regardless of HTTP method. Examples:

    ```
    DELETE /v2.0/admin/users/{id}/tfa           -> 404
    DELETE /v2.0/admin/users/{id}/anything      -> 404
    POST   /v2.0/me/password/extra              -> 404
    GET    /v2.0/users/{id}/profile             -> 404
    GET    /v2.0/databases/{id}/search/foo      -> 404
    ```

    This guards against silent-drop bugs where a typo on a destructive call (e.g. `DELETE /admin/users/{id}/passkey` vs `/passkeys`) could target the wrong resource. Only the exact documented paths are accepted.

## HTTP Status Codes

| Code | Meaning | Description |
|:----:|---------|-------------|
| `200` | OK | Request succeeded; response body contains the result |
| `201` | Created | Resource was successfully created; response body contains the new resource |
| `204` | No Content | Request succeeded; no response body (used for DELETE and logout) |
| `400` | Bad Request | Client error in the request |
| `401` | Unauthorized | Authentication required or failed |
| `403` | Forbidden | Insufficient permissions, a disabled client platform, a database that accepts no changes at the moment, an item protected by a second password (`4030`), a change sent to a [mirror server](mirror.md), or (Server 20.0.0 and later) every request to a server that hands over or has been replaced |
| `404` | Not Found | Resource does not exist |
| `405` | Method Not Allowed | HTTP method not supported for this endpoint; `Allow` header lists supported methods |
| `408` | Request Timeout | The request headers stopped arriving part-way through; the connection is closed |
| `409` | Conflict | Resource conflict |
| `410` | Gone | REST API v1.0 path on Server 20.0.0 or later |
| `411` | Length Required | Request body sent with a `Transfer-Encoding` header, with or without a `Content-Length` |
| `412` | Precondition Failed | The revision in `If-Match` is not the current one (policy routes) |
| `413` | Payload Too Large | Request body over the size limit |
| `428` | Precondition Required | `If-Match` required (policy routes) |
| `429` | Too Many Requests | IP lockout / rate limit; see `Retry-After` header |
| `459` | TFA Not Activated | 2FA initial setup required |
| `460` | TFA Code Required | 2FA code needed |
| `500` | Internal Server Error | Server-side failure |
| `501` | Not Implemented | Requested operation is unsupported for the entry type (for example, one-time codes on a certificate), or the database has not been converted to the new format (Server 20.0.0 and later) |
| `503` | Service Unavailable | Temporarily not possible; nothing was changed (policy routes; from Server 20.0.0 also a change to a database's contents that could not be written, and a database that is not available at the moment) |

!!! info "Method Not Allowed (`405`)"
    When a method is not supported for a given endpoint the server returns `405 Method Not Allowed`, and the response includes an `Allow` header listing the supported methods (per [RFC 7231 §6.5.5](https://datatracker.ietf.org/doc/html/rfc7231#section-6.5.5)).

    ```http
    HTTP/1.1 405 Method Not Allowed
    Allow: GET, POST, PATCH, DELETE
    Content-Type: application/json; charset=utf-8
    ```

    ```json
    {
      "error": {
        "code": 405,
        "message": "Supported methods: GET POST PATCH DELETE"
      }
    }
    ```

    Clients can parse the `Allow` header programmatically to retry with a supported method.

!!! info "IP lockout (`429`)"
    After repeated failed `POST /auth/login` attempts from the same IP address, the server blocks that IP for a configurable period (Server Manager &rarr; *Options* &rarr; *Security* &rarr; *Login Attempts*). While the block is active **every** request from that IP is rejected with `429 Too Many Requests` and a `Retry-After` header containing the number of seconds until the block expires. Clients should honor `Retry-After` and back off; retrying immediately will not shorten the lockout. Login responses with `error.code` `4012` or `4013` do not count as failed attempts, and neither does a trusted-device `tfatoken` the server does not accept (*Server 20.0.0 and later*; see [Trusted Devices](authentication.md#trusted-devices)).

!!! info "Length required (`411`)"
    Every request body must state its size in a `Content-Length` header. A request that carries a `Transfer-Encoding` header - of any value, and whether or not it also sends a `Content-Length`; `chunked` is the one clients send - is refused with `411 Length Required` and `error.code` `411`, while the request headers are being read. The body is never read, the refusal comes before authentication, and the connection is closed afterwards. This applies to every method and every path, including a path that would otherwise answer `404` or `410`, a mirror server's `403` and an address under an IP lockout (*Server 20.0.0 and later*).

    A request that carries **both** headers answers `411`, not `413`, even when its `Content-Length` is over the limit: the length is not trusted, because it does not describe what would be read.

    ```json
    {
      "error": {
        "code": 411,
        "message": "Send the request body with a Content-Length header. Chunked transfer encoding is not accepted."
      }
    }
    ```

    That payload is the usual JSON error object, but like the `400`, `408` and `413` beside it, it is emitted from the header stage, which cannot set response headers: it is labelled `Content-Type: text/html; charset=utf-8` whatever the bytes are, and carries no CORS or `Cache-Control` headers. A browser reports a network error instead of a status, and a generated client that picks its deserializer from `Content-Type` will not parse it. Match the numeric HTTP status and parse the body without relying on its type.

    A request that sends *neither* header is not refused here, and does not need to be: the server never reads a body whose size was not announced. A `POST` or `PUT` that puts body bytes on the wire without announcing them receives the HTTP layer's own bare `411`, whose body is announced in the response headers but never sent before the connection closes, so most clients report a truncated response rather than the status - unchanged from earlier servers. Nothing refuses a request that announces no length and sends no bytes either; an endpoint that needs a JSON body then answers `400` with `error.code` `400` and the message "Malformed JSON request body.", as it answers an empty body, and so does such an endpoint for a body sent as a form (`application/x-www-form-urlencoded`). Always send a `Content-Length`, `0` included, and send JSON as `application/json`.

    **.NET clients are the common break.** `HttpClient.PostAsJsonAsync`, `JsonContent` and `StreamContent` over a non-seekable stream send `Transfer-Encoding: chunked` by default, so a .NET client hits this on ordinary JSON calls, not only on uploads. Buffer the body so its length is known - `new StringContent(json, Encoding.UTF8, "application/json")`, `ByteArrayContent`, `await content.LoadIntoBufferAsync()`, or a seekable stream. Setting `request.Headers.TransferEncodingChunked = false` does **not** help: the content still has no length for the connection to state, so the request goes out chunked all the same.

    **Other clients that stream** are affected the same way: `curl -T -` (stdin), an explicit `-H "Transfer-Encoding: chunked"`, `Invoke-WebRequest -TransferEncoding chunked`, Python `requests` with a generator body, and Node streams without a length. `curl -T file`, `curl --data-binary @file` and `Invoke-WebRequest -InFile` send a length and keep working.

    **Reverse proxies.** A proxy that forwards request bodies unbuffered - nginx with `proxy_request_buffering off`, and some cloud load balancers - passes the client's own framing through: a client that sent a `Content-Length` still reaches the server with one. What becomes chunked upstream is a body whose length the proxy does not know - a client that streamed its own body, or an HTTP/2 or HTTP/3 front end - and that now receives `411`. Leaving request buffering on (the nginx default) makes the proxy state a length whatever the client did.

!!! info "Payload too large (`413`)"
    The server reads the `Content-Length` header before it reads the body and refuses a request over the limit - 1 MB for JSON bodies, 64 MB for `PUT .../entries/{id}/content` - with `413` and `error.code` `413`. This happens before authentication and before the CORS headers are added, and the connection is closed: a browser reports a network error rather than a status, so a web client must check sizes before it sends. The [icon upload](icons.md#upload-icon) has smaller limits of its own, which it reports as a regular JSON error with `413` and `error.code` `4131`. *Server 20.0.0 and later:* an upload of document or certificate content within 64 MB can still be larger than the database's own limit, `attachment_max_size` (see [Attachment Size Limit](databases.md#attachment-size-limit)); the server answers it once the body is read, as a regular JSON error with `413` and `error.code` `413`.

!!! info "Content-Length sent twice (`400`)"
    A request that carries **more than one `Content-Length` header** is refused with `400 Bad Request` and `error.code` `400`, while the headers are being read and before the body is read at all, and the connection is closed afterwards ([RFC 7230 &sect;3.3.3](https://datatracker.ietf.org/doc/html/rfc7230#section-3.3.3); *Server 20.0.0 and later*). The two values may agree or disagree; neither is used. Send exactly one.

    This matters because connections are now reused. The server takes the first of the two values; a front end that takes the last one forwards more body bytes than the server reads, and on a persistent connection the remainder would be read as the *next* request on that connection. Refusing the message is the only safe answer. Like the `408`, `411` and `413` beside it, the body is JSON labelled `text/html; charset=utf-8`.

!!! info "Request timeout (`408`)"
    If a request's header block stops arriving part-way through, the server answers `408 Request Timeout` with `error.code` `408` and closes the connection (*Server 20.0.0 and later*). The trigger is silence for longer than the server's idle timeout (15 seconds by default) *between* the start of a request and the blank line that ends its headers; the body is never read, and the request is not dispatched.

    This is distinct from an **idle** connection being closed, which is silent and carries no `408`: see [Connections](#connections). A client that receives `408` may retry the request on a new connection.

    Like the `400`, `411` and `413` beside it, the body is JSON labelled `text/html; charset=utf-8`.

!!! note "Mirror servers are read-only"
    A Password Depot server that runs as a mirror of a primary server serves every `GET` and the sign-in. Every other request that carries a bearer token - `POST`, `PUT`, `PATCH`, `DELETE` - answers `403 Forbidden` with `error.code` `403` ("The mirror server does not support this operation.", localized), before the token itself is examined. Send changes to the primary server. The `icons.can_upload` flag of a [database](databases.md#icons-capability) is `false` on a mirror.

    *Server 20.0.0 and later:* a mirror server also serves `POST /auth/logout`, which an earlier mirror server answers `403`, and the routes of the [client channel](channel.md). On the requests it serves, it answers a long-lived API token `401`: such tokens work on the primary server only, so a script that reads from a mirror sends its requests to the primary server. A primary server that hands over to its mirror, or has been replaced by another primary server, answers every request with `403` and a message that says so. See [Mirror Servers](mirror.md).

---

## TLS

*Server 20.0.0 and later.* The REST API accepts **TLS 1.3 only**. A client that offers nothing newer than TLS 1.2 cannot connect: the TLS handshake fails before any HTTP request is sent. The server prefers a post-quantum hybrid key exchange - X25519MLKEM768, or SecP256r1MLKEM768 - and serves a client that offers only a classical TLS 1.3 key exchange (for example X25519) as well, except for the requests below.

**Administration needs a post-quantum key exchange.** A sign-in with `"scope": "admin"` - `POST /auth/login` with every `auth` method, and both passkey steps (`POST /auth/webauthn/begin` and `/complete`) - and the `POST` endpoints of the [key stores](key-stores.md), which carry the super administrator password and recovery codes, are answered `403` with `error.code` `403` unless the connection's key exchange is a post-quantum hybrid group, or the client runs on the server computer itself and connects from a loopback address (`localhost`, `127.0.0.1` or `::1`); a client on the server computer that connects to the server's own name or network address comes from that address and is refused like any other computer. The answer comes before any credential is examined and before the body of a key store request is read, it is the same for every account, and it does not count towards the IP lockout (`429`). The built-in administrator's sign-in with the `client` scope, or with no scope, is refused with the same answer under the same condition once the credential is accepted and before a second factor is asked: no token is issued, no e-mail code is sent, and it does not count towards the IP lockout; a wrong password is answered as any wrong password. The server administrator sees the client's address on the Server Manager's dashboard.

```json
{
  "error": {
    "code": 403,
    "message": "This connection is not protected against future quantum computers, so the server does not accept an administrator's sign-in, a recovery code or the super administrator password over it. Connect with a client that supports post-quantum TLS (X25519MLKEM768), without a TLS-inspecting proxy, or connect to localhost on the server computer itself."
  }
}
```

Current browsers offer X25519MLKEM768. For scripts and tools, use a TLS library that offers it - for example curl and other tools built with OpenSSL 3.5 or later -, or run them on the server computer against `localhost`. The refusal answers a request the client has already sent: set up a client to offer a post-quantum key exchange before it sends a password or a recovery code from another computer. On the key store endpoints, and for the built-in administrator's sign-in, the refusal is recorded in the audit trail. A TLS-inspecting proxy between the client and the server replaces the client's key exchange with its own; administration through such a proxy is refused unless the proxy offers a post-quantum hybrid group. Behind a reverse proxy the server judges the proxy's own connection: a proxy on the server computer connects from a loopback address, so it must itself require a post-quantum key exchange from its clients.

---

## Connections

*Server 20.0.0 and later.* The server keeps an HTTP/1.1 connection open between requests. Earlier servers closed the connection after every response, so every call paid a TCP handshake and a TLS handshake; a client that reuses connections now pays them once. No client change is required: browsers, OkHttp, .NET `HttpClient` and `Invoke-RestMethod` all reuse connections by default.

**What the server does**

- Persistent connections are on by default. `Connection: close` in a request is honoured, and an HTTP/1.0 request without `Connection: keep-alive` is answered and closed, exactly as before.
- Every response that keeps the connection carries `Keep-Alive: timeout=13`. It is advisory; it describes the hop the client is talking to, which behind a proxy is the proxy and not this server.
- **An idle connection is closed silently after 15 seconds.** There is no `408` and no response of any kind - the connection simply ends. A client must be prepared to open a new one, and should **retry an idempotent request once** if it fails on a connection it took from a pool. The timeout is configurable by the administrator (`RESTKeepAliveTimeout` in `pdserver.ini`).
- A request that has started but stops arriving mid-way is answered [`408`](#http-status-codes) after 30 seconds (`RESTRequestReadTimeout`) and the connection is closed.
- **After 1000 requests** on one connection the server asks for a new one: that response carries `Connection: close`. Continue on a fresh connection.
- At most **1024 REST connections** are served at a time (`RESTMaxConnections`). Above 75 % of that number the server stops granting keep-alive - responses carry `Connection: close` - so that idle connections drain. Above the cap itself a new connection is refused at TCP level, **before** the TLS handshake and with no HTTP answer, which a client cannot distinguish from the server being down. Earlier servers had no cap.
- **Which answers close the connection:** a `408`, a `400` for a duplicate `Content-Length`, a header-stage `411` or `413`, any request refused before its body was read, the 1000-request limit, the soft connection limit, and a client's own `Connection: close`. A `404` does **not** close the connection any more; on Server 19.x it did.
- **Send no bytes between requests.** A stray blank line before a request line - which [RFC 7230 &sect;3.5](https://datatracker.ietf.org/doc/html/rfc7230#section-3.5) says a server *should* tolerate - makes this server drop the connection without an answer.
- The administrator can restore the previous behaviour with `RESTKeepAlive=0` in `pdserver.ini`. The file is read when the service starts, so that means: stop the service, change the setting, start the service again.

**Windows PowerShell 5.1.** `Invoke-WebRequest` and `Invoke-RestMethod` reuse connections and their idle timeout is well above the server's, so the server is always the side that closes. A `POST` or `PUT` issued just as a 15-second-idle connection is being closed can fail with *"The underlying connection was closed: A connection that was expected to be kept alive was closed by the server."* Scripts that sleep between calls are the ones at risk; add `-DisableKeepAlive` to those calls, or retry once. PowerShell 7 retries such a failure itself.

**Reverse proxies.** A proxy that forwards with HTTP/1.0 and `Connection: close` upstream (the nginx default) is unaffected. If upstream keep-alive is enabled (`proxy_http_version 1.1` plus `keepalive`, IIS ARR, HAProxy), set the proxy's upstream idle timeout **below** `RESTKeepAliveTimeout`, or raise `RESTKeepAliveTimeout` above the proxy's (nginx defaults to 60 seconds), so that the proxy rather than the server is the closing side; otherwise a non-idempotent request that races the server's close surfaces as a `502`, which nginx does not retry. Such a proxy also multiplexes different users over one upstream connection; every request is authenticated and audited on its own, but **Windows integrated sign-in (Negotiate/NTLM) through a connection-sharing proxy is not supported** - multi-leg SPNEGO needs the legs of one handshake to stay on one connection.

**Protocol notes for strict intermediaries.** A `204 No Content` is sent with `Content-Length: 0`, which [RFC 7230 &sect;3.3.2](https://datatracker.ietf.org/doc/html/rfc7230#section-3.3.2) says a server should omit; the value is unambiguous and no client can mis-frame on it. The `Keep-Alive` header is not named in the `Connection` header, as it is with Apache. A compound `Connection: close, TE` is not recognised as a close request - the server keeps the connection, the client closes it, and nothing is mis-framed. Every response is framed by `Content-Length`; the server never sends a chunked response, a `Transfer-Encoding`, a `304` or a byte range.

---

## Client vs Admin Scope

The v2.0 API separates endpoints into **client** and **admin** scopes:

- **Client scope** (`"scope": "client"`, the default) -- Access to databases (read-only), folders, entries, search, and the user/group directory (read-only, compact representation). Client sessions see only databases the user has permissions on.
- **Admin scope** (`"scope": "admin"`) -- All client endpoints, plus management endpoints under `/admin/` for database CRUD, user/group CRUD, permissions, alerts, secrets, and (from Server 20.0.0) the server's policies. Admin sessions see all server databases.

The scope is set at login time via the `scope` field in the request body. See [Authentication](authentication.md#client-vs-admin-scope) for details.

## Endpoint Summary

All paths below are relative to the base URL (`/v2.0/`).

### Auth

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `POST` | [`/auth/login`](authentication.md#login) | Authenticate and obtain access token | -- |
| `POST` | [`/auth/logout`](authentication.md#logout) | End session, invalidate token | Any |
| `GET` | [`/auth/oidc`](authentication.md#oidc-providers) | List configured OIDC/Azure identity providers | -- |
| `POST` | [`/auth/webauthn/begin`](authentication.md#webauthn) | Begin WebAuthn/Passkey authentication | -- |
| `POST` | [`/auth/webauthn/complete`](authentication.md#webauthn) | Complete WebAuthn/Passkey authentication | -- |

### User Profile

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `GET` | [`/me`](users.md#user-profile) | Get current user's profile (includes passkeys) | Any |
| `POST` | [`/me/password`](users.md#change-own-password) | Change own password | Any |
| `GET` | [`/me/passkeys`](users.md#list-own-passkeys) | List own passkeys | Any |
| `POST` | [`/me/passkeys/begin`](users.md#register-passkey-begin) | Begin passkey registration | Any |
| `POST` | [`/me/passkeys/complete`](users.md#register-passkey-complete) | Complete passkey registration | Any |
| `PATCH` | [`/me/passkeys/{id}`](users.md#rename-passkey) | Rename own passkey | Any |
| `DELETE` | [`/me/passkeys/{id}`](users.md#delete-own-passkey) | Delete own passkey | Any |
| `GET` | [`/me/policy`](client-policy.md#get-own-policy-bundle) | Get the policies that apply to the current user, as the client policy bundle (*Server 20.0.0 and later*) | Any |

### Databases (Client)

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `GET` | [`/databases`](databases.md#list-databases) | List accessible databases | Any |
| `GET` | [`/databases/{id}`](databases.md#get-database) | Get database details | Any |
| `GET` | [`/databases/{db}/categories`](databases.md#list-categories) | List the category names the database carries | Any |

### Navigation (Children)

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `GET` | [`/databases/{db}/children`](folders.md#root-level-children) | List root-level folders and entries | Any |
| `GET` | [`/databases/{db}/folders/{id}/children`](folders.md#folder-children) | List children of a folder | Any |

### Folders

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `POST` | [`/databases/{db}/folders`](folders.md#create-folder) | Create a new folder | Any |
| `GET` | [`/databases/{db}/folders/{id}`](folders.md#get-folder) | Get folder details | Any |
| `PATCH` | [`/databases/{db}/folders/{id}`](folders.md#update-folder) | Update a folder | Any |
| `DELETE` | [`/databases/{db}/folders/{id}`](folders.md#delete-folder) | Delete a folder: to the recycle bin, or `?mode=permanent` | Any |
| `POST` | [`/databases/{db}/folders/{id}/move`](folders.md#move-folder) | Move a folder to a different parent | Any |

### Entries

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `POST` | [`/databases/{db}/entries`](entries.md#create-entry) | Create a new entry | Any |
| `GET` | [`/databases/{db}/entries/{id}`](entries.md#get-entry) | Get full entry details (including password) | Any |
| `PATCH` | [`/databases/{db}/entries/{id}`](entries.md#update-entry) | Update an entry | Any |
| `DELETE` | [`/databases/{db}/entries/{id}`](entries.md#delete-entry) | Delete an entry: to the recycle bin, or `?mode=permanent` | Any |
| `POST` | [`/databases/{db}/entries/{id}/move`](entries.md#move-entry) | Move an entry to a different folder | Any |
| `GET` | [`/databases/{db}/entries/{id}/otp`](entries.md#get-one-time-code) | Get the entry's current one-time code (TOTP) | Any |
| `GET` | [`/databases/{db}/entries/{id}/content`](entries.md#get-document-content) | Download document or certificate content (BLOB) | Any |
| `PUT` | [`/databases/{db}/entries/{id}/content`](entries.md#upload-document-content) | Upload/replace document or certificate content (BLOB) | Any |

### Recycle Bin

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `GET` | [`/databases/{db}/recyclebin`](recyclebin.md#list-recycle-bin) | List the deleted items you may see | Any |
| `POST` | [`/databases/{db}/recyclebin/{id}/restore`](recyclebin.md#restore-item) | Put one item back where it was deleted from | Any |
| `DELETE` | [`/databases/{db}/recyclebin/{id}`](recyclebin.md#delete-item) | Destroy one item permanently | Any |
| `DELETE` | [`/databases/{db}/recyclebin`](recyclebin.md#empty-recycle-bin) | Destroy what you can see in the bin and may delete | Any |

### Database Icons

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `GET` | [`/databases/{db}/icons`](icons.md#list-icons) | List a database's icons, or fetch several images in one call | Any |
| `GET` | [`/databases/{db}/icons/{icon_id}`](icons.md#get-icon) | Get one icon with its image | Any |
| `POST` | [`/databases/{db}/icons`](icons.md#upload-icon) | Upload a new icon (PNG, Base64 in JSON) | Any |

### Search

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `GET` | `/databases/{db}/search` | Search entries within a database | Any |

### Users (Client)

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `GET` | [`/users`](users.md#list-users) | List all users (compact) | Any |
| `GET` | [`/users/{id}`](users.md#get-user) | Get user details (compact) | Any |

### Groups (Client)

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `GET` | [`/groups`](groups.md#list-groups) | List all groups (compact) | Any |
| `GET` | [`/groups/{id}`](groups.md#get-group) | Get group details (compact) | Any |

### Client Channel

*Server 20.0.0 and later.* The sync connection of the Password Depot apps; a session whose sign-in declared [`client.protocol`](authentication.md#client-protocol). See [Client Channel](channel.md).

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `POST` | [`/databases/{db}/session`](channel.md#open-a-database) | Open a database for sync, or close it | Client |
| `GET` | [`/databases/{db}/sync`](channel.md#pull-changes) | Pull records and their changes | Client |
| `POST` | [`/databases/{db}/sync`](channel.md#push-changes) | Push changes in batches | Client |
| `GET` | [`/databases/{db}/manifest`](channel.md#read-the-manifest) | Every record the user may see, for a reconcile | Client |
| `POST` | [`/databases/{db}/sync/fetch`](channel.md#fetch-records) | Records by id | Client |
| `POST` | [`/databases/{db}/entries/{id}/editing`](channel.md#editing-hint) | Set, renew or end an editing hint | Client |
| `GET` | [`/databases/{db}/entries/{id}/history`](channel.md#history-list) | A record's history list (also under `folders`) | Client |
| `GET` | [`/databases/{db}/entries/{id}/history/{item}`](channel.md#history-items) | One old version (also under `folders`) | Client |
| `POST` | [`/databases/{db}/entries/{id}/history`](channel.md#history-items) | Several old versions (also under `folders`) | Client |
| `PUT` | [`/databases/{db}/blobs/{blob}`](channel.md#upload-a-chunk) | Upload one chunk of a document's content | Client |
| `GET` | [`/databases/{db}/blobs/{blob}`](channel.md#download-chunks) | Download chunks of a document's content | Client |

### Databases (Admin)

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `GET` | [`/admin/databases`](databases.md#list-all-databases-admin) | List all server databases | Admin |
| `POST` | [`/admin/databases`](databases.md#create-database-admin) | Create a new database | Admin |
| `GET` | [`/admin/databases/{id}`](databases.md#get-database-admin) | Get database details | Admin |
| `PATCH` | [`/admin/databases/{id}`](databases.md#update-database-admin) | Update database settings | Admin |
| `DELETE` | [`/admin/databases/{id}`](databases.md#delete-database-admin) | Delete a database | Admin |

### Permissions (Admin)

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `GET` | [`/admin/databases/{db}/permissions`](permissions.md#list-permissions) | List permissions for a database | Admin |
| `POST` | [`/admin/databases/{db}/permissions`](permissions.md#create-permission) | Create a permission rule | Admin |
| `GET` | [`/admin/databases/{db}/permissions/{id}`](permissions.md#get-permission) | Get permission rule details | Admin |
| `PATCH` | [`/admin/databases/{db}/permissions/{id}`](permissions.md#update-permission) | Update a permission rule | Admin |
| `DELETE` | [`/admin/databases/{db}/permissions/{id}`](permissions.md#delete-permission) | Delete a permission rule | Admin |

### Users (Admin)

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `GET` | [`/admin/users`](users.md#list-users-admin) | List all users | Admin |
| `POST` | [`/admin/users`](users.md#create-user-admin) | Create a new user | Admin |
| `GET` | [`/admin/users/{id}`](users.md#get-user-admin) | Get user details | Admin |
| `PATCH` | [`/admin/users/{id}`](users.md#update-user-admin) | Update a user | Admin |
| `DELETE` | [`/admin/users/{id}`](users.md#delete-user-admin) | Delete a user | Admin |
| `POST` | [`/admin/users/{id}/password`](users.md#change-password-admin) | Change a user's password | Admin |
| `GET` | [`/admin/users/{id}/passkeys`](users.md#admin-list-any-users-passkeys) | List any user's passkeys | Admin |
| `DELETE` | [`/admin/users/{id}/passkeys/{pid}`](users.md#admin-revoke-any-users-passkey) | Revoke any user's passkey | Admin |

### Groups (Admin)

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `GET` | [`/admin/groups`](groups.md#list-groups-admin) | List all groups | Admin |
| `POST` | [`/admin/groups`](groups.md#create-group-admin) | Create a new group | Admin |
| `GET` | [`/admin/groups/{id}`](groups.md#get-group-admin) | Get group details | Admin |
| `PATCH` | [`/admin/groups/{id}`](groups.md#update-group-admin) | Update a group | Admin |
| `DELETE` | [`/admin/groups/{id}`](groups.md#delete-group-admin) | Delete a group | Admin |

### Policies (Admin)

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `GET` | [`/admin/server/policy`](policies.md#get-server-policy) | Get the server's policy document | Admin |
| `PATCH` | [`/admin/server/policy`](policies.md#update-server-policy) | Change the server's policies (`If-Match` required) | Admin |
| `GET` | [`/admin/groups/{id}/policy`](policies.md#get-group-policy) | Get a group's policy document | Admin |
| `PATCH` | [`/admin/groups/{id}/policy`](policies.md#update-group-policy) | Change a group's policies (`If-Match` required) | Admin |
| `GET` | [`/admin/users/{id}/policy`](policies.md#get-user-policy) | Get a user's policy document | Admin |
| `PATCH` | [`/admin/users/{id}/policy`](policies.md#update-user-policy) | Change a user's policies (`If-Match` required) | Admin |
| `POST` | [`/admin/server/policy/preview`](policies.md#preview-a-change) | Preview a change of the server's policies: who it affects, and its warnings (`If-Match` required) | Admin |
| `POST` | [`/admin/groups/{id}/policy/preview`](policies.md#preview-a-change) | Preview a change of a group's policies (`If-Match` required) | Admin |
| `POST` | [`/admin/users/{id}/policy/preview`](policies.md#preview-a-change) | Preview a change of a user's policies (`If-Match` required) | Admin |
| `GET` | [`/admin/policy-registry`](policies.md#get-policy-registry) | List the policy settings the server knows | Admin |
| `GET` | [`/admin/policy-conflicts`](policies.md#get-policy-conflicts) | List the settings on which a user's groups disagree | Admin |

### Alerts (Admin)

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `GET` | [`/admin/alerts`](alerts.md#list-alerts) | List all alerts | Admin |
| `POST` | [`/admin/alerts`](alerts.md#create-alert) | Create a new alert | Admin |
| `GET` | [`/admin/alerts/{id}`](alerts.md#get-alert) | Get alert details | Admin |
| `PATCH` | [`/admin/alerts/{id}`](alerts.md#update-alert) | Update an alert | Admin |
| `DELETE` | [`/admin/alerts/{id}`](alerts.md#delete-alert) | Delete an alert | Admin |

### Secrets

| Method | Path | Description | Scope |
|--------|------|-------------|:-----:|
| `GET` | [`/secrets`](secrets.md#list-secrets) | List own secrets | Any |
| `POST` | [`/secrets`](secrets.md#create-secret) | Create a shared secret | Any |
| `GET` | [`/secrets/{id}`](secrets.md#get-secret) | Get own secret details | Any |
| `DELETE` | [`/secrets/{id}`](secrets.md#delete-secret) | Delete own secret | Any |
| `POST` | [`/secrets/{id}/approve`](secrets.md#approve-secret) | Approve a secret | Any |
| `POST` | [`/secrets/{id}/reject`](secrets.md#reject-secret) | Reject a secret | Any |
| `POST` | [`/secrets/{id}/revoke`](secrets.md#revoke-secret) | Revoke a secret | Any |
| `GET` | [`/admin/secrets`](secrets.md#list-secrets) | List all secrets | Admin |
| `POST` | [`/admin/secrets`](secrets.md#create-secret) | Create a shared secret | Admin |
| `GET` | [`/admin/secrets/{id}`](secrets.md#get-secret) | Get any secret details | Admin |
| `PATCH` | [`/admin/secrets/{id}`](secrets.md#update-secret-admin) | Update a secret | Admin |
| `DELETE` | [`/admin/secrets/{id}`](secrets.md#delete-secret) | Delete any secret | Admin |

---

## Data Conventions

### Booleans

Boolean fields use native JSON booleans:

```json
{
  "disabled": true,
  "ad_sync": false
}
```

!!! note "Difference from v1.0"
    v1.0 encoded booleans as strings (`"1"` / `"0"`). v2.0 uses native `true` / `false`.

### Dates

Dates are returned in **ISO 8601** format:

```json
{
  "updated_at": "2024-06-01T08:00:00.000Z",
  "expires_at": "2025-06-01T00:00:00.000Z"
}
```

All entity timestamp fields are genuine UTC instants with the trailing `Z`, and inbound timestamp fields are interpreted as UTC. An entry's `expires_at`, `license.purchase_date` and `identity.birth_date` are calendar days instead: they are given as midnight UTC of the day, and a written value is read by its date part as written; see [Dates](entries.md#dates).

A `null` value indicates the field is not set.

### Resource Identifiers

All resources use UUID-style string identifiers:

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000"
}
```

The one exception is a [database icon](icons.md#icon-object): its `id` is a short string of decimal digits that is valid only inside its database, and the icon's `name` is its identifier.

### Permissions

v2.0 responses do not carry a permission string. Database, folder and entry representations have no `rights` field - that was part of REST API v1.0. A request you lack the permission for answers `403`.

Where permissions appear as data - in the permission rules under [`/admin/databases/{db}/permissions`](permissions.md) - they are JSON arrays of tokens such as `"read"`, `"update"` or `"share"`; see [Rights Values](permissions.md#rights-values).
