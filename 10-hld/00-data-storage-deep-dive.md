# Data Storage, Messaging, and Async Patterns — Deep Dive

This reference covers advanced storage internals, distributed transactions,
messaging patterns, stream processing, workflow orchestration, and distributed
systems primitives. These are the "depth" topics that distinguish strong
system design answers.

---

## 1. Database Internals

### Transaction Isolation Levels

Isolation levels control what concurrent transactions can see of each other's
uncommitted or committed changes.

```
  Phenomena:

  Dirty Read:       Transaction reads data written by another
                    uncommitted transaction.

  Non-Repeatable    Transaction reads same row twice and gets
  Read:             different values (another txn committed
                    an UPDATE between reads).

  Phantom Read:     Transaction re-executes a query and gets
                    different SET of rows (another txn committed
                    an INSERT/DELETE between reads).
```

| Isolation Level  | Dirty Read | Non-Repeatable Read | Phantom Read |
|------------------|------------|---------------------|--------------|
| Read Uncommitted | Possible   | Possible            | Possible     |
| Read Committed   | Prevented  | Possible            | Possible     |
| Repeatable Read  | Prevented  | Prevented           | Possible     |
| Serializable     | Prevented  | Prevented           | Prevented    |

```
  Trade-off spectrum:

  Read Uncommitted ◀──────────────────────▶ Serializable
  Fast, high concurrency                    Slow, low concurrency
  Weak guarantees                           Strong guarantees

  Most databases default to Read Committed (PostgreSQL)
  or Repeatable Read (MySQL InnoDB).

  PostgreSQL implements Serializable via SSI
  (Serializable Snapshot Isolation) — optimistic,
  detects conflicts at commit time.
```

### Connection Pooling

```
  Without Pool:
  ┌────────┐  new conn   ┌──────────┐
  │ App    │────────────▶│ Database │   Each request creates a new
  │ Server │  (TCP +     │          │   TCP connection + TLS handshake
  │        │   TLS +     │          │   + auth. Slow and wasteful.
  │        │   auth)     │          │   DB has max_connections limit.
  └────────┘             └──────────┘

  With Pool:
  ┌────────┐  borrow     ┌──────────────┐  persistent  ┌──────────┐
  │ App    │────────────▶│ Connection   │─────────────▶│ Database │
  │ Server │             │ Pool         │  connections  │          │
  │        │◀────────────│ (PgBouncer,  │              │          │
  │        │  return     │  HikariCP)   │              │          │
  └────────┘             └──────────────┘              └──────────┘
```

**Pool Sizing Formula (from PostgreSQL wiki):**

```
  pool_size = (core_count * 2) + effective_spindle_count

  Example:
  - 4-core server, 1 SSD (spindle = 1)
  - pool_size = (4 * 2) + 1 = 9

  Rules of thumb:
  - Start small (10-20), measure, adjust
  - Too large → connection contention on DB, context switching
  - Too small → requests queue waiting for connections
  - Monitor: pool wait time, active connections, idle connections
```

### Query Optimization

```
  EXPLAIN ANALYZE output (PostgreSQL):
  ┌──────────────────────────────────────────────────────────┐
  │  Seq Scan on orders  (cost=0..35420 rows=10 width=100)  │
  │    Filter: user_id = 12345                               │
  │    Rows Removed by Filter: 999990                        │
  │    Actual time: 420ms                                    │
  │                                                          │
  │  Problem: sequential scan on 1M rows to find 10.         │
  │                                                          │
  │  After CREATE INDEX idx_orders_user ON orders(user_id):  │
  │                                                          │
  │  Index Scan using idx_orders_user on orders               │
  │    Index Cond: user_id = 12345                            │
  │    Actual time: 0.5ms                                    │
  └──────────────────────────────────────────────────────────┘

  Red flags in EXPLAIN:
  - Seq Scan on large tables
  - Sort with high cost (missing index for ORDER BY)
  - Nested Loop with large outer set
  - Hash Join when one side doesn't fit in work_mem
```

### Covering Indexes and Composite Index Column Order

```
  Covering Index:
  ┌──────────────────────────────────────────────────────────┐
  │  Query: SELECT email FROM users WHERE status = 'active'  │
  │                                                          │
  │  Regular index on (status):                              │
  │    Index Scan → find row IDs → Heap Fetch → get email    │
  │                                                          │
  │  Covering index on (status) INCLUDE (email):             │
  │    Index-Only Scan → email is IN the index               │
  │    No heap fetch needed → much faster                    │
  └──────────────────────────────────────────────────────────┘

  Composite Index Column Order:
  ┌──────────────────────────────────────────────────────────┐
  │  Index on (a, b, c) supports:                            │
  │  ✓ WHERE a = 1                                           │
  │  ✓ WHERE a = 1 AND b = 2                                 │
  │  ✓ WHERE a = 1 AND b = 2 AND c = 3                       │
  │  ✓ WHERE a = 1 AND b > 5        (range on last column)   │
  │  ✗ WHERE b = 2                   (skips leading column)  │
  │  ✗ WHERE c = 3                   (skips leading columns) │
  │  ✗ WHERE a = 1 AND c = 3         (gap in the middle)     │
  │                                                          │
  │  Rule: equality columns first, then range column last.   │
  │  Put highest-cardinality equality column first.          │
  └──────────────────────────────────────────────────────────┘
```

