# High-Level Design: E-Commerce Checkout & Inventory

## 1. Problem Statement

Design an e-commerce checkout system that handles the complete purchase lifecycle — product browsing, shopping cart management, checkout, inventory reservation, payment processing, and order confirmation. The system must prevent overselling through proper inventory management, support flash sales with massive traffic spikes, and ensure data consistency across distributed services using the saga pattern.

---

## 2. Functional Requirements

- **Product Catalog**: Browse, search, and filter products with pricing, descriptions, images
- **Shopping Cart**: Add/remove/update items; persist cart across sessions; apply coupons
- **Checkout Flow**: Shipping address → shipping method → payment → order confirmation
- **Inventory Management**: Track stock levels; reserve inventory during checkout; prevent overselling
- **Order Processing**: Create order → reserve inventory → process payment → confirm order
- **Order Tracking**: Order status updates, shipment tracking
- **Pricing & Promotions**: Dynamic pricing, coupons, bundle discounts, flash sale pricing
- **Multi-currency & multi-region support**

## 3. Non-Functional Requirements

- **High Availability**: 99.99% uptime — checkout downtime = direct revenue loss
- **Consistency**: Strong consistency for inventory (no overselling); eventual consistency OK for catalog reads
- **Low Latency**: Cart operations < 200ms; checkout < 2s; search < 500ms
- **Scalability**: Handle 10x traffic during flash sales (100K concurrent checkouts)
- **Durability**: Zero order loss — every confirmed order must persist
- **Idempotency**: Retry-safe checkout — no double charges or duplicate orders

---

## 4. Capacity Estimation

### Traffic

```
Daily active users:        50 million
Browsing sessions/day:     200 million
Cart operations/day:       100 million (add, remove, update)
Checkout attempts/day:     20 million
Successful orders/day:     15 million

Cart QPS:     100M / 86,400 ≈ 1,160 req/sec (avg)
Checkout QPS: 20M / 86,400  ≈ 230 req/sec (avg)
Peak (flash sale): 10x → 11,600 cart QPS, 2,300 checkout QPS

Product page views: 500M / 86,400 ≈ 5,800 req/sec
Product search:     200M / 86,400 ≈ 2,300 req/sec
```

### Storage

```
Product catalog:
  - 10 million products
  - Per product: ~5 KB (title, description, pricing, attributes, images URLs)
  - Total: 10M * 5 KB = 50 GB
  - With replicas and indexes: ~200 GB

Shopping carts:
  - 50M active carts (avg 3 items each)
  - Per cart item: ~200 bytes (product_id, qty, price, options)
  - Total: 50M * 3 * 200 bytes = 30 GB
  - Stored in Redis: ~30 GB

Orders:
  - 15M orders/day * ~1 KB per order record = 15 GB/day
  - Order items: 15M * 3 items * 300 bytes = 13.5 GB/day
  - Yearly: ~10 TB (with indexes, events)

Inventory:
  - 10M SKUs * 100 bytes = 1 GB (small, but high write throughput)
  - Inventory events (reservations, releases): 20M/day * 200 bytes = 4 GB/day
```

### Bandwidth

```
Product pages: 5,800 req/s * 10 KB = 58 MB/s (images served via CDN)
Cart ops:      1,160 req/s * 1 KB = 1.16 MB/s
Checkout:      230 req/s * 2 KB = 460 KB/s
```

---

## 5. API Design

### REST APIs

