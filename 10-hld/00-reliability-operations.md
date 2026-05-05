# Reliability, Resilience, and Operations in System Design

This reference covers the operational side of system design: how to keep systems
running, handle failures gracefully, deploy safely, recover from disasters, and
observe what's happening in production. These topics frequently appear in senior-
level system design interviews and are often the difference between a good and
great answer.

---

## 1. Reliability Engineering

### SLA, SLO, SLI — The Reliability Stack

These three concepts form a hierarchy for defining and measuring reliability.

```
  ┌─────────────────────────────────────────────────────┐
  │                      SLA                            │
  │  (Service Level Agreement)                          │
  │  External contract with customers                   │
  │  "We guarantee 99.9% uptime or you get credits"    │
  │                                                     │
  │   ┌─────────────────────────────────────────────┐   │
  │   │                  SLO                        │   │
  │   │  (Service Level Objective)                  │   │
  │   │  Internal target, stricter than SLA         │   │
  │   │  "We aim for 99.95% uptime"                 │   │
  │   │                                             │   │
  │   │   ┌─────────────────────────────────────┐   │   │
  │   │   │              SLI                    │   │   │
  │   │   │  (Service Level Indicator)          │   │   │
  │   │   │  Actual measurement                 │   │   │
  │   │   │  "p99 latency was 180ms today"      │   │   │
  │   │   └─────────────────────────────────────┘   │   │
  │   └─────────────────────────────────────────────┘   │
  └─────────────────────────────────────────────────────┘
```

**Concrete Examples:**

| Layer | Example                                              |
|-------|------------------------------------------------------|
| SLI   | p99 latency = 180ms, error rate = 0.05%              |
| SLO   | p99 latency < 200ms for 99.9% of 5-min windows      |
| SLA   | 99.9% monthly uptime; credit 10% if breached         |

Common SLIs:
- **Availability**: successful requests / total requests
- **Latency**: p50, p95, p99 response times
- **Throughput**: requests per second successfully served
- **Error rate**: 5xx responses / total responses

### Error Budget Policy

The error budget is the inverse of your SLO. If your SLO is 99.9% uptime per
month, you have 0.1% of the month as your error budget.

```
  Monthly minutes:  43,200 min (30 days)
  SLO 99.9%:        43,157 min must be "up"
  Error budget:         43 min of allowed downtime

  ┌──────────── Month Timeline ─────────────┐
  │██████████████████████████████████████░░░│
  │◄──── 99.9% good ────────────────────►│ │
  │                                    43 min
  │                                  budget │
  └─────────────────────────────────────────┘
```

**Budget Consumption Tracking:**

```
  Error Budget Remaining
  100% ┤████████████████████████
       │████████████████████
       │█████████████████         ← deployment caused errors
       │█████████████████
       │███████████████           ← another incident
       │███████████████
       │████████████
    0% ┤─ ─ ─ ─ ─ ─ FREEZE ─ ─  ← budget exhausted: no deploys
       └──────────────────────────
        Week 1   Week 2   Week 3
```

**When error budget is exhausted:**
1. Freeze all non-critical feature deployments
2. Prioritize reliability work (tech debt, monitoring, testing)
3. Conduct incident reviews for budget-consuming events
4. Resume normal development when budget replenishes

### Incident Severity Model

| Severity | Impact                        | Response Time | Example                          |
|----------|-------------------------------|---------------|----------------------------------|
| SEV1     | Full outage, revenue impact   | 15 min        | Payment system down              |
| SEV2     | Major feature degraded        | 30 min        | Search returning stale results   |
| SEV3     | Minor feature affected        | 4 hours       | Profile photo upload failing     |
| SEV4     | Cosmetic / low impact         | Next sprint   | Typo in error message            |

```
  SEV1: All hands on deck
  ┌──────────────────────────────────────────────┐
  │ Detect (5m) → Page (1m) → Ack (5m) →        │
  │ Mitigate (30m) → Resolve → Postmortem (48h)  │
  └──────────────────────────────────────────────┘

  SEV4: Track in backlog
  ┌──────────────────────────────────────────────┐
  │ Detect → File ticket → Fix in next sprint    │
  └──────────────────────────────────────────────┘
```

---

## 2. Failure Handling Patterns

### Graceful Degradation

When a dependency is down, serve partial results instead of failing entirely.