---

## 2. Distributed Transactions

### Two-Phase Commit (2PC)

```
  Coordinator              Participant A         Participant B
      │                         │                     │
      │── PREPARE ─────────────▶│                     │
      │── PREPARE ────────────────────────────────────▶│
      │                         │                     │
      │◀── VOTE YES ───────────│                     │
      │◀── VOTE YES ─────────────────────────────────│
      │                         │                     │
      │  (all voted yes)        │                     │
      │                         │                     │
      │── COMMIT ──────────────▶│                     │
      │── COMMIT ─────────────────────────────────────▶│
      │                         │                     │
      │◀── ACK ────────────────│                     │
      │◀── ACK ──────────────────────────────────────│
      │                         │                     │

  If any participant votes NO:
      │── ABORT ───────────────▶│                     │
      │── ABORT ──────────────────────────────────────▶│

  Problems with 2PC:
  - Blocking: if coordinator crashes after PREPARE, participants
    are stuck holding locks waiting for COMMIT/ABORT
  - Latency: 2 round trips minimum
  - Single point of failure: the coordinator
  - Not suited for microservices across network boundaries
```

### Saga Pattern (Deep Dive)

A saga breaks a distributed transaction into a sequence of local transactions,
each with a compensating action for rollback.

**Choreography (event-driven):**

```
  ┌──────────┐    OrderCreated    ┌──────────┐   PaymentDone   ┌──────────┐
  │  Order   │───────────────────▶│ Payment  │────────────────▶│ Inventory│
  │  Service │                    │ Service  │                 │ Service  │
  └──────────┘                    └──────────┘                 └──────────┘
       ▲                               │                            │
       │                          PaymentFailed                     │
       │◀──────────────────────────────┘                            │
       │  (compensate: cancel order)                                │
       │                                                            │
       │                          InventoryFailed                   │
       │◀───────────────────────────────────────────────────────────┘
       │  (compensate: cancel order + refund payment)

  Pros: decoupled, no central coordinator
  Cons: hard to track overall state, complex failure handling,
        can create circular event dependencies
```

**Orchestration (central coordinator):**

```
  ┌────────────────────────────────────────────────────────────┐
  │                   Saga Orchestrator                        │
  │                                                            │
  │  Step 1: Create Order ──────────────▶ Order Service        │
  │            │                                               │
  │            ▼ success                                       │
  │  Step 2: Process Payment ───────────▶ Payment Service      │
  │            │                                               │
  │            ▼ success                                       │
  │  Step 3: Reserve Inventory ─────────▶ Inventory Service    │
  │            │                                               │
  │            ▼ success                                       │
  │  Step 4: Confirm Order ─────────────▶ Order Service        │
  │                                                            │
  │  On failure at Step 3:                                     │
  │  Compensate Step 2: Refund Payment ─▶ Payment Service      │
  │  Compensate Step 1: Cancel Order ───▶ Order Service        │
  └────────────────────────────────────────────────────────────┘

  Pros: clear visibility of saga state, easier debugging
  Cons: orchestrator is a single point, coupling to coordinator
```

**Compensation:**

```
  Forward actions and their compensations:

  Step │ Action              │ Compensation
  ─────┼─────────────────────┼──────────────────────
  1    │ Create order        │ Cancel order
  2    │ Charge payment      │ Refund payment
  3    │ Reserve inventory   │ Release inventory
  4    │ Send confirmation   │ Send cancellation email

  Compensation rules:
  - Must be idempotent (safe to retry)
  - Must be commutative (order shouldn't matter)
  - Some actions are non-compensable (sent email)
    → use "semantic rollback" (send correction email)
```

### Outbox Pattern

Solves the dual-write problem: writing to a DB and publishing an event must
both succeed or both fail. You can't do a distributed transaction across
DB + message broker.

```
  The Dual-Write Problem:
  ┌──────────────────────────────────────────────────────────┐
  │  1. Write to DB       ✓ success                         │
  │  2. Publish to Kafka  ✗ failure (network issue)         │
  │  → DB has the data, but no event was published          │
  │  → Downstream consumers never learn about the change    │
  └──────────────────────────────────────────────────────────┘

  Outbox Pattern Solution:
  ┌─────────────────────────────────────────────────────────────────┐
  │                                                                 │
  │  Service                    Database                            │
  │  ┌──────────┐   single     ┌────────────────────────────────┐   │
  │  │          │   txn        │  BEGIN TRANSACTION              │   │
  │  │ Business │─────────────▶│    INSERT INTO orders (...);    │   │
  │  │ Logic    │              │    INSERT INTO outbox (         │   │
  │  │          │              │      event_type, payload,       │   │
  │  └──────────┘              │      created_at, published=F); │   │
  │                            │  COMMIT;                        │   │
  │                            └────────────────────────────────┘   │
  │                                         │                       │
  │  Outbox Poller                          │                       │
  │  ┌──────────┐   poll every    ┌─────────▼──────┐                │
  │  │ CDC or   │   100ms         │  outbox table  │                │
  │  │ Poller   │◀────────────────│  ┌───────────┐ │                │
  │  │          │                 │  │event_type │ │                │
  │  └────┬─────┘                 │  │payload    │ │                │
  │       │                       │  │published  │ │                │
  │       │ publish               │  └───────────┘ │                │
  │       ▼                       └────────────────┘                │
  │  ┌──────────┐                                                   │
  │  │  Kafka   │                                                   │
  │  │  (or any │  After successful publish:                        │
  │  │  broker) │  UPDATE outbox SET published = TRUE               │
  │  └──────────┘  WHERE id = ?;                                    │
  │                                                                 │
  └─────────────────────────────────────────────────────────────────┘

  Alternative: Use CDC (Change Data Capture) with Debezium
  to tail the DB transaction log instead of polling.
  More efficient, lower latency.
```

