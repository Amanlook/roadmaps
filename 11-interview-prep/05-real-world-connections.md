# Real-World Connections: DSA in Production Systems

## Where Each DSA Concept Is Used in Production

### Hash Maps / Hash Tables
- **Everywhere.** The most used data structure in production.
- **Memcached/Redis:** The entire product is a distributed hash map
- **Database indexing:** Hash indexes for O(1) equality lookups (PostgreSQL supports hash indexes)
- **Load balancing:** Consistent hashing in systems like DynamoDB, Cassandra, and CDNs to distribute data across servers
- **Deduplication:** Bloom filters (probabilistic hash maps) at Google to avoid crawling duplicate URLs
- **Language runtimes:** Python dicts, Java HashMaps, Go maps — core language primitives

### Trees
- **B-Trees / B+ Trees:** The backbone of every relational database index. MySQL InnoDB, PostgreSQL — all use B+ trees for their primary indexes. When you `CREATE INDEX`, you're building a B+ tree.
- **LSM Trees:** Used in write-heavy databases like Cassandra, RocksDB, LevelDB. Writes go to an in-memory tree (memtable), then get flushed and compacted on disk.
- **Red-Black Trees:** Used in Linux kernel's Completely Fair Scheduler for process scheduling. Java's `TreeMap` and C++'s `std::map` use red-black trees.
- **Tries:** Autocomplete in search engines, IP routing tables (longest prefix match), spell checkers.
- **Merkle Trees:** Git uses them for content integrity. Blockchain uses them for transaction verification. AWS S3 uses them for data consistency checks.

### Graphs
- **Google Search:** The web is a graph. PageRank runs on the link graph to determine page importance.
- **Social networks:** Facebook's social graph (2B+ nodes). Friend recommendations use BFS to find 2nd/3rd degree connections.
- **Google Maps / Uber:** Road networks are weighted graphs. Dijkstra's and A* for routing. Contraction hierarchies for precomputed routes.
- **Package managers:** npm, pip, Maven model dependencies as DAGs. Topological sort determines install order.
- **Garbage collectors:** JVM and Go GC use graph traversal (mark-and-sweep) to find unreachable objects.
- **Kubernetes:** Scheduling and dependency resolution between pods/services.

### Heaps / Priority Queues
- **OS process scheduling:** Priority queues determine which process runs next
- **Dijkstra's algorithm:** Used in every routing engine (Google Maps, Waze)
- **Rate limiters:** Priority queues for request scheduling
- **Merge K sorted streams:** Kafka consumers merging partitions, database merge operations in LSM trees
- **Top-K computation:** Real-time trending topics at Twitter, top search queries at Google

### Stacks
- **Call stack:** Every programming language runtime
- **Undo/redo:** Every text editor, Photoshop, Google Docs
- **Browser history:** Back/forward navigation
- **Expression evaluation:** Compilers and interpreters (parsing, AST construction)
- **DFS implementation:** Used in crawlers, dependency resolution

### Queues
- **Message queues:** Kafka, RabbitMQ, SQS — the backbone of microservice architectures
- **BFS implementation:** Web crawlers (Googlebot uses BFS with priority), network broadcast
- **Task scheduling:** Celery, Sidekiq — background job processing
- **Rate limiting:** Token bucket and leaky bucket algorithms use queues
- **Print spoolers, request buffering:** Any producer-consumer pattern

### Dynamic Programming
- **Spell check / autocomplete:** Edit distance (Levenshtein distance) for "did you mean?" suggestions
- **Text diff:** `git diff` uses longest common subsequence (LCS), a classic DP problem
- **Resource allocation:** Cloud providers use knapsack-like DP for VM placement on physical hosts
- **Speech recognition:** Viterbi algorithm (DP on Hidden Markov Models)
- **Bioinformatics:** Sequence alignment (Smith-Waterman, Needleman-Wunsch) — DP on strings
- **Regex matching:** NFA/DFA construction uses DP principles

### Binary Search
- **Database queries:** B+ tree traversal is essentially repeated binary search
- **Git bisect:** Finding the commit that introduced a bug — binary search on commit history
- **Rate limiting:** Binary search on sorted timestamp logs for sliding window counters
- **Search ranking:** Binary search for insertion into sorted result sets
- **Monitoring:** Finding threshold crossings in time-series data

### Sorting
- **Database ORDER BY:** Every database engine implements multiple sort algorithms (quicksort for in-memory, external merge sort for large datasets)
- **MapReduce:** The shuffle phase is essentially a distributed sort
- **Rendering:** Z-order sorting for determining which objects appear in front (graphics pipelines)
- **Event processing:** Time-ordering events from multiple sources in distributed systems

