# Client Channel

*Server 20.0.0 and later.*

The client channel is the sync connection of the Password Depot apps. An app that keeps a server database open opens it for sync, receives the database's records and their changes in pulls, sends its own changes in pushes of whole batches, reads a record's history on demand and moves a document's content in chunks. The channel's routes lie under `/v2.0/databases/{db}/`, beside the per-object routes, and use the same sign-in, the same bearer token and the same error object, which gains the member `word`.

The per-object routes (folders, entries, search and the others) stay as they are for every caller. An app that syncs a database through the channel changes its contents by pushes alone: a change made through a per-object route bypasses the app's pending changes and comes back to the app as another client's change.

| Where | What |
|-------|------|
| [`POST /v2.0/auth/login`](authentication.md#client-protocol) and [`POST /v2.0/auth/webauthn/begin`](authentication.md#client-protocol) | The sign-in that declares the protocol the app speaks, `client.protocol` |
| [`POST /v2.0/databases/{db}/session`](#open-a-database) | Open a database for sync, or close it |
| [`GET /v2.0/databases/{db}/sync`](#pull-changes) | Pull the database's records and their changes |
| [`POST /v2.0/databases/{db}/sync`](#push-changes) | Push changes, in batches |
| [`GET /v2.0/databases/{db}/manifest`](#read-the-manifest) | Every record the user may see, with its version, for a reconcile |
| [`POST /v2.0/databases/{db}/sync/fetch`](#fetch-records) | Records by id |
| [`POST /v2.0/databases/{db}/entries/{id}/editing`](#editing-hint) | Tell other users that the user is editing an entry |
| [`GET /v2.0/databases/{db}/entries/{id}/history`](#history), and the same under `folders` | A record's history, as a list |
| [`GET /v2.0/databases/{db}/entries/{id}/history/{item}`](#history) and [`POST /v2.0/databases/{db}/entries/{id}/history`](#history), and the same under `folders` | Old versions of a record, with their values |
| [`POST /v2.0/databases/{db}/entries/{id}/reveal`](#reveal-a-value) | One password or other protected value of an entry, at the moment the user uses it, recorded in the audit trail |
| [`POST /v2.0/databases/{db}/entries/{id}/release`](#release-for-a-sign-in) | The protected sign-in of the Password Depot client for Windows; over REST always refused, `403` `client` |
| [`PUT /v2.0/databases/{db}/blobs/{blob}`](#upload-a-chunk) | Upload one chunk of a document's content |
| [`GET /v2.0/databases/{db}/blobs/{blob}`](#download-chunks) | Download the chunks of a document's content |
| [`POST /v2.0/databases/{db}/lease`](#ask-for-a-lease) | Ask for, or renew, the lease of an offline copy of the database |
| [`POST /v2.0/audit/outbox`](#report-what-was-done-in-a-copy) | Report what was looked at, printed or exported in an offline copy |
| [`GET /v2.0/databases`](databases.md#list-databases) | The databases the user may open: the channel uses the published list |

!!! note "Records"
    The records the channel carries -- a record's `body`, its `vv` and `level`, the units of a push -- and the sealed values inside them are written in the Password Depot record format, which this reference does not describe. This page describes the requests, the answers around the records, the errors and the bounds. Parse every answer as JSON and ignore members you do not know; a record's `body` is the exception, see [Push Changes](#push-changes).

---

## Signing In for the Channel

An app declares the protocol it speaks when it signs in: the integer `client.protocol` in the `client` object of `POST /auth/login`, or of `POST /auth/webauthn/begin` for a passkey sign-in. This server speaks protocol `2`. The sign-in's last answer then carries `client_protocol` and the account's `id`:

```json
{
  "user": "alice",
  "pass": "<the account's password>",
  "client": {"platform": "ios", "version": "20.0.0", "protocol": 2}
}
```

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "id": "A11CE000-0000-4000-8000-000000000001",
  "client_protocol": 2,
  "policy": {"type": "pd-policy-bundle", "...": "..."}
}
```

- `access_token` is sent as `Authorization: Bearer <token>` on every channel request, as on every other route. It stays good while the REST session lives (see [Token Lifetime](authentication.md#token-lifetime)). A `401` ends it: the app signs in again and opens its databases again.
- `id` is the account's id as the server holds it, letter case included. `GET /me` answers the same text as `id`.
- `client_protocol` is the protocol the server admitted. A sign-in answer without it comes from a server that serves no channel: the app sends no channel request there.
- A number this server does not speak answers `403` with `error.code` `4039`, the word `protocol not supported` and the numbers it speaks in `error.protocol`. A value that is not a JSON integer from 1 to 65535 answers `400` with the word `malformed`. See [Client Protocol](authentication.md#client-protocol) for the two-step sign-ins, the error bodies and the rules.

A session of the `admin` scope is answered `403` with the word `not permitted` on every channel route, whether its sign-in declared a protocol or not: the channel serves client-scope sessions. A session that must change its password before it goes on (see [Password Change Required](authentication.md#password-change-required)) is answered `403` with the word `not permitted` and the server's text "Your password must be changed before you can go on. Change your password, then try again." on every channel route as well, whether its sign-in declared a protocol or not, until the session itself changes the password with `POST /me/password`; the databases it opened stay open, and it then goes on with them. A password change made in another session ends this session: sign in again. Any other session that declared no protocol -- a sign-in without `client.protocol`, and every long-lived API token of the client scope -- is answered `403` with `error.code` `4039` and the word `protocol required` on every channel route; every other route works for it as before.

---

## The Channel in a REST Session

### One State per REST Session

Each REST session holds a channel state of its own: the databases it opened for sync, each with its field key, its `writer` id and the state of a pull or reconcile in progress, its editing hints and its rate bounds. Nothing of it carries over to the user's other REST sessions or to a connection of the same user from the Windows client, so each REST session opens its databases itself, under its own field key, and a `next` of one REST session means nothing to another.

The state lives in the server's memory and ends with the REST session: at its logout, at a change of the account's password (the session that changes its own keeps its state, the account's other sessions lose theirs), at a disconnect of the user in the Server Manager, at a sign-in of the user over the classic protocol (for example the Windows client) that ends the user's other sessions under the server's **Second sign-in of the same user** policy (a Server Manager sign-in excepted), when the session expires or is ended by a newer sign-in beyond the limit of [Sessions](authentication.md#sessions), when the account is disabled or deleted, and when the server stops. A restart of the server ends every REST session: the app signs in and opens its databases again. Nothing is resumed; the app goes on from its stored cursor.

The cursor a pull answers holds on later REST sessions of the same user too: after a new sign-in the app opens the database again with the same `writer` id and pulls since its cursor.

### One Request at a Time

The server serves the channel requests of one REST session one after the other. Two pulls sent at once are served in turn, and the second drops the first one's parts (see [Pull Changes](#pull-changes)). HTTP gives no order: an app that needs one waits for the answer before it sends the next request.

- A request waits for its turn at most 10 seconds; then it is answered `503` with the word `busy`, and nothing of it was done.
- At most 4 requests of a REST session wait beside the one being served; one more is answered at once `429` with the word `rate limited`, `Retry-After: 1` and `error.retry_after` `1`.

### A Lost Answer

On a mobile network an answer that never arrives is the usual failure. The app does not know whether the server served the request, and the server may still be serving it. Wait at least 40 seconds for an answer: a request can wait 10 seconds for its turn before the server works on it. A shorter wait loses nothing and costs a repeat, which takes its turn behind the first request. Then, by request:

| Request | What the app does after a lost answer |
|---------|---------------------------------------|
| Push | Push the same changes again. The server answers a batch it already applied from its receipts and writes nothing again |
| Pull and manifest | A `next` is good once: the lost answer moved the pull on, so the same `next` answers `409` with the word `part expired`. A pull since a cursor starts again since the stored cursor, and a reconcile starts again from its first part. A first pull of which the app stored parts goes on by reconcile, never by a new first pull: a first pull names no records that are gone |
| Open a database | Send it again with the same field key and `writer` id. Open a database again only after the word `no session` or a new sign-in, never for another lost answer: opening it again ends a running pull's parts |
| Upload a chunk | Send the chunks the newest `held` did not list |
| Fetch, history, reveal, download chunks, editing hint | Send it again |

### No Notifications: Poll

The server sends nothing that the app did not ask for. Over REST no message tells the app that the database changed, that another user started editing an entry, or that the session ended: the next request's answer does -- `401` where the REST session is over, `503` with the word `busy` or no answer at all where the server stops.

The app learns of a change by pulling:

- since its stored cursor about every 60 seconds while a database is open and the app is in the foreground, with a random part added so that apps do not poll together;
- at once when the app returns to the foreground;
- when the instant `access_next` of the last completed pull has passed.

At most one pull is in flight per database, and a pull in parts counts as one until its completing part: never start a new pull between two parts, since it drops the running one's parts. A change of the user's permissions writes no change into the database, so the poll is also how a changed permission reaches the app, by `access_gen`.

Every request counts as activity for the server's **Disconnect after inactivity** policy, as every request of a REST session does (see [Token Lifetime](authentication.md#token-lifetime)). An app that polls on keeps its session: it stops polling when it locks, and when its user has been away for the app's own lock time, and goes on when the user returns.

### What an App Keeps

An app keeps what it receives through the channel -- the cursor, the records, the field key and its pending changes -- in memory only: nothing of it outlives the app's process, and the next launch starts with a first pull. The field key is never logged and never written to a disk.

---

## The Database Gate

Every channel request names a database by the `{db}` of its path: the database's id as [`GET /databases`](databases.md#list-databases) answers it, in either letter case. The server admits the request where the database exists and a permission on the database itself, in force, opens it for the user -- one given to the user or to a group the user belongs to; rights on entries and folders alone do not (see [Permissions](permissions.md)). It is the same rule by which `GET /databases` lists a database and the per-object routes open it. Otherwise it answers `404` with the word `not found`, the same answer for every cause, and closes that database in the REST session. Where the server cannot serve the database at the moment, it answers `503` with the word `not served` and the database stays open: back off. That is also the answer while the server converts the database's permissions -- after an upgrade from an earlier version, once for each database, and for a database added later from an earlier version's file -- and where it could not convert them; meanwhile `GET /databases` leaves the database out, but it is not gone: keep what the app holds of it and open it again at the backoff (see [Databases Not Available at the Moment](databases.md#databases-not-available-at-the-moment)). A disabled or deleted account is answered `401`, never `404` (see [A Status with No Word](#a-status-with-no-word)).

A database the gate admits the user to appears in the user's database list and opens, also where nothing inside it is permitted to the user. It opens empty: [Open a Database](#open-a-database) answers as for every user the gate admits; a pull and the manifest deliver no folder and no entry; a fetch answers the id of every folder and entry in `missing`; history answers every record as one the user may not read; a create in a push is rejected `not authorised`; an upload is refused `not authorised`. A permission granted inside later reaches the app with its next pull or reconcile.

**Access lost while a database is open.** A user whose last permission inside the database ends keeps the database open: the next pull shows a changed `access_gen`, the app reconciles, the records the user no longer sees leave, and the database stays open, empty. Losing access to the database itself -- every permission that opens the database, or the database -- answers `404` with the word `not found` to the app's next request for the database. The app then opens the database again after 1, 2 and 4 seconds; where these three attempts in a row answer `not found`, the access is lost. One that succeeds ends the check, and the app goes on as before. Once the access is lost, the app sends nothing more for that database and tells the user that the database is no longer available, with one text for every cause, and what is lost: the changes it could not send. The user confirms, and the app closes the database and wipes what it held of it.

**Access lost for an offline copy.** *Server 20.0.0 and later, where the server serves [offline copies](#offline-copies).* Where the request of [Open a Database](#open-a-database) names the `writer` id of an offline copy of this database that the server issued to this user, the gate's `404` `not found` also carries `error.server` after `word`: the server's own id, the text `server` names in the answer of Open a Database and in the copy's lease. Where `error.server` is the server the copy's lease names, the answer counts for the copy as the answer to an open database does: the app runs the check above, and once the access is lost it tells the user -- counting the changes and the reports the copy can no longer send -- and removes the copy once the user confirms. Every other `404` `not found` names no server: for another user naming that `writer` id, for a `writer` id without a copy of the database, for a body that does not read, and on a [mirror server](mirror.md). At sign-in, for every copy the app keeps for this user at this server whose database `GET /databases` leaves out, the app opens the database with the copy's `writer` id and `field_key` to learn whether the access is lost. It never concludes so from the list alone: a database whose permissions the server converts is left out of the list too, and answers `503` `not served`.

---

## Open a Database

```
POST /v2.0/databases/{db}/session
```

Opens the database `{db}` for sync in this REST session, or opens it again with a new field key or `writer` id. Every other channel request but the [editing hint](#editing-hint) needs the database opened so; without it they answer `409` with the word `no session`, and so they do after an administrator changes the database's audit settings or its size limit per document (see `audit` and `blobs` below).

### Request Body

`Content-Type: application/json`, at most 4096 bytes.

```json
{
  "writer": "a1b2c3d4e5f60718",
  "field_key_epoch": 1,
  "field_key": "<43 characters of base64url>"
}
```

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `writer` | string | Yes | An id the app draws for this opening of the database: 8 random bytes as 16 lower-case hexadecimal digits. The changes the app pushes are counted under it. Keep it, with its count, across reconnects and a new sign-in of the same user while the app holds the database; draw a new one each time the app opens the database anew. An id first used by another user on this database answers `409` with the word `writer of another principal`: draw a new one and open the database again |
| `field_key_epoch` | integer | Yes | `1` |
| `field_key` | string | Yes | The field key: 32 random bytes the app draws for its copy of the database, as base64url without padding -- exactly 43 characters, the two spare bits of the last one zero. Values the user may read arrive sealed under it. Verify the server's certificate before you send it, keep it in memory only, and never log it |
| `notify` | boolean | No | Accepted, with no effect over REST: nothing is notified (see [No Notifications](#no-notifications-poll)) |
| `reveal` | boolean | No | `true`: the app takes passwords and other protected values on demand and reports each use of one with [Reveal a Value](#reveal-a-value). Declare it only where the app does both; `false` or absent declares nothing. Any other value answers `400` `malformed` |

Send `field_key` once, as a member of the body's object, and write no `\u` escape anywhere in the body: the server reads the key exactly as sent. Either fault answers `400` with the word `malformed`, as does a body above 4096 bytes, a required field that is missing, a field not of its form, a `field_key_epoch` other than `1`, and one of these fields or `end` given twice; a member the route does not know is ignored. The server keeps the key in memory only and clears the request body when the request ends, whatever it answered.

### Response

`200 OK`:

```json
{
  "incarnation": "q0uL0n3fZ8kq3m7c1yVb2A",
  "generation": 1234,
  "writable": true,
  "db_id": "3f2a9c1e-5b7d-4e8f-a012-3456789abcde",
  "root": "9b0e4d6a-2c1f-4e3b-8a5d-7f6e5d4c3b2a",
  "floor": 36,
  "top": 37,
  "recycle_bin": {"max_items": 1000, "manage": false},
  "usage": {
    "usage.attachments.external_open": true,
    "usage.autofill.channels": ["auto_type", "browser", "internal_browser", "mobile_autofill"],
    "usage.clipboard.allowed": true,
    "usage.export.channels": ["copy_to_database", "file", "save_as", "sync"],
    "usage.print.allowed": true,
    "usage.totp_secret.reveal": true
  },
  "shared_secrets": {"approval": "required", "quorum": 2,
                     "approvers": [{"id": "u:3FA85F64-5717-4562-B3FC-2C963F66AFA6", "name": "Anna Berg"},
                                   {"id": "g:7C9E6679-7425-40DE-944B-E07FC1F90AE7", "name": "Security team"}]},
  "blobs": {"max_size": 10485760, "push": true, "icons": true},
  "audit": {"audit.log_secret_access": true, "audit.reason.delete": false, "audit.reason.reveal": false},
  "data_policy": {"database": "3f2a9c1e-5b7d-4e8f-a012-3456789abcde",
                  "root": {"content.entry_types.allowed": {"v": ["banking", "password"], "merge": "intersection",
                                                           "locked": true, "src": {"scope": "server"},
                                                           "by": "server+client", "on_unknown": "ignore"}}},
  "offline": {"allowed": true, "max_age": 604800, "unlock": ["fido2-prf", "os-protected", "password"],
              "second_factor": false, "sign_in": "standard", "lease": "live"},
  "server": "srv:<32 lower-case hexadecimal digits>",
  "root_caps": true,
  "release_secret": null
}
```

The example is indented for reading; the server writes the answer compactly, in the order shown.

| Field | Type | Description |
|-------|------|-------------|
| `incarnation` | string | The id of the database's current store, 16 bytes in base64url. A pull answer with another `incarnation` means that the app reconciles |
| `generation` | integer | The database's change number: it rises with every change written to the database |
| `writable` | boolean | `false` where the database takes no changes at the moment, and always on a [mirror server](mirror.md#the-client-channel-on-a-mirror-server). It is still pulled; a push's batches are then deferred `read-only` |
| `db_id` | string | The database's own id, in lower case. Compare it with the `{db}` you opened before the first pull; where they differ, open nothing |
| `root` | string | The id of the database's root record: every top-level folder and entry names it as its parent, also where the user sees no record yet |
| `floor` | integer | The floor the server holds for this `writer` id, as a push answer names it (see [Push Changes](#push-changes)); absent where the server holds nothing for that id yet. For diagnostics only |
| `top` | integer | The highest change counter the server holds for this `writer` id; absent where the server holds nothing for that id yet, and absent where the answer carries no `offline`. An app that keeps an [offline copy](#offline-copies) compares it with the highest counter of its own copy before its first push of the session: a `top` above it means that the copy has gone back in time -- a restored disk, a snapshot of a virtual machine, a copied profile -- and the app opens the database again with a new `writer` id and asks for a lease that names the old one in `replaces`, before it pushes anything |
| `recycle_bin` | object | The recycle bin as it applies to the user: `max_items`, the number of top-level items the bin keeps, `0` to `10000` (`0`: a deletion does not stay in the bin, so delete as "delete permanently" does); `manage`, `true` where the user manages this database's bin and may reach every item in it, `false` where only the items the user deleted. Either way the user's permissions on an item's place decide too. An app that receives no `recycle_bin` offers no command of the bin |
| `usage` | object | The usage policies as they apply to the user on this database, by setting id: `usage.autofill.channels` and `usage.export.channels` as arrays of words, `usage.print.allowed`, `usage.clipboard.allowed`, `usage.attachments.external_open` and `usage.totp_secret.reveal` as booleans -- the last says whether the app may show the user the secret of a one-time code and let it leave the database, in an export, a copy or a move into another database. **Fail closed:** a function whose setting the object does not hold, or holds in another type, is not allowed. Ignore a setting id or a word you do not know. The values hold until the database is opened again |
| `shared_secrets` | object | What the server applies when a shared secret of an entry of this database is created: `approval` -- `required` where the server's policy requires approval (the server then sets approval on every shared secret created in the database), `not_required` where the policy says that approval is not required (nothing is forced, and a secret may still ask for approval), `unset` where it says nothing and the user chooses; read a word you do not know as `unset` --; `quorum`, the least number of approvals the server sets on a secret created with approval, `0` where it sets none; `approvers`, the users and groups designated to approve the database's shared secrets, as an app offers them for a new secret, at most 256, each an object with `id` -- `u:` and a user's id, or `g:` and a group's id -- and `name`, the user's full name (else the user name) or the group's name. The prefix is for display only: name each approver in `approver_ids` by its id without it (see [Recipients and Approvers](secrets.md#recipients-and-approvers)). The list leaves out the user who opened the database, who may not approve a secret of their own. A count of `approvers` is no count of approvals: each user a secret names in `approver_ids` may approve it once, and so may each member of a group named there, as [Recipients and Approvers](secrets.md#recipients-and-approvers) matches an approver. Read a `shared_secrets` that is not an object of this form as absent. Absent on a mirror server. The values hold until the database is opened again |
| `blobs` | object | What the server serves of a document's content: `max_size`, the size limit per document that the server's policies set for this database, in bytes -- 64 MiB at most, `0` where no document may be added; an app adds no document above it; `push`, `true` where a push may name new content and the database takes changes now; `icons`, `true` where the server serves a database icon's picture through the channel: the picture by [Download Chunks](#download-chunks) naming the icon's record, and, where `push` is `true` too, an icon's creation and a new picture by a push - a PNG of at most 32768 bytes in one chunk, at most 1024 icons in a database, a push beyond them refused `too large` with the detail `image` or `icons`; absent where it does not. Without `blobs` send no chunk request and push no reference to content; where `push` is `false` upload no chunk and push no reference to content. On a mirror server `push` is `false` and `icons` is absent. `max_size` holds until the database is opened again: after a change of the size limit per document that gives this database another `max_size`, the next request that needs the opened database answers `409` `no session`, and the app opens it again |
| `audit` | object | The database's audit settings by setting id, as booleans: `audit.log_secret_access`, `true` where an administrator asks that each use of a password or another protected value in this database be recorded; `audit.reason.delete`, `true` where an administrator asks for a reason with each deletion of an entry; `audit.reason.reveal`, `true` where an administrator asks the user's reason for each password the app shows, copies or fills. **Fail closed:** where the server cannot read a database's audit settings it answers `true` for all three. How an app uses them: where `audit.reason.reveal` is `true`, the app asks the user for a reason for each password it shows, copies or fills and reports that use with the reason; where `audit.reason.delete` is `true`, it asks for a reason with each deletion of an entry; an [offline copy](#offline-copies) reports each reveal and copy of a value where `audit.log_secret_access` applies to the record. Ignore a setting id you do not know. The values hold until the database is opened again: after an administrator changes the database's audit settings, the next request that needs the opened database answers `409` `no session`, and the app opens it again. The same object is the `audit` member of [Get Database](databases.md#audit-settings) |
| `data_policy` | object | The rules the database sets for its entries, the same for every user of the database: `database`, the database's id in lower case, and `root`, by setting id, `content.entry_types.allowed` -- the types of entry the database takes, an array of the `type` words of [Entries](entries.md#entry-object) in ascending order -- and the password rules of its entries, `secret.password.classes`, `secret.password.dictionary_check`, `secret.password.enforcement`, `secret.password.min_classes` and `secret.password.min_length`. Each is in the form of a setting of the [policy bundle](client-policy.md#settings), whose `src` can also be `{"scope": "database", "name": "<database name>"}`, the database's own policies. A setting that nothing sets is absent and resolves to its product default: where `content.entry_types.allowed` is absent, every type is allowed. A push that creates an entry, or changes the type of an entry, into a type the set does not hold is rejected `policy` (see [Push Changes](#push-changes)), and so are [Create Entry](entries.md#create-entry) and a change of the type through [Update Entry](entries.md#update-entry) (see [Allowed Entry Types](entries.md#allowed-entry-types)); an entry already of such a type is still edited, moved and deleted. Absent where the server cannot read the database's policies at the moment: the app then applies the product's defaults. Also on a mirror server. Ignore a setting id you do not know. Written after `audit` and before `reveal` |
| `reveal` | object | Only where the request declared `reveal` `true`: `{"on_demand": true}` or `{"on_demand": false}`. `on_demand` `true` -- where `audit.log_secret_access` is `true` and the user may keep no [offline copy](#offline-copies) of the database -- means that the entries arrive without their passwords and other protected values, which the app takes with [Reveal a Value](#reveal-a-value) when the user uses them (see [Pull Changes](#pull-changes)); `false` means that they arrive with the entries, and the app reports each use with Reveal a Value where `audit.log_secret_access` is `true`, and where `audit.reason.reveal` is `true`, with the user's reason. Read an absent or `null` `reveal` as "not served by this server": the entries then arrive as for an app that did not declare it. Read a `reveal` of another type, or an `on_demand` that is not a boolean, as `on_demand` `true`. Written after `audit` and before `offline`. The value holds until the database is opened again |
| `offline` | object | Present where the server serves [offline copies](#offline-copies), `null` where it cannot say at the moment; absent on a server that serves none and on a mirror server. It announces the two routes of that section and `offline_since` on a push, and its members say what applies to the user on this database: `allowed`, a boolean, `true` where the user may keep a copy; `max_age`, how long a copy stays usable offline, in seconds; `unlock`, the ways a copy may be unlocked, as an array of the words `fido2-prf`, `os-protected` and `password`; `second_factor`, a boolean, `true` where a copy must be unlocked by a password and a second factor together; `sign_in`, the kind of the account -- `standard`, `windows`, `azure` or `oidc` --, by which a copy may have the Windows account as its only way in (never for `standard`); `lease`, the state of this `writer` id's copy at the server, `live` or `revoked`, absent where the server holds no copy of it. **Fail closed:** read an `offline` that is not an object, that lacks one of these members or whose member is not of its type as absent, and keep no copy. Ignore a member, and a word of `unlock`, that you do not know; a `sign_in` word you do not know reads as `standard`, and a `lease` word you do not know reads as `offline` absent |
| `server` | string | The server's own id, `srv:` and 32 lower-case hexadecimal digits: the same text as the `server` of a lease and of the policy bundle. Written only in an answer that carries an `offline` object, and read in that form alone -- an announced `offline` without it reads as absent. A copy needs it before its first lease, to tell the servers apart whose sign-ins the device notes |
| `root_caps` | boolean | `true`: the database's own record -- the record `root` names, which every user who opens the database receives -- says in its `access.caps` whether the user may create, move and restore folders and entries at the top of the database: `["create"]` where the user may, `[]` where not. A push that does so for a user whose record carries no `create` is rejected `not authorised`, so offer those commands only where the record carries `create`. Written after `server`, where the answer carries it, and before `mirror` and `release_secret`. Where `root_caps` is absent or not `true`, an empty `caps` on that record says nothing about the top: offer the commands and let the server judge the push |
| `mirror` | object | Only on a [mirror server](mirror.md), in every answer: `principal`, the primary server's address for clients as the mirror's settings name it -- a text for display, or `null` where they name none --, and `as_of`, an integer, the time in milliseconds since 1970-01-01 UTC at which the mirror last knew its copy of the database to equal the primary server's. For information: what shapes the app is `writable`, `false` on a mirror; the app may show `principal` and `as_of` in its read-only view and acts on nothing else of it. Read a `mirror` that is not an object, a `principal` that is neither a string nor `null`, and an `as_of` that is not an integer from 0 to 2^53 - 1 as absent; an offline copy keeps none of it. Absent on a server that takes changes |
| `release_secret` | null | Reserved; always `null` |

**Features added later** are announced by a member of this answer: where the member is absent or `null`, the app offers nothing of that feature and sends none of its requests. `recycle_bin`, `blobs` and `reveal` are such members. A member shapes what an app offers, never what the server allows: the server judges every request as ever.

### Close a Database

```json
{"end": true}
```

Without `field_key`. Closes the database in this REST session -- its field key wiped, its pull in progress and its editing hints ended -- and answers `200` with `{}`. Close a database when the app closes it. Opening it again is the only other way to replace its key; the REST session's end closes every database it opened.

### Errors

| Status | Word | When |
|--------|------|------|
| `400` | `malformed` | The body, the key, `field_key_epoch`, `writer` or `reveal` as above; `end` with a `field_key` |
| `404` | `not found` | The [database gate](#the-database-gate); for the holder of an offline copy of the database, with `error.server` (see [The Database Gate](#the-database-gate)) |
| `409` | `writer of another principal` | The `writer` id was first used on this database by another user |
| `409` | `in use by an older client` | An older client that does not use the channel holds the database open; try again later |
| `409` | `too many sessions` | The REST session holds 64 open databases; close one first |
| `503` | `not served` | The database cannot be served at the moment, also while the server converts its permissions (see [The Database Gate](#the-database-gate)), and on a [mirror server](mirror.md#the-client-channel-on-a-mirror-server) where it holds no copy of the database that it can serve now: keep the database and back off |
| `503` | `busy` | The server does not take requests at the moment, or the request waited out its turn; on a [mirror server](mirror.md#the-client-channel-on-a-mirror-server), its copy of the database is being brought up to date from the primary server, or waits for the primary server's configuration of it, with `error.retry_after` |

---

## Pull Changes

```
GET /v2.0/databases/{db}/sync?since=<cursor>&next=<part>
```

Answers the records the user may see and their changes since the cursor `since`. Without `since` it is a first pull: every record the user may see. `next` asks for the following part of a pull in progress.

### Query Parameters

| Parameter | Description |
|-----------|-------------|
| `since` | The cursor of the last completed pull or reconcile; absent for a first pull |
| `next` | The `next` of the previous part, to fetch the following part |

The server reads the query as it stands, without decoding it: a cursor and a `next` are base64url, which a URL holds as they are. A parameter given twice answers `400` with the word `malformed`; a parameter the route does not know is ignored.

### Response

`200 OK`, one part:

```json
{
  "incarnation": "q0uL0n3fZ8kq3m7c1yVb2A",
  "generation": 5120,
  "horizon": 0,
  "access_gen": 77,
  "complete": false,
  "next": "<part reference>",
  "records": [
    {
      "id": "6f1c3a2e-0d4b-4c7a-9e21-3b5f7a1c9d02",
      "vv": {"a1b2c3d4e5f60718": 5368709121},
      "level": 1,
      "access": {"level": "read", "caps": ["create"], "own_permissions": false},
      "body": {"class": "entry", "...": "..."}
    }
  ],
  "withdrawn": ["0b9d7e44-1c2d-4e5f-8a6b-7c8d9e0f1a2b"]
}
```

The completing part has `"complete": true`, no `next`, and `cursor`, with `access_next` where it applies.

| Field | Type | Description |
|-------|------|-------------|
| `incarnation` | string | As in [Open a Database](#open-a-database) |
| `generation` | integer | The generation the pull runs to, fixed at its first part |
| `horizon` | integer | The lowest generation a cursor may name; a cursor below it is answered `reconcile` |
| `access_gen` | integer | A value per user and database that changes when the user's access may have changed. Compare it for equality only; on any difference, reconcile |
| `complete` | boolean | `true` in the completing part |
| `next` | string | Only where `complete` is `false`: send it as `next` for the following part. Good once, and only in this opening of the database until the pull completes, a new pull without `next` starts, or the database is closed or opened again |
| `cursor` | string | Only in the completing part: store it with the records of the pull, and send it as `since` next time |
| `access_next` | integer | Only in the completing part, where a permission of the user starts or ends ahead: that instant, in milliseconds since 1970-01-01 UTC. Pull again once it has passed |
| `records` | array | The records, each with `id`, `vv`, `level`, `access` and `body`. A record is never split across parts |
| `records[].access` | object | The user's access to the record: `level` -- `view`, `use`, `read` or `edit`; read a word you do not know as `view` --; `caps` -- the user's capabilities on the record, each word once, in this order: `create`, `delete`, `share` (give others permissions on it), `protect`, and on every record of a user who administers the database `manage` and `own`; ignore a word you do not know --; `own_permissions`, `true` where the record carries permissions of its own; on the database's own record (the record `root` names) `caps` is `["create"]` where the user may create at the top of the database and `[]` where not, see `root_caps` in [Open a Database](#open-a-database), and every other record of the database that is no folder and no entry carries `[]`; `until`, where a permission that gives the access ends: that instant, in milliseconds since 1970-01-01 UTC. From that instant treat the record as inaccessible until you have pulled again |
| `withdrawn` | array of strings | In every part. In a pull since a cursor: ids of records that changed since and that the user may not see now, removed records included; drop them. It may name ids the app never held: ignore those. In a first pull it is empty |

**Parts.** An answer is at most 4 MiB, or one record. A part holds at least one record or withdrawn id, or the server has moved on through the database without finding anything to send in this part; an empty part with `next` is normal: store nothing and ask for the next part. One pull and one reconcile are in progress per open database at a time; a new one drops the earlier one's parts. A `next` the server does not know or no longer keeps answers `409` with the word `part expired`.

**Reconcile.** A cursor the server cannot continue from -- one it cannot read, one of another store of the database, a generation below `horizon` or beyond the database, a cursor of another `writer` id or another user -- is answered, instead of a part:

```json
{"reconcile": true, "incarnation": "q0uL0n3fZ8kq3m7c1yVb2A", "generation": 5120}
```

`reconcile` is an answer, not an error: read the [manifest](#read-the-manifest). A pull in parts can end so as well, at a later part, where the user's access or the store changed since its first part; drop nothing you stored from the earlier parts. A cursor of another database answers `409` with the word `cursor of another database`: drop the cursor and reconcile.

**A database that records each use of a password.** Where the answer of [Open a Database](#open-a-database) carries `audit.log_secret_access` `true` and the app did not declare `reveal`, every entry the user may read or edit arrives at the level `use`, without its password and its other protected values: its `access.level` is `use`, its `caps`, `own_permissions` and `until` are as they are, and the body's `redacted` names the values left out, as for any entry at `use`. The same holds in the [manifest](#read-the-manifest), in [Fetch Records](#fetch-records) and in a push's answer. The entry's [history](#history) and its [documents](#download-chunks) answer `missing`, as for any entry at `use`. Show such an entry as one at `use`: no password and no edit. A push that changes a group of it without the values left out of that group is rejected `incomplete` and changes nothing. Folders and the database's other records arrive as before. To show one entry's password, read the entry with [Get Entry](entries.md#get-entry), `GET /v2.0/databases/{db}/entries/{id}`: it answers the entry with its password and records the read. An app that declares `reveal` when it opens the database receives these entries at their own level instead: with their values where the answer's `reveal.on_demand` is `false`, and without them where it is `true`, taking each value with [Reveal a Value](#reveal-a-value) at the moment of use.

**Values on demand.** Where the answer of [Open a Database](#open-a-database) carries `reveal` with `on_demand` `true`, every entry the user may read or edit arrives at its own level, but without its passwords and other protected values: the body's `redacted` names each value left out, by its group and member, and the group keeps its `vid`. The same holds in [Fetch Records](#fetch-records) and in a push's answer. When the user shows, copies or fills such a value, take it with [Reveal a Value](#reveal-a-value), use it, and never store it. To change a group with a value left out, reveal each value the change keeps first, then push the whole group: a push of the group without a value left out is rejected `incomplete` and changes nothing.

### Errors

`400` `malformed`, `404` `not found`, `409` `no session`, `409` `part expired`, `409` `cursor of another database`, `503` `not served`, `503` `busy`; see [Words](#words).

---

## Read the Manifest

```
GET /v2.0/databases/{db}/manifest?next=<part>
```

A reconcile: every record the user may see, each with its version and the user's access, so that the app drops what it holds and the server no longer shows it, and fetches what it lacks. `next` asks for the following part, as in a pull.

The app reconciles when an answer is `reconcile`, when `incarnation` is new, when `access_gen` differs from its last answer's, and when its cursor lies below `horizon`.

### Response

`200 OK`, one part:

```json
{
  "incarnation": "q0uL0n3fZ8kq3m7c1yVb2A",
  "generation": 5120,
  "horizon": 0,
  "access_gen": 77,
  "complete": true,
  "cursor": "<cursor>",
  "manifest": [
    {
      "id": "6f1c3a2e-0d4b-4c7a-9e21-3b5f7a1c9d02",
      "vv": {"a1b2c3d4e5f60718": 5368709121},
      "access": {"level": "use", "caps": [], "own_permissions": false}
    }
  ]
}
```

`incarnation`, `generation`, `horizon`, `access_gen`, `complete`, `next`, `cursor` and `access_next` as in a pull. Store `cursor` in the same step that stores the last record the manifest showed you to lack. A part may hold no row and not be complete; a later part can end with `reconcile`, as in a pull: start the reconcile again.

### Errors

`400` `malformed`, `404` `not found`, `409` `no session`, `409` `part expired`, `503` `not served`, `503` `busy`; see [Words](#words).

---

## Fetch Records

```
POST /v2.0/databases/{db}/sync/fetch
```

The records a manifest or a push answer showed the app to lack, by id.

### Request Body

```json
{"ids": ["6f1c3a2e-0d4b-4c7a-9e21-3b5f7a1c9d02", "0d1e2f3a-4b5c-4d6e-8f70-8192a3b4c5d6"]}
```

`ids`: 1 to 1000 record ids. A body that is not a JSON object, and `ids` missing, given twice, empty, above 1000 or holding a value that is not a record id, answer `400` with the word `malformed`; another member is ignored.

### Response

`200 OK`:

```json
{
  "incarnation": "q0uL0n3fZ8kq3m7c1yVb2A",
  "generation": 5121,
  "access_gen": 77,
  "records": [],
  "missing": ["0d1e2f3a-4b5c-4d6e-8f70-8192a3b4c5d6"],
  "later": []
}
```

- `records`: as in a pull.
- `missing`: ids that do not exist, are of a class the channel does not deliver, or that the user may not see; drop them.
- `later`: ids the answer did not reach within its 4 MiB; ask for them again.
- An answer whose `incarnation` or `access_gen` differs from the manifest's means that the reconcile starts again.

### Errors

`400` `malformed`, `404` `not found`, `409` `no session`, `503` `not served`, `503` `busy`; see [Words](#words).

---

## Push Changes

```
POST /v2.0/databases/{db}/sync
```

Sends the app's pending changes as batches. Each batch is applied whole or not at all, in one change of the database.

### Request Body

```json
{
  "base": "<cursor>",
  "seen": 5122,
  "merge": "merge-1",
  "protocol": 2,
  "level": 1,
  "writer": "a1b2c3d4e5f60718",
  "floor": 36,
  "batches": [
    {
      "id": "b-7f3a",
      "units": [
        {"kind": "record", "sparse": true, "id": "6f1c3a2e-0d4b-4c7a-9e21-3b5f7a1c9d02",
         "vv": {"a1b2c3d4e5f60718": 5368709121, "0f1e2d3c4b5a6978": 37}, "level": 1,
         "body": {"class": "entry", "groups": {"...": "..."}}, "token": "<record token>"}
      ],
      "tokens": []
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `base` | string | The stored cursor. A cursor the server cannot continue from answers `{"reconcile": true, "incarnation": ..., "generation": ...}` and applies nothing: reconcile, then push again |
| `seen` | integer | Optional: the highest generation the app has applied in full |
| `merge` | string | `merge-1` |
| `protocol` | integer | The protocol the sign-in declared; another number answers `400` with the word `protocol mismatch` |
| `level` | integer | The record-format level the app is built on: `1` |
| `writer` | string | The `writer` id the database was opened with; another one answers `409` with the word `writer not declared` |
| `floor` | integer | The counter just below the app's oldest pending change |
| `offline_since` | integer | Optional, and only where the answer of [Open a Database](#open-a-database) carried `offline`: the time of the last completed pull before the work this push carries was done with no session open, in milliseconds. Send it with the first push of work done offline (see [Offline Copies](#offline-copies)); the server notes the work in its audit trail and decides nothing by it |
| `batches` | array | At most 64 batches. Each has an `id` of the app's choosing, unique in the push and echoed in the answer, its `units` and, where it moves a folder to the recycle bin or destroys one, the `tokens` of the records below it |

A unit's `kind` is `record` (a change of an existing record, with `sparse: true`), `create` or `purge` (a record destroyed for good: an entry or a folder from the recycle bin; a custom entry type, a category, a password-generator template or a database icon, which are never in the recycle bin, directly); its `id`, `vv`, `level`, `body` and `token` follow the record format. **A pushed group is the whole version:** what an app leaves out of it, it removes, so "ignore what you do not know" holds for the members of messages, not for a record's `body` -- an app keeps what it does not know inside a group it rewrites, or does not edit that record.

A `purge` of a custom entry type, a category, a password-generator template or a database icon is allowed to a user who may change that record: a custom entry type where the database's own record carries `create` in its `access.caps` (see `root_caps` under [Open a Database](#open-a-database)), the others to every user who receives them; otherwise the unit is rejected `not authorised`. Entries and folders that use the deleted record are not changed; other apps find its id in `withdrawn`.

The whole push answers `400` with the word `malformed` only where a unit cannot be read at all (not a JSON object, no `kind`, no `id`, a member twice); every other fault rejects that unit's batch, and the other batches go on.

A change pushed over REST carries `rest/` and the version the sign-in declared as its client label (at most 64 characters), which the history shows as `client`.

### Response

`200 OK`:

```json
{
  "generation": 5123,
  "contiguous": true,
  "floor": 37,
  "batches": [
    {"id": "b-7f3a", "outcome": "merged",
     "records": [], "withdrawn": [], "later": [],
     "receipts": [{"counter": 37, "record": "6f1c3a2e-0d4b-4c7a-9e21-3b5f7a1c9d02", "groups": ["credential"],
                   "outcome": "merged", "generation": 5122}],
     "history": [], "drop": [], "filed": [], "clock_anomaly": []},
    {"id": "b-7f3b", "outcome": "rejected",
     "units": [{"id": "0d1e2f3a-4b5c-4d6e-8f70-8192a3b4c5d6", "reason": "tree", "detail": "parent missing"}],
     "records": [], "withdrawn": [], "later": [], "drop": []},
    {"id": "b-7f3c", "outcome": "deferred", "reason": "read-only"}
  ]
}
```

| Field | Description |
|-------|-------------|
| `generation` | The database's generation after the push's last change; for a push that changed nothing, the generation at its start |
| `contiguous` | `true` where no other change lies between `max(base, seen)` and this push's changes |
| `floor` | The floor the server now holds for this `writer` id |
| `batches[].outcome` | `accepted` or `merged`: applied. `rejected`: refused, nothing of the batch applied; `units` and `reason` say why. `deferred`: nothing decided; the batch stays pending and goes again later. Read an `outcome` you do not know as `merged` |
| `records`, `withdrawn`, `later` | The records the batch touched as they stand after the whole push, each with `id`, `generation`, `vv`, `level`, `access`, `body` and `token`, its record token; the ids of those the user may not see after the push (drop them); the ids the answer did not reach within its 4 MiB (fetch them) |
| `receipts` | Per change: `counter`, `record`, `groups`, `outcome`, `generation` |
| `history`, `drop`, `filed`, `clock_anomaly` | `history` is always empty; `drop` names local history items the app drops; `filed`, conflict items the batch filed; `clock_anomaly`, records whose change took the server's clock |
| `units` | A rejected batch: `{id, reason, detail}` for every unit of the batch |
| `reason` | A rejected batch's reason where one applies to the batch: `writer level`, `duplicated writer identity`, `too large`. A deferred batch's reason: `read-only` (the database takes no changes now, as on a [mirror server](mirror.md#the-client-channel-on-a-mirror-server)), `busy` (a heavy task holds the database, a write failed, or the server cannot read the database's policies to judge a new entry or a change of a type; that batch and every later one), `receipts` (the server's record of the app's changes is full; that batch and every later one), `blob incomplete` (the content the batch names is not uploaded whole) |

A unit's `reason` is one of `deleted on the server`, `changed on the server` (a purge of a record that changed since the app last received it: once the app holds the newer version, the user may purge again), `stale`, `duplicated writer identity`, `principal` (a change whose stamp names another user than the signed-in one), `protected`, `compartment entry read-only`, `not in this version`, `not authorised`, `policy` (a create of an entry, or a change of its type, into a type that `content.entry_types.allowed` in `data_policy` does not hold; the `detail` names that setting), `incomplete`, `invalid`, `too large`, `tree`, `batch` (a unit refused because another unit of its batch was), with a `detail` where one applies (for `tree`: `loop`, `parent missing`, `parent trashed`, `changed below`, and `not in bin` for a purge of an entry or a folder that is not in the recycle bin). An unknown reason of a rejected batch is a refusal; an unknown reason of a deferred batch is a wait.

Push a deferred batch again at the [backoff](#words). A push with more than 64 batches answers `413` with the word `too large` and applies nothing, and a push above 16 MiB is refused `413` before its body is read, without `word`: several batches go as several pushes; a batch is never split. A batch of more than 1 048 575 changes is rejected `too large`.

### Errors

`400` `malformed`, `400` `protocol mismatch`, `403` `revoked` (an administrator revoked this offline copy: nothing is applied; see [Offline Copies](#offline-copies)), `404` `not found`, `409` `no session`, `409` `writer not declared`, `409` `writer of another principal`, `409` `cursor of another database`, `413` `too large`, `500` `failed`, `503` `not served`, `503` `busy`.

---

## Editing Hint

```
POST /v2.0/databases/{db}/entries/{id}/editing
```

Tells the other users of the database that the user is editing the entry `{id}`: the server passes the hint on to their connected Windows clients. A hint is advisory: it locks nothing. It needs the [database gate](#the-database-gate), not an opened database.

### Request Body

```json
{"on": true}
```

`on`: `true` sets the hint or renews it, `false` ends it. The body may name the entry as `entry` as well; another id there answers `400` with the word `malformed`.

- Renew the hint every 60 seconds while the user edits the entry. A hint lapses 180 seconds after its last renewal, and ends at `on: false` and with the REST session.
- A hint belongs to this REST session alone; another session's hint on the same entry, of the same user or another, is its own.
- The start of a hint is audited as the start of an edit in the Windows client is; a renewal writes nothing.
- An app receives no hints of other users over REST.

### Response

`200 OK` with `{}`.

### Errors

`400` `malformed`, `403` `read only mirror` (a [mirror server](mirror.md#the-client-channel-on-a-mirror-server), where the database is read-only: nothing is set; `error.principal` names the primary server's address for clients, or is `null`), `404` `not found` (the gate), `404` `not visible` (an entry the user may not see, one that does not exist and a folder alike), `429` `rate limited` (more than 20 editing hints in 10 seconds in the REST session; `Retry-After` and `error.retry_after`), `503` `not served`, `503` `busy`. Send no editing hint where the database was opened with `writable` `false`.

---

## History

```
GET  /v2.0/databases/{db}/entries/{id}/history?from=<item>
GET  /v2.0/databases/{db}/entries/{id}/history/{item}
POST /v2.0/databases/{db}/entries/{id}/history
```

The same routes exist under `folders`: `entries` and `folders` are two words for one route, and the record's class is not judged by them. A record's history is answered where the user has read access to the record now, an entry or a folder; every other id -- one that does not exist, one the user sees below `read`, a record that is neither an entry nor a folder -- is answered exactly as one that does not exist. History is never part of a pull.

### History List

`GET .../history` lists the record's history items, newest first, metadata only: no value travels.

| Parameter | Description |
|-----------|-------------|
| `from` | Optional: the `next` of the previous answer, to list the rest |

```json
{
  "incarnation": "q0uL0n3fZ8kq3m7c1yVb2A",
  "generation": 5121,
  "access_gen": 77,
  "record": "6f1c3a2e-0d4b-4c7a-9e21-3b5f7a1c9d02",
  "items": [
    {"id": "1b2c3d4e-5f60-4718-8a9b-0c1d2e3f4a5b", "origin": "1b2c3d4e-5f60-4718-8a9b-0c1d2e3f4a5b",
     "cause": "edit", "change": [1761830400000, 0, "8f1e2d3c4b5a6978", 5368709121, "u:3D52A0C4-1B6E-4F7A-9C2D-5E8F10B2A7C1"],
     "by": "Alice Example", "client": "windows/20.0.0", "groups": ["name"], "level": 1}
  ],
  "complete": true
}
```

| Item field | Description |
|------------|-------------|
| `id` | The item's id, which [History Items](#history-items) names |
| `origin` | The change the item stands for; equal to `id` unless a later copy of the item is the kept one |
| `cause` | Why the item was written: `create`, `edit`, `move`, `trash`, `restore`, `restore-version`, `merge`, `conflict`, `ack`, `import`, `api`, `addon`, `convert`, `reseal`, `legacy-original`, `retire`, `recovered` or `legacy-import`; show a word you do not know as text |
| `change` | Who made the change, when and through which app, in the record format's stamp form |
| `by` | The display name of the user who made the change, as the server knows the user now; absent where the change is no user's |
| `client` | The app that made the change, `<platform>/<version>` |
| `note` | The reason text, where the database asked for one |
| `author`, `at`, `at.legacy_local` | A converted item's original author and time |
| `groups` | The groups the change replaced |
| `conflict` | On an item of the cause `conflict`: `filed` or `acknowledged` |
| `level` | The item's record-format level |

An answer is at most 4 MiB. Where items remain, it ends `"complete": false` and `next`, the id of the first item it did not hold: send it as `from`. A `from` the record's list does not hold answers `409` with the word `part expired`: list again without `from`. Where a later part's `incarnation`, `generation` or `access_gen` differs from the first part's, list again from the start.

For a record whose history the user may not read:

```json
{"incarnation": "q0uL0n3fZ8kq3m7c1yVb2A", "generation": 5121, "access_gen": 77,
 "missing": ["6f1c3a2e-0d4b-4c7a-9e21-3b5f7a1c9d02"]}
```

Drop the history items you hold of that record, and show none; its visibility stays the pull's.

### History Items

`GET .../history/{item}` answers one item; `POST .../history` with `{"items": ["<item id>", ...]}` -- 1 to 1000 ids, each at most once -- several, and carries `reason` where the app asked the user for one (below). The answer is the same:

```json
{
  "incarnation": "q0uL0n3fZ8kq3m7c1yVb2A",
  "generation": 5121,
  "access_gen": 77,
  "record": "6f1c3a2e-0d4b-4c7a-9e21-3b5f7a1c9d02",
  "items": [{"id": "1b2c3d4e-5f60-4718-8a9b-0c1d2e3f4a5b", "level": 1, "body": {"class": "hist", "...": "..."}}],
  "missing": [],
  "later": []
}
```

- `items[].body`: the old version, its values sealed under the field key as a pull delivers a record at `read`. A value the user could not read in the record's current version, and a folder the user cannot see, are left out and named in the body's `redacted`.
- `missing`: an item the record's list does not hold, or whose values cannot be delivered. `later`: the ids the answer did not reach within its 4 MiB.
- For a record whose history the user may not read, the `missing` form of the list above, whatever items the request names.
- `reason`: the user's reason for viewing old versions, 1 to 512 printable characters. Where `audit.reason.reveal` is `true` and the app declared `reveal` when it opened the database, a request without it answers `403` with the word `reason required`: ask the user, then send the request again with `reason` by `POST .../history`. `GET .../history/{item}` carries no body, so under that setting it answers such an app `403` `reason required` every time. An app that did not declare `reveal` is asked no reason.
- A request that delivers at least one item is recorded in the audit trail, naming the record, the number of items and the `reason` where the request carries one -- never a value. Where the database's `audit.log_secret_access` is `true`, a request that delivers old versions of an entry is also recorded as a use of the entry, with the `reason` where given, and the alerts the server keeps for an accessed entry are raised. Where it is `false` but `audit.reason.reveal` is `true` and the app declared `reveal`, such a request is recorded as a use of the entry with the reason given, and no alert is raised.
- The answer comes only once these records are written, all of them or none. Where the server cannot write them, it answers `503` `not served` and delivers nothing of the items: send the request again at the backoff.

### Errors

`400` `malformed` (a `record` in the body that names another record, a `from` or an item id that is not an id, `items` empty, above 1000 or with an id twice, a `reason` that is empty, longer than 512 characters or given twice), `403` `reason required` (above), `404` `not found` (the gate), `409` `no session`, `409` `part expired`, `429` `rate limited` (more than 20 history requests in 10 seconds in the REST session; `Retry-After` and `error.retry_after`), `503` `not served` (also where the record's history cannot be read, or where the server cannot record a request for history items in its audit trail), `503` `busy`.

---

## Reveal a Value

```
POST /v2.0/databases/{db}/entries/{id}/reveal
```

Answers one password or other protected value of the entry `{id}` at the moment the user uses it -- shows it, copies it or fills it -- and records that use in the server's audit trail. Send it only where the answer of [Open a Database](#open-a-database) carries `reveal`. One value per request. A mirror server answers it too and records the use in its own audit trail.

### Request Body

`Content-Type: application/json`, at most 4096 bytes.

```json
{
  "field": ["credential", "pass"],
  "vid": "<the group's vid, 22 characters of base64url>",
  "event": "reveal",
  "channel": "show",
  "reason": "Router reset for the branch office"
}
```

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `field` | array | Yes | The value's group and member, as the body's `redacted` names it: two strings of 1 to 128 printable ASCII characters |
| `vid` | string | Yes | The `vid` of the value's group in the entry the app holds: 16 bytes in base64url, 22 characters |
| `event` | string | Yes | `reveal` (shown, typed or filled) or `copy` (copied to the clipboard) |
| `channel` | string | Yes | How: for `reveal` one of `show`, `auto_type`, `browser`, `internal_browser` and `mobile_autofill`; for `copy` `clipboard` |
| `reason` | string | No | The user's reason, where the app asked for one: 1 to 512 printable characters. Required where `audit.reason.reveal` is `true` |
| `entry` | string | No | The entry's id; another id than `{id}` answers `400` `malformed` |

A member the route does not know is ignored; a member given twice answers `400` `malformed`.

### Response

`200 OK`:

```json
{
  "entry": "6f1c3a2e-0d4b-4c7a-9e21-3b5f7a1c9d02",
  "field": ["credential", "pass"],
  "vid": "<the vid of the version answered>",
  "value": "<the value, sealed under the field key>"
}
```

`value` is that member of the entry's current version, sealed under the field key as a pull delivers a value at `read`: open it as a delivered value. Each answer is sealed afresh, so two answers for the same value differ in their bytes. Keep the value in memory only, use it, and never store it. `vid` names the version answered.

Where `on_demand` is `true`, a `vid` other than the current version's answers `409` `stale`. Where it is `false`, the app holds the value already: the server reads `vid` by its form alone and answers the current version.

### The Audit Trail

Where the database's `audit.log_secret_access` is `true`, the use is recorded in the audit trail as a use of the entry -- the user, the entry, the value's group and member, its `vid`, the `event`, the `channel`, the reason where given and the connection, never the value -- and the alerts the server keeps for an accessed entry are raised; a request refused with `not visible`, `reason required` or `stale` is recorded as a refused access. Where `audit.log_secret_access` is `false` but `audit.reason.reveal` is `true`, the use is recorded with its reason. The answer comes only once the record is written: where the server cannot write it, it answers `503` `not served` and no value.

### Errors

| Status | Word | When |
|--------|------|------|
| `400` | `malformed` | The body or a member is not of its form |
| `403` | `reason required` | `audit.reason.reveal` is `true` and the request carries no `reason`: ask the user for one, then send the request again with it |
| `404` | `not found` | The [database gate](#the-database-gate) |
| `404` | `not visible` | The entry does not exist, the user may not read it, or the version holds no protected value in that member -- one answer for every cause: pull |
| `409` | `no session` | The database is not opened in this REST session |
| `409` | `stale` | The entry changed since the app's last pull: pull since the stored cursor, then send the request again once with the new `vid` |
| `413` | | A body above 4096 bytes, refused before it is read, without `word` |
| `429` | `rate limited` | More than 30 reveals in 10 seconds in the REST session; `Retry-After` and `error.retry_after` |
| `503` | `not served` | The database cannot be served at the moment, or the use could not be recorded: no value is answered; back off |
| `503` | `busy` | The server does not take requests at the moment, or the request waited out its turn |

---

## Release for a Sign-in

```
POST /v2.0/databases/{db}/entries/{id}/release
```

This route belongs to the protected sign-in of the Password Depot client for Windows: a sign-in for a user who may use an entry but may not read its password. Over REST the server releases no value. A request that passes the [database gate](#the-database-gate), the opened database, the rate and the body's form is refused `403` with the word `client`, and the refusal is recorded in the audit trail as a refused "Secret released for sign-in" of the entry, with the cause `client` and the surface `rest`; where the server cannot record it, it answers `503` `not served`. A mirror server answers the same and records the refusal in its own audit trail.

Nothing else changes for an app of the channel's REST routes: [Open a Database](#open-a-database) ignores a member `release` and answers `release_secret` `null`.

### Errors

| Status | Word | When |
|--------|------|------|
| `400` | `malformed` | The body or a member is not of its form, or the body's `entry` names another id than `{id}` |
| `403` | `client` | Every request that passes the steps above: the server releases no value over REST |
| `404` | `not found` | The [database gate](#the-database-gate) |
| `409` | `no session` | The database is not opened in this REST session |
| `413` | | A body above 4096 bytes, refused before it is read, without `word` |
| `429` | `rate limited` | More than 10 requests in 10 seconds in the REST session; `Retry-After` and `error.retry_after` |
| `503` | `not served` | The database cannot be served at the moment, or the refusal could not be recorded |
| `503` | `busy` | The server does not take requests at the moment, or the request waited out its turn |

---

## Document Chunks

A document's content, a certificate entry's files and an attachment travel apart from the record, as chunks of their stored, encrypted form; the record holds the reference. The server never opens a chunk: it checks a chunk's form and stores or returns its bytes. An app uploads the chunks first and then pushes the record that names them. Both routes need an opened database and count together against 64 requests a second in the REST session (`429` `rate limited` beyond it, with `Retry-After` and `error.retry_after`).

### Upload a Chunk

```
PUT /v2.0/databases/{db}/blobs/{blob}?chunk=<n>&chunks=<n>&chunk_size=<n>&size=<n>
```

The request body is exactly one chunk frame, as octets (`Content-Type: application/octet-stream`): 52 to 1 048 628 bytes, as the app sealed it. `{blob}` is the content's id, 8-4-4-4-12 hexadecimal digits in either letter case.

| Parameter | Description |
|-----------|-------------|
| `chunk` | The index of the chunk this frame carries, below `chunks` |
| `chunks` | The number of chunks: `max(1, ceil(size / chunk_size))` |
| `chunk_size` | The chunk size, from 65536 to 1048576 bytes |
| `size` | The size of the whole content before encryption, at most `blobs.max_size` |

Every parameter is required, once, as digits only. The first chunk of an upload fixes `chunks`, `chunk_size` and `size`; a later chunk that declares otherwise answers `400` with the word `malformed`, as does a frame that does not fit its declaration.

```json
{"held": [[0, 1]], "complete": false}
```

`held` lists the chunks the upload holds after this request, as ascending ranges `[first, last]`; `complete` is `true` once it holds every chunk. A chunk sent again with the same bytes is answered as stored, and with other bytes `400` `malformed`. Every chunk `held` names is on the server's disk. An upload belongs to the user and the database alone, lives 24 hours after its last chunk and at most 72 hours after its first, and is removed once a push names it. Push the record that names the content after `complete`.

| Status | Word | When |
|--------|------|------|
| `400` | `malformed` | The frame or the query, as above |
| `403` | `not authorised` | The user may change nothing in the database |
| `413` | `too large` | `size` above 64 MiB, or a `size` of more than 32768 bytes above `blobs.max_size` (a database icon's picture, at most 32768 bytes, keeps its own limit; an app keeps every document within `blobs.max_size`), or a new upload whose `size` would take the database past 4 GiB, its documents included |
| `429` | `quota` | A new upload that would take the user past 128 MiB or 256 uploads on the database, or past 256 MiB on the server; the server first ends the user's own uploads there that took no chunk for 15 minutes. `error.retry_after`: at least the seconds until one of the uploads that count ends its life. Push the records whose content is complete first |
| `503` | `not served` | The server's disk for uploads is nearly full, the server cannot work out the database's size limit per document at the moment (a `size` of more than 32768 bytes), or the server is a [mirror server](mirror.md#the-client-channel-on-a-mirror-server), which stores no upload |

And, as on every route of the channel: `404` `not found` (the gate), `409` `no session`, `429` `rate limited`, `500` `failed` (the server could not store the chunk), `503` `busy`.

### Download Chunks

```
GET /v2.0/databases/{db}/blobs/{blob}?record=<id>&chunk=<n>&count=<n>
```

The stored chunks of the content `{blob}`, by the entry `record` that names it. `chunk` is the first chunk wanted, from `0`; `count` is a hint, at least `1`. Every parameter is required.

```json
{
  "incarnation": "q0uL0n3fZ8kq3m7c1yVb2A",
  "generation": 5121,
  "access_gen": 77,
  "record": "6f1c3a2e-0d4b-4c7a-9e21-3b5f7a1c9d02",
  "blob": "0a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d",
  "chunks": 3,
  "frames": [262196, 262196],
  "data": "<the frames, concatenated, in base64url>"
}
```

- `frames` lists the length of each frame in `data`'s order; `chunks` is the content's number of chunks. An answer holds at most `count` frames within 1 MiB, and at least one where `chunk` is below `chunks`; a `chunk` at or past `chunks` answers `"frames": []` and no `data`.
- `data`: the frames, each exactly as the server stores it, concatenated, in base64url without padding. Check each frame and the whole set as the record format says, with the key the reference gives you.
- Where the user may not read the entry, the entry does not name the content, or the server does not hold it whole, the answer is `{"incarnation": ..., "generation": ..., "access_gen": ..., "missing": ["<record id>"]}`: drop what you fetched, pull, and start again from the record.
- Download only for a read the user asks for -- open, view, save, print -- and keep the frames in memory until the read is done.
- The first download of a content in an opening of the database is recorded in the audit trail.

Errors: `400` `malformed` (a parameter missing, twice or not of its form), `404` `not found` (the gate), `409` `no session`, `429` `rate limited`, `500` `failed`, `503` `not served`, `503` `busy`.

---

## Offline Copies

*Server 20.0.0 and later, where the answer of [Open a Database](#open-a-database) carries `offline`.* An offline copy
is the server database kept on the device, so that the user can go on working while the server cannot be reached. The
server decides who may keep one, how long it stays usable, how it must be unlocked and which records it may not use
offline; it says so in `offline` and in the lease it issues. A server that serves no offline copies carries no
`offline` in that answer and answers `501` with the word `not in this version` on the requests of this section.

**The rule for an app.** Keep a copy only if you do both: ask for a lease, stating every way your copy can be
unlocked, and report every reveal, copy, print and export made in the copy as described below. An app that does not do
both ignores `offline`, `top` and `server`, sends no request of this section, and keeps what it holds of a server
database in memory alone, as every app of the channel does without `offline`.

**What an app that keeps a copy does.** After a completed pull it asks for a lease; it keeps the lease's `bundle` as
it is and applies it while no session is open; it renews the lease before half its period has passed, and once it has
expired for a lease the server cut short; it sends `offline_since` with the first push of the work done offline; it
reports what was done in the copy at the next connection, before it pushes and pulls again. Three things remove a
copy. `offline.lease` `revoked` -- also a lease or a push refused `revoked` --: the app sends no change of the copy,
only its [report](#report-what-was-done-in-a-copy) of what was done in it, tells the user that its unsent changes are
lost and removes it. `offline.allowed` `false` -- also a lease refused `offline not allowed` --: the app pushes what
the copy still holds and sends its report first, then tells the user and removes it. A lost access to the database
(see [The Database Gate](#the-database-gate)): the app tells the user what is lost and removes the copy once the user
confirms. A copy opens offline only for the user it was made for.

### Ask for a Lease

```
POST /v2.0/databases/{db}/lease
```

Asks for the lease of an offline copy of `{db}`, or renews the one this `writer` id holds. It needs the database
opened in this REST session.

#### Request Body

`Content-Type: application/json`, at most 4096 bytes.

```json
{
  "slots": [["password", "fido2-prf"], ["password", "os-protected"]],
  "device": {"label": "LAPTOP-0042", "platform": "windows"},
  "replaces": "Mq3c8vYxR0e1n2Zp4TqLwA"
}
```

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `slots` | array | Yes | Every way the copy can be unlocked, at the first lease and at every renewal: an array of 1 to 8 arrays, each holding the words of one way in the order `password`, `fido2-prf`, `os-protected` -- one of `["os-protected"]` (the Windows account alone), `["password"]`, `["fido2-prf"]`, `["password", "fido2-prf"]` and `["password", "os-protected"]`. Every way of two factors holds `password`; the account's sign-in password is never one of them. A copy may hold more ways than it states -- two security keys are one way -- and a way stated twice is not refused. Another word, another order, a word twice in one way, three factors, or a missing `slots`: `400` `malformed`. State what your copy really does: the server judges the ways by this statement |
| `device` | object | Yes | `label`, the computer's name as the user sees it, 1 to 64 printable characters; `platform`, one of `windows`, `android`, `ios`, `macos`, `linux`. The server shows both in its list of offline copies and decides nothing by them |
| `replaces` | string | No | Only in the one lease request that follows a new `writer` id drawn over an existing copy (see `top` under [Open a Database](#open-a-database)): the `id` of the lease that copy held, 16 bytes in base64url. The old copy's entry at the server is then closed and linked to the new lease. A `replaces` that names a revoked copy of the same user and database answers `403` `revoked` |

A member the route does not know is ignored, in the body and in `device`. The database is the route's, the `writer`
id the one the database was opened with.

#### Response

`200 OK`:

```json
{
  "lease": {
    "id": "Mq3c8vYxR0e1n2Zp4TqLwA",
    "server": "srv:<32 lower-case hexadecimal digits>",
    "database": "3f2a9c1e-5b7d-4e8f-a012-3456789abcde",
    "principal": "u:A11CE000-0000-4000-8000-000000000001",
    "writer": "a1b2c3d4e5f60718",
    "incarnation": "q0uL0n3fZ8kq3m7c1yVb2A",
    "generation": 5120,
    "issued": 1790726400000,
    "expires": 1791331200000,
    "slots": [["password", "fido2-prf"], ["password", "os-protected"]],
    "left_out": ["6f1c3a2e-0d4b-4c71-9a2e-5b8f0c1d2e3f"],
    "bundle": {"type": "pd-policy-bundle", "v": 1, "...": "..."}
  }
}
```

The example is indented for reading; the server writes the answer compactly, in the order shown. Every later member
of this answer stands beside `lease`, never inside it.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | The lease's id, 16 bytes in base64url: the copy's entry at the server, which a `replaces` names. A renewal of the same copy keeps it |
| `server` | string | The server's own id, the same text as `server` under [Open a Database](#open-a-database) |
| `database` | string | The database's own id, in lower case, as `db_id` there |
| `principal` | string | `u:` and the account's `id`: the copy opens for that account alone |
| `writer` | string | The `writer` id the database was opened with |
| `incarnation`, `generation` | string, integer | The database's store and change number at this issue, as the session answer carries them. A copy whose lease names an older `incarnation` still opens offline until the lease ends; the app asks for a new lease after it has reconciled |
| `issued` | integer | The server's time at this issue or renewal, in milliseconds: the one server time the app receives, and what `expires` is counted from. Keep it as the copy's time of last contact |
| `expires` | integer | The end of the lease, in milliseconds: the earliest of `issued` plus the access limit that applies to the user and the earliest moment ahead at which the user's access to the database can narrow. It may be minutes away. An open copy does not lock when it passes `expires` while the session is open; offline, the copy is not opened after it |
| `slots` | array | The `slots` of the request, as stated: what the lease was issued for |
| `left_out` | array | The ids of the records the copy may not use while no session is open: entries an administrator marked as needing the server, and folders whose offline use is not allowed -- a folder stands for everything below it. Absent where there is none |
| `bundle` | object | The policy bundle for this user, issued with the lease: what the copy applies while no session is open, the ways to unlock it, the access limit and the database's audit settings among it. Keep it exactly as sent; its own end is `expires`. The usage policies stay those of the last session answer |

#### When to Ask

- Right after the database was opened with a `writer` id drawn over an existing copy, with `replaces`, and before
  anything is pushed or applied to that copy: wait for this one answer.
- After a completed pull, never inside one, where the copy holds no lease; where its lease names another
  `incarnation`; where less than half of the lease's period is left; where `offline` resolves to other unlock ways,
  another second-factor requirement or another access limit than the lease's `bundle`; where the device's clock reads
  more than 10 minutes behind the copy's last contact with the server (once per session); or where `offline` carries
  no `lease` although the copy holds one.
- Check these at every completed pull, at half of the held lease's period, right after its `expires`, and once an hour
  while the app is connected. Keep at most one request in flight per database and send none sooner than a minute
  after the last answer. A lease the server cut short -- one whose `expires` is earlier than the access limit would
  make it -- is renewed once its `expires` has passed, not before. An answer of `400` `malformed` or `413`
  `too large` is a defect of the app: do not send that request again in this session.

Each issue, each renewal and each refusal by a `403` word is recorded in the server's audit trail.

#### Errors

| Status | Word | When |
|--------|------|------|
| `400` | `malformed` | The body, `slots`, `device` or `replaces` as above |
| `403` | `revoked` | An administrator revoked this copy, or `replaces` names a revoked one: remove the copy without pushing, after reporting what it holds. The same computer may make a new copy at the user's next online open |
| `403` | `offline not allowed` | The user may keep no copy of this database: report what the copy holds, tell the user and remove it |
| `403` | `second factor required` | A second factor is required and no stated way holds one beside `password` |
| `403` | `unlock method not allowed` | A stated way is not allowed for this user, or the Windows account alone was stated for an account that may not use it |
| `404` | `not found` | The [database gate](#the-database-gate) |
| `409` | `no session` | The database is not opened in this REST session |
| `413` | `too large` | A body above 4096 bytes. Sent to `/v2.0/databases/{db}/lease`, with or without one trailing slash, such a body is refused before it is read, with `413` and no `word` |
| `429` | `rate limited` | The rate below; nothing is recorded |
| `500` | `failed` | A failure on the server |
| `501` | `not in this version` | This server serves no offline copies |
| `503` | `not served` | No lease at the moment -- the server cannot say what applies to the user, its clock is in question, the copy would pass the number of copies the user may hold of this database, or the lease could not be written. A wait: the copy keeps the lease it holds |
| `503` | `busy` | The server does not take requests at the moment, or the request waited out its turn |
| `503` | `renew at the principal` | A [mirror server](mirror.md#the-client-channel-on-a-mirror-server): keep the copy and the lease it holds, and renew it at the primary server |

On a [mirror server](mirror.md) this request is answered `503` with the word `renew at the principal` once the
database gate and the opened database are checked, before the body is read, and nothing is recorded: keep the copy
and ask the primary server, which holds the copies.

### Report What Was Done in a Copy

```
POST /v2.0/audit/outbox
```

Reports what was looked at, printed or exported in an offline copy, so that the server records it as it records such
a use made online. The route names no database: the body carries the database's id as `db`.
It needs the database opened in this REST session.
Where the database's `audit.log_secret_access` is `true`, a `reveal` or a `copy` of an entry with `time` also raises
the `password_accessed` alerts that match it, as such a use made online does: each such alert sends one message per
request, listing the entries and when they were used.

#### Request Body

`Content-Type: application/json`, at most 262144 bytes (256 KiB).

```json
{
  "db": "3f2a9c1e-5b7d-4e8f-a012-3456789abcde",
  "events": [
    {"writer": "a1b2c3d4e5f60718", "counter": 17, "event": "reveal", "channel": "show",
     "records": ["6f1c3a2e-0d4b-4c71-9a2e-5b8f0c1d2e3f"], "field": ["credential", "pass"],
     "vid": "<16 bytes in base64url>", "time": 1790812345678,
     "reason": "Router reset for the branch office", "lease": "Mq3c8vYxR0e1n2Zp4TqLwA"}
  ]
}
```

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `db` | string | Yes | The database's id: 36 characters, hexadecimal digits of either case and the four hyphens in their places, no braces and no blanks. A body without such a `db` answers `400` `malformed` before the database is looked up |
| `events` | array | Yes | 1 to 256 events, in ascending order of `writer` -- by its text -- and then `counter`, each pair once. More events answer `413` `too large`, counted before any event is read. `400` `malformed`: `events` absent, no array or empty, an element that is not an object or that has no `writer` string or no `counter` integer, another order, or a pair twice. Nothing of such a request is recorded |

Every event's members:

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `writer` | string | Yes | A `writer` id of the copy: 16 lower-case hexadecimal digits |
| `counter` | integer | Yes | That `writer` id's own count of the events it reported, from `1` to `9007199254740991`, counted apart from its change counter. `writer` and `counter` are the event's id: the answer repeats both as they were sent |
| `event` | string | Yes | `reveal`, `copy`, `print` or `export` |
| `channel` | string | Yes | How it was done: for `reveal` one of `show`, `auto_type`, `browser`, `internal_browser`, `mobile_autofill`; for `copy` `clipboard`; for `print` `print`; for `export` one of `file`, `save_as`, `copy_to_database`, `sync` |
| `records` | array | Yes | The ids of the records it was done to, 1 to 256, each in lower case with its four hyphens, each once; exactly one for a `reveal` and a `copy`. Something done to more records is one event per 256 records |
| `field` | array | For `reveal` and `copy` | The value's group id and member name, two strings of 1 to 128 printable ASCII characters. Absent for `print` and `export` |
| `vid` | string | For `reveal` and `copy` | The id of that value's version as the record holds it, 16 bytes in base64url. Absent for `print` and `export` |
| `time` | integer | No | The copy's own time of the event, in milliseconds; absent for an event made while the session was open |
| `reason` | string | No | The reason the user gave, where your app asked for one, 1 to 512 printable characters. The server shows it as text |
| `lease` | string | No | The `id` of the lease in force when it happened; absent where there was none |

Write the body in JSON with any escape; a member name holds the characters `a` to `z`, `0` to `9`, `_`, `.`, `:` and
`-` alone, no member name stands twice, every number is a whole number, and a member of the lists above is either
absent or of its type -- `null` is not an absent member. A body against any of this answers `400` `malformed`. A
member the server does not know it ignores.

#### Response

`200 OK`, one entry per event, in the order of the request, each with the `writer` and the `counter` the request sent:

```json
{"events": [{"writer": "a1b2c3d4e5f60718", "counter": 17, "outcome": "recorded"}]}
```

| `outcome` | Meaning | What the app does |
|-----------|---------|-------------------|
| `recorded` | The server has recorded this event | Drop it |
| `known` | The server had already recorded this event | Drop it |
| `malformed` | The event cannot be read, and is not recorded | Drop it: a defect of the app |

Drop every answered event in one step, a `malformed` one included. An `outcome` you do not know is a wait for that
event: keep it and send it again at the [backoff](#words).

#### What to Report and When

- One event for each print and each export made in the copy while no session was open, and, where the database's
  `audit.log_secret_access` applies to the record, one for each reveal and each copy of a value. Where your app asks
  the user for a reason, as it does online, send it in `reason`.
- An event made while a session is open, behind an announced `offline`, is sent at once, after every event of its
  `writer` id still waiting (or in the same request, in ascending order), and never under a `counter` that `writer` id
  used before, since each event the server records raises its count for that `writer` id.
- **A Save as made while the session is open.** An app that saves a server database as a new database while its
  session is open reports it first, before it reads the first entry for the copy: `event` `export`, `channel`
  `save_as`, no `time`, one event per 256 entries, in the order above. It makes the copy only once every event is
  answered `recorded` or `known`; any other answer -- an error, no answer, an `outcome` it does not know -- means that
  the copy is not made, and its events are dropped; their counters stay used and are never sent again. Where the
  session answer announces no `offline`, no such copy is made while the session is open.
- **An export to a file or a print made while the session is open.** An app that exports entries to a file or prints
  them while its session is open reports it the same way, before it reads the entries: `event` `export` with
  `channel` `file`, or `event` `print` with `channel` `print`, no `time`, one event per 256 entries, with the user's
  `reason` where the app asks for one. It makes the export or the print only once every event is answered `recorded`
  or `known`; any other answer means that it is not made. A [mirror server](mirror.md) answers `503`
  `renew at the principal`: an export or a print waits until the app is connected to the primary server.
- Report before you push and pull again, and before you remove a revoked copy or a copy that is no longer allowed.
  A wait on this route holds back neither the pull nor a lease nor a later push.
- Keep every event until it is answered. There is no bound on what a copy holds back; the user's confirmed removal of
  the copy is the only thing that drops unanswered events, and the notice of such a removal says how many are left.
- Where the server could not record the request, it answers `503` `not served`: keep every event of the request and
  send it again at the backoff.

#### Errors

`400` `malformed`, `404` `not found` (the [gate](#the-database-gate)), `409` `no session`, `413` `too large` (more
than 256 events, or a body above 256 KiB -- sent to `/v2.0/audit/outbox` or `/v2.0/audit/outbox/` such a body is
refused before it is read, with `413` and no `word`), `429` `rate limited` (the rates below, nothing recorded),
`500` `failed`, `501` `not in this version`, `503` `not served` (the server could not record the request: keep
every event and send it again), `503` `busy`, `503` `renew at the principal` (a [mirror server](mirror.md): nothing
is recorded there; keep every event and send it to the primary server).

### Records in the Audit Trail

The audit trail (`GET /admin/audit`) holds the records an offline copy writes, with the signed-in account as the
actor and the database as the target -- but a `977` record of an event that names exactly one entry has that entry
as its target, by its id and its path in the database, or by its id alone where the server finds no such entry in
the database, and names the database in its details; on a REST connection the channel is `rest`:

| Kind | What it records |
|:----:|-----------------|
| `972` | A lease was issued: a new offline copy -- the computer, its system and until when the copy may be opened offline |
| `973` | A lease was renewed: the same copy, the new end |
| `974` | A lease was refused by one of the `403` words above. Waits and defects of the app are not recorded |
| `975` | An administrator revoked an offline copy |
| `976` | An administrator removed an offline copy from the server's list |
| `977` | An app reported what was done with entries of a database, made offline or online -- a Save as made while the session was open among them: one record per event, with the records, the value, the lease and the reason of the event. Its `changed_at` is the time the app reported for the event, empty for an event made while the session was open |
| `978` | The changes made in an offline copy reached the server: once per session, at its first push that carries `offline_since` and commits a change, with the period of the work and the number of changes |

Each of these records carries `changed_at` as every record of this server does: empty where the record was written
when the event happened, and the time of the event where it was written later.

---

## Errors

### The Error Object

A refused channel request answers the published [error object](overview.md#error-format) with the member `word`:

```json
{
  "error": {
    "code": 409,
    "message": "Please open the database for synchronisation first.",
    "word": "no session"
  }
}
```

- The HTTP status is authoritative; `error.code` is the status, or `4039` for `protocol required`.
- `error.word` is stable English and never localized: match it, never `message`, which is a text for people.
- `error.retry_after`, where present, is the number of seconds to wait; the response then also carries `Retry-After`.
- `error.principal`, with the word `read only mirror` alone: the primary server's address for clients, a text for display, or `null`.
- `error.server`, with the word `not found` to [Open a Database](#open-a-database) alone, for the holder of an offline copy of the database: the server's own id (see [The Database Gate](#the-database-gate)).
- Ignore members of `error` you do not know.
- A pull's `reconcile`, a fetch's `missing` and `later` and a batch's outcome are answers, not errors: they come with `200`.

### Words

| Word | Status | Meaning | What the app does |
|------|:------:|---------|-------------------|
| `malformed` | `400` | The request, a parameter or a member is not of its form | Nothing: a defect of the app |
| `protocol mismatch` | `400` | A push's `protocol` is not the sign-in's | Nothing: a defect of the app |
| `not signed in` | `401` | The account is no longer signed in, or it is disabled | Sign in again; where the new session is answered so too, stop sending channel requests and show the server's text |
| `not permitted` | `403` | A session of the `admin` scope; a session that must change its password, with the server's text | For the `admin` scope: sign in with the client scope. For a password change: stop sending channel requests, show the server's text and keep the pending changes; go on once the password is changed with `POST /me/password` |
| `protocol required` | `403` / `4039` | A client-scope session that declared no protocol | Sign in with `client.protocol` |
| `not authorised` | `403` | An upload of a user who may change nothing in the database | Nothing |
| `revoked` | `403` | An administrator revoked this [offline copy](#offline-copies) | Report what the copy holds, then remove it without pushing; a new copy may be made at the next online open |
| `offline not allowed` | `403` | The user may keep no offline copy of this database | Report what the copy holds, tell the user, remove the copy |
| `second factor required` | `403` | A second factor is required for an offline copy and no stated way holds one | Ask the user for a second factor and state the ways again |
| `unlock method not allowed` | `403` | A stated way to unlock an offline copy is not allowed for this user | Ask the user for an allowed way and state the ways again |
| `client` | `403` | A [release](#release-for-a-sign-in) over REST, where the server releases no value | Nothing: the route belongs to the Password Depot client for Windows |
| `reason required` | `403` | A reveal, or a request for history items of an app that declared `reveal`, without the reason the database asks for. Outside the channel, also a REST read of an entry's values or a delete without that reason (see [A Reason for Reading or Deleting](entries.md#users-reason)) | Ask the user for a reason, then send the request again with it |
| `read only mirror` | `403` | An editing hint on a [mirror server](mirror.md#the-client-channel-on-a-mirror-server), where the database is read-only; `error.principal` names the primary server's address for clients | Nothing: the database takes no changes there |
| `not found` | `404` | The [database gate](#the-database-gate) | Open the database again at the backoff; see Access lost |
| `not visible` | `404` | An editing hint for an entry the user may not see; a reveal of a value the user may not read or that does not exist | Nothing; after a reveal, pull |
| `no session` | `409` | The database is not opened in this REST session, or an administrator changed the audit settings or the size limit per document it was opened with | Open it, then send the request again |
| `writer not declared` | `409` | A push's `writer` is not the one the database was opened with | Open the database with that `writer` id, then push again |
| `writer of another principal` | `409` | The `writer` id was first used on this database by another user | Draw a new `writer` id and open the database again |
| `in use by an older client` | `409` | An older client holds the database open | Backoff |
| `too many sessions` | `409` | 64 databases are opened in this REST session | Close one first |
| `cursor of another database` | `409` | The cursor belongs to another database | Drop the cursor; reconcile |
| `stale` | `409` | A reveal names another version of the entry than its current one | Pull since the stored cursor, then reveal again once |
| `part expired` | `409` | A `next` or a history `from` the server does not hold | Pull again since the stored cursor, reconcile from the start, or list the history again without `from` |
| `too large` | `413` | A push or an upload above its bound | Nothing for that request: several batches go as several pushes |
| `quota` | `429` | An upload past the user's quota | Push complete content first; then after `retry_after` |
| `rate limited` | `429` | A rate bound, or too many requests of the REST session waiting | After `retry_after` |
| `failed` | `500` | A failure on the server | Backoff |
| `not in this version` | `501` | A request this server does not serve | Hide the feature (below) |
| `not served` | `503` | The database or its history cannot be served at the moment -- a database also while the server converts its permissions, and on a mirror server where it holds no copy it can serve now --, a request for history items, a reveal or the refusal of a release cannot be recorded in the audit trail, the server's disk for uploads is nearly full, an upload on a mirror server, or no lease can be issued now | Backoff |
| `busy` | `503` | The server does not take requests at the moment, a heavy task holds the database, the request waited out its turn, or a mirror server brings its copy of the database up to date from the primary server | Backoff |
| `renew at the principal` | `503` | A lease or a report of an offline copy sent to a [mirror server](mirror.md#the-client-channel-on-a-mirror-server) | Keep the copy; renew its lease and report at the primary server |

**Backoff:** 1 second, doubling to 60 seconds, `Retry-After` honoured. **An unknown word is a wait:** a `word` you do not know, under any status, reads as a wait at the backoff; the pending changes stay as they are.

### A Status with No Word

Not every answer comes from the channel. The checks before it, the HTTP layer and a proxy on the way answer by their status alone, and a proxy's body may be no JSON. Read an answer without `word`, or one that is no JSON, by its status, never as an unknown word:

| Status | What stands behind it | What the app does |
|--------|-----------------------|-------------------|
| `400` | A request the checks before the channel refuse | Nothing: a defect of the app |
| `401` | The token refused: expired, ended or invalid, its account disabled or deleted, or, on a [mirror server](mirror.md#tokens-on-a-mirror-server), a token another server issued | Sign in again, then open the databases again; the pending changes stay |
| `403` | A request other than a `GET` on a [mirror server](mirror.md), before the token, except the routes of the channel, a step of a sign-in and the logout; every request, `GET` and the sign-in included, on a server that is [handing over to its mirror or has been replaced](mirror.md#a-server-that-hands-over-or-has-been-replaced), with a text that says so -- one that has been replaced names the new primary server where it knows its address; the platform and minimum-version policies (`error.code` `4036`, `4037`) | Stop sending, show the server's text, keep the pending changes and any offline copy; do not retry on your own |
| `404` | A route this server does not know | Hide the feature. Only the word `not found` starts the check of Access lost |
| `405` | A method the route does not take; `Allow` names the methods it takes | Nothing: a defect of the app |
| `413` | A body above its bound, refused before it is read | As `too large` |
| `429` | An address locked out after failed sign-ins | Backoff |
| `500`, `502`, `503`, `504` | The server, or a proxy before it | Backoff |

### Features Not Served

On a channel request the app knows, `501` with the word `not in this version` means that this server does not serve it. The app hides the feature and sends that request no more to this server, until the answer of [Open a Database](#open-a-database) announces it; nothing else changes: the database stays open and the pending changes stay as they are. A channel route reserved for a later feature answers so, before its body is read and before the database is looked up.

---

## Bounds

| Bound | Value |
|-------|-------|
| An answer of a pull part, a manifest part, a fetch, a push, a history list or history items | At most 4 MiB, or one record. A later server may send more: do not size a buffer by it |
| A push | At most 16 MiB of body and 64 batches; a batch at most 1 048 575 changes |
| A fetch, history items | At most 1000 ids |
| Open databases | At most 64 per REST session |
| REST sessions | At most 32 per account (see [Sessions](authentication.md#sessions)) |
| A request body | A push at most 16 MiB, an uploaded chunk at most 1 048 628 bytes, a report of an offline copy at most 256 KiB, a lease request at most 4096 bytes, a reveal and a release each at most 4096 bytes, every other channel route at most 1 MB -- above it `413` before the body is read, without `word`; the body of [Open a Database](#open-a-database) at most 4096 bytes (`400` `malformed`) |
| Waiting for the turn | At most 10 seconds (`503` `busy`); at most 4 requests waiting (`429` `rate limited`, `retry_after` `1`) |
| Editing hints | 20 per 10 seconds per REST session; renewed every 60 seconds, lapsing after 180 seconds |
| History | 20 list and item requests together per 10 seconds per REST session |
| Reveals | 30 per 10 seconds per REST session |
| Releases | 10 per 10 seconds per REST session |
| Chunks | 64 uploads and downloads together per second per REST session; a frame 52 to 1 048 628 bytes; a chunk size 64 KiB to 1 MiB; a content at most 64 MiB; at most 1 MiB of frames per download |
| Uploads | Per user, 128 MiB in at most 256 uploads on a database and 256 MiB on the server, each counted at its declared size and at least one chunk; an upload lives 24 hours after its last chunk and at most 72 hours after its first |
| A database's size | At most 4 GiB, its documents included |
| A lease | `expires` at most 999 days after `issued`; per user and database at most 32 copies usable at once and 256 in all, beyond which a lease answers `503` `not served`; 6 lease requests per 10 minutes per user and database, over all connections and REST sessions (`429` `rate limited`) |
| Reports of an offline copy | At most 256 events and 256 KiB per request; 20 requests per 10 seconds per user, over all connections and REST sessions; 20 000 events per user and day (UTC), counted whatever each event is answered, beyond which `429` `rate limited` carries the time to the next midnight UTC and nothing of the request is recorded |
| Client label | `rest/<version>`, at most 64 characters |
