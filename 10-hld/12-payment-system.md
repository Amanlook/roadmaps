# High-Level Design: Payment System

## 1. Problem Statement

Design a payment processing system that handles the full payment lifecycle — authorization, capture, settlement, and refunds. The system must support multiple payment methods (credit card, debit card, UPI, wallet), ensure no double-charging through idempotency, maintain PCI DSS compliance, and provide a reliable reconciliation pipeline.

---

## 2. Functional Requirements

- Process payments: authorize → capture → settle
- Support multiple payment methods: credit card, debit card, UPI, digital wallet
- Idempotency: prevent double-charging on retries
- Refund processing (full and partial refunds)
- Ledger system with double-entry bookkeeping
- Reconciliation: match internal records with payment gateway/bank records
- Payment status tracking and webhooks for merchants
- Multi-currency support
- Distributed transactions across services (order, payment, inventory) via saga pattern

## 3. Non-Functional Requirements

- **High Availability**: 99.99% uptime — payment failures directly lose revenue
- **Consistency**: Strong consistency for financial data — no lost or phantom transactions
- **Exactly-once Semantics**: Idempotency keys ensure no duplicate charges
- **Low Latency**: Payment authorization < 2 seconds (p99)
- **Security**: PCI DSS Level 1 compliance; never store raw card numbers
- **Auditability**: Complete audit trail for every transaction; immutable event log
- **Durability**: Zero data loss — every financial event must be persisted

---

## 4. Capacity Estimation

### Traffic

```
Daily transactions:    10 million payments/day
Peak (flash sale):     50 million payments/day

Average QPS: 10M / 86,400 ≈ 116 payments/sec
Peak QPS:    50M / 86,400 ≈ 580 payments/sec
Burst:       ~2,000 payments/sec (checkout surge)

Each payment involves:
  - 1 authorize call (to gateway)
  - 1 capture call (to gateway)
  - 2-4 internal DB writes (ledger, transaction, events)
  Total internal QPS: ~500-2,000 DB writes/sec (normal), ~10,000 (peak)
```

### Storage

```
Transaction record:
  - payment_id (8B) + order_id (8B) + user_id (8B)
  - amount (8B) + currency (3B) + status (2B)
  - payment_method (2B) + gateway (2B) + gateway_ref (50B)
  - timestamps (32B) + metadata (200B)
  ≈ 320 bytes per transaction

Daily:   10M * 320 bytes = 3.2 GB/day
Yearly:  3.2 GB * 365 = 1.17 TB/year

Ledger entries (2 entries per transaction, double-entry):
  - 20M entries/day * 200 bytes = 4 GB/day
  - Yearly: 1.46 TB

Event log (Kafka):
  - ~5 events per payment lifecycle * 500 bytes
  - 10M * 5 * 500 bytes = 25 GB/day
  - Retained 30 days: 750 GB

Total storage (yearly): ~3 TB (with indexes and replication)
```

### Bandwidth

```
Incoming: 580 req/s * 2 KB avg payload = 1.16 MB/s
Outgoing: 580 req/s * 1 KB avg response = 580 KB/s
Gateway calls: 580 req/s * 2 calls * 1 KB = 1.16 MB/s
```

---

## 5. API Design

### REST APIs