### Sliding Window / Two Pointers
- **Network protocols:** TCP sliding window for flow control
- **Monitoring:** Rolling averages, moving percentiles (p99 latency over last 5 minutes)
- **Stream processing:** Flink, Spark Streaming use windowed computations
- **Rate limiting:** Sliding window log and sliding window counter algorithms

### Union-Find (Disjoint Set)
- **Network connectivity:** Detecting connected components in network topology
- **Image processing:** Connected component labeling in computer vision
- **Social networks:** Finding friend groups/communities
- **Kruskal's MST:** Used in network design (minimum cost to connect all servers)

---

## Industry Best Practices for Code Quality

### What production code looks like vs. interview code

**Interview code:**
```python
def solve(nums, k):
    d = {}
    for i, n in enumerate(nums):
        if n in d and i - d[n] <= k:
            return True
        d[n] = i
    return False
```

**Production code:**
```python
def has_nearby_duplicate(
    values: list[int],
    max_distance: int,
) -> bool:
    """Check if any value appears twice within max_distance indices.

    Args:
        values: List of integers to check.
        max_distance: Maximum index distance between duplicates.

    Returns:
        True if a nearby duplicate exists, False otherwise.

    Raises:
        ValueError: If max_distance is negative.
    """
    if max_distance < 0:
        raise ValueError(f"max_distance must be non-negative, got {max_distance}")

    last_seen_index: dict[int, int] = {}

    for current_index, value in enumerate(values):
        if value in last_seen_index:
            if current_index - last_seen_index[value] <= max_distance:
                return True
        last_seen_index[value] = current_index

    return False
```

### Key differences in production:
1. **Descriptive names:** `d` → `last_seen_index`, `n` → `value`
2. **Type hints:** Make the contract explicit
3. **Docstrings:** Explain what, why, args, returns, raises
4. **Input validation:** Don't trust callers
5. **Error handling:** Explicit exceptions with messages
6. **Testability:** Pure functions with clear inputs and outputs

### Code review standards at top companies:
- Every change needs at least one reviewer (Google requires readability-certified reviewer)
- Test coverage requirements (typically 80%+ line coverage)
- Linting and formatting enforced by CI (no style debates in reviews)
- Small PRs preferred (< 400 lines of production code changes)
- Commit messages explain "why" not "what"

---

## Trade-offs Engineers Make Daily

### Consistency vs. Availability
- **Banking/payments:** Strong consistency. A double-charge is unacceptable. Use synchronous replication, distributed transactions.
- **Social media feeds:** Eventual consistency. It's okay if a post appears 2 seconds late for some users. Use async replication, fan-out on write.
- **Shopping cart:** Availability. Amazon chose availability for the cart (Dynamo paper). A lost item in cart is worse than a briefly stale cart view.

### Latency vs. Throughput
- **Real-time bidding (ads):** Latency. You have 100ms to respond or you lose the auction. Optimize for p99 latency even if it means processing fewer requests.
- **Batch data pipelines:** Throughput. Process 10TB overnight. Don't care if individual records take seconds, care about total completion time.
- **API services:** Balance. Target p99 < 200ms but also handle 10K RPS. Use connection pooling, caching, async I/O.

### Build vs. Buy
- **Core differentiator:** Build it. Google builds their own database (Spanner) because their scale demands it and it's a competitive advantage.
- **Commodity infrastructure:** Buy it. Use AWS RDS instead of operating your own PostgreSQL. Use Datadog instead of building your own monitoring.
- **Rule of thumb:** If it's not your core business and someone sells it as a service, buy it.

### Monolith vs. Microservices
- **Startups (< 20 engineers):** Monolith. Speed of development matters more than independent deployability. One repo, one deploy, one database.
- **Scale-ups (20-200 engineers):** Start extracting services for teams that deploy independently or have different scaling needs.
- **Large companies (200+ engineers):** Microservices, but with a strong platform team. The operational overhead is justified by team autonomy.

### SQL vs. NoSQL
- **Structured data with relationships:** SQL. User accounts, orders, payments — data with integrity constraints and joins.
- **High-volume writes with simple access patterns:** NoSQL. Event logs, time-series data, session storage. Cassandra, DynamoDB.
- **Document-oriented, schema-flexible:** MongoDB. Content management, product catalogs where schema evolves frequently.
- **Real-world:** Most companies use both. SQL for transactional data, NoSQL for high-throughput operational data.

---

## How Interview Problems Relate to Real Engineering