---

## 3. Data Lifecycle

### Hot / Warm / Cold Storage

| Tier    | Storage           | Latency   | Cost/GB/mo | Use Case                  |
|---------|-------------------|-----------|------------|---------------------------|
| Hot     | NVMe SSD, Redis   | < 1ms     | $$$        | Active queries, cache     |
| Warm    | EBS gp3, HDD      | 5-20ms    | $$         | Recent logs, older records|
| Cold    | S3 Standard       | 50-100ms  | $          | Backups, compliance       |
| Archive | S3 Glacier Deep   | 12 hours  | ¢          | Legal holds, 7yr retention|

```
  Data Flow:
  ┌───────┐  30 days  ┌───────┐  90 days  ┌───────┐  1 year  ┌─────────┐
  │  HOT  │──────────▶│ WARM  │──────────▶│ COLD  │────────▶│ ARCHIVE │
  │(SSD)  │           │(HDD)  │           │(S3)   │         │(Glacier)│
  └───────┘           └───────┘           └───────┘         └─────────┘

  Automated via:
  - S3 Lifecycle Policies
  - Elasticsearch Index Lifecycle Management (ILM)
  - Custom cron jobs for DB table partitioning
```

### GDPR Deletion Workflows

```
  ┌───────────────────────────────────────────────────────────────┐
  │                                                               │
  │  User requests deletion                                       │
  │       │                                                       │
  │       ▼                                                       │
  │  ┌──────────────┐                                             │
  │  │ Soft Delete   │  Mark user as "pending_deletion"           │
  │  │ (Day 0)      │  Stop processing their data                │
  │  └──────┬───────┘  Grace period: 30 days (user can cancel)   │
  │         │                                                     │
  │         ▼                                                     │
  │  ┌──────────────┐                                             │
  │  │ Hard Delete   │  Delete from all primary data stores       │
  │  │ (Day 30)     │  Fan out to: user DB, analytics,           │
  │  └──────┬───────┘  search index, CDN, logs                   │
  │         │                                                     │
  │         ▼                                                     │
  │  ┌──────────────┐                                             │
  │  │ Backup Purge  │  Mark in backup catalog for exclusion     │
  │  │ (Eventual)   │  Next backup cycle skips deleted users     │
  │  └──────┬───────┘  Old backups expire per retention policy   │
  │         │                                                     │
  │         ▼                                                     │
  │  ┌──────────────┐                                             │
  │  │ Verification  │  Audit that all stores confirmed deletion │
  │  └──────────────┘  Generate compliance certificate           │
  │                                                               │
  └───────────────────────────────────────────────────────────────┘
```

---

## 4. Specialized Data Stores

### Time-Series Databases

```
  ┌──────────────────────────────────────────────────────────┐
  │  Time-series data: metrics, IoT sensor readings, stock   │
  │  prices — all keyed by (metric_name, timestamp).         │
  │                                                          │
  │  Why not regular RDBMS?                                  │
  │  - Append-heavy, rarely updated                          │
  │  - Need efficient range queries on time                  │
  │  - Need downsampling (roll up 1s → 1min → 1hr)           │
  │  - Need automatic data expiry                            │
  │                                                          │
  │  Databases:                                              │
  │  - InfluxDB: purpose-built, InfluxQL/Flux                │
  │  - TimescaleDB: PostgreSQL extension (SQL compatible)    │
  │  - Prometheus: pull-based metrics (not general TSDB)     │
  │                                                          │
  │  Storage optimization:                                   │
  │  - Columnar compression (gorilla encoding for timestamps)│
  │  - Automatic partition by time chunks                    │
  │  - Continuous aggregates (materialized rollups)          │
  └──────────────────────────────────────────────────────────┘
```

### OLTP vs OLAP

| Aspect        | OLTP                          | OLAP                            |
|---------------|-------------------------------|---------------------------------|
| Purpose       | Operational transactions      | Analytical queries              |
| Queries       | Simple, by primary key        | Complex aggregations, joins     |
| Data volume   | Current data (GB-TB)          | Historical data (TB-PB)         |
| Write pattern | Many small writes             | Batch loads (ETL)               |
| Read pattern  | Few rows, low latency         | Full table scans, high latency  |
| Schema        | Normalized (3NF)              | Denormalized (star/snowflake)   |
| Examples      | PostgreSQL, MySQL             | Snowflake, BigQuery, Redshift   |
| Storage       | Row-oriented                  | Column-oriented                 |

### Data Warehouse vs Data Lake vs Lakehouse