```
  Normal Operation:
  ┌────────┐    ┌──────────┐    ┌────────────────┐
  │ Client │───▶│ API GW   │───▶│ Product Svc    │──┐
  └────────┘    └──────────┘    └────────────────┘  │
                                                     ▼
                                              ┌──────────────┐
                                              │ Recommend Svc│  ← returns recs
                                              └──────────────┘

  Degraded Operation (Recommend Svc DOWN):
  ┌────────┐    ┌──────────┐    ┌────────────────┐
  │ Client │───▶│ API GW   │───▶│ Product Svc    │──┐
  └────────┘    └──────────┘    └────────────────┘  │
                                                     ▼
                                              ┌──────────────┐
                                              │ Recommend Svc│  ✗ TIMEOUT
                                              └──────────────┘
                                                     │
                                                     ▼
                                              Return product page
                                              WITHOUT recommendations
                                              (still useful to user)
```

### Retries with Exponential Backoff + Jitter

Never retry immediately or at fixed intervals — this amplifies load on a
struggling service.

**Formula:**
```
  delay = min(base * 2^attempt + random_jitter, max_delay)

  Where:
    base       = 100ms
    attempt    = 0, 1, 2, 3, ...
    jitter     = random(0, base * 2^attempt)
    max_delay  = 30s
```

**ASCII Timeline:**

```
  Time ──────────────────────────────────────────────────────▶

  Without jitter (DANGEROUS — thundering herd):
  Client A: X───100ms───X───200ms──────X───400ms─────────X
  Client B: X───100ms───X───200ms──────X───400ms─────────X
  Client C: X───100ms───X───200ms──────X───400ms─────────X
            ▲           ▲              ▲
            All hit at same time = spike

  With jitter (SAFE):
  Client A: X──120ms──X─────230ms────────X──────460ms──────X
  Client B: X─────180ms─────X──────350ms───────X───500ms───X
  Client C: X───90ms──X──────280ms─────X─────────550ms─────X
            Spread out = smooth load
```

**Retry budget:** Limit total retries across all clients. E.g., allow at most
10% of requests to be retries. If retry ratio exceeds budget, stop retrying.

### Idempotency Enforcement

An operation is idempotent if performing it multiple times has the same effect
as performing it once. Critical for retries and at-least-once delivery.

```
  Client                          Server
    │                               │
    │── POST /pay {key: "abc123"} ──▶  Process payment
    │                               │  Store key "abc123" → result
    │◀── 200 OK ────────────────────│
    │                               │
    │  (network timeout, client     │
    │   didn't receive response)    │
    │                               │
    │── POST /pay {key: "abc123"} ──▶  Lookup key "abc123"
    │                               │  Found! Return stored result
    │◀── 200 OK (same result) ──────│  (NO duplicate payment)
    │                               │
```

**Implementation:**
- Client generates a UUID idempotency key before the first attempt
- Server stores key → response in a durable store (Redis or DB)
- On duplicate key, return stored response without re-executing
- Keys expire after a TTL (e.g., 24 hours)

### Thundering Herd Prevention

When a cache entry expires, many clients simultaneously hit the backend.

```
  Problem: Thundering Herd
  ┌─────────────────────────────────────────────────┐
  │  Cache TTL expires at T=100                     │
  │                                                 │
  │  T=100: Client A → cache MISS → query DB       │
  │  T=100: Client B → cache MISS → query DB       │
  │  T=100: Client C → cache MISS → query DB       │
  │  T=100: Client D → cache MISS → query DB       │
  │         ... 1000 clients all hit DB at once     │
  └─────────────────────────────────────────────────┘

  Solution 1: Jittered TTL
  ┌─────────────────────────────────────────────────┐
  │  Base TTL = 60s, jitter = random(0, 10s)        │
  │  Client A TTL = 63s                             │
  │  Client B TTL = 67s                             │
  │  Client C TTL = 61s                             │
  │  Expirations spread across 10s window           │
  └─────────────────────────────────────────────────┘

  Solution 2: Probabilistic Early Refresh
  ┌─────────────────────────────────────────────────┐
  │  Before TTL expires, each request has a small   │
  │  probability of refreshing the cache early.     │
  │  P(refresh) increases as TTL approaches 0.      │
  │  Only one client refreshes; others get cache.   │
  └─────────────────────────────────────────────────┘

  Solution 3: Locking / Coalescing
  ┌─────────────────────────────────────────────────┐
  │  On cache miss, acquire a lock (Redis SETNX).   │
  │  Winner fetches from DB and populates cache.    │
  │  Losers wait or return stale data.              │
  └─────────────────────────────────────────────────┘
```

