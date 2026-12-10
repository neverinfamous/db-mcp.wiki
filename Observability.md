# Observability

`db-mcp` includes an end-to-end observability subsystem designed for enterprise monitoring, cost tracking, performance profiling, and capacity planning. It combines in-memory streaming aggregators, SQLite-backed persistence, a Prometheus `/metrics` exposition endpoint, an MCP resource for stdio/agent inspection, and optional OpenTelemetry API instrumentation.

---

## 🏗️ Architecture Overview

```
                          ┌────────────────────────┐
                          │    AI Agent / IDE      │
                          └───────────┬────────────┘
                                      │ Tool Calls / Queries
                                      ▼
┌────────────────────────────────────────────────────────────────────────┐
│ db-mcp Server                                                          │
│                                                                        │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ MetricsRegistry (In-Memory Streaming Aggregator)                 │  │
│  │  - Counters (calls, errors, tokens, cache hits/misses, http)     │  │
│  │  - Circular Buffers (1,000 samples for P50 / P95 / P99 latency)  │  │
│  │  - OpenTelemetry API Meter (@opentelemetry/api)                  │  │
│  └──────────────▲─────────────────────────────┬─────────────────────┘  │
│                 │ 5m Snapshot / 1s Delta Poll │ Format-time Exposition │
│                 ▼                             ▼                        │
│  ┌──────────────────────────────┐   ┌───────────────────────────────┐  │
│  │ SystemDb Sidecar             │   │ Prometheus /metrics Endpoint  │  │
│  │ (SQLite: metrics_snapshots,  │   │ (HTTP --port [3000] or        │  │
│  │  audit_logs)                 │   │  Stdio --port [3105/3130])    │  │
│  └──────────────┬───────────────┘   └───────────────┬───────────────┘  │
│                 │                                   │                  │
│                 ▼ MCP Resource Exposition           │                  │
│  ┌──────────────────────────────┐                   │                  │
│  │ sqlite://metrics Resource    │                   │                  │
│  │ (text/yaml)                  │                   │                  │
│  └──────────────┬───────────────┘                   │                  │
└─────────────────┼───────────────────────────────────┼──────────────────┘
                  │                                   │
                  ▼                                   ▼
          MCP Client / Agent                  Prometheus / Datadog
        (stdio & HTTP modes)                  (HTTP & Stdio modes)
```

The observability pipeline consists of five key components:

1. **`MetricsRegistry`**: A high-performance in-memory streaming aggregator that tracks tool calls, cumulative execution durations, categorized tool errors, execution latencies, token consumption, resource read volumes, schema cache performance, Redis rate-limiting health, HTTP bandwidth/errors, server metadata, and runtime stats. Latency percentiles ($p50$, $p95$, $p99$) and Redis Lua P95 latency are computed using bounded circular buffers (1,000 samples) to prevent unbounded memory growth. *(Tool metrics record directly across adapter tools, Code Mode inner tools, and server tools even when `--audit-log` or `--audit-reads` is disabled.)*
2. **`SystemDb` Sidecar**: When `--audit-log <path>` (other than `stderr`) is configured, audit rows and metrics snapshots are persisted to a WAL-mode SQLite database (`audit_logs` and `metrics_snapshots` tables, flushed every 5 minutes and on shutdown), and `MetricsRegistry` polls `audit_logs` every 1 second (`syncFromDb`) to aggregate deltas across concurrent/stdio processes. See [Audit Trail](Audit-Trail) for audit details.
3. **Prometheus `/metrics` Endpoint**: Passing `--metrics-export prometheus` exposes a standard Prometheus text endpoint at `/metrics` in **both** HTTP transport mode (mounted on `--port`, default `3000`) and stdio transport mode (spawns a lightweight Express `/metrics`-only listener on `--port`, default `3105`, bound to `--server-host`, default `127.0.0.1`).
4. **`sqlite://metrics` MCP Resource**: Registered as a standard MCP resource (`sqlite://metrics`) returning YAML-formatted (`text/yaml`) streaming metric summaries across **all** transport modes.
5. **OpenTelemetry API Integration & SDK Diagnostics**: Instruments core metrics using standard `@opentelemetry/api` calls (`gen_ai.server.request.duration`, `gen_ai.server.request.count`, `gen_ai.server.token.usage`). These calls operate as zero-overhead no-ops unless a global `MeterProvider` is registered by an OpenTelemetry SDK. MCP SDK internal `debug`/`warn` diagnostics route through `db-mcp`'s redacted, `stderr`-only `Logger` (`createSdkLoggerAdapter`, respecting `LOG_LEVEL`), while SDK-level `openTelemetry` tracing remains off by default to avoid overlapping duration histograms and unredacted span exceptions.

