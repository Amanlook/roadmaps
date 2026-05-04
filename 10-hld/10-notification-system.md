# High-Level Design: Notification System

## 1. Problem Statement

Design a scalable, multi-channel notification system that can deliver notifications to millions of users across multiple channels — push notifications (iOS APNs, Android FCM), SMS, and email. The system must handle varying priority levels, respect user preferences, and provide delivery analytics.

---

## 2. Functional Requirements

- Send notifications across multiple channels: push (iOS/Android), SMS, email
- Support priority levels: critical, high, medium, low
- User preference management: opt-in/opt-out per channel per notification type
- Template engine for consistent message formatting with variable substitution
- Rate limiting per user per channel (prevent notification fatigue)
- Retry with exponential backoff for failed deliveries
- Notification history and status tracking
- Bulk/batch notification support (e.g., marketing campaigns to 10M users)
- Scheduling: send notifications at a specific time or optimal time per user timezone

## 3. Non-Functional Requirements

- **High Availability**: 99.99% uptime — critical notifications must never be lost
- **Low Latency**: Critical notifications delivered within 1 second; others within 30 seconds
- **At-least-once Delivery**: A notification may be sent twice but must never be silently dropped
- **Scalability**: Handle 1 billion notifications/day peak
- **Ordering**: Best-effort ordering; not strictly required
- **Idempotency**: Duplicate requests should not result in duplicate notifications to users

---

## 4. Capacity Estimation

### Traffic

```
Daily notifications:     500 million (average), 1 billion (peak, e.g., Black Friday)

Channel breakdown (avg day):
  - Push:    300M (60%)
  - Email:   150M (30%)
  - SMS:      50M (10%)

Average QPS: 500M / 86,400 ≈ 5,800 notifications/sec
Peak QPS:    1B / 86,400 ≈ 11,600/sec
Burst QPS:   ~50,000/sec (campaign sends, flash sales)
```

### Storage

```
Notification log record:
  - notification_id (8B) + user_id (8B) + channel (1B)
  - type (2B) + priority (1B) + status (1B)
  - template_id (4B) + payload (500B avg)
  - timestamps (24B) + metadata (100B)
  ≈ 650 bytes per notification

Daily storage:   500M * 650 bytes = 325 GB/day
Monthly storage: 325 GB * 30 = 9.75 TB/month
Yearly:          9.75 TB * 12 = 117 TB/year

Retention: 90 days for hot storage = ~30 TB
```

### Template Storage

```
Templates: ~10,000 templates * 5 KB avg = 50 MB (negligible)
Cached entirely in memory on each service instance
```

### Provider Rate Limits

```
APNs (Apple):    Throttled per device token, no hard global limit
FCM (Google):    ~500K msgs/sec (per project)
Email (SES):     ~200 emails/sec (can increase with warm-up)
SMS (Twilio):    Varies by phone number type; ~100 msgs/sec per number
```

---

## 5. API Design

### REST APIs

