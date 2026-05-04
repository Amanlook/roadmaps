# High-Level Design: Distributed Cache (Redis-like)

## 1. Problem Statement

Design a distributed in-memory caching system like Redis/Memcached that provides sub-millisecond key-value lookups, supports multiple data structures, handles partitioning across nodes via consistent hashing, and offers various caching patterns and eviction policies.

---

## 2. Functional Requirements

- Key-value store with sub-millisecond reads and writes
- Support multiple data types: strings, hashes, lists, sets, sorted sets
- TTL (time-to-live) per key with automatic expiration
- Atomic operations (INCR, DECR, CAS)
- Pub/Sub messaging
- Distributed across multiple nodes with automatic partitioning
- Client-side and server-side failover
- Persistence options (snapshots, append-only log)

## 3. Non-Functional Requirements

- **Ultra-low latency**: < 1ms for reads, < 2ms for writes (p99)
- **High throughput**: 100K+ operations per second per node
- **High availability**: 99.999% uptime
- **Scalability**: Linear horizontal scaling by adding nodes
- **Consistency**: Configurable — strong or eventual
- **Durability**: Optional persistence (in-memory is primary, persistence is secondary)

---

## 4. Capacity Estimation

### Example: Caching Layer for a Social Media Platform

```
Total cached data:        500 GB across the cluster
Average key size:         50 bytes
Average value size:       500 bytes
Total entries:            500 GB / 550 bytes ≈ 1 billion entries

Read throughput:          2 million reads/second
Write throughput:         200K writes/second
Read:Write ratio:         10:1

Per-node capacity:        64 GB RAM
Nodes needed:             500 GB / 64 GB ≈ 8 data nodes (+ replicas)
With replication (RF=2):  16 nodes
Per-node throughput:      2M / 8 = 250K reads/s per node (feasible)

Network bandwidth per node:
  250K reads/s * 550 bytes = 137 MB/s (well within 10 Gbps NIC)
```

---

## 5. API Design

```
# Basic Key-Value Operations
SET    key value [EX seconds] [PX milliseconds] [NX|XX]
GET    key                    → value
DEL    key [key ...]          → count deleted
EXISTS key                    → 0 | 1
EXPIRE key seconds
TTL    key                    → remaining seconds

# Atomic Operations
INCR   key                    → new_value
DECR   key                    → new_value
SETNX  key value              → 1 (set) | 0 (already exists)

# Hash Operations
HSET   key field value
HGET   key field              → value
HGETALL key                   → { field: value, ... }
HDEL   key field

# List Operations
LPUSH  key value [value ...]
RPUSH  key value [value ...]
LPOP   key                    → value
LRANGE key start stop         → [values]

# Set Operations
SADD   key member [member ...]
SMEMBERS key                  → [members]
SISMEMBER key member          → 0 | 1

# Sorted Set Operations
ZADD   key score member
ZRANGE key start stop [WITHSCORES]
ZRANK  key member             → rank

# Pub/Sub
SUBSCRIBE channel
PUBLISH channel message
UNSUBSCRIBE channel

# Cluster Operations
CLUSTER INFO
CLUSTER NODES
CLUSTER ADDSLOTS slot [slot ...]
```

---

## 6. Consistent Hashing

### Problem with Simple Hashing

```
Simple hash: node = hash(key) % N

If N changes (node added/removed):
  Almost ALL keys get remapped → massive cache miss storm

Example with 4 nodes:
  hash("user:1") % 4 = 2  → Node 2
  hash("user:1") % 5 = 1  → Node 1  (MOVED after adding node!)

  ~75% of keys move when going from 4 → 5 nodes = BAD
```

### Consistent Hashing Solution

```
Hash ring: Nodes and keys are mapped to the same circular hash space [0, 2^32)

           0
           │
    ┌──────┴──────┐
    │             │
  N4●            ●N1
    │      ◄──Hash Ring──►
    │             │
    │    key_A○   │
    │             │
  N3●            ●N2
    │      ○      │
    │    key_B    │
    └──────┬──────┘
           │
         2^32

  key_A → walks clockwise → lands on N1
  key_B → walks clockwise → lands on N3

  If N2 is removed:
  - Only keys between N1 and N2 (that were on N2) move to N3
  - All other keys stay put
  - Only ~1/N of keys are affected (25% with 4 nodes)
```

### Virtual Nodes (Vnodes)

