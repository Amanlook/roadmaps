# High-Level Design: YouTube (Video Streaming Platform)

## 1. Problem Statement

Design a video streaming platform like YouTube that supports video upload, transcoding, streaming with adaptive bitrate, search, recommendations, and global content delivery to billions of users.

---

## 2. Functional Requirements

- Upload videos (up to 12 hours, multiple formats)
- Stream/watch videos with adaptive bitrate streaming
- Search videos by title, description, tags
- Like, comment, subscribe to channels
- Video recommendations (home page, "up next")
- View count, watch history
- Live streaming (basic)
- Playlists

## 3. Non-Functional Requirements

- **High availability**: 99.99% uptime for video playback
- **Low latency**: Video should start playing within 2 seconds
- **Scalability**: Support 2 billion monthly users, 1 billion hours of video watched daily
- **Durability**: Uploaded videos must never be lost
- **Global reach**: Low-latency streaming worldwide via CDN

---

## 4. Capacity Estimation

### Traffic

```
Monthly active users:   2 billion
Daily active users:     800 million
Videos watched/day:     5 billion
Video uploads/day:      500,000

Watch requests/second:  5B / 86,400 ≈ 58,000 /s
Upload requests/second: 500K / 86,400 ≈ 6 /s
Search queries/second:  ~100,000 /s
```

### Storage

```
Average original video:  500 MB, 5 minutes
Uploads/day:             500K videos

Original storage/day:    500K * 500 MB = 250 TB / day

After transcoding (multiple resolutions + formats):
  Each video → ~5x original (240p, 360p, 480p, 720p, 1080p, 4K)
  Transcoded storage/day: 250 TB * 5 = 1.25 PB / day

Yearly:                  1.25 PB * 365 ≈ 456 PB / year
5-year:                  ~2.3 EB (exabytes)

Metadata per video:      ~2 KB
Metadata/day:            500K * 2 KB = 1 GB (negligible)
```

### Bandwidth

```
Streaming:
  Average video bitrate: 5 Mbps (720p)
  Concurrent viewers:    ~50 million
  Bandwidth:             50M * 5 Mbps = 250 Tbps (total, mostly served by CDN)

Upload:
  6 uploads/s * 500 MB avg = 3 GB/s ingest bandwidth
```

---

## 5. API Design

```
# Video Upload
POST /api/v1/videos/upload
  Body: multipart form { video_file, title, description, tags[], category, thumbnail }
  Response 202: { video_id, upload_url, status: "processing" }

# Upload via resumable (for large files)
POST /api/v1/videos/upload/init
  Response: { upload_id, chunk_size, upload_url }
PUT  /api/v1/videos/upload/{upload_id}/chunk/{chunk_number}
POST /api/v1/videos/upload/{upload_id}/complete

# Watch / Stream
GET /api/v1/videos/{video_id}/manifest
  Response: { dash_manifest_url, hls_manifest_url }
GET /api/v1/videos/{video_id}/stream?quality=720p
  Response: 206 Partial Content (byte-range)

# Metadata
GET /api/v1/videos/{video_id}
  Response: { video_id, title, description, view_count, like_count, channel, ... }

# Engagement
POST   /api/v1/videos/{video_id}/like
POST   /api/v1/videos/{video_id}/comments  { text }
POST   /api/v1/channels/{id}/subscribe

# Feed & Search
GET /api/v1/feed/home?cursor&limit
GET /api/v1/search?q={query}&filters&cursor&limit
GET /api/v1/videos/{video_id}/recommendations?limit=20
```

---

## 6. System Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                         CLIENTS                                  │
│   ┌─────────┐  ┌─────────┐  ┌───────────┐  ┌────────────────┐  │
│   │ Mobile  │  │  Web    │  │ Smart TV  │  │ Game Consoles  │  │
│   └────┬────┘  └────┬────┘  └─────┬─────┘  └──────┬─────────┘  │
└────────┼────────────┼─────────────┼────────────────┼────────────┘
         └────────────┴─────────────┴────────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │   CDN (Global)   │ ◄── Serves 95%+ of video traffic
                    │  Edge Servers    │
                    └────────┬─────────┘
                             │ (cache miss)
                             ▼
                    ┌──────────────────┐
                    │  API Gateway /   │
                    │  Load Balancer   │
                    └────────┬─────────┘
                             │
         ┌───────────────────┼────────────────────────┐
         │                   │                        │
         ▼                   ▼                        ▼
