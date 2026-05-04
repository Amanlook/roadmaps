# High-Level Design: Instagram (Photo Sharing + News Feed)

## 1. Problem Statement

Design a photo-sharing social network like Instagram where users can upload photos/videos, follow other users, and see a personalized news feed of posts from people they follow. Includes likes, comments, stories, and explore/discover features.

---

## 2. Functional Requirements

- Upload photos and short videos with captions
- Follow/unfollow other users
- Generate a personalized news feed (timeline)
- Like and comment on posts
- View user profiles and their posts
- Stories (24-hour ephemeral content)
- Search users, hashtags, locations
- Explore/discover page with trending content

## 3. Non-Functional Requirements

- **High availability**: 99.99% uptime
- **Low latency**: Feed generation < 200ms
- **Consistency**: Eventual consistency is acceptable for feeds; strong consistency for follow counts
- **Scale**: 1 billion users, 500M DAU
- **Read-heavy**: Read:Write ~ 100:1
- **Media storage**: Durable, globally accessible

---

## 4. Capacity Estimation

### Traffic

```
DAU:                     500 million
Photos uploaded/day:     100 million (avg 200 KB each)
Feed reads/day:          500M users * 10 feed refreshes = 5 billion feed reads/day
Feed reads/second:       5B / 86,400 ≈ 58,000 reads/s
Photo uploads/second:    100M / 86,400 ≈ 1,160 uploads/s
Likes per second:        ~50,000 /s
Comments per second:     ~5,000 /s
```

### Storage

```
Photos/day:     100M * 200 KB = 20 TB / day
                + thumbnails (3 sizes): ~10 TB / day
                Total images: ~30 TB / day

Yearly:         30 TB * 365 ≈ 11 PB / year
5-year:         ~55 PB

Metadata/day:
  Per post: ~500 bytes (caption, user_id, location, timestamps)
  100M * 500 B = 50 GB / day
  Yearly: ~18 TB metadata
```

### Bandwidth

```
Upload:   1,160 posts/s * 200 KB = 232 MB/s
Download: 58,000 feed reads/s * 10 posts * 200 KB = 116 GB/s (with CDN)
          Direct from origin: ~5% = 5.8 GB/s
```

---

## 5. API Design

```
POST   /api/v1/posts
  Body: { image: <file>, caption, location, hashtags[] }
  Response 201: { post_id, image_url, created_at }

GET    /api/v1/feed?cursor={timestamp}&limit=20
  Response 200: { posts: [...], next_cursor }

GET    /api/v1/users/{user_id}/posts?cursor&limit
  Response 200: { posts: [...], next_cursor }

POST   /api/v1/posts/{post_id}/like
DELETE /api/v1/posts/{post_id}/like

POST   /api/v1/posts/{post_id}/comments
  Body: { text }

POST   /api/v1/users/{user_id}/follow
DELETE /api/v1/users/{user_id}/follow

GET    /api/v1/users/{user_id}/profile
  Response 200: { user_id, username, bio, post_count, follower_count, following_count }

GET    /api/v1/explore?cursor&limit
GET    /api/v1/search?q={query}&type=user|hashtag|location

POST   /api/v1/stories
  Body: { media: <file>, duration }
GET    /api/v1/stories/feed
```

---

## 6. System Architecture

```
┌─────────┐ ┌─────────┐ ┌─────────┐
│ Mobile  │ │   Web   │ │   API   │
│  Apps   │ │ Client  │ │ Clients │
└────┬────┘ └────┬────┘ └────┬────┘
     └───────────┼───────────┘
                 │
                 ▼
        ┌─────────────────┐         ┌──────────────────┐
        │   API Gateway   │────────>│  Auth Service    │
        │  (Rate Limit,   │         │  (JWT / OAuth)   │
        │   Routing)      │         └──────────────────┘
        └────────┬────────┘
                 │
    ┌────────────┼──────────────────────────┐
    │            │                          │
    ▼            ▼                          ▼
┌─────────┐ ┌──────────┐            ┌──────────────┐
│  Post   │ │  Feed    │            │   User       │
│ Service │ │ Service  │            │   Service    │
└────┬────┘ └────┬─────┘            └──────┬───────┘
     │           │                         │
     │     ┌─────┴──────────┐              │
     │     │                │              │
     │     ▼                ▼              │
     │ ┌────────┐    ┌───────────┐         │
     │ │ Feed   │    │  Feed     │         │
     │ │ Cache  │    │ Generation│         │
     │ │(Redis) │    │  Workers  │         │
     │ └────────┘    └───────────┘         │
     │                                     │
     ▼                                     ▼
┌──────────────────────────────────────────────────────┐
│                   Data Layer                         │
│                                                      │
│  ┌───────────┐ ┌──────────┐ ┌──────────────────────┐│
│  │ Post DB   │ │ User DB  │ │ Social Graph DB      ││
│  │(Cassandra)│ │ (MySQL)  │ │ (MySQL / Neo4j)      ││
│  └───────────┘ └──────────┘ └──────────────────────┘│
│                                                      │
│  ┌───────────┐ ┌───────────────────────────────────┐│
│  │ Feed DB   │ │ Counters (Redis)                  ││
│  │ (Redis /  │ │ - like_count, comment_count       ││
│  │ Cassandra)│ │ - follower_count, post_count      ││
│  └───────────┘ └───────────────────────────────────┘│
└──────────────────────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────────────────────┐
│                 Media Pipeline                       │
│                                                      │
│  Upload ──> Image Processing ──> Object Storage(S3)  │
│              (resize, filter)      │                 │
│                                    ▼                 │
│                              ┌──────────┐            │
│                              │   CDN    │            │
│                              │(CloudFront│            │
│                              │ /Akamai) │            │
│                              └──────────┘            │
└──────────────────────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────────────────────┐
│              Async Processing (Kafka)                │
│                                                      │
│  ┌────────────┐ ┌────────────┐ ┌──────────────────┐ │
│  │ Feed       │ │ Notification│ │  Search Indexer  │ │
│  │ Fan-out    │ │ Service     │ │  (Elasticsearch) │ │
│  │ Workers    │ │             │ │                  │ │
│  └────────────┘ └────────────┘ └──────────────────┘ │
└──────────────────────────────────────────────────────┘
```

