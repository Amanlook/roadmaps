# High-Level Design: Metrics & Log Ingestion Platform

## 1. Problem Statement

Design a unified observability platform that ingests, stores, and queries both time-series metrics and logs at scale. The system must handle metrics from 1 million hosts (100 metrics per host per minute), aggregate and downsample data for cost control, support real-time dashboards (Grafana), provide log aggregation and search, and power an alerting pipeline with configurable rules and notification channels.

---

## 2. Functional Requirements

- **Metrics ingestion**: Collect time-series metrics from agents on 1M+ hosts
- **Log ingestion**: Collect structured and unstructured logs from applications
- **Storage**: Time-series database for metrics; inverted index for logs
- **Querying**: Ad-hoc queries on metrics (PromQL-like) and logs (keyword search, filters)
- **Dashboards**: Real-time visualization (Grafana integration)
- **Alerting**: Rules engine evaluating conditions on metrics/logs → notifications (email, Slack, PagerDuty)
- **Sampling & downsampling**: Reduce data volume while preserving signal
- **Retention policies**: Hot/warm/cold tiers with configurable retention per tier
- **Multi-tenancy**: Isolate data and billing per team/service

## 3. Non-Functional Requirements

- **High Throughput**: 100M+ metrics data points per minute; 10M+ log lines per minute
- **Low Latency Ingestion**: Agent → queryable < 30 seconds
- **Query Performance**: Dashboard queries < 2 seconds; alerting evaluation < 5 seconds
- **Durability**: No data loss during ingestion (at-least-once delivery)
- **Availability**: 99.9% for ingestion; 99.95% for querying
- **Cost Efficiency**: Downsampling and tiered storage to manage multi-PB data

---

## 4. Capacity Estimation

### Metrics

```
Hosts:                     1,000,000
Metrics per host per min:  100
Data points per minute:    1M * 100 = 100 million
Data points per second:    100M / 60 ≈ 1.67 million/sec
Data points per day:       100M * 1,440 = 144 billion

Per data point:
  - metric_name (hashed, 8B)
  - timestamp (8B)
  - value (8B)
  - tags/labels (avg 50B: host, region, service, env)
  ≈ 74 bytes per point

Raw storage per day:  144B * 74 bytes = 10.66 TB/day
Raw storage per month: ~320 TB
With compression (10:1 for time-series): 32 TB/month

After downsampling:
  - 1-min resolution:  32 TB/month (hot, 7 days)
  - 5-min resolution:  6.4 TB/month (warm, 30 days)
  - 1-hour resolution: 533 GB/month (cold, 1 year)
  - Total retained: ~50 TB (all tiers, 1 year)
```

### Logs

```
Log-generating hosts:      500,000 (subset of total)
Log lines per host per min: 200
Log lines per minute:      500K * 200 = 100 million
Log lines per second:      100M / 60 ≈ 1.67 million/sec

Per log line:
  - timestamp (8B) + level (1B) + service (20B)
  - message (avg 300B) + metadata/tags (100B)
  ≈ 430 bytes per log line

Raw storage per day:  100M * 1,440 * 430 bytes = 61.9 TB/day
With compression (5:1): 12.4 TB/day

Retention:
  - Hot (Elasticsearch, 7 days):  7 * 12.4 = 86.8 TB
  - Warm (Elasticsearch, 30 days): 30 * 12.4 = 372 TB (reduced replicas)
  - Cold (S3, 1 year): archived, searchable on demand
```

### Bandwidth

```
Metrics ingestion: 1.67M points/sec * 74 bytes = 123 MB/s
Log ingestion:     1.67M lines/sec * 430 bytes = 718 MB/s
Total ingestion bandwidth: ~841 MB/s ≈ 6.7 Gbps

Kafka throughput (with replication factor 3): ~20 Gbps internal
```

---

## 5. API Design

### REST / gRPC APIs

