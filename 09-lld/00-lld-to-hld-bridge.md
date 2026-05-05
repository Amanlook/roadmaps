# Bridging LLD to HLD — From Classes to Services

## 1. Introduction

Low-Level Design (LLD) focuses on class hierarchies, design patterns, and in-process logic. High-Level Design (HLD) focuses on distributed services, databases, message queues, and system-wide concerns like availability and consistency. This document bridges the two: how do the patterns and structures from LLD translate when you scale a system from a single process to a distributed architecture?

The core insight: **every LLD decision has an HLD counterpart**. Understanding this mapping makes both LLD and HLD interviews dramatically easier.

---

## 2. The Translation Table

```
┌──────────────────────────────┬──────────────────────────────────────────┐
│         LLD Concept          │            HLD Equivalent                │
├──────────────────────────────┼──────────────────────────────────────────┤
│ Class                        │ Microservice                            │
│ Method call                  │ API endpoint (REST/gRPC)                │
│ Constructor                  │ Service initialization / config         │
│ In-memory dict / list        │ Database table (PostgreSQL, Redis)      │
│ Object reference             │ Foreign key / ID reference              │
│ Observer pattern             │ Message queue (Kafka, RabbitMQ)         │
│ Strategy pattern             │ Configuration service / feature flags   │
│ State pattern                │ State machine in DB + event-driven      │
│ Factory pattern              │ Service registry / API gateway routing  │
│ Singleton                    │ Single-instance service / leader elect  │
│ Interface / ABC              │ API contract (OpenAPI / protobuf)       │
│ Exception handling           │ Circuit breaker / retry / fallback      │
│ Method return value          │ HTTP response / async callback          │
│ Mutex / Lock                 │ Distributed lock (Redis / Zookeeper)    │
│ In-memory cache (dict)       │ Redis / Memcached                       │
│ Sorted list                  │ Database index / sorted set (Redis)     │
│ Timer / scheduled callback   │ Cron job / scheduled task service       │
│ Unit test                    │ Integration test / contract test        │
│ Logging (print/log)          │ Centralized logging (ELK / CloudWatch) │
│ Local file I/O               │ Object storage (S3) / distributed FS   │
└──────────────────────────────┴──────────────────────────────────────────┘
```

---

## 3. Pattern-by-Pattern Deep Dive

### 3.1 Class → Service

```
LLD (Parking Lot):
  class ParkingLot:
      def park(vehicle) → Ticket
      def unpark(ticket_id) → Payment
      def get_available_spots() → int

HLD (Parking Lot Microservice):
  POST /api/v1/park        { vehicle_type, license_plate } → { ticket_id }
  POST /api/v1/unpark      { ticket_id }                   → { amount, payment_id }
  GET  /api/v1/spots       ?type=compact&floor=2           → { available: 42 }

What changes:
  - State moves from self.spots (in-memory) → PostgreSQL + Redis cache
  - Method signature → REST API with JSON body
  - Return value → HTTP response with status code
  - Exception → HTTP 4xx/5xx error response
  - Type safety → API schema validation (OpenAPI)

What stays the same:
  - Business logic (pricing, spot assignment) is identical
  - Class responsibility boundary = service responsibility boundary
```

### 3.2 In-Memory State → Persistent State

```
LLD:
  class LRUCache:
      def __init__(self, capacity):
          self.cache = OrderedDict()       # ← in-memory
          self.capacity = capacity

      def get(self, key): ...
      def put(self, key, value): ...

HLD:
  Redis as distributed cache:
      GET cache:{key}                      # ← persistent, shared
      SET cache:{key} {value} EX 3600      # ← TTL for eviction
      # LRU eviction policy configured at Redis level:
      # maxmemory-policy allkeys-lru

Transformation:
  ┌──────────────────────┐         ┌──────────────────────────────┐
  │     LLD (in-process) │         │     HLD (distributed)        │
  │                      │         │                              │
  │  Python dict/        │  ───►   │  PostgreSQL table            │
  │  OrderedDict         │         │  (durable, queryable)        │
  │                      │         │                              │
  │  Python list         │  ───►   │  Redis List / Sorted Set     │
  │                      │         │  (fast, in-memory, shared)   │
  │                      │         │                              │
  │  Python set          │  ───►   │  Redis Set / DB unique index │
  │                      │         │                              │
  │  Nested dict         │  ───►   │  Redis Hash / JSON column    │
  │                      │         │  (JSONB in PostgreSQL)       │
  └──────────────────────┘         └──────────────────────────────┘

Key difference: In LLD, process crash = data lost.
               In HLD, data survives crashes (durability).
```