┌─────────────────┐ ┌───────────────┐       ┌──────────────────┐
│  Video Upload   │ │  Video Watch  │       │   Search &       │
│  Service        │ │  Service      │       │   Discovery      │
│                 │ │               │       │   Service        │
│ - Chunked upload│ │ - Manifest gen│       │                  │
│ - Validation    │ │ - Auth check  │       │ - Elasticsearch  │
│ - Queue to      │ │ - View count  │       │ - Recommendations│
│   transcode     │ │               │       │                  │
└────────┬────────┘ └───────┬───────┘       └──────────────────┘
         │                  │
         ▼                  │
┌──────────────────┐        │
│  Transcoding     │        │
│  Pipeline        │        │
│                  │        │
│ ┌──────────────┐ │        │
│ │ Task Queue   │ │        │
│ │ (SQS/Kafka)  │ │        │
│ └──────┬───────┘ │        │
│        ▼         │        │
│ ┌──────────────┐ │        │
│ │ Transcoder   │ │        │
│ │ Workers      │ │        │
│ │ (FFmpeg)     │ │        │
│ │              │ │        │
│ │ - 240p       │ │        │
│ │ - 360p       │ │        │
│ │ - 480p       │ │        │
│ │ - 720p       │ │        │
│ │ - 1080p      │ │        │
│ │ - 4K         │ │        │
│ └──────┬───────┘ │        │
│        ▼         │        │
│ ┌──────────────┐ │        │
│ │ Thumbnail    │ │        │
│ │ Generator    │ │        │
│ └──────────────┘ │        │
└────────┬─────────┘        │
         │                  │
         ▼                  ▼
┌──────────────────────────────────────────────────────────────┐
│                      Storage Layer                           │
│                                                              │
│  ┌─────────────────┐  ┌──────────────┐  ┌────────────────┐  │
│  │  Object Storage │  │  Metadata DB │  │  Redis Cache   │  │
│  │  (S3 / GCS)     │  │  (MySQL +    │  │                │  │
│  │                 │  │   Vitess)    │  │ - Video meta   │  │
│  │  - Original     │  │              │  │ - View counts  │  │
│  │  - Transcoded   │  │  - Videos    │  │ - User sessions│  │
│  │  - Thumbnails   │  │  - Users     │  │                │  │
│  │                 │  │  - Comments  │  │                │  │
│  │  ~500+ PB       │  │  - Channels  │  │                │  │
│  └─────────────────┘  └──────────────┘  └────────────────┘  │
│                                                              │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Analytics / Data Warehouse (BigQuery / Spark)          │ │
│  │  - Watch history, engagement, A/B experiments           │ │
│  └─────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘
```

---

## 7. Video Transcoding Pipeline (Detail)

```
┌──────────┐     ┌──────────┐     ┌────────────────────────────────────┐
│  Upload  │────>│  Validate│────>│        Split into chunks           │
│  (raw)   │     │  format, │     │  (for parallel transcoding)        │
└──────────┘     │  size,   │     └──────────────┬─────────────────────┘
                 │  content │                    │
                 └──────────┘        ┌───────────┼───────────┐
                                     ▼           ▼           ▼
                              ┌──────────┐ ┌──────────┐ ┌──────────┐
                              │ Transcode│ │ Transcode│ │ Transcode│
                              │ Chunk 1  │ │ Chunk 2  │ │ Chunk 3  │
                              │          │ │          │ │          │
                              │ 240p     │ │ 240p     │ │ 240p     │
                              │ 360p     │ │ 360p     │ │ 360p     │
                              │ 480p     │ │ 480p     │ │ 480p     │
                              │ 720p     │ │ 720p     │ │ 720p     │
                              │ 1080p    │ │ 1080p    │ │ 1080p    │
                              └────┬─────┘ └────┬─────┘ └────┬─────┘
                                   └────────────┼────────────┘
                                                ▼
                                     ┌────────────────────┐
                                     │   Merge chunks     │
                                     │   Generate DASH/   │
                                     │   HLS manifests    │
                                     └────────┬───────────┘
                                              │
                                   ┌──────────┼──────────┐
                                   ▼          ▼          ▼
                              ┌────────┐ ┌────────┐ ┌────────┐
                              │Store in│ │Generate│ │ Update │
                              │  S3    │ │Thumbs  │ │Metadata│
                              └────────┘ └────────┘ │(status:│
                                                    │"ready")│
                                                    └────────┘
```

### Adaptive Bitrate Streaming (ABR)

```
Client requests manifest → gets list of available qualities

