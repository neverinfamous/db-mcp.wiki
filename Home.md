# SQLite MCP Server Wiki

[![GitHub](https://img.shields.io/badge/GitHub-neverinfamous/db--mcp-blue?logo=github)](https://github.com/neverinfamous/db-mcp)
![GitHub Release](https://img.shields.io/github/v/release/neverinfamous/db-mcp)
[![npm](https://img.shields.io/npm/v/db-mcp)](https://www.npmjs.com/package/db-mcp)
[![Docker Pulls](https://img.shields.io/docker/pulls/writenotenow/db-mcp)](https://hub.docker.com/r/writenotenow/db-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

---

> 🤖 **Can't find what you're looking for?** Try our [**AI-Powered Wiki Search**](https://search.adamic.tech) — Ask questions in natural language and get instant answers with source attribution.

---

## 🔍 Overview

The **db-mcp SQLite MCP Server** enables AI assistants (AntiGravity, Claude, Cursor, etc.) to interact with SQLite databases through the Model Context Protocol. It features 188 native / 168 WASM MCP tools (177 / 157 domain group tools, 7 server audit/admin tools, and 4 built-in tools), dual SQLite backends (WASM and Native), Code Mode for token efficiency, deterministic error handling, Streamable HTTP transport (`/mcp`), OAuth 2.1 authentication, flexible tool filtering, audit logging with DDL backup snapshots, and support for SQLite extensions including FTS5, SpatiaLite, and CSV virtual tables.

---

## 📋 Wiki Navigation

### 🚀 Getting Started

- **[Quick Start](Quick-Start)** — Installation, configuration, and first queries
- **[Configuration](Configuration)** — CLI flags, environment variables, and config files
- **[HTTP Transport](HTTP-Transport)** — Streamable HTTP (`/mcp`) endpoints for remote access
- **[Docker Deployment](Docker-Deployment)** — Production container deployment and CI/CD gates
- **[Tool Filtering](Tool-Filtering)** — Stay within AI IDE tool limits with shortcuts and group filters
- **[Code Mode](Code-Mode)** — 70–90% token reduction via sandboxed JavaScript execution
- **[Tool Reference](Tool-Reference)** — Complete reference of all tools organized by group

### 🔌 SQLite

- **[Extensions](SQLite-Extensions)** — Built-in and loadable SQLite extensions (FTS5, SpatiaLite, CSV)

### 🤖 AI Integration

- **[Resources & Prompts](Resources-and-Prompts)** — MCP resources, AI-powered prompts, and bundled SEP-2640 agent skills

### 🔐 Enterprise Features

- **[OAuth & Security](OAuth-and-Security)** — OAuth 2.1, scopes, supply chain security
- **[Database Encryption](Database-Encryption)** — Transparent SQLCipher encryption at rest
- **[Observability](Observability)** — Prometheus `/metrics`, OpenTelemetry `gen_ai.*`, and `SystemDb` snapshots
- **[Audit Trail](Audit-Trail)** — SQLite `SystemDb` & `stderr` JSONL audit logging and pre-mutation DDL snapshots
- **[Capacity Planning](Capacity-Planning)** & **[Performance Tuning](Performance-Tuning)** — Sizing and throughput guidance
- **[Troubleshooting](Troubleshooting)** — Common issues and solutions

## 🏗️ Architecture

The codebase is organized into modular components under `src/`:

- **`adapters/`** — SQLite specific logic, implementing both Native (better-sqlite3) and WASM (sql.js) backends, plus prompt and resource handlers.
- **`audit/`** — Audit interceptor, logger (`SystemDb` & `stderr` JSONL), and pre-mutation DDL backup manager.
- **`auth/`** — OAuth 2.1 implementation and granular scope enforcement.
- **`cli/` & `cli.ts`** — CLI entry point, Commander subcommands (`start`, `init`, `doctor`, `auth`, `config`), config/env loading, and server bootstrap.
- **`codemode/`** — Code Mode API constants and V8 isolate sandbox runtime.
- **`constants/`** — SQLite PRAGMA state constants (`sqlite-pragmas.ts`) and generated server instructions / `sqlite://help` resource payloads (`server-instructions/`).
- **`filtering/`** — Tool filtering logic, dynamic group selection, and configuration.
- **`observability/`** — `MetricsRegistry`, `SystemDb` SQLite sidecar, Prometheus `/metrics` exposition, and OpenTelemetry `gen_ai.*` instruments.
- **`server/`** — Core MCP server implementation, tool registration, bundled SEP-2640 skills (`bundled-skills.ts`), and resource subscription management.
- **`transports/`** — Streamable HTTP (`/mcp`) transport and session management (`stdio` lives in `server/transports.ts`).
- **`types/`** — Core type definitions.
- **`utils/`** — Core utilities (identifier/WHERE/path validation, structured errors & logging, redaction, prompt-injection sanitization, token estimation, and streaming).
- **`index.ts`** — Package exports and entry point.
- **`version.ts`** — Package version.

---

## 🎯 What Sets Us Apart

| Feature                          | Description                                                                                                                                                                                                                        |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Code Mode (V8 Isolate)**       | **Massive Token Savings:** Execute complex, multi-step operations inside a secure V8 isolate with process-level isolation and hard timeouts. Stop burning tokens on back-and-forth tool calls — reduce AI overhead by 70–90%.       |
| **Deterministic Error Handling** | No more cryptic SQLite error codes. Every tool returns structured `{success, error, code, category, suggestion, recoverable}` responses with actionable remediation so agents recover without guessing.                            |
| **188 Token-Optimized Tools**    | The most comprehensive SQLite MCP server available (`188` Native / `168` WASM MCP total). Adapter tool, resource, and audit list/search responses include `_meta.tokenEstimate`, and tools support `compact`, `nodesOnly`, `maxOutliers` parameters — letting agents control payload size. |
| **Dual SQLite Backends**         | WASM (sql.js) for zero-compilation portability, Native (better-sqlite3) for full features including transactions, FTS5, and SpatiaLite GIS.                                                                            |
| **OAuth 2.1 + Granular Control** | Enterprise-ready security with RFC 9728/8414 compliance, granular scopes (`full`, `read`, `write`, `admin`), and Keycloak integration.                                                                                            |
| **Audit Trails & DDL Snapshots** | Track what AI is doing with SQLite `SystemDb` or `stderr` JSONL logs, automatically snapshot schemas before destructive operations, and review diffs before restoring.                                                            |
| **Observability & Metrics**      | Expose Prometheus metrics at `/metrics` and persist a structured `system.db` sidecar for telemetry across server restarts.                                                                                                         |
| **Resources, Prompts & Skills**  | Agents automatically read real-time schema, health, and configuration metadata. Built-in prompt workflows guide schema exploration, query building, optimization, and migration, alongside read-only SEP-2640 agent skills (`sqlite`, `opentelemetry`, `datadog`). |
| **Smart Tool Filtering**         | 13 domain tool groups (+ Code Mode) & 7 shortcuts let you stay within IDE limits while exposing exactly what you need. Code Mode provides access to all tools through a single endpoint.                                       |
| **Enterprise Infrastructure**    | SQL injection protection, sandboxed code execution, CORS deny-all default, fail-closed scope enforcement, 7 security headers, rate limiting, slowloris timeouts, non-root Docker, and build provenance.                           |

### Backend Options

| Feature              | WASM (sql.js)                  | Native (better-sqlite3)         |
| -------------------- | ------------------------------ | ------------------------------- |
| **Transactions**     | ❌                             | ✅ 8 tools                      |
| **Window Functions** | ✅ 6 tools (WASM SQL)          | ✅ 6 tools (native SQL)         |
| **SpatiaLite GIS**   | ❌                             | ✅ 7 tools                      |
| **FTS5**             | ❌                           | ✅ 5 tools                      |
| **Cross-platform**   | ✅ Pure JavaScript            | Compiled natively               |
| **Performance**      | ⚠️ Synchronous (blocks loop) | 🚀 High-performance, concurrent |

> **Backend Choice:** Use `--sqlite-native` for full features (transactions, FTS5, SpatiaLite, native SQL window functions). Use `--sqlite` for WASM mode (zero native dependencies, cross-platform; includes WASM window functions). See [Quick Start](Quick-Start) for configuration.

### Tool Groups

| Group           | Tools | Description                                |
| --------------- | ----- | ------------------------------------------ |
| `core`          | 13    | Basic CRUD operations                      |
| `schema`        | 16    | DDL schema management (tables, indexes)    |
| `json`          | 25    | JSON/JSONB operations, analysis            |
| `text`          | 20    | Text processing + FTS5 (5 Native-only) + advanced search |
| `stats`         | 20    | Descriptive, inference, window functions   |
| `vector`        | 11    | Vector storage, similarity search          |
| `admin`         | 26    | DB maintenance, backup, virtual tables     |
| `transactions`  | 8     | Commit, rollback, savepoints (Native only) |
| `geo`           | 11    | Geospatial + SpatiaLite (7 Native-only)    |
| `introspection` | 10    | Schema mapping, FK graph, analysis         |
| `migration`     | 6     | Schema migration tracking (opt-in)         |
| `performance`   | 6     | Query explain, anomaly and bloat detection |
| `monitoring`    | 5     | Active locks, memory usage, DB stats       |

> +4 built-in tools (`server_info`, `server_health`, `list_adapters`, `sqlite_execute_code`) are injected into default presets (`sqlite_execute_code` is excluded by `-codemode`, `-all`, or any negated shortcut such as `-starter`), plus up to 7 server-level admin/audit tools when `admin` is enabled (`sqlite_server_config` always, `sqlite_audit_search` with `--audit-log`, and 5 `sqlite_audit_*` backup tools with `--audit-log --audit-backup`; `188` Native / `168` WASM max MCP tools). See [Tool Reference](Tool-Reference) for the complete inventory.

---

## 🎛️ Quick Start: Tool Filtering

AI IDEs have tool limits. Use Code Mode to bypass limits entirely:

```bash
# Recommended (access all tools via sandbox)
--tool-filter codemode

# Combine specific groups
--tool-filter core,json,stats
```

See **[Tool Filtering](Tool-Filtering)** for all customization options.

---

## 🛠️ Development

After cloning the repository:

```bash
pnpm install                 # Install dependencies
pnpm run lint                # ESLint & code hygiene checks
pnpm run typecheck           # TypeScript strict-mode check
pnpm run bench               # Run performance benchmarks
pnpm test                    # Run full test suite
```

### Benchmarks

The project includes a performance benchmark suite powered by [Vitest Bench](https://vitest.dev/guide/features.html#benchmarking). Benchmarks cover handler dispatch, identifier sanitization, auth middleware, schema parsing, Code Mode, logging, and more.

```bash
pnpm run bench           # Standard output
pnpm run bench:verbose   # Detailed table output
```

---

## 📚 Additional Resources

- **[GitHub Repository](https://github.com/neverinfamous/db-mcp)** — Source code & issues
- **[Docker Hub](https://hub.docker.com/r/writenotenow/db-mcp)** — Container images
- **[npm Package](https://www.npmjs.com/package/db-mcp)** — Node.js distribution
- **[MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.neverinfamous/db-mcp)** — Official listing
- **[🔍 AI-Powered Wiki Search](https://search.adamic.tech)** — Natural language documentation search