### 3.3 Synchronous Method Call → Async Workflow

```
LLD (direct call):
  class OrderService:
      def place_order(self, items):
          payment = self.payment_service.charge(total)     # sync call
          inventory = self.inventory_service.reserve(items) # sync call
          notification.send(user, "Order placed")           # sync call
          return Order(...)

HLD (event-driven):
  Order Service                    Kafka                   Payment Service
       │                             │                           │
  1. Create order ──────────────────►│  order.created            │
     (status: PENDING)               │                           │
       │                             │──────────────────────────►│
       │                             │                     2. Process payment
       │                             │  payment.completed        │
       │                             │◄──────────────────────────│
       │                             │                           │
       │◄────────────────────────────│                           │
  3. Update order                    │                           │
     (status: CONFIRMED)             │                           │

Why async?
  - Sync: if payment service is slow (3s), order service is blocked for 3s
    → at 1000 QPS, need 3000 threads just waiting
  - Async: order service publishes event and moves on
    → handles 10x more throughput with same resources
  - Sync: if payment service is DOWN, order service fails too (coupling)
  - Async: order is created in PENDING; payment processes when service recovers

Trade-off:
  - Sync (LLD): simpler, immediate result, easier to reason about
  - Async (HLD): decoupled, resilient, but eventual consistency
    (user might see "order pending" for a few seconds)
```

### 3.4 Observer Pattern → Message Queue

```
LLD:
  class Order:
      def __init__(self):
          self.observers = []

      def add_observer(self, observer):
          self.observers.append(observer)

      def notify(self, event):
          for obs in self.observers:
              obs.on_event(event)         # direct method call, same process

  class EmailNotifier(Observer):
      def on_event(self, event):
          send_email(event.user, event.message)

  class AnalyticsTracker(Observer):
      def on_event(self, event):
          track(event.type, event.data)

HLD:
  Order Service publishes to Kafka topic "order-events":
    { "type": "order.placed", "order_id": "123", "user_id": "456", ... }

  Consumers (each is a separate service):
    - Email Service (consumer group: email-svc)
      → consumes order.placed → sends confirmation email
    - Analytics Service (consumer group: analytics-svc)
      → consumes order.placed → writes to data warehouse
    - Inventory Service (consumer group: inventory-svc)
      → consumes order.placed → reserves stock

  ┌──────────────┐          ┌──────────────────┐
  │ LLD Observer │          │ HLD Message Queue │
  │              │          │                   │
  │ .observers[] │  ───►    │ Kafka topic       │
  │ .notify()    │          │ (fan-out to many   │
  │              │          │  consumer groups)  │
  │ Direct call  │          │                   │
  │ Same process │          │ Async delivery    │
  │ Same thread  │          │ Different process │
  └──────────────┘          └──────────────────┘

Key differences:
  - LLD: observer failure = caller may crash (unless try/except)
  - HLD: consumer failure = message stays in queue, retried later
  - LLD: adding observer = code change + redeploy
  - HLD: adding consumer = deploy new service, subscribe to topic
  - LLD: ordering guaranteed (sequential loop)
  - HLD: ordering per partition (not global unless single partition)
```

### 3.5 Strategy Pattern → Configuration Service

```
LLD:
  class DeliveryFeeStrategy(ABC):
      def calculate(self, distance, order_total) -> float: ...

  class FlatFeeStrategy(DeliveryFeeStrategy):
      def calculate(self, distance, order_total):
          return 2.99

  class SurgePricingStrategy(DeliveryFeeStrategy):
      def calculate(self, distance, order_total):
          return 2.99 * self.surge_multiplier

  # Swapped at runtime:
  manager.set_fee_strategy(SurgePricingStrategy(multiplier=2.0))

HLD:
  Configuration / Feature Flag service:
    {
      "delivery_fee_strategy": "surge",
      "surge_multiplier": 2.0,
      "surge_regions": ["downtown", "airport"],
      "surge_hours": {"start": "17:00", "end": "20:00"}
    }

  Delivery Service reads config at request time:
    strategy = config_service.get("delivery_fee_strategy")
    if strategy == "surge":
        multiplier = config_service.get("surge_multiplier")
        fee = base_fee * multiplier
    elif strategy == "flat":
        fee = config_service.get("flat_fee")

  Why config service instead of code change?
    - LLD: changing strategy = code change → redeploy
    - HLD: changing strategy = update config → instant (no deploy)
    - Can A/B test strategies: 50% users get flat, 50% get distance-based
    - Can change per region, per time of day, per user segment
    - Tools: LaunchDarkly, Split.io, or custom config service
```

