# HTTP Transport

For remote access, web-based clients, or HTTP-compatible MCP hosts, use the HTTP transport (Streamable HTTP over `/mcp`, with stateful or stateless session modes).

---

## Starting the Server

> [!IMPORTANT]
> **Auth Enforcement:** HTTP transport fails closed by default unless OAuth 2.1 (`--oauth-enabled`) or `MCP_AUTH_TOKEN` is configured, or `--no-auth-enforcement` is passed explicitly for trusted local development.

### Node.js

```bash
node dist/cli.js \
  --transport http \
  --port 3000 \
  --no-auth-enforcement \
  --sqlite-native ./database.db \
  --allowed-io-roots $(pwd)
```

### Docker

```bash
docker run --rm -p 3000:3000 \
  -e MCP_AUTH_TOKEN=replace-me \
  -e FORCE_IN_MEMORY_RATE_LIMIT=true \
  -v ./data:/app/data \
  writenotenow/db-mcp:latest \
  --transport http --port 3000 --server-host 0.0.0.0 \
  --sqlite-native /app/data/database.db \
  --allowed-io-roots /app/data
```

> [!IMPORTANT]
> - Use `--server-host 0.0.0.0` to bind to all interfaces in Docker; without this, the server may only listen on `localhost` inside the container.
> - Use `-e REDIS_URL=...` instead of `FORCE_IN_MEMORY_RATE_LIMIT=true` for distributed multi-instance production deployments.

---

## Streamable HTTP (Recommended)

Modern protocol (MCP 2025-03-26) — single endpoint, session-based:

| Method   | Endpoint | Purpose                                          |
| -------- | -------- | ------------------------------------------------ |
| `POST`   | `/mcp`   | JSON-RPC requests (initialize, tools/list, etc.) |
| `GET`    | `/mcp`   | SSE stream for server notifications              |
| `DELETE` | `/mcp`   | Session termination                              |

Sessions are managed via the `Mcp-Session-Id` header.

---

## Stateless Mode

For serverless or stateless deployments where sessions are not needed:

```bash
node dist/cli.js --transport http --port 3000 --stateless --no-auth-enforcement --sqlite-native ./database.db --allowed-io-roots $(pwd)
```

In stateless mode:
- `GET /mcp` returns 405
- `DELETE /mcp` returns 204
- Each `POST /mcp` creates a fresh transport

---

## Utility Endpoints

| Method | Endpoint   | Purpose                                                                |
| ------ | ---------- | ---------------------------------------------------------------------- |
| `GET`  | `/`        | Server info, active mode (`stateful`/`stateless`), and available endpoints (always public on `GET`/`HEAD`) |
| `GET`  | `/health`  | Health check (always public on `GET`/`HEAD`; bypasses rate limiting) |
| `GET`  | `/metrics` | Prometheus metrics export (bypasses rate limiting; requires `--metrics-export prometheus` and `read` scope when OAuth/`MCP_AUTH_TOKEN` is active unless added to `oauth.publicPaths`) |
| `GET`  | `/.well-known/oauth-protected-resource` | RFC 9728 OAuth 2.1 protected resource metadata (registered when `--oauth-enabled` is active; always public on `GET`/`HEAD`) |

---

## Security Features

The HTTP transport includes comprehensive security protections:

