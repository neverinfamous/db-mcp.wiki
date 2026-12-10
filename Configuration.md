# Configuration Reference

This page details the Command Line Interface (CLI) flags and Environment Variables available for configuring db-mcp.

## Command Line Interface (CLI)

The db-mcp server can be started with various options. CLI flags override corresponding environment variables.

### Transport Options

| Flag | Purpose |
| ---- | ------- |
| `--transport`, `-t <type>` | Transport type: `stdio` (default) or `http` (serves Streamable HTTP `/mcp`) |
| `--port`, `-p <port>` | HTTP transport port (default: `3000`) or stdio Prometheus `/metrics` listener port (default: `3105`) |
| `--server-host <host>` | Host/IP to bind to (default: `127.0.0.1` for both HTTP and stdio `/metrics`) |
| `--stateless` | Use stateless HTTP mode (no session management or `GET /mcp` notification stream) |
| `--enable-hsts` | Enable HSTS header (use when behind HTTPS) |

### Authentication Options

| Flag | Purpose |
| ---- | ------- |
| `--no-auth-enforcement` | Explicitly bypass auth enforcement for HTTP |
| `--oauth-enabled`, `-o` | Enable OAuth 2.1 authentication |
| `--oauth-issuer <url>` | Authorization server URL (issuer) |
| `--oauth-audience <aud>` | Expected token audience |
| `--oauth-jwks-uri <url>` | JWKS URI (auto-discovered from issuer if not set) |
| `--oauth-clock-tolerance <seconds>` | Clock tolerance in seconds (default: `30`) |

### Database Options

| Flag | Purpose |
| ---- | ------- |
| `--sqlite <path>` | Add SQLite database (WASM/sql.js backend) |
| `--sqlite-native <path>` | Add SQLite database (native/better-sqlite3 backend) |
| `--encryption-key <key>` | SQLCipher encryption key (native only) |

### Extension Options (Native only)

| Flag | Purpose |
| ---- | ------- |
| `--csv` | Load CSV extension for CSV virtual tables |
| `--spatialite` | Load SpatiaLite extension for GIS capabilities |

### Security Options

| Flag | Purpose |
| ---- | ------- |
| `--allowed-io-roots <paths>` | JSON array or comma-separated list of absolute paths allowed for IO operations. **Required for HTTP transport.** |

### Audit Options

| Flag | Purpose |
| ---- | ------- |
| `--audit-log <path>` | Enable audit logging (SQLite `SystemDb` file path, or `stderr` for JSONL) |
| `--audit-redact` / `--audit-no-redact` | Enable (`default`) or disable argument redaction in audit entries |
| `--audit-reads` | Also log read-scoped tool invocations in `audit_logs` (tool metrics record regardless) |
| `--audit-backup` | Enable pre-mutation DDL snapshots |
| `--audit-backup-data` | Include sample data rows in snapshots |

### Server Options

| Flag | Purpose |
| ---- | ------- |
| `--help`, `-h` | Show help |
| `--config`, `-c <path>` | Load configuration from YAML/JSON file |
| `--dry-run` | Print the resolved configuration and exit (or use `db-mcp config dump`) |
| `--server-name <name>` | Server name (default: `db-mcp`) |
| `--server-version <version>` | Server version |
| `--metrics-export <type>` | Export Prometheus metrics at `/metrics` in both `http` and `stdio` modes (`prometheus`) |
| `--tool-filter <filter>` | Tool filter string (shortcuts or groups) |

### Global Options & Subcommands

Global flags apply across commands: `--debug`, `--verbose`, `-q, --quiet`, `--log-level <level>`, `--json`, and `-V, --version`.

Available subcommands (with `start` as the default command):

| Command | Subcommands / Key Options | Purpose |
| ------- | ------------------------- | ------- |
| `start` | `[options]` | Start the `db-mcp` server (default) |
| `init` | `-y, --yes`, `-f, --force`, `--dry-run` | Interactive wizard to create `db-mcp.config.json` |
| `doctor` / `check` | `-c, --config`, `--json` | Validate current configuration and database accessibility |
| `auth` | `generate` (`generate-token`), `status [-c]` | Generate bearer tokens or inspect configured auth mode |
| `config` | `dump [-c]`, `validate [-c]`, `set [-c]`, `init` | Inspect, validate, or update configuration files |

---

## Configuration Files

When `--config` / `-c <path>` is omitted, `db-mcp` auto-discovers configuration in the current working directory in this order (first match wins): `package.json` (under `"db-mcp"`), `.db-mcprc.json`, `.db-mcprc.yaml`, `.db-mcprc.yml`, `db-mcp.config.json`, `db-mcp.config.yaml`, `db-mcp.config.yml`. Only `.json`, `.yaml`, and `.yml` files are accepted, and symbolic links are rejected.