---

## 🚦 Transport Modes

| Feature | HTTP Mode (`--transport http`) | Stdio Mode (`--transport stdio`) |
|---|---|---|
| **Prometheus `/metrics`** | ✅ Mounted on HTTP port (`--port`, default `3000`) | ✅ Lightweight `/metrics` listener spawned when `--metrics-export prometheus` is set (`--port`, default `3105`) |
| **`sqlite://metrics` MCP Resource** | ✅ Accessible via MCP `resources/read` (`text/yaml`) | ✅ Accessible via MCP `resources/read` (`text/yaml`) |
| **OpenTelemetry API** | ✅ Active (if `MeterProvider` is registered) | ✅ Active (if `MeterProvider` is registered) |
| **SystemDb Persistence** | ✅ Active (if `--audit-log <file>` is configured) | ✅ Active (if `--audit-log <file>` is configured) |

### HTTP Mode

In HTTP mode, external scrapers (Prometheus, Datadog Agent, VictoriaMetrics, OpenTelemetry Collector) can scrape the `/metrics` endpoint on the server's listener port (note that when OAuth or `MCP_AUTH_TOKEN` is enabled, `/metrics` sits behind auth middleware unless `/metrics` is added to `oauth.publicPaths` or scraped with a bearer token):

```bash
node dist/cli.js --transport http --port 3100 --no-auth-enforcement \
  --metrics-export prometheus --allowed-io-roots "$(pwd)/data" \
  --sqlite-native ./data/db.sqlite --audit-log ./data/audit.db --audit-reads
```

### Stdio Mode

In stdio mode (used by desktop IDEs like Antigravity, Claude Desktop, Cursor, and VS Code), `db-mcp` binds no HTTP port by default — **or**, when `--metrics-export prometheus` is passed, spawns a dedicated `/metrics`-only HTTP listener on `--port` (default `3105`, e.g., `--port 3130`):

```bash
node dist/cli.js --transport stdio --port 3130 \
  --metrics-export prometheus \
  --sqlite-native ./data/db.sqlite --audit-log ./data/audit.db --audit-reads
```

Metrics are also exposed directly over MCP stdio:
- **URI**: `sqlite://metrics`
- **MIME Type**: `text/yaml`
- **Access**: Clients and AI agents can inspect server metrics at any time by reading the `sqlite://metrics` resource.

---

## 📊 Complete Metrics Reference

All metrics exposed via the Prometheus exposition endpoint:

| Metric | Type | Labels | Description |
|---|---|---|---|
| `db_mcp_tool_calls_total` | counter | `tool` | Total invocations per tool |
| `db_mcp_tool_errors_total` | counter | `tool` | Total execution errors per tool |
| `db_mcp_tool_errors_by_category_total` | counter | `tool`, `category` | Total execution errors per tool grouped by canonical `ErrorCategory` (omitted when zero errors have occurred) |
| `db_mcp_tool_duration_seconds_total` | counter | `tool` | Cumulative execution duration per tool in seconds (persisted across restarts via `SystemDb`) |
| `db_mcp_tool_tokens_total` | counter | `tool` | Combined input + output token estimate |
| `db_mcp_tool_latency_ms_p50` | gauge | `tool` | P50 (median) execution latency in milliseconds |
| `db_mcp_tool_latency_ms_p95` | gauge | `tool` | P95 execution latency in milliseconds |
| `db_mcp_tool_latency_ms_p99` | gauge | `tool` | P99 execution latency in milliseconds |
| `gen_ai_usage_prompt_tokens_total` | counter | `tool` | Approximate input tokens (OTel semantic convention) |
| `gen_ai_usage_completion_tokens_total` | counter | `tool` | Approximate output tokens (OTel semantic convention) |
| `gen_ai_usage_completion_tokens_per_call` | gauge | `tool` | Average output tokens per call (derived gauge) |
| `db_mcp_resource_reads_total` | counter | `resource` | Total resource read invocations per resource URI |
| `db_mcp_resource_read_bytes_total` | counter | `resource` | Total UTF-8 payload bytes served across resource reads per resource URI |
| `db_mcp_cache_hits_total` | counter | — | Schema cache hit count |
| `db_mcp_cache_misses_total` | counter | — | Schema cache miss count |
| `db_mcp_cache_items` | gauge | — | Current number of entries in the schema cache |
| `db_mcp_cache_evictions_total` | counter | — | Total schema cache evictions (TTL expiry + manual clears) |
| `db_mcp_redis_rate_limit_exceeded_total` | counter | — | Total Redis-backed rate-limit rejections across HTTP and Code Mode |
| `db_mcp_redis_fallback_to_memory_total` | counter | — | Total fallbacks from Redis to in-memory rate limiting when Redis is unavailable |
| `db_mcp_redis_connected` | gauge | — | Redis connection status across active subsystems (`1` = connected, `0` = disconnected) |
| `db_mcp_redis_lua_eval_latency_p95_ms` | gauge | — | P95 Redis Lua rate-limit script evaluation latency in milliseconds |
| `db_mcp_http_errors_total` | counter | `status_code` | Total HTTP 4xx and 5xx response count by status code (omitted when zero HTTP errors have occurred) |
| `db_mcp_http_rx_bytes_total` | counter | — | Cumulative HTTP transport request payload bytes received |
| `db_mcp_http_tx_bytes_total` | counter | — | Cumulative HTTP transport response payload bytes transmitted |
| `db_mcp_server_info` | gauge | `version`, `adapter`, `node_version`, `platform` | Static server build and runtime metadata gauge (`1`, with `adapter` set write-once to `native`, `wasm`, or `none`) |
| `db_mcp_uptime_seconds` | gauge | — | Total server uptime in seconds |
| `nodejs_heap_size_used_bytes` | gauge | — | V8 heap memory currently used in bytes |
| `nodejs_heap_size_total_bytes` | gauge | — | Total V8 heap memory allocated in bytes |
| `nodejs_rss_bytes` | gauge | — | Resident Set Size (RSS) process memory in bytes |
| `nodejs_active_handles_total` | gauge | — | Number of active Node.js event loop handles |
| `nodejs_active_requests_total` | gauge | — | Number of active Node.js libuv requests |

---

## 🤖 OpenTelemetry `gen_ai.*` Semantic Conventions

`db-mcp` implements a **dual-metric approach** to balance backward compatibility with emerging OpenTelemetry GenAI observability standards:

```
Tool Execution
   │
   ├── Input Tokens  (args JSON)   ──► gen_ai_usage_prompt_tokens_total{tool="..."}
   │                                              │
   │                                              ▼
   │                                   db_mcp_tool_tokens_total{tool="..."} (Combined)
   │                                              ▲
   └── Output Tokens (result payload) ──► gen_ai_usage_completion_tokens_total{tool="..."}
                                                  │
                                                  ▼
                                       gen_ai_usage_completion_tokens_per_call{tool="..."}
```

