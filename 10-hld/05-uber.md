# High-Level Design: Uber (Ride-Hailing Platform)

## 1. Problem Statement

Design a ride-hailing platform like Uber that connects riders with nearby drivers in real-time, handles ride matching, live location tracking, ETA calculation, payments, and surge pricing.

---

## 2. Functional Requirements

- Rider can request a ride from pickup to drop-off location
- System matches rider with nearest available driver
- Real-time location tracking of drivers and active rides
- ETA calculation for pickup and drop-off
- Fare estimation and calculation
- Driver can accept/decline ride requests
- Ride status updates (requested, accepted, arriving, in-progress, completed)
- Payment processing
- Rating and reviews for drivers and riders
- Surge pricing during high-demand periods
- Ride history

## 3. Non-Functional Requirements

- **Low latency**: Ride matching < 5 seconds, location updates < 1 second
- **High availability**: 99.99% — service downtime means lost revenue for drivers
- **Consistency**: Strong consistency for ride state; eventual for location
- **Scale**: 20M daily rides, 5M concurrent drivers
- **Real-time**: Location updates every 3-5 seconds per active driver

---

## 4. Capacity Estimation

### Traffic

```
Daily rides:              20 million
Concurrent drivers:       5 million
Active rides at any time: ~1 million

Location updates:
  5M drivers * 1 update every 4 seconds = 1.25 million updates/second

Ride requests/second:     20M / 86,400 ≈ 230 /s
Peak ride requests:       ~2,000 /s (rush hour, 10x average)

Trip queries (ETA, fare):  ~500K /s
```

### Storage

```
Location data:
  Per update: driver_id(8B) + lat(8B) + lng(8B) + timestamp(8B) + metadata(20B) = ~52 bytes
  1.25M updates/s * 52B = 65 MB/s = 5.6 TB/day
  Keep 30 days: 168 TB (then archive)

Ride data:
  Per ride: ~1 KB (pickup, dropoff, fare, driver, rider, timestamps, route)
  20M rides/day * 1 KB = 20 GB/day
  Yearly: 7.3 TB

User data (riders + drivers):
  100M users * 1 KB = 100 GB (static, grows slowly)
```

### Bandwidth

```
Location ingestion: 65 MB/s inbound
Location queries: ~200 MB/s (proximity searches, map updates)
API calls: ~50 MB/s
```

---

## 5. API Design

```
# Rider APIs
POST   /api/v1/rides/estimate
  Body: { pickup: {lat, lng}, dropoff: {lat, lng}, ride_type: "UberX" }
  Response: { estimated_fare, estimated_eta_min, surge_multiplier }

POST   /api/v1/rides/request
  Body: { pickup: {lat, lng}, dropoff: {lat, lng}, ride_type, payment_method_id }
  Response 201: { ride_id, status: "matching", estimated_pickup_eta }

GET    /api/v1/rides/{ride_id}
  Response: { ride_id, status, driver, vehicle, eta, fare, route }

DELETE /api/v1/rides/{ride_id}   -- cancel

# Driver APIs
PUT    /api/v1/drivers/location
  Body: { lat, lng, heading, speed }
  (called every 3-5 seconds)

PUT    /api/v1/drivers/availability
  Body: { available: true/false }

POST   /api/v1/rides/{ride_id}/accept
POST   /api/v1/rides/{ride_id}/arrive
POST   /api/v1/rides/{ride_id}/start
POST   /api/v1/rides/{ride_id}/complete

# Shared
GET    /api/v1/rides/{ride_id}/track     -- real-time location (WebSocket/SSE)
POST   /api/v1/rides/{ride_id}/rate      { rating: 5, comment: "..." }
GET    /api/v1/rides/history?cursor&limit
```

---

## 6. System Architecture