| Interview Problem | Real Engineering Equivalent |
|---|---|
| Two Sum | Index lookups, join optimization in databases |
| LRU Cache | Every caching layer (Memcached, browser cache, CPU cache) |
| Merge Intervals | Calendar scheduling, resource allocation, IP range merging |
| Number of Islands | Connected component detection in networks, image segmentation |
| Word Search | Search engine indexing, pattern matching in log analysis |
| Course Schedule | Build system dependency resolution (Bazel, Make), CI/CD pipeline ordering |
| Serialize/Deserialize Tree | API serialization (JSON/Protobuf), database storage of hierarchical data |
| Sliding Window Maximum | Real-time monitoring dashboards, streaming analytics |
| Trie / Prefix Tree | Autocomplete, DNS lookup, IP routing |
| Graph BFS/DFS | Social network traversal, web crawling, garbage collection |
| Binary Search | Database index lookups, git bisect, finding deploy that caused regression |
| Topological Sort | Package manager install order, spreadsheet cell evaluation order |
| Min/Max Heap | Job schedulers, event-driven simulations, finding top-K results |
| Union-Find | Network connectivity, image processing, duplicate detection |
| Consistent Hashing | Distributed caches, database sharding, CDN routing |

---

## Real-World Examples by Company

### Google: Graphs Everywhere
- **PageRank:** Models the web as a directed graph. Each page is a node, each link is an edge. PageRank computes the "importance" of each page using iterative graph algorithms (essentially finding the stationary distribution of a random walk).
- **Knowledge Graph:** 500B+ facts about 5B+ entities. Powers the info boxes you see in search results. Graph traversal to answer questions like "who is the spouse of the CEO of Tesla?"
- **Google Maps:** Road network is a weighted directed graph (~1B nodes). Uses contraction hierarchies (precomputed shortcuts in the graph) for fast routing. Real-time traffic updates edge weights.
- **Borg/Kubernetes scheduling:** Task dependencies form a DAG. Topological sort for scheduling order. Bin packing (similar to knapsack) for placing tasks on machines.

### Netflix: Caching at Scale
- **EVCache (based on Memcached):** Caches almost everything — user profiles, viewing history, recommendations. 30M+ requests/second across the fleet.
- **Cache strategy:** Write-through for critical data (user preferences), cache-aside for computed data (recommendations). Multiple cache tiers: L1 (in-process), L2 (EVCache cluster per region).
- **Content delivery:** The entire Open Connect CDN is essentially a massive distributed cache. Pre-positions content on ISP-local servers. Uses consistent hashing to determine which server caches which content.
- **Recommendation engine:** Precomputes recommendations in batch (Spark) and caches results. Real-time re-ranking using a lightweight model that reads from cache.

### Uber: Geospatial Algorithms
- **H3 (hexagonal hierarchical geospatial index):** Uber's open-source library. Divides the world into hexagonal cells at multiple resolutions. Used for surge pricing (demand per cell), driver matching (find drivers in nearby cells), and analytics.
- **Matching algorithm:** When you request a ride, Uber finds nearby drivers using geospatial indexing (R-tree or geohash), then runs a matching algorithm considering ETA, driver rating, trip profitability. This is essentially a bipartite matching problem with constraints.
- **ETA prediction:** Graph-based routing (road network as weighted graph) combined with ML. Edge weights are dynamic (traffic, weather, time of day). Uses historical trip data to learn typical edge weights.
- **Dynamic pricing (surge):** Monitors supply (available drivers) and demand (ride requests) per H3 cell. Adjusts prices using a market equilibrium algorithm. Essentially real-time optimization across geographic partitions.

### Amazon: Distributed Systems and the Dynamo Paper
- **DynamoDB (based on Dynamo):** Consistent hashing for data partitioning. Vector clocks for conflict resolution. Gossip protocol for membership and failure detection. Sloppy quorum for high availability.
- **Shopping cart:** Classic example of choosing availability over consistency. Uses CRDTs (conflict-free replicated data types) — adding an item to the cart is a commutative operation, so replicas can diverge and merge without conflicts.
- **Recommendation system:** "Customers who bought X also bought Y" — item-to-item collaborative filtering. Precomputed using offline batch processing (essentially building a similarity graph between products).
- **AWS Auto Scaling:** Uses control theory (PID controllers) and predictive scaling. The scaling algorithm is similar to rate limiting with feedback loops.

### Meta/Facebook: The Social Graph
- **TAO (The Associations and Objects):** Facebook's distributed graph data store. Handles 1B+ reads/sec. Objects (users, posts, photos) and associations (friend, likes, tagged_in). Heavily cached — TAO is essentially a graph-aware caching layer over MySQL.
- **News Feed ranking:** Fan-out on write for most users (precompute feed). Fan-out on read for high-follower accounts (celebrities). Ranking uses a ML model scoring each candidate story. The candidate generation phase is graph traversal (stories from friends, friends-of-friends, groups, pages).
- **Graph search:** "Friends who live in San Francisco and work at Google" — this is subgraph pattern matching on the social graph. Uses inverted indexes combined with graph traversal.
- **Memcache at scale:** Facebook runs the world's largest Memcached deployment. Custom consistent hashing, UDP for gets (lower overhead than TCP), lease mechanism to prevent thundering herd on cache invalidation.
