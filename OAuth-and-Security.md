# OAuth & Security

db-mcp provides enterprise-grade security with OAuth 2.1 authentication, granular scope-based access control, hardened Code Mode sandboxing, and comprehensive HTTP transport protections.

---

## OAuth 2.1 Authentication

### Enabling OAuth

**CLI:**

```bash
node dist/cli.js \
  --transport http --port 3000 \
  --allowed-io-roots "$(pwd)/data" \
  --oauth-enabled \
  --oauth-issuer http://localhost:8080/realms/db-mcp \
  --oauth-audience db-mcp-server \
  --sqlite-native ./database.db
```

**Docker:**

```bash
docker run --rm -p 3000:3000 \
  -e FORCE_IN_MEMORY_RATE_LIMIT=true \
  -v ./data:/app/data \
  writenotenow/db-mcp:latest \
  --transport http --port 3000 --server-host 0.0.0.0 \
  --allowed-io-roots /app/data \
  --oauth-enabled \
  --oauth-issuer https://auth.example.com/realms/db-mcp \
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
| `OAUTH_CLOCK_TOLERANCE` | `30`    | `--oauth-clock-tolerance`| Clock skew tolerance in seconds        |

### RFC Compliance

- **RFC 9728** — OAuth 2.0 Protected Resource Metadata
- **RFC 8414** — Authorization Server Metadata discovery (SSRF-guarded)
- **RFC 7591** — Authorization server `registration_endpoint` metadata discovery and TypeScript types (no client registration endpoint or flow is implemented)

---

## Access Control Scopes

| Scope            | Access Level                                                |
| ---------------- | ----------------------------------------------------------- |
| `full`           | All tools — read, write, admin, Code Mode                   |
| `read`           | Read-only tools (SELECT, schema reads, introspection, stats, performance, monitoring, `transaction_status`, and `readonly: true` Code Mode) |
| `write`          | Read + write tools (INSERT, UPDATE, DELETE, `migration_init`/`migration_record`, and read/write Code Mode) |
| `admin`          | Full access including destructive/DDL/audit operations and unrestricted Code Mode |

### Per-Tool Scope Enforcement

Every tool is mapped to a scope. Tools within the `core` group default to `read` scope, with explicit write/admin overrides (and destructive/alter/trigger/view schema DDL and audit tools gated behind `admin`):

| Tool                        | Override Scope | Reason                               |
| --------------------------- | -------------- | ------------------------------------ |
| `sqlite_write_query`        | `write`        | Executes INSERT/UPDATE/DELETE        |
| `sqlite_upsert`             | `write`        | Write operation (`core`)             |
| `sqlite_batch_insert`       | `write`        | Write operation (`core`)             |
| `sqlite_truncate`           | `write`        | Table data clear (`core`)            |
| `sqlite_conditional_update` | `write`        | OCC row write (`core`)               |
| `sqlite_enable_versioning`  | `admin`        | Adds `_version` + trigger (`core`)   |
| `sqlite_disable_versioning` | `admin`        | Drops `_version` + trigger (`core`)  |
| `sqlite_transaction_status` | `read`         | Read-only transaction state          |
| `sqlite_create_table`       | `write`        | Table creation (`schema` / DDL)      |
| `sqlite_create_index`       | `write`        | Index creation (`schema` / DDL)      |
| `sqlite_drop_table`         | `admin`        | Destructive DDL (`schema`)           |
| `sqlite_drop_index`         | `admin`        | Destructive DDL (`schema`)           |
| `sqlite_audit_*`            | `admin`        | Audit backup/search tools            |

> [!IMPORTANT]
> **Fail-closed:** If a token lacks the required scope, the request is rejected (HTTP `403` / MCP scope error) and hidden from `tools/list`, `resources/list`, `resources/templates/list`, and `prompts/list` via protocol patches (while `resources/read` and `prompts/get` fail closed). There is no fallback.

---

## Database Security

### SQL Injection Protection

- **Parameter binding** — all user-provided values are bound as parameters, never interpolated
- **Identifier sanitization** — table/column names are validated against `[a-zA-Z0-9_]` patterns and double-quoted
- **WHERE clause validation** — Unicode-normalized validation prevents injection through SQL-like characters
- **Read query enforcement** — `sqlite_read_query` rejects `INSERT`, `UPDATE`, `DELETE`, `DROP`, `CREATE`, `ALTER` statements
- **Path Traversal Prevention** — `getUnsafeWin32PathReason()`, `assertSafeIoPath()`, and `validateSameDirPath()` reject Win32 device/UNC/ADS paths, reserved device names (`CON`, `PRN`, `AUX`, `NUL`, `COM1..9`, `LPT1..9`), and percent-encoded traversal/separators (`%2e%2e`, `%2f`, `%5c`, `%00`) using symlink-aware `resolveRealpath` validation against `ALLOWED_IO_ROOTS`.
- **Mutating SpatiaLite Function Guards** — Read-only queries reject `MUTATING_SPATIALITE_FUNCTIONS`, and authenticated write queries require `admin` or `full` scope (`DB_ADMIN_REQUIRED`) for DDL, `PRAGMA`, or mutating SpatiaLite functions.
- **`pragma_database_list` Scope Gating & Path Redaction** — Direct SQL references to `pragma_database_list` require `admin` or `full` scope when authenticated (`DB_ADMIN_REQUIRED`), while `PRAGMA database_list` / `sqlite_pragma_database_list` redact host file paths (`<redacted>`) for authenticated non-admin/non-full callers.
- **Prompt Injection Sanitization** — `sanitizePromptInjection()` escapes LLM control/fence tags and redacts external Markdown links/images across tool outputs, resources, prompts, audit tools, and Code Mode results.

### Structured Error Handling

Every tool returns structured error responses — never raw exceptions:

```json
{
  "success": false,
  "error": "Table 'users' not found",
  "code": "TABLE_NOT_FOUND",
  "category": "resource",
  "suggestion": "Use sqlite_list_tables to see available tables",
  "recoverable": false
}
```

The auto-refinement system maps generic SQLite error codes to specific categories with actionable suggestions, preventing AI agents from hallucinating recovery steps.

---

## Code Mode Security

Code Mode executes in a process-level V8 isolate with defense-in-depth protections:

| Protection                    | Description                                                                            |
| ----------------------------- | -------------------------------------------------------------------------------------- |
| **AST & pattern codegen guard** | `eval()` and `Function()` construction from strings are blocked by Acorn AST inspection and static pattern validation |
| **Strict mode & null proto**  | `"use strict";` execution, `Object.create(null)` namespaces, unawaited Promise tagging |
| **Isolated V8 heaps**         | `isolated-vm` enforces separate V8 isolate heaps per execution context                 |
| **Proxy nullified**           | `Proxy` constructor replaced to block Proxy-based escape vectors                       |
| **Blocked globals**           | `require`, `process`, `module`, `exports` strictly undefined (`global`/`globalThis` blocked by AST/pattern validation) |
| **Blocked timers**            | `setTimeout`, `setInterval`, `setImmediate` — no async scheduling                      |
| **Static pattern analysis**   | 31 regex rules reject dangerous patterns (`import()`, `__proto__`, `constructor.constructor`, etc.) |
| **Unicode escape blocking**   | `\u` and `\x` escape sequences blocked to prevent obfuscation                          |
| **Comment stripping**         | Code comments stripped before validation to prevent evasion                             |
| **RPC allowlist**             | Only authorized API methods are bridgeable via private lexical-closure C++ `Reference` |
| **Hard timeout**              | V8 isolate CPU timeout plus host wall-clock promise guard (500ms–30s, default 30s)     |
| **Result size cap**           | Output capped at 10MB (`maxResultSize` in `SecurityConfig`)                            |
| **Rate limiting**             | 60 executions per minute per client (enforced prior to code AST validation; configurable via `MCP_CODEMODE_RATE_LIMIT`, max `10,000`; `NODE_ENV=production` requires `REDIS_URL` or `FORCE_IN_MEMORY_RATE_LIMIT=true`) |
| **Sandbox pool**              | Concurrency-capped pool (`10` max, `2` warm idle) prevents memory exhaustion           |
| **Readonly enforcement**      | `readonly` / `readOnly` / `read_only` OR barrier returns structured `CODEMODE_READONLY_VIOLATION` responses |

---

## HTTP Transport Security

| Protection                 | Description                                                             |
| -------------------------- | ----------------------------------------------------------------------- |
| **Security headers**       | CSP, X-Content-Type-Options, X-Frame-Options, Cache-Control, and more  |
| **CORS deny-all**          | No cross-origin requests unless `corsOrigins` (`HttpTransportConfig`) is explicitly configured; wildcard patterns parse strict `URL.hostname` |
| **Rate limiting**          | 100 requests/minute per IP (`429` + `Retry-After` on exceed; `NODE_ENV=production` requires `REDIS_URL` or `FORCE_IN_MEMORY_RATE_LIMIT=true`) |
| **Body size limits**       | Configurable via `maxBodyBytes` (`HttpTransportConfig`, default 1MB)   |
| **Slowloris protection**   | Fixed HTTP & stdio `/metrics` timeouts (`120s` request, `65s` keep-alive, `66s` headers) |
| **DNS rebinding guard**    | `setupHostValidation()` rejects missing/malformed `Host` headers (`@/?#\`) |
| **SSRF fetch guards**      | JWKS and RFC 8414 discovery enforce DNS/IP blocking, `redirect: "error"`, and 1 MB size cap |
| **JWT exp & GET/HEAD auth**| Mandatory finite `exp` claim required; public path bypass scoped to `GET`/`HEAD` only |
| **HSTS**                   | Opt-in via `--enable-hsts` (`MCP_ENABLE_HSTS=true`) for HTTPS deployments |
| **Session ownership & cap**| Sessions bound to `req.auth.sub`, capped at `MAX_SESSIONS_PER_PRINCIPAL = 50` |

