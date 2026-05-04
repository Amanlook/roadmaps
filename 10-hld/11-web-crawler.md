# High-Level Design: Web Crawler

## 1. Problem Statement

Design a distributed web crawler that systematically crawls the internet, downloading and indexing web pages at scale. The crawler must be polite (respect robots.txt, rate limits), efficient (avoid re-crawling unchanged content), and scalable to crawl billions of pages per month.

---

## 2. Functional Requirements

- Crawl web pages starting from a set of seed URLs
- Parse robots.txt and respect crawl directives (Disallow, Crawl-delay)
- Extract links from HTML pages and add them to the crawl queue
- Detect and skip duplicate URLs (URL deduplication)
- Detect and skip duplicate content (content fingerprinting)
- Store crawled page content and metadata
- Support crawl prioritization (important domains first)
- Handle HTTP redirects, retries, and error codes
- Recrawl pages periodically based on change frequency

## 3. Non-Functional Requirements

- **Scalability**: Crawl 1 billion pages per month (~400 pages/sec sustained)
- **Politeness**: Never overwhelm any single web server; respect robots.txt
- **Robustness**: Handle malformed HTML, infinite loops (spider traps), and timeouts
- **Extensibility**: Pluggable modules for parsing, filtering, and storage
- **Freshness**: High-value pages recrawled more frequently
- **Distributed**: Run across multiple machines with no single point of failure

---

## 4. Capacity Estimation

### Traffic

```
Target:     1 billion pages / month
Per day:    1B / 30 = 33.3 million pages/day
Per second: 33.3M / 86,400 ≈ 386 pages/sec ≈ 400 pages/sec

With overhead (DNS, robots.txt, retries):
  Effective fetch rate: ~400 pages/sec
  HTTP requests (including robots.txt, redirects): ~600 req/sec
```

### Storage

```
Average page size:  100 KB (HTML only, no images/video)
Compressed (gzip):  ~30 KB per page

Raw storage per month:  1B * 100 KB = 100 TB
Compressed per month:   1B * 30 KB  = 30 TB
Yearly (compressed):    30 TB * 12  = 360 TB

Metadata per page:
  - url (200B) + content_hash (32B) + crawl_time (8B)
  - status_code (2B) + headers (500B) + robots_info (100B)
  ≈ 850 bytes per page

Metadata storage/month: 1B * 850 bytes = 850 GB
Yearly metadata: 850 GB * 12 = 10.2 TB
```

### URL Frontier

```
URLs discovered (avg links per page): 50
New URLs per month: 1B * 50 = 50 billion (before dedup)
After dedup (~80% duplicate): 10 billion unique URLs in frontier
URL entry: ~250 bytes (URL + priority + metadata)
Frontier size: 10B * 250 bytes = 2.5 TB
```

### DNS Resolution

```
Unique domains per month: ~10 million
DNS cache entry: domain (100B) + IP (4B) + TTL (8B) ≈ 112 bytes
DNS cache size: 10M * 112 bytes ≈ 1.12 GB (fits in memory)
```

### Bloom Filter (URL Dedup)

```
Expected URLs: 10 billion
False positive rate: 1%
Bloom filter size: ~11.5 GB (with optimal hash functions k=7)
```

---

## 5. API Design

### Internal Service APIs (Not Public-Facing)

```
POST /api/v1/crawl/seed
  Body: {
    "urls": [
      "https://wikipedia.org",
      "https://bbc.com",
      "https://github.com"
    ],
    "priority": 10,
    "recrawl_interval_hours": 24
  }
  Response 200: { "queued": 3 }

GET /api/v1/crawl/status
  Response 200: {
    "pages_crawled_today": 33450000,
    "pages_per_second": 395,
    "frontier_size": 8500000000,
    "active_workers": 200,
    "domains_in_progress": 45000
  }

GET /api/v1/crawl/page?url=https://example.com
  Response 200: {
    "url": "https://example.com",
    "last_crawled": "2026-05-04T08:00:00Z",
    "status_code": 200,
    "content_hash": "simhash:abc123def456",
    "content_changed": true,
    "outlinks": 47
  }

POST /api/v1/crawl/pause
  Body: { "domain": "example.com", "reason": "rate_limited" }
  Response 200: { "paused": true }

GET /api/v1/robots?domain=example.com
  Response 200: {
    "domain": "example.com",
    "rules": {
      "user_agent": "*",
      "disallow": ["/admin", "/private"],
      "crawl_delay": 2
    },
    "fetched_at": "2026-05-04T06:00:00Z"
  }
```