```
POST /api/v1/payments
  Headers:
    Authorization: Bearer <merchant-api-key>
    Idempotency-Key: ord_12345_pay_attempt_1
  Body: {
    "order_id": "ord_12345",
    "amount": 9999,                    // in smallest currency unit (cents)
    "currency": "USD",
    "payment_method": {
      "type": "card",
      "token": "tok_visa_abc123"       // tokenized card (from client-side SDK)
    },
    "capture": true,                   // false = auth only, true = auth + capture
    "description": "Order #12345",
    "metadata": {
      "customer_email": "user@example.com"
    }
  }
  Response 201: {
    "payment_id": "pay_789xyz",
    "status": "captured",              // or "authorized" if capture=false
    "amount": 9999,
    "currency": "USD",
    "gateway_ref": "ch_stripe_abc",
    "created_at": "2026-05-04T10:00:00Z"
  }

POST /api/v1/payments/{payment_id}/capture
  Headers: Idempotency-Key: pay_789xyz_capture
  Body: {
    "amount": 9999                     // can partial capture
  }
  Response 200: {
    "payment_id": "pay_789xyz",
    "status": "captured",
    "captured_amount": 9999
  }

POST /api/v1/payments/{payment_id}/refund
  Headers: Idempotency-Key: pay_789xyz_refund_1
  Body: {
    "amount": 5000,                    // partial refund
    "reason": "customer_request"
  }
  Response 201: {
    "refund_id": "ref_456abc",
    "payment_id": "pay_789xyz",
    "amount": 5000,
    "status": "processing",
    "created_at": "2026-05-04T12:00:00Z"
  }

GET /api/v1/payments/{payment_id}
  Response 200: {
    "payment_id": "pay_789xyz",
    "order_id": "ord_12345",
    "amount": 9999,
    "captured_amount": 9999,
    "refunded_amount": 5000,
    "net_amount": 4999,
    "status": "partially_refunded",
    "payment_method": {"type": "card", "last4": "4242", "brand": "visa"},
    "timeline": [
      {"event": "authorized", "at": "2026-05-04T10:00:00Z"},
      {"event": "captured", "at": "2026-05-04T10:00:01Z"},
      {"event": "partially_refunded", "at": "2026-05-04T12:00:05Z"}
    ]
  }

GET /api/v1/payments?order_id=ord_12345
  Response 200: { "payments": [...] }

POST /api/v1/webhooks/configure
  Body: {
    "url": "https://merchant.com/webhooks/payment",
    "events": ["payment.captured", "payment.failed", "refund.completed"]
  }
  Response 201: { "webhook_id": "wh_123", "secret": "whsec_..." }
```

---

## 6. System Architecture

```
  ┌────────────────────────────────────────────────────────────────────────┐
  │                        Client / Merchant                               │
  │                                                                        │
  │  ┌────────────────────┐         ┌────────────────────────────────┐     │
  │  │  Browser / App     │         │  Merchant Backend              │     │
  │  │                    │         │                                │     │
  │  │  Client-side SDK   │         │  POST /api/v1/payments         │     │
  │  │  (Stripe.js-like)  │         │  with Idempotency-Key          │     │
  │  │                    │         │                                │     │
  │  │  Collects card     │         │  Never sees raw card number    │     │
  │  │  → sends directly  │         │  (PCI DSS compliance)          │     │
  │  │  to tokenization   │         │                                │     │
  │  │  service           │         │                                │     │
  │  └────────┬───────────┘         └────────────────┬───────────────┘     │
  │           │                                      │                     │
  └───────────┼──────────────────────────────────────┼─────────────────────┘
              │                                      │
              │  Card token                          │  Payment request
              ▼                                      ▼
  ┌──────────────────┐                    ┌──────────────────────┐
  │  Tokenization    │                    │  API Gateway         │
  │  Service         │                    │  (Rate limit, auth,  │
  │                  │                    │   request routing)    │
  │  Card → Token    │                    └──────────┬───────────┘
  │  (PCI-scoped     │                               │
  │   environment)   │                               ▼
  └──────────────────┘                    ┌──────────────────────┐
                                          │  Payment Service     │
                                          │                      │
                                          │  - Idempotency check │
                                          │  - Validate request  │
                                          │  - Create payment    │
                                          │    record            │
                                          │  - Route to gateway  │
                                          │  - Update status     │
                                          │  - Write ledger      │
                                          └──────────┬───────────┘
                                                     │
                      ┌──────────────────────────────┼───────────────┐
                      │                              │               │
                      ▼                              ▼               ▼
           ┌──────────────────┐          ┌──────────────┐  ┌──────────────┐
           │  Payment Gateway │          │  Ledger      │  │  Event Log   │
           │  Router          │          │  Service     │  │  (Kafka)     │
           │                  │          │              │  │              │
           │  Route by:       │          │  Double-entry│  │  Topics:     │
           │  - payment type  │          │  bookkeeping │  │  - payment   │
           │  - currency      │          │              │  │    .created  │
           │  - region        │          │  Immutable   │  │  - payment   │
           │  - failover      │          │  append-only │  │    .auth'd   │
           │                  │          │  journal     │  │  - payment   │
           └────┬────────┬────┘          └──────┬───────┘  │    .captured │
                │        │                      │          │  - refund    │
                ▼        ▼                      │          │    .created  │
        ┌──────────┐ ┌──────────┐               │          └──────┬───────┘
        │  Stripe  │ │  Adyen   │               │                 │
        │  (Primary│ │(Fallback)│               │                 ▼
        │   Cards) │ │          │               │       ┌──────────────────┐
        └────┬─────┘ └────┬─────┘               │       │  Webhook Service │
             │            │                     │       │                  │
             ▼            ▼                     │       │  Notify merchant │
        ┌──────────────────────┐                │       │  of payment      │
        │  Acquiring Bank /    │                │       │  status changes  │
        │  Card Network        │                │       └──────────────────┘
        │  (Visa, Mastercard)  │                │
        └──────────────────────┘                │
                                                │
                      ┌─────────────────────────┘
                      ▼
  ┌──────────────────────────────────────────────────────────────────────┐
  │                        Data Layer                                    │
  │                                                                      │
  │  ┌──────────────────────┐   ┌──────────────────────────────────────┐ │
  │  │  PostgreSQL          │   │  Redis                               │ │
  │  │  (Primary + Replicas)│   │                                      │ │
  │  │                      │   │  - Idempotency keys (24h TTL)        │ │
  │  │  - payments          │   │  - Payment status cache              │ │
  │  │  - refunds           │   │  - Rate limit counters               │ │
  │  │  - ledger_entries    │   │  - Distributed locks (auth→capture)  │ │
  │  │  - reconciliation    │   │                                      │ │
  │  │                      │   └──────────────────────────────────────┘ │
  │  │  Strong consistency  │                                           │
  │  │  (SERIALIZABLE iso.) │   ┌──────────────────────────────────────┐ │
  │  │                      │   │  Kafka                               │ │
  │  └──────────────────────┘   │                                      │ │
  │                             │  - payment-events (immutable log)    │ │
  │                             │  - reconciliation-events             │ │
  │                             │  - Retention: 30 days                │ │
  │                             └──────────────────────────────────────┘ │
  └──────────────────────────────────────────────────────────────────────┘
```