| Feature                    | Description                                                               |
| -------------------------- | ------------------------------------------------------------------------- |
| **Filesystem Hard Gate**   | **Requires `ALLOWED_IO_ROOTS`** to explicitly define authorized IO boundaries |
| **DNS Rebinding Guard**    | `setupHostValidation()` rejects missing/malformed `Host` headers (`@/?#\`) |
| **Security Headers**       | CSP, X-Content-Type-Options, X-Frame-Options, Cache-Control, and more    |
| **Rate Limiting**          | 100 requests/minute per IP (configurable via `MCP_RATE_LIMIT_MAX`)       |
| **CORS**                   | Deny-all by default (`corsOrigins` in `HttpTransportConfig`); wildcards parse strict `URL.hostname` |
| **Trust Proxy**            | Rate limiting supports reverse proxies via `trustedProxyIps` (`HttpTransportConfig`) |
| **Slowloris Protection**   | Protected via internal HTTP transport defaults (`120s` request timeout, `65s` keep-alive, `66s` headers timeout, `1 MB` max body) |
| **HSTS**                   | Opt-in via `--enable-hsts` (`MCP_ENABLE_HSTS`) for HTTPS deployments      |
| **Session Ownership & Cap**| Sessions bound to `req.auth.sub`, capped at `MAX_SESSIONS_PER_PRINCIPAL = 50` (`1000` global max, `30m` idle / `24h` absolute TTL); public bypass scoped to `GET`/`HEAD` |

> [!NOTE]
> See [OAuth & Security](OAuth-and-Security) for authentication configuration.

---

## Configuration Reference

| Variable                          | Default                                | Description                                                                                                                          |
| --------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `MCP_HOST`                        | `127.0.0.1`                            | Host/IP to bind to (CLI: `--server-host`; falls back to `HOST`; Docker image sets `0.0.0.0`)                                         |
| `ALLOWED_IO_ROOTS`                | — (**Required**)                       | JSON array or comma-separated list of absolute paths allowed for IO operations (CLI: `--allowed-io-roots`; HTTP fails closed if omitted) |
| `MCP_AUTH_TOKEN`                  | —                                      | Static bearer token for HTTP `/mcp` & `/metrics` auth (min 32 chars recommended; grants `admin` scope, keeps `GET`/`HEAD` `/health` & `/` public) |
| `NO_AUTH_ENFORCEMENT`             | `false`                                | Bypass auth enforcement when `true` (`false`/unset fails closed without OAuth or `MCP_AUTH_TOKEN`; CLI: `--no-auth-enforcement`)      |
| `MCP_ALLOW_INSECURE_NON_LOOPBACK` | `false`                                | Dev-only opt-in (`true`) required to bind unauthenticated HTTP transport to non-loopback addresses (e.g., `0.0.0.0`)                 |
| `ALLOWED_HOSTS`                   | Loopback (`localhost`, `127.0.0.1`, `::1`) | Comma-separated `Host` header allowlist (DNS rebinding guard; loopback hosts are always allowed)                                    |
| `MCP_ENABLE_HSTS`                 | `false`                                | Enable `Strict-Transport-Security` header (`max-age=31536000; includeSubDomains` by default) when `true` (CLI: `--enable-hsts`)       |
| `MCP_RATE_LIMIT_MAX`              | `100`                                  | Max requests per 60s window per IP (clamped to `1`–`10000`)                                                                         |
| `REDIS_URL`                       | —                                      | Redis connection URL for distributed HTTP rate limiting (required when `NODE_ENV=production` unless `FORCE_IN_MEMORY_RATE_LIMIT=true`) |
| `FORCE_IN_MEMORY_RATE_LIMIT`      | `false`                                | Opt into per-process in-memory rate limiting (`true`) when `NODE_ENV=production` without `REDIS_URL`                                 |

For full CLI flags, OAuth variables, and server configuration details, see [Configuration](Configuration).

---

## Docker Examples

### Basic HTTP (Token Auth)

```bash
docker run --rm -p 3000:3000 \
  -e MCP_AUTH_TOKEN=replace-me \
  -e FORCE_IN_MEMORY_RATE_LIMIT=true \
  -v ./data:/app/data \
  writenotenow/db-mcp:latest \
  --transport http --port 3000 --server-host 0.0.0.0 \
  --sqlite-native /app/data/database.db \
  --allowed-io-roots /app/data
```

> [!TIP]
> Use `-e REDIS_URL=...` instead of `FORCE_IN_MEMORY_RATE_LIMIT=true` for distributed multi-instance production deployments.

### HTTP with OAuth

```bash
docker run --rm -p 3000:3000 \
  -e FORCE_IN_MEMORY_RATE_LIMIT=true \
  -v ./data:/app/data \
  writenotenow/db-mcp:latest \
  --transport http --port 3000 --server-host 0.0.0.0 \
  --oauth-enabled --oauth-issuer https://auth.example.com/realms/db-mcp --oauth-audience db-mcp-server \
  --sqlite-native /app/data/database.db \
  --allowed-io-roots /app/data
```

### Stateless + Audit

```bash
docker run --rm -p 3000:3000 \
  -e MCP_AUTH_TOKEN=replace-me \
  -e FORCE_IN_MEMORY_RATE_LIMIT=true \
  -v ./data:/app/data \
  writenotenow/db-mcp:latest \
  --transport http --port 3000 --server-host 0.0.0.0 --stateless \
  --audit-log stderr \
  --sqlite-native /app/data/database.db \
  --allowed-io-roots /app/data
```

---

## Related

- **[Observability](Observability)** — Prometheus `/metrics` and OpenTelemetry configuration
- **[OAuth & Security](OAuth-and-Security)** — Authentication and security configuration
- **[Audit Trail](Audit-Trail)** — Audit logging for HTTP deployments
- **[Quick Start](Quick-Start)** — MCP client configuration
- **[Troubleshooting](Troubleshooting)** — Common HTTP transport issues