---

## 6. System Architecture

```
                    ┌───────────────────────────────┐
                    │         Seed URLs              │
                    │   (Initial starting points)    │
                    └───────────────┬───────────────┘
                                    │
                                    ▼
  ┌──────────────────────────────────────────────────────────────────────┐
  │                         URL Frontier                                 │
  │                                                                      │
  │  ┌─────────────────────┐   ┌─────────────────────────────────────┐  │
  │  │  Priority Queues    │   │  Politeness Module                  │  │
  │  │                     │   │                                     │  │
  │  │  P0 (highest):      │   │  Per-domain queue:                  │  │
  │  │    news sites,      │   │    example.com → [url1, url2, ...]  │  │
  │  │    important pages  │   │    bbc.com     → [url3, url4, ...]  │  │
  │  │                     │   │                                     │  │
  │  │  P1: popular sites  │   │  Enforces:                          │  │
  │  │  P2: regular sites  │   │    - robots.txt Crawl-delay         │  │
  │  │  P3: low priority   │   │    - Min 1s between requests to     │  │
  │  │                     │   │      same domain (default)          │  │
  │  └─────────────────────┘   │    - Backoff on 429/5xx             │  │
  │                            └─────────────────────────────────────┘  │
  │                                                                      │
  │  ┌──────────────────────────────────────────────────────────────┐   │
  │  │  URL Deduplication (Bloom Filter)                            │   │
  │  │  - 10B URLs, 1% false positive rate, ~11.5 GB               │   │
  │  │  - Check before adding URL to queue                          │   │
  │  │  - Periodically rebuild from URL store to clear false pos.   │   │
  │  └──────────────────────────────────────────────────────────────┘   │
  └──────────────────────────────┬───────────────────────────────────────┘
                                 │
                                 │  Next URL to crawl
                                 ▼
  ┌──────────────────────────────────────────────────────────────────────┐
  │                      DNS Resolver (Cached)                           │
  │                                                                      │
  │  - Local DNS cache (~1 GB, 10M domains)                              │
  │  - TTL-based expiration                                              │
  │  - Resolve domain → IP before fetch                                  │
  └──────────────────────────────┬───────────────────────────────────────┘
                                 │
                                 ▼
  ┌──────────────────────────────────────────────────────────────────────┐
  │                     Fetcher Workers (200+ instances)                 │
  │                                                                      │
  │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐        ┌────────┐     │
  │  │Worker 1│ │Worker 2│ │Worker 3│ │Worker 4│  ...   │Worker N│     │
  │  │        │ │        │ │        │ │        │        │        │     │
  │  │ HTTP   │ │ HTTP   │ │ HTTP   │ │ HTTP   │        │Headless│     │
  │  │ fetch  │ │ fetch  │ │ fetch  │ │ fetch  │        │Browser │     │
  │  │        │ │        │ │        │ │        │        │(JS)    │     │
  │  └───┬────┘ └───┬────┘ └───┬────┘ └───┬────┘        └───┬────┘     │
  │      │          │          │          │                  │          │
  └──────┼──────────┼──────────┼──────────┼──────────────────┼──────────┘
         │          │          │          │                  │
         └──────────┴──────────┴──────────┴──────────────────┘
                                 │
                                 ▼
  ┌──────────────────────────────────────────────────────────────────────┐
  │                         HTML Parser                                  │
  │                                                                      │
  │  1. Parse HTML → extract text content                                │
  │  2. Extract all hyperlinks (outlinks)                                │
  │  3. Normalize URLs (resolve relative, remove fragments, canonicalize)│
  │  4. Extract metadata (title, meta tags, language)                    │
  └────────┬────────────────────────────────────┬───────────────────────┘
           │                                    │
           ▼                                    ▼
  ┌──────────────────────┐           ┌───────────────────────────┐
  │  Content Dedup       │           │  URL Extractor            │
  │                      │           │                           │
  │  - Compute SimHash   │           │  - Filter: same domain?   │
  │    fingerprint       │           │    external? allowed by    │
  │  - Compare with      │           │    robots.txt?             │
  │    existing pages    │           │  - Check Bloom Filter      │
  │  - If duplicate →    │           │    (URL dedup)             │
  │    skip storage      │           │  - Add new URLs to         │
  │  - If near-duplicate │           │    URL Frontier            │
  │    → flag, store ref │           │                           │
  └────────┬─────────────┘           └───────────┬───────────────┘
           │                                     │
           ▼                                     │
  ┌──────────────────────┐                       │
  │  Content Store       │                       │
  │  (S3 / HDFS)         │                       │
  │                      │          ┌────────────┘
  │  - Compressed HTML   │          │
  │  - ~30 TB / month    │          │  (Back to URL Frontier)
  │  - Partitioned by    │          │
  │    domain + date     │          ▼
  └──────────────────────┘    ┌───────────────┐
           │                  │ URL Frontier   │
           ▼                  │ (cycle)        │
  ┌──────────────────────┐    └───────────────┘
  │  Metadata DB         │
  │  (MySQL / PostgreSQL)│
  │                      │
  │  - url, domain,      │
  │    status_code        │
  │  - content_hash       │
  │  - last_crawled       │
  │  - change_frequency   │
  └──────────────────────┘
```