---

## 7. Payment Processing Flow

### Authorization → Capture → Settlement

```
Phase 1: AUTHORIZATION
  1. Payment Service receives payment request
  2. Validate: amount > 0, currency valid, token valid
  3. Check idempotency key in Redis
  4. Create payment record in PostgreSQL (status: PENDING)
  5. Send auth request to Payment Gateway (Stripe/Adyen)
  6. Gateway contacts card network → issuing bank
  7. Issuing bank: checks funds, fraud, places hold
  8. Gateway returns auth_code
  9. Update payment record (status: AUTHORIZED)
  10. Write ledger entry: DEBIT customer_receivable, CREDIT auth_hold

Phase 2: CAPTURE
  1. Merchant calls POST /payments/{id}/capture (or auto-capture)
  2. Send capture request to gateway with auth_code
  3. Gateway confirms capture with card network
  4. Update payment (status: CAPTURED)
  5. Write ledger: DEBIT auth_hold, CREDIT merchant_payable

Phase 3: SETTLEMENT (Batch, end of day)
  1. Gateway batches all captured transactions
  2. Sends to acquiring bank for settlement
  3. Acquiring bank transfers funds to merchant bank account
  4. Webhook received: settlement_completed
  5. Update payment (status: SETTLED)
  6. Write ledger: DEBIT merchant_payable, CREDIT merchant_settled

Timeline:
  Authorization: ~1-2 seconds (real-time)
  Capture:       ~1-2 seconds (real-time)
  Settlement:    1-3 business days (batch)
```

---

## 8. Idempotency

```
Problem: Network timeout after payment authorized. Client retries.
         Without idempotency → double charge!

Solution: Idempotency Keys

  ┌─────────────────────────────────────────────────────────────┐
  │  Client sends: Idempotency-Key: ord_12345_pay_attempt_1    │
  └───────────────────────────┬─────────────────────────────────┘
                              │
                              ▼
  ┌─────────────────────────────────────────────────────────────┐
  │  Payment Service:                                           │
  │                                                             │
  │  1. Check Redis: GET idempotency:{key}                      │
  │     ├── Key exists with result → return cached result       │
  │     │   (no duplicate charge)                                │
  │     └── Key not found → proceed                              │
  │                                                             │
  │  2. SET idempotency:{key} = "processing" NX EX 86400       │
  │     (NX = only if not exists; atomic; 24h TTL)              │
  │     ├── SET succeeded → we own this key, process payment    │
  │     └── SET failed → another request is processing          │
  │         → wait and return that result                        │
  │                                                             │
  │  3. Process payment (authorize with gateway)                │
  │                                                             │
  │  4. Store result: SET idempotency:{key} = {result} EX 86400│
  │                                                             │
  │  5. Return result to client                                 │
  └─────────────────────────────────────────────────────────────┘

Key design:
  - Idempotency key = merchant-generated (e.g., order_id + attempt)
  - TTL = 24 hours (retry window)
  - Stored in Redis for fast lookup
  - Also persisted in PostgreSQL for audit
```

