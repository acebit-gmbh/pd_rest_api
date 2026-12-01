# Authentication

The Password Depot REST API v2.0 uses standard **Bearer token** authentication. Every session begins with a login request that returns an `access_token`, which is then included as an `Authorization` header in all subsequent requests.

!!! note "Difference from v1.0"
    **v1.0** required two custom headers on every request: `access_token` and `client_id`.
    **v2.0** uses the industry-standard `Authorization: Bearer <token>` header -- a single header that works natively with HTTP clients, API gateways, and middleware.

## Identify Your Client

*Server 20.0.0 and later.* Maintained native clients must send `X-PD-Client` on every REST request, including login:

```http
X-PD-Client: android; version=20.0.0; build=123
```

Use your application's platform: `web`, `android`, `ios`, `macos`, `linux`, `windows` or `windows-corp`. Version and build are optional, but send your application's version: where the server's **Minimum client version** policy is set, a client of any platform but `web` that declares no version, or one below the minimum, receives HTTP `403` with `error.code: 4037`. Ask the user to update the application then. The server applies its **Allowed client platforms** policy for that platform at login, on OIDC discovery and on subsequent token requests. An Android client the policy does not allow receives HTTP `403` with `error.code: 4036`; another platform it does not allow receives a plain `403`. Show the policy refusal instead of retrying credentials.

New session tokens retain the login platform. A login that declares no platform counts as `web`, and so does a request made with a long-lived API token that sends no `X-PD-Client`, so such scripts work only while the policy allows `web`. Maintained native clients must identify themselves explicitly. The Web Client declares `web` in the body of `/auth/login` or `/auth/webauthn/begin` and uses the stored identity thereafter, preserving compatibility with older servers' CORS rules. See [Client Identity and Supported Clients](../api-reference/authentication.md#client-identity-and-supported-clients) for the login-body alternative, validation rules and token behavior.

## Authentication Flow

```
Client                                    Server
  |                                          |
  |  POST /v2.0/auth/login (credentials)     |
  |----------------------------------------->|
  |                                          |
  |  { "access_token": "eyJ..." }            |
  |<-----------------------------------------|
  |                                          |
  |  GET /v2.0/databases                     |
  |  Authorization: Bearer eyJ...            |
  |----------------------------------------->|
  |                                          |
  |  { "data": [...], "total": 3 }           |
  |<-----------------------------------------|
  |                                          |
  |  POST /v2.0/auth/logout                  |
  |  Authorization: Bearer eyJ...            |
  |----------------------------------------->|
  |                                          |
  |  204 No Content                          |
  |<-----------------------------------------|
```

## Step 1: Login

**Endpoint:** `POST /v2.0/auth/login`

The login endpoint supports five authentication methods, selected via the `auth` field in the request body. If `auth` is omitted, `standard` is used by default.

Additionally, the `scope` field determines the session type:

- **`"client"`** (default) -- Normal client session for accessing databases, folders, entries, and search.
- **`"admin"`** -- Server administration session with access to all client endpoints plus management endpoints under `/admin/` (database CRUD, users, groups, permissions, alerts, secrets).

| Method | `auth` value | Required fields |
|--------|:------------:|-----------------|
| Standard (default) | `standard` | `user`, `pass` |
| SSPI (Kerberos / NTLM) | `sspi` | `user`, `pass` |
| Negotiate (Windows SSO) | `negotiate` | *(none -- uses process identity)* |
| Azure AD *(deprecated)* | `azure` | `id_token` |
| OIDC | `oidc` | `idp`, `id_token` |

### Standard Authentication

Normal username and password authentication. The `auth` field can be omitted since `standard` is the default.

=== "curl"

    ```bash
    curl -k -X POST "https://your-server:8714/v2.0/auth/login" \
      -H "Content-Type: application/json" \
      -d '{"user":"admin","pass":"my_password"}'
    ```

=== "PowerShell"

    ```powershell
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
    Write-Host "Token: $token"
    ```

=== "Python"

    ```python
    import requests

    response = requests.post(
        "https://your-server:8714/v2.0/auth/login",
        json={"user": "admin", "pass": "my_password"},
        verify=False  # Set to True with a valid SSL cert
    )
    data = response.json()
    token = data["access_token"]
    ```

### SSPI Authentication

Authentication via SSPI (Kerberos / Negotiate / NTLM). The server validates the provided Windows domain credentials against Active Directory. The username must be in one of these formats:

