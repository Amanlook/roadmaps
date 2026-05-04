# System Design Fundamentals - Complete Reference

> The ONE file you read before any system design interview.
> Covers every building block, pattern, and estimation technique you need.

---

## Table of Contents

1. [What is System Design?](#1-what-is-system-design)
2. [Scaling](#2-scaling)
3. [Load Balancing](#3-load-balancing)
4. [Caching](#4-caching)
5. [Databases](#5-databases)
6. [CAP Theorem](#6-cap-theorem)
7. [Consistent Hashing](#7-consistent-hashing)
8. [Message Queues & Event Streaming](#8-message-queues--event-streaming)
9. [API Design](#9-api-design)
10. [CDN](#10-cdn-content-delivery-network)
11. [Proxies](#11-proxies)
12. [Communication Protocols](#12-communication-protocols)
13. [Microservices](#13-microservices)
14. [Distributed Systems](#14-distributed-systems)
15. [Security](#15-security)
16. [Monitoring & Observability](#16-monitoring--observability)
17. [Testing](#17-testing)
18. [Numbers Cheat Sheet](#18-numbers-cheat-sheet)
19. [HLD Interview Framework](#19-hld-interview-framework)

---

## 1. What is System Design?

System design is the process of defining the **architecture, components, modules, interfaces,
and data flow** of a system to satisfy specified requirements. It is the bridge between a
product idea and a working, scalable, reliable system.

### HLD vs LLD

```
┌─────────────────────────────────────────────────────────────────┐
│                        SYSTEM DESIGN                            │
│                                                                 │
│   ┌──────────────────────┐     ┌──────────────────────┐        │
│   │   HIGH LEVEL DESIGN  │     │   LOW LEVEL DESIGN   │        │
│   │   (HLD / Arch)       │     │   (LLD / Detailed)   │        │
│   │                      │     │                      │        │
│   │  "What components?"  │     │  "How does each      │        │
│   │  "How do they talk?" │     │   component work?"   │        │
│   └──────────────────────┘     └──────────────────────┘        │
└─────────────────────────────────────────────────────────────────┘
```

| Dimension            | HLD (High Level Design)              | LLD (Low Level Design)               |
|----------------------|--------------------------------------|---------------------------------------|
| **Scope**            | Entire system architecture           | Individual component / module         |
| **Abstraction**      | Boxes and arrows, services           | Classes, functions, data structures   |
| **Audience**         | Architects, senior engineers         | Developers implementing the code      |
| **Artifacts**        | Architecture diagrams, data flow     | Class diagrams, API contracts, schemas|
| **Focus**            | Scalability, availability, trade-offs| Correctness, design patterns, OOP     |
| **Example Question** | "Design Twitter"                     | "Design a LRU Cache class"           |
| **Time Horizon**     | Long-term strategic decisions        | Short-term implementation decisions   |

### System Design Life Cycle

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  1. REQUIRE- │    │  2. HIGH     │    │  3. LOW      │
│     MENTS    │───►│     LEVEL    │───►│     LEVEL    │
│  Functional  │    │   DESIGN     │    │   DESIGN     │
│  Non-Func.   │    │  Components  │    │  Classes     │
└──────────────┘    └──────────────┘    └──────┬───────┘
                                               │
┌──────────────┐    ┌──────────────┐    ┌──────┴───────┐
│  6. MONITOR  │    │  5. DEPLOY   │    │  4. IMPLEM-  │
│  & ITERATE   │◄───│  & OPERATE   │◄───│     ENT      │
│  Metrics     │    │  CI/CD       │    │  Code it     │
│  Alerting    │    │  Infra       │    │              │
└──────────────┘    └──────────────┘    └──────────────┘
```

**Phase breakdown:**
1. **Requirements Gathering** — Clarify functional and non-functional requirements
2. **High Level Design** — Define services, databases, APIs, data flow
3. **Low Level Design** — Detail internal design of critical components
4. **Implementation** — Write code, tests, documentation
5. **Deployment & Operations** — CI/CD pipelines, infrastructure provisioning
6. **Monitoring & Iteration** — Observe, measure, improve

### Functional vs Non-Functional Requirements

Every system design begins by splitting requirements into two buckets:

| Category           | Requirement                              | Example                                       |
|--------------------|------------------------------------------|-----------------------------------------------|
| **Functional**     | User can post a tweet                    | POST /api/v1/tweets {text, media}             |
| **Functional**     | User can follow another user             | POST /api/v1/users/{id}/follow                |
| **Functional**     | User can see home timeline               | GET /api/v1/timeline                          |
| **Functional**     | User can search tweets                   | GET /api/v1/search?q=keyword                  |
| **Functional**     | User can like/retweet                    | POST /api/v1/tweets/{id}/like                 |
| **Non-Functional** | Latency < 200ms for reads                | p99 response time target                      |
| **Non-Functional** | 99.99% availability                      | ~52 min downtime per year                     |
| **Non-Functional** | Data durability (no data loss)           | Replication factor ≥ 3                        |
| **Non-Functional** | Support 500M DAU                         | Capacity planning, horizontal scaling         |
| **Non-Functional** | Eventual consistency acceptable          | Timeline may lag by a few seconds             |
| **Non-Functional** | Geo-distributed users                    | CDN, multi-region deployment                  |

**Availability cheat sheet:**

| Availability | Downtime / Year | Downtime / Month | Downtime / Week |
|-------------|-----------------|-------------------|-----------------|
| 99%         | 3.65 days       | 7.3 hours         | 1.68 hours      |
| 99.9%       | 8.76 hours      | 43.8 min          | 10.1 min        |
| 99.99%      | 52.6 min        | 4.38 min          | 1.01 min        |
| 99.999%     | 5.26 min        | 26.3 sec          | 6.05 sec        |

---

## 2. Scaling

### Vertical vs Horizontal Scaling

```
Vertical Scaling:                Horizontal Scaling:
(Scale UP)                       (Scale OUT)

┌──────────────┐                ┌──────┐ ┌──────┐ ┌──────┐
│              │                │  S1  │ │  S2  │ │  S3  │
│    BIGGER    │                │ 8GB  │ │ 8GB  │ │ 8GB  │
│    SERVER    │                │ 4cor │ │ 4cor │ │ 4cor │
│              │                └──┬───┘ └──┬───┘ └──┬───┘
│   64GB RAM   │                   │       │       │
│   32 cores   │                   └───┬───┘───┬───┘
│              │                   ┌───┴───────┴───┐
└──────────────┘                   │ LOAD BALANCER  │
                                   └────────────────┘
                                         ▲
                                      Clients
```

| Dimension          | Vertical Scaling             | Horizontal Scaling              |
|--------------------|------------------------------|---------------------------------|
| **Cost**           | Expensive (bigger hardware)  | Cheaper (commodity hardware)    |
| **Complexity**     | Simple (one machine)         | Complex (distributed systems)   |
| **Limit**          | Hardware ceiling exists      | Practically unlimited           |
| **Fault Tolerance**| Single point of failure      | Redundancy built-in             |
| **Downtime**       | Requires restart usually     | Zero-downtime possible          |
| **Data Consistency**| Easy (single machine)       | Hard (distributed state)        |

**When to use which:**
- **Vertical**: early-stage startups, simple apps, databases (initially), when time-to-market matters
- **Horizontal**: high traffic systems, need for fault tolerance, when you've hit vertical limits

### Stateless vs Stateful Services

```
STATEFUL (Problems with scaling):
┌────────┐    session stored     ┌────────┐
│Client A │──────────────────────►│Server 1│  ← has session for A
└────────┘                       └────────┘
                                 ┌────────┐
                                 │Server 2│  ← does NOT know A
                                 └────────┘
  If Server 1 dies → session lost!


STATELESS (Scales easily):
┌────────┐                       ┌────────┐
│Client A │─────┐                │Server 1│───┐
└────────┘     │                └────────┘   │
               ▼                              ▼
          ┌─────────┐                   ┌──────────┐
          │   Load  │                   │  Redis   │
          │Balancer │                   │ Session  │
          └─────────┘                   │  Store   │
               │                        └──────────┘
               │                ┌────────┐   ▲
               └───────────────►│Server 2│───┘
                                └────────┘
  Any server can serve any request!
```

**Why stateless is better:**
- Any server can handle any request → easy horizontal scaling
- Servers are disposable → easy auto-scaling, rolling deploys
- No sticky sessions needed → better load distribution

**Session management approaches:**
1. **Sticky Sessions** — LB routes same client to same server (fragile, uneven load)
2. **External Session Store** — Redis/Memcached holds all sessions (preferred)
3. **Client-Side Tokens** — JWT in cookies/headers (no server-side state)

### Capacity Estimation

This is a critical skill. Interviewers expect back-of-the-envelope calculations.

**Latency Numbers Every Engineer Should Know:**

```
┌─────────────────────────────────────────────────────────────────────┐
│  LATENCY COMPARISON NUMBERS                                         │
│                                                                     │
│  L1 cache reference .......................... 0.5  ns              │
│  Branch mispredict ........................... 5    ns              │
│  L2 cache reference .......................... 7    ns              │
│  Mutex lock/unlock ........................... 25   ns              │
│  Main memory reference ....................... 100  ns              │
│  Compress 1KB with Zippy .................... 3    μs (3,000 ns)   │
│  Send 1KB over 1 Gbps network ............... 10   μs              │
│  Read 4KB randomly from SSD ................. 150  μs              │
│  Read 1MB sequentially from memory .......... 250  μs              │
│  Round trip within same datacenter .......... 500  μs              │
│  Read 1MB sequentially from SSD ............. 1    ms              │
│  Disk seek .................................. 10   ms              │
│  Read 1MB sequentially from disk ............ 20   ms              │
│  Send packet CA → Netherlands → CA .......... 150  ms              │
└─────────────────────────────────────────────────────────────────────┘
```

**Storage estimation example:**
```
Twitter-like service:
  - 500M total users
  - 200M DAU (Daily Active Users)
  - Average profile size: 2KB
  - Profile storage: 500M × 2KB = 1TB
  - Each user tweets 2 tweets/day, avg 300 bytes
  - Daily tweet storage: 200M × 2 × 300B = 120GB/day
  - 5 years: 120GB × 365 × 5 ≈ 219TB of tweets
```

**QPS (Queries Per Second) estimation:**
```
  DAU = 200M
  Each user makes ~5 requests/day on average

  QPS = 200M × 5 / 86,400 ≈ 11,574 ≈ 12K QPS

  Peak QPS = 2× to 5× average
  Peak QPS ≈ 24K – 60K QPS
```

**Bandwidth estimation:**
```
  QPS = 12K
  Average request size = 500 bytes
  Average response size = 2KB

  Incoming: 12K × 500B = 6 MB/s
  Outgoing: 12K × 2KB  = 24 MB/s
```

**Rules of thumb:**
- 1 server ≈ 10K–50K QPS for simple API (depends on compute)
- 1 server ≈ 500–5K QPS for DB-heavy operations
- 1 day = 86,400 seconds ≈ 100K seconds (for quick math)
- 1 year ≈ 30M seconds
- 1 million requests/day ≈ 12 QPS

**Powers of 2 reference:**

| Power | Exact Value   | Approx  | Name     |
|-------|---------------|---------|----------|
| 10    | 1,024         | 1K      | Thousand |
| 20    | 1,048,576     | 1M      | Million  |
| 30    | 1,073,741,824 | 1B/1G   | Billion  |
| 40    | 1.1 × 10^12   | 1T      | Trillion |

---

## 3. Load Balancing (DEEP)

A load balancer distributes incoming traffic across multiple servers to ensure
no single server is overwhelmed.

```
                    ┌─────────┐
                    │ Client  │
                    │ Client  │
                    │ Client  │
                    └────┬────┘
                         │
                         ▼
                ┌────────────────┐
                │  LOAD BALANCER │
                │  (Single VIP)  │
                └───┬────┬────┬──┘
                    │    │    │
              ┌─────┘    │    └─────┐
              ▼          ▼          ▼
         ┌────────┐ ┌────────┐ ┌────────┐
         │Server 1│ │Server 2│ │Server 3│
         │  :8080 │ │  :8080 │ │  :8080 │
         └────────┘ └────────┘ └────────┘
```

### L4 vs L7 Load Balancing

```
OSI Layer 7 (Application):   HTTP, HTTPS, WebSocket
                              Can inspect: URL, headers, cookies, body
                              Can do: content-based routing, SSL termination

OSI Layer 4 (Transport):     TCP, UDP
                              Can inspect: IP, port
                              Cannot inspect: HTTP content
                              Faster but less flexible
```

| Dimension           | L4 (Transport)            | L7 (Application)                  |
|---------------------|---------------------------|------------------------------------|
| **Speed**           | Very fast                 | Slower (inspects content)          |
| **Routing Logic**   | IP + Port only            | URL, headers, cookies, body        |
| **SSL Termination** | No (pass-through)         | Yes                                |
| **Content Routing** | No                        | /api → service A, /web → service B |
| **WebSocket**       | Pass-through              | Full support + inspection          |
| **Cost**            | Lower                     | Higher                             |
| **Use Cases**       | TCP/UDP, gaming, IoT      | HTTP APIs, microservices           |
| **Examples**        | AWS NLB, HAProxy (TCP)    | AWS ALB, Nginx, Envoy              |

### Load Balancing Algorithms

**1. Round Robin**
```
Request 1 ──► Server 1
Request 2 ──► Server 2
Request 3 ──► Server 3
Request 4 ──► Server 1  (wrap around)
Request 5 ──► Server 2
...

Simple, fair when servers are equal capacity.
```

**2. Weighted Round Robin**
```
Server 1 (weight=3)    Server 2 (weight=1)

Request 1 ──► S1
Request 2 ──► S1
Request 3 ──► S1
Request 4 ──► S2
Request 5 ──► S1
Request 6 ──► S1
Request 7 ──► S1
Request 8 ──► S2
...

Use when servers have different capacities.
```

**3. Least Connections**
```
Server 1: 5 active connections
Server 2: 2 active connections  ◄── next request goes here
Server 3: 8 active connections

Best for: long-lived connections, varying request durations.
```

**4. IP Hash**
```
hash("192.168.1.10") % 3 = 1  ──► Server 1  (always)
hash("10.0.0.5")     % 3 = 0  ──► Server 0  (always)
hash("172.16.0.1")   % 3 = 2  ──► Server 2  (always)

Ensures same client always hits same server.
Problem: adding/removing servers remaps most clients.
Solution: Consistent Hashing (Section 7).
```

**5. Least Response Time**
```
Server 1: avg 45ms
Server 2: avg 12ms  ◄── next request goes here
Server 3: avg 30ms

Routes to the fastest server. Good for heterogeneous environments.
```

### Health Checks

```
ACTIVE Health Check:                PASSIVE Health Check:
LB ──ping──► Server                 LB monitors real traffic
LB ◄──pong── Server                 3 consecutive 5xx → mark unhealthy
(every 10s)
                                    No extra network overhead
Extra traffic overhead              but slower detection
but fast detection

┌──────────────┐         ┌────────┐
│Load Balancer │──ping──►│Server 1│ ✓ healthy
│              │──ping──►│Server 2│ ✗ no response → remove
│              │──ping──►│Server 3│ ✓ healthy
└──────────────┘         └────────┘
```

### Failover Patterns

**Active-Passive (Hot Standby)**
```
Normal Operation:            Failover:
┌────────────┐               ┌────────────┐
│   ACTIVE   │ ◄── traffic   │   ACTIVE   │ ✗ DEAD
│   LB / DB  │               │   LB / DB  │
└─────┬──────┘               └────────────┘
      │ heartbeat                    
┌─────┴──────┐               ┌────────────┐
│  PASSIVE   │ (idle)        │  PASSIVE   │ ◄── traffic (promoted!)
│  STANDBY   │               │  NOW ACTIVE│
└────────────┘               └────────────┘

+ Simple, clear failover
- Passive wastes resources (idle)
- Brief downtime during switchover
```

**Active-Active**
```
┌────────────┐ ┌────────────┐
│  ACTIVE 1  │ │  ACTIVE 2  │   Both serve traffic
│  (50% load)│ │  (50% load)│   simultaneously
└─────┬──────┘ └──────┬─────┘
      │               │
      └───────┬───────┘
              ▼
        ┌──────────┐
        │ Clients  │
        └──────────┘

If Active 1 dies → Active 2 handles 100% load

+ No wasted resources
+ No downtime during failover
- More complex (conflict resolution, data sync)
```

### Tools

| Tool       | Type    | Notes                                          |
|------------|---------|------------------------------------------------|
| **Nginx**  | L7      | Most popular, reverse proxy + LB               |
| **HAProxy**| L4/L7   | High performance, TCP + HTTP                   |
| **AWS ALB**| L7      | Managed, HTTP/HTTPS, path-based routing        |
| **AWS NLB**| L4      | Managed, TCP/UDP, ultra-low latency             |
| **Envoy**  | L7      | Service mesh sidecar, gRPC-native              |
| **Traefik**| L7      | Cloud-native, auto-discovery                   |

---

## 4. Caching (DEEP)

### Why Cache

```
WITHOUT Cache:                          WITH Cache:

Client ──req──► Server ──query──► DB    Client ──req──► Server ──► Cache
                                             ~100ms                  │
                                                              HIT?───┤
                                                              │      │
                                                             YES     NO
                                                              │      │
                                                              ▼      ▼
                                                           Return   DB
                                                           ~2-5ms    │
                                                                     ▼
                                                               Write Cache
                                                                     │
                                                                     ▼
                                                                  Return
                                                                  ~100ms
                                                                (first time)
```

**Cache hit ratio matters enormously:**
- 90% hit rate → only 10% of requests hit DB → 10× reduction in DB load
- 99% hit rate → 100× reduction in DB load

### Caching Strategies

**1. Cache-Aside (Lazy Loading)** — Most common pattern

```
READ:
┌──────┐     ┌───────┐     ┌──────┐
│ App  │────►│ Cache  │     │  DB  │
│      │     │        │     │      │
│      │◄─── │ HIT ✓  │     │      │    Return cached value
│      │     └────────┘     │      │
│      │                    │      │
│      │     ┌───────┐     │      │
│      │────►│ Cache  │     │      │
│      │     │ MISS ✗ │     │      │
│      │     └────────┘     │      │
│      │────────────────────►│      │    Read from DB
│      │◄────────────────────│      │    Get value
│      │────►│ Cache  │     │      │    Write to cache
│      │     │ SET    │     │      │
└──────┘     └───────┘     └──────┘

WRITE:
App ──write──► DB
App ──delete──► Cache  (invalidate, NOT update)
```

- **Pros**: Only caches data that is actually requested, cache failure doesn't break reads
- **Cons**: Cache miss = 3 trips (check cache, read DB, write cache), stale data possible

**2. Read-Through**

```
┌──────┐     ┌─────────────────────┐     ┌──────┐
│ App  │────►│       Cache          │     │  DB  │
│      │     │                     │     │      │
│      │     │  HIT? return        │     │      │
│      │     │  MISS? auto-load ───────► │      │
│      │     │         from DB     │◄──── │      │
│      │     │         cache it    │     │      │
│      │◄─── │         return      │     │      │
└──────┘     └─────────────────────┘     └──────┘

Cache library handles the DB read. App only talks to cache.
```

- **Pros**: Simpler app code, cache manages itself
- **Cons**: First request always slow, cache library needs DB access

**3. Write-Through**

```
WRITE:
┌──────┐     ┌───────┐     ┌──────┐
│ App  │────►│ Cache  │────►│  DB  │
│      │     │ write  │     │write │    SYNCHRONOUS
│      │◄─── │  done  │◄────│ done │    Both updated before ack
└──────┘     └───────┘     └──────┘

READ:
┌──────┐     ┌───────┐
│ App  │────►│ Cache  │    Always fresh (writes went through cache)
│      │◄─── │ HIT ✓  │
└──────┘     └───────┘
```

- **Pros**: Cache is always consistent with DB, reads are always fast
- **Cons**: Higher write latency (2 writes), caches data that may never be read

**4. Write-Behind (Write-Back)**

```
WRITE:
┌──────┐     ┌───────┐              ┌──────┐
│ App  │────►│ Cache  │              │  DB  │
│      │◄─── │ ACK ✓  │  ~~async~~► │write │
└──────┘     └───────┘   (batched)  └──────┘
              │                          ▲
              │    buffer writes         │
              │    flush every N ms      │
              └──────────────────────────┘
```

- **Pros**: Very fast writes, reduces DB write load (batching)
- **Cons**: **DATA LOSS RISK** if cache crashes before flush, complex

**5. Write-Around**

```
WRITE:
┌──────┐                  ┌──────┐
│ App  │─────────────────►│  DB  │    Write directly to DB
└──────┘                  └──────┘    (skip cache entirely)

READ (after write):
┌──────┐     ┌───────┐
│ App  │────►│ Cache  │    MISS (data not in cache yet)
│      │     │ MISS ✗ │    → falls back to DB, then caches
└──────┘     └───────┘
```

- **Pros**: Cache not polluted with write-heavy, rarely-read data
- **Cons**: First read after write is slow (cache miss)

### Strategy Comparison

| Strategy      | Consistency | Write Latency | Read Latency | Complexity | Data Loss Risk |
|---------------|-------------|---------------|--------------|------------|----------------|
| Cache-Aside   | Eventual    | Low (DB only) | Miss: High   | Low        | None           |
| Read-Through  | Eventual    | Low (DB only) | Miss: High   | Medium     | None           |
| Write-Through | Strong      | High (2×)     | Always Low   | Medium     | None           |
| Write-Behind  | Eventual    | Very Low      | Always Low   | High       | **YES**        |
| Write-Around  | Eventual    | Low           | Miss: High   | Low        | None           |

### Cache Eviction Policies

| Policy   | How It Works                           | Best For                              |
|----------|----------------------------------------|---------------------------------------|
| **LRU**  | Evict least recently used              | General purpose, most common          |
| **LFU**  | Evict least frequently used            | Data with stable access patterns      |
| **FIFO** | Evict oldest entry                     | Simple, time-sensitive data           |
| **TTL**  | Evict after time-to-live expires       | Data with known freshness window      |
| **Random**| Evict random entry                    | When all entries equally likely needed |

### Where to Cache (Every Layer)

```
┌─────────┐   ┌─────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌────┐
│ Browser │──►│ CDN │──►│ Reverse  │──►│   App    │──►│ DB Query │──►│ DB │
│  Cache  │   │     │   │  Proxy   │   │  Cache   │   │  Cache   │   │    │
│         │   │     │   │  Cache   │   │ (Redis)  │   │(built-in)│   │    │
└─────────┘   └─────┘   └──────────┘   └──────────┘   └──────────┘   └────┘
   Client       Edge      Nginx/         In-memory      MySQL query    Disk
   side        servers    Varnish        data store      cache

◄──────────────────── Closer to user = faster ──────────────────────────────►
◄──────────────────── Staler data risk ────────────────────────────────────►
```

### Cache Problems & Solutions

**1. Cache Stampede / Thundering Herd**
```
Popular key expires at time T:

  T+0.001s: Request A → MISS → query DB
  T+0.002s: Request B → MISS → query DB    ← ALL hit DB
  T+0.003s: Request C → MISS → query DB       simultaneously!
  T+0.004s: Request D → MISS → query DB
  ...
  DB overwhelmed!
```

**Solutions:**
- **Distributed lock**: Only one request fetches from DB, others wait
- **Probabilistic early expiration**: Randomly refresh before TTL expires
- **Request coalescing**: LB deduplicates identical concurrent requests

**2. Cache Penetration**
```
Malicious/invalid requests for non-existent data:

  Request: GET /user/99999999  → Cache MISS → DB MISS → no result
  (repeated thousands of times → DB hammered for nothing)
```

**Solutions:**
- **Cache null results**: Store `key → NULL` with short TTL
- **Bloom filter**: Probabilistic check — "does this key possibly exist?"

**3. Cache Avalanche**
```
Many keys set with SAME TTL:

  Time 0:    Set key_1 TTL=3600, key_2 TTL=3600, ..., key_1000 TTL=3600
  Time 3600: ALL 1000 keys expire simultaneously
             → 1000 cache misses → DB overwhelmed
```

**Solution:** Staggered TTL — add random jitter: `TTL = base_ttl + random(0, 300)`

**4. Cold Start / Warm-Up**
```
New cache instance or restart → 0% hit rate → all requests hit DB

Solution: Pre-warm cache with most frequently accessed data
          before routing traffic to the new instance.
```

### Redis vs Memcached

| Feature            | Redis                              | Memcached                     |
|--------------------|------------------------------------|-------------------------------|
| **Data Structures**| Strings, Lists, Sets, Hashes, etc. | Strings only                  |
| **Persistence**    | RDB snapshots + AOF log            | None (pure cache)             |
| **Replication**    | Master-slave built-in              | None built-in                 |
| **Clustering**     | Redis Cluster (native)             | Client-side sharding          |
| **Pub/Sub**        | Yes                                | No                            |
| **Lua Scripting**  | Yes                                | No                            |
| **Max Value Size** | 512MB                              | 1MB                           |
| **Multi-threaded** | Single-threaded (6.0+ I/O threads) | Multi-threaded                |
| **Best For**       | Feature-rich caching, sessions, queues | Simple, high-throughput cache |

**Use Redis** unless you need maximum simplicity and raw throughput for string-only caching.

---

## 5. Databases (DEEP)

### SQL vs NoSQL Decision Framework

| Dimension         | SQL (Relational)                  | NoSQL                              |
|-------------------|-----------------------------------|------------------------------------|
| **Schema**        | Fixed, predefined                 | Flexible, schema-less              |
| **ACID**          | Full support                      | Varies (often BASE)                |
| **Scaling**       | Vertical (primarily)              | Horizontal (designed for it)       |
| **Joins**         | Native, powerful                  | Expensive or not supported         |
| **Flexibility**   | Rigid structure                   | Evolve schema freely               |
| **Consistency**   | Strong by default                 | Eventual (configurable)            |
| **Query Language**| SQL (standardized)                | Varies per database                |
| **Examples**      | PostgreSQL, MySQL, Oracle         | MongoDB, Cassandra, DynamoDB, Redis|
| **Best For**      | Transactions, complex queries     | High scale, flexible data, speed   |

**Decision Flowchart:**
```
                          ┌─────────────────────────┐
                          │ What does your app need? │
                          └────────────┬────────────┘
                                       │
                    ┌──────────────────┬┴┬──────────────────┐
                    ▼                  ▼ ▼                  ▼
          ┌─────────────┐   ┌──────────────┐    ┌──────────────────┐
          │Need ACID     │   │Need flexible  │    │Need massive write│
          │transactions? │   │schema?        │    │throughput?       │
          │              │   │              │    │                  │
          │ YES → SQL    │   │YES → Document│    │YES → Column-    │
          │ (Postgres,   │   │   (MongoDB,  │    │     Family      │
          │  MySQL)      │   │    CouchDB)  │    │  (Cassandra,    │
          └──────────────┘   └──────────────┘    │   HBase)        │
                                                  └──────────────────┘
                    ┌──────────────────┐    ┌──────────────────┐
                    │Need relationship │    │Need simple       │
                    │traversal?        │    │key-value lookup? │
                    │                  │    │                  │
                    │YES → Graph DB   │    │YES → Key-Value   │
                    │ (Neo4j,         │    │  (Redis,         │
                    │  Amazon Neptune)│    │   DynamoDB)      │
                    └──────────────────┘    └──────────────────┘
```

### Types of NoSQL

**Key-Value Store** (Redis, DynamoDB, etcd)
```
┌──────────────────────────────┐
│  KEY          │  VALUE       │
├──────────────────────────────┤
│  user:1001    │  {json blob} │
│  session:abc  │  {token...}  │
│  config:app   │  {settings}  │
└──────────────────────────────┘

Use: Session store, cache, leaderboard, config store
Strength: O(1) lookups, extremely fast
Weakness: No complex queries, no relationships
```

**Document Store** (MongoDB, CouchDB, Firestore)
```
┌────────────────────────────────────────┐
│  Collection: users                      │
│  ┌──────────────────────────────────┐  │
│  │ { _id: "1001",                   │  │
│  │   name: "Alice",                 │  │
│  │   email: "alice@example.com",    │  │
│  │   address: {                     │  │
│  │     city: "Seattle",             │  │
│  │     zip: "98101"                 │  │
│  │   },                             │  │
│  │   orders: [101, 102, 103]        │  │
│  │ }                                 │  │
│  └──────────────────────────────────┘  │
└────────────────────────────────────────┘

Use: User profiles, product catalog, CMS content
Strength: Flexible schema, nest related data, easy to develop
Weakness: No joins (denormalize or multiple queries)
```

**Column-Family Store** (Cassandra, HBase, ScyllaDB)
```
┌──────────────────────────────────────────────────────┐
│  Row Key    │ Column Family: info    │ CF: metrics   │
├─────────────┼────────────────────────┼───────────────┤
│  sensor:001 │ name:"temp_1"         │ val_1: 23.5   │
│             │ location:"building_A" │ val_2: 24.1   │
│             │                       │ val_3: 23.8   │
├─────────────┼────────────────────────┼───────────────┤
│  sensor:002 │ name:"humid_1"        │ val_1: 65.2   │
│             │ location:"building_B" │ val_2: 66.0   │
└─────────────┴────────────────────────┴───────────────┘

Use: Time-series, analytics, messaging (write-heavy)
Strength: Massive write throughput, horizontal scaling
Weakness: Limited query patterns, no ad-hoc queries
```

**Graph Database** (Neo4j, Amazon Neptune, JanusGraph)
```
        ┌───────┐  FOLLOWS  ┌───────┐
        │ Alice │──────────►│  Bob  │
        └───┬───┘           └───┬───┘
            │                   │
         LIKES              FOLLOWS
            │                   │
            ▼                   ▼
        ┌───────┐           ┌───────┐
        │Post:42│◄──WROTE───│Charlie│
        └───────┘           └───────┘

Use: Social networks, recommendations, fraud detection, knowledge graphs
Strength: Traverse relationships in O(1) per hop
Weakness: Not great for non-relationship queries
```

### ACID vs BASE

```
┌──────────────────────────────────────────────────────────────────┐
│  ACID (SQL)                     │  BASE (NoSQL)                  │
│                                 │                                │
│  A - Atomicity                  │  BA - Basically Available      │
│      All or nothing             │       System always responds   │
│                                 │                                │
│  C - Consistency                │  S  - Soft State               │
│      Valid state transitions    │       State may change over    │
│      only                       │       time (even without input)│
│                                 │                                │
│  I - Isolation                  │  E  - Eventually Consistent    │
│      Concurrent txns don't      │       Given enough time, all   │
│      interfere                  │       nodes converge           │
│                                 │                                │
│  D - Durability                 │                                │
│      Committed = permanent      │                                │
└──────────────────────────────────────────────────────────────────┘
```

### Indexing

```
WITHOUT INDEX (Full Table Scan):
┌────┬────┬────┬────┬────┬────┬────┬────┐
│ R1 │ R2 │ R3 │ R4 │ R5 │ R6 │ R7 │ R8 │  Scan ALL rows → O(n)
└────┴────┴────┴────┴────┴────┴────┴────┘

WITH B-TREE INDEX:
              ┌───┐
              │ 50│
           ┌──┴───┴──┐
           ▼         ▼
         ┌───┐     ┌───┐
         │25 │     │ 75│
        ┌┴─┬─┘   ┌─┴┬──┘
        ▼  ▼     ▼  ▼
      [10,20] [30,40] [60,70] [80,90]     → O(log n)

WITH HASH INDEX:
  hash("alice") → bucket 3 → record pointer → O(1)
  (exact match only, no range queries)
```

| Index Type       | Best For                    | Limitation                      |
|------------------|-----------------------------|---------------------------------|
| **B-Tree**       | Range queries, sorting      | Slower writes (tree maintenance) |
| **Hash**         | Exact match lookups         | No range queries                |
| **Composite**    | Multi-column queries        | Column order matters!           |
| **Full-text**    | Text search                 | Storage overhead                |
| **Geospatial**   | Location queries            | Specialized use case            |

**When to index:**
- Columns used in WHERE, JOIN ON, ORDER BY, GROUP BY
- High cardinality columns (many unique values)

**When NOT to index:**
- Small tables (full scan is fast enough)
- High-write tables (index maintenance overhead)
- Low-cardinality columns (e.g., boolean, gender)
- Columns rarely used in queries

**Composite index ordering:**
```
CREATE INDEX idx ON orders(user_id, created_at);

✓ WHERE user_id = 5                         (uses index)
✓ WHERE user_id = 5 AND created_at > '...'  (uses index)
✗ WHERE created_at > '...'                  (cannot use — leftmost prefix rule)
```

### Normalization vs Denormalization

```
NORMALIZED (3NF):                   DENORMALIZED:
┌─────────────┐                    ┌──────────────────────────────┐
│ users       │                    │ orders                        │
│ id │ name   │                    │ id │ user_name │ product_name│
├────┼────────┤                    │    │           │ price       │
│ 1  │ Alice  │                    │    │ (copied)  │ (copied)    │
└────┴────────┘                    └──────────────────────────────┘
       │
       │ foreign key               1 query to get everything
       ▼                           but data may go out of sync
┌──────────────────┐
│ orders           │
│ id │ user_id │...│               Write: update user name → must
└──────────────────┘                       update ALL order rows
3 tables, JOINs needed
but single source of truth
```

| Aspect          | Normalization              | Denormalization                  |
|-----------------|----------------------------|----------------------------------|
| **Read Speed**  | Slower (JOINs needed)      | Faster (data co-located)         |
| **Write Speed** | Faster (update one place)  | Slower (update many copies)      |
| **Storage**     | Less (no duplication)      | More (duplicated data)           |
| **Consistency** | Strong (single source)     | Risk of inconsistency            |
| **Best For**    | OLTP, transactional apps   | Read-heavy, analytics, NoSQL     |

### Replication

```
MASTER-SLAVE (Single Leader):

           Writes
             │
             ▼
         ┌────────┐
         │ MASTER │  ──── Single point for writes
         │  (RW)  │
         └───┬────┘
             │ replication (async or sync)
       ┌─────┼─────┐
       ▼     ▼     ▼
   ┌──────┐┌──────┐┌──────┐
   │SLAVE ││SLAVE ││SLAVE │  ──── Handle reads
   │ (R)  ││ (R)  ││ (R)  │
   └──────┘└──────┘└──────┘
              ▲
           Reads (distributed)


MASTER-MASTER (Multi-Leader):

   ┌────────┐  sync/async  ┌────────┐
   │MASTER 1│◄────────────►│MASTER 2│
   │  (RW)  │              │  (RW)  │
   └───┬────┘              └───┬────┘
       │                       │
   ┌───┴──┐                ┌───┴──┐
   │SLAVE │                │SLAVE │
   │ (R)  │                │ (R)  │
   └──────┘                └──────┘

   + Multi-region writes
   - Conflict resolution needed (last-write-wins, merge, CRDT)
```

| Replication Type | Consistency    | Latency   | Data Safety              |
|-----------------|----------------|-----------|--------------------------|
| **Synchronous** | Strong         | Higher    | No data loss             |
| **Asynchronous**| Eventual       | Lower     | Risk of data loss on crash|
| **Semi-sync**   | Between both   | Medium    | At least 1 replica is sync|

**Replication lag**: Time between write on master and availability on slave.
Can cause issues: user writes, immediately reads from slave → stale data.
Solutions: read-your-writes consistency, reading from master after writes.

### Sharding / Partitioning

```
┌────────────────────────────────────────────────┐
│              SHARD ROUTER / PROXY               │
└──────┬──────────────┬──────────────┬────────────┘
       │              │              │
       ▼              ▼              ▼
  ┌─────────┐   ┌─────────┐   ┌─────────┐
  │ Shard 1 │   │ Shard 2 │   │ Shard 3 │
  │  A - H  │   │  I - P  │   │  Q - Z  │
  │ 100GB   │   │ 100GB   │   │ 100GB   │
  └─────────┘   └─────────┘   └─────────┘

  Total: 300GB spread across 3 machines
```

**Sharding Strategies:**

| Strategy       | How                             | Pros                    | Cons                     |
|----------------|---------------------------------|-------------------------|--------------------------|
| **Hash-based** | hash(key) % N                   | Even distribution       | Hard to add shards       |
| **Range-based**| A-H → shard1, I-P → shard2     | Range queries easy      | Hotspots possible        |
| **Directory**  | Lookup table: key → shard       | Flexible                | Lookup table = bottleneck|
| **Geo-based**  | US → shard1, EU → shard2       | Data locality           | Uneven distribution      |

**Challenges:**
- **Cross-shard queries**: JOINs across shards are expensive/impossible
- **Resharding**: Adding shards requires data migration (consistent hashing helps)
- **Hotspots**: Popular keys overload one shard (e.g., celebrity user)
- **Referential integrity**: No foreign keys across shards

---

## 6. CAP Theorem

```
              Consistency (C)
                  /\
                 /  \
                / CP \
               /      \
              / MongoDB\
             / HBase    \
            / Redis      \
           / ZooKeeper    \
          /________________\
         /                  \
        /   PICK 2 OF 3     \
       /   (during network   \
      /     partition)        \
     /________________________\
    /                          \
Availability (A) ────────── Partition
    \         AP          / Tolerance (P)
     \ Cassandra         /
      \ DynamoDB        /
       \ CouchDB       /
        \______________/

Note: In a distributed system, P is mandatory.
So the real choice is: CP or AP
```

**The three guarantees:**
- **C (Consistency)**: Every read receives the most recent write or an error
- **A (Availability)**: Every request gets a (non-error) response, but no guarantee it's the most recent data
- **P (Partition Tolerance)**: System continues to operate despite network partitions between nodes

**Why P is mandatory:** Network failures WILL happen in distributed systems. You can't opt out.

| Category | Systems                          | Behavior During Partition              |
|----------|----------------------------------|----------------------------------------|
| **CP**   | MongoDB, HBase, Redis, ZooKeeper | Rejects requests to stay consistent    |
| **AP**   | Cassandra, DynamoDB, CouchDB     | Serves possibly stale data to stay up  |
| **CA**   | Traditional RDBMS (single node)  | Not distributed → P not applicable     |

### PACELC Theorem (Extension of CAP)

```
If there is a Partition (P):
  → Choose Availability (A) or Consistency (C)

Else (E) — normal operation:
  → Choose Latency (L) or Consistency (C)

Examples:
  DynamoDB:  PA/EL  — Available during partition, low latency normally
  MongoDB:   PC/EC  — Consistent always, even at cost of latency
  Cassandra: PA/EL  — Available + low latency, eventual consistency
```

### Consistency Patterns

| Pattern              | Description                                      | Example              |
|----------------------|--------------------------------------------------|----------------------|
| **Strong**           | Read always returns latest write                 | Bank balance         |
| **Eventual**         | Read may return stale, but converges over time   | Social media likes   |
| **Causal**           | If A causes B, everyone sees A before B          | Comment threads      |
| **Read-your-writes** | User always sees their own writes immediately    | Profile update       |
| **Monotonic reads**  | Once you see a value, you never see older value  | Message history      |

---

## 7. Consistent Hashing (DETAILED)

### Problem with Naive Modulo

```
3 servers: hash(key) % 3

  hash("user_1") % 3 = 0  → Server 0
  hash("user_2") % 3 = 1  → Server 1
  hash("user_3") % 3 = 2  → Server 2
  hash("user_4") % 3 = 0  → Server 0

Now ADD Server 3 (total = 4):   hash(key) % 4

  hash("user_1") % 4 = 1  → Server 1  ← MOVED!
  hash("user_2") % 4 = 2  → Server 2  ← MOVED!
  hash("user_3") % 4 = 3  → Server 3  ← MOVED!
  hash("user_4") % 4 = 0  → Server 0  (same)

  ~75% of keys are remapped!  This is terrible for caches.
```

### Consistent Hashing Ring

```
  Hash Space: 0 ────────────────────────────────► 2^32
  Mapped to a ring (0 wraps around to 2^32):

                    0° / 360°
                     S1
                  ╱      ╲
               K4          K1
             ╱                ╲
           S4                   S2  (90°)
             ╲                ╱
               K3          K2
                  ╲      ╱
                     S3
                    180°

  Rule: Each key is assigned to the FIRST server
        found clockwise from its position on the ring.

  K1 → S2  (next server clockwise)
  K2 → S3
  K3 → S3
  K4 → S1
```

### Adding a Server

```
  Add S5 between S1 and S2:

                    0°
                     S1
                  ╱      ╲
               K4      *** S5 ***  (45°)
             ╱          K1   ╲
           S4                   S2  (90°)
             ╲                ╱
               K3          K2
                  ╲      ╱
                     S3
                    180°

  Only K1 moves! (from S2 to S5)
  All other keys stay on their current server.

  On average: only K/N keys move (K=keys, N=servers)
  vs modulo: ~(N-1)/N keys move ≈ almost all
```

### Virtual Nodes

```
Problem: With few physical servers, distribution is uneven.

Solution: Each physical server → 100-200 virtual nodes on the ring.

               0°
            S1_v1
          ╱        ╲
       S2_v3      S1_v2
      ╱              ╲
   S3_v2              S2_v1
      ╲              ╱
       S1_v3      S3_v1
          ╲        ╱
            S2_v2
              180°

  S1 owns: S1_v1, S1_v2, S1_v3 → ~33% of ring
  S2 owns: S2_v1, S2_v2, S2_v3 → ~33% of ring
  S3 owns: S3_v1, S3_v2, S3_v3 → ~33% of ring

  More virtual nodes → more even distribution
```

**Used by:** Cassandra, DynamoDB, Akamai CDN, Discord, Memcached, load balancers

---

## 8. Message Queues & Event Streaming

### Synchronous vs Asynchronous Communication

```
SYNCHRONOUS:                        ASYNCHRONOUS:
┌─────┐  request  ┌─────┐          ┌─────┐  msg   ┌───────┐  msg  ┌─────┐
│  A  │──────────►│  B  │          │  A  │───────►│ QUEUE │──────►│  B  │
│     │◄──────────│     │          │     │        │       │       │     │
│     │  response │     │          └─────┘        └───────┘       └─────┘
└─────┘           └─────┘           A continues      Decoupled!
                                    immediately.     B processes
  A is BLOCKED                      Doesn't wait     when ready.
  until B responds.                 for B.
  If B is slow → A is slow.        If B is down → message waits in queue.
```

### Message Queue Patterns

**Point-to-Point (Work Queue)**
```
                        ┌────────────┐
Producer ──msg──►       │            │  ──msg──► Consumer 1
Producer ──msg──►       │   QUEUE    │  ──msg──► Consumer 2
Producer ──msg──►       │            │  ──msg──► Consumer 3
                        └────────────┘
Each message delivered to EXACTLY ONE consumer.
Consumers compete for messages. Good for task distribution.
```

**Publish/Subscribe**
```
                        ┌────────────┐  ──copy──► Subscriber 1
Publisher ──msg──►      │   TOPIC    │  ──copy──► Subscriber 2
                        │            │  ──copy──► Subscriber 3
                        └────────────┘
Each message delivered to ALL subscribers.
Good for event broadcasting, notifications.
```

### Kafka Architecture

```
┌───────────────────── Kafka Cluster ─────────────────────────┐
│                                                              │
│  ┌───────────┐     ┌───────────┐     ┌───────────┐         │
│  │ Broker 1  │     │ Broker 2  │     │ Broker 3  │         │
│  │           │     │           │     │           │         │
│  │ ┌───────┐ │     │ ┌───────┐ │     │ ┌───────┐ │         │
│  │ │Topic A│ │     │ │Topic A│ │     │ │Topic A│ │         │
│  │ │ P0    │ │     │ │ P1    │ │     │ │ P2    │ │         │
│  │ │(leader)│ │     │ │(leader)│ │     │ │(leader)│ │         │
│  │ └───────┘ │     │ └───────┘ │     │ └───────┘ │         │
│  │ ┌───────┐ │     │ ┌───────┐ │     │           │         │
│  │ │P1     │ │     │ │P0     │ │     │           │         │
│  │ │(replica)│ │     │ │(replica)│ │     │           │         │
│  │ └───────┘ │     │ └───────┘ │     │           │         │
│  └───────────┘     └───────────┘     └───────────┘         │
│                                                              │
└──────────────────────────────────────────────────────────────┘
       ▲                                       │
  ┌────┴──────┐                        ┌───────┴────────┐
  │ Producers │                        │ Consumer Group │
  │ (write)   │                        │ C1  C2  C3     │
  └───────────┘                        │ P0  P1  P2     │
                                       └────────────────┘
                                       Each partition assigned
                                       to exactly one consumer
                                       in a consumer group.
```

**Key Kafka Concepts:**
- **Topic**: Named stream of messages (like a table)
- **Partition**: Ordered, immutable sequence within a topic. Unit of parallelism.
- **Consumer Group**: Set of consumers that share partitions. Each partition → 1 consumer.
- **Offset**: Position of a message within a partition. Consumer tracks offset.
- **Replication Factor**: Number of copies of each partition (typically 3)

### Delivery Semantics

| Semantic          | Description                              | How                          | Use Case              |
|-------------------|------------------------------------------|------------------------------|-----------------------|
| **At-most-once**  | Message may be lost, never duplicated    | Fire and forget              | Metrics, logs         |
| **At-least-once** | Message never lost, may be duplicated    | Retry + ack                  | Most applications     |
| **Exactly-once**  | Message delivered exactly once           | Idempotency + transactions   | Payments, orders      |

### Kafka vs SQS vs RabbitMQ

| Feature          | Kafka                  | AWS SQS              | RabbitMQ                |
|------------------|------------------------|----------------------|-------------------------|
| **Model**        | Distributed log        | Managed queue        | Message broker          |
| **Ordering**     | Per partition          | FIFO queues only     | Per queue               |
| **Retention**    | Configurable (days)    | 14 days max          | Until consumed          |
| **Throughput**   | Millions/sec           | Thousands/sec        | Tens of thousands/sec   |
| **Replay**       | Yes (re-read offsets)  | No                   | No                      |
| **Managed**      | Confluent / MSK        | Fully managed        | Self-hosted / CloudAMQP |
| **Best For**     | Event streaming, logs  | Simple decoupling    | Complex routing         |

### Event Sourcing & CQRS

```
TRADITIONAL:                      EVENT SOURCING:
┌─────────┐                      ┌─────────────────────────────────┐
│ Account │                      │ Event Store                      │
│ bal: 70 │  (current state)     │ 1. AccountCreated(bal=100)       │
└─────────┘                      │ 2. Withdrawn(amt=30)             │
                                 │ 3. Deposited(amt=50)             │
  Lost history!                  │ 4. Withdrawn(amt=50)             │
                                 │ Current state = replay events    │
                                 │ 100 - 30 + 50 - 50 = 70         │
                                 └─────────────────────────────────┘

CQRS (Command Query Responsibility Segregation):
┌───────────┐                    ┌───────────┐
│  COMMAND  │──write──►DB (write)│   QUERY   │──read──►DB (read, denormalized)
│  Service  │         model      │  Service  │         optimized for reads
└───────────┘                    └───────────┘
              Sync via events ──────►
```

### Saga Pattern

**Choreography (event-driven, no coordinator):**
```
┌────────┐  OrderCreated  ┌─────────┐  PaymentDone  ┌──────────┐
│ Order  │───────────────►│ Payment │───────────────►│ Shipping │
│Service │                │ Service │                │ Service  │
└────────┘                └─────────┘                └──────────┘
     ▲                         │
     │     PaymentFailed       │
     └─────────────────────────┘  (compensating action: cancel order)
```

**Orchestration (central coordinator):**
```
                    ┌──────────────┐
                    │  SAGA        │
                    │ ORCHESTRATOR │
                    └──┬───┬───┬──┘
                       │   │   │
            step 1     │   │   │  step 3
                       ▼   │   ▼
               ┌────────┐  │  ┌──────────┐
               │ Order  │  │  │ Shipping │
               │Service │  │  │ Service  │
               └────────┘  │  └──────────┘
                           │ step 2
                           ▼
                    ┌─────────┐
                    │ Payment │
                    │ Service │
                    └─────────┘

Orchestrator controls flow and handles compensation.
```

| Aspect         | Choreography               | Orchestration                 |
|----------------|----------------------------|-------------------------------|
| **Coupling**   | Loose                      | Tighter (through orchestrator)|
| **Complexity** | Complex with many services | Centralized, easier to follow |
| **Failure**    | Harder to debug            | Easier to debug               |
| **Scalability**| Better                     | Orchestrator can be bottleneck|

---

## 9. API Design

### REST

**HTTP Methods:**

| Method   | Action          | Idempotent? | Safe? | Example                     |
|----------|-----------------|-------------|-------|-----------------------------|
| GET      | Read resource   | Yes         | Yes   | GET /users/123              |
| POST     | Create resource | No          | No    | POST /users                 |
| PUT      | Replace resource| Yes         | No    | PUT /users/123              |
| PATCH    | Partial update  | No*         | No    | PATCH /users/123            |
| DELETE   | Delete resource | Yes         | No    | DELETE /users/123           |

**HTTP Status Codes Cheat Sheet:**

| Code | Name                  | When To Use                               |
|------|-----------------------|-------------------------------------------|
| 200  | OK                    | Successful GET, PUT, PATCH                |
| 201  | Created               | Successful POST (resource created)        |
| 204  | No Content            | Successful DELETE (nothing to return)     |
| 400  | Bad Request           | Invalid input, malformed JSON             |
| 401  | Unauthorized          | Missing or invalid authentication         |
| 403  | Forbidden             | Authenticated but not authorized          |
| 404  | Not Found             | Resource doesn't exist                    |
| 409  | Conflict              | Resource state conflict (duplicate)       |
| 429  | Too Many Requests     | Rate limit exceeded                       |
| 500  | Internal Server Error | Unexpected server error                   |
| 503  | Service Unavailable   | Server overloaded or in maintenance       |

**RESTful URL Design:**
```
/api/v1/users                    ← list users
/api/v1/users/{id}               ← specific user
/api/v1/users/{id}/posts         ← user's posts
/api/v1/users/{id}/posts/{pid}   ← specific post of a user

Filtering: /api/v1/posts?status=published&sort=created_at&order=desc
```

### REST vs GraphQL vs gRPC

| Dimension        | REST                    | GraphQL                  | gRPC                      |
|------------------|-------------------------|--------------------------|---------------------------|
| **Protocol**     | HTTP/1.1 (usually)      | HTTP/1.1                 | HTTP/2                    |
| **Format**       | JSON                    | JSON                     | Protocol Buffers (binary) |
| **Schema**       | OpenAPI/Swagger          | Strong type system       | .proto file (strict)      |
| **Over-fetching**| Common problem           | Solved (pick fields)     | N/A (defined messages)    |
| **Under-fetching**| Multiple requests       | Single query             | Multiple calls            |
| **Streaming**    | Not native               | Subscriptions            | Bidirectional streaming   |
| **Performance**  | Good                    | Good                     | Excellent (binary)        |
| **Learning Curve**| Low                    | Medium                   | Medium-High               |
| **Best For**     | Public APIs, CRUD       | Mobile apps, BFF         | Internal microservices    |

### Pagination

```
OFFSET-BASED:
GET /api/v1/posts?page=2&limit=20

  Page 1: rows 1-20
  Page 2: rows 21-40   ← SKIP 20, TAKE 20
  Page 3: rows 41-60

  Problem: OFFSET 100000 → DB scans and discards 100K rows. SLOW.
  Problem: If new items inserted, pages shift → duplicates/skips.

CURSOR-BASED:
GET /api/v1/posts?cursor=eyJpZCI6MTAwfQ&limit=20

  Response: { data: [...], next_cursor: "eyJpZCI6MTIwfQ" }

  Cursor encodes: last seen ID (or timestamp)
  DB query: WHERE id > 100 LIMIT 20  ← always fast, uses index

  + Consistent, performant for large datasets
  - Can't jump to arbitrary page
```

### Idempotency

```
Problem:
  Client ──POST /orders──► Server (processes, but response lost)
  Client ──POST /orders──► Server (retries → DUPLICATE ORDER!)

Solution: Idempotency Key
  Client ──POST /orders──► Server
           Header: Idempotency-Key: abc-123

  Server checks: "Have I seen abc-123 before?"
    YES → return cached response (don't process again)
    NO  → process, store result keyed by abc-123, return response
```

### Rate Limiting

```
TOKEN BUCKET:
  Bucket capacity: 10 tokens
  Refill rate: 2 tokens/second

  ┌────────────────┐
  │ ●●●●●●●●●●    │  10 tokens (full)
  └────────────────┘
  Request arrives → consume 1 token
  ┌────────────────┐
  │ ●●●●●●●●●     │  9 tokens
  └────────────────┘
  ...
  ┌────────────────┐
  │                │  0 tokens → 429 Too Many Requests
  └────────────────┘
  After 1 second → 2 tokens refilled

SLIDING WINDOW:
  Window: 1 minute, limit: 100 requests
  Track timestamps of each request in the window.
  Count requests in [now - 60s, now].
  If count ≥ 100 → reject.
```

---

## 10. CDN (Content Delivery Network)

```
WITHOUT CDN:                             WITH CDN:
                                                      ┌──────────┐
                                                      │  Origin  │
                                                      │  Server  │
                                                      │ (source) │
                                                      └────┬─────┘
                                                           │
                                          ┌────────────────┼────────────────┐
All users ────────────► Origin            │                │                │
  US: 200ms              Server      ┌────┴────┐     ┌────┴────┐     ┌────┴────┐
  EU: 300ms                          │ Edge US │     │ Edge EU │     │Edge Asia│
  Asia: 400ms                        │  (PoP)  │     │  (PoP)  │     │  (PoP)  │
                                     └────┬────┘     └────┬────┘     └────┬────┘
                                          │                │                │
                                      US Users         EU Users        Asia Users
                                       ~20ms            ~20ms           ~20ms
```

**Push CDN vs Pull CDN:**

| Aspect        | Push CDN                           | Pull CDN                           |
|---------------|------------------------------------|------------------------------------|
| **How**       | Origin pushes content to edges     | Edge pulls from origin on first request |
| **Control**   | Full control over what's cached    | Automatic, on-demand               |
| **Best For**  | Static content, known assets       | Dynamic content, large catalogs    |
| **Staleness** | You manage updates                 | TTL-based, may serve stale briefly |
| **Examples**  | Pre-deploy static assets           | Most CDN default behavior          |

**Cache Headers:**
- `Cache-Control: max-age=3600` — Cache for 1 hour
- `Cache-Control: no-cache` — Revalidate with origin before using cached copy
- `Cache-Control: no-store` — Never cache (sensitive data)
- `ETag: "abc123"` — Content hash. Client sends `If-None-Match` → 304 Not Modified if same.

**CDN Use Cases:**
- Static assets (JS, CSS, images, fonts)
- Video streaming (Netflix Open Connect = custom CDN)
- API response caching (with short TTL)
- DDoS protection (absorb traffic at edge)

---

## 11. Proxies

```
FORWARD PROXY:                          REVERSE PROXY:

┌────────┐     ┌───────┐     ┌────────┐     ┌────────┐     ┌─────────┐     ┌────────┐
│ Client │────►│Forward│────►│ Server │     │ Client │────►│ Reverse │────►│Server 1│
│        │     │ Proxy │     │        │     │        │     │  Proxy  │────►│Server 2│
└────────┘     └───────┘     └────────┘     └────────┘     └─────────┘────►│Server 3│
                                                                           └────────┘
Client KNOWS about proxy              Client does NOT know about backend servers
Server does NOT know client            Server does NOT know client directly

Use Cases:                             Use Cases:
- Privacy/anonymity                    - Load balancing
- Content filtering (corporate)        - SSL termination
- Bypass restrictions                  - Caching
- Caching                             - Security (WAF, DDoS)
                                      - Compression
```

### API Gateway vs Reverse Proxy vs Load Balancer

| Feature             | Load Balancer    | Reverse Proxy      | API Gateway             |
|---------------------|------------------|--------------------|-------------------------|
| **Primary Job**     | Distribute traffic| Forward requests  | Manage API lifecycle    |
| **L4/L7**           | L4 or L7         | L7                 | L7                      |
| **SSL Termination** | Some             | Yes                | Yes                     |
| **Auth**            | No               | Basic              | Yes (OAuth, JWT, API keys)|
| **Rate Limiting**   | No               | Basic              | Yes (per-client)        |
| **Request Transform**| No              | Some               | Yes (header inject, body)|
| **Aggregation**     | No               | No                 | Yes (merge responses)   |
| **Analytics**        | Basic            | Basic              | Rich (per-API metrics)  |
| **Examples**         | AWS NLB, HAProxy | Nginx, Envoy       | Kong, AWS API Gateway   |

In practice, they often overlap. Nginx can be all three.

---

## 12. Communication Protocols

### DNS Resolution

```
User types "www.example.com" in browser:

┌─────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ Browser │───►│ OS DNS   │───►│ Router   │───►│ ISP DNS  │
│  Cache  │    │  Cache   │    │  Cache   │    │ Resolver │
└─────────┘    └──────────┘    └──────────┘    └────┬─────┘
  (seconds)     (minutes)      (minutes)            │
                                                    │ miss
                                              ┌─────┴──────┐
                                              │ Root DNS   │  "Who handles .com?"
                                              │ (13 global)│
                                              └─────┬──────┘
                                                    │
                                              ┌─────┴──────┐
                                              │ TLD DNS    │  "Who handles example.com?"
                                              │ (.com)     │
                                              └─────┬──────┘
                                                    │
                                              ┌─────┴──────────┐
                                              │ Authoritative  │  "example.com = 93.184.216.34"
                                              │ DNS Server     │
                                              └────────────────┘

IP address returned and cached at each level.
```

### HTTP/1.1 vs HTTP/2 vs HTTP/3

| Feature             | HTTP/1.1            | HTTP/2              | HTTP/3              |
|---------------------|---------------------|---------------------|---------------------|
| **Transport**       | TCP                 | TCP                 | QUIC (UDP-based)    |
| **Multiplexing**    | No (1 req per conn) | Yes (streams)       | Yes (streams)       |
| **Head-of-line**    | Yes (blocking)      | TCP level only      | No (per-stream)     |
| **Header Compress** | No                  | HPACK               | QPACK               |
| **Server Push**     | No                  | Yes                 | Yes                 |
| **Connection Setup**| TCP + TLS (2-3 RTT) | TCP + TLS (2-3 RTT) | 0-1 RTT             |
| **Adoption**        | Universal           | ~50% of web         | Growing              |

### Real-time Communication Patterns

```
SHORT POLLING:
Client ──GET──► Server   (every 5 seconds)
Client ◄──200── Server   (empty or data)
Client ──GET──► Server   (5 seconds later)
Client ◄──200── Server

LONG POLLING:
Client ──GET──► Server   (server HOLDS connection)
                         (waits until data available or timeout ~30s)
Client ◄──200── Server   (data arrives!)
Client ──GET──► Server   (immediately re-connect)

WEBSOCKET:
Client ──HTTP Upgrade──► Server
Client ◄═══════════════► Server   (persistent, bidirectional, full-duplex)
         real-time data both ways

SSE (Server-Sent Events):
Client ──GET──► Server
Client ◄──────── Server   (continuous stream, server pushes)
Client ◄──────── Server   (one-directional: server → client only)
```

| Pattern         | Latency   | Overhead   | Direction      | Use Case                      |
|-----------------|-----------|------------|----------------|-------------------------------|
| **Short Poll**  | High      | Very High  | Client → Server| Simple dashboards, legacy     |
| **Long Poll**   | Medium    | Medium     | Server → Client| Chat (fallback), notifications|
| **WebSocket**   | Very Low  | Low        | Bidirectional  | Chat, gaming, live collab     |
| **SSE**         | Low       | Low        | Server → Client| Live feeds, stock tickers     |

---

## 13. Microservices

### Monolith vs Microservices

```
MONOLITH:                             MICROSERVICES:
┌──────────────────────────┐         ┌──────┐  ┌──────┐  ┌──────┐
│      Single Codebase     │         │ User │  │Order │  │ Pay  │
│                          │         │ Svc  │  │ Svc  │  │ Svc  │
│  ┌──────┐ ┌──────┐      │         │ Node │  │ Java │  │  Go  │
│  │Users │ │Orders│      │         └──┬───┘  └──┬───┘  └──┬───┘
│  │      │ │      │      │            │         │         │
│  └──┬───┘ └──┬───┘      │         ┌──┴───┐  ┌──┴───┐  ┌──┴───┐
│     │        │           │         │ DB 1 │  │ DB 2 │  │ DB 3 │
│  ┌──┴────────┴───┐      │         │Postgr│  │Mongo │  │Redis │
│  │  SINGLE DB    │      │         └──────┘  └──────┘  └──────┘
│  └───────────────┘      │
└──────────────────────────┘         Each service: own DB, own deploy,
 One deploy, one language             own language, own team
```

| Dimension         | Monolith                     | Microservices                   |
|-------------------|------------------------------|---------------------------------|
| **Deployment**    | All or nothing               | Independent per service         |
| **Scaling**       | Scale everything together    | Scale individual services       |
| **Tech Stack**    | One language/framework       | Polyglot (best tool per job)    |
| **Team Structure**| Feature teams cross modules  | Team owns a service end-to-end  |
| **Complexity**    | Simple initially             | Complex (networking, observability)|
| **Data**          | Shared database              | Database per service            |
| **Testing**       | Easier end-to-end            | Harder (contract testing)       |
| **Debugging**     | Stack trace                  | Distributed tracing             |
| **Best For**      | Early-stage, small teams     | Large orgs, high scale          |

### API Gateway

```
┌────────┐         ┌─────────────────────────────────────┐
│        │         │           API GATEWAY                │
│ Mobile │────────►│                                     │
│  App   │         │  ┌─────────┐  ┌──────────────────┐ │
│        │         │  │  Auth   │  │  Rate Limiting   │ │
└────────┘         │  └─────────┘  └──────────────────┘ │
                   │  ┌─────────┐  ┌──────────────────┐ │
┌────────┐         │  │ Routing │  │  Request          │ │
│  Web   │────────►│  │  Rules  │  │  Aggregation     │ │
│  App   │         │  └─────────┘  └──────────────────┘ │
│        │         │  ┌─────────┐  ┌──────────────────┐ │
└────────┘         │  │Logging  │  │  Response Cache  │ │
                   │  └─────────┘  └──────────────────┘ │
                   └──────┬──────────┬──────────┬───────┘
                          │          │          │
                     ┌────┴──┐  ┌───┴───┐  ┌───┴────┐
                     │ User  │  │ Order │  │Payment │
                     │  Svc  │  │  Svc  │  │  Svc   │
                     └───────┘  └───────┘  └────────┘
```

**API Gateway responsibilities:**
- **Routing**: /users → User Service, /orders → Order Service
- **Authentication/Authorization**: Validate JWT, API keys before forwarding
- **Rate limiting**: Per-client or per-endpoint limits
- **Request aggregation**: Combine multiple service calls into one response
- **Protocol translation**: REST → gRPC, HTTP → WebSocket
- **Caching**: Short-lived response cache
- **Logging/Monitoring**: Centralized request logging

### Circuit Breaker Pattern

```
                ┌──────────────────────────────────────────────┐
                │          CIRCUIT BREAKER STATES               │
                │                                              │
                │   ┌──────────┐  failure threshold  ┌──────┐ │
                │   │  CLOSED  │────────────────────►│ OPEN │ │
                │   │ (normal) │                     │(fail)│ │
                │   └────┬─────┘                     └──┬───┘ │
                │        ▲                              │     │
                │        │                         timeout    │
                │        │   success                    │     │
                │        │                              ▼     │
                │   ┌────┴──────┐                  ┌────────┐ │
                │   │           │◄─────────────────│  HALF  │ │
                │   │           │                  │  OPEN  │ │
                │   └───────────┘    failure       │ (test) │ │
                │                   ┌──────────────┤        │ │
                │                   │              └────────┘ │
                │                   ▼                         │
                │              ┌──────┐                       │
                │              │ OPEN │ (back to open)        │
                │              └──────┘                       │
                └──────────────────────────────────────────────┘

CLOSED: Requests flow normally. Count failures.
        If failures exceed threshold → switch to OPEN.

OPEN:   All requests immediately fail (fast-fail).
        Return fallback/error. Don't call downstream.
        After timeout → switch to HALF-OPEN.

HALF-OPEN: Allow ONE test request through.
           If success → CLOSED (recovered!)
           If failure → OPEN (still broken)
```

**Benefits:**
- Prevents cascading failures across services
- Gives failing service time to recover
- Fast-fail instead of slow timeout
- Can return fallback/cached response while open

**Libraries:** Hystrix (Java), Resilience4j (Java), Polly (.NET), opossum (Node.js)

---

## 14. Distributed Systems

### Consensus: Raft Protocol

```
Leader Election:
┌────────┐   ┌────────┐   ┌────────┐
│Node A  │   │Node B  │   │Node C  │
│Follower│   │Follower│   │Follower│
└────┬───┘   └────┬───┘   └────┬───┘
     │ timeout!   │            │
     │ (no heartbeat from leader)
     ▼            │            │
┌────────┐        │            │
│Node A  │──vote──►            │
│Candidate│──vote─────────────►│
└────┬───┘        │            │
     │       ◄──yes──          │
     │            │       ◄──yes──
     ▼
┌────────┐   ┌────────┐   ┌────────┐
│Node A  │──►│Node B  │   │Node C  │
│ LEADER │   │Follower│   │Follower│
└────────┘   └────────┘   └────────┘
     │  heartbeat  │            │
     │─────────────►────────────►  (periodic)

Log Replication:
Client ──write──► Leader ──replicate──► Followers (majority ack → committed)
```

### Distributed Locking: Redis RedLock

```
5 independent Redis instances:

Client acquires lock on MAJORITY (3/5):

  ┌───────┐  SET lock_key NX EX 30
  │Redis 1│ ← LOCKED ✓
  │Redis 2│ ← LOCKED ✓
  │Redis 3│ ← LOCKED ✓
  │Redis 4│ ← FAILED ✗  (still ok, have majority)
  │Redis 5│ ← FAILED ✗
  └───────┘

  Lock acquired if:
  1. Locked on majority (≥ 3 of 5)
  2. Total time to acquire < lock TTL
```

### Quorum

```
N = total replicas = 5
W = write quorum = 3 (write must succeed on 3 nodes)
R = read quorum  = 3 (read from 3 nodes, take latest)

Strong consistency when: W + R > N
  3 + 3 = 6 > 5  ✓  (at least 1 node has latest data)

  Write to 3:  [W][W][W][ ][ ]
  Read from 3: [ ][ ][R][R][R]
                      ↑
               Overlap guarantees latest data seen
```

### Split Brain

```
Network partition splits cluster:

  ┌─────────────┐     PARTITION     ┌─────────────┐
  │  Region A   │    ═══╳═══╳═══    │  Region B   │
  │             │                   │             │
  │  Node 1 ★  │                   │  Node 3     │
  │  Node 2    │                   │  Node 4 ★   │
  │  (thinks   │                   │  (thinks    │
  │  it's the  │                   │  it's the   │
  │  leader)   │                   │  leader)    │
  └─────────────┘                   └─────────────┘

  TWO leaders → conflicting writes → data corruption!

Solutions:
  - Fencing tokens: monotonically increasing token. DB rejects old tokens.
  - Quorum: only partition with majority can elect leader.
  - STONITH: Shoot The Other Node In The Head (power off).
```

### Vector Clocks

```
Events at 3 nodes:

  Node A: {A:1}  →  {A:2}
  Node B:              {A:1, B:1}  →  {A:1, B:2}
  Node C:                                {A:2, B:2, C:1}

  Comparing {A:2, B:1} vs {A:1, B:2}:
    A:2 > A:1  but  B:1 < B:2  → CONCURRENT (conflict!)

  Resolution: application-level merge or last-write-wins
```

---

## 15. Security

### Authentication vs Authorization

| Aspect          | Authentication (AuthN)         | Authorization (AuthZ)            |
|-----------------|--------------------------------|----------------------------------|
| **Question**    | "Who are you?"                 | "What can you do?"               |
| **Mechanism**   | Password, OAuth, biometrics    | Roles, permissions, ACLs         |
| **Happens**     | First                          | After authentication             |
| **HTTP Code**   | 401 Unauthorized               | 403 Forbidden                    |
| **Example**     | Login with username/password   | Admin can delete, user can read  |

### OAuth 2.0 Flow (Authorization Code Grant)

```
┌──────┐                ┌────────┐              ┌────────────┐
│ User │                │  App   │              │ Auth Server│
│      │                │(Client)│              │ (Google,   │
│      │                │        │              │  GitHub)   │
└──┬───┘                └───┬────┘              └─────┬──────┘
   │  1. Click "Login       │                        │
   │     with Google"       │                        │
   │───────────────────────►│                        │
   │                        │  2. Redirect to        │
   │                        │     Auth Server        │
   │◄───────────────────────│────────────────────────►
   │  3. User logs in,      │                        │
   │     grants permission  │                        │
   │───────────────────────────────────────────────►│
   │                        │  4. Auth Code          │
   │                        │◄───────────────────────│
   │                        │  5. Exchange Code      │
   │                        │     for Tokens         │
   │                        │───────────────────────►│
   │                        │  6. Access Token +     │
   │                        │     Refresh Token      │
   │                        │◄───────────────────────│
   │                        │                        │
   │                        │  7. API call with      │
   │                        │     Access Token       │
   │                        │─────────► Resource Server
   │  8. Protected resource │◄──────── (user data)
   │◄───────────────────────│
```

### JWT (JSON Web Token)

```
Header.Payload.Signature

┌─────────────────┐.┌──────────────────────────┐.┌──────────────┐
│ {               │ │ {                        │ │ HMACSHA256(  │
│  "alg": "HS256"│ │  "sub": "user123",       │ │   header +   │
│  "typ": "JWT"  │ │  "name": "Alice",        │ │   payload,   │
│ }               │ │  "role": "admin",        │ │   secret     │
│                 │ │  "exp": 1735689600       │ │ )            │
│ (base64url)     │ │ }                        │ │              │
└─────────────────┘ │ (base64url)              │ │ (base64url)  │
                    └──────────────────────────┘ └──────────────┘

Stateless: Server doesn't need session store.
Verify: Server checks signature with secret key.
Expiry: Short-lived access token (15min) + long-lived refresh token (7d).
```

### Encryption

| Aspect         | At Rest                        | In Transit                     |
|----------------|--------------------------------|--------------------------------|
| **What**       | Data stored on disk            | Data moving over network       |
| **How**        | AES-256 encryption             | TLS 1.3 (HTTPS)               |
| **Where**      | Database, file system, backups | Client ↔ Server, Server ↔ Server|
| **Managed By** | Cloud KMS, disk encryption     | Certificates (Let's Encrypt)   |

---

## 16. Monitoring & Observability

### Three Pillars

```
┌────────────────────────────────────────────────────────────────┐
│                     OBSERVABILITY                              │
│                                                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │
│  │   METRICS    │  │    LOGS      │  │   TRACES     │        │
│  │              │  │              │  │              │        │
│  │  Prometheus  │  │  ELK Stack   │  │   Jaeger     │        │
│  │  Grafana     │  │  (Elastic,   │  │   Zipkin     │        │
│  │  Datadog     │  │   Logstash,  │  │   Datadog    │        │
│  │              │  │   Kibana)    │  │              │        │
│  │  "What is    │  │  "What       │  │  "Where did  │        │
│  │   happening?"│  │   happened?" │  │   time go?"  │        │
│  │              │  │              │  │              │        │
│  │  CPU: 75%    │  │  ERROR: DB   │  │  Service A   │        │
│  │  QPS: 12K    │  │  connection  │  │   → Svc B    │        │
│  │  p99: 180ms  │  │  timeout at  │  │     → DB     │        │
│  │              │  │  14:32:05    │  │   150ms total │        │
│  └──────────────┘  └──────────────┘  └──────────────┘        │
└────────────────────────────────────────────────────────────────┘
```

### SLI / SLO / SLA

```
┌───────────────────────────────────────────────────────────┐
│  SLI (Service Level Indicator)                            │
│    = Measurable metric                                    │
│    Example: "p99 latency of the /api/search endpoint"     │
│                                                           │
│  SLO (Service Level Objective)                            │
│    = Target for the SLI                                   │
│    Example: "p99 latency < 200ms for 99.9% of requests"  │
│                                                           │
│  SLA (Service Level Agreement)                            │
│    = Contract with consequences                           │
│    Example: "If SLO breached, customer gets 10% credit"  │
│                                                           │
│  SLI ⊂ SLO ⊂ SLA                                        │
│  (SLI is measured, SLO is the goal, SLA is the contract) │
└───────────────────────────────────────────────────────────┘
```

---

## 17. Testing

### Testing Pyramid

```
         ╱╲
        ╱  ╲         Chaos / Resilience
       ╱    ╲        (Chaos Monkey, Gremlin)
      ╱──────╲
     ╱        ╲      Stress / Soak Testing
    ╱          ╲     (Breaking point, endurance)
   ╱────────────╲
  ╱              ╲   Load Testing
 ╱                ╲  (k6, JMeter, Locust)
╱──────────────────╲
╱                    ╲  Integration Tests
╱                      ╲ (API tests, DB tests)
╱────────────────────────╲
╱                          ╲  Unit Tests
╱      MOST TESTS HERE      ╲ (fast, isolated, cheap)
╱──────────────────────────────╲
```

### CI/CD Pipeline

```
┌──────┐    ┌───────┐    ┌──────────┐    ┌─────────────┐    ┌──────────┐    ┌──────────┐
│ Code │───►│ Build │───►│  Unit    │───►│ Integration │───►│  Deploy  │───►│  Deploy  │
│ Push │    │       │    │  Tests   │    │   Tests     │    │ Staging  │    │   Prod   │
└──────┘    └───────┘    └──────────┘    └─────────────┘    └──────────┘    └──────────┘
                              │                │                  │               │
                          ✗ fail → stop    ✗ fail → stop     Manual gate    Canary/Blue-green
                                                              or auto        rollout
```

**Deployment Strategies:**

| Strategy         | Description                                    | Risk   |
|------------------|------------------------------------------------|--------|
| **Big Bang**     | Replace all at once                            | High   |
| **Rolling**      | Replace instances one by one                   | Medium |
| **Blue-Green**   | Two identical envs, switch traffic             | Low    |
| **Canary**       | Route 1-5% traffic to new version, then expand | Low    |
| **Feature Flags**| Toggle features without deploy                 | Low    |

---

## 18. Numbers Cheat Sheet

### Latency Quick Reference

| Operation                          | Time         |
|------------------------------------|--------------|
| L1 cache reference                 | 0.5 ns       |
| L2 cache reference                 | 7 ns         |
| Main memory reference              | 100 ns       |
| SSD random read (4KB)              | 150 μs       |
| Read 1MB from memory               | 250 μs       |
| Same-datacenter round trip         | 500 μs       |
| Read 1MB from SSD                  | 1 ms         |
| HDD disk seek                      | 10 ms        |
| Read 1MB from HDD                  | 20 ms        |
| Inter-continental round trip       | 150 ms       |

### Storage Quick Reference

| Data Type           | Size Estimate     |
|---------------------|-------------------|
| User profile        | 1-2 KB            |
| Tweet / post        | 200-500 bytes     |
| Image thumbnail     | 20-50 KB          |
| Image (full)        | 200 KB - 2 MB     |
| Video (1 min, 720p) | 50-100 MB         |
| Video (1 min, 4K)   | 300-500 MB        |

### Throughput Quick Reference

| System                    | Throughput Estimate     |
|---------------------------|-------------------------|
| Single API server (simple)| 10K-50K QPS             |
| Single API server (heavy) | 500-5K QPS              |
| MySQL (single node)       | 5K-10K QPS              |
| Redis (single node)       | 100K+ QPS               |
| Kafka (single broker)     | 100K-1M msgs/sec        |
| Cassandra (single node)   | 10K-50K writes/sec      |

### Quick Math

| Fact                              | Value              |
|-----------------------------------|--------------------|
| Seconds in a day                  | 86,400 ≈ 10^5     |
| Seconds in a year                 | ~31.5M ≈ 3×10^7   |
| 1M requests/day                   | ≈ 12 QPS           |
| 1B requests/day                   | ≈ 12K QPS          |
| 1 byte                            | 8 bits             |
| 1 KB                              | 10^3 bytes         |
| 1 MB                              | 10^6 bytes         |
| 1 GB                              | 10^9 bytes         |
| 1 TB                              | 10^12 bytes        |

---

## 19. HLD Interview Framework

### The 6-Step Process (45 minutes)

```
┌────────────────────────────────────────────────────────────────┐
│  Step 1: REQUIREMENTS (5 min)                                  │
│    - Clarify functional requirements (3-5 core features)       │
│    - Clarify non-functional (scale, latency, availability)     │
│    - Identify constraints and assumptions                      │
│                                                                │
│  Step 2: ESTIMATION (5 min)                                    │
│    - DAU, QPS, storage, bandwidth                              │
│    - Read/write ratio                                          │
│    - Peak traffic multiplier                                   │
│                                                                │
│  Step 3: HIGH-LEVEL DESIGN (10 min)                            │
│    - Draw main components (services, DBs, caches, queues)      │
│    - Show data flow for core use cases                         │
│    - Define APIs for key operations                            │
│                                                                │
│  Step 4: DATA MODEL (5 min)                                    │
│    - Key entities and relationships                            │
│    - SQL vs NoSQL decision with reasoning                      │
│    - Schema design for main tables/collections                 │
│                                                                │
│  Step 5: DEEP DIVE (15 min)                                    │
│    - Interviewer picks 1-2 components to go deeper             │
│    - Discuss trade-offs, alternatives                          │
│    - Handle edge cases, failure scenarios                      │
│                                                                │
│  Step 6: WRAP-UP (5 min)                                       │
│    - Summarize trade-offs made                                 │
│    - Discuss bottlenecks and how to address                    │
│    - Mention monitoring, alerting, future improvements         │
└────────────────────────────────────────────────────────────────┘
```

### Evaluation Rubric

| Dimension              | What Interviewers Look For                            | Weight |
|------------------------|-------------------------------------------------------|--------|
| **Problem Exploration** | Asks clarifying questions, doesn't jump to solution  | 15%    |
| **High-Level Design**  | Clean architecture, appropriate components            | 25%    |
| **Technical Depth**    | Deep knowledge of chosen components, trade-offs       | 25%    |
| **Scalability**        | Handles 10×, 100× traffic growth                     | 15%    |
| **Communication**      | Explains clearly, thinks aloud, structured approach   | 10%    |
| **Trade-offs**         | Acknowledges alternatives, justifies decisions        | 10%    |

### Common Mistakes

| Mistake                                | Why It Hurts                                    |
|----------------------------------------|-------------------------------------------------|
| Jumping into solution without questions| Missed requirements, wrong design                |
| Over-engineering from start            | Shows poor judgment, wastes time                |
| No back-of-envelope estimation         | Can't justify infrastructure choices            |
| Single point of failure in design      | Shows lack of reliability thinking              |
| Ignoring trade-offs                    | Every choice has downsides — acknowledge them   |
| Not discussing data model              | Data drives architecture decisions              |
| Forgetting about failure scenarios     | Happy path only = incomplete design             |
| Using buzzwords without understanding  | Interviewer will probe deeper and expose gaps   |

### Handling "What If" Questions

```
Interviewer: "What if traffic increases 100×?"

Framework:
1. Identify bottleneck at current scale
2. Propose specific solution:
   - Read heavy → add cache layer, read replicas, CDN
   - Write heavy → shard database, use message queue
   - Compute heavy → horizontal scaling, async processing
3. Discuss trade-offs of the solution
4. Mention what changes at the NEXT order of magnitude

Interviewer: "What if this component fails?"

Framework:
1. What is the blast radius?
2. How do we detect the failure? (health checks, monitoring)
3. How do we recover? (failover, retry, circuit breaker)
4. How do we prevent it? (redundancy, replication, backups)
```

---

## Quick Reference: When to Use What

```
┌────────────────────────────┬──────────────────────────────────────┐
│ Problem                    │ Solution                             │
├────────────────────────────┼──────────────────────────────────────┤
│ Slow reads                 │ Cache (Redis), CDN, read replicas   │
│ Slow writes                │ Message queue, write-behind cache   │
│ Too much traffic           │ Horizontal scaling, load balancer   │
│ Single point of failure    │ Replication, failover, redundancy   │
│ Large files/media          │ Object storage (S3), CDN            │
│ Search                     │ Elasticsearch, Solr                 │
│ Real-time updates          │ WebSocket, SSE, Pub/Sub             │
│ Async processing           │ Message queue (Kafka, SQS)          │
│ Global low latency         │ Multi-region deploy, CDN            │
│ Rate limiting              │ Token bucket at API gateway         │
│ Service communication      │ REST (external), gRPC (internal)   │
│ Data analytics             │ Data warehouse, column-family DB    │
│ Session management         │ Redis, JWT                          │
│ Unique IDs at scale        │ Snowflake ID, UUID v7, ULID        │
│ Deduplication              │ Idempotency keys, bloom filters    │
└────────────────────────────┴──────────────────────────────────────┘
```

---

*This document covers the foundational building blocks for system design interviews.
For specific system designs (Twitter, Uber, Netflix, etc.), see the individual design files
in this directory.*
