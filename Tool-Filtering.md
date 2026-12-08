# Tool Filtering

AI-enabled IDEs like Cursor have tool limits. With 188 total MCP tools (177 domain group tools) in the native backend, use **shortcuts** or **groups** to enable only what you need (`-codemode`, `-all`, or any negated shortcut such as `-starter` exclude `codemode` as well).

---

## Recommended Configuration

**Code Mode** (`--tool-filter codemode`) is the recommended default — a single tool that provides access to all capabilities through sandboxed JavaScript:

```json
{
  "args": ["--tool-filter", "codemode"]
}
```

If you prefer individual tool calls, use a shortcut or custom group combination.

---

## Shortcuts (Predefined Bundles)

> [!NOTE]
> Native includes FTS5 (5), transactions (8), and SpatiaLite (7) not available in WASM. Window functions (6) work on both backends (`sqlite_window_*` on Native; `sqlite_stats_window*` on WASM).

| Shortcut     | WASM    | Native  | + Built-in | What's Included                          |
| ------------ | ------- | ------- | ---------- | ---------------------------------------- |
| `starter`    | **54**  | **54**  | +4         | Core, Schema, JSON                       |
| `analytics`  | 33      | 33      | +4         | Core, Stats                              |
| `search`     | 39      | 44      | +4         | Core, Text, Vector                       |
| `spatial`    | 28      | 35      | +4         | Core, Geo, Vector                        |
| `dev-schema` | 45      | 45      | +4         | Core, Schema, Introspection, Migration   |
| `minimal`    | 13      | 13      | +4         | Core only                                |
| `full`       | 157     | 177     | +4         | Everything enabled (+ up to 7 server/audit tools = 168 WASM / 188 Native max) |

---

## Tool Groups

> [!NOTE]
> +4 built-in tools (`server_info`, `server_health`, `list_adapters`, `sqlite_execute_code`) are injected unless excluded (e.g., `-codemode`, `-all`, `-starter`). Up to 7 server-level admin/audit tools also register when `admin` is enabled (`sqlite_server_config` always, `sqlite_audit_search` with `--audit-log`, and 5 `sqlite_audit_*` backup tools with `--audit-log --audit-backup`), making the maximum MCP tool count **188 Native / 168 WASM**.

| Group           | WASM | Native | + Built-in | Description                                  |
| --------------- | ---- | ------ | ---------- | -------------------------------------------- |
| `core`          | 13   | 13     | +4         | Queries, upsert, batch insert, OCC versioning |
| `schema`        | 16   | 16     | +4         | Tables, indexes, triggers, constraints, views |
| `json`          | 25   | 25     | +4         | JSON/JSONB operations, analysis              |
| `text`          | 15   | 20     | +4         | Text processing + FTS5 + hybrid search       |
| `stats`         | 20   | 20     | +4         | Descriptive, inference, window functions     |
| `vector`        | 11   | 11     | +4         | Vector storage, similarity search            |
| `admin`         | 26   | 26     | +4         | DB maintenance, backup, virtual tables, PRAGMA |
| `transactions`  | 0    | 8      | +4         | Commit, rollback, savepoints (Native only)   |
| `geo`           | 4    | 11     | +4         | Geospatial + SpatiaLite (Native only)        |
| `introspection` | 10   | 10     | +4         | Schema mapping, FK graph, analysis           |
| `migration`     | 6    | 6      | +4         | Schema migration tracking (opt-in)           |
| `performance`   | 6    | 6      | +4         | Query explain, anomaly and bloat detection   |
| `monitoring`    | 5    | 5      | +4         | Active locks, WAL, memory, compile options   |
| `codemode`      | 1    | 1      | +3         | Sandboxed V8 `sqlite.*` JS execution         |

---

## Syntax Reference

| Prefix   | Target   | Example         | Effect                                        |
| -------- | -------- | --------------- | --------------------------------------------- |
| _(none)_ | Shortcut | `starter`       | **Whitelist Mode:** Enable ONLY this shortcut |
| _(none)_ | Group    | `core`          | **Whitelist Mode:** Enable ONLY this group    |
| _(none)_ | Tool     | `read_query`    | **Whitelist Mode:** Enable only this tool (+ `codemode` & 3 built-ins) |
| `+`      | Group    | `+vector`       | Add tools from this group to current set      |
| `-`      | Group    | `-admin`        | Remove tools in this group from current set   |
| `+`      | Tool     | `+fuzzy_match`  | Add one specific tool                         |
| `-`      | Tool     | `-drop_table`   | Remove one specific tool                      |

---

## Custom Tool Selection

You can list individual tool names (without `+` prefix) to create a custom whitelist — note that `sqlite_execute_code` (`codemode` group) remains enabled implicitly unless excluded with `-codemode`, and the 3 built-in tools (`server_info`, `server_health`, `list_adapters`) are always registered. The same filter syntax can be passed via `DB_MCP_TOOL_FILTER` (or `TOOL_FILTER` fallback) instead of `--tool-filter`:

```bash
# Enable 3 selected adapter tools (+ implicit codemode and 3 built-ins; add ,-codemode to exclude Code Mode)
--tool-filter "read_query,write_query,list_tables"

# Mix tools from different groups
--tool-filter "read_query,fuzzy_match,vector_search"

# Combine with a shortcut or group
--tool-filter "starter,+vector_search,+fuzzy_match"
```

---

## Examples

```bash
# Starter shortcut
--tool-filter "starter"

# Multiple groups
--tool-filter "core,json,text,stats"

# Additive
--tool-filter "starter,+stats"

# Subtractive
--tool-filter "starter,-json"
```

### Legacy Syntax (still supported)

If you start with a negative filter (e.g., `-vector,-geo`), it assumes you want to start with _all_ tools enabled and then subtract:

```bash
--tool-filter "-stats,-vector,-geo,-transactions"
```

---

## Related

- **[Code Mode](Code-Mode)** — All tools via a single sandbox endpoint
- **[Tool Reference](Tool-Reference)** — Complete tool inventory
- **[Quick Start](Quick-Start)** — MCP client configuration