```
┌──────────────┐              ┌──────────────┐
│  Rider App   │              │  Driver App  │
│              │              │              │
│  - Request   │              │ - Location   │
│    ride      │              │   updates    │
│  - Track     │              │ - Accept/    │
│    driver    │              │   decline    │
└──────┬───────┘              └──────┬───────┘
       │                             │
       │    WebSocket / HTTPS        │   WebSocket (location stream)
       └──────────────┬──────────────┘
                      │
                      ▼
             ┌─────────────────┐
             │  API Gateway /  │
             │  Load Balancer  │
             └────────┬────────┘
                      │
     ┌────────────────┼─────────────────────────────┐
     │                │                             │
     ▼                ▼                             ▼
┌──────────┐   ┌──────────────┐            ┌──────────────────┐
│  Ride    │   │  Location    │            │  Matching        │
│  Service │   │  Service     │            │  Service         │
│          │   │              │            │                  │
│ - CRUD   │   │ - Ingest     │            │ - Find nearby    │
│   rides  │   │   driver loc │            │   drivers        │
│ - State  │   │ - Serve      │            │ - Rank by ETA    │
│   machine│   │   proximity  │            │ - Dispatch       │
│ - Fare   │   │   queries    │            │                  │
└────┬─────┘   └──────┬───────┘            └────────┬─────────┘
     │                │                             │
     │                ▼                             │
     │    ┌──────────────────────┐                  │
     │    │  Geospatial Index    │◄─────────────────┘
     │    │                      │
     │    │  - QuadTree / GeoHash│
     │    │  - In-memory index   │
     │    │  - Redis GEO         │
     │    │                      │
     │    │  Partitioned by      │
     │    │  geographic region   │
     │    └──────────────────────┘
     │
     ├──────────────────────────────────────────────┐
     │                                              │
     ▼                                              ▼
┌──────────────────┐                    ┌───────────────────────┐
│  ETA / Routing   │                    │  Pricing Service      │
│  Service         │                    │                       │
│                  │                    │  - Base fare calc     │
│  - Map data      │                    │  - Surge pricing      │
│  - Road network  │                    │  - Dynamic pricing    │
│    graph         │                    │    based on supply/   │
│  - Dijkstra /    │                    │    demand ratio       │
│    A* algorithm  │                    │                       │
└──────────────────┘                    └───────────────────────┘
     │
     ▼
┌──────────────────────────────────────────────────────────────┐
│                      Data Layer                              │
│                                                              │
│  ┌──────────────┐ ┌──────────────┐ ┌────────────────────┐   │
│  │ Ride DB      │ │ User DB      │ │ Location Store     │   │
│  │ (PostgreSQL) │ │ (PostgreSQL) │ │ (Redis + Cassandra)│   │
│  │              │ │              │ │                    │   │
│  │ - Rides      │ │ - Riders     │ │ - Real-time (Redis)│   │
│  │ - Payments   │ │ - Drivers    │ │ - Historical       │   │
│  │ - Ratings    │ │ - Vehicles   │ │   (Cassandra)      │   │
│  └──────────────┘ └──────────────┘ └────────────────────┘   │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Kafka (Event Bus)                                    │   │
│  │  - Location events, ride events, payment events       │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌──────────────┐ ┌──────────────────────────────────────┐  │
│  │ Payment      │ │  Analytics / ML Pipeline             │  │
│  │ Service      │ │  - Demand forecasting                │  │
│  │ (Stripe)     │ │  - Surge pricing model               │  │
│  └──────────────┘ │  - ETA model training                │  │
│                    └──────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

---

## 7. Geospatial Indexing

### Option A: GeoHash

```
Geohash divides the world into a grid of cells:
  Precision 6: ~1.2 km x 0.6 km cells
  Precision 7: ~150m x 150m cells

  ┌───────┬───────┬───────┐
  │ 9q8yy │ 9q8yz │ 9q8zp │
  ├───────┼───────┼───────┤
  │ 9q8yv │ 9q8yw │ 9q8zn │   ← Each cell has a string ID
  ├───────┼───────┼───────┤       Nearby cells share prefixes
  │ 9q8yt │ 9q8yu │ 9q8zm │
  └───────┴───────┴───────┘

  Finding nearby drivers:
  1. Compute geohash of rider's location
  2. Search in that cell + 8 surrounding cells
  3. Filter by distance, availability