```
# ── Product Catalog ──

GET /api/v1/products?category=electronics&sort=price_asc&page=1&size=20
  Response 200: {
    "products": [
      {
        "product_id": "prod_123",
        "name": "Wireless Headphones",
        "price": 4999,                       // cents
        "currency": "USD",
        "images": ["https://cdn.example.com/img/123_1.jpg"],
        "in_stock": true,
        "rating": 4.5,
        "review_count": 1240
      }, ...
    ],
    "total": 3400,
    "page": 1,
    "total_pages": 170
  }

GET /api/v1/products/{product_id}
  Response 200: {
    "product_id": "prod_123",
    "name": "Wireless Headphones",
    "description": "Noise-cancelling...",
    "price": 4999,
    "compare_at_price": 7999,
    "currency": "USD",
    "variants": [
      {"sku": "sku_123_blk", "color": "black", "stock": 150},
      {"sku": "sku_123_wht", "color": "white", "stock": 42}
    ],
    "images": [...],
    "attributes": {"brand": "SoundMax", "weight": "250g"}
  }

# ── Shopping Cart ──

GET /api/v1/cart
  Headers: Authorization: Bearer <token>
  Response 200: {
    "cart_id": "cart_abc",
    "items": [
      {
        "product_id": "prod_123",
        "sku": "sku_123_blk",
        "name": "Wireless Headphones (Black)",
        "quantity": 2,
        "unit_price": 4999,
        "subtotal": 9998
      }
    ],
    "subtotal": 9998,
    "discount": 0,
    "tax": 800,
    "total": 10798,
    "coupon_applied": null,
    "item_count": 2
  }

POST /api/v1/cart/items
  Body: {
    "product_id": "prod_123",
    "sku": "sku_123_blk",
    "quantity": 2
  }
  Response 201: { "cart_id": "cart_abc", "items": [...] }

PUT /api/v1/cart/items/{sku}
  Body: { "quantity": 3 }
  Response 200: { ... }

DELETE /api/v1/cart/items/{sku}
  Response 204

POST /api/v1/cart/coupon
  Body: { "code": "SAVE20" }
  Response 200: { "discount": 2000, "coupon": {"code": "SAVE20", "type": "percent", "value": 20} }

# ── Checkout ──

POST /api/v1/checkout
  Headers:
    Authorization: Bearer <token>
    Idempotency-Key: checkout_user123_1714830000
  Body: {
    "shipping_address": {
      "name": "John Doe",
      "street": "123 Main St",
      "city": "San Francisco",
      "state": "CA",
      "zip": "94102",
      "country": "US"
    },
    "shipping_method": "standard",
    "payment_method": {
      "type": "card",
      "token": "tok_visa_abc"
    }
  }
  Response 201: {
    "order_id": "ord_789",
    "status": "confirmed",
    "items": [...],
    "subtotal": 9998,
    "shipping": 599,
    "tax": 800,
    "total": 11397,
    "payment_id": "pay_456",
    "estimated_delivery": "2026-05-10",
    "created_at": "2026-05-04T14:30:00Z"
  }

# ── Orders ──

GET /api/v1/orders
  Response 200: { "orders": [...] }

GET /api/v1/orders/{order_id}
  Response 200: {
    "order_id": "ord_789",
    "status": "shipped",
    "items": [...],
    "tracking": {
      "carrier": "FedEx",
      "tracking_number": "FX123456789",
      "url": "https://fedex.com/track/FX123456789"
    },
    "timeline": [
      {"status": "placed", "at": "2026-05-04T14:30:00Z"},
      {"status": "confirmed", "at": "2026-05-04T14:30:05Z"},
      {"status": "shipped", "at": "2026-05-05T09:00:00Z"}
    ]
  }
```

---

## 6. System Architecture

