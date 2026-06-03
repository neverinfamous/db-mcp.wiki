# Wiki Changelog

This page tracks changes to the **wiki documentation** only. For project release notes, see the [project Changelog](https://github.com/neverinfamous/db-mcp/blob/main/CHANGELOG.md).

## 2026-06-03: Formatting & Typo Fixes
- **Formatting**: Fixed corrupted dash (`â€”`) and ellipsis (`â€¦`) characters across `Tool-Reference.md` output schema definitions and "Related" links.
- **Audit Verification**: Completed a follow-up exhaustive verification of the entire wiki to confirm all platform limits, tool counts, and configuration defaults mirror the upstream `db-mcp` documentation.

## 2026-06-03: Documentation Drift and Tool Counts
- **Audit**: Completed a comprehensive `/doc-audit` of the wiki repository against the current `db-mcp` source codebase.
- **Parity Sync**: Synchronized tool counts in `Home.md` and `Tool-Filtering.md` to reflect the current expansion of the `core` group to 25 tools, bringing the final inventory to 181 Native / 154 WASM specialized tools. 
- **Tool Reference**: Replaced `Tool-Reference.md` with the latest generated canonical version to accurately document all `outputSchema` implementations and ensure full type safety documentation parity.

## 2026-06-03: Security & Filesystem Boundary
- **HTTP Transport**: Updated `HTTP-Transport.md` and `Configuration.md` to document that `ALLOWED_IO_ROOTS` is now a hard requirement for the HTTP transport. Updated docker HTTP examples to include this flag to ensure servers do not crash on startup.

## 2026-06-03: Tool-Filtering Examples Update
- **Tool Filtering**: Updated CLI filtering examples in `Tool-Filtering.md` to remove invalid tool groups (e.g., `fts5`, `backup`, `monitoring`, `window`), ensuring all examples reflect the current canonical `TOOL_GROUPS` definitions.

## 2026-06-02: Prompt Synchronization
- **Resources & Prompts**: Synchronized the AI-powered Prompts table with the main repository `README.md`, correcting 7 outdated prompt names (e.g., `sqlite_explain_schema`, `sqlite_optimization`, `sqlite_demo`).
- **Formatting**: Fixed a minor markdown table formatting typo in `Audit-Trail.md`.

## 2026-06-02: Documentation Audit
- **Audit**: Completed a comprehensive `/doc-audit` workflow across the repository and wiki. Confirmed 177-tool native / 150-tool WASM capabilities are properly documented, reduced `DOCKER_README.md` length to comply with Docker Hub limits, and regenerated GitHub Actions workflow files for strict YAML compliance.
- **Exhaustive Wiki Audit**: Resolved documentation drift by adding missing CLI flags (`--config`, `--dump-config`), utility endpoints (`/metrics`), and tool capability updates (`sqlite_advanced_search` pagination) across `Configuration.md`, `HTTP-Transport.md`, `Quick-Start.md`, `Home.md`, and `Tool-Reference.md`. Also corrected the tool counts for the `full`, `starter`, and `search` shortcuts, and the `text` group in `Tool-Filtering.md`.
- **Code Mode Sync**: Removed the redundant Code Mode group row from Tool Groups tables across the wiki and updated the Tool Reference to explicitly document the 4 Built-in tools.
- **Parity Sync**: Appended the `## outputSchema Registry` section to `Tool-Reference.md` to match the canonical codebase, and confirmed the removal of the defunct `--auth-token` CLI flag from `Configuration.md` per the May 2026 security audit.

## 2026-06-01: Capacity Planning Guide
- **Capacity Planning**: Created new page covering database scaling, vector memory requirements, and token budgeting.
- **Sidebar**: Added Capacity Planning link to the Enterprise section.

## 2026-06-01: Encryption at Rest Sync
- **Configuration**: Added `--encryption-key` and `DB_ENCRYPTION_KEY` to configuration options.
- **Quick Start**: Added "Encryption at Rest" as a configuration variant.

## 2026-06-01: Audit Tools Sync
- **Tool Reference**: Added `sqlite_audit_search` and `sqlite_server_config` tools, and updated Taxonomy count to 177 Native / 150 WASM tools.
- **Resources & Prompts**: Documented the Resource Subscriptions feature with live update push notifications for `sqlite://schema` and `sqlite://health`.

## 2026-06-01: Hybrid Search & Taxonomy Sync
- **Tool Reference**: Added `sqlite_hybrid_search` tool combining FTS5 and vector embeddings via RRF.
- **Tool Reference**: Synchronized `Tool Count Taxonomy` to reflect total of 177 Native / 150 WASM tools.

## 2026-06-01: Pagination & Index Features
- **Tool Reference**: Updated `sqlite_read_query` and `sqlite_fts_search` descriptions to mention cursor pagination support.
- **Tool Reference**: Updated `sqlite_index_audit` to include its new capability to recommend composite indexes based on query plan scanning.

## 2026-05-30: Initial Wiki Creation

The db-mcp GitHub Wiki has been created with comprehensive documentation covering all aspects of the SQLite MCP Server.

### Pages Created

- **Home** — Overview, tool groups, quick navigation
- **Quick Start** — Docker, Node.js, and MCP client configuration
- **HTTP Transport** — Streamable HTTP, legacy SSE, stateless mode
- **Tool Filtering** — Shortcuts, groups, syntax reference
- **Code Mode** — V8 isolate sandbox, `sqlite.*` API, security model
- **Tool Reference** — Complete inventory of all tools by group
- **SQLite Extensions** — Built-in and loadable extensions
- **Resources & Prompts** — MCP resources and AI-powered prompts
- **OAuth & Security** — OAuth 2.1, scopes, security hardening
- **Audit Trail** — JSONL audit logging, backup snapshots
- **Troubleshooting** — Common issues, WASM vs Native, debugging
