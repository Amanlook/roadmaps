# High-Level Design: Twitter (X)

## 1. Problem Statement

Design a social media platform like Twitter/X that allows users to post short messages (tweets), follow other users, view personalized timelines, search for content, and discover trending topics — all at massive scale with hundreds of millions of daily active users.

---

## 2. Functional Requirements

- Users can post tweets (up to 280 characters) with optional media attachments (images, videos)
- Users can follow/unfollow other users
- Users can view their home timeline (aggregated tweets from followed users)
- Users can view any user's profile timeline
- Users can like, retweet, and reply to tweets
- Search tweets by keyword, hashtag, or user
- Display trending topics (hashtags, keywords)
- Users can send direct messages (out of scope for this design)

## 3. Non-Functional Requirements

- **High Availability**: 99.99% uptime — timeline must always load
- **Low Latency**: Home timeline load < 200ms (p99)
- **Eventual Consistency**: Timeline may lag a few seconds behind real-time — acceptable
- **Read-Heavy**: Read:Write ratio ~ 1000:1 (users read far more than they tweet)
- **Scalability**: Support celebrity users with 50M+ followers without performance degradation
- **Partition Tolerance**: System must handle network partitions gracefully

---

## 4. Capacity Estimation

### Traffic

```
Total users:          500 million
Daily active users:   200 million (DAU)
Tweets per day:       400 million

Write QPS:  400M / 86,400 ≈ 4,600 tweets/sec
Peak write: 4,600 * 3 ≈ 14,000 tweets/sec

Timeline reads/day:   200M users * 5 reads/day = 1 billion reads/day
Read QPS:  1B / 86,400 ≈ 11,600 reads/sec
Peak read: 11,600 * 3 ≈ 35,000 reads/sec
```

### Storage

```
Tweet record:
  - tweet_id (8 bytes) + user_id (8 bytes) + text (280 bytes)
  - created_at (8 bytes) + metadata (100 bytes)
  ≈ 400 bytes per tweet (text only)

Daily tweet storage: 400M * 400 bytes = 160 GB/day
Yearly:  160 GB * 365 = 58.4 TB/year (text only)

Media (assume 20% of tweets have media):
  - 80M tweets/day * 500 KB avg media = 40 TB/day
  - Yearly: 40 TB * 365 = 14.6 PB/year (stored on object storage)
```

### Fan-out Storage (Timeline Cache)

```
Average user follows: 200 users
Home timeline cache:  800 tweets per user (latest)

Timeline entry: tweet_id (8 bytes) = 8 bytes
Per user cache: 800 * 8 = 6.4 KB
Total timeline cache: 200M DAU * 6.4 KB = 1.28 TB (Redis)
```

### Bandwidth

```
Read bandwidth:  11,600 req/s * 5 KB avg response = 58 MB/s
Write bandwidth: 4,600 req/s * 400 bytes = 1.84 MB/s
Media egress:    ~2,000 media reads/s * 500 KB = 1 GB/s (served via CDN)
```

---

## 5. API Design

### REST APIs

```
POST /api/v1/tweets
  Headers: Authorization: Bearer <token>
  Body: {
    "text": "Hello world! #firsttweet",
    "media_ids": ["mid_123", "mid_456"],    // optional, pre-uploaded
    "reply_to_tweet_id": "tw_789"           // optional
  }
  Response 201: {
    "tweet_id": "tw_1234567890",
    "text": "Hello world! #firsttweet",
    "user_id": "usr_42",
    "created_at": "2026-05-04T10:00:00Z",
    "media": [{"url": "https://cdn.twt.com/img/abc.jpg"}]
  }

GET /api/v1/timeline/home?cursor=<cursor>&limit=20
  Headers: Authorization: Bearer <token>
  Response 200: {
    "tweets": [...],
    "next_cursor": "cursor_abc123",
    "has_more": true
  }

GET /api/v1/users/{user_id}/tweets?cursor=<cursor>&limit=20
  Response 200: { "tweets": [...], "next_cursor": "..." }

POST /api/v1/users/{user_id}/follow
  Response 200: { "status": "following" }

DELETE /api/v1/users/{user_id}/follow
  Response 200: { "status": "unfollowed" }

POST /api/v1/tweets/{tweet_id}/like
  Response 200: { "liked": true }

GET /api/v1/search?q=hello+world&type=tweets&cursor=<cursor>
  Response 200: { "results": [...], "next_cursor": "..." }

GET /api/v1/trends?region=US
  Response 200: {
    "trends": [
      {"topic": "#AI", "tweet_count": 1250000},
      {"topic": "OpenAI", "tweet_count": 980000}
    ]
  }

POST /api/v1/media/upload
  Headers: Content-Type: multipart/form-data
  Body: <binary image/video>
  Response 201: { "media_id": "mid_123", "url": "..." }
```

