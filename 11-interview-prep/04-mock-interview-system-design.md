# Mock System Design Interviews

Two complete walkthroughs showing how a strong candidate navigates system design interviews.

---

## Mock Interview 1: Design a URL Shortener

**Interviewer:** "Design a URL shortening service like TinyURL or bit.ly."

### Requirements (3 minutes)

**Candidate:** "Before I start designing, let me clarify the requirements.

For functional requirements:
1. Given a long URL, generate a short URL
2. Given a short URL, redirect to the original long URL
3. Users can optionally set a custom short alias
4. Links should expire after a configurable time (default: never)

Should I also design analytics — like click counts, referrer tracking?"

**Interviewer:** "Let's include basic click counts."

**Candidate:** "Got it. For non-functional requirements, I'll assume:
- The system is read-heavy — people create links once but click them many times
- Redirection should be fast — under 100ms p99
- Short URLs should be as short as possible
- High availability — a broken redirect means lost traffic
- Eventual consistency is acceptable for analytics

Does this sound right?"

**Interviewer:** "Yes, go ahead."

### Estimation (3 minutes)

**Candidate:** "Let me do some quick math.

**Scale assumptions:**
- 100M new URLs created per month
- Read-to-write ratio: 100:1 (each URL clicked ~100 times on average)

**Write QPS:**
- 100M / (30 days * 86400 sec) ≈ 100M / 2.5M ≈ 40 writes/sec
- Peak: ~200 writes/sec

**Read QPS:**
- 40 * 100 = 4,000 reads/sec
- Peak: ~20,000 reads/sec

This is well within a single machine's capability for reads, but we'll need multiple servers for availability.

**Storage:**
- Each record: short_url (7 bytes) + long_url (avg 200 bytes) + metadata (100 bytes) ≈ 300 bytes
- Monthly: 100M * 300 bytes = 30 GB/month
- 5 years: 30 * 60 = 1.8 TB

Manageable on a single database. Multiple replicas for availability and read performance."

### API Design (2 minutes)

**Candidate:**
```
POST /api/v1/shorten
  Headers: Authorization: Bearer <token>
  Body: {
    "long_url": "https://example.com/very/long/path",
    "custom_alias": "my-link",     // optional
    "expiration": "2025-12-31"     // optional
  }
  Response: {
    "short_url": "https://short.ly/abc1234",
    "created_at": "2024-01-15T10:30:00Z",
    "expires_at": "2025-12-31T00:00:00Z"
  }

GET /{short_code}
  Response: 301 Redirect to long_url
  (301 for permanent, 302 if we want analytics accuracy)

GET /api/v1/stats/{short_code}
  Response: {
    "clicks": 15432,
    "created_at": "...",
    "last_clicked": "..."
  }
```

**Candidate:** "One thing to note — I'd use 301 (permanent redirect) for performance since browsers cache it, but 302 (temporary redirect) if we want every click to hit our server for analytics. I'll use 302 since we're tracking clicks."

### High-Level Design (5 minutes)

**Candidate:** "Here's the architecture:

```
                        ┌─────────┐
     Users ──────────>  │  CDN /  │
                        │  LB     │
                        └────┬────┘
                             │
                    ┌────────┴────────┐
                    │                 │
              ┌─────┴─────┐    ┌─────┴─────┐
              │  App      │    │  App      │
              │  Server 1 │    │  Server 2 │
              └─────┬─────┘    └─────┬─────┘
                    │                 │
              ┌─────┴─────────────────┘
              │
        ┌─────┴─────┐        ┌──────────┐
        │  Redis     │        │ Analytics│
        │  Cache     │        │ Queue    │
        └─────┬─────┘        └────┬─────┘
              │                    │
        ┌─────┴─────┐        ┌────┴─────┐
        │  MySQL     │        │ Analytics│
        │  (Primary) │        │ DB       │
        │  + Replica │        └──────────┘
        └───────────┘
```

**Read path (redirect):**
1. User hits `short.ly/abc1234`
2. Load balancer routes to an app server
3. App server checks Redis cache for the short code
4. Cache hit: return redirect. Cache miss: query MySQL, populate cache, return redirect.
5. Async: publish click event to analytics queue

