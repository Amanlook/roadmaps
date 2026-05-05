# High-Level Design: Search Autocomplete & Ranking

## 1. Problem Statement

Design a search autocomplete and ranking system that provides real-time typeahead suggestions as users type, and returns relevance-ranked full-text search results. The system must handle prefix matching at scale using tries, support full-text search via inverted indexes (Elasticsearch), tolerate typos with fuzzy matching, and serve suggestions within 100ms at the p99 latency target.

---

## 2. Functional Requirements

- **Typeahead / Autocomplete**: As the user types each character, return top-K (e.g., 10) suggested queries matching the prefix
- **Full-text search**: Given a completed query, return ranked results from the document corpus
- **Relevance scoring**: Rank results using TF-IDF/BM25; boost by popularity, recency, personalization
- **Typo tolerance**: Handle misspellings using edit distance / fuzzy matching (e.g., "amazn" → "amazon")
- **Trending queries**: Surface trending/popular queries in suggestions
- **Search history**: Personalized suggestions from user's past searches
- **Query analytics**: Track query frequency, CTR, zero-result rate

## 3. Non-Functional Requirements

- **Low Latency**: Autocomplete < 100ms (p99); search results < 500ms (p99)
- **High Availability**: 99.99% uptime — search is a core user path
- **Scalability**: Handle 100K autocomplete QPS, 50K search QPS
- **Freshness**: New content searchable within 5 minutes; trending queries updated every minute
- **Relevance quality**: Measured by MRR (Mean Reciprocal Rank) and CTR on top results

---

## 4. Capacity Estimation

### Traffic

```
Daily active users:        100 million
Searches per user per day: 5
Total searches/day:        500 million

Average characters per query: 15
Autocomplete requests per search: ~8 (one per keystroke after debounce)
Total autocomplete QPS:    500M * 8 / 86,400 ≈ 46,000 req/sec (avg)
Peak autocomplete QPS:     ~100,000 req/sec (2x peak)

Full search QPS:           500M / 86,400 ≈ 5,800 req/sec (avg)
Peak search QPS:           ~15,000 req/sec
```

### Storage

```
Autocomplete Trie:
  - Unique query prefixes: ~500 million
  - Average prefix length: 10 chars
  - Per node: char (1B) + children pointers (8B * avg 5) + count (8B) + top-K cache (10 * 50B)
  - Trie size estimate: ~100 GB (across all shards)
  - Redis cache for hot prefixes: ~20 GB

Full-text Index (Elasticsearch):
  - Document corpus: 1 billion documents
  - Average document size: 2 KB (title + description + metadata)
  - Raw data: 1B * 2 KB = 2 TB
  - Inverted index overhead: ~1.5x raw = 3 TB
  - With replicas (1 primary + 1 replica): 6 TB total

Query logs:
  - 500M queries/day * 200 bytes = 100 GB/day
  - Retained 90 days: 9 TB
```

### Bandwidth

```
Autocomplete: 100K req/s * 1 KB response = 100 MB/s
Search:       15K req/s * 5 KB response = 75 MB/s
Total outbound: ~175 MB/s
```

---

## 5. Core Concepts

### 5.1 Trie for Prefix Matching

```
Trie structure for autocomplete:

  Root
   ├── a
   │   ├── m
   │   │   ├── a
   │   │   │   ├── z
   │   │   │   │   ├── o
   │   │   │   │   │   └── n ★ ("amazon", count: 50M)
   │   │   │   └── r ★ ("amar", count: 200K)
   │   └── p
   │       ├── p
   │       │   ├── l
   │       │   │   └── e ★ ("apple", count: 40M)
   │       │   └── s ★ ("apps", count: 10M)
   ├── f
   │   ├── a
   │   │   └── c
   │   │       └── e
   │   │           └── b
   │   │               └── o
   │   │                   └── o
   │   │                       └── k ★ ("facebook", count: 30M)

Each node stores:
  - Character
  - Map of children (char → node)
  - is_end_of_word: bool
  - Frequency count (for ranking)
  - Top-K suggestions cached at this node (precomputed)

Lookup "am":
  → Traverse root → a → m
  → Return precomputed top-K: ["amazon", "amazon prime", "amc", "american airlines", ...]
  → O(L) where L = prefix length

Why precompute top-K at each node?
  - Without: must DFS entire subtree to find top results → O(subtree size)
  - With: O(prefix_length) lookup + O(1) result retrieval
  - Trade-off: more memory, but 100x faster reads
```