### Fallback Strategies

```
  ┌────────────────────────────────────────────────────────────┐
  │                    Fallback Hierarchy                      │
  │                                                            │
  │  1. Primary path          → Call live service              │
  │       │ fails                                              │
  │  2. Circuit breaker       → Fast-fail if open              │
  │       │ open                                               │
  │  3. Cached stale data     → Return last-known-good result  │
  │       │ cache empty                                        │
  │  4. Queue for later       → Buffer request to retry queue  │
  │       │ queue full                                         │
  │  5. Static fallback       → Return hardcoded default       │
  │       │ not applicable                                     │
  │  6. Error response        → Return 503 with retry-after    │
  └────────────────────────────────────────────────────────────┘
```

### Timeout Budgets and Deadline Propagation

In a microservices chain, each hop consumes part of the overall deadline.

```
  Client sets deadline: 2000ms
  ┌─────────────────────────────────────────────────────────┐
  │                                                         │
  │  Client ──(2000ms)──▶ API GW ──(1800ms)──▶ Svc A       │
  │                       (200ms                             │
  │                        own work)   │                     │
  │                                    ├──(1500ms)──▶ Svc B │
  │                                    │  (300ms             │
  │                                    │   own work)         │
  │                                    │      │              │
  │                                    │      ├──(1000ms)──▶ DB
  │                                    │      │              │
  │                                    │      │              │
  │  If DB takes 1200ms → exceeds      │      │              │
  │  remaining budget → timeout        │      │              │
  └─────────────────────────────────────────────────────────┘

  Key rule: each service subtracts its own processing time
  from the remaining budget before passing it downstream.
  Propagate deadline via gRPC metadata or HTTP header
  (e.g., "X-Request-Deadline: <epoch_ms>").
```

---

## 3. Circuit Breaker Pattern (Deep Dive)

### State Machine

```
  ┌──────────────────────────────────────────────────────────────┐
  │                                                              │
  │          failure_count < threshold                           │
  │         ┌────────────────┐                                   │
  │         │                ▼                                   │
  │    ┌────┴─────┐    failure_count     ┌──────────┐            │
  │    │  CLOSED  │───────≥ threshold───▶│   OPEN   │            │
  │    │          │                      │          │            │
  │    │ (normal  │                      │ (reject  │            │
  │    │  traffic)│                      │  all     │            │
  │    └──────────┘                      │  calls)  │            │
  │         ▲                            └────┬─────┘            │
  │         │                                 │                  │
  │    success_count                     timeout                 │
  │      ≥ threshold                     expires                 │
  │         │                                 │                  │
  │    ┌────┴──────────┐                      │                  │
  │    │  HALF-OPEN    │◀─────────────────────┘                  │
  │    │               │                                         │
  │    │ (allow limited│                                         │
  │    │  trial calls) │──── trial fails ──▶ back to OPEN       │
  │    └───────────────┘                                         │
  └──────────────────────────────────────────────────────────────┘
```

### Configuration Parameters

| Parameter          | Typical Value | Description                               |
|--------------------|---------------|-------------------------------------------|
| failure_threshold  | 5             | Failures before opening circuit           |
| timeout            | 30s           | How long to stay open before half-open    |
| success_threshold  | 3             | Successes in half-open before closing     |
| monitoring_window  | 60s           | Rolling window for counting failures      |
| half_open_max      | 3             | Max concurrent trial requests in half-open|

### Implementation Considerations

- **What counts as failure?** 5xx errors, timeouts, connection refused. NOT 4xx.
- **Per-host or per-service?** Per-host is better; one bad instance shouldn't
  open the circuit for the whole service.
- **Metrics to emit:** circuit state changes, rejected call count, trial results.
- **Libraries:** Resilience4j (Java), Polly (.NET), Hystrix (deprecated).

### Bulkhead Pattern

Isolate failures so one failing dependency doesn't consume all resources.

