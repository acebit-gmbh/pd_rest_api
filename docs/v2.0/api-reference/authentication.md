# Authentication Endpoints

API reference for authentication-related endpoints.

---

## Client Identity and Supported Clients

*Server 20.0.0 and later.* Maintained native clients must identify their platform on every REST request, including login, OIDC discovery and both WebAuthn steps:

```http
X-PD-Client: android; version=20.0.0; build=123
```

The platform is required when the header is supplied. Accepted values are `web`, `android`, `ios`, `macos`, `linux`, `windows` and `windows-corp`; input is case-insensitive. `version` and `build` are optional. The server compares `version` with its **Minimum client version** policy (see [Minimum Client Version](#minimum-client-version)); `build` is information about the client release.

| Value | Format |
|-------|--------|
| Platform | One of the supported platform names above |
| `version` | Nonempty HTTP token, at most 64 ASCII characters (for example `20.0.0-beta+1`); no spaces, quotes, slashes, colons or semicolons |
| `build` | Nonnegative integer, at most `9223372036854775807` |
| Whole header | At most 256 characters |

### Login and WebAuthn Body Alternative

`POST /auth/login` and `POST /auth/webauthn/begin` also accept a `client` object in their JSON bodies. For example, a login request can send:

```json
{
    "user": "example-user",
    "pass": "example-password",
    "client": {
        "platform": "android",
        "version": "20.0.0",
        "build": 123
    }
}
```

`client` must be a JSON object. `client.platform` is a required string, at most 32 characters, containing one of the platform names above. `client.version` is an optional string with the same limit as the header value. `client.build` is an optional JSON integer with the same range as the header value. `null` is not accepted for `client`, `client.platform`, `client.version` or `client.build`; leave out a value you do not send. If the header and body both declare a platform, they must agree; if both declare a version, the header's is the one used. WebAuthn complete ignores a `client` member in its body, and OIDC discovery is a `GET` without a body. A WebAuthn challenge retains the platform and the version declared at begin through the header or body; complete may omit the header and use that platform, but a conflicting platform returns `400`. A disabled platform is refused with `403` first, whether the challenge stored it or the header of the complete request declares it. The Negotiate handshake also retains the declared platform and version across retries that have no JSON body.

Unknown platforms, malformed identity values, unknown header parameters, duplicate recognized identity members and conflicting header/body platforms return `400 Bad Request`, as does an `X-PD-Client` header that is sent more than once, is empty, or contains a comma or a character outside printable ASCII. Send the header once, with a single identity. None of these `400`s counts towards the IP lockout (`429`). `client.protocol` declares the protocol of the [client channel](channel.md) (*Server 20.0.0 and later*; see [Client Protocol](#client-protocol)); other members of the `client` object are ignored. Do not send the build as a JSON string.

### Platform Policy and Sessions

Which platforms may use the API is decided by the server's **Allowed client platforms** policy (`session.platforms.allowed`), set in the Server Manager under *Policies* for the server, a group or the user. Each platform is allowed or refused on its own: leaving out `web` does not refuse identified native REST clients whose own platforms are allowed. An admin-scoped session has no platform-policy exemption. By default every platform but `web` is allowed; on a server upgraded from an earlier version the policy starts with the platforms its Supported Clients settings enabled.

Each platform is one entry of the policy in the Server Manager:

| Platform | Entry of **Allowed client platforms** in the Server Manager |
|----------|--------------------------------------------------------------|
| `web` | Web client |
| `android` | Android |
| `ios` | iOS |
| `macos` | macOS |
| `linux` | Linux |
| `windows` | Windows |
| `windows-corp` | Windows (Corporate Edition) |

A value enforced at server scope refuses the platform to every account alike; it is checked at login (including both WebAuthn steps), on OIDC discovery (`GET /auth/oidc`) and on every authenticated request, before the account is known. Otherwise the value that applies to the account is checked once the sign-in has proven the account -- after the password, identity token or Windows sign-in was accepted, or after the passkey assertion was verified -- and on every authenticated request, long-lived API tokens included. A platform the policy leaves out is refused as described below. A mirror server that has not yet received its primary server's policies after an upgrade refuses every platform.

New session tokens retain the platform established at login. Later requests without the header use that stored platform; a header declaring a different platform returns `400`. If the stored platform is disabled, that policy refusal takes precedence over a conflicting header. Clients cannot change the platform of an established session by omitting or changing the header.

For compatibility, a login with neither identity declaration defaults to `web`. Long-lived API tokens carry no platform: a request made with one uses its `X-PD-Client` header when supplied and otherwise defaults to `web`, so automation that sends no header works only while **Allowed client platforms** allows `web` for the token's account. Maintained native clients must send their identity instead of relying on this fallback. Web clients can omit the header for compatibility with older servers that do not allow it through CORS. The Web Client declares `web` in the JSON `client` object at `/auth/login` or `/auth/webauthn/begin`, then uses the stored challenge/session identity without a custom header. The server does not infer a platform from `User-Agent`.

When Android is disabled, the response is **HTTP `403` with `error.code: 4036`**:

```json
{
    "error": {
        "code": 4036,
        "message": "The Android client is disabled on this server."
    }
}
```

Other disabled platforms return HTTP `403` with `error.code: 403` and a platform-specific message.

For Android as for the other platforms, the message says where the platform is left out: `The <platform> client is disabled on this server.` where the server's own value of the policy leaves it out, or the default where no value is set; `The <platform> client is not allowed for your account. Please contact your administrator.` where the value set for the user or for one of the user's groups leaves it out, for example `The web client is not allowed for your account. Please contact your administrator.` The status and `error.code` are the same in both cases (`4036` for Android). Treat these responses as an administrator policy restriction, not as incorrect credentials or a request to retry login. They do not count towards the IP lockout (`429`). Branch on the numeric status and code.

`X-PD-Client` is permitted by the server's CORS preflight response. Client identity is supplied by the application; it is not device attestation. The build is informational. The version decides only whether the **Minimum client version** policy refuses the client; it grants no permission.

### Minimum Client Version

*Server 20.0.0 and later.* The server's **Minimum client version** policy (`session.client.min_version`), set in the Server Manager under *Policies* for the server, a group or the user, refuses clients older than the version it names. Not set, as it is by default, it refuses nothing. A value set for the user applies before one set for a group, and a group's before the server's, unless the higher one is enforced: an enforced value is a floor that values set below it can only raise. Between several groups the highest value counts.

The policy applies to every platform except `web`. A client that declares `web`, or declares no platform and therefore counts as `web`, is never compared, and neither is a request made with a long-lived API token: those tokens follow the API token policies instead (see [Token Lifetime](#token-lifetime)). The same policy applies to the Windows client and the Server Manager.

**The version compared** is the one the client declares: `version=` in `X-PD-Client`, or `client.version` in the login or WebAuthn-begin body (see above). The minimum is written as one to four numbers separated by dots, and a declared version is compared with it as follows:

- the numbers are compared one by one; a missing number counts as `0`, so `20.1`, `20.1.0` and `20.1.0.0` are the same version;
- a pre-release suffix, `-` followed by letters, digits, dots or hyphens, sorts below the release it belongs to: `20.1.0-beta2` does not meet a minimum of `20.1.0`, while it meets `20.0.9`;
- build metadata, `+` followed by letters, digits, dots or hyphens, is ignored: `20.1.0+77` meets `20.1.0`;
- each number has one to nine digits. A client that declares no version, or a version that does not read this way, meets no minimum and is refused wherever one applies.

**Where it is checked:**

- **Sign-in.** `POST /auth/login` with every `auth` method, Negotiate included, and `POST /auth/webauthn/complete`. A value enforced at server scope, which no group or user value can lower, is checked before the account is looked up: before the user name, password, token or passkey is looked at -- on `POST /auth/webauthn/begin` too --, so every user name gets the same answer; with Negotiate once the Windows handshake has completed. Otherwise the value that applies to the account is checked once the sign-in has proven the account and its address is allowed, right after the **Allowed client platforms** policy and before a second factor is asked; on the passkey sign-in once the assertion was verified. `POST /auth/webauthn/complete` compares the version declared at begin, which the challenge keeps, not one in its own header; a Negotiate retry compares the version of the leg that was challenged.
- **Every request of a session.** A session token carries the version its sign-in declared (the claim `client_version`, see [Token Structure](#token-structure)), and every request made with it is checked against the policy that applies to the account at that moment, so a raised minimum refuses every request of an older client's session from its next request on, for as long as it applies. The refusal does not end or revoke the session: its token is accepted again if the minimum is lowered while the session lasts. The token's version is the one compared; a version in the `X-PD-Client` of a later request does not change it. A session token without `client_version` -- its sign-in declared no version -- is refused wherever a minimum applies. `POST /auth/logout` is not checked.

A client below the minimum receives **HTTP `403` with `error.code: 4037`** and a message that names the version required, as the policy states it:

```json
{
    "error": {
        "code": 4037,
        "message": "This version of the application can no longer sign in to the server. Version 20.1.0 or later is required. Please update the application."
    }
}
```

Treat it as a request to update the application: show the message, do not retry, and do not report it as incorrect credentials. Refused on a request of an established session, end the session with `POST /auth/logout`, which is not checked, before you discard its token. It does not count towards the IP lockout (`429`) or against the account. The server log names the policy setting, the scope, the version required and the version declared, and so does the audit record of a refused sign-in; a refused request of an established session is recorded in the server log alone. Branch on the numeric status and code.

### Client Protocol

*Server 20.0.0 and later.* An app that syncs a database through the [client channel](channel.md) declares the protocol it speaks when it signs in: the integer `protocol` in the `client` object of `POST /auth/login`, or of `POST /auth/webauthn/begin` for a passkey sign-in:

```json
{
    "user": "example-user",
    "pass": "example-password",
    "client": {
        "platform": "ios",
        "version": "20.0.0",
        "protocol": 2
    }
}
```

This server speaks protocol `2`. A successful sign-in that declared it answers the account's `id` and `client_protocol`, the number the server admitted, after `access_token` and the trusted-device fields (see [Success Response](#success-response)); its session token carries the number as the claim `client_protocol` (see [Token Structure](#token-structure)), and the session may use the channel's routes. A sign-in that declares no protocol works as before and answers neither member; where it is of the client scope, its session gets `403` with `error.code` `4039` and the word `protocol required` on every channel route, and every other route works for it as before. A long-lived API token never declares one: one of the client scope is answered so too.

- **The form.** `protocol` is a JSON integer from 1 to 65535, written as digits alone: no sign, fraction, exponent or leading zero. Any other value, `null` included, and `protocol` given twice answer `400`:

    ```json
    {
        "error": {
            "code": 400,
            "message": "The sign-in request states its protocol in a form this server does not accept.",
            "word": "malformed"
        }
    }
    ```

- **A number this server does not speak** answers `403` with `error.code` `4039`, the word `protocol not supported` and, in `error.protocol`, the lowest and the highest number the server speaks:

    ```json
    {
        "error": {
            "code": 4039,
            "message": "This version of the application uses protocol 3, which this server does not support (it supports 2 to 2). Please update the application or the server.",
            "word": "protocol not supported",
            "protocol": {"min": 2, "max": 2}
        }
    }
    ```

    An app that knows several numbers declares its highest. Refused so, it reads `error.protocol`, signs in again with the highest number both know, and tells the user to update only where there is none.
- **When it is checked.** Before the user name, password, token or passkey is looked at. Neither refusal counts towards the IP lockout (`429`) or against the account; the server log and the audit record of the refused sign-in name the reason.
- **Two steps.** A passkey sign-in declares in the body of `POST /auth/webauthn/begin`; the answer of `POST /auth/webauthn/complete`, whose body declares nothing, carries `id` and `client_protocol`. A Negotiate sign-in declares in its first request, and the retry after the challenge, which usually has no body, keeps that number. A `POST /auth/login` repeated with a second-factor code is a sign-in of its own and declares again.
- **Not in `X-PD-Client`.** The header takes no protocol: a parameter it does not know answers `400`.
- **An earlier server** answers a sign-in that declares a protocol without `client_protocol`: it serves no channel, and an app sends no channel request there.
- **The `admin` scope.** A sign-in of the `admin` scope may declare a protocol, but every channel route answers its session `403` with the word `not permitted`, whether it declared one or not; so it answers a long-lived API token of the `admin` scope.

---

## Login

Authenticates a user and returns an access token for subsequent API requests.

| | |
|---|---|
| **Endpoint** | `POST /v2.0/auth/login` |
| **Auth required** | No |
| **Content-Type** | `application/json` |

### Request Body

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `auth` | string | No | Authentication method: `"standard"`, `"sspi"`, `"negotiate"`, `"azure"`, `"oidc"`. Defaults to `"standard"` if omitted. WebAuthn uses [separate endpoints](#webauthn). |
| `scope` | string | No | Session scope: `"client"` (default) or `"admin"`. See [Client vs Admin Scope](#client-vs-admin-scope). *Server 20.0.0 and later:* `"admin"` needs a post-quantum key exchange unless the client connects through a loopback address on the server computer itself, and so does a sign-in of the built-in administrator with any scope; see [TLS](overview.md#tls). |
| `user` | string | Conditional | Username (required for `standard` and `sspi`) |
| `pass` | string | Conditional | Password (required for `standard` and `sspi`) |
| `tfacode` | string | No | 6-digit two-factor authentication code |
| `trust_device` | boolean | No | *Server 20.0.0 and later.* With a `tfacode`, asks the server to trust this device and return a `tfatoken`. Default `false`; `null` means absent. See [Trusted Devices](#trusted-devices) |
| `tfatoken` | string | No | *Server 20.0.0 and later.* Trusted-device token from an earlier login, sent instead of `tfacode`; at most 128 characters. `null` and `""` mean absent. See [Trusted Devices](#trusted-devices) |
| `client` | object | No | Client platform, version and build; see [Client Identity](#client-identity-and-supported-clients). When the header also declares a platform they must agree. *Server 20.0.0 and later:* also `protocol`, the protocol of the [client channel](channel.md); see [Client Protocol](#client-protocol) |
| `idp` | string | Conditional | Identity Provider ID from `/auth/oidc` (required for `oidc`) |
| `id_token` | string | Conditional | Identity token obtained from the OIDC/Azure flow (required for `oidc` and `azure`) |

`trust_device` must be a JSON boolean and `tfatoken` a JSON string. Any other JSON type, a `tfatoken` longer than 128 characters, or either key sent twice answers `400`, which does not count towards the IP lockout (`429`). When a request carries both `tfatoken` and `tfacode`, the token is tried first; if the server does not accept it, the code is verified as usual.

### Authentication Methods

#### `standard` (default)

Normal username and password authentication. This is the default method when `auth` is omitted.

**Required fields:** `user`, `pass`

#### `sspi`

Authentication via SSPI (Kerberos / Negotiate / NTLM). The server validates the provided Windows domain credentials against Active Directory using SSPI. The username must be in one of these formats:

- **UPN:** `user@domain.com`
- **Down-level:** `DOMAIN\sAMAccountName`

**Required fields:** `user`, `pass`

!!! tip
    If you need **passwordless** authentication using the caller's Windows identity (e.g., for Group Managed Service Accounts), use the [`negotiate`](#negotiate) method instead.

#### `negotiate`

Passwordless authentication via HTTP Negotiate (SPNEGO/Kerberos). The client's Windows identity is used directly -- no username or password is sent in the request body. This is ideal for:

- **Group Managed Service Accounts (gMSA)** running automated scripts and scheduled tasks
- **Service accounts** where storing passwords is not acceptable
- **Single Sign-On (SSO)** scenarios in Windows domain environments

The authentication follows the standard [HTTP Negotiate protocol (RFC 4559)](https://datatracker.ietf.org/doc/html/rfc4559). From the client's perspective, the flow is transparent -- HTTP client libraries handle the SPNEGO handshake automatically. Under the hood:

1. Client sends `POST /v2.0/auth/login` with `{"auth": "negotiate"}`.
2. Server responds with `401` and `WWW-Authenticate: Negotiate` header.
3. Client's HTTP stack automatically retries with `Authorization: Negotiate <SPNEGO-token>` using the process identity's Kerberos ticket.
4. Server validates the token via SSPI (`AcceptSecurityContext`), maps the authenticated Windows identity to a Password Depot user (by SAM or UPN), and returns a JWT access token.

**Mutual authentication.** *Server 20.0.0 and later.* Where the server's security context produced a final token on the request that completes the handshake, the `200` carries it as `WWW-Authenticate: Negotiate <token>`, as [RFC 4559 &sect;4.1](https://datatracker.ietf.org/doc/html/rfc4559#section-4.1) allows: the server's last SPNEGO token, base64-encoded like the tokens of the handshake. The token belongs to the request that completes the handshake, so an answer other than the `200` on that request (a refusal, a second-factor challenge) carries none. A client that wants to authenticate the server passes this token to its GSS-API or SSPI security context (`gss_init_sec_context`, `InitializeSecurityContext`) as the server's last token, and treats the response as unverified if its context then reports a failure. A `200` without the header completes the sign-in as well. A client that does not need mutual authentication ignores the header.

**Required fields:** none (the `Authorization: Negotiate` header is handled by the HTTP client library)

**Optional fields:** `scope`, `client` (see [Client Identity](#client-identity-and-supported-clients)), and for two-factor authentication `tfacode`, `trust_device` and `tfatoken` (see [Trusted Devices](#trusted-devices)). The two-factor members must be in the body of the request that completes the handshake. The platform declared on the first request holds for the whole handshake; a retry may omit it but must not declare a different one.

!!! warning "Prerequisites"
    - The server must allow Integrated Windows Authentication: from Server 20.0.0 its **Allowed sign-in methods** policy must include *Integrated Windows Authentication (SSO)* (`iwa`) for the account, which it does not by default; earlier servers enable it in the server options.
    - The PD user account must have `iwa` among the methods it may use (its [`auth_modes`](users.md#auth_modes-values)), as an Active Directory account (`account_type` `ad`) has wherever the policies allow it, and its **SAM** or **UPN** field populated to match the Windows identity.
    - The client machine must be joined to the same Active Directory domain (or a trusted domain).
    - No additional SPN registration is needed -- the standard `HOST/<servername>` SPNs (registered automatically for every domain-joined computer) cover HTTP Negotiate authentication.

#### `webauthn`

Passwordless authentication via WebAuthn/Passkey. This method enables browser-based clients (e.g., a web interface) to authenticate using biometric authentication, security keys, or platform authenticators -- without any password.

The flow uses two separate endpoints (not `/auth/login`):

**Step 1 -- Begin assertion:**

```
POST /v2.0/auth/webauthn/begin
```

```json
{
    "user": "john.doe",
    "scope": "client"
}
```

The server returns a `session_id` (to correlate Step 2) and the standard WebAuthn `publicKey` options containing the challenge and allowed credentials:

```json
{
    "session_id": "B7F3A1D2-...",
    "publicKey": {
        "challenge": "dGVzdC1jaGFsbGVuZ2U...",
        "rpId": "your-server.example.com",
        "allowCredentials": [
            {
                "type": "public-key",
                "id": "Y3JlZC1pZA..."
            }
        ],
        "userVerification": "preferred",
        "timeout": 60000
    }
}
```

**Step 2 -- Complete assertion:**

The browser calls `navigator.credentials.get()` with the server's challenge, then posts the signed response:

```
POST /v2.0/auth/webauthn/complete
```

```json
{
    "session_id": "B7F3A1D2-...",
    "id": "Y3JlZC1pZA...",
    "response": {
        "authenticatorData": "...",
        "clientDataJSON": "...",
        "signature": "...",
        "userHandle": "..."
    }
}
```

On success, the server returns a JWT access token (same format as all other login methods):

```json
{
    "access_token": "eyJhbGciOiJIUzI1NiIs..."
}
```

Where the begin step's `client` declared a `protocol`, the answer carries `id` and `client_protocol` after `access_token` (*Server 20.0.0 and later*; see [Client Protocol](#client-protocol)). With the client scope the answer also carries the user's [client policy bundle](client-policy.md) as `policy`, after those members, as `/auth/login` does (*Server 20.0.0 and later*). A passkey sign-in involves no second factor, so this response never carries a `tfatoken`, and the WebAuthn endpoints do not read one (see [Trusted Devices](#trusted-devices)).

**Required fields (Step 1):** `user`

**Optional fields (Step 1):** `scope`, `client` (see [Client Identity](#client-identity-and-supported-clients) and [Client Protocol](#client-protocol))

!!! warning "Prerequisites"
    - The server must allow passkey sign-in: from Server 20.0.0 its **Allowed sign-in methods** policy must include *Passkeys (WebAuthn)* (`webauthn`) for the account, as it does by default; earlier servers enable WebAuthn in the server options. Where the value enforced at server scope (earlier servers: the server option) leaves it out, Step 1 answers `400` "This method of authentication is not supported..." for every user name; on Server 20.0.0 and later with `error.code` `4017` (see **Sign-in method switched off on the server** under [Error Responses](#error-responses)), and this answer counts towards the failed-login limit (`429`).
    - The PD user account must have `webauthn` among the methods it may use (its [`auth_modes`](users.md#auth_modes-values)), as every account type has wherever the policies allow it, and at least one passkey registered.
    - Passkey registration is handled through the native Password Depot client application (not via the REST API).
    - The `session_id` is single-use and expires after the server's configured WebAuthn timeout (default: 60 seconds).

#### `azure` (deprecated)

Predefined Azure AD / Entra ID authentication. Use `oidc` instead for new integrations.

**Required fields:** `id_token`

The account is the Azure AD account whose [`idp_user_id`](users.md#directory-binding) is the token's `oid`, the user's Entra Object ID, compared in any letter case.

A token signs in once, as with `oidc` (see [A token signs in once](#a-token-signs-in-once)).

#### `oidc`

Authentication via one of the OIDC identity providers registered on the server. Use `GET /v2.0/auth/oidc` to discover available providers.

**Required fields:** `idp`, `id_token`

The `id_token` field must carry **either** (a) a signed OIDC `id_token` (JWT) **or** (b) an opaque OAuth access token usable as a Bearer credential at the provider's `userinfo_endpoint`. It **must not** carry a bare authorization `code`. The REST server performs **no** authorization-code exchange -- it validates the supplied value directly (JWT signature / `iss` / `aud` / `exp` via JWKS, falling back to a Bearer call to the `userinfo_endpoint`) and never posts to the provider's `token_endpoint`. The `iss` of an `id_token`, and of an access token JWT whose signature the server verifies with the provider's keys, must be the issuer that the provider's discovery document names, compared exactly; a token from Google may carry `accounts.google.com` for `https://accounts.google.com`; where a Microsoft discovery document names its issuer with `{tenantid}`, that stands for the tenant the token names in `tid`; and a token of a Microsoft tenant may carry that tenant's issuer of the other token version (`https://sts.windows.net/{tenantid}/` for `https://login.microsoftonline.com/{tenantid}/v2.0`, and the reverse). An access token JWT whose signature the server verifies is refused when the first of `azp`, `appid` and `client_id` it carries names another application. When the `userinfo_endpoint` does not confirm such a token -- the call fails, or the provider's discovery document names no `userinfo_endpoint` -- the server takes it on its own claims only if that claim names the provider's client ID, or if its `aud` holds the client ID or the API Base URL set for the provider in the Server Manager; otherwise the login returns `401`. A provider configured for authorization-code flow only (`response_type=code` with no `id_token`, e.g. a Google-style preset) is therefore supported only if the relying party performs the code-to-token exchange itself before calling REST login; the recommended client configuration is to request `response_type=id_token`. An invalid, expired, or forged token, a bare authorization code, or no matching local user returns `401`.

The account is found by the user ID in the validated token, the value of the provider's user-ID claim. The claim is set per provider in the Server Manager, as **User ID** under **Attributes mapping** on the provider's *Advanced* tab: `oid`, the user's Entra Object ID, for an Entra ID provider created there, and `sub` for the other provider classes. The server uses the account whose [`idp`](users.md#directory-binding) is the provider named in `idp` and whose `idp_user_id` is that user ID, compared case-sensitively. Where no account is bound to that provider with that user ID and the server has only that one OpenID Connect provider ([`GET /auth/oidc`](#oidc-providers) lists no other), it uses the one `oidc` account whose `idp_user_id` is that user ID, in the same letter case, and whose `idp` is empty, such as an account created in the Server Manager's user dialog, which sets the account's User ID but not its provider. The sign-in does not set the account's `idp`, and two such accounts with the same user ID are both refused. The account must also be allowed to sign in with `oidc`. Administrators bind an account with [`POST /admin/users`](users.md#create-user-admin) or [`PATCH /admin/users/{id}`](users.md#update-user-admin), or with the provider's user import in the Server Manager. Where the server has several OpenID Connect providers, an account with an empty `idp` signs in once such an import or a `PATCH` has set its `idp`.

##### A token signs in once

With `oidc` and `azure`, a token signs in once: once a sign-in has passed its second factor (or needs none), the server remembers its token until the token expires, and answers a sign-in with the same token again with `401` and "Logon failure: unknown user name or bad password." (localized), which counts towards the IP lockout (`429`). A sign-in answered `459` or `460` has not completed: send the same token again with `tfacode` or `tfatoken`. Get a new token from the identity provider for every other sign-in, for example when the session has ended. The server log and the audit record of the refused sign-in name the reason.

### Request Examples

=== "curl"

    ```bash
    # Standard login (auth can be omitted -- defaults to "standard")
    curl -k -X POST "https://your-server:8714/v2.0/auth/login" \
      -H "Content-Type: application/json" \
      -d '{"user":"admin","pass":"my_password"}'

    # Standard login with 2FA code
    curl -k -X POST "https://your-server:8714/v2.0/auth/login" \
      -H "Content-Type: application/json" \
      -d '{"user":"admin","pass":"my_password","tfacode":"123456"}'

    # 2FA code, and trust this device (Server 20.0.0 and later)
    curl -k -X POST "https://your-server:8714/v2.0/auth/login" \
      -H "Content-Type: application/json" \
      -d '{"user":"admin","pass":"my_password","tfacode":"123456","trust_device":true}'

    # Trusted device: the stored tfatoken instead of a code (the password is still required)
    curl -k -X POST "https://your-server:8714/v2.0/auth/login" \
      -H "Content-Type: application/json" \
      -d '{"user":"admin","pass":"my_password","tfatoken":"V2u_NKF0FJFp1KQayE24Z36Up-CncbSVg65JiReTBkU"}'

    # SSPI (Windows domain) login
    curl -k -X POST "https://your-server:8714/v2.0/auth/login" \
      -H "Content-Type: application/json" \
      -d '{"auth":"sspi","user":"DOMAIN\\jsmith","pass":"my_password"}'

    # Negotiate (Windows SSO / gMSA) login -- no password needed
    curl -k -X POST "https://your-server:8714/v2.0/auth/login" \
      -H "Content-Type: application/json" \
      -d '{"auth":"negotiate"}' \
      --negotiate -u :

    # OIDC login
    curl -k -X POST "https://your-server:8714/v2.0/auth/login" \
      -H "Content-Type: application/json" \
      -d '{"auth":"oidc","idp":"EF0826B6-45D0-41AF-8C92-9D3E5F8DFAD2","id_token":"eyJhbGciOi..."}'
    ```

=== "PowerShell"

    ```powershell
    # Standard login (auth can be omitted -- defaults to "standard")
    $body = @{
        user = "admin"
        pass = "my_password"
    } | ConvertTo-Json

    $response = Invoke-RestMethod `
      -Uri "https://your-server:8714/v2.0/auth/login" `
      -Method POST `
      -Body $body `
      -ContentType "application/json"

    $token = $response.access_token

    # Standard login with 2FA code
    $body = @{
        user    = "admin"
        pass    = "my_password"
        tfacode = "123456"
    } | ConvertTo-Json

    $response = Invoke-RestMethod `
      -Uri "https://your-server:8714/v2.0/auth/login" `
      -Method POST `
      -Body $body `
      -ContentType "application/json"

    # 2FA code, and trust this device (Server 20.0.0 and later)
    $body = @{
        user         = "admin"
        pass         = "my_password"
        tfacode      = "123456"
        trust_device = $true
    } | ConvertTo-Json

    $response = Invoke-RestMethod `
      -Uri "https://your-server:8714/v2.0/auth/login" `
      -Method POST `
      -Body $body `
      -ContentType "application/json"

    # Absent when the server did not trust the device; store it like a password
    $tfaToken = $response.tfatoken

    # Trusted device: the stored tfatoken instead of a code (the password is still required)
    $body = @{
        user     = "admin"
        pass     = "my_password"
        tfatoken = $tfaToken
    } | ConvertTo-Json

    $response = Invoke-RestMethod `
      -Uri "https://your-server:8714/v2.0/auth/login" `
      -Method POST `
      -Body $body `
      -ContentType "application/json"

    # SSPI (Windows domain) login
    $body = @{
        auth = "sspi"
        user = "DOMAIN\jsmith"
        pass = "my_password"
    } | ConvertTo-Json

    $response = Invoke-RestMethod `
      -Uri "https://your-server:8714/v2.0/auth/login" `
      -Method POST `
      -Body $body `
      -ContentType "application/json"

    # Negotiate (Windows SSO / gMSA) login -- no password needed
    # -UseDefaultCredentials sends the process identity's Kerberos ticket
    $response = Invoke-RestMethod `
      -Uri "https://your-server:8714/v2.0/auth/login" `
      -Method POST `
      -Body '{"auth":"negotiate"}' `
      -ContentType "application/json" `
      -UseDefaultCredentials

    $token = $response.access_token

    # Negotiate login with admin scope (e.g., for a gMSA with admin privileges)
    $response = Invoke-RestMethod `
      -Uri "https://your-server:8714/v2.0/auth/login" `
      -Method POST `
      -Body '{"auth":"negotiate","scope":"admin"}' `
      -ContentType "application/json" `
      -UseDefaultCredentials

    # OIDC login
    $body = @{
        auth     = "oidc"
        idp      = "okta-org-id"
        id_token = "eyJhbGciOi..."
    } | ConvertTo-Json

    $response = Invoke-RestMethod `
      -Uri "https://your-server:8714/v2.0/auth/login" `
      -Method POST `
      -Body $body `
      -ContentType "application/json"
    ```

=== "Python"

    ```python
    import requests

    # Standard login (auth can be omitted -- defaults to "standard")
    response = requests.post(
        "https://your-server:8714/v2.0/auth/login",
        json={"user": "admin", "pass": "my_password"},
        verify=False,
    )
    token = response.json()["access_token"]

    # Standard login with 2FA code
    response = requests.post(
        "https://your-server:8714/v2.0/auth/login",
        json={"user": "admin", "pass": "my_password", "tfacode": "123456"},
        verify=False,
    )

    # 2FA code, and trust this device (Server 20.0.0 and later)
    response = requests.post(
        "https://your-server:8714/v2.0/auth/login",
        json={"user": "admin", "pass": "my_password", "tfacode": "123456", "trust_device": True},
        verify=False,
    )
    tfa_token = response.json().get("tfatoken")  # None when the device was not trusted

    # Trusted device: the stored tfatoken instead of a code (the password is still required)
    response = requests.post(
        "https://your-server:8714/v2.0/auth/login",
        json={"user": "admin", "pass": "my_password", "tfatoken": tfa_token},
        verify=False,
    )
    if response.status_code in (459, 460):
        tfa_token = None  # not accepted: discard it and ask for the code

    # SSPI (Windows domain) login
    response = requests.post(
        "https://your-server:8714/v2.0/auth/login",
        json={"auth": "sspi", "user": "DOMAIN\\jsmith", "pass": "my_password"},
        verify=False,
    )

    # Negotiate (Windows SSO / gMSA) login -- requires requests-negotiate-sspi
    from requests_negotiate_sspi import HttpNegotiateAuth

    response = requests.post(
        "https://your-server:8714/v2.0/auth/login",
        json={"auth": "negotiate"},
        auth=HttpNegotiateAuth(),
        verify=False,
    )
    token = response.json()["access_token"]

    # OIDC login
    response = requests.post(
        "https://your-server:8714/v2.0/auth/login",
        json={"auth": "oidc", "idp": "EF0826B6-45D0-41AF-8C92-9D3E5F8DFAD2", "id_token": "eyJhbGciOi..."},
        verify=False,
    )
    ```

### Success Response

**Status:** `200 OK`

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

When the request carried `"trust_device": true` and made the device trusted (Server 20.0.0 and later; see [Trusted Devices](#trusted-devices)):

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "tfatoken": "V2u_NKF0FJFp1KQayE24Z36Up-CncbSVg65JiReTBkU",
  "tfatoken_expires_at": "2026-10-18T09:12:00.000Z"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `access_token` | string | Bearer token for authenticating subsequent requests. Use it via the `Authorization: Bearer <token>` header. |
| `tfatoken` | string | Only when this request made the device trusted. Send it as `tfatoken` on later logins instead of `tfacode`. Opaque, not a JWT, and never a Bearer credential. Returned only this once. |
| `tfatoken_expires_at` | string (UTC, ISO 8601) | Present with `tfatoken`: when the server stops accepting the token under the trusted-device period in force at issue. Advisory: the server can stop accepting it earlier, and accepts it for longer if the period is raised. |
| `id` | string | *Server 20.0.0 and later.* Only where the sign-in declared `client.protocol`: the account's id as the server holds it, letter case included; `GET /me` answers the same text. See [Client Protocol](#client-protocol). |
| `client_protocol` | integer | *Server 20.0.0 and later.* Only where the sign-in declared `client.protocol`: the protocol the server admitted for the session's [client channel](channel.md). |
| `policy` | object | *Server 20.0.0 and later.* Only with the client scope: the [client policy bundle](client-policy.md) of the signed-in user for the session the login opened, after the members above. Absent from an admin-scope login; such a session reads its account's bundle with [`GET /me/policy`](client-policy.md#get-own-policy-bundle). Also absent where the server cannot issue the bundle at that moment (a mirror server before its primary server's configuration and policies have arrived is one such case); the sign-in still succeeds, and `GET /me/policy` answers `500` for as long as the server cannot issue it. See [In the Sign-In Answer](client-policy.md#in-the-sign-in-answer). |

!!! info "Simplified Response"
    Unlike v1.0, the login response has no `client_id` -- the Bearer token alone identifies the session. Besides `access_token` it carries the trusted-device fields above, only when the login asked for them with `trust_device`, `id` and `client_protocol` only when it declared `client.protocol`, and with the client scope the user's `policy`. Ignore members you do not know.

With `auth: "negotiate"` (*Server 20.0.0 and later*), the `200` can also carry the header `WWW-Authenticate: Negotiate <token>` with the server's final SPNEGO token, for clients that authenticate the server; see [`negotiate`](#negotiate). The body is the same as with every other method.

### Token Lifetime

Access tokens expire after a period of inactivity; the timer resets on every authenticated API call -- from Server 20.0.0 the timer of the session that makes the call (see [Sessions](#sessions)). From Server 20.0.0 the period is the server's **Disconnect after inactivity** policy (`session.idle_timeout`) as it applies to the user, the same period that ends the user's desktop connections: 60 minutes by default, set in the Server Manager under *Policies* for the server, a group or the user, from 10 minutes to 10000 minutes or *No limit*, with which a session ends after 600000 seconds (about 7 days) without a request. The period is read on every request, so a shorter one applies to an open session from its next request. Servers before 20.0.0 end a session after **10 minutes of inactivity**. Session tokens suit interactive use and short-lived scripts.

For **automation and service accounts** (e.g., scheduled tasks, CI/CD pipelines, monitoring scripts), a Super Administrator can generate **long-lived tokens** in the Password Depot Server Manager for any user account, in client or admin scope, with an expiry date 1 to 730 days ahead (180 by default). Long-lived tokens do not expire on inactivity. They stay valid until their expiry -- 00:00 on the expiry date chosen, or the earlier time to which the server's API token policies cut it --, or until they are revoked or deleted in the Server Manager or the API token policies end them (below). An admin-scope token needs an account with a server role, and a Super Administrator's token must be admin scope.

**API token policies.** *Server 20.0.0 and later.* The server's API token policies, set in the Server Manager under *Policies* for the server, a group or the user, govern the long-lived tokens of an account, administrators' tokens included. The values that apply are those of the account the token belongs to, never those of the administrator who created it. Not set, as they are by default, they change nothing.

| Policy | Effect |
|--------|--------|
| **Allow API tokens** (`auth.api_tokens.allowed`) | Off: every long-lived token of the account is refused, and no new one can be created for it. |
| **API tokens: maximum lifetime** (`auth.api_tokens.max_lifetime`) | 1 to 730 days. A token is refused once this time has passed since it was created, and a new token's expiry is cut to its creation time plus this time. |

Both are checked on every request made with a long-lived token, `POST /auth/logout` included, against the values that apply to the account at that moment: switching tokens off ends every existing token of the account, and lowering the maximum lifetime ends the tokens older than it. A token the policies end receives `401` with `error.code` `401` and "Access token is invalid or expired.", as a revoked token does. It is not revoked: it is accepted again once the policies allow it, until its own expiry. The check comes after the token's signature, the account's status, the client platform, the token's expiry and whether it is still registered and not revoked, and before the **Allowed network addresses** policy; a refused request is not recorded as the token's last use and does not count towards the IP lockout (`429`). The server log and the audit record name the policy setting and the scope.

**Mirror servers.** *Server 20.0.0 and later.* A long-lived token works on the server whose Server Manager created it, the primary server. A [mirror server](mirror.md#tokens-on-a-mirror-server) creates none and answers a token of its primary server `401` with "This server is a mirror of *address*. Sign in here again; API tokens work on the primary server only."; after a mirror has [taken over](mirror.md#after-a-mirror-has-taken-over) as the primary server, the tokens of the former primary server are answered `401` with "Access token is invalid or expired.", and new ones are created in the Server Manager of the new primary server.

**A reason for reads and deletes.** *Server 20.0.0 and later.* Where a database asks for the user's reason before a value is shown or before anything is deleted, a request made with a long-lived token needs one too: a script that reads an entry -- for example a pipeline that retrieves a secret -- or deletes sends the reason in `X-PD-Reason`, or it is answered `403` with `error.word` `reason required`. A script has nobody to ask, so give it a reason that names what it works for, such as the job or the ticket; the reason is recorded in the audit trail with the token's account. See [A Reason for Reading or Deleting](entries.md#users-reason).

When a token is created in the Server Manager, the server refuses it where **Allow API tokens** is off for the account, and cuts its expiry to the maximum lifetime that applies; the Server Manager then says which expiry the token got. An expiry that is not in the future is refused. Where no maximum lifetime applies, the expiry is at most 730 days after the creation. The token's `exp` claim is always the expiry the server stored.

The server also refuses to create a token whose scope does not fit the roles of the account it belongs to: the admin scope for an account without a server role, and the client scope for a Super Administrator. The Server Manager offers only the scope that fits. A token whose scope no longer fits, for example after the account's last server role was removed, is listed there as *Not usable* and can be revoked or deleted. Every request made with such a token is refused -- `403` for an admin-scope token of an account without a server role, `401` for a client-scope token of a Super Administrator -- and is not recorded as the token's last use.

!!! tip "When to Use Long-Lived Tokens"
    - Scheduled tasks and cron jobs that need unattended access
    - CI/CD pipelines that retrieve secrets during deployment
    - Monitoring scripts that periodically check database health
    - Any scenario where re-authenticating after each idle period is impractical

    Long-lived tokens are managed exclusively in the **Password Depot Server Manager** -- in the user's properties dialog under the **API Tokens** tab. Each token has a descriptive name, scope, expiry date, and last-used timestamp. Contact your server administrator to generate one.

!!! warning "Security Considerations"
    Long-lived tokens should be treated as sensitive credentials:

    - Store them in a secure location (e.g., Windows Credential Manager, Azure Key Vault, HashiCorp Vault)
    - Never embed them in source code or commit them to version control
    - Use the minimum required scope (`"client"` unless admin access is needed)
    - Revoke tokens immediately when they are no longer needed

A `tfatoken` is not an access token. It authenticates no API request and has no inactivity timeout; it stands in for the two-factor code at `/auth/login` for the trusted-device period that applies to the user. See [Trusted Devices](#trusted-devices).

### Sessions

*Server 20.0.0 and later.* Each completed sign-in -- `POST /auth/login` with every `auth` method, and `POST /auth/webauthn/complete` -- starts a REST session of its own, and the account's other REST sessions stay valid: one account can be signed in on a second device, in the Web Client beside an app, and in `admin` scope beside `client` scope.

- **Its own inactivity period.** Each session ends after the inactivity period described under [Token Lifetime](#token-lifetime), counted from that session's own last request.
- **Logout.** [`POST /auth/logout`](#logout) ends the calling session alone.
- **At most 32 at once.** An account holds at most 32 REST sessions, `client` and `admin` scope together. A sign-in beyond the limit ends the account's session that has gone unused the longest.
- **What ends every session of the account.** Disabling the account (a super-administrator's excepted), a change of its password other than with [`POST /me/password`](users.md#change-own-password), a change or removal of its [directory binding](users.md#directory-binding), repeated wrong passwords or codes on the [key-store endpoints](key-stores.md#wrong-passwords-and-codes), a disconnect of the user in the Server Manager, a sign-in of the account over the classic protocol (for example the Windows client) where the server's **Second sign-in of the same user** policy ends the other session (a Server Manager sign-in excepted), and a restart of the server. `POST /me/password` ends the account's other REST sessions and keeps the calling one; made with a long-lived API token, it ends all of them.
- **A second sign-in.** On a REST sign-in, the server's **Second sign-in of the same user** policy weighs the account's sessions over the classic protocol (for example the Windows client) alone; it neither ends nor counts the account's other REST sessions. A sign-in over the classic protocol ends every REST session of the account where the policy ends the other session (the default); a passkey sign-in over the classic protocol does so only where a value set for a group or the user ends the other session, as on the REST passkey sign-in. Where the policy refuses a second session, a REST session never refuses a sign-in over the classic protocol. A Server Manager sign-in ends no REST session. See [Error Responses](#error-responses).

A session token whose session has ended answers `401` with `error.code` `401` and "Access token is invalid or expired.". The token names its session in the claim `sid` (see [Token Structure](#token-structure)). Long-lived API tokens belong to no session: a logout, the limit and a restart do not affect them.

### Address Restrictions

*Server 20.0.0 and later.* The server's **Allowed network addresses** policy (`auth.network.allowed`), set in the Server Manager under *Policies* for the server, a group or the user, decides from which addresses an account may use the API: single IPv4 and IPv6 addresses, prefixes such as `10.0.0.0/8` or `2001:db8::/32`, and ranges such as `192.168.1.10-192.168.1.50`. Not set, it restricts nothing; an empty list allows no address. It is checked when a token is issued -- by `POST /auth/login` with every `auth` method and by `POST /auth/webauthn/complete` -- and again on every request that carries a bearer token, long-lived API tokens included, and it has no exception for the server computer.

An account's own IP restriction, one address or an address range set for the account in the Server Manager of an earlier server version, is the user's own value of this policy: the server converts it at its first start after the upgrade, to that address or range together with `127.0.0.1` and `::1`, and from then on it is checked like every other value of the policy. It is changed on the user's *Policies* tab, and through `PATCH /admin/users/{id}/policy`.

The policy compares the connection's peer address, never a header such as `X-Forwarded-For`: behind a reverse proxy it is the proxy's address. An IPv4 client reported as `::ffff:a.b.c.d` is matched as `a.b.c.d`.

A refused sign-in gets the answer the same request gets for an account the server does not know: `401` with `error.code` `401` and "Logon failure: unknown user name or bad password." for `standard` and `sspi`, "The server cannot find the user account specified." for `azure` and `oidc`, "Windows authentication succeeded but no matching Password Depot user found for "..."." for `negotiate`, and "Authentication failed." on the passkey sign-in (all localized). It counts towards the IP lockout (`429`), never against the account. A value of the policy enforced at server scope, which no group or user value can widen, is checked before the account is looked up: with `standard`, `sspi`, `azure`, `oidc` and on the passkey sign-in before the user name, password, token or passkey is looked at -- on `POST /auth/webauthn/begin` too --, so every user name gets the same answer; with `auth: "negotiate"` once the Windows handshake has completed, answered as for a Windows account that matches no Password Depot user. Every other refusal comes once the account is known: with `standard` and `sspi` before the password is checked, so a right and a wrong password get the same answer; with `azure`, `oidc` and `negotiate` once the token or the Windows sign-in was accepted; on the passkey sign-in once the assertion was verified. The policy is checked before the **Allowed client platforms** policy that applies to the account (`403`), before the `admin` scope check of the passkey sign-in, and before the server's **Second sign-in of the same user** policy, so a sign-in refused for its address ends none of the account's other sessions. A refused request answers `401` with `error.code` `401` and "Access token is invalid or expired.". It is decided once the token is known to be valid and before the request counts as activity, so it does not extend the session; it does not count towards the IP lockout and does not revoke the token, which is accepted again from an allowed address while its session lasts. `POST /auth/logout` with a session token is not checked: it only ends the session. The server log names the reason -- the policy setting, its scope and the address --, and so does the audit record of a refused request and of a refused sign-in, with every `auth` method and with a passkey, also where a value enforced at server scope refuses it.

### Password Change Required

While an account must change its password -- an administrator has set **User must change password at next logon** for it (`must_change_pass`), or its password is older than the server's **Account password: maximum age** policy (see [Expired Passwords](#expired-passwords)) --, a password sign-in (`auth: "standard"`) of the account in `client` scope succeeds and issues a session token as usual, and the session may then only change the password: it reads [`GET /me`](users.md#user-profile), which answers `must_change_pass: true`, and [`GET /me/policy`](client-policy.md#get-own-policy-bundle), changes the password with [`POST /me/password`](users.md#change-own-password) and signs out with [`POST /auth/logout`](#logout). Every other request of the session -- the databases, their folders, entries, icons, categories and recycle bin, search, the users, groups and secrets of the `client` scope, `PATCH /me` and `/me/passkeys` -- answers `403` with `error.code` `403` and "Your password must be changed before you can go on. Change your password, then try again."; the session stays valid. The [client channel](channel.md) routes answer such a session `403` with `error.code` `403`, the word `not permitted` and the same text, also where its sign-in declared no protocol; the databases it opened there stay open. Once `POST /me/password` has changed the password, the flag is cleared, the password's age counts from the change, and the same session goes on.

This holds from the next request on, also for a session that signed in before the flag was set or the password expired. It does not hold for a session opened with another `auth` method or with a passkey, for a long-lived API token, for the `admin` scope, or for an account that may not change its password itself (`cannot_change_pass`, a super-administrator, or one whose policies do not allow a password sign-in). A [mirror server](mirror.md#what-a-mirror-server-serves) takes no password change, so there such a session is answered `403` on these routes as well; change the password on the primary server. After a sign-in with `auth: "standard"`, read `GET /me` and offer the password change when `must_change_pass` is `true`. A session that receives `403` with `error.code` `403` on a route that served it before reads `GET /me` again and offers the password change when `must_change_pass` is `true`.

### Expired Passwords

*Server 20.0.0 and later.* A password older than the server's **Account password: maximum age** policy (`account.password.max_age`) that applies to the account does not refuse the sign-in: `POST /auth/login` answers as before, and the session is held to the password change as described in [Password Change Required](#password-change-required). `GET /me` answers `must_change_pass: true` for the account until its password is changed with [`POST /me/password`](users.md#change-own-password), in a session that a password sign-in (`auth: "standard"`) opened, for an account that may change its password itself; the session token's `amr` claim marks such a session (see [Token Structure](#token-structure)). The sign-in's audit record notes the expiry. See [Password Rules](users.md#password-rules).

### Token Structure

The access token is a standard [JWT](https://datatracker.ietf.org/doc/html/rfc7519) signed with HMAC-SHA256. Clients normally treat it as an opaque Bearer credential, but the claims are documented here for debugging, log aggregation, and audit purposes. The server signs the token with a per-instance secret that is not exposed to clients. This section describes `access_token` only: a `tfatoken` is an opaque random string, not a JWT, and carries no claims.

**Claims emitted by both token types:**

| Claim | Name | Type | Description |
|-------|------|------|-------------|
| `iss` | Issuer | string | Server title (set in Server Manager) |
| `sub` | Subject | string | User ID (UUID). Primary identifier for the token's owner |
| `aud` | Audience | string | `https://<server-host>:<rest-port>/` |
| `iat` | Issued At | int (Unix time) | When the token was created |
| `exp` | Expiration | int (Unix time) | For long-lived tokens, the fixed expiry stored at creation: the one chosen, or the earlier one to which the API token policies cut it (see [Token Lifetime](#token-lifetime)). For session tokens, the login time plus the inactivity period that applied to the user at login (from Server 20.0.0; 600000 seconds ahead where the period has no limit): the server accepts a session token after this time for as long as the session stays active within its period, so it does not tell when the session ends |
| `admin` | -- | boolean | `true` if the token carries admin scope, `false` otherwise. This is what distinguishes an admin session from a client session -- the `scope` field in the login body is only used at token-creation time |
| `refresh` | -- | boolean | `true` for session tokens (eligible for inactivity-based extension), `false` for long-lived tokens |

**Claim only on long-lived API tokens:**

| Claim | Name | Type | Description |
|-------|------|------|-------------|
| `jti` | JWT ID | string | UUID of the `ApiToken` record in the server store. Used server-side for revocation: presenting a token whose `jti` no longer matches an active record returns `401`, and so does a token that the server's API token policies end (see [Token Lifetime](#token-lifetime)). Session tokens do **not** carry `jti` -- the server uses the presence of this claim to decide which token type it is looking at (e.g., when deciding the logout behavior) |

**Claim only on session tokens:**

| Claim | Name | Type | Description |
|-------|------|------|-------------|
| `client_platform` | -- | string | *Server 20.0.0 and later.* The client platform established at login: `web`, `android`, `ios`, `macos`, `linux`, `windows` or `windows-corp`. Requests made with the token are checked against the server's **Allowed client platforms** policy for that platform; see [Platform Policy and Sessions](#platform-policy-and-sessions). Long-lived API tokens do not carry it |
| `amr` | Authentication Methods References | array of strings | *Server 20.0.0 and later.* `["pwd"]` on a token that a sign-in with `auth: "standard"` issued; absent after every other sign-in method. The server reads it to decide whether `GET /me` reports an expired password and whether the session is held to a password change; see [Expired Passwords](#expired-passwords) and [Password Change Required](#password-change-required). Long-lived API tokens do not carry it |
| `client_version` | -- | string | *Server 20.0.0 and later.* The client version the sign-in declared, in `X-PD-Client` or the login body, as it was sent; absent where the sign-in declared none. Every request made with the token is checked against the server's **Minimum client version** policy with this version; see [Minimum Client Version](#minimum-client-version). Long-lived API tokens do not carry it |
| `client_declared` | -- | boolean | *Server 20.0.0 and later.* `true` where the sign-in named its platform, in `X-PD-Client` or the `client` object of the login or WebAuthn-begin body, so that `client_platform` is the client's own declaration; absent where it named none and `client_platform` is the `web` the server gave it. The server reads it for `session.declared` of the [client policy bundle](client-policy.md#session). Long-lived API tokens do not carry it |
| `sid` | Session ID | string | *Server 20.0.0 and later.* An opaque value that names the REST session the sign-in started. The token is accepted only while that session lasts; see [Sessions](#sessions). Long-lived API tokens do not carry it |
| `client_protocol` | -- | integer | *Server 20.0.0 and later.* The protocol the sign-in declared in `client.protocol` and the server admitted; absent where it declared none, and then every [client channel](channel.md) route answers a client-scope session `403` with `error.code` `4039`. See [Client Protocol](#client-protocol). Long-lived API tokens do not carry it |

**Telling the two token types apart on the client side:**

- A token **without** `jti` is a session token. `/auth/logout` returns `204 No Content`.
- A token **with** `jti` is a long-lived API token. `/auth/logout` returns `200 OK` with `{"revoked": false, "token_type": "api_token", ...}` and the token remains valid. See the [Logout](#logout) section.

!!! warning "Don't rely on JWT internals for security decisions"
    These claims are for informational/debugging use only. Never parse the token on the client to decide whether to call an admin endpoint -- the server is the sole authority on scope. The presence of `"admin": true` in a JWT does not grant admin access if the user's roles have since been revoked; the server re-checks every request.

### Error Responses

**400 -- Invalid client identity**

Malformed or conflicting [client identity](#client-identity-and-supported-clients) returns `400`. A new-session token and request header must also name the same platform.

**400 -- Request body not JSON**

A body that cannot be read as a JSON object, a body sent as a form (`application/x-www-form-urlencoded`) included, receives `400` with `error.code` `400` and the message "Malformed JSON request body.". Send the body as `application/json`. This `400` does not count towards the IP lockout (`429`). A request without a body is not refused this way: it is how a [`negotiate`](#negotiate) sign-in is retried.

**403 -- Client platform disabled**

An Android client that the server's **Allowed client platforms** policy does not allow receives `403` with `error.code: 4036` and the message `The Android client is disabled on this server.`, or `The Android client is not allowed for your account. Please contact your administrator.` where the value set for the user or for one of the user's groups leaves it out. Other platforms it does not allow receive `error.code: 403` with the same messages for their platform. This check also applies after login, on authenticated requests; see [Platform Policy and Sessions](#platform-policy-and-sessions).

**403 -- Client version below the minimum** *(`error.code` `4037`)*

A client whose declared version is below the server's **Minimum client version** policy, or that declares no version where a minimum applies, receives `403` with `error.code: 4037` and a message naming the version required, at login and on later requests of its session. The `web` platform is never refused. See [Minimum Client Version](#minimum-client-version).

**400 and 403 -- Client protocol refused** *(`error.code` `400`, `4039`)*

*Server 20.0.0 and later.* A `client.protocol` that is not a JSON integer from 1 to 65535, or one given twice, receives `400` with the word `malformed`; a number this server does not speak receives `403` with `error.code: 4039`, the word `protocol not supported` and `error.protocol` with `min` and `max`. Neither counts towards the IP lockout (`429`). See [Client Protocol](#client-protocol).

**403 -- Built-in administrator password to be replaced** *(`error.code` `4038`)*

*Server 20.0.0 and later.* A password of the built-in administrator set with the server's key tool (`pd_keys` -- when it creates or upgrades the server's key stores, and `pd_keys password`) is not checked against the server's account password policies when it is set; a password set in the Server Manager is. The server checks a password set with the key tool against **Account password: character groups**, **Account password: minimum character groups** and **Account password: minimum length** (see [Password Rules](users.md#password-rules)) at the account's next password sign-in. A `standard` sign-in with the right password that does not meet them receives `403` with `error.code: 4038` and a message that names the Server Manager and `pd_keys password`; no token is issued and no second factor is asked. It does not count towards the IP lockout (`429`) or against the account. The server log and the audit record name the policies not met. A password that meets them is accepted and not checked again. Show the message; do not retry and do not report it as incorrect credentials.

**403 -- Password change required**

A request of a `client`-scope session that a password sign-in opened, while the account must change its password (the administrator's flag or an expired password), receives `403` with `error.code: 403` and "Your password must be changed before you can go on. Change your password, then try again.", on every other route of the `client` scope than `GET /me`, `GET /me/policy`, `POST /me/password`, the sign-in and the logout; the client channel's routes answer it with the word `not permitted` as well. The session stays valid. Change the password with `POST /me/password`; see [Password Change Required](#password-change-required).

**403 -- Admin scope refused**

*Server 20.0.0 and later.* A sign-in with `"scope": "admin"` by an account that holds no server role receives `403` with `error.code: 403`, with every `auth` method and on the passkey sign-in. It comes once the credential is accepted and before a second factor is asked; no token is issued, and it counts towards the IP lockout (`429`) as a failed sign-in. See [Client vs Admin Scope](#client-vs-admin-scope).

**403 -- Admin sign-in without a post-quantum key exchange**

*Server 20.0.0 and later.* A sign-in with `"scope": "admin"` -- every `auth` method and both passkey steps -- over a connection whose key exchange is not a post-quantum hybrid group (such as X25519MLKEM768), from any address other than a loopback address of the server computer, receives `403` with `error.code: 403` and "This connection is not protected against future quantum computers, so the server does not accept an administrator's sign-in, a recovery code or the super administrator password over it. Connect with a client that supports post-quantum TLS (X25519MLKEM768), without a TLS-inspecting proxy, or connect to localhost on the server computer itself." It comes before any credential is examined, the same for every account, and does not count towards the IP lockout (`429`). The built-in administrator's sign-in with the `client` scope, or with no scope, receives the same `403` and message under the same condition -- with every `auth` method and on the passkey sign-in -- once the credential is accepted and before a second factor is asked: no token is issued, no e-mail code is sent, it does not count towards the IP lockout, and it is recorded in the audit trail. A wrong password is answered as any wrong password. Sign-ins of other accounts with the `client` scope are not affected. See [TLS](overview.md#tls).

**403 -- Sign-in refused by a mirror server, or by a server that hands over**

*Server 20.0.0 and later.* A [mirror server](mirror.md#signing-in-on-a-mirror-server) refuses a sign-in -- `POST /auth/login` with every `auth` method and both passkey steps -- with `403` and `error.code: 403`, before any credential is examined and without counting it towards the IP lockout, where it is no longer a mirror of its primary server ("This server is no longer a mirror of its primary server. Sign in on the primary server.") or where none of its databases has been brought up to date from the primary server for longer than its administrator allows ("This mirror has not been brought up to date from its primary server for more than *n* hours. Sign in on the primary server.", with "for more than an hour" where *n* is 1). A server that is handing over to its mirror, has been replaced by another primary server, or is a mirror leaving its primary server answers every request with `403` and a message that says so, the sign-in included (see [Mirror Servers](mirror.md)). Show the message and do not retry: sign in on the server it names, or on the primary server.

**401 -- Unauthorized**

```json
{
  "error": {
    "code": 401,
    "message": "Logon failure: unknown user name or bad password."
  }
}
```

Returned when credentials are invalid (`error.code` `401`), and for the refusals below that the server answers in the same way. A sign-in with a method the account may not use -- one the server's **Allowed sign-in methods** policy does not allow for it, and so not among its [`auth_modes`](users.md#auth_modes-values) -- receives the answer the same request gets for an account the server does not know: this one for `standard` and `sspi`, `401` "The server cannot find the user account specified." for `azure` and `oidc`. A method the server does not allow at all -- left out of the **Allowed sign-in methods** value enforced at server scope (earlier servers: switched off in the server options) -- is answered `401` "This method of authentication is not supported..." for every user name, before the user name, token or identity provider is looked at; on Server 20.0.0 and later with `error.code` `4017` (see below). The server log names the actual reason, and so does the audit record of the refused sign-in.

*Server 20.0.0 and later.* A disabled account receives the answer the same request gets for an account the server does not know, with every `auth` method and whatever the password: this one for `standard` and `sspi`, "The server cannot find the user account specified." for `azure` and `oidc`, "Windows authentication succeeded but no matching Password Depot user found for "..."." for `negotiate`, and "Authentication failed." on the passkey sign-in (all localized). The same answer goes to a `standard` or `sspi` sign-in to a super-administrator account, even with the right password, from an address blocked for an hour after sign-ins to the built-in administrator account from it failed as often as the server's lock-out policy (`auth.lockout.threshold`) allows, and to an `sspi` sign-in whose password Windows refuses. These refusals count towards the IP lockout (`429`), never against the account. With `standard`, `sspi`, `azure` and `oidc` a disabled super-administrator account is refused only where the lock-out policy sets a number of failed sign-ins for it, and the built-in administrator account never. The failed sign-in at which the lock-out policy disables an account, or blocks such an address, is answered as every other failed one: this `401` after a wrong password, `460` after a wrong two-factor code. None of them has a sub-code of its own. The server log and the administrators' alert name the reason, and so does the audit record of a refused sign-in, with every `auth` method and with a passkey.

*Server 20.0.0 and later.* A sign-in of an account that has a session over the classic protocol (for example the Windows client) is answered `401` with `error.code` `4015` where the server's **Second sign-in of the same user** policy (`session.concurrent`) refuses a second session, with every `auth` method and on the passkey sign-in; with `auth: "negotiate"` and on the passkey sign-in only where a value set for a group or the user refuses it. See **Signed in elsewhere** below.

*Server 20.0.0 and later.* A sign-in from an address the account may not use -- one the server's **Allowed network addresses** policy does not allow for it, the account's converted IP restriction included -- receives the answer the same request gets for an account the server does not know, as a method the account may not use does (this one for `standard` and `sspi`). It counts towards the IP lockout (`429`). See [Address Restrictions](#address-restrictions).

*Server 20.0.0 and later.* When a second factor is required for the account and the server's **Allowed second-factor methods** policy allows none of its methods, the login answers `401` with `error.code` `401` and the message "A second factor is required, but no method is allowed for this account. Contact your administrator." It comes only after the password or identity token was accepted (and, in `admin` scope, after the Server Manager access check), and a `tfatoken` does not stand in for it. An administrator must change the policy. The answer has no sub-code of its own: a client treats it as any plain `401` and shows `error.message`. See [Which Second Factor Is Asked](#which-second-factor-is-asked).

---

**401 -- Verification e-mail cannot be sent** *(`error.code` `4012`)*

```json
{
  "error": {
    "code": 4012,
    "message": "Failed to send the authentication email. Please contact your administrator."
  }
}
```

Returned when the user's effective two-factor mode is `email` and the server cannot send e-mail: no SMTP server is configured, or the server's e-mail sender has stopped after repeated connection failures (it resumes only when the Password Depot Server service is restarted). While this lasts, a login that already carries `tfacode` is refused the same way. A login with a `tfatoken` the server accepts is not affected: the [trusted device](#trusted-devices) stands in for the e-mailed code. The HTTP status stays `401` and no token is issued. An administrator must fix this: do not report it as a wrong password and do not retry automatically. It is only reported after the password or identity token was accepted, it does not count towards the IP lockout (`429`), and it is still logged and alerted as a failed login.

An SMTP server that accepts the connection but refuses the message (for example, rejected SMTP credentials) is not detected at login: the client receives `460` and no e-mail arrives.

*Changed in Server 20.0.0.* Earlier servers returned `error.code` `401`, and with no SMTP server configured they answered `460` although no e-mail could be sent.

---

**401 -- No e-mail address for two-factor authentication** *(`error.code` `4013`)*

```json
{
  "error": {
    "code": 4013,
    "message": "User email is not defined. Please contact your Password Depot Server administrator."
  }
}
```

Returned when the user's effective two-factor mode is `email` but the account has no e-mail address. An administrator must set `email` on the user or change its `two_factor_mode` (see [Users](users.md#two_factor_mode-values)). It is only reported after the password or identity token was accepted, it does not count towards the IP lockout (`429`), and it is still logged and alerted as a failed login. When the server also cannot send e-mail, `4012` is reported instead. A login with a `tfatoken` the server accepts is not affected.

*Changed in Server 20.0.0.* Earlier servers returned `error.code` `401`.

---

**401 -- Signed in elsewhere** *(`error.code` `4015`)*

```json
{
  "error": {
    "code": 4015,
    "message": "Already logged in (from IP 192.0.2.10)."
  }
}
```

*Server 20.0.0 and later.* Returned when the account has a session over the classic protocol (for example the Windows client) and the server's **Second sign-in of the same user** policy (`session.concurrent`) refuses a second session, or when the account has a Server Manager session, with the message "You are already logged in to the Server Manager." -- with every `auth` method and on the passkey sign-in (`POST /auth/webauthn/complete`). With `auth: "negotiate"` and on the passkey sign-in only a value of that policy set for a group or the user applies, never the server's, and only one that refuses a second session or ends the other one; without such a value, neither kind of session refuses these sign-ins. The messages are localized by the server; the one for a session over the classic protocol names that session's address, as in the example above.

It comes only after the sign-in has proven the account: once the second factor is verified, or, where none is asked, once the password, identity token, Windows sign-in or passkey was accepted. A wrong password, token or code gets its own answer, never `4015`. A sign-in answered `459` or `460`, or refused for another reason, ends none of the account's sessions; where the policy ends the other session instead, that session ends only then. A sign-in refused with `4015` issues no token and makes no device trusted. It does not count towards the IP lockout (`429`) or against the account; it is logged, alerted and recorded in the audit trail as a refused sign-in. On a REST sign-in the policy weighs the account's sessions over the classic protocol alone, never its REST sessions (see [Sessions](#sessions)).

Tell the user that the account is signed in elsewhere and should be signed out there first, or that an administrator can help; do not retry automatically.

---

**401 or 400 -- Sign-in method switched off on the server** *(`error.code` `4017`)*

```json
{
  "error": {
    "code": 4017,
    "message": "This method of authentication is not supported. Please use another one or contact the administrator of Password Depot Enterprise Server."
  }
}
```

*Server 20.0.0 and later.* Returned when the sign-in method is left out of the server's **Allowed sign-in methods** policy (`auth.methods.allowed`) as enforced at server scope, which no group or user value can widen, so that no account may use it: `POST /auth/login` answers `401` with `error.code` `4017` for `standard`, `sspi`, `azure`, `oidc` and `negotiate`, and `POST /auth/webauthn/begin` answers `400` with `error.code` `4017` where passkey sign-in (`webauthn`) is left out. The method is checked before the user name, password, token, identity provider or Windows sign-in is looked at, so every request with that method gets the same answer, whatever the user name: it says nothing about an account. It counts towards the IP lockout (`429`). A method that is not allowed for one account, or an address that is not allowed for it, is answered like a wrong password, with `error.code` `401` and no sub-code (see above).

Offer the user the other sign-in methods your client supports, or advise contacting the administrator; do not retry automatically.

!!! tip "Telling the 401 responses apart"
    Check `HTTP status == 401`, then `body.error.code`: `401` -- the sign-in was refused: invalid credentials, or a refusal the server answers in the same way, a disabled account among them; `4012` -- the verification e-mail cannot be sent; `4013` -- no e-mail address on the account; `4015` -- the account is signed in elsewhere; `4017` -- the sign-in method is switched off on the server (on `POST /auth/webauthn/begin` `4017` comes with `400`). For any other sub-code show a neutral sign-in failure, never "wrong password". The `message` is localized by the server; never match on it.

---

**429 -- Too Many Requests** *(IP lockout)*

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 1745
Content-Type: application/json
```

```json
{
  "error": {
    "code": 429,
    "message": "Your IP address has been blocked. Please contact your PD server administrator or try again later."
  }
}
```

Returned when the IP address has exceeded the configured number of failed login attempts within the Login Interval (Server Manager &rarr; *Options* &rarr; *Security*). The block applies to **all** endpoints, not just `/auth/login`, for the duration of the Unblock-After period. The `Retry-After` header carries the remaining lockout in seconds -- honor it and back off; retrying immediately will not shorten the lockout. Responses with `error.code` `4012`, `4013` or `4015` do not count towards this limit, and neither does a `tfatoken` the server does not accept.

---

**409 -- Conflict** *(FIDO2 second factor)*

```json
{
  "error": {
    "code": 409,
    "message": "FIDO2 two-factor authentication is not supported via the REST API. Log in via the native Password Depot client, or ask an administrator to switch your second factor to TOTP or email."
  }
}
```

Returned when the second factor asked of the user is FIDO2 (security key / passkey): from Server 20.0.0 the server's policies choose it, the account's own `two_factor_mode` among them; earlier servers ask it where the account's `two_factor_mode` or the server's two-factor setting names it (see [Which Second Factor Is Asked](#which-second-factor-is-asked)). The FIDO2 challenge / assertion flow is interactive and stateful, and cannot be driven from a stateless REST request -- the native Password Depot client and the Server Manager handle it directly. Two ways forward for a REST user:

- Log in via the native client first to register / use the security key, then continue working there. REST sessions for this user are not available.
- Ask an administrator to switch the user's `two_factor_mode` to `totp` (authenticator app) or `email`, both supported via REST, or, where a value set for a group or the server chooses the security key, to change the **Preferred second factor** or **Allowed second-factor methods** policy.

For automation accounts, prefer **long-lived API tokens** (issued in the Server Manager), which need no second factor. A **Negotiate / gMSA** sign-in is asked for the second factor the policies require, like every sign-in, with `tfacode` in the body of the request that completes the handshake; where an automation account signs in that way, set its policies so that no second factor is required for it.

---

**401 -- Negotiate Challenge** *(Negotiate auth only)*

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Negotiate
```

This is **not an error** -- it is the first step of the HTTP Negotiate handshake. The client's HTTP library automatically responds with a Kerberos/SPNEGO token. You will not see this response when using `-UseDefaultCredentials` (PowerShell), `--negotiate` (curl), or `HttpNegotiateAuth` (Python) -- the library handles it transparently.

If authentication ultimately fails after the SPNEGO exchange, the server returns:

```json
{
  "error": {
    "code": 401,
    "message": "Windows authentication succeeded but no matching Password Depot user found for \"DOMAIN\\svc_account$\"."
  }
}
```

Common causes:

- The Windows identity does not match any PD user's SAM or UPN field
- The server's **Allowed sign-in methods** policy does not allow `iwa` for the user, so it is not among the user's [`auth_modes`](users.md#auth_modes-values)
- Kerberos ticket cannot be obtained (e.g., client not domain-joined, clock skew, or DNS resolution failure)
- The client is not in the same domain or a trusted domain

---

**459 -- TFA Not Activated**

```json
{
  "error": {
    "code": 459,
    "message": "/temp/2d711642b726b04401627ca9fbac32f5c8530fb1903cc4db02258717921a4881.png",
    "trust_device_possible": true
  }
}
```

Returned when the user's second factor is an authenticator app (TOTP) that has not been activated for this account yet. `error.message` holds the path of a QR code image, relative to the server's address and without the `/v2.0` prefix (here `https://your-server:8714/temp/2d71...4881.png`). The image can be fetched once, within three minutes of the `459`; once it has been fetched, or once the three minutes have passed, its path answers `404 Not Found`. Every `459` carries a new path, so fetch the image as soon as the `459` arrives and send the login again when the user needs a new one. The user scans it with an authenticator app; then resend the login request with the `tfacode` field.

!!! info
    Activation is completed over REST: the first code that verifies activates the authenticator app for the account, and later logins answer `460`. Add `"trust_device": true` to that request to trust the device at the same time (see [Trusted Devices](#trusted-devices)).

---

**460 -- TFA Code Required**

```json
{
  "error": {
    "code": 460,
    "message": "Please enter the verification code that was sent to your email address: use*@*******.com",
    "trust_device_possible": true
  }
}
```

Returned when valid credentials were provided but a 2FA code is required. The 2FA code may be delivered via **email** or via an **authenticator app**, depending on the server configuration (see [Which Second Factor Is Asked](#which-second-factor-is-asked)). Resend the login request with the `tfacode` field included. A wrong `tfacode` is answered `460` as well, and counts towards the IP lockout (`429`) and the account's failed-login count.

A `460` in answer to a request that carried `tfatoken` means the server did not accept the token: discard it and ask for the code. With e-mail two-factor authentication, that answer has sent a new code as usual.

**`trust_device_possible`** *(Server 20.0.0 and later)*: `459` and `460` from `/auth/login` carry this boolean inside `error`, always `true` or `false`. `true` means that a code verified together with `"trust_device": true` makes the device trusted and returns a `tfatoken`. Its presence tells a client that the server supports trusted devices. The HTTP status, `error.code` and `error.message` are the same as without it. Ignore members of `error` you do not know.

### Which Second Factor Is Asked

*Server 20.0.0 and later.* Whether `/auth/login` asks a second factor, which one, and how long a trusted device stands in for it is decided by the server's policies, set in the Server Manager under *Policies* for the server, a group or the user:

- **Require a second factor** (`auth.second_factor.required`): whether the account's logins ask a second factor. Off by default.
- **Allowed second-factor methods** (`auth.second_factor.methods`): the methods that may be asked, every one where it is not set.
- **Preferred second factor** (`auth.second_factor.preferred`): the method asked, the authenticator app by default. When the allowed methods do not include it, the first allowed of the authenticator app, e-mail and security key is asked.
- **Trusted devices: period without a second factor** (`auth.trusted_device.max_age`): see [Trusted Devices](#trusted-devices).

The account's `two_factor_mode` is its own entry in these policies (see [Users](users.md#two_factor_mode-values)): `disabled` sets **Require a second factor** off for the user, a method sets the user's **Preferred second factor**. A value set for the user applies before one set for a group or the server, unless that one is enforced. On a server upgraded from an earlier version the policies start with the server's two-factor settings and each account's own mode, so that logins ask what they asked before.

The login answers as for the method asked: `459` or `460` for the authenticator app, `460` (or `4012` / `4013`) for e-mail, `409` for a security key. When a second factor is required and no method is allowed, the login answers `401` (see [Error Responses](#error-responses)). The policies apply in `client` and `admin` scope alike. A passkey sign-in (`/auth/webauthn/*`) asks no second factor, also where the policies require one.

Servers before 20.0.0 decide by the server's two-factor settings (Server Manager &rarr; *Options* &rarr; *2FA Settings*) and the account's `two_factor_mode`: while two-factor authentication is on for the server, `default` asks the server's method, a method asks that method, and `disabled` asks none.

### Trusted Devices

*Server 20.0.0 and later.* A client can ask the server to trust the device it runs on, so that later logins from it need the password (or identity token) but no two-factor code. This suits clients that sign in often, such as a mobile app that replays the stored password after a biometric unlock. The trusted devices form one list per user, shared with the Password Depot Windows client.

**Flow:**

1. A login is answered `460` (or `459`) with `"trust_device_possible": true`.
2. The client resends the login with `tfacode` and `"trust_device": true`. When the code verifies, the `200` carries `tfatoken` and `tfatoken_expires_at` beside `access_token` (see [Success Response](#success-response)).
3. Later logins send the credential as usual, plus `tfatoken` instead of `tfacode`:

    ```json
    {
      "user": "john.doe",
      "pass": "my_password",
      "tfatoken": "V2u_NKF0FJFp1KQayE24Z36Up-CncbSVg65JiReTBkU"
    }
    ```

    When the server accepts the token, the login completes with `200` and without `tfatoken`. No new token is issued: the token is not renewed by use, and its lifetime runs from when the code was entered.

**The token:**

- An opaque string of at most 128 characters (currently 43). It is not a JWT and never a Bearer credential: never send it in `Authorization`, and send it only to `/auth/login`.
- Returned exactly once. The server keeps only a hash of it and cannot show it again.
- It belongs to the user who received it, and it replaces only the second factor: the password, or the identity token for `oidc` and `azure`, is always required.

**A token the server does not accept** -- unknown, expired, revoked, or for a second factor it cannot stand in for -- is treated as if none had been sent. The login answers `460` and asks for the code (with e-mail two-factor authentication a new code is sent), or `459` when the authenticator app has to be activated first. Such a token does not count towards the IP lockout (`429`) or the account's failed-login count. When the request also carries `tfacode`, the code is then verified as usual, and with `"trust_device": true` a new token is issued.

**Where trusted devices apply:**

| Situation | Token issued | Token accepted |
|-----------|--------------|----------------|
| Authenticator app (TOTP), activated | Yes, with a verified code | Yes |
| Authenticator app not activated yet (`459`) | Yes, with the first verified code, which also activates the app | No: the user activates the app first |
| E-mail code | Yes, with a verified code | Yes, also while the server cannot send e-mail (no `4012` / `4013` then) |
| FIDO2 second factor (`409` over REST) | No | No |
| No second factor asked of the user (not required by the server's policies) | No: `trust_device` is ignored | Ignored |
| Trusted-device period `0` for the user | No | No |
| `"scope": "admin"` | No | Ignored |
| Mirror server | No | Yes, tokens the primary server issued |
| Passkey sign-in (`/auth/webauthn/complete`) | No: no second factor is involved | Not used |

The `auth` methods `standard`, `sspi`, `azure` and `oidc` all support trusted devices. With `negotiate`, `trust_device` and `tfatoken` must be in the body of the request that completes the handshake, as `tfacode` must.

**Lifetime and revocation:**

- A token is accepted for the trusted-device period that applies to the user, counted from when it was issued: the server's **Trusted devices: period without a second factor** policy (`auth.trusted_device.max_age`, set in the Server Manager under *Policies* for the server, a group or the user), 20 days by default and at most 100 days. The server applies the period at each login, so lowering it shortens tokens already issued and raising it lengthens them; `tfatoken_expires_at` reflects the period at issue. `0` means no token is accepted or issued for the user.
- **Reset 2FA** for the user in the Server Manager revokes all of that user's trusted devices, those of the Windows client and of REST clients alike. Deleting the user revokes them as well.
- Logout, a password change and disabling the account do not end a token. A disabled account cannot sign in anyway.
- A user has at most 10 trusted devices from REST logins; issuing another drops the oldest.

**Client guidance:**

- Key the token by server and user, and store it like a credential. On Android, encrypt it with the same Keystore key as the stored password and exclude it from backups.
- Ask for `trust_device` only when the user opted in and `trust_device_possible` was `true`.
- Discard the token only when a login that sent it is answered `459` or `460`. Keep it on `401`, `403` and `429`, which say nothing about the token, and on `4012` / `4013`, which need an administrator first: a login after that still shows whether the token is accepted.
- Never send it as a Bearer token, and send it to no endpoint other than `/auth/login`.
- Treat `tfatoken_expires_at` as advisory: the server decides at each login whether it still accepts the token, so a token can end before or after that time.
- A server without trusted devices ignores `trust_device` and `tfatoken`: its `459` and `460` carry no `trust_device_possible`, and its `200` never carries `tfatoken`.

### Client vs Admin Scope

The `scope` field determines which endpoints the session can access:

| Scope | Default | Accessible Endpoints |
|-------|:-------:|----------------------|
| `client` | Yes | `/databases` (read), `/databases/{db}/folders`, `/databases/{db}/entries`, `/databases/{db}/search`, `/users` (read), `/groups` (read) |
| `admin` | No | All client endpoints, plus `/admin/databases` (full CRUD), `/admin/databases/{db}/permissions`, `/admin/users`, `/admin/groups`, `/admin/alerts`, `/admin/secrets` |

When `scope` is omitted, it defaults to `"client"`. A client session sees only the databases the user has read access to; an admin session sees all databases on the server and can perform management operations.

[Trusted devices](#trusted-devices) apply to `client` scope only. An admin-scope login is never issued a `tfatoken` and ignores one it is sent: it needs the two-factor code whenever two-factor authentication applies to the user.

!!! note "Admin Login Example"
    ```json
    {
      "user": "admin",
      "pass": "my_password",
      "scope": "admin"
    }
    ```

!!! note "Post-quantum key exchange"
    *Server 20.0.0 and later.* An admin-scope sign-in from another computer, and the built-in administrator's sign-in with any scope, need a connection whose TLS key exchange is a post-quantum hybrid group, such as X25519MLKEM768; a client that connects through a loopback address (`localhost`, `127.0.0.1` or `::1`) on the server computer itself may use any TLS 1.3 connection. Otherwise an admin-scope sign-in is answered `403` before the credential is examined, and the built-in administrator's sign-in with another scope once the credential is accepted; see [TLS](overview.md#tls).

!!! warning "Admin Privileges"
    Only users with a server role can log in with `"scope": "admin"`. Other users receive `403 Forbidden` (`error.code` `403`) -- from Server 20.0.0 with every `auth` method and on the passkey sign-in, once the credential is accepted and before a second factor is asked, counted towards the IP lockout (`429`). See [Error Responses](#error-responses).

---

## Logout

Ends the current session. The exact behavior depends on the token type.

| | |
|---|---|
| **Endpoint** | `POST /v2.0/auth/logout` |
| **Auth required** | Yes (`Authorization: Bearer <token>`) |

!!! info "Behavior by token type"
    - **Short-lived session tokens** (issued by `POST /auth/login`) are discarded and the server drops the associated session state. The token will be rejected on subsequent use. *Server 20.0.0 and later:* the logout ends the calling session alone; the account's other REST sessions continue (see [Sessions](#sessions)).
    - **Long-lived API tokens** (issued by the Password Depot Server Manager) are **not** revoked by this endpoint. Automated clients often share a single token across runs and should not be able to revoke it via the API. To revoke a long-lived token, use the Password Depot Server Manager.
    - A [trusted device](#trusted-devices) is not forgotten: a `tfatoken` stays valid after logout.

### Request Headers

| Header | Required | Description |
|--------|:--------:|-------------|
| `Authorization` | Yes | `Bearer <access_token>` |

### Request Examples

=== "curl"

    ```bash
    curl -k -X POST "https://your-server:8714/v2.0/auth/logout" \
      -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
    ```

=== "PowerShell"

    ```powershell
    Invoke-RestMethod `
      -Uri "https://your-server:8714/v2.0/auth/logout" `
      -Method POST `
      -Headers @{ Authorization = "Bearer $token" }
    ```

=== "Python"

    ```python
    requests.post(
        "https://your-server:8714/v2.0/auth/logout",
        headers={"Authorization": f"Bearer {token}"},
        verify=False,
    )
    ```

### Success Responses

**Status:** `204 No Content` (short-lived session token)

No response body. The session is terminated and the token is rejected on subsequent use.

**Status:** `200 OK` (long-lived API token)

```json
{
  "revoked": false,
  "token_type": "api_token",
  "message": "Long-lived API tokens are not invalidated by logout. Use the Password Depot Server Manager to revoke this token."
}
```

The token remains valid. Clients can detect this case by inspecting the HTTP status (`200` vs `204`) or the `revoked` field in the body.

### Error Responses

**401 -- Unauthorized**

```json
{
  "error": {
    "code": 401,
    "message": "Invalid or expired token"
  }
}
```

Returned when the token is invalid, expired, or missing, and for a long-lived API token that the server's API token policies end (see [Token Lifetime](#token-lifetime)).

---

## OIDC Providers

Returns the list of OIDC / Azure identity providers configured on the server. Use this endpoint to discover available providers before performing an OIDC login.

| | |
|---|---|
| **Endpoint** | `GET /v2.0/auth/oidc` |
| **Auth required** | No |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|:--------:|-------------|
| `offset` | integer | No | Pagination offset (default: `0`) |
| `limit` | integer | No | Pagination limit (default: `100`) |

### Request Examples

=== "curl"

    ```bash
    curl -k -s "https://your-server:8714/v2.0/auth/oidc" | jq .
    ```

=== "PowerShell"

    ```powershell
    $response = Invoke-RestMethod -Uri "https://your-server:8714/v2.0/auth/oidc"
    $response.data | Format-Table id, display_name, provider_class
    ```

=== "Python"

    ```python
    response = requests.get(
        "https://your-server:8714/v2.0/auth/oidc",
        verify=False,
    )
    providers = response.json()["data"]
    for p in providers:
        print(f"  {p['display_name']} ({p['provider_class']})")
    ```

### Success Response

**Status:** `200 OK`

The response uses the standard v2.0 list envelope (`data` / `total` / `offset` / `limit`). Each item in `data` is an `OidcProvider` object.

```json
{
    "data": [
        {
            "id": "EF0826B6-45D0-41AF-8C92-9D3E5F8DFAD2",
            "provider_class": "PingIdentity",
            "display_name": "Ping Identity",
            "discovery_endpoint": "https://auth.pingone.eu/<env-id>/as/.well-known/openid-configuration",
            "client_id": "19c4be54-f6d1-4b74-964d-45ed2182d248",
            "redirect_uri": "https://www.example.com",
            "scopes": ["openid", "profile", "offline_access"],
            "response_types": ["code", "id_token"]
        },
        {
            "id": "1F86EB56-199E-4721-BFBE-986D2F0FB02D",
            "provider_class": "Entra ID",
            "display_name": "Corporate Entra ID",
            "discovery_endpoint": "https://login.microsoftonline.com/<tenant-id>/v2.0/.well-known/openid-configuration",
            "client_id": "0894763b-8f47-4249-9808-1c2e6d029d9b",
            "redirect_uri": "https://www.example.com",
            "scopes": ["openid", "profile", "offline_access", "User.Read"],
            "response_types": ["code", "id_token"]
        },
        {
            "id": "A96B92D3-3A3F-4C65-8A33-2639D9F035D0",
            "provider_class": "Auth0",
            "display_name": "Auth0 Server",
            "discovery_endpoint": "https://your-tenant.auth0.com/.well-known/openid-configuration",
            "client_id": "wLHaryOSXX6hfsUA0bzvnTNykfrBFprk",
            "redirect_uri": "https://www.example.com",
            "scopes": ["openid", "profile", "offline_access"],
            "response_types": ["code", "id_token"]
        },
        {
            "id": "EAE84E95-6143-4CCC-9FBB-C8C1686F3A9E",
            "provider_class": "OIDC",
            "display_name": "Generic OIDC Provider",
            "discovery_endpoint": "https://sso.example.com/.well-known/openid-configuration",
            "client_id": "169c6de0-659e-4319-ac69-4ba443e9548e",
            "redirect_uri": "https://www.example.com",
            "scopes": ["openid", "profile", "offline_access"],
            "response_types": ["code"]
        }
    ],
    "total": 4,
    "offset": 0,
    "limit": 100
}
```

### OidcProvider Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (UUID) | Unique provider identifier. Pass this as `idp` in the login request. |
| `provider_class` | string | Provider type: `"PingIdentity"`, `"Auth0"`, `"Entra ID"`, or `"OIDC"` (generic) |
| `display_name` | string | Custom name for display in a login UI (configured by the server administrator) |
| `discovery_endpoint` | string | OpenID Connect discovery URL (`.well-known/openid-configuration`) |
| `client_id` | string | OAuth 2.0 client ID registered with the provider |
| `redirect_uri` | string | Redirect URI configured for the OAuth flow |
| `scopes` | array of strings | OAuth scopes (e.g., `["openid", "profile", "email"]`) |
| `response_types` | array of strings | OAuth response types. One or more of: `"code"`, `"id_token"`, `"token"` |

!!! note "Client secret not exposed"
    The provider's `client_secret` is never returned by the REST API -- it is held only in the server configuration. The REST login does not perform an authorization-code exchange; it validates the `id_token` (or access token) you supply directly (see the `oidc` login method above).

### Empty Response

If no OIDC providers are configured, the server returns an empty `data` array:

```json
{
    "data": [],
    "total": 0,
    "offset": 0,
    "limit": 100
}
```

!!! tip "Usage with Login"
    After discovering providers via `/auth/oidc`, authenticate with a chosen provider by posting the obtained token to `/auth/login`:
    ```json
    {
      "auth": "oidc",
      "idp": "<provider id from /auth/oidc response>",
      "id_token": "<token obtained from OIDC flow>"
    }
    ```