---

## 4. The Transformation Visualized

```
LLD (Single Process)                    HLD (Distributed System)
━━━━━━━━━━━━━━━━━━━━                    ━━━━━━━━━━━━━━━━━━━━━━━━

┌─────────────────────────┐     ┌─────────────────────────────────────┐
│     Python Application   │     │          API Gateway                 │
│                          │     └──────┬──────────┬──────────┬────────┘
│  ┌────────┐ ┌─────────┐ │            │          │          │
│  │ Order  │→│ Payment │ │     ┌──────▼───┐ ┌────▼────┐ ┌──▼──────┐
│  │ Class  │ │ Class   │ │     │ Order    │ │ Payment │ │Inventory│
│  └────┬───┘ └─────────┘ │     │ Service  │ │ Service │ │ Service │
│       │                  │     └──────┬───┘ └────┬────┘ └──┬──────┘
│  ┌────▼────┐             │            │          │          │
│  │Inventory│             │     ┌──────▼──────────▼──────────▼──────┐
│  │ Class   │             │     │              Kafka                 │
│  └────┬────┘             │     │  (order-events, payment-events)   │
│       │                  │     └───────────────────────────────────┘
│  ┌────▼────┐             │
│  │  dict   │ (state)     │     ┌──────────────┐  ┌──────────────┐
│  └─────────┘             │     │ PostgreSQL   │  │    Redis     │
│                          │     │ (orders,     │  │  (cache,     │
│  ┌──────────┐            │     │  inventory,  │  │   sessions,  │
│  │observers │ (notify)   │     │  payments)   │  │   locks)     │
│  └──────────┘            │     └──────────────┘  └──────────────┘
│                          │
└─────────────────────────┘     ┌──────────────────────────────────┐
                                │  Monitoring: Prometheus + Grafana │
Single process, single host     │  Logging: ELK stack               │
Everything in memory            │  Tracing: Jaeger                  │
Direct method calls             └──────────────────────────────────┘
Crash = lose everything
                                Multiple processes, multiple hosts
                                Persistent storage
                                Async communication
                                Survives failures
```

---

## 5. When to Keep Monolithic vs When to Split

```
KEEP MONOLITHIC when:
  ┌────────────────────────────────────────────────────────────────┐
  │ ✓ Small team (< 10 engineers)                                 │
  │ ✓ Single deployment unit is manageable                        │
  │ ✓ Low traffic (< 1000 QPS)                                    │
  │ ✓ Strong consistency needed between components                │
  │   (e.g., inventory + payment in same transaction)             │
  │ ✓ Early stage product — requirements changing rapidly         │
  │ ✓ Shared data model — components access same tables heavily   │
  └────────────────────────────────────────────────────────────────┘

SPLIT INTO SERVICES when:
  ┌────────────────────────────────────────────────────────────────┐
  │ ✓ Independent scaling: search needs 50 nodes, auth needs 2   │
  │ ✓ Independent deployment: payment team deploys without        │
  │   affecting catalog team                                      │
  │ ✓ Different tech stacks: ML service in Python, API in Go     │
  │ ✓ Team boundaries align with service boundaries               │
  │ ✓ Failure isolation: payment service crash shouldn't break    │
  │   product browsing                                            │
  │ ✓ High traffic requiring horizontal scaling of specific       │
  │   components                                                  │
  └────────────────────────────────────────────────────────────────┘

Common mistake: splitting too early.
  Start monolithic → identify bottlenecks → extract services at boundaries.
  "Monolith first" — Martin Fowler
```

---

## 6. Case Study 1: LRU Cache → Distributed Cache

### LLD Version

```python
from collections import OrderedDict

class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = OrderedDict()

    def get(self, key: str):
        if key not in self.cache:
            return None
        self.cache.move_to_end(key)
        return self.cache[key]

    def put(self, key: str, value):
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)

# Single process, single machine, data lost on crash
```

