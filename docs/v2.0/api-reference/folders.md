# Folders & Navigation

Reference for folder management and explorer-style navigation within databases. Folders form a hierarchical tree structure similar to a file system -- each folder can contain sub-folders and password entries.

In v2.0, folders are a first-class resource. In v1.0, folders were represented as entries with `itemclass=-1`; this is no longer the case.

---

## Folder Object

The folder object uses different representations depending on context:

- **List/children** responses return a **compact representation**: basic metadata without `comments` or image details.
- **Detail** responses (`GET /v2.0/databases/{db}/folders/{id}`) return the **full representation** with all fields, including `author`, `comments`, and image fields.

### Compact Representation

Returned by list/children endpoints and create/update responses.

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `type` | string | No | Always `"folder"` |
| `id` | string (UUID) | No | Unique identifier (server-generated). Treat it as an opaque string and compare ids without regard to letter case. *Server 20.0.0 and later:* ids are in lower case, also those of items from an earlier server; an item that another client created under an id of its own can carry that client's letter case, so a database can hold both forms |
| `name` | string | Yes | Folder name |
| `icon` | string | No | File name of a standard icon, always `ico0.svg` to `ico134.svg`, served at [`/file/{icon}`](overview.md#entry-icons): the standard icon selected by `image_index`, otherwise the standard folder icon `ico3.svg`. When `database_icon` is set, this is `ico3.svg` and serves as the fallback. *Changed in Server 20.0.0:* earlier servers returned `ico3.svg` whatever `image_index` said, or `<image_name>.ico` for some custom icons. |
| `database_icon` | object or null | No | The [database icon](icons.md) the folder uses: `{"id", "name", "version"}` of an icon in the folder's own database, or `null` when the folder uses a standard icon or its custom icon no longer exists. It carries no image data - fetch the image with [List Icons](icons.md#list-icons) or [Get Icon](icons.md#get-icon) and cache it by `version`. Absent on servers older than 20.0.0: treat a missing field as "not supported". |
| `importance` | string | Yes | Importance level: `"low"`, `"normal"`, or `"high"` -- the same level the Windows, macOS, iOS and Android clients show (default: `"normal"`). A write of any other string answers `400` with nothing written; `""` and `null` leave the stored level as it is (*Server 20.0.0 and later*) |
| `category` | string | Yes | Category label. *Server 20.0.0 and later:* stored trimmed, a blank value means no category, and a name the database's [category list](databases.md#list-categories) holds in another letter case takes the list's spelling; saving a folder with a category the list does not hold adds it there -- see [How a Category Is Created](databases.md#how-a-category-is-created) |
| `tags` | string | Yes | Tags (comma-separated) |
| `has_second_pass` | boolean | No | Whether the folder is protected by a second password |
| `updated_at` | string (ISO 8601) | No | Last modification timestamp (UTC, RFC 3339, trailing `Z`) |
| `entry_count` | integer | No | Entries in this folder at any depth that the caller may see, links included. Items in the recycle bin do not count towards a live folder; a recycled folder in the recycle bin counts its own contents. *Server 20.0.0 and later:* the key is absent on earlier servers, so a client can test for it. |
| `folder_count` | integer | No | Subfolders of this folder at any depth that the caller may see, by the same rule as `entry_count`. *Server 20.0.0 and later:* the key is absent on earlier servers. |

### Full Representation

Returned by the detail endpoint (`GET /v2.0/databases/{db}/folders/{id}`). Includes all compact fields plus:

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `author` | string | No | Author of the folder (read-only) |
| `image_custom` | boolean | Yes | `true` when the folder uses a [database icon](icons.md), `false` when it uses a standard icon. See [Assigning an icon](#assigning-an-icon) |
| `image_index` | integer | Yes | With `image_custom` `false`: the number of the standard icon, `0` to `134`. With `image_custom` `true`: a position the server maintains for the desktop clients - ignore it when reading; it is ignored when written |
| `image_name` | string | Yes | With `image_custom` `true`: the `name` of an icon stored in this database (e.g., `"example.com"`) - not a file name. Empty otherwise |
| `comments` | string | Yes | Folder comments/notes. May require `X-Second-Password` header if `has_second_pass` is `true`. |

!!! info "Second Password Protection"
    Folders can be protected with an optional second password. When `has_second_pass` is `true`, retrieving the full representation (including `comments`) requires the `X-Second-Password` request header with the correct password. The same correct `X-Second-Password` is also **required and verified** when **updating** a protected folder (`PATCH`); a wrong or missing second password is rejected with `403 Forbidden` and `error.code` `4031`.

    Both headers must be **Base64-encoded** (UTF-8 bytes → Base64). This ensures reliable transport of passwords containing non-ASCII characters (e.g., umlauts, accented letters).

    | Header | Description |
    |--------|-------------|
    | `X-Second-Password` | Base64-encoded current second password (required to read/modify protected fields) |
    | `X-New-Second-Password` | Base64-encoded new second password (to set, change, or remove protection) |

    To **change or remove** second password protection, send `X-New-Second-Password` together with the correct current `X-Second-Password` (to remove, set `X-New-Second-Password` to an empty string; both Base64-encoded).

!!! warning "Second passwords in Server 20.0.0"
    *Server 20.0.0 and later.* A second password protects entries. A folder that was protected by one on an earlier server has none of its own after the upgrade (`has_second_pass` is `false`): the entries it held keep theirs, and the folder can be renamed, moved and moved to the recycle bin like any other folder. Destroying a folder that holds an entry protected by a second password is refused, and so is `X-New-Second-Password` on [Create Folder](#create-folder) and [Update Folder](#update-folder): `403` with `error.code` `4030`, and nothing is written. See [Second Password Protection](entries.md#second-password-protection).

---

## Path / Breadcrumb

Several responses include a `path` array: the folders that hold the current item, from its own folder up to the top level of the database. This enables breadcrumb navigation in client UIs without extra API calls.

```json
"path": [
    { "id": "174992DC-06A2-475F-BC6E-CD8768B2C054", "name": "Servers" },
    { "id": "3BF225B7-48BC-4AA4-888D-605E61A0F2D4", "name": "Infrastructure" }
]
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (UUID) | Ancestor folder ID |
| `name` | string | Ancestor folder name |

**Rules:**

- Elements are ordered from the current item towards the root: the first element is the folder that holds the item, the last one the top-level folder. Reverse the array to show the path from the top down.
- For **root-level** items, `path` is an empty array `[]`.
- The current folder itself is **not** included in the `path`.

**Where it appears:**

| Endpoint | Description |
|----------|-------------|
| `GET .../children` | Ancestors of the folder being listed |
| `GET .../folders/{id}` | Ancestors of the requested folder |
| `GET .../entries/{id}` | The folders that hold the entry |
| `GET .../search` | Each result: the folders that hold it (see [Search](search.md)) |

---

## List Children (Navigation)

The primary navigation endpoint for explorer-style browsing. Returns both **folders** and **entries** that are direct children of a given location, similar to how OneDrive, Google Drive, and Dropbox APIs work.

### Root-Level Children

```
GET /v2.0/databases/{db}/children
```

Returns a paginated list of all items (folders and entries) at the root level of a database. *Server 20.0.0 and later:* only the items the user may see are listed; a user whose permissions open the database and give nothing inside it gets an empty list (`200`).

### Folder Children

```
GET /v2.0/databases/{db}/folders/{id}/children
```

Returns a paginated list of all items (folders and entries) inside a specific folder.

From Server 20.0.0, both children endpoints include accessible `encrypted_file` and `certificate` entries. They use the compact entry representation and always report `has_otp: false`; type-specific fields require [Get Entry](entries.md#get-entry). Existing database policies, permissions and recycle-bin filtering still apply. Server 19.x excludes these types.

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `db` | string (UUID) | Yes | Database ID |
| `id` | string (UUID) | Yes | Parent folder ID (folder children only) |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `offset` | integer | No | Pagination offset (default: `0`) |
| `limit` | integer | No | Pagination limit (default: `100`) |

### Response

`200 OK`

The response envelope includes the ancestor `path` followed by the `data` array and pagination metadata. Each item in the `data` array includes a `type` field so the client can distinguish between them -- folders have `type: "folder"`, while entries have a specific type such as `"password"`, `"credit_card"`, etc. Folder items use the compact folder representation; entry items use the compact entry representation (without `password`).

The `path` array contains the folders above the current folder, nearest first (not including the current folder itself). Each element provides the `id` and `name` of an ancestor. For root-level requests, `path` is an empty array.

| Field | Type | Description |
|-------|------|-------------|
| `path` | array of objects | Ancestor breadcrumb trail (see [Path / Breadcrumb](#path-breadcrumb)) |
| `data` | array | Items in this folder (folders and entries) |
| `total` | integer | Total number of items |
| `offset` | integer | Current pagination offset |
| `limit` | integer | Current pagination limit |

```json
{
    "path": [
        {
            "id": "3BF225B7-48BC-4AA4-888D-605E61A0F2D4",
            "name": "Infrastructure"
        }
    ],
    "data": [
        {
            "type": "folder",
            "id": "f1a2b3c4-d5e6-7890-abcd-ef1234567890",
            "name": "Production",
            "icon": "ico3.svg",
            "database_icon": null,
            "importance": "normal",
            "category": "",
            "tags": "",
            "has_second_pass": false,
            "updated_at": "2024-02-05T16:30:00.000Z",
            "entry_count": 12,
            "folder_count": 3
        },
        {
            "type": "folder",
            "id": "f2b3c4d5-e6f7-8901-bcde-f12345678901",
            "name": "Staging",
            "icon": "ico3.svg",
            "database_icon": null,
            "importance": "high",
            "category": "Infrastructure",
            "tags": "cloud,aws,azure",
            "has_second_pass": false,
            "updated_at": "2024-02-12T11:00:00.000Z",
            "entry_count": 4,
            "folder_count": 0
        },
        {
            "type": "password",
            "id": "e1a2b3c4-d5e6-7890-abcd-ef1234567890",
            "name": "GitHub Account",
            "has_second_pass": false,
            "has_otp": false,
            "totp": {
              "state": "none"
            },
            "warning": null,
            "login": "devteam",
            "url": "https://github.com",
            "icon": "ico12.svg",
            "database_icon": null,
            "importance": "normal",
            "category": "",
            "tags": "",
            "updated_at": "2024-11-20T16:45:00.000Z",
            "expires_at": null
        }
    ],
    "total": 3,
    "offset": 0,
    "limit": 100
}
```

!!! tip "Explorer-Style Navigation"
    This endpoint is designed for building explorer/tree-view interfaces:

    1. Call `GET /databases/{db}/children` to load the root level.
    2. Display folders in the tree view and entries in the list view.
    3. When the user clicks a folder, call `GET /databases/{db}/folders/{folder_id}/children` to load its contents.
    4. To inspect or edit a specific item, use `GET /databases/{db}/folders/{id}` or `GET /databases/{db}/entries/{id}`.

### Error Responses

| Status | Description |
|--------|-------------|
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Insufficient permissions to access this database |
| `404 Not Found` | Database or folder not found |
| `503 Service Unavailable` | *Server 20.0.0 and later.* The database is not available at the moment (see [Databases Not Available at the Moment](databases.md#databases-not-available-at-the-moment)). Try again later |

### Examples

=== "curl (root)"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/children?offset=0&limit=100" \
        -H "Authorization: Bearer <token>"
    ```

=== "curl (folder)"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/folders/f1a2b3c4-d5e6-7890-abcd-ef1234567890/children" \
        -H "Authorization: Bearer <token>"
    ```

---

## Get Folder

```
GET /v2.0/databases/{db}/folders/{id}
```

Returns the **full representation** of a specific folder, including `comments` and the ancestor `path` for breadcrumb navigation. If the folder is protected by a second password, the `X-Second-Password` header is required.

*Server 20.0.0 and later.* A folder you may not read yourself, but that lies on the way to an entry you may read, is listed by the children endpoints - with the counts of what you may see below it - so that the entry can be reached. The folder itself is not readable: Get Folder answers `403`, and [Search](search.md) does not return it.

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `db` | string (UUID) | Yes | Database ID |
| `id` | string (UUID) | Yes | Folder unique identifier |

### Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `X-Second-Password` | Conditional | Base64-encoded. Required if the folder has a second password (`has_second_pass: true`) |

### Response

`200 OK`

```json
{
    "path": [
        {
            "id": "3BF225B7-48BC-4AA4-888D-605E61A0F2D4",
            "name": "Infrastructure"
        }
    ],
    "type": "folder",
    "id": "f1a2b3c4-d5e6-7890-abcd-ef1234567890",
    "name": "Servers",
    "icon": "ico3.svg",
    "database_icon": null,
    "importance": "normal",
    "category": "Infrastructure",
    "tags": "production,servers",
    "has_second_pass": false,
    "author": "admin",
    "image_custom": false,
    "image_index": 3,
    "image_name": "",
    "comments": "All production server credentials are stored here.",
    "updated_at": "2024-02-05T16:30:00.000Z",
    "entry_count": 12,
    "folder_count": 3
}
```

### Error Responses

| Status | Description |
|--------|-------------|
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Insufficient permissions (`error.code` `403`), or a missing/incorrect `X-Second-Password` on a protected folder (`error.code` `4031`) |
| `404 Not Found` | Database or folder not found |
| `503 Service Unavailable` | *Server 20.0.0 and later.* The database is not available at the moment (see [Databases Not Available at the Moment](databases.md#databases-not-available-at-the-moment)). Try again later |

### Example

=== "curl"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/folders/f1a2b3c4-d5e6-7890-abcd-ef1234567890" \
        -H "Authorization: Bearer <token>"
    ```

=== "curl (with second password)"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/folders/f1a2b3c4-d5e6-7890-abcd-ef1234567890" \
        -H "Authorization: Bearer <token>" \
        -H "X-Second-Password: $(echo -n 'mySecretPass' | base64)"
    ```

---

## Create Folder

```
POST /v2.0/databases/{db}/folders
POST /v2.0/databases/{db}/folders?parent={folder_id}
```

Creates a new folder within a database. Use the `parent` query parameter to place the folder inside an existing folder; omit it to create at root level.

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `db` | string (UUID) | Yes | Database ID |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `parent` | string (UUID) | No | Parent folder ID. Omit to create at root level. |

### Request Body

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `name` | string | Yes | Folder name |
| `importance` | string | No | `"low"`, `"normal"`, or `"high"` in any letter case -- the same level the Windows, macOS, iOS and Android clients show. Any other string answers `400` "Unknown value for "importance": "urgent". Valid values: low, normal, high." (with the string sent), and nothing is created; `""` and `null` give the default (default: `"normal"`) |
| `category` | string | No | Category label. *Server 20.0.0 and later:* stored trimmed, a blank value means no category, and a name the database's [category list](databases.md#list-categories) holds in another letter case takes the list's spelling; a name the list does not hold is added to it -- see [How a Category Is Created](databases.md#how-a-category-is-created) |
| `tags` | string | No | Tags (comma-separated) |
| `comments` | string | No | Folder comments/notes |
| `image_custom`, `image_index`, `image_name` | boolean, integer, string | No | The folder's icon: a [database icon](icons.md) or one of the 135 standard icons. Omit all three for the standard folder icon. Refused with `400` / `4007` when they do not name a usable icon; servers older than 20.0.0 store any value. See [Assigning an icon](#assigning-an-icon). |

### Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `X-New-Second-Password` | No | Base64-encoded. Set a second password on the new folder. *Server 20.0.0 and later:* a non-empty value is refused with `403` / `4030` and the folder is not created |

```json
{
    "name": "Web Applications",
    "importance": "high",
    "category": "Web"
}
```

### Response

`201 Created`

Returns the compact representation of the created folder.

```json
{
    "type": "folder",
    "id": "f3c4d5e6-f7a8-9012-cdef-123456789012",
    "name": "Web Applications",
    "icon": "ico3.svg",
    "database_icon": null,
    "importance": "high",
    "category": "Web",
    "tags": "",
    "has_second_pass": false,
    "updated_at": "2024-02-17T09:00:00.000Z",
    "entry_count": 0,
    "folder_count": 0
}
```

### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | Invalid or missing required fields (`error.code` `400`), or `image_*` keys that do not name a usable icon (`error.code` `4007`, see [Assigning an icon](#assigning-an-icon)) |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Insufficient permissions (`error.code` `403`), **or** (*Server 20.0.0 and later*) a non-empty `X-New-Second-Password` (`error.code` `4030`); the folder is not created |
| `404 Not Found` | Database or parent folder not found |
| `503 Service Unavailable` | *Server 20.0.0 and later.* The database is not available at the moment (see [Databases Not Available at the Moment](databases.md#databases-not-available-at-the-moment)), or the change could not be written to the database; the folder is not created. Try again later |

### Example

=== "curl"

    ```bash
    curl -X POST "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/folders?parent=f1a2b3c4-d5e6-7890-abcd-ef1234567890" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "name": "Web Applications",
            "importance": "high"
        }'
    ```

---

## Update Folder

```
PATCH /v2.0/databases/{db}/folders/{id}
```

Updates an existing folder. Include only the fields you want to update.

*Server 20.0.0 and later.* While another user's app holds the folder locked for editing, the request answers `403` with `error.code` `4035` (`PD_ERRCODE_ITEM_LOCKED`) and the message "The item is being edited by another user.", and nothing is written; this is the first check once the body has been read. A folder `PATCH` needs update permission on the folder alone.

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `db` | string (UUID) | Yes | Database ID |
| `id` | string (UUID) | Yes | Folder unique identifier |

### Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `X-Second-Password` | Conditional | Base64-encoded. Required **and verified** if the folder has a second password (`has_second_pass: true`); a wrong or missing value is rejected with `403` and `error.code` `4031` |
| `X-New-Second-Password` | No | Base64-encoded. Set or change the second password (when set, the correct current `X-Second-Password` must also be sent). Applied only if the request succeeds. *Server 20.0.0 and later:* a value that sets, changes or removes a second password is refused with `403` / `4030`, and nothing is written |

### Request Body

```json
{
    "name": "Production Servers",
    "importance": "high",
    "comments": "Updated server credentials folder"
}
```

#### Category (`category`)

*Server 20.0.0 and later.* The `category` is stored trimmed of surrounding spaces, and an empty value, or one of spaces only, means no category. Where the database's [category list](databases.md#list-categories) holds the name in another letter case, the folder takes the list's spelling: sending `"banking"` where the list holds `"Banking"` stores `"Banking"`, and the response answers it so. A name the list does not hold is added to it, so that every editor offers it from then on -- the same thing a save in the Windows client does. No per-object route removes a name from the list - an app that syncs the database through the [client channel](channel.md#push-changes) can delete one. A `PATCH` does this with the category the item carries after the write, whether or not the body sent one, so saving an older item puts its category in the list, in the list's spelling where the list holds it. Entries do it too, through [Create Entry](entries.md#create-entry) and [Update Entry](entries.md#update-entry). Nothing is refused for the category. See [How a Category Is Created](databases.md#how-a-category-is-created).

#### Assigning an icon

*Server 20.0.0 and later.* A folder's icon is written with the same three keys, and under the same rules, as an entry's - see [Assigning an Icon](entries.md#assigning-an-icon) for the checks, the echo rule and the sub-code. The same keys are accepted by [Create Folder](#create-folder).

| Intent | Body |
|--------|------|
| A [database icon](icons.md) | `{"image_custom": true, "image_name": "example.com"}` - the name of an icon in this database, as the upload or the icon list returned it |
| A standard icon | `{"image_custom": false, "image_index": 46}` (`0` to `134`) |
| The standard folder icon | `{"image_custom": false, "image_index": -1}` |
| Leave the icon alone | none of the three keys |

A body that does not name a usable icon answers `400` with `error.code` `4007` and writes nothing: the folder keeps its name, its other fields, its second password and its previous icon. A body that repeats the stored values is never refused. The check runs after `X-Second-Password` has been verified and ahead of the rest, and it never answers `409`.

#### Nothing is written on a refusal

*Server 20.0.0 and later.* Every refusal of a folder `PATCH` leaves the folder exactly as the request found it - its name, importance, category, tags, comments, icon and second password. The whole body is applied to a copy of the folder first, so a `400` for a value of the wrong JSON type is answered before any key has reached the folder, and a second-password change sent with `X-New-Second-Password` in the same call is applied only when the request succeeds. Earlier servers applied the body key by key and kept whatever had already been written, the second-password change included.

### Response

`200 OK`

Returns the compact representation of the updated folder.

```json
{
    "type": "folder",
    "id": "f1a2b3c4-d5e6-7890-abcd-ef1234567890",
    "name": "Production Servers",
    "icon": "ico3.svg",
    "database_icon": null,
    "importance": "high",
    "category": "Infrastructure",
    "tags": "production,servers",
    "has_second_pass": false,
    "updated_at": "2024-02-17T12:00:00.000Z",
    "entry_count": 12,
    "folder_count": 3
}
```

### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | Invalid fields (`error.code` `400`), or `image_*` keys that do not name a usable icon (`error.code` `4007`, see [Assigning an icon](#assigning-an-icon)) |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Insufficient permissions (`error.code` `403`), or a missing/incorrect `X-Second-Password` on a protected folder (`error.code` `4031`), or (*Server 20.0.0 and later*) an `X-New-Second-Password` that sets, changes or removes a second password (`error.code` `4030`), or (*Server 20.0.0 and later*) the folder is locked for editing by another user's app (`error.code` `4035`) |
| `404 Not Found` | Database or folder not found |
| `503 Service Unavailable` | *Server 20.0.0 and later.* The database is not available at the moment (see [Databases Not Available at the Moment](databases.md#databases-not-available-at-the-moment)), or the change could not be written to the database; nothing is written. Try again later |

### Example

=== "curl"

    ```bash
    curl -X PATCH "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/folders/f1a2b3c4-d5e6-7890-abcd-ef1234567890" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "name": "Production Servers",
            "importance": "high"
        }'
    ```

---

## Delete Folder

```
DELETE /v2.0/databases/{db}/folders/{id}
DELETE /v2.0/databases/{db}/folders/{id}?mode=permanent
```

Deletes a folder and all its contents (sub-folders and entries). By default the folder is moved to the database's [recycle bin](recyclebin.md), from where it can be restored; `mode=permanent` destroys it instead. In either mode the folder travels with everything under it, as **one** item.

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `db` | string (UUID) | Yes | Database ID |
| `id` | string (UUID) | Yes | Folder unique identifier |

### Query Parameters

*Server 20.0.0 and later.*

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `mode` | string | No | `recycle` (default) or `permanent`. Read from the URL query string only, and compared without regard to letter case and surrounding spaces |

| Value | What it does |
|-------|--------------|
| `recycle` | The folder, with its sub-folders and entries, is moved to the database's [recycle bin](recyclebin.md) as one item. It can be put back with [Restore Item](recyclebin.md#restore-item) and from the Windows client. This is what a `DELETE` without `mode` does. |
| `permanent` | The folder and everything under it is destroyed and cannot be restored. |

Any other non-empty value answers `400` and deletes nothing; `mode=` with no value is read as the default.

The presence of the [`recycle_bin`](databases.md#recycle-bin-capability) object on the database object is how a client detects that the server reads `mode` and serves the recycle-bin routes. When that object's `enabled` is `false`, the server keeps no recycle bin and a `recycle` delete removes the folder permanently -- the same thing the Windows client does under that setting. Read the capability before you tell a user that a deletion can be undone.

### Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `X-PD-Reason` | Conditional | *Server 20.0.0 and later.* Base64 of the UTF-8 text of the user's reason. Required where the database's `audit.reason.delete` is `true`; see [A Reason for Reading or Deleting](entries.md#users-reason) |

### Response

`204 No Content`

No response body. Both modes answer alike.

### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | `mode` is neither `recycle` nor `permanent`; nothing is deleted. Default message: `The "mode" parameter accepts only "recycle" or "permanent".` *Server 20.0.0 and later:* also an `X-PD-Reason` that holds no reason (see [A Reason for Reading or Deleting](entries.md#users-reason)) |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Insufficient permissions (`error.code` `403`), **or** the folder, or something inside it, is locked for editing by another user's app (`error.code` `4035`), **or** (*Server 20.0.0 and later*) the folder holds an item you may not see or may not delete (`error.code` `403`, see the note below), **or** (*Server 20.0.0 and later*) a delete that would destroy the folder -- `mode=permanent`, or any mode while the database keeps no recycle bin -- while it holds an entry protected by a second password (`error.code` `4030`), **or** (*Server 20.0.0 and later*) no `X-PD-Reason` where the database asks for a reason before anything is deleted (`error.code` `403`, `error.word` `reason required`, see [A Reason for Reading or Deleting](entries.md#users-reason)); nothing is deleted |
| `404 Not Found` | Database or folder not found |
| `409 Conflict` | *Server 20.0.0 and later.* With `mode=permanent`: a backup is copying this database at the moment. Nothing is deleted. Try again in a moment |
| `503 Service Unavailable` | *Server 20.0.0 and later.* The database is not available at the moment (see [Databases Not Available at the Moment](databases.md#databases-not-available-at-the-moment)), or the change could not be written to the database; nothing is deleted. Try again later |

!!! note "A folder holding an item locked for editing is not deleted"
    *Server 20.0.0 and later.* When another user's app holds the folder itself, or any sub-folder or entry below it, locked for editing, both modes answer `403` with `error.code` `4035` (`PD_ERRCODE_ITEM_LOCKED`) and the message "The item is being edited by another user."; the whole folder stays exactly as the request found it, down to the last entry. Only an app that locks an item while its user edits it, an older client that does not use the [client channel](channel.md), sets such a lock; the Windows client does not lock items, so an entry or folder open for editing there does not block the request. Tell the two `403`s apart by the numeric `error.code`, never by the message, which follows the server's language: on `4035` the user can try again once the other user is done, on a plain `403` they cannot -- unless its `error.word` is `reason required`: then they can, with a reason (see [A Reason for Reading or Deleting](entries.md#users-reason)).

!!! note "A folder holding an item you may not delete is not deleted"
    *Server 20.0.0 and later.* A folder is deleted, in both modes, only when you may see (use permission) and delete every sub-folder and entry inside it, at any depth. Otherwise the request answers `403` with `error.code` `403` and the message "The folder contains an item you may not delete; nothing has been deleted.", and the folder and everything in it stay as they were. The check comes after the `4035` above. The same rule applies when a folder is destroyed from the recycle bin with [Delete Item](recyclebin.md#delete-item), and [Empty Recycle Bin](recyclebin.md#empty-recycle-bin) leaves such a folder in the bin.

### Examples

=== "curl (to the recycle bin)"

    ```bash
    curl -X DELETE "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/folders/f1a2b3c4-d5e6-7890-abcd-ef1234567890" \
        -H "Authorization: Bearer <token>"
    ```

=== "curl (permanent)"

    ```bash
    curl -X DELETE "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/folders/f1a2b3c4-d5e6-7890-abcd-ef1234567890?mode=permanent" \
        -H "Authorization: Bearer <token>"
    ```

=== "curl (with a reason)"

    ```bash
    curl -X DELETE "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/folders/f1a2b3c4-d5e6-7890-abcd-ef1234567890" \
        -H "Authorization: Bearer <token>" \
        -H "X-PD-Reason: $(printf '%s' 'Clean-up after the migration (ticket 4711)' | base64 | tr -d '\n')"
    ```

---

## Move Folder

```
POST /v2.0/databases/{db}/folders/{id}/move
```

Moves a folder to a different parent folder within the same database.

*Server 20.0.0 and later.* While another user's app holds the folder locked for editing, the request answers `403` with `error.code` `4035` (`PD_ERRCODE_ITEM_LOCKED`) and the message "The item is being edited by another user.", and the folder stays where it is. A move weighs the folder it moves, not the items inside it.

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `db` | string (UUID) | Yes | Database ID |
| `id` | string (UUID) | Yes | Folder unique identifier |

### Request Body

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `target` | string (UUID) or null | Yes | Target parent folder ID. Set to `null` to move to root level. |

```json
{
    "target": "f2b3c4d5-e6f7-8901-bcde-f12345678901"
}
```

### Response

`200 OK`

Returns the compact representation of the moved folder.

```json
{
    "type": "folder",
    "id": "f1a2b3c4-d5e6-7890-abcd-ef1234567890",
    "name": "Servers",
    "icon": "ico3.svg",
    "database_icon": null,
    "importance": "normal",
    "category": "Infrastructure",
    "tags": "production,servers",
    "has_second_pass": false,
    "updated_at": "2024-02-17T15:00:00.000Z",
    "entry_count": 12,
    "folder_count": 3
}
```

### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | Invalid target folder or circular reference (cannot move a folder into itself or its descendants) |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Insufficient permissions (`error.code` `403`), or (*Server 20.0.0 and later*) the folder is locked for editing by another user's app (`error.code` `4035`); the folder stays where it is |
| `404 Not Found` | Database, folder, or target folder not found |
| `503 Service Unavailable` | *Server 20.0.0 and later.* The database is not available at the moment (see [Databases Not Available at the Moment](databases.md#databases-not-available-at-the-moment)), or the change could not be written to the database; the folder stays where it is. Try again later |

### Example

=== "curl"

    ```bash
    curl -X POST "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/folders/f1a2b3c4-d5e6-7890-abcd-ef1234567890/move" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "target": "f2b3c4d5-e6f7-8901-bcde-f12345678901"
        }'
    ```

=== "curl (move to root)"

    ```bash
    curl -X POST "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/folders/f1a2b3c4-d5e6-7890-abcd-ef1234567890/move" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "target": null
        }'
    ```