---

## 6. System Architecture

```
                              ┌──────────────────┐
                              │    DNS / CDN      │
                              │  (Media serving)  │
                              └────────┬─────────┘
                                       │
                                       ▼
                              ┌──────────────────┐
                              │  Load Balancer    │
                              │  (L7 / Nginx)     │
                              └────────┬─────────┘
                                       │
              ┌────────────────────────┼────────────────────────┐
              ▼                        ▼                        ▼
   ┌───────────────────┐   ┌───────────────────┐   ┌───────────────────┐
   │  Tweet Service    │   │  Timeline Service │   │  Search Service   │
   │                   │   │                   │   │                   │
   │  - Post tweet     │   │  - Home timeline  │   │  - Full-text      │
   │  - Delete tweet   │   │  - User timeline  │   │    search         │
   │  - Like/retweet   │   │  - Fan-out logic  │   │  - Inverted index │
   └────────┬──────────┘   └────────┬──────────┘   └────────┬──────────┘
            │                       │                        │
            ▼                       ▼                        ▼
   ┌──────────────────────────────────────────────────────────────────┐
   │                        Message Queue (Kafka)                     │
   │                                                                  │
   │  Topics: tweet-events, follow-events, timeline-fanout, search   │
   └──────┬──────────────┬──────────────┬────────────────┬───────────┘
          │              │              │                │
          ▼              ▼              ▼                ▼
   ┌────────────┐ ┌─────────────┐ ┌──────────────┐ ┌──────────────┐
   │  Fan-out   │ │  Trending   │ │  Search      │ │  Notification│
   │  Service   │ │  Service    │ │  Indexer     │ │  Service     │
   │            │ │             │ │              │ │              │
   │ Write to   │ │ Count-min   │ │ Update       │ │ Push notifs  │
   │ timeline   │ │ sketch +    │ │ inverted     │ │ for mentions │
   │ caches     │ │ sliding     │ │ index (ES)   │ │ & likes      │
   │            │ │ window      │ │              │ │              │
   └──────┬─────┘ └──────┬──────┘ └──────┬───────┘ └──────────────┘
          │              │               │
          ▼              ▼               ▼
   ┌──────────────────────────────────────────────────────────────────┐
   │                        Data Layer                                │
   │                                                                  │
   │  ┌────────────────┐  ┌──────────────┐  ┌──────────────────────┐ │
   │  │  Redis Cluster  │  │  Cassandra   │  │  MySQL (User Graph)  │ │
   │  │  (Timeline      │  │  (Tweets)    │  │                      │ │
   │  │   Cache)        │  │              │  │  - users table       │ │
   │  │                 │  │  - tweet_id  │  │  - followers table   │ │
   │  │  Per-user list  │  │  - user_id   │  │  - following table   │ │
   │  │  of tweet_ids   │  │  - text      │  │                      │ │
   │  │  (sorted set)   │  │  - media     │  │  Read replicas x 3   │ │
   │  │                 │  │  - metadata  │  │                      │ │
   │  │  ~1.28 TB       │  │              │  └──────────────────────┘ │
   │  └────────────────┘  └──────────────┘                           │
   │                                                                  │
   │  ┌────────────────────────┐  ┌────────────────────────────────┐ │
   │  │  Elasticsearch         │  │  Object Storage (S3)           │ │
   │  │  (Search Index)        │  │  (Media: images, videos)       │ │
   │  │  - Inverted index      │  │  - CDN origin                  │ │
   │  │  - Tweet text + meta   │  │  - 14.6 PB/year               │ │
   │  └────────────────────────┘  └────────────────────────────────┘ │
   └──────────────────────────────────────────────────────────────────┘
```