---

## 9. Saga Pattern (Distributed Transactions)

```
E-commerce checkout involves 3 services:
  1. Order Service:   Create order, update status
  2. Payment Service: Charge customer
  3. Inventory Service: Reserve/deduct stock

Saga orchestration (choreography-based):

  Happy path:
    Order Service       Payment Service      Inventory Service
         │                    │                     │
    1. Create order ─────────►│                     │
    (status: PENDING)         │                     │
         │              2. Authorize ──────────────►│
         │                 payment                  │
         │                    │              3. Reserve stock
         │                    │                     │
         │              4. Capture ◄───── Success ──┤
         │                 payment                  │
         │                    │                     │
    5. Confirm order ◄── Success ──┤                │
    (status: CONFIRMED)       │                     │

  Compensating transactions (failure at step 3):
    Order Service       Payment Service      Inventory Service
         │                    │                     │
    1. Create order ─────────►│                     │
         │              2. Authorize ──────────────►│
         │                    │              3. Reserve stock
         │                    │                  FAILED!
         │                    │                     │
         │              4. VOID auth  ◄──── Fail ───┤
         │                 (compensate)             │
         │                    │                     │
    5. Cancel order ◄── Voided ──┤                  │
    (status: CANCELLED)       │                     │

Implementation:
  - Each step publishes event to Kafka
  - Next service consumes event, processes, publishes result
  - On failure: publish compensating events in reverse order
  - Saga state machine tracked in PostgreSQL
```

---

## 10. Ledger System (Double-Entry Bookkeeping)

```
Every financial event creates TWO ledger entries:
  DEBIT one account + CREDIT another account
  Sum of all debits MUST equal sum of all credits (invariant)

Accounts:
  - customer_receivable    (money owed by customer)
  - auth_hold              (authorized but not captured)
  - merchant_payable       (captured, awaiting settlement)
  - merchant_settled       (settled to merchant bank)
  - refund_payable         (refund in progress)
  - platform_fee           (our commission)

Example: $99.99 payment, $2.99 platform fee

  Authorization:
    DEBIT  customer_receivable   $99.99
    CREDIT auth_hold             $99.99

  Capture:
    DEBIT  auth_hold             $99.99
    CREDIT merchant_payable      $97.00
    CREDIT platform_fee          $2.99

  Settlement:
    DEBIT  merchant_payable      $97.00
    CREDIT merchant_settled      $97.00

  Refund ($50.00):
    DEBIT  merchant_settled      $50.00
    CREDIT refund_payable        $50.00

    (When refund completes):
    DEBIT  refund_payable        $50.00
    CREDIT customer_receivable   $50.00

Invariant check (run daily):
  SELECT SUM(CASE WHEN type='DEBIT' THEN amount ELSE -amount END)
  FROM ledger_entries;
  -- Must equal 0. If not → discrepancy alert!
```

---

## 11. Data Flow

### Payment Flow

```
1. Client-side SDK collects card → sends to Tokenization Service → gets token
2. Merchant backend sends POST /api/v1/payments with token + idempotency key
3. API Gateway: authenticate, rate limit, route to Payment Service
4. Payment Service:
   a. Check idempotency key in Redis → if exists, return cached result
   b. Validate request (amount, currency, token)
   c. BEGIN transaction in PostgreSQL:
      - Insert payment record (status: PENDING)
      - Insert idempotency record
      COMMIT
   d. Call Payment Gateway Router → Stripe (primary)
   e. Stripe authorizes with card network → returns auth_code
   f. BEGIN transaction:
      - Update payment (status: AUTHORIZED, gateway_ref)
      - Insert ledger entries (debit/credit)
      COMMIT
   g. If capture=true → send capture request to Stripe
   h. Update payment (status: CAPTURED) + ledger entries
   i. Publish event to Kafka: payment.captured
   j. Cache result in Redis under idempotency key
   k. Return response to merchant
5. Webhook Service consumes Kafka → POST to merchant webhook URL
```