### 5.2 Inverted Index (Elasticsearch)

```
Document corpus:
  Doc1: "Amazon Prime Video streaming service"
  Doc2: "Amazon Web Services cloud computing"
  Doc3: "Apple TV streaming movies"

Inverted Index:
  Term          → Postings List (doc_id, term_frequency, positions)
  ─────────────────────────────────────────────────────────
  "amazon"      → [(Doc1, tf=1, [0]), (Doc2, tf=1, [0])]
  "prime"       → [(Doc1, tf=1, [1])]
  "video"       → [(Doc1, tf=1, [2])]
  "streaming"   → [(Doc1, tf=1, [3]), (Doc3, tf=1, [2])]
  "service"     → [(Doc1, tf=1, [4])]
  "web"         → [(Doc2, tf=1, [1])]
  "services"    → [(Doc2, tf=1, [2])]
  "cloud"       → [(Doc2, tf=1, [3])]
  "computing"   → [(Doc2, tf=1, [4])]
  "apple"       → [(Doc3, tf=1, [0])]
  "tv"          → [(Doc3, tf=1, [1])]
  "movies"      → [(Doc3, tf=1, [3])]

Query "amazon streaming":
  → Lookup "amazon": {Doc1, Doc2}
  → Lookup "streaming": {Doc1, Doc3}
  → Intersection/union with scoring → Doc1 ranks highest (matches both terms)
```

### 5.3 Relevance Scoring: TF-IDF and BM25

```
TF-IDF:
  TF (Term Frequency):  How often the term appears in THIS document
    tf(t, d) = count(t in d) / total_terms(d)

  IDF (Inverse Document Frequency): How rare the term is across ALL documents
    idf(t) = log(N / df(t))
    where N = total docs, df(t) = docs containing term t

  Score = tf(t, d) * idf(t)

  Example:
    "the" appears in 99% of docs → IDF ≈ 0 (not useful for ranking)
    "kubernetes" appears in 0.1% of docs → IDF ≈ 3.0 (highly discriminative)

BM25 (improvement over TF-IDF):
  score(q, d) = Σ IDF(qi) * [tf(qi, d) * (k1 + 1)] / [tf(qi, d) + k1 * (1 - b + b * |d|/avgdl)]

  Key parameters:
    k1 = 1.2 (term frequency saturation — diminishing returns for repeated terms)
    b  = 0.75 (length normalization — penalize longer documents slightly)

  Why BM25 > TF-IDF:
    - TF-IDF: tf grows linearly (10 occurrences = 10x score of 1 occurrence)
    - BM25: tf saturates (10 occurrences ≈ 2x score of 1 occurrence)
    - BM25 normalizes by document length (short docs with same tf rank higher)

  Elasticsearch uses BM25 by default.

Additional ranking signals (combined with BM25):
  - Popularity score (click count, page rank)
  - Recency boost (newer content ranked higher)
  - Personalization (user's past behavior)
  - Field boosts (title match > body match)
  - Final score = BM25 * popularity_weight * recency_decay * personalization_boost
```

### 5.4 Typo Tolerance & Fuzzy Matching

```
Edit distance (Levenshtein distance):
  Minimum number of single-character edits to transform one string into another.
  Edits: insertion, deletion, substitution

  Example:
    "amazn" → "amazon"   = 1 edit (insert 'o')
    "amzon" → "amazon"   = 1 edit (substitute 'z'→'a' and shift)
    "appel" → "apple"    = 1 edit (swap 'e' and 'l')

  Elasticsearch fuzzy query:
    { "query": { "fuzzy": { "title": { "value": "amazn", "fuzziness": 2 } } } }
    → Matches "amazon" (edit distance ≤ 2)

  Implementation approaches:
    1. Levenshtein automaton — build DFA accepting all strings within edit distance k
    2. n-gram index — index "amazon" as ["am", "ma", "az", "zo", "on"]
       → "amazn" n-grams ["am", "ma", "az", "zn"] overlap → candidate match
    3. Symmetric delete — precompute all deletions within distance k at index time
       → At query time, generate deletions of query and look up

  Trade-off:
    fuzziness=1: fast, catches most typos (90%+ of single-char errors)
    fuzziness=2: slower, catches more but increases false positives
    fuzziness=AUTO: Elasticsearch default — scales with term length
      - 0-2 chars: exact match
      - 3-5 chars: fuzziness 1
      - 6+ chars: fuzziness 2
```