```
POST /api/v1/notifications/send
  Headers: Authorization: Bearer <service-api-key>
  Body: {
    "user_id": "usr_123",
    "notification_type": "order_shipped",
    "template_id": "tmpl_456",
    "template_data": {
      "order_id": "ORD-789",
      "tracking_url": "https://track.example.com/789",
      "delivery_date": "May 10, 2026"
    },
    "channels": ["push", "email"],       // optional override; default from user prefs
    "priority": "high",                   // critical, high, medium, low
    "idempotency_key": "order_shipped_ORD-789",
    "scheduled_at": null                  // null = send immediately
  }
  Response 202: {
    "notification_id": "ntf_abc123",
    "status": "queued"
  }

POST /api/v1/notifications/bulk
  Body: {
    "user_ids": ["usr_1", "usr_2", ..., "usr_10000"],  // or segment_id
    "notification_type": "promo_summer_sale",
    "template_id": "tmpl_789",
    "template_data": { "discount": "30%" },
    "channels": ["push", "email"],
    "priority": "low",
    "scheduled_at": "2026-06-01T09:00:00Z"
  }
  Response 202: {
    "batch_id": "batch_xyz",
    "total_users": 10000,
    "status": "processing"
  }

GET /api/v1/notifications/{notification_id}/status
  Response 200: {
    "notification_id": "ntf_abc123",
    "statuses": [
      {"channel": "push", "status": "delivered", "delivered_at": "..."},
      {"channel": "email", "status": "sent", "sent_at": "..."}
    ]
  }

GET /api/v1/users/{user_id}/preferences
  Response 200: {
    "preferences": {
      "order_shipped":   {"push": true, "email": true, "sms": false},
      "promo_sale":      {"push": true, "email": false, "sms": false},
      "security_alert":  {"push": true, "email": true, "sms": true}
    },
    "quiet_hours": {"start": "22:00", "end": "08:00", "timezone": "US/Eastern"}
  }

PUT /api/v1/users/{user_id}/preferences
  Body: {
    "notification_type": "promo_sale",
    "channel": "email",
    "enabled": false
  }
  Response 200: { "updated": true }

GET /api/v1/users/{user_id}/notifications?limit=20&cursor=<cursor>
  Response 200: {
    "notifications": [...],
    "next_cursor": "..."
  }

POST /api/v1/templates
  Body: {
    "template_id": "tmpl_456",
    "name": "Order Shipped",
    "channels": {
      "push": {
        "title": "Your order {{order_id}} has shipped!",
        "body": "Expected delivery: {{delivery_date}}"
      },
      "email": {
        "subject": "Order {{order_id}} Shipped",
        "html_body": "<h1>Your order is on its way!</h1>..."
      },
      "sms": {
        "body": "Order {{order_id}} shipped. Track: {{tracking_url}}"
      }
    }
  }
  Response 201: { "template_id": "tmpl_456" }
```

---

## 6. System Architecture