```

### Option B: QuadTree (Uber's approach)

```
           ┌──────────────────────────┐
           │        World             │
           │                          │
           └────────────┬─────────────┘
                        │
            ┌───────────┼───────────┐
            ▼           ▼           ▼
         ┌──────┐   ┌──────┐   ┌──────┐
         │ NW   │   │ NE   │   │ SE   │  ... (4 children)
         │      │   │      │   │      │
         └──┬───┘   └──────┘   └──────┘
            │
    ┌───────┼───────┐
    ▼       ▼       ▼
 ┌─────┐┌─────┐┌─────┐
 │cell ││cell ││cell │   ← subdivide until < N drivers per cell
 │ 3   ││ 12  ││ 1   │
 │drvrs││drvrs││drvr │
 └─────┘└─────┘└─────┘

  - Dynamic subdivision: dense areas have more cells
  - Rebuild periodically (every few seconds) or use dynamic updates
  - In-memory for speed; partitioned by city/region
```

### Implementation (Redis GEO)

```
# Store driver location
GEOADD drivers:city:san_francisco <lng> <lat> driver_123

# Find nearby drivers within 3 km radius
GEORADIUS drivers:city:san_francisco <rider_lng> <rider_lat> 3 km
  WITHCOORD WITHDIST COUNT 20 ASC

# Result: list of driver_ids sorted by distance
```

---

## 8. Data Flow

### Ride Request & Matching

```
1. Rider opens app → sees nearby drivers (Location Service query)
2. Rider requests ride: POST /rides/request
3. Ride Service creates ride record (status: "matching")
4. Matching Service activated:
   a. Query Geospatial Index for available drivers within radius
   b. Start with 2 km radius, expand to 5 km if insufficient
   c. For each candidate driver:
      - Compute ETA from driver to pickup (ETA Service)
      - Check driver rating, vehicle type match
   d. Rank candidates by ETA (primary), rating (secondary)
   e. Send ride offer to top-ranked driver
5. Driver receives push notification / in-app offer (15s to accept)
   ├── Accept → Ride status = "accepted"
   │   - Rider sees driver info + live ETA
   │   - Driver navigates to pickup
   └── Decline / Timeout → offer sent to next driver
6. If no driver accepts after N attempts → notify rider, retry or cancel
```

### Active Ride Flow

```
1. Driver arrives at pickup → POST /rides/{id}/arrive
2. Driver starts ride → POST /rides/{id}/start
3. During ride:
   - Driver app sends location every 3-5 seconds
   - Location Service updates geospatial index
   - Rider app polls or receives WebSocket updates
   - ETA to destination continuously updated
4. Driver completes ride → POST /rides/{id}/complete
5. Fare calculated:
   - Base fare + (per_minute * time) + (per_mile * distance)
   - Apply surge multiplier if applicable
   - Apply promotions/discounts
6. Payment processed via Payment Service
7. Both rider and driver prompted to rate
```

---

## 9. Database Schema

### PostgreSQL — Rides & Users

```sql
CREATE TABLE riders (
    id              BIGINT PRIMARY KEY,
    name            VARCHAR(100),
    phone           VARCHAR(20) UNIQUE,
    email           VARCHAR(255),
    rating          DECIMAL(3,2) DEFAULT 5.00,
    payment_methods JSON,
    created_at      TIMESTAMP DEFAULT NOW()
);

CREATE TABLE drivers (
    id              BIGINT PRIMARY KEY,
    name            VARCHAR(100),
    phone           VARCHAR(20) UNIQUE,
    license_number  VARCHAR(50),
    rating          DECIMAL(3,2) DEFAULT 5.00,
    status          ENUM('offline','available','on_ride','busy'),
    current_lat     DECIMAL(10,7),
    current_lng     DECIMAL(10,7),
    city_id         INT,
    created_at      TIMESTAMP DEFAULT NOW()
);

CREATE TABLE vehicles (
    id              BIGINT PRIMARY KEY,
    driver_id       BIGINT REFERENCES drivers(id),
    make            VARCHAR(50),
    model           VARCHAR(50),
    year            INT,
    color           VARCHAR(30),
    license_plate   VARCHAR(20),
    vehicle_type    ENUM('UberX','UberXL','UberBlack','UberPool')
);

