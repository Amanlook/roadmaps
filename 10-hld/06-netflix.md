# High-Level Design: Netflix (Video Streaming Service)

## 1. Problem Statement

Design a video streaming service like Netflix that serves a catalog of movies and TV shows to millions of concurrent viewers worldwide, with personalized recommendations, and low-latency adaptive video streaming via a global CDN.

---

## 2. Functional Requirements

- Browse and search a catalog of movies and TV shows
- Stream video content with adaptive bitrate
- Personalized recommendations on home page
- User profiles (up to 5 per account)
- Watchlist, continue watching, viewing history
- Content metadata: title, synopsis, cast, ratings, genres
- Multi-device support (TV, mobile, web, tablet)
- Download for offline viewing
- Content upload and ingestion (internal/admin)

## 3. Non-Functional Requirements

- **High availability**: 99.99% for streaming
- **Low latency**: Video playback start < 2 seconds globally
- **Scalability**: 200M+ subscribers, 100M+ concurrent streams during peak
- **Global reach**: Sub-100ms latency to content worldwide
- **Durability**: Content and user data must never be lost
- **Fault tolerance**: Graceful degradation (e.g., generic recs if personalization fails)

---

## 4. Capacity Estimation

### Traffic

```
Total subscribers:       230 million
Concurrent viewers:      ~15 million (average), ~100 million (peak events)
Average session:         ~2 hours

API requests:
  Browse/search:         ~50,000 req/s
  Stream manifest:       ~100,000 req/s
  Recommendation:        ~30,000 req/s
```

### Storage

```
Content library:         ~17,000 titles
Average title:           ~100 GB (all resolutions + audio tracks + subtitles)
Total content storage:   17,000 * 100 GB = 1.7 PB (source of truth)
CDN replicated copies:   ~10 PB+ across all PoPs worldwide

User data:
  Per user: ~10 KB (profiles, history, preferences)
  230M * 10 KB = 2.3 TB
  Viewing history (detailed): ~50 TB
```

### Bandwidth

```
Average stream: 5 Mbps (1080p)
15M concurrent * 5 Mbps = 75 Tbps average
Peak: 100M * 5 Mbps = 500 Tbps (served primarily by CDN/Open Connect)
```

---

## 5. API Design

```
# Catalog & Search
GET    /api/v1/catalog?genre={genre}&sort=popular&cursor&limit
GET    /api/v1/search?q={query}&cursor&limit
GET    /api/v1/titles/{title_id}
GET    /api/v1/titles/{title_id}/episodes?season=1

# Streaming
GET    /api/v1/titles/{title_id}/playback
  Response: {
    dash_manifest_url,
    hls_manifest_url,
    drm_license_url,
    available_qualities: ["480p","720p","1080p","4K"],
    audio_tracks: ["en","es","fr"],
    subtitles: ["en","es","fr","de"]
  }

POST   /api/v1/playback/heartbeat
  Body: { title_id, position_sec, quality, buffer_health }

# User & Profiles
GET    /api/v1/profiles
POST   /api/v1/profiles  { name, avatar, maturity_level }
GET    /api/v1/profiles/{id}/recommendations
GET    /api/v1/profiles/{id}/continue-watching
GET    /api/v1/profiles/{id}/watchlist
POST   /api/v1/profiles/{id}/watchlist  { title_id }
GET    /api/v1/profiles/{id}/history

# Ratings
POST   /api/v1/titles/{title_id}/rate  { rating: "thumbs_up" | "thumbs_down" }
```

---

