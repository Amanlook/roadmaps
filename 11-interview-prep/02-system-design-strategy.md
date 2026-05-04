# System Design Interview Strategy

## The 6-Step Framework

### Step 1: Requirements Clarification (3-5 minutes)

**Functional requirements** — what the system does:
- Ask "who are the users and what do they need to do?"
- Narrow scope: "Should I focus on the core feature or also handle X?"
- Clarify read vs. write patterns
- Ask about specific behaviors: "Should notifications be real-time or is eventual consistency okay?"

**Non-functional requirements** — how the system performs:
- Availability vs. consistency (pick the one that matters more)
- Latency expectations (p99 < 200ms? < 1s?)
- Scale: DAU, peak QPS, storage growth
- Durability: can we lose data? How critical is it?

**Template questions to ask every time:**
1. How many users? (DAU/MAU)
2. What's the read-to-write ratio?
3. Do we need real-time or is near-real-time okay?
4. What's the expected data retention period?
5. Any regional/compliance requirements?

### Step 2: Back-of-Envelope Estimation (3-5 minutes)

**Standard numbers to memorize:**

| Metric | Value |
|--------|-------|
| QPS for a single web server | ~1K-10K |
| QPS for a single DB (SQL) | ~1K-5K reads, ~1K writes |
| QPS for Redis/Memcached | ~100K-1M |
| 1 day in seconds | 86,400 (~100K) |
| 1 month in seconds | ~2.5M |
| 1 year in seconds | ~30M |
| 1 MB | 1,000 KB |
| 1 GB | 1,000 MB |
| 1 TB | 1,000 GB |
| Avg tweet/message size | ~200 bytes |
| Avg image size | ~200 KB |
| Avg video (1 min) | ~10 MB |

**Estimation template:**
```
DAU: X million
Daily active actions per user: Y
Daily writes: X * Y = Z
Write QPS: Z / 86400
Peak QPS: QPS * 3 (or * 5 for spiky systems)
Storage per record: A KB
Daily storage: Z * A KB
5-year storage: Daily * 365 * 5
```

### Step 3: API Design (3-5 minutes)

Define the core APIs. Keep it simple — REST or RPC style.

```
POST /api/v1/messages
  body: { sender_id, receiver_id, content, type }
  response: { message_id, timestamp, status }

GET /api/v1/messages?conversation_id=X&cursor=Y&limit=20
  response: { messages: [...], next_cursor }
```

**Key things to mention:**
- Pagination strategy (cursor-based for feeds, offset for admin)
- Rate limiting
- Authentication (API key, OAuth token)
- Idempotency keys for writes

### Step 4: High-Level Design (5-8 minutes)

Draw the architecture with core components:
- Clients (web, mobile)
- Load balancer / API gateway
- Application servers
- Database(s)
- Cache layer
- Message queue (if async processing needed)
- CDN (if serving static content)
- External services (notifications, payments, etc.)

**Rules of thumb:**
- Start simple. Single DB, single service. Add complexity only when needed.
- Separate read and write paths if read:write ratio > 10:1
- Use a message queue for anything that doesn't need synchronous response
- Put a cache in front of any data that's read frequently and changes infrequently

### Step 5: Deep Dive (10-15 minutes)

This is where you differentiate yourself. Pick 2-3 components and go deep.

**The interviewer will often guide you.** If they don't, pick the most interesting or challenging part.

**Common deep dive topics:**

**Database design:**
- Schema design with specific tables, columns, indexes
- SQL vs. NoSQL choice with justification
- Sharding strategy (by user_id, by geo, by time)
- Replication (leader-follower, multi-leader)

**Caching:**
- What to cache (query results, computed values, sessions)
- Cache invalidation strategy (TTL, write-through, write-behind)
- Cache eviction policy (LRU, LFU)
- Cache aside vs. read-through

**Data flow:**
- How data moves through the system
- Async vs. sync processing
- Fan-out on write vs. fan-out on read (critical for feeds/timelines)
- Event sourcing / CQRS if applicable

**Scaling:**
- Horizontal scaling of stateless services
- Database read replicas
- Sharding strategies and their trade-offs
- Connection pooling

### Step 6: Wrap Up (3-5 minutes)

- Summarize the design and key decisions
- Discuss bottlenecks you're aware of
- Mention monitoring/alerting you'd add
- Discuss what you'd do differently at 10x or 100x scale
- Mention trade-offs you made and alternatives

---

## How to Drive the Conversation

The biggest differentiator between senior and junior candidates is who drives the conversation.

**Junior behavior:** Waits for questions, answers reactively, draws boxes without explaining why.

**Senior behavior:** Proposes direction, explains trade-offs proactively, asks "should I go deeper here or move on?"

### Driving techniques:
1. **Signpost your structure:** "I'd like to start with requirements, then do some quick math, sketch the high-level architecture, and then deep dive into the data model and the real-time messaging piece. Does that work?"
2. **State trade-offs before being asked:** "I'm choosing Cassandra here because we need high write throughput and can tolerate eventual consistency. The trade-off is that we lose strong consistency for cross-partition queries."
3. **Check in with the interviewer:** "I think the most interesting parts here are the feed ranking and the notification system. Which would you like me to go deeper on?"
4. **Time-box yourself:** "I'll spend 2 minutes on the estimation and then move to the design."

---

## Common Mistakes