### HLD Version

```
Architecture:
  ┌──────────┐     ┌──────────────────────────────────────┐
  │ Client   │────►│ Cache Service (API layer)             │
  │          │     │                                       │
  │ GET/PUT  │     │  GET /cache/{key}                     │
  │          │     │  PUT /cache/{key} { value, ttl }      │
  │          │     │                                       │
  └──────────┘     │  Routes to correct Redis shard:       │
                   │  shard = consistent_hash(key) % N     │
                   └────────────┬───────────────────────────┘
                                │
                   ┌────────────▼───────────────────────────┐
                   │         Redis Cluster                   │
                   │                                         │
                   │  ┌─────────┐ ┌─────────┐ ┌─────────┐  │
                   │  │ Shard 0 │ │ Shard 1 │ │ Shard 2 │  │
                   │  │ keys    │ │ keys    │ │ keys    │  │
                   │  │ a-f     │ │ g-p     │ │ q-z     │  │
                   │  │         │ │         │ │         │  │
                   │  │ maxmem: │ │ maxmem: │ │ maxmem: │  │
                   │  │ allkeys │ │ allkeys │ │ allkeys │  │
                   │  │ -lru    │ │ -lru    │ │ -lru    │  │
                   │  └────┬────┘ └────┬────┘ └────┬────┘  │
                   │       │          │          │          │
                   │  ┌────▼────┐ ┌───▼─────┐ ┌──▼──────┐ │
                   │  │Replica 0│ │Replica 1│ │Replica 2│ │
                   │  └─────────┘ └─────────┘ └─────────┘ │
                   └───────────────────────────────────────┘

What changed from LLD:
  OrderedDict           → Redis with LRU eviction policy
  self.capacity         → maxmemory config per shard
  get(key)              → GET /cache/{key} → Redis GET
  put(key, value)       → PUT /cache/{key} → Redis SET with EX (TTL)
  move_to_end()         → Redis internally tracks access recency
  popitem(last=False)   → Redis evicts least recently used key automatically
  Single dict           → Consistent hashing across N shards

New HLD concerns not in LLD:
  - Cache stampede: many clients miss cache simultaneously → thundering herd
    Solution: distributed lock (Redis SETNX) → only one client fetches from DB
  - Hot key: one key accessed 100K times/sec → single shard bottleneck
    Solution: replicate hot keys to all shards; client-side local cache
  - Consistency: cache vs DB can diverge
    Solution: cache-aside pattern with TTL; write-through for critical data
  - Failure: Redis shard crashes
    Solution: replica promotion; graceful degradation (serve from DB)
```

---

## 7. Case Study 2: Rate Limiter → API Gateway Rate Limiting

### LLD Version

```python
import time

class SlidingWindowRateLimiter:
    def __init__(self, max_requests: int, window_seconds: int):
        self.max_requests = max_requests
        self.window_seconds = window_seconds
        self.requests: dict[str, list[float]] = {}  # client_id → [timestamps]

    def allow_request(self, client_id: str) -> bool:
        now = time.time()
        window_start = now - self.window_seconds

        if client_id not in self.requests:
            self.requests[client_id] = []

        # Remove expired timestamps
        self.requests[client_id] = [
            ts for ts in self.requests[client_id] if ts > window_start
        ]

        if len(self.requests[client_id]) < self.max_requests:
            self.requests[client_id].append(now)
            return True
        return False

# Problem: only works on single server
# If 2 API servers, each allows max_requests → actual rate = 2x limit
```

### HLD Version

