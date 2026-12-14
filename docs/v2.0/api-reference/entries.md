# Entries

Full CRUD reference for managing password entries within databases on the Password Depot Enterprise Server.

Entries are accessed by database ID and entry ID. To **browse** entries within a folder, use the [List Children](folders.md#list-children-navigation) endpoint -- there is no flat `GET /entries` listing endpoint. To **search** across all entries in a database, use the [Search](search.md) endpoint.

---

## Entry Object

The entry object uses different representations depending on context:

- **Children/list** responses return a **compact representation**: basic metadata without sensitive fields like `pass` or `comments`.
- **Detail** responses (`GET /v2.0/databases/{db}/entries/{id}`) return the **full representation** with all fields including `pass`, `comments`, `custom_fields`, and type-specific data.

### Compact Representation

Returned by list/children and search endpoints.

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `type` | string | Yes | Entry type: `password`, `credit_card`, `license`, `identity`, `information`, `banking`, `document`, `encrypted_file`, `certificate`, `rdp`, `putty`, `teamviewer`, `custom`, `passkey`. `encrypted_file` and `certificate` require Server 20.0.0 or later. For folders: `folder`. *Server 20.0.0 and later:* a new entry, and a change of an entry's type, must be of a type the database's policies allow -- see [Allowed Entry Types](#allowed-entry-types) |
| `id` | string (UUID) | No | Unique identifier (server-generated). Treat it as an opaque string and compare ids without regard to letter case. *Server 20.0.0 and later:* ids are in lower case, also those of items from an earlier server; an item that another client created under an id of its own can carry that client's letter case, so a database can hold both forms |
| `name` | string | Yes | Entry display name |
| `has_second_pass` | boolean | No | Whether the entry is protected by a second password - also an entry that a database converted from an earlier server keeps under its second password (see [Second Password Protection](#second-password-protection)) |
| `has_otp` | boolean | No | Whether a one-time code (TOTP) can be generated for this entry - see [Get One-Time Code](#get-one-time-code). For a link, whether the link's own TOTP settings produce one, as the Windows client shows. `false` when you may not read the entry, in the compact representation of an entry of a converted database that its second password protects (see [Second Password Protection](#second-password-protection)), and always `false` for `encrypted_file` and `certificate`. The seed is never returned. Absent on servers older than 20.0.0: treat a missing field as "not supported". |
| `totp` | object | No | State of the entry's one-time code: always an object, never `null`, never withheld. The compact form carries `state` only: `none` (no seed), `set` (a code can be computed; the same as `has_otp`), `invalid` (a seed is stored but produces no code), `unsupported` (type `encrypted_file` or `certificate`) or `hidden` (you may not read the entry, or it is the compact representation of an entry of a converted database that its second password protects). This read form is not writable; the write form, which shares the key, is described under [One-Time Code Settings](#one-time-code-settings). The presence of `totp` is how a client detects that the server accepts that write form. Absent on servers older than 20.0.0. |
| `warning` | object or null | No | The entry's [conditional-access warning](#conditional-access-warning), set in the Windows client: `{"message", "level", "verify_text"}`, or `null` when the entry has none. Never withheld: every caller who receives the entry receives it. For a link, the link's own warning. Show it before the entry is opened or used - see the section for when. Absent on servers older than 20.0.0: treat a missing field like `null`. |
| `login` | string | Yes | Login/username (only for `password` and `custom` types). For a link, the login of the entry it points to; in a list, a search result or the answer of a move it is `""` where you may not read that entry -- see [Link Targets](#link-targets). |
| `url` | string | Yes | Primary URL (only for `password` and `custom` types). |
| `urls` | array of strings | Yes | Additional URLs (only for `password` and `custom` types): further addresses of the entry, also masks such as `*example.com*` that the clients match a site against; `[]` when there are none. *Server 20.0.0 and later* in the compact representation; earlier servers send it in the full representation only. |
| `icon` | string | No | File name of a standard icon, always `ico0.svg` to `ico134.svg`, served at [`/file/{icon}`](overview.md#entry-icons): the standard icon selected by `image_index`, otherwise the standard icon of the entry's type (see [Assigning an Icon](#assigning-an-icon)). When `database_icon` is set, this is the icon of the entry's type and serves as the fallback. *Changed in Server 20.0.0:* earlier servers returned the icon of the entry's type whatever `image_index` said, or `<image_name>.ico` for some custom icons. |
| `database_icon` | object or null | No | The [database icon](icons.md) the entry uses: `{"id", "name", "version"}` of an icon in the entry's own database, or `null` when the entry uses a standard icon or its custom icon no longer exists. It carries no image data - fetch the image with [List Icons](icons.md#list-icons) or [Get Icon](icons.md#get-icon) and cache it by `version`. Absent on servers older than 20.0.0: treat a missing field as "not supported". |
| `importance` | string | Yes | Importance level: `"low"`, `"normal"`, or `"high"` -- the same level the Windows, macOS, iOS and Android clients show (default: `"normal"`). A write of any other string answers `400` with nothing written; `""` and `null` leave the stored level as it is (*Server 20.0.0 and later*) |
| `category` | string | Yes | Category label. *Server 20.0.0 and later:* stored trimmed, a blank value means no category, and a name the database's [category list](databases.md#list-categories) holds in another letter case takes the list's spelling; saving an entry with a category the list does not hold adds it there -- see [How a Category Is Created](databases.md#how-a-category-is-created) |
| `tags` | string | Yes | Tags (comma-separated) |
| `updated_at` | string (ISO 8601) | No | Last modification timestamp |
| `expires_at` | string (ISO 8601) or null | No | The day the entry expires, given as midnight UTC of that day, or `null` if not set. See [Dates](#dates) |

`updated_at` is a true UTC instant with a trailing `Z` (RFC 3339).

### Dates

`expires_at`, `license.purchase_date` and `identity.birth_date` each name a calendar day, not an instant. The server answers each as midnight UTC of its day, whatever the server's time zone: `"2029-12-31T00:00:00.000Z"` is 31 December 2029. Read the date part in UTC, and do not convert the value to local time before you show or compare it: in a time zone west of UTC that would show the day before.

In a `POST` or `PATCH` body the server takes the date part of the value as written, in the value's own offset. `"2029-12-31"`, `"2029-12-31T00:00:00.000Z"`, `"2029-12-31T00:00:00+02:00"` and `"2029-12-31T23:30:00-05:00"` all store 31 December 2029; the time and the offset never move the date. `null` clears the date.

- `expires_at`: a value that is not an ISO 8601 string answers `400`. A credit card's `expires_at` is the last day of the month its `valid_thru` names, the month the database stores: a card's `expires_at` written sets `valid_thru` to the month of the day written, and `expires_at` to the last day of that month; `null` empties `valid_thru`.
- `license.purchase_date` and `identity.birth_date`: `""` clears the field. Any other value that is not an ISO 8601 date -- another string, a date that does not exist such as `"2025-02-30"`, a number, `true`, an array or an object -- answers `400` "Field license.purchase_date must have ISO-8601 format." (or `identity.birth_date`), and the stored date stays as it is (*Server 20.0.0 and later*). Where the database holds a value in the field that names no date -- for example a text another application stored there -- `GET` answers `null`, and a `null` sent back leaves that value as it is; send `""` to clear it.

### Full Representation

Returned by the detail endpoint. Includes all compact fields plus:

**Common fields** (all entry types):

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `author` | string | No | Author of the entry (read-only) |
| `image_custom` | boolean | Yes | `true` when the entry uses a [database icon](icons.md), `false` when it uses a standard icon. See [Assigning an Icon](#assigning-an-icon) |
| `image_index` | integer | Yes | With `image_custom` `false`: the number of the standard icon, `0` to `134`. With `image_custom` `true`: a position the server maintains for the desktop clients - ignore it when reading; it is ignored when written |
| `image_name` | string | Yes | With `image_custom` `true`: the `name` of an icon stored in this database (e.g., `"example.com"`) - not a file name. Empty otherwise |
| `comments` | string | Yes | Comments/notes. May require `X-Second-Password` header. |
| `totp` | object | No | Full form of the one-time-code state (see [One-Time Code Settings](#one-time-code-settings)): `state` as in the compact form; `writable` (whether the entry's type accepts the write form: `password`, `credit_card`, `license`, `banking`, `custom`); and, when `state` is `set` or `invalid`, the stored `digits`, `period`, `algorithm` (`"SHA1"`, `"SHA256"`, `"SHA512"`, or `null` for a stored value the server does not know) and `conforming` (whether the stored seed and parameters would be accepted by the write form today). For `hidden`, only `state` is present. Stored values are echoed as they are - an `invalid` entry may report `digits` `12` or `period` `300`. Never the seed. |

**Link fields (`password`, `custom`, `encrypted_file` and `certificate`):**

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `is_link` | boolean | Yes | Whether this entry is a link to another entry |
| `linked_item` | string (UUID) or null | Yes | UUID of the linked entry, or `null` if not a link. *Server 20.0.0 and later:* a create with `is_link: true`, or an update that makes the entry a link or changes the `linked_item` of a link, must name an entry that exists in the database and is not in the recycle bin (see [Link Targets](#link-targets)) |

For `encrypted_file` and `certificate` links, the full response identifies the link so clients can show the referenced data as read-only. Writing a type sub-object through a link, or uploading certificate content through it, returns `409`. Read the linked entry directly to edit its fields or files; permissions, seals and second-password checks still apply.

**Password and custom types only:**

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `login_id` | string | Yes | Associated HTML element ID or name for the login field (for browser form filling) |
| `pass` | string | Yes | Password. Requires `X-Second-Password` header if `has_second_pass` is `true`. |
| `pass_id` | string | Yes | Associated HTML element ID or name for the password field (for browser form filling) |
| `is_template` | boolean | Yes | Whether this entry is a template |
| `info_template` | string or null | Yes | Template identifier (only applicable for `custom` type entries) |
| `param_str` | string | Yes | Command line parameters string |
| `custom_fields` | array of objects | Yes | Custom fields. May require `X-Second-Password` header. See [Custom Field Object](#custom-field-object). |

**All other entry types:**

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `<type>` | object | Varies by field | Type-specific data as a sub-object keyed by the entry type name. See [Type-Specific Fields](#type-specific-fields). |
| `custom_fields` | array of objects | No | *Server 20.0.0 and later.* The custom fields the entry holds besides its type's values, for example from an import; `[]` where it holds none. Read-only: sent back as a `GET` returned it, the list is accepted and changes nothing, and any other list answers `400` (see [Writing Custom Fields](#writing-custom-fields)). Not on an `encrypted_file` entry, whose files are listed in its sub-object. May require `X-Second-Password` header. See [Custom Field Object](#custom-field-object). |

### Type-Specific Fields

For entry types other than `password` and `custom`, type-specific attributes are returned as a sub-object keyed by the entry type name. This keeps the common entry schema clean and avoids namespace collisions (e.g., `document.name` for the filename vs. top-level `name` for the entry display name).

The sub-object is present only in the **full representation**. Clients can generically access type-specific data via `entry[entry.type]`.

In a `POST` or `PATCH` body the sub-object must be a JSON object: a string, a number, an array, `true` or `null` answers `400` "Field "credit_card" must be an object." (with the type's name), and nothing is written. A `password` or `custom` entry has no sub-object, so a member named `password` or `custom` is ignored. A member of the type `integer`, such as `passkey.alg`, takes a whole number that fits it: `22.5`, `1e2` or `99999999999` answers `400` "Field "alg" must be a whole number." (with the member's name). `putty.port` takes a whole number from 1 to 65535: any other value, such as `0`, `70000`, `22.5` or `null`, answers `400` "Field "port" must be a whole number from 1 to 65535." (*Server 20.0.0 and later*)

#### Credit Card (`"credit_card"`)

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `card` | string | Yes | Card brand: `master_card`, `discover`, `visa`, `american_express`, `jcb`, `diners_club`, `other`, or `""` for a card without one. *Server 20.0.0 and later:* `other` is the brand Other of the Windows client; a write of `""` or `null` leaves the stored brand as it is, and any other word answers `400` with nothing written |
| `holder` | string | Yes | Cardholder name |
| `number` | string | Yes | Card number (e.g., `"4111 1111 1111 1111"`) |
| `valid_thru` | string | Yes | Expiration date in `MM/YYYY` format: a month from `01` to `12` and a year from `1950` to `2199`, or `""` for none. Any other value answers `400`. The entry's `expires_at` is the last day of that month |
| `cvv` | string | Yes | CVV/CVC security code |
| `phone` | string | Yes | Card hotline phone number |
| `url` | string | Yes | Online banking/service URL |
| `online_user` | string | Yes | Online banking username |
| `online_pass` | string | Yes | Online banking password |
| `pin` | string | Yes | Card PIN |

```json
{
    "type": "credit_card",
    "name": "Corporate Visa",
    "credit_card": {
        "card": "visa",
        "holder": "John Doe",
        "number": "4111 1111 1111 1111",
        "valid_thru": "12/2027",
        "cvv": "123",
        "phone": "+49 800 123456",
        "url": "https://banking.example.com",
        "online_user": "john.doe",
        "online_pass": "s3cur3",
        "pin": "1234"
    }
}
```

#### License (`"license"`)

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `product` | string | Yes | Product name |
| `version` | string | Yes | Product version |
| `reg_name` | string | Yes | Registration name |
| `key_1` | string | Yes | License key |
| `key_2` | string | Yes | Additional key |
| `url` | string | Yes | License management URL |
| `user` | string | Yes | License management username |
| `pass` | string | Yes | License management password |
| `purchase_date` | string (ISO 8601) or null | Yes | Purchase date, a calendar day given as midnight UTC; see [Dates](#dates) |
| `order_number` | string | Yes | Order number |
| `reg_email` | string | Yes | Registration email |

```json
{
    "type": "license",
    "name": "JetBrains IntelliJ",
    "license": {
        "product": "IntelliJ IDEA Ultimate",
        "version": "2025.1",
        "reg_name": "Example Corp",
        "key_1": "XXXXX-XXXXX-XXXXX-XXXXX",
        "key_2": "",
        "url": "https://account.jetbrains.com",
        "user": "admin@example.com",
        "pass": "s3cur3",
        "purchase_date": "2025-01-15T00:00:00.000Z",
        "order_number": "ORD-2025-001",
        "reg_email": "admin@example.com"
    }
}
```

#### Identity (`"identity"`)

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `account` | string | Yes | Account/username |
| `email` | string | Yes | Email address |
| `first_name` | string | Yes | First name |
| `last_name` | string | Yes | Last name |
| `company` | string | Yes | Company |
| `address_1` | string | Yes | Address line 1 |
| `address_2` | string | Yes | Address line 2 |
| `city` | string | Yes | City |
| `state` | string | Yes | State/province |
| `zip` | string | Yes | ZIP/postal code |
| `country` | string | Yes | Country |
| `phone` | string | Yes | Phone number |
| `website` | string | Yes | Website URL |
| `birth_date` | string (ISO 8601) or null | Yes | Date of birth, a calendar day given as midnight UTC; see [Dates](#dates) |
| `mobile` | string | Yes | Mobile phone number |
| `fax` | string | Yes | Fax number |
| `house` | string | Yes | House number |

```json
{
    "type": "identity",
    "name": "John Doe",
    "identity": {
        "account": "john.doe",
        "email": "john@example.com",
        "first_name": "John",
        "last_name": "Doe",
        "company": "Example Corp",
        "address_1": "Musterstraße",
        "address_2": "",
        "city": "Musterstadt",
        "state": "Sample State",
        "zip": "12345",
        "country": "Germany",
        "phone": "+49 6151 123456",
        "website": "https://example.com",
        "birth_date": "1990-05-15T00:00:00.000Z",
        "mobile": "+49 170 1234567",
        "fax": "",
        "house": "42"
    }
}
```

#### Information (`"information"`)

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `text` | string | Yes | Main text content |

```json
{
    "type": "information",
    "name": "Server Room Access Code",
    "information": {
        "text": "Door code: 4821#\nValid Mon-Fri 08:00-18:00"
    }
}
```

#### Banking (`"banking"`)

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `url` | string | Yes | Online banking URL |
| `user` | string | Yes | Online banking username |
| `pass` | string | Yes | Online banking password |
| `holder` | string | Yes | Account owner name |
| `account_number` | string | Yes | Account number (legacy) |
| `bank_id` | string | Yes | Bank ID / routing number (legacy) |
| `bank_name` | string | Yes | Bank name |
| `bic` | string | Yes | BIC/SWIFT code |
| `iban` | string | Yes | IBAN |
| `card_number` | string | Yes | Debit card number |
| `phone` | string | Yes | Bank hotline phone number |
| `legitimation_id` | string | Yes | Legitimation ID |
| `pin` | string | Yes | Card PIN |

```json
{
    "type": "banking",
    "name": "Sparkasse Darmstadt",
    "banking": {
        "url": "https://banking.sparkasse.de",
        "user": "john.doe",
        "pass": "s3cur3",
        "holder": "John Doe",
        "account_number": "",
        "bank_id": "",
        "bank_name": "Sparkasse Darmstadt",
        "bic": "HELADEF1DAS",
        "iban": "DE89 3704 0044 0532 0130 00",
        "card_number": "6789 0123 4567 8901",
        "phone": "+49 6151 9876543",
        "legitimation_id": "LG-123456",
        "pin": "5678"
    }
}
```

#### Document (`"document"`)

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `name` | string or null | Yes | Original filename of the uploaded document (e.g., `"report.pdf"`) |
| `type` | string or null | No | MIME type derived from the filename extension (e.g., `"application/pdf"`) |
| `size` | integer | No | Size of the stored content in bytes |

```json
{
    "type": "document",
    "name": "Q4 Report",
    "document": {
        "name": "q4_report.pdf",
        "type": "application/pdf",
        "size": 2458621
    }
}
```

!!! info "Document Entry Restrictions"
    - Document entries **cannot** have a second password (`has_second_pass` is always `false`).
    - Maximum document content size is **64 MB**, or from Server 20.0.0 the smaller limit that the database's `attachment_max_size` names (see [Attachment Size Limit](databases.md#attachment-size-limit)).
    - The [recycle-bin rules](recyclebin.md) also apply to documents: a recycled entry is inaccessible through its normal routes until restored; permanent deletion destroys it.
    - Use the [Document Content](#get-document-content) endpoints to download or upload the binary content.

#### Encrypted File (`"encrypted_file"`)

*Server 20.0.0 and later.*

An encrypted-file entry stores a password and references to files managed by a native client. It does not contain an uploaded document BLOB. The REST API returns and edits these references; it never opens, downloads, decrypts or modifies a server-side file referenced by `path` and `name`. The [`/content` route](#get-document-content) answers `400` for this entry type.

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `pass` | string | Yes | Password associated with the encrypted files; returned only when the caller can read the entry and its second-password checks pass |
| `files` | array of objects | Yes | Replaces the stored file-reference list. Each object requires a nonempty `name` and a string `path`; an empty array clears the list |
| `files[].name` | string | Yes | Nonempty filename of the referenced file |
| `files[].path` | string | Yes | Directory containing the referenced file; the native client combines `path` and `name`. Not a server download URL |

```json
{
    "type": "encrypted_file",
    "name": "Encrypted archive",
    "encrypted_file": {
        "pass": "example-password",
        "files": [
            {"name": "archive.enc", "path": "C:\\Example\\"}
        ]
    }
}
```

Use the type sub-object in `POST` and `PATCH` entry bodies to set its writable fields. Omitting the sub-object leaves its stored fields unchanged on `PATCH`. The entry has `has_otp: false` and an unsupported TOTP state; file-reference support does not enable one-time codes.

#### Certificate (`"certificate"`)

*Server 20.0.0 and later.*

A certificate entry can hold a public-key file and a private-key file, matching the native client. Use the existing [`/content` route](#get-document-content) with `?part=public` (the default) or `?part=private` to transfer either file. Uploading one part leaves the other intact; the downloaded bytes are the bytes that were uploaded.

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `pass` | string | Yes | Password associated with the certificate/private key; protected by the normal read-permission and second-password checks |
| `public_key` | object or null | No | Public-file descriptor: `name`, `type` (MIME type derived from the filename), and `size` in bytes; `null` when no public file is stored |
| `private_key` | object or null | No | Private-file descriptor with the same fields; `null` when no private file is stored |
| `subject` | string or null | No | Subject extracted from the certificate when available |
| `issuer` | string or null | No | Issuer extracted from the certificate when available |
| `valid_from` | string (ISO 8601 UTC) or null | No | Beginning of the certificate's validity period when available |
| `valid_to` | string (ISO 8601 UTC) or null | No | End of the certificate's validity period when available |
| `thumbprint` | string or null | No | SHA-256 certificate thumbprint as uppercase hexadecimal, when available |

The descriptor and certificate metadata fields are read-only; values submitted for them in entry JSON are ignored. Set `certificate.pass` through the entry's `POST`/`PATCH` body; upload or replace files through `/content`, using `Content-Disposition` to set the filename. Metadata is extracted from the **public** file only, using PEM or DER certificate data. Missing or unparseable metadata is `null`; other file formats remain stored and downloadable as opaque bytes. The server does not parse PFX containers, convert formats, or import certificates into a Windows certificate store.

```json
{
    "type": "certificate",
    "name": "Example certificate",
    "certificate": {
        "pass": "",
        "public_key": {"name": "example.pem", "type": "application/x-pem-file", "size": 2048},
        "private_key": null,
        "subject": null,
        "issuer": null,
        "valid_from": null,
        "valid_to": null,
        "thumbprint": null
    }
}
```

This sub-object is present only in the full representation when the caller may read the entry and its second-password checks pass. Children, search, recycle-bin rows and mutation responses retain the compact representation. Certificates always have `has_otp: false`; they do not support one-time codes.

!!! note "Legacy second-password protection"
    Reading or updating an `encrypted_file` or `certificate` entry with legacy second-password protection that REST cannot verify returns `403` with `error.code: 403`. Content downloads/uploads also refuse that protection on the entry or a link target. This is not the retryable `4031` response for a missing or incorrect current second password; do not repeatedly prompt for a password.

#### RDP (`"rdp"`)

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `host` | string | Yes | Remote host address |
| `user` | string | Yes | Username |
| `pass` | string | Yes | Password |
| `cmd_line` | string | Yes | Command line parameters |

```json
{
    "type": "rdp",
    "name": "Production Server",
    "rdp": {
        "host": "192.0.2.50",
        "user": "administrator",
        "pass": "s3cur3",
        "cmd_line": "/w:1920 /h:1080"
    }
}
```

#### PuTTY (`"putty"`)

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `host` | string | Yes | Remote host address |
| `port` | integer | Yes | Port number (`0` where none is stored). *Server 20.0.0 and later:* a write takes a whole number from 1 to 65535; any other value answers `400` with nothing written |
| `protocol` | string | Yes | Protocol: `ssh`, `telnet`, `rlogin`, `raw`. *Server 20.0.0 and later:* a write of `""` or `null` leaves the stored protocol as it is, and any other word answers `400` with nothing written |
| `user` | string | Yes | Username |
| `pass` | string | Yes | Password |
| `key_file` | string | Yes | Path to a private key file |
| `key_pass` | string | Yes | Passphrase for the key file |
| `cmd_line` | string | Yes | Command line parameters |

```json
{
    "type": "putty",
    "name": "Dev Server SSH",
    "putty": {
        "host": "dev.example.com",
        "port": 22,
        "protocol": "ssh",
        "user": "deploy",
        "pass": "",
        "key_file": "C:\\Keys\\dev_rsa.ppk",
        "key_pass": "keyP@ss",
        "cmd_line": ""
    }
}
```

#### TeamViewer (`"teamviewer"`)

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `partner_id` | string | Yes | Partner/device ID |
| `pass` | string | Yes | Password |
| `mode` | string | Yes | Connection mode: `remote_control`, `file_transfer`, `vpn`. *Server 20.0.0 and later:* a write of `""` or `null` leaves the stored mode as it is, and any other word answers `400` with nothing written |

```json
{
    "type": "teamviewer",
    "name": "Office Desktop",
    "teamviewer": {
        "partner_id": "123 456 789",
        "pass": "s3cur3",
        "mode": "remote_control"
    }
}
```

#### Passkey (`"passkey"`)

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `url` | string | Yes | Relying party URL |
| `user` | string | Yes | Username |
| `alg` | integer | Yes | COSE algorithm identifier (default: `-7` for ES256) |
| `sign_count` | integer | No | Signature counter (read-only) |
| `cred_id` | string | Yes | Credential ID |
| `rp_id` | string | Yes | Relying party ID |
| `rp_name` | string | Yes | Relying party display name |
| `user_id` | string | Yes | User handle |
| `key` | string | Yes | Public and private key data |

```json
{
    "type": "passkey",
    "name": "GitHub Passkey",
    "passkey": {
        "url": "https://github.com",
        "user": "john.doe",
        "alg": -7,
        "sign_count": 42,
        "cred_id": "dGVzdC1jcmVk...",
        "rp_id": "github.com",
        "rp_name": "GitHub",
        "user_id": "dXNlci1pZA...",
        "key": "MIIBkTCB..."
    }
}
```

!!! note "Server 20 availability"
    Server 20.0.0 exposes `encrypted_file` and `certificate` in entry reads/writes, children, search and the recycle bin, subject to the same policies and permissions as other entries. Server 19.x excludes them from children/search and does not support opening them through REST. Do not infer support from the presence of `has_otp`: these types always report `false`.

### Custom Field Object

```json
{
    "name": "Recovery Email",
    "value": "recovery@company.com",
    "input_id": "field_1",
    "id": "FIELD-ID-1",
    "type": "email",
    "secret": false
}
```

| Field | Type | Writable | Description |
|-------|------|:--------:|-------------|
| `name` | string | Yes | Field display name |
| `value` | string | Yes | Field value, always a string. A field of the type `date`, `decimal`, `number` or `boolean` carries it in that type's form; see [Custom Field Values](#custom-field-values) |
| `input_id` | string | Yes | Input identifier |
| `id` | string | No | *Server 20.0.0 and later.* The field's id; `""` for a field that has not been saved yet. Send it back to name the field a write changes (see [Writing Custom Fields](#writing-custom-fields)) |
| `type` | string | New fields only | *Server 20.0.0 and later.* The field's type: `text`, `password`, `memo`, `date`, `number`, `boolean`, `decimal`, `email`, `url`, `iban`, `card_number` or `protected`. Read-only for a field the entry has; sets the type of a field a write adds (default `text`) |
| `secret` | boolean | No | *Server 20.0.0 and later.* Whether the server stores the value as a secret. Ignored in a request |

*Server 20.0.0 and later.* The full representation of an entry of every type but `encrypted_file` carries `custom_fields`, in the order of the fields. For `password` and `custom` these are all the entry's fields. An entry of another type, such as a `credit_card` or an `identity`, can hold custom fields besides its type's values -- for example from an import --, and `custom_fields` lists those, never its type's values, which stay in its [sub-object](#type-specific-fields). Each element has the same members on every type, a field stored as a secret is answered with `secret` `true` as on a `password` entry, and the compact representation carries no `custom_fields`. On the types other than `password` and `custom` the list is read-only; sent back as a `GET` returned it, it changes nothing (see [Writing Custom Fields](#writing-custom-fields)).

#### Custom Field Values

*Server 20.0.0 and later.* `value` is always a JSON string. A field of one of these types carries it in the type's form, the form in which the database stores it:

| `type` | Form of `value` | Example |
|--------|-----------------|---------|
| `date` | The calendar day `YYYY-MM-DD`; `""` for no date | `"2029-12-31"` |
| `decimal` | Digits with `.` as the decimal separator and no grouping, optionally a leading `-` | `"0.50"`, `"-1234.5"` |
| `number` | The integer's digits, optionally a leading `-`, also beyond 2^53 | `"42"`, `"9007199254740993"` |
| `boolean` | `true` or `false` | `"true"` |

The other types -- `text`, `password`, `memo`, `email`, `url`, `iban`, `card_number` and `protected` -- carry their text as it was saved. A value that does not fit its type's form, such as a date another application saved as free text, is kept as that text: `GET` returns it as it is, and sending it back unchanged keeps it.

In a write, send the forms above. For compatibility the server also accepts a `decimal` with a decimal comma and grouping (`"0,50"`, `"1.234,5"`), a `boolean` as `1` or `0` and as `true` or `false` in any letter case, and a `date` as a day number counted from 30 December 1899 (`"47483"` is 31 December 2029); it stores each in the form above. A value that fits no form is stored as text. A `value` sent back exactly as `GET` returned it leaves the field as it was.

```json
"custom_fields": [
    { "name": "Contract ends", "value": "2029-12-31", "input_id": "", "id": "c.0000a1b2", "type": "date", "secret": false },
    { "name": "Monthly fee", "value": "9.90", "input_id": "", "id": "c.0000a1b3", "type": "decimal", "secret": false },
    { "name": "Auto renewal", "value": "true", "input_id": "", "id": "c.0000a1b4", "type": "boolean", "secret": false }
]
```

#### Writing Custom Fields

*Server 20.0.0 and later.* `custom_fields` can be written on `password` and `custom` entries, and in a `POST` or `PATCH` body it is always the complete list of the entry's fields. Each element of the array is matched to a field the entry already has, each field at most once:

1. by `id`, when the element has a non-empty `id` (letter case does not matter);
2. otherwise by `name`, without regard to letter case, when the element has no `type` or that field's `type`;
3. otherwise by its position, where no element of the array has a non-empty `id`: the element matches the entry's field at the same position in the list, when no other element has matched that field and the element has no `type` or that field's `type`.

A matched field keeps its `id`, its `type` and whether it is secret. Only the members the element sends are changed -- `name`, `value`, `input_id` -- and a member the element leaves out keeps its value. An element that matches no field adds a new field, of the element's `type`, or `text` when the element has none; a new field of type `password` or `protected` is stored as a secret. A field that no element matches is deleted, and the fields take the order of the array. `secret` in a request is ignored, and so is `type` on a matched field: the type of an existing field cannot be changed through REST. `custom_fields` sent back exactly as a `GET` returned them leave every field as it was. On `POST` the new entry has no field yet, so every element adds one.

These answer `400 Bad Request`, and nothing of the entry is written:

- an element that is not an object;
- an element whose `id` names no field of the entry (on `POST`, any non-empty `id`), and two elements that name the same `id`;
- a `type` that is not one of the words above, written in lower case as listed;
- `custom_fields` that would change the fields of an entry of any other type than `password` and `custom`, and `custom_fields` on an `encrypted_file` entry (see below).

On an entry of any other type than `password` and `custom`, `custom_fields` is read-only. The type the entry has after the request decides: the `type` of a `POST` body, or a `type` change in the same `PATCH`. A list that changes nothing is accepted and not written, so an entry sent back as a `GET` returned it is not refused for its `custom_fields`:

- on an entry that keeps its type, the list a `GET` of that entry returns -- the same fields in the same order, each element with the same `id`, `name`, `value`, `input_id` and `type` where it sends them; `secret` is not compared;
- `[]` where the request gives the entry its type -- a `POST`, or a `type` change. A new entry has no custom fields of its own; on a `type` change the entry keeps its custom fields and the values of its old type as custom fields (see [Type](#type-type)), and `[]` writes nothing of them.

Any other list answers `400`. Write the typed values of these types through their [sub-object](#type-specific-fields), for example `credit_card`. On `PATCH` of such an entry that keeps its type, other than an `encrypted_file`, `custom_fields` answers `403` when the entry is sealed for you.

`custom_fields` on a link answers `409` (see [Update Entry](#update-entry)); that check comes before the `400` for the type.

!!! note "No Flat List Endpoint"
    Unlike other resources, entries do not have a flat `GET /databases/{db}/entries` listing endpoint. To browse entries, use the [List Children](folders.md#list-children-navigation) endpoint which returns both folders and entries within a given location. To search across all entries, use the [Search](search.md) endpoint.

### Link Targets

A link (`is_link: true`) shows data of the entry it points to (`linked_item`): its `login` in every representation, and in the full representation its password and fields. Reading a link, creating one or updating one requires read **and** use permission on that entry, that the entry is not sealed for you, and that it is neither a folder nor in the recycle bin; otherwise the request answers `403`. A create, or an update that makes the entry a link or changes its `linked_item`, that names an entry in the recycle bin is the exception: it answers `400` as for an entry that does not exist (below). In the children list of a folder, the recycle bin, a search result and the answer of a move, the link itself is listed where you may see it, and its `login` is `""` where those conditions do not hold for the entry it points to; a search does not match that login then.

*Server 20.0.0 and later.* A link must point to an entry that exists in the database. [Create Entry](#create-entry) with `is_link: true`, and an [Update Entry](#update-entry) whose body makes the entry a link or changes the `linked_item` of a link, answer `400` with the message "The entry the link points to does not exist." when `linked_item` is missing or empty, or names no entry of the database -- an id that never named one, the id of an entry deleted for good, or the id of an entry in the [recycle bin](recyclebin.md), which counts as no entry here; nothing is created or changed. Once the entry is restored from the recycle bin, a link to it can be made again. A link whose entry was deleted for good after the link was made keeps its `linked_item` and is not refused for it: an update that leaves `is_link` and `linked_item` as they are, or sends back the values a `GET` returned, changes the link, a `linked_item` that names an existing entry points it there, and [Delete Entry](#delete-entry) deletes it. A link whose entry was moved to the recycle bin after the link was made keeps its `linked_item` as well: reading it, and an update that leaves `is_link` and `linked_item` as they are, answer `403` until the entry is restored, and a `linked_item` that names another existing entry points it there.

*Server 20.0.0 and later.* A link that [Create Entry](#create-entry) makes starts with a copy of the one-time-code settings of the entry it points to -- the seed, `algorithm`, `digits` and `period`, as stored --, as a link made in the Windows client does. The copy is made when that entry has a one-time code (`totp.state` `set`), the link is of a type that can carry one (`password`, `credit_card`, `license`, `banking` or `custom`; a body without `type` makes a `password` entry) and the body sends no `totp` object: a `totp` object is stored instead, and `null` or no `totp` key takes the copy. An entry whose values are protected by a second password (see [Second Password Protection](#second-password-protection)) gives its link no copy. From then on the settings are the link's own: [Get One-Time Code](#get-one-time-code) computes the link's code from them, a later change of the entry's code leaves the link's as it is, and `totp` in an [Update Entry](#update-entry) of the link changes or removes them. Update Entry copies nothing, also when it makes an entry a link or points a link at another entry. The seed is never returned, and the copy is recorded as part of the creation, not as an access to the entry the link points to.

### Allowed Entry Types

*Server 20.0.0 and later.* The policy **Allowed entry types** (`content.entry_types.allowed`), set for the server or for the database, can limit the types of entry a database takes; its words are the `type` values of this API. [Create Entry](#create-entry) of a type the policy does not allow, and an [Update Entry](#update-entry) that changes an entry's `type` into such a type, answer `400` with `error.code` `4009` (`PD_ERRCODE_ENTRY_TYPE_NOT_ALLOWED`) and the message "This type of entry is not allowed in this database.", and nothing is created or changed. Where nothing sets the policy, every type is allowed. Only a new entry and a change of the type are judged: an entry already of a type the policy no longer allows can still be read, changed, moved and deleted, and an Update Entry that sends the entry's own `type` again is not refused for it. Folders and entry templates (`is_template` `true`) are not judged. Where the server cannot read the database's policies at the moment, such a create or change answers `503`, and nothing is written; try again later. A push of the [client channel](channel.md#push-changes) is judged by the same rule, and an app that syncs the database reads the allowed types in `data_policy` of [Open a Database](channel.md#open-a-database), so that it offers only those.

### Second Password Protection

!!! info "Second Password Protection"
    Entries can be protected with an optional second password. When `has_second_pass` is `true`, retrieving the full representation (including `pass`, `comments`, and `custom_fields`) requires the `X-Second-Password` request header with the correct password. The header is verified on every request on its own: send it with each request that needs it. `login` and `url` are part of every representation and are not withheld for a protected entry. Nor is [`warning`](#conditional-access-warning): list and search rows carry it without `X-Second-Password`, so a client can show the warning before it asks for the second password.

    Reading an entry's [one-time code](#get-one-time-code) requires `X-Second-Password` in the same way - for a link, also the second password of the entry it points to. `has_second_pass` on a link describes the link itself, so handle `4031` on `/otp` whatever it says.

    Updating (`PATCH`) a protected entry **requires** a correct `X-Second-Password`, which the server verifies; a missing or wrong value returns `403 Forbidden` with body `error.code` = `4031`. Changing the second password via `X-New-Second-Password` additionally requires the correct current `X-Second-Password`, and the change is applied only if the request succeeds - after any refusal the entry is still under its previous second password. Writing the entry's [one-time-code settings](#one-time-code-settings) follows the same rule - the second password is checked before the `totp` object is; only read permission (`403` / `4033`) comes earlier - but the seed itself is not encrypted with the second password.

    Both headers must be **Base64-encoded** (UTF-8 bytes → Base64). This ensures reliable transport of passwords containing non-ASCII characters (e.g., umlauts, accented letters).

    | Header | Description |
    |--------|-------------|
    | `X-Second-Password` | Base64-encoded current second password (required to read/modify protected fields; verified on update) |
    | `X-New-Second-Password` | Base64-encoded new second password (to set, change, or remove protection; when changing, the correct current `X-Second-Password` must also be sent). Applied only if the request succeeds |

    To **remove** second password protection, send `X-Second-Password` with the current password and `X-New-Second-Password` with an empty string (both Base64-encoded).

!!! warning "Read-only in Server 20.0.0"
    *Server 20.0.0 and later.* An entry protected by a second password is read as described above, but it cannot be changed. These requests answer `403` with `error.code` `4030` (`PD_ERRCODE_SECOND_PASSWORD_READ_ONLY`) and the message "Changing a second password, or an item protected by one, is not available in this version: the change is refused.", and nothing is written:

    - [Update Entry](#update-entry), [Move Entry](#move-entry), [Upload Document or Certificate Content](#upload-document-content) and [Delete Entry](#delete-entry) (both modes) of a protected entry;
    - [Restore Item](recyclebin.md#restore-item) and [Delete Item](recyclebin.md#delete-item) of a protected entry in the recycle bin, and destroying a folder that holds one (see [Delete Folder](folders.md#delete-folder));
    - `X-New-Second-Password` on [Create Entry](#create-entry), [Update Entry](#update-entry), [Create Folder](folders.md#create-folder) and [Update Folder](folders.md#update-folder): setting, changing or removing a second password. The `second_pass` permission is checked first; without it the answer is a plain `403`.

    On `PATCH`, a missing or wrong `X-Second-Password` is answered `403` / `4031` before `4030`. A second password protects entries: a folder that was protected by one on an earlier server has none of its own after the upgrade, and the entries it held keep theirs. [Empty Recycle Bin](recyclebin.md#empty-recycle-bin) leaves a protected entry, and a folder that holds one, in the bin.

    Treat `403` / `4030` as "this item is read-only": show it read-only, offer no action that sets, changes or removes a second password, do not ask for the second password again -- that is what `4031` alone means -- and do not retry. Go by the answer, whatever `has_second_pass` says, and match the numeric `error.code`, never the message.

!!! warning "Entries of a converted database"
    *Server 20.0.0 and later.* An entry that a database converted from an earlier server keeps under its second password is read with that second password in `X-Second-Password`, where the database lets the server open such entries: a database converted from an earlier server does; a new database, and a database added from an earlier version's file through the Server Manager, does not. The server reads the second password and opens the protected values for that one request only; it keeps neither the password nor a key, so send the header with every request that needs it. On such a database the second password protects these entries against other users, not against the server. [Get Entry](#get-entry), [Get Document or Certificate Content](#get-document-content) and [Get One-Time Code](#get-one-time-code) then answer as for any entry protected by a second password, and so does a link to such an entry. A [Get Entry](#get-entry) that opens them is audited as an entry access with the second password; reading the one-time code or the content is audited as for any entry.

    Where the earlier version kept an entry's user name, comments or URL - or the host of an `rdp`, `putty` or `teamviewer` entry - under the second password, the full representation that opens the entry carries them in their usual members (`login`, `comments`, `url` and `urls`, the host); a list's row, read without the second password, does not show them. The server checks the second password before it opens anything: against the check value the earlier version stored for it, where there is one, and on the entry's own values. Where the entry itself does not let the server check it, the server checks it on another entry the user may read that is protected by the same second password; where it cannot check it there either, the read answers `403` / `4030`.

    - A missing or wrong `X-Second-Password` answers `403` / `4031`: ask for the second password.
    - After repeated wrong second passwords, every further attempt of that user answers `429` for a while, the right password too; `Retry-After` gives the seconds to wait.
    - Where the database does not let the server open such entries (its settings can also close them from a set date on), or the server cannot open this entry, the read answers `403` / `4030`. Do not ask for the second password again, and do not retry.

    Its row in [List Children](folders.md#list-children-navigation), [Search](search.md) and the [recycle bin](recyclebin.md) carries `has_second_pass` `true`, `has_otp` `false` and the `totp` state `hidden`: ask for the second password before you read the entry. Like every entry protected by a second password, it cannot be changed: [Update Entry](#update-entry) answers `403` / `4030`. It cannot be shared: [Create Secret](secrets.md#create-secret) answers `400` for it and for a link to one, as for every entry protected by a second password.

### A Reason for Reading or Deleting {#users-reason}

*Server 20.0.0 and later.* A database can ask for the user's reason before a password or another protected value of an entry is shown, and before anything is deleted. An administrator turns this on in the Server Manager with the policies **Ask for a reason before revealing a secret value** (`audit.reason.reveal`) and **Ask for a reason before deleting** (`audit.reason.delete`); a reason for deleting is also asked where the database's own setting to ask for one when deleting is on. The `audit` member of [Get Database](databases.md#get-database) says which of them a database asks for (see [Audit Settings](databases.md#audit-settings)).

| Setting | Requests that need the reason |
|---------|-------------------------------|
| `audit.reason.reveal` | [Get Entry](#get-entry) -- the full representation, which carries the password and the other values, of a link too -- and [Get One-Time Code](#get-one-time-code) |
| `audit.reason.delete` | [Delete Entry](#delete-entry) and [Delete Folder](folders.md#delete-folder), in both modes, and the recycle bin's [Delete Item](recyclebin.md#delete-item) and [Empty Recycle Bin](recyclebin.md#empty-recycle-bin) |

No other request needs a reason. Lists, children, search and the answers of create, update and move carry no protected value, and the content of a document or a certificate ([Get Document or Certificate Content](#get-document-content)) is read without one. The routes of the [client channel](channel.md) keep their own rule: a reveal there carries the reason in its body.

**Sending the reason.** The reason travels in a request header, which the CORS preflight allows:

| Header | Description |
|--------|-------------|
| `X-PD-Reason` | Base64 of the UTF-8 text of the user's reason, in the standard alphabet with its `=` padding and on one line; at most 2732 characters. Send it once |

Once decoded, a reason has 1 to 512 characters -- an emoji or another character that takes two UTF-16 code units counts as one -- and none of them is a control character (a line break and a tab included), a line or paragraph separator, a character that changes the direction of the text, or an invisible formatting character such as a zero-width space or a byte order mark. For example, the reason "Ticket 4711: password rotation" is sent as `X-PD-Reason: VGlja2V0IDQ3MTE6IHBhc3N3b3JkIHJvdGF0aW9u`.

**No reason.** Where the setting is `true`, a request listed above without `X-PD-Reason` answers `403` with `error.code` `403` and `error.word` `reason required`, and nothing is read out or deleted:

```json
{
  "error": {
    "code": 403,
    "message": "Please give a reason. This database asks for one before a password or another protected value is shown.",
    "word": "reason required"
  }
}
```

A delete is refused with the message "Please give a reason. This database asks for one before anything is deleted." A read is refused as a whole: the server never answers the entry with its values left out. Match `error.word`, never the message, which may be translated. The refusal keeps `error.code` `403`, so the word is what tells it apart from a missing permission.

**A header that holds no reason.** On the requests listed above, an `X-PD-Reason` that is empty, sent twice, longer than 2732 characters, not Base64 of UTF-8 text, or a text outside the rule above answers `400` with `error.code` `400` and the message "The reason is not valid. A reason has 1 to 512 characters and no line breaks.", whether the setting is `true` or not, before the caller's rights are checked. Other requests do not read the header.

**Order of checks.** The caller's rights on the item come first -- for a read also its seal; for a delete also the check of an item that another user's app holds locked for editing (`4035`) and, for a folder, the rights on everything in it --, so a caller without them is refused as before. The reason comes next, and then the check of a second password (`4031` for a read, `4030` for a delete) and the other checks. [Empty Recycle Bin](recyclebin.md#empty-recycle-bin) asks for the reason before it looks at the bin, so it asks for one whatever the bin holds, also when the bin is empty.

**The audit trail.** The reason given becomes the reason of the request's record in the audit trail -- the entry access of a read or of a one-time code, the delete of an entry or a folder, and the records of the recycle bin's Delete Item and Empty Recycle Bin --, in place of the text the server writes there otherwise. So the audit shows the user's reason with the entry, as it does for the Password Depot client for Windows. A reason sent where the setting is `false` is recorded as well. A read refused for a missing reason is recorded as a failed entry access.

**Where the settings cannot be read.** Where the server cannot read a database's audit settings at the moment, it takes all of them as `true`: `audit` shows them so, and every request listed above needs a reason until the settings can be read again.

**What an app does.**

1. Read `audit` with [Get Database](databases.md#get-database) each time the user opens a database.
2. Where `audit.reason.reveal` is `true`, ask the user for a reason before you read an entry's full representation or its one-time code, and send it in `X-PD-Reason`. Where `audit.reason.delete` is `true`, ask for it in the confirmation of a delete, of destroying an item of the recycle bin and of emptying the bin.
3. On `403` with `error.word` `reason required` -- an administrator turned a setting on after the app read `audit`, or the server could not read the settings --, ask the user for a reason and send the request again with it.
4. Treat a database without `audit`, on a server older than 20.0.0, as one that asks for no reason, and send no `X-PD-Reason` there: that server's CORS preflight does not allow the header. Treat a member of `audit` that is not a boolean as `true`.

**Scripts and long-lived API tokens.** A request made with a [long-lived API token](authentication.md#token-lifetime), and a request of the admin scope, is judged like every other request. A script that reads entries or deletes in a database that asks for a reason must send one. It has nobody to ask, so give it a reason that names what it works for, such as the job or the ticket; the reason is recorded in the audit trail with the token's account. Long-lived API tokens cannot read one-time codes in any case.

---

## Get Entry

```
GET /v2.0/databases/{db}/entries/{id}
```

Returns the **full representation** of a specific entry, including the password, comments, custom fields, and the ancestor `path` for breadcrumb navigation (see [Path / Breadcrumb](folders.md#path-breadcrumb)). If the entry is protected by a second password, the `X-Second-Password` header is required. *Server 20.0.0 and later:* where the database asks for a reason before a value is shown, the `X-PD-Reason` header is required too (see [A Reason for Reading or Deleting](#users-reason)).

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `db` | string (UUID) | Yes | Database ID |
| `id` | string (UUID) | Yes | Entry unique identifier |

### Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `X-Second-Password` | Conditional | Base64-encoded. Required if the entry has a second password (`has_second_pass: true`) |
| `X-PD-Reason` | Conditional | *Server 20.0.0 and later.* Base64 of the UTF-8 text of the user's reason. Required where the database's `audit.reason.reveal` is `true`; see [A Reason for Reading or Deleting](#users-reason) |

### Response

`200 OK`

```json
{
    "path": [
        {
            "id": "3BF225B7-48BC-4AA4-888D-605E61A0F2D4",
            "name": "Infrastructure"
        },
        {
            "id": "f1a2b3c4-d5e6-7890-abcd-ef1234567890",
            "name": "Servers"
        }
    ],
    "type": "password",
    "id": "e1a2b3c4-d5e6-7890-abcd-ef1234567890",
    "name": "GitHub Account",
    "has_second_pass": false,
    "has_otp": false,
    "totp": {
        "state": "none",
        "writable": true
    },
    "warning": null,
    "login": "devteam",
    "url": "https://github.com",
    "login_id": "",
    "pass": "s3cur3P@ssw0rd!",
    "pass_id": "",
    "author": "admin",
    "image_custom": false,
    "image_index": 12,
    "image_name": "",
    "custom_fields": [
        {
            "name": "Recovery Email",
            "value": "recovery@company.com",
            "input_id": "field_1",
            "id": "FIELD-ID-1",
            "type": "email",
            "secret": false
        }
    ],
    "urls": [
        "https://github.com/settings"
    ],
    "comments": "Shared developer team account",
    "is_link": false,
    "linked_item": null,
    "is_template": false,
    "info_template": null,
    "param_str": "",
    "icon": "ico12.svg",
    "database_icon": null,
    "importance": "normal",
    "category": "",
    "tags": "development,git",
    "updated_at": "2024-11-20T16:45:00.000Z",
    "expires_at": "2025-06-01T00:00:00.000Z"
}
```

!!! warning "Sensitive Data"
    The full entry response includes the plaintext password and other sensitive fields. Ensure your transport layer is secured with HTTPS and handle response data carefully.

### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | *Server 20.0.0 and later.* `X-PD-Reason` holds no reason (see [A Reason for Reading or Deleting](#users-reason)) |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Insufficient permissions, **or** legacy second-password protection that REST cannot verify on an `encrypted_file` or `certificate` entry (body `error.code` = `403`), **or** a missing/incorrect `X-Second-Password` for a protected entry - (*Server 20.0.0 and later*) also for an [entry of a converted database](#second-password-protection), read directly or through a link (body `error.code` = `4031`), **or** (*Server 20.0.0 and later*) such an entry that the server does not open here (body `error.code` = `4030`), **or** (*Server 20.0.0 and later*) no `X-PD-Reason` where the database asks for a reason before a value is shown (body `error.code` = `403`, `error.word` = `reason required`; see [A Reason for Reading or Deleting](#users-reason)) |
| `429 Too Many Requests` | *Server 20.0.0 and later.* Too many wrong second passwords for an [entry of a converted database](#second-password-protection) in a short time; `Retry-After` gives the seconds to wait |
| `404 Not Found` | Database or entry not found, **or** the entry is in the recycle bin, **or** (*Server 20.0.0 and later*) the id is an entry template's |
| `503 Service Unavailable` | *Server 20.0.0 and later.* The database is not available at the moment (see [Databases Not Available at the Moment](databases.md#databases-not-available-at-the-moment)). Try again later |

!!! note "Entry templates are not addressable"
    *Server 20.0.0 and later.* The id of an entry template -- one of the templates a database keeps for new entries -- answers `404 Not Found` on this endpoint and on every other `/entries/{id}` route (`PATCH`, `DELETE`, `/move`, `/content`, `/otp`), exactly as an id the database does not hold.

!!! note "Deleted entries are not addressable"
    An entry in the database's [recycle bin](recyclebin.md) keeps its id, but
    that id is not addressable here. Asking for it returns `404 Not Found` -
    on this endpoint and on every other `/entries/{id}` and `/folders/{id}`
    route - and such an entry cannot be used as the target of a shared
    secret. Treat the id like one that does not exist. Creating a link to
    such an entry, or pointing a link at it, returns `400 Bad Request` as
    for an id that does not exist (see [Link Targets](#link-targets)). A link
    whose target is in the recycle bin is the exception: reading that link,
    or an update that leaves its `is_link` and `linked_item` as they are,
    returns `403 Forbidden`.

    The [recycle-bin routes](recyclebin.md) are where a deleted item is seen
    again: they list what the caller may see of the bin, restore an item to
    the folder it was deleted from, and destroy it. An item restored from the
    bin is addressable here again, under the same id.

    *Server 20.0.0 and later.*

!!! tip "Detecting a wrong second password"
    A wrong or missing second password returns `403` with the JSON body `error.code` = `4031` (`PD_ERRCODE_INVALID_SECOND_PASS`), distinct from a generic access-denied `403` (which keeps `error.code` = `403`). Detect the condition by checking `HTTP status == 403 && body.error.code == 4031` and re-prompt the user for the second password; on a generic `403`, do not re-prompt. Always match the numeric `error.code`, never the localized message.

### Examples

=== "curl"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/e1a2b3c4-d5e6-7890-abcd-ef1234567890" \
        -H "Authorization: Bearer <token>"
    ```

=== "curl (with second password)"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/e1a2b3c4-d5e6-7890-abcd-ef1234567890" \
        -H "Authorization: Bearer <token>" \
        -H "X-Second-Password: $(echo -n 'mySecretPass' | base64)"
    ```

=== "curl (with a reason)"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/e1a2b3c4-d5e6-7890-abcd-ef1234567890" \
        -H "Authorization: Bearer <token>" \
        -H "X-PD-Reason: $(printf '%s' 'Ticket 4711: password rotation' | base64 | tr -d '\n')"
    ```

---

## Create Entry

```
POST /v2.0/databases/{db}/entries
POST /v2.0/databases/{db}/entries?parent={folder_id}
```

Creates a new entry within a database. Use the `parent` query parameter to place the entry inside a folder; omit it to create at root level.

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `db` | string (UUID) | Yes | Database ID |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `parent` | string (UUID) | No | Parent folder ID. Omit to create at root level. |

### Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `X-New-Second-Password` | No | Base64-encoded. Set a second password on the new entry. *Server 20.0.0 and later:* a non-empty value is refused with `403` / `4030` and the entry is not created (see [Second Password Protection](#second-password-protection)) |

### Request Body

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `type` | string | No | Entry type (default: `"password"`). See [Entry Object](#entry-object) for valid types. *Server 20.0.0 and later:* a type the database's policies do not allow answers `400` / `4009` (see [Allowed Entry Types](#allowed-entry-types)) |
| `name` | string | Yes | Entry display name |
| `login` | string | No | Login/username |
| `pass` | string | No | Password |
| `url` | string | No | Primary URL |
| `importance` | string | No | `"low"`, `"normal"`, or `"high"` in any letter case -- the same level the Windows, macOS, iOS and Android clients show. Any other string answers `400` "Unknown value for "importance": "urgent". Valid values: low, normal, high." (with the string sent), and nothing is created; `""` and `null` give the default (default: `"normal"`) |
| `category` | string | No | Category label. *Server 20.0.0 and later:* stored trimmed, a blank value means no category, and a name the database's [category list](databases.md#list-categories) holds in another letter case takes the list's spelling; a name the list does not hold is added to it -- see [How a Category Is Created](databases.md#how-a-category-is-created) |
| `tags` | string | No | Tags (comma-separated) |
| `comments` | string | No | Comments/notes |
| `custom_fields` | array of objects | No | Custom fields, for `password` and `custom` types (see [Custom Field Object](#custom-field-object)). *Server 20.0.0 and later:* read-only on the other types -- the list a `GET` returned is accepted and changes nothing, any other list answers `400`; see [Writing Custom Fields](#writing-custom-fields) |
| `<type>` | object | No | Type-specific data sub-object keyed by type name (see [Type-Specific Fields](#type-specific-fields)) |
| `urls` | array of strings | No | Associated URLs |
| `expires_at` | string (ISO 8601) or null | No | The day the entry expires: the date part of the value as written; `null` for none. See [Dates](#dates) |
| `image_custom`, `image_index`, `image_name` | boolean, integer, string | No | The entry's icon: a [database icon](icons.md) or one of the 135 standard icons. Omit all three for the standard icon of the entry's type. Refused with `400` / `4007` when they do not name a usable icon; servers older than 20.0.0 store any value. See [Assigning an Icon](#assigning-an-icon). |
| `totp` | object or null | No | One-time-code (TOTP) settings of the new entry, an object with the members `secret`, `algorithm`, `digits` and `period`. `secret` is **required** here and is write-only: it is never returned by any route. `algorithm` (`SHA1`, `SHA256` or `SHA512`), `digits` (`6` to `8`) and `period` (`15` to `120` seconds) default to `SHA1`, `6` and `30` when omitted. No other member is accepted, and `{}` is refused. `null` is accepted and does nothing, so a client may always send the key. For a link, `null` or no `totp` key leaves the link with a copy of the one-time code of the entry it points to, where that entry has one (see [Link Targets](#link-targets)). Only `password`, `credit_card`, `license`, `banking` and `custom` entries can carry a code. Ignored by servers older than 20.0.0. See [One-Time Code Settings](#one-time-code-settings). |

```json
{
    "type": "password",
    "name": "Slack Workspace",
    "login": "admin@company.com",
    "pass": "Str0ng!P@ssword#2024",
    "url": "https://company.slack.com",
    "comments": "Company Slack admin account"
}
```

With a one-time code (the seed is the RFC 6238 test vector):

```json
{
    "type": "password",
    "name": "Slack Workspace",
    "login": "admin@company.com",
    "pass": "Str0ng!P@ssword#2024",
    "url": "https://company.slack.com",
    "totp": {
        "secret": "GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ",
        "algorithm": "SHA1",
        "digits": 6,
        "period": 30
    }
}
```

### Response

`201 Created`

Returns the compact representation of the created entry (without `pass`). When the body carried a `totp` object, or a new link took the one-time code of the entry it points to (see [Link Targets](#link-targets)), the entry reports `has_otp: true` and `totp.state` `set`; a `totp` object that is refused creates nothing.

```json
{
    "type": "password",
    "id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
    "name": "Slack Workspace",
    "has_second_pass": false,
    "has_otp": false,
    "totp": {
        "state": "none"
    },
    "warning": null,
    "login": "admin@company.com",
    "url": "https://company.slack.com",
    "icon": "ico0.svg",
    "database_icon": null,
    "importance": "normal",
    "category": "",
    "tags": "",
    "updated_at": "2025-01-15T10:30:00.000Z",
    "expires_at": null
}
```

### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | Invalid or missing required fields (body `error.code` = `400`) -- (*Server 20.0.0 and later*) among them a type sub-object that is not a JSON object, a number that must be a whole number but is not one (see [Type-Specific Fields](#type-specific-fields)), a `purchase_date` or `birth_date` that is not an ISO 8601 date (see [Dates](#dates)) and an `importance` other than `low`, `normal` and `high` --, **or** a refused `totp` object (`error.code` = `4001` to `4006`, see [One-Time Code Settings](#one-time-code-settings)), **or** `image_*` keys that do not name a usable icon (`error.code` = `4007`, see [Assigning an Icon](#assigning-an-icon)), **or** (*Server 20.0.0 and later*) `custom_fields` that [Writing Custom Fields](#writing-custom-fields) refuses, **or** (*Server 20.0.0 and later*) `is_link: true` with a `linked_item` that is missing, empty or names no entry of the database or an entry in the recycle bin (see [Link Targets](#link-targets)), **or** (*Server 20.0.0 and later*) a `type` the database's policies do not allow (`error.code` = `4009`, see [Allowed Entry Types](#allowed-entry-types)) |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Insufficient permissions (`error.code` `403`), **or** (*Server 20.0.0 and later*) a non-empty `X-New-Second-Password` (`error.code` `4030`); the entry is not created |
| `404 Not Found` | Database or parent folder not found |
| `501 Not Implemented` | `totp` sent with `type` `encrypted_file` or `certificate` |
| `503 Service Unavailable` | *Server 20.0.0 and later.* The database is not available at the moment (see [Databases Not Available at the Moment](databases.md#databases-not-available-at-the-moment)), the server cannot read the database's policies at the moment (see [Allowed Entry Types](#allowed-entry-types)), or the change could not be written to the database; the entry is not created. Try again later |

### Example

=== "curl"

    ```bash
    curl -X POST "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries?parent=f1a2b3c4-d5e6-7890-abcd-ef1234567890" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "type": "password",
            "name": "Slack Workspace",
            "login": "admin@company.com",
            "pass": "Str0ng!P@ssword#2024",
            "url": "https://company.slack.com"
        }'
    ```

=== "curl (with one-time code)"

    ```bash
    curl -X POST "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries?parent=f1a2b3c4-d5e6-7890-abcd-ef1234567890" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "type": "password",
            "name": "Slack Workspace",
            "login": "admin@company.com",
            "pass": "Str0ng!P@ssword#2024",
            "url": "https://company.slack.com",
            "totp": {
                "secret": "GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ",
                "algorithm": "SHA1",
                "digits": 6,
                "period": 30
            }
        }'
    ```

---

## Update Entry

```
PATCH /v2.0/databases/{db}/entries/{id}
```

Updates an existing entry. Include only the fields you want to update.

*Server 20.0.0 and later.* The caller needs read permission on the entry as well as update permission. Without it the request answers `403` -- `403` / `4033` when the body has a `totp` key -- once the body has been read and before anything else about the entry is looked at, the second password included. While another user's app holds the entry locked for editing, the request then answers `403` with `error.code` `4035` (`PD_ERRCODE_ITEM_LOCKED`) and the message "The item is being edited by another user.", and nothing is written; an entry open for editing in the Windows client is not locked and does not block the request. See [Order of checks](#order-of-checks).

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `db` | string (UUID) | Yes | Database ID |
| `id` | string (UUID) | Yes | Entry unique identifier |

### Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `X-Second-Password` | Conditional | Base64-encoded. Required and verified if the entry has a second password (`has_second_pass: true`); a missing/incorrect value returns `403` with `error.code` = `4031` |
| `X-New-Second-Password` | No | Base64-encoded. Set, change, or remove the second password. When changing, the correct current `X-Second-Password` must also be sent. Applied only if the request succeeds. *Server 20.0.0 and later:* a value that sets, changes or removes the second password is refused with `403` / `4030`, and nothing is written (see [Second Password Protection](#second-password-protection)) |

`PUT` is not an update: on `/databases/{db}/entries` and `/databases/{db}/entries/{id}` it answers `405 Method Not Allowed` with `Allow: GET, POST, DELETE, PATCH` (*Server 20.0.0 and later*). `PUT` is used by [Upload Document or Certificate Content](#upload-document-content) alone.

### Request Body

Include only the fields you want to update.

```json
{
    "name": "Slack Workspace (Admin)",
    "pass": "N3wStr0ng!P@ss#2025",
    "comments": "Password rotated Jan 2025"
}
```

!!! warning
    To move an entry to a different folder, use the dedicated [Move Entry](#move-entry) endpoint.

#### One-time code (`totp`)

The `totp` key writes the entry's one-time-code (TOTP) settings. It has four forms; the admission rules, the entry types, the permissions and the sub-codes are described under [One-Time Code Settings](#one-time-code-settings).

| Body | Effect |
|------|--------|
| key absent | The one-time-code settings are untouched |
| `"totp": null` | Removes the seed and resets the parameters to `SHA1` / `6` / `30` (when a seed is stored; on an entry without one, nothing changes). The entry then reports `has_otp: false` and `totp.state` `none` |
| `"totp": {"secret": "...", "algorithm": "SHA1", "digits": 6, "period": 30}` | Sets a seed, or replaces the stored one, in a single call - no removal first. Send all four members whenever you send `secret` |
| `"totp": {"digits": 8}` - an object without `secret` | Changes only the members sent and keeps the stored seed. Refused with `400` / `4005` when the entry has no seed |

**Merge rule** - there is only one: the members that arrive are validated and applied, and the members that are absent keep their stored values. An absent `secret` keeps the stored seed and does **not** re-validate it, so the parameters of an entry whose seed was imported or set by another client can be corrected even when that seed would not be admitted today. `{}`, any member other than the four, or a member of the wrong JSON type answers `400` / `4005`. Because an omitted member keeps whatever is stored, send all four members whenever you send `secret`.

```json
{
    "totp": {
        "secret": "GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ",
        "algorithm": "SHA1",
        "digits": 6,
        "period": 30
    }
}
```

!!! warning "Sending `null` removes the seed"
    The seed is never returned, so it cannot be read back before it is removed, and this API cannot restore it. Where the database keeps entry history, the version of the entry before the write - seed included - stays in that history, which native clients with read permission receive with the entry. Send `null` to remove the code and omit the key to leave it alone; a `secret` of `""` is not "remove" but an invalid seed (`400` / `4001`).

!!! note "A refused one-time-code write is never `409`"
    A refused `totp` answers `400` (`error.code` `4001` to `4006`), `403` (`403`, `4031` or `4033`) or `501` - never `409`. `409` on this route keeps its one meaning: the body tried to write a link's `custom_fields` or type sub-object through the link. A `totp` write on a link is allowed and changes the link's own settings.

#### Custom fields (`custom_fields`)

*Server 20.0.0 and later.* `custom_fields` is the complete list of the entry's fields, and each element is matched to a field the entry has -- by `id`, otherwise by `name`, otherwise, where no element has an `id`, by its position -- which keeps its type. Send back the `id` of each field `GET` returned; `custom_fields` sent back exactly as `GET` returned them leave every field as it was. Only `password` and `custom` entries write it; on the other types the list a `GET` returned is accepted and changes nothing. The rules and the `400`s are under [Writing Custom Fields](#writing-custom-fields).

#### Type (`type`)

*Server 20.0.0 and later.* A `type` other than the entry's own changes the entry to that type.

- **The values become custom fields.** The values of the old type's [sub-object](#type-specific-fields) become [custom fields](#custom-field-object) of the entry, in the order of the table below, under their English names in Password Depot for Windows. A value that is empty is left out, and so is a value the table does not name: a `passkey`'s `alg` and `sign_count` are not kept. A `license` keeps its protection mark, which the `license` sub-object does not show, as a field `Protected` with the value `Yes` where the mark is set. Custom fields the entry already holds besides its type's values, for example from an import, stay as they are, behind them; a value that is already among them as a field of the same name with the same value, for example from an earlier change of the type, is not added a second time. Each field keeps the type of its value (for example `date` for a `purchase_date`, `number` for a `port`); the card brand, the PuTTY protocol and the TeamViewer mode are written in words (for example `Visa`, `telnet`, `File transfer`) and a card's `valid_thru` as its `MM/YYYY` text, all of the type `text`. A credit card's number is a field of the type `protected`; it, the card's security code, the PINs and the passwords are secret fields (`secret` `true`). Between `password` and `custom` the custom fields stay as they are.
- **Into a type other than `password` and `custom`.** The new type's own values start empty, and the new type's sub-object, sent in the same `PATCH`, fills them. The custom fields follow the new type's values; on such a type they are read-only (see [Writing Custom Fields](#writing-custom-fields)), and Password Depot for Windows can edit them. Changing the type back does not move them into the type's own values: they stay custom fields. A `credit_card` takes its `valid_thru` from the entry's `expires_at` -- the month of that day, and `expires_at` becomes the month's last day -- unless the same `PATCH` sends `valid_thru` or `expires_at`.

- **Into `encrypted_file`.** The fields of an encrypted file are its file references, so nothing can be kept there. While the entry holds any value of its type -- also one the table below does not name, such as a `document`'s `name` or a `passkey`'s `key` -- or a custom field with a value, the change answers `400` "An entry that holds values cannot be changed into an encrypted file." and nothing is changed; an entry without such values becomes an encrypted file without files.
- **Out of `passkey` and `document`.** A `passkey` that holds its key (`key` is set) and a `document` that holds a file (`document.name` is set) keep their type: a change into another type answers `400` "A passkey cannot be changed into another type of entry." or "A document cannot be changed into another type of entry while it holds a file.", and nothing is changed. A `passkey` without a key and a `document` without a file change their type as the other types do.
- **Into a type the database does not allow.** A change into a type the database's policies do not allow answers `400` / `4009`, and nothing is changed (see [Allowed Entry Types](#allowed-entry-types)).

| Old type | Member: name of the custom field |
|----------|----------------------------------|
| `credit_card` | `card`: Card, `holder`: Card Holder, `number`: Card Number, `valid_thru`: Expires On, `cvv`: CVV/CVC, `phone`: Service Phone, `url`: Service URL, `online_pass`: Password, `online_user`: User ID, `pin`: PIN |
| `license` | `product`: Product, `version`: Version, `reg_name`: Registered Name, `key_1`: License Key, `key_2`: Additional Key, `url`: Download URL, the protection mark (not in the sub-object): Protected, `user`: User Name, `pass`: Password, `purchase_date`: Purchase Date, `order_number`: Order Number, `reg_email`: Email Address |
| `identity` | `account`: Account Name/ID, `email`: Email Address, `first_name`: First Name, `last_name`: Last Name, `company`: Company, `address_1`: Street, `address_2`: Address 2, `city`: City, `state`: State (Province), `zip`: ZIP, `country`: Country, `phone`: Phone, `website`: Website, `birth_date`: Birth Date, `mobile`: Mobile, `fax`: Fax, `house`: House Number |
| `information` | `text`: Text |
| `banking` | `holder`: Account Holder, `account_number`: Account Number, `bank_id`: Bank Code Number, `bank_name`: Bank Name, `bic`: BIC, `iban`: IBAN, `card_number`: Card Number, `phone`: Service Phone, `legitimation_id`: Legitimacy ID, `pin`: PIN |
| `putty` | `protocol`: Protocol, `key_file`: Key File, `key_pass`: Key Password, `port`: Port |
| `teamviewer` | `mode`: Mode |
| `passkey` | `cred_id`: Credential Id, `rp_id`: Relying Party Id, `rp_name`: Relying Party Name, `user_id`: User Id |
| `encrypted_file` | each element of `files`: a field named by its `name`, its `path` the value |

A `certificate` and an `rdp` entry have no values that become custom fields this way, and a `document` has none that are kept; their own custom fields stay as they are. Into `password` or `custom`, `custom_fields` sent in the same `PATCH` is the entry's complete list, as on every write; into another type it is read-only, and `[]` writes nothing (see [Writing Custom Fields](#writing-custom-fields)).

The common fields, such as `name`, `login`, `pass`, `url`, `urls`, `expires_at` and `comments`, keep their values, also where the new type does not show them: an `information` entry carries no `pass`, but the password the entry had is kept and is answered again once its type shows a password. The entry's own `type` sent again changes nothing. A refused `PATCH` leaves the entry's type and values as they were.

#### Category (`category`)

*Server 20.0.0 and later.* The `category` is stored trimmed of surrounding spaces, and an empty value, or one of spaces only, means no category. Where the database's [category list](databases.md#list-categories) holds the name in another letter case, the entry takes the list's spelling: sending `"banking"` where the list holds `"Banking"` stores `"Banking"`, and the response answers it so. A name the list does not hold is added to it, so that every editor offers it from then on -- the same thing a save in the Windows client does. No per-object route removes a name from the list - an app that syncs the database through the [client channel](channel.md#push-changes) can delete one. A `PATCH` does this with the category the item carries after the write, whether or not the body sent one, so saving an older item puts its category in the list, in the list's spelling where the list holds it. Folders do it too. Nothing is refused for the category. See [How a Category Is Created](databases.md#how-a-category-is-created).

#### Icon (`image_custom`, `image_index`, `image_name`)

*Server 20.0.0 and later.* The three keys select the entry's icon: `{"image_custom": true, "image_name": "<name>"}` for a [database icon](icons.md), `{"image_custom": false, "image_index": 12}` for a standard icon, `{"image_custom": false, "image_index": -1}` for the standard icon of the entry's type. A body with none of the three keys leaves the icon alone. A body that does not name a usable icon answers `400` / `4007` and writes nothing at all. The forms, the checks and the echo rule are described under [Assigning an Icon](#assigning-an-icon).

### Response

`200 OK`

Returns the compact representation of the updated entry.

```json
{
    "type": "password",
    "id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
    "name": "Slack Workspace (Admin)",
    "has_second_pass": false,
    "has_otp": false,
    "totp": {
        "state": "none"
    },
    "warning": null,
    "login": "admin@company.com",
    "url": "https://company.slack.com",
    "icon": "ico0.svg",
    "database_icon": null,
    "importance": "normal",
    "category": "",
    "tags": "",
    "updated_at": "2025-01-15T14:22:00.000Z",
    "expires_at": null
}
```

### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | Invalid fields (body `error.code` = `400`) -- (*Server 20.0.0 and later*) among them a type sub-object that is not a JSON object, a number that must be a whole number but is not one (see [Type-Specific Fields](#type-specific-fields)), a `purchase_date` or `birth_date` that is not an ISO 8601 date (see [Dates](#dates)), an `importance` other than `low`, `normal` and `high`, and a change into `encrypted_file` of an entry that holds values (see [Type](#type-type)) --, **or** a refused `totp` write (`error.code` = `4001` to `4006`, see [One-Time Code Settings](#one-time-code-settings)), **or** `image_*` keys that do not name a usable icon (`error.code` = `4007`, see [Assigning an Icon](#assigning-an-icon)), **or** (*Server 20.0.0 and later*) `custom_fields` that [Writing Custom Fields](#writing-custom-fields) refuses, **or** (*Server 20.0.0 and later*) a body that makes the entry a link, or changes the `linked_item` of a link, with a `linked_item` that is empty or names no entry of the database or an entry in the recycle bin (see [Link Targets](#link-targets)), **or** (*Server 20.0.0 and later*) a change of the `type` of a `passkey` that holds its key or of a `document` that holds a file (see [Type](#type-type)), **or** (*Server 20.0.0 and later*) a change into a `type` the database's policies do not allow (`error.code` = `4009`, see [Allowed Entry Types](#allowed-entry-types)) |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Insufficient permissions -- *Server 20.0.0 and later:* read as well as update permission on the entry --, a `totp` write on an entry that is sealed for you, `custom_fields` on such an entry of another type than `password`, `custom` and `encrypted_file` (see [Writing Custom Fields](#writing-custom-fields)), **or** legacy second-password protection that REST cannot verify on an `encrypted_file` or `certificate` entry (body `error.code` = `403`); a missing/incorrect `X-Second-Password` for a protected entry (`4031`); a `totp` write without read permission on the entry (`4033`); *Server 20.0.0 and later:* a protected entry, or an `X-New-Second-Password` that sets, changes or removes a second password (`4030`); the entry is locked for editing by another user's app (`4035`) |
| `404 Not Found` | Database or entry not found |
| `501 Not Implemented` | `totp` sent for an entry of type `encrypted_file` or `certificate` |
| `503 Service Unavailable` | *Server 20.0.0 and later.* The database is not available at the moment (see [Databases Not Available at the Moment](databases.md#databases-not-available-at-the-moment)), the server cannot read the database's policies at the moment to judge a change of the `type` (see [Allowed Entry Types](#allowed-entry-types)), or the change could not be written to the database; nothing is written. Try again later |

!!! tip "Detecting a wrong second password"
    Updating a second-password-protected entry requires a correct `X-Second-Password`; a wrong or missing one returns `403` with the JSON body `error.code` = `4031` (`PD_ERRCODE_INVALID_SECOND_PASS`), distinct from a generic access-denied `403` (which keeps `error.code` = `403`). Detect the condition by checking `HTTP status == 403 && body.error.code == 4031` and re-prompt the user for the second password; on a generic `403`, do not re-prompt. Always match the numeric `error.code`, never the localized message.

### Example

=== "curl"

    ```bash
    curl -X PATCH "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/c3d4e5f6-a7b8-9012-cdef-123456789012" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "name": "Slack Workspace (Admin)",
            "pass": "N3wStr0ng!P@ss#2025"
        }'
    ```

=== "curl (set or replace the one-time code)"

    ```bash
    curl -X PATCH "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/c3d4e5f6-a7b8-9012-cdef-123456789012" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "totp": {
                "secret": "GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ",
                "algorithm": "SHA1",
                "digits": 6,
                "period": 30
            }
        }'
    ```

=== "curl (remove the one-time code)"

    ```bash
    curl -X PATCH "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/c3d4e5f6-a7b8-9012-cdef-123456789012" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "totp": null
        }'
    ```

---

## Delete Entry

```
DELETE /v2.0/databases/{db}/entries/{id}
DELETE /v2.0/databases/{db}/entries/{id}?mode=permanent
```

Deletes an entry. By default the entry is moved to the database's [recycle bin](recyclebin.md), from where it can be restored; `mode=permanent` destroys it instead.

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `db` | string (UUID) | Yes | Database ID |
| `id` | string (UUID) | Yes | Entry unique identifier |

### Query Parameters

*Server 20.0.0 and later.*

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `mode` | string | No | `recycle` (default) or `permanent`. Read from the URL query string only, and compared without regard to letter case and surrounding spaces |

| Value | What it does |
|-------|--------------|
| `recycle` | The entry is moved to the database's [recycle bin](recyclebin.md). It can be put back with [Restore Item](recyclebin.md#restore-item) and from the Windows client. This is what a `DELETE` without `mode` does. |
| `permanent` | The entry is destroyed and cannot be restored. |

Any other non-empty value answers `400` and deletes nothing; `mode=` with no value is read as the default.

The presence of the [`recycle_bin`](databases.md#recycle-bin-capability) object on the database object is how a client detects that the server reads `mode` and serves the recycle-bin routes. When that object's `enabled` is `false`, the server keeps no recycle bin and a `recycle` delete removes the entry permanently -- the same thing the Windows client does under that setting. Read the capability before you tell a user that a deletion can be undone.

### Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `X-PD-Reason` | Conditional | *Server 20.0.0 and later.* Base64 of the UTF-8 text of the user's reason. Required where the database's `audit.reason.delete` is `true`; see [A Reason for Reading or Deleting](#users-reason) |

### Response

`204 No Content`

No response body. Both modes answer alike.

### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | `mode` is neither `recycle` nor `permanent`; nothing is deleted. Default message: `The "mode" parameter accepts only "recycle" or "permanent".` *Server 20.0.0 and later:* also an `X-PD-Reason` that holds no reason (see [A Reason for Reading or Deleting](#users-reason)) |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Insufficient permissions (`error.code` `403`), **or** the entry is locked for editing by another user's app (`error.code` `4035`), **or** (*Server 20.0.0 and later*) the entry is protected by a second password (`error.code` `4030`, see [Second Password Protection](#second-password-protection)), **or** (*Server 20.0.0 and later*) no `X-PD-Reason` where the database asks for a reason before anything is deleted (`error.code` `403`, `error.word` `reason required`, see [A Reason for Reading or Deleting](#users-reason)); nothing is deleted |
| `404 Not Found` | Database or entry not found |
| `409 Conflict` | *Server 20.0.0 and later.* With `mode=permanent`: a backup is copying this database at the moment. Nothing is deleted. Try again in a moment |
| `503 Service Unavailable` | *Server 20.0.0 and later.* The database is not available at the moment (see [Databases Not Available at the Moment](databases.md#databases-not-available-at-the-moment)), or the change could not be written to the database; nothing is deleted. Try again later |

!!! note "An entry locked for editing is not deleted"
    *Server 20.0.0 and later.* When another user's app holds the entry locked for editing, both modes answer `403` with `error.code` `4035` (`PD_ERRCODE_ITEM_LOCKED`) and the message "The item is being edited by another user."; the entry stays exactly as the request found it. Only an app that locks an item while its user edits it, an older client that does not use the [client channel](channel.md), sets such a lock; the Windows client does not lock items, so an entry open for editing there does not block the request. Tell the two `403`s apart by the numeric `error.code`, never by the message, which follows the server's language: on `4035` the user can try again once the other user is done, on a plain `403` they cannot -- unless its `error.word` is `reason required`: then they can, with a reason (see [A Reason for Reading or Deleting](#users-reason)).

### Examples

=== "curl (to the recycle bin)"

    ```bash
    curl -X DELETE "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/c3d4e5f6-a7b8-9012-cdef-123456789012" \
        -H "Authorization: Bearer <token>"
    ```

=== "curl (permanent)"

    ```bash
    curl -X DELETE "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/c3d4e5f6-a7b8-9012-cdef-123456789012?mode=permanent" \
        -H "Authorization: Bearer <token>"
    ```

=== "curl (with a reason)"

    ```bash
    curl -X DELETE "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/c3d4e5f6-a7b8-9012-cdef-123456789012" \
        -H "Authorization: Bearer <token>" \
        -H "X-PD-Reason: $(printf '%s' 'Old account, replaced by ticket 4711' | base64 | tr -d '\n')"
    ```

---

## Move Entry

```
POST /v2.0/databases/{db}/entries/{id}/move
```

Moves an entry to a different folder within the same database.

*Server 20.0.0 and later.* While another user's app holds the entry locked for editing, the request answers `403` with `error.code` `4035` (`PD_ERRCODE_ITEM_LOCKED`) and the message "The item is being edited by another user.", and the entry stays where it is.

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `db` | string (UUID) | Yes | Database ID |
| `id` | string (UUID) | Yes | Entry unique identifier |

### Request Body

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `target` | string (UUID) or null | Yes | Target folder ID. Set to `null` to move to root level. |

```json
{
    "target": "f2b3c4d5-e6f7-8901-bcde-f12345678901"
}
```

### Response

`200 OK`

Returns the compact representation of the moved entry.

```json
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
    "tags": "development,git",
    "updated_at": "2024-02-17T15:00:00.000Z",
    "expires_at": null
}
```

### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | Invalid target folder |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Insufficient permissions (`error.code` `403`), **or** (*Server 20.0.0 and later*) the entry is protected by a second password (`error.code` `4030`, see [Second Password Protection](#second-password-protection)), **or** (*Server 20.0.0 and later*) the entry is locked for editing by another user's app (`error.code` `4035`); the entry stays where it is |
| `404 Not Found` | Database, entry, or target folder not found |
| `503 Service Unavailable` | *Server 20.0.0 and later.* The database is not available at the moment (see [Databases Not Available at the Moment](databases.md#databases-not-available-at-the-moment)), or the change could not be written to the database; the entry stays where it is. Try again later |

### Examples

=== "curl"

    ```bash
    curl -X POST "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/e1a2b3c4-d5e6-7890-abcd-ef1234567890/move" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "target": "f2b3c4d5-e6f7-8901-bcde-f12345678901"
        }'
    ```

=== "curl (move to root)"

    ```bash
    curl -X POST "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/e1a2b3c4-d5e6-7890-abcd-ef1234567890/move" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "target": null
        }'
    ```

---

## Get One-Time Code

```
GET /v2.0/databases/{db}/entries/{id}/otp
```

Returns the entry's **current one-time code** (TOTP), computed on the server's clock from the TOTP settings stored with the entry. Use it to fill the one-time-code step of a login from the same entry that filled the user name and password. The seed itself is never returned.

The code is valid for the rest of the current period: `expires_in` is the number of whole seconds until it changes (`1` to `period`), so the time actually left is between `expires_in - 1` and `expires_in` seconds. Do not cache a code, and do not fill one with `expires_in` of `2` or less - wait `expires_in` seconds and fetch the next one.

The same rules apply as for [reading the entry](#get-entry): you need read permission, the entry must not be sealed for you, and a second-password-protected entry needs `X-Second-Password`; *Server 20.0.0 and later:* where the database asks for a reason before a value is shown, the request also needs the user's reason in `X-PD-Reason` (see [A Reason for Reading or Deleting](#users-reason)). Long-lived API tokens cannot read one-time codes; log in to obtain a session. An entry whose [`has_otp`](#compact-representation) is `false` (`totp.state` other than `set`) has no code to return. To store, replace or remove the settings a code is computed from, see [One-Time Code Settings](#one-time-code-settings).

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `db` | string (UUID) | Yes | Database ID |
| `id` | string (UUID) | Yes | Entry unique identifier |

### Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `X-Second-Password` | Conditional | Base64-encoded. Required if the entry has a second password (`has_second_pass: true`) - and, for a link, if the entry it points to has one |
| `X-PD-Reason` | Conditional | *Server 20.0.0 and later.* Base64 of the UTF-8 text of the user's reason. Required where the database's `audit.reason.reveal` is `true`; see [A Reason for Reading or Deleting](#users-reason) |

### Response

`200 OK`

```json
{
    "code": "012345",
    "digits": 6,
    "period": 30,
    "expires_in": 12,
    "algorithm": "SHA1"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `code` | string | The current code. A string, because leading zeros are part of it |
| `digits` | integer | Length of the code, `4` to `16`. Codes of 10 or more digits are Password Depot's own and not RFC 4226 codes; every Password Depot client computes them the same way |
| `period` | integer | Seconds each code is valid |
| `expires_in` | integer | Whole seconds until the code changes, `1` to `period` |
| `algorithm` | string | `"SHA1"`, `"SHA256"` or `"SHA512"` |

### Error Responses

| Status | `error.code` | Meaning |
|:------:|:------------:|---------|
| `400` | `400` | `X-Second-Password` longer than 1024 characters; *Server 20.0.0 and later:* an `X-PD-Reason` that holds no reason |
| `401` | `401` | Not authenticated |
| `403` | `403` | No permission (on the entry or, for a link, on the entry it points to); sealed; long-lived API token; the entry uses an old form of second-password protection that the REST API cannot check |
| `403` | `403` | *Server 20.0.0 and later.* With `error.word` `reason required`: no `X-PD-Reason` where the database asks for a reason before a value is shown (see [A Reason for Reading or Deleting](#users-reason)). Ask the user for a reason and send the request again with it |
| `403` | `4031` | Wrong or missing second password (for a link, also the linked entry's) |
| `403` | `4030` | *Server 20.0.0 and later.* An [entry of a converted database](#second-password-protection) that the server does not open here (for a link, also the linked entry) |
| `404` | `404` | Database or entry not found, or the entry is in the recycle bin |
| `404` | `4041` | The entry has no one-time code (`PD_ERRCODE_NO_ONE_TIME_CODE`) |
| `429` | `429` | *Server 20.0.0 and later.* Too many wrong second passwords for an [entry of a converted database](#second-password-protection) in a short time; `Retry-After` gives the seconds to wait |
| `405` | `405` | Method other than `GET` |
| `501` | `501` | Entry type `encrypted_file` or `certificate` |
| `503` | `503` | *Server 20.0.0 and later.* The database is not available at the moment (see [Databases Not Available at the Moment](databases.md#databases-not-available-at-the-moment)). Try again later |

!!! warning "Sensitive Data"
    A one-time code is a credential. Treat the response like the `pass` field: never log it, and discard it once it has been used.

!!! note "Links"
    For a link, the code comes from the link's **own** TOTP settings - the same code the Windows client shows for that link. The entry it points to must still be readable by you and must not be in the recycle bin. A link made with [Create Entry](#create-entry) can start with a copy of that entry's settings: [Link Targets](#link-targets) says when.

!!! info "Audit"
    Every successful call is recorded as an entry access in the server's audit log -- *Server 20.0.0 and later:* with the user's reason where the request carries `X-PD-Reason` --, and "password accessed" alerts fire for it - for a link, alerts set on the link and on the entry it points to. A refused call is recorded as a failed entry access and written to the server log, but fires no alert.

!!! tip "Telling the errors apart"
    Match `error.code`, never the message. `403` with `4031` means prompt for the second password, and (*Server 20.0.0 and later*) `403` with `error.word` `reason required` means ask the user for a reason; any other `403` means do neither. `404` with `4041` means the entry exists but has no one-time code; a plain `404` means there is no such entry. A server older than 20.0.0 does not know this endpoint and answers a plain `404` - and omits `has_otp` from its entries, which is the better way to detect the feature.

### Examples

=== "curl"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/e1a2b3c4-d5e6-7890-abcd-ef1234567890/otp" \
        -H "Authorization: Bearer <token>"
    ```

=== "curl (with second password)"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/e1a2b3c4-d5e6-7890-abcd-ef1234567890/otp" \
        -H "Authorization: Bearer <token>" \
        -H "X-Second-Password: $(echo -n 'mySecretPass' | base64)"
    ```

=== "curl (with a reason)"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/e1a2b3c4-d5e6-7890-abcd-ef1234567890/otp" \
        -H "Authorization: Bearer <token>" \
        -H "X-PD-Reason: $(printf '%s' 'Ticket 4711: password rotation' | base64 | tr -d '\n')"
    ```

---

## One-Time Code Settings

*Server 20.0.0 and later.*

Every REST consumer - the web client, the mobile apps, custom automation - can store a one-time-code (TOTP) seed with an entry, replace it, change its parameters or remove it. This is done through the `totp` key of [Create Entry](#create-entry) and [Update Entry](#update-entry); there is no separate route. The server never returns a stored seed: `GET /entries/{id}` reports the parameters, [Get One-Time Code](#get-one-time-code) returns the computed code, and that is everything a client can see. An editor can therefore show the stored `digits`, `period` and `algorithm`, but to change the seed it must ask the user for a whole new one.

### The `totp` object in responses

`totp` is part of every entry representation, compact and full, and is not on folders. It is always an object, never `null`, and never withheld: a caller who may not read the entry receives `{"state": "hidden"}`. Its presence is the way to detect that the server accepts the write form below. The server ignores request keys it does not know, so a client cannot find out by writing.

| Field | Present in | Type | Description |
|-------|------------|------|-------------|
| `state` | compact and full | string | `hidden`, `unsupported`, `set`, `invalid` or `none` - see the table below |
| `writable` | full | boolean | Whether the entry's type accepts the write form |
| `digits` | full, `set` or `invalid` | integer | Stored code length |
| `period` | full, `set` or `invalid` | integer | Stored period in seconds |
| `algorithm` | full, `set` or `invalid` | string or null | `"SHA1"`, `"SHA256"` or `"SHA512"`; `null` when the stored algorithm is one the server does not know |
| `conforming` | full, `set` or `invalid` | boolean | Whether the stored seed and parameters would pass the admission rules below today |

| `state` | Meaning |
|---------|---------|
| `hidden` | You may not read the entry. Nothing else is reported - `{"state": "hidden"}` - not even `writable` |
| `unsupported` | Entry type `encrypted_file` or `certificate` |
| `set` | A code can be computed. `has_otp` is `true` in exactly this state |
| `invalid` | A seed is stored but produces no code. The stored parameters are echoed as they are (for example `digits` `12` or `period` `300`) so that a repair UI can show them |
| `none` | No seed |

The states are listed in order of precedence: an entry you may not read is `hidden` whatever else is true. Treat a `state` you do not recognise as `hidden` - show no code and offer no editor.

```json
{
    "state": "set",
    "writable": true,
    "digits": 6,
    "period": 30,
    "algorithm": "SHA1",
    "conforming": true
}
```

### The `totp` key in requests

| Member | Type | Description |
|--------|------|-------------|
| `secret` | string | The seed, Base32 (RFC 4648). Write-only: never returned by any route. Required on `POST`; on `PATCH` an absent `secret` keeps the stored seed (see the [merge rule](#one-time-code-totp)) |
| `algorithm` | string | `SHA1`, `SHA256` or `SHA512`, case-insensitive. Default on `POST`: `SHA1`. An empty string is refused (`4002`), not read as `SHA1` |
| `digits` | integer | `6` to `8`. Default on `POST`: `6` |
| `period` | integer | `15` to `120` seconds. Default on `POST`: `30` |

Only these four members exist. `{}`, any other member, or a member of the wrong JSON type answers `400` / `4005`; so does an object without `secret` on `POST`, or on `PATCH` for an entry that has no seed. `null` removes the code on `PATCH` and does nothing on `POST`. The four forms of the key and the merge rule are under [Update Entry](#one-time-code-totp).

**Admission.** The seed is normalised first - letters are upper-cased, whitespace is dropped anywhere, `=` padding is dropped from the end - and must then be 16 to 128 Base32 characters (`A` to `Z`, `2` to `7`). Any other character is refused; nothing is silently dropped, because a swallowed typo would store a seed no authenticator app shares. The server stores the normalised form. After the sent and the stored values are merged, the server computes a code once; if that fails, the seed is refused as well. A refused write changes nothing, so an accepted write always leaves the entry with `has_otp: true` and `totp.state` `set`. On `PATCH`, only the members that arrive are validated - a stored seed is never re-judged by a parameter change. The first failing member, in the order `secret`, `algorithm`, `digits`, `period`, names the sub-code.

**Entry types.** `password`, `credit_card`, `license`, `banking` and `custom` can carry a one-time code written over REST - the types whose Windows editor has the one-time-code fields. Any other type answers `400` / `4006`; `encrypted_file` and `certificate` answer `501` for a refused TOTP write; this does not restrict their supported entry and content operations. The one exception is `null` on an entry that has no seed: there is nothing to remove, so it does nothing whatever the type; `null` over a stored seed is judged by the type like an object. The check uses the type the entry has **after** the request: the `type` of a `POST` body, or a `type` change sent in the same `PATCH`. An entry of another type that already has a seed - an `rdp` entry, for example - keeps showing it (`has_otp`, `totp` and `/otp` are unchanged), but its seed cannot be changed or removed over REST.

**Links.** A link may carry a one-time code. The write goes to the link's **own** settings - the ones `/otp` computes the link's code from - and the entry it points to is weighed as on every other write of a link. The `409` that guards a link's `custom_fields` and type sub-object does not apply to `totp`. A link made by [Create Entry](#create-entry) without a `totp` object starts with a copy of the settings of the entry it points to where [Link Targets](#link-targets) says so; they are the link's own as well.

**Permissions and tokens.** A `totp` write needs the rights of any other entry write - create permission on the folder for `POST`, update permission on the entry for `PATCH` - and, on `PATCH`, read permission on the entry as well, which every `PATCH` of an entry needs from Server 20.0.0 on; with a `totp` key in the body its absence answers `403` / `4033`: a caller who may update but not read an entry cannot destroy a seed they cannot see. An entry that is sealed for you answers a plain `403`. Long-lived API tokens write seeds exactly like a session; they still cannot read one, because no route returns a seed, and they still cannot read codes.

**Second password.** On `PATCH`, a protected entry needs the correct `X-Second-Password` (`403` / `4031`) before the `totp` object is looked at; only read permission comes earlier (see [Order of checks](#order-of-checks)); the seed itself is not encrypted with the second password. On `POST`, `totp` needs no `X-Second-Password`; `X-New-Second-Password` keeps its own rule (the `second_pass` permission).

**Audit and alerts.** A one-time-code write is recorded as an entry **modification** - a creation or an update - never as an entry access, and the alerts that fire are the ones for a password added or modified, never "password accessed". The audit message names the operation: on `PATCH`, that the entry's one-time code has been set, replaced, had its parameters changed, or been removed; on `POST`, that a new entry with a one-time code has been added -- also where a new link took the one-time code of the entry it points to, a copy that is not recorded as an access to that entry and needs no `X-PD-Reason`. A refused write is recorded as a failed modification. No audit entry, server-log line, alert or error message ever contains the submitted seed.

### Order of checks

`PATCH /v2.0/databases/{db}/entries/{id}` with a `totp` key:

1. `404` when the database or entry does not exist, the id is a folder, or the entry is in the recycle bin; `403` without use permission
2. `403` without update permission
3. `400` when the body is not a JSON object
4. `403` / `4033` without read permission on the entry (*Server 20.0.0 and later*; a body without a `totp` key gets a plain `403` here)
5. `403` / `4035` when another user's app holds the entry locked for editing (*Server 20.0.0 and later*)
6. `403` / `4031` for a wrong or missing `X-Second-Password` on a protected entry; then a plain `403` for an `encrypted_file` or `certificate` entry with legacy second-password protection that REST cannot verify
7. `400` / `4007` when the body carries `image_custom`, `image_index` or `image_name` and they do not name a usable icon (see [Assigning an Icon](#assigning-an-icon)); a body without these keys is not checked
8. `403` when `X-New-Second-Password` is sent without the `second_pass` permission
9. Without a `totp` key nothing below applies
10. `400` / `4005` when `totp` is not `null` or an object of the four members
11. `403` when the entry is sealed for you
12. `400` / `4006` or `501` for the entry's type (after a `type` change in the same body)
13. `400` / `4005` for an object without `secret` on an entry that has no seed
14. `400` / `4001` to `4004` from the admission rules and the code computation
15. (*Server 20.0.0 and later*) `403` when the entry is sealed for you and the body sends `custom_fields` for an entry that keeps a type other than `password`, `custom` and `encrypted_file` and is no link (see [Writing Custom Fields](#writing-custom-fields)); then `400` for an `is_link` or a `type` of the wrong JSON type and `409` for `custom_fields` or a type sub-object on a link; (*Server 20.0.0 and later*) `400` for `custom_fields` on a type that does not take them, which comes after that `409`; (*Server 20.0.0 and later*) then `400` for a change into `encrypted_file` of an entry that holds values (see [Type](#type-type)); then, in the order of the body's members, `400` for a value of the wrong JSON type, (*Server 20.0.0 and later*) for `custom_fields` that [Writing Custom Fields](#writing-custom-fields) refuses and for a value a field does not take: a type sub-object that is not a JSON object, a number that is not a whole number, a `purchase_date` or `birth_date` that is not an ISO 8601 date, or an `importance` other than `low`, `normal` and `high`. The body is applied to a copy of the entry to decide this, so the entry itself is untouched when it answers
16. (*Server 20.0.0 and later*) `400` when this body makes the entry a link, or changes the `linked_item` of a link, to an entry in the recycle bin, with the message for an entry that does not exist; then `403` when the entry is, or by this body becomes, a link to an entry you may not read or use, that is sealed for you, that is a folder or that is in the recycle bin; `400` when the entry is, or by this body becomes, a link to itself or a link to another link; (*Server 20.0.0 and later*) then `400` when this body makes the entry a link, or changes the `linked_item` of a link, and `linked_item` is empty or names no entry of the database; then `400` when the entry is, or by this body becomes, a link although another link already points at it
17. Only now is anything written, as one: `X-New-Second-Password` is applied, the previous version goes to the history where the database keeps one, the body is applied, `updated_at` is bumped, and the write is audited

Up to and including step 16 nothing has been written. After any of those refusals the entry has all the fields it had before, its previous icon, its previous one-time-code settings, its previous author, no new history item and none evicted, and its previous second password.

The `400`s of step 16 for a link to itself, a link to another link and a link that another link points at are judged on the entry the body would produce, not on what the body asks for, so a `PATCH` that says nothing about the link is judged on the link the entry already has - a request that only renames an existing link can answer `400` because of the link's shape. To mend such an entry, send `is_link: false`, or a `linked_item` that points at an entry which is not itself a link, in the same `PATCH`. The `400` for an entry that does not exist is asked only when the body makes the entry a link or changes the `linked_item` of a link: a link whose entry was deleted for good after the link was made can still be renamed, and a `PATCH` that sends back the `is_link` and `linked_item` it read is not refused for it. The same holds for the `400` for an entry in the recycle bin: a `PATCH` of a link whose entry went to the recycle bin after the link was made, and that leaves the link as it is, gets the `403` of step 16.

`POST /v2.0/databases/{db}/entries` with a `totp` key: the parent folder and create permission (`404`, `403`), then the body (`400`), then the `image_*` keys (`400` / `4007`), then `X-New-Second-Password`, then `totp` in the same order - `4005` for the shape, `4006` / `501` for the type, `4005` for an object without `secret` (required here), `4001` to `4004`. There is no read or seal check on `POST`, because there is nothing to hide yet. `is_link` and `linked_item` in the body are weighed exactly as on `PATCH`: (*Server 20.0.0 and later*) `400` for a `linked_item` that names an entry in the recycle bin, then `403` for a target you may not read or use, then `400` for a link to itself or to another link, and (*Server 20.0.0 and later*) `400` for a `linked_item` that is missing, empty or names no entry of the database. The new entry is built apart from the database and is added to it only after every check has passed, so a refused `POST` creates nothing. A new link that takes a copy of the one-time code of the entry it points to (see [Link Targets](#link-targets)) takes it only then, so a refused `POST` copies nothing either.

### Sub-codes

| Status | `error.code` | Constant | Meaning |
|:------:|:------------:|----------|---------|
| `400` | `4001` | `PD_ERRCODE_TOTP_SECRET` | `secret` is not strict Base32 of 16 to 128 characters after normalisation, or yields no code |
| `400` | `4002` | `PD_ERRCODE_TOTP_ALGORITHM` | `algorithm` is not `SHA1`, `SHA256` or `SHA512` |
| `400` | `4003` | `PD_ERRCODE_TOTP_DIGITS` | `digits` outside `6` to `8` |
| `400` | `4004` | `PD_ERRCODE_TOTP_PERIOD` | `period` outside `15` to `120` |
| `400` | `4005` | `PD_ERRCODE_TOTP_SHAPE` | Wrong shape: `{}`, a member other than the four, a wrong JSON type, or no `secret` where one is required |
| `400` | `4006` | `PD_ERRCODE_TOTP_ENTRY_TYPE` | The entry's type cannot carry a one-time code written over REST |
| `403` | `403` | - | No update or create permission, or the entry is sealed for you |
| `403` | `4031` | `PD_ERRCODE_INVALID_SECOND_PASS` | Wrong or missing second password (`PATCH`) |
| `403` | `4033` | `PD_ERRCODE_TOTP_READ_REQUIRED` | No read permission on the entry (`PATCH`) |
| `501` | `501` | - | Entry type `encrypted_file` or `certificate` |

`4001` to `4006` are the first sub-codes of the `400` family. A client that recognised a bad request by `error.code == 400` must match the HTTP status instead, as the [error format](overview.md#error-format) has always asked.

!!! warning "Shared links pass the one-time code on"
    A seed stored through this API is visible on a shared link of that entry (see [Secrets](secrets.md)) unless the link was created with `include_totp` `false`. `include_totp` defaults to `true`. On the anonymous HTTPS shared-link page (`/shared/<open_uuid>`), anyone who opens the link sees the code that is current at the moment the page is opened, with a copy button, for as long as the link can be opened; the page does not refresh the code and never shows the seed. Over `pd-server`, the seed itself travels with the entry, so the recipient's client computes the codes. With `include_totp` `false`, neither happens. Servers before 20.0.0 accepted and echoed `include_totp` but neither kept it across a restart nor applied it: every shared link behaved as `true`.

!!! note "History and concurrent clients"
    - Where the database keeps entry history, every `totp` write - a removal included - first stores the previous version of the entry, seed included, in that history. Native clients with read permission receive the history with the entry.
    - `updated_at` is bumped by every accepted `totp` write, a parameter-only change included.
    - REST writes carry no lock and no `If-Match`. A native client that holds an older copy of the entry and saves it afterwards overwrites the seed written here, as it would any other field.

### Examples

=== "curl (change the parameters only)"

    ```bash
    curl -X PATCH "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/c3d4e5f6-a7b8-9012-cdef-123456789012" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "totp": {
                "digits": 8,
                "period": 60
            }
        }'
    ```

=== "curl (with second password)"

    ```bash
    curl -X PATCH "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/c3d4e5f6-a7b8-9012-cdef-123456789012" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -H "X-Second-Password: $(echo -n 'mySecretPass' | base64)" \
        -d '{
            "totp": {
                "secret": "GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ",
                "algorithm": "SHA256",
                "digits": 6,
                "period": 30
            }
        }'
    ```

---

## Assigning an Icon

*Server 20.0.0 and later.*

An entry or folder shows either one of the 135 standard icons or a [database icon](icons.md) - an image stored in the entry's own database. Three keys of the full representation decide which: `image_custom`, `image_index` and `image_name`. They are written through the same keys in [Create Entry](#create-entry), [Update Entry](#update-entry), [Create Folder](folders.md#create-folder) and [Update Folder](folders.md#update-folder); there is no separate route, and no right of its own is needed. Everything in this section applies to folders in the same way.

| Intent | Body | Result |
|--------|------|--------|
| A database icon | `{"image_custom": true, "image_name": "example.com"}` | The entry uses the icon of that name in its own database. Take the name from the [upload response](icons.md#upload-icon) or from [List Icons](icons.md#list-icons). It is matched case-insensitively and stored in the icon's own spelling. An `image_index` in the same body is ignored: for a database icon the server maintains that value for the desktop clients |
| A standard icon | `{"image_custom": false, "image_index": 12}` | The entry uses standard icon `12` (`0` to `134`), `icon` becomes `ico12.svg`, and `image_name` is cleared |
| The icon of the entry's type | `{"image_custom": false, "image_index": -1}` | `image_index` becomes the number of the type's standard icon (see below). `{"image_custom": false}` alone does the same on an entry that had a database icon |
| Leave the icon alone | none of the three keys | Nothing about the icon is checked, and nothing changes |

**What is checked.** Only a body that carries at least one of the three keys is checked. A key that is absent counts with its stored value - on `POST`, with `false`, `""` and `-1`. The request answers `400` with `error.code` `4007` (`PD_ERRCODE_ICON_ASSIGNMENT`) when the result would be one of these:

- `image_custom` `true`, and `image_name` is empty or names no icon that exists, with an image, in **this** database
- `image_custom` `false`, and the body carries a non-empty `image_name`
- `image_custom` `false`, and `image_index` is outside `-1` to `134`

A value of the wrong JSON type - a string for `image_index`, for example - is a plain `400`, as it always was.

**Echo rule.** A body that repeats what is stored - the same `image_custom`, the same `image_name` in any letter case and, for a standard icon, the same `image_index` - is never refused, even when the stored name points to an icon that no longer exists. A client that sends the three values back exactly as it read them is always safe.

**Nothing is written on a refusal.** After `400` / `4007` the entry has all the fields it had before, no new history item, its previous icon, and its previous second password - also when the same request carried `X-New-Second-Password` or a `totp` key. That holds for every refusal of a `PATCH`, not only this one; see [Order of checks](#order-of-checks). The check never answers `409`. Reload [List Icons](icons.md#list-icons) and let the user pick again.

**Reading it back.** After a database icon was assigned, the full representation reports `image_custom` `true` and `image_name` in the icon's spelling; every representation reports `database_icon` with the icon's `id`, `name` and `version`, and `icon` with the standard icon of the entry's type as the fallback. When that icon is later deleted -- Password Depot for Windows deletes icons through the [client channel](channel.md#push-changes) --, `database_icon` becomes `null` and `icon` keeps naming the fallback; the three stored values stay as they are until somebody assigns another icon. An item last saved by a client older than version 17 can report `image_custom` `true` with an empty `image_name`; the server then finds the icon by the stored position. In every case `database_icon` is the answer - do not resolve `image_name` or `image_index` yourself.

```json
{
    "type": "password",
    "id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
    "name": "Slack Workspace",
    "has_second_pass": false,
    "has_otp": false,
    "totp": {
        "state": "none"
    },
    "warning": null,
    "login": "admin@example.com",
    "url": "https://example.com",
    "icon": "ico0.svg",
    "database_icon": {
        "id": "3",
        "name": "example.com",
        "version": "9c1e5f2a-10f4-2b1"
    },
    "importance": "normal",
    "category": "",
    "tags": "",
    "updated_at": "2025-01-15T14:22:00.000Z",
    "expires_at": null
}
```

**Standard icon of a type.** `password` and `custom` `0`, `folder` `3`, `rdp` `123`, `teamviewer` `124`, `putty` `125`, `credit_card` `126`, `banking` `127`, `license` `128`, `identity` `129`, `certificate` `130`, `information` `131`, `encrypted_file` `132`, `document` `133`, `passkey` `134`.

**Older servers.** A server older than 20.0.0 stores whatever the three keys carry, checks nothing and resolves nothing. Detect the feature by the [`icons`](databases.md#icons-capability) object on the database, or by the `database_icon` key on any entry or folder.

**Windows clients.** Password Depot for Windows shows an icon uploaded through this API, and the entries that use it, with the other changes it receives for a database it has open.

### Examples

=== "curl (database icon)"

    ```bash
    curl -X PATCH "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/c3d4e5f6-a7b8-9012-cdef-123456789012" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "image_custom": true,
            "image_name": "example.com"
        }'
    ```

=== "curl (standard icon 12)"

    ```bash
    curl -X PATCH "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/c3d4e5f6-a7b8-9012-cdef-123456789012" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "image_custom": false,
            "image_index": 12
        }'
    ```

=== "curl (icon of the entry's type)"

    ```bash
    curl -X PATCH "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/c3d4e5f6-a7b8-9012-cdef-123456789012" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/json" \
        -d '{
            "image_custom": false,
            "image_index": -1
        }'
    ```

=== "PowerShell"

    ```powershell
    Set-PDEntryIcon -Session $session -DatabaseId $db -EntryId $entryId -Name "example.com"
    Set-PDEntryIcon -Session $session -DatabaseId $db -EntryId $entryId -StandardIndex 12
    Set-PDEntryIcon -Session $session -DatabaseId $db -EntryId $entryId -Reset
    ```

---

## Conditional Access Warning

*Server 20.0.0 and later.*

An entry can carry a warning that its users are to see before they use it - what the Windows client calls conditional access (entry dialog, tab **Conditional access**, **Show the warning message on access**). Depending on its level, the Windows client shows the warning as a notification or lets the user continue only after confirming it. Every entry representation reports it in the read-only `warning` key, so that a REST client can show the same warning at the same points. It is set in the Windows client only; there is no route that writes it, and the server does not enforce it.

### The `warning` object

`warning` is part of every entry representation, compact and full, directly after `totp`, and is not on folders. It is `null` when the entry has no warning, and otherwise an object:

| Field | Type | Description |
|-------|------|-------------|
| `message` | string | The warning text, as entered in the Windows client. Plain text: it can contain line breaks (CR LF) between its lines. Render it as text, with its line breaks - never as HTML or Markdown |
| `level` | string | `info`, `confirm` or `verify` - how the warning is shown, see the table below |
| `verify_text` | string | The label of the checkbox the user must tick for `verify`; `""` means the client's own label, such as "I agree". Always a string, and `""` unless `level` is `verify` |

| `level` | What the client shows |
|---------|-----------------------|
| `info` | The message, without blocking: the user continues without answering it. The Windows client shows it as a notification |
| `confirm` | The message with **OK** and **Cancel**. Continue only on **OK** |
| `verify` | The message with **OK**, **Cancel** and a checkbox labelled `verify_text` - or the client's own "I agree" when `verify_text` is `""`. **OK** is enabled only while the box is ticked. Continue only on **OK** |

Treat a `level` you do not recognise as `verify`.

```json
{
    "message": "This account belongs to the payroll system.\r\nEvery sign-in is logged and reviewed.",
    "level": "verify",
    "verify_text": "I am authorised to use this account"
}
```

**Who receives it.** Every caller who receives the entry receives its warning. Unlike the contents of `totp`, it is never withheld from a row that a listing returns: an entry the caller may only use and a second-password-protected entry both carry it, and no `X-Second-Password` is needed for that. [Get Entry](#get-entry) keeps its own rules, so for such an entry the listing row - [List Children](folders.md#list-children-navigation), for example - is where a client finds the warning.

**Links.** For a link, `warning` is the link's **own** warning - the one the Windows client shows for that link - not the warning of the entry it points to.

**Folders** do not carry the key.

**Read-only.** The server ignores `warning` in [Create Entry](#create-entry) and [Update Entry](#update-entry) bodies, as it ignores every request key it does not know. A `PATCH` never changes the warning, and an entry created over REST has `null`.

**Not enforced by the server.** The server returns the entry, its [one-time code](#get-one-time-code) and its [document or certificate content](#get-document-content) whether or not the warning was shown. Showing the warning, and stopping when the user cancels, is up to the client - as it is in the Windows client.

### When to show it

Show the warning before each of these actions, and do not perform the action when the user cancels:

- opening the entry, which is the full [Get Entry](#get-entry) request
- reading its [one-time code](#get-one-time-code) (`/otp`)
- downloading its [document or certificate content](#get-document-content) (`/content`)
- opening its URL
- filling a form or signing in with it

Take the warning from the entry's row: the compact representation carries it before the entry is fetched. Do not show it before listing, searching, moving, deleting or restoring an entry. Showing it once each time the user opens the entry is sufficient, so the actions taken from an opened entry need not ask again; the Windows client asks at each access.

**Older servers.** A server older than 20.0.0 omits the key: show nothing. `null` and a missing key mean the same to a client - there is no warning to show - so there is no capability marker, and none is needed.

---

## Document and Certificate Content {#document-content}

These endpoints transfer raw binary data, not JSON. They support `document` entries and, from Server 20.0.0, the public and private files of `certificate` entries. An `encrypted_file` entry contains file references and has no content BLOB; `/content` answers `400` for that type and for other entry types without binary content.

For a certificate, `?part=public` selects the public file and `?part=private` selects the private file. Omitting `part` selects the public file. Any other nonempty certificate value answers `400`; a nonempty `part` on a document also answers `400`.

A download requires read permission; an upload requires update permission. Database policies, seals, second passwords and recycle-bin restrictions continue to apply. A download through a link also checks the target's permissions, seal and second password. Uploading through a link answers `409` and leaves its content unchanged. An upload also answers `403` / `4035` when another user's app holds the entry locked for editing; nothing is written. An entry open for editing in the Windows client is not locked and does not block an upload.

### Get Document or Certificate Content {#get-document-content}

```
GET /v2.0/databases/{db}/entries/{id}/content
```

Downloads a document or the selected certificate file. A certificate download without `part` requests its public file.

#### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `db` | string (UUID) | Yes | Database ID |
| `id` | string (UUID) | Yes | Entry unique identifier |

#### Response

`200 OK`

For a certificate, append `?part=public` or `?part=private` to the URL. Send `X-Second-Password` (Base64-encoded) when the entry is protected by a second password.

The response body contains the raw stored bytes. `Content-Type` is derived from the filename extension; `Content-Disposition` carries that filename. The name comes from `document.name`, `certificate.public_key.name` or `certificate.private_key.name`, according to the requested content.

| Response Header | Description |
|-----------------|-------------|
| `Content-Type` | MIME type derived from the selected file's extension (e.g., `application/pdf` for `report.pdf`) |
| `Content-Disposition` | `attachment; filename="<filename>"` for the selected content |
| `Content-Length` | Size of the content in bytes |

The same mapping gives `document.type` and the `type` of `certificate.public_key` and `certificate.private_key`. The extension is matched case-insensitively, and a name without a known extension gives `application/octet-stream`. For the files a certificate entry usually holds:

| Extension | `Content-Type` |
|-----------|----------------|
| `.pem`, `.key` | `application/x-pem-file` |
| `.cer`, `.crt` | `application/x-x509-ca-cert` |
| `.pfx`, `.p12` | `application/x-pkcs12` |

The type follows the name only, not the content: a DER-encoded key stored as `private.key` is also labelled `application/x-pem-file`. Read the bytes to tell the encodings apart.

#### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | Entry has no supported binary content (including `encrypted_file`), the certificate `part` is invalid, or a document request includes a nonempty `part` |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Insufficient permissions, a seal/policy restriction, or a missing/incorrect current second password (`error.code` `4031`), or legacy second-password protection unavailable through REST (`error.code` `403`), or (*Server 20.0.0 and later*) an [entry of a converted database](#second-password-protection) that the server does not open here (`error.code` `4030`) |
| `429 Too Many Requests` | *Server 20.0.0 and later.* Too many wrong second passwords for an [entry of a converted database](#second-password-protection) in a short time; `Retry-After` gives the seconds to wait |
| `404 Not Found` | Database/entry not found or recycled, or the requested document/certificate part has no stored content |
| `503 Service Unavailable` | *Server 20.0.0 and later.* The database is not available at the moment (see [Databases Not Available at the Moment](databases.md#databases-not-available-at-the-moment)). Try again later |

#### Example

=== "curl"

    ```bash
    curl -X GET "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/e1a2b3c4-d5e6-7890-abcd-ef1234567890/content" \
        -H "Authorization: Bearer <token>" \
        -o downloaded_file.pdf
    ```

---

### Upload Document or Certificate Content {#upload-document-content}

```
PUT /v2.0/databases/{db}/entries/{id}/content
```

Uploads or replaces a document or the selected certificate file. Each call replaces that content in full. For a certificate, `?part=public` (the default) and `?part=private` select independent files.

#### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `db` | string (UUID) | Yes | Database ID |
| `id` | string (UUID) | Yes | Entry unique identifier |

#### Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `Content-Type` | No | Not stored as the file type. The response MIME type comes from the filename extension, so send the name |
| `Content-Disposition` | No | Sets the document filename or the selected certificate file's name. Accepts `filename="<ASCII filename>"` and, from Server 20.0.0, `filename*=UTF-8''<percent-encoded UTF-8 filename>`; a valid `filename*` takes precedence |
| `X-Second-Password` | When protected | Base64-encoded second password for the entry |
| `Content-Length` | Yes | Size of the body in bytes. A request that carries a `Transfer-Encoding` header, with or without a `Content-Length`, is refused with `411 Length Required` before the body is read (*Server 20.0.0 and later*) |

From Server 20.0.0, use `filename*` for Unicode filenames, with an optional ASCII fallback, for example:

```http
Content-Disposition: attachment; filename="cafe.pdf"; filename*=UTF-8''caf%C3%A9.pdf
```

A valid UTF-8 `filename*` takes precedence over `filename`; otherwise the server uses `filename` when available. The resulting filename is sanitized before storage. This applies to both document and certificate uploads.

#### Request Body

Raw binary content of the file. Maximum size: **64 MiB per upload**. A certificate upload replaces only the selected part; the public and private files have independent limits. An explicit `Content-Length: 0` uploads empty content.

*Server 20.0.0 and later:* a database takes new content until its size reaches 4 GiB, its documents included; deleted content counts until the database has been cleaned up. The server also keeps 1 GiB free on the disk that holds its databases. An upload that would take a database past that size, or the disk below that free space, is refused with `400`; the message names which. Nothing is written and the entry keeps its content. An empty upload is not refused.

*Server 20.0.0 and later:* each upload is also judged by the database's size limit per file, the policy **Maximum size of an attachment**, which [Get Database](databases.md#attachment-size-limit) names in `attachment_max_size`. The size judged is the length of the body, which is what the server stores. A body of more bytes than the limit answers `413` with `error.code` `413` and a message that names the limit, for example "The file is larger than the maximum size of an attachment in this database (64 KB). The content was not saved."; a body of exactly the limit is taken. Where the server cannot read the database's limit at the moment, the upload answers `503`. In both cases nothing is written and the entry keeps its content; an empty upload is not refused. The server reads the whole body before it answers, so check the file's size before you send it.

For a new certificate part, omitting the filename uses `public.crt` or `private.key`; replacing a part without a filename keeps its existing name. An uploaded empty file with a name has a descriptor with `size: 0`, whereas an absent certificate part is `null`.

The body must state its size in a `Content-Length` header. The server refuses a request that carries a `Transfer-Encoding` header, whether or not it also sends a `Content-Length`, with `411 Length Required`, while the request headers are being read - the body is never read and the connection is closed. `curl -T file`, `curl --data-binary @file` and `Invoke-WebRequest -InFile` send a length and are unaffected; `curl -T -` (stdin) and .NET `StreamContent` over a non-seekable stream do not. See the overview's [HTTP status codes](overview.md#http-status-codes) for the full rule and the client-side workarounds.

#### Response

`200 OK`

Returns the compact representation of the entry. The `document` or `certificate` sub-object is present only in the full representation; use `GET /entries/{id}` to retrieve the current content descriptors and certificate metadata.

```json
{
    "type": "document",
    "id": "e1a2b3c4-d5e6-7890-abcd-ef1234567890",
    "name": "Q4 Report",
    "has_second_pass": false,
    "has_otp": false,
    "totp": {
        "state": "none"
    },
    "warning": null,
    "icon": "ico133.svg",
    "database_icon": null,
    "importance": "normal",
    "category": "",
    "tags": "reports",
    "updated_at": "2025-03-10T12:00:00.000Z",
    "expires_at": null
}
```

#### Error Responses

| Status | Description |
|--------|-------------|
| `400 Bad Request` | Entry has no supported binary content (including `encrypted_file`), the certificate `part` is invalid, or a document request includes a nonempty `part`; *Server 20.0.0 and later:* also when the content cannot be stored, with a message that names why, among them a database at its size limit for documents and a server disk that is nearly full; nothing is written |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Insufficient permissions, a seal/policy restriction, or a missing/incorrect current second password (`error.code` `4031`), or legacy second-password protection unavailable through REST (`error.code` `403`), or the entry is locked for editing by another user's app (`error.code` `4035`, *Server 20.0.0 and later*), or the entry is protected by a second password (`error.code` `4030`, *Server 20.0.0 and later*, see [Second Password Protection](#second-password-protection)); nothing is written |
| `404 Not Found` | Database or entry not found, or the entry is in the recycle bin |
| `409 Conflict` | Upload attempted through a link |
| `411 Length Required` | The request carries a `Transfer-Encoding` header, whether or not it also sends a `Content-Length`. Refused before the body is read and before authentication; the connection is closed. A request that carries both headers answers `411`, not the `413` below (*Server 20.0.0 and later*) |
| `413 Payload Too Large` | `Content-Length` exceeds 64 MB. The request is refused before the body is read. *Server 20.0.0 and later:* also a body larger than the database's size limit per file (`attachment_max_size`), answered once the body is read as a regular JSON error with `error.code` `413` and a message that names the limit; nothing is written |
| `503 Service Unavailable` | *Server 20.0.0 and later.* The database is not available at the moment (see [Databases Not Available at the Moment](databases.md#databases-not-available-at-the-moment)), the server cannot read the database's size limit per file at the moment, or the content could not be written to the database; nothing is written. Try again later |

#### Example

=== "curl"

    ```bash
    curl -X PUT "https://<server>:8714/v2.0/databases/a1b2c3d4-e5f6-7890-abcd-ef1234567890/entries/e1a2b3c4-d5e6-7890-abcd-ef1234567890/content" \
        -H "Authorization: Bearer <token>" \
        -H "Content-Type: application/pdf" \
        -H "Content-Disposition: attachment; filename=\"q4_report.pdf\"" \
        --data-binary @q4_report.pdf
    ```

=== "Python"

    ```python
    with open("q4_report.pdf", "rb") as f:
        response = requests.put(
            f"{BASE}/databases/{db_id}/entries/{entry_id}/content",
            headers={
                "Authorization": f"Bearer {token}",
                "Content-Type": "application/pdf",
                "Content-Disposition": 'attachment; filename="q4_report.pdf"',
            },
            data=f,
            verify=False,
        )
    ```