```
Problem: With few physical nodes, distribution can be uneven.
Solution: Each physical node maps to multiple virtual nodes on the ring.

           0
           │
    ┌──────┴──────┐
    │             │
  N1_v3●       ●N1_v1     N1 has 3 virtual nodes: N1_v1, N1_v2, N1_v3
    │             │        N2 has 3 virtual nodes: N2_v1, N2_v2, N2_v3
  N2_v2●       ●N2_v1
    │             │        With 150-200 vnodes per physical node,
  N1_v2●       ●N2_v3     distribution becomes very even.
    │             │
    └──────┬──────┘
           │

  Benefits:
  - Even data distribution regardless of node count
  - When a node joins/leaves, load is spread across many nodes
  - Can assign more vnodes to more powerful machines
```

### Hash Slot Approach (Redis Cluster)

```
Redis Cluster uses 16,384 hash slots instead of a continuous ring:

  slot = CRC16(key) % 16384

  Node A: slots 0-5460
  Node B: slots 5461-10922
  Node C: slots 10923-16383

  Adding Node D:
  - Move some slots from A, B, C to D
  - e.g., A: 0-4095, B: 5461-9556, C: 10923-14000, D: 4096-5460,9557-10922,14001-16383
  - Only keys in moved slots are affected
```

---

## 7. System Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                              │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │  Smart Client (Client-side routing)                         │ │
│  │                                                             │ │
│  │  - Maintains hash slot → node mapping                       │ │
│  │  - Routes requests directly to the correct node             │ │
│  │  - Handles redirects (MOVED, ASK) if mapping is stale       │ │
│  │  - Connection pooling to all nodes                          │ │
│  └─────────────────────────────────────────────────────────────┘ │
└──────────────────────┬───────────────────────────────────────────┘
                       │
      ┌────────────────┼────────────────────┐
      │                │                    │
      ▼                ▼                    ▼
┌───────────────┐┌───────────────┐   ┌───────────────┐
│   Node A      ││   Node B      │   │   Node C      │
│  (Primary)    ││  (Primary)    │   │  (Primary)    │
│               ││               │   │               │
│ Slots: 0-5460 ││ Slots: 5461-  │   │ Slots: 10923- │
│               ││        10922  │   │        16383  │
│ ┌───────────┐ ││ ┌───────────┐ │   │ ┌───────────┐ │
│ │ Hash Table│ ││ │ Hash Table│ │   │ │ Hash Table│ │
│ │ (in-mem)  │ ││ │ (in-mem)  │ │   │ │ (in-mem)  │ │
│ └───────────┘ ││ └───────────┘ │   │ └───────────┘ │
│ ┌───────────┐ ││ ┌───────────┐ │   │ ┌───────────┐ │
│ │ Expiry    │ ││ │ Expiry    │ │   │ │ Expiry    │ │
│ │ Manager   │ ││ │ Manager   │ │   │ │ Manager   │ │
│ └───────────┘ ││ └───────────┘ │   │ └───────────┘ │
│ ┌───────────┐ ││ ┌───────────┐ │   │ ┌───────────┐ │
│ │ AOF/RDB   │ ││ │ AOF/RDB   │ │   │ │ AOF/RDB   │ │
│ │ Persist.  │ ││ │ Persist.  │ │   │ │ Persist.  │ │
│ └───────────┘ ││ └───────────┘ │   │ └───────────┘ │
└───────┬───────┘└───────┬───────┘   └───────┬───────┘
        │                │                    │
        ▼                ▼                    ▼
┌───────────────┐┌───────────────┐   ┌───────────────┐
│  Node A'      ││  Node B'      │   │  Node C'      │
│  (Replica)    ││  (Replica)    │   │  (Replica)    │
│               ││               │   │               │
│ Async replic. ││ Async replic. │   │ Async replic. │
│ Read replicas ││               │   │               │
│ Auto-failover ││               │   │               │
└───────────────┘└───────────────┘   └───────────────┘

           ┌──────────────────────────────┐
           │    Cluster Bus (Gossip)      │
           │                              │
           │  - Node health monitoring    │
           │  - Slot migration messages   │
           │  - Failure detection         │
           │  - Automatic failover        │
           │  - Port: data_port + 10000   │
           └──────────────────────────────┘