```
  ┌────────────────────────────────────────────────────────────┐
  │                                                            │
  │  Data Warehouse                                            │
  │  ┌────────────────────────────────────┐                    │
  │  │ Structured data only               │                    │
  │  │ Schema-on-write (define before load│                    │
  │  │ SQL queries, fast analytics        │                    │
  │  │ Expensive storage                  │                    │
  │  │ Examples: Snowflake, BigQuery      │                    │
  │  └────────────────────────────────────┘                    │
  │                                                            │
  │  Data Lake                                                 │
  │  ┌────────────────────────────────────┐                    │
  │  │ Any data: structured, semi, raw   │                    │
  │  │ Schema-on-read (define at query)   │                    │
  │  │ Cheap storage (S3, ADLS)           │                    │
  │  │ Can become "data swamp" if messy   │                    │
  │  │ Examples: S3 + Athena, HDFS        │                    │
  │  └────────────────────────────────────┘                    │
  │                                                            │
  │  Lakehouse (best of both)                                  │
  │  ┌────────────────────────────────────┐                    │
  │  │ Cheap storage (lake) + ACID txns   │                    │
  │  │ Schema enforcement + evolution     │                    │
  │  │ SQL + ML workloads on same data    │                    │
  │  │ Examples: Databricks, Apache Iceberg│                   │
  │  │           Delta Lake, Apache Hudi   │                    │
  │  └────────────────────────────────────┘                    │
  └────────────────────────────────────────────────────────────┘
```

### Vector Databases

```
  ┌──────────────────────────────────────────────────────────┐
  │  Store and search high-dimensional vectors (embeddings)  │
  │                                                          │
  │  Use case: "Find items similar to this query"            │
  │                                                          │
  │  Text ──▶ Embedding Model ──▶ [0.12, -0.45, ..., 0.78]  │
  │                                  (768 or 1536 dims)      │
  │                                                          │
  │  ANN (Approximate Nearest Neighbor) search:              │
  │  - Exact kNN is O(n) — too slow for millions of vectors  │
  │  - ANN uses indexes: HNSW, IVF, PQ                      │
  │  - Trade-off: recall vs speed                            │
  │                                                          │
  │  RAG (Retrieval-Augmented Generation):                   │
  │  ┌────────┐  query    ┌──────────┐  top-k   ┌────────┐  │
  │  │ User   │─────────▶│ Vector   │────────▶│  LLM   │  │
  │  │ Query  │  embed    │ DB       │ results  │ (GPT)  │  │
  │  └────────┘           └──────────┘ as       └────────┘  │
  │                                    context               │
  │  DBs: Pinecone, Weaviate, Milvus, pgvector              │
  └──────────────────────────────────────────────────────────┘
```

### Feature Stores for ML

```
  ┌──────────────────────────────────────────────────────────────┐
  │  Problem: ML models need features computed consistently     │
  │  in training AND serving. Without a feature store,          │
  │  training/serving skew causes bugs.                         │
  │                                                              │
  │  ┌──────────────┐                                            │
  │  │ Raw Data     │                                            │
  │  │ (events, DB) │                                            │
  │  └──────┬───────┘                                            │
  │         │ feature pipelines                                  │
  │         ▼                                                    │
  │  ┌──────────────────────────────┐                            │
  │  │     Feature Store            │                            │
  │  │  ┌─────────┐ ┌────────────┐ │                            │
  │  │  │ Offline  │ │ Online     │ │                            │
  │  │  │ Store    │ │ Store      │ │                            │
  │  │  │ (batch)  │ │ (low-lat)  │ │                            │
  │  │  └─────────┘ └────────────┘ │                            │
  │  └──────┬──────────────┬───────┘                            │
  │         │              │                                     │
  │    Training        Serving                                   │
  │    Pipeline        API                                       │
  │                                                              │
  │  Tools: Feast, Tecton, AWS SageMaker Feature Store           │
  └──────────────────────────────────────────────────────────────┘
```

---

## 5. Messaging Deep Dive

### Queue Patterns

```
  Point-to-Point:
  ┌──────────┐         ┌─────────┐         ┌──────────┐
  │ Producer │────────▶│  Queue  │────────▶│ Consumer │
  └──────────┘         └─────────┘         └──────────┘
  Each message consumed by exactly ONE consumer.

  Competing Consumers:
  ┌──────────┐         ┌─────────┐    ┌──────────┐
  │ Producer │────────▶│  Queue  │───▶│Consumer 1│
  └──────────┘         │         │───▶│Consumer 2│
                       │         │───▶│Consumer 3│
                       └─────────┘    └──────────┘
  Messages distributed across consumers for parallelism.
  Each message still processed by only one consumer.

  Pub/Sub (Topic):
  ┌──────────┐         ┌─────────┐    ┌──────────────┐
  │ Producer │────────▶│  Topic  │───▶│Subscriber A  │ (gets ALL)
  └──────────┘         │         │───▶│Subscriber B  │ (gets ALL)
                       └─────────┘    └──────────────┘
  All subscribers get every message (fan-out).
```

### Delivery Semantics

