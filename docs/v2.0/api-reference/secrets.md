# Secrets

Reference for managing shared secrets (shared links) on the Password Depot Enterprise Server. Secrets allow a user to share access to a specific password entry with other users or groups, either via an HTTPS link (accessible in a browser) or via the `pd-server://` protocol (accessible in the Password Depot binary client).

Secrets are accessible in both **client** and **admin** scopes:

| Scope | Endpoints | Description |
|-------|-----------|-------------|
| Client | `GET/POST /v2.0/secrets`, `GET/DELETE /v2.0/secrets/{id}` | Create and manage own secrets. Users see only secrets they authored. |
| Client | `POST /v2.0/secrets/{id}/approve`, `POST /v2.0/secrets/{id}/reject` | Approve or reject secrets where the user is a designated approver |
| Client | `POST /v2.0/secrets/{id}/revoke` | Revoke own secrets |
| Admin | `GET/POST /v2.0/admin/secrets`, `GET/PATCH/DELETE /v2.0/admin/secrets/{id}` | Full CRUD on all secrets |
| Admin | `POST /v2.0/admin/secrets/{id}/approve`, `POST /v2.0/admin/secrets/{id}/reject`, `POST /v2.0/admin/secrets/{id}/revoke` | All workflow actions on any secret |

---

## Secret Object

The secret object uses different representations depending on context:

- **List** responses return a **compact representation**: core identification and status fields.
- **Detail** responses (`GET .../secrets/{id}`) and mutation responses return the **full representation** with all fields, including approval workflow details and access UUIDs.