---

## 7. Fan-out Strategy (Hybrid Approach)

### The Problem

When User A posts a tweet, all of User A's followers need to see it in their timelines. If User A has 50M followers, writing to 50M timeline caches is extremely expensive.

### Solution: Hybrid Fan-out

```
                    User posts a tweet
                           │
                           ▼
                  ┌────────────────┐
                  │  Is user a     │
                  │  celebrity?    │
                  │  (>10K followers)
                  └───┬────────┬───┘
                      │        │
                  No  │        │  Yes
                      ▼        ▼
            ┌──────────────┐  ┌──────────────────────┐
            │  FAN-OUT ON  │  │  FAN-OUT ON READ     │
            │  WRITE       │  │                      │
            │              │  │  Tweet stored in     │
            │  Push tweet  │  │  celebrity's tweet   │
            │  ID to all   │  │  list only.          │
            │  follower    │  │                      │
            │  timelines   │  │  At read time,       │
            │  in Redis    │  │  merge celebrity     │
            │              │  │  tweets with cached  │
            │  Fast read,  │  │  timeline.           │
            │  slow write  │  │                      │
            │              │  │  Slow read (merge),  │
            │              │  │  fast write           │
            └──────────────┘  └──────────────────────┘
```

### Fan-out on Write (Regular Users)

```
1. User A (500 followers) posts tweet T1
2. Fan-out service reads User A's follower list
3. For each follower, LPUSH tweet_id to their Redis timeline list
4. Total writes: 500 Redis operations (fast, batched)
5. Follower opens app → read from Redis → instant timeline
```

### Fan-out on Read (Celebrities)

```
1. Celebrity C (50M followers) posts tweet T2
2. Tweet stored ONLY in celebrity's tweet list — no fan-out
3. When follower F opens timeline:
   a. Fetch cached timeline from Redis (fan-out on write tweets)
   b. Fetch latest tweets from all celebrities F follows
   c. Merge and sort by timestamp
   d. Return top N tweets
4. Celebrity list per user is small (~50 celebrities) → merge is fast
```

### Threshold

- Users with < 10,000 followers → fan-out on write
- Users with >= 10,000 followers → fan-out on read
- Threshold is tunable based on system capacity

---

## 8. Data Flow

### Write Path (Post Tweet)

```
1. Client sends POST /api/v1/tweets with text + optional media_ids
2. Tweet Service validates (280 char limit, media exists)
3. Generate tweet_id (Snowflake ID)
4. Write tweet to Cassandra (tweets table, partitioned by user_id)
5. Publish event to Kafka (tweet-events topic)
6. Fan-out Service consumes event:
   a. Fetch follower list from MySQL/Redis
   b. If regular user → push tweet_id to each follower's Redis timeline
   c. If celebrity → skip fan-out (store only in celebrity tweet list)
7. Search Indexer consumes event → update Elasticsearch inverted index
8. Trending Service consumes event → update count-min sketch for hashtags
9. Return tweet object to client
```

### Read Path (Home Timeline)

```
1. Client sends GET /api/v1/timeline/home?cursor=X&limit=20
2. Timeline Service fetches tweet_ids from user's Redis timeline list
3. Fetch celebrity tweets the user follows (fan-out on read)
4. Merge and sort all tweet_ids by timestamp
5. Multi-get tweet objects from Cassandra using tweet_ids
6. Hydrate with user info (author name, avatar) from cache/MySQL
7. Return paginated response with cursor
```

---

## 9. Database Schema

### Cassandra — Tweets