```
  ┌────────────────────────────────────────────────────────────────────────┐
  │                        Event Sources                                   │
  │                                                                        │
  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌───────────┐  │
  │  │ Order Service│  │ Auth Service │  │ Marketing    │  │ Scheduler │  │
  │  │              │  │              │  │ Service      │  │ (Cron)    │  │
  │  │ "order       │  │ "login from  │  │ "summer      │  │           │  │
  │  │  shipped"    │  │  new device" │  │  sale promo" │  │ Scheduled │  │
  │  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  │ campaigns │  │
  │         │                 │                  │          └─────┬─────┘  │
  └─────────┼─────────────────┼──────────────────┼───────────────┼────────┘
            │                 │                  │               │
            └────────────┬────┴──────────────────┴───────────────┘
                         │
                         ▼
              ┌──────────────────────┐
              │  API Gateway /       │
              │  Load Balancer       │
              └──────────┬───────────┘
                         │
                         ▼
              ┌──────────────────────┐
              │  Notification        │
              │  Service             │
              │                      │
              │  - Validate request  │
              │  - Idempotency check │
              │  - Fetch user prefs  │
              │  - Apply rate limits │
              │  - Render template   │
              │  - Route to channels │
              └──────────┬───────────┘
                         │
                         ▼
              ┌──────────────────────────────────────────────────────┐
              │              Message Queue (Kafka)                   │
              │                                                      │
              │  Topics:                                             │
              │    notification.push.critical                        │
              │    notification.push.high                            │
              │    notification.push.medium                          │
              │    notification.push.low                             │
              │    notification.email.{priority}                     │
              │    notification.sms.{priority}                       │
              └────┬──────────────┬──────────────────┬──────────────┘
                   │              │                  │
                   ▼              ▼                  ▼
          ┌──────────────┐ ┌─────────────┐  ┌──────────────┐
          │ Push Workers │ │Email Workers│  │ SMS Workers  │
          │              │ │             │  │              │
          │ - Batch by   │ │ - Batch by  │  │ - Batch by   │
          │   platform   │ │   provider  │  │   provider   │
          │ - Send to    │ │ - Send to   │  │ - Send to    │
          │   APNs/FCM   │ │   SES/      │  │   Twilio/    │
          │ - Handle     │ │   SendGrid  │  │   SNS        │
          │   failures   │ │ - Handle    │  │ - Handle     │
          │ - Update     │ │   bounces   │  │   failures   │
          │   status     │ │ - Update    │  │ - Update     │
          │              │ │   status    │  │   status     │
          └──────┬───────┘ └──────┬──────┘  └──────┬───────┘
                 │                │                 │
                 ▼                ▼                 ▼
          ┌────────────┐  ┌────────────┐   ┌────────────────┐
          │  APNs      │  │  Amazon    │   │  Twilio        │
          │  (iOS)     │  │  SES       │   │  (Primary)     │
          │            │  │  (Primary) │   │                │
          │  FCM       │  │            │   │  Amazon SNS    │
          │  (Android) │  │  SendGrid  │   │  (Fallback)    │
          │            │  │  (Fallback)│   │                │
          └────────────┘  └────────────┘   └────────────────┘
                 │                │                 │
                 └────────────────┼─────────────────┘
                                  │
                                  ▼
              ┌──────────────────────────────────────────┐
              │             Data Layer                    │
              │                                          │
              │  ┌──────────────┐  ┌──────────────────┐  │
              │  │  MySQL       │  │  Cassandra        │  │
              │  │              │  │                   │  │
              │  │  - users     │  │  - notification   │  │
              │  │  - user_prefs│  │    logs           │  │
              │  │  - templates │  │  - delivery       │  │
              │  │  - rate      │  │    status         │  │
              │  │    limits    │  │  - analytics      │  │
              │  │              │  │    events         │  │
              │  └──────────────┘  └──────────────────┘  │
              │                                          │
              │  ┌──────────────┐                        │
              │  │  Redis       │                        │
              │  │              │                        │
              │  │  - Rate limit│                        │
              │  │    counters  │                        │
              │  │  - Idempot.  │                        │
              │  │    keys      │                        │
              │  │  - Template  │                        │
              │  │    cache     │                        │
              │  └──────────────┘                        │
              └──────────────────────────────────────────┘
```

---

## 7. Template Engine

```
Template (stored in MySQL, cached in Redis):
{
  "template_id": "tmpl_456",
  "push": {
    "title": "Your order {{order_id}} has shipped!",
    "body": "Arriving by {{delivery_date}}. Track: {{tracking_url}}"
  },
  "email": {
    "subject": "Order {{order_id}} — On its Way!",
    "html_body": "<html>... {{order_id}} ... {{delivery_date}} ...</html>"
  },
  "sms": {
    "body": "Order {{order_id}} shipped. Delivery: {{delivery_date}}"
  }
}

Rendering process:
  Input:  template + template_data = {"order_id": "ORD-789", ...}
  Output: channel-specific rendered message

  Engine replaces {{variable}} with values from template_data
  Supports conditionals: {{#if express_delivery}}Express!{{/if}}
  Supports loops: {{#each items}}...{{/each}}

  Rendered at Notification Service level before enqueuing to Kafka
  → Workers receive ready-to-send messages (no template dependency)
```

---

## 8. Rate Limiting

```
Rate limit configuration:
  - Push:  max 10 notifications per user per hour
  - Email: max 5 per user per day
  - SMS:   max 3 per user per day
  - Critical priority: exempt from rate limits

Implementation (Redis sliding window):

Key:    rate:{user_id}:{channel}
Type:   Sorted Set
Score:  timestamp (epoch ms)
Value:  notification_id

Check rate limit:
  1. ZREMRANGEBYSCORE rate:{user_id}:push 0 (now - 3600000)  // remove old
  2. ZCARD rate:{user_id}:push                                 // count recent
  3. If count < limit → allow, ZADD with current timestamp
  4. If count >= limit → reject (queue for later or drop based on priority)

Rate-limited notifications with priority > low are deferred (re-enqueued
with delay). Low-priority notifications that exceed rate limit are dropped.
```