### Compact Representation

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (UUID) | Unique identifier (read-only) |
| `type` | string | Content type: `"entry"`, `"text"`, or `"file"` (currently only `"entry"` is supported) |
| `status` | string | Current status (see [Secret Statuses](#secret-statuses)) |
| `protocol` | string | Access protocol: `"https"` or `"pd-server"` |
| `author` | string (UUID) | User ID of the secret creator (read-only) |
| `database_id` | string (UUID) | Database containing the shared entry |
| `database_name` | string | Database display name |
| `entry_id` | string (UUID) | Shared entry ID |
| `entry_path` | string | Full path to the entry within the database |
| `entry_user` | string | Username field of the shared entry |
| `entry_type` | string | Entry type (e.g., `"password"`, `"credit_card"`) |
| `created_at` | string (ISO 8601) | Creation timestamp (read-only) |
| `expires_at` | string (ISO 8601) or null | Expiration timestamp, or `null` if not set |

### Full Representation

Includes all compact fields plus:

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `notes` | string | Yes | Notes for approvers or recipients |
| `access_max` | integer | Yes | Maximum number of times the secret can be opened (default: `1`) |
| `access_count` | integer | No | Current number of times the secret has been opened (read-only) |
| `include_totp` | boolean | Yes | Whether the recipient gets the shared entry's one-time code (default: `true`). `true`: the HTTPS shared-link page shows the entry's current code, and over `pd-server` the TOTP seed travels with the entry. `false`: neither happens. See the note on shared links and one-time codes below. |
| `approval_required` | boolean | Yes | Whether approval is required before the secret becomes available |
| `quorum_n` | integer | Yes | Number of approvals required (default: `1`) |
| `quorum_m` | integer | Yes | Total number of designated approvers (default: `2`) |
| `require_2fa` | boolean | Yes | Whether 2FA is required to open the secret |
| `recipient_ids` | array of UUIDs | Yes | User or group IDs who can open the secret (for `pd-server` protocol). See [Recipients and Approvers](#recipients-and-approvers) |
| `approver_ids` | array of UUIDs | Yes | User or group IDs designated as approvers; never the author. See [Recipients and Approvers](#recipients-and-approvers) |
| `approved_by` | array of objects | No | List of received approvals (read-only, see below) |
| `rejected_by` | array of objects | No | List of received rejections (read-only, see below) |
| `open_uuid` | string | No | Token for the open link (read-only); treat it as a credential. Returned only to the author and to the callers `recipient_ids` names, directly or through a group — see [Who receives the link tokens](#who-receives-the-link-tokens) |
| `approve_uuid` | string | No | Token for the approve link (read-only); treat it as a credential. Returned only to the author and to the callers `approver_ids` names, directly or through a group |

!!! note "Shared links and one-time codes"
    `include_totp` decides whether the recipient of the secret gets the shared entry's one-time code. It matters only for an entry that has a TOTP seed, including one written through the REST API (see [One-Time Code Settings](entries.md#one-time-code-settings)); the HTTPS page additionally shows a code only when the entry can produce one (`has_otp: true`).

    | `include_totp` | `https` secret | `pd-server` secret |
    |----------------|----------------|--------------------|
    | `true` (default) | The shared-link page (`/shared/<open_uuid>`) shows the code that is current at the moment the page is opened, with a copy button, to anyone who opens the link. The page does not refresh the code, and it never shows the seed. | The TOTP seed travels with the entry, so the recipient's client computes the codes itself. |
    | `false` | The page shows no one-time code. | The entry is delivered without its TOTP seed, the history it carries included, so the recipient's client has no code to show. |

    The value is stored with the secret and is kept across server restarts. It is read each time the secret is opened. Servers before 20.0.0 accepted and echoed the value but neither kept it across a restart nor applied it: every shared link behaved as `true`.

**Approval/rejection entries:**

```json
{
    "user_id": "3FA85F64-5717-4562-B3FC-2C963F66AFA6",
    "timestamp": "2026-03-18T14:30:00.000Z"
}
```

### Secret Statuses

| Value | Description |
|-------|-------------|
| `pending` | Secret created, not yet processed |
| `pending_approval` | Waiting for approval (when `approval_required` is `true`) |
| `approved` | Approved but not yet available |
| `available` | Ready to be opened by recipients |
| `consumed` | All allowed accesses have been used (`access_count >= access_max`) |
| `rejected` | Rejected by an approver |
| `revoked` | Revoked by the author or an admin |
| `expired` | Expiration date has passed |

### Secret Lifecycle

```
                                ┌─────────────┐
                    ┌──────────►│  available   │◄──── quorum reached
                    │           └──────┬───────┘
                    │                  │ opened access_max times
                    │                  ▼
  POST /secrets ───►│           ┌─────────────┐
                    │           │  consumed    │
  approval_required │           └─────────────┘
  = false           │
                    │
  approval_required │    ┌──────────────────┐
  = true  ─────────►│   │ pending_approval  │
                         └───────┬──────┬───┘
                        approved │      │ rejected
                                 ▼      ▼
                          ┌─────────┐ ┌──────────┐
                          │available│ │ rejected  │
                          └─────────┘ └──────────┘

  At any time (by author or admin):
  POST .../revoke ────► revoked
  Expiration reached ─► expired
```

### Access URLs

When a secret is created, the server generates two UUID hashes (`open_uuid` and `approve_uuid`) that are used to construct access links:

| Protocol | Open Link | Approve Link |
|----------|-----------|--------------|
| `https` | `https://<server>:<port>/shared/<open_uuid>` | N/A (approval via API or binary client) |
| `pd-server` | `pd-server://<server>:<port>/shared/open/<open_uuid>` | `pd-server://<server>:<port>/shared/approve/<approve_uuid>` |

The `open_uuid` and `approve_uuid` are returned in the full representation, but only to the callers each token is for. Clients construct the final URLs using the server hostname and port.

*Server 20.0.0 and later.* While the entry of a secret belongs to a database an administrator has disabled (see [Disabled Databases](databases.md#disabled-databases)), the HTTPS page of its link answers exactly as for a link that does not exist, its warning page and its content alike. The secret itself is not changed: once the database is enabled again, the link opens as before, within its own expiry, open count and approval.

*Server 20.0.0 and later.* While the entry of a secret is in its database's [recycle bin](recyclebin.md), its link answers exactly as for a link that does not exist: the HTTPS page, its warning page and its content alike, and the `pd-server` link. The secret itself is not changed: once the entry is restored, the link opens as before, within its own expiry, open count and approval. Once the entry is deleted for good, the link does not open any more.

*Server 20.0.0 and later.* A link opens on the primary server only. On a [mirror server](mirror.md) the HTTPS page of a link opens nothing and says "This link can be opened on the primary server *address* only." (without the address where the mirror's settings name none); a secret cannot be created there either. Build the links with the primary server's address.

### Recipients and Approvers

*Server 20.0.0 and later.* `recipient_ids` and `approver_ids` hold the ids of users and groups of the server:

- **Matching.** A caller is a recipient or an approver when the list names the caller's own id or a group the caller belongs to, also through groups within groups. A disabled group, and membership through one, counts for nobody. An id matches only as a whole id, without regard to letter case.
- **Known ids only.** [Create Secret](#create-secret) and [Update Secret (Admin)](#update-secret-admin) answer `400 Bad Request` with the message "A recipient or an approver of the shared link is no user or group of this server." when either list holds an id that names no user or group of the server.
- **The author approves nothing.** The same two routes answer `400` with the message "The author of a shared link cannot approve it." when `approver_ids` names the author, and [Approve Secret](#approve-secret) and [Reject Secret](#reject-secret) answer `403` to the author, whatever the lists say.
- **Approvers of the database.** Each approver `approver_ids` names must be one of the approvers of the secret's database: one of its `db_supervisors` (see [Databases](databases.md)), or, where its `include_server_supervisors` is `true`, a user or a group the server's policy setting `shared_secret.approvers` lists, or a member of such a group, also through groups within groups (a disabled group counts for nobody). [Create Secret](#create-secret) answers `400 Bad Request` with the message "An approver of the shared link is not one of the approvers of this database." when an approver is none of them; it checks this once the entry is found and the caller's permissions on it are checked, so an entry that does not exist answers `404` and a caller without the permissions `403` first. [Update Secret (Admin)](#update-secret-admin) applies the rule to the approvers its body adds to the secret's `approver_ids`, and to every approver where it moves the secret to another database (`database_id`); the approvers a secret names already are not checked again against the approvers of the database, and can still approve it.
- **Enough approvers.** A secret that needs approval - `approval_required` is `true`, as the request asks or as the server's policy sets it - must name approvers who can give the approvals its `quorum_n` asks, at least one: each user `approver_ids` names can approve once, and so can each member of a group it names, also through groups within groups (a disabled group counts for nobody); the author never counts. [Create Secret](#create-secret) answers `400 Bad Request` with the message "The approvers of this shared secret cannot give the number of approvals it needs. Each user can approve once: name more users, or a group." where they cannot. It checks this once the server's shared-secret policy is applied, so it compares with the `quorum_n` the policy leaves, and a channel the policy does not allow answers `403` first.

A request answered `400` creates nothing, and an update answered `400` leaves the secret as it was. The messages can be localized: match the status, never the message.

### Who receives the link tokens

!!! warning "These UUIDs are credentials"
    `open_uuid` and `approve_uuid` form the secret's links. Handle them like
    passwords: never write them to logs or telemetry, and pass a link on only
    to the people it is meant for - the open link to the recipients, the
    approve link to the approvers.

    Each is returned according to the caller's own role on the secret:

    | Field | Returned to |
    |-------|-------------|
    | `open_uuid` | the secret's `author`, and the callers `recipient_ids` names, directly or through a group (see [Recipients and Approvers](#recipients-and-approvers)) |
    | `approve_uuid` | the secret's `author`, and the callers `approver_ids` names, directly or through a group |

    For any other caller the field is **absent**, so a full representation
    does not always contain it. Treat a missing field as "not for you", not as
    an error. The rule depends only on the caller's role, never on the scope,
    and applies to every response that carries the full representation:

    - **Create** - the caller becomes the `author`, so the response contains
      both fields.
    - **Get, update, revoke** - an administrator using the admin scope
      receives a field only if they are the author or are listed for it.
    - **Approve, reject** - the response contains `approve_uuid`; it contains
      `open_uuid` only if the approver is also the author or is listed in
      `recipient_ids`.
    - **List** - the compact representation contains neither field.

    Clients must treat both fields as optional.

---

## List Secrets

```
GET /v2.0/secrets
GET /v2.0/admin/secrets
```

Returns a paginated list of secrets. In **client scope**, only secrets authored by the current user are returned. In **admin scope**, all secrets are returned.

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `offset` | integer | No | Pagination offset (default: `0`) |
| `limit` | integer | No | Pagination limit (default: `100`) |

### Response

`200 OK`

```json
{
    "data": [
        {
            "id": "A1B2C3D4-E5F6-7890-ABCD-EF1234567890",
            "type": "entry",
            "status": "available",
            "protocol": "https",
            "author": "3FA85F64-5717-4562-B3FC-2C963F66AFA6",
            "database_id": "E79BDEB2-1A58-4715-B74C-28A87A2AFD37",
            "database_name": "Production",
            "entry_id": "D4FEC05E-7866-4424-A998-4D96FF8B183E",
            "entry_path": "Infrastructure\\Servers\\AWS Root",
            "entry_user": "admin@aws.com",
            "entry_type": "password",
            "created_at": "2026-03-18T10:00:00.000Z",
            "expires_at": "2026-03-25T10:00:00.000Z"
        },
        {
            "id": "B2C3D4E5-F6A7-8901-BCDE-F12345678901",
            "type": "entry",
            "status": "pending_approval",
            "protocol": "pd-server",
            "author": "3FA85F64-5717-4562-B3FC-2C963F66AFA6",
            "database_id": "E79BDEB2-1A58-4715-B74C-28A87A2AFD37",
            "database_name": "Production",
            "entry_id": "1CA4DF0E-2E59-4735-8FD7-3DF7DF43C638",
            "entry_path": "Infrastructure\\Servers\\DB Master",
            "entry_user": "root",
            "entry_type": "password",
            "created_at": "2026-03-18T11:00:00.000Z",
            "expires_at": "2026-03-19T11:00:00.000Z"
        }
    ],
    "total": 2,
    "offset": 0,
    "limit": 100
}
```

### Error Responses

| Status | Description |
|--------|-------------|
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Session does not have admin scope (admin endpoint only) |

### Examples

=== "curl (client scope)"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/secrets?offset=0&limit=100" \
        -H "Authorization: Bearer <token>"
    ```

=== "curl (admin scope)"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/admin/secrets?offset=0&limit=100" \
        -H "Authorization: Bearer <token>"
    ```

---

## Create Secret

```
POST /v2.0/secrets
POST /v2.0/admin/secrets
```

Creates a new shared secret for an entry. The caller must have **share permission** on the referenced entry. Entries protected by a second password cannot be shared. Neither can an entry of a converted database that its second password protects (its `has_second_pass` is `false`), nor a link to such an entry: the answer is `400`.

### Request Body

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `type` | string | No | Content type (default: `"entry"`). Currently only `"entry"` is supported. |
| `protocol` | string | No | Access protocol: `"https"` (default) or `"pd-server"` |
| `database_id` | string (UUID) | Yes | Database containing the entry to share |
| `entry_id` | string (UUID) | Yes | Entry to share |
| `expires_at` | string (ISO 8601) | No | Expiration timestamp. *Server 20.0.0 and later:* it must lie after the server's current time (`400` otherwise). Omitted or `null`, the server's policy sets it (see Response below) |
| `notes` | string | No | Notes for approvers or recipients |
| `access_max` | integer | No | Maximum number of openings (default: `1`). The server's policy can lower it (see Response below) |
| `include_totp` | boolean | No | Whether the recipient gets the entry's one-time code (default: `true`, also when omitted). Send `false` to share the entry without it - see [Full Representation](#full-representation) |
| `approval_required` | boolean | No | Require approval (default: `false`) |
| `quorum_n` | integer | No | Approvals required (default: `1`) |
| `quorum_m` | integer | No | Total approvers (default: `2`) |
| `require_2fa` | boolean | No | Require 2FA to open (default: `false`) |
| `recipient_ids` | array of UUIDs | No | User/group IDs who can open the secret. *Server 20.0.0 and later:* each must name a user or a group of the server (`400` otherwise) |
| `approver_ids` | array of UUIDs | No | User/group IDs designated as approvers. *Server 20.0.0 and later:* each must name a user or a group of the server and be one of the approvers of the database, and the author may not be among them; where the secret needs approval, they must be able to give the approvals `quorum_n` asks (`400` otherwise; see [Recipients and Approvers](#recipients-and-approvers)) |

!!! note
    The `database_name`, `entry_path`, `entry_user`, and `entry_type` fields are auto-populated from the referenced entry if not provided in the request.

```json
{
    "database_id": "E79BDEB2-1A58-4715-B74C-28A87A2AFD37",
    "entry_id": "D4FEC05E-7866-4424-A998-4D96FF8B183E",
    "protocol": "https",
    "expires_at": "2026-03-25T10:00:00.000Z",
    "access_max": 3,
    "notes": "Temporary access for the ops team"
}
```

### Response

`201 Created`

Returns the full representation of the created secret. The `status` is set to `"available"` (or `"pending_approval"` if `approval_required` is `true`).

The server's shared-secret policy applies to every new secret, and the response carries the values it applied. Where the policy sets a maximum number of opens (`shared_secret.max_opens`), an `access_max` above it is lowered to it, and an `access_max` below `1` is set to it. Where it sets a maximum lifetime (`shared_secret.max_lifetime`), an `expires_at` later than the creation time plus the lifetime is set to that time, and so is an omitted or `null` `expires_at`; without a maximum lifetime, an omitted or `null` `expires_at` answers `400`. These values are lowered without an error: read `access_max` and `expires_at` from the response, not from the request.

```json
{
    "id": "A1B2C3D4-E5F6-7890-ABCD-EF1234567890",
    "type": "entry",
    "status": "available",
    "protocol": "https",
    "author": "3FA85F64-5717-4562-B3FC-2C963F66AFA6",
    "database_id": "E79BDEB2-1A58-4715-B74C-28A87A2AFD37",
    "database_name": "Production",
    "entry_id": "D4FEC05E-7866-4424-A998-4D96FF8B183E",
    "entry_path": "Infrastructure\\Servers\\AWS Root",
    "entry_user": "admin@aws.com",
    "entry_type": "password",
    "created_at": "2026-03-18T10:00:00.000Z",
    "expires_at": "2026-03-25T10:00:00.000Z",
    "notes": "Temporary access for the ops team",
    "access_max": 3,
    "access_count": 0,
    "include_totp": true,
    "approval_required": false,
    "quorum_n": 1,
    "quorum_m": 2,
    "require_2fa": false,
    "recipient_ids": [],
    "approver_ids": [],
    "approved_by": [],
    "rejected_by": [],
    "open_uuid": "a8f5f167f44f4964e6c998dee827110c",
    "approve_uuid": "b9e6e278e55e5a75f7da99eff938221d"
}
```

!!! tip "Constructing Access Links"
    Use the returned `open_uuid` to construct the access link:

    - **HTTPS**: `https://<server>:8714/shared/a8f5f167f44f4964e6c998dee827110c`
    - **PD Server**: `pd-server://<server>:25019/shared/open/a8f5f167f44f4964e6c998dee827110c`

### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | Invalid or missing required fields, or entry is protected by a second password, or (*Server 20.0.0 and later*) `recipient_ids` or `approver_ids` holds an id that names no user or group of the server, or `approver_ids` names the author or someone who is not one of the approvers of the database, or the secret needs approval and its approvers cannot give the approvals `quorum_n` asks -- see [Recipients and Approvers](#recipients-and-approvers), or (*Server 20.0.0 and later*) `expires_at` is at or before the server's current time ("The expiry date of this shared secret is in the past. Choose a later date and time."), checked once the entry is found and the caller's permissions on it are checked |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Insufficient permissions (no share permission on the entry), also for an entry of a database an administrator has disabled (*Server 20.0.0 and later*) |
| `404 Not Found` | Database or entry not found |

### Example

=== "curl"

    ```bash
    curl -X POST "https://<server>:8714/v2.0/secrets" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "database_id": "E79BDEB2-1A58-4715-B74C-28A87A2AFD37",
            "entry_id": "D4FEC05E-7866-4424-A998-4D96FF8B183E",
            "protocol": "https",
            "expires_at": "2026-03-25T10:00:00.000Z",
            "access_max": 3,
            "notes": "Temporary access for the ops team"
        }'
    ```

=== "curl (with approval workflow)"

    ```bash
    curl -X POST "https://<server>:8714/v2.0/secrets" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "database_id": "E79BDEB2-1A58-4715-B74C-28A87A2AFD37",
            "entry_id": "D4FEC05E-7866-4424-A998-4D96FF8B183E",
            "protocol": "pd-server",
            "expires_at": "2026-03-19T11:00:00.000Z",
            "approval_required": true,
            "quorum_n": 2,
            "quorum_m": 3,
            "recipient_ids": ["USER-UUID-1", "USER-UUID-2"],
            "approver_ids": ["SUPERVISOR-UUID-1", "SUPERVISOR-UUID-2", "SUPERVISOR-UUID-3"],
            "notes": "Need emergency access to DB credentials"
        }'
    ```

---

## Get Secret

```
GET /v2.0/secrets/{id}
GET /v2.0/admin/secrets/{id}
```

Returns the **full representation** of a specific secret. In client scope, the caller must be the author of the secret.

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (UUID) | Yes | Secret unique identifier |

### Response

`200 OK`

```json
{
    "id": "B2C3D4E5-F6A7-8901-BCDE-F12345678901",
    "type": "entry",
    "status": "pending_approval",
    "protocol": "pd-server",
    "author": "3FA85F64-5717-4562-B3FC-2C963F66AFA6",
    "database_id": "E79BDEB2-1A58-4715-B74C-28A87A2AFD37",
    "database_name": "Production",
    "entry_id": "1CA4DF0E-2E59-4735-8FD7-3DF7DF43C638",
    "entry_path": "Infrastructure\\Servers\\DB Master",
    "entry_user": "root",
    "entry_type": "password",
    "created_at": "2026-03-18T11:00:00.000Z",
    "expires_at": "2026-03-19T11:00:00.000Z",
    "notes": "Need emergency access to DB credentials",
    "access_max": 1,
    "access_count": 0,
    "include_totp": true,
    "approval_required": true,
    "quorum_n": 2,
    "quorum_m": 3,
    "require_2fa": false,
    "recipient_ids": ["USER-UUID-1", "USER-UUID-2"],
    "approver_ids": ["SUPERVISOR-UUID-1", "SUPERVISOR-UUID-2", "SUPERVISOR-UUID-3"],
    "approved_by": [
        {
            "user_id": "SUPERVISOR-UUID-1",
            "timestamp": "2026-03-18T12:00:00.000Z"
        }
    ],
    "rejected_by": [],
    "open_uuid": "c7d8e389f66f6b86g8eb00fgg049332e",
    "approve_uuid": "d8e9f490g77g7c97h9fc11ghh150443f"
}
```

!!! note "The two UUID fields depend on who is asking"
    This example is the response the secret's **author** receives. Any other
    caller receives a token field only if they are listed for it, by their
    own ID or through a group: `open_uuid` in `recipient_ids`, `approve_uuid`
    in `approver_ids`. In the
    client scope only the author can read a secret; approvers receive it in
    the `approve` and `reject` responses. See
    [Who receives the link tokens](#who-receives-the-link-tokens).

### Error Responses

| Status | Description |
|--------|-------------|
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Not the author (client scope) or session does not have admin scope |
| `404 Not Found` | Secret not found |

### Example

=== "curl"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/secrets/B2C3D4E5-F6A7-8901-BCDE-F12345678901" \
        -H "Authorization: Bearer <token>"
    ```

---

## Update Secret (Admin)

```
PATCH /v2.0/admin/secrets/{id}
```

Updates an existing secret. **Admin scope only.** Include only the fields you want to update.

`include_totp` can be changed here as well. When it is omitted, the stored value is kept; a new value applies the next time the secret is opened.

*Server 20.0.0 and later.* The secret as the request would leave it must name users and groups of the server in `recipient_ids` and `approver_ids`, and not its author among the approvers; each approver the request adds to `approver_ids` - each approver where it changes `database_id` - must be one of the approvers of the database the request leaves the secret in (see [Recipients and Approvers](#recipients-and-approvers)); otherwise the request answers `400` and the secret stays as it was. The approvers the secret names already are not checked again against the approvers of the database.

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (UUID) | Yes | Secret unique identifier |

### Request Body

```json
{
    "expires_at": "2026-04-01T10:00:00.000Z",
    "access_max": 5,
    "notes": "Extended access per ticket #1234"
}
```

### Response

`200 OK`

Returns the full representation of the updated secret.

### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | Invalid fields, or (*Server 20.0.0 and later*) an id in `recipient_ids` or `approver_ids` that names no user or group of the server, or the author in `approver_ids`, or an approver the request adds (every approver where it changes `database_id`) who is not one of the approvers of the database; the secret is not changed |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Insufficient permissions (requires Server Administrator role) |
| `404 Not Found` | Secret not found |

### Example

=== "curl"

    ```bash
    curl -X PATCH "https://<server>:8714/v2.0/admin/secrets/A1B2C3D4-E5F6-7890-ABCD-EF1234567890" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "expires_at": "2026-04-01T10:00:00.000Z",
            "access_max": 5
        }'
    ```

---

## Delete Secret

```
DELETE /v2.0/secrets/{id}
DELETE /v2.0/admin/secrets/{id}
```

Deletes a secret permanently. In client scope, the caller must be the author.

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (UUID) | Yes | Secret unique identifier |

### Response

`204 No Content`

No response body.

### Error Responses

| Status | Description |
|--------|-------------|
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Not the author (client scope) or insufficient permissions |
| `404 Not Found` | Secret not found |

### Example

=== "curl"

    ```bash
    curl -X DELETE "https://<server>:8714/v2.0/secrets/A1B2C3D4-E5F6-7890-ABCD-EF1234567890" \
        -H "Authorization: Bearer <token>"
    ```

---

## Approve Secret

```
POST /v2.0/secrets/{id}/approve
POST /v2.0/admin/secrets/{id}/approve
```

Approves a secret that is in `pending_approval` status. The caller must be listed in the secret's `approver_ids` -- *Server 20.0.0 and later:* by their own ID or through a group, groups within groups included -- and, from Server 20.0.0 on, must not be the secret's author; this holds in both scopes (see [Recipients and Approvers](#recipients-and-approvers)). When the number of approvals reaches `quorum_n`, the secret transitions to `available` status.

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (UUID) | Yes | Secret unique identifier |

### Request Body (optional)

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `extends` | integer | No | Extend the expiration by this many minutes from now |

```json
{
    "extends": 60
}
```

### Response

`200 OK`

Returns the full representation of the secret with updated status and `approved_by` list.

### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | Secret is not in `pending_approval` status |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Caller is not a designated approver, or (*Server 20.0.0 and later*) is the secret's author |
| `404 Not Found` | Secret not found |

### Example

=== "curl"

    ```bash
    curl -X POST "https://<server>:8714/v2.0/secrets/B2C3D4E5-F6A7-8901-BCDE-F12345678901/approve" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{"extends": 60}'
    ```

---

## Reject Secret

```
POST /v2.0/secrets/{id}/reject
POST /v2.0/admin/secrets/{id}/reject
```

Rejects a secret that is in `pending_approval` status. The caller must be listed in the secret's `approver_ids` -- *Server 20.0.0 and later:* by their own ID or through a group, groups within groups included -- and, from Server 20.0.0 on, must not be the secret's author; this holds in both scopes (see [Recipients and Approvers](#recipients-and-approvers)). The secret transitions to `rejected` status immediately.

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (UUID) | Yes | Secret unique identifier |

### Response

`200 OK`

Returns the full representation of the secret with `rejected` status.

### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | Secret is not in `pending_approval` status |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Caller is not a designated approver, or (*Server 20.0.0 and later*) is the secret's author |
| `404 Not Found` | Secret not found |

### Example

=== "curl"

    ```bash
    curl -X POST "https://<server>:8714/v2.0/secrets/B2C3D4E5-F6A7-8901-BCDE-F12345678901/reject" \
        -H "Authorization: Bearer <token>"
    ```

---

## Revoke Secret

```
POST /v2.0/secrets/{id}/revoke
POST /v2.0/admin/secrets/{id}/revoke
```

Revokes a secret, making it permanently inaccessible. Only the **author** or a **server administrator** can revoke a secret. Cannot be undone.

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (UUID) | Yes | Secret unique identifier |

### Response

`200 OK`

Returns the full representation of the secret with `revoked` status.

### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | Secret is already revoked, consumed, or expired. *Server 20.0.0 and later:* the message names the state as `GET` shows it at that moment: "Access to the shared secret has been revoked.", "The shared secret has been consumed and can no longer be accessed." or "The shared secret has expired and can no longer be accessed." Match the status, never the message, which can be localized |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Not the author and not an admin |
| `404 Not Found` | Secret not found |

### Example

=== "curl"

    ```bash
    curl -X POST "https://<server>:8714/v2.0/secrets/A1B2C3D4-E5F6-7890-ABCD-EF1234567890/revoke" \
        -H "Authorization: Bearer <token>"
    ```