---

## 7. URL Frontier Design

### Priority Queue

```
Priority is computed based on:
  1. PageRank / domain authority (higher = more important)
  2. Change frequency (pages that change often → crawl more frequently)
  3. Page freshness (time since last crawl)
  4. Page depth (closer to root = higher priority)

Priority score = w1 * authority + w2 * freshness + w3 * change_rate

Queue structure:
  ┌──────────────────────────────────┐
  │  Priority Queues (Front Queue)   │
  │                                  │
  │  P0: ████████ (news, trending)   │
  │  P1: ██████ (popular domains)    │
  │  P2: ████ (regular)              │
  │  P3: ██ (long-tail)              │
  └──────────────┬───────────────────┘
                 │
                 ▼  Select URL from highest non-empty priority
  ┌──────────────────────────────────┐
  │  Per-Domain Queues (Back Queue)  │
  │  (Politeness enforcement)        │
  │                                  │
  │  example.com:  [url1, url2]      │
  │  bbc.com:      [url3]            │
  │  github.com:   [url4, url5, url6]│
  │                                  │
  │  Each domain has a "next_fetch"  │
  │  timestamp. Only dequeue when    │
  │  current_time > next_fetch.      │
  └──────────────────────────────────┘
```

### BFS vs DFS Strategy

```
BFS (Breadth-First Search) — Preferred for general crawling:
  - Discovers more domains quickly
  - Important pages (closer to root) are crawled first
  - More balanced load across domains
  - Standard approach for search engine crawlers

DFS (Depth-First Search):
  - Goes deep into a single site before exploring others
  - Risk of spider traps (infinite depth)
  - Useful for focused/topical crawling

Hybrid approach:
  - BFS across domains (discover broadly)
  - Within a domain, prioritize by depth (shallow first)
  - Max depth limit per domain (e.g., 15 levels) to avoid traps
```

---

## 8. Deduplication

### URL Deduplication (Bloom Filter)

```
Before adding a URL to the frontier:

1. Normalize URL:
   - Lowercase scheme and host
   - Remove default ports (:80, :443)
   - Remove fragment (#section)
   - Sort query parameters
   - Remove trailing slash
   - Decode percent-encoded characters
   
   Example:
     "HTTPS://Example.COM:443/path?b=2&a=1#top"
     → "https://example.com/path?a=1&b=2"

2. Check Bloom Filter:
   - hash1(url), hash2(url), ..., hash7(url)
   - If ALL bits set → probably seen (skip with 1% false positive)
   - If ANY bit not set → definitely new (add to frontier)

3. On add: set all hash bits in Bloom Filter

Bloom filter parameters:
  n = 10 billion URLs
  p = 0.01 (1% false positive)
  m = -n * ln(p) / (ln2)^2 ≈ 96 billion bits ≈ 11.5 GB
  k = (m/n) * ln2 ≈ 7 hash functions
```