CREATE TABLE rides (
    id              BIGINT PRIMARY KEY,
    rider_id        BIGINT REFERENCES riders(id),
    driver_id       BIGINT REFERENCES drivers(id),
    vehicle_id      BIGINT REFERENCES vehicles(id),
    status          ENUM('matching','accepted','arriving','in_progress',
                         'completed','cancelled'),
    ride_type       ENUM('UberX','UberXL','UberBlack','UberPool'),
    pickup_lat      DECIMAL(10,7),
    pickup_lng      DECIMAL(10,7),
    pickup_address  TEXT,
    dropoff_lat     DECIMAL(10,7),
    dropoff_lng     DECIMAL(10,7),
    dropoff_address TEXT,
    estimated_fare  DECIMAL(10,2),
    actual_fare     DECIMAL(10,2),
    surge_multiplier DECIMAL(3,2) DEFAULT 1.00,
    distance_miles  DECIMAL(8,2),
    duration_min    DECIMAL(8,2),
    requested_at    TIMESTAMP,
    accepted_at     TIMESTAMP,
    pickup_at       TIMESTAMP,
    dropoff_at      TIMESTAMP,
    cancelled_at    TIMESTAMP,
    cancel_reason   TEXT,
    INDEX idx_rider (rider_id, requested_at),
    INDEX idx_driver (driver_id, requested_at),
    INDEX idx_status (status)
);

CREATE TABLE ratings (
    id              BIGINT PRIMARY KEY,
    ride_id         BIGINT REFERENCES rides(id),
    from_user_id    BIGINT,
    to_user_id      BIGINT,
    rating          TINYINT CHECK (rating BETWEEN 1 AND 5),
    comment         TEXT,
    created_at      TIMESTAMP DEFAULT NOW()
);

CREATE TABLE payments (
    id              BIGINT PRIMARY KEY,
    ride_id         BIGINT REFERENCES rides(id),
    rider_id        BIGINT,
    amount          DECIMAL(10,2),
    currency        VARCHAR(3) DEFAULT 'USD',
    payment_method  VARCHAR(20),
    status          ENUM('pending','charged','refunded','failed'),
    stripe_charge_id VARCHAR(100),
    created_at      TIMESTAMP DEFAULT NOW()
);
```

### Redis — Real-time Location & Geospatial

```
# Driver locations (GEO set per city)
GEOADD drivers:available:city_1 <lng> <lat> driver_123

# Driver metadata (hash)
driver:meta:123 → { status, vehicle_type, rating, heading, speed }
TTL: 60s (auto-expire if no location update)

# Active ride tracking
ride:track:{ride_id} → { driver_lat, driver_lng, eta_min, updated_at }

# Surge pricing per zone
surge:zone:{zone_id} → { multiplier: 1.5, expires_at }
```

### Cassandra — Location History

```sql
CREATE TABLE location_history (
    driver_id    BIGINT,
    timestamp    TIMESTAMP,
    lat          DOUBLE,
    lng          DOUBLE,
    heading      FLOAT,
    speed        FLOAT,
    ride_id      BIGINT,     -- NULL if not on a ride
    PRIMARY KEY (driver_id, timestamp)
) WITH CLUSTERING ORDER BY (timestamp DESC)
  AND default_time_to_live = 2592000;  -- 30 days TTL