```

---

## 8. Cache Eviction Policies

```
┌──────────────────────────────────────────────────────────────────┐
│                    EVICTION POLICIES                             │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │ LRU (Least Recently Used)                                │    │
│  │                                                          │    │
│  │ Evict the key that hasn't been accessed for the longest  │    │
│  │ time. Most commonly used.                                │    │
│  │                                                          │    │
│  │ Access order: A, B, C, D, A, E (cache size = 4)          │    │
│  │   [A,B,C,D] → access A → [B,C,D,A] → add E → evict B   │    │
│  │   Result: [C,D,A,E]                                      │    │
│  │                                                          │    │
│  │ Redis uses approximate LRU (sampled LRU):                │    │
│  │   - Sample N random keys (default N=5)                   │    │
│  │   - Evict the one with oldest access time                │    │
│  │   - More memory-efficient than true LRU (no linked list) │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │ LFU (Least Frequently Used)                              │    │
│  │                                                          │    │
│  │ Evict the key with the fewest accesses. Better for       │    │
│  │ workloads where frequency matters more than recency.     │    │
│  │                                                          │    │
│  │ Redis uses approximate LFU with a logarithmic counter:   │    │
│  │   - 8-bit counter per key (0-255)                        │    │
│  │   - Logarithmic increment: P(increment) = 1/(count*F+1) │    │
│  │   - Counter decays over time (configurable)              │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │ Other Policies                                           │    │
│  │                                                          │    │
│  │ - noeviction: Return error when memory limit reached     │    │
│  │ - allkeys-random: Evict a random key                     │    │
│  │ - volatile-lru: LRU among keys WITH an expiry set        │    │
│  │ - volatile-ttl: Evict keys with shortest remaining TTL   │    │
│  │ - volatile-random: Random among keys with expiry         │    │
│  └──────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
```

---

## 9. Caching Patterns

### Cache-Aside (Lazy Loading)

```
Application manages cache explicitly.

  ┌────────┐      ┌─────────┐      ┌──────┐
  │ Client │─1──> │  App    │─2──> │Cache │
  │        │      │ Server  │ <─3──│      │  (cache miss)
  │        │      │         │─4──> │  DB  │
  │        │      │         │ <─5──│      │
  │        │      │         │─6──> │Cache │  (populate cache)
  │        │ <─7──│         │      │      │
  └────────┘      └─────────┘      └──────┘

  Read:
    1. Check cache
    2. Cache HIT → return
    3. Cache MISS → read from DB → write to cache → return

  Write:
    1. Write to DB
    2. Invalidate cache (delete key)
    3. Next read will repopulate cache

  Pros: Only caches data that is actually requested
  Cons: Cache miss penalty (3 round trips); stale data risk
```

### Write-Through

```
Every write goes to cache AND database synchronously.

  ┌────────┐      ┌─────────┐
  │ Client │─1──> │  App    │──┬──> ┌─────────┐
  │        │      │ Server  │  │    │  Cache   │
  │        │      │         │  │    └─────────┘
  │        │      │         │  │         │
  │        │      │         │  │    (synchronous)
  │        │      │         │  │         │
  │        │      │         │  └──> ┌─────────┐
  │        │ <─2──│         │       │   DB    │
  └────────┘      └─────────┘       └─────────┘

  Write:
    1. Write to cache AND DB in same operation
    2. Both must succeed (or roll back)

  Pros: Cache is always consistent with DB; no stale data
  Cons: Higher write latency (write to both); caches data that may never be read
```

### Write-Behind (Write-Back)

```
Write to cache immediately; asynchronously flush to DB.

  ┌────────┐      ┌─────────┐      ┌─────────┐
  │ Client │─1──> │  App    │─2──> │  Cache   │
  │        │ <─3──│ Server  │      │         │
  └────────┘      └─────────┘      │  (async) │
                                   │    │     │
                                   │    ▼     │
                                   │ ┌──────┐ │
                                   │ │ Queue│ │
                                   │ └──┬───┘ │
                                   └────┼─────┘
                                        │
                                        ▼
                                   ┌─────────┐
                                   │   DB    │
                                   └─────────┘

  Write:
    1. Write to cache → return immediately to client
    2. Background worker flushes dirty entries to DB (batched)

  Pros: Lowest write latency; batch writes to DB reduce DB load
  Cons: Risk of data loss if cache crashes before flush; complexity
```

### Read-Through

```
Cache sits in front of DB; cache itself fetches from DB on miss.

  ┌────────┐      ┌─────────┐      ┌─────────┐
  │ Client │─1──> │  Cache   │─2──>│   DB    │
  │        │      │ (with    │ <─3──│         │
  │        │ <─4──│  loader) │      └─────────┘
  └────────┘      └─────────┘

  Application only talks to cache. Cache has a "loader" function
  that knows how to fetch from the underlying data source.

  Pros: Simpler application code; cache handles misses
  Cons: Initial request latency; cache must understand data source