```
  Without bulkhead:
  ┌─────────────────────────────────────┐
  │     Shared thread pool (100)        │
  │                                     │
  │  Svc A calls ████████████████████   │  ← Svc A slow,
  │  Svc B calls ██                     │     consumes 90 threads
  │  Svc C calls                        │  ← Svc B, C starved
  └─────────────────────────────────────┘

  With bulkhead:
  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
  │ Svc A pool  │ │ Svc B pool  │ │ Svc C pool  │
  │ (40 threads)│ │ (30 threads)│ │ (30 threads)│
  │ ████████████│ │ ██          │ │ ███         │
  │ (full, but  │ │ (working    │ │ (working    │
  │  isolated)  │ │  fine)      │ │  fine)      │
  └─────────────┘ └─────────────┘ └─────────────┘
```

---

## 4. Deployment and Release Strategies

### Blue-Green Deployment

```
  ┌──────────────────────────────────────────────────────────┐
  │                    Load Balancer                         │
  │                        │                                 │
  │              ┌─────────┴─────────┐                       │
  │              ▼                   ▼                        │
  │     ┌──────────────┐    ┌──────────────┐                 │
  │     │  BLUE (v1)   │    │  GREEN (v2)  │                 │
  │     │  ● ● ● ●    │    │  ○ ○ ○ ○    │                 │
  │     │  (live)      │    │  (staged)    │                 │
  │     └──────────────┘    └──────────────┘                 │
  │                                                          │
  │  Step 1: Deploy v2 to Green                              │
  │  Step 2: Test Green                                      │
  │  Step 3: Switch LB from Blue → Green                     │
  │  Step 4: Green is now live; Blue is standby              │
  │  Rollback: Switch LB back to Blue (instant)              │
  └──────────────────────────────────────────────────────────┘
```

### Canary Rollout

```
  Phase 1:  1% traffic to canary
  ┌──────────────────────────────────────┐
  │  v1 ████████████████████████████████ │ 99%
  │  v2 █                               │  1%
  └──────────────────────────────────────┘
  Monitor: error rate, latency, CPU

  Phase 2:  10% traffic
  ┌──────────────────────────────────────┐
  │  v1 ████████████████████████████     │ 90%
  │  v2 ████                             │ 10%
  └──────────────────────────────────────┘
  Monitor for 15 min...

  Phase 3:  50% traffic
  ┌──────────────────────────────────────┐
  │  v1 ██████████████████               │ 50%
  │  v2 ██████████████████               │ 50%
  └──────────────────────────────────────┘

  Phase 4: 100% — full rollout
  Automated rollback if error rate > baseline + 2%
```

### Rolling Deployment

```
  4 instances, deploy one at a time:

  T=0:  [v1] [v1] [v1] [v1]   ← all on v1
  T=1:  [v2] [v1] [v1] [v1]   ← instance 1 updated
  T=2:  [v2] [v2] [v1] [v1]   ← instance 2 updated
  T=3:  [v2] [v2] [v2] [v1]   ← instance 3 updated
  T=4:  [v2] [v2] [v2] [v2]   ← all on v2

  maxUnavailable=1: at most 1 instance down at a time
  maxSurge=1: at most 1 extra instance during rollout
```

### Feature Flags and Kill Switches

```
  ┌────────────────────────────────────────────────────┐
  │  if feature_flag("new_checkout"):                  │
  │      return new_checkout_flow(request)             │
  │  else:                                             │
  │      return legacy_checkout_flow(request)          │
  └────────────────────────────────────────────────────┘

  Kill switch: a feature flag that defaults ON.
  Flip to OFF instantly to disable a feature in production
  without deploying code.

  Use cases:
  - Gradual rollout by user segment (beta users first)
  - A/B testing
  - Emergency disable of a problematic feature
  - Decouple deployment from release
```

### Schema Migration Safety: Expand-Contract Pattern

```
  Phase 1: EXPAND — add new column (nullable or with default)
  ┌─────────────────────────────────────────────────┐
  │  ALTER TABLE users ADD COLUMN email_v2 VARCHAR;  │
  │  Application writes to BOTH old and new columns  │
  └─────────────────────────────────────────────────┘

  Phase 2: MIGRATE — backfill old data
  ┌─────────────────────────────────────────────────┐
  │  UPDATE users SET email_v2 = email              │
  │  WHERE email_v2 IS NULL;  (batched)             │
  └─────────────────────────────────────────────────┘

  Phase 3: CONTRACT — switch reads to new column
  ┌─────────────────────────────────────────────────┐
  │  Application reads from email_v2 only           │
  │  Stop writing to old column                     │
  │  Drop old column in next release                │
  └─────────────────────────────────────────────────┘

  Why: Old and new code can coexist during rolling deployment.
  Never do destructive schema changes in a single step.
```