### Content Deduplication (SimHash)

```
SimHash (locality-sensitive hashing):
  - Produces a 64-bit fingerprint of page content
  - Similar pages have similar fingerprints
  - Hamming distance < 3 bits → near-duplicate

Process:
  1. Tokenize page content into shingles (3-word windows)
  2. Hash each shingle → 64-bit hash
  3. For each bit position (0-63):
     - Count weighted +1 for 1-bits, -1 for 0-bits across all shingle hashes
  4. Final fingerprint: bit i = 1 if sum[i] > 0, else 0

Comparison:
  Page A fingerprint: 1010110011...
  Page B fingerprint: 1010110001...
  Hamming distance:             ^^ = 1 bit different
  → Near-duplicate → skip storing Page B

Storage: fingerprints stored in metadata DB for comparison
  1B pages * 8 bytes = 8 GB (fits in memory for fast lookup)
```

---

## 9. Politeness & robots.txt

```
robots.txt handling:

1. Before crawling any page on a domain, fetch robots.txt:
   GET https://example.com/robots.txt

2. Parse and cache rules:
   {
     "domain": "example.com",
     "user_agent": {
       "*": {
         "disallow": ["/admin", "/private", "/tmp"],
         "allow": ["/admin/public"],
         "crawl_delay": 2      // seconds between requests
       },
       "MyBot": {
         "disallow": ["/"],    // completely blocked for our bot
       }
     },
     "sitemaps": ["https://example.com/sitemap.xml"]
   }

3. Cache robots.txt for 24 hours (or respect Cache-Control)
4. If robots.txt returns 5xx → assume allow (temporary error)
5. If robots.txt returns 4xx → assume no restrictions

Politeness rules:
  - Default delay: 1 second between requests to same domain
  - If Crawl-delay specified: respect it (up to max 30 seconds)
  - If server returns 429 (rate limited): exponential backoff
  - If server returns 5xx: backoff + reduce priority
  - Max concurrent connections per domain: 1
  - Identify crawler via User-Agent header
```

---

## 10. Data Flow

### Crawl Cycle

```
1. URL Frontier selects next URL based on priority + politeness
2. DNS Resolver resolves domain to IP (cached lookup)
3. Fetcher Worker:
   a. Check robots.txt cache (fetch if missing/expired)
   b. Check if URL is allowed by robots.txt rules
   c. HTTP GET with timeout (30s connect, 60s read)
   d. Follow redirects (max 5 hops)
   e. Download page content (max 10 MB per page)
   f. Record HTTP status code and response headers
4. HTML Parser:
   a. Parse HTML, extract text content
   b. Extract all <a href="..."> links
   c. Extract metadata (title, description, language, charset)
5. Content Dedup:
   a. Compute SimHash fingerprint
   b. Compare with stored fingerprints
   c. If duplicate → log and skip storage
   d. If new/changed → proceed to storage
6. Content Store:
   a. Compress HTML content (gzip)
   b. Store in S3/HDFS with key = hash(url) + timestamp
7. URL Extractor:
   a. Normalize extracted URLs
   b. Filter: remove disallowed (robots.txt), non-HTTP, blacklisted
   c. Check Bloom Filter for each URL
   d. New URLs → add to URL Frontier with computed priority
8. Metadata DB:
   a. Update crawl metadata (last_crawled, status, content_hash)
   b. Update change frequency estimate for recrawl scheduling
```

### Recrawl Strategy

```
Change frequency estimation:
  - Track whether content changed on each crawl
  - Compute exponential moving average of change rate
  - Pages that change frequently → recrawl more often
  
Recrawl intervals:
  - News sites: every 1-4 hours
  - Popular pages: every 1-7 days
  - Static pages: every 30 days
  - Unchanged after 3 crawls: extend interval (up to 90 days)
```

---

## 11. Database Schema

### PostgreSQL — Crawl Metadata

