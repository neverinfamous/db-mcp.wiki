# SQLite Extensions

db-mcp supports both built-in and loadable SQLite extensions. Built-in extensions are compiled into SQLite and always available. Loadable extensions require CLI flags or environment variables.

---

## Built-in Extensions

These extensions are compiled into SQLite and require no additional configuration:

| Extension | Purpose                                     | Tools        | Notes                                        |
| --------- | ------------------------------------------- | ------------ | -------------------------------------------- |
| **JSON1** | JSON/JSONB operations                       | 25 (json)    | Foundation for the `json` tool group         |
| **FTS5**  | Full-text search with BM25 ranking          | 5 (text)     | Native backend only; powers `sqlite_fts_*` tools    |
| **R-Tree**| Spatial indexing for range queries           | 1 (admin)    | Used by `sqlite_create_rtree_table`                 |

> [!NOTE]
> **JSON1** is available in both WASM and Native backends. **FTS5** and **R-Tree index creation** require the Native backend (`--sqlite-native`).

---

## Loadable Extensions

### CSV Extension

Creates virtual tables backed by CSV files — query CSV data with SQL without importing.

| Detail          | Value                                                       |
| --------------- | ----------------------------------------------------------- |
| **CLI Flag**    | `--csv`                                                     |
| **Env Var**     | `CSV_EXTENSION_PATH` — path to the CSV extension binary     |
| **Backend**     | Native only                                                 |
| **Tools**       | `sqlite_create_csv_table`, `sqlite_analyze_csv_schema`      |

**Usage:**

```bash
# Specify the extension path
CSV_EXTENSION_PATH=/path/to/csv.so node dist/cli.js --csv --sqlite-native ./database.db

# Docker (mount csv.so and set CSV_EXTENSION_PATH)
docker run --rm -i \
  -v /path/to/csv.so:/usr/local/lib/csv.so:ro \
  -e CSV_EXTENSION_PATH=/usr/local/lib/csv.so \
  -e FORCE_IN_MEMORY_RATE_LIMIT=true \
  -v ./data:/app/data \
  writenotenow/db-mcp:latest \
  --csv --sqlite-native /app/data/database.db
```

---

### SpatiaLite Extension

Advanced GIS capabilities — geometry operations, spatial queries, coordinate transformations, and R-Tree spatial indexing.

| Detail          | Value                                                        |
| --------------- | ------------------------------------------------------------ |
| **CLI Flag**    | `--spatialite`                                               |
| **Env Var**     | `SPATIALITE_PATH` — path to the SpatiaLite extension binary  |
| **Backend**     | Native only                                                  |
| **Docker**      | Requires mounting `mod_spatialite.so` and setting `SPATIALITE_PATH` |
| **Tools**       | 7 tools: `sqlite_spatialite_load`, `sqlite_spatialite_create_table`, `sqlite_spatialite_query`, `sqlite_spatialite_analyze`, `sqlite_spatialite_index`, `sqlite_spatialite_transform`, `sqlite_spatialite_import` |

**Usage:**

```bash
# Linux (typical path)
SPATIALITE_PATH=/usr/lib/x86_64-linux-gnu/mod_spatialite.so \
  node dist/cli.js --spatialite --sqlite-native ./database.db

# macOS (Homebrew)
SPATIALITE_PATH=/opt/homebrew/lib/mod_spatialite.dylib \
  node dist/cli.js --spatialite --sqlite-native ./database.db

# Docker (mount mod_spatialite.so and set SPATIALITE_PATH)
docker run --rm -i \
  -v ./data:/app/data \
  -v /path/to/mod_spatialite.so:/usr/local/lib/mod_spatialite.so:ro \
  -e SPATIALITE_PATH=/usr/local/lib/mod_spatialite.so \
  -e FORCE_IN_MEMORY_RATE_LIMIT=true \
  writenotenow/db-mcp:latest \
  --spatialite --sqlite-native /app/data/database.db
```

> [!NOTE]
> **Docker:** Neither the AMD64 nor ARM64 image pre-installs SpatiaLite or CSV binaries; mount the extension shared library and set `SPATIALITE_PATH` / `CSV_EXTENSION_PATH` if needed.

---

## Extension Availability Matrix

| Extension      | WASM | Native | Docker AMD64 | Docker ARM64 | CLI Flag       |
| -------------- | ---- | ------ | ------------ | ------------ | -------------- |
| **JSON1**      | ✅    | ✅     | ✅           | ✅           | —              |
| **FTS5**       | ❌    | ✅     | ✅           | ✅           | —              |
| **R-Tree**     | ❌    | ✅     | ✅           | ✅           | —              |
| **CSV**        | ❌    | ✅     | ⚠️            | ⚠️            | `--csv`        |
| **SpatiaLite** | ❌    | ✅     | ⚠️            | ⚠️            | `--spatialite` |

> [!WARNING]
> Loadable extensions (CSV and SpatiaLite) are not bundled in the Docker image. Mount the binary and set `CSV_EXTENSION_PATH` or `SPATIALITE_PATH`.

---

## Loading Extensions at Runtime

Extension loading combines a fail-closed startup backend check with connection-time candidate probing:

1. **Startup backend check (`src/cli/core/start-merge-helpers.ts`):** Passing `--csv` or `--spatialite` fails closed at startup with a `FATAL` error if paired with the WASM backend (`--sqlite`) or if no native `better-sqlite3` database is configured (`--sqlite-native` or `backend: "better-sqlite3"`).
2. **Connection-time candidate probing (`src/adapters/sqlite-native/extensions.ts`):** When the native connection opens (initially with `PRAGMA trusted_schema = OFF`), the server probes candidate paths in order via `db.loadExtension()`:
   - `SPATIALITE_PATH` (on Windows, also temporarily prepending its directory to `PATH` for dependent DLLs) or `CSV_EXTENSION_PATH`
   - Local `extensions/` bundle paths (`mod_spatialite` / `xsv0`)
   - Standard system library paths (`mod_spatialite.*` / `xsv0` / `csv.*`)
3. **SpatiaLite `trusted_schema` activation:** After SpatiaLite loads cleanly on the native connection, the loader sets `PRAGMA trusted_schema = ON` (required because upstream `mod_spatialite` triggers such as `GeometryConstraints` and `MakePoint` are not marked `SQLITE_INNOCUOUS`).
4. **Extension security controls:** `validateExtensionEnvPath()` requires `SPATIALITE_PATH` and `CSV_EXTENSION_PATH` to be absolute paths to regular files (rejecting relative paths, null bytes, and Win32 UNC/device prefixes). When OAuth is enabled, `sqlite_spatialite_load` requires `admin` scope, `sqlite_spatialite_create_table`/`index`/`import` require `write` scope, and `sqlite_spatialite_query`/`analyze`/`transform` require `read` scope.

If no candidate path succeeds via `db.loadExtension()`, the server logs a warning and continues without the extension — affected tools return structured errors explaining the extension is unavailable.

---

## Related

- **[Tool Reference](Tool-Reference)** — Full tool inventory including extension tools
- **[Quick Start](Quick-Start)** — Extension configuration in MCP client JSON
- **[Troubleshooting](Troubleshooting)** — Extension loading issues