### Deployment Strategy Comparison

| Strategy     | Risk   | Rollback Speed | Complexity | Cost Overhead |
|--------------|--------|----------------|------------|---------------|
| Blue-Green   | Low    | Instant        | Medium     | 2x infra      |
| Canary       | Low    | Fast           | High       | Low           |
| Rolling      | Medium | Slow           | Low        | None          |
| Feature Flag | Low    | Instant        | Medium     | None          |
| Recreate     | High   | Slow           | Low        | None          |

---

## 5. Disaster Recovery

### Backup Strategies

```
  ┌──────────────────────────────────────────────────────────┐
  │  Full Backup     │ Complete copy of all data             │
  │  (Sunday)        │ Slow, large, but simplest restore     │
  ├──────────────────┼───────────────────────────────────────┤
  │  Incremental     │ Only changes since LAST backup        │
  │  (Mon-Sat)       │ Fast backup, slow restore (chain)     │
  ├──────────────────┼───────────────────────────────────────┤
  │  Differential    │ Changes since last FULL backup        │
  │  (Mon-Sat)       │ Medium backup, faster restore         │
  └──────────────────┴───────────────────────────────────────┘

  Example weekly schedule:
  Sun     Mon     Tue     Wed     Thu     Fri     Sat
  [FULL]  [incr]  [incr]  [incr]  [incr]  [incr]  [incr]

  Restore Wednesday's state:
  - Incremental: Sun(full) + Mon(incr) + Tue(incr) + Wed(incr)
  - Differential: Sun(full) + Wed(diff)
```

### RPO and RTO

```
  ◀──────────────────── Time ──────────────────────────▶

  Last         Disaster        Recovery
  Backup       Happens         Complete
    │              │               │
    ▼              ▼               ▼
  ──●──────────────●───────────────●──────────────────▶

    │◀──── RPO ────▶│              │
    │  (data loss    │◀──── RTO ───▶│
    │   window)      │  (downtime   │
    │                │   window)    │

  RPO = Recovery Point Objective
    "How much data can we afford to lose?"
    RPO = 1 hour → backups every hour

  RTO = Recovery Time Objective
    "How long can we be down?"
    RTO = 15 min → need hot standby, not cold restore
```

| Tier        | RPO      | RTO       | Strategy                       |
|-------------|----------|-----------|--------------------------------|
| Tier 1      | 0        | < 15 min  | Active-active multi-region     |
| Tier 2      | < 1 hour | < 1 hour  | Active-passive + replication   |
| Tier 3      | < 24 hr  | < 4 hours | Warm standby + daily backups   |
| Tier 4      | < 7 days | < 24 hr   | Cold backups in object storage |

### Multi-Region Patterns

**Active-Passive:**

```
  ┌─────────────────────┐          ┌─────────────────────┐
  │   PRIMARY (US-East) │          │  DR (US-West)       │
  │                     │          │                     │
  │  ┌───┐  ┌───┐      │  async   │  ┌───┐  ┌───┐      │
  │  │App│  │App│      │  repli-  │  │App│  │App│      │
  │  └─┬─┘  └─┬─┘      │  cation  │  │(●)│  │(●)│      │
  │    │      │        │ ──────▶  │  │off│  │off│      │
  │  ┌─▼──────▼─┐      │          │  └───┘  └───┘      │
  │  │  DB (RW) │──────────────▶  │  ┌───────────┐      │
  │  └──────────┘      │          │  │ DB (RO)   │      │
  │                     │          │  │ replica   │      │
  │  ◀── ALL traffic    │          │  └───────────┘      │
  └─────────────────────┘          └─────────────────────┘

  Failover: DNS switch to DR region (minutes)
  Pro: Simple, lower cost
  Con: Failover delay, DR region may have stale data
```

**Active-Active:**