---

## Docker Security

| Protection                | Description                                                        |
| ------------------------- | ------------------------------------------------------------------ |
| **Non-root execution**    | Container runs as unprivileged user                                |
| **Multi-stage build**     | Build-time dependencies excluded from runtime image                |
| **Build provenance**      | Cryptographic proof of build process (SLSA)                        |
| **SBOM**                  | Software Bill of Materials available                               |
| **Security scanning**     | CI pipeline blocks fixable critical/high/medium/low CVEs (Docker Scout & Trivy) |
| **Volume mounting**       | Database files mounted as volumes — no data baked into image       |
| **SHA-pinned images**     | Available for supply chain security (`@sha256:<digest>`)           |

### Supply Chain Security

For maximum supply chain integrity, pin images by digest:

```bash
# Multi-arch manifest digest (recommended)
docker pull writenotenow/db-mcp@sha256:<manifest-digest>

# Commit-pinned tag
docker pull writenotenow/db-mcp:sha-<short-git-sha>
```

Find SHA tags at [Docker Hub](https://hub.docker.com/r/writenotenow/db-mcp/tags).

---

## Security Best Practices

### For Users

1. **Use OAuth** for any HTTP-exposed deployment — never expose unauthenticated HTTP endpoints
2. **Scope Code Mode safely** — `read`-scoped tokens force `readonly: true`, `write` allows read/write, and `admin`/`full` allows all operations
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

For a `db-mcp` server configuration file (`--config`) showing how to connect `db-mcp` to a Keycloak OAuth 2.1 identity provider, see [`config/db-mcp.keycloak.example.json`](https://github.com/neverinfamous/db-mcp/blob/main/config/db-mcp.keycloak.example.json). The example was reviewed against Keycloak 26.x.

**Keycloak notes (26.6+):**

- Add an **Audience mapper** to the client (Client → Client scopes → dedicated scope → Add mapper → Audience) so tokens carry `aud: db-mcp-server`.
- `start-dev` binds to `localhost` by default; add `--http-host=0.0.0.0` when Keycloak runs in a container.
- Keycloak's default clock skew for not-before checks is now 10 seconds; `clockTolerance: 60` in the example remains appropriate.

---

## Related

- **[Audit Trail](Audit-Trail)** — JSONL audit logging with OAuth identity tracking
- **[HTTP Transport](HTTP-Transport)** — Transport security configuration
- **[Code Mode](Code-Mode)** — V8 isolate security model
- **[Troubleshooting](Troubleshooting)** — OAuth debugging
