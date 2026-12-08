# Audit Trail

`db-mcp` includes a built-in structured audit trail with per-call token estimates, OAuth identity, timing, and outcome. Write/admin tools are always logged; read-scoped tools can be opted in via `--audit-reads`. Audit entries persist either to a WAL-mode **SQLite `SystemDb` sidecar** (`--audit-log ./audit.db`) or as newline-delimited **JSONL** to `stderr` (`--audit-log stderr`).

---

## Enabling

**CLI flags (SQLite `SystemDb` file mode):**

```bash
node dist/cli.js --audit-log ./audit.db --sqlite-native ./database.db

# Disable argument redaction (include raw tool arguments)
node dist/cli.js --audit-log ./audit.db --audit-no-redact --sqlite-native ./database.db
```

**Environment variables:**

| Variable             | Default    | Description                                                    |
| -------------------- | ---------- | -------------------------------------------------------------- |
| `AUDIT_LOG`          | —          | SQLite `SystemDb` file path, or `stderr` (JSONL) to enable     |
| `AUDIT_REDACT`       | `true`     | Redact tool arguments from entries (default: on)               |
| `AUDIT_READS`        | `false`    | Log read-scoped tool calls (compact entries)                   |

**Docker:**

```bash
docker run --rm -p 3000:3000 \
  -e MCP_AUTH_TOKEN=replace-me \
  -e FORCE_IN_MEMORY_RATE_LIMIT=true \
  -v ./data:/app/data \
  writenotenow/db-mcp:latest \
  --transport http --port 3000 --server-host 0.0.0.0 \
  --allowed-io-roots /app/data \
  --audit-log /app/data/audit.db \
  --sqlite-native /app/data/database.db
```

---

## Container Mode (stderr)

For Docker, Kubernetes, and orchestrated environments, route audit entries directly to the container log stream:

```bash
--audit-log stderr
# or
AUDIT_LOG=stderr
```

The orchestrator (Docker log driver, Kubernetes Fluentd/Fluentbit, CloudWatch Logs, etc.) captures stderr JSONL natively without opening a `SystemDb` file.

---

## Entry Schema (`stderr` JSONL & `SystemDb` `audit_logs`)

Each entry contains the following structured fields (emitted as JSONL lines in `stderr` mode, or stored as columns in the `audit_logs` SQLite table in file mode):

```json
{
  "timestamp": "2026-05-30T12:00:00.000Z",
  "requestId": "75e9f60f-aad0-4519-81db-e0a79a57dd0e",
  "tool": "sqlite_write_query",
  "category": "write",
  "scope": "write",
  "user": "jane@example.com",
  "scopes": ["read", "write"],
  "durationMs": 3,
  "success": true,
  "args": {},
  "tokenEstimate": 42
}
```

### Field Reference

| Field           | Type                   | Description                                        |
| --------------- | ---------------------- | -------------------------------------------------- |
| `timestamp`     | ISO 8601 string        | UTC timestamp of the invocation                    |
| `requestId`     | UUID string            | Correlation ID for the MCP request                 |
| `tool`          | string                 | MCP tool name (e.g., `sqlite_write_query`)         |
| `category`      | `read`/`write`/`admin` | Derived from the tool's OAuth scope group (schema union also includes `auth`/`error`) |
| `scope`         | string                 | Required OAuth scope for this tool                 |
| `user`          | string or null         | OAuth `sub` claim (null for reads and no-OAuth)    |
| `scopes`        | string[]               | OAuth scopes granted to the caller                 |
| `durationMs`    | number                 | Execution time in milliseconds                     |
| `success`       | boolean                | Whether the tool completed without error           |
| `error`         | string?                | Error message (present only on failure)            |
| `backup`        | string?                | Relative path to pre-mutation snapshot (when `--audit-backup` triggers a snapshot) |
| `args`          | object?                | Tool input arguments (omitted when redacted)       |
| `tokenEstimate` | number?                | Estimated output token count (~3 bytes/token JSON, ~3.5 SQL, ~4 text) |

---

## Which Tools Are Logged?

Write and admin tools are **always** logged (`sqlite_execute_code` is also always logged via `ALWAYS_AUDITED_TOOLS` — emitting `read` entries with caller `user`, `scopes`, and redacted `args` preserved when `readonly: true` or caller scopes are read-only, even with `--audit-reads` off, and full `write` entries otherwise). Read-scoped tools are logged only when `--audit-reads` (or `AUDIT_READS=true`) is enabled.

| Scope   | Groups / Tools                                                              | Logged?                      |
| ------- | --------------------------------------------------------------------------- | ---------------------------- |
| `read`  | read-only `core`, `json`, `text`, `stats`, `vector`, `geo`, `introspection`, `performance`, `monitoring`, `transaction_status`, **schema** (`list_tables`, `describe_table`, `get_indexes`, `list_triggers`, `list_constraints`, `generate_series`, `list_views`), **migration** (`migration_history`, `migration_status`), and read-only `admin` (`dbstat`, `pragma_database_list`, `pragma_table_info`, `index_stats`, `list_virtual_tables`, `virtual_table_info`) | ⚡ Opt-in (`--audit-reads`) |
| `write` | `transactions` (mutating), migration (`init`, `record`), **core write** (`write_query`, `upsert`, `batch_insert`, `truncate`, `conditional_update`), `schema` (`create_table`, `create_index`), mutating `json` (9 tools), `text` (`text_replace`, `fts_create`), `vector` (4 tools), `geo` (3 tools) | ✅ Always |
| `admin` | mutating `admin` (incl. `create_rtree_table` / `create_series_table`), `enable_versioning`/`disable_versioning`, `migration_apply`/`migration_rollback`, `spatialite_load`/`fts_rebuild`, **schema destructive** (`drop_table`, `drop_index`, `drop_view`, `create_view`, trigger/alter DDL tools) | ✅ Always |
| `read`* | **codemode** (`sqlite_execute_code` requires `read`; `read`-only tokens force `readonly: true`, while inner calls enforce their own `read`/`write`/`admin` scopes) | ✅ Always (`ALWAYS_AUDITED_TOOLS`) |

