# High-Level Design: WhatsApp (Real-Time Messaging)

## 1. Problem Statement

Design a real-time messaging system like WhatsApp that supports one-on-one chat, group messaging, media sharing, delivery/read receipts, and online presence indicators.

---

## 2. Functional Requirements

- One-on-one messaging between users
- Group messaging (up to 256 members)
- Message delivery status: sent, delivered, read
- Online/offline presence and "last seen"
- Media sharing: images, videos, documents
- Push notifications for offline users
- End-to-end encryption
- Message history and sync across devices

## 3. Non-Functional Requirements

- **Real-time delivery**: Messages delivered within 100ms for online users
- **High availability**: 99.99% uptime
- **Message ordering**: Messages within a conversation maintain order
- **Durability**: No message loss — at-least-once delivery
- **Scale**: Support 2 billion users, 100 billion messages/day
- **Low latency**: < 200ms end-to-end for online-to-online

---

## 4. Capacity Estimation

### Users & Traffic

```
Total users:              2 billion
Daily active users (DAU): 500 million
Messages per user/day:    40
Total messages/day:       500M * 40 = 20 billion messages/day

Messages per second:      20B / 86,400 ≈ 230,000 msg/s
Peak:                     ~500,000 msg/s (2x average)
```

### Storage

```
Average message size:
  - message_id      :   8 bytes
  - sender_id       :   8 bytes
  - receiver_id     :   8 bytes
  - content (avg)   : 100 bytes
  - timestamp       :   8 bytes
  - status          :   1 byte
  - metadata        :  ~20 bytes
  ──────────────────────────────
  Total             : ~150 bytes

Daily storage:  20B * 150 bytes = 3 TB / day
Yearly storage: 3 TB * 365 = ~1.1 PB / year
5-year storage: ~5.5 PB (text only)

Media messages (10% of total):
  Average media size: 200 KB
  Daily media: 2B * 200 KB = 400 TB / day
  Yearly media: ~146 PB / year
```

### Bandwidth

```
Incoming text: 230K msg/s * 150 bytes = ~35 MB/s
Outgoing text: 230K msg/s * 150 bytes = ~35 MB/s (delivery)
Media inbound: ~4.6 GB/s
Media outbound: ~4.6 GB/s (assuming similar download rate)
Total: ~20 GB/s
```

### Connections

```
Concurrent online users:   ~200 million
WebSocket connections:     200M persistent connections
Connections per server:    ~50,000 (with tuned kernel)
Servers needed:            200M / 50K = 4,000 chat servers
```

---

## 5. API Design

### WebSocket Events (Primary Protocol)

```
// Client → Server
CONNECT     { user_id, auth_token, device_id }
SEND_MSG    { message_id, conversation_id, type, content, timestamp }
ACK         { message_id, status: "delivered" | "read" }
TYPING      { conversation_id, is_typing: true/false }
PRESENCE    { status: "online" | "offline" }

// Server → Client
NEW_MSG     { message_id, conversation_id, sender_id, content, timestamp }
MSG_STATUS  { message_id, status: "sent" | "delivered" | "read" }
TYPING_IND  { conversation_id, user_id, is_typing }
PRESENCE_UP { user_id, status, last_seen }
```

### REST APIs (Secondary — used for history, groups, media)

```
POST   /api/v1/messages/send              -- fallback if WS unavailable
GET    /api/v1/conversations/{id}/messages?before={ts}&limit=50
POST   /api/v1/groups                     -- create group
PUT    /api/v1/groups/{id}/members        -- add/remove members
POST   /api/v1/media/upload               -- upload media, get media_url
GET    /api/v1/users/{id}/presence
```

---

## 6. System Architecture