DASH/HLS Manifest:
  ┌─────────────────────────────────────────┐
  │  #EXTM3U                               │
  │  #EXT-X-STREAM-INF:BANDWIDTH=800000    │
  │  video_480p/playlist.m3u8              │
  │  #EXT-X-STREAM-INF:BANDWIDTH=1400000   │
  │  video_720p/playlist.m3u8              │
  │  #EXT-X-STREAM-INF:BANDWIDTH=2800000   │
  │  video_1080p/playlist.m3u8             │
  └─────────────────────────────────────────┘

Client player dynamically switches quality based on:
  - Available bandwidth
  - Buffer health
  - Device capabilities

Each quality playlist references 2-10 second video segments:
  segment_001.ts, segment_002.ts, segment_003.ts, ...
  → Client fetches segments from CDN edge servers
```

---

## 8. Data Flow

### Upload Flow

```
1. Client initiates resumable upload (POST /upload/init)
2. Client uploads video in chunks (PUT /upload/{id}/chunk/{n})
3. Upload Service validates and assembles chunks in temp storage
4. Client signals upload complete (POST /upload/{id}/complete)
5. Upload Service:
   a. Stores original in S3
   b. Creates video record in DB (status: "processing")
   c. Publishes transcode job to Kafka/SQS
6. Transcoding workers:
   a. Download original from S3
   b. Split into time-based chunks
   c. Transcode each chunk into all target resolutions (parallel)
   d. Merge chunks, generate DASH/HLS manifests
   e. Upload transcoded files to S3
   f. Generate thumbnails
   g. Update video status to "ready"
7. Notification sent to uploader
8. CDN begins caching popular segments from S3
```

### Watch Flow

```
1. Client requests video page (GET /videos/{id})
2. Video Watch Service returns metadata (title, description, etc.)
3. Client requests manifest (GET /videos/{id}/manifest)
4. Player fetches initial segments from CDN
   ├── CDN cache HIT → serve directly from edge
   └── CDN cache MISS → fetch from origin (S3), cache at edge
5. Player monitors bandwidth, switches quality as needed
6. View count incremented (batched, async via Kafka → Redis → DB)
7. Watch event logged for recommendations and analytics
```

---

## 9. Database Schema

### MySQL (via Vitess for sharding)

```sql
CREATE TABLE videos (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    channel_id      BIGINT NOT NULL,
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    status          ENUM('uploading','processing','ready','failed','removed'),
    duration_sec    INT,
    original_url    TEXT,           -- S3 path for original
    manifest_url    TEXT,           -- DASH/HLS manifest URL
    thumbnail_url   TEXT,
    category        VARCHAR(50),
    tags            JSON,           -- ["tag1", "tag2"]
    visibility      ENUM('public','private','unlisted') DEFAULT 'public',
    view_count      BIGINT DEFAULT 0,
    like_count      BIGINT DEFAULT 0,
    dislike_count   BIGINT DEFAULT 0,
    comment_count   BIGINT DEFAULT 0,
    created_at      TIMESTAMP DEFAULT NOW(),
    published_at    TIMESTAMP,
    INDEX idx_channel (channel_id, created_at),
    INDEX idx_status (status),
    FULLTEXT idx_search (title, description)
);

CREATE TABLE channels (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id         BIGINT UNIQUE NOT NULL,
    name            VARCHAR(100) NOT NULL,
    description     TEXT,
    subscriber_count BIGINT DEFAULT 0,
    video_count     INT DEFAULT 0,
    banner_url      TEXT,
    avatar_url      TEXT,
    created_at      TIMESTAMP DEFAULT NOW()
);

CREATE TABLE subscriptions (
    user_id         BIGINT,
    channel_id      BIGINT,
    created_at      TIMESTAMP DEFAULT NOW(),
    PRIMARY KEY (user_id, channel_id),
    INDEX idx_channel_subs (channel_id)
);

CREATE TABLE comments (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    video_id        BIGINT NOT NULL,
    user_id         BIGINT NOT NULL,
    parent_id       BIGINT,         -- NULL for top-level, ID for replies
    text            TEXT NOT NULL,
    like_count      INT DEFAULT 0,
    created_at      TIMESTAMP DEFAULT NOW(),
    INDEX idx_video_comments (video_id, created_at)
);