```
  ┌──────────────────────────────────────────────────────────────┐
  │                                                              │
  │  At-Most-Once:                                               │
  │  ┌────────┐  send  ┌────────┐  ack before process           │
  │  │Producer│───────▶│Consumer│──▶ process (might fail)        │
  │  └────────┘        └────────┘                                │
  │  Message may be lost. No retries. Fastest.                   │
  │  Use: metrics, logs where loss is acceptable                 │
  │                                                              │
  │  At-Least-Once:                                              │
  │  ┌────────┐  send  ┌────────┐  process then ack             │
  │  │Producer│───────▶│Consumer│──▶ process ──▶ ack             │
  │  └────────┘        └────────┘                                │
  │  If ack lost, message redelivered → duplicates possible.     │
  │  Consumer must be idempotent.                                │
  │  Use: most systems (with idempotency)                        │
  │                                                              │
  │  Exactly-Once (the holy grail):                              │
  │  Truly exactly-once is impossible across distributed systems.│
  │  What Kafka calls "exactly-once" is really:                  │
  │  at-least-once delivery + idempotent processing +            │
  │  transactional writes (consumer offset + output in one txn). │
  │  Requires: idempotent producer + transactional consumer.     │
  │                                                              │
  └──────────────────────────────────────────────────────────────┘
```

### Dead Letter Queues (DLQ)

```
  ┌──────────┐         ┌─────────┐         ┌──────────┐
  │ Producer │────────▶│  Queue  │────────▶│ Consumer │
  └──────────┘         └─────────┘         └────┬─────┘
                                                │
                                           fail 3 times
                                                │
                                                ▼
                                         ┌─────────────┐
                                         │  Dead Letter │
                                         │  Queue (DLQ) │
                                         └──────┬──────┘
                                                │
                                           Manual review
                                           or automated
                                           retry later
                                                │
                                                ▼
                                         Alert + dashboard

  Configuration:
  - max_receive_count: 3 (retries before DLQ)
  - DLQ retention: 14 days
  - Monitor DLQ depth — growing DLQ = systemic issue
```

### Schema Evolution for Events

```
  ┌──────────────────────────────────────────────────────────────┐
  │  Problem: producers and consumers deploy independently.     │
  │  Event schema WILL change over time.                        │
  │                                                              │
  │  Avro + Schema Registry:                                    │
  │  ┌──────────┐  register   ┌─────────────┐                   │
  │  │ Producer │────────────▶│ Schema      │                   │
  │  │          │  schema v2  │ Registry    │                   │
  │  └──────────┘             │ (Confluent) │                   │
  │                           └──────┬──────┘                   │
  │                                  │ validate                  │
  │  ┌──────────┐  fetch schema      │ compatibility            │
  │  │ Consumer │◀───────────────────┘                           │
  │  └──────────┘                                                │
  │                                                              │
  │  Compatibility Modes:                                       │
  │  ┌──────────────┬──────────────────────────────────────┐    │
  │  │ Backward     │ New schema can read old data          │    │
  │  │              │ (add optional fields, remove fields)  │    │
  │  ├──────────────┼──────────────────────────────────────┤    │
  │  │ Forward      │ Old schema can read new data          │    │
  │  │              │ (add fields with defaults)            │    │
  │  ├──────────────┼──────────────────────────────────────┤    │
  │  │ Full         │ Both backward and forward compatible  │    │
  │  │              │ (safest, most restrictive)            │    │
  │  └──────────────┴──────────────────────────────────────┘    │
  └──────────────────────────────────────────────────────────────┘
```

### Delayed and Scheduled Messages

```
  ┌──────────────────────────────────────────────────────────┐
  │  Use cases:                                              │
  │  - "Send reminder email in 24 hours"                     │
  │  - "Expire reservation if not confirmed in 15 minutes"   │
  │  - "Retry failed webhook in 5 minutes"                   │
  │                                                          │
  │  Implementation approaches:                              │
  │                                                          │
  │  1. Broker-native (SQS delay, RabbitMQ delayed exchange) │
  │     Producer ──(delay=300s)──▶ Queue ──(after 5min)──▶   │
  │                                                          │
  │  2. Database-backed scheduler                            │
  │     INSERT INTO scheduled_jobs (run_at, payload)         │
  │     Poller: SELECT WHERE run_at <= now() FOR UPDATE      │
  │                                                          │
  │  3. Redis sorted set                                     │
  │     ZADD delayed_queue <timestamp> <message>             │
  │     ZRANGEBYSCORE delayed_queue 0 <now>                  │
  └──────────────────────────────────────────────────────────┘
```

---

## 6. Stream Processing

### Stateful vs Stateless

```
  Stateless: each event processed independently
  ┌──────────┐    ┌──────────────┐    ┌──────────┐
  │ Event    │───▶│ Transform    │───▶│ Output   │
  │ Stream   │    │ (filter,     │    │ Stream   │
  │          │    │  map, enrich)│    │          │
  └──────────┘    └──────────────┘    └──────────┘
  Example: parse JSON, filter by field, enrich with static lookup

  Stateful: processing depends on accumulated state
  ┌──────────┐    ┌──────────────┐    ┌──────────┐
  │ Event    │───▶│ Aggregate    │───▶│ Output   │
  │ Stream   │    │ (count, sum, │    │ Stream   │
  │          │    │  join, window│    │          │
  │          │    │  ┌────────┐  │    │          │
  │          │    │  │ State  │  │    │          │
  │          │    │  │ Store  │  │    │          │
  │          │    │  └────────┘  │    │          │
  └──────────┘    └──────────────┘    └──────────┘
  Example: count events per user in last 5 min, join two streams
```

