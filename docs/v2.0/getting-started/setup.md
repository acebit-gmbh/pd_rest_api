# Server Setup

The REST service configuration for v2.0 is the same as for v1.0. If the REST service is already enabled, no additional server configuration is needed.

## Prerequisites

- **Password Depot Enterprise Server** installed and running
- **REST web service** enabled in Server Manager (Server 19.x). *Server 20.0.0 and later:* the REST service runs whenever the server runs, on its REST port; the **Allowed client platforms** policy decides which clients may use it
- **SSL certificate** configured (mandatory since v18.0.0)
- **TLS 1.3** on the client (*Server 20.0.0 and later:* the REST API accepts TLS 1.3 only, and an administrator's sign-in and the key store endpoints need a post-quantum key exchange unless the client connects through a loopback address (`localhost`, `127.0.0.1` or `::1`) on the server computer itself; see [TLS](../api-reference/overview.md#tls))
- **Port 8714** open and accessible (default REST port)

## Setup Instructions

!!! tip "Same Server Configuration"
    The server setup process is the same as v1.0. Refer to the **[v1.0 Server Setup Guide](../../v1.0/getting-started/setup.md)** for detailed step-by-step instructions covering:

    - Enabling the Web Client in Server Manager
    - SSL certificate configuration (trusted CA or self-signed)
    - Port configuration via `pdserver.ini`
    - Firewall and network considerations

!!! note "Allowed client platforms (Server 20.0.0 and later)"
    Sign-in and every authenticated v2.0 request are checked against the server's **Allowed client platforms** policy (Server Manager, *Policies*) for the client's platform; see [Client Identity and Supported Clients](../api-reference/authentication.md#client-identity-and-supported-clients). Its **Web client** entry covers the Password Depot Web Client and any client that declares no platform: scripts and long-lived API tokens that send no `X-PD-Client` header, and the example PowerShell scripts in `examples/v2.0`, such as `PD-RestClient-v2.ps1`; it is not allowed by default. Android, iOS, macOS, Linux, Windows and Windows (Corporate Edition) each have their own entry.

## v2.0 Endpoint Availability

Once the REST service is enabled, v2.0 endpoints are available automatically:

| API Version | Base URL |
|-------------|----------|
| v2.0 | `https://<YOUR_SERVER>:8714/v2.0/` |

On Servers 19.1.0 to 19.x, v1.0 is served beside v2.0 at `https://<YOUR_SERVER>:8714/v1.0/`, on the same server process, port and SSL certificate. Server 20.0.0 serves v2.0 only and answers `/v1.0/...` with `410 Gone`; see **REST API v1.0 Removed** in the [changelog](../changelog.md). No additional configuration is required to enable v2.0.

## Verifying the Setup

Confirm that v2.0 endpoints are accessible:

=== "curl"

    ```bash
    curl -k -s "https://YOUR_SERVER:8714/v2.0/databases"
    ```

=== "PowerShell"

    ```powershell
    Invoke-RestMethod -Uri "https://YOUR_SERVER:8714/v2.0/databases" 2>&1
    ```

=== "Browser"

    Navigate to `https://YOUR_SERVER:8714/v2.0/databases` and accept the certificate warning if using a self-signed certificate.

You should receive a `401 Unauthorized` JSON error response, confirming the v2.0 service is running:

```json
{
  "error": {
    "code": 401,
    "message": "Authorization header required"
  }
}
```

## Next Steps

- [Authentication](authentication.md) -- Learn the Bearer token authentication flow
- [Quick Start](quick-start.md) -- Make your first v2.0 API call