```
# ── Metrics Ingestion ──

POST /api/v1/metrics/write
  Headers:
    Authorization: Bearer <api-key>
    Content-Type: application/x-protobuf
  Body (Prometheus remote_write format): {
    "timeseries": [
      {
        "labels": [
          {"name": "__name__", "value": "cpu_usage_percent"},
          {"name": "host", "value": "web-server-042"},
          {"name": "region", "value": "us-east-1"},
          {"name": "service", "value": "api-gateway"}
        ],
        "samples": [
          {"timestamp": 1714830000000, "value": 72.5},
          {"timestamp": 1714830060000, "value": 68.3}
        ]
      }
    ]
  }
  Response 200: { "samples_written": 2 }

# ── Metrics Querying ──

POST /api/v1/metrics/query
  Body: {
    "query": "avg(cpu_usage_percent{service='api-gateway', region='us-east-1'}) by (host)",
    "start": "2026-05-04T00:00:00Z",
    "end": "2026-05-04T23:59:59Z",
    "step": "5m"
  }
  Response 200: {
    "result_type": "matrix",
    "result": [
      {
        "metric": {"host": "web-server-042"},
        "values": [[1714830000, "72.5"], [1714830300, "69.1"], ...]
      }
    ]
  }

# ── Log Ingestion ──

POST /api/v1/logs/ingest
  Headers: Authorization: Bearer <api-key>
  Body: {
    "streams": [
      {
        "labels": {"service": "payment-service", "env": "production", "host": "pay-01"},
        "entries": [
          {
            "timestamp": "2026-05-04T14:30:00.123Z",
            "level": "ERROR",
            "message": "Payment gateway timeout after 5000ms",
            "trace_id": "abc123",
            "metadata": {"gateway": "stripe", "payment_id": "pay_789"}
          }
        ]
      }
    ]
  }
  Response 200: { "lines_ingested": 1 }

# ── Log Querying ──

POST /api/v1/logs/query
  Body: {
    "query": "service=payment-service AND level=ERROR AND message:timeout",
    "start": "2026-05-04T14:00:00Z",
    "end": "2026-05-04T15:00:00Z",
    "limit": 100,
    "sort": "desc"
  }
  Response 200: {
    "logs": [
      {
        "timestamp": "2026-05-04T14:30:00.123Z",
        "level": "ERROR",
        "service": "payment-service",
        "host": "pay-01",
        "message": "Payment gateway timeout after 5000ms",
        "trace_id": "abc123"
      }, ...
    ],
    "total_matches": 342
  }

# ── Alerting Rules ──

POST /api/v1/alerts/rules
  Body: {
    "name": "High CPU Usage",
    "query": "avg(cpu_usage_percent{service='api-gateway'}) > 90",
    "duration": "5m",
    "severity": "critical",
    "notifications": [
      {"channel": "pagerduty", "routing_key": "abc123"},
      {"channel": "slack", "webhook": "https://hooks.slack.com/..."}
    ],
    "labels": {"team": "platform"},
    "annotations": {"runbook": "https://wiki.internal/cpu-high"}
  }
  Response 201: { "rule_id": "rule_456" }

GET /api/v1/alerts/active
  Response 200: {
    "alerts": [
      {
        "rule_id": "rule_456",
        "name": "High CPU Usage",
        "status": "firing",
        "started_at": "2026-05-04T14:25:00Z",
        "value": 94.2,
        "labels": {"service": "api-gateway", "region": "us-east-1"}
      }
    ]
  }
```

---

## 6. System Architecture