---

## 9. Retry Strategy

```
Failure types:
  - Transient: network timeout, provider 5xx, rate limit (429)
  - Permanent: invalid device token, unsubscribed email, invalid phone

Retry policy (exponential backoff with jitter):

  Attempt 1: immediate
  Attempt 2: 1s  + random(0, 500ms)
  Attempt 3: 4s  + random(0, 2s)
  Attempt 4: 16s + random(0, 8s)
  Attempt 5: 64s + random(0, 30s)
  Max attempts: 5

  After max attempts → mark as FAILED, write to dead-letter queue (DLQ)
  DLQ reviewed by ops team or automated alerting

Permanent failures:
  - Invalid APNs token → mark device token as invalid in DB
  - Email hard bounce → mark email as invalid, stop future sends
  - No retry for permanent failures
```

---

## 10. Data Flow

### Single Notification Flow

```
1. Order Service calls POST /api/v1/notifications/send
   { user_id: "usr_123", type: "order_shipped", template_id: "tmpl_456", ... }

2. Notification Service receives request:
   a. Check idempotency_key in Redis → if exists, return cached response
   b. Fetch user preferences from MySQL/Redis cache
   c. Filter channels: user has push=ON, email=ON, sms=OFF for "order_shipped"
   d. Check rate limits per channel in Redis
   e. Render template for each enabled channel
   f. Write notification record to Cassandra (status: QUEUED)
   g. Publish messages to Kafka:
      - notification.push.high → { user_id, device_tokens, rendered_push }
      - notification.email.high → { user_id, email, rendered_email }
   h. Store idempotency_key in Redis with 24h TTL
   i. Return 202 { notification_id, status: "queued" }

3. Push Worker consumes from notification.push.high:
   a. Lookup device tokens (iOS/Android) from user device registry
   b. Send to APNs (iOS) and FCM (Android)
   c. If success → update Cassandra (status: DELIVERED)
   d. If failure → retry with backoff or mark FAILED

4. Email Worker consumes from notification.email.high:
   a. Send via Amazon SES
   b. If SES fails → fallback to SendGrid
   c. Update delivery status in Cassandra

5. Delivery callbacks (webhooks from providers):
   - APNs/FCM delivery receipts → update status to DELIVERED
   - Email open/click tracking pixel → update analytics
   - SMS delivery receipt → update status
```

### Bulk Notification Flow

```
1. Marketing Service calls POST /api/v1/notifications/bulk
   { user_ids: [10M users], type: "promo", ... }

2. Notification Service:
   a. Creates batch record (batch_id, total_count, status: PROCESSING)
   b. Splits user list into chunks of 1000
   c. Publishes chunks to Kafka topic: notification.batch
   d. Returns 202 { batch_id, status: "processing" }

3. Batch Workers consume chunks:
   a. For each user in chunk: check prefs, rate limit, render, enqueue
   b. Individual notifications flow through normal pipeline
   c. Progress tracked: batch_id → processed_count in Redis

4. Completion:
   a. When processed_count == total_count → mark batch COMPLETED
   b. Generate analytics summary (sent, delivered, failed, rate-limited)
```

---

## 11. Database Schema

### MySQL — User Preferences & Templates