```

### Comparison

```
┌──────────────────┬────────────┬─────────────┬──────────────┐
│     Pattern      │ Write Perf │ Read Perf   │ Consistency  │
├──────────────────┼────────────┼─────────────┼──────────────┤
│ Cache-Aside      │ Medium     │ Fast (hit)  │ Eventual     │
│ Write-Through    │ Slow       │ Fast        │ Strong       │
│ Write-Behind     │ Fast       │ Fast        │ Eventual     │
│ Read-Through     │ N/A        │ Fast (hit)  │ Eventual     │
└──────────────────┴────────────┴─────────────┴──────────────┘
```

---

## 10. Replication & Partitioning

### Replication

```
┌─────────────────────────────────────────────────────┐
│              REPLICATION MODES                       │
│                                                      │
│  Async Replication (Redis default):                  │
│                                                      │
│    ┌──────────┐    async     ┌──────────┐            │
│    │ Primary  │ ──────────> │ Replica  │            │
│    │          │             │          │            │
│    │ writes   │             │ reads    │            │
│    │ + reads  │             │ (stale)  │            │
│    └──────────┘             └──────────┘            │
│                                                      │
│    - Write acknowledged before replication            │
│    - Small window of data loss on primary crash       │
│    - Used for: read scaling, failover                 │
│                                                      │
│  Sync Replication (optional):                        │
│                                                      │
│    ┌──────────┐    sync      ┌──────────┐            │
│    │ Primary  │ ──────────> │ Replica  │            │
│    │          │   (wait for  │          │            │
│    │          │    ACK)      │          │            │
│    └──────────┘             └──────────┘            │
│                                                      │
│    - Write waits for at least 1 replica ACK           │
│    - No data loss, higher write latency               │
│    - WAIT command in Redis for ad-hoc sync            │
└─────────────────────────────────────────────────────┘
```

### Partitioning (Sharding)

```
┌─────────────────────────────────────────────────────┐
│              PARTITIONING STRATEGIES                 │
│                                                      │
│  1. Hash-based partitioning:                         │
│     slot = hash(key) % total_slots                   │
│     Each node owns a range of slots                  │
│     + Even distribution                              │
│     - Range queries not efficient                    │
│                                                      │
│  2. Range-based partitioning:                        │
│     Keys A-M → Node 1, N-Z → Node 2                 │
│     + Range queries supported                        │
│     - Hotspots (some ranges busier than others)      │
│                                                      │
│  3. Consistent hashing (discussed above):            │
│     + Minimal redistribution on node changes         │
│     + Virtual nodes for balance                      │
│     - Slightly more complex client logic             │
│                                                      │
│  Redis Cluster uses approach #1 (hash slots):        │
│     16,384 slots, CRC16(key) % 16384                 │
│     Slots manually or automatically assigned to nodes│
└─────────────────────────────────────────────────────┘
```

### Automatic Failover

```
1. All nodes exchange heartbeats via cluster bus (gossip protocol)
2. If a primary doesn't respond for cluster-node-timeout ms:
   a. Nodes mark it as PFAIL (possibly failed)
   b. When majority agree → marked as FAIL
3. Replica of the failed primary:
   a. Notices primary is FAIL
   b. Initiates election (Raft-like voting)
   c. If elected, promotes itself to primary
   d. Takes over the primary's hash slots
4. Clients receive MOVED redirects and update their slot mapping

Timeline:
  0s: Primary Node B stops responding
  5s: Nodes detect PFAIL
  10s: Majority agreement → FAIL
  12s: Replica B' elected as new primary
  ~15s: Full recovery (including client reconnection)
```

---

## 11. Data Flow

### Read Operation

```
1. Client computes: slot = CRC16("user:123") % 16384 = 7291
2. Client's slot map says: slot 7291 → Node B
3. Client sends GET user:123 to Node B
4. Node B:
   a. Looks up key in its hash table (O(1))
   b. Checks if key has expired (lazy expiration)
   c. Returns value (or nil if not found / expired)
5. If Node B responds with MOVED 7291 <new_node_ip>:
   - Client updates its slot map
   - Retries request to the correct node
```

### Write Operation

```
1. Client computes slot, routes to primary node
2. Primary node:
   a. Checks memory limit; evict if necessary (per eviction policy)
   b. Writes key-value to hash table
   c. If TTL specified, schedules expiration
   d. If AOF enabled, appends command to AOF log
   e. Sends command to replicas (async)
   f. Returns OK to client
```

### Key Expiration

```
Two mechanisms working together:

1. Lazy expiration:
   - Check TTL on every access
   - If expired, delete and return nil
   - Pros: No CPU overhead for scanning
   - Cons: Memory not freed until accessed

2. Active expiration (background):
   - Every 100ms, sample 20 random keys with TTL
   - Delete expired ones
   - If > 25% were expired, repeat immediately
   - Adaptively cleans up expired keys without full scan