```
Architecture:
  ┌──────────┐     ┌──────────────────────────────────────────┐
  │ Client   │────►│ API Gateway (Nginx / Kong / custom)      │
  │          │     │                                           │
  │ Request  │     │  1. Extract client_id (API key, IP, JWT)  │
  │          │     │  2. Check rate limit in Redis             │
  │          │     │  3. Allow or reject (HTTP 429)            │
  └──────────┘     └────────────────┬─────────────────────────┘
                                    │
                   ┌────────────────▼─────────────────────────┐
                   │            Redis Cluster                  │
                   │                                           │
                   │  Sliding window counter (sorted set):     │
                   │                                           │
                   │  Key: ratelimit:{client_id}               │
                   │  Members: {request_id: timestamp}         │
                   │                                           │
                   │  MULTI                                    │
                   │    ZREMRANGEBYSCORE key 0 (now - window)  │
                   │    ZCARD key                              │
                   │    ZADD key now request_id                │
                   │    EXPIRE key window_seconds              │
                   │  EXEC                                     │
                   │                                           │
                   │  If ZCARD < max_requests → ALLOW          │
                   │  Else → REJECT (429 Too Many Requests)    │
                   └──────────────────────────────────────────┘

What changed from LLD:
  dict[client_id] → list   → Redis Sorted Set (ZSET) per client
  list comprehension filter → ZREMRANGEBYSCORE (remove expired)
  len(list)                → ZCARD (count current window)
  list.append(ts)          → ZADD (add new request)
  Single process lock      → Redis atomic MULTI/EXEC

New HLD concerns:
  - Multiple API gateway instances share same Redis → global rate limit
  - Redis cluster for high QPS (100K+ rate limit checks/sec)
  - Lua script for atomicity (instead of MULTI/EXEC race condition)
  - Tiered limits: per-user, per-API-key, per-IP, global
  - Response headers: X-RateLimit-Limit, X-RateLimit-Remaining, Retry-After
  - Graceful degradation: if Redis is down, allow requests (fail open)
    vs reject requests (fail closed) — depends on use case
```

---

## 8. Case Study 3: BookMyShow LLD → Distributed Ticket Booking

### LLD Version

```python
# Simplified from LLD
class BookMyShow:
    def __init__(self):
        self.shows = {}        # show_id → Show
        self.bookings = {}     # booking_id → Booking

    def book_seats(self, show_id, seat_ids, user_id):
        show = self.shows[show_id]
        # Lock (in-process mutex)
        with show.lock:
            for seat_id in seat_ids:
                if show.seats[seat_id].status != AVAILABLE:
                    raise SeatUnavailable(seat_id)
            # All available — book them
            for seat_id in seat_ids:
                show.seats[seat_id].status = BOOKED
            booking = Booking(user_id, show_id, seat_ids)
            self.bookings[booking.booking_id] = booking
            return booking

# Problem: single-process lock doesn't work across multiple servers
# Problem: if process crashes mid-booking, seats are locked forever
```

### HLD Version

```
  ┌──────────┐     ┌──────────────────────────────────────────────┐
  │ Client   │────►│            API Gateway                       │
  └──────────┘     └─────────────┬────────────────────────────────┘
                                 │
              ┌──────────────────▼──────────────────────┐
              │          Booking Service                 │
              │                                         │
              │  1. Validate show_id, seat_ids           │
              │  2. Acquire distributed lock:            │
              │     Redis: SET lock:show:{show_id}       │
              │            NX EX 30                      │
              │  3. Check seat availability in DB        │
              │  4. Reserve seats (status → RESERVED)    │
              │  5. Release lock                         │
              │  6. Call Payment Service                 │
              │  7. On payment success:                  │
              │     seats → BOOKED                       │
              │  8. On payment failure or timeout:       │
              │     seats → AVAILABLE (compensate)       │
              └──────┬──────────────────┬───────────────┘
                     │                  │
                     ▼                  ▼
              ┌─────────────┐   ┌──────────────┐
              │ PostgreSQL  │   │ Redis        │
              │             │   │              │
              │ shows       │   │ Dist. locks  │
              │ seats       │   │ Seat cache   │
              │ bookings    │   │ Session      │
              │             │   │              │
              │ Optimistic  │   │              │
              │ locking:    │   │              │
              │ UPDATE seats│   │              │
              │ SET status  │   │              │
              │ = RESERVED  │   │              │
              │ WHERE id IN │   │              │
              │ (...) AND   │   │              │
              │ status =    │   │              │
              │ AVAILABLE   │   │              │
              │ → check     │   │              │
              │ rows_affected│  │              │
              │ = expected  │   │              │
              └─────────────┘   └──────────────┘

What changed from LLD:
  threading.Lock()    → Redis distributed lock (SET NX EX)
  dict[seat].status   → PostgreSQL UPDATE with WHERE status=AVAILABLE
  In-memory booking   → PostgreSQL INSERT + Kafka event
  Immediate payment   → Saga: reserve → pay → confirm (or compensate)
  show.lock           → Per-show distributed lock with TTL (auto-release)

LLD seat locking:
  with show.lock:           # blocks other threads in same process
      check + update        # atomic within process

HLD seat locking (optimistic):
  UPDATE seats
  SET status = 'RESERVED', reserved_by = user_id, reserved_at = NOW()
  WHERE show_id = ? AND seat_id IN (?) AND status = 'AVAILABLE';

  IF rows_affected < len(seat_ids):
      -- Some seats were taken between check and update
      ROLLBACK
      RETURN "seats unavailable"

  This is the SAME pattern as LLD's "check then update" but using
  the database as the source of truth instead of in-memory state.

Flash sale handling (100K users, 500 seats):
  1. Queue: put all requests into Kafka queue
  2. Consumer processes sequentially (single partition per show)
  3. First 500 valid requests get seats; rest get "sold out"
  4. Same as LLD's lock → check → book, but the "lock" is
     Kafka's partition ordering guarantee
```