```
  ┌─────────────────────┐          ┌─────────────────────┐
  │   US-East           │          │   US-West            │
  │                     │          │                     │
  │  ┌───┐  ┌───┐      │          │  ┌───┐  ┌───┐      │
  │  │App│  │App│      │          │  │App│  │App│      │
  │  └─┬─┘  └─┬─┘      │          │  └─┬─┘  └─┬─┘      │
  │    │      │        │ ◀──────▶ │    │      │        │
  │  ┌─▼──────▼─┐      │  bi-dir  │  ┌─▼──────▼─┐      │
  │  │  DB (RW) │◀────────repli───▶│  │  DB (RW) │      │
  │  └──────────┘      │  cation  │  └──────────┘      │
  │                     │          │                     │
  │  ◀── 50% traffic    │          │  ◀── 50% traffic    │
  └─────────────────────┘          └─────────────────────┘

  DNS/GeoDNS routes users to nearest region.
  Pro: No failover delay, better latency
  Con: Conflict resolution needed, higher complexity
       Must handle write conflicts (last-writer-wins, CRDTs)
```

### Restore Testing

- **Why:** Backups are worthless if you can't restore from them. Bit rot,
  corrupted backups, and missing permissions are common.
- **How often:** Monthly restore drills minimum for Tier 1/2 systems.
- **What to verify:** Data integrity, application can start, latency is normal.

### Chaos Engineering

```
  ┌────────────────────────────────────────────────────────┐
  │  Chaos Engineering Process                             │
  │                                                        │
  │  1. Define steady state (normal metrics baseline)      │
  │  2. Hypothesize: "System tolerates instance failure"   │
  │  3. Inject failure: kill an instance, add latency,     │
  │     drop packets, fill disk                            │
  │  4. Observe: does system stay in steady state?         │
  │  5. Fix weaknesses found                               │
  │                                                        │
  │  Tools:                                                │
  │  - Netflix Chaos Monkey: randomly kills instances      │
  │  - Gremlin: controlled fault injection                 │
  │  - Litmus: Kubernetes chaos engineering                │
  │                                                        │
  │  Game Days:                                            │
  │  - Scheduled chaos experiments with team present       │
  │  - Practice incident response procedures               │
  │  - Typically quarterly for critical systems            │
  └────────────────────────────────────────────────────────┘
```

---

## 6. Cost and Capacity Engineering

### Capacity Planning

```
  ┌────────────────────────────────────────────────────────┐
  │                                                        │
  │  Current: 10K RPS,  projected growth: 3x in 12 months │
  │                                                        │
  │  RPS                                                   │
  │  30K ┤                                    ●            │
  │      │                               ●                 │
  │  20K ┤                          ●                      │
  │      │                     ●                           │
  │  10K ┤●───●───●───●───●                                │
  │      │                                                 │
  │      └──────────────────────────────────────────────── │
  │       Jan  Mar  May  Jul  Sep  Nov  Jan                │
  │                                                        │
  │  Provision at 2x current + 30% headroom                │
  │  = 26K RPS capacity by Q3                              │
  └────────────────────────────────────────────────────────┘
```

### Autoscaling

```
  Reactive Autoscaling:
  ┌──────────────────────────────────────────────────────────┐
  │  CPU > 70% for 3 min → add 2 instances                  │
  │  CPU < 30% for 10 min → remove 1 instance               │
  │                                                          │
  │  Problem: lag between metric spike and new instances     │
  │  ready (cold start: 30s–5min depending on app)           │
  └──────────────────────────────────────────────────────────┘

  Predictive Autoscaling:
  ┌──────────────────────────────────────────────────────────┐
  │  Use historical patterns to pre-scale:                   │
  │  - Monday 9AM traffic spike → scale up at 8:45AM        │
  │  - Black Friday → pre-provision 5x capacity             │
  │                                                          │
  │  AWS: Predictive Scaling policies                        │
  │  Combines ML on historical data + reactive scaling       │
  └──────────────────────────────────────────────────────────┘
```

### Right-Sizing and Cost Trade-offs

```
  ┌──────────────────────────────────────────────────────────┐
  │  Instance Right-Sizing                                   │
  │                                                          │
  │  Symptom           │ Action                              │
  │  ──────────────────┼──────────────────────────────────── │
  │  CPU avg < 20%     │ Downsize instance type              │
  │  Memory avg < 30%  │ Switch to compute-optimized         │
  │  GPU idle > 50%    │ Use spot/preemptible instances      │
  │  Disk IOPS low     │ Switch gp3 → gp2 or HDD            │
  └──────────────────────────────────────────────────────────┘
```