### Refund Flow

```
1. Merchant calls POST /payments/{id}/refund { amount: 5000 }
2. Payment Service:
   a. Validate: payment exists, status=CAPTURED/SETTLED, refund <= remaining
   b. Create refund record (status: PROCESSING)
   c. Call Payment Gateway: refund request
   d. Gateway initiates refund with card network
   e. Update refund (status: COMPLETED) + ledger entries
   f. Update payment (refunded_amount += 5000)
   g. Publish event: refund.completed
3. Settlement: refund amount deducted from next settlement batch
```

---

## 12. Database Schema

### PostgreSQL

```sql
CREATE TABLE payments (
    payment_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id     BIGINT NOT NULL,
    order_id        VARCHAR(100) NOT NULL,
    amount          BIGINT NOT NULL,           -- in smallest unit (cents)
    currency        CHAR(3) NOT NULL,          -- ISO 4217 (USD, EUR)
    status          VARCHAR(20) NOT NULL,      -- PENDING, AUTHORIZED, CAPTURED,
                                               -- SETTLED, FAILED, CANCELLED
    payment_method  VARCHAR(20) NOT NULL,      -- card, upi, wallet
    card_brand      VARCHAR(20),               -- visa, mastercard
    card_last4      CHAR(4),
    gateway         VARCHAR(50),               -- stripe, adyen
    gateway_ref     VARCHAR(100),              -- gateway transaction ID
    auth_code       VARCHAR(50),
    captured_amount BIGINT DEFAULT 0,
    refunded_amount BIGINT DEFAULT 0,
    failure_reason  TEXT,
    metadata        JSONB,
    idempotency_key VARCHAR(255) UNIQUE,
    created_at      TIMESTAMP DEFAULT NOW(),
    updated_at      TIMESTAMP DEFAULT NOW(),
    INDEX idx_payments_order (order_id),
    INDEX idx_payments_merchant (merchant_id, created_at),
    INDEX idx_payments_status (status, created_at)
);

CREATE TABLE refunds (
    refund_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    payment_id      UUID NOT NULL REFERENCES payments(payment_id),
    amount          BIGINT NOT NULL,
    status          VARCHAR(20) NOT NULL,      -- PROCESSING, COMPLETED, FAILED
    reason          VARCHAR(100),
    gateway_ref     VARCHAR(100),
    idempotency_key VARCHAR(255) UNIQUE,
    created_at      TIMESTAMP DEFAULT NOW(),
    updated_at      TIMESTAMP DEFAULT NOW(),
    INDEX idx_refunds_payment (payment_id)
);

CREATE TABLE ledger_entries (
    entry_id        BIGSERIAL PRIMARY KEY,
    payment_id      UUID NOT NULL,
    account         VARCHAR(50) NOT NULL,      -- customer_receivable, merchant_payable, etc.
    type            VARCHAR(6) NOT NULL,        -- DEBIT or CREDIT
    amount          BIGINT NOT NULL,
    currency        CHAR(3) NOT NULL,
    description     TEXT,
    created_at      TIMESTAMP DEFAULT NOW(),
    INDEX idx_ledger_payment (payment_id),
    INDEX idx_ledger_account (account, created_at)
);
-- Ledger is append-only. Never UPDATE or DELETE rows.

CREATE TABLE idempotency_keys (
    idempotency_key VARCHAR(255) PRIMARY KEY,
    payment_id      UUID,
    response_code   INT,
    response_body   JSONB,
    created_at      TIMESTAMP DEFAULT NOW(),
    expires_at      TIMESTAMP NOT NULL         -- 24h from creation
);

CREATE TABLE saga_state (
    saga_id         UUID PRIMARY KEY,
    order_id        VARCHAR(100) NOT NULL,
    payment_id      UUID,
    current_step    VARCHAR(50) NOT NULL,       -- ORDER_CREATED, PAYMENT_AUTHORIZED, etc.
    status          VARCHAR(20) NOT NULL,       -- IN_PROGRESS, COMPLETED, COMPENSATING, FAILED
    steps_completed JSONB,                      -- ["order_created", "payment_authorized"]
    created_at      TIMESTAMP DEFAULT NOW(),
    updated_at      TIMESTAMP DEFAULT NOW(),
    INDEX idx_saga_order (order_id)
);

CREATE TABLE reconciliation (
    recon_id        BIGSERIAL PRIMARY KEY,
    payment_id      UUID NOT NULL,
    internal_amount BIGINT NOT NULL,
    gateway_amount  BIGINT,
    internal_status VARCHAR(20),
    gateway_status  VARCHAR(20),
    match_status    VARCHAR(20) NOT NULL,       -- MATCHED, MISMATCHED, MISSING_INTERNAL,
                                                -- MISSING_GATEWAY
    recon_date      DATE NOT NULL,
    resolved        BOOLEAN DEFAULT FALSE,
    notes           TEXT,
    created_at      TIMESTAMP DEFAULT NOW(),
    INDEX idx_recon_date (recon_date, match_status)
);
```

