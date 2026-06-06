# OAuth & Security

db-mcp provides enterprise-grade security with OAuth 2.1 authentication, granular scope-based access control, hardened Code Mode sandboxing, and comprehensive HTTP transport protections.

---

## OAuth 2.1 Authentication

### Enabling OAuth

**CLI:**

```bash
node dist/cli.js \
  --transport http --port 3000 \
  --oauth-enabled \
  --oauth-issuer http://keycloak:8080/realms/db-mcp \
  --oauth-audience db-mcp-server \
  --sqlite-native ./database.db
```

**Docker:**

```bash
docker run --rm -p 3000:3000 \
  -v ./data:/app/data \
  writenotenow/db-mcp:latest \
  --transport http --port 3000 --server-host 0.0.0.0 \
  --oauth-enabled \
  --oauth-issuer http://keycloak:8080/realms/db-mcp \
  --oauth-audience db-mcp-server \
  --sqlite-native /app/data/database.db
```

### Configuration

| Variable                | Default | CLI Flag                 | Description                            |
| ----------------------- | ------- | ------------------------ | -------------------------------------- |
| `OAUTH_ENABLED`         | `false` | `--oauth-enabled`        | Enable OAuth 2.1 enforcement           |
| `OAUTH_ISSUER`          | —       | `--oauth-issuer`         | Authorization server URL               |
| `OAUTH_AUDIENCE`        | —       | `--oauth-audience`       | Expected token audience                |
| `OAUTH_JWKS_URI`        | —       | `--oauth-jwks-uri`       | JWKS URI (auto-discovered if omitted)  |
| `OAUTH_CLOCK_TOLERANCE` | `60`    | `--oauth-clock-tolerance`| Clock skew tolerance in seconds        |

### RFC Compliance

- **RFC 9728** — OAuth 2.0 Protected Resource Metadata
- **RFC 8414** — Authorization Server Metadata discovery
- **RFC 7591** — Dynamic Client Registration

---

## Access Control Scopes

| Scope            | Access Level                                                |
| ---------------- | ----------------------------------------------------------- |
| `full`           | All tools — read, write, admin, Code Mode                   |
| `read`           | Read-only tools (SELECT, schema, introspection, stats)      |
| `write`          | Read + write tools (INSERT, UPDATE, DELETE, migration)      |
| `admin`          | Full access including destructive operations and Code Mode  |
| `db:{name}`      | Restrict access to a specific database                      |
| `table:{db}:{t}` | Restrict access to a specific table within a database       |

### Per-Tool Scope Enforcement

Every tool is mapped to a scope. Tools within the `core` group default to `read` scope, but individual tools have scope overrides:

| Tool                   | Override Scope | Reason                     |
| ---------------------- | -------------- | -------------------------- |
| `sqlite_write_query`   | `write`        | Executes INSERT/UPDATE/DELETE |
| `sqlite_create_table`  | `write`        | DDL mutation                |
| `sqlite_create_index`  | `write`        | DDL mutation                |
| `sqlite_upsert`        | `write`        | Write operation             |
| `sqlite_batch_insert`  | `write`        | Write operation             |
| `sqlite_drop_table`    | `admin`        | Destructive                 |
| `sqlite_drop_index`    | `admin`        | Destructive                 |
| `sqlite_truncate`      | `admin`        | Destructive                 |

> **Fail-closed:** If a token lacks the required scope, the request is rejected with a 403 error. There is no fallback.

---

## Database Security

### SQL Injection Protection

- **Parameter binding** — all user-provided values are bound as parameters, never interpolated
- **Identifier sanitization** — table/column names are validated against `[a-zA-Z0-9_]` patterns and double-quoted
- **WHERE clause validation** — Unicode-normalized validation prevents injection through SQL-like characters
- **Read query enforcement** — `sqlite_read_query` rejects `INSERT`, `UPDATE`, `DELETE`, `DROP`, `CREATE`, `ALTER` statements
- **Path Traversal Prevention** — database exports, backups, dumps, and CSV imports enforce strict path boundaries preventing arbitrary file reads/writes. `ALLOWED_IO_ROOTS` enforces a sandbox using symlink-aware realpath resolution.

### Structured Error Handling

Every tool returns structured error responses — never raw exceptions:

```json
{
  "success": false,
  "error": "Table 'users' not found",
  "code": "TABLE_NOT_FOUND",
  "category": "VALIDATION_ERROR",
  "suggestion": "Use sqlite_list_tables to see available tables",
  "recoverable": true
}
```

The auto-refinement system maps generic SQLite error codes to specific categories with actionable suggestions, preventing AI agents from hallucinating recovery steps.

---

## Code Mode Security

Code Mode executes in a process-level V8 isolate with defense-in-depth protections:

| Protection                    | Description                                                                            |
| ----------------------------- | -------------------------------------------------------------------------------------- |
| **V8 code generation**        | `eval()` and `Function()` construction from strings disabled at V8 engine level        |
| **Frozen prototypes**         | 30+ built-in prototypes frozen to prevent prototype pollution                          |
| **Proxy nullified**           | `Proxy` constructor replaced to block Proxy-based escape vectors                       |
| **Blocked globals**           | `require`, `process`, `global`, `globalThis`, `module`, `exports` strictly undefined   |
| **Blocked timers**            | `setTimeout`, `setInterval`, `setImmediate` — no async scheduling                      |
| **Static pattern analysis**   | 29 regex rules reject dangerous patterns (`import()`, `__proto__`, `constructor.constructor`, etc.) |
| **Unicode escape blocking**   | `\u` and `\x` escape sequences blocked to prevent obfuscation                          |
| **Comment stripping**         | Code comments stripped before validation to prevent evasion                             |
| **RPC allowlist**             | Only authorized API methods are bridgeable through the MessagePort                     |
| **Hard timeout**              | Worker terminated if execution exceeds limit (default 30s)                             |
| **Result size cap**           | Output capped at `CODE_MODE_MAX_RESULT_SIZE` (default 10MB, max 50MB)                  |
| **Rate limiting**             | 10 executions per minute per client                                                    |
| **Sandbox pool**              | LRU pool of 10 sandboxes prevents memory exhaustion                                    |
| **Readonly enforcement**      | Proxy traps provide structured errors for stripped methods                              |

---

## HTTP Transport Security

| Protection                 | Description                                                             |
| -------------------------- | ----------------------------------------------------------------------- |
| **Security headers**       | CSP, X-Content-Type-Options, X-Frame-Options, Cache-Control, and more  |
| **CORS deny-all**          | No cross-origin requests unless `--cors-origins` explicitly set         |
| **Rate limiting**          | 100 requests/minute per IP (429 + Retry-After on exceed)               |
| **Body size limits**       | Configurable via `--max-body-bytes` (default 1MB)                       |
| **Slowloris protection**   | Configurable `MCP_REQUEST_TIMEOUT` and `MCP_HEADERS_TIMEOUT`           |
| **DNS rebinding guard**    | `validateHostHeader()` validates Host headers strictly                  |
| **HSTS**                   | Opt-in via `--enableHSTS` for HTTPS deployments                         |
| **Session ownership**      | Sessions bound to authenticated subjects                                |

---

## Docker Security

| Protection                | Description                                                        |
| ------------------------- | ------------------------------------------------------------------ |
| **Non-root execution**    | Container runs as unprivileged user                                |
| **Multi-stage build**     | Build-time dependencies excluded from runtime image                |
| **Build provenance**      | Cryptographic proof of build process (SLSA)                        |
| **SBOM**                  | Software Bill of Materials available                               |
| **Security scanning**     | Docker Scout blocks critical/high CVEs in CI pipeline              |
| **Volume mounting**       | Database files mounted as volumes — no data baked into image       |
| **SHA-pinned images**     | Available for supply chain security (`sha256-<digest>`)            |

### Supply Chain Security

For maximum supply chain integrity, pin images by digest:

```bash
# Multi-arch manifest (recommended)
docker pull writenotenow/db-mcp:sha256-<manifest-digest>

# Direct digest (maximum security)
docker pull writenotenow/db-mcp@sha256:<manifest-digest>
```

Find SHA tags at [Docker Hub](https://hub.docker.com/r/writenotenow/db-mcp/tags).

---

## Security Best Practices

### For Users

1. **Use OAuth** for any HTTP-exposed deployment — never expose unauthenticated HTTP endpoints
2. **Use Code Mode** with `admin` scope — Code Mode requires admin permissions via OAuth
3. **Pin Docker images** by SHA digest in production
4. **Enable audit logging** (`--audit-log`) for all production deployments
5. **Set CORS origins** explicitly — don't use wildcards
6. **Mount databases read-only** when write access isn't needed (`-v ./data:/app/data:ro`)

### For Developers

1. **Use parameter binding** — never interpolate user input into SQL
2. **Validate at boundaries** — all external input validated via Zod schemas
3. **Return structured errors** — use `formatHandlerError()`, never throw raw exceptions
4. **Report vulnerabilities** — follow the [Security Policy](https://github.com/neverinfamous/db-mcp/blob/main/SECURITY.md), email **admin@adamic.tech**

---

## Keycloak Integration

For Keycloak setup with proper realm, client, and scope configuration, see the [Keycloak Setup Guide](https://github.com/neverinfamous/db-mcp/blob/main/docs/KEYCLOAK_SETUP.md).

---

## Related

- **[Audit Trail](Audit-Trail)** — JSONL audit logging with OAuth identity tracking
- **[HTTP Transport](HTTP-Transport)** — Transport security configuration
- **[Code Mode](Code-Mode)** — V8 isolate security model
- **[Troubleshooting](Troubleshooting)** — OAuth debugging