## 6. System Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                          CLIENTS                                 │
│  ┌────────┐ ┌────────┐ ┌──────────┐ ┌────────┐ ┌─────────────┐ │
│  │Smart TV│ │ Mobile │ │  Web     │ │ Tablet │ │Game Console │ │
│  └───┬────┘ └───┬────┘ └────┬─────┘ └───┬────┘ └──────┬──────┘ │
└──────┼──────────┼───────────┼───────────┼─────────────┼────────┘
       └──────────┴───────────┴───────────┴─────────────┘
                              │
              ┌───────────────┼───────────────┐
              │ (video data)  │ (API calls)   │
              ▼               ▼               │
  ┌─────────────────┐  ┌──────────────┐       │
  │  Open Connect   │  │  AWS Cloud   │       │
  │  CDN            │  │  (Control    │       │
  │                 │  │   Plane)     │       │
  │  ┌───────────┐  │  └──────┬───────┘       │
  │  │ Edge      │  │         │               │
  │  │ Servers   │  │         ▼               │
  │  │ (ISP PoPs)│  │  ┌──────────────┐       │
  │  │           │  │  │ API Gateway  │       │
  │  │ 1000+     │  │  │ (Zuul)      │       │
  │  │ locations │  │  └──────┬───────┘       │
  │  └───────────┘  │         │               │
  └─────────────────┘         │               │
           ▲         ┌────────┼─────────────────────────┐
           │         │        │                         │
    (cache fill)     ▼        ▼                         ▼
           │  ┌────────────┐ ┌──────────────┐  ┌──────────────────┐
           │  │ Playback   │ │ User         │  │ Recommendation   │
           │  │ Service    │ │ Service      │  │ Service          │
           │  │            │ │              │  │                  │
           │  │ - DRM      │ │ - Profiles   │  │ - Collab filter  │
           │  │ - Manifest │ │ - Auth       │  │ - Content-based  │
           │  │ - CDN      │ │ - History    │  │ - Trending       │
           │  │   routing  │ │ - Watchlist  │  │ - Personalized   │
           │  └──────┬─────┘ └──────┬───────┘  │   rows           │
           │         │              │          └────────┬─────────┘
           │         │              │                   │
           │    ┌────┴──────────────┴───────────────────┘
           │    │
           │    ▼
           │  ┌──────────────────────────────────────────────────┐
           │  │                  Data Layer                      │
           │  │                                                  │
           │  │  ┌──────────────┐  ┌──────────────────────────┐  │
           │  │  │  Cassandra   │  │  EVCache (Memcached)     │  │
           │  │  │              │  │                          │  │
           │  │  │  - User data │  │  - Session data          │  │
           │  │  │  - History   │  │  - Recommendations cache │  │
           │  │  │  - Ratings   │  │  - Catalog cache         │  │
           │  │  └──────────────┘  └──────────────────────────┘  │
           │  │                                                  │
           │  │  ┌──────────────┐  ┌──────────────────────────┐  │
           │  │  │  MySQL       │  │  Elasticsearch           │  │
           │  │  │              │  │                          │  │
           │  │  │  - Catalog   │  │  - Title search          │  │
           │  │  │  - Billing   │  │  - Autocomplete          │  │
           │  │  │  - Accounts  │  │  - Fuzzy matching        │  │
           │  │  └──────────────┘  └──────────────────────────┘  │
           │  └──────────────────────────────────────────────────┘
           │
           │
  ┌────────┴───────────────────────────────────────────────────┐
  │              Content Pipeline (Offline)                     │
  │                                                            │
  │  ┌────────┐    ┌──────────────┐    ┌──────────────────┐    │
  │  │ Ingest │───>│  Transcode   │───>│  Quality Control │    │
  │  │ (Mezzanine  │  (Encoding   │    │  + DRM Packaging │    │
  │  │  files)│    │   Pipeline)  │    │                  │    │
  │  └────────┘    │              │    └────────┬─────────┘    │
  │                │ - Per-title  │             │              │
  │                │   encoding   │             ▼              │
  │                │ - 100s of    │    ┌──────────────────┐    │
  │                │   profiles   │    │  Origin Storage  │    │
  │                └──────────────┘    │  (S3)            │    │
  │                                    │        │         │    │
  │                                    │        ▼         │    │
  │                                    │  Push to Open    │    │
  │                                    │  Connect CDN     │    │
  │                                    └──────────────────┘    │
  └────────────────────────────────────────────────────────────┘
