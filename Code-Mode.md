# Code Mode

Code Mode (`sqlite_execute_code`) dramatically reduces token usage (70–90%) by letting agents execute multi-step database operations inside a single sandboxed JavaScript call. Instead of dozens of back-and-forth tool calls, the agent writes JavaScript against the typed `sqlite.*` SDK — composing queries, chaining operations across all tool groups, and returning exactly the data it needs.

This mirrors the [Code Mode pattern](https://blog.cloudflare.com/code-mode-mcp/) pioneered by Cloudflare: fixed token cost regardless of how many capabilities exist.

---

## Architecture

Code Mode executes user-provided JavaScript inside a **process-level V8 isolate** (`isolated-vm`), providing strict memory separation and secure C++ execution boundaries.

All `sqlite.*` API calls are forwarded to the host via private lexical-closure `isolated-vm` C++ `Reference` handles (`evalClosureSync`), leaving zero host references on `globalThis`. This provides:

- **Process-level isolation** — user code runs in a separate V8 instance (`"use strict";` + `Object.create(null)` namespaces) with enforced heap limits
- **Readonly enforcement** — when `readonly: true` (or fail-closed aliases `readOnly` / `read_only`), mutating methods and aliases return structured `CODEMODE_READONLY_VIOLATION` responses (`{ success: false, code: "CODEMODE_READONLY_VIOLATION" }`) without executing mutations
- **Hard timeouts** — V8 isolate CPU termination plus host wall-clock promise guard if execution exceeds the configured limit (default 30s, minimum 500ms)
- **AST & regex code-generation guard** — `eval()` and `Function()` construction from strings are blocked by Acorn AST inspection and static pattern validation before execution
- **RPC allowlist** — host-side validation prevents isolates from invoking unauthorized API methods
- **Full API access** — all 13 domain tool groups available via `sqlite.*` namespaces



---

## Code Mode Only (Maximum Token Savings)

If you control your own setup, run with **only Code Mode enabled**:

```json
{
  "mcpServers": {
    "db-mcp-sqlite": {
      "command": "node",
      "args": [
        "/path/to/db-mcp/dist/cli.js",
        "--transport",
        "stdio",
        "--sqlite-native",
        "/path/to/database.db",
        "--tool-filter",
        "codemode"
      ]
    }
  }
}
```

This exposes just `sqlite_execute_code` plus built-in tools. The agent writes JavaScript against the typed `sqlite.*` SDK in one execution.

> **Tip:** Instruct your AI agent to prefer Code Mode over individual tool calls:
>
> _"When using db-mcp, prefer `sqlite_execute_code` (Code Mode) for multi-step database operations to minimize token usage."_

---

## `sqlite.*` API

Code Mode exposes all tool groups through namespaced API objects:

| Namespace              | Group           | Description                               |
| ---------------------- | --------------- | ----------------------------------------- |
| `sqlite.core.*`        | core            | Read/write queries, upsert, counts        |
| `sqlite.schema.*`      | schema          | Tables, indexes, views, triggers          |
| `sqlite.json.*`        | json            | JSON/JSONB operations                     |
| `sqlite.text.*`        | text            | Text processing, FTS5, fuzzy matching     |
| `sqlite.stats.*`       | stats           | Statistical analysis, window functions    |
| `sqlite.vector.*`      | vector          | Vector storage, similarity search         |
| `sqlite.geo.*`         | geo             | Geospatial + SpatiaLite                   |
| `sqlite.admin.*`       | admin           | Backup, restore, virtual tables, PRAGMA   |
| `sqlite.transactions.*`| transactions    | Transaction control (Native only)         |
| `sqlite.introspection.*`| introspection  | Schema analysis, dependency graphs        |
| `sqlite.migration.*`   | migration       | Migration tracking                        |
| `sqlite.performance.*` | performance     | Query explain, anomaly detection          |
| `sqlite.monitoring.*`  | monitoring      | Active locks, memory usage, DB stats      |

### Utility Methods

| Method                     | Description                                         |
| -------------------------- | --------------------------------------------------- |
| `sqlite.help()`            | List all available groups and methods                |
| `sqlite.core.help()`      | List methods in a specific group                     |
| `sqlite.reportProgress()` | Report execution progress from within the sandbox    |
| `sqlite.describeTable({ table })` | Top-level shortcut for `sqlite.schema.describeTable(...)` (also `sqlite.listTables()`, `sqlite.readQuery()`, `sqlite.writeQuery()`) |

### Runtime API Discovery

Within the `isolated-vm` sandbox, `globalThis.sqlite` exposes null-prototype group namespaces (`sqlite.core`, `sqlite.schema`, etc.) plus `sqlite.help()` and `sqlite.<group>.help()` for discovering registered methods at runtime without injecting `.d.ts` files.

### Example Usage

```javascript
// Multi-step operation in a single call
const tables = await sqlite.schema.listTables();
const schema = await sqlite.schema.describeTable({ table: "users" });
const stats = await sqlite.stats.statsBasic({ table: "users", column: "age" });
const recent = await sqlite.core.readQuery({
  sql: "SELECT * FROM users WHERE created_at > date('now', '-7 days')",
});

return { tables: tables.tables.length, schema, stats, recentUsers: recent.rows };
```

```javascript
// JSON analysis pipeline
const analysis = await sqlite.json.analyzeSchema({
  table: "events",
  column: "payload",
});
const keys = await sqlite.json.keys({ table: "events", column: "payload" });
const security = await sqlite.json.securityScan({
  table: "events",
  column: "payload",
});

return { schema: analysis, topKeys: keys, security };
```

---

## Security Model

Code Mode executes inside a secure V8 isolate with defense-in-depth protections:

### Blocked Globals

`require`, `process`, `module`, `exports`, `setTimeout`, `setInterval`, `setImmediate`, `Proxy` — strictly undefined in the sandbox (`global` and `globalThis` are blocked by AST/pattern validation before execution).

### Blocked Patterns

32 static regex rules reject code containing `require()`, `import()`, `eval()`, `Function()`, `global`, `globalThis`, `__proto__`, `constructor.constructor`, `Reflect.*`, `Symbol.*`, `new Proxy()`, `fetch()`, `WebSocket`, `Object.getPrototypeOf`, `Object.defineProperty`, and filesystem/network/child_process references. Code comments are stripped and `\u`/`\x` escapes are blocked prior to validation to prevent evasion.

### Resource Limits

| Limit                   | Value      | Description                                      |
| ----------------------- | ---------- | ------------------------------------------------ |
| Execution timeout       | 30s        | Hard limit (500ms–30s), enforced by isolate engine |
| Code input size         | 50KB       | Maximum code payload                             |
| Result output size      | 10MB       | Hardcoded `maxResultSize` (`10 * 1024 * 1024`)   |
| Rate limit              | 60/min     | Per-client execution rate (checked pre-AST validation; configurable via `MCP_CODEMODE_RATE_LIMIT`, max `10,000`; `NODE_ENV=production` requires `REDIS_URL` or `FORCE_IN_MEMORY_RATE_LIMIT=true`) |
| Sandbox pool            | 10 max (2 warm idle) | Concurrency-capped pool prevents memory exhaustion (`minInstances: 2` LIFO idle stack) |
| Isolate memory limit    | 128 MB     | Per-isolate V8 heap limit                        |
| RPC call quota          | 50/exec    | Maximum API calls per execution                  |

### Additional Protections

- **Strict mode & null-prototype bindings** — scripts execute with `"use strict";` and `Object.create(null)` `sqlite.*` namespaces
- **Isolated V8 heaps** — `isolated-vm` enforces separate V8 isolate heaps per execution context
- **Proxy constructor nullified** — blocks Proxy-based escapes
- **RPC allowlist** — only authorized API methods are bridgeable via private lexical-closure C++ `Reference` handles
- **Readonly aliases & Proxy traps** — `readonly`, `readOnly`, and `read_only` enforce fail-closed OR readonly barriers with structured errors for stripped methods
- **Audit logging** — every execution logged with UUID, client ID, and metrics

---

## WASM Backend Considerations

When running in WASM mode (`--sqlite`), Code Mode is still available but with reduced API surface:

- **Transactions** — `sqlite.transactions` is omitted (`undefined`, unavailable in WASM; omitted from `sqlite.help()`)
- **Window Functions** — `sqlite.stats.window*` methods remain available via `sqlite_stats_window*` tools
- **FTS5** — `sqlite.text.fts*` methods are unavailable
- **SpatiaLite** — `sqlite.geo.spatialite*` methods are unavailable

`sqlite.help()` accurately reflects the available methods for the active backend.

---

## Related

- **[Tool Filtering](Tool-Filtering)** — Code Mode in filter expressions
- **[Tool Reference](Tool-Reference)** — All tools with Code Mode API names
- **[OAuth & Security](OAuth-and-Security)** — Tiered Code Mode scope enforcement (`read` forces `readonly: true`, `write` allows read/write, `admin`/`full` allows all)
