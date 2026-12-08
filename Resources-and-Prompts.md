# Resources & Prompts

db-mcp exposes MCP **resources** (read-only data endpoints) and **prompts** (guided AI workflows) that give agents automatic access to database metadata, health information, and structured task guidance.

---

## Resources

### Data Resources

Live database state — automatically available to connected agents:

| URI                         | Description                                                    | Min Config    |
| --------------------------- | -------------------------------------------------------------- | ------------- |
| `sqlite://schema`           | Complete database schema (tables, columns, types, indexes)     | Any backend   |
| `sqlite://tables`           | Table listing with metadata and column definitions             | Any backend   |
| `sqlite://indexes`          | All indexes with column details                                | Any backend   |
| `sqlite://views`            | All view definitions                                           | Any backend   |
| `sqlite://health`           | Database health and connection status (connected, latency, version, backend details) | Any backend |
| `sqlite://meta`             | Connection info, adapter capabilities, `database_list`, and `journal_mode` (see `sqlite://pragma` for full PRAGMAs) | Any backend |
| `sqlite://audit`            | Recent audit log entries (last 50) and backup statistics         | `--audit-log` (requires `admin` or `full` scope under OAuth) |
| `sqlite://compile_options`  | SQLite compile-time options                                    | Any backend   |
| `sqlite://pragma`           | Common PRAGMA values (journal_mode, page_size, etc.)           | Any backend   |
| `sqlite://metrics`          | Internal server observability metrics and timings              | Any backend   |
| `sqlite://table/{tableName}/schema` | Schema definition for a specific table                 | Any backend   |

**Resource Subscriptions**  
`sqlite://schema`, `sqlite://tables`, `sqlite://table/{tableName}/schema`, and `sqlite://health` support live update push notifications via MCP resource subscriptions (rejected in `--stateless-http` mode). When subscribed, structural changes will trigger an automatic push notification. `sqlite://health` polls in the background and sends a notification every 60 seconds.

### Help Resources

Dynamic documentation (up to 14 resources: `sqlite://help` plus all 13 domain groups) — filtered by your `--tool-filter` selection. Only groups you've enabled appear:

| URI                          | Description                               |
| ---------------------------- | ----------------------------------------- |
| `sqlite://help`              | General server help and capabilities      |
| `sqlite://help/core`         | Core group tool reference                 |
| `sqlite://help/json`         | JSON group tool reference                 |
| `sqlite://help/text`         | Text group tool reference                 |
| `sqlite://help/stats`        | Stats group tool reference                |
| `sqlite://help/vector`       | Vector group tool reference               |
| `sqlite://help/admin`        | Admin group tool reference                |
| `sqlite://help/transactions` | Transactions group tool reference         |
| `sqlite://help/geo`          | Geo group tool reference                  |
| `sqlite://help/introspection`| Introspection group tool reference        |
| `sqlite://help/migration`    | Migration group tool reference            |
| `sqlite://help/performance`  | Performance group tool reference          |
| `sqlite://help/schema`       | Schema group tool reference               |
| `sqlite://help/monitoring`   | Monitoring group tool reference           |

> [!TIP]
> Help resources respect `--tool-filter`. If you run with `--tool-filter core,json`, only `sqlite://help/core` and `sqlite://help/json` appear (plus `sqlite://help`), keeping the agent's context focused. Note that `--tool-filter codemode` exposes all 13 group help resources (in addition to `sqlite://help`).

---

## Prompts

AI-powered prompt workflows that guide agents through common database tasks:

| Prompt Name                     | Description                                                                          |
| ------------------------------- | ------------------------------------------------------------------------------------ |
| `sqlite_explain_schema`         | Explain database structure and relationships (embeds compact YAML schema)            |
| `sqlite_query_builder`          | Help construct SQL queries (pre-fetches compact YAML schemas for named tables)       |
| `sqlite_data_analysis`          | Analyze data patterns and insights (pre-fetches target table YAML schema)            |
| `sqlite_optimization`           | Analyze and suggest database/index optimizations (deduplicated compact YAML)         |
| `sqlite_migration`              | Help create database migration scripts                                               |
| `sqlite_debug_query`            | Debug SQL queries that aren't working                                                |
| `sqlite_documentation`          | Generate database schema documentation (compact YAML; optional `format` `argsSchema`) |
| `sqlite_summarize_table`        | Intelligent table summary (pre-fetches target table YAML schema)                     |
| `sqlite_hybrid_search_workflow` | Hybrid FTS5 + vector search workflow using Reciprocal Rank Fusion (`bm25() ASC`)     |
| `sqlite_demo`                   | Interactive demo of MCP capabilities                                                 |

> [!NOTE]
> **Usage:** Agents can invoke prompts to get structured guidance. For example, an agent might invoke `sqlite_explain_schema` to systematically understand a database before writing queries.

---

## Bundled Agent Skills (SEP-2640)

`db-mcp` bundles three read-only agent skills in `skills/` (`sqlite`, `opentelemetry`, and `datadog`) and serves them over the MCP skills protocol (SEP-2640):

- **Protocol endpoints:** Compatible clients call `skills/list` and `skills/get`, or read `skill://<name>/SKILL.md` resources directly (for example, `skill://sqlite/SKILL.md`).
- **OAuth scope gating:** Over HTTP when OAuth is enabled, skill requests require authentication and `read` scope (`skills/` assets are never executed server-side).

---

## Agent Access Patterns

### Schema Discovery

Agents typically start by reading `sqlite://schema` and `sqlite://tables` to understand the database structure before making tool calls:

```text
1. Read sqlite://schema → understand tables, columns, types
2. Read sqlite://health → check database status
3. Invoke sqlite_explain_schema prompt → guided exploration
4. Use tools based on discovered schema
```

### Token Efficiency

- **Data resources** provide immediate compact YAML context without tool calls (`sqlite://meta` stays slim with adapter info, `database_list`, and `journal_mode`, while `sqlite://pragma` serves full PRAGMA tuning)
- **Help resources** are filtered to avoid irrelevant documentation
- **Prompts** embed compact, deduplicated YAML schemas directly (saving round-trips and ~35–50% tokens vs. pretty-printed JSON)
- Combine with **Code Mode** for maximum token savings

---

## Related

- **[Observability](Observability)** — `sqlite://metrics`, Prometheus `/metrics`, and OpenTelemetry telemetry
- **[Code Mode](Code-Mode)** — Execute multi-step tool workflows programmatically via the `sqlite.*` API
- **[Tool Filtering](Tool-Filtering)** — Help resources respect your filter
- **[Audit Trail](Audit-Trail)** — `sqlite://audit` resource details
- **[Tool Reference](Tool-Reference)** — Complete tool inventory