```
  ┌────────────────────────────────────────────────────────────────────────┐
  │                        Client Layer                                    │
  │                                                                        │
  │  ┌────────────────┐   ┌────────────────┐   ┌────────────────┐          │
  │  │   Web App       │   │  Mobile App    │   │  API Clients   │          │
  │  └───────┬─────────┘   └───────┬────────┘   └───────┬────────┘          │
  └──────────┼─────────────────────┼─────────────────────┼─────────────────┘
             └─────────────────────┼─────────────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │         CDN (CloudFront)     │
                    │  Static assets, product      │
                    │  images, cached catalog pages │
                    └──────────────┬──────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │       API Gateway            │
                    │  - Auth, rate limit           │
                    │  - Route to services          │
                    │  - Request throttling         │
                    │    during flash sales         │
                    └──┬────────┬────────┬─────────┘
                       │        │        │
          ┌────────────┘        │        └────────────────┐
          ▼                     ▼                         ▼
  ┌───────────────┐   ┌─────────────────┐   ┌──────────────────────┐
  │ Product       │   │  Cart Service   │   │  Checkout Service    │
  │ Catalog Svc   │   │                 │   │  (Saga Orchestrator) │
  │               │   │  - CRUD cart    │   │                      │
  │  - Product    │   │    items        │   │  - Validate cart     │
  │    CRUD       │   │  - Price calc   │   │  - Orchestrate saga: │
  │  - Search     │   │  - Coupon       │   │    1. Reserve inv.   │
  │  - Categories │   │    validation   │   │    2. Process payment│
  │  - Pricing    │   │  - Stock check  │   │    3. Create order   │
  │               │   │    (soft)       │   │  - Compensations on  │
  └───────┬───────┘   └────────┬────────┘   │    failure           │
          │                    │            └──┬───────┬───────────┘
          │                    │               │       │
          │                    │          ┌────┘       └─────┐
          │                    │          │                  │
          ▼                    ▼          ▼                  ▼
  ┌───────────────┐   ┌───────────────┐  ┌──────────────┐ ┌──────────┐
  │ Elasticsearch │   │    Redis      │  │ Inventory    │ │ Payment  │
  │               │   │              │  │ Service      │ │ Service  │
  │  Product      │   │  - Cart data │  │              │ │          │
  │  search index │   │    (hash)    │  │  - Reserve   │ │ - Auth   │
  │               │   │  - Session   │  │  - Release   │ │ - Capture│
  │               │   │  - Rate limit│  │  - Deduct    │ │ - Refund │
  └───────────────┘   │  - Inventory │  │  - Stock     │ └────┬─────┘
                      │    cache     │  │    levels    │      │
                      └──────────────┘  └──────┬───────┘      │
                                               │              │
                                               │              │
  ┌────────────────────────────────────────────┼──────────────┼────────┐
  │                     Event Bus (Kafka)       │              │        │
  │                                             │              │        │
  │  Topics:                                    │              │        │
  │  - order.created                            │              │        │
  │  - order.confirmed                          │              │        │
  │  - inventory.reserved                       │              │        │
  │  - inventory.released                       │              │        │
  │  - payment.authorized                       │              │        │
  │  - payment.captured                         │              │        │
  │  - checkout.failed                          │              │        │
  └─────────────┬───────────────────────────────┘              │        │
                │                                              │        │
                ▼                                              │        │
  ┌──────────────────────┐                                     │        │
  │  Order Service       │◄────────────────────────────────────┘        │
  │                      │                                              │
  │  - Create order      │          ┌──────────────────────────┐        │
  │  - Update status     │          │  Notification Service    │        │
  │  - Order history     │          │                          │        │
  │  - Returns/refunds   │          │  - Order confirmation    │        │
  │                      │          │    email                 │        │
  └──────────┬───────────┘          │  - Shipping updates      │        │
             │                      │  - SMS/Push              │        │
             │                      └──────────────────────────┘        │
             │                                                          │
  ┌──────────▼─────────────────────────────────────────────────────────┐│
  │                     Data Layer                                      ││
  │                                                                     ││
  │  ┌──────────────────────┐   ┌──────────────────────────────────┐   ││
  │  │  PostgreSQL           │   │  Redis Cluster                   │   ││
  │  │                       │   │                                  │   ││
  │  │  - products           │   │  - Shopping carts (Hash)         │   ││
  │  │  - inventory          │   │  - Inventory cache               │   ││
  │  │  - orders             │   │  - Session data                  │   ││
  │  │  - order_items        │   │  - Rate limit counters           │   ││
  │  │  - coupons            │   │  - Idempotency keys              │   ││
  │  │  - users              │   │  - Distributed locks             │   ││
  │  │                       │   │                                  │   ││
  │  └──────────────────────┘   └──────────────────────────────────┘   ││
  └─────────────────────────────────────────────────────────────────────┘│
  └─────────────────────────────────────────────────────────────────────┘
```

---

## 7. Inventory Management

### Pessimistic vs Optimistic Locking