---

## 13. Reconciliation

```
Daily reconciliation process (batch job):

  1. Export: Download settlement report from payment gateway (CSV/API)
  2. Load: Parse gateway records into reconciliation staging table
  3. Match: JOIN internal payments with gateway records on gateway_ref

  SELECT
    p.payment_id,
    p.amount AS internal_amount,
    g.amount AS gateway_amount,
    CASE
      WHEN g.gateway_ref IS NULL        THEN 'MISSING_GATEWAY'
      WHEN p.payment_id IS NULL         THEN 'MISSING_INTERNAL'
      WHEN p.amount != g.amount         THEN 'AMOUNT_MISMATCH'
      WHEN p.status != g.status         THEN 'STATUS_MISMATCH'
      ELSE 'MATCHED'
    END AS match_status
  FROM payments p
  FULL OUTER JOIN gateway_records g ON p.gateway_ref = g.gateway_ref
  WHERE p.created_at::date = '2026-05-03';

  4. Investigate mismatches:
     - MISSING_GATEWAY: we captured but gateway has no record → re-query gateway
     - MISSING_INTERNAL: gateway has record but we don't → possible orphan charge
     - AMOUNT_MISMATCH: currency conversion issue or partial capture discrepancy
  5. Auto-resolve known patterns; escalate unknowns to ops team
  6. Generate daily reconciliation report

Target: 99.99% auto-match rate
```

---

## 14. PCI DSS Compliance

```
PCI DSS requirements (simplified):

  1. NEVER store raw card numbers (PAN) in your systems
     - Client-side SDK sends card directly to tokenization service
     - Tokenization service returns opaque token (tok_xxx)
     - Payment Service only sees tokens, never raw card data

  2. Tokenization service runs in PCI-scoped environment:
     - Separate network segment (VPC/firewall)
     - Encrypted at rest (AES-256)
     - Encrypted in transit (TLS 1.3)
     - Access logging for all operations
     - Quarterly vulnerability scans

  3. Card data handling:
     ┌──────────┐         ┌──────────────┐        ┌─────────┐
     │ Browser  │──TLS───►│ Tokenization │──TLS──►│ Payment │
     │          │         │ Service      │        │ Gateway │
     │ Card:    │         │              │        │         │
     │ 4242...  │         │ tok_abc123   │        │ Uses    │
     │          │         │ (token only) │        │ token   │
     └──────────┘         └──────────────┘        └─────────┘
                                │
                                │ Store mapping:
                                │ tok_abc123 → encrypted(4242...)
                                ▼
                          ┌──────────────┐
                          │ Token Vault  │
                          │ (HSM-backed) │
                          │ AES-256      │
                          └──────────────┘

  4. Only store: card last4, brand, expiry month/year (for display)
  5. Log all access to cardholder data
  6. Regular penetration testing
```

---

## 15. Retry Logic

