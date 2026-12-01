# Performance Tuning Guide

The `db-mcp` server is designed to be highly performant, but deploying it in production environments (especially when exposed via HTTP to AI agents) requires careful tuning. This guide covers the key configuration knobs and architectural choices that impact speed, memory usage, and token efficiency.

## 1. Schema Caching (`METADATA_CACHE_TTL_MS`)

Database introspection queries (e.g., retrieving table structures, indexes, and foreign keys) are expensive. `db-mcp` caches schema metadata in memory (default: `30000` ms / 30 seconds) to accelerate tools like `sqlite_list_tables` and `sqlite_describe_table`, and automatically invalidates cached entries whenever DDL operations (`CREATE`, `ALTER`, `DROP`) are executed (recording `db_mcp_cache_evictions_total` and updating `db_mcp_cache_items`).

### Recommended Configurations

- **Production (Stable Schema): `3600000` (1 Hour)**
  If your application's database schema rarely changes, set a high TTL. This completely eliminates introspection overhead for AI reasoning steps.
- **Active Development: `60000` (1 Minute) or `0`**
  When running migrations or actively developing the schema, lower the TTL so the AI agent doesn't receive stale structural data. Setting `0` disables the cache entirely.

```bash
export METADATA_CACHE_TTL_MS=3600000
```

## 2. Native vs. WASM Backends

`db-mcp` ships with two backend implementations: **Native (`better-sqlite3`)** and **WASM (`sql.js`)**. Choosing the correct backend is critical for performance.

### Native (`better-sqlite3`)
**When to use:** Production workloads, large databases on disk, high concurrency.
- **Speed:** Compiles down to native C/C++ bindings. Consistently 5-10x faster than WASM for complex joins and aggregations.
- **Features:** Supports `SQLCipher` for encryption at rest, WAL mode, and native extension loading (e.g., `mod_spatialite`).
- **Memory:** Zero-copy string extraction from SQLite directly into V8 memory.

### WASM (`sql.js`)
**When to use:** Highly constrained environments, strict sandboxing requirements, or platforms where native compilation is impossible (e.g., Cloudflare Workers).
- **Speed:** Slower, especially for heavy read operations, due to WebAssembly serialization boundaries.
- **Memory:** Operates entirely in memory. It must load the *entire* database into RAM. Do not use WASM for databases larger than a few hundred megabytes.
- **Persistence:** File-backed WASM databases flush changes to `config.filePath` on graceful shutdown (`disconnectSqliteDatabase`), whereas in-memory `:memory:` databases are ephemeral and lost on restart (WASM does not support native backup/dump/`VACUUM INTO` export tools).

## 3. Tool Filtering Strategies

Exposing all 188 Native / 168 WASM MCP tools simultaneously carries a performance and context penalty. It increases the system prompt payload size, costing more tokens and slowing down Time-To-First-Token (TTFT).

### The Impact of Filters
Using the `DB_MCP_TOOL_FILTER` environment variable or the `--tool-filter` CLI flag lets you selectively mount only the tools your agent needs.

- **`codemode` (Recommended):** Exposes `sqlite_execute_code` plus built-in health/discovery tools, cutting tool-definition token overhead by 70–90% while preserving programmatic access to all 13 domain groups via the `sqlite.*` SDK.
- **`starter` (`core,schema,json`):** Exposes 54 domain group tools (+4 built-ins). Ideal for general-purpose CRUD, DDL, and JSON workloads.
- **`search` (`core,text,vector`):** Exposes 44 domain group tools on Native (39 on WASM). Ideal for RAG and hybrid FTS5 + vector search agents.
- **`minimal` (`core`):** Exposes 13 core CRUD tools (+4 built-ins).
- **Full Mount (`full` or no filter):** Exposes all tools (188 Native / 168 WASM MCP total). High latency and high token cost.

- **`core,schema,introspection`:** Exposes 39 domain group tools (+3 server built-ins, plus implicit `sqlite_execute_code` unless `-codemode` is passed). Ideal for schema exploration and general-purpose reasoning agents. Reduces the tool description payload by ~78%.

```bash
# Mount only the necessary tool groups
db-mcp --tool-filter core,schema,introspection,stats
```

## 4. Code Mode vs. Individual Tools

The `db-mcp` server offers two distinct paradigms for database interaction: issuing individual tool calls (e.g., `sqlite_read_query`) versus executing sandboxed JavaScript (`sqlite_execute_code`).

### When to Use Individual Tools
- **Single-step retrieval:** "Get the schema for the `users` table."
- **Simple lookups:** "Search for 'payment failed' in the audit logs."
- **Low latency per step:** Tool calls are fast, but multi-step reasoning requires multiple roundtrips to the LLM.

### When to Use Code Mode (`sqlite_execute_code`)
- **Multi-step data pipelines:** Code Mode allows the agent to execute a script that queries the database, processes the data in JavaScript, queries another table based on those results, and returns a single, summarized JSON payload.
- **Token Efficiency:** Code Mode drastically reduces token usage. Instead of the LLM receiving large intermediate SQL results in the context window, the sandboxed script processes the data server-side and only returns the final answer.
- **Performance:** Eliminates the network latency of multi-step LLM reasoning loops. The script runs entirely within a native V8 isolate on the server.