```
PESSIMISTIC LOCKING (SELECT ... FOR UPDATE):
  ────────────────────────────────────────────
  BEGIN;
    SELECT stock FROM inventory WHERE sku = 'sku_123' FOR UPDATE;
    -- Row is locked. No other transaction can read/write this row.
    -- stock = 10
    IF stock >= requested_qty:
      UPDATE inventory SET stock = stock - requested_qty WHERE sku = 'sku_123';
    ELSE:
      ROLLBACK; -- insufficient stock
  COMMIT;
  -- Lock released

  Pros: Guarantees no overselling. Simple mental model.
  Cons: Lock contention under high concurrency (flash sales).
        Blocks other requests for same SKU.
        Can cause deadlocks if multiple SKUs locked in different order.

  Use when: Low-to-moderate concurrency per SKU. Critical inventory accuracy.

OPTIMISTIC LOCKING (version check / CAS):
  ────────────────────────────────────────────
  -- Read current state
  SELECT stock, version FROM inventory WHERE sku = 'sku_123';
  -- stock = 10, version = 42

  -- Try to update with version check (Compare-And-Swap)
  UPDATE inventory
  SET stock = stock - 2, version = version + 1
  WHERE sku = 'sku_123' AND version = 42 AND stock >= 2;

  IF rows_affected == 0:
    -- Version changed (someone else updated) or insufficient stock
    RETRY with fresh read (up to 3 times)

  Pros: No locks held. Higher throughput under moderate contention.
  Cons: Retries under high contention (flash sales = many retries).
        More complex error handling.

  Use when: Moderate concurrency. Most updates succeed without conflict.

REDIS-BASED ATOMIC DECREMENT (recommended for flash sales):
  ────────────────────────────────────────────
  -- Pre-load stock into Redis: SET inv:sku_123 100
  -- On checkout:
  remaining = DECRBY inv:sku_123 <qty>
  IF remaining >= 0:
    -- Reservation successful. Proceed to payment.
    -- Async: write to PostgreSQL (source of truth)
  ELSE:
    -- Oversold in Redis. Roll back.
    INCRBY inv:sku_123 <qty>
    -- Return "out of stock"

  Pros: Single-digit microsecond latency. No locks. No contention.
        Handles 100K+ concurrent requests per SKU.
  Cons: Redis is not durable (crash → data loss).
        Must reconcile with PostgreSQL (source of truth).
        Redis→PostgreSQL sync adds complexity.

  Use when: Flash sales, high-concurrency hot items.

Summary:
  ┌────────────────────┬──────────────┬──────────────┬──────────────────┐
  │ Approach           │ Throughput   │ Correctness  │ Best For         │
  ├────────────────────┼──────────────┼──────────────┼──────────────────┤
  │ Pessimistic lock   │ Low-Medium   │ Strong       │ Low concurrency  │
  │ Optimistic lock    │ Medium-High  │ Strong       │ Moderate conc.   │
  │ Redis atomic decr  │ Very High    │ Eventually   │ Flash sales      │
  └────────────────────┴──────────────┴──────────────┴──────────────────┘
```

### Inventory States

```
  Available ──(reserve)──► Reserved ──(deduct)──► Sold
      ▲                        │
      │                        │ (release: payment failed,
      │                        │  cart abandoned, timeout)
      └────────(release)───────┘

  reserve(sku, qty):
    - Decrement available stock
    - Create reservation record with 10-min TTL
    - If payment completes: deduct (reservation → sold)
    - If payment fails or timeout: release (reservation → available)

  Reservation timeout job:
    - Every minute, scan for reservations older than 10 min
    - Release expired reservations back to available stock
    - Prevents inventory being held by abandoned carts
```

---

## 8. Cart Service: Session-Based vs User-Based