```
Payment gateway calls may fail transiently:

  Retry policy (exponential backoff with jitter):
    Attempt 1: immediate
    Attempt 2: 500ms  + random(0, 250ms)
    Attempt 3: 2s     + random(0, 1s)
    Attempt 4: 8s     + random(0, 4s)
    Attempt 5: 30s    + random(0, 15s)
    Max attempts: 5

  Retryable errors:
    - Network timeout
    - Gateway 5xx (server error)
    - Gateway 429 (rate limited)

  Non-retryable errors:
    - 4xx (bad request, invalid card, insufficient funds)
    - Declined by issuing bank
    - Fraud detected

  CRITICAL: Idempotency key MUST be sent on retries
  → Gateway deduplicates on their side too
  → Even if our retry causes duplicate gateway call, card is charged only once

  After max retries:
    - Mark payment as FAILED
    - Publish payment.failed event
    - Notify merchant via webhook
    - Trigger saga compensation (void auth if authorized, release inventory)
```

---

## 16. Scaling Strategies

### Payment Service
- Stateless — horizontal scaling behind load balancer
- Auto-scale based on request rate
- Separate read (payment status queries) from write (payment processing) paths

### PostgreSQL
- Primary for writes, read replicas for status queries and reporting
- Partition payments and ledger_entries by month (efficient archival)
- Connection pooling via PgBouncer (handle connection bursts)
- SERIALIZABLE isolation for ledger writes; READ COMMITTED for reads

### Kafka
- Payment events topic: partitioned by payment_id for ordering
- Consumer groups per downstream service (webhook, reconciliation, analytics)
- Retention: 30 days; archive to S3 for audit (7 years)

### Gateway Router
- Circuit breaker per gateway: if Stripe fails > 5% in 1 min → failover to Adyen
- Round-robin across multiple gateway accounts (distribute load)
- Dedicated gateway per payment method (Stripe for cards, Razorpay for UPI)

### Redis
- Cluster mode for idempotency keys and rate limiting
- TTL-based cleanup (24h for idempotency keys)

---

## 17. Bottlenecks & Trade-offs

| Concern | Mitigation |
|---|---|
| **Double charging** | Idempotency keys at every layer (API, gateway, bank) |
| **Gateway downtime** | Multi-gateway with automatic failover (circuit breaker) |
| **PostgreSQL write throughput** | Batch ledger writes; partition by month; connection pooling |
| **Reconciliation mismatches** | Daily automated recon + alerting; manual review queue |
| **Saga failure mid-flow** | Compensating transactions; saga state persisted in DB |
| **PCI compliance overhead** | Isolate card handling to tokenization service; minimize PCI scope |
| **Settlement delay** | 1-3 business days is standard; nothing we can optimize at system level |
| **Refund timing** | Refunds take 5-10 business days; set merchant/customer expectations |

### Key Trade-offs

1. **Strong consistency vs performance**: Financial data requires SERIALIZABLE isolation → higher latency but correct. Acceptable for payment volumes
2. **Single gateway vs multi-gateway**: Multi-gateway adds complexity but provides failover and better success rates
3. **Synchronous vs async capture**: Sync capture = simpler but slower. Async = faster response but complex state management. Use sync for < 2s, async for batch
4. **Ledger in same DB vs separate**: Same PostgreSQL instance for payments + ledger ensures atomicity. Separate = better isolation but needs distributed transactions

---

## 18. Monitoring & Observability

### Key Metrics

```
- Payment success rate (target: > 95%)
- Authorization rate by gateway, card brand, issuing bank
- Payment latency (p50, p95, p99) — target < 2s
- Gateway response time per provider
- Refund success rate and processing time
- Ledger balance check (debit - credit = 0)
- Reconciliation match rate (target: > 99.99%)
- Idempotency key hit rate (retries detected)
- Saga completion rate and avg duration
- Revenue processed per hour (business metric)
```

### Health Checks

```
- Payment Service /health
- PostgreSQL primary replication lag
- Redis connectivity and memory
- Kafka broker and consumer lag
- Gateway connectivity (health endpoint per provider)
- Tokenization service availability
- Ledger invariant check (SUM = 0)
```

### Alerting

- Payment success rate drops below 90%
- Gateway error rate > 5% → trigger circuit breaker
- Ledger imbalance detected (debit != credit)
- Reconciliation mismatch rate > 0.1%
- PostgreSQL replication lag > 1 second
- Kafka consumer lag > 10K on payment-events topic
- Idempotency key collision spike (possible attack)
- Saga stuck in COMPENSATING for > 10 minutes
- Any payment stuck in PENDING > 5 minutes

---
