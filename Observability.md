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
│  └──────────────┬─────────────────────────────┬─────────────────────┘  │
│                 │                             │                        │
│                 ▼ Periodic Snapshot           ▼ Format-time Exposition │
│  ┌──────────────────────────────┐   ┌───────────────────────────────┐  │
│  │ SystemDb Sidecar             │   │ Prometheus /metrics Endpoint  │  │
│  │ (SQLite: metrics_snapshots,  │   │ (HTTP Transport, Port 3100)   │  │
│  │  audit_logs)                 │   └───────────────┬───────────────┘  │
│  └──────────────────────────────┘                   │                  │
│                 │                                   │                  │
│                 ▼ MCP Resource Exposition           │                  │
│  ┌──────────────────────────────┐                   │                  │
│  │ sqlite://metrics Resource    │                   │                  │
│  │ (Available in all transports)│                   │                  │
│  └──────────────┬───────────────┘                   │                  │
└─────────────────┼───────────────────────────────────┼──────────────────┘
                  │                                   │
                  ▼                                   ▼
          MCP Client / Agent                  Prometheus / Datadog
        (stdio & HTTP modes)                     (HTTP mode)
```

The observability pipeline consists of five key components:

1. **`MetricsRegistry`**: A high-performance in-memory streaming aggregator that tracks tool calls, execution latencies, token consumption, schema cache performance, HTTP errors, and runtime stats. Latency percentiles ($p50$, $p95$, $p99$) are computed using a bounded circular buffer (1,000 samples per tool) to prevent unbounded memory growth.
2. **`SystemDb` Sidecar**: When `--audit-log <path>` is configured, metrics snapshots and audit logs are periodically flushed to an embedded SQLite database (`metrics_snapshots` and `audit_logs` tables), enabling cross-restart historical analysis. See [[Audit Trail]] for audit details.
3. **Prometheus `/metrics` Endpoint**: In HTTP transport mode with `--metrics-export prometheus`, the server serves a standard Prometheus text exposition endpoint at `/metrics`.
4. **`sqlite://metrics` MCP Resource**: Registered as a standard MCP resource (`sqlite://metrics`) returning JSON-formatted streaming metric summaries. Works across **all** transport modes (stdio, HTTP, SSE).
5. **OpenTelemetry API Integration**: Instruments core metrics using standard `@opentelemetry/api` calls (`gen_ai.server.request.duration`, `gen_ai.server.request.count`, `gen_ai.server.token.usage`). These calls operate as zero-overhead no-ops unless a global `MeterProvider` is registered by an OpenTelemetry SDK.

---

## 🚦 Transport Modes

| Feature | HTTP Mode (`--transport http`) | Stdio Mode (`--transport stdio`) |
|---|---|---|
| **Prometheus `/metrics`** | ✅ Available on configured HTTP port (e.g., `http://host:3100/metrics`) | ❌ No HTTP listener spawned |
| **`sqlite://metrics` MCP Resource** | ✅ Accessible via MCP `resources/read` | ✅ Accessible via MCP `resources/read` |
| **OpenTelemetry API** | ✅ Active (if `MeterProvider` is registered) | ✅ Active (if `MeterProvider` is registered) |
| **SystemDb Persistence** | ✅ Active (if `--audit-log` is configured) | ✅ Active (if `--audit-log` is configured) |

### HTTP Mode

In HTTP mode, external scrapers (Prometheus, Datadog Agent, VictoriaMetrics, OpenTelemetry Collector) can scrape the `/metrics` endpoint on the server's listener port.

```bash
node dist/cli.js --transport http --port 3100 --metrics-export prometheus --sqlite-native ./data/db.sqlite
```

### Stdio Mode

In stdio mode (the standard connection method for desktop IDEs like Claude Desktop, Cursor, and VS Code), the process communicates over standard input/output without binding an HTTP port. Metrics are exposed through the MCP resource mechanism:

- **URI**: `sqlite://metrics`
- **MIME Type**: `application/json`
- **Access**: Clients and AI agents can inspect server metrics at any time by reading the `sqlite://metrics` resource.

---

## 📊 Complete Metrics Reference

All metrics exposed via the Prometheus exposition endpoint:

| Metric | Type | Labels | Description |
|---|---|---|---|
| `db_mcp_tool_calls_total` | counter | `tool` | Total invocations per tool |
| `db_mcp_tool_errors_total` | counter | `tool` | Total execution errors per tool |
| `db_mcp_tool_tokens_total` | counter | `tool` | Combined input + output token estimate |
| `db_mcp_tool_latency_ms_p50` | gauge | `tool` | P50 (median) execution latency in milliseconds |
| `db_mcp_tool_latency_ms_p95` | gauge | `tool` | P95 execution latency in milliseconds |
| `db_mcp_tool_latency_ms_p99` | gauge | `tool` | P99 execution latency in milliseconds |
| `gen_ai_usage_prompt_tokens_total` | counter | `tool` | Approximate input tokens (OTel semantic convention) |
| `gen_ai_usage_completion_tokens_total` | counter | `tool` | Approximate output tokens (OTel semantic convention) |
| `gen_ai_usage_completion_tokens_per_call` | gauge | `tool` | Average output tokens per call (derived gauge) |
| `db_mcp_resource_reads_total` | counter | `resource` | Total resource read invocations per resource URI |
| `db_mcp_cache_hits_total` | counter | — | Schema cache hit count |
| `db_mcp_cache_misses_total` | counter | — | Schema cache miss count |
| `db_mcp_cache_items_total` | gauge | — | Current number of entries in the schema cache |
| `db_mcp_cache_evictions_total` | counter | — | Total schema cache evictions (TTL expiry + manual clears) |
| `db_mcp_http_errors_total` | counter | `status_code` | Total HTTP 4xx and 5xx response count by status code |
| `db_mcp_uptime_seconds` | gauge | — | Total server uptime in seconds |
| `nodejs_heap_size_used_bytes` | gauge | — | V8 heap memory currently used in bytes |
| `nodejs_heap_size_total_bytes` | gauge | — | Total V8 heap memory allocated in bytes |
| `nodejs_rss_bytes` | gauge | — | Resident Set Size (RSS) process memory in bytes |
| `nodejs_active_handles_total` | gauge | — | Number of active Node.js event loop handles |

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
   - Token calculations use an optimized ~4 bytes/characters per token heuristic on serialized payloads.
   - This provides low-overhead, zero-dependency token estimation without incurring the runtime latency of a full BPE/tiktoken tokenizer.