1. **Combined Token Counter (`db_mcp_tool_tokens_total`)**:
   - Backward-compatible total representing the sum of estimated prompt tokens and completion tokens.
   - Ideal for single-value dashboard panels tracking aggregate LLM context bandwidth.
2. **Split Token Counters (`gen_ai_usage_*`)**:
   - `gen_ai_usage_prompt_tokens_total`: Input payload size (arguments passed into the tool).
   - `gen_ai_usage_completion_tokens_total`: Output payload size (data returned by the tool).
   - `gen_ai_usage_completion_tokens_per_call`: Instantaneous ratio of completion tokens to total tool invocations, helping identify tools returning excessively large payloads.
3. **Token Estimation Heuristic**:
   - Token calculations use a content-aware byte heuristic (~3 bytes/token for JSON, ~3.5 for SQL, ~4 for plain text) on serialized payloads.
   - `SystemDb` `metrics_snapshots` persists exact `inputTokens`, `outputTokens`, and `total_duration_ms` totals alongside combined `tokens` so server restarts preserve `gen_ai_usage_*` and `db_mcp_tool_duration_seconds_total` counter monotonicity without false resets.
   - This provides low-overhead, zero-dependency token estimation without incurring the runtime latency of a full BPE/tiktoken tokenizer.

---

## 🔌 Integration Guides