### Windowing

```
  Tumbling Window (fixed, non-overlapping):
  ──────┤ Window 1 ├──┤ Window 2 ├──┤ Window 3 ├──────▶ time
        │ 0-5 min  │  │ 5-10 min │  │10-15 min │
        │ events:  │  │ events:  │  │ events:  │
        │ A B C    │  │ D E      │  │ F G H I  │

  Sliding Window (fixed size, slides by interval):
  ──────┤ Window 1 (0-5 min)    ├──────────────────────▶ time
        ──┤ Window 2 (1-6 min)    ├
           ──┤ Window 3 (2-7 min)    ├
  Events can belong to multiple windows.
  Slide interval < window size → overlap.

  Session Window (gap-based, per key):
  User A: ──●●●──────gap──────●●──────gap──────●●●●──▶
            ├─session 1─┤     ├─ses 2─┤        ├─ses 3─┤

  User B: ──●────gap──────●●●●●●──────gap──────────────▶
            ├s1─┤         ├─session 2──┤

  Sessions end after inactivity gap (e.g., 30 min no events).
  Window size varies per key.
```

### Watermarks and Late Data

```
  ┌──────────────────────────────────────────────────────────────┐
  │  Problem: events arrive out of order in distributed systems. │
  │  When can we consider a window "complete"?                   │
  │                                                              │
  │  Event Time:  1  2  3  5  4  6  8  7  9                     │
  │  Arrival:     1  2  3  5  ↑  6  8  ↑  9                     │
  │                           late     late                      │
  │                                                              │
  │  Watermark: "I believe all events with time ≤ W have arrived"│
  │                                                              │
  │  Processing:                                                 │
  │  Time ──────────────────────────────────────▶                │
  │        ├── Window [0,5) ──┤                                  │
  │              watermark reaches 5 → emit window result        │
  │              event "4" arrives after watermark                │
  │              → LATE DATA                                     │
  │                                                              │
  │  Late data handling:                                         │
  │  1. Drop (simplest)                                          │
  │  2. Allow with lateness threshold (e.g., 5 min late OK)      │
  │  3. Retract and update previous result (most accurate)       │
  └──────────────────────────────────────────────────────────────┘
```

### Stream Processing Comparison

| Feature            | Kafka Streams    | Apache Flink      | Spark Streaming    |
|--------------------|------------------|-------------------|--------------------|
| Processing model   | Per-record       | Per-record        | Micro-batch        |
| Latency            | Low (ms)         | Very low (ms)     | Higher (seconds)   |
| State management   | RocksDB local    | RocksDB + checkpt | External or memory |
| Exactly-once       | Yes (Kafka only) | Yes (broad)       | Yes (with WAL)     |
| Deployment         | Library (JVM app)| Cluster (JobMgr)  | Cluster (Spark)    |
| Best for           | Kafka-centric    | Complex event proc| Batch + stream     |
| Windowing          | Basic            | Advanced           | Basic              |
| Backpressure       | Consumer lag     | Network-based      | Batch adjustment   |

---

## 7. Workflow Orchestration

### Orchestration vs Choreography

| Aspect          | Orchestration                   | Choreography                    |
|-----------------|----------------------------------|---------------------------------|
| Control         | Central coordinator              | Decentralized, event-driven     |
| Visibility      | Full workflow state visible      | State scattered across services |
| Coupling        | Services coupled to orchestrator | Services coupled via events     |
| Debugging       | Easier (single place to look)    | Harder (trace across services)  |
| Failure handling| Centralized retry/compensation   | Each service handles own errors |
| Best for        | Complex, multi-step workflows    | Simple, few-step processes      |
| Examples        | Temporal, Step Functions, Airflow| Kafka events, EventBridge       |

### Durable Workflow Execution

```
  ┌──────────────────────────────────────────────────────────┐
  │  Temporal / Step Functions                               │
  │                                                          │
  │  Workflow code looks like normal code:                   │
  │                                                          │
  │  async function orderWorkflow(orderId) {                 │
  │    await activities.validateOrder(orderId);              │
  │    await activities.chargePayment(orderId);    // ← if   │
  │    await activities.reserveInventory(orderId); // crash  │
  │    await activities.sendConfirmation(orderId); // here,  │
  │  }                                             // resume │
  │                                                // from  │
  │  The platform persists state after each step.  // here  │
  │  On crash/restart, execution resumes exactly             │
  │  where it left off. No re-execution of                   │
  │  completed steps.                                        │
  │                                                          │
  │  Key properties:                                         │
  │  - Durable: survives process crashes                     │
  │  - Deterministic replay: must be deterministic           │
  │  - Timeouts and heartbeats for activities                │
  │  - Versioning for workflow code changes                  │
  └──────────────────────────────────────────────────────────┘
```

### Retry Policies