---

## 7. News Feed Design — Fan-out Strategies

### Fan-out on Write (Push Model)

```
When User A creates a post:
  1. Post saved to Post DB
  2. Fetch all followers of User A (say 1000 followers)
  3. For each follower, prepend post_id to their feed list in cache/DB
  4. When a follower opens their feed, it's pre-computed — just read it

  Timeline:  User A posts
             ├──> push to Follower 1's feed cache
             ├──> push to Follower 2's feed cache
             ├──> push to Follower 3's feed cache
             └──> ... (fan-out to all followers)

  Pros: Fast reads (feed is pre-built)
  Cons: Expensive for celebrities (10M+ followers = 10M writes)
        Wasted work if followers never read their feed
```

### Fan-out on Read (Pull Model)

```
When User B opens their feed:
  1. Fetch list of users B follows
  2. For each followed user, fetch their recent posts
  3. Merge, rank, and return top N posts

  Pros: No wasted writes
  Cons: Slow reads (must aggregate at read time)
```

### Hybrid Approach (Instagram's Model) — Recommended

```
┌──────────────────────────────────────────────────────────────┐
│                    HYBRID FAN-OUT                            │
│                                                              │
│  Regular users (< 10K followers):                            │
│    → Fan-out on WRITE                                        │
│    → Pre-compute feed for all followers                      │
│                                                              │
│  Celebrities (> 10K followers):                              │
│    → Fan-out on READ                                         │
│    → Celebrity posts fetched and merged at read time         │
│                                                              │
│  Feed Read Path:                                             │
│    1. Read pre-computed feed from cache (normal users' posts)│
│    2. Fetch recent posts from followed celebrities           │
│    3. Merge + rank + return                                  │
└──────────────────────────────────────────────────────────────┘
```

---

## 8. Data Flow

### Post Upload

```
1. Client uploads image to Post Service
2. Post Service:
   a. Stores metadata in Post DB (Cassandra)
   b. Sends image to Image Processing Service (async via queue)
   c. Returns post_id and acknowledgment to client
3. Image Processing:
   a. Generate thumbnails (150x150, 320x320, 640x640, 1080x1080)
   b. Apply filters if specified
   c. Store all versions in S3
   d. Invalidate CDN if needed
4. Fan-out Workers (triggered via Kafka):
   a. Fetch follower list for the poster
   b. For each follower (< 10K threshold): prepend post_id to their feed in Redis
   c. Send push notifications to active followers
5. Search Indexer: Update Elasticsearch with caption, hashtags, location
```

### Feed Read

```
1. Client requests GET /api/v1/feed?cursor=...
2. Feed Service:
   a. Fetch pre-computed feed list from Redis (post_ids)
   b. Fetch celebrity posts from followed celebrities (on-read fan-out)
   c. Merge both lists
   d. Rank by ML model (engagement prediction, recency, relevance)
   e. Hydrate post_ids with full post data (batch fetch from Post DB/cache)
   f. Return paginated response with next_cursor
```

---

## 9. Database Schema

### Post DB (Cassandra)