```sql
CREATE TABLE users (
    user_id       BIGINT PRIMARY KEY,
    email         VARCHAR(255),
    phone         VARCHAR(20),
    timezone      VARCHAR(50) DEFAULT 'UTC',
    quiet_start   TIME,                    -- e.g., 22:00
    quiet_end     TIME,                    -- e.g., 08:00
    created_at    TIMESTAMP DEFAULT NOW()
);

CREATE TABLE user_devices (
    device_id     BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id       BIGINT NOT NULL,
    platform      ENUM('ios', 'android', 'web') NOT NULL,
    device_token  VARCHAR(500) NOT NULL,
    is_active     BOOLEAN DEFAULT TRUE,
    last_seen     TIMESTAMP,
    created_at    TIMESTAMP DEFAULT NOW(),
    INDEX idx_user_devices (user_id, is_active),
    UNIQUE KEY uk_token (device_token)
);

CREATE TABLE notification_types (
    type_id       INT PRIMARY KEY AUTO_INCREMENT,
    type_key      VARCHAR(50) UNIQUE NOT NULL,   -- e.g., "order_shipped"
    display_name  VARCHAR(100) NOT NULL,
    description   TEXT,
    default_channels JSON,                        -- ["push", "email"]
    is_mandatory  BOOLEAN DEFAULT FALSE           -- security alerts = mandatory
);

CREATE TABLE user_preferences (
    user_id            BIGINT NOT NULL,
    notification_type  VARCHAR(50) NOT NULL,
    channel            ENUM('push', 'email', 'sms') NOT NULL,
    enabled            BOOLEAN DEFAULT TRUE,
    updated_at         TIMESTAMP DEFAULT NOW(),
    PRIMARY KEY (user_id, notification_type, channel)
);

CREATE TABLE templates (
    template_id    VARCHAR(50) PRIMARY KEY,
    name           VARCHAR(100) NOT NULL,
    version        INT DEFAULT 1,
    push_title     TEXT,
    push_body      TEXT,
    email_subject  TEXT,
    email_html     MEDIUMTEXT,
    sms_body       TEXT,
    is_active      BOOLEAN DEFAULT TRUE,
    created_at     TIMESTAMP DEFAULT NOW(),
    updated_at     TIMESTAMP DEFAULT NOW()
);

CREATE TABLE rate_limit_config (
    notification_type VARCHAR(50) NOT NULL,
    channel           ENUM('push', 'email', 'sms') NOT NULL,
    max_count         INT NOT NULL,
    window_seconds    INT NOT NULL,          -- e.g., 3600 = 1 hour
    PRIMARY KEY (notification_type, channel)
);
```

### Cassandra — Notification Logs

```sql
CREATE TABLE notification_logs (
    user_id           BIGINT,
    notification_id   BIGINT,              -- Snowflake ID, time-sortable
    notification_type TEXT,
    channel           TEXT,                -- 'push', 'email', 'sms'
    priority          TEXT,
    status            TEXT,                -- QUEUED, SENT, DELIVERED, FAILED, RATE_LIMITED
    rendered_content  TEXT,
    provider          TEXT,                -- 'apns', 'fcm', 'ses', 'twilio'
    provider_msg_id   TEXT,
    error_message     TEXT,
    retry_count       INT,
    created_at        TIMESTAMP,
    sent_at           TIMESTAMP,
    delivered_at      TIMESTAMP,
    PRIMARY KEY (user_id, notification_id)
) WITH CLUSTERING ORDER BY (notification_id DESC)
  AND default_time_to_live = 7776000;     -- 90 days TTL

-- For querying by notification_id directly
CREATE TABLE notification_by_id (
    notification_id   BIGINT PRIMARY KEY,
    user_id           BIGINT,
    channel           TEXT,
    status            TEXT,
    created_at        TIMESTAMP,
    delivered_at      TIMESTAMP
);

-- Analytics events (opens, clicks)
CREATE TABLE notification_events (
    notification_id   BIGINT,
    event_type        TEXT,                -- 'open', 'click', 'dismiss'
    event_at          TIMESTAMP,
    metadata          MAP<TEXT, TEXT>,      -- e.g., {'link': 'https://...'}
    PRIMARY KEY (notification_id, event_type, event_at)
);
```

---

## 12. Analytics