1. **Jumping into components without understanding requirements.** You'll design the wrong system.
2. **Over-engineering from the start.** Don't add Kafka, Redis, Elasticsearch, and microservices before you've shown the simple version works.
3. **Not doing math.** If you don't estimate QPS and storage, you can't justify your scaling decisions.
4. **Treating it as a monologue.** This is a conversation. Check in with the interviewer regularly.
5. **Ignoring non-functional requirements.** Availability, latency, and consistency matter as much as features.
6. **Saying "we can use X" without saying why.** Every technology choice needs a reason.
7. **Not discussing trade-offs.** There's no perfect solution. Acknowledge what you're giving up.
8. **Spending too long on one component.** Breadth matters. Cover the full system before going deep.
9. **Forgetting about failure modes.** What happens when a server dies? When the DB is down? When a downstream service is slow?
10. **Not mentioning monitoring.** Production systems need metrics, logging, and alerting.

---

## How to Handle Ambiguity

System design questions are intentionally vague. That's the point.

**The wrong reaction:** "I need more information before I can start."

**The right reaction:** "Given the ambiguity, I'm going to make some assumptions and we can adjust. I'll assume we're designing for 100M DAU, primarily mobile users, with a focus on availability over consistency. Does that sound reasonable?"

### Strategy for ambiguity:
1. State your assumption explicitly
2. Justify it briefly ("most social apps prioritize availability")
3. Ask if the interviewer agrees
4. Document assumptions so you can revisit them
5. Design flexibly so changing an assumption doesn't require a full redesign

---

## Top 15 System Design Questions

### 1. Design a URL Shortener (TinyURL)
**Key focus:** Hashing strategy, read-heavy system, database choice, analytics
**Approach:** Base62 encoding of auto-increment ID or hash, SQL for mapping, cache for hot URLs, separate analytics pipeline

### 2. Design a Chat System (WhatsApp/Messenger)
**Key focus:** Real-time communication, WebSockets, message ordering, presence
**Approach:** WebSocket connections via gateway, message queue for delivery, Cassandra for message storage, fan-out on write for group chats

### 3. Design a News Feed (Twitter/Facebook)
**Key focus:** Fan-out strategies, ranking, mixed media
**Approach:** Fan-out on write for normal users, fan-out on read for celebrities, Redis for pre-computed feeds, ranking service

### 4. Design a Rate Limiter
**Key focus:** Algorithms (token bucket, sliding window), distributed coordination
**Approach:** Token bucket per user in Redis, sliding window log for precision, rules engine for configuration

### 5. Design a Web Crawler
**Key focus:** Politeness, URL frontier, deduplication, scale
**Approach:** BFS with priority queue, URL frontier with politeness constraints, content hashing for dedup, distributed workers

### 6. Design YouTube/Netflix
**Key focus:** Video upload/processing pipeline, CDN, adaptive streaming
**Approach:** Upload to blob storage, async transcoding pipeline (multiple resolutions), CDN for delivery, HLS/DASH for adaptive streaming

### 7. Design Google Drive/Dropbox
**Key focus:** File sync, chunking, conflict resolution, deduplication
**Approach:** Chunk files (4MB), content-addressable storage, sync service with versioning, operational transform for conflicts

### 8. Design a Search Autocomplete (Typeahead)
**Key focus:** Trie data structure, ranking, latency
**Approach:** Trie with frequency counts, precomputed top-K per prefix, cache aggressively, update trie offline

### 9. Design an API Rate Limiter
**Key focus:** Distributed rate limiting, consistency, performance
**Approach:** Redis with Lua scripts for atomicity, token bucket algorithm, local + global rate limiting

### 10. Design Instagram
**Key focus:** Image storage, feed generation, social graph
**Approach:** S3 for images, CDN, fan-out on write for feed, graph DB or adjacency list for follows

### 11. Design Uber/Lyft
**Key focus:** Geospatial indexing, matching, real-time tracking
**Approach:** Geohash for location indexing, matching service with scoring, WebSocket for real-time updates, ringfenced supply

### 12. Design a Notification System
**Key focus:** Multi-channel delivery, prioritization, user preferences
**Approach:** Event-driven with message queue, priority queue for ordering, per-user preference store, vendor abstraction for SMS/email/push

### 13. Design a Key-Value Store
**Key focus:** Partitioning, replication, consistency, failure detection
**Approach:** Consistent hashing for partitioning, quorum-based replication, vector clocks for conflict resolution, gossip protocol for failure detection

### 14. Design Google Maps
**Key focus:** Graph algorithms, tile rendering, real-time traffic
**Approach:** Graph partitioning for routing (Dijkstra/A*), pre-computed tiles at zoom levels, traffic data from user GPS, ETA prediction

### 15. Design a Ticket Booking System (BookMyShow)
**Key focus:** Concurrency, seat locking, payment integration
**Approach:** Pessimistic locking for seat selection, temporary reservation with TTL, distributed transaction for payment + booking, eventual consistency for analytics

---

## What Interviewers Evaluate

### Senior Engineer (L5/E5) Expectations:
- Drive the conversation with minimal guidance
- Make reasonable assumptions and justify them
- Cover both breadth (full system) and depth (2-3 components)
- Discuss trade-offs for every major decision
- Consider failure modes and operational concerns

### Staff Engineer (L6/E6) Expectations:
- Everything above, plus:
- Discuss how the system evolves over time (MVP to scale)
- Consider organizational impact (team boundaries, API contracts)
- Propose monitoring, SLOs, and incident response
- Discuss cost optimization
- Consider security and compliance implications

### Evaluation dimensions:
| Dimension | Weight | What they look for |
|-----------|--------|-------------------|
| Problem navigation | 25% | Scoping, requirements, assumptions |
| Technical design | 35% | Architecture, component choice, data flow |
| Trade-off analysis | 20% | Justifying decisions, acknowledging alternatives |
| Communication | 20% | Clarity, structure, collaboration |