---

## 6. API Design

### REST APIs

```
# Autocomplete
GET /api/v1/autocomplete?q=ama&limit=10&user_id=u123
  Response 200: {
    "suggestions": [
      {"text": "amazon", "score": 0.95, "type": "popular"},
      {"text": "amazon prime", "score": 0.90, "type": "popular"},
      {"text": "amazon careers", "score": 0.60, "type": "history"},
      {"text": "amc theaters", "score": 0.55, "type": "popular"},
      {"text": "amtrak", "score": 0.50, "type": "popular"}
    ],
    "query_time_ms": 12
  }

# Full-text search
GET /api/v1/search?q=amazon+streaming&page=1&size=20&sort=relevance
  Response 200: {
    "results": [
      {
        "doc_id": "d_123",
        "title": "Amazon Prime Video",
        "snippet": "...streaming service with thousands of movies and shows...",
        "url": "https://primevideo.com",
        "score": 12.45
      },
      ...
    ],
    "total_results": 1240,
    "page": 1,
    "query_time_ms": 85,
    "did_you_mean": null,
    "filters_available": {
      "category": [{"name": "Streaming", "count": 340}, ...],
      "date_range": ["past_week", "past_month", "past_year"]
    }
  }

# Search with filters
GET /api/v1/search?q=laptop&category=electronics&price_min=500&price_max=1500&sort=price_asc

# Trending queries
GET /api/v1/trending?limit=10&region=US
  Response 200: {
    "trending": [
      {"query": "iphone 17", "search_count": 2400000, "trend": "rising"},
      {"query": "world cup", "search_count": 1800000, "trend": "stable"},
      ...
    ]
  }

# Log search event (for analytics)
POST /api/v1/search/events
  Body: {
    "query": "amazon streaming",
    "user_id": "u123",
    "result_clicked": "d_123",
    "position_clicked": 1,
    "session_id": "sess_456"
  }
```

---

## 7. System Architecture