```
SESSION-BASED CART (anonymous users):
  ─────────────────────────────────────
  - Cart stored in Redis, keyed by session_id
  - Key: cart:session:{session_id} (Redis Hash)
  - TTL: 7 days (cart expires after inactivity)
  - No login required
  - Lost on cookie clear / device change

  HSET cart:session:sess_abc "sku_123_blk" '{"qty":2,"price":4999}'
  HSET cart:session:sess_abc "sku_456_red" '{"qty":1,"price":2999}'
  HGETALL cart:session:sess_abc
  EXPIRE cart:session:sess_abc 604800  // 7 days

USER-BASED CART (logged-in users):
  ──────────────────────────────────
  - Cart stored in Redis, keyed by user_id
  - Key: cart:user:{user_id} (Redis Hash)
  - No TTL (persists until checkout or manual clear)
  - Synced across devices
  - Backed up to PostgreSQL periodically

  HSET cart:user:u_123 "sku_123_blk" '{"qty":2,"price":4999}'

CART MERGE (on login):
  ──────────────────────
  When anonymous user logs in:
  1. Read session cart: HGETALL cart:session:{session_id}
  2. Read user cart: HGETALL cart:user:{user_id}
  3. Merge: for each item in session cart:
     - If item exists in user cart: keep max(qty_session, qty_user)
     - If item not in user cart: add it
  4. Write merged cart to cart:user:{user_id}
  5. Delete session cart: DEL cart:session:{session_id}

  Conflict resolution: session cart items take priority (more recent intent)
```

---

## 9. Order Processing Pipeline (Saga)

```
Saga Orchestrator Pattern (Checkout Service coordinates):

  ┌────────────────────────────────────────────────────────────────────┐
  │                    CHECKOUT SAGA (Happy Path)                      │
  │                                                                    │
  │  Step 1: VALIDATE CART                                             │
  │    - Cart not empty                                                │
  │    - All items still exist in catalog                              │
  │    - Prices haven't changed (re-validate pricing)                  │
  │    - Shipping address valid                                        │
  │                                                                    │
  │  Step 2: RESERVE INVENTORY                                         │
  │    Checkout Service → Inventory Service: reserve(items)            │
  │    Inventory Service:                                              │
  │      - For each item: atomic decrement stock                       │
  │      - Create reservation records (TTL: 10 min)                    │
  │      - Publish: inventory.reserved                                 │
  │    ✓ All reserved → proceed to Step 3                              │
  │    ✗ Any item out of stock → COMPENSATE (release reserved items)   │
  │                                                                    │
  │  Step 3: PROCESS PAYMENT                                           │
  │    Checkout Service → Payment Service: authorize_and_capture()     │
  │    Payment Service:                                                │
  │      - Check idempotency key                                       │
  │      - Authorize with payment gateway                              │
  │      - Capture payment                                             │
  │      - Publish: payment.captured                                   │
  │    ✓ Payment succeeded → proceed to Step 4                         │
  │    ✗ Payment failed → COMPENSATE (release inventory)               │
  │                                                                    │
  │  Step 4: CREATE ORDER                                              │
  │    Checkout Service → Order Service: create_order()                │
  │    Order Service:                                                  │
  │      - Insert order + order_items in PostgreSQL                    │
  │      - Status: CONFIRMED                                           │
  │      - Publish: order.confirmed                                    │
  │    ✓ Order created → proceed to Step 5                             │
  │    ✗ Order creation failed → COMPENSATE (refund payment,           │
  │      release inventory)                                            │
  │                                                                    │
  │  Step 5: FINALIZE                                                  │
  │    - Clear shopping cart                                           │
  │    - Deduct inventory (reservation → sold)                         │
  │    - Send confirmation email                                       │
  │    - Publish: checkout.completed                                   │
  │                                                                    │
  │  Result: Return order confirmation to client                       │
  └────────────────────────────────────────────────────────────────────┘

  ┌────────────────────────────────────────────────────────────────────┐
  │                COMPENSATION (Failure Scenarios)                     │
  │                                                                    │
  │  Failure at Step 2 (inventory):                                    │
  │    → Release any partially reserved items                          │
  │    → Return error: "Item X is out of stock"                        │
  │                                                                    │
  │  Failure at Step 3 (payment):                                      │
  │    → Compensate Step 2: release all reserved inventory             │
  │    → Return error: "Payment failed"                                │
  │                                                                    │
  │  Failure at Step 4 (order creation):                               │
  │    → Compensate Step 3: refund payment                             │
  │    → Compensate Step 2: release inventory                          │
  │    → Return error: "Order processing failed, you have not been     │
  │      charged"                                                      │
  │                                                                    │
  │  Compensation order: REVERSE of execution order                    │
  │    Step 4 fail → undo 3 → undo 2                                   │
  │    Step 3 fail → undo 2                                            │
  │    Step 2 fail → (nothing to undo)                                 │
  └────────────────────────────────────────────────────────────────────┘

Saga State Machine:

  INITIATED → CART_VALIDATED → INVENTORY_RESERVED → PAYMENT_CAPTURED
      │              │                  │                   │
      │              │                  │                   ▼
      │              │                  │            ORDER_CONFIRMED
      │              │                  │                   │
      │              │                  │                   ▼
      │              │                  │              COMPLETED ✓
      │              │                  │
      ▼              ▼                  ▼
  VALIDATION    INVENTORY          PAYMENT
  _FAILED       _FAILED            _FAILED
      │              │                   │
      ▼              ▼                   ▼
  CANCELLED    COMPENSATING →    COMPENSATING →
               INV_RELEASED      INV_RELEASED
                    │                   │
                    ▼                   ▼
               CANCELLED           CANCELLED

Saga state persisted in PostgreSQL:
  - Allows recovery after service crash
  - Saga coordinator resumes from last successful step
  - Idempotent steps ensure safe retry
```

