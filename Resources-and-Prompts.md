# Resources & Prompts

db-mcp exposes MCP **resources** (read-only data endpoints) and **prompts** (guided AI workflows) that give agents automatic access to database metadata, health information, and structured task guidance.

---

## Resources

### Data Resources

Live database state — automatically available to connected agents:

| URI                         | Description                                                    | Min Config    |
| --------------------------- | -------------------------------------------------------------- | ------------- |
| `sqlite://schema`           | Complete database schema (tables, columns, types, constraints) | Any backend   |
| `sqlite://tables`           | Table listing with row counts and metadata                     | Any backend   |
| `sqlite://indexes`          | All indexes with column details                                | Any backend   |
| `sqlite://views`            | All view definitions                                           | Any backend   |
| `sqlite://health`           | Database health metrics (size, page count, integrity status)   | Any backend   |
| `sqlite://meta`             | SQLite version, compile options, connection info               | Any backend   |
| `sqlite://insights`         | Business insights captured via `sqlite_append_insight`         | Any backend   |
| `sqlite://audit`            | Recent audit log entries with session summary                  | `--audit-log` |
| `sqlite://compile_options`  | SQLite compile-time options                                    | Any backend   |
| `sqlite://pragma`           | Common PRAGMA values (journal_mode, page_size, etc.)           | Any backend   |
| `sqlite://metrics`          | Internal server observability metrics and timings              | Any backend   |
| `sqlite://table/{tableName}/schema` | Schema definition for a specific table                 | Any backend   |
| `memo://insights`           | Accumulated analysis insights (writable via `append_insight`)  | Any backend   |

**Resource Subscriptions**  
`sqlite://schema` and `sqlite://health` support live update push notifications via MCP resource subscriptions. When subscribed, structural changes will trigger an automatic push notification. `sqlite://health` polls in the background and sends a notification every 60 seconds.

### Help Resources

Dynamic documentation — filtered by your `--tool-filter` selection. Only groups you've enabled appear:

| URI                          | Description                               |
| ---------------------------- | ----------------------------------------- |
| `sqlite://help`              | General server help and capabilities      |
| `sqlite://help/core`         | Core group tool reference                 |
| `sqlite://help/json`         | JSON group tool reference                 |
| `sqlite://help/text`         | Text group tool reference                 |
| `sqlite://help/stats`        | Stats group tool reference                |
| `sqlite://help/vector`       | Vector group tool reference               |
| `sqlite://help/admin`        | Admin group tool reference                |
| `sqlite://help/geo`          | Geo group tool reference                  |
| `sqlite://help/introspection`| Introspection group tool reference        |
| `sqlite://help/migration`    | Migration group tool reference            |

> **Tip:** Help resources respect `--tool-filter`. If you run with `--tool-filter core,json`, only `sqlite://help/core` and `sqlite://help/json` appear (plus `sqlite://help`). This keeps the agent's context focused.

---

## Prompts

AI-powered prompt workflows that guide agents through common database tasks:

| Prompt Name                   | Description                                                                                     |
| ----------------------------- | ----------------------------------------------------------------------------------------------- |
| `sqlite_explore_schema`       | Guide through database structure exploration — tables, columns, relationships, and constraints  |
| `sqlite_query_builder`        | Step-by-step query construction with validation and optimization suggestions                    |
| `sqlite_data_analysis`        | Structured data analysis workflow — statistics, distributions, outliers, and visualizations     |
| `sqlite_optimize`             | Database optimization guide — indexes, VACUUM, ANALYZE, and query plan analysis                |
| `sqlite_migration_guide`      | Schema migration planning — risk assessment, safe execution order, and rollback strategy       |
| `sqlite_debug_query`          | Query debugging workflow — EXPLAIN plans, index usage, and performance bottlenecks             |
| `sqlite_json_workflow`        | JSON data management guide — schema analysis, querying, and optimization                       |
| `sqlite_backup_workflow`      | Backup and restore workflow — create, verify, and restore database backups                     |
| `sqlite_vector_workflow`      | Vector/embedding workflow — storage, indexing, and similarity search setup                     |
| `sqlite_hybrid_search`        | Hybrid search combining FTS5 full-text and vector similarity for relevance ranking             |

> **Usage:** Agents can invoke prompts to get structured guidance. For example, an agent might invoke `sqlite_explore_schema` to systematically understand a database before writing queries.

---

## Agent Access Patterns

### Schema Discovery

Agents typically start by reading `sqlite://schema` and `sqlite://tables` to understand the database structure before making tool calls:

```
1. Read sqlite://schema → understand tables, columns, types
2. Read sqlite://health → check database status
3. Invoke sqlite_explore_schema prompt → guided exploration
4. Use tools based on discovered schema
```

### Token Efficiency

- **Data resources** provide immediate context without tool calls
- **Help resources** are filtered to avoid irrelevant documentation
- **Prompts** guide multi-step workflows without agent improvisation
- Combine with **Code Mode** for maximum token savings

---

## Related

- **[Code Mode](Code-Mode)** — Access resources programmatically via `sqlite.*` API
- **[Tool Filtering](Tool-Filtering)** — Help resources respect your filter
- **[Audit Trail](Audit-Trail)** — `sqlite://audit` resource details
- **[Tool Reference](Tool-Reference)** — Complete tool inventory