```
  ┌──────────────────────────────────────────────────────────────────────────┐
  │                              Clients                                    │
  │                                                                         │
  │  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐                │
  │  │   Web App     │   │  Mobile App  │   │  Voice/API   │                │
  │  │  (debounce    │   │  (debounce   │   │  Clients     │                │
  │  │   200ms)      │   │   300ms)     │   │              │                │
  │  └──────┬────────┘   └──────┬───────┘   └──────┬───────┘                │
  └─────────┼────────────────────┼──────────────────┼───────────────────────┘
            │                    │                  │
            └────────────────────┼──────────────────┘
                                 │
                                 ▼
                      ┌─────────────────────┐
                      │    CDN / Edge Cache  │
                      │                      │
                      │  Cache popular       │
                      │  autocomplete        │
                      │  prefixes at edge    │
                      │  (TTL: 60s)          │
                      └──────────┬──────────┘
                                 │
                                 ▼
                      ┌─────────────────────┐
                      │    API Gateway       │
                      │                      │
                      │  - Rate limiting     │
                      │  - Auth              │
                      │  - Route: /auto →    │
                      │    Autocomplete Svc  │
                      │  - Route: /search →  │
                      │    Search Service    │
                      └────┬────────────┬───┘
                           │            │
              ┌────────────┘            └────────────┐
              │                                      │
              ▼                                      ▼
  ┌──────────────────────┐              ┌──────────────────────┐
  │  Autocomplete        │              │  Search Service      │
  │  Service             │              │                      │
  │                      │              │  - Parse query       │
  │  - Prefix lookup     │              │  - Spell check       │
  │  - Personalization   │              │  - Query expansion   │
  │  - Trending blend    │              │  - Execute search    │
  │  - Fuzzy match       │              │  - Re-rank results   │
  │                      │              │  - Snippet generation│
  └───┬──────────┬───────┘              └───┬──────────┬───────┘
      │          │                          │          │
      ▼          ▼                          ▼          ▼
  ┌────────┐ ┌────────────┐          ┌───────────┐ ┌──────────────┐
  │ Redis  │ │ Trie       │          │ Elastic-  │ │ Re-ranking   │
  │ Cache  │ │ Service    │          │ search    │ │ Service      │
  │        │ │            │          │ Cluster   │ │              │
  │ Hot    │ │ In-memory  │          │           │ │ ML model for │
  │ prefix │ │ trie with  │          │ Inverted  │ │ personalized │
  │ cache  │ │ top-K at   │          │ index     │ │ re-ranking   │
  │ (20GB) │ │ each node  │          │ BM25      │ │              │
  └────────┘ └──────┬─────┘          │ scoring   │ └──────────────┘
                    │                └───────────┘
                    │
                    ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │                     Data Pipeline                                │
  │                                                                  │
  │  ┌────────────┐    ┌──────────┐    ┌─────────────────────────┐  │
  │  │ Query Log  │───►│  Kafka   │───►│  Aggregation Service    │  │
  │  │ Collector  │    │          │    │                         │  │
  │  │            │    │  Topics: │    │  - Count query freq     │  │
  │  │ Every      │    │  queries │    │  - Detect trending      │  │
  │  │ search &   │    │  clicks  │    │  - Update trie counts   │  │
  │  │ click      │    │  events  │    │  - Rebuild top-K cache  │  │
  │  └────────────┘    └──────────┘    └─────────────┬───────────┘  │
  │                                                  │              │
  │                                     ┌────────────┘              │
  │                                     ▼                           │
  │                         ┌─────────────────────┐                 │
  │                         │  Trie Builder        │                 │
  │                         │  (Offline, periodic) │                 │
  │                         │                      │                 │
  │                         │  Rebuild trie every  │                 │
  │                         │  15 min from query   │                 │
  │                         │  frequency data      │                 │
  │                         │                      │                 │
  │                         │  Deploy to Trie      │                 │
  │                         │  Service (blue/green)│                 │
  │                         └─────────────────────┘                 │
  └──────────────────────────────────────────────────────────────────┘

  ┌──────────────────────────────────────────────────────────────────┐
  │                     Data Stores                                  │
  │                                                                  │
  │  ┌────────────────────┐    ┌──────────────────────────────────┐  │
  │  │  PostgreSQL         │    │  Elasticsearch Cluster           │  │
  │  │                     │    │                                  │  │
  │  │  - query_logs       │    │  - document index (1B docs)     │  │
  │  │  - user_search_     │    │  - 20 shards, 1 replica each   │  │
  │  │    history           │    │  - BM25 scoring + custom       │  │
  │  │  - trending_queries │    │    function_score               │  │
  │  │  - analytics        │    │                                  │  │
  │  └────────────────────┘    └──────────────────────────────────┘  │
  │                                                                  │
  │  ┌────────────────────┐    ┌──────────────────────────────────┐  │
  │  │  Redis Cluster      │    │  S3 / HDFS                      │  │
  │  │                     │    │                                  │  │
  │  │  - autocomplete     │    │  - raw query logs (archive)     │  │
  │  │    cache (prefix→   │    │  - trie snapshots               │  │
  │  │    suggestions)     │    │  - analytics data warehouse     │  │
  │  │  - user session     │    │                                  │  │
  │  │  - trending cache   │    │                                  │  │
  │  └────────────────────┘    └──────────────────────────────────┘  │
  └──────────────────────────────────────────────────────────────────┘
```

---

## 8. Autocomplete: Precomputed vs Real-Time