**Reserved vs On-Demand:**

| Type         | Discount | Commitment | Best For                      |
|--------------|----------|------------|-------------------------------|
| On-Demand    | 0%       | None       | Spiky, unpredictable workloads|
| Reserved     | 30-60%   | 1-3 years  | Steady baseline load          |
| Spot         | 60-90%   | None       | Fault-tolerant batch jobs     |
| Savings Plan | 20-40%   | 1-3 years  | Flexible across instance types|

### Storage Tiering

```
  ┌────────────────────────────────────────────────────────────┐
  │  HOT (SSD / NVMe)                                         │
  │  ├── Cost: $$$   Latency: < 1ms   Use: active DB, cache   │
  │  │                                                         │
  │  ▼                                                         │
  │  WARM (HDD / EBS gp3)                                     │
  │  ├── Cost: $$    Latency: 5-20ms  Use: logs, older data    │
  │  │                                                         │
  │  ▼                                                         │
  │  COLD (S3 Standard)                                        │
  │  ├── Cost: $     Latency: 50ms    Use: backups, archives   │
  │  │                                                         │
  │  ▼                                                         │
  │  ARCHIVE (S3 Glacier / Deep Archive)                       │
  │  └── Cost: ¢     Latency: hours   Use: compliance, legal   │
  └────────────────────────────────────────────────────────────┘

  Automate movement with lifecycle policies:
  - Data > 30 days → warm
  - Data > 90 days → cold
  - Data > 1 year → archive
```

---

## 7. Observability (Deep Dive)

### The Three Pillars

```
  ┌─────────────────────────────────────────────────────────────┐
  │                    OBSERVABILITY                            │
  │                                                             │
  │  ┌──────────┐     ┌──────────┐     ┌──────────────────┐    │
  │  │ METRICS  │     │  LOGS    │     │ DISTRIBUTED      │    │
  │  │          │     │          │     │ TRACES           │    │
  │  │ Numbers  │     │ Events   │     │ Request flow     │    │
  │  │ over time│     │ with     │     │ across services  │    │
  │  │          │     │ context  │     │                  │    │
  │  └──────────┘     └──────────┘     └──────────────────┘    │
  │                                                             │
  │  Metrics: WHAT is happening                                 │
  │  Logs:    WHY it is happening                               │
  │  Traces:  WHERE in the system it is happening               │
  └─────────────────────────────────────────────────────────────┘
```

### Metrics Frameworks

**USE Method** (for resources: CPU, memory, disk, network):

| Resource | Utilization        | Saturation          | Errors              |
|----------|--------------------|---------------------|---------------------|
| CPU      | % busy             | Run queue length    | Machine check errs  |
| Memory   | % used             | Swap usage          | OOM kills           |
| Disk     | % capacity         | I/O queue depth     | Read/write errors   |
| Network  | Bandwidth used     | Dropped packets     | CRC errors          |

**RED Method** (for services / request-driven):

| Metric   | Definition                          | Example            |
|----------|-------------------------------------|--------------------|
| Rate     | Requests per second                 | 1500 RPS           |
| Errors   | Failed requests per second          | 3 RPS (0.2%)       |
| Duration | Distribution of response times      | p99 = 180ms        |

### Structured Logging

```
  BAD (unstructured):
  "User 12345 failed to login from 10.0.0.1"

  GOOD (structured JSON):
  {
    "timestamp": "2025-01-15T10:30:00Z",
    "level": "WARN",
    "service": "auth-svc",
    "event": "login_failed",
    "user_id": "12345",
    "source_ip": "10.0.0.1",
    "reason": "invalid_password",
    "trace_id": "abc-123-def"
  }

  Why structured:
  - Machine parseable → easy to query in ELK / Splunk
  - Consistent fields → build dashboards and alerts
  - Correlation via trace_id → link logs to traces
```

**Log Levels:**

| Level | When to Use                                           |
|-------|-------------------------------------------------------|
| DEBUG | Detailed diagnostic info (off in prod)                |
| INFO  | Normal operations (request served, job completed)     |
| WARN  | Unexpected but handled (retry succeeded, slow query)  |
| ERROR | Failure requiring attention (unhandled exception)     |
| FATAL | System cannot continue (DB connection lost on startup)|

### Distributed Tracing