Read entries are **compact** — `args`, `user`, and `scopes` are omitted to keep per-entry size small.

---

## Agent Access (`sqlite://audit`)

When audit logging is enabled, the `sqlite://audit` [resource](Resources-and-Prompts) (`text/yaml`) exposes the last 50 audit entries, backup statistics, and a `_meta.tokenEstimate` summary (requires `admin` or `full` OAuth scope when OAuth is enabled):

```yaml
entries:
  - tool: sqlite_write_query
    durationMs: 3
    success: true
    tokenEstimate: 42
stats:
  totalEntries: 47
_meta:
  tokenEstimate: 310
```

Agents can also query structured history directly via the `sqlite_audit_search` tool (when `--audit-log` is configured; requires `admin` or `full` OAuth scope when OAuth is enabled).

---

## Persistence & Log Management

- **SQLite `SystemDb` Mode (`--audit-log ./audit.db`)**: Writes structured rows to `audit_logs` (and periodic telemetry snapshots to `metrics_snapshots`) in WAL mode, automatically encrypted via SQLCipher when `DB_ENCRYPTION_KEY` is set. While enabled, `MetricsRegistry` polls `audit_logs` every 1 second (`syncFromDb`, deduplicated by `requestId`) to aggregate cross-process and `stdio` telemetry cleanly (see [Observability](Observability)).
- **Container `stderr` Mode (`--audit-log stderr`)**: Streams JSONL directly to standard error so your container runtime (`json-file` `max-size` / `max-file`, Fluentbit, Alloy, Datadog) manages log rotation.

---

## Backup Snapshots

Pre-mutation DDL snapshots automatically capture the state of database objects before destructive operations. This enables point-in-time recovery and schema drift detection.

### Enabling

```bash
# Enable audit log + backup snapshots
node dist/cli.js --audit-log ./audit.db --audit-backup --sqlite-native ./database.db

# Also capture sample data
node dist/cli.js --audit-log ./audit.db --audit-backup --audit-backup-data --sqlite-native ./database.db
```

| Variable                     | Default    | Description                                |
| ---------------------------- | ---------- | ------------------------------------------ |
| `AUDIT_BACKUP`               | `false`    | Enable pre-mutation snapshots              |
| `AUDIT_BACKUP_DATA`          | `false`    | Include sample data rows in snapshots (capped at `LIMIT 100` rows per table and skipped when database size exceeds 50 MB by default, configurable via `backup.maxDataSizeBytes`) |

### Snapshotted Tools

Snapshots are triggered automatically before destructive schema/import tools:

| Tool                      | Snapshot Type             |
| ------------------------- | ------------------------- |
| `sqlite_drop_table`       | Table DDL (+ sample data) |
| `sqlite_drop_index`       | Index DDL                 |
| `sqlite_drop_view`        | View DDL                  |
| `sqlite_create_csv_table` | Target table DDL (+ data) |
| `sqlite_backup`           | File backup target marker |

### Backup & Audit Management Tools

Six audit tools (registered alongside `sqlite_server_config` as 7 server-level admin tools outside `TOOL_GROUPS`) provide agent access to backup snapshots and audit history:

| Tool                        | Description                                                     |
| --------------------------- | --------------------------------------------------------------- |
| `sqlite_audit_list_backups` | List all available schema audit snapshots                       |
| `sqlite_audit_get_backup`   | Retrieve the contents of a specific snapshot                    |
| `sqlite_audit_diff_backup`  | Compare a snapshot against the live schema                      |
| `sqlite_audit_restore_backup`| Restore schema from a snapshot (supports dry-run)              |
| `sqlite_audit_cleanup`      | Enforce retention policy and remove expired snapshots           |
| `sqlite_audit_search`       | Search and filter structured audit logs                         |

### Retention

Invoke `sqlite_audit_cleanup` to enforce the configured age (`maxAgeDays`) and count (`maxCount`) retention limits. The oldest snapshots exceeding either limit are deleted first (with deterministic filename tie-breaking).

---

## Log Shipping (`--audit-log stderr`)

In `--audit-log stderr` mode, JSONL output is compatible with standard log aggregation platforms:

| Platform               | Method                                           |
| ---------------------- | ------------------------------------------------ |
| **Datadog**            | Container log autodiscovery (`com.datadoghq.ad.logs`) |
| **Grafana Loki**       | Grafana Alloy Docker/file log source             |
| **Elastic/ELK**        | Filebeat JSONL input                             |
| **Splunk**             | Universal Forwarder or HEC (JSON)                |
| **CloudWatch Logs**    | `awslogs` Docker log driver (stderr mode)        |
| **Fluentd/Fluentbit**  | `tail` plugin with JSON parser                   |

---

## Audit Identity

When OAuth is enabled with audit logging, write/admin audit entries capture the authenticated user (`claims.sub`) and granted scopes — providing a forensic trail linking mutations to identities.

---

## Related

- **[Observability](Observability)** — Prometheus metrics, OpenTelemetry, and `SystemDb` snapshots
- **[OAuth & Security](OAuth-and-Security)** — Scope definitions and access control
- **[Resources & Prompts](Resources-and-Prompts)** — `sqlite://audit` resource
- **[Code Mode](Code-Mode)** — Sandboxed execution and scope enforcement
- **[Tool Reference](Tool-Reference)** — Full tool list with scope groups