```

---

## 7. Open Connect CDN (Netflix's Custom CDN)

```
┌──────────────────────────────────────────────────────────────┐
│                    Open Connect Architecture                  │
│                                                              │
│  Traditional CDN: Origin → Regional Edge → User              │
│  Open Connect:    Origin → ISP-embedded appliance → User     │
│                                                              │
│  ┌──────────────────────────────────────┐                    │
│  │          AWS S3 (Origin)             │                    │
│  └─────────────────┬────────────────────┘                    │
│                    │                                         │
│          ┌─────────┼─────────┐                               │
│          ▼         ▼         ▼                               │
│    ┌──────────┐┌──────────┐┌──────────┐                      │
│    │ OCA in   ││ OCA in   ││ OCA in   │  OCA = Open Connect  │
│    │ ISP A    ││ ISP B    ││ ISP C    │        Appliance      │
│    │(Comcast) ││(Verizon) ││(Jio)     │                      │
│    │          ││          ││          │  - Custom FreeBSD     │
│    │ 100+ TB  ││ 100+ TB  ││ 100+ TB  │    servers           │
│    │ SSD+HDD  ││ SSD+HDD  ││ SSD+HDD  │  - Placed inside    │
│    └─────┬────┘└─────┬────┘└─────┬────┘    ISP data centers  │
│          │           │           │       - Serve ~95% of     │
│          ▼           ▼           ▼         all traffic       │
│       Users       Users       Users                          │
│                                                              │
│  Content Fill Process:                                       │
│  1. Nightly, during off-peak hours                           │
│  2. Popular content proactively pushed to OCAs               │
│  3. Long-tail content fetched on first request, then cached  │
│  4. Consistent hashing determines which OCA stores what      │
└──────────────────────────────────────────────────────────────┘
```

---

## 8. Video Transcoding at Scale

```
┌──────────────────────────────────────────────────────────────────┐
│                Per-Title Encoding (Netflix Innovation)            │
│                                                                  │
│  Traditional: Fixed encoding ladder                              │
│    240p @ 300 kbps                                               │
│    360p @ 700 kbps                                               │
│    720p @ 3000 kbps                                              │
│    1080p @ 5800 kbps                                             │
│                                                                  │
│  Netflix Per-Title: Analyze each title's visual complexity       │
│    and create a CUSTOM encoding ladder per title                 │
│                                                                  │
│  Animated film (low complexity):     Action film (high):         │
│    240p @ 150 kbps                    240p @ 400 kbps            │
│    360p @ 400 kbps                    360p @ 900 kbps            │
│    720p @ 1500 kbps                   720p @ 4000 kbps           │
│    1080p @ 3000 kbps                  1080p @ 7000 kbps          │
│                                                                  │
│  Result: Better quality at lower bitrates → bandwidth savings    │
│                                                                  │
│  Encoding profiles per title:                                    │
│    - Multiple resolutions (240p to 4K)                           │
│    - Multiple codecs (H.264, H.265/HEVC, VP9, AV1)              │
│    - Multiple audio codecs (AAC, Dolby Atmos, etc.)              │
│    - Multiple languages (audio + subtitles)                      │
│    → Can generate 100s of files per single title                 │
└──────────────────────────────────────────────────────────────────┘

Pipeline:

  Mezzanine ──> Shot-based chunking ──> Parallel encode per chunk
  (studio       (scene boundary        (across 100s of workers)
   master)       detection)                     │
                                                ▼
                                        Assemble + QC
                                                │
                                                ▼
                                     Package with DRM
                                     (Widevine, FairPlay, PlayReady)
                                                │
                                                ▼
                                     Push to S3 → Open Connect
```

---

## 9. Data Flow

### Playback Start

```
1. User selects title on client device
2. Client calls GET /api/v1/titles/{id}/playback
3. Playback Service:
   a. Validates subscription, DRM rights, geo-restrictions
   b. Determines best Open Connect server (based on ISP, location, load)
   c. Returns manifest URL (DASH/HLS) pointing to OCA
   d. Returns DRM license server URL
4. Client fetches DRM license, decrypts keys
5. Client fetches manifest from OCA
6. Client begins fetching video segments from OCA
   - Starts at medium quality, adapts up/down based on bandwidth
7. Client periodically sends playback heartbeat:
   { title_id, position_sec, quality, buffer_health }
8. Heartbeat data used for:
   - "Continue watching" position tracking
   - Streaming quality analytics
   - Content popularity metrics
```

### Recommendation Flow

```
1. User opens Netflix home screen
2. GET /api/v1/profiles/{id}/recommendations
3. Recommendation Service:
   a. Check EVCache for pre-computed recommendations
   b. If cache miss → compute in real-time (fallback)
