# Databases

Reference for database endpoints. Databases are accessible in both **client** and **admin** scopes, but with different capabilities.

| Scope | Endpoints | Description |
|-------|-----------|-------------|
| Client | `GET /v2.0/databases`, `GET /v2.0/databases/{id}`, `GET /v2.0/databases/{db}/categories` | Read-only access to databases the user has permissions on, and to the category list a database carries |
| Admin | `GET/POST /v2.0/admin/databases`, `GET/PATCH/DELETE /v2.0/admin/databases/{id}` | Full CRUD on all server databases |

---

## Database Object

The database object uses different representations depending on scope and context:

- **Client scope** and **admin list** responses return a **compact representation**: `id`, `name`, `description`, `updated_at`, `icons`, `recycle_bin`.
- **Admin detail** responses (`GET /v2.0/admin/databases/{id}`) return the **full representation** with all fields.
- *Server 20.0.0 and later:* [Get Database](#get-database) and [Get Database (Admin)](#get-database-admin) also carry `attachment_max_size` and `audit`; see [Attachment Size Limit](#attachment-size-limit) and [Audit Settings](#audit-settings).

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `id` | string (UUID) | No | Unique identifier (server-generated) |
| `name` | string | Yes | Database name. *Server 20.0.0 and later:* it ends in `.pdepot`; see [Database Name Rules](#database-name-rules) |
| `description` | string | Yes | Database description |
| `size` | integer | No | File size in bytes (admin detail only) |
| `entries_count` | integer | No | Number of password entries (admin detail only) |
| `icons_count` | integer | No | Number of icon slots in the database's icon collection, removed icons included (admin detail only). Unrelated to `icons`: it is not a capability marker, and it can be larger than the `total` of [List Icons](icons.md#list-icons), which leaves removed icons out |
| `disabled` | boolean | Restricted | Whether the database is disabled (admin detail only). Requires database management permission. *Server 20.0.0 and later:* a disabled database is closed to its users; see [Disabled Databases](#disabled-databases). |
| `db_admins` | array of strings | Restricted | IDs of the users and groups that administer this database, owners included, sorted by ID (admin detail only). Requires database management permission. *Server 20.0.0 and later:* see [Changing `db_admins`](#changing-db_admins). |
| `db_owners` | array of strings | No | *Server 20.0.0 and later.* IDs of the users and groups that own this database, sorted by ID; each of them is also in `db_admins` (admin detail only). Requires database management permission. Ownership is transferred in the Server Manager. |
| `db_supervisors` | array of UUIDs | Restricted | User IDs of the database's own approvers of shared secrets (admin detail only). Requires database management permission. |
| `include_server_supervisors` | boolean | Restricted | Whether the server's approvers - the users and groups the server's policy setting `shared_secret.approvers` lists - can also be named as approvers of this database's shared secrets (admin detail only); see [Recipients and Approvers](secrets.md#recipients-and-approvers). Requires database management permission. |
| `updated_at` | string (ISO 8601) | No | Last modification timestamp |
| `icons` | object | No | [Database icon](icons.md) capability of this database for the current caller, in every representation and both scopes - see [Icons Capability](#icons-capability). Absent on servers older than 20.0.0 |
| `recycle_bin` | object | No | [Recycle bin](recyclebin.md) capability of this database for the current caller, in every representation and both scopes - see [Recycle Bin Capability](#recycle-bin-capability). Absent on servers older than 20.0.0 |
| `attachment_max_size` | integer or null | No | The largest file, in bytes, that an upload of document or certificate content takes in this database; `null` where the server cannot read the limit at the moment. In [Get Database](#get-database) and [Get Database (Admin)](#get-database-admin) only - see [Attachment Size Limit](#attachment-size-limit). Absent on servers older than 20.0.0 |
| `audit` | object | No | The database's audit settings, which say whether a read of an entry's values and a delete need the user's reason. In [Get Database](#get-database) and [Get Database (Admin)](#get-database-admin) only - see [Audit Settings](#audit-settings). Absent on servers older than 20.0.0 |

!!! warning "Field-Level Authorization"
    The `disabled`, `db_supervisors`, and `include_server_supervisors` fields can only be modified by users with database management permission (Server Administrators or Database Administrators for this database). `db_admins` can only be modified by a Server Administrator, or by an owner of the database who holds the Database Administrator role. If an unauthorized user attempts to change these fields, the server returns `403 Forbidden`.

### Changing `db_admins`

*Server 20.0.0 and later.* `db_admins` lists the users and groups whose right to administer the database counts now: a right that has ended, or has not started yet, is not listed. [Update Database (Admin)](#update-database-admin) compares the list it receives with the list as it stands:

- A list sent back unchanged, in any order, changes nothing and needs no further right.
- Only a Server Administrator, or an owner of the database who holds the Database Administrator role, can change the list. Anyone else is answered `403`.
- A user or group added receives the right to administer the database, which gives no access to the contents of its entries. An ID that names no user or group answers `404`.
- A user or group taken off loses the right to administer the database and keeps everything else they hold on it.
- An owner stays on the list: taking one off answers `403`. Ownership is transferred in the Server Manager.
- A caller who adds themselves, or a group they belong to, is subject to the server's **Access granted to oneself by managers and administrators** policy (`access.self_grant`, set in the Server Manager under *Policies*): at **Forbidden** or **Needs approval** the request answers `403`.
- A change of the list that cannot be recorded in the audit trail answers `503`, and the list is not changed.
- The list is written after the other members of the request. If that write is refused, the request answers the error and the other members have been changed; sending the request again changes only the list.

### Icons Capability

*Server 20.0.0 and later.*

Every database object - client and admin scope, list and detail, compact and full - carries a read-only `icons` object. Its presence is how a client detects that the server implements [Database Icons](icons.md) as a whole: the `/icons` endpoints, the `database_icon` field on entries and folders, the validated `image_*` writes and the corrected `icon` field. When it is absent, the server is older than 20.0.0: never call `/icons`, never probe by uploading, and treat `icon` as the legacy value. A client whose JSON layer cannot tell `null` from an absent key should use this marker rather than `database_icon`.

| Field | Type | Description |
|-------|------|-------------|
| `can_upload` | boolean | Whether the current caller can upload an icon to this database right now: the server is not a mirror, the caller holds the upload right (everyone who can open the database does), and the database has fewer than `max_count` icon slots. An upload can still answer `403` / `4034`, for example when the byte quota is reached |
| `accepted_types` | array of strings | The image types an upload accepts: `["image/png"]` |
| `max_bytes` | integer | Largest accepted image, in bytes after Base64 decoding: `32768` |
| `max_side` | integer | Largest accepted width and height in pixels: `64` |
| `max_count` | integer | Largest number of icon slots a database can hold, removed icons included: `1024` |
| `batch_max` | integer | Largest number of ids in one [List Icons](icons.md#list-icons) call with `ids`: `32` |

Read the limits from this object rather than hard-coding them.

### Recycle Bin Capability

*Server 20.0.0 and later.*

Every database object - client and admin scope, list and detail, compact and full - carries a read-only `recycle_bin` object. Its presence is how a client detects that the server implements the [Recycle Bin](recyclebin.md) as a whole: the `/recyclebin` endpoints, and the `mode` parameter on [Delete Entry](entries.md#delete-entry) and [Delete Folder](folders.md#delete-folder). When it is absent, the server is older than 20.0.0: never call `/recyclebin`, and do not send `mode`.

| Field | Type | Description |
|-------|------|-------------|
| `enabled` | boolean | Whether the server keeps a recycle bin. When `false`, a delete with `mode=recycle` - or without `mode` - removes the item permanently, which is what the Windows client does under the same setting |
| `keep` | integer | How many items the bin holds: `1000` unless an administrator has changed it, and `0` when the bin is off. Beyond that number the oldest items are dropped |
| `can_manage` | boolean | Whether the current caller may see and act on the items **other** people deleted in this database. Everyone always sees what they deleted themselves, whatever this field says; restoring and destroying still need the rights described under [Recycle Bin](recyclebin.md) |

Like `icons`, this object is on every database object, but only `can_manage` describes the **current caller** on **this one** database, so it can differ from one database to the next within the same session. `enabled` and `keep` are a server-wide setting and read the same on every database of a server. `can_manage` is `true` for a server administrator, and for a user who administers this database -- whom its `db_admins` lists, directly or through a group --; for everyone else it is `false`, an administrator of another database included. Read `can_manage` from here rather than deriving it from a role, and read `enabled` before you tell a user that a deletion can be undone. See [Recycle Bin](recyclebin.md) for the endpoints and for what a caller finds in the bin.

### Attachment Size Limit

*Server 20.0.0 and later.*

[Get Database](#get-database) and [Get Database (Admin)](#get-database-admin) carry `attachment_max_size`, the largest file, in bytes, that [Upload Document or Certificate Content](entries.md#upload-document-content) takes in this database: a document's file, or one file of a certificate. The lists of databases, and the answers of [Create Database (Admin)](#create-database-admin) and [Update Database (Admin)](#update-database-admin), do not carry it.

The limit is the policy **Maximum size of an attachment** (`content.attachment.max_size`), set for the server or for the database in the Server Manager. The database's own value applies, but it cannot go above a value the server enforces; where the database sets none, the server's value applies (see the states `default` and `enforced` under [Policy Documents](policies.md#policy-documents)). It is at most `67108864` (64 MiB), and `67108864` where nothing sets it. At `0` no file can be added: only an empty upload is taken.

| Value | What it means |
|-------|---------------|
| an integer | An upload of more bytes answers `413` with `error.code` `413` and a message that names the limit, such as "The file is larger than the maximum size of an attachment in this database (64 KB). The content was not saved."; nothing is written. A file of exactly this size is taken |
| `null` | The server cannot read the database's limit at the moment. An upload that is not empty answers `503`, and nothing is written; try again later |
| absent | The server is older than 20.0.0 |

Check a file's size against `attachment_max_size` before you upload it: the server reads the whole body before it answers `413`. An administrator can change the policy at any time, and the server judges each upload by the limit in force when it arrives: read the value again when the user opens the database rather than keeping it for the whole session. Where the value is `null` or absent, check only the route's own maximum of 64 MiB; the server still judges the upload. Match the status and `error.code`, never the message, which is localizable.

### Audit Settings

*Server 20.0.0 and later.*

[Get Database](#get-database) and [Get Database (Admin)](#get-database-admin) carry `audit`, the database's audit settings by their setting id, each a boolean and never left out. It is the object that [Open a Database](channel.md#open-a-database) of the client channel answers, from the same settings. The lists of databases, and the answers of [Create Database (Admin)](#create-database-admin) and [Update Database (Admin)](#update-database-admin), do not carry it.

```json
"audit": {
    "audit.log_secret_access": false,
    "audit.reason.delete": true,
    "audit.reason.reveal": true
}
```

| Member | `true` means |
|--------|--------------|
| `audit.log_secret_access` | Each use of a password or another protected value in this database is recorded in the audit trail. It concerns the apps that sync the database through the [client channel](channel.md), which report each use; the REST reads of an entry's values and of its one-time code are recorded in any case |
| `audit.reason.delete` | A delete needs the user's reason: [Delete Entry](entries.md#delete-entry), [Delete Folder](folders.md#delete-folder) and the recycle bin's [Delete Item](recyclebin.md#delete-item) and [Empty Recycle Bin](recyclebin.md#empty-recycle-bin) answer `403` with `error.word` `reason required` without one. Set by the server's policy **Ask for a reason before deleting**, or by the database's own setting to ask for a reason when deleting |
| `audit.reason.reveal` | A read that hands out a password or another protected value needs the user's reason: [Get Entry](entries.md#get-entry) and [Get One-Time Code](entries.md#get-one-time-code) answer `403` with `error.word` `reason required` without one. Set by the server's policy **Ask for a reason before revealing a secret value** |

The reason travels in the `X-PD-Reason` header; see [A Reason for Reading or Deleting](entries.md#users-reason).

**Fail closed.** Where the server cannot read the database's audit settings at the moment, all three members are `true`, and every request listed above needs a reason until the settings can be read again.

An administrator can change the settings at any time, and the server judges each request by the settings in force when it arrives: read `audit` again each time the user opens the database, and handle `403` with `error.word` `reason required` also where `audit` said that no reason is asked. Ignore a member you do not know, treat a member that is not a boolean as `true`, and treat a database without `audit` -- on a server older than 20.0.0 -- as one that asks for no reason.

---

## Client Endpoints

These endpoints are available in both `client` and `admin` sessions. They return only databases the authenticated user has read access to.

!!! warning "Read-only for client scope"
    Only `GET` is supported under `/v2.0/databases/*`. Any attempt to create (`POST`), modify (`PATCH`), or delete (`DELETE`) a database on this path returns `405 Method Not Allowed`. Database management operations are **admin-only** and live under [`/v2.0/admin/databases`](#admin-endpoints) -- the session must be opened with `"scope": "admin"` at login.

!!! note "A database not converted to the new format"
    *Server 20.0.0 and later.* A database that the server holds but has not converted to the new format is listed and returned by the routes on this page like every other database. Every request for its contents -- children, entries, folders, search, categories, icons, recycle bin, a new, changed or deleted permission, and [Update Database](#update-database-admin) -- answers `501 Not Implemented` with the message "This database is not available on this server: it has not been converted to the new format." Keep the database in the list and tell the user that it cannot be opened on this server; match the status, not the message.

### Disabled Databases

*Server 20.0.0 and later.* An administrator can disable a database (`disabled` in the [full representation](#database-object), set with [Update Database (Admin)](#update-database-admin) or in the Server Manager). While it is disabled, the database grants no permission to anyone:

- In a client-scope session [List Databases](#list-databases) leaves it out, and `total` does not count it.
- In a client-scope session every route under `/v2.0/databases/{db_id}` -- [Get Database](#get-database), children, folders, entries, search, categories, icons and the recycle bin -- answers `404 Not Found`, the same answer as for an id the server does not hold. A session that is already working with the database gets the `404` at its next request.
- A shared secret cannot be created for one of its entries (`403`), and the HTTPS page of a shared link of one of its entries answers as for a link that does not exist; see [Access URLs](secrets.md#access-urls).
- The [admin endpoints](#admin-endpoints) are unchanged: [List All Databases (Admin)](#list-all-databases-admin) lists a disabled database, and [Get Database (Admin)](#get-database-admin), [Update Database (Admin)](#update-database-admin) and the database's [permissions](permissions.md) read and change it, for an administrator who manages it.

Enabling the database again (`"disabled": false`) gives its users back what their permissions allow. Handle the `404` like the one for an unknown id: close the database's views and list the databases again.

### Databases Not Available at the Moment

*Server 20.0.0 and later.* A database is not available while the server converts its permissions to the form in which Server 20.0.0 keeps them in each database -- after an upgrade from an earlier version, once for every database it holds, and for a database added later from an earlier version's file -- and where the server could not convert them, until it has. A database created on a server of version 20.0.0 is available at once. While a database is not available:

- In a client-scope session [List Databases](#list-databases) leaves it out, and `total` does not count it.
- In a client-scope session every route under `/v2.0/databases/{db_id}` -- [Get Database](#get-database), children, folders, entries, search, categories, icons and the recycle bin -- answers `503 Service Unavailable` with `error.code` `503` and the message "This database is not available at the moment. Try again later." The routes of the [client channel](channel.md) under it answer `503` with the word `not served` and the channel's own message instead (see [The Database Gate](channel.md#the-database-gate)).
- In an admin-scope session [Get Database (Admin)](#get-database-admin), the routes of its contents, [Update Database (Admin)](#update-database-admin) and the database's [permissions](permissions.md) answer the same `503`, and nothing is changed. [List All Databases (Admin)](#list-all-databases-admin) lists it.
- A shared secret cannot be created for one of its entries (`503`), and the HTTPS page of a shared secret of one of its entries answers `503` with the same message, its warning page and its content alike. The secret itself is not changed: once the database is available, its page opens as before, within its own expiry, open count and approval; see [Access URLs](secrets.md#access-urls).

The database is not gone and the user has not lost access: keep what the app holds of it and the user's unsaved input, try again later, and list the databases again; it is listed again once it is available. Match the status, never the message.

### List Databases

```
GET /v2.0/databases
```

Returns a paginated list of databases accessible by the authenticated user. Only databases the user may open are included -- *Server 20.0.0 and later:* those a permission in force opens for the user or for a group the user belongs to, also where it gives nothing inside the database (see [Permissions](permissions.md)) --; in a client-scope session a database an administrator has disabled is not (*Server 20.0.0 and later*, see [Disabled Databases](#disabled-databases)), nor one that is not available at the moment (see [Databases Not Available at the Moment](#databases-not-available-at-the-moment)). Returns the compact representation (no admin-specific fields).

#### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `offset` | integer | No | Pagination offset (default: `0`) |
| `limit` | integer | No | Pagination limit (default: `100`) |

#### Response

`200 OK`

```json
{
    "data": [
        {
            "id": "E79BDEB2-1A58-4715-B74C-28A87A2AFD37",
            "name": "Corporate Passwords.pdepot",
            "description": "Main corporate password database",
            "updated_at": "2025-02-28T13:22:22.753Z",
            "icons": {
                "can_upload": true,
                "accepted_types": ["image/png"],
                "max_bytes": 32768,
                "max_side": 64,
                "max_count": 1024,
                "batch_max": 32
            },
            "recycle_bin": {
                "enabled": true,
                "keep": 1000,
                "can_manage": false
            }
        }
    ],
    "total": 1,
    "offset": 0,
    "limit": 100
}
```

#### Error Responses

| Status | Description |
|--------|-------------|
| `401 Unauthorized` | Missing or invalid authentication token |

#### Example

=== "curl"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/databases?offset=0&limit=100" \
        -H "Authorization: Bearer <token>"
    ```

---

### Get Database

```
GET /v2.0/databases/{id}
```

Returns details of a specific database that the user has access to. Returns the compact representation (no admin-specific fields).

#### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (UUID) | Yes | Database unique identifier |

#### Response

`200 OK`

```json
{
    "id": "E79BDEB2-1A58-4715-B74C-28A87A2AFD37",
    "name": "Corporate Passwords.pdepot",
    "description": "Main corporate password database",
    "updated_at": "2025-02-28T13:22:22.753Z",
    "icons": {
        "can_upload": true,
        "accepted_types": ["image/png"],
        "max_bytes": 32768,
        "max_side": 64,
        "max_count": 1024,
        "batch_max": 32
    },
    "recycle_bin": {
        "enabled": true,
        "keep": 1000,
        "can_manage": false
    },
    "attachment_max_size": 67108864,
    "audit": {
        "audit.log_secret_access": false,
        "audit.reason.delete": false,
        "audit.reason.reveal": false
    }
}
```

#### Error Responses

| Status | Description |
|--------|-------------|
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Insufficient permissions to access this database |
| `404 Not Found` | Database not found or not accessible to you, or (*Server 20.0.0 and later*, in a client-scope session) disabled by an administrator -- see [Disabled Databases](#disabled-databases) |
| `503 Service Unavailable` | *Server 20.0.0 and later.* The database is not available at the moment (see [Databases Not Available at the Moment](#databases-not-available-at-the-moment)). Try again later |

#### Example

=== "curl"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/databases/E79BDEB2-1A58-4715-B74C-28A87A2AFD37" \
        -H "Authorization: Bearer <token>"
    ```

---

## Categories

*Server 20.0.0 and later.*

A database carries its own list of **category names** -- the picker the Windows client offers in its entry and folder editors, kept in the database file. [List Categories](#list-categories) reads it; there is no route that writes it, because a name reaches the list by being saved on an item (see [How a Category Is Created](#how-a-category-is-created)).

| Method | Path | Description |
|--------|------|-------------|
| `GET` | [`/v2.0/databases/{db}/categories`](#list-categories) | The category names the database carries |

!!! note "Detecting support"
    Categories have **no capability object** on the database object, the way [`icons`](#icons-capability) and [`recycle_bin`](#recycle-bin-capability) do: the route itself is the test. A server older than 20.0.0 answers a plain `404` -- and so does a database that does not exist or that you may not reach, so make the call on a database you have already read, and re-read it when an editor opens rather than keeping it for the session: a name can be removed in a Password Depot client, and another client can add one

### List Categories

```
GET /v2.0/databases/{db}/categories
```

Returns the category names of the database, as plain strings, sorted and without duplicates. This is metadata about the database, like the [icon list](icons.md): it names no entry, and it says nothing about who may read one. Whoever may open the database may read it: in a `client` session everyone with the database-level `use` right, in an `admin` session everyone who manages the database. A database the caller cannot reach answers `404`, exactly as elsewhere in this scope.

The list is **not paginated**. There is no `offset` and no `limit` on this route, and `data` is always the whole list -- an entry editor needs all of it, and it is a handful of short strings even in a large database.

#### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `db` | string (UUID) | Yes | Database ID |

#### Response

`200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `data` | array of strings | The category names, sorted and without duplicates |
| `total` | integer | Number of names in `data` |

```json
{
    "data": ["Banking", "Internet", "Social"],
    "total": 3
}
```

A database with no category answers the same envelope, empty:

```json
{
    "data": [],
    "total": 0
}
```

#### Error Responses

| Status | `error.code` | Meaning |
|:------:|:------------:|---------|
| `401` | `401` | Missing or invalid authentication token |
| `404` | `404` | Database not found or not accessible to you, or a path segment after `/categories`. Also the answer of a server older than 20.0.0 |
| `405` | `405` | Method other than `GET` (`Allow: GET`) |
| `503` | `503` | The database is not available at the moment (see [Databases Not Available at the Moment](#databases-not-available-at-the-moment)). Try again later |

#### Examples

=== "curl"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/databases/E79BDEB2-1A58-4715-B74C-28A87A2AFD37/categories" \
        -H "Authorization: Bearer <token>"
    ```

=== "PowerShell"

    ```powershell
    . .\PD-RestClient-v2.ps1
    $session = Connect-PDServer -Server "<server>" -Username "<user>" -Password "<password>"
    $db = "E79BDEB2-1A58-4715-B74C-28A87A2AFD37"

    (Get-PDDatabaseCategories -Session $session -DatabaseId $db).data
    ```

---

### How a Category Is Created

*Server 20.0.0 and later.*

A category is created by **saving an item with it**. Create or update an [entry](entries.md#create-entry) or a [folder](folders.md#create-folder) with a `category` this list does not already hold, and the name is added to the list. The item's `category` is stored trimmed, and in the list's spelling where the list holds the name in another letter case. Nothing is refused for it, and no permission beyond the one the write already needs is involved.

| Rule | What it means |
|------|---------------|
| **Entries and folders both** | [Create Entry](entries.md#create-entry), [Update Entry](entries.md#update-entry), [Create Folder](folders.md#create-folder) and [Update Folder](folders.md#update-folder) all add the name |
| **The match ignores letter case** | Sending `"banking"` where the list holds `"Banking"` adds nothing to the list, and the item takes the list's spelling: it is stored, and answered, as `"Banking"` |
| **An update adds it even when the body is silent** | A `PATCH` adds the item's category as it stands after the write, so an item whose category predates this and is missing from the list puts it there the next time the item is saved, and an item whose category the list holds in another letter case takes the list's spelling |
| **Trimmed; a blank value is no category** | Surrounding spaces are removed before the item is stored and the name is added. An empty `category`, or one of spaces only, means that the item has no category, and adds nothing |
| **No route here removes a name** | Deleting the last entry or folder of a category leaves the category in the list, and no per-object route removes a name. An app that syncs the database through the [client channel](channel.md#push-changes), such as Password Depot for Windows, deletes one, so a name can disappear between two reads |

A client that shows a category picker should re-read [List Categories](#list-categories) after it has saved an item with a category the list did not hold, or add the name to its own copy of the list in the spelling this route returns.

---

## Admin Endpoints

These endpoints require an **admin-scoped session** (`"scope": "admin"` at login).

!!! note "Filtered Pagination for Database Administrators"
    Database Administrators only see databases they are designated to manage. Server Administrators see all databases. The `total` count reflects the number of databases visible to the caller.

### List All Databases (Admin)

```
GET /v2.0/admin/databases
```

Returns a paginated list of databases on the server. Returns the compact representation (use [Get Database (Admin)](#get-database-admin) to retrieve the full representation for a specific database).

#### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `offset` | integer | No | Pagination offset (default: `0`) |
| `limit` | integer | No | Pagination limit (default: `100`) |

#### Response

`200 OK`

```json
{
    "data": [
        {
            "id": "E79BDEB2-1A58-4715-B74C-28A87A2AFD37",
            "name": "Corporate Passwords.pdepot",
            "description": "Main corporate password database",
            "updated_at": "2025-02-28T13:22:22.753Z",
            "icons": {
                "can_upload": true,
                "accepted_types": ["image/png"],
                "max_bytes": 32768,
                "max_side": 64,
                "max_count": 1024,
                "batch_max": 32
            },
            "recycle_bin": {
                "enabled": true,
                "keep": 1000,
                "can_manage": false
            }
        },
        {
            "id": "CD089F93-A0CF-475E-A7A0-7F060D005A8D",
            "name": "IT Department.pdepot",
            "description": "Shared IT team credentials",
            "updated_at": "2022-10-17T10:58:40.349Z",
            "icons": {
                "can_upload": true,
                "accepted_types": ["image/png"],
                "max_bytes": 32768,
                "max_side": 64,
                "max_count": 1024,
                "batch_max": 32
            },
            "recycle_bin": {
                "enabled": true,
                "keep": 1000,
                "can_manage": false
            }
        }
    ],
    "total": 64,
    "offset": 0,
    "limit": 100
}
```

#### Error Responses

| Status | Description |
|--------|-------------|
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Session does not have admin scope |

#### Example

=== "curl"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/admin/databases?offset=0&limit=100" \
        -H "Authorization: Bearer <token>"
    ```

---

### Create Database (Admin)

```
POST /v2.0/admin/databases
```

Creates a new database.

*Server 20.0.0 and later.* The caller becomes the owner of the new database, and the users and groups in `db_admins` administer it. The owner and the administrators see every folder and entry of the database listed, with its name, user name and URLs (the level `view`), but not its passwords or other secret values, and they cannot add, change or delete entries: for that, the owner gives themselves a permission, for example with [Create Permission](permissions.md#create-permission), to which the server's **Access granted to oneself by managers and administrators** policy applies (see [Authorization](permissions.md#authorization)).

#### Request Body

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `name` | string | Yes | Database name. Must follow the [Database Name Rules](#database-name-rules) below. |
| `description` | string | No | Database description |
| `disabled` | boolean | No | Whether the database is disabled (default: `false`). Requires database management permission. |
| `db_admins` | array of strings | No | IDs of the users and groups that administer the new database. Requires database management permission. |
| `db_supervisors` | array of UUIDs | No | User IDs of the database's own approvers of shared secrets. Requires database management permission. |
| `include_server_supervisors` | boolean | No | Whether the server's approvers can also be named as approvers of this database's shared secrets (default: `true`). Requires database management permission. |

```json
{
    "name": "New Database",
    "description": "A new password database"
}
```

##### Database Name Rules

The API enforces the following rules on database names. Submitting a name that violates any rule returns `400 Bad Request`.

*Server 20.0.0 and later.* A database's name ends in `.pdepot`. A name sent with `.pswe` or `.pswd` at its end is stored with `.pdepot` in its place, and any other name that does not end in `.pdepot` is stored with `.pdepot` appended; the response carries the stored name. A server upgraded to 20.0.0 lists its databases named `.pswe` or `.pswd` with `.pdepot` in their place, except where another database already has that name; such a database keeps its name until it is renamed. Refer to databases by `id`.

| Rule | Example of rejected value |
|------|---------------------------|
| No path separators | `"foo/bar"`, `"foo\\bar"` |
| No drive letter or alternate data stream separator | `"C:\\evil"`, `"name:stream"` |
| No `..` sequence anywhere in the name | `"../../evil"`, `"..\\evil"`, `"foo..bar"` |
| No wildcards or shell metacharacters | `"weird*file"`, `"name?"`, `"a<b>c"`, `'na"me'`, `"a\|b"` |
| No control characters (bytes 0x00-0x1F) including tabs and newlines | `"bad\\ttab"`, `"line1\\nline2"` |
| No leading or trailing dots | `".leading"`, `"trailing."` |
| No leading or trailing whitespace | `"  spaces  "` |
| No reserved Windows device names (with or without extension) | `"CON"`, `"PRN"`, `"AUX"`, `"NUL"`, `"COM1"`..`"COM9"`, `"LPT1"`..`"LPT9"` |
| Length between 1 and 200 characters | -- |

The same rules are enforced when renaming a database via `PATCH /v2.0/admin/databases/{id}`.

#### Response

`201 Created`, with the new database object.

```json
{
    "id": "F5A6B7C8-D9E0-1234-ABCD-567890123456",
    "name": "New Database.pdepot",
    "description": "A new password database",
    "updated_at": "2025-02-17T09:00:00.000Z",
    "icons": {
        "can_upload": true,
        "accepted_types": ["image/png"],
        "max_bytes": 32768,
        "max_side": 64,
        "max_count": 1024,
        "batch_max": 32
    },
    "recycle_bin": {
        "enabled": true,
        "keep": 1000,
        "can_manage": false
    }
}
```

#### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | Invalid or missing required fields |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Session does not have admin scope, or attempted to set restricted fields without database management permission |
| `409 Conflict` | A database with this name already exists -- *Server 20.0.0 and later:* the name as it is stored, ending in `.pdepot`; nothing is created |

#### Example

=== "curl"

    ```bash
    curl -X POST "https://<server>:8714/v2.0/admin/databases" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "name": "New Database",
            "description": "A new password database"
        }'
    ```

---

### Get Database (Admin)

```
GET /v2.0/admin/databases/{id}
```

Returns the **full representation** of a specific database, including size, entry count, admin assignments, and other management fields.

#### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (UUID) | Yes | Database unique identifier |

#### Response

`200 OK`

```json
{
    "id": "E79BDEB2-1A58-4715-B74C-28A87A2AFD37",
    "name": "Corporate Passwords.pdepot",
    "description": "Main corporate password database",
    "size": 2462395,
    "entries_count": 391,
    "icons_count": 31,
    "disabled": false,
    "db_admins": [
        "83664092-DF61-45F0-AEA5-DD9E14C8C519"
    ],
    "db_owners": [
        "83664092-DF61-45F0-AEA5-DD9E14C8C519"
    ],
    "db_supervisors": [
        "83664092-DF61-45F0-AEA5-DD9E14C8C519"
    ],
    "include_server_supervisors": true,
    "updated_at": "2025-02-28T13:22:22.753Z",
    "icons": {
        "can_upload": true,
        "accepted_types": ["image/png"],
        "max_bytes": 32768,
        "max_side": 64,
        "max_count": 1024,
        "batch_max": 32
    },
    "recycle_bin": {
        "enabled": true,
        "keep": 1000,
        "can_manage": false
    },
    "attachment_max_size": 67108864,
    "audit": {
        "audit.log_secret_access": false,
        "audit.reason.delete": false,
        "audit.reason.reveal": false
    }
}
```

#### Error Responses

| Status | Description |
|--------|-------------|
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Session does not have admin scope |
| `404 Not Found` | Database not found |
| `503 Service Unavailable` | *Server 20.0.0 and later.* The database is not available at the moment (see [Databases Not Available at the Moment](#databases-not-available-at-the-moment)). Try again later |

#### Example

=== "curl"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/admin/databases/E79BDEB2-1A58-4715-B74C-28A87A2AFD37" \
        -H "Authorization: Bearer <token>"
    ```

---

### Update Database (Admin)

```
PATCH /v2.0/admin/databases/{id}
```

Updates an existing database. Include only the fields you want to update.

#### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (UUID) | Yes | Database unique identifier |

#### Request Body

```json
{
    "description": "Updated description",
    "db_admins": [
        "83664092-DF61-45F0-AEA5-DD9E14C8C519",
        "3D1C91F6-754D-427E-9D76-8CC20E8C326E"
    ]
}
```

#### Response

`200 OK`

```json
{
    "id": "E79BDEB2-1A58-4715-B74C-28A87A2AFD37",
    "name": "Corporate Passwords.pdepot",
    "description": "Updated description",
    "size": 2462395,
    "entries_count": 391,
    "icons_count": 31,
    "disabled": false,
    "db_admins": [
        "3D1C91F6-754D-427E-9D76-8CC20E8C326E",
        "83664092-DF61-45F0-AEA5-DD9E14C8C519"
    ],
    "db_owners": [
        "83664092-DF61-45F0-AEA5-DD9E14C8C519"
    ],
    "db_supervisors": [
        "83664092-DF61-45F0-AEA5-DD9E14C8C519"
    ],
    "include_server_supervisors": true,
    "updated_at": "2025-03-10T11:00:00.000Z",
    "icons": {
        "can_upload": true,
        "accepted_types": ["image/png"],
        "max_bytes": 32768,
        "max_side": 64,
        "max_count": 1024,
        "batch_max": 32
    },
    "recycle_bin": {
        "enabled": true,
        "keep": 1000,
        "can_manage": false
    }
}
```

#### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | Invalid fields |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Session does not have admin scope, attempted to modify restricted fields without database management permission, or (*Server 20.0.0 and later*) a change of `db_admins` the caller may not make -- see [Changing `db_admins`](#changing-db_admins) |
| `404 Not Found` | Database not found, or (*Server 20.0.0 and later*) an ID in `db_admins` that names no user or group of the server |
| `409 Conflict` | Database name conflict: another database has the new name -- *Server 20.0.0 and later:* the name as it is stored, ending in `.pdepot`; nothing is changed |
| `501 Not Implemented` | *Server 20.0.0 and later.* The database has not been converted to the new format; nothing is changed |
| `503 Service Unavailable` | *Server 20.0.0 and later.* The database is not available at the moment (see [Databases Not Available at the Moment](#databases-not-available-at-the-moment)), or the change could not be written to the database or recorded in the audit trail. Nothing is changed, except where the refused write is that of `db_admins`: the other members of the request have been changed then (see [Changing `db_admins`](#changing-db_admins)). Try again later |

#### Example

=== "curl"

    ```bash
    curl -X PATCH "https://<server>:8714/v2.0/admin/databases/E79BDEB2-1A58-4715-B74C-28A87A2AFD37" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "description": "Updated description",
            "db_admins": [
                "83664092-DF61-45F0-AEA5-DD9E14C8C519",
                "3D1C91F6-754D-427E-9D76-8CC20E8C326E"
            ]
        }'
    ```

---

### Delete Database (Admin)

```
DELETE /v2.0/admin/databases/{id}
```

Deletes a database.

#### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (UUID) | Yes | Database unique identifier |

#### Response

`204 No Content`

No response body.

#### Error Responses

| Status | Description |
|--------|-------------|
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Session does not have admin scope |
| `404 Not Found` | Database not found |

#### Example

=== "curl"

    ```bash
    curl -X DELETE "https://<server>:8714/v2.0/admin/databases/E79BDEB2-1A58-4715-B74C-28A87A2AFD37" \
        -H "Authorization: Bearer <token>"
    ```
