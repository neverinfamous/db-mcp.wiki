# Capacity Planning Guide

When operating db-mcp in production, especially for large datasets or complex AI workloads, it's essential to understand its scaling characteristics. This guide covers database growth implications, memory usage, token budgets, and maintenance operations.

## 1. Database Size & Performance

The scale of your SQLite database directly influences db-mcp's performance, but the impact differs based on the backend you choose.

### Native Backend (`better-sqlite3`)
- **Capacity**: Can handle databases well into the hundreds of gigabytes or terabytes.
- **Performance**: High concurrency and minimal overhead. Indexing operations remain fast due to direct disk I/O.
- **Recommendation**: Always use Native for databases larger than 500MB or when high concurrent throughput is required.

### WASM Backend (`sql.js`)
- **Capacity**: Must load the *entire database* into memory. A 1GB database requires >1GB of Node.js heap memory.
- **Performance**: Single-threaded. Writes block reads entirely.
- **Recommendation**: Restrict WASM to databases under 100MB (like config databases, small logs, or edge deployments where native binaries cannot be compiled).

## 2. Vector Storage Memory Requirements

Vector embeddings are stored as JSON arrays in db-mcp and processed in memory via V8 JavaScript.

- **Storage Overhead**: By default, `sqlite_vector_store` serializes vectors as JSON text arrays, where each 1536-dimensional vector (e.g., OpenAI `text-embedding-3-small`) requires roughly ~15–25KB of storage (~1.5–2.5GB for 100,000 vectors). Binary `Float32Array` BLOB storage (also supported by `sqlite_vector_search`) reduces this to ~6KB per 1536-dim vector (~600MB for 100,000 vectors).
- **Memory Footprint**: Because similarity calculations (cosine, dot, euclidean) are computed in JavaScript, vector searches require fetching the vector column into the Node.js process. Searching across large datasets will temporarily increase V8 heap usage.
- **Recommendation**: Filter down the search space with standard `WHERE` clauses before calculating distances to prevent memory pressure.

## 3. Schema Cache Footprint

db-mcp aggressively caches schema metadata to save thousands of redundant introspection queries. 

- **Footprint**: A database with 500 tables and 5,000 columns will consume approximately 15MB-30MB of memory for the AST and metadata cache.
- **TTL Adjustments**: Controlled via `METADATA_CACHE_TTL_MS` (default: 30000ms).
  - For **read-heavy production workloads** with rare schema changes: Increase TTL to `60000` (1 minute) or higher.
  - For **dynamic schema environments** (e.g., AI actively migrating tables): Keep it low, or rely on db-mcp's automatic cache invalidation triggered on DDL commands.

## 4. Maintenance Operations

As your database grows and AI agents rapidly insert/delete data, SQLite files can become fragmented, affecting query times and disk usage.

### When to use `VACUUM`
SQLite does not automatically reclaim disk space from deleted rows.
- **Use case**: After large data deletions or archive operations.
- **How**: AI agents or cron jobs can execute `VACUUM;` via `sqlite_vacuum` or Code Mode.
- **Note**: `VACUUM` rewrites the entire database. Ensure disk space is at least 2x the current DB size before executing.

### When to use `ANALYZE`
- **Use case**: If complex queries suddenly slow down after major data bulk-loads.
- **How**: Execute via `sqlite_analyze` (or `ANALYZE;` with `admin` scope / Code Mode). This updates the internal statistics table (`sqlite_stat1`), allowing the query planner to choose optimal indexes.

### Database Splitting
If a database exceeds 50GB and contains disjointed domains (e.g., analytical logs vs. core application state), consider splitting it into multiple databases and attaching them via the `sqlite_attach_database` admin tool (direct `ATTACH DATABASE` SQL statements are blocked by query validation; attached file paths must reside within `ALLOWED_IO_ROOTS`).

## 5. Token Budget Planning

Passing raw database results to an LLM context window is the most common scaling bottleneck in MCP servers.

- **Code Mode is your primary shield**: Use `sqlite_execute_code` for data aggregation. Instead of fetching 10,000 rows to find an anomaly, instruct the agent to write a script that processes the 10,000 rows within the V8 sandbox and returns only the 5 anomalous rows.
- **Limits and Pagination**: Generic queries enforce a default `LIMIT 50` (max `2000` on `sqlite_read_query`).
- **Cursor Pagination**: `sqlite_read_query` returns an offset-encoded `nextCursor` (`cursor` parameter) to page through bounded batches without oversized responses. For O(1) deep paging across very large tables, use explicit indexed keyset predicates (e.g. `WHERE id > ? ORDER BY id LIMIT 50`) rather than high offsets.
- **Proactive Formatting**: Encourage agents to use the `compact: true` or `nodesOnly: true` flags where applicable to reduce JSON structural overhead in responses.
