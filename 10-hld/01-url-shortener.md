# High-Level Design: URL Shortener (TinyURL)

## 1. Problem Statement

Design a URL shortening service like TinyURL/bit.ly that takes long URLs and generates short, unique aliases. When users access the short URL, they are redirected to the original URL.

---

## 2. Functional Requirements

- Given a long URL, generate a unique short URL
- When a user accesses a short URL, redirect to the original long URL
- Users can optionally pick a custom short link
- Links expire after a configurable time (default TTL)
- Analytics: track click count, referrer, geolocation (optional)

## 3. Non-Functional Requirements

- **High Availability**: The system should be up 99.99% of the time
- **Low Latency**: URL redirection must happen in real-time (< 50ms p99)
- **Read-Heavy**: Read:Write ratio ~ 100:1
- **Short URLs should not be predictable** (no sequential IDs)
- **Durability**: Once created, a URL mapping must not be lost

---

## 4. Capacity Estimation

### Traffic

```
New URLs created:     100 million / month
                    = ~40 URLs / second (write)

Read requests:        100:1 read-to-write ratio
                    = 40 * 100 = 4,000 reads / second

Peak traffic:         ~10,000 reads / second (2.5x average)
```

### Storage (5-year horizon)

```
Total URLs in 5 years:  100M * 12 * 5 = 6 billion records

Each record:
  - short_url (7 chars)  :    7 bytes
  - long_url (avg 200)   :  200 bytes
  - created_at            :    8 bytes
  - expires_at            :    8 bytes
  - user_id               :    8 bytes
  - metadata              :  ~70 bytes
  ─────────────────────────────────
  Total per record        : ~300 bytes

Total storage: 6B * 300 bytes = 1.8 TB
```

### Bandwidth

```
Write: 40 req/s * 300 bytes = 12 KB/s (negligible)
Read:  4,000 req/s * 300 bytes = 1.2 MB/s
```

### Cache (80-20 rule)

```
Daily read requests: 4,000 * 86,400 = ~346 million / day
Cache 20% of daily reads: 346M * 0.2 * 300 bytes ≈ 20 GB
```

---

## 5. API Design

### REST APIs

```
POST /api/v1/urls
  Headers: Authorization: Bearer <token>
  Body: {
    "long_url": "https://example.com/very/long/path?query=params",
    "custom_alias": "my-link",        // optional
    "expires_at": "2026-12-31T00:00Z" // optional
  }
  Response 201: {
    "short_url": "https://tny.lk/aB3x7Kp",
    "long_url": "https://example.com/very/long/path?query=params",
    "expires_at": "2026-12-31T00:00:00Z",
    "created_at": "2026-05-04T10:00:00Z"
  }

GET /{short_code}
  Response 301/302: Redirect to long_url
  301 = permanent (browser caches, fewer hits to server)
  302 = temporary (every request hits server, better for analytics)

GET /api/v1/urls/{short_code}/stats
  Response 200: {
    "total_clicks": 15420,
    "clicks_by_day": [...],
    "top_referrers": [...],
    "top_countries": [...]
  }

DELETE /api/v1/urls/{short_code}
  Response 204: No Content
```

---

## 6. Short URL Generation Strategies

### Option A: Hash + Base62 Encoding

```
Input URL ──> MD5/SHA-256 hash ──> Take first 43 bits ──> Base62 encode ──> 7-char code

Base62 charset: [a-zA-Z0-9] = 62 characters
62^7 = 3.5 trillion unique combinations (far exceeds 6B requirement)

Example:
  MD5("https://example.com/long") = "d41d8cd98f00b204..."
  Take first 43 bits                = some integer
  Base62 encode                     = "aB3x7Kp"
```

**Collision handling**: Check DB; if collision, rehash with appended counter.

### Option B: Pre-generated Key Service (KGS) — Preferred