---

## 🔌 Integration Guides

Example configurations are available in the repository under [`examples/observability/`](file:///c:/Users/chris/Desktop/db-mcp/examples/observability/).

### Prometheus

Add a scrape job to your `prometheus.yml`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'db-mcp'
    metrics_path: '/metrics'
    static_configs:
      - targets: ['db-mcp:3100']
```

### Datadog

Enable Datadog OpenMetrics Autodiscovery by applying container labels in your `docker-compose.yml`:

```yaml
services:
  db-mcp:
    image: neverinfamous/db-mcp:latest
    command: >
      --transport http --port 3100
      --metrics-export prometheus
      --audit-log /data/audit.db
      --audit-reads
    labels:
      com.datadoghq.ad.check_names: '["openmetrics"]'
      com.datadoghq.ad.init_configs: '[{}]'
      com.datadoghq.ad.instances: |-
        [{
          "openmetrics_endpoint": "http://%%host%%:3100/metrics",
          "namespace": "db_mcp",
          "metrics": ["db_mcp*", "gen_ai*", "nodejs*"],
          "send_monotonic_counter": true,
          "timeout": 10,
          "min_collection_interval": 15,
          "tags": ["service:db_mcp", "env:production"]
        }]
```

> [!NOTE]
> Datadog automatically translates standard Prometheus `_total` suffixes into `.count` metrics (e.g., `db_mcp_tool_calls_total` becomes `db_mcp.db_mcp_tool_calls.count`).

### Grafana

A pre-built dashboard JSON definition is available in `examples/observability/grafana-dashboard.json`. To import:
1. Open Grafana UI (`http://localhost:3000` or `http://localhost:3001`).
2. Navigate to **Dashboards** → **New** → **Import**.
3. Upload `grafana-dashboard.json` or paste its contents.
4. Select your Prometheus data source.

### OpenTelemetry Collector

`db-mcp` instruments internal operations with `@opentelemetry/api`. When running `db-mcp` with an OpenTelemetry Node.js SDK auto-instrumentation or registering a global `MeterProvider`, all `gen_ai.server.*` instruments automatically emit metrics directly to your OTel Collector or APM backend (e.g., Dynatrace, Honeycomb, New Relic, AWS CloudWatch).

---

## ⚙️ Configuration Reference

### CLI Flags & Environment Variables

| Flag | Environment Variable | Default | Description |
|---|---|---|---|
| `--metrics-export prometheus` | `METRICS_EXPORT=prometheus` | _disabled_ | Enables the Prometheus exposition endpoint on `/metrics` (HTTP transport only) |
| `--audit-log <path>` | `AUDIT_LOG=<path>` | _disabled_ | Path to the SQLite SystemDb database for audit logging and metrics snapshots |
| `--audit-reads` | `AUDIT_READS=true` | _disabled_ | Enables audit logging for read-scoped tools (contributes read tool calls to token metrics) |
| `--audit-no-redact` | `AUDIT_REDACT=false` | _false_ (redacted) | Disables redaction of tool input parameters in audit logs |

For a complete list of server options, see [[Configuration]].

---

## 🔍 Troubleshooting & FAQ

### Stdio Mode: Where is the `/metrics` endpoint?
When `db-mcp` runs in stdio mode (e.g. spawned as a subprocess by Claude Desktop or Cursor), it does not start an HTTP listener. To inspect metrics in stdio mode:
- Query the `sqlite://metrics` MCP resource from your MCP client.
- Alternatively, launch `db-mcp` with `--transport http` if you require an external HTTP scraper.

### Are token estimates exact?
Token estimates use a ~4 bytes/token heuristic over the JSON payload representation. While approximate, this provides consistent, fast relative cost accounting without the memory and CPU overhead of running a full LLM tokenizer per request.

### Why do unused tools appear with 0 values on first scrape?
`db-mcp` pre-registers all active tool names in the `MetricsRegistry` at server startup. This guarantees that Prometheus and Datadog discovery mechanisms receive the full label set on the very first scrape, preventing missing-metric alerts or missing time-series gaps.

---

## 🔗 Related Pages

- [[Audit Trail]] — JSONL audit logging, SystemDb schemas, and pre-mutation backups
- [[Configuration]] — Full CLI flags and environment variables
- [[HTTP Transport]] — HTTP endpoints, SSE streaming, and server configuration
- [[Docker Deployment]] — Production container deployment patterns
- [[Capacity Planning]] — Memory sizing, connection limits, and token budgets
- [[Performance Tuning]] — Optimization techniques for high-throughput deployments
- [[Troubleshooting]] — Common operational issues and solutions