```
  ┌──────────────────────────────────────────────────────────────────────────┐
  │                      Host / Application Layer                           │
  │                                                                         │
  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐        │
  │  │  Host 1     │  │  Host 2     │  │  Host 3     │  │  Host N     │        │
  │  │             │  │             │  │             │  │  (1M hosts) │        │
  │  │ ┌─────────┐ │  │ ┌─────────┐ │  │ ┌─────────┐ │  │ ┌─────────┐ │        │
  │  │ │ Metrics │ │  │ │ Metrics │ │  │ │ Metrics │ │  │ │ Metrics │ │        │
  │  │ │ Agent   │ │  │ │ Agent   │ │  │ │ Agent   │ │  │ │ Agent   │ │        │
  │  │ │(Telegraf│ │  │ │         │ │  │ │         │ │  │ │         │ │        │
  │  │ │ /OTel)  │ │  │ │         │ │  │ │         │ │  │ │         │ │        │
  │  │ └────┬────┘ │  │ └────┬────┘ │  │ └────┬────┘ │  │ └────┬────┘ │        │
  │  │      │      │  │      │      │  │      │      │  │      │      │        │
  │  │ ┌────┴────┐ │  │ ┌────┴────┐ │  │ ┌────┴────┐ │  │ ┌────┴────┐ │        │
  │  │ │  Log    │ │  │ │  Log    │ │  │ │  Log    │ │  │ │  Log    │ │        │
  │  │ │  Agent  │ │  │ │  Agent  │ │  │ │  Agent  │ │  │ │  Agent  │ │        │
  │  │ │(Fluentd │ │  │ │         │ │  │ │         │ │  │ │         │ │        │
  │  │ │ /Filebeat│ │  │ │         │ │  │ │         │ │  │ │         │ │        │
  │  │ └────┬────┘ │  │ └────┬────┘ │  │ └────┬────┘ │  │ └────┬────┘ │        │
  │  └──────┼──────┘  └──────┼──────┘  └──────┼──────┘  └──────┼──────┘        │
  └─────────┼────────────────┼────────────────┼────────────────┼───────────────┘
            │                │                │                │
            └────────┬───────┴────────────────┴────────┬───────┘
                     │                                 │
                     ▼                                 ▼
          ┌─────────────────────┐            ┌─────────────────────┐
          │  Regional Collector │            │  Regional Collector │
          │  (Aggregator)       │            │  (Aggregator)       │
          │                     │            │                     │
          │  - Batch metrics    │            │  - Batch logs       │
          │  - Pre-aggregate    │            │  - Parse/structure  │
          │  - Sample if needed │            │  - Filter noise     │
          │  - Compress         │            │  - Compress         │
          └──────────┬──────────┘            └──────────┬──────────┘
                     │                                  │
                     ▼                                  ▼
  ┌──────────────────────────────────────────────────────────────────────────┐
  │                         Kafka Cluster                                    │
  │                                                                          │
  │  ┌─────────────────────────┐    ┌─────────────────────────────────────┐  │
  │  │  Topic: raw-metrics     │    │  Topic: raw-logs                    │  │
  │  │  Partitions: 200        │    │  Partitions: 200                    │  │
  │  │  Replication: 3         │    │  Replication: 3                     │  │
  │  │  Retention: 72h         │    │  Retention: 72h                     │  │
  │  └─────────────────────────┘    └─────────────────────────────────────┘  │
  │                                                                          │
  │  ┌─────────────────────────┐    ┌─────────────────────────────────────┐  │
  │  │  Topic: alerts          │    │  Topic: downsampled-metrics         │  │
  │  │  Partitions: 50         │    │  Partitions: 100                    │  │
  │  └─────────────────────────┘    └─────────────────────────────────────┘  │
  └──────────┬──────────────────────────────────┬────────────────────────────┘
             │                                  │
    ┌────────┴────────┐                ┌────────┴────────┐
    │                 │                │                 │
    ▼                 ▼                ▼                 ▼
  ┌─────────────┐  ┌──────────────┐  ┌─────────────┐  ┌──────────────────┐
  │ Metrics     │  │ Metrics      │  │ Log         │  │ Log Indexer      │
  │ Writer      │  │ Downsampler  │  │ Processor   │  │ (Logstash /      │
  │             │  │              │  │             │  │  custom)         │
  │ Consumes    │  │ Flink job:   │  │ Consumes    │  │                  │
  │ raw-metrics │  │ 1m→5m→1h    │  │ raw-logs    │  │ Parse, enrich,   │
  │ topic       │  │ aggregation  │  │ topic       │  │ index into ES    │
  │             │  │              │  │             │  │                  │
  │ Batch write │  │ Produces to  │  │ Enrich:     │  │ Bulk indexing    │
  │ to TSDB     │  │ downsampled  │  │ - geo-IP    │  │ (5000 docs per   │
  │             │  │ -metrics     │  │ - service   │  │  batch)          │
  │             │  │ topic        │  │   metadata  │  │                  │
  └──────┬──────┘  └──────┬───────┘  │ - trace    │  └────────┬─────────┘
         │                │          │   correlation│          │
         │                │          └─────────────┘          │
         ▼                ▼                                    ▼
  ┌──────────────────────────────┐              ┌──────────────────────────┐
  │  Time-Series Database        │              │  Elasticsearch Cluster   │
  │  (InfluxDB / TimescaleDB /   │              │                          │
  │   Thanos + Prometheus)       │              │  Log storage + search    │
  │                              │              │                          │
  │  Hot tier (SSD, 7 days):     │              │  Hot (7 days): SSD       │
  │    1-minute resolution       │              │    20 shards * 3 nodes   │
  │    ~7 TB compressed          │              │                          │
  │                              │              │  Warm (30 days): HDD     │
  │  Warm tier (HDD, 30 days):   │              │    reduced replicas      │
  │    5-minute resolution       │              │                          │
  │    ~6.4 TB                   │              │  Cold (1 year): S3       │
  │                              │              │    searchable snapshots  │
  │  Cold tier (S3, 1 year):     │              │                          │
  │    1-hour resolution         │              │  Total: ~400+ TB         │
  │    ~6 TB                     │              │                          │
  └──────────────┬───────────────┘              └────────────┬─────────────┘
                 │                                           │
                 │                                           │
  ┌──────────────▼───────────────────────────────────────────▼──────────────┐
  │                        Query Layer                                      │
  │                                                                         │
  │  ┌───────────────────┐    ┌───────────────────┐    ┌─────────────────┐  │
  │  │  Metrics Query    │    │  Log Query         │    │  Unified Query  │  │
  │  │  Engine           │    │  Engine             │    │  API            │  │
  │  │                   │    │                     │    │                 │  │
  │  │  PromQL-like      │    │  Full-text search   │    │  Routes queries│  │
  │  │  queries          │    │  + structured       │    │  to correct    │  │
  │  │                   │    │  filters             │    │  backend       │  │
  │  │  Fan-out to       │    │                     │    │                 │  │
  │  │  TSDB shards      │    │  Fan-out to ES      │    │                 │  │
  │  │  + merge          │    │  shards + merge     │    │                 │  │
  │  └───────────────────┘    └───────────────────┘    └─────────────────┘  │
  └────────────────────────────────┬────────────────────────────────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │       Grafana                │
                    │                              │
                    │  - Metrics dashboards        │
                    │    (PromQL data source)       │
                    │  - Log exploration            │
                    │    (ES data source)           │
                    │  - Alerts visualization       │
                    │  - Custom dashboards          │
                    │    per team                   │
                    └──────────────────────────────┘

  ┌──────────────────────────────────────────────────────────────────────────┐
  │                      Alerting Pipeline                                   │
  │                                                                          │
  │  ┌───────────────────┐    ┌──────────────────┐    ┌──────────────────┐   │
  │  │  Rules Engine      │    │  Alert Manager    │    │  Notification    │   │
  │  │                    │    │                   │    │  Service         │   │
  │  │  - Load rules from │    │  - Deduplication  │    │                  │   │
  │  │    config DB       │    │  - Grouping       │    │  Channels:       │   │
  │  │  - Evaluate every  │    │  - Silencing      │    │  - PagerDuty     │   │
  │  │    15 seconds      │    │  - Inhibition     │    │  - Slack         │   │
  │  │  - Query TSDB +    │    │  - Escalation     │    │  - Email         │   │
  │  │    ES for data     │    │  - Routing by     │    │  - Webhook       │   │
  │  │  - Fire alert if   │    │    severity/team  │    │  - SMS           │   │
  │  │    condition met   │    │                   │    │                  │   │
  │  │    for `duration`  │    │                   │    │                  │   │
  │  └────────┬───────────┘    └────────┬──────────┘    └──────────────────┘   │
  │           │                         │                                     │
  │           │    alert.firing         │    notifications                     │
  │           └─────────────────────────┘                                     │
  └──────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Write Path (Metrics)

```
Agent → Collector → Kafka → Writer → TSDB