CREATE TABLE watch_history (
    user_id         BIGINT,
    video_id        BIGINT,
    watched_at      TIMESTAMP DEFAULT NOW(),
    watch_duration  INT,            -- seconds watched
    watch_percent   FLOAT,
    PRIMARY KEY (user_id, watched_at),
    INDEX idx_video (video_id)
);
```

### Transcoding Job State

```sql
CREATE TABLE transcode_jobs (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    video_id        BIGINT NOT NULL,
    resolution      VARCHAR(10),    -- '720p', '1080p', etc.
    status          ENUM('queued','processing','completed','failed'),
    worker_id       VARCHAR(100),
    started_at      TIMESTAMP,
    completed_at    TIMESTAMP,
    output_url      TEXT,
    error_message   TEXT,
    INDEX idx_video (video_id),
    INDEX idx_status (status)
);
```

---

## 10. Recommendation Engine (Overview)

```
┌─────────────────────────────────────────────────────────┐
│                 Recommendation System                   │
│                                                         │
│  Signals:                                               │
│   - Watch history & completion rate                     │
│   - Likes, subscribes, shares                           │
│   - Search queries                                      │
│   - Demographics, device, location                      │
│   - Time of day, day of week                            │
│                                                         │
│  Models:                                                │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│   │ Candidate    │  │  Ranking     │  │ Diversity /  │ │
│   │ Generation   │─>│  Model       │─>│ Filtering    │ │
│   │              │  │              │  │              │ │
│   │ - Collab.    │  │ - Deep NN    │  │ - Dedup      │ │
│   │   filtering  │  │ - Features:  │  │ - Category   │ │
│   │ - Content    │  │   video, user│  │   diversity  │ │
│   │   based      │  │   context    │  │ - Freshness  │ │
│   │ - Trending   │  │              │  │ - Policy     │ │
│   └──────────────┘  └──────────────┘  └──────────────┘ │
│                                                         │
│  Output: Ranked list of video_ids for the user          │
│  Pre-computed for active users; real-time for others    │
└─────────────────────────────────────────────────────────┘
```

---

## 11. Scaling Strategies

### Video Storage & Delivery
- **CDN**: Edge servers in 100+ PoPs worldwide; cache popular videos (80-20 rule)
- **Tiered storage**: Hot (SSD) for recent/popular → Warm (HDD) → Cold (Glacier) for old/rare
- **Origin shielding**: Regional CDN origins to reduce S3 load

### Transcoding
- **Horizontal scaling**: Spot/preemptible VMs for transcoding (cost-effective)
- **Priority queues**: Popular channels get higher priority
- **Chunk-level parallelism**: A single video transcoded across many workers

### Database
- **Vitess**: Horizontal sharding of MySQL (YouTube actually uses this)
- **Shard by video_id** for video table, by **user_id** for user-centric tables
- **Read replicas** for search and analytics queries

### View Counting
- **Batched counter updates**: Aggregate in Redis, flush to DB periodically
- **Prevent fraud**: Deduplicate views by user + IP + time window

---

## 12. Bottlenecks & Trade-offs

| Concern | Mitigation |
|---|---|
| **Transcoding cost & time** | Spot instances; prioritize lower resolutions first (fast playback start) |
| **CDN cost at scale** | Build own CDN (like Google's); tiered caching |
| **Video start latency** | Pre-load first few segments; CDN edge prefetch |
| **Hot videos (viral)** | CDN handles; origin shielding; multiple CDN providers |
| **View count accuracy vs cost** | Batch counting with deduplication; eventual consistency |
| **Copyright/content moderation** | Automated fingerprinting (Content ID); ML-based moderation |
| **Long tail storage cost** | Tiered storage; transcode fewer resolutions for unpopular content |
| **Live streaming** | Separate low-latency pipeline (WebRTC / LL-HLS) |

### Key Trade-offs

1. **Transcode everything upfront vs on-demand**: Upfront = faster playback, higher storage; on-demand = saves storage for rarely watched content. Hybrid: transcode common resolutions upfront, rare ones on demand.
2. **Strong vs eventual consistency for view counts**: Eventual is sufficient; real-time accuracy not needed.
3. **Single vs multiple CDN providers**: Multiple = better reliability and performance, higher operational complexity.

---

## 13. Monitoring & Observability

### Key Metrics

```
- Video start time (p50, p95, p99)
- Buffering ratio (% of watch time spent buffering)
- Transcode queue depth and latency
- CDN cache hit ratio per PoP
- Upload success rate
- Error rates by type (4xx, 5xx, player errors)
- Concurrent viewers
- Bandwidth utilization
```

### Health Checks

```
- CDN edge server availability
- Transcode worker health and throughput
- S3 availability and latency
- Database connection pool usage
- Kafka consumer lag for view counting
```

### Alerting

- Video start time p95 > 3 seconds
- Buffering ratio > 1%
- Transcode queue depth > 10K
- CDN cache hit ratio < 90%
- Upload failure rate > 2%
- Database replication lag > 5 seconds

---