```sql
CREATE TABLE domains (
    domain_id       BIGSERIAL PRIMARY KEY,
    domain          VARCHAR(255) UNIQUE NOT NULL,
    robots_txt      TEXT,
    robots_fetched  TIMESTAMP,
    crawl_delay_ms  INT DEFAULT 1000,
    priority        SMALLINT DEFAULT 5,      -- 0=highest, 9=lowest
    total_pages     INT DEFAULT 0,
    last_crawled    TIMESTAMP,
    is_blocked      BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_domains_domain ON domains(domain);
CREATE INDEX idx_domains_priority ON domains(priority);

CREATE TABLE pages (
    page_id           BIGSERIAL PRIMARY KEY,
    url               TEXT NOT NULL,
    url_hash          CHAR(64) NOT NULL,     -- SHA-256 of normalized URL
    domain_id         BIGINT REFERENCES domains(domain_id),
    status_code       SMALLINT,
    content_hash      CHAR(16),              -- SimHash fingerprint (hex)
    content_length    INT,
    content_type      VARCHAR(100),
    title             TEXT,
    language          VARCHAR(10),
    depth             SMALLINT,              -- depth from seed URL
    last_crawled      TIMESTAMP,
    last_modified     TIMESTAMP,             -- from HTTP Last-Modified header
    change_frequency  FLOAT DEFAULT 0.5,     -- estimated probability of change
    next_crawl_at     TIMESTAMP,
    crawl_count       INT DEFAULT 0,
    error_count       INT DEFAULT 0,
    created_at        TIMESTAMP DEFAULT NOW(),
    UNIQUE (url_hash)
);

CREATE INDEX idx_pages_domain ON pages(domain_id);
CREATE INDEX idx_pages_next_crawl ON pages(next_crawl_at);
CREATE INDEX idx_pages_content_hash ON pages(content_hash);

CREATE TABLE outlinks (
    source_page_id    BIGINT NOT NULL,
    target_url_hash   CHAR(64) NOT NULL,
    anchor_text       VARCHAR(500),
    discovered_at     TIMESTAMP DEFAULT NOW(),
    PRIMARY KEY (source_page_id, target_url_hash)
);

CREATE TABLE crawl_log (
    log_id            BIGSERIAL PRIMARY KEY,
    page_id           BIGINT NOT NULL,
    crawl_time        TIMESTAMP DEFAULT NOW(),
    status_code       SMALLINT,
    content_changed   BOOLEAN,
    response_time_ms  INT,
    error_message     TEXT,
    content_hash      CHAR(16)
);

CREATE INDEX idx_crawl_log_page ON crawl_log(page_id, crawl_time DESC);
```

### URL Frontier (Redis + Persistent Queue)

```
Per-domain back queue:
  Key:   frontier:domain:{domain_id}
  Type:  List
  Value: URL entries (JSON: url, priority, depth)

Priority front queue:
  Key:   frontier:priority:{level}
  Type:  Sorted Set
  Score: priority_score (computed)
  Value: domain_id

Domain next-fetch time:
  Key:   frontier:next_fetch:{domain_id}
  Type:  String
  Value: epoch_ms timestamp (next allowed fetch time)
```

---

## 12. Handling Dynamic Content

```
Problem: Many modern websites render content via JavaScript.
         HTTP fetch returns empty/skeleton HTML.

Solution: Headless Browser Pool

  ┌────────────────────────────────────────┐
  │  Headless Browser Pool                 │
  │  (Puppeteer / Playwright instances)    │
  │                                        │
  │  - Pool of 20-50 browser instances     │
  │  - Each renders JS-heavy pages         │
  │  - Wait for DOM ready + network idle   │
  │  - Extract rendered HTML               │
  │  - Timeout: 30 seconds per page        │
  │                                        │
  │  Used ONLY for pages detected as       │
  │  JS-rendered (empty body on HTTP fetch)│
  └────────────────────────────────────────┘

Detection heuristic:
  1. HTTP fetch → parse HTML
  2. If <body> contains < 100 chars of text AND has <script> tags
     → likely JS-rendered → send to headless browser pool
  3. Otherwise → use HTTP-fetched content

Trade-off: Headless rendering is 10-50x slower than HTTP fetch.
  Only use for ~5-10% of pages that require it.
```

---

## 13. Spider Trap Detection