```
  ┌──────────────────────────────────────────────────────────┐
  │  Policy          │ Delay Pattern                         │
  │  ────────────────┼───────────────────────────────────── │
  │  Fixed           │ 5s, 5s, 5s, 5s                       │
  │  Exponential     │ 1s, 2s, 4s, 8s, 16s                  │
  │  Exp + jitter    │ 1.2s, 2.7s, 4.1s, 9.3s               │
  │  ────────────────┼───────────────────────────────────── │
  │  Common config:                                          │
  │  max_attempts: 5                                         │
  │  initial_interval: 1s                                    │
  │  max_interval: 60s                                       │
  │  backoff_multiplier: 2.0                                 │
  │  non_retryable_errors: [InvalidInput, NotFound]          │
  └──────────────────────────────────────────────────────────┘
```

### Long-Running Workflows

```
  ┌──────────────────────────────────────────────────────────┐
  │  Problem: workflow runs for days/weeks                   │
  │  (e.g., subscription billing cycle, approval process)    │
  │                                                          │
  │  ┌─────────────────────────────────────────────┐         │
  │  │ Workflow: MonthlyBilling                    │         │
  │  │                                             │         │
  │  │  1. Calculate invoice        ← checkpoint   │         │
  │  │  2. Send invoice email       ← checkpoint   │         │
  │  │  3. Wait 30 days (timer)     ← durable      │         │
  │  │  4. Charge payment           ← checkpoint   │         │
  │  │  5. If failed, retry 3x     ← checkpoint   │         │
  │  │  6. If still failed, alert   ← checkpoint   │         │
  │  │  7. Loop to step 1                          │         │
  │  └─────────────────────────────────────────────┘         │
  │                                                          │
  │  Checkpointing: after each step, persist state so        │
  │  the workflow can resume from that point on restart.     │
  │                                                          │
  │  The "Wait 30 days" is a durable timer — the workflow    │
  │  is not consuming resources while waiting. The platform  │
  │  wakes it up when the timer fires.                       │
  └──────────────────────────────────────────────────────────┘
```

---

## 8. Distributed Systems Deep Dive

### Clock Skew and NTP

```
  ┌──────────────────────────────────────────────────────────┐
  │  Physical clocks on different machines drift apart.      │
  │                                                          │
  │  Machine A clock: 10:00:00.000                           │
  │  Machine B clock: 10:00:00.150   (150ms ahead)           │
  │  Machine C clock: 09:59:59.920   (80ms behind)           │
  │                                                          │
  │  NTP (Network Time Protocol):                            │
  │  - Synchronizes clocks to reference time servers         │
  │  - Typical accuracy: 1-10ms over internet                │
  │  - Better with local NTP servers: < 1ms                  │
  │  - Still NOT enough for ordering events across machines  │
  │                                                          │
  │  Consequence: NEVER use wall-clock timestamps to         │
  │  determine event ordering in distributed systems.        │
  │  Use logical clocks instead.                             │
  └──────────────────────────────────────────────────────────┘
```

### Logical Clocks

**Lamport Timestamps:**

```
  ┌──────────────────────────────────────────────────────────┐
  │  Rules:                                                  │
  │  1. Before each event, increment local counter           │
  │  2. When sending, attach counter to message              │
  │  3. On receive, set counter = max(local, received) + 1   │
  │                                                          │
  │  Process A          Process B          Process C         │
  │  (counter)          (counter)          (counter)         │
  │                                                          │
  │  a1 (1) ──msg──────▶ b1 (2)                             │
  │  a2 (2)              b2 (3) ──msg────▶ c1 (4)           │
  │  a3 (3)              b3 (4)            c2 (5)           │
  │                      b4 (5) ◀──msg──── c3 (6)           │
  │                                                          │
  │  If L(a) < L(b), we can't say a happened before b.      │
  │  But if a → b (causally), then L(a) < L(b).             │
  │  Lamport timestamps give partial ordering only.          │
  └──────────────────────────────────────────────────────────┘
```

**Vector Clocks:**

```
  ┌──────────────────────────────────────────────────────────┐
  │  Each process maintains a vector of counters,            │
  │  one per process.                                        │
  │                                                          │
  │  Process A         Process B         Process C           │
  │  [A,B,C]           [A,B,C]           [A,B,C]            │
  │                                                          │
  │  a1 [1,0,0] ─msg─▶ b1 [1,1,0]                          │
  │  a2 [2,0,0]         b2 [1,2,0] ─msg─▶ c1 [1,2,1]      │
  │                     b3 [1,3,0]         c2 [1,2,2]      │
  │                     b4 [1,4,2] ◀─msg── c3 [1,2,3]      │
  │                                                          │
  │  Comparison:                                             │
  │  V1 < V2 if all V1[i] ≤ V2[i] and at least one V1[i]<  │
  │  V1 || V2 (concurrent) if neither V1<V2 nor V2<V1       │
  │                                                          │
  │  [2,0,0] vs [1,2,0] → concurrent (a2 || b2)            │
  │  [1,0,0] vs [1,1,0] → [1,0,0] < [1,1,0] (a1 → b1)    │
  │                                                          │
  │  Vector clocks detect true causality and concurrency.    │
  │  Downside: vector size grows with number of processes.   │
  └──────────────────────────────────────────────────────────┘
```

### Distributed Locks