Detailed flow:

1. Metrics Agent (Telegraf / OpenTelemetry Collector) on each host:
   - Collects: CPU, memory, disk, network, application metrics
   - Scrape interval: 15 seconds
   - Buffers locally (disk-backed queue) if network unavailable
   - Batches: sends every 60 seconds (or 10K data points, whichever first)
   - Format: Prometheus remote_write (protobuf + snappy compression)

2. Regional Collector (aggregation layer):
   - Receives batches from 10K-50K agents
   - Pre-aggregates: compute sum/avg/p99 per metric per minute
     (reduces cardinality before Kafka)
   - Applies sampling rules (e.g., sample debug-level metrics at 10%)
   - Compresses and forwards to Kafka
   - Why this layer? Reduces Kafka throughput by 5-10x through pre-aggregation

3. Kafka (raw-metrics topic):
   - Partition key: hash(metric_name + host)
     → ensures all data points for same series go to same partition
     → enables ordered writes to TSDB
   - 200 partitions, replication factor 3
   - Retention: 72 hours (buffer for writer failures/replays)

4. Metrics Writer (consumer group):
   - Consumes from Kafka in batches (10K points per batch)
   - Batch-writes to TSDB (InfluxDB / TimescaleDB):
     - Group by time + metric name for efficient columnar storage
     - Write in chronological order (TSDB optimized for append-only)
   - Acknowledges Kafka offset only after successful TSDB write
     → at-least-once delivery (TSDB handles dedup by timestamp)