```
Spider traps: URLs that generate infinite unique URLs

Examples:
  - Calendar: /calendar/2026/05/04 → /calendar/2026/05/05 → ...
  - Session params: /page?sid=abc123 → /page?sid=def456 → ...
  - Infinite pagination: /page/1 → /page/2 → ... → /page/99999

Detection and mitigation:
  1. Max depth limit: 15 levels from seed URL
  2. Max pages per domain: 100,000 per crawl cycle
  3. URL pattern detection:
     - If >50 URLs from same domain match same path pattern
       with only numeric changes → likely trap
     - Example: /product/1, /product/2, ..., /product/50 → cap at 50
  4. Remove common trap parameters (sid, session, token) during normalization
  5. Track URL count per domain — alert if growing unbounded
```

---

## 14. Scaling Strategies

### Fetcher Workers
- Scale horizontally: 200+ workers across multiple machines
- Each worker handles multiple concurrent fetches (async I/O)
- Distribute domains across workers (consistent hashing) for politeness

### URL Frontier
- Distributed across multiple Redis instances (shard by domain)
- Persistent backup to disk (RocksDB) for crash recovery
- Bloom filter replicated across workers (periodic sync)

### Content Store
- S3/HDFS scales horizontally
- Partition by domain + date for efficient retrieval
- Compress with gzip/zstd (~70% size reduction)

### DNS Resolution
- Local DNS cache per worker (in-memory, ~1 GB)
- Shared DNS cache in Redis for cross-worker dedup
- Custom DNS resolver to avoid ISP DNS rate limits

### Metadata DB
- Shard by domain_id (range-based)
- Read replicas for analytics queries
- Partition crawl_log by month (drop old partitions)

---

## 15. Bottlenecks & Trade-offs

| Concern | Mitigation |
|---|---|
| **Politeness limits throughput** | Crawl many domains in parallel; individual domain rate limits don't block overall throughput |
| **Bloom filter false positives** | Periodic rebuild from URL store; accept 1% miss rate |
| **DNS resolution bottleneck** | Local + shared DNS cache; custom DNS resolver with connection pooling |
| **JS-rendered pages** | Headless browser pool; use only when needed (~5-10% of pages) |
| **Spider traps** | Max depth, max pages per domain, URL pattern detection |
| **Network bandwidth** | Compress transfers; respect Content-Length limits; skip binary files |
| **Frontier memory** | Spill to disk (RocksDB) when memory limit reached; load lazily |
| **Single domain with millions of pages** | Per-domain page cap; lower priority for deep pages |

### Key Trade-offs

1. **BFS vs DFS**: BFS is better for breadth but uses more memory for frontier. DFS uses less memory but risks spider traps
2. **Crawl freshness vs coverage**: More recrawls = fresher content but fewer new pages discovered. Balance with priority weighting
3. **Bloom filter size vs accuracy**: Larger filter = fewer false positives but more memory. 11.5 GB at 1% is a good balance
4. **HTTP fetch vs headless browser**: HTTP is 10-50x faster but misses JS content. Use headless selectively
5. **Politeness vs speed**: Strict politeness reduces throughput per domain. Compensate with massive domain parallelism

---

## 16. Monitoring & Observability

### Key Metrics

```
- Pages crawled per second (overall and per worker)
- Frontier size (total URLs pending)
- Dedup hit ratio (URLs skipped / total discovered)
- Content dedup ratio (duplicate pages / total fetched)
- HTTP status code distribution (200, 301, 404, 429, 5xx)
- Average fetch latency per domain
- DNS cache hit ratio
- Worker utilization (% time actively fetching vs waiting for politeness)
- Headless browser pool utilization
- Error rate by error type (timeout, DNS failure, connection refused)
```

### Health Checks

```
- Worker heartbeat (last fetch timestamp per worker)
- URL Frontier size growing or shrinking (healthy = stable)
- DNS cache staleness (% entries past TTL)
- Content Store write success rate
- Metadata DB connection pool
- Bloom filter memory usage
- Redis (frontier) connectivity
```

### Alerting

- Crawl rate drops below 300 pages/sec (sustained 5 min)
- Frontier size grows > 2x in 24 hours (URLs accumulating, not processing)
- Error rate > 10% for any worker
- DNS resolution failure rate > 5%
- Content store write failures
- Worker crash/restart loop detected
- Single domain consuming > 5% of total crawl bandwidth
- Bloom filter false positive rate exceeds 2% (needs rebuild)

---