- **UPN:** `user@domain.com`
- **Down-level:** `DOMAIN\sAMAccountName`

```json
{
  "auth": "sspi",
  "user": "DOMAIN\\jsmith",
  "pass": "windows_password"
}
```

!!! tip
    SSPI still requires the password in the request body. For **passwordless** authentication using the caller's Windows identity (gMSA, service accounts), use `negotiate` instead.

### Negotiate Authentication (Windows SSO)

Passwordless authentication via HTTP Negotiate (SPNEGO/Kerberos). The client's Windows process identity is used directly -- no username or password is sent in the request body. This is ideal for Group Managed Service Accounts (gMSA), scheduled tasks, and CI/CD pipelines.

The HTTP client library handles the Negotiate handshake automatically:

=== "PowerShell"

    ```powershell
    # -UseDefaultCredentials sends the process identity's Kerberos ticket
    $response = Invoke-RestMethod `
      -Uri "https://your-server:8714/v2.0/auth/login" `
      -Method POST `
      -Body '{"auth":"negotiate"}' `
      -ContentType "application/json" `
      -UseDefaultCredentials

    $token = $response.access_token
    ```

=== "curl"

    ```bash
    curl -k -X POST "https://your-server:8714/v2.0/auth/login" \
      -H "Content-Type: application/json" \
      -d '{"auth":"negotiate"}' \
      --negotiate -u :
    ```

=== "Python"

    ```python
    from requests_negotiate_sspi import HttpNegotiateAuth

    response = requests.post(
        "https://your-server:8714/v2.0/auth/login",
        json={"auth": "negotiate"},
        auth=HttpNegotiateAuth(),
        verify=False,
    )
    token = response.json()["access_token"]
    ```

*Server 20.0.0 and later:* the `200` that completes the sign-in can carry `WWW-Authenticate: Negotiate <token>`, the server's final SPNEGO token. A client that wants to verify the server (mutual authentication) passes it to its GSS-API or SSPI security context; a client that does not need this ignores it. See the [full reference](../api-reference/authentication.md#negotiate).

!!! warning "Prerequisites"
    - The server must allow **Integrated Windows Authentication**: from Server 20.0.0 the **Allowed sign-in methods** policy must include it (`iwa`) for the user; earlier servers enable it in the server options
    - The PD user account must have `iwa` among the methods it may use (its [`auth_modes`](../api-reference/users.md#auth_modes-values)), as an Active Directory account has wherever the policies allow it, with SAM or UPN populated
    - The client must be in the same or a trusted Active Directory domain
    - No additional SPN registration is needed -- the standard `HOST` SPNs on the server's computer account cover HTTP Negotiate
    - See the [full reference](../api-reference/authentication.md#negotiate) for details

### OIDC Authentication

Authentication via one of the OIDC identity providers registered on the server. Use `GET /v2.0/auth/oidc` to discover available providers (see [OIDC Discovery](#oidc-discovery) below).

```json
{
  "auth": "oidc",
  "idp": "<provider id>",
  "id_token": "<token from OIDC flow>"
}
```

### Azure AD Authentication *(deprecated)*

Predefined Azure AD / Entra ID authentication. Use `oidc` instead for new integrations.

```json
{
  "auth": "azure",
  "id_token": "<Azure AD token>"
}
```

### Successful Response

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs..."
}
```

!!! info "Simplified Response"
    Unlike v1.0, the login response no longer includes a `client_id`. The `access_token` alone is sufficient for all authenticated requests.

### Token Lifetime

Access tokens expire after a period of inactivity: from Server 20.0.0 the server's **Disconnect after inactivity** policy as it applies to the user, 60 minutes by default, or about 7 days where it has no limit; on earlier servers 10 minutes. The inactivity timer resets on every authenticated API call, so active sessions stay alive indefinitely.

For **automation and service accounts**, the Password Depot Server Manager can generate **long-lived tokens** that do not expire on inactivity; the server's API token policies can switch them off for an account or limit how long they last. See the [full reference](../api-reference/authentication.md#token-lifetime) for details and security recommendations.

## Step 2: Use the Token

Include the `Authorization: Bearer` header in every subsequent request:

=== "curl"

    ```bash
    curl -k -X GET "https://your-server:8714/v2.0/databases" \
      -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
    ```