```sql
-- Tweets table (partitioned by user_id for user timeline queries)
CREATE TABLE tweets (
    user_id     BIGINT,
    tweet_id    BIGINT,          -- Snowflake ID (time-sortable)
    text        TEXT,
    media_urls  LIST<TEXT>,
    reply_to    BIGINT,          -- NULL if not a reply
    retweet_of  BIGINT,          -- NULL if not a retweet
    like_count  COUNTER,
    retweet_count COUNTER,
    created_at  TIMESTAMP,
    PRIMARY KEY (user_id, tweet_id)
) WITH CLUSTERING ORDER BY (tweet_id DESC);

-- Tweets by ID (for multi-get by tweet_id)
CREATE TABLE tweets_by_id (
    tweet_id    BIGINT PRIMARY KEY,
    user_id     BIGINT,
    text        TEXT,
    media_urls  LIST<TEXT>,
    reply_to    BIGINT,
    retweet_of  BIGINT,
    like_count  BIGINT,
    retweet_count BIGINT,
    created_at  TIMESTAMP
);

-- Likes table
CREATE TABLE tweet_likes (
    tweet_id    BIGINT,
    user_id     BIGINT,
    created_at  TIMESTAMP,
    PRIMARY KEY (tweet_id, user_id)
);
```

### MySQL — User Graph

```sql
CREATE TABLE users (
    user_id       BIGINT PRIMARY KEY AUTO_INCREMENT,
    username      VARCHAR(50) UNIQUE NOT NULL,
    display_name  VARCHAR(100),
    bio           VARCHAR(280),
    avatar_url    VARCHAR(500),
    follower_count  INT DEFAULT 0,
    following_count INT DEFAULT 0,
    is_celebrity  BOOLEAN DEFAULT FALSE,    -- follower_count > 10K
    created_at    TIMESTAMP DEFAULT NOW()
);

CREATE TABLE follows (
    follower_id   BIGINT NOT NULL,
    followee_id   BIGINT NOT NULL,
    created_at    TIMESTAMP DEFAULT NOW(),
    PRIMARY KEY (follower_id, followee_id),
    INDEX idx_followee (followee_id, follower_id)
);
-- follower_id follows followee_id
-- Index on followee_id to quickly get "who follows user X" (for fan-out)
```

### Redis — Timeline Cache

```
Key:   timeline:{user_id}
Type:  Sorted Set (score = tweet_id which is time-sortable)
Value: tweet_id

Key:   celebrity_tweets:{user_id}
Type:  Sorted Set
Value: tweet_id (latest 800 tweets from this celebrity)

Key:   user:{user_id}:following_celebrities
Type:  Set
Value: set of celebrity user_ids this user follows
```

---

## 10. Trending Topics

### Count-Min Sketch + Sliding Window

```
Incoming tweet → extract hashtags/keywords
                        │
                        ▼
           ┌───────────────────────┐
           │  Count-Min Sketch     │
           │  (Probabilistic       │
           │   frequency counter)  │
           │                       │
           │  - Multiple hash      │
           │    functions           │
           │  - Fixed memory       │
           │    (~10 MB)            │
           │  - Slight overcount   │
           │    (never undercount) │
           └───────────┬───────────┘
                       │
                       ▼
           ┌───────────────────────┐
           │  Sliding Window       │
           │  (5-min buckets,      │
           │   last 1 hour)        │
           │                       │
           │  Decay old buckets,   │
           │  rank by velocity     │
           │  (rate of increase)   │
           └───────────┬───────────┘
                       │
                       ▼
              Top-K Min-Heap
              (Top 50 trending)
```

- Each region/country maintains its own count-min sketch
- Global trends = merge top-K from all regions
- Refresh interval: every 60 seconds

---

## 11. Search (Inverted Index)