```
┌──────────┐  ┌──────────┐  ┌──────────┐
│ Client A │  │ Client B │  │ Client C │
│ (Mobile) │  │ (Mobile) │  │  (Web)   │
└────┬─────┘  └────┬─────┘  └────┬─────┘
     │ WSS         │ WSS         │ WSS
     └─────────────┼─────────────┘
                   │
                   ▼
          ┌─────────────────┐
          │  Load Balancer  │
          │  (L4 / sticky   │
          │   sessions)     │
          └────────┬────────┘
                   │
     ┌─────────────┼─────────────────┐
     ▼             ▼                 ▼
┌──────────┐ ┌──────────┐     ┌──────────┐
│  Chat    │ │  Chat    │ ... │  Chat    │
│ Server 1 │ │ Server 2 │     │ Server N │
│          │ │          │     │ (4000+)  │
│ 50K conn │ │ 50K conn │     │          │
└────┬─────┘ └────┬─────┘     └────┬─────┘
     │             │                │
     └──────┬──────┴────────────────┘
            │
     ┌──────┴──────────────────────────────────────┐
     │                                             │
     ▼                                             ▼
┌───────────────────┐                 ┌─────────────────────┐
│  Session Service  │                 │   Message Queue     │
│  (Redis Cluster)  │                 │   (Kafka)           │
│                   │                 │                     │
│ - user→server map │                 │ - Message routing   │
│ - presence info   │                 │ - Offline queuing   │
│ - online status   │                 │ - Ordering (per     │
│                   │                 │   conversation)     │
└───────┬───────────┘                 └─────────┬───────────┘
        │                                       │
        │              ┌────────────────────────┤
        │              │                        │
        ▼              ▼                        ▼
┌──────────────┐ ┌──────────────┐   ┌───────────────────┐
│   User       │ │  Message DB  │   │  Push Notification│
│   Service    │ │  (Cassandra) │   │  Service          │
│   (MySQL)    │ │              │   │  (APNs / FCM)     │
│              │ │ - Messages   │   │                   │
│ - Profiles   │ │ - Per-convo  │   │ - Offline users   │
│ - Contacts   │ │   partitions │   │ - Wake up client  │
│ - Groups     │ │              │   │                   │
└──────────────┘ └──────────────┘   └───────────────────┘
                        │
              ┌─────────┴──────────┐
              ▼                    ▼
     ┌──────────────┐    ┌──────────────────┐
     │  Media Store │    │  Message Sync    │
     │  (S3 / Blob) │    │  Service         │
     │              │    │                  │
     │ - Images     │    │ - Fetch missed   │
     │ - Videos     │    │   messages on    │
     │ - Documents  │    │   reconnect      │
     └──────────────┘    └──────────────────┘
```

---

## 7. Data Flow

### Sending a Message (User A → User B, both online)

```
1. User A sends SEND_MSG over WebSocket to Chat Server 1
2. Chat Server 1:
   a. Validates message, generates server timestamp
   b. Sends ACK("sent") back to User A
   c. Writes message to Kafka (topic: conversation_id partition)
   d. Writes message to Cassandra asynchronously
3. Chat Server 1 queries Session Service: "Which server is User B on?"
   → Redis returns: User B is on Chat Server 3
4. Chat Server 1 sends message to Chat Server 3 via internal RPC
5. Chat Server 3 pushes message to User B over WebSocket
6. User B sends ACK("delivered") → propagated back to User A
7. User B reads message → sends ACK("read") → propagated back to User A
```

### Sending a Message (User B is offline)

```
1-3. Same as above
4. Session Service says User B is offline
5. Message is persisted in Cassandra (already done in step 2d)
6. Push Notification Service sends notification via APNs/FCM
7. When User B comes online:
   a. Connects to a Chat Server via WebSocket
   b. Chat Server queries Message Sync Service
   c. All undelivered messages fetched from Cassandra and pushed
   d. User B sends ACK("delivered") for each
```

### Group Messaging

```
1. User A sends message to group G (members: A, B, C, D)
2. Chat Server writes message to Cassandra under group conversation
3. For each member (B, C, D):
   a. Look up session in Redis
   b. If online → route to their Chat Server → push via WebSocket
   c. If offline → push notification
4. Individual delivery/read receipts tracked per member
```

---

## 8. Database Schema

### Cassandra — Messages (Primary Data Store)

```sql
-- Messages partitioned by conversation_id, sorted by timestamp
CREATE TABLE messages (
    conversation_id  UUID,
    message_id       TIMEUUID,
    sender_id        UUID,
    message_type     TEXT,       -- 'text', 'image', 'video', 'document'
    content          TEXT,       -- encrypted text or media_url
    thumbnail_url    TEXT,
    created_at       TIMESTAMP,
    PRIMARY KEY (conversation_id, message_id)
) WITH CLUSTERING ORDER BY (message_id DESC);

-- Message delivery status per recipient
CREATE TABLE message_status (
    message_id       TIMEUUID,
    user_id          UUID,
    status           TEXT,       -- 'sent', 'delivered', 'read'
    updated_at       TIMESTAMP,
    PRIMARY KEY (message_id, user_id)
);

-- Undelivered messages for offline users (queue)
CREATE TABLE pending_messages (
    user_id          UUID,
    message_id       TIMEUUID,
    conversation_id  UUID,
    created_at       TIMESTAMP,
    PRIMARY KEY (user_id, message_id)
) WITH CLUSTERING ORDER BY (message_id ASC);
```

### MySQL — Users & Groups