=== "PowerShell"

    ```powershell
    $headers = @{
        Authorization = "Bearer $token"
    }

    $databases = Invoke-RestMethod `
      -Uri "https://your-server:8714/v2.0/databases" `
      -Headers $headers

    $databases.data | Format-Table name, id
    ```

=== "Python"

    ```python
    headers = {"Authorization": f"Bearer {token}"}

    response = requests.get(
        "https://your-server:8714/v2.0/databases",
        headers=headers,
        verify=False
    )
    databases = response.json()
    ```

## Current User Profile

After authenticating, you can verify your identity and check your roles by calling `GET /v2.0/me`:

```bash
curl -k -X GET "https://your-server:8714/v2.0/me" \
  -H "Authorization: Bearer $TOKEN"
```

This returns the full user profile including display name, roles, and group memberships. See the [User Profile](../api-reference/users.md#user-profile) API reference for the complete response schema.

## Token Expiration

!!! warning "Inactivity Timeout"
    The `access_token` expires after the server's inactivity period: from Server 20.0.0 the **Disconnect after inactivity** policy that applies to the user (60 minutes by default), on earlier servers **10 minutes**. Each successful API request resets the timer. Do not assume a fixed period: if a request returns `401 Unauthorized`, the client must re-authenticate by calling the login endpoint again.

## Two-Factor Authentication (2FA)

If two-factor authentication is enabled for the user, the login flow has additional steps: the server answers `459` or `460`, and the client resends the login with the code. From Server 20.0.0 the server's policies decide whether a second factor is asked and which one (see [Which Second Factor Is Asked](../api-reference/authentication.md#which-second-factor-is-asked)), and the client can also ask the server to trust the device, so that later logins need the password but no code (see [Trusted Devices](#trusted-devices) below).

**Summary:**

| Response Code | Meaning | Action Required |
|:-------------:|---------|-----------------|
| `459` | TFA not yet activated | Show the QR code whose path is in `error.message` (relative to the server's address), let the user scan it, then resend login with `tfacode`; the first valid code activates the authenticator app |
| `460` | TFA code required | Prompt user for 6-digit code, resend login with `tfacode` |
| `459` or `460` after sending `tfatoken` | The server did not accept the trusted-device token | Discard the token, then continue as for `459` / `460` |
| `401` with `error.code` `4012` | E-mail 2FA: the server cannot send the verification e-mail | Tell the user to contact the administrator; do not retry automatically; never report a wrong password |
| `401` with `error.code` `4013` | E-mail 2FA: the account has no e-mail address | Tell the user to contact the administrator |
| `401` with `error.code` `4015` | The account is signed in elsewhere, and the server does not allow a second session | Tell the user to sign out there first or to contact the administrator; do not retry automatically |
| `401` with `error.code` `4017` (`400` from `/auth/webauthn/begin`) | The sign-in method is switched off on the server | Offer another sign-in method or tell the user to contact the administrator |

With `459` and `460`, `error.trust_device_possible` says whether the device can be trusted: when it is `true` and the user opted in, send `"trust_device": true` together with `tfacode`.

*`4012`, `4013`, `4015`, `4017` and trusted devices require Server 20.0.0 or later; see [Error Responses](../api-reference/authentication.md#error-responses).*

### Login with 2FA Code

=== "curl"

    ```bash
    curl -k -X POST "https://your-server:8714/v2.0/auth/login" \
      -H "Content-Type: application/json" \
      -d '{"user":"admin","pass":"my_password","tfacode":"123456"}'
    ```

=== "PowerShell"

    ```powershell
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
    ```

=== "Python"

    ```python
    response = requests.post(
        "https://your-server:8714/v2.0/auth/login",
        json={"user": "admin", "pass": "my_password", "tfacode": "123456"},
        verify=False
    )
    ```

### Trusted Devices

*Server 20.0.0 and later.* Send `"trust_device": true` with the code. When the code verifies and the server allows it, the `200` carries a `tfatoken` beside `access_token`:

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "tfatoken": "V2u_NKF0FJFp1KQayE24Z36Up-CncbSVg65JiReTBkU",
  "tfatoken_expires_at": "2026-10-18T09:12:00.000Z"
}
```

Later logins send the password as usual and the stored `tfatoken` instead of `tfacode`. A token the server accepts completes the login with `200`; one it no longer accepts is answered with the normal `460` (or `459`), so discard it and ask for the code.

=== "curl"

    ```bash
    # Code, and trust this device
    curl -k -X POST "https://your-server:8714/v2.0/auth/login" \
      -H "Content-Type: application/json" \
      -d '{"user":"admin","pass":"my_password","tfacode":"123456","trust_device":true}'

    # Later: the stored token instead of a code
    curl -k -X POST "https://your-server:8714/v2.0/auth/login" \
      -H "Content-Type: application/json" \
      -d '{"user":"admin","pass":"my_password","tfatoken":"V2u_NKF0FJFp1KQayE24Z36Up-CncbSVg65JiReTBkU"}'
    ```

=== "PowerShell"

    ```powershell
    # Code, and trust this device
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

    $tfaToken = $response.tfatoken   # store it like a password

    # Later: the stored token instead of a code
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
    ```

=== "Python"

    ```python
    # Code, and trust this device
    response = requests.post(
        "https://your-server:8714/v2.0/auth/login",
        json={"user": "admin", "pass": "my_password", "tfacode": "123456", "trust_device": True},
        verify=False
    )
    tfa_token = response.json().get("tfatoken")  # store it like a password

    # Later: the stored token instead of a code
    response = requests.post(
        "https://your-server:8714/v2.0/auth/login",
        json={"user": "admin", "pass": "my_password", "tfatoken": tfa_token},
        verify=False
    )
    if response.status_code in (459, 460):
        tfa_token = None  # not accepted: discard it and ask for the code
    ```

The token is not an access token and never goes into `Authorization`. It survives logout, and it ends with the trusted-device period that the server's policies set for the user (20 days by default) or when an administrator resets the user's two-factor options. See [Trusted Devices](../api-reference/authentication.md#trusted-devices) for the full rules and client guidance.

## OIDC Discovery

**Endpoint:** `GET /v2.0/auth/oidc`

Retrieve the list of configured OIDC/Azure identity providers. No authentication is required.

=== "curl"

    ```bash
    curl -k -s "https://your-server:8714/v2.0/auth/oidc" | jq .
    ```

=== "PowerShell"

    ```powershell
    $providers = (Invoke-RestMethod -Uri "https://your-server:8714/v2.0/auth/oidc").data
    $providers | Format-Table id, display_name, provider_class
    ```

=== "Python"

    ```python
    response = requests.get(
        "https://your-server:8714/v2.0/auth/oidc",
        verify=False
    )
    providers = response.json()["data"]
    for p in providers:
        print(f"  {p['display_name']} ({p['provider_class']})")
    ```

## Step 3: Logout

**Endpoint:** `POST /v2.0/auth/logout`

Always log out when done to free server resources. From Server 20.0.0 an account can hold several REST sessions at once, up to a limit: a logout ends the calling session alone, and a new sign-in does not end the earlier ones (see [Sessions](../api-reference/authentication.md#sessions)).

=== "curl"

    ```bash
    curl -k -X POST "https://your-server:8714/v2.0/auth/logout" \
      -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
    ```

=== "PowerShell"

    ```powershell
    Invoke-RestMethod `
      -Uri "https://your-server:8714/v2.0/auth/logout" `
      -Method POST `
      -Headers @{ Authorization = "Bearer $token" }

    Write-Host "Logged out successfully."
    ```

=== "Python"

    ```python
    requests.post(
        "https://your-server:8714/v2.0/auth/logout",
        headers=headers,
        verify=False
    )
    ```

The server responds with `204 No Content` on success.

## v1.0 vs v2.0 Comparison

| Aspect | v1.0 | v2.0 |
|--------|------|------|
| Login endpoint | `POST /v1.0/login` | `POST /v2.0/auth/login` |
| Login response | `access_token` + `client_id` | `access_token`; also `tfatoken` when the login trusted the device (Server 20.0.0) |
| Auth headers | `access_token: ...` and `client_id: ...` | `Authorization: Bearer ...` |
| Logout endpoint | `POST /v1.0/logout` | `POST /v2.0/auth/logout` |
| Logout auth | `client_id` header only | `Authorization: Bearer` header |
| OIDC endpoint | `GET /v1.0/oidc` | `GET /v2.0/auth/oidc` |

## Next Steps

- [Quick Start](quick-start.md) -- Complete CRUD walkthrough from login to logout
- [API Reference: Authentication](../api-reference/authentication.md) -- Full endpoint specification with schemas
