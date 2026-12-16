# Changelog

All notable changes to the Password Depot REST API v2.0 are documented in this file.

The API version remains **v2.0**. Changes are listed by the Password Depot Enterprise Server release that introduced them, newest first. The API does not report the server version. Where a client needs to know whether a feature is available, test for the feature itself (for example, whether entry payloads carry `has_otp`) rather than for a version number.

---

## Server 20.0.0 (In Development)

!!! warning "In Development"
    Server 20.0.0 is under active development. Everything listed in this section is subject to change before the final release.

Server 20.0.0 keeps the v2.0 routes and fields listed under Server 19.x and makes the changes below. Entries marked **(Behavior Change)** can change the answer an existing client receives.

**At a glance -- changes that can affect an existing client:**

- the REST API accepts TLS 1.3 only; an admin-scope sign-in, the built-in administrator's sign-in with any scope and the `POST` endpoints of the key stores answer `403` over a connection without a post-quantum key exchange, unless the client connects through a loopback address (`localhost`, `127.0.0.1` or `::1`) on the server computer itself (see **TLS 1.3 Only, and Administration Over a Post-Quantum Key Exchange** below)
- REST API v1.0 is no longer served: `/v1.0/...` answers `410 Gone`
- `PUT .../entries/{id}/content` answers `400` where the database has reached its size limit for documents or the server's disk is nearly full
- `PUT .../entries/{id}/content` answers `413` for a file larger than the database's size limit per file, the policy **Maximum size of an attachment**, which the new `attachment_max_size` of `GET /databases/{id}` and `GET /admin/databases/{id}` names; nothing is written
- where a database asks for the user's reason -- the server's policies **Ask for a reason before revealing a secret value** and **Ask for a reason before deleting**, or the database's own setting to ask for a reason when deleting --, `GET .../entries/{id}`, `GET .../entries/{id}/otp`, `DELETE` of an entry or a folder, `DELETE .../recyclebin/{id}` and `DELETE .../recyclebin` answer `403` with `error.word` `reason required`, and nothing is read out or deleted, unless the request carries the user's reason in the new header `X-PD-Reason`; on those routes an `X-PD-Reason` that holds no reason answers `400`; the new `audit` of `GET /databases/{id}` and `GET /admin/databases/{id}` says which reasons a database asks for, and where the server cannot read the settings, it asks for all of them
- a permanent delete can answer `409` while a backup is copying the database; the message says why, and nothing is deleted
- REST clients declare their platform through `X-PD-Client` or login/WebAuthn-begin JSON; the server's **Allowed client platforms** policy applies at login, on OIDC discovery and on token requests, with `403` / `4036` when Android is not allowed; a client that declares no platform, including a long-lived API token sent without `X-PD-Client`, is checked as `web`
- request bodies must be valid JSON; send `{}` when a request has no body fields
- every request body must carry a `Content-Length`: a body sent with `Transfer-Encoding: chunked` answers `411 Length Required`
- a `type` change in `PATCH .../entries/{id}` keeps the old type's values that the documentation of Update Entry lists and the entry's own custom fields as custom fields of the entry, in every direction, and starts the new type's own values empty (between `password` and `custom` the custom fields stay); a change into `encrypted_file` answers `400` while the entry holds any value
- a `type` change of a `passkey` that holds its key, or of a `document` that holds a file, answers `400`, and nothing is changed; a software licence's protection mark is kept as a custom field `Protected`, and a value already kept as a custom field of the same name is not added again
- `POST .../entries`, and a `PATCH` that changes an entry's `type`, answer `400` with the new `error.code` `4009` for a type the database's **Allowed entry types** policy does not allow, and `503` while the server cannot read the database's policies; nothing is written
- an entry's type sub-object that is not a JSON object, and a number that must be a whole number but is not one, answer `400` naming the field; a member named `password` or `custom` is ignored
- `license.purchase_date` and `identity.birth_date` answer `400` for a value that is not an ISO 8601 date, and the stored date stays; `""` still clears it
- `credit_card.card` knows `other`; a write of `credit_card.card`, `putty.protocol` or `teamviewer.mode` answers `400` for a word it does not know, and `""` leaves the stored value as it is
- a link must point to an entry that exists: `POST .../entries` with `is_link: true`, and a `PATCH` that makes an entry a link or changes the `linked_item` of a link, answer `400` for a `linked_item` that is empty or names no entry of the database or an entry in the recycle bin
- a group name with one of the characters `\` `/` `:` `*` `?` `"` `<` `>` `|` answers `400` on `POST` and `PATCH /admin/groups`
- `PATCH /admin/groups/{id}` answers `409` for a `name` that another group already has, as `POST /admin/groups` does, and changes nothing
- the name of a `password_depot` account with one of those characters answers `400` on `POST` and `PATCH /admin/users`
- a `member_of` that adds a group that does not exist answers `404` on `POST` and `PATCH` of `/admin/users` and `/admin/groups`, and a group's `member_of` that would make the group a member of itself, directly or through other groups, answers `400`; deleting a group removes its ID from the `member_of` of every user and group
- `importance` strings map to the levels the desktop and mobile clients show; any other string answers `400` on entries and folders, and `""` leaves the stored level
- a password change ends the account's REST sessions; `POST /me/password` ends all of them but the calling one
- `POST /admin/users/{id}/password` answers `403` for the caller's own account and changes nothing; an administrator changes their own password with `POST /me/password`, which asks for the current password
- the server's account password policies decide which new password `POST /me/password`, `POST /admin/users/{id}/password` and `POST /admin/users` accept, in place of the master-password rules of the client security policies: a refused one answers `400` naming the rules it breaks; a password older than the policies' maximum age reads as `must_change_pass: true` in `GET /me`
- `POST /auth/login` can trust a device: `trust_device: true` with a verified `tfacode` returns a `tfatoken`, which later logins send instead of `tfacode`; `459` and `460` carry `error.trust_device_possible`
- whether a second factor is asked, which one, and the trusted-device period follow the server's policies, which replace the server's two-factor settings; a login that requires a second factor for which the policies allow no method answers `401`
- client platforms, the lock-out after failed sign-ins (super-administrators included, the built-in administrator excepted) and a second sign-in of the same user follow the server's policies
- the server's **Allowed network addresses** policy applies to every sign-in and again to every authenticated request, long-lived API tokens included; an account's IP restriction from an earlier server version is the user's own value of that policy; a sign-in from an address the policy does not allow gets the `401` the same request gets for an account the server does not know (counted towards `429`), a later request `401` "Access token is invalid or expired."
- a sign-in of a disabled account (super-administrators as described below), and a `standard` or `sspi` sign-in to a super-administrator account from an address in the super-administrator cooldown, get the `401` the same request gets for an account the server does not know, whatever the password; the failed sign-in that locks an account is answered as every other failed one; no sub-code tells these refusals apart
- the server's **Minimum client version** policy compares the version a client declares in `X-PD-Client` or the login body, at login and on every request of a session, for every platform but `web`: a client below it, or one that declares no version where a minimum is set, gets `403` / `4037`; long-lived API tokens are not checked
- a `standard` sign-in of the built-in administrator whose password, set with the server's key tool, does not meet the server's account password policies answers `403` / `4038`, not counted towards `429`; a password that meets them is accepted and not checked again
- the server's **Allow API tokens** and **API tokens: maximum lifetime** policies are checked on every use of a long-lived API token: a token they end gets `401` like a revoked one, and a new token's expiry is cut to the maximum lifetime
- REST sessions end after the inactivity period of the server's **Disconnect after inactivity** policy, 60 minutes by default, instead of a fixed 10 minutes
- `two_factor_mode` reads and writes the user's own second-factor policy entries; a write that carries it can answer `403` or `409`
- `auth_modes` answers the sign-in methods the server's policies allow the user; a write sets the account type and the user's own **Allowed sign-in methods** entry and can answer `403` or `409`; the new read-only `account_type` names the account type
- the key stores' status, the confirmation and the re-issue of a recovery code, and the change and reset of the super administrator password are available in the admin scope under `/admin/key-stores`; long-lived API tokens read the status only
- the server's, a group's and a user's policies can be read and changed in the admin scope: `GET` and `PATCH` on `/admin/server/policy`, `/admin/groups/{id}/policy` and `/admin/users/{id}/policy` with `ETag` / `If-Match` and the new statuses `412`, `428` and `503`, `GET /admin/policy-registry` and `GET /admin/policy-conflicts`; an error the policies decide carries the policy reply as `error.policy`; a change can be previewed with `POST` on `/admin/server/policy/preview`, `/admin/groups/{id}/policy/preview` and `/admin/users/{id}/policy/preview`, which changes nothing and is recorded in the audit trail only where it counts users the caller may not read
- a successful client-scope sign-in (`POST /auth/login`, `POST /auth/webauthn/complete`) also carries `policy`, the signed-in user's client policy bundle, after its other members; `GET /me/policy` returns the user's bundle in every session
- a Negotiate sign-in's `200` can carry the server's final SPNEGO token in `WWW-Authenticate: Negotiate <token>`, for clients that authenticate the server (mutual authentication); a client that does not need it ignores the header
- `open_uuid` and `approve_uuid` are optional in the secret representation
- `include_totp: false` on a shared secret is applied: the recipient no longer gets the entry's one-time code
- deleted entries and folders answer `404`
- ids of entries and folders are in lower case, also those of items from an earlier server, though an item another client created can carry that client's letter case: compare ids without regard to letter case
- `DELETE` on an entry or folder moves the item to the database's recycle bin by default; ask for `?mode=permanent` to destroy it, and expect the new `403` / `4035` for an item another user's app has locked for editing
- new recycle-bin routes under `/databases/{db}/recyclebin` and a `recycle_bin` object on every database; a shared link of an entry in the recycle bin answers as a link that does not exist until the entry is restored
- writing a link's fields answers `409`
- `DELETE /admin/users/{id}` answers `409` where the user is the only owner of a database other than the user's own private database; that private database, where it is not deleted with the account, stays without an owner for a server administrator to take over
- on a server set to create private databases for new users or group databases for new groups, `POST /admin/users` and `POST /admin/groups` create the new user's or group's database, as the Server Manager does; a `POST /admin/databases` with the same name afterwards answers `409`
- `super_admin` in `roles` is not applied
- a database's `name` ends in `.pdepot`: `.pswe` or `.pswd` at the end of a name sent is replaced with `.pdepot`, any other name without it gets `.pdepot` appended, and an upgraded server lists its `.pswe` and `.pswd` databases with `.pdepot` in their place where no other database already has that name
- stricter passkey verification
- encrypted-file and certificate entries are exposed in entry CRUD, children, search and the recycle bin; certificate public/private files use the existing `/content` route
- a `/content` upload, for a document or a certificate file, answers `403` / `4035` while another user's app holds the entry locked for editing, and takes a UTF-8 file name in `filename*`
- new one-time-code endpoint and `has_otp` field; new sub-codes `4012` and `4013` (`401`) and `4032` (`403`)
- new sign-in sub-codes: `4015` (`401`) for an account signed in elsewhere whose second session the server's **Second sign-in of the same user** policy refuses, not counted towards `429`; `4017` for a sign-in method switched off on the server for every account, `401` from `POST /auth/login` and `400` from `POST /auth/webauthn/begin`
- one-time-code settings can be written: `totp` in `POST` and `PATCH` entry bodies, a `totp` object in every entry payload; new sub-codes `4001` to `4006` (`400`, the first of that family) and `4033` (`403`)
- database icons: new `/databases/{db}/icons` endpoints, an `icons` object on every database, a `database_icon` field on every entry and folder; new sub-codes `4007` and `4008` (`400`), `4034` (`403`), `4042` (`404`) and `4131` (`413`, the first of that family)
- `icon` follows `image_index` and is never `<name>.ico`; `image_custom`, `image_index` and `image_name` are validated when written (`400` / `4007`); documents show `ico133.svg`
- `/file/` serves the 135 standard icons only
- the search matches every word of `q`, in any order, and also an entry's additional URLs; every search result carries `path`, the folders it lies in, and every `password` and `custom` entry carries `urls` in the compact representation too
- a database's category list is readable at `GET /databases/{db}/categories`, and saving an entry or a folder with a `category` the list does not hold adds it there; the `category` is stored trimmed, a blank one means no category, and a name the list holds in another letter case takes the list's spelling
- a read-only `warning` on every entry: the conditional-access warning set in the Windows client, `null` when there is none, for clients to show before the entry is opened or used
- connections are reused between requests; an idle one is closed silently after 15 seconds, a `404` no longer closes the connection, and above 1024 connections a new one is refused at TCP level
- a request that sends `Content-Length` twice answers `400`, and a request whose headers stop arriving answers the new `408`
- a change to a database that accepts no changes at the moment answers `403`, and a request for the contents of a database that has not been converted to the new format answers `501`
- an account can hold several REST sessions at once, at most 32: each sign-in starts a session of its own, and `POST /auth/logout` ends the calling session alone
- the server's **Second sign-in of the same user** policy is applied once the second factor is verified: a sign-in answered `459` or `460`, or refused, ends none of the account's other sessions
- where the server's **Second sign-in of the same user** policy ends the other session (the default), a sign-in over the classic protocol (for example the Windows client) ends the account's REST sessions, with the exceptions named under **Second sign-in of the same user** below; their session tokens answer `401` (see **Several REST Sessions per Account** below)
- a sign-in with `"scope": "admin"` by an account that holds no server role answers `403` with every `auth` method
- entries protected by a second password are read-only: a change of such an entry, and `X-New-Second-Password` on `POST` or `PATCH` of an entry or a folder, answer `403` with the new `error.code` `4030`; reading them is unchanged
- Empty Recycle Bin destroys every item the caller may destroy in one change, or nothing, and leaves items protected by a second password in the bin
- a change the server could not write to the database answers `503`, and nothing is written
- an entry template's id answers `404` on every `/entries/{id}` route, and `PUT` on `/entries` and `/entries/{id}` answers `405`
- `POST /admin/databases` answers `201`, and a name that another database has answers `409` on create and on rename
- `HEAD` on `/file/<icon>` answers the headers of `GET` without the body; on the API routes it answers `405`
- in a client-scope session a database an administrator has disabled is left out of `GET /databases`, and every route under `/databases/{db_id}` answers `404` for it; the shared links of its entries answer as links that do not exist
- while the server converts a database's permissions -- after an upgrade from an earlier version, once for each database, and for a database added later from an earlier version's file --, or where it could not convert them, in a client-scope session `GET /databases` leaves that database out and its routes under `/databases/{db_id}` answer `503`: with the message "This database is not available at the moment. Try again later.", on the client channel with the word `not served`
- a database is listed and opens where a permission in force opens it for the user or for one of the user's groups; a user whose permissions give nothing inside a database finds it empty: its root lists no item, and a pull of the client channel delivers no folder and no entry
- the client channel's session answer carries `root_caps`, `true`, and the database's own record states in its `access.caps` whether the user may create at the top of the database
- `recipient_ids` and `approver_ids` of a shared secret are matched as whole user and group ids, groups within groups included; an id that names no user or group, and the author among the approvers, answer `400`, and the author never approves or rejects their own secret
- each approver a new shared secret names must be one of the approvers of its database -- its `db_supervisors` and, where `include_server_supervisors` is `true`, the server's policy setting `shared_secret.approvers` -- or the create answers `400`; an update checks the approvers it adds, and every one where it changes `database_id`
- a new shared secret that needs approval answers `400` where its approvers cannot give the approvals its `quorum_n` asks, at least one: each user `approver_ids` names approves once, and so does each member of a group it names, the author never
- `POST /secrets` and `POST /admin/secrets` answer `400` for an `expires_at` at or before the server's current time; nothing is created
- `PATCH` of a permission answers `404` for a `principal_id` that names no user or group, and a change of its `seal_status` needs the issuer, a manager of the database or seal permission on the items it names
- `deny` and `entry_deny` of a permission are always empty, and a request that names a right there answers `400`; so does a permission that names `print`, `export`, `save`, `auto_complete`, `addon_fill`, `addon_offer` or `sync`, which are set by policy
- the rights of a permission build on each other: a combination such as `update` without `read` answers `400`, and so does an entry-level element that would give less than one above it
- an `allow` list without `use` opens nothing: what the permission gave at the database level goes and its entry-level rights wait; a permission left with no rights is gone (`200`, then `404`), and creating one that gives nothing answers `400`
- a permission that administers the database is changed only by an owner of the database or a server administrator, a change that would leave the database without an owner answers `409`, and the policy on access given to oneself applies to managers and server administrators
- `db_admins` names users and groups, is changed only by a server administrator or by an owner of the database who holds the Database Administrator role, and an owner stays on it; `db_owners` names the owners
- the list of permissions is ordered by `id`, and a permission's `id` is not always a UUID
- a change of a permission or of `db_admins` that cannot be recorded in the audit trail answers `503`, and the permission or the list is not changed (see [Changing `db_admins`](api-reference/databases.md#changing-db_admins) for a request that also changes other members)
- the server removes a permission, or a part of one, one year after it ended, the parts that name an entry or folder deleted for good (emptied from the recycle bin), and the permissions of a user or group that was deleted: they are no longer listed or returned, and a permission whose every part was removed answers `404`
- `custom_fields` elements carry `id`, `type` and `secret`; a write matches each element to a field the entry has, by `id` first, and keeps that field's type; `custom_fields` on an entry other than `password` and `custom` answers `400` unless it changes nothing
- the full representation of an entry of every type but `encrypted_file` carries `custom_fields`: for the types other than `password` and `custom` the custom fields the entry holds besides its type's values, read-only there -- sent back as a `GET` returned it, the list is accepted and changes nothing
- an entry's `expires_at` names a calendar day and is answered as midnight UTC of that day, whatever the server's time zone; a write takes the date part as written, in its own offset
- the `value` of a custom field of the type `date`, `decimal` or `boolean` is answered in the form the database stores, still as a string: `"2029-12-31"`, `"0.50"`, `"true"` / `"false"` (earlier a day number, the server's decimal separator and `"1"` / `"0"`); a write still accepts the earlier forms
- `credit_card.valid_thru` is accepted only as `MM/YYYY`, a month from `01` to `12` and a year from `1950` to `2199`, or `""`; any other value answers `400`
- `PATCH` of an entry needs read permission as well as update permission
- `PATCH` and move of an entry or a folder answer `403` / `4035` while another user's app holds the item locked for editing
- a folder is deleted, or destroyed from the recycle bin, only when the caller may see and delete everything inside it (`403` otherwise), and Empty Recycle Bin leaves such a folder in the bin
- `client.protocol` in the login or WebAuthn-begin body declares the protocol of the new client channel, the apps' sync connection under `/databases/{db}/`: the sign-in's answer then carries `client_protocol` and the account's `id`, a value that is not an integer from 1 to 65535 answers `400`, and a number the server does not speak `403` / `4039`
- offline copies of server databases: the client channel's session answer carries `offline`, the new routes `POST /databases/{db}/lease` and `POST /audit/outbox` serve them, and a push of a copy an administrator revoked answers `403` `revoked` (see **Offline Copies of Server Databases** below)
- a mirror server now serves `POST /auth/logout` and the client channel's routes besides every `GET` and the sign-in, and still answers every other request that carries a bearer token `403`; it answers a long-lived API token, and a session token of the primary server, `401`, so a script that reads from a mirror sends its requests to the primary server; a primary server that hands over to its mirror, or has been replaced by another primary server, answers every request `403` with a text that says so

### Breaking Changes

#### REST API v1.0 Removed (Behavior Change)

Server 20.0.0 serves REST API v2.0 only. A `GET`, `POST`, `PUT`, `PATCH` or `DELETE` request to a `/v1.0/` path (the prefix is matched case-insensitively) answers HTTP `410 Gone` with the v2.0 error object. The `410` is returned before any authentication takes place, and it is the same whatever client platforms the server allows:

```json
{
  "error": {
    "code": 410,
    "message": "REST API v1.0 was removed in Password Depot Server 20.0.0. Use /v2.0/ instead."
  }
}
```

The nested `error` object is the only error shape the server produces; the flat v1.0 error body is gone. No route reads the v1.0 `access_token` / `client_id` request headers -- authenticate with `Authorization: Bearer <token>`.

Checks that run before routing still come first: an address under an IP lockout receives `429`, and `OPTIONS` preflight requests are answered with `204`. Paths containing `/file/`, `/temp/` or `/shared/` are not versioned and are routed before the version check, so they keep working and never answer `410`.

!!! warning "Behavior change for clients"
    Move every `/v1.0/` call to v2.0 before the server is upgraded. v2.0 is available from Server 19.1.0 (this documentation describes 19.2.0 and later), so the migration can be made and tested against a 19.2.x server first. See [New URL Structure](#new-url-structure) for the route mapping. Detect the removal by the HTTP status `410` (also carried in `error.code`), not by the message, which is localizable.

#### TLS 1.3 Only, and Administration Over a Post-Quantum Key Exchange (Behavior Change)

The REST API accepts TLS 1.3 only: a client that offers nothing newer than TLS 1.2 cannot connect. A sign-in with `"scope": "admin"` -- `POST /auth/login` with every `auth` method, and both passkey steps -- and `POST /admin/key-stores/recovery-code/confirm`, `POST /admin/key-stores/recovery-code` and `POST /admin/key-stores/super-admin-password` answer `403` with `error.code` `403` and "This connection is not protected against future quantum computers, so the server does not accept an administrator's sign-in, a recovery code or the super administrator password over it. Connect with a client that supports post-quantum TLS (X25519MLKEM768), without a TLS-inspecting proxy, or connect to localhost on the server computer itself." where the connection's key exchange is not a post-quantum hybrid group (such as X25519MLKEM768) and the client does not connect through a loopback address on the server computer itself. The answer comes before any credential is examined and before the body is read, and it does not count towards the IP lockout; on the key store endpoints it is recorded in the audit trail. The built-in administrator's sign-in with the `client` scope, or with no scope, answers the same `403` under the same condition once the credential is accepted and before a second factor is asked; it does not count towards the IP lockout and is recorded in the audit trail. Client-scope sign-ins of other accounts and every other request are not affected. Current browsers offer X25519MLKEM768; for scripts, use a TLS library that offers it (for example curl and other tools built with OpenSSL 3.5 or later), or run them on the server computer against `localhost`. See [TLS](api-reference/overview.md#tls).

#### Client Platform Restrictions (Behavior Change)

Maintained REST clients now declare their platform through `X-PD-Client` (for example `android; version=20.0.0; build=123`) or a JSON `client` object in `/auth/login` or `/auth/webauthn/begin`. Supported platform names are `web`, `android`, `ios`, `macos`, `linux`, `windows` and `windows-corp`; the server allows or refuses each platform on its own, by its **Allowed client platforms** policy (`session.platforms.allowed`, set in the Server Manager under *Policies*; see **Client Platforms, Account Lock-Out and a Second Sign-In Follow the Server's Policies** below). Leaving out `web` does not refuse identified native REST clients whose own platforms are allowed. The Web Client declares `web` in login/WebAuthn-begin bodies and relies on the stored identity thereafter, avoiding a new custom header that older servers' CORS rules would reject.

The platform is retained in new session tokens and checked on every authenticated request. Omitting the header cannot change that platform; a conflicting platform returns `400`, unless the stored platform is disabled and its policy refusal applies first. Long-lived API tokens carry no platform and use the declared header or the `web` fallback. Login requests with no declaration also keep that fallback. No platform is inferred from `User-Agent`.

An Android client the policy does not allow receives HTTP `403`, `error.code: 4036`, and `The Android client is disabled on this server.` Other platforms it does not allow receive a plain `403` with a platform-specific message. Where the value set for the user or for one of the user's groups leaves the platform out, the message is `The <platform> client is not allowed for your account. Please contact your administrator.` instead, with the same status and code. Servers before 20.0.0 answer `/v2.0/` requests with `501` instead while the Web Client is disabled, whichever client sends them. Malformed or conflicting identity declarations return `400`. CORS permits `X-PD-Client`. See [Client Identity and Supported Clients](api-reference/authentication.md#client-identity-and-supported-clients) for the complete client contract.

#### The REST Service Runs Whenever the Server Runs (Behavior Change)

The REST service is no longer enabled in the Server Manager: Server 20.0.0 runs it whenever the server runs, on its REST port. The server's **Allowed client platforms** policy decides which clients may use it, as described under **Client Platform Restrictions** above. See [Server Setup](getting-started/setup.md).

### New Features

#### Encrypted-File and Certificate Entries

Server 20.0.0 supports `encrypted_file` and `certificate` in entry reads and writes, children, search, and recycle-bin operations. Compact rows keep the common entry fields and `has_otp: false`; full responses carry the type-specific data subject to the existing read-permission and second-password checks. Database policies, seals and recycle-bin restrictions continue to apply.

- **Encrypted files:** `encrypted_file.pass` and `encrypted_file.files` expose the native client's password and file references (`name` and `path`). They can be written through entry `POST`/`PATCH`. The server never opens those paths and `/content` remains unavailable for this type (`400`).
- **Certificates:** `certificate.pass` is writable. Read-only `public_key` and `private_key` descriptors contain filename, MIME type and size, or are `null` for an absent file. Read-only subject, issuer, validity dates and SHA-256 thumbprint are extracted from a PEM/DER certificate in the public file only, otherwise `null`. Submitted descriptor/metadata values are ignored.
- **Certificate file transfer:** `GET`/`PUT /databases/{db}/entries/{id}/content?part=public` (the default) or `?part=private` reads/replaces that file without changing the other. Content is transferred as raw bytes, up to 64 MiB per part per upload; replacing one part preserves the other. `Content-Disposition` supplies the filename; the normal content access checks and second-password requirements apply.
- **Content uploads:** `PUT .../content`, for documents and certificate files alike, accepts a Unicode file name as `filename*=UTF-8''<percent-encoded name>` in `Content-Disposition`; a valid `filename*` takes precedence over `filename`.

Certificate metadata parsing is best effort and does not reject an otherwise storable file solely because its metadata cannot be extracted. Legacy second-password protection that REST cannot verify blocks these entry reads/updates and content access with plain `403`, rather than the retryable `4031`. Neither type supports one-time codes; `totp.state` remains `unsupported` when readable and `/otp` answers `501`. Server 19.x behavior is unchanged. See [Type-Specific Fields](api-reference/entries.md#type-specific-fields) and [Document and Certificate Content](api-reference/entries.md#document-content).

#### One-Time Codes (TOTP)

- **`GET /databases/{db}/entries/{id}/otp`** returns the entry's current one-time code, computed on the server's UTC clock:
    - `code` -- a string, so leading zeros are kept
    - `digits`
    - `period`
    - `expires_in` -- seconds until the code changes
    - `algorithm` -- `SHA1`, `SHA256` or `SHA512`

    The same permission, seal and `X-Second-Password` rules apply as for reading the entry, including the checks on a link's target. There are two additional rules. Long-lived API tokens are refused with `403`, so use a login session token. An entry that uses an old form of second-password protection, which the REST API cannot check, also answers a plain `403`. For a link, the code comes from the link's own TOTP settings. The seed is never returned. A successful call is audited as an entry access and fires "password accessed" alerts. For a link, this includes alerts set on the entry it points to. A refused call is audited as a failed entry access and written to the server log; no alert fires for it.
- **`has_otp`** (boolean, read-only) is part of every entry representation, compact and full, next to `has_second_pass`. It says whether the entry's own TOTP settings can produce a one-time code. It is `false` when you may not read the entry. A `true` value does not bypass the checks above: `/otp` can still answer `403` or `403` / `4031`. Folders do not carry it.
- **`totp`** (object, read-only in responses) follows `has_otp` in every entry representation, compact and full. It is always an object, never `null`, and never withheld. `state` is `none`, `set` (the same as `has_otp: true`), `invalid` (a seed is stored but produces no code), `unsupported` (type `encrypted_file` or `certificate`) or `hidden` (you may not read the entry); the compact form carries `state` only. The full form adds `writable` and, for `set` and `invalid`, the stored `digits`, `period`, `algorithm` (`null` when the server does not know it) and `conforming`, echoed as stored so that a repair UI can show them. Never the seed. Folders do not carry it.
- **`totp` in `POST /databases/{db}/entries` and `PATCH /databases/{db}/entries/{id}` bodies** writes the entry's TOTP settings; there is no separate route, and every REST consumer, long-lived API tokens included, may use it. The value is `null` or an object with exactly the members `secret` (Base32, 16 to 128 characters after case folding, whitespace removal and trailing `=` stripping), `algorithm` (`SHA1`, `SHA256`, `SHA512`), `digits` (`6` to `8`) and `period` (`15` to `120`). The key absent leaves the settings alone; on `POST` of a link, no key or `null` lets the link take a copy of the code of the entry it points to (below). On `POST`, `secret` is required, the other members default to `SHA1` / `6` / `30`, and `null` does nothing. On `PATCH`, `null` removes the seed and resets the parameters (an entry without a seed is left unchanged), an object with `secret` sets or replaces the seed in one call, and an object without `secret` changes only the parameters. There is one merge rule: the members that arrive are validated and applied, the members that are absent keep their stored values, and an absent `secret` keeps the stored seed without re-validating it - so send all four members whenever you send `secret`. The server computes a code once before it writes anything; a refused write changes nothing, and an accepted one always leaves `has_otp: true`. Only `password`, `credit_card`, `license`, `banking` and `custom` entries accept the key (`400` / `4006` otherwise, `501` for `encrypted_file` and `certificate`); an `rdp` entry keeps showing a code it already has but cannot be edited over REST. A link's `totp` is the link's own, the one `/otp` computes from; the `409` link guard does not apply. On `PATCH`, the write additionally requires read permission on the entry (`403` / `4033`), checked before everything else about the entry, and answers a plain `403` for an entry sealed for you; the second password, when the entry has one, is checked after read permission and before the seal and the `totp` object (`403` / `4031`). A seed write is a modification, not an access: it is audited as an entry creation or update with an operation-specific message (`PATCH`: one-time code set, replaced, parameters changed, removed; `POST`: new entry with a one-time code added) and fires the "password added" or "password modified" alerts, never "password accessed". No audit entry, log line, alert or error message contains the seed. A refused `totp` never answers `409`. Removing a seed does not remove it from the entry's history where the database keeps one.
- **A link made by `POST /databases/{db}/entries`** (`is_link`, `linked_item`) starts with a copy of the one-time-code settings of the entry it points to -- the seed, `algorithm`, `digits` and `period` --, as a link made in the Windows client does, where that entry has a one-time code, the link is of a type that accepts `totp` (a body without `type` makes a `password` entry), and the body sends no `totp` object (an object is stored instead; `null` or no key takes the copy). An entry whose values a second password protects gives no copy. From then on the settings are the link's own: `/otp` computes the link's code from them, a later change of the entry's code does not reach the link, and `PATCH` with `totp` changes or removes them; `PATCH` copies nothing, also when it makes an entry a link or points a link at another entry. The seed is never returned; the creation is audited as a new entry with a one-time code, never as an access to the entry the link points to, and asks no `X-PD-Reason`. See [Link Targets](api-reference/entries.md#link-targets).

An entry without a one-time code answers `404` with `error.code` = `4041` (`PD_ERRCODE_NO_ONE_TIME_CODE`). A plain `404` means the database or entry does not exist, the id is a folder, or the entry is in the recycle bin. `4041` is returned only after every access check has passed. Until then, the usual answers come first: `403` for an entry you may not read, a sealed entry or an API token, `403` / `4031` for a missing or wrong second password, and `501` for an unsupported entry type. `has_otp: true` never leads to `4041`. Methods other than `GET` answer `405`.

A refused `totp` write answers `400` with `error.code` `4001` (`PD_ERRCODE_TOTP_SECRET`), `4002` (`PD_ERRCODE_TOTP_ALGORITHM`), `4003` (`PD_ERRCODE_TOTP_DIGITS`), `4004` (`PD_ERRCODE_TOTP_PERIOD`), `4005` (`PD_ERRCODE_TOTP_SHAPE`: `{}`, an unknown member, a wrong JSON type, or no `secret` where one is required) or `4006` (`PD_ERRCODE_TOTP_ENTRY_TYPE`); the first failing member in the order `secret`, `algorithm`, `digits`, `period` names the code. These are the first sub-codes of the `400` family. `403` / `4033` (`PD_ERRCODE_TOTP_READ_REQUIRED`) is new as well. See [One-Time Code Settings](api-reference/entries.md#one-time-code-settings).

**Client guidance:** detect the code read by the presence of `has_otp`, and the settings write by the presence of the `totp` key on any entry - the server ignores unknown request keys, so a write cannot be probed. Servers before 20.0.0 omit both and have no `/otp` route. Match `error.code`, never the message: prompt for the second password only on `4031`, never on a plain `403`. A client that recognised a bad request by `error.code == 400` must test the HTTP status instead. To leave a one-time code alone, omit the key; to remove it, send `null`, never `""`. Treat a `totp.state` you do not recognise as `hidden`.

#### Recycle Bin

- **`mode` on `DELETE /databases/{db}/entries/{id}` and `DELETE /databases/{db}/folders/{id}`** chooses what a deletion does: `recycle` (the default) moves the item to the database's recycle bin, `permanent` destroys it. The value is read from the URL query string only and compared without regard to letter case and surrounding spaces; any other non-empty value answers `400` and deletes nothing, and `mode=` with no value is read as the default. A folder travels as one item in both modes, with its sub-folders and entries. Success is `204` with an empty body, as before.
- **`GET /databases/{db}/recyclebin`** lists the items in the bin, in the standard paginated envelope and in the same row shape [List Children](api-reference/folders.md#list-children-navigation) returns -- compact entry and folder representations, `type` telling the two apart -- without the `path` array. It supports `offset` and `limit`. A deleted folder is one row; the items below it are not listed separately.
- **`POST /databases/{db}/recyclebin/{id}/restore`** puts one item back into the folder it was deleted from, or into the database root when that folder is gone, and answers `204`. It needs the right to change the folder the item returns to; without it the request answers `403` and the item stays in the bin.
- **`DELETE /databases/{db}/recyclebin/{id}`** destroys one item, **`DELETE /databases/{db}/recyclebin`** everything the caller can see in the bin and may delete. Both answer `204`, and neither can be undone.
- **Who sees what.** Everyone sees the items they deleted themselves, and every row names its deleter in `deleted_by`. Putting an item back needs the right to change the folder it returns to, and destroying one needs the right to delete it. Items **other** people deleted need the database's `recycle_bin.can_manage`; without it they are not listed and their ids answer `404` here, the same answer as an id that is not in the bin. `can_manage` is `true` for a server administrator, and for a database administrator of that database -- an account with the Database Administrator role that the database's `db_admins` lists -- who holds delete and update permission on it; a database administrator of another database is an ordinary member here.
- **`recycle_bin`** (object, read-only) is part of every database representation, client and admin scope, list and detail: `enabled` (the server keeps a bin), `keep` (how many items it holds, `0` when it is off; beyond that number the oldest are dropped) and `can_manage`. Its presence is the capability marker for everything in this section. With `enabled: false` a `recycle` delete removes the item permanently, which is what the Windows client does under the same setting. `keep` is the server's policy setting **Recycle bin: maximum number of items** (`content.recycle_bin.max_items`), `1000` unless an administrator has changed it on the Server Manager's *Policies* page.
- **Ids are unchanged.** An item in the bin keeps its id, and is addressable again under that id once it is restored. While it is in the bin the entries and folders routes still answer `404` for it, as described under **Deleted Entries and Folders Answer `404`** below.
- **Shared links of an entry in the bin.** While an entry is in the recycle bin, a shared link of it answers as a link that does not exist -- the HTTPS page (`/shared/...`), its warning page and its content alike. The secret is not changed: once the entry is restored, the link opens as before, within its own expiry, open count and approval. See [Access URLs](api-reference/secrets.md#access-urls).

A `DELETE` of an entry or folder that another user's app holds locked for editing answers `403` with `error.code` `4035` (`PD_ERRCODE_ITEM_LOCKED`, message "The item is being edited by another user.") in either mode, and deletes nothing; for a folder this covers anything inside it. The recycle-bin routes answer `404` for an id that is not in the bin or that the caller may not see, and `403` when the right for that route is missing. See [Recycle Bin](api-reference/recyclebin.md).

**Client guidance:** detect support by the `recycle_bin` object on the database, never by calling `/recyclebin`. Read `enabled` before you promise a user that a deletion can be undone, and `can_manage` before you call a listing "the recycle bin" rather than "what you deleted". Send `mode=permanent` where an item must really go -- a script that cleans up after itself, a tutorial, a test run -- and leave `mode` off where a user would want the item back. Tell the two `403`s on a delete apart by the numeric `error.code`, never by the message, which follows the server's language.

#### Database Icons

- **`GET /databases/{db}/icons`** lists the icons stored in a database - what the Windows client calls custom icons - as `id`, `name` and `version`, without image data, in the standard paginated envelope. With `ids=3,7&include=data` it returns up to 32 icons **with** their images in one call, so a list view can draw a page of rows with one request. Removed icons are never listed. Images are added while the response stays within 2 MiB of decoded image data; later items come back with `state` `deferred`.
- **`GET /databases/{db}/icons/{icon_id}`** returns one icon with its image: `state`, `content_type` (`image/png`, or `image/bmp` for icons an older client stored), `width`, `height` and `data` (Base64). Icons are a property of the database, so no `X-Second-Password` is involved.
- **`POST /databases/{db}/icons`** uploads an icon as JSON - `{"name": "...", "data": "<Base64 PNG>"}`. PNG only, 1 to 64 pixels per side, at most 32768 bytes decoded; 64x64 is the native size of a Password Depot icon and what the Password Depot clients always send. The server keeps only the image chunks of the PNG, proves that the Windows client's decoder can read the result, and builds the 16x16 rendition that client needs, so the stored image is not byte-identical to the upload. `201` with `created` `true` for a new icon, `200` with `created` `false` when an identical icon of that name already exists. An existing icon with a different image is never touched: the upload is stored as `name (2)`. There is no `DELETE` and no replace.
- **`icons`** (object, read-only) is part of every database representation, client and admin scope, list and detail: `can_upload`, `accepted_types`, `max_bytes`, `max_side`, `max_count`, `batch_max`. Its presence is the capability marker for everything in this section. `can_upload` is `false` on a mirror server and when the database has no icon slot left. The admin-only `icons_count` is unrelated and also counts removed icons.
- **`database_icon`** (object or `null`, read-only) follows `icon` in every entry and folder representation, compact and full: `{"id", "name", "version"}` of the icon the item uses, in the item's own database, or `null`. It carries no image data. An item whose `image_name` no longer names an existing icon reports `null`.
- **Identifier, handle, change token.** `name` identifies an icon and is the value for `image_name`. `id` is a fetch handle of decimal digits, valid only inside its database - the one identifier of this API that is not a UUID. `version` changes whenever the stored image changes; responses are `no-store`, so cache images in memory by (database, `id`, `version`).
- **Permissions.** Whoever can open a database can list its icons, fetch them and upload to it - the desktop and mobile clients already receive every icon with the database, and an upload can never change or remove an existing icon. Long-lived API tokens may upload. Every upload attempt is audited, never with image data. A mirror server answers the upload, like every non-`GET` request, with `403`.
- **Isolation.** Every lookup goes through the database in the URL, or the item's own database. The same name in two databases is two icons, and an `id` from one database never returns another database's image.
- **Windows clients** store and read the same icons. Password Depot for Windows shows an uploaded icon with the other changes it receives for a database it has open.

A refused upload answers `400` / `4008` (`PD_ERRCODE_ICON_IMAGE`: `data` is not a usable PNG - JPEG, GIF, BMP, ICO, WebP, SVG and animated PNG included), `413` / `4131` (`PD_ERRCODE_ICON_TOO_LARGE`: too many bytes, too many pixels, or too large a stored record) or `403` / `4034` (`PD_ERRCODE_ICON_QUOTA`: 1024 icon slots or 8 MiB of icon data per database); a bad `name` or a body that is not a JSON object is a plain `400`. [Get Icon](api-reference/icons.md#get-icon) answers `404` / `4042` (`PD_ERRCODE_ICON_NOT_FOUND`) when the database has no usable icon with that id, and a plain `404` when the database itself is not there. `4131` is the first sub-code of the `413` family. A request over 1 MB is still refused with a plain `413` before the body is read - without CORS headers, so a browser sees a network error: check sizes before sending. See [Database Icons](api-reference/icons.md).

**Client guidance:** detect support by the `icons` object on the database, never by calling `/icons` or by uploading. Use the `name` the upload **returns**, not the one you sent. Cache images by `version`, and fetch the images of a page of rows in one `ids` call. Validate size and format before sending, and read the limits from `icons`. Draw `database_icon` when it is set, the standard `icon` otherwise, your own symbol last.

#### Database Categories

- **`GET /databases/{db}/categories`** returns the category list a database carries -- the names the Windows client offers in the picker of its entry and folder editors -- as plain strings, sorted and without duplicates: `{"data": ["Banking", "Internet", "Social"], "total": 3}`. A database with no category answers `{"data": [], "total": 0}`. The route is **not paginated**: it reads no `offset` and no `limit`, the envelope holds `data` and `total` only, and `data` is always the whole list, because an entry editor needs all of it and it is a handful of short strings. Whoever may open the database may read it, in `client` and `admin` sessions alike and on a mirror server; this is metadata about the database, like the icon list, and it names no entry. A database the caller cannot reach answers `404`. Only `GET`: any other method answers `405` with `Allow: GET`, and a further path segment answers `404`.
- **A category is created by saving an entry or a folder.** `POST` and `PATCH` on an entry **and** on a folder add the item's category to that list when the list does not already hold it - on a `PATCH` that is the category the item carries after the write, whether or not the body sent one, so that every editor offers it from then on -- the same thing a save in the Windows client does. The match ignores letter case: sending `"banking"` where the list holds `"Banking"` adds nothing to the list, and the item takes the list's spelling, `"Banking"`. The `category` is trimmed before the item is stored and the name is added, and an empty or blank `category` means no category and adds nothing. **Nothing removes a name:** deleting the last entry or folder of a category leaves the category in the list. There is no route that edits the list.
- **No capability object.** Unlike the recycle bin and database icons, this has no marker on the database object: the route itself is the test. A server that does not have it answers a plain `404` -- which is also the answer for a database that does not exist or is not accessible, so call it on a database that has already answered.

**Client guidance:** read the list once per database when an editor opens, and offer it as a picker that also accepts a name the user types. After a save with a category the list did not hold, re-read the list -- or add the name to your own copy, in the spelling this route returns -- and compare category names without regard to letter case. Do not build a "remove category" action: nothing in this API removes a name. See [Categories](api-reference/databases.md#categories).

#### Conditional Access Warnings

- **`warning`** (object or `null`, read-only) follows `totp` in every entry representation, compact and full: the rows of `children`, search and the recycle bin, `GET /databases/{db}/entries/{id}`, and the entry that `POST`, `PATCH`, move and the document-content upload return. It is the warning set in the Windows client (entry dialog, tab **Conditional access**, **Show the warning message on access**), or `null` when the entry has none. Folders do not carry it.
- **`message`** is the warning text: plain text that can contain line breaks (CR LF) between its lines. Render it as text, never as HTML or Markdown.
- **`level`** is `info` (show the message without blocking; the Windows client shows a notification), `confirm` (ask OK / Cancel and continue only on OK) or `verify` (OK is enabled only while the user has ticked a checkbox labelled `verify_text`, or the client's own "I agree" when `verify_text` is `""`).
- **`verify_text`** is always a string, and `""` unless `level` is `verify`.
- **Never withheld.** Every caller who receives the entry receives its warning, also for an entry the caller may only use, for a protected entry without `X-Second-Password`, and for an entry sealed for the caller, in every listing that includes such an entry. For a link, it is the link's own warning, the one the Windows client shows, not that of the entry it points to.
- **Read-only.** The server ignores `warning` in `POST` and `PATCH` bodies, as it ignores every request key it does not know. A `PATCH` does not change the warning, and an entry created over REST has `null`.
- **Not enforced by the server.** The entry, its one-time code (`/otp`) and its document or certificate content (`/content`) are returned whether or not the warning was shown. Showing it is the client's job, as it is in the Windows client.

`warning` replaces REST API v1.0's `warnmsg`, `warnlvl` and `warnverify`, as a value that is read-only now. v1.0's `serverrqrd` has no counterpart: a REST caller is always connected to the server. See [Conditional Access Warning](api-reference/entries.md#conditional-access-warning).

**Client guidance:** take the warning from the entry's row, which carries it before the entry is fetched, and show it before opening the entry (the full `GET /databases/{db}/entries/{id}`), before `/otp`, before the `/content` download, before opening the entry's URL, and before any fill or sign-in - not before listing, search, move, delete or restore. Once per opening of the entry is sufficient; the Windows client asks at each access. Treat a `level` you do not recognise as `verify`. A missing key means a server older than 20.0.0: show nothing. `null` and a missing key mean the same, so no capability marker exists or is needed.

#### Client Channel

The client channel is the sync connection of the Password Depot apps: an app opens a database for sync, pulls its records and their changes, pushes its own changes in batches, reads a record's history on demand and moves a document's content in chunks. Its routes lie under `/databases/{db}/`, beside the per-object routes, which stay as they are for every caller.

- **The sign-in declares the protocol.** `client.protocol`, an integer, in the `client` object of `POST /auth/login` and of `POST /auth/webauthn/begin`. This server speaks protocol `2`. The sign-in's last answer then carries `client_protocol` and the account's `id`, and the session token the claim `client_protocol`. A value that is not a JSON integer from 1 to 65535 answers `400` with `error.word` `malformed`; a number the server does not speak answers `403` with the new `error.code` `4039`, `error.word` `protocol not supported` and the numbers it speaks in `error.protocol`. Neither counts towards the IP lockout. A sign-in without `client.protocol` works as before.
- **The routes.** `POST .../session` opens a database for sync, with the app's field key in `field_key`, or closes it; `GET .../sync` pulls since a cursor, in parts; `POST .../sync` pushes batches; `GET .../manifest` and `POST .../sync/fetch` reconcile; `POST .../entries/{id}/editing` sets an editing hint; `GET` and `POST` on `.../{entries|folders}/{id}/history`, and `GET .../history/{item}`, read a record's history; `POST .../entries/{id}/reveal` answers one protected value at the moment of use and records it; `PUT` and `GET` on `.../blobs/{blob}` upload and download a document's content in chunks.
- **One state per REST session.** Each REST session opens its databases itself and is served one request at a time: a request waits for its turn at most 10 seconds (`503` `busy`), and a fifth request waiting answers `429` `rate limited`. Nothing is sent that the app did not ask for: an app learns of changes by pulling.
- **Errors carry a word.** A refused channel request answers the published error object with `error.word`, a stable English word, and `error.retry_after` where it asks the app to wait. A client-scope session that declared no protocol gets `403` / `4039` `protocol required` on every channel route, and a session of the `admin` scope `403` `not permitted`, whether it declared one or not. A channel route reserved for a later feature answers `501` with the word `not in this version`: an app hides that feature.
- **A session held to its password change.** A session that must change its password before it goes on (see [Password Change Required](api-reference/authentication.md#password-change-required)) is answered `403` with the word `not permitted` and the server's text on every channel route, whether it declared a protocol or not; the databases it opened stay open, and once the session itself has changed the password with `POST /me/password` it goes on with them.
- **The database gate.** A channel request is admitted where a permission in force opens the database for the user or for one of the user's groups -- the rule by which `GET /databases` lists it; otherwise `404` `not found`, one answer for every cause. A database in which nothing is permitted to the user opens empty. While the server converts a database's permissions, after an upgrade or for a database added later from an earlier version's file, or where it could not convert them, its requests answer `503` `not served`: a wait, not a lost access.
- **Access lost for an offline copy.** Where the server serves offline copies and `POST .../session` names the `writer` id of an offline copy of the database that the server issued to this user, the gate's `404` `not found` carries `error.server`, the server's own id, after `word`; every other `404` `not found` names no server, and a mirror server names none. Where `error.server` is the server the copy's lease names, the answer counts for the copy as for an open database whose access is lost: the app opens the database again at the backoff as described there, and once the access is lost removes the copy after the user confirms. At sign-in an app opens, with the copy's `writer` id and `field_key`, every database it keeps a copy of that `GET /databases` leaves out, and never concludes a lost access from the list alone. See [The Database Gate](api-reference/channel.md#the-database-gate).
- **Exports and prints made while the session is open.** An app that exports entries to a file or prints them while its session is open reports it first on `POST /audit/outbox`, as a Save as -- `event` `export` with `channel` `file`, or `event` `print` with `channel` `print`, without `time`, one event per 256 entries, with the user's `reason` where the app asks for one -- and makes it only once every event is answered `recorded` or `known`; on a mirror server, which answers `503` `renew at the principal`, it waits for the primary server.
- **Creating at the top.** The answer of `POST .../session` carries `root_caps`, `true`, as its last member before `release_secret`: the database's own record, which `root` names, then carries `create` in its `access.caps` where the user may create, move and restore folders and entries at the top of the database, and `[]` where not; a push that does so without it is rejected `not authorised`. Without `root_caps`, offer such a create and let the server judge it.
- **The rules of a new shared secret.** The answer of `POST .../session` carries `shared_secrets`, what the server applies when a shared secret of an entry of the database is created: `approval` (`required`, `not_required` or `unset`), `quorum`, the least number of approvals the server sets on a secret created with approval, and `approvers`, the users and groups designated to approve the database's shared secrets, each with `id` (`u:` or `g:` and the id) and `name`, the user who opened the database left out. A secret names its approvers in `approver_ids` by their ids without the prefix. Absent on a mirror server.
- **The database's audit settings.** The answer of `POST .../session` carries `audit`, the database's audit settings by setting id, as booleans: `audit.log_secret_access`, `true` where each use of a password or another protected value is recorded, `audit.reason.delete`, `true` where a deletion asks for a reason, and `audit.reason.reveal`, `true` where the app asks the user's reason for each password it shows, copies or fills and reports the use with it; where the server cannot read a database's audit settings it answers `true` for all three. After an administrator changes a database's audit settings, the next request that needs the opened database answers `409` `no session`, and the app opens it again.
- **The database's rules for entries.** The answer of `POST .../session` carries `data_policy`, the same for every user of the database: the types of entry the database takes (`content.entry_types.allowed`) and the password rules of its entries (`secret.password.*`), as the server's and the database's policies set them, each in the form of a setting of the policy bundle; a setting that nothing sets is absent, and without `content.entry_types.allowed` every type is allowed. A push that creates an entry, or changes the type of an entry, into a type the set does not hold is rejected `policy`, with the setting's id as its `detail`; an entry already of such a type is still edited. Where the server cannot read the database's policies, `data_policy` is absent, and a push that creates an entry or changes a type is deferred `busy`.
- **History items as a use.** Where a database's `audit.log_secret_access` is `true`, a request of `.../history/{item}` or `POST .../history` that delivers old versions of an entry is recorded as a use of the entry as well as a read of its history, and raises the alerts the server keeps for an accessed entry.
- **History items recorded first.** A request of `.../history/{item}` or `POST .../history` that delivers old versions is answered only once the server has recorded it in its audit trail, the use of an entry included where uses are recorded; where the server cannot record it, the request answers `503` `not served` and delivers no item -- a wait at the backoff, as every `not served`.
- **Passwords in a database that records each use.** Where a database's `audit.log_secret_access` is `true`, the client channel delivers its entries to an app that did not declare `reveal` at the level `use`, without their passwords and other protected values, which `redacted` names; their history and documents answer `missing`, as for any entry at `use`, and a push of a group without the values left out of it is rejected `incomplete`. `GET /databases/{db}/entries/{id}` reads one entry with its password and records the read.
- **Values on demand: Reveal a Value.** An app that sets `reveal` `true` in the body of `POST .../session` is answered `reveal` with `on_demand`: where it is `true` -- the database records each use and the user may keep no offline copy -- entries arrive at their own level without their passwords and other protected values, which `redacted` names, and the app takes each value with `POST .../entries/{id}/reveal` when the user shows, copies or fills it; the server records the use in its audit trail before it answers, and answers `503` `not served` and no value where it cannot. The request names the value's `field` and `vid`, the `event` and `channel`, and a `reason` where `audit.reason.reveal` is `true` -- without it `403` `reason required`; under `on_demand` an older `vid` answers `409` `stale`. A request for history items of such an app carries `reason` too where the database asks for one. Bounds: 4096 bytes of body, 30 reveals per 10 seconds per REST session.
- **The protected sign-in's route.** `POST .../entries/{id}/release` belongs to the protected sign-in of the Password Depot client for Windows, and over REST the server releases no value: a request that passes the database gate, the opened database, 10 requests per 10 seconds per REST session (`429` `rate limited`) and the body's form (at most 4096 bytes) answers `403` with the new word `client`, and the refusal is recorded in the audit trail; where the server cannot record it, `503` `not served`. `POST .../session` ignores a member `release` and answers `release_secret` `null`. See [Release for a Sign-in](api-reference/channel.md#release-for-a-sign-in).
- **The size limit per document.** `blobs.max_size` in the answer of `POST .../session` is the size limit per document that the server's policies set for the database, 64 MiB at most; `0` means that no document may be added. An upload of more than 32768 bytes whose `size` passes it answers `413` `too large`, and `503` `not served` -- a wait -- where the server cannot work the limit out at the moment; a database icon's picture keeps its own limit. An upload completed before the limit was lowered is still taken by the push that names it. After a change of the size limit per document that gives the database another `blobs.max_size`, the next request that needs the opened database answers `409` `no session`, and the app opens it again.
- **Database icons in sync.** The answer of `POST .../session` carries `icons`, `true`, in `blobs` where the server serves a database icon's picture through the channel: an app downloads the picture as content, naming the icon's record, and, where `blobs.push` is `true` too, a push may create an icon and give an icon a new picture (a PNG of at most 32768 bytes in one chunk, at most 1024 icons in a database; beyond them the push is refused `too large` with the detail `image` or `icons`). Without `icons`, an app shows the standard picture of the item's type in place of a custom icon.
- **Deleting a custom entry type, a category, a password-generator template or a database icon.** A push's `purge` unit deletes such a record for good; these records are never in the recycle bin, so `not in bin` does not apply to them. A custom entry type is deleted where the database's own record carries `create` in its `access.caps`, the others by every user who receives them; otherwise the unit is rejected `not authorised`. Entries and folders that use the deleted record are not changed; other apps find its id in `withdrawn`. The per-object routes delete none of them.

**Client guidance:** a web client or a script needs none of this: the per-object routes stay as they are. An app that syncs a database declares `client.protocol`, keeps what it receives in memory only, changes the database's contents by pushes alone, and reads an answer without `word` by its status. See [Client Channel](api-reference/channel.md) and [Client Protocol](api-reference/authentication.md#client-protocol).

#### Offline Copies of Server Databases

An app that syncs a server database may keep an offline copy of it -- the database on the device, usable while the server cannot be reached -- where the server allows it. The server decides who may keep one, how long it stays usable, how it must be unlocked and which records it may not use offline.

- **The session answer announces it.** `POST .../session` carries `offline` where the server serves offline copies: an object with `allowed`, `max_age`, `unlock` (`fido2-prf`, `os-protected`, `password`), `second_factor`, `sign_in` (`standard`, `windows`, `azure`, `oidc`) and `lease` (`live` or `revoked`), all as they apply to the user on this database; `null` where the server cannot say at the moment, and absent on a server that serves no offline copies and on a mirror server. Beside it the answer carries `server`, the server's own id, and, after `floor`, `top`, the highest change counter the server holds for the `writer` id. Read an `offline` that is not an object, that lacks one of its members or whose member is not of its type as absent, and keep no copy.
- **The lease.** `POST /databases/{db}/lease` issues the lease of a copy to the `writer` id the database was opened with, or renews the one it holds. The body states every way the copy can be unlocked (`slots`), the computer (`device`) and, after a new `writer` id was drawn over an existing copy, the lease that copy held (`replaces`); the answer's `lease` carries its `id`, the server, the database, the account, the `writer` id, the store and change number, `issued` and `expires`, the stated ways, the records the copy may not use offline (`left_out`) and the policy bundle the copy applies while no session is open. Refusals: `403` `revoked`, `offline not allowed`, `second factor required` and `unlock method not allowed`; `503` `not served` is a wait and the copy keeps the lease it holds. The body is at most 4096 bytes -- above it the request is refused before the body is read, with `413` and no `word` -- and the route takes 6 requests per 10 minutes per user and database.
- **The report of what was done in a copy.** `POST /audit/outbox` reports each reveal, copy, print and export made in a copy, so that the server records it as it records such a use made online. The route names no database: the body carries `db` beside `events`, each event with its `writer` and `counter`, its kind and channel, the records, the value's `field` and `vid` for a reveal and a copy, the copy's own `time`, a `reason` where the app asked for one and the `lease` in force. The answer holds one entry per event, in the order of the request, with the `writer` and `counter` as sent and the outcome `recorded`, `known` or `malformed`; the app drops every answered event. At most 256 events and 262144 bytes per request -- above either `413`, the body bound before the body is read, with no `word` --, 20 requests per 10 seconds per user and 20 000 events per user and day (UTC). Where the database's `audit.log_secret_access` is `true`, a `reveal` or a `copy` of an entry with `time` also raises the `password_accessed` alerts that match it, as such a use made online does: each such alert sends one message per request, listing the entries and when they were used.
- **A Save as made while the session is open.** An app that saves a server database as a new database while its session is open reports it first on `POST /audit/outbox` -- `event` `export`, `channel` `save_as`, one event per 256 entries, without `time`, after the events of its `writer` id that still wait and never under a `counter` it used before -- and makes the copy only once every event is answered `recorded` or `known`; any other answer means that the copy is not made. The server records each such event as kind `977`, as an event made online.
- **The push of work done offline.** A push may carry `offline_since`, the time of the last completed pull before the work it carries was done with no session open. The server notes the work in its audit trail and decides nothing by it. A push of a copy an administrator revoked answers `403` `revoked`, nothing applied.
- **Records.** The audit trail holds a record for each lease issued (`kind` `972`) and renewed (`973`), for a lease refused by one of the `403` words (`974`), for an administrator's revoke (`975`) and removal from the server's list (`976`), for each event an app reported, made offline or online (`977`, whose `changed_at` is the time the app reported for an event made offline) and for the work of a copy reaching the server (`978`). The signed-in account is the actor and the database the target -- but a `977` record of an event that names exactly one entry has that entry as its target, by its id and its path in the database, or by its id alone where the server finds no such entry in the database, and names the database in its details; on a REST connection the channel is `rest`.
- **An earlier server** carries no `offline` in the session answer and answers `501` `not in this version` on the routes above.

**Client guidance:** keep an offline copy only if your app does both -- ask for a lease, stating every way the copy can be unlocked, and report every reveal, copy, print and export made in the copy. An app that does not do both ignores `offline`, `top` and `server` and keeps what it holds of a server database in memory alone. Three things remove a copy: `offline.lease` `revoked` -- send no change, only the report of what was done in the copy, tell the user, remove it --; `offline.allowed` `false` -- push what the copy still holds and send its report first, tell the user, remove it --; and a lost access, with `error.server` on `404` `not found` -- remove it once the user confirms. See [Offline Copies](api-reference/channel.md#offline-copies).

#### Mirror Servers (Behavior Change)

A mirror server keeps a copy of its primary server's databases and configuration, brings it up to date from there and serves reads from it. An administrator can let the mirror take over as the primary server, in a planned switch-over or in a fail-over. On Server 20.0.0 a REST client meets the answers below; an earlier mirror server serves every `GET` and the sign-in and answers every other request that carries a bearer token with `403`. See [Mirror Servers](api-reference/mirror.md).

- **What a mirror serves.** Every `GET`, the sign-in (`POST /auth/login`, `POST /auth/webauthn/begin` and `POST /auth/webauthn/complete`), `POST /auth/logout` and the routes of the client channel; an earlier mirror server answers `POST /auth/logout` with `403`. Every other request that carries a bearer token answers `403` with "The mirror server does not support this operation." before the token is examined. A database whose copy is being brought up to date, or cannot be served at the moment, answers `503` with "This database is not available at the moment. Try again later.", and on the client channel `503` `busy` with `error.retry_after`, or `not served`.
- **Sign-in and tokens.** Users sign in on the mirror with their accounts. It refuses a sign-in with `403` and a text where it is no longer a mirror of its primary server, or where none of its databases has been brought up to date for longer than its administrator allows. A long-lived API token, and a session token the primary server issued, answer `401` on the mirror: sign in there again. A script that reads from a mirror server with a long-lived API token receives `401` there now and sends its requests to the primary server. The HTTPS page of a shared link opens nothing on a mirror and names the primary server.
- **The client channel on a mirror.** `POST .../session` answers `writable` `false` and the new member `mirror` (`principal`, `as_of`); every pushed batch is deferred `read-only`; an editing hint answers `403` with the new word `read only mirror` and `error.principal`; an upload answers `503` `not served`; a lease and a report of an offline copy answer `503` with the new word `renew at the principal`.
- **A server that hands over.** A primary server that hands over to its mirror, or has been replaced by another primary server, answers every request -- a `GET`, every step of a sign-in and the CORS preflight included -- with `403` and a text that says so; one that has been replaced names the new primary server where it knows its address. A mirror that leaves its primary server answers every request with `403` until its service is restarted.
- **After a takeover.** The new primary server serves every request. Users sign in again, long-lived API tokens of the former primary server are refused and created anew, and on the client channel each database answers another `incarnation`: the app reconciles.

**Client guidance:** show the server's text on these answers, keep the user's unsaved input and pending changes, and do not retry on your own; send changes, shared links and requests made with long-lived API tokens to the primary server. A browser application on another origin cannot read a refusal of a request that needs a CORS preflight; a `GET` with no token, such as `GET /auth/oidc`, carries the text. See [Mirror Servers](api-reference/mirror.md).

#### Links to Entries and Folders

`GET /link/{database_id}/{item_id}`, on the REST port and outside the API version prefix, is the page behind a link to an entry or a folder, which the Password Depot client for Windows creates with its **Copy link** command: `https://<server>:<REST port>/link/{database_id}/{item_id}`, where `database_id` is the database's `id` and `item_id` the entry's or folder's `id`, each a UUID in lower case without braces.

- **A redirect to Password Depot.** The page needs no authentication and answers `302 Found` with `Location: pd-server://<server name>:<port>/link/{database_id}/{item_id}` -- the server's own name, the port Password Depot clients connect to and the two ids, nothing else from the request. Password Depot opens the address and, once the user has signed in, selects the entry or folder where the user has access to it. The answer has no body and carries `Cache-Control: no-store` and `X-Robots-Tag: noindex`. A mirror server answers the same way, with its own name and port.
- **Nothing is looked up.** The answer is the same whether or not the database or the item exists, the link grants no access, and the request is not recorded in the audit trail.
- **Only the exact form, only `GET`.** Any other path under `/link/` -- upper-case letters in an id, braces, a trailing slash, a query string, a percent-encoded character -- answers `400`, and `POST`, `PUT`, `PATCH`, `DELETE` and `HEAD` answer `405` with `Allow: GET`.

**Client guidance:** build a link from the ids the API returns, written in lower case: an item another client created can carry that client's letter case. Read nothing about an entry or a folder from the page's answer. See [Links to Entries and Folders](api-reference/overview.md#links-to-entries-and-folders).

### Authentication and Sessions

#### Disabled Accounts Refused on Every Request (Behavior Change)

A token that belongs to a disabled account is refused on every route that requires a bearer token, including `POST /auth/logout`. Session tokens and long-lived API tokens both answer `401` with `error.code` `401` and the message "The user account is currently disabled." in the server's language, or, for a session token whose session disabling ended (see below), "Access token is invalid or expired.". The server checks the account right after it verifies the token's signature and, for a session token, its session. That is before it checks the token's expiry, its inactivity window and, for API tokens, whether the token is still registered. A refused request therefore does not extend the session's inactivity window.

`POST /auth/login` refuses a disabled account with every `auth` method, whatever the password, and answers it the `401` the same request gets for an account the server does not know: "Logon failure: unknown user name or bad password." for `standard` and `sspi`, "The server cannot find the user account specified." for `azure` and `oidc`, and for `negotiate` the answer to a Windows account that matches no Password Depot user. The passkey sign-in (`/auth/webauthn/*`) answers "Authentication failed.". The refusal counts towards the IP lockout (`429`), never against the account; the server log and the administrators' alert name the reason. Super-administrator accounts are exempt from the token check and from the `standard`, `sspi`, `azure` and `oidc` sign-in checks only where the server's lock-out policy (`auth.lockout.threshold`) is set to *No limit* for them; where it sets a number of failed sign-ins, as it does by default, these checks apply to them as to every other account. The built-in administrator account is always exempt (see **Client Platforms, Account Lock-Out and a Second Sign-In Follow the Server's Policies** below). Negotiate sign-in and passkey sign-in (`/auth/webauthn/*`) refuse every disabled account, super-administrators included.

Disabling an account ends its REST sessions, those of a super-administrator account excepted: their session tokens are not accepted again when the account is re-enabled. It revokes none of the account's long-lived API tokens, and none of a super-administrator's session tokens: they are refused while the account is disabled, as described above, and accepted again once it is re-enabled, unless they have expired, timed out or been revoked in the meantime.

!!! warning "Behavior change for clients"
    Treat a `401` on an authenticated route as "sign in again", and discard the token locally, because `POST /auth/logout` is refused as well. For a disabled account the new sign-in is refused too, answered as for an account the server does not know; a client cannot tell the two apart. Show `error.message` instead of retrying, and do not match on its text, which follows the server's language. Refused sign-ins count toward the address's failed-login limit, which answers `429`.

#### Sign-In Methods Follow the Server and Account Settings (Behavior Change)

`POST /v2.0/auth/login` honours the server's **Allowed sign-in methods** policy (`auth.methods.allowed`, set in the Server Manager under *Policies* for the server, a group or the user), in both `client` and `admin` scope. A user without an entry of their own in it may use only the usual methods of their account type (see **`auth_modes` Is the User's Sign-In Method Policy** below); the methods the policy allows a user are that user's `auth_modes`. On a server upgraded from an earlier version the policy starts, enforced at server scope, with the methods its sign-in switches enabled, and each user whose `auth_modes` were not the usual methods of their account type gets an entry of their own with exactly those methods, so that every account keeps the methods it had.

| `auth` | Policy entry | Answer when the value enforced at server scope leaves the method out | Answer when the policy does not allow the method for the account |
|--------|--------------|-----------------------------------------------------------------------|----------------------------------------|
| omitted / `standard` | Standard sign-in (`standard`) | `401` / `4017` "This method of authentication is not supported..." | `401` "Logon failure: unknown user name or bad password." |
| `sspi` | Windows domain credentials (`sspi`) | `401` / `4017` "This method of authentication is not supported..." | `401` "Logon failure: unknown user name or bad password." |
| `azure` | Azure AD (`azure`) | `401` / `4017` "This method of authentication is not supported..." | `401` "The server cannot find the user account specified." |
| `oidc` | OpenID Connect (`oidc`) | `401` / `4017` "This method of authentication is not supported..." | `401` "The server cannot find the user account specified." |

The value enforced at server scope is checked first, before the user name, token or identity provider is looked at, and its refusal carries `error.code` `4017` (see **Error Codes 4015 and 4017 for Sign-In Refusals** below). The refusals for the account carry `error.code` `401`. `auth: "negotiate"` requires *Integrated Windows Authentication (SSO)* (`iwa`) among the methods the policy allows the account. An account the policy does not allow the method is answered as an account the server does not know; see **A Sign-In Method the Account May Not Use Is Answered Like an Unknown Account** below.

Registering a passkey (`POST /me/passkeys/begin`) needs *Passkeys (WebAuthn)* (`webauthn`) in the policy that applies to the calling user; otherwise it answers `400` "This method of authentication is not supported...".

!!! warning "Behavior change for clients"
    A sign-in method that works on one server may not be allowed on another, or not for one account. Handle the `401`, and do not infer the reason from the message, which is localizable.

#### A Sign-In Method the Account May Not Use Is Answered Like an Unknown Account (Behavior Change)

A sign-in with a method the account may not use is answered exactly as the same request is answered for an account the server does not know. This holds for `POST /v2.0/auth/login` and the passkey sign-in (`/auth/webauthn/begin` and `/auth/webauthn/complete`), in `client` and `admin` scope alike. An account may not use a method when the server's **Allowed sign-in methods** policy (`auth.methods.allowed`, set in the Server Manager under *Policies* for the server, a group or the user) does not allow the method for the account, the usual methods of its account type included; the method is then not among the account's `auth_modes`.

| Sign-in | Answer |
|---------|--------|
| `auth` omitted / `standard` | `401` "Logon failure: unknown user name or bad password." -- the answer to a wrong user name or password |
| `sspi` | `401` "Logon failure: unknown user name or bad password." |
| `azure`, `oidc` | `401` "The server cannot find the user account specified." -- the answer to a valid token whose identity no account carries |
| `negotiate` | `401` "Windows authentication succeeded but no matching Password Depot user found for "DOMAIN\user"." -- the answer to a Windows identity no account carries; the name is the Windows account name |
| passkey (`/auth/webauthn/begin`, `/auth/webauthn/complete`) | `401` "Authentication failed." -- the one answer to every refused passkey sign-in |

Each answer carries `error.code` `401` and no sub-code. For `standard` and `sspi` the method is checked before the password is verified, and for a passkey before its signature is, so the refusal is never counted as a failed attempt of the account; like a wrong password, it counts towards the address's failed-login limit (`429`). The actual reason is recorded for administrators: the server log names the policy setting and the scope that declares it, or the account type whose usual methods leave the method out, and so does the sign-in's audit record, with every `auth` method and with a passkey.

On `POST /v2.0/auth/login`, a method that the **Allowed sign-in methods** value enforced at server scope does not include is answered `401` with `error.code` `4017` and "This method of authentication is not supported..." for every user name, `auth: "negotiate"` included (see the table in **Sign-In Methods Follow the Server and Account Settings**); such a value refuses the method to every account. When that value does not include passkey sign-in (`webauthn`), `/auth/webauthn/begin` answers `400` with `error.code` `4017` and the same message for every user name, before the user name is looked at; this answer counts towards the failed-login limit (`429`), as the passkey sign-in's other refusals do.

!!! warning "Behavior change for clients"
    A method refused for the account and a wrong user name or password receive the same `401` (`error.code` `401`); a method switched off on the server for every account has `error.code` `4017`. Show `error.message`, offer the user the other sign-in methods your client supports, and advise contacting the administrator when a method that should work keeps being refused. Do not retry automatically, and match the numeric code, never the message, which is localizable.

#### Every Sign-In Recorded in the Audit Trail

Every sign-in through the REST API is recorded in the server's audit trail, with every `auth` method, `negotiate` included, and with a passkey: a sign-in that the credential and the policies admit, before a second factor is asked, which is recorded on its own, and a refused one with the actual reason, which the answer does not name -- also where a value enforced at server scope refuses it before the account is looked up, and where `/auth/webauthn/begin` refuses the passkey sign-in with `401`, or with `400` while the value of **Allowed sign-in methods** enforced at server scope leaves out passkeys: that refusal comes before the request body is read, so it is recorded without an account and as a sign-in in `client` scope, and it counts towards the failed-login limit like the passkey sign-in's other refusals. A sign-in in `admin` scope is recorded as an administrator sign-in with every method, and a sign-in refused because the account may not use the `admin` scope is one refused sign-in. Not recorded as a sign-in: the `401` that asks for the next leg of the Negotiate handshake, a login request the server cannot use (`400`) -- a body that is not valid JSON, an invalid `client`, `trust_device` or `tfatoken` member, or a client platform other than the one `X-PD-Client` names -- and every other `400` of the passkey sign-in, a request it cannot use. A sign-in that then stops for its second factor -- answered `459` or `460` -- is followed by a record of `kind` `122` ("2FA challenged") with the outcome `success` and, in `reason`, the policy setting that requires the second factor and the scope that sets it; no session exists yet. The request that sends the code is recorded as a sign-in again, followed by a record of `kind` `123` ("2FA success") for a code or `tfatoken` the server accepts and of `kind` `124` ("2FA failed") with the outcome `denied` for one it does not accept; a sign-in whose e-mail code cannot be sent (`4012`), whose account has no e-mail address (`4013`) or whose second factor is a security key (`409`, which cannot be completed over REST) is followed by a record of `kind` `124` with the reason. The records are read with `GET /admin/audit`.

#### OIDC Identities Matched Within Their Provider (Behavior Change)

With `POST /v2.0/auth/login` and `auth: "oidc"`, the server matches the user ID from the validated token against the accounts linked to the identity provider named in `idp`. The user ID is the value of the provider's user-ID claim: `oid`, the user's Entra Object ID, for an Entra ID provider created in the Server Manager, and `sub` for the other provider classes. The comparison is case-sensitive. Where no account is linked to that provider with that user ID and the server has only that one OpenID Connect provider, the server uses the one `oidc` account that has that user ID and is linked to no provider, such as an account created in the Server Manager's user dialog; the sign-in does not link it. The login answers `401` with "The server cannot find the user account specified." when that user ID is linked only under a different provider, or only in a different letter case, when several `oidc` accounts linked to no provider have it, and when one such account has it on a server with several OpenID Connect providers. The message does not include the user ID. The account must also allow OIDC authentication (see **Sign-In Methods Follow the Server and Account Settings**).

#### `401` for a Sign-In From an Address the Account Does Not Allow (Behavior Change)

An account restricted to one IP address or an address range in the Server Manager of an earlier server version can sign in over REST only from that address. At its first start after the upgrade the server converts such a restriction into the user's own value of the **Allowed network addresses** policy (`auth.network.allowed`) -- the address or range together with `127.0.0.1` and `::1` -- and checks it as that policy, at sign-in and on every request that carries a bearer token, long-lived API tokens included (see **Sign-Ins and Requests Follow the Server's Address Policy** below). A sign-in it refuses is answered:

- **`POST /auth/login`** (every `auth` method, including Negotiate): the check runs once the account is known -- with `standard` and `sspi` before the password is checked, with `azure`, `oidc` and Negotiate once the token or the Windows sign-in was accepted -- and before the account's client platform, the scope check and two-factor authentication. A refusal answers what the same request gets for an account the server does not know: `401` with `error.code = 401` and, for `standard` and `sspi`, "Logon failure: unknown user name or bad password." (see the table in **A Sign-In Method the Account May Not Use Is Answered Like an Unknown Account**). It counts towards the IP lockout (`429`), not against the account.
- **`POST /auth/webauthn/complete`**: the check runs after the passkey assertion is verified, before the admin-scope check, the account's client platform and the token. A refusal answers `401` with `error.code = 401` and "Authentication failed.", the passkey sign-in's one answer to every refusal. It counts towards the IP lockout (`429`).

The address compared is the connection's peer address, so behind a reverse proxy it is the proxy's address. An IPv4 client reported as `::ffff:a.b.c.d` is matched as `a.b.c.d`. A client on the server computer itself passes the converted value through its `127.0.0.1` and `::1`, as long as the list keeps them. The value is changed on the user's *Policies* tab in the Server Manager, and through `PATCH /admin/users/{id}/policy`. The server log names the policy setting, its scope and the address, and so does the audit record of the refused sign-in.

!!! warning "Behavior change for clients"
    A `401` from `POST /auth/login` or `POST /auth/webauthn/complete` is a refused sign-in; do not retry it automatically. Always match the numeric code, never the localized message.

#### Sign-Ins and Requests Follow the Server's Address Policy (Behavior Change)

The server's **Allowed network addresses** policy (`auth.network.allowed`, set in the Server Manager under *Policies* for the server, a group or the user) lists the addresses from which an account may sign in and send requests: single IPv4 and IPv6 addresses, networks written as a prefix (`10.0.0.0/8`, `2001:db8::/32`) and ranges (`192.168.1.10-192.168.1.50`). Not set, as it is by default, it restricts nothing; an empty list allows no address. It applies in `client` and `admin` scope alike, to every account.

- **Sign-in.** `POST /auth/login` with every `auth` method, Negotiate included, and `POST /auth/webauthn/complete` check the policy, the account's converted IP restriction included (above): a refusal gets the `401` the same request gets for an account the server does not know, counted towards the IP lockout (`429`). A value enforced at server scope, which no group or user value can widen, is checked earlier, before the account is looked up: before the user name, password, token or passkey is looked at -- on `POST /auth/webauthn/begin` too --, so every user name gets the same answer; with Negotiate once the Windows handshake has completed, answered as for a Windows account that matches no Password Depot user. Every other refusal comes once the account is known, with `standard` and `sspi` before the password is checked. No address refusal is counted against an account. The policy is checked before the server's **Second sign-in of the same user** policy (`session.concurrent`), so a sign-in refused for its address ends none of the account's other sessions and is answered with this refusal alone.
- **Every request.** Every request that carries a bearer token -- session tokens and long-lived API tokens alike -- is checked again against the address that request comes from, so that a change of the policy, or a token used from another address, applies from the next request. `POST /auth/logout` with a session token is not checked: it only ends the session. A refused request answers `401` with `error.code` `401` and "Access token is invalid or expired.". The check runs once the token is known to be valid -- after its signature, the account's status, the client platform, the token's expiry and inactivity window and, for an API token, whether it is still registered are checked -- and before the request counts as activity: a refused request does not extend the session. It does not count towards the IP lockout, and it does not revoke the token, which is accepted again from an allowed address while its session lasts.

The address compared is the connection's peer address, never a header such as `X-Forwarded-For`: behind a reverse proxy it is the proxy's address. An IPv4 client reported as `::ffff:a.b.c.d` is matched as `a.b.c.d`. The policy has no exception for a client on the server computer itself: `127.0.0.1` and `::1` pass only where the list allows them. The actual reason is recorded for administrators: the server log names the policy setting, the scope and the address, and so does the audit record of a refused request and of a refused sign-in, with every `auth` method and with a passkey; a sign-in with `auth: "negotiate"` or a passkey that a value enforced at server scope refuses is recorded in the server log alone.

!!! warning "Behavior change for clients"
    A `401` "Access token is invalid or expired." can also mean that the request came from an address the policy does not allow, and a new sign-in from that address is refused as well. Treat it as the end of the session, show the sign-in's `error.message`, and do not retry automatically. Match the status and code, never the message, which is localizable.

#### Password Changes End the Account's REST Sessions (Behavior Change)

When a user's password is changed, that user's REST session tokens stop working immediately -- with `POST /me/password` all of them but the calling session's. The next request with any of them returns `401` ("Access token is invalid or expired."):

| Password change | The account's REST session tokens |
|-----------------|-----------------------------------|
| `POST /admin/users/{id}/password` | Invalidated |
| Password changed or reset in the Server Manager | Invalidated |
| Password changed by the user in the Windows client | Invalidated |
| `POST /me/password` | The calling session stays valid after the `204`; the account's other REST sessions are invalidated. Made with a long-lived API token, the change invalidates all of the account's REST sessions |

Long-lived API tokens are not affected by any password change, and neither are trusted devices (see **Trusted Devices for Two-Factor Sign-In** below).

!!! warning "Behavior change for clients"
    If a session that was working starts returning `401`, sign in again -- the password may have been changed elsewhere.

#### New Passwords Follow the Server's Account Password Policies (Behavior Change)

The server's account password policies, set in the Server Manager under *Policies* for the server, a group or the user, decide which new password an account accepts and how long a password may be used. None of them is set on a new installation, and a policy that is not set refuses nothing. They apply on every route that sets an account's password -- `POST /me/password` once the current password is accepted, `POST /admin/users/{id}/password`, `POST /admin/users` with `new_password`, and the Server Manager and the Windows client alike --, always the policies that apply to the account whose password is set, with the groups the same request gives it: for a new user the groups in its `member_of`, for a change of a user's groups and password in one step in the Server Manager the new groups. They are the only rules the server applies to an account password: the master-password rules of the client security policies, which earlier servers apply to it where they are active, no longer do. On a server upgraded from an earlier version whose client security policies were active, the first start of Server 20.0.0 sets **Account password: minimum length** and **Account password: minimum character groups** at the server level, enforced, from the length and the number of character groups their master-password rules required. The characters are counted as described below, so a password with letters outside ASCII or characters outside the Basic Multilingual Plane can be judged differently than by the client security policies.

| Policy | Effect on a new password |
|--------|--------------------------|
| **Account password: character groups** (`account.password.classes`) | It must hold a character of every listed group: `lowercase`, `uppercase`, `digits`, `symbols`. |
| **Account password: minimum character groups** (`account.password.min_classes`) | It must hold characters of at least this many of the four groups (1 to 4). |
| **Account password: minimum length** (`account.password.min_length`) | It must have at least this many characters (0 to 256). |
| **Account password: history** (`account.password.history`) | When the account changes its own password, it must differ from the account's last passwords, this many of them, the current one included (0 to 24). |
| **Account password: minimum age** (`account.password.min_age`) | The account may change its own password again only once this time has passed since the last change (up to 365 days). |
| **Account password: maximum age** (`account.password.max_age`) | Once this time has passed since the last change (1 to 730 days), the account must change its password. |

- **Characters.** A character is one Unicode code point, so a pair of UTF-16 surrogates counts once. Its group is its Unicode category: uppercase and titlecase letters are `uppercase`, lowercase letters `lowercase`, decimal digits `digits`, punctuation and symbols `symbols` -- over ASCII the same groups as the client security policies. A letter without case, a mark, a space or a control character counts towards the length and belongs to no group.
- **History.** When an account's password is set, the server keeps the password it replaces as an Argon2id hash, never the password itself, where the history policy that applies to the account asks for it, and keeps only as many previous passwords as that policy needs: its number less one, since the number includes the current password. Where no history policy applies, it keeps none. Every route that sets a password keeps the one it replaces, the administrators' routes included. The new password is compared with them only when the account changes its own password, on the same routes as the minimum age below; an administrator setting another account's password is not compared with the history. When the policy that applies to an account comes to need fewer -- it is lowered or removed, or the account moves to other groups --, the previous passwords it no longer needs are removed at the next automatic save of the server's configuration. Passwords replaced before the history policy applied to the account are not known; the password that is current when the policy starts to apply is kept once it is replaced.
- **Minimum age.** It binds the account's own change only: `POST /me/password`, a change in the Windows client, and an administrator setting their own password in the Server Manager. An administrator setting another account's password is not held to it, and neither is a change once the maximum age has passed or while the account must change its password (`must_change_pass`). It counts from the last time the password was set, by any route; a password not set since the server was upgraded to 20.0.0 is not held to it.
- **Maximum age.** It counts from the last change of the password by any route; for a password last set before Server 20.0.0, from the first start of Server 20.0.0. An expired password still signs in: `POST /auth/login` answers as before, and `GET /me` answers `must_change_pass: true` until the password is changed, without the stored flag being set (the `/admin/users` reads show the stored flag); the session is held to the change as for the stored flag (see [Password Change Required](api-reference/authentication.md#password-change-required)). This holds in a session that a password sign-in (`auth: "standard"`) opened, for an account that may change its password itself -- not with `cannot_change_pass`, and not for a super-administrator; a session opened with another `auth` method or with a passkey, and a long-lived API token, read the stored flag. The Windows client is asked to change the password at such a sign-in, as for an account that must change it; a Server Manager sign-in is not.
- **Well-formed text and Unicode NFC.** A new password must be well-formed Unicode text: one that holds a UTF-16 surrogate outside a pair is refused with `400` on every route that sets an account's password, and nothing is changed; a sign-in with such a password is answered as one with a wrong password. A password set on Server 20.0.0, or used for a password sign-in on a Server 20.0.0 that is not a mirror server, is compared in Unicode NFC, so its composed and decomposed forms are the same password; a password set on an earlier server and not used for a password sign-in since is compared as it was typed.

A refused password answers `400` with `error.code` `400`: `error.message` starts with the line in the server's language with which earlier servers refuse a password the client security policies do not admit, and names each rule the password breaks on a line of its own -- the setting, the scope that set it and the rule's value, for example "The policy setting account.password.min_length, as set at the server, requires at least 12 characters; the password has 8.". The lines are separated by CR LF. Nothing is changed by a refused request; `POST /admin/users` creates no user.

A session token that a sign-in with `auth: "standard"` issued carries the claim `amr: ["pwd"]`, which marks the sessions in which `GET /me` reports an expired password (see [Token Structure](api-reference/authentication.md#token-structure)).

See [Password Rules](api-reference/users.md#password-rules).

!!! warning "Behavior change for clients"
    A password a server accepted before can be refused with `400`. Show `error.message` with its line breaks and let the user choose another password; do not retry automatically. Match the status and code, never the message, which is localizable. After a sign-in, read `must_change_pass` from `GET /me` and offer the password change when it is `true`.

#### Client Address Recorded and Applied During Sign-In (Behavior Change)

The server takes the client's address from the connection at the start of every REST request, before authentication. Requests that carry no access token are therefore attributed to the address they come from:

- **Audit:** in `GET /admin/audit`, these records carry the client address in `actor.ip`: the sign-in, two-factor and lockout records written while handling `POST /auth/login`, the sign-in records of the passkey sign-in (`POST /auth/webauthn/begin` and `/auth/webauthn/complete`) and the alert records it fires, and the records for the anonymous `/shared/` page.
- **IP lockout:** a wrong two-factor code on `POST /auth/login` (answered with `460`) counts towards the IP lockout for the client's address; a `tfatoken` the server does not accept does not. Once the limit is reached, further requests from that address are answered with `429` and a `Retry-After` header.
- **Super-administrator cooldown:** when failed sign-ins to the built-in administrator account reach the number the server's lock-out policy (`auth.lockout.threshold`) sets, `standard` and `sspi` sign-ins to super-administrator accounts from that address are refused for an hour, also with the right password, with the `401` "Logon failure: unknown user name or bad password." that a wrong user name or password gets, and the account's count starts again; the built-in administrator account itself is never disabled. Other super-administrator accounts are disabled at that number like any other account; see **Client Platforms, Account Lock-Out and a Second Sign-In Follow the Server's Policies** below.
- **Concurrent sessions:** the server's **Second sign-in of the same user** policy can refuse a second session. Then a REST sign-in is refused with `401` and `error.code` `4015` while the account has a client session over the classic protocol (for example the Windows client), also when it comes from that session's address: a REST sign-in is another client, never that session reconnecting. See **Client Platforms, Account Lock-Out and a Second Sign-In Follow the Server's Policies** below.

!!! warning "Behavior change for clients"
    Clients behind one shared address (NAT, reverse proxy) share one lockout counter and one super-administrator cooldown. Do not retry a rejected two-factor code automatically.

#### Error Codes 4012 and 4013 for E-mail Two-Factor Failures

When a user's effective two-factor mode is `email`, `POST /v2.0/auth/login` answers a server-side e-mail failure with HTTP `401`. The `error.message` is the same as before, and `error.code` carries a distinct sub-code:

| Condition | HTTP | `error.code` | Constant |
|-----------|:----:|:------------:|----------|
| The server cannot send e-mail: no SMTP server is configured, its e-mail sender stopped after repeated connection failures (until the service is restarted), or the code e-mail could not be handed to the sender | `401` | `4012` | `PD_ERRCODE_2FA_EMAIL_SEND_FAILED` |
| The account has no e-mail address | `401` | `4013` | `PD_ERRCODE_2FA_EMAIL_MISSING` |

If no SMTP server is configured or the e-mail sender has stopped, and the account also has no e-mail address, `4012` is returned. Either sub-code can also answer a request that already carries `tfacode`. With no SMTP server configured, such a login answers `4012` and does not issue the `460` code challenge. Invalid credentials still return `401` with `error.code = 401`. The status and `error.code` of the 2FA challenges (`459`, `460`), the FIDO2 `409` and the second-password `403` / `4031` are unchanged.

Neither `4012` nor `4013` counts towards the IP lockout (`429`), on the REST API or on the classic client protocol. Both are reported only after the sign-in credentials (password, Windows sign-in or identity token) were accepted and, with `"scope": "admin"`, after the Server Manager access check. Each attempt is still logged and alerted as a failed login.

**Client guidance:** detect the conditions by `HTTP status == 401 && body.error.code == 4012` and `== 4013`. In both cases, advise contacting the administrator and do not retry automatically. This also applies when the request carried a `tfacode`: do not report it as a wrong code. Treat a plain `401` as before. Do not infer a reason from a sub-code you do not recognise: show a neutral sign-in failure, never "wrong password". Always match the numeric code, never the localized message. Servers before 20.0.0 send `error.code = 401` instead, and with no SMTP server configured they issue the `460` challenge to an account that has an e-mail address.

#### Error Codes 4015 and 4017 for Sign-In Refusals

Two sign-in refusals carry a sub-code of their own in `error.code`; the HTTP status and `error.message` are those of the same refusal without it:

| Condition | HTTP | `error.code` | Constant |
|-----------|:----:|:------------:|----------|
| The account is signed in elsewhere: it has a session over the classic protocol (for example the Windows client) and the server's **Second sign-in of the same user** policy refuses another session, or it has a Server Manager session -- `POST /auth/login` with every `auth` method, `POST /auth/webauthn/complete`; with `auth: "negotiate"` and on the passkey sign-in only where a value of that policy set for a group or the user refuses another session or ends it | `401` | `4015` | `PD_ERRCODE_ALREADY_SIGNED_IN` |
| The sign-in method is switched off on the server for every account: the **Allowed sign-in methods** value enforced at server scope leaves it out -- `POST /auth/login` with `standard`, `sspi`, `azure`, `oidc` or `negotiate` | `401` | `4017` | `PD_ERRCODE_SIGN_IN_METHOD_OFF` |
| The same for passkey sign-in (`webauthn`) -- `POST /auth/webauthn/begin` | `400` | `4017` | `PD_ERRCODE_SIGN_IN_METHOD_OFF` |

`4015` is reported only after the sign-in has proven the account -- once its second factor is verified, or, where none is asked, once its password, identity token, Windows sign-in or passkey was accepted --, so a wrong password, token or code never receives it. It does not count towards the IP lockout (`429`) or against the account, and is still logged, alerted and recorded as a refused sign-in.

`4017` is reported before the user name, password, token, identity provider or Windows sign-in is looked at: every request with that method receives the same answer, whatever the user name. It counts towards the IP lockout (`429`).

A sign-in method or an address that the policies do not allow for one account, a group or a user, a disabled account and invalid credentials are still answered with `error.code` `401` and no sub-code.

**Client guidance:** detect the conditions by the HTTP status and `body.error.code`. For `4015`, tell the user that the account is signed in elsewhere and should be signed out there first; for `4017`, offer another sign-in method or advise contacting the administrator. Do not retry automatically, and match the numeric code, never the localized message.

#### Trusted Devices for Two-Factor Sign-In

`POST /v2.0/auth/login` can trust the device a client runs on, so that later logins from it need the password (or identity token) but no two-factor code. Trusted devices form one list per user, shared with the Password Depot Windows client.

- **`trust_device`** (boolean, optional, default `false`) asks the server to trust the device. When it comes with a `tfacode` that verifies in the same request and the server allows trusted devices for this sign-in, the `200` carries `tfatoken` and `tfatoken_expires_at` (UTC, advisory) beside `access_token`. The token is opaque, not a JWT and never a Bearer credential, and it is returned only this once.
- **`tfatoken`** (string, optional, at most 128 characters) in a later login stands in for `tfacode`. The password, or the identity token for `oidc` and `azure`, is still required. An accepted token completes the login with `200` and no `tfatoken`: no new token is issued, and the lifetime still runs from when the code was entered. A token the server does not accept is treated as if none had been sent -- `460` asks for the code (with e-mail two-factor authentication a new code is sent), or `459` asks for the authenticator app to be activated -- and it does not count towards the IP lockout (`429`) or the account's failed-login count. With both `tfatoken` and `tfacode`, the token is tried first.
- **`error.trust_device_possible`** (boolean) is always present in `459` and `460` from `/auth/login`. It is `true` when the second factor asked of the user is the authenticator app (TOTP) or e-mail, the trusted-device period that applies to the user is not `0`, the login is not `"scope": "admin"`, and the server is not a mirror server. The HTTP status, `error.code` and `error.message` are unchanged.
- **Validation.** `trust_device` must be a JSON boolean and `tfatoken` a JSON string; `null`, and an empty `tfatoken`, mean absent. Any other JSON type, a longer `tfatoken`, or either key sent twice answers `400`, which does not count towards the IP lockout.
- **Where it applies.** The authenticator app once it is activated, and e-mail codes; with e-mail, an accepted token works even while the server cannot send e-mail (no `4012` / `4013`). Before the authenticator app is activated a token is not accepted, and the first verified code sent with `trust_device: true` both activates the app and issues a token. A FIDO2 second factor still answers `409`; no token is issued or accepted for it. In `admin` scope, and when no second factor is asked of the user, `trust_device` and `tfatoken` are ignored. `standard`, `sspi`, `azure` and `oidc` sign-ins support trusted devices; with `negotiate` the members must be in the body of the request that completes the handshake, as `tfacode` must. Passkey sign-in needs no second factor and never issues or reads a token. A mirror server accepts the tokens the primary server issued and issues none.
- **Lifetime and revocation.** A token is accepted for the trusted-device period that applies to the user, counted from when it was issued: the server's **Trusted devices: period without a second factor** policy (`auth.trusted_device.max_age`), 20 days by default and at most 100 days (see **The Second Factor and the Trusted-Device Period Follow the Server's Policies** below). The server applies the period at each login, so lowering it shortens tokens already issued and raising it lengthens them; `0` means no token is accepted or issued. **Reset 2FA** for the user in the Server Manager revokes all of that user's trusted devices, those of the Windows client and of REST clients alike, and deleting the user does too. Logout, a password change and disabling the account do not. A user has at most 10 trusted devices from REST logins; issuing another drops the oldest.

A login that sends neither `trust_device` nor `tfatoken` gets the same answers as before, apart from the new member inside `error`. Servers before 20.0.0 ignore `trust_device` and `tfatoken`. See [Trusted Devices](api-reference/authentication.md#trusted-devices).

**Client guidance:** detect support by `trust_device_possible` in a `459` or `460`, or by `tfatoken` in a `200`. Offer "trust this device" only when the user opts in and `trust_device_possible` was `true`. Key the token by server and user, and store it like a credential; on Android, encrypt it with the same Keystore key as the stored password and exclude it from backups. Discard it only when a login that sent it is answered `459` or `460`; keep it on `401`, `403`, `429` and `4012` / `4013`. Never send it as a Bearer token, and send it to no endpoint other than `/auth/login`. Ignore members of `error` you do not know.

#### The Second Factor and the Trusted-Device Period Follow the Server's Policies (Behavior Change)

`POST /v2.0/auth/login` decides whether a second factor is asked, which one, and how long a trusted device stands in for it by the server's policies alone, set in the Server Manager under *Policies* for the server, a group or the user. They replace the server's two-factor settings. An account's `two_factor_mode` is its own entry in these policies (see **`two_factor_mode` Is the User's Second-Factor Policy** below). On a server upgraded from an earlier version the policies start with the server's two-factor settings and each account's own mode, so that logins ask what they asked before.

| Policy | Effect on `POST /auth/login` |
|--------|------------------------------|
| **Require a second factor** (`auth.second_factor.required`) | On: every login of the account asks a second factor. Off by default; an account whose `two_factor_mode` is `disabled` has it off for itself. |
| **Allowed second-factor methods** (`auth.second_factor.methods`) | The second factor asked is one of the listed methods: the authenticator app (`totp`), an e-mail code (`email`) or a security key (`fido2`). Every method where it is not set. |
| **Preferred second factor** (`auth.second_factor.preferred`) | The method asked, where the allowed methods include it; the authenticator app by default. An account whose `two_factor_mode` names a method has that method as its own preference. |
| **Trusted devices: period without a second factor** (`auth.trusted_device.max_age`) | A `tfatoken` is accepted and issued for this period, counted from issue and applied at each login; 20 days by default, `0` means no token is accepted or issued. |

A value set for the user applies before one set for a group or the server, unless that one is enforced. When the allowed methods do not include the preferred method, the first allowed of the authenticator app, e-mail and security key is asked. The login then answers as it does for that second factor: `459` or `460` for the authenticator app, `460` (or `4012` / `4013`) for e-mail, and `409` for a security key, which cannot be completed over REST. `trust_device_possible` and `tfatoken_expires_at` follow the method asked and the period that applies to the user. The policies apply in `admin` scope as well; trusted devices still do not.

When a second factor is required for the account and the policies allow none of its methods, the login answers `401` with `error.code` `401` and the message "A second factor is required, but no method is allowed for this account. Contact your administrator." This answer comes only after the password or identity token was accepted and, with `"scope": "admin"`, after the Server Manager access check; a `tfatoken` does not stand in for it. It does not count as a failed attempt of the account; like a wrong password, and unlike `4012` / `4013`, it counts towards the address's failed-login limit (`429`). The server log and the audit record name the policy setting and the scope that leave no method.

A passkey sign-in (`/auth/webauthn/begin`, `/auth/webauthn/complete`) asks no second factor, also where the policies require one.

!!! warning "Behavior change for clients"
    A login that completed with the password alone can be answered `459` or `460` once the policies require a second factor, or a login that asked for the authenticator app can ask for an e-mail code: handle every second factor your client supports whenever the server asks for it. The new `401` has no sub-code of its own: it and a wrong user name or password receive the same `401` (`error.code` `401`). Show `error.message`, advise contacting the administrator when the sign-in keeps being refused, and do not retry automatically. Match the status and code, never the message, which is localizable. A stored `tfatoken` can stop being accepted before `tfatoken_expires_at` when a shorter period is set.

#### Client Platforms, Account Lock-Out and a Second Sign-In Follow the Server's Policies (Behavior Change)

The server's policies below, set in the Server Manager under *Policies* for the server, a group or the user, also decide REST sign-ins and sessions. They replace the server's Supported Clients, failed-login and **New connection from different device** settings. On a server upgraded from an earlier version they start, enforced at server scope, with the values of those settings, so that sign-ins are answered as before; the lock-out of super-administrator accounts is the exception (below).

| Policy | Effect |
|--------|--------|
| **Allowed client platforms** (`session.platforms.allowed`) | A platform must be listed. A platform the policy leaves out is refused: `403`, with `error.code` `4036` and "The Android client is disabled on this server." for Android, `error.code` `403` and the platform's message for the others. Where the value set for the user or for one of the user's groups leaves it out, the message is "The <platform> client is not allowed for your account. Please contact your administrator." By default every platform but `web` is listed. |
| **Failed sign-ins before the account is locked** (`auth.lockout.threshold`) | The account is disabled at the failed sign-in that reaches this number, 7 by default, super-administrator accounts included. Only the built-in administrator account is never disabled: its address is refused for an hour instead (the cooldown above). The failed sign-in that reaches the number is answered as every other failed one. Set to *No limit*, the policy disables no account for failed sign-ins. |
| **Second sign-in of the same user** (`session.concurrent`) | Decides a sign-in of an account that has a session over the classic protocol (for example the Windows client): refuse the new sign-in, end that session (the default), or allow both. Where it ends that session, a sign-in over the classic protocol also ends the account's REST sessions. |

**Allowed client platforms.** A value enforced at server scope refuses the platform to every account alike and is checked at login (both WebAuthn steps included), on OIDC discovery (`GET /auth/oidc`) and on every authenticated request, before the account is known. Otherwise the policy that applies to the account is checked once the sign-in has proven the account and its address is allowed -- after the password, identity token or Windows sign-in was accepted and before a second factor is asked, or after the passkey assertion was verified -- and on every authenticated request, long-lived API tokens included, so that a platform can be refused on a later request of an established session. A refused platform does not count towards the IP lockout (`429`); the server log and the audit record name the policy setting and the scope. A mirror server that has not yet received its primary server's policies after the upgrade refuses every platform.

**Failed sign-ins before the account is locked.** A wrong password with `standard` and a wrong two-factor code are counted per account; an `sspi` sign-in whose password Windows refuses counts towards the IP lockout only. The failed sign-in that reaches the number is answered as every other failed one: `401` "Logon failure: unknown user name or bad password." after a wrong password, `460` after a wrong two-factor code; the server log, the audit record and the administrators' alert name the lock-out. Once the policy has disabled an account, a super-administrator included, every request with one of its session tokens or long-lived API tokens is refused with `401` and `error.code` `401`. Its sign-ins with `standard`, `sspi`, `azure` and `oidc` are refused with the `401` an account the server does not know gets (see **Disabled Accounts Refused on Every Request** above); Negotiate and passkey sign-ins refuse every disabled account. The account stays disabled until an administrator enables it again.

**Second sign-in of the same user.** The policy applies to `POST /auth/login` with every `auth` method and to `POST /auth/webauthn/complete`. With `auth: "negotiate"` and on the passkey sign-in only a value set for a group or the user applies, never the server's, and only one that refuses the new sign-in or ends the other session. While the account has a Server Manager session, a sign-in this rule applies to is refused instead of ending that session. A refused sign-in answers `401` with `error.code` `4015` and the policy's refusal message, and it does not count towards the IP lockout (`429`). On a REST sign-in only the account's sessions over the classic protocol are taken into account, never its REST sessions, and a REST sign-in is never taken for such a session reconnecting, whatever address it comes from. Where the policy ends the other session, a sign-in over the classic protocol (for example the Windows client), a Server Manager sign-in excepted, ends every REST session of the account; a passkey sign-in over the classic protocol does so only where a value set for a group or the user ends the other session, as on the REST passkey sign-in. Where the policy refuses the new sign-in, a REST session never refuses a sign-in over the classic protocol. The policy is applied once the sign-in's second factor is verified; see **A Second Sign-In Is Decided Once the Second Factor Is Verified** below.

!!! warning "Behavior change for clients"
    A platform that works for one account can be refused for another, and an established session can be refused with `403` on a later request when the policy changes. Treat that `403` as an administrator restriction: show `error.message`, do not retry, and do not report it as wrong credentials. A sign-in can be refused with `401` and `error.code` `4015` because the account is signed in on another device; show the message and do not retry automatically. Match the status and code, never the message, which is localizable.

#### REST Sessions Follow the Server's Inactivity Policy (Behavior Change)

A REST session ends after the inactivity period of the server's **Disconnect after inactivity** policy (`session.idle_timeout`) as it applies to the user, the same period that ends the user's desktop connections, instead of after a fixed 10 minutes. The policy is set in the Server Manager under *Policies* for the server, a group or the user: from 10 minutes to 10000 minutes, or *No limit*. It is 60 minutes by default; on a server upgraded from an earlier version it starts with the server's former disconnection of inactive clients, *No limit* where that was off.

- Every authenticated request resets the timer, as before. The period is read on every request, so a shorter period set for the user applies to an open session from its next request.
- With *No limit*, a session ends after 600000 seconds (about 7 days) without a request.
- The session token's `exp` claim is the login time plus the period that applied at login, or 600000 seconds (about 7 days) where the period has no limit. The server accepts a session token after that time for as long as the session stays active within its period, so `exp` does not tell a client when its session ends.
- Long-lived API tokens are unchanged: they do not end on inactivity.

!!! warning "Behavior change for clients"
    Do not assume a fixed inactivity period. A client that signs the user out after 10 minutes without a request ends sessions the server still accepts; one that keeps a session open longer than the server's period gets `401`. Treat a `401` on an authenticated route as the end of the session and sign in again.

#### Several REST Sessions per Account (Behavior Change)

Each completed sign-in -- `POST /auth/login` with every `auth` method, and `POST /auth/webauthn/complete` -- starts a REST session of its own, and the account's other REST sessions stay valid: a second device, the Web Client beside an app, an `admin`-scope session beside a `client`-scope one.

- **Logout.** `POST /auth/logout` with a session token ends that session alone; the account's other sessions continue.
- **Inactivity.** Each session has its own inactivity period, the one of **REST Sessions Follow the Server's Inactivity Policy** above, counted from that session's own last request.
- **Limit.** An account holds at most 32 REST sessions at once, `client` and `admin` scope together. A sign-in beyond the limit ends the account's session that has gone unused the longest.
- **What ends every session of the account.** Disabling the account (a super-administrator's excepted, see **Disabled Accounts Refused on Every Request** above), a change of its password as described under **Password Changes End the Account's REST Sessions** above, a change or removal of its directory binding with `PATCH /admin/users/{id}`, repeated wrong passwords or codes on the key-store endpoints (see [Key Stores](api-reference/key-stores.md#wrong-passwords-and-codes)), a disconnect of the user in the Server Manager, a sign-in of the account over the classic protocol where the **Second sign-in of the same user** policy ends the other session (a Server Manager sign-in excepted), and a restart of the server. `POST /me/password` ends the account's other REST sessions and keeps the calling one.
- **The token.** A session token carries the new claim `sid`, which names its session; see [Token Structure](api-reference/authentication.md#token-structure). Long-lived API tokens carry no session and are unaffected.

A session token whose session has ended answers `401` with `error.code` `401` and "Access token is invalid or expired.". See [Sessions](api-reference/authentication.md#sessions).

!!! warning "Behavior change for clients"
    A REST sign-in does not end the account's other REST sessions: end a session you no longer need with `POST /auth/logout`. A script that signs in on every run should log out at the end of each run, or its oldest sessions are ended for it once the limit is reached. A `401` on an authenticated route means that the session of that token has ended; sign in again, and do not discard the account's other sessions because of it.

#### A Second Sign-In Is Decided Once the Second Factor Is Verified (Behavior Change)

The server's **Second sign-in of the same user** policy (`session.concurrent`, see **Client Platforms, Account Lock-Out and a Second Sign-In Follow the Server's Policies** above) is applied to a REST sign-in once its second factor is verified, or, where none is asked, once its credential is accepted -- with every `auth` method, `negotiate` included.

- A sign-in answered `459` or `460` ends none of the account's sessions and is not refused because of them: the policy is not applied to it yet. A sign-in refused for any reason ends none of them either.
- With the setting that ends the other session, the account's sessions over the classic protocol end once the second factor is verified. With the setting that refuses the new sign-in, it is refused then: `401` with `error.code` `4015` and the policy's message, which names the address of the other session, not counted towards the IP lockout (`429`). Such a sign-in issues no token and makes no device trusted, also where it carried `"trust_device": true` with a code that verified.
- On a REST sign-in the policy weighs the account's sessions over the classic protocol (for example the Windows client) alone. It neither ends nor counts the account's REST sessions (see **Several REST Sessions per Account** above), so a REST sign-in is never refused because of another REST session.

!!! warning "Behavior change for clients"
    A sign-in that the policy refuses is answered `401` with `error.code` `4015` after the user has entered the two-factor code. Show `error.message`, do not retry automatically, and match the status and code, never the message, which is localizable.

#### `403` for an Admin-Scope Sign-In Without a Server Role (Behavior Change)

A sign-in with `"scope": "admin"` by an account that holds no server role answers `403` with `error.code` `403`, with every `auth` method of `POST /auth/login`, as the passkey sign-in (`POST /auth/webauthn/complete`) does. It comes once the credential is accepted, before a second factor is asked; no token is issued, and the refusal counts towards the IP lockout (`429`) as a failed sign-in. See [Client vs Admin Scope](api-reference/authentication.md#client-vs-admin-scope).

!!! warning "Behavior change for clients"
    Tell this refusal from wrong credentials by the status: `403` means that the account may not use the `admin` scope. Offer the `client` scope or ask the user to contact an administrator, and do not retry.

#### Clients Below the Server's Minimum Version Are Refused (Behavior Change)

The server's **Minimum client version** policy (`session.client.min_version`), set in the Server Manager under *Policies* for the server, a group or the user, refuses clients older than the version it names, on every platform except `web`. Not set, as it is by default, it refuses nothing. A value set for the user applies before one set for a group, and a group's before the server's, unless the higher one is enforced: an enforced value is a floor that values set below it can only raise. Between several groups the highest value counts. The version compared is the one the client declares in `X-PD-Client` (`version=`) or in the login or WebAuthn-begin body (`client.version`): numbers compared one by one, a missing number counting as `0`, a pre-release (`-beta2`) below its release and build metadata (`+77`) ignored. A client that declares no version, or a version that does not read this way, is refused wherever a minimum applies. The `web` platform -- a client that declares it, or declares no platform -- and long-lived API tokens are never checked.

- **Sign-in.** `POST /auth/login` with every `auth` method and `POST /auth/webauthn/complete`. A value enforced at server scope is checked before the account is looked up (on `POST /auth/webauthn/begin` too; with Negotiate once the Windows handshake has completed); the value that applies to the account once the sign-in has proven the account, right after the **Allowed client platforms** policy and before a second factor is asked. WebAuthn complete compares the version declared at begin, and a Negotiate retry the version of the leg that was challenged.
- **Every request of a session.** A session token carries the version its sign-in declared, as the claim `client_version`, and every request made with it is compared with the policy that applies to the account at that moment, so a raised minimum refuses every request of an older client's session from its next request on, for as long as it applies. The refusal does not end or revoke the session: its token is accepted again if the minimum is lowered while the session lasts. A version in the `X-PD-Client` of a later request does not change the token's. A session token without the claim is refused wherever a minimum applies. `POST /auth/logout` is not checked.

A refused client receives `403` with the new `error.code` `4037` and a message naming the version required: "This version of the application can no longer sign in to the server. Version 20.1.0 or later is required. Please update the application.". It does not count towards the IP lockout (`429`) or against the account. The server log names the policy setting, the scope, the version required and the version declared, and so does the audit record of a refused sign-in; a refused request of an established session is recorded in the server log alone. If `X-PD-Client` and the login body both declare a version, the header's is the one compared.

See [Minimum Client Version](api-reference/authentication.md#minimum-client-version).

!!! warning "Behavior change for clients"
    Declare your application's real version in `X-PD-Client` or the login body. Treat `403` / `4037` as a request to update the application, at sign-in and on any later request: show the message, end the session with `POST /auth/logout`, which is not checked, do not retry, and do not report it as incorrect credentials. A pre-release build is below its release, so a beta of version 20.1.0 is refused by a minimum of 20.1.0. Match the status and code, never the message, which is localizable.

#### The Built-In Administrator's Password Is Checked Against the Account Password Policies (Behavior Change)

A password of the built-in administrator set with the server's key tool (`pd_keys`) -- when the key tool creates or upgrades the server's key stores, and with `pd_keys password` -- is not checked against the server's account password policies when it is set; a password set in the Server Manager is. The server checks a password set with the key tool at the account's next password sign-in against **Account password: character groups** (`account.password.classes`), **Account password: minimum character groups** (`account.password.min_classes`) and **Account password: minimum length** (`account.password.min_length`) as they apply to the built-in administrator. Not set, as they are on a new installation, they refuse nothing. A password that meets them is accepted and not checked again.

A `standard` sign-in of the built-in administrator with the right password that does not meet them receives `403` with the new `error.code` `4038` and a message that names the Server Manager and `pd_keys password`: "The password of the built-in administrator does not meet the server's password policies. Sign in with the Server Manager to set a new one, or run "pd_keys password" on the server.". No token is issued and no second factor is asked. It does not count towards the IP lockout (`429`) or against the account. The server log and the audit record of the refused sign-in name the policies not met. A wrong password is answered `401` as before. The built-in administrator's password is changed or reset with `POST /admin/key-stores/super-admin-password` (see [Key Stores](api-reference/key-stores.md#change-or-reset-the-super-administrator-password)) or in the Server Manager.

See [Error Responses](api-reference/authentication.md#error-responses) and [Password Rules](api-reference/users.md#password-rules).

!!! warning "Behavior change for clients"
    Treat `403` / `4038` as a request to replace the built-in administrator's password, in the Server Manager, with `pd_keys password` at the server, or by a Security Officer with `POST /admin/key-stores/super-admin-password`: show the message, do not retry, and do not report it as incorrect credentials. Match the status and code, never the message.

#### Long-Lived API Tokens Follow the Server's API Token Policies (Behavior Change)

The server's API token policies, set in the Server Manager under *Policies* for the server, a group or the user, govern the long-lived API tokens of an account, administrators' tokens included -- the values that apply to the account the token belongs to, never to the administrator who created it. Not set, as they are by default, they change nothing.

| Policy | Effect |
|--------|--------|
| **Allow API tokens** (`auth.api_tokens.allowed`) | Off: every long-lived token of the account is refused, and no new one can be created for it. |
| **API tokens: maximum lifetime** (`auth.api_tokens.max_lifetime`) | 1 to 730 days. A token is refused once this time has passed since it was created, and a new token's expiry is cut to its creation time plus this time. |

Both are checked on every request made with a long-lived token, `POST /auth/logout` included, against the values that apply at that moment, so switching tokens off ends every existing token of the account and lowering the maximum lifetime ends the tokens older than it. A token they end receives `401` with `error.code` `401` and "Access token is invalid or expired.", as a revoked token does; it is not revoked, and is accepted again once the policies allow it, until its own expiry. The check comes after the token is known to be registered and not revoked and before the **Allowed network addresses** policy; a refused request is not recorded as the token's last use and does not count towards the IP lockout (`429`). The server log and the audit record name the policy setting and the scope.

When a token is created in the Server Manager, the server refuses it where **Allow API tokens** is off for the account and cuts its expiry to the maximum lifetime that applies, which the Server Manager then shows; where none applies, the expiry is at most 730 days after the creation. The token's `exp` claim is always the expiry the server stored.

See [Token Lifetime](api-reference/authentication.md#token-lifetime).

!!! warning "Behavior change for clients"
    A long-lived API token can stop working before its expiry date with `401`. An automated client cannot sign in again with it: report the `401` to the administrator and do not retry in a loop.

#### A Long-Lived API Token's Scope Fits Its Account

The server refuses to create a long-lived API token whose scope does not fit the roles of the account it belongs to: the admin scope for an account without a server role, and the client scope for a Super Administrator. The Server Manager offers only the scope that fits, and lists a token whose scope no longer fits, for example after the account's last server role was removed, as *Not usable*. Every request made with such a token is refused, `403` for an admin-scope token of an account without a server role and `401` for a client-scope token of a Super Administrator, and is not recorded as the token's last use. See [Token Lifetime](api-reference/authentication.md#token-lifetime).

#### The User's Policies in the Sign-In Answer and at `GET /me/policy` (Behavior Change)

The server delivers the policies that apply to the signed-in user to the user's own sessions as one JSON document, the client policy bundle: the people-side settings an app applies -- those of users, not of databases and folders -- and the account password rules, as far as the server, one of the user's groups or the user sets them, each with its value, where the value comes from and whether it is enforced. It is an API capability: the server issues it. Password Depot for Windows (Corporate Edition) takes the same bundle over its own connection to the server, not through the REST API, and the other Password Depot apps do not apply it.

- **`GET /me/policy`** returns the bundle of the session's own account, in every session -- client or admin scope, long-lived API tokens included -- and on a mirror server too, with `Cache-Control: no-store` and no `ETag`. A further path segment answers `404`, another method `405` with `Allow: GET`, and `500` means the server issues bundles but could not issue this one, never that no policy applies.
- **The sign-in answer.** A successful client-scope sign-in -- `POST /auth/login` with every `auth` method, and `POST /auth/webauthn/complete` -- carries the bundle of the session it opens as the member `policy`, after `access_token` and the trusted-device fields, which are unchanged. An admin-scope sign-in and every answer that issues no token carry none; where the server cannot issue the bundle, the sign-in succeeds without the member.
- **The bundle.** `type` (`pd-policy-bundle`), `v` (`1`), `server` (the server's id), `incarnation` and `serial` (the count of policy changes, which also moves when a change of the users and groups can alter what applies), `user`, `session` (`platform`, `declared`, and the declared version as `client`), `issued`, `not_after` (`issued` plus the user's **Offline copies: access limit** policy, seven days where nothing sets it), `people` and `critical` (always empty on this server version). Each setting in `people` carries `v`, `merge`, `locked`, `src` -- the server, the user, one group or several groups, with the groups' names -- `by` and `on_unknown`, and `bound` with `lock` where a default below an enforced value made the value stricter. `people` holds the live settings whose registry `sides` include `people` and whose `enforced_by` is `client` or `server+client`, and the account password rules; settings that only the server applies and the settings of databases and folders are never in it. A setting of that set that nothing sets is absent and resolves to its product default, which the bundle does not carry; a member that is absent is not set. The server writes it compactly; the `policy` member is written the same way as the body of `GET /me/policy`, each answer an issue of its own with its own `issued`, `not_after` and `session`. `serial` and `incarnation` are compared for equality only, and an equal pair does not promise an equal bundle: the newest bundle replaces the older ones as a whole.
- **Session tokens** carry the new claim `client_declared` where the sign-in named its platform; the bundle's `session.declared` reads it.

See [Policies for Clients](api-reference/client-policy.md).

!!! warning "Behavior change for clients"
    The answer of a client-scope sign-in has a new member. A client that refuses members it does not know must accept `policy`. The shape of the bundle can still gain members: ignore the members you do not know. Detect the feature by `policy` in a client-scope sign-in answer, or by `GET /me/policy` answering `200` with `type` `pd-policy-bundle`; `404` there means the server issues no bundle, while `500` means that it could not issue one at that moment, never that no policy applies.

#### A Sign-In Body Sent as a Form Answers `400` (Behavior Change)

`POST /auth/login` answers a body sent as a form (`application/x-www-form-urlencoded`) with `400` and `error.code` `400` ("Malformed JSON request body."), as the other endpoints that read a JSON body do, and the answer does not count towards the IP lockout (`429`). Send the body as `application/json`. A sign-in without a body, the retry of a Negotiate sign-in, is not refused this way. See [Login](api-reference/authentication.md#login).

#### The Server's Final Token on a Negotiate Sign-In

A Negotiate sign-in (`POST /auth/login` with `auth: "negotiate"`) that completes with `200` carries the header `WWW-Authenticate: Negotiate <token>` where the server's security context produced a final token, as [RFC 4559 &sect;4.1](https://datatracker.ietf.org/doc/html/rfc4559#section-4.1) allows: the server's last SPNEGO token, base64-encoded like the tokens of the handshake. A client that wants to authenticate the server (mutual authentication) passes it to its GSS-API or SSPI security context (`gss_init_sec_context`, `InitializeSecurityContext`) as the server's last token, and treats the response as unverified if its context then reports a failure. A `200` without the header completes the sign-in as well. The body of the `200` is the same as with every other `auth` method.

**Client guidance:** a client that does not need mutual authentication ignores the header. See [`negotiate`](api-reference/authentication.md#negotiate).

### Administration and Permissions

#### Admin Reads of Users, Groups and Databases Limited to What You Manage (Behavior Change)

Reading a single object in the admin section applies the same filter as the corresponding list. An object you cannot manage answers `404`, exactly like an id that does not exist: same status, `error.code` = `404` and the same message.

| Route | Readable by | Otherwise |
|-------|-------------|-----------|
| `GET /admin/users/{id}` | server administrators, super-administrators and user administrators: every user. Group administrators: users who are members of a group they administer, directly or through a nested group at any depth. | `404` "The server cannot find the user account specified." |
| `GET /admin/groups/{id}` | server administrators, super-administrators and user administrators: every group. Group administrators: the groups they administer and the groups nested within them at any depth. | `404` "The server cannot find the group specified." |
| `GET /admin/databases/{id}` | server administrators and super-administrators: every database. Database administrators: databases whose `db_admins` lists them. | `404` "The server cannot find the file specified." |

A group or database administrator needs the corresponding server role. Being listed in a group's administrators, or in a database's `db_admins` directly or through a group, is not enough on its own. Membership or nesting through a disabled group does not count. On each route, a caller who holds none of the roles in that row gets `404` for every id. Messages are shown with their English defaults and are localized by the server.

!!! warning "Behavior change for clients"
    A `404` from these routes means the object does not exist or is not one you manage. Do not treat it as proof that the object was deleted. Read the corresponding list (`GET /admin/users`, `GET /admin/groups`, `GET /admin/databases`) to find the objects available to you. Always match the status and numeric `error.code`, never the localized message.

The list routes, the other admin methods on these resources and the client-scope routes (`GET /users/{id}`, `GET /groups/{id}`, `GET /databases/{id}`) are unchanged.

#### Permission Rows Visible to Database Administrators and Their Issuer (Behavior Change)

`GET /admin/databases/{db}/permissions` returns every permission only to callers who manage the database. These are server administrators, super-administrators, and whoever the database's `db_admins` lists. Any other admin-scoped caller gets only the permissions it issued, meaning those whose `issuer_id` is the caller's own user ID. `total` counts only the permissions the caller can see, and `offset` / `limit` page through that filtered set, in the order of `id`. A caller that issued none gets `200` with an empty `data` array and `total` of `0`.

`GET /admin/databases/{db}/permissions/{id}` returns `404` unless the caller manages the database or issued the permission. This is the same response as for a permission ID that does not exist. A caller that created permissions, for example to give others access to entries, can list and read them as long as it uses an admin-scoped session.

#### Permission Updates Name a Known Principal, and `seal_status` Changes Need the Right to Seal (Behavior Change)

- **A known principal.** `PATCH /admin/databases/{db}/permissions/{id}` answers `404` when `principal_id` names no user or group of the server, as `POST` does, and the permission is not changed.
- **`seal_status`.** A `PATCH` that changes `seal_status` -- to any value, `0` included -- answers `403` with `error.code` `403` unless the caller is the permission's issuer, manages the database, or holds seal permission on every entry and folder that the permission names in `entry_allow`, as stored and as the request would leave it (on the database itself when it names none the database holds). A `PATCH` that leaves out `seal_status`, or sends the stored value, is not affected. The check comes after the `404` for an unknown `principal_id` and before the checks of the rights the permission grants; a request answered `403` leaves the permission unchanged.

See [Update Permission](api-reference/permissions.md#update-permission).

!!! warning "Behavior change for clients"
    Send `seal_status` only to change it; otherwise leave the key out, or send the value `GET` returned. A seal approver who may not seal the permission's items cannot change it. Match the status, never the message.

#### Permissions Only Give Rights (Behavior Change)

A permission gives rights and takes none away. What a principal holds on an entry is the sum of what the permissions of the principal and of its groups give there and on the folders above it. A folder or entry that has its own permissions takes nothing from the folders above it.

- **`deny` and `entry_deny`.** Responses always show them empty. A request that names a right in either answers `400`; an empty list, or leaving the member out, is accepted.
- **Usage rights.** `print`, `export`, `save`, `auto_complete`, `addon_fill`, `addon_offer` and `sync` are set by policy, in the Server Manager under *Policies*. They never appear in a permission, and a request that names one in any list answers `400`.
- **An element that would narrow.** An element of `entry_allow` that would give less than an element above it in the same permission answers `400`.

See [Refused Requests](api-reference/permissions.md#refused-requests).

!!! warning "Behavior change for clients"
    Take `deny`, `entry_deny` and the usage rights out of the requests you send. To narrow what someone holds, remove the right, or give the object its own permissions in the Server Manager. Match the status, never the message.

#### The Rights of a Permission Build on Each Other (Behavior Change)

A list of rights that do not build on each other answers `400`, and the message says which do not fit: `update` and `share` need `read`, `second_pass` needs `update`, `seal` needs `share`. An element of `entry_allow` needs `use`. In `allow`, `use` stands alone or with `read`: `use` with another right and without `read` answers `400`. A list or an element that repeats what the permission shows is always accepted, so a permission read with `GET` can be sent back as it is, and sending it back changes nothing.

#### `use` in `allow`, and a List Without It (Behavior Change)

- **`use` alone** puts the database in the principal's list and opens it; no entry or folder is reached through it. It is accepted with or without `entry_allow`. A `PATCH` that sets `allow` to `use` alone takes away what the permission gave at the database level beyond that.
- **A list without `use`,** the empty list included, opens nothing. It answers `200`: what the permission gave at the database level goes, and the entry-level rights stay and wait until a permission opens the database for the principal.
- **A permission left with no rights is gone.** The `PATCH` answers `200` with the permission as requested, and a later `GET` or `PATCH` of its `id` answers `404`.
- **A permission that would give nothing is not created.** A `POST` without `use` in `allow` and without `entry_allow` answers `400`.
- **Dates.** Where a request names a date, a `valid_until` that is not after `valid_from`, or that lies before 1970, answers `400`.
- **`PATCH` changes the members it names.** Each one replaces that member as a whole: an element left out of `entry_allow` is removed. Dates and `principal_id`, when named, apply to the whole permission.

See [Rights Values](api-reference/permissions.md#rights-values) and [Update Permission](api-reference/permissions.md#update-permission).

#### Who May Change a Permission That Administers the Database (Behavior Change)

- A permission whose `caps` holds `manage` can be changed or deleted only by an owner of the database or a server administrator, and one whose `caps` holds `own` only by an owner; otherwise the request answers `403`.
- A change or a delete that would leave the database without an owner whose ownership has no end date answers `409`.
- The **Access granted to oneself by managers and administrators** policy (`access.self_grant`, set in the Server Manager under *Policies*) applies to a server administrator or database administrator who gives themselves, or a group they belong to, more than they hold: at **Forbidden** or **Needs approval** the request answers `403`.
- A permission written in the Server Manager can be changed or deleted only by those who manage the database.

See [Authorization](api-reference/permissions.md#authorization).

#### Deleting a User Who Owns a Database (Behavior Change)

`DELETE /admin/users/{id}` does not delete a user who is the only owner of a database -- the only one whose ownership has no end date: it answers `409` with a message that names the database, and nothing is changed. Make someone else an owner of that database first. The user's own private database is the exception: it is deleted with the user where the server is set to delete private databases with their accounts, and otherwise stays without an owner; a server administrator can take it over in the Server Manager. See [Delete User](api-reference/users.md#delete-user-admin).

#### Permissions of a Deleted User or Group Are Removed (Behavior Change)

When a user or group is deleted -- with `DELETE /admin/users/{id}`, `DELETE /admin/groups/{id}`, in the Server Manager or by a directory synchronization --, the server removes its permissions in each database on its own and records each removal in the audit trail: shortly after the deletion, or, in a database the server has not opened since it started, shortly after it next opens it. Once removed, they are no longer listed or returned, and `GET` or `PATCH` of such a permission's `id` answers `404`. A permission of a user or group the server does not know, but that was not deleted, stays. See [Permissions](api-reference/permissions.md).

#### `db_admins` Lists Who Administers the Database (Behavior Change)

`db_admins` lists the users and groups whose right to administer the database counts now, owners included, sorted by ID. The new read-only `db_owners` lists the owners among them. A list sent back unchanged changes nothing. A change of the list needs a server administrator, or an owner of the database who holds the Database Administrator role (`403` otherwise); an ID that names no user or group answers `404`, and an owner stays on the list (`403`; ownership is transferred in the Server Manager). A user or group taken off loses the right to administer the database and keeps everything else they hold on it. `db_supervisors` and `include_server_supervisors` are unchanged.

The list is written after the other members of the request. If that write is refused, the request answers the error and the other members have been changed; sending the request again changes only the list. See [Changing `db_admins`](api-reference/databases.md#changing-db_admins).

#### New Members of a Permission, and Its `id` (Behavior Change)

The full representation of a permission carries the read-only members `level`, `caps` and `origin`, and each element of `entry_allow` carries `level`, `caps`, `origin`, `own_permissions`, `valid_from` and `valid_until`. They say exactly what the permission gives, including what the rights tokens cannot show. A permission's `id` is a string and not always a UUID. The list of permissions is ordered by `id`.

#### A Change of a Permission Needs Its Audit Record (Behavior Change)

A change of a permission or of `db_admins` is recorded in the audit trail before it is made. Where the record cannot be written, the request answers `503`, and the permission or the list is not changed. A request that also changes other members of the database has changed those already: see [Changing `db_admins`](api-reference/databases.md#changing-db_admins).

#### Permissions Issued by Users, and Seals, Are Deprecated

Permissions issued by a user who does not manage the database -- with the Grant Access wizard of the Windows client or over the permission routes -- and seals work as described in Server 20.0.0, and will be removed in version 21. To give someone access to an entry, create a [shared secret](api-reference/secrets.md).

#### Reading Alerts Requires a Server Administrator (Behavior Change)

`GET /admin/alerts` and `GET /admin/alerts/{id}` require a server administrator or super-administrator, as creating, updating and deleting alerts already did. Other admin-scope callers receive `403` with `error.code` `403` (default message: "This account does not have any of the server roles required for this operation."). An unknown alert id still answers `404`.

#### `database_modified` Alerts for Changes of Permissions

An alert of the type `database_modified` also fires when the permissions of a database change: a permission added, changed or removed -- through the REST API, on the database's *Permissions* page in the Server Manager, or with *Assign database* on its *Users* or *Groups* page --, a folder or entry given its own permissions or set back to the permissions above it, and ownership taken. It fires once for each change, after any `permission_added`, `permission_modified` or `permission_deleted` alerts of the same change, and its reason names the database and, on the lines below, each user or group whose permission changed, or the folder or entry given its own permissions or set back. With `filter_by_databases` it fires only for the databases in `database_ids`; with `filter_by_users`, only for changes made by the users in `user_ids`. A recipient of both kinds of alert receives one message of each for the same change.

#### `super_admin` Role Is Not Applied Through REST (Behavior Change)

In `POST /admin/users` and `PATCH /admin/users/{id}`, `"super_admin"` is still accepted in `roles` without an error, but it is not applied. This matches the documented rule that `super_admin` is read-only and cannot be assigned through the API. A user created through REST is never a super-administrator, and a `PATCH` does not make an account one. A `PATCH` on a super-administrator account is refused with `403`, as before. The other roles in the array are applied as before.

Changing roles still requires the `server_admin` or `super_admin` role. For any other caller, a `roles` array that differs from the account's current roles returns `403`, and a listed `"super_admin"` counts as a difference. Super-administrators are managed in the Server Manager.

!!! warning "Behavior change for clients"
    No error signals the ignored role. Read the effective `roles` from the `201` response of `POST /admin/users`, or from `GET /admin/users/{id}` after a `PATCH` -- the `PATCH` response does not include `roles`.

#### `PATCH /admin/users/{id}` Applies All or Nothing (Behavior Change)

The server checks the whole request body before applying any of it. If one field is refused, nothing in the request is applied and the account stays as it was. Refusals include:

- `400` for an unknown authentication mode, two-factor mode or role, or a value of the wrong JSON type
- `403` from the `member_of` or `roles` permission checks
- `404` for a `member_of` that adds a group that does not exist
- `403` and `409` from a `two_factor_mode` or `auth_modes` write (see **`two_factor_mode` Is the User's Second-Factor Policy** and **`auth_modes` Is the User's Sign-In Method Policy** below); a request that carries both writes them together, so a refusal of either writes neither

Like `POST /admin/users`, `PATCH` also answers `400` when the resulting `name` is empty, and `409` when another account already has that name. Both checks use the name the account would have after the request, even when the body does not contain `name`. Names are compared without regard to case, so a name held only by this account, in any letter case, is not a conflict. For all of these refusals `error.code` equals the HTTP status. Do not rely on the `error.message` text, which can be localized.

#### `POST /admin/users/{id}/password` Does Not Set the Caller's Own Password (Behavior Change)

`POST /admin/users/{id}/password` sets the password of another account. For the caller's own account -- the account the session or the long-lived API token belongs to -- it answers `403` with `error.code` `403`, its `error.message` points to `POST /me/password`, and nothing is changed: the password stays, and so do the caller's sessions. The refusal is recorded as a failed password change (`kind` `104`). Change your own password with [`POST /me/password`](api-reference/users.md#change-own-password), which asks for the current password and keeps the calling session. The route's other answers stay as they are: `403` for a super-administrator account or an account the caller may not manage, `409` for an account that does not use standard authentication.

!!! warning "Behavior change for clients"
    A script or tool that sets the password of the account it signs in with calls `POST /me/password` with `current_password` and `new_password`. Do not retry the `403` automatically, and match the status and the route, never the message, which is localizable.

#### `two_factor_mode` Is the User's Second-Factor Policy (Behavior Change)

The user representation's `two_factor_mode` keeps its values and is the user's own entry in the server's second-factor policies, which the Server Manager shows on the user's *Policies* tab (see **The Second Factor and the Trusted-Device Period Follow the Server's Policies** above):

| `two_factor_mode` | The user's own entries |
|-------------------|------------------------|
| `default` | Neither of the two below |
| `disabled` | **Require a second factor** set to off |
| `totp`, `email`, `fido2` | **Preferred second factor** set to that method |

- **Reading.** Every user representation that carries `two_factor_mode` derives it from those entries: `disabled` where the user's own **Require a second factor** is off, otherwise the user's own preferred method, otherwise `default`. A requirement set for the user, and the values set for the server or the user's groups, do not change the value read: it is the user's own setting, not the second factor a login asks.
- **Writing.** In `POST /admin/users` and `PATCH /admin/users/{id}`, a method sets the user's **Preferred second factor** and removes the user's own "not required", never a requirement set for the user; `disabled` sets the user's **Require a second factor** to off; `default` removes the user's preference and the user's own "not required". A write is recorded in the audit trail as a policy change. On `PATCH` it is made after the whole request has been checked and before the account is changed, together with an `auth_modes` of the same request, so a refused write leaves the account and the user's policies as they were; on `POST`, `default` writes nothing, and a refused write creates no user.
- **New answers.** `403` when the caller may not change the user's sign-in policies -- the caller must hold every server role the user holds -- or when the change would leave no administrator able to sign in to the Server Manager; `409` when the user's policies changed at the same time.
- **What applies.** The values set for the server and the user's groups apply beside the user's own entries, and an enforced one wins: `disabled` does not lift a second factor enforced for the user, and the user's preferred method gives way to an enforced one.

!!! warning "Behavior change for clients"
    Send `two_factor_mode` only when you mean to change it, and handle `403` and `409` on a user write that carries it. Do not read it as the second factor the server asks at login.

#### `auth_modes` Is the User's Sign-In Method Policy (Behavior Change)

The user representation's `auth_modes` keeps its values and answers the sign-in methods the server's **Allowed sign-in methods** policy (`auth.methods.allowed`) allows the user, which the Server Manager shows on the user's *Policies* tab (see **Sign-In Methods Follow the Server and Account Settings** above). Beside it the new read-only `account_type` names the account type:

| `account_type` | Account | Usual methods |
|----------------|---------|---------------|
| `password_depot` | Password Depot account | `standard`, `webauthn` |
| `ad` | Active Directory account | `sspi`, `iwa`, `webauthn` |
| `azure_ad` | Azure AD account | `azure`, `webauthn` |
| `oidc` | OpenID Connect account | `oidc`, `webauthn` |

- **What applies.** A user without an entry of their own in the policy may use the usual methods of their account type, as far as the values set for the server and the user's groups allow. A user with an entry of their own may use the methods it names, as far as a value enforced for the server or a group allows. A server upgraded from an earlier version gives each user whose `auth_modes` were not the usual methods of their account type such an entry with exactly those methods.
- **Reading.** Every user representation that carries `auth_modes` answers the methods the user may use to sign in to a client under those values, the account type included; `GET /me` answers the same for the caller. It can name fewer methods than the user's own entry.
- **Writing.** In `POST /admin/users` and `PATCH /admin/users/{id}`, `auth_modes` sets the account type from the directory methods it names -- `sspi` an `ad` account, otherwise `azure` an `azure_ad` account, otherwise `oidc` an `oidc` account, otherwise a `password_depot` account -- and sets the user's own entry to exactly the methods named where they differ from the usual methods of that type, else removes it. A write is recorded in the audit trail as a policy change. On `PATCH` it is made after the whole request has been checked and before the account is changed, together with a `two_factor_mode` of the same request, so a refused write leaves the account and the user's policies as they were; on `POST` a refused write creates no user, and a user created without `auth_modes` is a `password_depot` account without an entry of its own. `account_type` in a request body is ignored.
- **New answers.** `403` when the caller may not change the user's sign-in policies -- the caller must hold every server role the user holds -- or when the change would leave no administrator able to sign in to the Server Manager; `409` when the user's policies changed at the same time.

!!! warning "Behavior change for clients"
    Send `auth_modes` only when you mean to change the user's sign-in methods, and handle `403` and `409` on a user write that carries it. Read `account_type`, not `auth_modes`, to tell which directory an account belongs to.

#### Entra ID and OpenID Connect Accounts Bound Over REST

`POST /admin/users` and `PATCH /admin/users/{id}` set the identity an OpenID Connect or Azure AD account signs in with, through new members of the user representation: `idp_user_id`, the user's ID at the identity provider, and `idp`, where that ID belongs. An account created this way can sign in with `auth: "oidc"` or `auth: "azure"` without a further step in the Server Manager.

- **Reading.** `GET /admin/users/{id}`, the `201` response of `POST /admin/users` and `GET /me` carry both members on every account, `""` where unset. The list, the compact form and the `PATCH` response do not. `PATCH /me` refuses them with `400`.
- **Writing.** For an `oidc` account, `idp` is the provider's `id` from `GET /auth/oidc` -- the value a sign-in sends as `idp` -- and `idp_user_id` the value of the provider's user-ID claim, the user's Entra Object ID for an Entra ID provider that uses `oid`; both are required together. For an `azure_ad` account, `idp_user_id` is the user's Entra Object ID and `idp`, optionally, a tenant registered on the server; `idp` is accepted only together with `idp_user_id`. A non-empty value needs an account whose type is `oidc` or `azure_ad`; the members do not set the type, so where the account does not have it yet, send the type's usual methods in `auth_modes` with them, `["oidc", "webauthn"]` or `["azure", "webauthn"]`. An empty string or `null` removes a value, and a member not sent keeps it.
- **Values stored.** An Entra Object ID must be a GUID; it is accepted in any letter case and stored in lower case. Every other user ID is stored exactly as sent. `idp` is stored in the provider's or the tenant's own spelling.
- **New answers.** `400` for a value with white space at either end, a control character or more than 255 characters, a binding on an account of another type, an incomplete binding -- an `oidc` binding with only one of `idp` and `idp_user_id`, or an `azure_ad` binding with `idp` but no `idp_user_id` --, an `idp` that names no provider or no registered tenant, and an Entra Object ID that is not a GUID. `409` with `error.code` `4091` (`PD_ERRCODE_IDENTITY_LINKED`) when another account already holds the identity -- for `oidc` the same `idp` and `idp_user_id` on an account of any type, for `azure_ad` the same `idp_user_id` on another account that can sign in with `azure` (an Azure AD account). The message names no account; a `PATCH` that changes only the type of an account that keeps a binding gets the same `409` where the identity it keeps is held under the new type. On `PATCH`, also `400` for `auth_modes` that hold `"azure"` but give the account another type than `azure_ad`, such as `["sspi", "azure"]`, while it keeps a GUID in `idp_user_id`: an `azure` sign-in looks for the Object ID among the Azure AD accounts. A refused request creates no user and changes nothing.
- **Sessions.** A `PATCH` that changes or removes the binding an account had ends the account's sessions: its REST session tokens stop working, and its connections from the Windows client and the Server Manager are closed. Long-lived API tokens and trusted devices are kept.
- **Server Manager.** Creating an account with an identity that another account holds, or changing an account's identity to one, is refused in the Server Manager as well.
- **Audit trail.** A change of the binding is recorded with the user's creation or update, naming the new or the removed `idp` and `idp_user_id`.

See [Directory Binding](api-reference/users.md#directory-binding).

**Client guidance:** before you rely on the binding, check that `GET /admin/users/{id}` carries `idp_user_id`. Take `idp_user_id` from the directory -- for Entra ID the user's Object ID (the Microsoft Graph `id`, the token's `oid`), for another provider the value of the claim it uses as the user ID, normally `sub` --, never from display data, and read the binding back with `GET /admin/users/{id}`. Tell `4091` from a name conflict by `error.code`, never by the message.

#### Policies Read and Changed Over REST

The server's policies -- the settings of the Server Manager's *Policies* page and of the *Policies* tabs of Group Properties and User Properties -- can be read and changed in an admin-scoped session, under the same rules as in the Server Manager:

- **`GET /admin/server/policy`**, **`GET /admin/groups/{id}/policy`** and **`GET /admin/users/{id}/policy`** return the level's policy document: each declared setting with its state (`default` or `enforced`) and value, and the document's revision, also as a strong `ETag` (`"17"`). With `?view=effective` they also return what applies at that level, where it comes from and whether a higher level enforces it, and for a user the trail of every level.
- **`PATCH`** on the same paths changes settings: the body `{"set": {<setting id>: {"state": "default" or "enforced", "value": <value>} or {"state": "not_set"}}}`, all or nothing, with the revision it was made against in `If-Match`. A change against an older revision answers `412` with the current document; a change without `If-Match` answers `428`.
- **What the server applies.** `applied` is `true` for the server's settings of new shared secrets (`shared_secret.channels`, `shared_secret.approval_required`, `shared_secret.require_second_factor`, `shared_secret.max_opens`, `shared_secret.max_lifetime`), the recycle bin (`content.recycle_bin.max_items`), the highest access level and the capabilities a permission may contain (`access.ceiling.level`, `access.ceiling.caps`) and the presets of a new private and a new group database (`provision.private_db.preset`, `provision.group_db.preset`): the server applies them as its own policy sets them.
- **`GET /admin/policy-registry`** lists every setting the server knows, with its type, range, levels, product default and whether the server itself enforces it (`applied`; see [Settings Clients Follow](api-reference/policies.md#settings-clients-follow)); **`GET /admin/policy-conflicts`** lists the settings on which a user's groups set different values.
- **Who may.** Server administrators every setting; security officers the `auth.*`, `session.*` and `account.*` settings and the whole server document; account administrators the groups and users they administer, never the server document; a user's document only a caller who holds every server role the user holds. A long-lived API token with the admin scope acts under its account's rules. A group or user the caller may not read answers `404`, like one that does not exist.
- **Answers.** An answer the policies decide keeps the error envelope and carries the policy reply as `error.policy`, whose `errors` name each refused setting with a code (`invalid_value`, `forbidden`, `lockout` and others); `error.code` is the HTTP status: `400`, `403`, `409`, `412`, `413` (a body above 64 KiB), `428`, `500` or `503`. `401`, `404`, `405`, the `403` of a session without the admin scope or of a mirror server, and the server's general `411` and `413` carry the error envelope without `error.policy`.
- **Stored values.** A declaration shows its value as stored, also one that does not fit its setting -- another type, `null`, an object, a `set` out of ascending order --, which another version or a manual edit of the policy file can leave: it has no effect, the effective view lists it as `invalid`, and it can be replaced or removed. A change whose `set` or `principal_list` is not each member once in ascending order is refused for that setting with `invalid_value`, naming the member. `opaque` lists the declarations the server cannot read at all; those can only be removed.
- **Records.** Every saved change, and every change the server examines and refuses for its content or the caller's rights, is recorded in the audit trail with the REST API as the channel; a request refused before its policy is examined (without a valid admin-scoped session, by a mirror server, or for a method the path does not take) is not; a saved change of the server's own policies raises the alert `server_policy_modified`, as one made in the Server Manager does.

See [Policies](api-reference/policies.md).

**Client guidance:** read before you write and send the read's `ETag` back in `If-Match`. On `412`, show the current values from `error.policy.document` and let the user decide again; never repeat the change with the new revision unseen. When the answer to a change is lost, read the document again. Match `error.policy.errors[].code` and the HTTP status, never the message, and treat a code you do not know by its status.

#### Preview of a Policy Change

**`POST /admin/server/policy/preview`**, **`POST /admin/groups/{id}/policy/preview`** and **`POST /admin/users/{id}/policy/preview`** show what a change of the level's policy document would do, without making it -- what the Server Manager shows before it saves a policy:

- **Request.** The `If-Match` header and the body of the matching `PATCH`; in the query `offset`, `limit` (`100` by default, at most `1000`), `filter=flagged` and, from the second page on, the `stamp` of the page before.
- **Answer.** `200` with the outcome `previewed`: for each setting the change would change, its transitions -- the state, value, source and lock before and after, with how many users meet each --; the warnings: an administrator who would lose the Server Manager sign-in, users whose allowed sign-in methods, network addresses or client platforms become empty or whose required second factor is left without a method, a minimum password age above the maximum, groups that come to disagree or stop disagreeing; and a page of rows that name the users by id, disabled users marked. Users the caller may not read are counted in `hidden`, never named. Every page carries the whole summary and a `stamp`.
- **Refusals.** Everything the change would be refused for, with the status the change would get; a stale `If-Match` answers `412` with the code `stale` and the current revision, without the document; a further page asked after this document changed answers `412` `stale` as well, and one asked after other policies or the users and groups changed answers `409` with the outcome `restart`.
- **Records.** A preview changes nothing. One that counts users the caller may not read (`hidden` above `0`) is recorded in the audit trail, each page asked, with the account, the level, the change with the values before and after, that count and the page; where the audit trail cannot record it, the answer is `503` with the code `audit_unavailable`, and while the audit trail cannot record at all, every preview is answered so. Every other preview, answered or refused, is not recorded.

See [Preview a Change](api-reference/policies.md#preview-a-change).

**Client guidance:** preview with the `If-Match` and the body you are about to send, show the warnings before the changed values, and send the `PATCH` once the user confirms. The preview reserves nothing: the change can still answer `412`, or be refused.

#### Key Stores and the Super Administrator Password Over REST

The functions of the server's key stores that the Server Manager offers under **Tools > Recovery Keys > Recovery Codes** and for the super administrator password are available in an admin-scoped session, under the same rules and with the same records:

- **`GET /admin/key-stores`** returns the state of the configuration key store (`config`) and the audit key store (`audit`): whether each is open, its identity, root fingerprint and generation, what binds it to the computer (`machine`: `tpm` or `dpapi-machine`), how it opens (`slots`) and whether its recovery code was confirmed (`recovery_confirmed`). Never a secret.
- **`POST /admin/key-stores/recovery-code/confirm`** confirms a recovery code typed back: `{"vault", "code"}`; the answer `{"vault", "recovery_confirmed", "changed", "identity", "generation"}`, `changed` `false` for a code confirmed before.
- **`POST /admin/key-stores/recovery-code`** issues a new recovery code, proved by the key store's current code (`"by": "recovery-code"`, `code`) or by the super administrator password (`"by": "password"`, `current`) -- for the audit key store whose own code is lost; the answer `{"vault", "by", "code", "fingerprint", "identity", "generation", "recovery_confirmed": false}` carries the new code once, with `Cache-Control: no-store`.
- **`POST /admin/key-stores/super-admin-password`** changes the super administrator password with the current one (`"by": "password"`, `current`, `new`) or resets it with the configuration key store's recovery code (`"by": "recovery-code"`, `code`, `new`); the answer `{"by", "held": false}`, with `"recovery_confirmed": true` after a reset. The new password has at least 8 characters, as Setup asks of this password (counted in Unicode code points, as Setup counts them, so a pair of UTF-16 surrogates counts once; a shorter one answers `400` "The password is too short. Use at least 8 characters."), and follows the account password policies as in the Server Manager.
- **Who may.** The built-in administrator or an account with the Security Officer role itself; any other caller, another super administrator included, is answered `403`. Long-lived API tokens with the admin scope read the status only: the three `POST` endpoints answer them `403` before the body is read.
- **Answers.** The bodies are strict JSON, taken as sent. `400` for a malformed request and for a recovery code with a typing error, which is not counted; `403` for a wrong password or code, counted for the session and the client's address like a failed sign-in -- after repeated wrong ones the session ends and its token answers `401` --; `409` while a backup runs; `413` for a body larger than 65535 bytes; `429` for a blocked address or a session at its limit; `503` while a key store is not open or the audit trail cannot record the change. `error.code` is the HTTP status; there is no sub-code.
- **Sessions.** A change or reset of the super administrator password ends the built-in administrator's sessions, REST sessions included -- the caller's own when the built-in administrator changes their own password, after its `200` --, and keeps their long-lived API tokens.
- **Mirror servers.** A mirror answers the status from its own key stores and refuses the three `POST` endpoints with `403` before the token, as every write; each server keeps its own key stores and super administrator password.
- **Records.** Kinds `907`, `918`, `917`, `915` and `916` with the channel `rest`, written before the key store changes, as described under **Audit Records Carry `changed_at` (Schema 3)** below; a refused request is recorded as `failed` or `denied`. No record holds a code or a password.

See [Key Stores](api-reference/key-stores.md).

**Client guidance:** show a new recovery code once, to the person who writes it down with the identity and the fingerprint, then have them type it back with the confirmation; keep request bodies and the answer in memory only. Tell a typing error (`400`) from a wrong code (`403`) by the status, never by the message. After the built-in administrator changes their own password, sign in again with the new one.

#### Audit Records Carry `changed_at` (Schema 3)

`GET /admin/audit` returns the records of the audit trail as they are stored, one JSON object per line. The records the server writes carry `"schema": 3`, and their `event` object ends with a new member, `changed_at`:

- **`changed_at`** is `""` in a record written when the change it records happened. A record written later than its change carries the time of the change there, in UTC (`"2026-11-01T17:02:44Z"`). `ts` is always the time the record was written to the trail. The record's `hmac` covers `changed_at` like every other member.
- **Key-tool changes.** The server's key tool (`pd_keys`) changes the server's key stores while the server is stopped. The next start of the server records each such change as a record of `kind` `914` (channel `internal`): the Windows account that ran the tool in `actor.user`, the secret that opened the key store in `actor.auth` (`none`, `machine`, `password` or `recovery-code`), `key-tool` in `actor.info`, the key store as the `target` (`server_option` with the `id` `config` or `audit`), the change in `reason` -- for example `Key tool: recovery-replaced (key-store generation 3)` -- and, as a JSON object in the `details` string, the change's id, which is also the record's `correlation`. Its `changed_at` is the time of the change.
- **Super administrator password.** A change of the super administrator password -- the built-in administrator's sign-in password -- that the server makes at the request of the Server Manager or of a REST client is recorded as a record of `kind` `915`, and a reset with the recovery code of the server's configuration key store as `kind` `916`: the signed-in account that made it in `actor`, the built-in administrator as the `target`, and in `reason` the credential that proved it -- the current password or the recovery code. A change made with `pd_keys password` while the server is stopped is a key-tool change (`914`, `password-changed`).
- **Recovery codes.** A new recovery code for one of the server's key stores that the server issues at the request of the Server Manager or of a REST client is recorded as a record of `kind` `907`, and a recovery code typed back to confirm it as `kind` `917`: the signed-in account in `actor`, the key store as the `target` (`server_option` with the `id` `config` or `audit`), and in `reason` the credential that proved it -- for a new code the super administrator password or the key store's current recovery code, for a confirmation the code typed back. A new recovery code of the audit key store issued with the super administrator password is recorded as `kind` `918`. These records are written before the key store changes; a change the key store then does not take is followed by a record of the same `kind` with the outcome `failed`. Made with `pd_keys` while the server is stopped, they are key-tool changes (`914`: `recovery-replaced` or `recovery-confirmed`); `actor.auth` `password` on the audit key store's `recovery-replaced` means that the super administrator password authorized it.
- **Earlier records** are returned unchanged, with the `schema` they were written with; a record of schema 1 or 2 has no `changed_at`.

**Client guidance:** where `changed_at` is not empty, show it as the time of the event and `ts` as the time it was recorded; order records by `seq`. Ignore members you do not know, and do not require `changed_at` on every line.

#### Records of New Users and Groups and of Password Changes

`GET /admin/audit` returns a record for each of these requests, on the channel `rest`, with the signed-in account in `actor`:

- **New users and groups.** `POST /admin/users` is recorded as a record of `kind` `632` ("User created (admin)") and `POST /admin/groups` as `kind` `633` ("Group created (admin)"), the new user or group as the `target`; a request the route refuses as a record of the same kind with the outcome `failed` and the reason. A `PATCH` of a user or a group is recorded as `kind` `608` ("User updated (admin)") or `606` ("Group updated (admin)").
- **Passwords.** `POST /admin/users/{id}/password` and `POST /me/password` are recorded as a record of `kind` `104` ("User password change"), the account whose password is changed as the `target`; a refused change -- for example a wrong current password, or a new password the policies refuse -- as a record of the same kind with the outcome `failed` and the reason. The password a new user starts with is part of the record of `kind` `632`.
- **No passwords.** No record holds a password, current or new.

The Server Manager writes the same records for a new user or group and for an administrator's change of a user's password; a save there that changes the password and nothing else is recorded as `kind` `104` alone.

#### New Users and Groups Get Their Automatic Database (Behavior Change)

Where the server is set to create private databases for new users, `POST /admin/users` creates the new user's private database with the user, as the Server Manager does; where it is set to create group databases for new groups, `POST /admin/groups` creates the new group's database. The database gets the name and the permissions the Server Manager gives it: a private database whose name is taken gets the next free number (`_2`, `_3`), and no group database is created where a database of that name exists already. The response is unchanged (the user or group object, which does not name the database), and the database appears in `GET /admin/databases` like any other. `GET /admin/audit` returns a record of `kind` `603` ("Database installed") on the channel `rest` for it, with the signed-in account in `actor` and the new database as the `target`. Where the database cannot be created, the user or group is still created and the request answers `201`: the failure is written to the server log and recorded as a record of `kind` `603` with the outcome `failed`, the new user or group as the `target` and the reason. Where the server is not set to create these databases, nothing changes. See [Create User](api-reference/users.md#create-user-admin) and [Create Group](api-reference/groups.md#create-group-admin).

!!! warning "Behavior change for clients"
    A provisioning script that creates the database of a new user or group itself should first look for it in `GET /admin/databases`: on a server set to create these databases, it exists once `POST /admin/users` or `POST /admin/groups` has answered, and a `POST /admin/databases` with the same name answers `409`.

#### `403` / `4032` When the Licensed Number of Users Is Reached (Behavior Change)

When the server's licensed number of users is reached (the same limit the Server Manager applies; super-administrators do not count), an otherwise valid `POST /admin/users` creates no user and returns `403` with `error.code` = `4032` (`PD_ERRCODE_LICENSE_LIMIT`). `error.message` gives the number of users the server would have with the new account and the licensed number, in the server's language. The refusal is also written to the server log and to the request's admin audit record. Permission, validation and name-conflict errors (`403` with `error.code` `403`, `400`, `409`) are still returned first.

!!! warning "Behavior change for clients"
    Provisioning scripts must expect `403` / `4032` once the licensed number of users is reached, and must not retry it automatically. Tell it apart from a permission refusal by `error.code`, never by the message. The installed licences are shown in the Server Manager.

#### Database Names End in `.pdepot` (Behavior Change)

A database's `name` ends in `.pdepot`. `POST /admin/databases` and `PATCH /admin/databases/{id}` store a name sent with `.pswe` or `.pswd` at its end with `.pdepot` in its place, and any other name that does not end in `.pdepot` with `.pdepot` appended: `"New Database"` and `"New Database.pswe"` are both stored as `"New Database.pdepot"`. The response carries the stored name. The [Database Name Rules](api-reference/databases.md#database-name-rules) apply as before.

A server upgraded to 20.0.0 lists its databases named `.pswe` or `.pswd` with `.pdepot` in their place, except where another database already has that name; such a database keeps its name until it is renamed.

!!! warning "Behavior change for clients"
    Refer to databases by `id`, never by name, and take a database's name from the server's answers rather than from the name you sent. Do not add or remove an extension yourself.

#### Create Database Answers `201`, a Taken Name `409` (Behavior Change)

`POST /admin/databases` answers `201 Created` with the database object, as every other route that creates something does. A name that another database already has -- the name as it is stored, ending in `.pdepot` (see **Database Names End in `.pdepot`** above) -- answers `409 Conflict` on `POST /admin/databases` and on a rename with `PATCH /admin/databases/{id}`; nothing is created or changed. A name the [Database Name Rules](api-reference/databases.md#database-name-rules) refuse still answers `400`.

!!! warning "Behavior change for clients"
    Treat every `2xx` of a create as success and take the new database from the response body. Tell a taken name (`409`) from a refused one (`400`) by the status, never by the message.

#### Disabled Databases Are Closed to Their Users (Behavior Change)

A database that an administrator has disabled (`disabled: true`, set with `PATCH /admin/databases/{id}` or in the Server Manager) grants no permission to anyone while it stays disabled:

- **Listing.** In a client-scope session `GET /databases` leaves it out, and `total` does not count it.
- **Its routes.** In a client-scope session every route under `/databases/{db_id}` -- the database itself, its children, folders, entries, search, categories, icons and recycle bin -- answers `404` with `error.code` `404`, the same answer as for an id the server does not hold. A session that is already working with the database gets the `404` at its next request.
- **Shared secrets.** `POST /secrets` and `POST /admin/secrets` for one of its entries answer `403`. The HTTPS page of a shared link of one of its entries (`/shared/...`) answers as for a link that does not exist, its warning page and its content alike. The link itself is not changed: once the database is enabled again, the link opens as before, within its own expiry, open count and approval.
- **Administration.** The administrator routes are unchanged: `GET /admin/databases` lists the database, and `/admin/databases/{db_id}` reads and changes it and its permissions, for an administrator who manages it.

See [Disabled Databases](api-reference/databases.md#disabled-databases).

!!! warning "Behavior change for clients"
    A database can disappear from `GET /databases` while a user works with it. Handle the `404` on its routes like the `404` for an unknown id: close the database's views, list the databases again, and do not retry.

#### Databases Not Available While Their Permissions Are Converted (Behavior Change)

Server 20.0.0 keeps the permissions of a database in the database itself. After an upgrade from an earlier version the server converts each database's permissions once, at its first start; a database added later from an earlier version's file is converted when it is added. While a database's permissions are converted, and where the server could not convert them, until it has:

- **Listing.** In a client-scope session `GET /databases` leaves the database out, and `total` does not count it. `GET /admin/databases` lists it.
- **Its routes.** In a client-scope session every route under `/databases/{db_id}` -- the database itself, its children, folders, entries, search, categories, icons and recycle bin -- answers `503` with `error.code` `503` and the message "This database is not available at the moment. Try again later."; the client channel's routes under it answer `503` with the word `not served` and the channel's own message instead. In an admin-scope session `GET /admin/databases/{db_id}`, the routes of its contents, `PATCH /admin/databases/{db_id}` and `/admin/databases/{db_id}/permissions` answer the same `503`, and nothing is changed.
- **Shared secrets.** `POST /secrets` and `POST /admin/secrets` for one of its entries answer `503`, and the HTTPS page of a shared secret of one of its entries answers `503` with the same message, its warning page and its content alike. The secret itself is not changed: once the database is available, its page opens as before, within its own expiry, open count and approval.

A database created on Server 20.0.0 is available at once. See [Databases Not Available at the Moment](api-reference/databases.md#databases-not-available-at-the-moment).

!!! warning "Behavior change for clients"
    Unlike the `404` of a disabled database, this `503` is a wait: the user has not lost access. Keep what the app holds of the database and the user's input, try again later and list the databases again; do not repeat the request in a tight loop. Match the status, never the message.

### Entries and Folders

#### `DELETE` Moves an Entry or Folder to the Recycle Bin (Behavior Change)

`DELETE /databases/{db}/entries/{id}` and `DELETE /databases/{db}/folders/{id}` take an optional `mode` parameter, and its default changes what a plain `DELETE` does:

| `mode` | What the request does |
|--------|-----------------------|
| omitted, or `recycle` | The item is moved to the database's recycle bin, where it can be restored -- from the Windows client, and through the [recycle-bin routes](api-reference/recyclebin.md). A folder moves with everything under it, as one item. |
| `permanent` | The item, and everything under a folder, is destroyed and cannot be restored. |

The value is read from the URL query string only and compared without regard to letter case and surrounding spaces. Any other non-empty value answers `400` with the usual error object and deletes nothing; `mode=` with no value is read as the default. Success is `204` with an empty body in both modes, as before. When the database's `recycle_bin.enabled` is `false` the server keeps no recycle bin, and a `recycle` delete removes the item permanently -- the same thing the Windows client does under that setting.

Both modes are refused for an item that another user's app holds locked for editing: `403` with `error.code` `4035` (`PD_ERRCODE_ITEM_LOCKED`, default message "The item is being edited by another user."), and nothing is deleted. For a folder this covers anything inside it, so a single locked entry keeps the whole folder. Only an app that locks an item while its user edits it, an older client that does not use the [client channel](api-reference/channel.md), sets such a lock; an entry or folder open for editing in the Windows client is not locked. A plain `403` still means the caller may not delete the item at all -- for a folder, also an item inside it (see **A Folder Is Deleted Only With Everything in It** below).

!!! warning "Behavior change for clients"
    An integration that deletes through this API and expects the item to be gone must now send `?mode=permanent`; without it the item is recoverable and still counts against the bin's `keep`. An integration that wants the user to be able to undo a deletion needs no change. Detect the parameter by the `recycle_bin` object on the database, never by sending `mode` and reading the answer. Handle the new `403` / `4035` by the numeric `error.code`, never by the message, which is localizable, and offer a retry rather than reporting a permission problem.

#### `/content` Uploads Refused While the Entry Is Being Edited (Behavior Change)

`PUT /databases/{db}/entries/{id}/content`, for a document or a certificate file, answers `403` with `error.code` `4035` (`PD_ERRCODE_ITEM_LOCKED`) while another user's app holds the entry locked for editing. An upload through a link answers `409`. In both cases nothing is written. A plain `403` still means the caller may not change the entry.

!!! warning "Behavior change for clients"
    Handle `403` / `4035` by the numeric `error.code`, never by the message, which is localizable, and offer a retry rather than reporting a permission problem. To replace the content shown through a link, upload to the entry named in `linked_item`.

#### `PATCH` and Moves Refused While the Item Is Being Edited (Behavior Change)

`PATCH /databases/{db}/entries/{id}`, `POST /databases/{db}/entries/{id}/move`, `PATCH /databases/{db}/folders/{id}` and `POST /databases/{db}/folders/{id}/move` answer `403` with `error.code` `4035` (`PD_ERRCODE_ITEM_LOCKED`) and the message "The item is being edited by another user." while another user's app holds the entry or the folder locked for editing, and nothing is written -- the answer `DELETE` gives. On a `PATCH` the check comes first once the body has been read and, for an entry, read permission confirmed (see **Updating an Entry Requires Read Permission** below). A move weighs the item it moves, not the items inside a folder. A plain `403` still means that the caller may not change the item.

!!! warning "Behavior change for clients"
    Handle `403` / `4035` by the numeric `error.code`, never by the message, which is localizable: keep the user's input and offer a retry rather than reporting a permission problem.

#### Updating an Entry Requires Read Permission (Behavior Change)

`PATCH /databases/{db}/entries/{id}` needs read permission on the entry as well as update permission. Without it the request answers `403` with `error.code` `403` -- `4033` (`PD_ERRCODE_TOTP_READ_REQUIRED`) when the body has a `totp` key -- and nothing is written. The check comes after the `400` for a body that is not a JSON object and before every other check on the entry, the `X-Second-Password` check included. `PATCH /databases/{db}/folders/{id}` needs update permission alone, as before. See [Order of checks](api-reference/entries.md#order-of-checks).

!!! warning "Behavior change for clients"
    Offer no edit action on an entry the user may not read. A plain `403` here does not ask for a second password; only `4031` does.

#### Deleted Entries and Folders Answer `404` (Behavior Change)

An item in a database's recycle bin, or any item below a folder in the recycle bin, is not addressable through the entries and folders routes. Items reach the recycle bin when they are deleted in the Windows client, and when a `DELETE` is made through this API without `mode` or with `mode=recycle`.

- When `{id}` names such an item, every `/databases/{db}/entries/{id}` route (`GET`, `PATCH`, `DELETE`, `/move`, `/content`, `/otp`) and every `/databases/{db}/folders/{id}` route (`GET`, `PATCH`, `DELETE`, `/children`, `/move`) answers `404`.
- `POST /secrets` and `POST /admin/secrets` answer `404` when `entry_id` names such an item.

Reading a link whose target is in the recycle bin (including `GET .../otp`), and an update of such a link that leaves its `is_link` and `linked_item` as they are, answers `403` (see **Link Targets Weighed Like Direct Requests**). Creating a link to such a target, or pointing a link at it, answers `400` "The entry the link points to does not exist.", as for an id that names no entry.

The item keeps its id while it is in the bin, and answers on its own routes again once it is restored. The [recycle-bin routes](api-reference/recyclebin.md) are where it is seen, restored and destroyed in the meantime -- see **Recycle Bin** under New Features.

!!! warning "Behavior change for clients"
    Handle the id of an item deleted in another client exactly like an unknown id: requests for it answer `404`, even though the item still exists in that database's recycle bin. Look for it in `GET /databases/{db}/recyclebin` rather than treating the `404` as proof that it is gone.

#### Setting a Second Password Requires the `second_pass` Permission (Behavior Change)

Sending `X-New-Second-Password` now also requires the `second_pass` permission:

- `POST /databases/{db}/entries` and `POST /databases/{db}/folders` -- whenever a non-empty `X-New-Second-Password` is sent. The permission is checked on the folder the item is created in (`parent`, or the database root when `parent` is omitted).
- `PATCH /databases/{db}/entries/{id}` and `PATCH /databases/{db}/folders/{id}` -- whenever the header is present and differs from `X-Second-Password`. That covers setting, changing and removing a second password. The permission is checked on the entry or folder being updated.

Without the permission, the request answers `403` with `error.code = 403`, not `4031`, and nothing is changed: the item is not created, or none of the body's fields are applied. On `PATCH`, the current second password is checked first: a wrong or missing `X-Second-Password` on a protected item still answers `403` / `4031`.

!!! warning "Behavior change for clients"
    Only re-prompt for a second password on `4031`. A plain `403` here means the user may not set second passwords in this folder or on this item. Send the request again without `X-New-Second-Password`, or tell the user.

#### Entries Protected by a Second Password Are Read-Only (Behavior Change)

An entry protected by a second password is read as before -- with `X-Second-Password`; a missing or wrong one answers `403` / `4031` -- but it cannot be changed. These requests answer `403` with the new `error.code` `4030` (`PD_ERRCODE_SECOND_PASSWORD_READ_ONLY`) and the message "Changing a second password, or an item protected by one, is not available in this version: the change is refused.", and nothing is written:

- `PATCH /databases/{db}/entries/{id}`, `POST .../move`, `PUT .../content` and `DELETE` (both modes) of a protected entry;
- `POST /databases/{db}/recyclebin/{id}/restore` and `DELETE /databases/{db}/recyclebin/{id}` of a protected entry;
- destroying a folder that holds a protected entry: `DELETE /databases/{db}/folders/{id}?mode=permanent`, any `DELETE` of such a folder while the database keeps no recycle bin, and `DELETE /databases/{db}/recyclebin/{id}` of such a folder;
- `X-New-Second-Password` on an entry or a folder -- on `POST`, a non-empty one; on `PATCH`, one that sets, changes or removes the second password (an empty header removes it). The `second_pass` permission is checked first (see **Setting a Second Password Requires the `second_pass` Permission** above), so a request without it still answers a plain `403`.

On `PATCH`, a missing or wrong `X-Second-Password` is answered `403` / `4031` before `4030`.

On Server 20.0.0 a second password protects entries. A folder that was protected by one on an earlier server has none of its own after the upgrade (`has_second_pass` is `false`): the entries it held keep theirs, and the folder can be renamed, moved and moved to the recycle bin like any other folder, while destroying it is refused as long as it holds a protected entry. [Empty Recycle Bin](api-reference/recyclebin.md#empty-recycle-bin) leaves a protected entry, and a folder that holds one, in the bin, as it leaves an item the caller may not delete, and answers `204`.

`4030` is a new sub-code of the `403` family. See [Second Password Protection](api-reference/entries.md#second-password-protection).

!!! warning "Behavior change for clients"
    Treat `403` / `4030` as "this item is read-only": show it read-only, offer no action that sets, changes or removes a second password, do not ask for the second password again -- that is what `4031` alone means -- and do not retry. Go by the answer, whatever `has_second_pass` says. Match the numeric `error.code`, never the message.

#### Link Entries: Fields Cannot Be Written Through the Link (Behavior Change)

The custom and type-specific fields of a link belong to the entry it points to, and no REST write changes them through the link. `POST /databases/{db}/entries` and `PATCH /databases/{db}/entries/{id}` return `409` ("This entry is a link. Its fields belong to the entry it points to and cannot be changed here.") and apply nothing from the request body when both of these hold:

- the entry is a link after the request -- its current `is_link`, or the `is_link` in the body when present;
- the body contains `custom_fields` or the type sub-object (the key named after `type` in the body, or otherwise after the entry's current type).

`is_link`, `custom_fields` and the sub-object key are matched case-insensitively; `type` is read only under that exact name. In practice:

- Top-level properties such as `name`, and a bare `type`, are still accepted on a link.
- `is_link: false` together with `custom_fields` on a link is accepted: the entry is unlinked and receives the fields.
- `GET` on a link still returns the fields of the entry it points to.

!!! warning "Behavior change for clients"
    To change the fields shown through a link, update the entry named in `linked_item`. Do not send a link's `GET` response back unchanged in a `PATCH`.

#### Custom Fields Carry `id`, `type` and `secret`, and a Write Keeps What Each Field Is (Behavior Change)

- **Reading.** Each element of `custom_fields` in the full representation carries three more members after `name`, `value` and `input_id`, none of which a write changes on a field the entry has: `id`, the field's id (`""` for a field that has not been saved yet); `type`, one of `text`, `password`, `memo`, `date`, `number`, `boolean`, `decimal`, `email`, `url`, `iban`, `card_number` and `protected`; and `secret`, whether the server stores the value as a secret.
- **Writing.** `custom_fields` in a `POST` or `PATCH` body is the complete list of the entry's fields. Each element is matched to a field the entry already has -- by `id` where the element has one, otherwise by `name` without regard to letter case, otherwise, where no element of the array has an `id`, by its position in the array; by `name` and by position only when the element has no `type` or that field's `type` -- and each field at most once. A matched field keeps its `id`, its `type` and whether it is secret, and takes only the members the element sends (`name`, `value`, `input_id`); a member the element leaves out keeps its value. An element that matches no field adds a field of the element's `type`, `text` when it has none; a new `password` or `protected` field is stored as a secret. A field that no element matches is deleted, and the fields take the order of the array. `secret` in a request is ignored, and so is `type` on a matched field. `custom_fields` sent back exactly as `GET` returned them leave every field as it was.
- **Refusals.** `400`, with nothing of the entry written, for an element whose `id` names no field of the entry, two elements that name the same `id`, a `type` that is not one of the words above, and `custom_fields` that would change the fields of an entry of any other type than `password` and `custom` -- the type the entry has after the request decides: the `type` of a `POST` body, or a `type` change in the same `PATCH` (see [Custom Fields of Every Entry Type](#custom-fields-of-every-entry-type-behavior-change)). `custom_fields` on a link still answers `409`, before the type is weighed.

See [Writing Custom Fields](api-reference/entries.md#writing-custom-fields).

!!! warning "Behavior change for clients"
    Send `custom_fields` back with the `id` of each field `GET` returned, and only for `password` and `custom` entries; write the typed values of the other types through their sub-object, for example `credit_card`; there the `custom_fields` a `GET` returned are accepted and change nothing. Match the status `400`, never the message.

#### Icon Fields Validated and `icon` Corrected (Behavior Change)

`image_custom`, `image_index` and `image_name` have always been writable on entries and folders, and `icon` has always been part of every representation. Server 20.0.0 makes the four agree with each other and with the other Password Depot clients:

- **`icon` follows `image_index`.** With `image_custom` `false` and `image_index` `0` to `134`, `icon` is `ico<image_index>.svg`. In every other case - a database icon, or an index outside that range - it is the standard icon of the item's type. Earlier servers returned the type's icon whatever `image_index` said.
- **`icon` is never `<name>.ico`.** Earlier servers returned `<image_name>.ico` for an item with `image_custom` `true` when a favicon file of that name happened to exist on the server. `icon` is now always `ico0.svg` to `ico134.svg`; the item's own image is named by the new `database_icon` field and fetched through [Database Icons](api-reference/icons.md).
- **Writes are validated.** A `POST` or `PATCH` whose `image_*` keys would change the item's icon to something unusable - `image_custom` `true` with an `image_name` that names no icon of this database, `image_custom` `false` together with a non-empty `image_name`, or `image_custom` `false` with an `image_index` outside `-1` to `134` - answers `400` with `error.code` `4007` (`PD_ERRCODE_ICON_ASSIGNMENT`). Earlier servers stored any value and answered `2xx`. Nothing is written on a refusal, not even a second-password change sent in the same request. A body that repeats the stored values is never refused, and a body without the three keys is not checked at all.
- **`image_index` of a database icon is the server's.** With `image_custom` `true` the server sets `image_index` itself, for the desktop clients; a value sent by the client is ignored.
- **A chosen standard icon `0` sticks.** Earlier servers replaced `image_index` `0` on a non-`password` entry with the type's icon on the next write, and removed a nameless custom icon in slot `0` the same way. `{"image_custom": false, "image_index": -1}` is now the explicit way to ask for the type's icon.

!!! warning "Behavior change for clients"
    A client that showed `/file/<icon>` keeps working, and now shows the selected standard icon instead of always the type's icon. A client that relied on `<host>.ico` favicons loses them until it draws `database_icon`; `icon` is the fallback it should already handle. A client that wrote `image_*` values without checking them must handle `400` / `4007` - match the status `400` and the code, never the message - and should take icon names from [List Icons](api-reference/icons.md#list-icons) or from the upload response. To leave an item's icon alone, omit all three keys.

See [Assigning an Icon](api-reference/entries.md#assigning-an-icon).

#### `/file/` Serves Standard Icons Only (Behavior Change)

The unauthenticated `/file/<name>` path serves the 135 standard icons `ico0.svg` to `ico134.svg` (the name in any letter case) and nothing else. It answers `GET` and `HEAD` only, always with `Content-Type: image/svg+xml` and a restrictive `Content-Security-Policy`; any other name answers `404`. Earlier servers also served other files of the server's icon folder under this path, such as the favicons behind a `<name>.ico` value of `icon`. Images of that kind are now reachable only as database icons, per database and with a bearer token. `/temp/` is unchanged.

!!! warning "Behavior change for clients"
    Request only the names that `icon` delivers. A `404` from `/file/` for any other name is final.

#### A Refused Write Leaves the Entry or Folder Unchanged (Behavior Change)

A `PATCH /databases/{db}/entries/{id}` or `PATCH /databases/{db}/folders/{id}` can be refused after the server has read the body -- with `400` when a field has the wrong JSON type (such as a string for `image_index`) or a `custom_fields` element is not an object, with `409` when `custom_fields` or a type-specific sub-object is sent for an entry that is, or in the same body becomes, a link, with `400` and a sub-code for a bad icon (`4007`) or a bad `totp` key (`4001` to `4006`), or with `403` when the body makes the entry a link to an entry you may not read or use.

Whatever the refusal, the item is exactly as the request found it: every field, its icon, its one-time-code settings, its author, its history -- no new history item, and none evicted to make room for one -- and its second password. A client can correct the body and retry against the item's previous values. The same now holds for a folder, whose body used to be applied key by key with nothing restored at all, so that a bad value in one key left the keys before it written.

Three refusals are new with this release, on `POST` and on `PATCH` alike: an entry may not be a link to itself, it may not be a link to another link, and it may not become a link while another link already points at it. All three answer `400`. They are judged on the entry the body would produce, not on what the body asks for, so a `PATCH` that says nothing about the link is judged on the link the entry already has; send `is_link: false`, or a `linked_item` that points at an entry which is not itself a link, to mend one.

Also new, and also `400`: a link must point to an entry that exists in the database. It is asked of a `POST` with `is_link: true`, and of a `PATCH` only when the body makes the entry a link or changes the `linked_item` of a link, so a link whose entry was deleted for good later can still be renamed and deleted. An entry in the recycle bin counts as no entry here: a link to it is refused with the same `400` and the same message, and once the entry is restored it can be linked again. See [Link Targets](api-reference/entries.md#link-targets).

A second-password change requested in the same call with `X-New-Second-Password` follows the same rule: it is applied only when the whole request succeeds. On an entry that is a link, setting one no longer re-encrypts the stored field values of the entry the link points at.

Two smaller corrections travel with this. `type` in a `PATCH` or `POST` body is now matched the way every other key is matched -- without regard to letter case, and on the last pair when a name is sent twice; earlier servers matched it exactly and took the first. And a write that the server applies but then cannot report -- it could not serialise the response, or the audit or alert call failed -- answers `200` or `201` with an empty body instead of `5xx`; the change has been made, and a reload shows it.

!!! warning "Behavior change for clients"
    Servers before 20.0.0 applied `X-New-Second-Password` before the body and kept it in effect when the body was rejected. From 20.0.0 a refused request leaves the item under its **previous** second password. An integration that reacted to a `4xx` by re-sending the corrected body with the new password in `X-Second-Password` now gets `403` / `4031` and must send the old one. A client that already read `4xx` as "nothing happened" needs no change; that reading is now correct. A body that sends `type` in a different letter case, or twice, may now reach a different entry type than it did before; send it once, and in lower case.

#### Importance Levels Corrected (Behavior Change)

`importance` on entries and folders uses the same scale as the Windows, macOS, iOS and Android clients: `"high"` is the level those clients show as **High**, `"low"` the level they show as **Low**, and `"normal"` is **Normal**. This applies to `importance` in every entry and folder representation and to the `importance` field in `POST` and `PATCH` requests. Servers before 20.0.0 mapped `"low"` and `"high"` the other way round; `"normal"` is unchanged.

!!! warning "Behavior change for clients"
    Clients that show and send the string as delivered need no change. Do not add an inversion of your own, or the level flips twice. An item whose importance was set to `"low"` or `"high"` through this API on an earlier server holds the opposite level and now reads back as that level, which is the level the desktop and mobile clients already show for it. The server does not migrate these values, because a database does not record which client set them.

No field names or strings change, and matching is case-insensitive. Any other string answers `400`, see [An Unknown Importance Answers `400`](#an-unknown-importance-answers-400-behavior-change).

#### An Unknown Importance Answers `400` (Behavior Change)

A `POST` or `PATCH` of an entry or a folder whose `importance` is not `low`, `normal` or `high` (in any letter case) answers `400` "Unknown value for "importance": "urgent". Valid values: low, normal, high." (with the string sent) and writes nothing, as `credit_card.card`, `putty.protocol` and `teamviewer.mode` refuse a word they do not know. `""` and `null` leave the stored level as it is, and a new entry or folder without one is `"normal"`. See [Entries](api-reference/entries.md#create-entry) and [Folders](api-reference/folders.md#create-folder).

#### Seal Checked Against the Caller (Behavior Change)

These requests check the seals that apply to **you**. A seal you issued yourself does not block you:

- reading an entry (`GET /databases/{db}/entries/{id}`)
- reading, creating or updating a link (`GET /databases/{db}/entries/{id}`, `POST /databases/{db}/entries`, `PATCH /databases/{db}/entries/{id}`): the seal is checked on the entry the link points to, as well as on the link itself

This includes seals set on a parent folder and seals that apply to you through a group. Only active permission rows count. Rows that have expired or are not yet valid do not apply, and neither do seals that are broken or unset. The new one-time-code endpoint (`GET /databases/{db}/entries/{id}/otp`) uses the same check.

!!! warning "Behavior change for clients"
    Reading an entry that is sealed for you returns `403` with `error.code = 403`. The seal is checked before the second password, so a sealed entry never returns `4031`, even if it has a second password. Field names, strings and other status codes do not change.

#### Link Targets Weighed Like Direct Requests (Behavior Change)

Reading, creating or updating a **link** requires the following of the entry it points to (`linked_item`):

- read **and** use permission
- the entry is not sealed for you
- the entry is not a folder and not in the recycle bin

This applies to `GET /databases/{db}/entries/{id}` and `GET /databases/{db}/entries/{id}/otp` on a link, to `POST /databases/{db}/entries` with `is_link`, and to every `PATCH /databases/{db}/entries/{id}` of a link, including one that changes only other fields. A `POST` with `is_link`, or a `PATCH` that makes the entry a link or changes its `linked_item`, that names an entry in the recycle bin answers `400` instead, as for an entry that does not exist. Alerts set on the linked entry, or on a folder above it, also fire when it is read through a link.

Unchanged: when you read through a link and the linked entry has a second password, `X-Second-Password` must match that entry's second password, or the request returns `403` with `error.code` `4031`.

!!! warning "Behavior change for clients"
    A request on a link whose linked entry fails one of the conditions above returns `403` (`error.code` `403`). Links to entries you can read and use directly are unaffected.

#### Entry and Folder Ids Are in Lower Case (Behavior Change)

Server 20.0.0 answers the ids of entries and folders in lower case, such as `f1a2b3c4-d5e6-7890-abcd-ef1234567890`: those of items created through this API (`POST /databases/{db}/entries`, `POST /databases/{db}/folders`), and those of items from an earlier server, which answered them in upper case. An item that another client created under an id of its own can carry that client's letter case, so a database can hold both forms.

!!! warning "Behavior change for clients"
    Treat an id as an opaque string, and compare ids without regard to letter case, also where your client keys a cache or a map by id: an id your client kept from an earlier server comes back in lower case. See the `id` field in [Entries](api-reference/entries.md) and [Folders](api-reference/folders.md).

#### `/content` Uploads That Cannot Be Stored Answer `400` (Behavior Change)

`PUT /databases/{db}/entries/{id}/content`, for a document or a certificate file, also answers `400` when the server cannot store the content it received. The message names why, and nothing is written.

This includes an upload that would take the database past 4 GiB, or would leave less than 1 GiB free on the disk that holds the databases; the entry keeps its content, and an empty upload is not refused.

!!! warning "Behavior change for clients"
    Show the message to the user, but match the status `400`, not the message, in code. Do not repeat the same upload unchanged, unless the message says the disk was nearly full and space has been freed.

#### Entry Templates Answer `404` on Entry Routes (Behavior Change)

The id of an entry template -- one of the templates a database keeps for new entries -- answers `404` on every `/databases/{db}/entries/{id}` route (`GET`, `PATCH`, `DELETE`, `/move`, `/content`, `/otp`), as an id the database does not hold.

!!! warning "Behavior change for clients"
    An id that answers `404` here is not an entry of the database; handle it like an unknown id.

#### `PUT` on `/entries` and `/entries/{id}` Answers `405` (Behavior Change)

`PUT` is taken by `PUT /databases/{db}/entries/{id}/content` alone. On `/databases/{db}/entries` and `/databases/{db}/entries/{id}` it answers `405 Method Not Allowed` with `Allow: GET, POST, DELETE, PATCH`, and nothing is changed. An entry is updated with `PATCH`.

#### A Folder Is Deleted Only With Everything in It (Behavior Change)

A folder is deleted only when the caller may see (use permission) and delete every sub-folder and entry inside it, at any depth:

- `DELETE /databases/{db}/folders/{id}`, in both modes, and `DELETE /databases/{db}/recyclebin/{id}` of a folder answer `403` with `error.code` `403` and the message "The folder contains an item you may not delete; nothing has been deleted." when an item inside may not be deleted; an item the caller may not see counts as one. The folder and everything in it stay as they were. On `DELETE /databases/{db}/folders/{id}` the check comes after the `403` / `4035` for an item another user's app has locked for editing.
- `DELETE /databases/{db}/recyclebin` (Empty Recycle Bin) leaves such a folder in the bin, as it leaves an item the caller may not delete, and destroys the other items.

See [Delete Folder](api-reference/folders.md#delete-folder).

!!! warning "Behavior change for clients"
    A plain `403` on a folder delete can concern the folder or something inside it: show `error.message` and do not retry. Match the status and code, never the message, which is localizable.

#### Empty Recycle Bin Destroys Everything It May, or Nothing (Behavior Change)

`DELETE /databases/{db}/recyclebin` weighs every item in the bin first and then destroys all the items the caller may destroy in one change of the database: when the call answers an error, nothing was destroyed. An item the caller may not see or may not delete stays in the bin, and so does a folder that holds such an item (see **A Folder Is Deleted Only With Everything in It** above), an entry protected by a second password, or a folder that holds one (see **Entries Protected by a Second Password Are Read-Only** above); the call answers `204`. When there is something to destroy, it answers `403` with `error.code` `403` where the database accepts no changes at the moment, and `503` with `error.code` `503` where the change could not be written (see **Changes That Cannot Be Written Answer `503`** below). See [Empty Recycle Bin](api-reference/recyclebin.md#empty-recycle-bin).

!!! warning "Behavior change for clients"
    After an error the bin is as it was: list it again before you tell the user what is left in it, and on `503` offer to try again later. A `204` does not mean that the bin is empty; list it to see what stayed.

#### `expires_at` Names a Calendar Day (Behavior Change)

An entry's `expires_at` is a calendar day, the day the entry expires, and the server answers it as midnight UTC of that day on a server in any time zone: an entry that expires on 31 December 2029, and a credit card valid through `12/2029`, answer `"2029-12-31T00:00:00.000Z"`. Earlier servers answered the server's local midnight of that day as a UTC instant, `"2029-12-30T23:00:00.000Z"` on a server one hour east of UTC.

A `POST` or `PATCH` takes the date part of `expires_at` as written, in the value's own offset: `"2029-12-31"`, `"2029-12-31T00:00:00.000Z"`, `"2029-12-31T00:00:00+02:00"` and `"2029-12-31T23:30:00-05:00"` all set 31 December 2029. `null` still clears it, and a value that is not ISO 8601 still answers `400`. On a credit card, whose expiry the database stores as the month of `valid_thru`, a written `expires_at` sets `valid_thru` to the month of that day and `expires_at` to the month's last day, and `null` empties `valid_thru`. See [Dates](api-reference/entries.md#dates).

!!! warning "Behavior change for clients"
    Show and compare `expires_at` by its date part read in UTC, never converted to local time. Send the day the user picked as `YYYY-MM-DD` or as midnight UTC of that day (`YYYY-MM-DDT00:00:00.000Z`), not as the user's local midnight converted to UTC: east of UTC that names the day before.

#### `purchase_date` and `birth_date` That Are Not ISO 8601 Dates Answer `400` (Behavior Change)

A `POST` or `PATCH` whose `license.purchase_date` or `identity.birth_date` is not an ISO 8601 date -- another string, a date that does not exist such as `"2025-02-30"`, a number, `true`, an array or an object -- answers `400` "Field license.purchase_date must have ISO-8601 format." (or `identity.birth_date`), as `expires_at` does, and the stored date stays as it is. `""` clears the date, and `null` keeps its rule. See [Dates](api-reference/entries.md#dates).

#### Folder Objects Carry `entry_count` and `folder_count`

Every folder object -- `children`, search, `GET /databases/{db}/folders/{id}`, the answers of `POST`, `PATCH` and move, and the recycle bin -- carries two read-only integers right after `updated_at`: `entry_count` and `folder_count`, the entries (links included) and subfolders at any depth that the caller may see. The keys are absent on earlier servers, so their presence is a client's feature test.

#### Search Matches Every Word and the Additional URLs (Behavior Change)

`GET /databases/{db}/search` splits `q` into words at white space and finds an item that holds every word, in any order, each in any of the fields the search looks at: the name, login, URL, comments and tags, and now also the additional URLs (`urls`). `Test Device` finds "Test One Device", and `q=squareup.com` finds an entry whose additional URL is `*squareup.com*`. A query of one word finds what it found before; a query of several words can find more than on earlier servers, which matched `q` as one text. A word given more than once counts once, and only the first 16 different words count.

Every search result carries `path`, the folders it lies in, nearest first (`[]` at the top of the database), in the form of [Path / Breadcrumb](api-reference/folders.md#path-breadcrumb). Every `password` and `custom` entry carries `urls` in the compact representation too -- in lists, search results, the recycle bin and the answers of `POST`, `PATCH` and move --, `[]` when it has none. Both keys are absent on earlier servers, so their presence is a client's feature test. See [Search](api-reference/search.md).

#### A `category` Is Stored Trimmed and in the List's Spelling (Behavior Change)

`POST` and `PATCH` of an entry and of a folder store the `category` trimmed of surrounding spaces, and an empty `category`, or one of spaces only, means no category. Where the database's category list holds the name in another letter case, the item takes the list's spelling: sending `"banking"` where the list holds `"Banking"` stores `"Banking"`, and the response answers it so. A `PATCH` gives the item's category the list's spelling whether or not the body sent a `category`. Nothing is refused for a category. See [How a Category Is Created](api-reference/databases.md#how-a-category-is-created).

#### A Passkey That Holds Its Key and a Document That Holds a File Keep Their Type (Behavior Change)

A `PATCH` that changes the `type` of a `passkey` that holds its key, or of a `document` that holds a file, answers `400` -- "A passkey cannot be changed into another type of entry." or "A document cannot be changed into another type of entry while it holds a file." -- and nothing is changed: the key and the file have no place in another type. A passkey without a key and a document without a file change their type as the other types do. See [Update Entry](api-reference/entries.md#type-type).

#### Entry Types the Database's Policies Do Not Allow Answer `400` / `4009` (Behavior Change)

The policy **Allowed entry types** (`content.entry_types.allowed`), set for the server or for a database, applies to REST as well: `POST .../entries` of a type it does not allow, and a `PATCH` that changes an entry's `type` into such a type, answer `400` with the new `error.code` `4009` (`PD_ERRCODE_ENTRY_TYPE_NOT_ALLOWED`) and the message "This type of entry is not allowed in this database.", and nothing is written. Where nothing sets the policy, every type is allowed. An entry already of a type the policy no longer allows can still be read, changed, moved and deleted, and a `PATCH` that sends its own `type` again is not refused for it. While the server cannot read the database's policies, such a create or change of the type answers `503`. An app that syncs through the client channel reads the allowed types in `data_policy` of the answer of `POST .../session`. See [Allowed Entry Types](api-reference/entries.md#allowed-entry-types).

#### Files Larger Than the Database's Attachment Size Limit Answer `413` (Behavior Change)

The policy **Maximum size of an attachment** (`content.attachment.max_size`), set for the server or for a database, applies to REST as well: `PUT /databases/{db}/entries/{id}/content`, for a document or a certificate file, answers `413` with `error.code` `413` and a message that names the limit -- "The file is larger than the maximum size of an attachment in this database (64 KB). The content was not saved." -- for a body of more bytes than the limit, and nothing is written. A file of exactly the limit is stored, and an empty upload is not refused. The database's own value applies, but it cannot go above a value the server enforces, and where the database sets none the server's value applies; with nothing set the limit is 64 MiB, and at `0` no file can be added. Where the server cannot read the database's limit at the moment, an upload that is not empty answers `503`.

`GET /databases/{id}` and `GET /admin/databases/{id}` carry the limit as the new `attachment_max_size`, in bytes, after `recycle_bin`; it is `null` where the server cannot read the limit at the moment. The lists of databases do not carry it. See [Attachment Size Limit](api-reference/databases.md#attachment-size-limit) and [Upload Document or Certificate Content](api-reference/entries.md#upload-document-content).

!!! warning "Behavior change for clients"
    Read `attachment_max_size` and check a file's size before you upload it: the server reads the whole body before it answers `413`. Show the message to the user, but match the status and `error.code`, not the message, which is localizable, and do not repeat the same upload unchanged. Where the value is `null` or absent, the server still judges the upload.

#### A Reason Before an Entry's Values Are Read (Behavior Change)

The policy **Ask for a reason before revealing a secret value** (`audit.reason.reveal`) applies to REST as well. Where it is in force for a database, `GET /databases/{db}/entries/{id}` -- the full representation, with the password and the other values -- and `GET .../entries/{id}/otp` answer `403` with `error.code` `403`, `error.word` `reason required` and the message "Please give a reason. This database asks for one before a password or another protected value is shown." unless the request carries the user's reason; the whole read is refused, never answered with the values left out. The reason travels in the new request header `X-PD-Reason`: Base64 of its UTF-8 text, 1 to 512 characters, with no line break, control character or invisible formatting character; the CORS preflight allows it. On these routes, and on the deletes of the next entry, an `X-PD-Reason` that holds no reason answers `400` with "The reason is not valid. A reason has 1 to 512 characters and no line breaks.", whether a reason is asked or not. The reason given becomes the reason of the read's record in the audit trail, in place of the server's own text. Lists, search and the content of a document or a certificate are read without a reason, and the client channel keeps its own rule.

`GET /databases/{id}` and `GET /admin/databases/{id}` carry the database's audit settings as the new `audit`, after `attachment_max_size`: the object the client channel's Open a Database answers, `audit.log_secret_access`, `audit.reason.delete` and `audit.reason.reveal`, each a boolean. Where the server cannot read the settings at the moment, all three are `true`, and every such read needs a reason. The lists of databases do not carry it. See [A Reason for Reading or Deleting](api-reference/entries.md#users-reason) and [Audit Settings](api-reference/databases.md#audit-settings).

!!! warning "Behavior change for clients"
    Read `audit` each time the user opens a database. Where `audit.reason.reveal` is `true`, ask the user for a reason before you open an entry's details or show its one-time code, and send it in `X-PD-Reason`. On `403` with `error.word` `reason required`, ask for a reason and send the request again with it. Match `error.word`, never the message. A script that uses a long-lived API token sends a reason too.

#### A Reason Before Deleting (Behavior Change)

The policy **Ask for a reason before deleting** (`audit.reason.delete`), and the database's own setting to ask for a reason when deleting, apply to REST as well. Where one of them is on, `DELETE /databases/{db}/entries/{id}` and `DELETE /databases/{db}/folders/{id}`, in both modes, `DELETE /databases/{db}/recyclebin/{id}` and `DELETE /databases/{db}/recyclebin` answer `403` with `error.code` `403`, `error.word` `reason required` and the message "Please give a reason. This database asks for one before anything is deleted." unless the request carries the user's reason in `X-PD-Reason`, and nothing is deleted. The reason is checked after the caller's rights on the item and the check of an item that another user's app holds locked for editing; emptying the recycle bin asks for it whatever the bin holds. The reason given becomes the reason of the record in the audit trail, in place of the server's own text. `audit.reason.delete` in the `audit` of `GET /databases/{id}` says whether a database asks for it. See [A Reason for Reading or Deleting](api-reference/entries.md#users-reason).

!!! warning "Behavior change for clients"
    Where `audit.reason.delete` is `true`, ask for a reason in the confirmation of a delete, of destroying an item of the recycle bin and of emptying the bin, and send it in `X-PD-Reason`. On `403` with `error.word` `reason required`, ask for a reason and send the request again with it.

### Shared Secrets

#### Server Shared-Secret Policy Applied When a Secret Is Created (Behavior Change)

`POST /secrets` and `POST /admin/secrets` apply the server's shared-secret policy, the settings `shared_secret.*` of the server's policy as set on the Server Manager's *Policies* page, to every new secret. The policy is applied after the entry and permission checks and before the secret's `status` is set:

| Policy setting | Effect on the new secret |
|----------------|--------------------------|
| Channel for the secret's `protocol` (`https` or `pd-server`; `https` when omitted) not among `shared_secret.channels` | Refused: `403` "The server policy does not permit sharing over this channel." |
| Approval required (`shared_secret.approval_required`) | `approval_required` is set to `true`; the secret starts with `status` `pending_approval` |
| Minimum quorum, the policy setting `shared_secret.quorum` at server scope (`1` where it is not set; when the secret requires approval) | A `quorum_n` below the minimum is raised to it, and `quorum_m` is then raised to at least the new `quorum_n` |
| Second factor required (`shared_secret.require_second_factor`) | `require_2fa` is set to `true` for `pd-server` secrets; `https` secrets are not affected |
| Maximum number of opens (`shared_secret.max_opens`) | An `access_max` above the maximum is lowered to it; an `access_max` below `1` is set to it. An omitted `access_max` defaults to `1` |
| Maximum lifetime (`shared_secret.max_lifetime`) | `expires_at` is capped at the creation time plus the lifetime, and set to that when missing or `null`. The lifetime is applied exactly, including lifetimes shorter than a day. |

A secret that needs approval once the policy is applied is refused with `400` ("The approvers of this shared secret cannot give the number of approvals it needs. Each user can approve once: name more users, or a group.") where its approvers cannot give the approvals its `quorum_n` asks, at least one: each user `approver_ids` names approves once, and so does each member of a group it names, also through groups within groups (a disabled group counts for nobody), the author never. The channel refusal, the approval, quorum and second-factor settings, and exact lifetimes are new in Server 20.0.0; the caps on opens and lifetime were already applied. The policy only tightens a request: it never clears an `approval_required` or `require_2fa` that the creator asked for. Without a policy maximum, an `access_max` below `1` or a missing `expires_at` still returns `400`. The same policy applies to secrets created in the Windows client.

!!! warning "Behavior change for clients"
    Do not assume the request values were kept. Read the effective `status`, `approval_required`, `quorum_n`, `quorum_m`, `require_2fa`, `access_max` and `expires_at` from the `201` response, and handle `403` when the server does not allow the channel.

#### An Expiry in the Past Is Refused, and Revoke Names the State (Behavior Change)

`POST /secrets` and `POST /admin/secrets` answer `400` (`error.code` `400`) with the message "The expiry date of this shared secret is in the past. Choose a later date and time." when `expires_at` is at or before the server's current time, and create nothing. The expiry is checked once the entry is found and the caller's permissions on it are checked, so `404` and `403` come first, and before the server's shared-secret policy is applied. An omitted or `null` `expires_at` is not affected: the policy's maximum lifetime sets it, and without one the answer is `400`, as described above. The same rule applies to shared secrets created in the Windows client.

`POST /secrets/{id}/revoke` and `POST /admin/secrets/{id}/revoke` answer a secret that is already revoked, consumed or expired with `400`, as before, and the message names its state: "Access to the shared secret has been revoked.", "The shared secret has been consumed and can no longer be accessed." or "The shared secret has expired and can no longer be accessed." The state is the one `GET` shows for the secret at that moment. The status code and `error.code` do not change.

!!! warning "Behavior change for clients"
    Send an `expires_at` that lies in the future, computed from the current time just before the request, or omit it where the server's policy sets a maximum lifetime. Match the status `400`, never the message, which is localizable.

#### Creating a Secret Requires Read Permission (Behavior Change)

`POST /secrets` and `POST /admin/secrets` now require `read` permission on the entry named by `entry_id` (in the database named by `database_id`), in addition to `share`. A caller who holds `share` without `read` receives `403 Forbidden` (body `error.code` = `403`). Existing secrets are not affected.

#### Recipients and Approvers Are User and Group Ids (Behavior Change)

`recipient_ids` and `approver_ids` of a shared secret hold the ids of users and groups of the server. A caller is a recipient or an approver when the list names the caller's own id or a group the caller belongs to, also through groups within groups; a disabled group, and membership through one, counts for nobody. An id matches only as a whole id, without regard to letter case.

- **Create and update.** `POST /secrets`, `POST /admin/secrets` and `PATCH /admin/secrets/{id}` answer `400` when `recipient_ids` or `approver_ids` holds an id that names no user or group of the server ("A recipient or an approver of the shared link is no user or group of this server."), and when `approver_ids` names the author ("The author of a shared link cannot approve it."). Nothing is created, and a `PATCH` answered `400` leaves the secret as it was. On a create, these checks come once the body is read and the database is looked up (`404` where it does not exist), before the entry is.
- **Approvers of the database.** Each approver `approver_ids` names must be one of the approvers of the secret's database: its `db_supervisors`, and, where its `include_server_supervisors` is `true`, the users and groups the server's policy setting `shared_secret.approvers` lists and the members of those groups, also through groups within groups. Otherwise `POST /secrets` and `POST /admin/secrets` answer `400` ("An approver of the shared link is not one of the approvers of this database."), once the entry is found and the caller's permissions on it are checked: `404` and `403` come first. `PATCH /admin/secrets/{id}` checks this only for the approvers its body adds to the secret's `approver_ids`, and for every approver where it changes `database_id`; the approvers a secret names already stay valid and can still approve it.
- **Approve and reject.** `POST .../approve` and `POST .../reject`, in client and admin scope, need a caller that `approver_ids` names, directly or through a group, and who is not the secret's author; any other caller gets `403`.
- **Link tokens.** `open_uuid` and `approve_uuid` follow the same matching; see **Link Tokens Returned Only to Those They Are For** below.

See [Recipients and Approvers](api-reference/secrets.md#recipients-and-approvers).

!!! warning "Behavior change for clients"
    Send ids, taken for example from `GET /users` and `GET /groups`, never names, and leave the author out of `approver_ids`. Offer the author no approve or reject action on their own secret. Match the status `400` or `403`, never the message, which is localizable.

#### Link Tokens Returned Only to Those They Are For (Behavior Change)

In the full secret representation, the link tokens depend on who is asking:

| Field | Returned to | Omitted for |
|-------|-------------|-------------|
| `open_uuid` | the secret's author, and the callers `recipient_ids` names, directly or through a group | everyone else |
| `approve_uuid` | the secret's author, and the callers `approver_ids` names, directly or through a group | everyone else |

A listed group counts for its members, also through groups within groups, and a disabled group for nobody, as described under **Recipients and Approvers Are User and Group Ids** above. The rule depends on the caller's role in the secret, not on the scope. Administrators using `/admin/secrets` receive a token only if they are the author or are listed for it. The rule applies to every response that carries the full representation:

- create, in client and admin scope
- `GET` by id, in client and admin scope
- `PATCH` by id (admin scope only)
- the `approve`, `reject` and `revoke` responses, in client and admin scope

In client scope, `GET` by id and `revoke` are available only to the author, so those responses always carry both tokens.

The list representation carries neither token, as before. No other field is affected by this change.

!!! warning "Behavior change for clients"
    Treat `open_uuid` and `approve_uuid` as optional. A missing field means the token is not for this caller; it is not an error. The author receives both in the `201` response of the create call.

#### Deleting a Secret in Admin Scope Requires a Server Administrator or the Author (Behavior Change)

`DELETE /admin/secrets/{id}` returns `403` (`error.code = 403`) unless the caller is a server administrator, a super-administrator or the secret's author. This is the same rule as `POST /admin/secrets/{id}/revoke`. A secret that does not exist still returns `404`. `DELETE /secrets/{id}` in client scope still requires the author.

!!! warning "Behavior change for clients"
    Handle `403` on this call. Detect it by the status and `error.code`, not by the message text, which is localized. No field names, response bodies or other status codes change.

#### Fix: `include_totp` Applied to Shared Links (Behavior Change)

`include_totp` on a shared secret decides whether the recipient gets the shared entry's one-time code. The default is `true`, also when the field is omitted on `POST /secrets` and `POST /admin/secrets`:

| `include_totp` | `https` secret | `pd-server` secret |
|----------------|----------------|--------------------|
| `true` | The shared-link page (`/shared/<open_uuid>`) shows the code that is current at the moment the page is opened, with a copy button. The page does not refresh the code and never shows the seed. | The TOTP seed travels with the entry, so the recipient's client computes the codes itself. |
| `false` | The page shows no one-time code. | The entry is delivered without its TOTP seed, the history it carries included. |

Servers before 20.0.0 accepted and echoed the value but neither kept it across a restart nor applied it: every shared link behaved as `true`, and a secret created with `false` reported `true` again after the next restart. Server 20.0.0 applies the value each time a secret is opened and keeps it across restarts. The fix matters more now that a seed can be written with one REST call (see [One-Time Codes (TOTP)](#one-time-codes-totp)): "write a seed, then share the entry" handed out the code, or over `pd-server` the seed, even when the creator had asked for `false`.

The page shows a code only when the entry can produce one -- the condition behind `has_otp`. An entry whose stored TOTP settings are invalid (`totp.state` `invalid`), or whose type is `encrypted_file` or `certificate` (`totp.state` `unsupported`), shows its other fields without a code. `PATCH /admin/secrets/{id}` accepts `include_totp` as before; an omitted value keeps the stored one. The server's shared-secret policy does not change the value, and secrets created in the Windows client carry `true`.

!!! warning "Behavior change for clients"
    A client that sent `include_totp: false` and relied on the code still showing must send `true` or omit the field. A client that sends `false` for every secret now shares entries without their one-time code. A secret that was created with `false` on an earlier server reports `true` after the upgrade (earlier servers never kept the value): read `include_totp` of the secrets that can still be opened, and set it to `false` with `PATCH /admin/secrets/{id}` where the creator had asked for that. No field names, status codes or response shapes change.

### Passkeys (WebAuthn)

#### Passkey Responses Verified Against the Relying Party (Behavior Change)

`POST /auth/webauthn/complete` (sign-in) and `POST /me/passkeys/complete` (registration) check every WebAuthn response against the server's relying party ID (RP ID). The begin endpoints return that ID as `publicKey.rpId` for sign-in and `publicKey.rp.id` for registration. A response is accepted only if all of these hold:

- `clientDataJSON.origin` is present, its scheme is `https` (or `http` when the host is `localhost` or a name under it), and its host equals the RP ID or is a subdomain of it.
- `authenticatorData.rpIdHash` is the SHA-256 hash of the RP ID.
- The user-present (UP) flag is set.
- The user-verified (UV) flag is set when the server's user-verification setting for that ceremony is **required**, which is the default. With any other setting (`preferred`, `discouraged`, or none), UV is not required.
- The response does not report a credential as backed up without being backup-eligible (BS = 1 with BE = 0).

On `/auth/webauthn/complete`, a failed check returns the generic passkey sign-in failure: `401`, with `error.code` `401`. It counts toward the IP address lockout like any other failed sign-in. On `/me/passkeys/complete`, a failed check returns `400`, and `error.message` describes the check that failed. That text is for display and logging only and may be localized, so do not parse it. The options returned by the `begin` endpoints are unchanged.

!!! warning "Behavior change for clients"
    Run both ceremonies from an origin whose host is the server's RP ID or a subdomain of it. Pass the options from the `begin` endpoint to the browser unchanged, including the user-verification requirement: `publicKey.userVerification` for sign-in, `publicKey.authenticatorSelection.userVerification` for registration.

#### Passkey Key Types and Algorithms (Behavior Change)

Passkey registration (`POST /me/passkeys/complete`) accepts only these credential public keys:

- EC2 keys on P-256 or P-384, with `x` and `y` each exactly the curve width: 32 bytes for P-256, 48 bytes for P-384
- RSA keys, with both `n` and `e` present

Other key types and curves, such as P-521, secp256k1 or Ed25519, answer `400`. Signatures are verified only for COSE algorithms `-7` (ES256), `-35` (ES384) and `-257` (RS256). This covers `packed` attestation statements (self or `x5c`) and sign-in assertions; any other algorithm is refused.

The labels of a COSE key may appear in any order. Attestation formats `none`, `packed` and `tpm` are accepted as before. For `tpm`, the key in `pubArea` must be P-256, P-384 or RSA and must match the credential key. The algorithms advertised in the registration options (ES256, ES384, RS256) are unchanged.

#### Passkey `sign_count` Is the Authenticator's Counter; Names Kept Across Restarts (Behavior Change)

`sign_count` holds the signature counter that the authenticator reported the last time the server verified a sign-in with the passkey. It appears only in the full passkey representation: the `201` response of `POST /me/passkeys/complete` and the `200` response of `PATCH /me/passkeys/{id}`. List responses (`GET /me/passkeys`) use the compact representation and do not include it. It is not a count of sign-ins:

- It is `0` for a newly registered passkey. It is also `0` for a passkey registered on an earlier server version, until its first sign-in on Server 20.0.0.
- It stays `0` for synced passkeys whose authenticators always report zero.
- It is the value the authenticator reports. Between sign-ins it can go up by more than one or stay the same.

A passkey's `name`, whether given at registration or set with `PATCH /me/passkeys/{id}`, is kept across server restarts. `sign_count` is stored with the passkey too. A sign-in does not make the server save on its own, though, so after a restart `sign_count` and `last_used_at` can show values from before the most recent sign-ins.

!!! warning "Behavior change for clients"
    Do not display or use `sign_count` as a usage counter. Use `last_used_at` to show when a passkey was last used.

### Requests and Errors

#### Request Bodies Must Be Valid JSON (Behavior Change)

Every v2.0 endpoint that reads a JSON request body now refuses a body it cannot parse as a JSON object. The following answer `400` (`error.code = 400`, "Malformed JSON request body.") before anything is changed:

- a JSON object that is truncated or contains a syntax error
- a body that contains only whitespace
- an empty body (`Content-Length: 0`)

This applies to:

- the `POST` and `PATCH` routes for databases, users, groups, alerts, permissions, secrets, entries and folders
- the entry and folder `/move` routes
- `PATCH /me`, `POST /me/password` and `POST /admin/users/{id}/password`
- `POST /auth/webauthn/begin` and `POST /auth/webauthn/complete`
- `POST /me/passkeys/complete` and `PATCH /me/passkeys/{id}`

`POST /auth/login` and `POST /secrets/{id}/approve` (and `POST /admin/secrets/{id}/approve`) do not reject an empty body as malformed: an HTTP Negotiate retry of the login sends none, and the approval body is optional. A non-empty body on these endpoints must still be valid JSON. On `POST /auth/login`, `POST /auth/webauthn/begin` and `POST /auth/webauthn/complete`, a `400` for a malformed body does not count as a failed sign-in.

The message text can be localized; check the status and `error.code`, not the message.

!!! warning "Behavior change for clients"
    Always send a JSON object as the request body, and send `{}` when a request has no body fields -- for example a `PATCH` on an entry or folder that only sets `X-New-Second-Password`. A request that answers `400` has to be corrected before it is retried.

#### Chunked Request Bodies Answer `411 Length Required` (Behavior Change)

Every request body must state its size in a `Content-Length` header. A request that carries a `Transfer-Encoding` header - of any value, and whether or not it also sends a `Content-Length`; `chunked` is the one clients send - is refused with HTTP `411 Length Required` and `error.code` `411`:

```json
{
  "error": {
    "code": 411,
    "message": "Send the request body with a Content-Length header. Chunked transfer encoding is not accepted."
  }
}
```

The refusal happens while the request headers are being read: the body is never read, the check runs before authentication, and the connection is closed afterwards. It applies to every method and every path, including a path that would otherwise answer `404` or `410`, a mirror server's `403` and an address under an IP lockout. A request that carries both a `Transfer-Encoding` and a `Content-Length` answers `411`, not `413`, even when the length alone would have been over the limit: the length is not trusted, because it does not describe what would be read.

Like the header-stage `400`, `408` and `413`, this answer is produced before the headers a normal response carries are added. The payload is the JSON error object above, but it is sent with `Content-Type: text/html; charset=utf-8` and without CORS or `Cache-Control` headers. A browser reports a network error rather than a status, and a generated client that picks its deserializer from `Content-Type` will not parse it. Match the HTTP status and parse the body without relying on its type.

A request that sends *neither* header is unaffected: the server never reads a body whose size was not announced, so there is nothing to refuse. A `POST` or `PUT` that puts body bytes on the wire without announcing them still receives the HTTP layer's own bare `411`, whose body is announced in the response headers but never sent before the connection closes, so most clients report a truncated response rather than the status - unchanged from Server 19.x. A request that announces no length and sends no bytes is not refused either, but an endpoint that needs a body then fails it with `500`: always send a `Content-Length`, `0` included.

!!! warning "Behavior change for clients"
    No Password Depot client is affected: the web client, the Android client and the PowerShell example client all send bodies of known length. Third-party integrations that stream their request bodies are. **.NET `HttpClient` is the common case** - `PostAsJsonAsync`, `JsonContent` and `StreamContent` over a non-seekable stream send `Transfer-Encoding: chunked` by default, on ordinary JSON calls as well as on uploads. Buffer the body so its length is known (`StringContent`, `ByteArrayContent`, `await content.LoadIntoBufferAsync()`, or a seekable stream); setting `request.Headers.TransferEncodingChunked = false` does **not** help, as the request still goes out chunked. The same applies to `curl -T -`, an explicit `-H "Transfer-Encoding: chunked"`, `Invoke-WebRequest -TransferEncoding chunked`, Python `requests` with a generator body and Node streams without a length. A **reverse proxy in streaming mode** (nginx `proxy_request_buffering off`, some cloud load balancers) passes the client's own framing through, so an upload that arrived with a `Content-Length` still has one; a body whose length the proxy does not know - a streaming client, or an HTTP/2 front end - becomes chunked upstream and now receives `411`. Leaving request buffering on (the nginx default) makes the proxy state a length whatever the client did.

#### Connections Are Reused Between Requests (Behavior Change)

The server now keeps an HTTP/1.1 connection open between requests. Servers before 20.0.0 closed it after every response, so every call paid a TCP handshake and a TLS handshake. No client change is required - browsers, OkHttp, .NET `HttpClient` and `Invoke-RestMethod` all reuse connections by default - but several answers are different on the wire. The full description is in [Connections](api-reference/overview.md#connections).

- `Connection: close` in a request is still honoured, and an HTTP/1.0 request without `Connection: keep-alive` is still answered and closed.
- Every response that keeps the connection carries `Keep-Alive: timeout=13` (advisory).
- **An idle connection is closed silently after 15 seconds** - no `408`, no response of any kind. A client must be prepared to open a new connection, and **should retry an idempotent request once** when it fails on a connection taken from a pool.
- **A `404` no longer closes the connection.** On Server 19.x every `404` did. This matters most for the answers that are now routine: `4041` (entry has no one-time code) and `4042` (icon not in this database).
- After **1000 requests** on one connection the server answers with `Connection: close` and expects a new one.
- At most **1024 connections** are served at a time. Above 75 % of that the server stops granting keep-alive, and above the cap a new connection is refused at TCP level, before the TLS handshake and with no HTTP answer - indistinguishable from the server being down. Servers before 20.0.0 had no cap.
- **No bytes may be sent between requests.** A stray blank line before a request line makes the server drop the connection without an answer.
- An administrator can restore the previous behaviour with `RESTKeepAlive=0` in `pdserver.ini`. The file is read at service start, so that means stopping the service, changing the setting and starting it again.

!!! warning "Behavior change for clients"
    Windows PowerShell 5.1 scripts that **sleep between calls** can now meet the server's idle close: a `POST` that races it fails with *"A connection that was expected to be kept alive was closed by the server."* Add `-DisableKeepAlive` to those calls or retry once; PowerShell 7 retries by itself. Behind a **reverse proxy with upstream keep-alive**, set the proxy's upstream idle timeout below `RESTKeepAliveTimeout` (or raise the server's above the proxy's) so that the proxy is the closing side; otherwise a non-idempotent request racing the close surfaces as a `502`. Windows integrated sign-in through a connection-sharing proxy is not supported.

#### `400` When `Content-Length` Is Sent Twice

A request that carries more than one `Content-Length` header is refused with `400 Bad Request` and `error.code` `400`, while the headers are being read, before the body is read, and the connection is closed ([RFC 7230 &sect;3.3.3](https://datatracker.ietf.org/doc/html/rfc7230#section-3.3.3)). Neither value is used. The server reads the first of the two; a front end that reads the last forwards more bytes than the server reads, and on a reused connection the remainder would be read as the next request. Send exactly one `Content-Length`. Like the other header-stage refusals, the body is the JSON error object labelled `text/html; charset=utf-8`.

#### `408` When the Request Headers Stop Arriving

If a request's header block stops arriving part-way through - silence for longer than the idle timeout between the request line and the blank line that ends the headers - the server answers `408 Request Timeout` with `error.code` `408` and closes the connection. The body is never read and the request is not dispatched. This is **not** what an idle connection being closed looks like: that is silent and carries no response. A client that receives `408` may retry on a new connection. Like the other header-stage refusals, the body is the JSON error object labelled `text/html; charset=utf-8`.

#### Databases That Accept No Changes or Are Not Converted Answer `403` and `501` (Behavior Change)

- **`403`.** A request that would change a database that accepts no changes at the moment, or an item that the database keeps read-only, answers `403` with `error.code` `403`, and nothing is written. Reading the database still works.
- **`501`.** A database that the server holds but has not converted to the new format answers every request for its contents with `501` and the message "This database is not available on this server: it has not been converted to the new format.": the routes under `/databases/{db}/` (children, entries, folders, search, categories, icons, recycle bin), every method on `/admin/databases/{db}/permissions`, `PATCH /admin/databases/{id}`, and a shared secret created for one of its entries. The database is still listed by `GET /databases`. A `501` keeps its own message; it is never replaced by the general text of a `500`.

See [Error Codes](api-reference/overview.md#error-codes).

!!! warning "Behavior change for clients"
    Match the status and `error.code`, never the message. A `501` for a database's contents does not mean that the route is unsupported: keep the database in the list and tell the user that it cannot be opened on this server; show `error.message`. A plain `403` on a change can also mean that the database, or the item, accepts no changes; nothing was written, so keep the user's input.

#### Changes That Cannot Be Written Answer `503` (Behavior Change)

A change to a database's contents that the server could not write to the database file answers `503 Service Unavailable` with `error.code` `503` and the message "The database cannot be changed at the moment. Try again later.", and nothing is written: the database is as it was before the request. A change that the database refuses for what the request asks -- an id that exists already, or a move the folder tree does not allow -- still answers `409`.

!!! warning "Behavior change for clients"
    On `503` keep the user's input and offer to try again later; do not repeat the request in a tight loop. Match the status, never the message.

#### `HEAD` Requests (Behavior Change)

`HEAD /file/<icon>` answers as `GET` does -- the status, `Content-Type: image/svg+xml`, `Content-Length` and the other headers -- without the body; a name that is not a standard icon answers `404`. `HEAD` on a `/v2.0/` route, and on `/temp/` and `/shared/` paths, answers `405 Method Not Allowed` with `Allow: GET, POST, PUT, PATCH, DELETE, OPTIONS`, before any authentication. `HEAD` on a `/v1.0/` path answers `410`. See [HTTP Methods](api-reference/overview.md#http-methods).

### Shared-Link Page

#### Shared-Link Page: Copy Confirmation for RDP, PuTTY and TeamViewer Entries

This applies to the shared-link page (`/shared/...`) for RDP, PuTTY and TeamViewer entries. The tooltip of the Computer / Host / Partner ID row has its own element id, `tooltip-url`, matching the row's input id `url`. Copying that row shows the confirmation next to it, and copying the login shows it next to the login.

### Fixes

#### One-Time Codes Counted in UTC

The server counts every one-time code on its clock in true UTC:

- `GET /databases/{db}/entries/{id}/otp` (both `code` and `expires_in`)
- the TOTP code on the shared-link page
- the authenticator-app (TOTP) codes checked at two-factor login

Standard authenticator apps count on the same UTC time base. With a correctly set server clock, codes stay in step with those apps across daylight saving time changes, including the hour that repeats when daylight saving time ends. No fields, formats or status codes change.

#### Default Icon of Document Entries

A `document` entry without an icon of its own reports `icon` `ico133.svg`, the document icon every other Password Depot client shows. Earlier servers reported `ico132.svg`, the icon of encrypted-file entries.

#### Credit-Card `valid_thru` in `MM/YYYY` Form

`GET` answers `credit_card.valid_thru` in the documented `MM/YYYY` form, whichever client saved the card, so a value read can be sent back unchanged in `PATCH` and the card keeps its month; an empty `valid_thru` stays empty.

#### `license.purchase_date` and `identity.birth_date` Taken as Written

A `POST` or `PATCH` takes the date part of `purchase_date` and `birth_date` as written, in the value's own offset, so `"2025-01-15T00:00:00+02:00"` stores 15 January 2025. A date before 1900 is stored and answered as that day. Where the database holds a value in one of these fields that names no date -- for example a text another application stored there -- `GET` answers `null`, and a `null` sent back leaves that value as it is: an entry read and saved again keeps it. `""` clears the field. See [Dates](api-reference/entries.md#dates).

#### Custom Field Values in Their Type's Form

The `value` of a custom field of the type `date`, `decimal` or `boolean` is answered in the form in which the database stores it, still as a string: a `date` as the calendar day `YYYY-MM-DD` (`"2029-12-31"`), a `decimal` with `.` as its separator and no grouping (`"0.50"`), a `boolean` as `true` or `false`. A `number` is its digits, and a value that does not fit its type's form is answered as the text stored. A write accepts these forms and also a decimal comma, `1` / `0` for a boolean and a date as a day number counted from 30 December 1899, and a `value` read and sent back unchanged leaves the field as it was. See [Custom Field Values](api-reference/entries.md#custom-field-values).

#### Credit-Card `valid_thru` Checked as `MM/YYYY`

A `POST` or `PATCH` accepts `credit_card.valid_thru` in the exact form `MM/YYYY` -- seven characters, a month from `01` to `12`, a `/` and a year from `1950` to `2199` -- or `""` for no expiry. Any other value answers `400` with nothing written, among them `"12/29"`, `"12-2029"` and a value with spaces around it.

#### `param_str` Stored

`POST` and `PATCH` store the top-level `param_str` of a `password` or `custom` entry -- the command line parameters `GET` answers -- and `GET` and the Windows client show the value sent. A `param_str` that is not a string answers `400` with nothing written. Other types keep their command line in their sub-object, as `rdp.cmd_line` and `putty.cmd_line`.

#### A Type Change Starts the New Type's Values Empty (Behavior Change)

A `PATCH` that changes an entry's `type` into another type than `password` and `custom` starts the new type's own values empty, so that none of the old values stands in a field of the new type with another meaning; the new type's sub-object in the same `PATCH` fills its fields, and the old values are kept as custom fields (see the next section). Between `password` and `custom` the custom fields stay. A `credit_card` takes its `valid_thru` from the entry's `expires_at`. See [Update Entry](api-reference/entries.md#update-entry).

#### A Type Change Keeps the Values as Custom Fields (Behavior Change)

A `PATCH` that changes the `type` of an entry keeps every value of the old type's sub-object that the table under Update Entry names and that is not empty as a custom field, in every direction, under its English name in Password Depot for Windows -- for example `Card Number`, `Expires On` or `ZIP` --, with the type of its value. Custom fields the entry already holds besides its type's values stay as they are, behind them. On a type other than `password` and `custom` the kept fields follow the new type's values and are read-only, and changing the type back does not move them into the type's own values. A change into `encrypted_file`, whose fields are its file references, answers `400` "An entry that holds values cannot be changed into an encrypted file." while the entry holds any value of its type or a custom field with a value, and nothing is changed. The card brand, the PuTTY protocol and the TeamViewer mode are written in words, a card's `valid_thru` as its `MM/YYYY` text; a credit card's number and security code, the PINs and the passwords are secret fields. A passkey's algorithm and counter are not kept, and a passkey that holds its key and a document that holds a file keep their type (see **A Passkey That Holds Its Key and a Document That Holds a File Keep Their Type**). A software licence keeps its protection mark, which the `license` sub-object does not show, as a field `Protected` with the value `Yes` where the mark is set, and a value that is already among the custom fields under the same name and with the same value is not added a second time. The common fields keep their values, also where the new type does not show them: an `information` entry carries no `pass`, but keeps the password the entry had. The names are listed under [Update Entry](api-reference/entries.md#update-entry).

#### Custom Fields of Every Entry Type (Behavior Change)

The full representation of an entry of every type but `encrypted_file` carries `custom_fields`. For a `credit_card`, an `identity` and the other types besides `password` and `custom`, the list holds the custom fields the entry has besides its type's values -- for example from an import --, in their order and with the same members as on a `password` entry; a field stored as a secret is answered with `secret` `true`, and an entry without such fields answers `[]`. The type's values stay in its sub-object and are never in the list. On these types the list is read-only. A `POST` or `PATCH` of such an entry accepts `custom_fields` only where it changes nothing -- the list a `GET` of the entry returned, or `[]` where the request gives the entry its type -- and writes nothing of it; any other list answers `400`, and on `PATCH` an entry sealed for you answers `403` to such a list. An entry sent back as it was read is not refused for its `custom_fields`. The compact representation carries no `custom_fields`, and the files of an `encrypted_file` stay in `encrypted_file.files`. See [Custom Field Object](api-reference/entries.md#custom-field-object).

#### Card Brand `other` and Unknown Words (Behavior Change)

`credit_card.card` answers and takes `other`, the brand Other of the Windows client. A write of `credit_card.card`, `putty.protocol` or `teamviewer.mode` with a word that is not one of the documented ones answers `400` with nothing written, and `""` or `null` leaves the stored value as it is, so that a `credit_card`, `putty` or `teamviewer` object sent back as `GET` answered it keeps the brand, the protocol and the mode. See [Type-Specific Fields](api-reference/entries.md#type-specific-fields).

#### Group Names Checked as in the Server Manager (Behavior Change)

`POST /admin/groups` and `PATCH /admin/groups/{id}` answer `400` for a `name` with one of the characters `\` `/` `:` `*` `?` `"` `<` `>` `|`, which the Server Manager does not take in a group name, and write nothing. The name a group already has may be sent back unchanged. See [Groups](api-reference/groups.md).

#### User Names Checked as in the Server Manager (Behavior Change)

`POST /admin/users` and `PATCH /admin/users/{id}` answer `400` for a `name` of a `password_depot` account with one of the characters `\` `/` `:` `*` `?` `"` `<` `>` `|`, which the Server Manager does not take in the name of such an account, and write nothing. The account type is the one the request leaves the account with (see [`account_type` Values](api-reference/users.md#account_type-values)); the name of an `ad`, `azure_ad` or `oidc` account is the directory's and is not checked. A `password_depot` account may send back the name it already has unchanged; a request that makes an account a `password_depot` account (`auth_modes`) has its name checked, sent anew or kept. See [Users](api-reference/users.md).

#### A Deleted Group Leaves Every `member_of`

Deleting a group -- with `DELETE /admin/groups/{id}`, in the Server Manager or by a directory synchronization -- removes its ID from the `member_of` of every user and every group, as [Delete Group](api-reference/groups.md#delete-group-admin) describes.

#### A `member_of` That Names No Group Answers `404` (Behavior Change)

`POST` and `PATCH` of `/admin/users` and `/admin/groups` answer `404` "The group {id} does not exist." (with the ID sent) for a `member_of` that adds the ID of a group that does not exist, and write nothing. The IDs a `member_of` already holds are not checked again, so a `member_of` sent back as `GET` answered it is accepted. A caller who may not change the `member_of` gets `403` first. See [Create User](api-reference/users.md#create-user-admin) and [Create Group](api-reference/groups.md#create-group-admin).

#### A Group Cannot Be a Member of Itself (Behavior Change)

`PATCH /admin/groups/{id}` answers `400` "A group cannot be a member of itself or of one of its own members." for a `member_of` that adds the group's own ID, or the ID of a group that is a member of it, directly or through other groups, and nothing of the group is changed. Only the IDs the request adds are checked: groups taken over from a directory keep the nesting the directory has, and removing a group from `member_of` is always possible. See [Update Group](api-reference/groups.md#update-group-admin).

#### A Group Cannot Take Another Group's Name (Behavior Change)

`PATCH /admin/groups/{id}` answers `409` for a `name` that another group already has, with the letters A to Z in any letter case, as `POST /admin/groups` answers for a new group, and nothing of the group is changed. The name a group already has may be sent back unchanged. See [Update Group](api-reference/groups.md#update-group-admin).

#### A Type Sub-Object That Is Not an Object, and a Number That Is Not Whole, Answer `400`

A `POST` or `PATCH` of an entry whose type sub-object -- for example `credit_card` or `rdp` -- is a string, a number, an array, `true` or `null` answers `400` "Field "credit_card" must be an object." (with the type's name), and a member of the type integer -- for example `putty.port` or `passkey.alg` -- that is not a whole number or is too large for it, such as `22.5` or `99999999999`, answers `400` "Field "port" must be a whole number." (with the member's name). Nothing is written. A member named `password` or `custom`, which those types do not have, is ignored. See [Type-Specific Fields](api-reference/entries.md#type-specific-fields).

#### A PuTTY Port Outside 1 to 65535 Answers `400`

A `POST` or `PATCH` of a `putty` entry whose `port` is not a whole number from 1 to 65535 -- for example `0`, `70000`, `22.5` or `null` -- answers `400` "Field "port" must be a whole number from 1 to 65535." and writes nothing. See [Type-Specific Fields](api-reference/entries.md#type-specific-fields).

#### A Request Without Its JSON Body Answers `400`

An endpoint that reads a JSON body answers a request that sends none -- no `Content-Length`, or the body sent as a form -- with `400` and `error.code` `400` ("Malformed JSON request body."), as it answers an empty body. See [Length required](api-reference/overview.md#http-status-codes).

#### Entries of a Converted Database Protected by a Second Password

`GET` of such an entry, of its content and of its one-time code opens it with its second password in `X-Second-Password`, where the database lets the server open such entries - a database converted from an earlier server does, a new database and one added from an earlier version's file do not -, for that one request: a missing or wrong second password answers `403` / `4031`, too many wrong ones in a short time `429`, and an entry the server does not open there `403` / `4030`. `PATCH` answers `403` / `4030`. A list, a search or the recycle bin that holds such an entry answers as for any other entry, the row with `has_second_pass` `true`, `has_otp` `false` and the `totp` state `hidden`. The entry read with its second password also carries the user name, the comments, the URLs and an `rdp`, `putty` or `teamviewer` entry's host where the earlier version kept them under the second password. See [Second Password Protection](api-reference/entries.md#second-password-protection).

### Documentation Corrections

These correct the documentation only; the server's behavior is described as it has been.

- **The compact list of permissions carries identity and validity only.** The reference named `allow` and `deny` among the members of a list response; `GET /admin/databases/{db}/permissions` returns `id`, `principal_id`, `issuer_id`, `valid_from` and `valid_until`, and the rights are in the full representation.
- **An element of `entry_allow` names its entry or folder in `id`.** The OpenAPI document called the member `target_id`.
- **`license.purchase_date` and `identity.birth_date` are date-time strings.** The OpenAPI document gave them `format: date`. The server answers them as `YYYY-MM-DDT00:00:00.000Z`, as the entries reference shows, and the OpenAPI document now says `format: date-time`.
- **`PUT /databases/{db}/entries/{id}/content` over 64 MB answers `413`, not `400`.** The server refuses a `Content-Length` above the limit before it reads the body. `400` is used when the entry has no supported binary content or the `part` parameter is invalid for its type. The OpenAPI document and the test suite already said `413`. A chunked body never reaches that size check: any `Transfer-Encoding` header is refused with `411` while the request headers are read, see [Chunked Request Bodies Answer `411 Length Required`](#chunked-request-bodies-answer-411-length-required-behavior-change).
- **`Content-Type` is not required on that upload, and is not stored.** The server does not read it. The type reported by `document.type` (or a certificate file descriptor), and sent as `Content-Type` by `GET .../content`, is derived from the extension of the file name.
- **The file name field is `document.name`.** The reference called it `content_name` in two places; v2.0 has no such field. `Content-Disposition` on the upload sets `document.name`, and the download sends it back.
- **v2.0 responses have no `rights` string.** The overview described a permission string such as `"RMIDCFAPE-Y-HL"` on database and entry responses. That field belongs to REST API v1.0; v2.0 expresses permissions only as token arrays in the [permission rules](api-reference/permissions.md#rights-values).
- **`410`, `413` and `501` were missing from the status tables** of the overview: `410` for `/v1.0/` paths on Server 20.0.0, `413` for oversized request bodies, `501` for unsupported operations, such as one-time codes on `encrypted_file` and `certificate` entries.
- **The JSON examples** of entries and folders showed an `icon` that the server of the time would not have returned for them (it ignored `image_index`). With the change above they are now what Server 20.0.0 returns.
- **The `roles` table of the users reference and the `User.roles` enum of the OpenAPI document lacked `audit_reader`, `security_officer` and `backup_operator`.** The server writes these roles in `roles` and accepts them on `POST /admin/users` and `PATCH /admin/users/{id}`; see [`roles` Values](api-reference/users.md#roles-values).
- **The OIDC user ID is not always `sub`.** **OIDC Identities Matched Within Their Provider** called the user ID the provider's user-ID claim, "`sub` by default". The claim is set per provider in the Server Manager, and an Entra ID provider created there uses `oid`, the user's Entra Object ID; the other provider classes use `sub`. The entry now says so.
- **`PATCH /admin/users/{id}` answers the short form of the user.** The reference showed the full representation as its response. The server answers the fields every user representation has (`UserBasic` in the OpenAPI document, which named `User`) and no detail field such as `roles`, `member_of`, `disabled` or the AD attributes; read those with [`GET /admin/users/{id}`](api-reference/users.md#get-user-admin).
- **`GET /admin/audit` is described in the OpenAPI document**, with its filters (`start`, `end`, `user_id`, `channel`, `target_kind`, `event_kind_min`, `event_kind_max`), `limit`, the roles that may call it and the `X-Audit-*` response headers.
- **The OpenAPI document no longer lists `GET /databases/{db}/folders` and `GET /databases/{db}/entries`** (`listFolders`, `listEntries`): the server does not offer them, and the reference never described them. `POST` on both paths is unchanged. Browse a database with [List Children](api-reference/folders.md#list-children-navigation) and search it with [Search](api-reference/search.md).
- **Disabling an account ends its REST sessions.** **Disabled Accounts Refused on Every Request** said that disabling an account revokes none of its tokens. Disabling ends the account's REST sessions, a super-administrator's excepted; its session tokens then answer "Access token is invalid or expired.", and long-lived API tokens are refused while the account is disabled and accepted again once it is re-enabled, as the entry now says.
- **`GET /admin/databases` returns the databases the caller manages.** The OpenAPI document said that it returns every database regardless of the caller's permissions. A server administrator gets every database, a database administrator the databases whose `db_admins` lists them, and `total` counts the databases visible to the caller, as [List All Databases (Admin)](api-reference/databases.md#list-all-databases-admin) describes.
- **The QR code image of a `459` can be fetched within three minutes.** `459` under [Login Error Responses](api-reference/authentication.md#error-responses) said only that the image can be fetched once. It can be fetched once, within three minutes of the `459`; once it has been fetched, or once the three minutes have passed, its path answers `404`, and every `459` carries a new path. This is not new in Server 20.0.0; it was not documented. Fetch the image as soon as the `459` arrives, and send the login again for a new `459` when the user needs it later.
- **`4035` is answered only for an item that another user's app has locked for editing.** The reference, the overview, the OpenAPI document and the entries **`DELETE` Moves an Entry or Folder to the Recycle Bin**, **`/content` Uploads Refused While the Entry Is Being Edited** and **`PATCH` and Moves Refused While the Item Is Being Edited** said that a `DELETE`, `PATCH`, move or `/content` upload answers `403` / `4035` while another user is editing the item. Only an app that locks an item while its user edits it, an older client that does not use the [client channel](api-reference/channel.md), sets such a lock. The Windows client does not lock items, so a REST write to an entry or folder open for editing there is not refused. The entries now say so.

---

## Server 19.x -- v2.0 Released

REST API v2.0 was introduced in Password Depot Enterprise Server **19.1.0**. This section describes v2.0 as served by Server 19.2.x. Servers before 20.0.0 serve v1.0 alongside v2.0.

### Breaking Changes from v1.0

#### New URL Structure

API endpoints have been redesigned from verb-based commands to RESTful noun-based resource URLs with standard HTTP methods.

| v1.0 (Verb-based) | v2.0 (Noun-based) | Method |
|--------------------|--------------------| -------|
| `POST /login` | `POST /auth/login` | POST |
| `POST /logout` | `POST /auth/logout` | POST |
| `GET /oidc` | `GET /auth/oidc` | GET |
| `GET /list` | `GET /databases` | GET |
| `GET /list?db=...` | `GET /databases/{db}/children`, `GET /databases/{db}/folders/{id}/children` | GET |
| `GET /read?db=...&entry=...` | `GET /databases/{db}/entries/{id}`, `GET /databases/{db}/folders/{id}` | GET |
| `PUT /add` | `POST /databases/{db}/entries`, `POST /databases/{db}/folders` | POST |
| `POST /modify` | `PATCH /databases/{db}/entries/{id}`, `PATCH /databases/{db}/folders/{id}` | PATCH |
| `DELETE /delete` | `DELETE /databases/{db}/entries/{id}`, `DELETE /databases/{db}/folders/{id}` (one item per request) | DELETE |
| `POST /move` | `POST /databases/{db}/entries/{id}/move`, `POST /databases/{db}/folders/{id}/move` (one item per request) | POST |
| `GET /search` | `GET /databases/{db}/search` | GET |

`GET /databases/{db}/entries` without an id is not a listing and answers `404`. On Server 19.2.x both API versions are served side by side. Server 20.0.0 answers `GET`, `POST`, `PUT`, `PATCH` and `DELETE` requests to `/v1.0/` with `410 Gone` (see **REST API v1.0 Removed**).

#### Standard Bearer Token Authentication

Custom `access_token` and `client_id` headers have been replaced with the industry-standard `Authorization: Bearer <token>` header.

| Aspect | v1.0 | v2.0 |
|--------|------|------|
| Login response | `{"access_token": "...", "client_id": "..."}` | `{"access_token": "..."}` |
| Auth headers | `access_token: ...` + `client_id: ...` | `Authorization: Bearer ...` |
| Header count | 2 custom headers per request | 1 standard header per request |

#### Negotiate Authentication (Windows SSO)

New `"auth": "negotiate"` login method enables passwordless authentication via HTTP Negotiate (SPNEGO/Kerberos). The client's Windows process identity is used directly -- no username or password is sent in the request body. This is ideal for Group Managed Service Accounts (gMSA), scheduled tasks, and CI/CD pipelines in Windows domain environments.

#### Long-Lived Tokens for Service Accounts

The Password Depot Server Manager can generate **long-lived access tokens** for a user account, in client or admin scope, with an expiry date 1 to 730 days ahead (180 by default). Unlike session tokens, which lapse after 10 minutes without activity, they do not expire on inactivity, which makes them suitable for automation. A token is refused with `401` once it has expired or has been revoked or deleted in the Server Manager. Only a Super Administrator can generate, revoke or delete them. The token stops working at 00:00 on its expiry date. An admin-scope token is refused with `403` if its account has no Server Manager access, and a client-scope token for a Super Administrator account is refused with `401` ("The admin account cannot login from the client."). `POST /auth/logout` with such a token answers `200` with `"revoked": false` and `"token_type": "api_token"`, and neither revokes the token nor ends the account's session.

#### Native JSON Types

String-encoded values have been replaced with native JSON types throughout all responses and request bodies.

| Field type | v1.0 | v2.0 |
|------------|------|------|
| Booleans | `"1"` / `"0"` | `true` / `false` |
| Integers | `"42"` | `42` |
| Null values | `""` or date before 1901 | `null` |

Most timestamps that were never set are `null` (for example `expires_at` on entries and secrets, and `valid_from` / `valid_until` on permissions). Three fields carry the value `"1899-12-30T00:00:00.000Z"` instead: users `last_login`, and passkeys `created_at` and `last_used_at`. Treat that value as "never".

#### Folders as a Separate Resource

Folders are no longer marked by the `itemclass` field (`"-1"` in v1.0). They have their own endpoints to read, create, update, move and delete a folder, including `GET /databases/{db}/folders/{id}` for a single folder. There is no separate folder list. The `children` endpoints return folders and entries together, so tell them apart by `type`: folders have `"type": "folder"`.

| Operation | v1.0 | v2.0 |
|-----------|------|------|
| List folders | `GET /list?db=...` (filter by `itemclass`) | `GET /databases/{db}/children` or `GET /databases/{db}/folders/{id}/children` (listed together with entries, `"type": "folder"`) |
| Create folder | `PUT /add` with `itemclass: "-1"` | `POST /databases/{db}/folders` |
| Update folder | `POST /modify` | `PATCH /databases/{db}/folders/{id}` |
| Move folder | `POST /move` | `POST /databases/{db}/folders/{id}/move` |
| Delete folder | `DELETE /delete` | `DELETE /databases/{db}/folders/{id}` |

#### Standardized Error Format

The error response format has been restructured with a nested `error` object. `error.code` is a JSON number; in v1.0 `code` was a string.

**v1.0:**
```json
{
  "error": "Entry not found",
  "code": "404"
}
```

**v2.0:**
```json
{
  "error": {
    "code": 404,
    "message": "Entry not found"
  }
}
```

### New Features

#### Server Administration Endpoints

v2.0 adds comprehensive server administration capabilities that were not available in v1.0. They are served in the **admin scope** (log in with `"scope": "admin"`):

- **Users** -- Full CRUD management of server users (`GET/POST /admin/users`, `GET/PATCH/DELETE /admin/users/{id}`, `POST /admin/users/{id}/password`)
- **Groups** -- Full CRUD management of user groups (`GET/POST /admin/groups`, `GET/PATCH/DELETE /admin/groups/{id}`)
- **Permissions** -- Granular access control per database with database-level and entry-level rights, allow/deny model, validity periods, and seal workflow (`GET/POST /admin/databases/{db}/permissions`, `GET/PATCH/DELETE /admin/databases/{db}/permissions/{id}`)

In client scope, `/users` and `/groups` are a read-only directory (see **Client-Scope User and Group Directory**).

#### User Profile and Self-Service

- `GET /me` -- Retrieve the authenticated user's own profile (works in both client and admin scope)
- `PATCH /me` -- Update own profile; only `display_name`, `department` and `phone` are accepted (any other field returns `400`); returns the updated profile
- `POST /me/password` -- Change own password (requires current password verification)
- `GET /me/passkeys`, `POST /me/passkeys/begin`, `POST /me/passkeys/complete`, `PATCH/DELETE /me/passkeys/{id}` -- List, register, rename and delete own passkeys

#### Client-Scope User and Group Directory

Users and groups can be read outside the admin section, in a read-only compact representation. Any authenticated session can use these routes, and admin-scope sessions get the same compact form. Client applications can use them to look up users and groups by ID and name, for example when working with shared secrets. Full user and group management stays under `/admin/users` and `/admin/groups`.

- `GET /users`, `GET /users/{id}` -- List/get users (compact: `id`, `name`, `display_name`, `department`, `email`, `disabled`, `updated_at`)
- `GET /groups`, `GET /groups/{id}` -- List/get groups (compact: `id`, `name`, `description`, `department`, `email`, `disabled`, `updated_at`)

Lists are paginated with `offset` and `limit` and return `data`, `total`, `offset` and `limit`. An unknown ID, or any extra path segment after the ID, returns `404`. These routes accept only `GET`: `POST`, `PUT`, `PATCH` and `DELETE` return `405` with an `Allow: GET` header.

#### Alerts Management

New endpoints for managing server alert rules with full event type support, email notification recipients, and optional scoping to specific databases, users, or entries:

- `GET /admin/alerts` -- List all configured alerts
- `POST /admin/alerts` -- Create a new alert
- `GET /admin/alerts/{id}` -- Get alert details (including recipients and scope filters)
- `PATCH /admin/alerts/{id}` -- Update an alert
- `DELETE /admin/alerts/{id}` -- Delete an alert

#### Secrets (Shared Links) Management

New endpoints for sharing password entries with other users via secure links. Available in both client and admin scopes with an approval workflow:

- `GET/POST /secrets` -- List own secrets / create a shared secret (client scope)
- `GET/DELETE /secrets/{id}` -- Get or delete own secret
- `POST /secrets/{id}/approve` -- Approve a secret (designated approvers)
- `POST /secrets/{id}/reject` -- Reject a secret (designated approvers)
- `POST /secrets/{id}/revoke` -- Revoke own secret (author)
- `GET/POST/PATCH/DELETE /admin/secrets[/{id}]` -- Manage all secrets on the server (admin scope; see the [Secrets reference](api-reference/secrets.md) for the role each method requires)
- `POST /admin/secrets/{id}/approve`, `POST /admin/secrets/{id}/reject`, `POST /admin/secrets/{id}/revoke` -- Approval workflow in admin scope (approve and reject: designated approvers; revoke: the author or a server administrator)

Supports HTTPS (anonymous browser access) and `pd-server://` (binary client) protocols, configurable quorum-based approval, 2FA requirement, and access count limits.

#### Document Content Endpoints

One of the most requested features from customers: **document entries now support binary content retrieval and upload via the REST API**, a capability that was not available in v1.0. Entries of type `document` can store files up to 64 MB, and the content is managed via dedicated sub-resource endpoints:

- `GET /databases/{db}/entries/{id}/content` -- Download document content
- `PUT /databases/{db}/entries/{id}/content` -- Upload or replace document content (max 64 MB)

#### Type-Specific Fields

In the full representation (`GET /databases/{db}/entries/{id}`), entry types other than `password` and `custom` carry their type-specific attributes in a sub-object keyed by the entry type name (e.g., `"document": {"name": "report.pdf", "type": "application/pdf", "size": 2458621}`). `POST` and `PATCH` accept the same sub-object under the same key. This keeps the common entry schema clean and supports future type extensions without schema conflicts. Supported type sub-objects: `credit_card`, `license`, `identity`, `information`, `banking`, `document`, `rdp`, `putty`, `teamviewer`, `passkey`. The v1.0 `fields` array is replaced by `custom_fields`, which is only present for `password` and `custom` entry types, and by the type sub-object for all other types. Entry types `encrypted_file` and `certificate` are not supported by the REST API: they are left out of `GET /databases/{db}/children` and `GET /databases/{db}/search`, and reading one returns `501 Not Implemented`.

#### Database Management

Databases support full CRUD operations in the **admin scope**:

- `POST /admin/databases` -- Create a new database
- `PATCH /admin/databases/{id}` -- Update database settings
- `DELETE /admin/databases/{id}` -- Delete a database

In client scope, the database resource itself is read-only: `/databases` and `/databases/{id}` accept only `GET` and answer any other method with `405 Method Not Allowed`. Folders and entries inside a database keep their own write endpoints.

#### Pagination on All List Endpoints

All list endpoints support pagination through the `offset` and `limit` query parameters and return a standardized response envelope:

```json
{
  "data": [...],
  "total": 125,
  "offset": 0,
  "limit": 100
}
```

The exception is `GET /admin/audit`. It streams newline-delimited JSON (`application/x-ndjson`) with an optional `limit` and `X-Audit-*` response headers instead of the envelope.

#### Additional Error Code

- `409 Conflict` -- Returned when a request conflicts with the current state of a resource. Examples:
    - creating a user (`POST /admin/users`) or group (`POST /admin/groups`) with a name that is already taken
    - moving an entry or folder (`POST /databases/{db}/entries/{id}/move`, `POST /databases/{db}/folders/{id}/move`) to the folder it is already in, or moving a folder into itself or one of its own subfolders
    - renaming a passkey (`PATCH /me/passkeys/{id}`) to a name that another of your passkeys already has (an empty name returns `400`)
    - changing the password (`POST /me/password`, `POST /admin/users/{id}/password`) of an account whose `auth_modes` does not include `standard`
    - `POST /auth/login` for an account whose second factor is FIDO2, which is not available over REST

### Security & Bug Fixes

#### No-Cache Response Headers

API responses include `Cache-Control: no-store` and `Pragma: no-cache`. This covers all `/v2.0` endpoints, `/file` and `/temp` downloads, OPTIONS preflight responses and JSON error responses. The exceptions are the rejections the server sends while it is still reading the request headers, before the request is processed: a `413 Payload Too Large`, and on Server 20.0.0 and later a `411 Length Required`. The shared-link HTML page (`GET /shared/...`) sends `Cache-Control: no-cache, no-store` instead, plus the same `Pragma: no-cache`. API responses can carry plaintext secrets (entry passwords, shared-secret values, second-password-decrypted fields), so they must never be written to a shared or browser disk cache. No status codes or body fields change.

#### UTC Timestamps Corrected (Behavior Change)

Entity timestamp fields are UTC instants with a trailing `Z` (RFC 3339). Before 19.2.0, these fields carried the server's **local** wall-clock time with a `Z` suffix; since 19.2.0 the `Z` value is the true UTC instant.

!!! warning "Behavior change for clients"
    Clients that parsed the old values as UTC see times shift by the server's UTC offset -- this is the intended correction. For example, on a server at UTC+2, a 14:00 local timestamp changed from `...T14:00:00Z` (wrong) to `...T12:00:00Z` (correct).

Affected fields:

- users `updated_at` and `last_login`
- groups `updated_at`
- databases `updated_at`
- folders `updated_at`
- entries `updated_at` and `expires_at`
- alerts `updated_at`
- secrets `created_at`, `expires_at`, and `timestamp` in the `approved_by` / `rejected_by` arrays
- passkeys `created_at` and `last_used_at`
- permissions `valid_from` and `valid_until`

The request fields `expires_at` (entries, secrets) and `valid_from` / `valid_until` (permissions) are read as UTC instants: a value without an offset is taken as UTC, a value with an offset is converted, and `null` clears the field. A value that is not a valid ISO 8601 string returns `400`.

The server keeps these times in its own local time. An instant inside the hour that repeats when daylight saving time ends on the server is therefore returned as the later of the two instants that share that wall-clock time, both when it is emitted and when a written value is read back.

Entries and secrets `expires_at` and permissions `valid_from` / `valid_until` are `null` when not set. The other fields are always present; one that was never set -- for example `last_login` of a user who has never signed in, or a passkey's `last_used_at` -- is `"1899-12-30T00:00:00.000Z"`.

The date-only fields `license.purchase_date` and `identity.birth_date` are not converted: they are returned as `YYYY-MM-DDT00:00:00.000Z` (or `null`), and an inbound value that is not an ISO 8601 date is stored as empty rather than refused. No field names change.

#### Search Filters Unsupported Entry Types

`GET /databases/{db}/search` no longer returns entries whose type is unsupported by the REST/web surface -- i.e. the desktop-only legacy types `encrypted_file` and `certificate`. This brings `/search` into parity with `GET /children`, which already excludes them. The result array, the `total`/result count, and pagination all reflect the filtered set. Previously such entries appeared in results but returned `501 Not Implemented` when opened.

#### Second Password Enforced on Update

`PATCH /databases/{db}/entries/{id}` and `PATCH /databases/{db}/folders/{id}` now **require** a correct `X-Second-Password` header when the target item is second-password protected (`has_second_pass=true`); otherwise the server responds `403 Forbidden`. This also applies to the change-second-password flow: when sending `X-New-Second-Password`, the client must additionally send the correct current `X-Second-Password`. Items without a second password are unaffected.

#### Error Code 4031 for Wrong Second Password

A wrong or missing `X-Second-Password` on a protected entry or folder returns HTTP `403` with the JSON body `error.code = 4031` (`PD_ERRCODE_INVALID_SECOND_PASS`). This applies to `GET` or `PATCH` on `/databases/{db}/entries/{id}` and `/databases/{db}/folders/{id}`. A generic access-denied or sealed `403` keeps `error.code = 403`.

More generally, `error.code` may carry an application sub-code (`>= 1000`) that differs from the HTTP status. The HTTP status remains the authority for the response class, while `error.code` can convey a finer machine-readable reason.

**Client guidance:** on `HTTP status == 403 && body.error.code == 4031`, re-prompt for the second password. On a generic `403`, do not re-prompt. Always match the numeric code, never the localized message.

### Documentation Corrections

#### OIDC Login Token Contract (Clarification)

`POST /v2.0/auth/login` with `auth: "oidc"` sends `{ auth, idp, id_token }`, where `idp` is the ID of a configured OIDC provider. The `id_token` field **must** carry either (a) a signed OIDC `id_token` JWT whose `aud` contains the `client_id` configured for that provider, or (b) an OAuth access token (opaque or JWT) obtained for that same client and usable as a Bearer credential at the provider's `userinfo_endpoint`. It **must not** carry a bare authorization `code`.

The REST server performs **no** authorization-code exchange. It validates the supplied value directly: first as an ID token (signature against the provider's JWKS, `exp`/`nbf`, `aud`), and otherwise as a Bearer token at the `userinfo_endpoint`. It never POSTs to the `token_endpoint`. A provider configured for authorization-code flow only (`response_type` `code` with no `id_token`, e.g. a Google-style preset) is supported only if the relying party exchanges the code for a token itself before calling REST login. The recommended client configuration is to request `response_type=id_token`. An invalid, expired or forged token, a bare code, an unknown `idp`, or no matching local user returns HTTP `401`. This is a clarification only -- no behavior change.

#### `/children` Response Envelope Correction (Doc Fix)

The response envelope of `GET /databases/{db}/children` and `GET /databases/{db}/folders/{id}/children` contains only `path`, `data`, `total`, `offset` and `limit`. The previously documented top-level fields `name`, `parent` and `has_second_pass` are **not** part of the response, and no released server has ever emitted them. They have been removed from the documentation. (Each item inside `data` still has its own `has_second_pass`; only the top-level envelope fields were wrong.)