*Rule of Thumb: If a question requires more than two sequential queries to answer, prompt the agent to use Code Mode.*

---

## 5. Framework & Hot-Path Benchmarks

Performance benchmarks (`pnpm run bench`, 9 suites / 127 benchmarks powered by Vitest bench) continuously validate that framework plumbing, security checks, and schema validation add negligible overhead relative to SQLite I/O:

| Suite | Representative Operation | Throughput (hz) | Mean Latency |
| :--- | :--- | :---: | :---: |
| **Handler Dispatch** | Tool lookup (`Map.get` / `toolRegistry.get`) | `10.35M – 10.62M / sec` | `~0.1 µs` |
| **Handler Dispatch** | Full lookup → handler → serialize pipeline | `2.24M / sec` | `~0.5 µs` |
| **Resource & Prompts** | Resource URI lookup & template scan | `10.33M – 10.82M / sec` | `~0.1 µs` |
| **Transport & Auth** | OAuth scope checks (`hasAdminScope`, `hasWriteScope`, `hasReadScope`) | `7.96M – 9.35M / sec` | `~0.1–0.2 µs` |
| **Transport & Auth** | Bearer token extraction (`extractBearerToken`) | `4.30M – 7.86M / sec` | `~0.2–0.3 µs` |
| **Transport & Auth** | HTTP rate limit check (single IP / 100 random IPs) | `3.66M / sec` / `58.9K / sec` | `~0.3 µs` / `17.9 µs` |
| **Utilities** | Identifier validation & quoting (`validateIdentifier`, `quoteIdentifier`, `sanitizeIdentifier`) | `3.49M – 8.80M / sec` | `~0.1–0.3 µs` |
| **Utilities** | SQL & WHERE clause validation (`validateQuery`, `sanitizeWhereClause`) | `165K – 2.05M / sec` | `~0.5–6.7 µs` |
| **Database Operations** | Schema & metadata cache hit (`METADATA_CACHE_TTL_MS`) | `4.81M – 5.99M / sec` | `~0.2 µs` |
| **Database Operations** | Query result → JSON / column-keyed objects (2 rows / 100 rows) | `2.33M–4.52M / sec` / `76.7K–93.7K / sec` | `~0.2–0.4 µs` / `11–13.6 µs` |
| **Schema Parsing** | Zod schema parse (`ListTables`, `DescribeTable`, `ReadQuery`, `WriteQuery`) | `2.78M – 9.48M / sec` | `~0.1–0.6 µs` |
| **Tool Filtering** | `getAllToolNames()` (cached) / `parseToolFilter("codemode")` | `9.65M / sec` / `1.23M / sec` | `~0.1 µs` / `~0.9 µs` |
| **Logger & Sanitization** | Filtered `logger.debug()` (no-op) / `logger.info()` with sanitization | `10.12M / sec` / `65.8K–105.1K / sec` | `~0.1 µs` / `11.6–18.6 µs` |
| **Code Mode** | `validateCode()` blocked early rejection / safe short code (50 chars) | `1.71M / sec` / `355.5K / sec` | `~0.6 µs` / `~2.9 µs` |
| **Code Mode** | Sandbox execution (trivial / console capture / 13-group API bindings) | `381–413 / sec` / `208 / sec` | `~2.5–2.7 ms` / `~5.2 ms` |

---

## 6. Linear Complexity & Algorithmic Guarantees

All SQL parsers, preprocessors, validators, and dotted target resolvers enforce bounded or linear-time execution on adversarial inputs:

- **Single-Pass SQL & Expression Scanners (`O(N)`):** Comment stripping (`stripSqlComments`), trigger/statement splitting (`risks-sql-parser.ts`), trigger body validation (`hasSingleBalancedTriggerBody`), error-suggestion matching (`findSuggestion` with a `<= 1,024`-char head/tail window + keyword precheck), and index expression determinism scanning (`findTimeDependentUsage` stack evaluator with quoted-identifier tracking and early exit) run in linear time without quadratic rescanning or overlapping `\s*` regex backtracking.
- **Bounded AST Parser Fallback:** `sqlite-parser` validation and AST parsing (`query-validation.ts`, `sql-ast.ts`) short-circuit cleanly above `2,048` characters rather than exhausting PEG parser time on thousands of tokens.
- **Diagnostics Tokenization & Alias Caches:** `sqlite_query_plan`, `sqlite_index_audit`, and query cost estimators use sticky `/y` tokenization, a precomputed paren-close map, and 32-entry FIFO caches so per-plan-row lookups stay `O(1)` after one `O(N)` scan.
- **Single-Query Catalog Prefiltering (`pragma_table_list`):** Dotted `table.column` / `schema.table.column` fallbacks across `core`, `stats`, `text`, `FTS5`, and `vector` helpers load a single `pragma_table_list` catalog snapshot (`namesLower`, `pairsLower`, `schemasLower`) and bound unquoted table-prefix scans to `<= 1,030` raw chars before issuing `PRAGMA table_xinfo` or table validation queries.