```

---

## 12. Persistence Options

```
┌──────────────────────────────────────────────────────┐
│  RDB Snapshots                                       │
│                                                      │
│  - Point-in-time snapshot of entire dataset           │
│  - Fork process, child writes to disk                 │
│  - Configurable: "save 900 1" (every 15m if 1 change)│
│  - Compact binary format, fast recovery               │
│  - Data loss: up to last snapshot interval             │
└──────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────┐
│  AOF (Append-Only File)                              │
│                                                      │
│  - Logs every write command sequentially              │
│  - fsync policies:                                    │
│    - always: fsync every command (safest, slowest)    │
│    - everysec: fsync every second (good balance)      │
│    - no: let OS decide (fastest, least safe)          │
│  - AOF rewrite: compact AOF by replaying to new file  │
│  - Data loss: at most 1 second (with everysec)        │
└──────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────┐
│  Hybrid (RDB + AOF) — Recommended                    │
│                                                      │
│  - RDB for fast restart (bulk load)                   │
│  - AOF for minimal data loss (replay after snapshot)  │
│  - Recovery: load RDB snapshot, then replay AOF tail   │
└──────────────────────────────────────────────────────┘
```

---

## 13. Scaling Strategies

### Horizontal Scaling
- Add nodes → migrate hash slots to new nodes
- Slot migration is live (no downtime)
- Client transparently handles MOVED redirects during migration

### Read Scaling
- Add replicas per primary (up to N replicas)
- Route reads to replicas (READONLY mode)
- Reduces load on primaries

### Memory Optimization
- Use appropriate data types (hash for small objects vs string)
- Short key names where possible
- Enable compression for large values (application-side)
- Set appropriate maxmemory-policy

### Multi-Region
- Active-passive: Primary cluster in one region, replicated to another
- Active-active (CRDTs): Conflict-free replicated data types for multi-master
  (Redis Enterprise feature)

---

## 14. Bottlenecks & Trade-offs

| Concern | Mitigation |
|---|---|
| **Memory limit** | Eviction policies; tiered storage (Redis on Flash); archive cold data |
| **Hot keys (celebrity problem)** | Read replicas; client-side caching; key-level replication |
| **Large values blocking event loop** | Redis is single-threaded for commands; use UNLINK (async delete); avoid large keys |
| **Network partition (split brain)** | Requires majority of masters for writes; min-replicas-to-write config |
| **Thundering herd on cache miss** | Distributed locking (SETNX); request coalescing; pre-warming cache |
| **Data loss on crash (async repl)** | WAIT command for critical writes; AOF with everysec fsync |
| **Cross-slot operations** | Hash tags: {user:1}:profile and {user:1}:session → same slot |

### Key Trade-offs

1. **Memory vs disk**: In-memory = fast, expensive; disk = cheap, slow. Redis is memory-first with optional persistence.
2. **Consistency vs performance**: Async replication = fast writes, risk of loss. Sync = safe, slower. Configurable per-use-case.
3. **Single-threaded vs multi-threaded**: Single-threaded command execution = no locking overhead, simple. But CPU-bound at ~100K ops/s per core. Redis 6+ uses I/O threads for network handling.
4. **LRU vs LFU eviction**: LRU = good for recency-biased workloads. LFU = better for frequency-biased (popular items stay cached). Choose based on access patterns.
5. **Cache-aside vs write-through**: Cache-aside = simpler, lazy; write-through = always consistent, more writes. Most systems use cache-aside for reads + invalidation on writes.

---

## 15. Monitoring & Observability

### Key Metrics

```
- Operations per second (instantaneous_ops_per_sec)
- Hit ratio: keyspace_hits / (keyspace_hits + keyspace_misses)
  Target: > 95%
- Memory usage: used_memory vs maxmemory
- Eviction count (evicted_keys)
- Connected clients
- Replication lag (master_repl_offset - slave_repl_offset)
- Latency per command (LATENCY command)
- Keyspace size (dbsize)
- Network I/O (input/output kbps)
- Slow log entries (SLOWLOG)
```

### Health Checks

```
- PING → PONG (basic liveness)
- INFO replication (check replica status)
- CLUSTER INFO (cluster_state: ok)
- Memory fragmentation ratio (ideally 1.0-1.5)
- AOF rewrite status
```

### Alerting

- Memory usage > 80% of maxmemory
- Hit ratio drops below 90%
- Eviction rate spikes
- Replication lag > 1MB
- Any node marked as FAIL
- Slow log entries > 10/minute
- Connected clients approaching maxclients
- Latency p99 > 5ms

---