4. Recommendations are pre-computed offline:
   a. Batch jobs run periodically (Spark)
   b. Input signals: viewing history, ratings, time spent,
      genre preferences, similar users' activity
   c. Output: personalized rows per user
      ("Because you watched X", "Trending Now", "Top Picks")
5. Each row is independently ranked
6. Artwork is also personalized (different thumbnail per user)
```

---

## 10. Database Schema

### MySQL — Catalog & Accounts

```sql
CREATE TABLE titles (
    id              BIGINT PRIMARY KEY,
    type            ENUM('movie','series'),
    title           VARCHAR(500),
    synopsis        TEXT,
    release_year    INT,
    maturity_rating VARCHAR(10),    -- 'PG', 'PG-13', 'R', etc.
    duration_min    INT,            -- for movies
    seasons         INT,            -- for series
    poster_url      TEXT,
    trailer_url     TEXT,
    genres          JSON,           -- ["Action", "Sci-Fi"]
    cast            JSON,           -- [{"name": "...", "role": "..."}]
    director        VARCHAR(200),
    available_regions JSON,         -- ["US", "UK", "IN"]
    created_at      TIMESTAMP
);

CREATE TABLE episodes (
    id              BIGINT PRIMARY KEY,
    title_id        BIGINT REFERENCES titles(id),
    season_number   INT,
    episode_number  INT,
    title           VARCHAR(500),
    synopsis        TEXT,
    duration_min    INT,
    manifest_key    TEXT,           -- S3 key for encoded content
    thumbnail_url   TEXT,
    INDEX idx_title_season (title_id, season_number, episode_number)
);

CREATE TABLE accounts (
    id              BIGINT PRIMARY KEY,
    email           VARCHAR(255) UNIQUE,
    plan            ENUM('basic','standard','premium'),
    billing_status  ENUM('active','past_due','cancelled'),
    country         VARCHAR(2),
    created_at      TIMESTAMP
);

CREATE TABLE profiles (
    id              BIGINT PRIMARY KEY,
    account_id      BIGINT REFERENCES accounts(id),
    name            VARCHAR(50),
    avatar_url      TEXT,
    maturity_level  ENUM('kids','teen','adult'),
    language        VARCHAR(5) DEFAULT 'en'
);
```

### Cassandra — User Activity

```sql
CREATE TABLE viewing_history (
    profile_id      BIGINT,
    title_id        BIGINT,
    watched_at      TIMESTAMP,
    position_sec    INT,
    completed       BOOLEAN,
    PRIMARY KEY (profile_id, watched_at)
) WITH CLUSTERING ORDER BY (watched_at DESC);

CREATE TABLE ratings (
    profile_id      BIGINT,
    title_id        BIGINT,
    rating          TEXT,           -- 'thumbs_up', 'thumbs_down'
    rated_at        TIMESTAMP,
    PRIMARY KEY (profile_id, title_id)
);

CREATE TABLE watchlist (
    profile_id      BIGINT,
    title_id        BIGINT,
    added_at        TIMESTAMP,
    PRIMARY KEY (profile_id, added_at)
) WITH CLUSTERING ORDER BY (added_at DESC);
```

### EVCache (Memcached) — Caching Layer

```
# Pre-computed recommendations per profile
recs:{profile_id} → { rows: [ { title: "Because you watched...", title_ids: [...] }, ... ] }
TTL: 24 hours

# Title metadata cache
title:{title_id} → { full title metadata }
TTL: 1 hour

# Session / playback state
session:{profile_id} → { current_title, position, device }
TTL: 30 min
```

---

## 11. Microservices Architecture

```
Netflix runs 1000+ microservices. Key patterns:

┌──────────────────────────────────────────────────────────┐
│                Netflix OSS Stack                         │
│                                                          │
│  ┌────────────┐  API traffic enters via Zuul Gateway     │
│  │   Zuul     │  - Authentication, routing, rate limiting│
│  │  (Gateway) │  - Canary deployments, A/B testing       │
│  └─────┬──────┘                                          │
│        │                                                 │
│        ▼                                                 │
│  ┌────────────┐  Service discovery                       │
│  │  Eureka    │  - Services register themselves          │
│  │ (Registry) │  - Clients discover service instances    │
│  └────────────┘                                          │
│                                                          │
│  ┌────────────┐  Client-side load balancing              │
│  │  Ribbon    │  - Round-robin, weighted, zone-aware     │
│  └────────────┘                                          │
│                                                          │
│  ┌────────────┐  Circuit breaker                         │
│  │  Hystrix   │  - Prevent cascade failures              │
│  │            │  - Fallback to defaults/cache            │
│  └────────────┘  - e.g., if recs fail → show popular    │
│                                                          │
│  ┌────────────┐  Distributed configuration               │
│  │  Archaius  │  - Dynamic property management           │
│  │            │  - Feature flags, A/B test configs       │
│  └────────────┘                                          │
│                                                          │
│  Chaos Engineering:                                      │
│  ┌────────────┐  Intentionally inject failures           │
│  │  Chaos     │  - Chaos Monkey: kill random instances   │
│  │  Monkey    │  - Chaos Kong: simulate region failure   │
│  └────────────┘  - Ensures system resilience             │
└──────────────────────────────────────────────────────────┘
```

---

## 12. Scaling Strategies

### Content Delivery (Open Connect)
- 1000+ OCA locations embedded in ISP networks
- Proactive content fill during off-peak hours
- Content popularity prediction to pre-position new releases
- Consistent hashing for content-to-OCA mapping

### Application Layer
- All services deployed on AWS (EC2 / containers)
- Auto-scaling groups per service
- Multi-region (US-East, US-West, EU) for control plane
- Stateless services; state in Cassandra / EVCache

### Database
- **Cassandra**: Multi-datacenter replication, linear scalability
- **MySQL**: Vitess for sharding (billing, catalog)
- **EVCache**: Sharded Memcached clusters, 10M+ ops/sec

### Resilience
- **Multi-region active-active**: If US-East fails, route to US-West
- **Circuit breakers**: Fallback to cached/default responses
- **Chaos engineering**: Regular failure injection to test resilience

---

## 13. Bottlenecks & Trade-offs

| Concern | Mitigation |
|---|---|
| **100M concurrent streams** | Open Connect serves 95%+ traffic; AWS only handles control plane |
| **Global latency** | ISP-embedded OCAs = single network hop to user |
| **Content preparation cost** | Per-title encoding saves bandwidth long-term; high upfront compute cost |
| **DRM complexity** | Support multiple DRM systems (Widevine, FairPlay, PlayReady) per device type |
| **Recommendation staleness** | Batch pre-compute + real-time layer for immediate signals |
| **Cold start (new users)** | Onboarding flow asks preferences; fall back to popularity-based recs |
| **Peak events (new show drop)** | Pre-position content on OCAs before release; stagger release times |

### Key Trade-offs

1. **Build own CDN vs use commercial CDN**: Open Connect is cheaper at Netflix's scale and gives better quality control, but massive upfront investment.
2. **Per-title vs fixed encoding ladder**: Per-title = better quality + less bandwidth, but far more compute for encoding.
3. **Pre-compute vs real-time recommendations**: Pre-compute = fast response, stale data. Real-time = fresh, slow. Netflix uses both (pre-compute + real-time signals for reranking).
4. **AV1 codec vs H.264**: AV1 = 30% better compression, but slower encode and limited client support. Netflix progressively rolls out AV1.

---

## 14. Monitoring & Observability

### Key Metrics

```
- Stream start time (p50, p95, p99)
- Rebuffering ratio (seconds of buffering per hour of play)
- Video quality score (average bitrate delivered)
- OCA cache hit ratio
- API latency by service
- Error rates (playback failures, DRM errors)
- Concurrent streams
- Recommendation click-through rate
```

### Health Checks

```
- OCA health and disk utilization
- Zuul gateway throughput
- Eureka service registration count
- EVCache cluster health
- Cassandra cluster status per region
- Encoding pipeline queue depth
```

### Alerting

- Stream start time p95 > 3 seconds
- Rebuffering ratio > 0.5%
- Any OCA cluster with > 90% disk usage
- EVCache hit ratio < 95%
- Circuit breaker open for any critical service
- Region failover triggered

---
