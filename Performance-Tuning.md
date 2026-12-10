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
- **Speed:** Compiles down to native C/C++ bindings. Consistently 5-10x faster than WASM for complex joins and aggregations. File-backed connections auto-enable `journal_mode = WAL` paired with `synchronous = NORMAL` for high write throughput without per-commit `fsync` stalls.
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
- **`starter` (`core,schema,json`):** Exposes 54 domain group tools (+3 server built-ins + `sqlite_execute_code`). Ideal for general-purpose CRUD, DDL, and JSON workloads.
- **`search` (`core,text,vector`):** Exposes 44 domain group tools on Native (39 on WASM). Ideal for RAG and hybrid FTS5 + vector search agents.
- **`minimal` (`core`):** Exposes 13 core CRUD tools (+3 server built-ins + `sqlite_execute_code`).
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
- **Performance:** Eliminates the network latency of multi-step LLM reasoning loops. The script runs entirely within a native V8 isolate on the server, backed by `SandboxPool` with multi-slot prewarm and lazy `Proxy` binding materialization.

*Rule of Thumb: If a question requires more than two sequential queries to answer, prompt the agent to use Code Mode.*

---

## 5. Framework & Hot-Path Benchmarks

Performance benchmarks (`pnpm run bench`, running `vitest bench --run --no-file-parallelism` sequentially across 9 suites / 40 benchmark groups) continuously validate that framework plumbing, security checks, and schema validation add negligible overhead relative to SQLite I/O (ranges reflect typical idle-to-moderate host CPU load). Key architectural optimizations include async `SandboxPool` multi-slot prewarming, reference-memoized `sqlite://schema|tables|indexes` YAML responses, `analyzePatternDelimiters` top-level alternation precompiler + `WeakMap`-cached `combinedTokenRe` Code Mode pre-screening, `findUnsafeFunctionName` / `findMutatingSpatialiteFunction` linear `ReadonlySet` SQL scanners, `sanitizeAngleTags` linear `<` scanner, `WeakSet` root-validation schema guards (`verifiedCodeModeBindParams`, `VectorBatchStoreValidationSchema`), two-phase vector similarity scanning with zero-copy `Float32Array` BLOB decoding, and `runAsyncChunkLoop` microtask trampolines for chunked async operations:

| Suite | Representative Operation | Throughput (hz) | Mean Latency |
| :--- | :--- | :---: | :---: |
| **Handler Dispatch** | Tool lookup (`toolMap.get()` single / full catalog) & `formatHandlerError` | `5.27M – 8.55M / sec` / `1.31M / sec` | `~0.1–0.2 µs` / `~0.9 µs` |
| **Handler Dispatch** | End-to-end dispatch (`interceptor.around` / `sqlite_read_query` → JSON / `sqlite_list_tables`) | `10.7K – 18.1K / sec` | `~0.08–0.13 ms` |
| **Resource & Prompts** | `adapter.getToolDefinitions()` (cached catalog, `x500` batch) | `547K batches/sec` | `~2.0 µs / batch` |
| **Resource & Prompts** | Real resource YAML handlers (`sqlite://indexes`, `meta`, `tables`, `schema` cached / cold) | `1.42K / sec` (`meta`) · `247K – 456K / sec` (cached YAML) · `218 / sec` (cold) | `~2.7–5.5 µs` (cached) / `~5.65 ms` (cold) |
| **Resource & Prompts** | Real prompt handlers (`sqlite_query_builder`, `optimization`, `explain_schema` with live DB introspection) | `316 – 1.49K / sec` | `~0.84–3.51 ms` |
| **Transport & Auth** | OAuth scope checks (`hasReadScope`, `hasWriteScope`, `hasAdminScope`, `scopeGrantsToolAccess`) | `5.60M – 6.76M / sec` | `~0.2–0.3 µs` |
| **Transport & Auth** | Bearer token extraction (`extractBearerToken`) | `2.26M – 4.93M / sec` | `~0.3–0.6 µs` |
| **Transport & Auth** | `CodeModeSecurityManager.checkRateLimit` (single client / 100-client rotation) | `753K – 812K / sec` | `~1.6–1.8 µs` |
| **Utilities** | Identifier validation & quoting (`validateIdentifier`, `sanitizeIdentifier`, `quoteIdentifier`, `sanitizeTableName`) | `2.11M – 3.16M / sec` | `~0.4–0.5 µs` |
| **Utilities** | SQL & WHERE validation (`scanSqlCommentsAndLiterals`, `validateQuery`, `sanitizeWhereClause`) | `44.3K – 2.31M / sec` | `~0.5–24.8 µs` |
| **Database Operations** | `SchemaManager` cache hit (`x25` batch: `listTables`, `describeTable`, `getAllIndexes`) / cache miss | `58.2K – 100.0K batches/sec` / `8.12K / sec` | `~0.5–0.8 µs / lookup` / `~144 µs` |
| **Database Operations** | `ReadWriteLock` uncontended read / `4x concurrent reads + 1x write` | `1.69M / sec` / `232K / sec` | `~0.8 µs` / `~7.2 µs` |
| **Database Operations** | SQLite query execution (Native `:memory:` / disk / WASM `x25` point read / 100-row range) | `830 – 3.84K batches/sec` / `2.70K / sec` | `~11–65 µs / op` / `~530 µs` |
| **Schema Parsing** | Simple dual-schema parse (`x50` batch: `DescribeTable`, `ListTables`, `ReadQuery`, `WriteQuery`) | `1.17K – 3.50K batches/sec` (`58K–175K/s`) | `~6.9–19.6 µs / parse` |
| **Schema Parsing** | Complex domain parse (`x25` batch) / `z.toJSONSchema()` registration conversion | `591 – 2.82K batches/sec` / `999 – 2.21K / sec` | `~15.9–80.1 µs / parse` / `~0.58–1.15 ms` |
| **Tool Filtering** | `getAllToolNames()` (`x100` batch) / `parseToolFilter("codemode")` | `377K batches/sec` / `716K / sec` | `~3.4 µs / batch` / `~1.8 µs` |
| **Logger & Sanitization** | Filtered `logger.debug()` (no-op) / `logger.info()` (simple–1KB) | `5.09M / sec` / `49.8K – 149.4K / sec` | `~0.3 µs` / `~8–29 µs` |
| **Logger & Sanitization** | `AuditInterceptor.around(read bypass)` / `write log + flush` | `112.2K / sec` / `13.2K / sec` | `~14.1 µs` / `~99 µs` |
| **Code Mode** | `validateCode()` blocked early rejection / cached hit / uncached short / realistic uncached 10KB | `299K` / `820K–1.72M` / `381K` / `453 / sec` | `~0.8–4.3 µs` (`2.42 ms` 10KB) |
| **Code Mode** | `isolated-vm` execution (pool trivial / direct trivial / console capture / real & cached guarded `SqliteApi`) | `471` / `205` / `162` / `125–136 / sec` | `~4.4–8.7 ms` |

---

## 6. Linear Complexity & Algorithmic Guarantees

All SQL parsers, preprocessors, validators, and dotted target resolvers enforce bounded or linear-time execution on adversarial inputs:

- **Single-Pass SQL & Expression Scanners (`O(N)`):** Comment stripping (`stripSqlComments`), trigger/statement splitting (`risks-sql-parser.ts`), trigger body validation (`hasSingleBalancedTriggerBody`), unsafe/SpatiaLite function scanners (`findUnsafeFunctionName`, `findMutatingSpatialiteFunction`), angle-tag sanitization (`sanitizeAngleTags`), top-level regex delimiter analysis (`analyzePatternDelimiters`), error-suggestion matching (`findSuggestion` with a `<= 1,024`-char head/tail window + keyword precheck), and index expression determinism scanning (`findTimeDependentUsage` stack evaluator with quoted-identifier tracking and early exit) run in linear time without quadratic rescanning or overlapping `\s*` regex backtracking.
- **Bounded AST Parser Fallback:** `sqlite-parser` validation and AST parsing (`query-validation.ts`, `sql-ast.ts`) short-circuit cleanly above `2,048` characters rather than exhausting PEG parser time on thousands of tokens.
- **Diagnostics Tokenization & Alias Caches:** `sqlite_query_plan`, `sqlite_index_audit`, and query cost estimators use sticky `/y` tokenization, a precomputed paren-close map, and 32-entry FIFO caches so per-plan-row lookups stay `O(1)` after one `O(N)` scan.
- **Single-Query Catalog Prefiltering (`pragma_table_list`):** Dotted `table.column` / `schema.table.column` fallbacks across `core`, `stats`, `text`, `FTS5`, and `vector` helpers load a single `pragma_table_list` catalog snapshot (`namesLower`, `pairsLower`, `schemasLower`) and bound unquoted table-prefix scans to `<= 1,030` raw chars before issuing `PRAGMA table_xinfo` or table validation queries.