```
  Redis RedLock Algorithm:
  ┌──────────────────────────────────────────────────────────┐
  │  5 independent Redis instances (not replicas)            │
  │                                                          │
  │  To acquire lock:                                        │
  │  1. Get current time T1                                  │
  │  2. Try SET lock_key <value> NX PX <ttl> on all 5       │
  │  3. Get current time T2                                  │
  │  4. Lock acquired if:                                    │
  │     - Majority (≥3) responded with OK                    │
  │     - T2 - T1 < TTL (lock didn't expire during acquire) │
  │  5. Effective TTL = original TTL - (T2 - T1)            │
  │                                                          │
  │  ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐     │
  │  │Redis 1│ │Redis 2│ │Redis 3│ │Redis 4│ │Redis 5│     │
  │  │  OK   │ │  OK   │ │  OK   │ │ FAIL  │ │ FAIL  │     │
  │  └───────┘ └───────┘ └───────┘ └───────┘ └───────┘     │
  │  3/5 OK = lock acquired                                  │
  │                                                          │
  │  Note: Martin Kleppmann's critique — RedLock is not      │
  │  safe under clock skew + GC pauses. Use ZooKeeper or     │
  │  etcd for safety-critical locks.                         │
  └──────────────────────────────────────────────────────────┘
```

### Lease Semantics and Fencing Tokens

```
  Problem: Split-Brain with Locks
  ┌──────────────────────────────────────────────────────────┐
  │  Client A acquires lock                                  │
  │  Client A pauses (GC, network)                           │
  │  Lock expires (TTL)                                      │
  │  Client B acquires lock                                  │
  │  Client A resumes — thinks it still has the lock!        │
  │  Both clients write → CORRUPTION                         │
  └──────────────────────────────────────────────────────────┘

  Solution: Fencing Tokens
  ┌──────────────────────────────────────────────────────────┐
  │  Lock service issues monotonically increasing token      │
  │  with each lock grant.                                   │
  │                                                          │
  │  Client A: lock granted, token = 34                      │
  │  Client A: pauses...                                     │
  │  Client B: lock granted, token = 35                      │
  │  Client B: writes to storage with token 35               │
  │  Client A: resumes, writes with token 34                 │
  │  Storage:  rejects token 34 (< last seen 35)             │
  │                                                          │
  │  Client A  ──(token 34)──▶ ┌─────────┐                  │
  │                            │ Storage  │ max_token = 35   │
  │  Client B  ──(token 35)──▶ │ rejects  │ token 34 < 35   │
  │                            │ 34       │ → SAFE           │
  │                            └─────────┘                   │
  └──────────────────────────────────────────────────────────┘
```

### Consistent Hashing (Deep Details)

```
  Basic Consistent Hashing:
  ┌──────────────────────────────────────────────────────────┐
  │                                                          │
  │            Node A                                        │
  │           ╱      ╲                                       │
  │         ╱          ╲                                     │
  │  Node D              Node B                              │
  │         ╲          ╱                                     │
  │           ╲      ╱                                       │
  │            Node C                                        │
  │                                                          │
  │  Hash ring: 0 ────────────────────────── 2^32            │
  │  Each node maps to a position on the ring.               │
  │  Each key maps to the next node clockwise.               │
  └──────────────────────────────────────────────────────────┘

  Problem: uneven distribution with few nodes.

  Virtual Nodes:
  ┌──────────────────────────────────────────────────────────┐
  │  Each physical node gets multiple virtual positions.     │
  │                                                          │
  │  Hash ring with virtual nodes (VN):                      │
  │                                                          │
  │    A-VN1    B-VN1    A-VN2    C-VN1    B-VN2    C-VN2   │
  │  ────●────────●────────●────────●────────●────────●──── │
  │  0                                                2^32   │
  │                                                          │
  │  150-200 virtual nodes per physical node = good balance  │
  │                                                          │
  │  Benefits:                                               │
  │  - More even key distribution                            │
  │  - When node added/removed, load transfers from multiple │
  │    nodes, not just one neighbor                          │
  │  - Heterogeneous nodes: give more VNs to bigger nodes   │
  └──────────────────────────────────────────────────────────┘

  Rebalancing on Node Addition:
  ┌──────────────────────────────────────────────────────────┐
  │                                                          │
  │  Before: 3 nodes, each owns ~33% of keys                │
  │  ──[  Node A  ][  Node B  ][  Node C  ]──               │
  │                                                          │
  │  Add Node D:                                             │
  │  ──[Node A][ D ][  Node B  ][ D ][Node C][ D ]──        │
  │                                                          │
  │  Only keys in D's range move to D.                       │
  │  ~25% of keys redistribute (1/N of total).               │
  │  Other 75% don't move. Minimal disruption.               │
  │                                                          │
  │  Compare to modular hashing (hash % N):                  │
  │  Changing N redistributes almost ALL keys.               │
  └──────────────────────────────────────────────────────────┘
```

---

## Key Takeaways for System Design Interviews

1. **Know your isolation levels** — default to Read Committed, justify stronger
2. **Saga over 2PC** for microservices — explain orchestration vs choreography
3. **Outbox pattern** is the answer to "how do you publish events reliably"
4. **At-least-once + idempotency** is the practical answer for delivery semantics
5. **Windowing matters** for stream processing — know tumbling vs session
6. **Vector clocks** detect concurrency — Lamport timestamps only give partial order
7. **Fencing tokens** prevent split-brain with distributed locks
8. **Consistent hashing with virtual nodes** is used everywhere: caches, databases, CDNs

---