---

## 10. Data Flow

### Cart to Checkout Flow

```
1. User browses → adds items to cart (Cart Service + Redis)
2. User clicks "Checkout"
3. Client sends POST /api/v1/checkout with shipping + payment info
4. API Gateway: auth, rate limit, forward to Checkout Service
5. Checkout Service:
   a. Read cart from Redis
   b. Validate cart (items exist, prices current, stock available)
   c. Calculate totals: subtotal + tax + shipping - discount
   d. Create saga record in PostgreSQL (status: INITIATED)
   e. Execute saga steps 1-5 (see Section 9)
   f. On success: return order confirmation
   g. On failure: execute compensations, return error
6. Post-checkout:
   - Email service sends order confirmation
   - Warehouse service receives order for fulfillment
   - Analytics service tracks conversion
```

### Flash Sale Flow

```
Flash sale: 1000 units, 100K concurrent users

1. Pre-sale preparation:
   - Load inventory into Redis: SET inv:sku_flash 1000
   - Pre-warm CDN with product page
   - Enable queue system at API Gateway (virtual waiting room)

2. Sale starts:
   - API Gateway: rate limit + virtual queue (let through 1K/sec)
   - Cart Service: add to cart (lightweight, no stock check)
   - Checkout Service:
     a. Redis DECRBY inv:sku_flash <qty> (atomic, microseconds)
     b. If remaining >= 0: proceed with saga
     c. If remaining < 0: INCRBY to restore, return "sold out"
   - First 1000 successful decrements win

3. Post-sale:
   - Reconcile Redis count with PostgreSQL
   - Process reservations that expire (abandoned checkouts)
   - Released inventory goes back for purchase

Timeline:
  - 1000 units sold in ~5 seconds
  - 99K users see "sold out" within 10 seconds
  - No overselling due to atomic Redis operations
```

---

## 11. Database Schema

### PostgreSQL