Example configurations are available in the repository under [`examples/observability/`](https://github.com/neverinfamous/db-mcp/tree/main/examples/observability).

### Prometheus

Add a scrape job to your `prometheus.yml` (`examples/observability/docker-compose.monitoring.yml` runs `prom/prometheus` using the pinned tag in that file on `http://localhost:9099` alongside `db-mcp-monitoring` on `http://localhost:3120`):

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'db-mcp'
    honor_labels: true
    metrics_path: '/metrics'
    static_configs:
      - targets: ['db-mcp:3100'] # Or ['host.docker.internal:3130'] when scraping a host stdio listener from Docker
```

### Datadog

Enable Datadog OpenMetrics Autodiscovery by applying container labels in your `docker-compose.yml` (and import the 21-widget Datadog dashboard JSON from [`examples/observability/datadog-dashboard.json`](https://github.com/neverinfamous/db-mcp/blob/main/examples/observability/datadog-dashboard.json) via the Datadog UI, API, or `pup`):

```yaml
services:
  db-mcp:
    image: writenotenow/db-mcp:latest
    command: >
      --transport http --port 3100 --server-host 0.0.0.0
      --metrics-export prometheus
      --no-auth-enforcement
      --allowed-io-roots /app/data
      --sqlite-native /app/data/database.db
      --audit-log /app/data/audit.db
      --audit-reads
    environment:
      - NODE_ENV=development # In production, set REDIS_URL (or FORCE_IN_MEMORY_RATE_LIMIT=true)
      - ALLOWED_HOSTS=localhost,127.0.0.1,db-mcp
      - MCP_ALLOW_INSECURE_NON_LOOPBACK=true # Dev-only; use MCP_AUTH_TOKEN or OAuth in production
    labels:
      tags.datadoghq.com/env: development
      tags.datadoghq.com/service: db-mcp
      com.datadoghq.ad.check_names: '["openmetrics"]'
      com.datadoghq.ad.init_configs: '[{}]'
      com.datadoghq.ad.instances: |-
        [{
          "reported_hostname": "${DD_REPORTED_HOSTNAME:-db-mcp-host}",
          "openmetrics_endpoint": "http://db-mcp:3100/metrics",
          "namespace": "db_mcp",
          "metrics": ["db_mcp*", "gen_ai*", "nodejs*"],
          "max_returned_metrics": 10000,
          "send_monotonic_counter": true,
          "timeout": 10,
          "min_collection_interval": 15,
          "tags": ["service:db-mcp", "env:development"]
        }]
```

> [!NOTE]
> - Use Docker Autodiscovery v2 labels as the **single** Datadog scrape source—never pair AD labels with a duplicate static `openmetrics.d/conf.yaml` in the Datadog Agent container.
> - Datadog automatically translates standard Prometheus `_total` suffixes into `.count` metrics (e.g., `db_mcp_tool_calls_total` becomes `db_mcp.db_mcp_tool_calls.count`).

**Datadog Container Hardening Best Practices:**
- Set `DD_EXTRA_PERFORMANCE_METRICS: false` on the Datadog Agent container to avoid deprecated high-overhead system metrics.
- Isolate container introspection safely with `pid: host`, `cgroup: host` (not `cgroupns_mode: host`), `mem_limit: 1536m`, and `stop_grace_period: 30s` (so buffered metrics and logs flush cleanly on container shutdown).
- Enforce integer `timeout: 10` and `max_returned_metrics: 10000` on OpenMetrics v2 instances.

### Grafana

`examples/observability/docker-compose.monitoring.yml` runs `grafana/grafana` using the pinned tag in that file (`mem_limit: 768m`) on `http://localhost:3011` (`admin` / `admin`) with the Prometheus datasource and `examples/observability/grafana-dashboard.json` (`db-mcp Overview`) **auto-provisioned** on startup. *(After upgrading Grafana container versions, perform a browser hard refresh `Ctrl+Shift+R` if cached SPA panel chunks show `"Error loading: stat"`.)*

### Loki & Grafana Alloy (`--audit-log stderr`)

When shipping container `stderr` JSONL logs (`--audit-log stderr`) or bind-mounted files into Loki, apply WSL2 memory and filesystem hardening:

- **Loki Resource Limits**: Set `mem_limit: 512m` and `GOMEMLIMIT=400MiB` on the Loki container.
- **Grafana Alloy File Tailing (WSL2 `9p`)**: If tailing mounted JSONL files across `/mnt/c` (`9p`), configure `sync_period = "10s"`, `tail_from_end = true`, and `file_watch { min_poll_frequency = "1s" max_poll_frequency = "5s" }` to avoid rotation re-read loops.

### OpenTelemetry Collector

`db-mcp` instruments internal operations with `@opentelemetry/api`. When running `db-mcp` with an OpenTelemetry Node.js SDK auto-instrumentation or registering a global `MeterProvider`, all `gen_ai.server.*` instruments automatically emit metrics directly to your OTel Collector or APM backend (e.g., Dynatrace, Honeycomb, New Relic, AWS CloudWatch).

---

## ⚙️ Configuration Reference

### CLI Flags & Environment Variables

| Flag | Environment Variable | Default | Description |
|---|---|---|---|
| `--metrics-export prometheus` | `METRICS_EXPORT=prometheus` | _disabled_ | Enables the Prometheus exposition endpoint on `/metrics` (HTTP & stdio modes) |
| `--port, -p <port>` | — | `3000` (HTTP) / `3105` (stdio) | Listener port for HTTP transport or the dedicated stdio `/metrics` listener |
| `--server-host <host>` | `MCP_HOST=<host>` (fallback: `HOST`) | `127.0.0.1` (HTTP & stdio) | Bind address for HTTP transport or stdio `/metrics` listener (non-loopback stdio `/metrics` also requires `MCP_ALLOW_UNAUTHENTICATED_METRICS=true`) |
| — | `MCP_ALLOW_UNAUTHENTICATED_METRICS` | `false` | Opt-in required to bind unauthenticated stdio `/metrics` listener to non-loopback hosts (e.g., `0.0.0.0`) |
| — | `ALLOWED_HOSTS` | Loopback (+ `host.docker.internal` & RFC1918 on `0.0.0.0` stdio `/metrics` with `MCP_ALLOW_UNAUTHENTICATED_METRICS=true`) | Comma-separated `Host` header allowlist for HTTP transport and stdio `/metrics` |
| `--audit-log <path>` | `AUDIT_LOG=<path>` | _disabled_ | Path to the SQLite `SystemDb` database (or `stderr` for JSONL) |
| `--encryption-key <key>` | `DB_ENCRYPTION_KEY` | _disabled_ | SQLCipher encryption key for the main SQLite database (`DB_ENCRYPTION_KEY` env var is required to also encrypt the `SystemDb` audit sidecar at rest, native only) |
| `--audit-reads` | `AUDIT_READS=true` | `false` | Enables audit logging (`audit_logs` table) for read-scoped tools; Prometheus tool/token metrics always record regardless of this flag |
| `--audit-no-redact` | `AUDIT_REDACT=false` | `true` (redacted) | Disables redaction of tool input parameters in audit logs |

For a complete list of server options, see [Configuration](Configuration).

---

## 🔍 Troubleshooting & FAQ

### Stdio Mode: Where is the `/metrics` endpoint?
When `db-mcp` runs in stdio mode, pass `--metrics-export prometheus` (and optionally `--port <port>`, default `3105`, e.g., `--port 3130`) to spawn a lightweight `/metrics`-only HTTP server (`text/plain; version=0.0.4; charset=utf-8`) protected by `Host` header validation (`ALLOWED_HOSTS`; binding to a non-loopback host such as `0.0.0.0` requires `MCP_ALLOW_UNAUTHENTICATED_METRICS=true`, which also auto-allows loopback, `host.docker.internal`, and RFC1918 private IPv4 literals such as the WSL2 gateway IP when `ALLOWED_HOSTS` is unset). Pair with `--audit-log <path>` (and `--audit-reads` if sharing read-tool history across processes via `audit_logs` `requestId`-deduplicated syncing). MCP clients can also read the `sqlite://metrics` (`text/yaml`) resource directly over stdio without any HTTP listener.

### How are errors and HTTP rejections tracked?
- **Tool failures**: Both thrown exceptions and graceful MCP error payloads (`{ success: false }`, `isError: true`, `structuredContent.success === false`, and JSON inside `<database_output>`) increment `db_mcp_tool_errors_total{tool}` and `db_mcp_tool_errors_by_category_total{tool,category}` (validated against the 12 canonical `ErrorCategory` values).
- **HTTP traffic & errors**: `db_mcp_http_rx_bytes_total`, `db_mcp_http_tx_bytes_total`, and `db_mcp_http_errors_total{status_code}` wrap the full Express HTTP middleware chain non-destructively so early `403`/`401`/`429` rejections and streaming SSE responses are counted alongside handler traffic (`/metrics` is exempt from rate limiting).

### Are token estimates exact?
Token estimates use a content-aware heuristic (~3 bytes/token for JSON payloads, ~3.5 for SQL, ~4 for plain text). While approximate, this provides consistent, fast relative cost accounting without the memory and CPU overhead of running a full LLM tokenizer per request.

### Why do unused tools appear with 0 values on first scrape?
`db-mcp` pre-registers all active tool names in the `MetricsRegistry` at server startup. This guarantees that Prometheus and Datadog discovery mechanisms receive the full label set on the very first scrape, preventing missing-metric alerts or missing time-series gaps.

---

## 🔗 Related Pages

- [Audit Trail](Audit-Trail) — SQLite `SystemDb` & `stderr` JSONL audit logging and pre-mutation backups
- [Configuration](Configuration) — Full CLI flags and environment variables
- [HTTP Transport](HTTP-Transport) — Streamable HTTP endpoints and server configuration
- [Docker Deployment](Docker-Deployment) — Production container deployment patterns
- [Resources & Prompts](Resources-and-Prompts) — `sqlite://metrics` and `sqlite://health` resource details
- [Capacity Planning](Capacity-Planning) — Memory sizing, connection limits, and token budgets
- [Performance Tuning](Performance-Tuning) — Optimization techniques for high-throughput deployments
- [Troubleshooting](Troubleshooting) — Common operational issues and solutions