```
┌──────────────────────────────────────────────────┐
│              Key Generation Service              │
│                                                  │
│  ┌──────────────┐      ┌──────────────────────┐  │
│  │  Unused Keys │ ───> │   Used Keys          │  │
│  │  (key_pool)  │      │   (used_key_pool)    │  │
│  │  3.5T keys   │      │                      │  │
│  └──────────────┘      └──────────────────────┘  │
│         │                                        │
│         ▼                                        │
│  App servers fetch keys in batches (1000 at a    │
│  time) and keep them in-memory. Eliminates       │
│  collision checking entirely.                    │
└──────────────────────────────────────────────────┘
```

- KGS pre-generates all 7-char base62 keys and stores them
- App servers request a batch of unused keys → atomically moved to "used" table
- **Zero collision** by design
- If an app server dies, we lose at most one batch (~1000 keys) — acceptable

### Option C: Counter-based (Snowflake-like)

```
[Timestamp 41 bits][Worker ID 10 bits][Sequence 12 bits]
                  ↓
         Base62 encode → short code

Pros: Guaranteed unique, no DB lookup needed
Cons: Codes are somewhat predictable / sequential
```

---

## 7. System Architecture

```
                           ┌─────────────────────┐
                           │     DNS / CDN        │
                           └─────────┬───────────┘
                                     │
                                     ▼
                           ┌─────────────────────┐
                           │   Load Balancer      │
                           │   (L7 / Nginx)       │
                           └─────────┬───────────┘
                                     │
              ┌──────────────────────┼──────────────────────┐
              ▼                      ▼                      ▼
   ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
   │   App Server 1   │  │   App Server 2   │  │   App Server N   │
   │                  │  │                  │  │                  │
   │  - URL creation  │  │  - URL creation  │  │  - URL creation  │
   │  - Redirection   │  │  - Redirection   │  │  - Redirection   │
   │  - Key buffer    │  │  - Key buffer    │  │  - Key buffer    │
   └────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘
            │                     │                      │
            └──────────┬──────────┴──────────────────────┘
                       │
          ┌────────────┼────────────────┐
          ▼                             ▼
┌──────────────────┐         ┌──────────────────────┐
│   Redis Cache    │         │   Key Generation     │
│   (Cluster)      │         │   Service (KGS)      │
│                  │         │                      │
│  - URL mappings  │         │  - Pre-generated     │
│  - Hot URLs      │         │    base62 keys       │
│  - 20 GB         │         │  - Batch allocation  │
└────────┬─────────┘         └──────────┬───────────┘
         │                              │
         │         ┌────────────────────┘
         ▼         ▼
┌──────────────────────────────────────────────────────┐
│                    Database Layer                     │
│                                                      │
│  ┌─────────────────────┐  ┌────────────────────────┐ │
│  │  Primary (Write)    │  │  Replicas (Read) x 3   │ │
│  │                     │──│                        │ │
│  │  - URL mappings     │  │  - Serve read traffic  │ │
│  │  - User data        │  │  - Async replication   │ │
│  └─────────────────────┘  └────────────────────────┘ │
└──────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────┐
│  Analytics Store │
│  (Kafka → OLAP)  │
│  - Click events  │
│  - Aggregations  │
└──────────────────┘
```

---

## 8. Data Flow

### Write Path (Create Short URL)

```
1. Client sends POST /api/v1/urls with long_url
2. Load Balancer routes to an App Server
3. App Server validates input, checks for duplicates (optional)
4. App Server picks a pre-fetched key from its in-memory buffer
5. Writes {short_code, long_url, created_at, expires_at} to DB
6. Populates Redis cache with the new mapping
7. Returns short URL to client
```

### Read Path (Redirect)

```
1. Client hits GET /aB3x7Kp
2. Load Balancer routes to App Server
3. App Server checks Redis cache
   ├── Cache HIT  → return 301/302 redirect immediately
   └── Cache MISS → query read replica DB
                     ├── Found → populate cache, return redirect
                     └── Not found → return 404
4. Asynchronously emit click event to Kafka for analytics
```

---

## 9. Database Schema

### Option A: Relational (PostgreSQL)