```sql
CREATE TABLE products (
    product_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(500) NOT NULL,
    description     TEXT,
    category_id     BIGINT REFERENCES categories(category_id),
    brand           VARCHAR(200),
    base_price      BIGINT NOT NULL,           -- cents
    currency        CHAR(3) DEFAULT 'USD',
    status          VARCHAR(20) DEFAULT 'active', -- active, draft, archived
    attributes      JSONB,                     -- {"color": "black", "size": "M"}
    created_at      TIMESTAMP DEFAULT NOW(),
    updated_at      TIMESTAMP DEFAULT NOW(),
    INDEX idx_products_category (category_id),
    INDEX idx_products_status (status)
);

CREATE TABLE product_variants (
    sku             VARCHAR(50) PRIMARY KEY,
    product_id      UUID NOT NULL REFERENCES products(product_id),
    variant_name    VARCHAR(200),              -- "Black, Size M"
    price           BIGINT NOT NULL,           -- may differ from base_price
    attributes      JSONB,                     -- {"color": "black", "size": "M"}
    image_url       VARCHAR(500),
    status          VARCHAR(20) DEFAULT 'active',
    INDEX idx_variants_product (product_id)
);

CREATE TABLE inventory (
    sku             VARCHAR(50) PRIMARY KEY REFERENCES product_variants(sku),
    warehouse_id    VARCHAR(50) NOT NULL,
    total_stock     INT NOT NULL DEFAULT 0,
    available_stock INT NOT NULL DEFAULT 0,    -- total - reserved
    reserved_stock  INT NOT NULL DEFAULT 0,
    version         INT NOT NULL DEFAULT 0,    -- for optimistic locking
    updated_at      TIMESTAMP DEFAULT NOW(),
    CHECK (available_stock >= 0),
    CHECK (reserved_stock >= 0),
    CHECK (total_stock = available_stock + reserved_stock),
    INDEX idx_inventory_warehouse (warehouse_id)
);

CREATE TABLE inventory_reservations (
    reservation_id  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sku             VARCHAR(50) NOT NULL,
    order_id        UUID,
    quantity        INT NOT NULL,
    status          VARCHAR(20) NOT NULL,      -- reserved, deducted, released
    expires_at      TIMESTAMP NOT NULL,        -- 10 min from creation
    created_at      TIMESTAMP DEFAULT NOW(),
    INDEX idx_reservations_sku (sku),
    INDEX idx_reservations_expires (expires_at, status)
);

CREATE TABLE orders (
    order_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         BIGINT NOT NULL,
    status          VARCHAR(30) NOT NULL,      -- placed, confirmed, processing,
                                               -- shipped, delivered, cancelled, refunded
    subtotal        BIGINT NOT NULL,
    shipping_cost   BIGINT NOT NULL DEFAULT 0,
    tax             BIGINT NOT NULL DEFAULT 0,
    discount        BIGINT NOT NULL DEFAULT 0,
    total           BIGINT NOT NULL,
    currency        CHAR(3) DEFAULT 'USD',
    shipping_address JSONB NOT NULL,
    shipping_method VARCHAR(50),
    payment_id      UUID,
    coupon_code     VARCHAR(50),
    idempotency_key VARCHAR(255) UNIQUE,
    created_at      TIMESTAMP DEFAULT NOW(),
    updated_at      TIMESTAMP DEFAULT NOW(),
    INDEX idx_orders_user (user_id, created_at DESC),
    INDEX idx_orders_status (status, created_at)
);

CREATE TABLE order_items (
    order_item_id   BIGSERIAL PRIMARY KEY,
    order_id        UUID NOT NULL REFERENCES orders(order_id),
    sku             VARCHAR(50) NOT NULL,
    product_name    VARCHAR(500) NOT NULL,     -- snapshot at time of order
    quantity        INT NOT NULL,
    unit_price      BIGINT NOT NULL,           -- snapshot at time of order
    subtotal        BIGINT NOT NULL,
    INDEX idx_order_items_order (order_id)
);

CREATE TABLE coupons (
    coupon_id       BIGSERIAL PRIMARY KEY,
    code            VARCHAR(50) UNIQUE NOT NULL,
    type            VARCHAR(20) NOT NULL,      -- percent, fixed_amount, free_shipping
    value           BIGINT NOT NULL,           -- percent (20 = 20%) or amount in cents
    min_order       BIGINT DEFAULT 0,          -- minimum order amount
    max_discount    BIGINT,                    -- cap for percent discounts
    usage_limit     INT,                       -- total uses allowed
    used_count      INT DEFAULT 0,
    per_user_limit  INT DEFAULT 1,
    valid_from      TIMESTAMP NOT NULL,
    valid_until     TIMESTAMP NOT NULL,
    status          VARCHAR(20) DEFAULT 'active',
    INDEX idx_coupons_code (code)
);

CREATE TABLE checkout_saga (
    saga_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         BIGINT NOT NULL,
    cart_snapshot    JSONB NOT NULL,            -- cart state at checkout time
    current_step    VARCHAR(50) NOT NULL,
    status          VARCHAR(30) NOT NULL,      -- initiated, cart_validated,
                                               -- inventory_reserved, payment_captured,
                                               -- order_confirmed, completed,
                                               -- compensating, cancelled
    order_id        UUID,
    payment_id      UUID,
    reservation_ids JSONB,                     -- list of inventory reservation IDs
    failure_reason  TEXT,
    idempotency_key VARCHAR(255) UNIQUE,
    created_at      TIMESTAMP DEFAULT NOW(),
    updated_at      TIMESTAMP DEFAULT NOW(),
    INDEX idx_saga_user (user_id),
    INDEX idx_saga_status (status)
);

CREATE TABLE categories (
    category_id     BIGSERIAL PRIMARY KEY,
    name            VARCHAR(200) NOT NULL,
    parent_id       BIGINT REFERENCES categories(category_id),
    slug            VARCHAR(200) UNIQUE NOT NULL,
    sort_order      INT DEFAULT 0,
    INDEX idx_categories_parent (parent_id)
);
```