**Write path (create):**
1. App server receives the long URL
2. Generate short code (I'll explain the strategy next)
3. Write to MySQL
4. Populate Redis cache
5. Return short URL to user"

### Deep Dive: Short Code Generation (5 minutes)

**Interviewer:** "Tell me more about how you generate the short codes."

**Candidate:** "This is the most interesting design decision. There are several approaches:

**Option 1: Hash the long URL (MD5/SHA256) and take first 7 characters.**
- Pro: Same URL always gets the same short code (deduplication)
- Con: Hash collisions. MD5's first 7 chars in base62 give 62^7 ≈ 3.5 trillion possibilities, so collisions are rare but need handling.
- Con: Custom aliases don't fit this model cleanly.

**Option 2: Auto-increment ID converted to base62.**
- Pro: No collisions, simple, short codes grow gradually
- Con: Sequential IDs are predictable (security concern)
- Con: Single point of contention for ID generation in distributed system

**Option 3: Pre-generate random keys in a separate key generation service (KGS).**
- Pro: No collisions, no coordination needed at request time
- Con: Additional service to maintain

I'll go with **Option 2 with a twist**: use a distributed ID generator. I'll use a counter-based approach where each app server gets a range of IDs (e.g., server 1 gets 1-10000, server 2 gets 10001-20000). This avoids coordination on every request. Then convert to base62.

**Base62 encoding:**
Characters: [a-z, A-Z, 0-9] = 62 characters.
- 6 characters: 62^6 = 56.8 billion combinations
- 7 characters: 62^7 = 3.5 trillion combinations

With 100M URLs/month, 7 characters lasts us thousands of years. I'll use 7.

```
ID = 125      -> base62 -> 'cb'  -> padded -> '00000cb'
ID = 1000000  -> base62 -> '4c92'
```

For the range allocation, I'd use a ZooKeeper or a simple counter table in the database:
```sql
UPDATE id_ranges SET current = current + 10000
  WHERE server_id = 'server-1'
  RETURNING current - 10000 AS range_start, current AS range_end;
```
Each server exhausts its range, then fetches a new one."

### Deep Dive: Caching and Database (5 minutes)

**Candidate:** "For the cache layer, since reads dominate at 100:1 ratio, caching is critical.

**Cache strategy:**
- Cache-aside pattern: check cache first, on miss read from DB and populate cache
- TTL: 24 hours for all entries (even non-expiring URLs change rarely)
- Eviction: LRU — cold URLs get evicted, hot URLs stay
- Cache size estimate: if 20% of URLs get 80% of traffic (Pareto), I need to cache ~20% of URLs. 20% of 1.8TB ≈ 360 GB. That's a Redis cluster of 4-5 nodes.

**Database schema:**
```sql
CREATE TABLE urls (
    id          BIGINT PRIMARY KEY AUTO_INCREMENT,
    short_code  VARCHAR(7) UNIQUE NOT NULL,
    long_url    VARCHAR(2048) NOT NULL,
    user_id     BIGINT,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at  TIMESTAMP NULL,
    INDEX idx_short_code (short_code),
    INDEX idx_expires (expires_at)
);
```

I'm using MySQL because:
- The data is relational and structured
- We need strong consistency for the URL mapping (don't want wrong redirects)
- The scale (40 QPS writes, 4K QPS reads) is well within MySQL's capability
- Read replicas handle the read load easily

For cleanup of expired URLs, a background cron job runs every hour:
```sql
DELETE FROM urls WHERE expires_at < NOW() LIMIT 10000;
```
Batched deletes to avoid locking."

### Deep Dive: Analytics (3 minutes)

**Candidate:** "For click analytics, I don't want to make the redirect slower. So the click tracking is fully async.

1. On each redirect, the app server publishes an event to Kafka: `{short_code, timestamp, ip, user_agent, referrer}`
2. A consumer reads from Kafka and writes to an analytics store
3. For real-time counts, I increment a counter in Redis: `INCR clicks:abc1234`
4. For historical analytics, the Kafka consumer writes to a time-series database or aggregates into hourly/daily buckets in a separate MySQL table

This keeps the critical redirect path fast (no synchronous analytics write) while still capturing all the data."

### Wrap Up (2 minutes)

**Candidate:** "To summarize the key decisions:
- Base62 encoded auto-increment IDs with range-based distribution
- MySQL for storage with read replicas
- Redis cache for hot URLs (cache-aside, LRU eviction)
- Async analytics via Kafka
- 302 redirects to enable click tracking

**Bottlenecks and scaling:**
- At 10x scale (2,000 writes/sec, 200K reads/sec): add more app servers behind the LB, expand Redis cluster, add more MySQL read replicas
- At 100x scale: shard MySQL by short_code hash, consider moving to a distributed KV store
- Monitoring: track redirect latency p50/p99, cache hit rate (target >95%), DB connection pool utilization"

---

## Mock Interview 2: Design WhatsApp

**Interviewer:** "Design a messaging system like WhatsApp."

### Requirements (4 minutes)

**Candidate:** "WhatsApp is a large system. Let me scope this down. I'll focus on:

**Core functional requirements:**
1. One-on-one messaging (text)
2. Group messaging (up to 256 members, like WhatsApp)
3. Online/offline status (presence)
4. Message delivery receipts (sent, delivered, read)
5. Message history / persistence

**What I'll explicitly exclude** (unless you want me to cover it):
- End-to-end encryption (important but orthogonal to architecture)
- Voice/video calls
- Media messages (images, videos)
- Stories/Status feature

**Non-functional requirements:**
- Low latency: messages delivered within 100ms when both users are online
- High availability: messaging should never go down
- Ordering: messages within a conversation should be ordered
- Consistency: no lost messages; at-least-once delivery
- Scale: design for 500M DAU (WhatsApp scale)

Does this scope work?"

**Interviewer:** "Yes, but let's include media messages at a high level."

### Estimation (3 minutes)

**Candidate:**
```
DAU: 500M
Messages per user per day: 40
Total messages/day: 500M * 40 = 20B
Write QPS: 20B / 86400 ≈ 230K messages/sec
Peak QPS: ~500K messages/sec

Message size:
  - Text: avg 100 bytes + metadata 100 bytes = 200 bytes
  - Media: stored in blob storage, message just has a URL reference (~300 bytes)

Daily storage (text messages):
  20B * 200 bytes = 4 TB/day
  5-year storage: 4 * 365 * 5 = 7.3 PB

Connections:
  500M DAU with persistent WebSocket connections
  Each server handles ~50K connections
  Minimum servers for connections: 500M / 50K = 10,000 servers
```

**Candidate:** "This is a massive system. The key challenge is routing messages to the right connection server in real-time. Let me design the architecture."

### High-Level Design (6 minutes)

**Candidate:**
```
                    ┌──────────────────────────────────┐
                    │         Load Balancer             │
                    │     (WebSocket-aware, sticky)     │
                    └──────────────┬───────────────────┘
                                   │
           ┌───────────────────────┼───────────────────────┐
           │                       │                       │
    ┌──────┴──────┐        ┌──────┴──────┐        ┌──────┴──────┐
    │  Chat       │        │  Chat       │        │  Chat       │
    │  Server 1   │        │  Server 2   │        │  Server N   │
    │  (WS conns) │        │  (WS conns) │        │  (WS conns) │
    └──────┬──────┘        └──────┬──────┘        └──────┬──────┘
           │                       │                       │
           └───────────────────────┼───────────────────────┘
                                   │
                    ┌──────────────┴───────────────┐
                    │       Message Router          │
                    │  (knows which server has      │
                    │   which user's connection)    │
                    └──────────────┬───────────────┘
                                   │
                 ┌─────────────────┼─────────────────┐
                 │                 │                 │
          ┌──────┴──────┐  ┌──────┴──────┐  ┌──────┴──────┐
          │   Kafka     │  │  Session    │  │  Message    │
          │   (message  │  │  Store     │  │  Store     │
          │    queue)   │  │  (Redis)   │  │  (Cassandra)│
          └─────────────┘  └────────────┘  └─────────────┘
```

**Core components:**

**1. Chat Servers:** Hold WebSocket connections. Each user has one persistent connection to one chat server. These are stateful — a user's connection lives on a specific server.

**2. Session Store (Redis):** Maps `user_id -> chat_server_id`. When a user connects, we register them. When they disconnect, we remove them. This is how we know where to route messages.

**3. Message Router:** Receives a message from the sender's chat server, looks up the recipient's chat server in the session store, and forwards the message.

**4. Message Store (Cassandra):** Persists all messages. Cassandra because we need high write throughput and the access pattern is partition-key based (query by conversation_id, ordered by timestamp).

**5. Kafka:** Decouples message ingestion from processing. Handles spikes and ensures no messages are lost.

**Message flow for one-on-one:**
1. User A sends message via WebSocket to Chat Server 1
2. Chat Server 1 publishes message to Kafka
3. Message Router consumes from Kafka
4. Router queries Redis: where is User B? -> Chat Server 3
5. Router forwards message to Chat Server 3
6. Chat Server 3 pushes message to User B via WebSocket
7. Simultaneously, message is written to Cassandra

**If User B is offline:**
- Redis lookup returns no entry
- Message is stored in Cassandra
- When User B comes online, their chat server queries Cassandra for undelivered messages and pushes them"

### Deep Dive: Message Storage (5 minutes)

**Interviewer:** "Tell me more about the data model and how you store messages."

**Candidate:** "I'm using Cassandra for message storage. Here's why:
- Write-heavy workload (230K writes/sec): Cassandra excels at writes
- Access pattern is partition-key friendly: all queries are 'get messages for conversation X'
- Horizontal scaling: add nodes to handle more data
- No complex joins needed
- Tunable consistency: I'll use quorum writes for durability, quorum reads for consistency

**Schema:**
```
CREATE TABLE messages (
    conversation_id UUID,
    message_id      TIMEUUID,
    sender_id       BIGINT,
    content         TEXT,
    content_type    TEXT,      -- 'text', 'image', 'video'
    media_url       TEXT,      -- S3 URL for media
    status          TEXT,      -- 'sent', 'delivered', 'read'
    created_at      TIMESTAMP,
    PRIMARY KEY (conversation_id, message_id)
) WITH CLUSTERING ORDER BY (message_id DESC);
```

Using `TIMEUUID` for `message_id` gives us time-ordered messages within a partition automatically.

**conversation_id** is the partition key. For one-on-one chats, I generate it deterministically: `hash(min(user_a, user_b) + max(user_a, user_b))`. This ensures both users map to the same partition.

**Pagination:** To load message history, I query:
```
SELECT * FROM messages
WHERE conversation_id = ?
AND message_id < ?    -- cursor from previous page
LIMIT 50;
```

**Hot partition concern:** A viral group chat could create a hot partition. For groups with very high message volume, I'd sub-partition by time bucket: `partition_key = (conversation_id, date_bucket)`.

**Media messages:** The actual file goes to S3. The message record just stores the S3 URL. The upload flow:
1. Client requests a pre-signed S3 upload URL from the API server
2. Client uploads directly to S3
3. Client sends the message with the S3 URL reference
4. Recipient's client downloads the media from S3 (via CDN)"

### Deep Dive: Group Messaging (5 minutes)

**Interviewer:** "How does group messaging work?"

**Candidate:** "Group messaging is essentially a fan-out problem. When User A sends a message to a group of 100 members, that message needs to reach 99 other users.

**Fan-out on write approach (what I'll use for groups ≤ 256):**
1. User A sends message to their chat server
2. Chat server writes the message once to Cassandra (under the group's conversation_id)
3. Message Router looks up all group members from a Group Service
4. For each online member: look up their chat server in Redis, forward the message
5. For offline members: the message is already in Cassandra; they'll get it when they connect

**Why fan-out on write for groups:**
- WhatsApp groups are capped at 256 members — bounded fan-out
- Low latency delivery: each member gets the message pushed immediately
- Simple consistency: one write to Cassandra, then distribute

**Group membership storage (Redis + MySQL):**
```
Redis: group:{group_id}:members -> Set of user_ids  (for fast lookups)
MySQL: groups table + group_members table (source of truth)
```

**Optimization: batch the fan-out.**
Instead of 256 individual lookups in Redis, batch the member list and group members by their chat server:
```
Members on Chat Server 1: [user_5, user_12, user_89]
Members on Chat Server 2: [user_3, user_45]
...
```
Send one batch message per chat server rather than one per user."

### Deep Dive: Presence and Delivery Receipts (3 minutes)

**Candidate:** "Two more important features:

**Presence (online/offline/last seen):**
- When a user connects via WebSocket, set `presence:{user_id} = online` in Redis with a TTL of 30 seconds
- Client sends a heartbeat every 15 seconds, which resets the TTL
- If the heartbeat stops (user closes app), the key expires and they're 'offline'
- Last seen timestamp is written on disconnect
- Presence is read from Redis: `GET presence:{user_id}`
- For efficiency, I don't push presence updates to all contacts proactively. Instead, the client fetches presence for visible contacts on the chat list screen. This avoids thundering herd when a popular user comes online.

**Delivery receipts (sent → delivered → read):**
These are just special messages flowing in the reverse direction.

1. **Sent:** When the server persists the message to Cassandra, it sends an ack back to the sender: `{message_id, status: 'sent'}` (single checkmark)
2. **Delivered:** When the recipient's device receives the message, it sends an ack to the server, which forwards it to the sender: `{message_id, status: 'delivered'}` (double checkmark)
3. **Read:** When the recipient opens the chat, the client sends a read receipt for the last message_id, which covers all previous messages (gray to blue checkmark)

The message status is updated in Cassandra. For groups, delivery/read receipts are aggregated — you don't send 256 individual receipts back to the sender."

### Wrap Up (2 minutes)

**Candidate:** "To summarize:
- WebSocket connections on stateful chat servers (~10K servers)
- Redis session store for user-to-server mapping
- Cassandra for message persistence (high write throughput, partition by conversation)
- Kafka for decoupling and durability
- Fan-out on write for group messaging (bounded by 256)
- Heartbeat-based presence with TTL in Redis

**Scaling to handle failures:**
- Chat server crashes: clients reconnect to a different server (session store updates), fetch undelivered messages from Cassandra
- Redis failure: Redis Cluster with replication; worst case, messages are stored in Cassandra and delivered on reconnect
- Cassandra failure: replication factor 3, quorum reads/writes tolerate 1 node failure

**What I'd add for production:**
- End-to-end encryption (Signal protocol)
- Message queue per user for reliable offline delivery
- Rate limiting to prevent spam
- Monitoring: message delivery latency p99, undelivered message count, WebSocket connection count per server"