Top-level schema keys: `$schema`, `name`, `version`, `transport`, `port`, `host`, `databases` (max 1 entry), `oauth`, `authToken`, `toolFilter`, `statelessHttp`, `enableHSTS`, `audit`, `noAuthEnforcement`, `metricsExport`, and `allowedIoRoots`. See [`db-mcp.config.example.yaml`](https://github.com/neverinfamous/db-mcp/blob/main/db-mcp.config.example.yaml) for a complete example.

---

## Environment Variables

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `MCP_HOST` | `127.0.0.1` | Host/IP to bind to (fallback: `HOST`; CLI: `--server-host`) |
| `SQLITE_DATABASE` | — | SQLite database path — selects the WASM backend by default (fallback: `SQLITE_PATH`; CLI: `--sqlite`; use `--sqlite-native` or config file for native) |
| `DB_ENCRYPTION_KEY` | — | SQLCipher encryption key (CLI: `--encryption-key`) (Native only) |
| `DB_MCP_TOOL_FILTER` | — | Tool filter string (fallback: `TOOL_FILTER`; CLI: `--tool-filter`) |
| `METRICS_EXPORT` | — | Export Prometheus `/metrics` on HTTP or stdio `--port` (CLI: `--metrics-export`) |
| `OAUTH_ENABLED` | `false` | Enable OAuth 2.1 (CLI: `--oauth-enabled`) |
| `OAUTH_ISSUER` | — | Authorization server URL (CLI: `--oauth-issuer`) |
| `OAUTH_AUDIENCE` | — | Expected token audience (CLI: `--oauth-audience`) |
| `OAUTH_JWKS_URI` | — | JWKS URI, auto-discovered if omitted (CLI: `--oauth-jwks-uri`) |
| `OAUTH_CLOCK_TOLERANCE` | `30` | Clock tolerance in seconds (CLI: `--oauth-clock-tolerance`) |
| `MCP_AUTH_TOKEN` | — | Static bearer token for HTTP `/mcp` & `/metrics` auth (min 32 chars recommended; keeps `GET`/`HEAD` `/health` & `/` public) |
| `ALLOW_HTTP_JWKS` | `false` | Allow plain HTTP for non-loopback OAuth JWKS URIs (testing only) |
| `ALLOW_HTTP_DISCOVERY` | `false` | Allow plain HTTP for non-loopback OAuth issuer discovery (testing only) |
| `MCP_ENABLE_HSTS` | `false` | Enable HSTS header |
| `NO_AUTH_ENFORCEMENT` | `false` | Bypass auth enforcement |
| `MCP_ALLOW_INSECURE_NON_LOOPBACK` | `false` | Dev-only opt-in to bind unauthenticated HTTP to non-loopback hosts (e.g., `0.0.0.0`) |
| `MCP_ALLOW_UNAUTHENTICATED_METRICS` | `false` | Opt-in required to bind unauthenticated stdio `/metrics` listener to non-loopback hosts (e.g., `0.0.0.0`) |
| `LOG_LEVEL` | `info` | Log verbosity: `debug`, `info`, `notice`, `warning`, `error`, `critical`, `alert`, `emergency` |
| `METADATA_CACHE_TTL_MS` | `30000` | Schema cache TTL in ms (auto-invalidated on DDL operations) |
| `MCP_RATE_LIMIT_MAX` | `100` | Max requests/minute per IP (HTTP transport) |
| `MCP_CODEMODE_RATE_LIMIT` | `60` | Max Code Mode executions/minute |
| `REDIS_URL` | — | Optional Redis URL for distributed HTTP & Code Mode rate limiting |
| `FORCE_IN_MEMORY_RATE_LIMIT` | `false` | Explicitly opt into in-memory HTTP & Code Mode rate limiting when `NODE_ENV=production` without `REDIS_URL` |
| `ALLOWED_HOSTS` | — | Comma-separated Host header allowlist for HTTP transport and stdio `/metrics` listener (when unset on `0.0.0.0` stdio `/metrics` with `MCP_ALLOW_UNAUTHENTICATED_METRICS=true`, loopback, `host.docker.internal`, and RFC1918 private IPv4 literals are allowed) |
| `CSV_EXTENSION_PATH` | — | Custom path to CSV extension binary (native only) |
| `SPATIALITE_PATH` | — | Custom path to SpatiaLite extension binary (native only) |
| `ALLOWED_IO_ROOTS` | — | JSON array or comma-separated list of absolute paths allowed for IO operations (**Required for HTTP transport**) |
| `AUDIT_LOG` | — | SQLite `SystemDb` file path, or `stderr` for JSONL (CLI: `--audit-log`) |
| `AUDIT_REDACT` | `true` | Redact tool arguments from audit entries (CLI: `--audit-no-redact`) |
| `AUDIT_READS` | `false` | Also log read-scoped tool invocations (CLI: `--audit-reads`) |
| `AUDIT_BACKUP` | `false` | Enable pre-mutation DDL snapshots (CLI: `--audit-backup`) |
| `AUDIT_BACKUP_DATA` | `false` | Include sample data rows in snapshots (CLI: `--audit-backup-data`) |
| `NODE_ENV` | — | Set to `production` to enforce strict HTTP auth and require `REDIS_URL` (unless `FORCE_IN_MEMORY_RATE_LIMIT=true`) |
| `CI` / `NONINTERACTIVE` | — | Disables interactive CLI prompts (e.g., `db-mcp init` requires `--yes` when set) |