```
Tweet: "I love #AI and machine learning"

Inverted Index (Elasticsearch):
  "love"     → [tw_123, tw_456, tw_999, ...]
  "ai"       → [tw_123, tw_300, tw_801, ...]
  "machine"  → [tw_123, tw_550, ...]
  "learning" → [tw_123, tw_550, ...]

Search query: "AI machine learning"
  → Intersection of posting lists for "ai", "machine", "learning"
  → Rank by relevance (BM25) + recency + engagement
```

- Elasticsearch cluster: sharded by time range (recent tweets get more shards)
- Index only last 7 days for real-time search; older tweets in cold index
- Typeahead suggestions powered by prefix trie on popular queries

---

## 12. Scaling Strategies

### Application Layer
- Stateless services behind load balancers — horizontal scaling
- Separate services for tweet, timeline, search, trending (microservices)
- Auto-scale based on CPU and queue depth

### Fan-out Service
- Scale fan-out workers independently based on Kafka consumer lag
- Batch Redis writes (pipeline) for efficiency
- Backpressure: if Redis is slow, slow down Kafka consumption

### Database Layer
- **Cassandra**: Add nodes to scale linearly; partition by user_id
- **MySQL**: Shard follows table by follower_id; read replicas for user lookups
- **Redis**: Redis Cluster with consistent hashing; ~1.3 TB across 20+ nodes

### Search
- Elasticsearch: shard by time range, add nodes for throughput
- Separate hot (last 7 days) and cold (older) indices

### Media
- All media served via CDN (CloudFront / Akamai)
- Transcode videos asynchronously (multiple resolutions)
- Object storage (S3) as origin — virtually unlimited capacity

---

## 13. Bottlenecks & Trade-offs

| Concern | Mitigation |
|---|---|
| **Celebrity fan-out** | Hybrid fan-out: fan-out on read for celebrities (>10K followers) |
| **Timeline staleness** | Eventual consistency acceptable; cache refresh on pull |
| **Hot partition in Cassandra** | Celebrity tweets concentrated on one partition — use tweet_id as partition key for tweets_by_id table |
| **Redis memory** | Store only tweet_ids (not full tweets); cap timeline at 800 entries per user |
| **Thundering herd on trending tweets** | Cache popular tweets aggressively; request coalescing |
| **Search index lag** | Async indexing via Kafka; 1-5 second delay acceptable |
| **Kafka consumer lag** | Monitor lag; auto-scale consumers; dead-letter queue for failures |
| **Data loss on Redis failure** | Redis is a cache — rebuild from Cassandra; use Redis persistence (AOF) as safety net |

### Key Trade-offs

1. **Fan-out on write vs read**: Write-heavy fan-out gives instant reads but expensive for celebrities. Hybrid approach balances both.
2. **Consistency vs availability**: Timeline uses eventual consistency (AP in CAP). User sees their own tweet immediately (read-your-writes consistency via cache).
3. **Storage vs compute for trends**: Count-min sketch trades accuracy for constant memory. Acceptable for trending topics (approximate counts are fine).
4. **Denormalization**: tweets_by_id duplicates data from tweets table — necessary for efficient multi-get by tweet_id.

---

## 14. Monitoring & Observability

### Key Metrics

```
- Timeline latency (p50, p95, p99) — target < 200ms
- Tweet publish latency (p99) — target < 500ms
- Fan-out completion time (time from tweet to all timelines updated)
- Kafka consumer lag per topic per consumer group
- Redis memory utilization and hit ratio (target > 98%)
- Cassandra read/write latencies per table
- Search query latency (p99)
- Trending topics refresh latency
- Tweet volume per second (detect spikes / bot attacks)
```

### Health Checks

```
- All service /health endpoints
- Redis PING latency
- Cassandra node status (nodetool)
- Elasticsearch cluster health (green/yellow/red)
- Kafka broker and partition status
- MySQL replication lag
```

### Alerting

- Fan-out consumer lag exceeds 100K messages
- Timeline p99 latency exceeds 500ms
- Redis memory utilization > 85%
- Cassandra read latency p99 > 50ms
- Elasticsearch cluster health is RED
- Tweet volume spike > 3x normal (potential bot attack)
- Error rate on any service exceeds 1%

---