```
Metrics tracked per notification type per channel:

  Delivery Pipeline:
    Sent Rate      = notifications sent / total queued
    Delivery Rate  = delivered / sent
    Failure Rate   = failed / sent
    Rate-Limited   = rate_limited / total queued

  Engagement (where applicable):
    Open Rate      = opened / delivered    (email, push)
    Click Rate     = clicked / delivered   (email, push with deep links)
    Unsubscribe    = unsubscribed / delivered (email)

  Latency:
    Queue-to-Send  = sent_at - created_at
    Send-to-Deliver = delivered_at - sent_at
    End-to-End     = delivered_at - created_at

Data pipeline:
  Cassandra notification_events → Kafka → Spark/Flink → Data Warehouse
  Dashboards in Grafana: real-time delivery funnel per channel
```

---

## 13. Scaling Strategies

### Notification Service
- Stateless — scale horizontally behind load balancer
- Auto-scale based on request rate and Kafka producer throughput

### Channel Workers
- Scale independently per channel based on Kafka consumer lag
- Push workers: scale with APNs/FCM throughput limits
- Email workers: warm up sender reputation gradually (SES)
- SMS workers: scale with phone number pool size

### Kafka
- Separate topics by channel AND priority (8 topics: 4 priorities × 2+ channels)
- Critical priority topics get more partitions and dedicated consumer groups
- Consumer group per channel type for independent scaling

### Database
- MySQL: read replicas for preference lookups; cache in Redis
- Cassandra: add nodes for write throughput; TTL auto-cleans old logs
- Redis: cluster mode for rate limiting and idempotency keys

### Provider Failover
- Primary + fallback provider per channel
- Circuit breaker: if primary fails > 5% in 1 min → switch to fallback
- Health check providers every 30 seconds

---

## 14. Bottlenecks & Trade-offs

| Concern | Mitigation |
|---|---|
| **Provider rate limits** | Batch sends, multiple provider accounts, request queuing |
| **Bulk campaign thundering herd** | Spread sends over time window; priority queues ensure transactional notifs aren't delayed |
| **User preference lookup per notification** | Cache prefs in Redis with 5-min TTL; invalidate on update |
| **Template rendering overhead** | Pre-render at enqueue time; workers just send pre-rendered messages |
| **Duplicate notifications** | Idempotency keys in Redis (24h TTL); providers also have their own dedup |
| **Device token invalidation** | Process APNs/FCM feedback; mark tokens inactive; periodic cleanup |
| **Quiet hours** | Buffer notifications during quiet hours; flush at quiet_end adjusted for user timezone |

### Key Trade-offs

1. **At-least-once vs exactly-once**: At-least-once is practical (duplicate push is annoying but acceptable). Exactly-once requires distributed transactions — too expensive
2. **Inline vs async rendering**: Inline rendering at Notification Service adds latency but decouples workers from template DB
3. **Per-message vs batch Kafka**: Per-message gives lower latency; batch gives higher throughput. Use per-message for critical, batch for low priority
4. **Log retention**: 90 days balances storage cost with debugging/analytics needs

---

## 15. Monitoring & Observability

### Key Metrics

```
- Notifications queued/sent/delivered/failed per second (by channel, priority)
- End-to-end delivery latency (p50, p95, p99) by channel
- Kafka consumer lag per topic per consumer group
- Provider API latency and error rates (APNs, FCM, SES, Twilio)
- Rate limit hit ratio (notifications dropped/deferred due to rate limits)
- Template render latency
- Idempotency cache hit ratio
- Bulk campaign progress (% completed)
```

### Health Checks

```
- Notification Service /health
- Worker heartbeat (consumer alive check)
- Provider connectivity (APNs, FCM, SES, Twilio health endpoints)
- Redis PING
- MySQL connection pool
- Cassandra node status
- Kafka broker availability
```

### Alerting

- Delivery failure rate > 5% for any channel
- Consumer lag > 100K on critical priority topics
- Provider error rate > 10% → trigger circuit breaker
- End-to-end latency for critical notifications > 5 seconds
- Redis memory > 80%
- Cassandra write latency p99 > 100ms
- Rate limit rejection rate spike (possible misconfiguration)
- Bulk campaign processing stalled for > 10 minutes

---