```

---

## 10. Surge Pricing

```
┌──────────────────────────────────────────────────────────┐
│                   Surge Pricing System                    │
│                                                          │
│  1. Divide city into hexagonal zones (H3 grid)           │
│                                                          │
│     ┌───┐ ┌───┐ ┌───┐                                   │
│    / 1.0 \ 1.2 \ 1.0 \                                  │
│   │  zone││zone ││zone │                                 │
│    \ A  / \ B  / \ C  /                                  │
│     └─┬─┘ └─┬─┘ └───┘                                   │
│    / 1.5 \ 2.0 \                                         │
│   │  zone││zone │    ← High demand, low supply           │
│    \ D  / \ E  /                                         │
│     └───┘ └───┘                                          │
│                                                          │
│  2. Per zone, compute every 1-2 minutes:                 │
│     demand = ride_requests in zone / time_window         │
│     supply = available_drivers in zone                   │
│     ratio  = demand / supply                             │
│                                                          │
│  3. Surge multiplier = f(ratio)                          │
│     ratio < 1.0  → multiplier = 1.0x (no surge)         │
│     ratio 1.0-2.0 → multiplier = 1.2x-1.5x             │
│     ratio 2.0-3.0 → multiplier = 1.5x-2.5x             │
│     ratio > 3.0   → multiplier = 2.5x-5.0x             │
│                                                          │
│  4. Rider shown surge multiplier before confirming ride  │
└──────────────────────────────────────────────────────────┘
```

---

## 11. ETA Calculation

```
Simple: Haversine distance / average speed
Better: Road network graph + Dijkstra/A* shortest path
Best:   ML model trained on historical trip data

Factors:
  - Road network distance (not straight-line)
  - Current traffic conditions (live data from driver GPS)
  - Time of day, day of week patterns
  - Weather conditions
  - Road closures, construction

Uber uses a combination of:
  1. Graph-based routing (road network)
  2. Real-time traffic overlays (from driver GPS data)
  3. ML correction model (historical accuracy feedback)
```

---

## 12. Scaling Strategies

### Location Service
- **Partition by city/region**: Each city has its own geospatial index
- **In-memory QuadTree** rebuilt every few seconds
- **Redis GEO** for persistence + spatial queries
- Horizontal scale: add servers per city as demand grows

### Ride Matching
- **Per-city matching service** instances
- Lock-free matching: optimistic concurrency (driver can only accept one ride)
- Expand search radius incrementally (2km → 5km → 10km)

### Database
- **Shard rides by city + time**: Hot data (active rides) vs cold (completed)
- **Read replicas** for ride history, analytics
- **CQRS**: Write to primary, read from projections

### Event-Driven Architecture
- Kafka for all events: location updates, ride state changes, payments
- Enables decoupled services, replay, analytics

---

## 13. Bottlenecks & Trade-offs

| Concern | Mitigation |
|---|---|
| **1.25M location updates/second** | Partition by city; batch writes to Cassandra; Redis for real-time |
| **Stale driver locations** | 60s TTL on Redis entries; driver marked unavailable if no update |
| **Matching hotspots (airports, events)** | Separate queue for high-demand zones; pool-based matching |
| **Payment failures** | Async payment processing; retry with exponential backoff; pre-authorization |
| **ETA accuracy** | Continuously retrain ML model; A/B test against graph-based |
| **Surge pricing fairness** | Cap maximum multiplier; show estimate before booking |
| **Multi-region failover** | Active-active per city; ride data is inherently regional |

### Key Trade-offs

1. **Push vs pull for driver offers**: Push (send to one driver) vs broadcast (let drivers compete). Push = more controlled, broadcast = faster matching.
2. **Location update frequency**: 3s = more accurate, more bandwidth; 10s = less load, less accurate. 3-5s is the sweet spot.
3. **Geohash vs QuadTree**: Geohash = simpler, works with Redis; QuadTree = better for dynamic density, needs custom implementation.
4. **Consistency for ride state**: Strong consistency required — double-booking a driver is unacceptable. Use distributed locks or optimistic concurrency.

---

## 14. Monitoring & Observability

### Key Metrics

```
- Ride request to match time (p50, p95, p99)
- Match success rate (% of requests that find a driver)
- Location update ingestion rate and latency
- ETA accuracy (predicted vs actual)
- Surge pricing zone coverage
- Payment success/failure rate
- Driver utilization rate
- Cancel rate (by rider, by driver)
```

### Health Checks

```
- Matching Service: can query geospatial index and return results
- Location Service: ingestion rate within expected range
- Payment Service: Stripe API health
- Redis GEO cluster connectivity
- Kafka consumer lag per topic
```

### Alerting

- Match time p95 > 30 seconds
- Location ingestion drops > 20% from baseline
- Payment failure rate > 3%
- No available drivers in a city (supply crisis)
- ETA error > 50% of predicted time
- Kafka consumer lag > 500K events

---