```
  Request flow with Trace ID and Span IDs:

  Client                API Gateway           Order Svc            Payment Svc
    │                       │                     │                     │
    │── GET /checkout ─────▶│                     │                     │
    │   trace: t-001        │                     │                     │
    │                       │── createOrder ──────▶│                     │
    │                       │   trace: t-001       │                     │
    │                       │   span: s-001        │                     │
    │                       │   parent: root       │                     │
    │                       │                      │── chargeCard ──────▶│
    │                       │                      │   trace: t-001      │
    │                       │                      │   span: s-002       │
    │                       │                      │   parent: s-001     │
    │                       │                      │                     │
    │                       │                      │◀── 200 OK ─────────│
    │                       │                      │   duration: 120ms   │
    │                       │◀── 200 OK ──────────│                     │
    │                       │   duration: 200ms    │                     │
    │◀── 200 OK ───────────│                      │                     │
    │   total: 250ms        │                     │                     │

  Trace t-001:
  ├── [root]     API Gateway    250ms
  │   ├── [s-001] Order Svc     200ms
  │   │   └── [s-002] Payment   120ms
```

### Alert Design

```
  ┌──────────────────────────────────────────────────────────┐
  │  SYMPTOM-BASED (preferred)                               │
  │  "Error rate > 1% for 5 minutes"                         │
  │  "p99 latency > 500ms for 3 minutes"                     │
  │  → Tells you users are affected                          │
  │  → Fewer alerts, more actionable                         │
  ├──────────────────────────────────────────────────────────┤
  │  CAUSE-BASED (supplementary)                             │
  │  "CPU > 90% for 10 minutes"                              │
  │  "Disk > 85% capacity"                                   │
  │  → Predicts future problems                              │
  │  → Can be noisy if thresholds are wrong                  │
  └──────────────────────────────────────────────────────────┘

  Reducing Alert Fatigue:
  - Alert on symptoms, investigate causes
  - Use multi-window burn rate for SLO alerts
  - Group related alerts
  - Require alerts to fire for X minutes (no flapping)
  - Every alert must have a runbook link
  - Review and prune alerts quarterly
```

### High-Cardinality Metrics

Cardinality = number of unique label combinations.

```
  LOW cardinality (safe):
    http_requests{method="GET", status="200"}           → ~20 combos

  HIGH cardinality (dangerous):
    http_requests{method="GET", user_id="12345"}        → millions of combos

  Why dangerous:
  - Each unique combo = a separate time series
  - Prometheus/metrics backend OOMs with millions of series
  - Query performance degrades

  Solution: use high-cardinality data in LOGS and TRACES,
  not in METRICS. Use exemplars to link metrics to traces.
```

### Golden Signals Dashboard

```
  ┌────────────────────────────────────────────────────────────┐
  │                    SERVICE DASHBOARD                       │
  │                                                            │
  │  LATENCY                        TRAFFIC                    │
  │  p50: 45ms ✓                    1,250 RPS ✓                │
  │  p95: 120ms ✓                   ┌────────────┐             │
  │  p99: 340ms ⚠                   │████████████│             │
  │  ┌────────────┐                 │████████    │             │
  │  │     ╱──╲   │                 │██████      │             │
  │  │   ╱    │   │                 └────────────┘             │
  │  │──╱     │   │                  8AM  12PM  4PM            │
  │  └────────────┘                                            │
  │                                                            │
  │  ERRORS                         SATURATION                 │
  │  Error rate: 0.3% ✓             CPU:  45% ✓                │
  │  5xx count: 22                  Mem:  62% ✓                │
  │  ┌────────────┐                 Disk: 78% ⚠                │
  │  │            │                 Conn: 230/500 ✓            │
  │  │    ╱╲      │                                            │
  │  │───╱──╲─────│                                            │
  │  └────────────┘                                            │
  └────────────────────────────────────────────────────────────┘
```

---

## Key Takeaways for System Design Interviews

1. **Mention SLOs early** — they frame what "reliable" means for your design
2. **Design for failure** — every external call needs timeout, retry, fallback
3. **Circuit breakers + bulkheads** — prevent cascading failures
4. **Deployment strategy** — canary with automated rollback is the gold standard
5. **DR plan** — know your RPO/RTO; active-active for critical systems
6. **Observability from day one** — metrics, logs, traces; not an afterthought
7. **Cost awareness** — interviewers appreciate practical trade-off discussions

---