```sql
-- Core URL mapping table
CREATE TABLE urls (
    short_code   VARCHAR(7) PRIMARY KEY,
    long_url     TEXT NOT NULL,
    user_id      BIGINT,
    created_at   TIMESTAMP DEFAULT NOW(),
    expires_at   TIMESTAMP,
    click_count  BIGINT DEFAULT 0
);

CREATE INDEX idx_urls_user_id ON urls(user_id);
CREATE INDEX idx_urls_expires_at ON urls(expires_at);
-- Optional: index on long_url hash for deduplication
CREATE INDEX idx_urls_long_url_hash ON urls(MD5(long_url));

-- Users table
CREATE TABLE users (
    id           BIGSERIAL PRIMARY KEY,
    email        VARCHAR(255) UNIQUE NOT NULL,
    api_key      VARCHAR(64) UNIQUE NOT NULL,
    created_at   TIMESTAMP DEFAULT NOW(),
    rate_limit   INT DEFAULT 100  -- requests per minute
);

-- KGS tables
CREATE TABLE unused_keys (
    key_value    VARCHAR(7) PRIMARY KEY
);

CREATE TABLE used_keys (
    key_value    VARCHAR(7) PRIMARY KEY,
    allocated_at TIMESTAMP DEFAULT NOW()
);
```

### Option B: NoSQL (DynamoDB / Cassandra)

```
Table: url_mappings
  Partition Key: short_code (String)
  Attributes:
    - long_url      (String)
    - user_id       (String)
    - created_at    (Number, epoch)
    - expires_at    (Number, epoch, with TTL)
    - click_count   (Number)

GSI: user_id-index (partition key: user_id, sort key: created_at)
```

NoSQL is a strong fit here: simple key-value lookups, massive scale, no complex joins.

---

## 10. Scaling Strategies

### Application Layer
- **Horizontal scaling**: Stateless app servers behind load balancer
- **Auto-scaling** based on CPU / request count

### Database Layer
- **Read replicas**: 3-5 replicas handle 4K reads/s easily
- **Sharding by short_code** (range or hash-based) when data exceeds single node
- **TTL-based cleanup**: Background job deletes expired URLs

### Cache Layer
- **Redis Cluster** with 3+ nodes, ~20 GB
- **Cache-aside pattern**: App checks cache first, falls back to DB
- **TTL on cache entries**: Match URL expiration

### Key Generation
- KGS can run as 2 instances (primary + standby) for availability
- Each app server pre-fetches 1000 keys → handles bursts without hitting KGS

---

## 11. Bottlenecks & Trade-offs

| Concern | Mitigation |
|---|---|
| **KGS single point of failure** | Run primary + standby KGS; keys are idempotent |
| **Cache stampede on popular URLs** | Use distributed locking / request coalescing |
| **DB write bottleneck** | Writes are only 40/s — single primary handles it easily |
| **301 vs 302 redirect** | 301 = less server load, 302 = better analytics tracking |
| **Hash collision** | KGS eliminates collisions entirely |
| **Custom alias conflicts** | Check-and-insert atomically (DB unique constraint) |
| **Abuse / spam URLs** | Rate limiting, URL blacklist, malware scanning |
| **Data growth** | TTL expiration + archival of old URLs to cold storage |

### Key Trade-offs

1. **Predictability vs simplicity**: Counter-based = simple but predictable; KGS = random but needs extra service
2. **Deduplication**: Same long URL → same short code (saves space) vs always new code (simpler, supports per-user analytics)
3. **Short code length**: 6 chars = 56B combos, 7 chars = 3.5T combos — 7 gives more headroom

---

## 12. Monitoring & Observability

### Key Metrics

```
- Request rate (reads/writes per second)
- Redirect latency (p50, p95, p99)
- Cache hit ratio (target: > 95%)
- DB query latency
- KGS key pool size (alert when < 1M unused keys)
- Error rates (4xx, 5xx)
- Expired URL cleanup lag
```

### Health Checks

```
- App server /health endpoint
- Redis PING
- DB connection pool utilization
- KGS available key count
```

### Alerting

- Cache hit ratio drops below 90%
- p99 latency exceeds 100ms
- KGS unused key count below threshold
- DB replication lag exceeds 1 second
- Error rate exceeds 1%

---