```
Approach 1: PRECOMPUTED (recommended for top queries)
  ────────────────────────────────────────────────
  - Offline job aggregates query frequencies every 15 minutes
  - Builds trie with top-K suggestions precomputed at each node
  - Deploys new trie to Trie Service via blue/green swap
  - At query time: traverse trie to prefix → return cached top-K

  Pros: O(prefix_length) latency, extremely fast
  Cons: 15-min staleness, memory-heavy

  Flow:
    Kafka (query logs) → Spark/Flink aggregation → Trie Builder → Trie Service
                                                                       │
    Client ──prefix──► Redis cache ──miss──► Trie Service ──top-K──► Client

Approach 2: REAL-TIME (for personalized / recent)
  ────────────────────────────────────────────────
  - User's search history stored in Redis sorted set (per user)
  - On autocomplete, merge: 60% precomputed + 20% personal + 20% trending

  Flow:
    prefix "ama" →
      1. Trie Service: ["amazon", "amazon prime", "amc"] (precomputed, popular)
      2. Redis user history: ZRANGEBYLEX user:u123:history "[ama" "[ama\xff"
         → ["amazon seller central"] (user recently searched)
      3. Redis trending: ZREVRANGE trending:US 0 4
         → ["amazon prime day"] (trending now)
      4. Merge and deduplicate → final top-10

  Personalized ranking formula:
    score = 0.6 * popularity_score +
            0.2 * personal_relevance +
            0.2 * trending_score

  Where:
    popularity_score    = log(global_search_count) / max_log_count
    personal_relevance  = 1.0 if user searched recently, decay by time
    trending_score      = recent_count / baseline_count (velocity)
```

---

## 9. Data Flow

### Autocomplete Flow

```
1. User types "ama" in search box
2. Client debounces (200ms) then sends GET /autocomplete?q=ama
3. CDN: check edge cache → HIT → return cached suggestions (most common prefixes)
4. MISS → API Gateway routes to Autocomplete Service
5. Autocomplete Service:
   a. Check Redis cache: GET autocomplete:ama → HIT → return
   b. MISS → query Trie Service: trie.search("ama") → top-10
   c. If user_id present: fetch personal history from Redis
   d. Fetch trending queries from Redis
   e. Merge: precomputed (60%) + personal (20%) + trending (20%)
   f. Cache result in Redis: SET autocomplete:ama {result} EX 60
   g. Return merged suggestions
6. Total latency: < 50ms (cache hit), < 100ms (cache miss)
```

### Full-Text Search Flow

```
1. User submits query "amazn streaming" (note typo)
2. API Gateway routes to Search Service
3. Search Service:
   a. Spell check: "amazn" → "amazon" (did you mean?)
   b. Tokenize and analyze: ["amazon", "streaming"]
   c. Query expansion: "streaming" → also match "stream", "streams"
   d. Build Elasticsearch query:
      {
        "query": {
          "bool": {
            "should": [
              {"match": {"title": {"query": "amazon streaming", "boost": 3.0}}},
              {"match": {"body": {"query": "amazon streaming", "boost": 1.0}}},
              {"fuzzy": {"title": {"value": "amazn", "fuzziness": "AUTO"}}}
            ]
          }
        },
        "function_score": {
          "functions": [
            {"field_value_factor": {"field": "popularity", "modifier": "log1p"}},
            {"exp": {"publish_date": {"scale": "30d", "decay": 0.5}}}
          ]
        }
      }
   e. Elasticsearch: scatter query to all shards → each shard scores locally
      → gather top results → merge across shards → return top-20
   f. Generate snippets: extract relevant text around matching terms
   g. Re-rank with ML model (optional): consider user profile, CTR history
   h. Return ranked results with metadata
4. Log search event to Kafka for analytics
```

---

## 10. Database Schema

### PostgreSQL (Query Analytics)