```sql
CREATE TABLE posts (
    post_id       TIMEUUID,
    user_id       BIGINT,
    caption       TEXT,
    media_urls    LIST<TEXT>,     -- multiple images/carousel
    media_type    TEXT,           -- 'image', 'video', 'carousel'
    location      TEXT,
    hashtags      SET<TEXT>,
    like_count    COUNTER,
    comment_count COUNTER,
    created_at    TIMESTAMP,
    PRIMARY KEY (user_id, post_id)
) WITH CLUSTERING ORDER BY (post_id DESC);

CREATE TABLE comments (
    post_id       TIMEUUID,
    comment_id    TIMEUUID,
    user_id       BIGINT,
    text          TEXT,
    created_at    TIMESTAMP,
    PRIMARY KEY (post_id, comment_id)
) WITH CLUSTERING ORDER BY (comment_id DESC);

CREATE TABLE likes (
    post_id       TIMEUUID,
    user_id       BIGINT,
    created_at    TIMESTAMP,
    PRIMARY KEY (post_id, user_id)
);
```

### User/Social Graph DB (MySQL)

```sql
CREATE TABLE users (
    id               BIGINT PRIMARY KEY AUTO_INCREMENT,
    username         VARCHAR(30) UNIQUE NOT NULL,
    email            VARCHAR(255) UNIQUE,
    phone            VARCHAR(20),
    bio              TEXT,
    profile_pic_url  TEXT,
    is_private       BOOLEAN DEFAULT FALSE,
    is_celebrity     BOOLEAN DEFAULT FALSE,  -- > 10K followers flag
    post_count       INT DEFAULT 0,
    follower_count   INT DEFAULT 0,
    following_count  INT DEFAULT 0,
    created_at       TIMESTAMP DEFAULT NOW()
);

CREATE TABLE follows (
    follower_id   BIGINT,
    followee_id   BIGINT,
    created_at    TIMESTAMP DEFAULT NOW(),
    PRIMARY KEY (follower_id, followee_id),
    INDEX idx_followee (followee_id, follower_id)
);
```

### Feed Cache (Redis)

```
# Pre-computed feed per user (sorted set)
feed:{user_id} → ZSET of (post_id, timestamp_score)
  Max 1000 entries per user
  ZREVRANGE for pagination

# Post cache (hash)
post:{post_id} → { user_id, caption, media_urls, like_count, ... }
TTL: 24 hours

# User cache
user:{user_id} → { username, profile_pic_url, is_celebrity }
```

---

## 10. Scaling Strategies

### Feed Generation

- Fan-out workers: Scale horizontally based on Kafka consumer lag
- Celebrity threshold: Dynamically adjust (10K → 50K) based on system load
- Feed cache: Redis Cluster, sharded by user_id

### Media

- S3 for storage (virtually unlimited)
- CDN (CloudFront/Akamai) for serving — handles 95%+ of read traffic
- Image processing workers: Auto-scale based on upload queue depth

### Database

- **Posts (Cassandra)**: Partition by user_id, scale by adding nodes
- **Users (MySQL)**: Read replicas, shard by user_id range
- **Social graph**: Shard by follower_id; cache hot follow lists in Redis

### Search

- Elasticsearch cluster for users, hashtags, locations, captions
- Separate indexing pipeline to avoid impacting write path

---

## 11. Bottlenecks & Trade-offs

| Concern | Mitigation |
|---|---|
| **Celebrity fan-out** | Hybrid model: fan-out on read for celebrities |
| **Feed staleness** | Pre-computed feeds refreshed on new posts; TTL-based invalidation |
| **Hot posts (viral content)** | Cache with short TTL; separate counter service (Redis INCR) |
| **Like/comment counts** | Eventually consistent counters in Redis; periodic sync to DB |
| **Image processing lag** | Async pipeline; show "processing" state; prioritize thumbnail generation |
| **Feed ranking cold start** | Chronological feed for new users; ML model for established users |
| **Explore page** | Pre-computed by batch ML jobs; refreshed periodically |

### Key Trade-offs

1. **Fan-out on write vs read**: Write = fast reads, expensive writes; Read = cheap writes, slow reads. Hybrid balances both.
2. **Consistency of counts**: Real-time counts are expensive; eventual consistency (lag of seconds) is acceptable for social metrics.
3. **Chronological vs ranked feed**: Chronological is simple; ranked increases engagement but adds complexity and latency.
4. **Store feed in Redis vs Cassandra**: Redis = faster but memory-limited; Cassandra = cheaper storage but slower. Use Redis for active users, Cassandra for cold storage.

---

## 12. Monitoring & Observability

### Key Metrics

```
- Feed generation latency (p50, p95, p99)
- Fan-out worker throughput and lag
- Photo upload success rate and processing time
- CDN cache hit ratio (target: > 95%)
- Post/like/comment write throughput
- Feed cache hit ratio
- API latency by endpoint
```

### Health Checks

```
- Feed Service: can read from Redis and generate a feed
- Post Service: can write to Cassandra and enqueue to Kafka
- Image Processing: queue depth and processing rate
- CDN: origin hit ratio (high = CDN miss problem)
```

### Alerting

- Feed latency p99 > 500ms
- Fan-out consumer lag > 1M events
- Image processing queue depth > 100K
- CDN origin hit ratio > 10%
- Cassandra compaction pending > threshold
- Redis memory usage > 80%

---