```sql
CREATE TABLE users (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    phone_number    VARCHAR(20) UNIQUE NOT NULL,
    display_name    VARCHAR(100),
    profile_pic_url TEXT,
    public_key      TEXT,           -- for E2E encryption
    last_seen       TIMESTAMP,
    status_text     VARCHAR(200),
    created_at      TIMESTAMP DEFAULT NOW()
);

CREATE TABLE groups (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    name            VARCHAR(100),
    created_by      BIGINT REFERENCES users(id),
    icon_url        TEXT,
    created_at      TIMESTAMP DEFAULT NOW()
);

CREATE TABLE group_members (
    group_id        BIGINT REFERENCES groups(id),
    user_id         BIGINT REFERENCES users(id),
    role            ENUM('admin', 'member') DEFAULT 'member',
    joined_at       TIMESTAMP DEFAULT NOW(),
    PRIMARY KEY (group_id, user_id)
);

CREATE TABLE conversations (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    type            ENUM('direct', 'group'),
    group_id        BIGINT,         -- NULL for direct messages
    created_at      TIMESTAMP DEFAULT NOW()
);

CREATE TABLE conversation_participants (
    conversation_id BIGINT,
    user_id         BIGINT,
    PRIMARY KEY (conversation_id, user_id)
);
```

### Redis — Session & Presence

```
# User session: which chat server they're connected to
user:session:{user_id} → { server_id, connected_at, device_id }
TTL: expires on disconnect

# Presence
user:presence:{user_id} → { status: "online", last_seen: timestamp }
TTL: 300s (auto-expire to "offline" if heartbeat stops)

# Typing indicator (short TTL)
typing:{conversation_id}:{user_id} → 1
TTL: 5s
```

---

## 9. Scaling Strategies

### Chat Servers

- Horizontally scale to 4000+ servers
- L4 load balancing with sticky sessions (same user reconnects to same server when possible)
- Consistent hashing of user IDs to servers for predictable routing

### Message Queue (Kafka)

- Partition by `conversation_id` → guarantees message ordering per conversation
- Scale partitions as conversation volume grows
- Consumer groups for parallel processing

### Database (Cassandra)

- Partition key = `conversation_id` → all messages for a conversation on same node
- Scale by adding nodes; Cassandra handles rebalancing
- Replication factor = 3 for durability

### Session/Presence (Redis)

- Redis Cluster with hash slots
- Pub/Sub for broadcasting presence changes
- Separate cluster for session data vs. cache

### Media

- Upload to object storage (S3) via a media service
- Generate thumbnails asynchronously
- CDN for media delivery (images/videos)
- Client-side compression before upload

---

## 10. Bottlenecks & Trade-offs

| Concern | Mitigation |
|---|---|
| **200M concurrent WebSocket connections** | 4000+ chat servers with 50K connections each; kernel tuning (file descriptors, TCP buffers) |
| **Cross-server message routing** | Internal gRPC between chat servers; session lookup in Redis for routing |
| **Thundering herd on reconnect** | Exponential backoff on client reconnect; staged rollout of server restarts |
| **Group message fan-out** | Small groups (≤256) → fan-out on write is acceptable; larger would need fan-out on read |
| **Message ordering** | Kafka partitions by conversation_id; TIMEUUID in Cassandra ensures sort order |
| **E2E encryption key exchange** | Signal Protocol (prekeys); server never sees plaintext |
| **Last-seen privacy** | Configurable per user; only send presence to contacts |
| **Multi-device sync** | Each device maintains its own sync cursor; messages delivered to all active devices |

### Key Trade-offs

1. **Push vs Pull for offline messages**: Push on reconnect (WhatsApp) vs pull on demand — push ensures faster sync
2. **At-least-once vs exactly-once delivery**: At-least-once is simpler; client deduplicates by `message_id`
3. **Message storage duration**: Keep forever (more storage) vs 30-day retention (less storage, user complaints)
4. **Consistency vs availability**: Presence data is eventually consistent (acceptable); message delivery must not lose data

---

## 11. Monitoring & Observability

### Key Metrics

```
- WebSocket connections per server
- Messages delivered per second
- Message delivery latency (p50, p95, p99)
- Undelivered message queue depth
- Kafka consumer lag per partition
- Cassandra read/write latencies
- Push notification delivery rate
- Session service (Redis) latency
```

### Health Checks

```
- Chat server WebSocket accept rate
- Kafka broker health, partition leader election
- Cassandra node availability, compaction backlog
- Redis cluster slot coverage
- Media service upload/download success rate
```

### Alerting

- Message delivery latency p99 > 500ms
- Kafka consumer lag > 100K messages
- WebSocket connection count anomaly (sudden drop = potential outage)
- Cassandra read latency p99 > 50ms
- Push notification failure rate > 5%
- Redis cluster node down

---