```sql
CREATE TABLE query_logs (
    log_id          BIGSERIAL PRIMARY KEY,
    query_text      VARCHAR(500) NOT NULL,
    user_id         BIGINT,
    session_id      VARCHAR(100),
    result_count    INT,
    latency_ms      INT,
    region          VARCHAR(10),
    platform        VARCHAR(20),        -- web, ios, android
    created_at      TIMESTAMP DEFAULT NOW(),
    INDEX idx_query_text (query_text),
    INDEX idx_created_at (created_at)
);
-- Partitioned by day for efficient archival

CREATE TABLE query_frequencies (
    query_text      VARCHAR(500) PRIMARY KEY,
    total_count     BIGINT NOT NULL DEFAULT 0,
    count_1h        BIGINT NOT NULL DEFAULT 0,    -- rolling 1-hour count
    count_24h       BIGINT NOT NULL DEFAULT 0,    -- rolling 24-hour count
    last_searched   TIMESTAMP NOT NULL,
    updated_at      TIMESTAMP DEFAULT NOW()
);

CREATE TABLE user_search_history (
    user_id         BIGINT NOT NULL,
    query_text      VARCHAR(500) NOT NULL,
    search_count    INT DEFAULT 1,
    last_searched   TIMESTAMP DEFAULT NOW(),
    PRIMARY KEY (user_id, query_text),
    INDEX idx_user_last (user_id, last_searched DESC)
);

CREATE TABLE search_click_events (
    event_id        BIGSERIAL PRIMARY KEY,
    query_text      VARCHAR(500) NOT NULL,
    user_id         BIGINT,
    doc_id          VARCHAR(100) NOT NULL,
    position        INT NOT NULL,               -- rank position clicked
    dwell_time_sec  INT,                        -- time on result page
    created_at      TIMESTAMP DEFAULT NOW(),
    INDEX idx_query_clicks (query_text, created_at)
);

CREATE TABLE trending_queries (
    query_text      VARCHAR(500) PRIMARY KEY,
    region          VARCHAR(10) NOT NULL,
    velocity        FLOAT NOT NULL,             -- rate of increase
    current_count   BIGINT NOT NULL,
    baseline_count  BIGINT NOT NULL,
    trend_status    VARCHAR(20) NOT NULL,        -- rising, stable, declining
    detected_at     TIMESTAMP DEFAULT NOW(),
    INDEX idx_region_velocity (region, velocity DESC)
);
```

### Elasticsearch Index Mapping

```json
{
  "mappings": {
    "properties": {
      "doc_id":        { "type": "keyword" },
      "title":         { "type": "text", "analyzer": "standard", "boost": 3.0 },
      "body":          { "type": "text", "analyzer": "standard" },
      "url":           { "type": "keyword" },
      "category":      { "type": "keyword" },
      "tags":          { "type": "keyword" },
      "popularity":    { "type": "float" },
      "publish_date":  { "type": "date" },
      "author":        { "type": "keyword" },
      "language":      { "type": "keyword" },
      "suggest": {
        "type": "completion",
        "analyzer": "simple",
        "search_analyzer": "simple"
      }
    }
  },
  "settings": {
    "number_of_shards": 20,
    "number_of_replicas": 1,
    "analysis": {
      "analyzer": {
        "autocomplete_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "edge_ngram_filter"]
        }
      },
      "filter": {
        "edge_ngram_filter": {
          "type": "edge_ngram",
          "min_gram": 2,
          "max_gram": 20
        }
      }
    }
  }
}
```

---

## 11. Trie Building & Deployment

```
Offline Trie Build Pipeline (every 15 minutes):

  ┌─────────────┐     ┌──────────────┐     ┌───────────────────┐
  │ Query Logs   │────►│ Spark / Flink │────►│ Frequency Table   │
  │ (Kafka/S3)  │     │ Aggregation  │     │ (query → count)   │
  └─────────────┘     └──────────────┘     └────────┬──────────┘
                                                     │
                                                     ▼
                                           ┌───────────────────┐
                                           │ Trie Builder      │
                                           │                   │
                                           │ 1. Insert all     │
                                           │    queries by     │
                                           │    frequency      │
                                           │                   │
                                           │ 2. At each node,  │
                                           │    precompute     │
                                           │    top-K          │
                                           │    suggestions    │
                                           │                   │
                                           │ 3. Serialize trie │
                                           │    to snapshot    │
                                           └────────┬──────────┘
                                                    │
                                          ┌─────────┴──────────┐
                                          ▼                    ▼
                                 ┌──────────────┐    ┌──────────────┐
                                 │ Trie Svc v1  │    │ Trie Svc v2  │
                                 │ (currently   │    │ (loading new │
                                 │  serving)    │    │  snapshot)   │
                                 └──────────────┘    └──────────────┘
                                                            │
                                                  Traffic switch
                                                  (blue/green)
                                                            │
                                                            ▼
                                                     v2 now serves

Trie sharding:
  - Shard by first character: 26 shards (a-z) + 10 (0-9) + 1 (other)
  - Each shard fits in memory (< 4 GB)
  - Autocomplete Service routes prefix to correct shard
  - Consistent hashing for shard assignment
```

