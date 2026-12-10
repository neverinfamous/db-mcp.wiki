# Troubleshooting

Common issues and solutions for db-mcp.

---

## Backend Selection

### WASM vs Native

| Symptom                                      | Cause                                      | Solution                                                    |
| -------------------------------------------- | ------------------------------------------ | ----------------------------------------------------------- |
| Transaction tools return "not available"      | Using WASM backend                         | Switch to `--sqlite-native`                                 |
| Native `sqlite_window_*` tools unavailable    | Using WASM backend                         | Use WASM `sqlite_stats_window*` / `sqlite.stats.window*` or switch to `--sqlite-native` |
| FTS5 tools return errors                      | Using WASM backend                         | Switch to `--sqlite-native`                                 |
| SpatiaLite tools unavailable                  | Using WASM backend                         | Switch to `--sqlite-native` + `--spatialite`                |
| Event loop blocking under load                | WASM synchronous execution                 | Switch to `--sqlite-native` for production                  |
| `sqlite_read_query` returns at most 50 rows      | Default `limit` is 50 (max 2,000) on both backends | Pass explicit `limit` (up to 2,000) or use `LIMIT`/`OFFSET` / cursor pagination |

> [!TIP]
> **Rule of thumb:** Use `--sqlite-native` for production. WASM (`--sqlite`) is for portability and quick prototyping where native compilation isn't available.

---

## Connection Issues

### Server Won't Start

| Symptom                                    | Cause                                    | Solution                                                     |
| ------------------------------------------ | ---------------------------------------- | ------------------------------------------------------------ |
| `Cannot find module 'better-sqlite3'`      | Native bindings not compiled              | Run `pnpm rebuild better-sqlite3`                            |
| `SQLITE_CANTOPEN: unable to open database` | Database path doesn't exist              | Create the directory first, or use `:memory:`                |
| `SQLITE_READONLY: attempt to write`        | Database file is read-only               | Check file permissions: `chmod 644 database.db`              |
| Server starts but no database tools appear  | Missing `--sqlite` / `--sqlite-native` (or `SQLITE_DATABASE` / config) | Specify a database path via CLI args, `SQLITE_DATABASE`, or config file |

### Docker Networking

| Symptom                                    | Cause                                    | Solution                                                     |
| ------------------------------------------ | ---------------------------------------- | ------------------------------------------------------------ |
| Container can't access database file        | Volume not mounted                       | Add `-v /host/path:/app/data`                                |
| Port 3000 not accessible                    | Not bound to all interfaces              | Add `--server-host 0.0.0.0`                                  |
| Health check fails from outside container   | Binding to localhost inside container     | Use `--server-host 0.0.0.0`                                  |

---

## Tool Filtering

### Debugging Filters

| Symptom                                    | Cause                                    | Solution                                                     |
| ------------------------------------------ | ---------------------------------------- | ------------------------------------------------------------ |
| Expected tools not appearing                | Wrong filter expression                  | Check `server_info` tool output for active groups            |
| Too many tools overwhelming IDE             | No filter applied                        | Use `--tool-filter codemode` (recommended)                   |
| Shortcut doesn't include expected group     | Shortcut has fixed composition           | Use explicit groups: `--tool-filter core,json,stats`         |
| `+group` enabled only that group instead of adding to all tools | Leading `+` enters whitelist mode (starts from empty set) | Start with a base preset: `--tool-filter starter,+stats` (or `full` for everything) |

> [!TIP]
> Use `server_info` to inspect your active tool groups and filter expression (`toolFilter.enabledGroups` and `toolFilter.raw`).

---

## Extension Loading

### SpatiaLite

| Symptom                                    | Cause                                    | Solution                                                     |
| ------------------------------------------ | ---------------------------------------- | ------------------------------------------------------------ |
| `Tool ... not found` / `EXTENSION_MISSING` | SpatiaLite/CSV/R-Tree extensions unavailable in WASM | Switch to `--sqlite-native`                                  |
| `Extension 'SpatiaLite' is not installed or available` / `SpatiaLite extension not found` | Missing extension binary or not loaded | Mount `mod_spatialite.so`, set `SPATIALITE_PATH`, and pass `--spatialite` (or call `sqlite_spatialite_load`) |
| Extension missing in Docker image          | Loadable extensions are not pre-bundled  | Mount the extension `.so` into the container and set env var |

### CSV Extension