---

## 12. Scaling Strategies

### Product Catalog
- Read-heavy: 1 primary + multiple read replicas
- Elasticsearch for product search (synced via CDC / Debezium)
- CDN caching for product pages (TTL: 5 min)
- Redis cache for hot products (TTL: 1 min)

### Cart Service
- Redis Cluster: shard by user_id
- Stateless service, horizontally scalable
- Cart data small (~1 KB per user), fits in Redis memory

### Inventory Service
- Hot items: Redis atomic decrement (pre-loaded stock)
- Cold items: PostgreSQL with optimistic locking
- Separate inventory per warehouse; aggregate at checkout
- Reservation expiry: background job every minute

### Checkout Service (Saga)
- Stateless orchestrator, state in PostgreSQL
- Idempotent steps: safe to retry on failure
- Circuit breaker on Payment Service calls
- Queue-based throttling during flash sales

### Database
- Orders: partitioned by month (efficient archival)
- Products: read replicas, materialized views for catalog pages
- Connection pooling: PgBouncer
- Archival: orders > 2 years → cold storage (S3 + Athena)

---

## 13. Bottlenecks & Trade-offs

| Concern | Mitigation |
|---|---|
| **Overselling during flash sales** | Redis atomic decrement; reconcile with PostgreSQL |
| **Cart abandonment holding inventory** | 10-min reservation TTL; background expiry job |
| **Saga failure mid-checkout** | Compensating transactions; idempotent steps; saga state persisted |
| **Payment gateway timeout** | Retry with idempotency key; circuit breaker; fallback gateway |
| **Price change during checkout** | Re-validate prices at checkout time; snapshot prices in order |
| **Hot product inventory contention** | Redis for hot SKUs; PostgreSQL optimistic lock for cold SKUs |
| **Cart merge conflicts on login** | Session cart takes priority; max(qty) strategy |

### Key Trade-offs

1. **Pessimistic vs optimistic vs Redis locking**: Pessimistic = safe but slow. Optimistic = faster but retries. Redis = fastest but eventually consistent. Use Redis for flash sales, optimistic for normal flow
2. **Saga orchestration vs choreography**: Orchestration = centralized coordinator, easier to reason about and debug. Choreography = each service reacts to events, more decoupled but harder to trace. We use orchestration for checkout (critical path)
3. **Cart in Redis vs DB**: Redis = fast but volatile. DB = durable but slower. Hybrid: Redis primary, periodic backup to PostgreSQL for logged-in users
4. **Price snapshot vs live lookup**: Snapshotting price at cart-add time means price could change before checkout. Re-validating at checkout prevents surprise charges but can cause friction

---

## 14. Monitoring & Observability

### Key Metrics

```
- Checkout conversion rate (cart → order) — target: > 60%
- Cart abandonment rate and stage (address, payment, confirmation)
- Checkout latency: p50, p95, p99 — target: p99 < 3s
- Saga step durations and failure rates per step
- Inventory reservation hit rate (successful reservations / attempts)
- Oversell count — target: 0
- Flash sale: sold-out time, queue wait time, drop-off rate
- Payment success rate per payment method
- Order processing pipeline throughput
```

### Alerting

- Checkout success rate drops below 80%
- Inventory available_stock < 0 for any SKU (oversell)
- Saga stuck in COMPENSATING > 5 minutes
- Payment failure rate > 10%
- Redis memory > 80%
- Reservation expiry job not running > 2 minutes
- Cart service latency p99 > 500ms
- Kafka consumer lag > 50K on order-events topic

---