---

## 12. Scaling Strategies

### Autocomplete Service
- **Edge caching**: CDN caches top 10K most common prefixes (1-2 char prefixes = 90% of traffic)
- **Redis tier**: hot prefix cache with 60s TTL — absorbs spikes
- **Trie sharding**: partition by first 1-2 characters across trie nodes
- **Blue/green deployment**: zero-downtime trie updates every 15 min

### Elasticsearch Cluster
- **Sharding**: 20 primary shards, 1 replica each = 40 total shards
- **Routing**: route by document category to reduce scatter
- **Caching**: ES query cache for repeated queries; request cache for aggregations
- **Index lifecycle**: hot-warm-cold architecture
  - Hot: last 30 days (SSD, more replicas)
  - Warm: 30-180 days (HDD, fewer replicas)
  - Cold: 180+ days (S3 snapshots, searchable on demand)
- **Horizontal scaling**: add data nodes for throughput; add replicas for read QPS

### Query Pipeline
- **Debouncing**: client-side 200-300ms debounce reduces autocomplete QPS by 60%
- **Request cancellation**: cancel in-flight autocomplete when user types next char
- **Batch aggregation**: Flink processes query logs in 1-minute micro-batches

---

## 13. Bottlenecks & Trade-offs

| Concern | Mitigation |
|---|---|
| **Trie memory** | Shard by prefix; prune rare queries (count < 100); compress trie nodes |
| **Trie staleness** | 15-min rebuild cycle; real-time trending overlay for freshness |
| **Elasticsearch latency at scale** | Shard routing, query caching, fewer replicas for write-heavy indices |
| **Typo tolerance perf** | Limit fuzziness to 2; use n-gram index for large corpora |
| **Cold start (new user)** | Fall back to popular queries only; use demographic-based defaults |
| **Offensive/inappropriate suggestions** | Blocklist filter applied before returning suggestions |
| **Multilingual search** | Language-specific analyzers in ES; separate tries per language |

### Key Trade-offs

1. **Precomputed vs real-time trie**: Precomputed = faster reads, stale data. Real-time = fresh, expensive compute. Hybrid approach balances both
2. **BM25 vs ML ranking**: BM25 = interpretable, fast, good baseline. ML re-ranking = better relevance but adds 20-50ms latency. Use two-phase: BM25 for candidate retrieval, ML for top-N re-ranking
3. **Trie vs Redis sorted sets**: Trie = optimal for prefix matching but complex ops. Redis ZRANGEBYLEX = simpler ops, good enough for moderate scale. Use trie for global suggestions, Redis for personal history
4. **Fuzzy matching at index vs query time**: Index-time (n-grams) = faster queries, larger index. Query-time (Levenshtein) = smaller index, slower queries. ES uses hybrid approach

---

## 14. Monitoring & Observability

### Key Metrics

```
Autocomplete:
  - p50/p95/p99 latency (target: p99 < 100ms)
  - Cache hit rate: CDN, Redis, trie (target: > 90% at Redis layer)
  - Suggestions acceptance rate (user clicked a suggestion vs typed full query)
  - Zero-suggestion rate (prefix returned no results)
  - Trie size and memory usage per shard

Search:
  - p50/p95/p99 search latency (target: p99 < 500ms)
  - Zero-result rate (target: < 5%)
  - Click-through rate on top-3 results (target: > 40%)
  - Mean Reciprocal Rank (MRR) — quality metric
  - ES cluster health: CPU, heap, GC pauses, shard count

Pipeline:
  - Kafka consumer lag on query-events topic
  - Trie rebuild duration and success rate
  - Query frequency aggregation lag
  - Trending detection accuracy (precision/recall)
```

### Alerting

- Autocomplete p99 > 200ms
- Search p99 > 1000ms
- Zero-result rate > 10%
- ES cluster red status (shards unassigned)
- ES heap usage > 80%
- Redis memory > 80% capacity
- Trie rebuild failed 2 consecutive times
- Kafka consumer lag > 100K messages
- CTR drops below 30% (potential relevance regression)

---
