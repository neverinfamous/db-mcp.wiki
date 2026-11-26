# HTTP Transport

For remote access, web-based clients, or HTTP-compatible MCP hosts, use the HTTP transport (Streamable HTTP over `/mcp`, with stateful or stateless session modes).

---

## Starting the Server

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

> Use `-e REDIS_URL=...` instead of `FORCE_IN_MEMORY_RATE_LIMIT=true` for distributed multi-instance production deployments.

> **Important:** Use `--server-host 0.0.0.0` to bind to all interfaces in Docker. Without this, the server may only listen on `localhost` inside the container.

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
| `GET`  | `/health`  | Health check (bypasses rate limiting, always available for monitoring) |
| `GET`  | `/metrics` | Prometheus metrics export (bypasses rate limiting; requires `--metrics-export prometheus` and `read` scope when OAuth/`MCP_AUTH_TOKEN` is active unless added to `oauth.publicPaths`) |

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
| **Slowloris Protection**   | Protected via internal HTTP transport defaults                            |
| **HSTS**                   | Opt-in via `--enable-hsts` (`MCP_ENABLE_HSTS`) for HTTPS deployments      |
| **Session Ownership & Cap**| Sessions bound to `req.auth.sub`, capped at `MAX_SESSIONS_PER_PRINCIPAL = 50`; public bypass scoped to `GET`/`HEAD` |

> See [OAuth & Security](OAuth-and-Security) for authentication configuration.

---

## Configuration Reference

| Variable              | Default     | Description                                                |
| --------------------- | ----------- | ---------------------------------------------------------- |
| `MCP_HOST`            | `127.0.0.1` | Host/IP to bind to (`0.0.0.0` in Docker; CLI: `--server-host`) |
| `MCP_RATE_LIMIT_MAX`  | `100`       | Max requests/minute per IP                                 |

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