| Symptom                                    | Cause                                    | Solution                                                     |
| ------------------------------------------ | ---------------------------------------- | ------------------------------------------------------------ |
| `Extension 'csv' is not installed or available` | Missing `--csv` flag or binary       | Add `--csv` flag and set `CSV_EXTENSION_PATH`                |
| CSV table creation fails                    | Invalid file path in container           | Ensure CSV file is accessible inside the container via volume mount |

---

## OAuth Issues

| Symptom                                    | Cause                                    | Solution                                                     |
| ------------------------------------------ | ---------------------------------------- | ------------------------------------------------------------ |
| `401 Unauthorized` on all requests          | Missing or expired token                 | Check token expiry and refresh                               |
| `403 Forbidden` on specific tools           | Token missing required scope             | Add the required scope (see [OAuth & Security](OAuth-and-Security#access-control-scopes)) |
| JWKS discovery fails                        | Issuer URL unreachable                   | Verify `--oauth-issuer` URL is accessible from the server    |
| Clock skew errors                           | Server time drift                        | Increase `--oauth-clock-tolerance` (default: 30s)            |

---

## Code Mode

| Symptom                                    | Cause                                    | Solution                                                     |
| ------------------------------------------ | ---------------------------------------- | ------------------------------------------------------------ |
| `Blocked pattern detected`                  | Code contains restricted patterns        | Remove `eval()`, `require()`, `import()`, or similar         |
| `Code execution timed out` / `CODEMODE_TIMEOUT` | Code exceeded default 30s (or custom) timeout | Optimize code, reduce query scope, or pass higher `timeout` (up to 30000ms) |
| `Rate limit exceeded` / `CODEMODE_RATE_LIMITED` | More than 60 executions/minute (default) | Wait and retry, reduce execution frequency, or raise `MCP_CODEMODE_RATE_LIMIT` (max `10,000`) |
| `_truncated: true` response                 | Output exceeds hardcoded 10MB `maxResultSize` cap | Filter data or paginate queries in Code Mode             |
| `CODEMODE_READONLY_VIOLATION` / `Method ... is not available in readonly mode` / `TypeError` (`undefined` method) | Readonly mode (`readonly: true`) or native-only method on WASM | Set `readonly: false`, switch to `--sqlite-native`, or check `sqlite.help()` |
| `isolated-vm` build fails                   | Missing native build tools               | Use Docker (pre-built), or install build essentials           |

---

## Performance

### General Tips

- **Use Native backend** for production — WASM blocks the event loop
- **Enable WAL mode** — `sqlite_wal` tool can enable Write-Ahead Logging for concurrent reads
- **Run ANALYZE** — `sqlite_analyze` updates query planner statistics
- **Check indexes** — `sqlite_index_audit` finds missing or redundant indexes
- **Use Code Mode** — reduces token overhead by 70–90% vs individual tool calls
- **Set tool filters** — fewer registered tools = faster `tools/list` response

### Database Size

- **Run VACUUM** — `sqlite_vacuum` reclaims space after large deletes
- **Check fragmentation** — `sqlite_detect_bloat_risk` identifies fragmented tables
- **Monitor storage** — `sqlite_dbstat` provides per-table size breakdown

---

## Build Issues

| Symptom                                    | Cause                                    | Solution                                                     |
| ------------------------------------------ | ---------------------------------------- | ------------------------------------------------------------ |
| TypeScript compilation errors               | Wrong Node.js version                    | Use Node.js 24+ (check `engines` in `package.json`)         |
| `better-sqlite3` build fails               | Missing C++ build tools                  | Install `build-essential` (Linux), Xcode CLT (macOS), or use Docker |
| `isolated-vm` build fails                  | Incompatible platform                    | Use Docker or install build essentials |
| Tests fail with `SQLITE_ERROR`             | SQLite version mismatch                  | Ensure SQLite supports features used in tests                |

---

## Getting Help

1. **Check this page** — most common issues are covered above
2. **Search the [Wiki](Home)** — comprehensive documentation
3. **Try [AI Wiki Search](https://search.adamic.tech)** — natural language search across all docs
4. **Review [GitHub Issues](https://github.com/neverinfamous/db-mcp/issues)** — existing bug reports and feature requests
5. **Open a new issue** — include environment details, steps to reproduce, and error messages
6. **Email** — **admin@adamic.tech** for security vulnerabilities (see [Security Policy](https://github.com/neverinfamous/db-mcp/blob/main/SECURITY.md))