5. Time-Series Database:
   - Data organized in time-based chunks (e.g., 2-hour blocks)
   - Compression: gorilla encoding (timestamp delta-of-delta + XOR for values)
     → 10:1 compression ratio
   - Retention policies:
     Raw (1-min):   7 days  → then delete
     5-min avg:     30 days → then delete
     1-hour avg:    1 year  → then archive to S3
```

---

## 8. Write Path (Logs)

```
Agent → Collector → Kafka → Processor → Elasticsearch

1. Log Agent (Fluentd / Filebeat) on each host:
   - Tails application log files (stdout, /var/log/*, custom paths)
   - Parses: extract timestamp, level, message, structured fields
   - Buffers locally (memory + disk)
   - Sends in batches every 5 seconds

2. Log Processor (Logstash / custom):
   - Consumes from Kafka (raw-logs topic)
   - Pipeline:
     a. Parse: JSON, syslog, custom regex patterns
     b. Enrich: add geo-IP, service metadata, deployment version
     c. Correlate: attach trace_id for distributed tracing
     d. Filter: drop debug logs in production (configurable per service)
     e. Sample: sample INFO logs at 10% for high-volume services
     f. Transform: normalize field names, truncate long messages (> 10 KB)

3. Elasticsearch Indexer:
   - Bulk index: 5000 log lines per bulk request
   - Index pattern: logs-{service}-{date} (e.g., logs-payment-service-2026.05.04)
   - Daily index rotation
   - Index lifecycle management (ILM):
     Hot (0-7 days):   SSD nodes, 1 replica, 20 primary shards
     Warm (7-30 days):  HDD nodes, 0 replicas, force-merge to 1 segment
     Cold (30-365 days): S3 searchable snapshots (frozen tier)
     Delete: > 365 days
```

---

## 9. Read Path

```
Metrics Query (PromQL-like):
  ──────────────────────────────
  Query: avg(cpu_usage_percent{service="api-gw", region="us-east-1"}) by (host)
         for last 6 hours, step 5m

  1. Query engine parses PromQL
  2. Determine time range: 6h → likely in hot tier (1-min resolution)
  3. Identify series: resolve label matchers against TSDB index
     → find all series where service=api-gw AND region=us-east-1
  4. Fan-out: query relevant TSDB shards in parallel
  5. Each shard:
     - Read compressed time-series chunks for matching series
     - Decompress and filter by time range
     - Apply step (5m): aggregate 1-min points into 5-min buckets
     - Apply function (avg): compute average per bucket
  6. Merge results across shards
  7. Return time series per host

  Performance:
    - Hot queries (last 1h): < 500ms (data in memory/SSD cache)
    - Warm queries (last 7d): < 2s
    - Cold queries (> 30d): 5-30s (S3 fetch)

Log Query:
  ──────────
  Query: service=payment-service AND level=ERROR AND message:timeout
         for last 1 hour

  1. Determine index: logs-payment-service-2026.05.04
  2. Elasticsearch query:
     {
       "query": {
         "bool": {
           "filter": [
             {"term": {"service": "payment-service"}},
             {"term": {"level": "ERROR"}},
             {"range": {"@timestamp": {"gte": "now-1h"}}},
             {"match": {"message": "timeout"}}
           ]
         }
       },
       "sort": [{"@timestamp": "desc"}],
       "size": 100
     }
  3. ES scatters query to relevant shards → gathers results → merges
  4. Return matching log lines sorted by timestamp

  Performance:
    - Filtered by service (index routing): < 1s
    - Broad search across all services: 2-10s
```

---

## 10. Sampling, Aggregation & Downsampling

```
SAMPLING (ingestion-time):
  ─────────────────────────
  Purpose: Reduce volume of low-value data BEFORE storage

  Strategies:
  1. Head-based sampling:
     - Sample 100% of ERROR/WARN logs, 10% of INFO, 1% of DEBUG
     - Configurable per service
     - Applied at log agent or collector level

  2. Tail-based sampling:
     - Keep all logs for requests that had errors or high latency
     - Requires buffering recent logs and deciding retroactively
     - More expensive but preserves debug context

  3. Metric sampling:
     - High-cardinality metrics (per-request latency): sample 10%
     - Low-cardinality metrics (host CPU): keep 100%
     - Rule: if cardinality > 10K series for a metric, sample

AGGREGATION (pre-aggregation at collector):
  ──────────────────────────────────────────
  Instead of sending 1M individual CPU readings per minute:
    Collector computes: count, sum, min, max, p50, p99 per metric per minute
    Sends 6 values instead of 1M → 166,000x reduction

  Applied to high-cardinality metrics:
    http_request_duration per endpoint per status code
    → aggregate to histogram buckets at collector

DOWNSAMPLING (post-storage):
  ────────────────────────────
  Flink job runs periodically to create lower-resolution data:

  Raw (1-min resolution, 7 days):
    timestamp   | host       | cpu
    14:30:00    | web-01     | 72.5
    14:31:00    | web-01     | 68.3
    14:32:00    | web-01     | 71.0
    14:33:00    | web-01     | 69.5
    14:34:00    | web-01     | 73.2

  Downsampled to 5-min (30 days):
    timestamp   | host       | cpu_avg | cpu_min | cpu_max | cpu_count
    14:30:00    | web-01     | 70.9    | 68.3    | 73.2    | 5

  Downsampled to 1-hour (1 year):
    timestamp   | host       | cpu_avg | cpu_min | cpu_max | cpu_count
    14:00:00    | web-01     | 71.2    | 62.1    | 89.4    | 60

  Storage savings:
    Raw:     100M points/min * 7 days = 1 trillion points
    5-min:   20M points/min * 30 days = 864B points → 95% reduction from raw
    1-hour:  1.67M points/min * 365 days = 877B points

  Query engine auto-selects resolution:
    - Dashboard showing "last 1 hour" → raw (1-min)
    - Dashboard showing "last 7 days" → 5-min
    - Dashboard showing "last 3 months" → 1-hour
```

---

## 11. Alerting Pipeline

```
Alert Rule → Evaluation → Fire/Resolve → Alert Manager → Notification

┌──────────────────────────────────────────────────────────────────────┐
│ Alert Rule Example:                                                  │
│                                                                      │
│   name: "High Error Rate"                                            │
│   query: rate(http_errors_total{service="checkout"}[5m]) > 50        │
│   duration: 3m        (condition must be true for 3 minutes)         │
│   severity: critical                                                 │
│   team: payments                                                     │
│   notify: [pagerduty, slack:#payments-alerts]                        │
│   runbook: https://wiki.internal/checkout-errors                     │
└──────────────────────────────────────────────────────────────────────┘

Evaluation Flow:
  1. Rules Engine loads all active rules from config DB
  2. Every 15 seconds, for each rule:
     a. Execute query against TSDB (metrics) or ES (log-based alerts)
     b. Compare result against threshold
     c. Track state: INACTIVE → PENDING → FIRING → RESOLVED
        - INACTIVE → PENDING: threshold exceeded (start duration timer)
        - PENDING → FIRING: threshold exceeded for `duration` period
        - FIRING → RESOLVED: threshold no longer exceeded
  3. On state change, publish alert event to Kafka (alerts topic)

Alert Manager:
  ─────────────
  Consumes alert events from Kafka. Key functions:

  1. Deduplication:
     - Same alert firing from multiple evaluation replicas → keep one
     - Key: hash(rule_id + label set)

  2. Grouping:
     - Group related alerts: "5 hosts with high CPU in us-east-1"
       → single notification instead of 5

  3. Silencing:
     - Suppress alerts during maintenance windows
     - Manual silence: "silence checkout alerts for 2 hours"

  4. Inhibition:
     - If "datacenter down" alert is firing, suppress individual host alerts
     - Prevents alert storms

  5. Escalation:
     - Warning: Slack notification → 15 min → if not ack'd → PagerDuty
     - Critical: immediate PagerDuty + Slack

  6. Routing:
     - Route by team label: team=payments → #payments-alerts
     - Route by severity: critical → PagerDuty; warning → Slack only

Notification Service:
  ───────────────────
  - PagerDuty: create incident via Events API
  - Slack: post to channel with alert details + runbook link
  - Email: send templated email with graph snapshot
  - Webhook: POST to configured URL (custom integrations)
  - SMS: via Twilio for P0 alerts
  - On-call rotation: integrate with PagerDuty/OpsGenie schedule
```

---

## 12. Database Schema

### PostgreSQL (Config & Alert State)

```sql
CREATE TABLE alert_rules (
    rule_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(200) NOT NULL,
    query           TEXT NOT NULL,                -- PromQL or log query
    query_type      VARCHAR(10) NOT NULL,         -- metric, log
    threshold       FLOAT NOT NULL,
    comparison      VARCHAR(5) NOT NULL,          -- >, <, >=, <=, ==, !=
    duration        INTERVAL NOT NULL,            -- how long condition must hold
    severity        VARCHAR(20) NOT NULL,         -- info, warning, critical
    team            VARCHAR(100),
    labels          JSONB,
    annotations     JSONB,                        -- runbook, description
    notification_channels JSONB,                  -- [{channel, config}]
    enabled         BOOLEAN DEFAULT TRUE,
    created_by      VARCHAR(100),
    created_at      TIMESTAMP DEFAULT NOW(),
    updated_at      TIMESTAMP DEFAULT NOW()
);

CREATE TABLE alert_instances (
    instance_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rule_id         UUID NOT NULL REFERENCES alert_rules(rule_id),
    label_set       JSONB NOT NULL,               -- unique label combination
    status          VARCHAR(20) NOT NULL,          -- inactive, pending, firing, resolved
    value           FLOAT,
    started_at      TIMESTAMP,
    resolved_at     TIMESTAMP,
    last_evaluated  TIMESTAMP NOT NULL,
    notification_sent BOOLEAN DEFAULT FALSE,
    INDEX idx_alert_instances_rule (rule_id),
    INDEX idx_alert_instances_status (status)
);

CREATE TABLE notification_log (
    log_id          BIGSERIAL PRIMARY KEY,
    instance_id     UUID NOT NULL,
    channel         VARCHAR(50) NOT NULL,
    status          VARCHAR(20) NOT NULL,          -- sent, failed, acked
    sent_at         TIMESTAMP DEFAULT NOW(),
    acked_at        TIMESTAMP,
    acked_by        VARCHAR(100),
    error_message   TEXT
);

CREATE TABLE silences (
    silence_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    matchers        JSONB NOT NULL,                -- [{"label": "service", "value": "checkout"}]
    reason          TEXT,
    created_by      VARCHAR(100) NOT NULL,
    starts_at       TIMESTAMP NOT NULL,
    ends_at         TIMESTAMP NOT NULL,
    created_at      TIMESTAMP DEFAULT NOW()
);

CREATE TABLE retention_policies (
    policy_id       BIGSERIAL PRIMARY KEY,
    tenant_id       VARCHAR(100) NOT NULL,
    data_type       VARCHAR(10) NOT NULL,          -- metric, log
    tier            VARCHAR(10) NOT NULL,           -- hot, warm, cold
    resolution      INTERVAL,                      -- 1m, 5m, 1h (metrics only)
    retention_days  INT NOT NULL,
    INDEX idx_retention_tenant (tenant_id)
);
```

---

## 13. Scaling Strategies

### Ingestion Layer
- **Collectors**: horizontally scale by region; add collectors behind LB
- **Kafka**: add partitions for throughput; add brokers for capacity
- **Writers**: scale consumer group instances; each consumes subset of partitions

### Metrics Storage (TSDB)
- **Sharding**: by metric name hash or tenant ID
- **Thanos/Cortex**: multi-tenant, horizontally scalable Prometheus-compatible TSDB
- **Compaction**: background merge of time-series chunks for read efficiency
- **Replication**: replicate write to 2 TSDB instances for durability

### Log Storage (Elasticsearch)
- **Index per service per day**: limits shard sizes; enables per-service retention
- **Shard sizing**: target 30-50 GB per shard
- **Hot-warm-cold**: ILM moves indices to cheaper storage automatically
- **Frozen tier**: S3-backed searchable snapshots for cold data

### Alerting
- **Rules sharding**: partition rules across evaluator instances by hash(rule_id)
- **Alert Manager**: cluster mode with Raft for leader election
- **Rate limiting**: max 100 notifications per channel per hour

---

## 14. Bottlenecks & Trade-offs

| Concern | Mitigation |
|---|---|
| **1.67M metrics/sec ingestion** | Pre-aggregate at collectors; batch writes; horizontal Kafka + writers |
| **High cardinality explosion** | Limit label values (no user_id as metric label); enforce cardinality limits |
| **Elasticsearch index size** | Daily rotation; ILM policies; frozen tier for cold data |
| **Alert evaluation at scale** | Shard rules across evaluators; cache recent TSDB query results |
| **Kafka as bottleneck** | 200 partitions; separate clusters for metrics vs logs; tiered storage |
| **Query latency for long ranges** | Downsampled data for wide queries; auto-resolution selection |
| **Cost of multi-PB storage** | Aggressive downsampling; sampling; tiered storage; data TTLs |

### Key Trade-offs

1. **Push vs pull for metrics**: Push (agents send to collector) = works for dynamic environments (K8s). Pull (Prometheus scrape) = simpler but requires service discovery. Push is better at this scale
2. **Dedicated TSDB vs Elasticsearch for metrics**: TSDB = 10x better compression, purpose-built for time-series queries. ES can store metrics but inefficient. Use each for its strength
3. **Sampling accuracy vs cost**: 10% sampling of INFO logs saves 90% storage but may miss rare events. Tail-based sampling preserves error context but is more expensive
4. **Real-time alerting vs batch**: 15-second eval cycle = near real-time but high TSDB query load. 1-minute cycle = less load but slower detection. 15s is standard

---

## 15. Monitoring the Monitoring System

```
Meta-monitoring: observe the observability platform itself

Key metrics to track:
  - Ingestion lag: time from agent emit to TSDB/ES write (target: < 30s)
  - Kafka consumer lag per topic per consumer group
  - TSDB write throughput and error rate
  - ES indexing rate and bulk rejection rate
  - Alert evaluation duration (target: < 5s per rule)
  - Notification delivery success rate per channel
  - Query latency by query type (dashboard, alert, ad-hoc)
  - Storage usage per tier per tenant
  - Data loss rate: compare agent emit count vs stored count

Health checks:
  - Kafka broker health and under-replicated partitions
  - TSDB node health, disk usage, compaction backlog
  - ES cluster status (green/yellow/red), unassigned shards
  - Collector process health and buffer utilization
  - Alert evaluator heartbeat

Meta-alerting:
  - Use a SEPARATE, minimal monitoring stack for the monitoring system itself
  - Simple Prometheus + Alertmanager instance monitoring core infra
  - Prevents blind spots when main system is degraded
```

---