---

## 9. Decision Framework: LLD Interview vs HLD Interview

```
When the interviewer asks about a system, your mindset should differ:

LLD Interview:
  ┌──────────────────────────────────────────────────────────┐
  │ "Design a parking lot system"                            │
  │                                                          │
  │ Think about:                                             │
  │  ✓ Classes: ParkingLot, Floor, Spot, Vehicle, Ticket    │
  │  ✓ Inheritance: Car, Truck, Motorcycle extend Vehicle   │
  │  ✓ Patterns: Strategy (pricing), Observer (notifications)│
  │  ✓ Data structures: HashMap for spots, Queue for entry  │
  │  ✓ Concurrency: Lock when assigning spot                │
  │  ✓ SOLID principles in every class                      │
  │  ✓ Working code in Python/Java                          │
  └──────────────────────────────────────────────────────────┘

HLD Interview:
  ┌──────────────────────────────────────────────────────────┐
  │ "Design a parking lot system at scale"                   │
  │                                                          │
  │ Think about:                                             │
  │  ✓ Services: Entry Svc, Exit Svc, Billing Svc, Spot Svc│
  │  ✓ APIs: POST /entry, POST /exit, GET /availability     │
  │  ✓ Database: PostgreSQL for bookings, Redis for real-time│
  │    spot count                                            │
  │  ✓ Scaling: 1000 parking lots, each with 5000 spots     │
  │  ✓ Concurrency: Redis DECR for atomic spot count        │
  │  ✓ Events: Kafka for billing, analytics, notifications  │
  │  ✓ Capacity: QPS, storage, bandwidth estimates          │
  │  ✓ Trade-offs: consistency vs availability for spot count│
  └──────────────────────────────────────────────────────────┘

The BRIDGE:
  Every LLD class maps to an HLD service.
  Every LLD method maps to an API endpoint.
  Every LLD data structure maps to a database/cache choice.
  Every LLD pattern maps to a distributed pattern.

  If you can design the LLD cleanly, you already have the service
  boundaries for HLD. The rest is choosing infrastructure.
```

---

## 10. Summary Cheat Sheet

```
┌────────────────────────┬─────────────────────────────────────────┐
│ If your LLD has...     │ Your HLD should have...                 │
├────────────────────────┼─────────────────────────────────────────┤
│ A class with state     │ A service + database                    │
│ A method call          │ An API call (sync) or event (async)     │
│ A dict/list            │ A DB table or Redis data structure      │
│ A lock/mutex           │ A distributed lock (Redis/Zookeeper)    │
│ An observer list       │ A Kafka topic with consumer groups      │
│ A strategy object      │ A config service / feature flag         │
│ A state machine        │ DB-persisted state + event transitions  │
│ A factory              │ Service registry + API gateway          │
│ An interface/ABC       │ An API contract (protobuf/OpenAPI)      │
│ A timer/scheduler      │ A cron job service (or SQS delay queue) │
│ Exception handling     │ Circuit breaker + retry + dead letter Q │
│ print/logging          │ Centralized logging (ELK)               │
│ Unit tests             │ Integration tests + contract tests      │
└────────────────────────┴─────────────────────────────────────────┘

The best system designers think in BOTH layers simultaneously:
  - LLD gives you correctness and clean abstractions
  - HLD gives you scalability and resilience
  - The bridge between them is understanding WHY each
    transformation is necessary
```

---
