# System Architectural Styles - Complete Guide

> How you structure your system determines how it scales, how teams collaborate,
> and how quickly you can ship. Choosing the right architecture is one of the
> most impactful decisions in system design.

---

## Table of Contents

1. Monolithic Architecture
2. Microservices Architecture
3. Monolith vs Microservices
4. Event-Driven Architecture
5. Serverless Architecture
6. Pub/Sub Architecture
7. Stateful vs Stateless Architecture
8. Layered (N-Tier) Architecture
9. Service-Oriented Architecture (SOA) vs Microservices
10. Architecture Decision Framework

---

## 1. Monolithic Architecture

### What Is It?

A monolithic architecture packages **all application logic** — UI, business
logic, data access — into a **single deployable unit**. One codebase, one build
artifact, one deployment pipeline.

```
┌─────────────────────────────────────────────┐
│               MONOLITH                      │
│                                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐    │
│  │   Auth   │ │  Orders  │ │ Payments │    │
│  │  Module  │ │  Module  │ │  Module  │    │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘    │
│       │             │            │          │
│  ┌────┴─────────────┴────────────┴─────┐    │
│  │        Shared Data Access Layer     │    │
│  └─────────────────┬───────────────────┘    │
└────────────────────┼────────────────────────┘
                     │
              ┌──────┴──────┐
              │  Single DB  │
              └─────────────┘
```

### Pros

- **Simple development**: one project, one IDE, one language
- **Easy debugging**: step through code in a single process
- **Simple deployment**: build one artifact, deploy one service
- **No network latency** between modules (in-process calls)
- **Simple testing**: integration tests run against one process
- **Easy local development**: just run the app

### Cons

- **Scaling is all-or-nothing**: can't scale just the Orders module
- **Deployment coupling**: a change in Payments means redeploying everything
- **Team bottlenecks**: merge conflicts, coordinated releases
- **Technology lock-in**: entire app uses one language/framework
- **Reliability risk**: a bug in one module can crash the whole app
- **Growing complexity**: codebase becomes unwieldy over time

### When to Use

- Early-stage startups validating product-market fit
- Small teams (< 10 engineers)
- Simple applications with limited domain complexity
- Prototypes and MVPs
- Internal tools with predictable load

---

## 2. Microservices Architecture

### What Is It?

An architecture where the system is composed of **small, independently
deployable services**, each responsible for a single business capability.
Each service **owns its own data store**.

```
                    ┌──────────────┐
     Clients ──────►│ API Gateway  │
                    └──────┬───────┘
               ┌───────────┼───────────┐
               ▼           ▼           ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │   Auth   │ │  Orders  │ │ Payments │
        │ Service  │ │ Service  │ │ Service  │
        └────┬─────┘ └────┬─────┘ └────┬─────┘
             │            │            │
        ┌────┴────┐  ┌────┴────┐  ┌────┴────┐
        │ Auth DB │  │Order DB │  │Pay DB   │
        └─────────┘  └─────────┘  └─────────┘
               │           │           │
               └───────────┼───────────┘
                           ▼
                  ┌─────────────────┐
                  │  Message Bus    │
                  │ (Kafka/RabbitMQ)│
                  └─────────────────┘
```

### Pros

- **Independent scaling**: scale only what needs scaling
- **Technology diversity**: each service can use different tech
- **Team autonomy**: teams own services end-to-end
- **Independent deployment**: deploy one service without touching others
- **Fault isolation**: one service crashing doesn't take down the system
- **Organizational alignment**: maps to business domains

### Cons

- **Operational complexity**: many services to monitor, deploy, debug
- **Distributed transactions**: no simple ACID across services (need Sagas)
- **Network latency**: inter-service calls add overhead
- **Data consistency**: eventual consistency is harder to reason about
- **Debugging difficulty**: tracing requests across services
- **Testing complexity**: integration/contract tests are harder

### When to Use

- Large engineering teams (50+ engineers)
- Complex business domains with clear bounded contexts
- Need for independent scaling of different components
- Multiple teams needing to ship independently
- Systems requiring high availability

### Service Decomposition Strategies

**By Business Domain (Domain-Driven Design)**:
- Identify bounded contexts: User, Order, Inventory, Payment
- Each bounded context becomes a service
- Services communicate via well-defined APIs

**By Subdomain**:
- Core subdomain: competitive advantage (invest heavily)
- Supporting subdomain: necessary but not differentiating
- Generic subdomain: commodity (buy off-the-shelf)

```
┌─────────────────────────────────────────────────┐
│                 Business Domain                  │
│                                                  │
│  ┌─────────────┐ ┌──────────────┐ ┌───────────┐ │
│  │    Core     │ │  Supporting  │ │  Generic  │ │
│  │ ──────────  │ │ ──────────── │ │ ───────── │ │
│  │ Recomm.    │ │ Notifications│ │ Auth/IAM  │ │
│  │ Engine     │ │ Reporting    │ │ Payments  │ │
│  │ Pricing    │ │ Analytics    │ │ Email     │ │
│  │            │ │              │ │ (use SaaS)│ │
│  └─────────────┘ └──────────────┘ └───────────┘ │
└─────────────────────────────────────────────────┘
```

---

## 3. Monolith vs Microservices

### Detailed Comparison

| Dimension               | Monolith                        | Microservices                      |
|--------------------------|---------------------------------|------------------------------------|
| Deployment unit          | Single artifact                 | Many independent artifacts         |
| Codebase                 | Single repository               | Multiple repos (or monorepo)       |
| Scaling                  | Scale entire app                | Scale individual services          |
| Team structure           | One large team                  | Small, autonomous teams            |
| Technology stack         | Single stack                    | Polyglot (per service)             |
| Data storage             | Single shared database          | Database per service               |
| Communication            | In-process function calls       | Network calls (HTTP, gRPC, async)  |
| Deployment speed         | Slower (full redeploy)          | Faster (per service)               |
| Debugging                | Easy (single process)           | Hard (distributed tracing needed)  |
| Testing                  | Simpler integration tests       | Contract + integration tests       |
| Consistency              | Strong (ACID transactions)      | Eventual consistency (Sagas)       |
| Initial complexity       | Low                             | High                               |
| Operational overhead     | Low                             | High (K8s, service mesh, etc.)     |
| Time to first feature    | Fast                            | Slower (infra setup)               |

### Migration Path: Strangler Fig Pattern

Incrementally replace pieces of the monolith with microservices:

```
Phase 1: Monolith handles everything
┌──────────────────────────────┐
│          MONOLITH            │
│  [Auth] [Orders] [Payments]  │
└──────────────────────────────┘

Phase 2: Extract one service, route via facade
┌──────────────────────────────┐
│          FACADE / PROXY      │
└──────┬───────────────┬───────┘
       ▼               ▼
┌──────────────┐  ┌──────────┐
│  MONOLITH    │  │ Orders   │   ← New microservice
│ [Auth] [Pay] │  │ Service  │
└──────────────┘  └──────────┘

Phase 3: Continue extracting
┌──────────────────────────────┐
│          FACADE / PROXY      │
└───┬──────────┬───────────┬───┘
    ▼          ▼           ▼
┌────────┐ ┌────────┐ ┌────────┐
│  Auth  │ │ Orders │ │Payments│
│Service │ │Service │ │Service │
└────────┘ └────────┘ └────────┘

Phase 4: Monolith is gone — decommission it
```

Key principles:
- **Never modify the old monolith** — only add new code in services
- Route traffic gradually (feature flags, percentage rollout)
- Keep the facade/proxy as the single entry point during migration

---

## 4. Event-Driven Architecture

### What Is It?

A pattern where system components communicate by **producing and consuming
events**. Components are decoupled — producers don't know who consumes events.

### Core Components

```
┌────────────┐     ┌──────────────────┐     ┌────────────┐
│  Producer  │────►│   Event Channel  │────►│  Consumer  │
│ (Order     │     │  (Kafka / SQS /  │     │ (Inventory │
│  Service)  │     │   EventBridge)   │────►│  Service)  │
└────────────┘     └──────────────────┘     └────────────┘
                           │
                           │────►┌────────────┐
                                 │  Consumer  │
                                 │ (Notif.    │
                                 │  Service)  │
                                 └────────────┘
```

### Event Sourcing

Instead of storing **current state**, store the **sequence of events** that
led to the current state. Rebuild state by replaying events.

```
Traditional (state-based):
┌──────────────────────────────┐
│ Account: #12345              │
│ Balance: $750                │  ← Only current state
└──────────────────────────────┘

Event Sourcing (event-based):
┌──────────────────────────────────────┐
│ Event 1: AccountCreated  ($0)        │
│ Event 2: MoneyDeposited  (+$1000)    │
│ Event 3: MoneyWithdrawn  (-$200)     │
│ Event 4: MoneyWithdrawn  (-$50)      │
│ ─────────────────────────────────    │
│ Current State (replay): $750         │
└──────────────────────────────────────┘
```

**Benefits**: complete audit trail, temporal queries, debug by replaying
**Drawbacks**: storage growth, complexity, snapshot management needed

### Event Sourcing vs Event Streaming

| Aspect              | Event Sourcing                   | Event Streaming                  |
|----------------------|----------------------------------|----------------------------------|
| Purpose              | Source of truth for state         | Communication between services   |
| Store                | Event store (append-only log)    | Message broker (Kafka, etc.)     |
| Replay               | Rebuild entity state             | Replay for reprocessing          |
| Retention            | Forever                          | Configurable (7 days, etc.)      |
| Granularity          | Per-entity events                | Cross-system events              |

### CQRS (Command Query Responsibility Segregation)

Separate the **write model** (commands) from the **read model** (queries).

```
                    ┌────────────────┐
   Write ──────────►│  Command Side  │
   (Create Order)   │  ┌──────────┐  │
                    │  │ Write DB │  │
                    │  │(normalized│  │
                    │  │  schema) │  │
                    │  └────┬─────┘  │
                    └───────┼────────┘
                            │ Events / CDC
                            ▼
                    ┌────────────────┐
   Read ◄──────────│  Query Side    │
   (Get Order      │  ┌──────────┐  │
    Details)       │  │ Read DB  │  │
                    │  │(denormal-│  │
                    │  │ ized /   │  │
                    │  │ materialized│
                    │  │  views)  │  │
                    │  └──────────┘  │
                    └────────────────┘
```

**Why CQRS?**
- Read and write workloads often have very different patterns
- Read model can be optimized for queries (denormalized, cached)
- Write model can be optimized for consistency (normalized)
- Scale read and write sides independently

### Error Handling in Event-Driven Systems

```
                   Retry with
                   backoff
                     │
  ┌──────────┐   ┌──┴───────┐   ┌────────────────┐
  │  Event   │──►│ Consumer │──►│  Dead Letter    │
  │  Bus     │   │ (fails)  │   │  Queue (DLQ)    │
  └──────────┘   └──────────┘   └───────┬────────┘
                                        │
                                        ▼
                                ┌────────────────┐
                                │  Alert / Manual │
                                │  Investigation  │
                                └────────────────┘
```

**Strategies**:
- **Retry with exponential backoff**: 1s, 2s, 4s, 8s...
- **Dead Letter Queue (DLQ)**: park failed events for later inspection
- **Compensating events**: undo previous actions (e.g., RefundIssued)
- **Idempotency**: consumers must handle duplicate events safely
- **Circuit breaker**: stop calling failing downstream services

### Pros / Cons

| Pros                                  | Cons                                    |
|---------------------------------------|-----------------------------------------|
| Loose coupling between services       | Eventual consistency (not immediate)    |
| High scalability                      | Harder to debug (event flows)           |
| Natural audit trail (events)          | Event ordering can be tricky            |
| Easy to add new consumers             | Duplicate events must be handled        |
| Resilient to failures (async)         | Schema evolution of events is complex   |

---

## 5. Serverless Architecture

### What Is It?

The cloud provider manages all infrastructure. You write **functions** that
are triggered by **events**. No servers to provision, patch, or scale.

### FaaS Providers

| Provider              | Service              | Max Timeout   | Max Memory |
|-----------------------|----------------------|---------------|------------|
| AWS                   | Lambda               | 15 min        | 10 GB      |
| Google Cloud          | Cloud Functions      | 60 min (v2)   | 32 GB      |
| Azure                 | Azure Functions      | Unlimited*    | 14 GB      |
| Cloudflare            | Workers              | 30s (CPU)     | 128 MB     |

### Architecture Diagram

```
┌─────────┐     ┌─────────────┐     ┌──────────┐     ┌───────────┐
│  Client │────►│ API Gateway │────►│  Lambda  │────►│ DynamoDB  │
└─────────┘     └─────────────┘     └──────────┘     └───────────┘
                                         │
                                         ▼
                                    ┌──────────┐
                                    │   SQS    │
                                    │  Queue   │
                                    └────┬─────┘
                                         │ triggers
                                         ▼
                                    ┌──────────┐     ┌───────────┐
                                    │  Lambda  │────►│    S3     │
                                    │ (worker) │     │  (files)  │
                                    └──────────┘     └───────────┘
```

### The Cold Start Problem

When a function hasn't been invoked recently, the provider must:
1. Provision a container
2. Download the function code
3. Initialize the runtime
4. Run your initialization code
5. **Then** handle the request

This adds **100ms–5s** of latency on the first request.

**Mitigations**:
- Provisioned concurrency (keep N instances warm)
- Smaller deployment packages
- Use lighter runtimes (Go, Rust vs Java, .NET)
- Avoid heavy initialization in cold path

### Pros

- **No server management**: zero operational overhead
- **Auto-scaling**: scales to zero and up to thousands concurrently
- **Pay-per-use**: billed per invocation + compute time
- **Rapid development**: focus on business logic only

### Cons

- **Cold starts**: latency spike on first invocation
- **Vendor lock-in**: tightly coupled to cloud provider
- **Debugging difficulty**: hard to reproduce locally
- **Execution limits**: timeout, memory, payload size constraints
- **Stateless**: no persistent in-memory state between invocations
- **Cost at scale**: can become expensive at very high throughput

### When to Use

- Variable / unpredictable workloads
- Event processing (file uploads, queue messages)
- Simple REST APIs with moderate traffic
- Scheduled tasks (cron-like)
- Webhook handlers
- Not suitable for: long-running processes, low-latency requirements

---

## 6. Pub/Sub Architecture

### What Is It?

A messaging pattern where **publishers** send messages to **topics** without
knowing who will receive them. **Subscribers** express interest in topics and
receive matching messages.

```
┌────────────┐         ┌─────────────────┐         ┌──────────────┐
│ Publisher A │────────►│   Topic: Orders │────────►│ Subscriber 1 │
└────────────┘         │                 │────────►│ (Inventory)  │
                       └─────────────────┘         └──────────────┘
┌────────────┐         ┌─────────────────┐         ┌──────────────┐
│ Publisher B │────────►│  Topic: Users   │────────►│ Subscriber 2 │
└────────────┘         │                 │────────►│ (Analytics)  │
                       └─────────────────┘         ┌──────────────┐
                                                   │ Subscriber 3 │
                                                   │ (Notif.)     │
                                                   └──────────────┘
```

### Topic-Based vs Content-Based Filtering

| Filtering Type   | How It Works                              | Example                        |
|------------------|-------------------------------------------|--------------------------------|
| Topic-based      | Subscribe to a named topic/channel        | Subscribe to "orders.created"  |
| Content-based    | Filter on message attributes/content      | Filter where region = "US"     |

### Pub/Sub vs Message Queue (Point-to-Point)

| Aspect            | Pub/Sub                         | Message Queue                   |
|--------------------|--------------------------------|---------------------------------|
| Delivery           | All subscribers get the message| One consumer gets each message  |
| Pattern            | Fan-out (1 to many)            | Competing consumers (1 to 1)   |
| Coupling           | Very loose                     | Slightly tighter                |
| Use case           | Notifications, events          | Task distribution, work queues  |
| Message lifetime   | Delivered and gone             | Stays until acknowledged        |

### Tools

| Tool              | Type         | Key Feature                         |
|--------------------|-------------|--------------------------------------|
| Google Pub/Sub     | Managed      | Global, exactly-once delivery       |
| AWS SNS            | Managed      | Fan-out to SQS, Lambda, HTTP        |
| Apache Kafka       | Self-hosted  | Distributed log, replay, high perf  |
| Redis Pub/Sub      | In-memory    | Ultra-low latency, no persistence   |
| NATS               | Lightweight  | Simple, high performance            |

---

## 7. Stateful vs Stateless Architecture

### Stateless Architecture

The server retains **no information** about previous requests. Each request
contains all information needed to process it.

```
┌────────┐     ┌──────────────┐     ┌────────────┐
│ Client │────►│ Load Balancer│────►│  Server A  │ ← Any server can
│ (JWT   │     │              │────►│  Server B  │   handle any
│  token)│     │              │────►│  Server C  │   request
└────────┘     └──────────────┘     └────────────┘
```

### Stateful Architecture

The server **remembers** the client's state (session). The client must always
be routed to the same server.

```
┌────────┐     ┌──────────────┐     ┌────────────┐
│Client A│────►│ Load Balancer│────►│  Server A  │ ← Client A's
│        │     │ (sticky      │     │ (Session A)│   session lives
└────────┘     │  sessions)   │     └────────────┘   here only
┌────────┐     │              │     ┌────────────┐
│Client B│────►│              │────►│  Server B  │
│        │     │              │     │ (Session B)│
└────────┘     └──────────────┘     └────────────┘
```

### Why Stateless Is Preferred for Horizontal Scaling

- Any server can handle any request → easy to add/remove servers
- No session replication needed
- Server crashes don't lose user sessions
- Load balancer has full freedom to distribute traffic

### Handling State in Stateless Systems

| Approach                | How                                        | Use Case              |
|-------------------------|--------------------------------------------|-----------------------|
| JWT (JSON Web Tokens)   | Encode state in signed token (client-side) | Auth, claims          |
| External session store  | Redis / Memcached for shared sessions      | Complex session data  |
| Database                | Store state in persistent DB               | Long-lived state      |
| Client-side storage     | Cookies, localStorage                      | Preferences, cart     |

---

## 8. Layered (N-Tier) Architecture

### What Is It?

Organize code into **horizontal layers**, each with a specific responsibility.
Each layer only communicates with the layer directly below it.

```
┌─────────────────────────────────────┐
│        Presentation Layer           │
│   (UI, Controllers, API Routes)     │
└──────────────────┬──────────────────┘
                   ▼
┌─────────────────────────────────────┐
│        Business Logic Layer         │
│   (Services, Domain Models, Rules)  │
└──────────────────┬──────────────────┘
                   ▼
┌─────────────────────────────────────┐
│        Data Access Layer            │
│   (Repositories, ORM, Queries)      │
└──────────────────┬──────────────────┘
                   ▼
┌─────────────────────────────────────┐
│            Database                 │
│   (PostgreSQL, MySQL, MongoDB)      │
└─────────────────────────────────────┘
```

### 3-Tier Web Application Example

```
┌──────────┐     ┌──────────────┐     ┌──────────┐
│ Browser  │────►│  Web Server  │────►│ Database │
│ (HTML/JS)│◄────│  (Node/Java) │◄────│ (Postgres│
└──────────┘     └──────────────┘     └──────────┘
  Tier 1:          Tier 2:              Tier 3:
  Client           Application          Data
```

### Pros

- **Separation of concerns**: each layer has a clear role
- **Testability**: mock lower layers for unit testing
- **Maintainability**: changes in one layer don't cascade
- **Familiarity**: most developers know this pattern

### Cons

- **Can become monolithic**: all layers still deploy together
- **Tight coupling between layers**: changing data model ripples up
- **Performance overhead**: request passes through all layers
- **Tendency to bypass layers**: "just this once" shortcuts

---

## 9. Service-Oriented Architecture (SOA) vs Microservices

### Key Differences

```
SOA:
┌────────┐     ┌───────────────────────────┐     ┌────────┐
│Service │◄───►│   Enterprise Service Bus  │◄───►│Service │
│   A    │     │   (ESB) — heavy routing,  │     │   B    │
└────────┘     │   transformation, orchest.│     └────────┘
               └───────────────────────────┘
                            ▲
                            │
                       ┌────────┐
                       │Service │
                       │   C    │
                       └────────┘

Microservices:
┌────────┐     ┌──────────────┐     ┌────────┐
│Service │◄───►│ API Gateway  │◄───►│Service │
│   A    │     │ (thin proxy) │     │   B    │
└────────┘     └──────────────┘     └────────┘
     │                                   │
     └──────── Direct calls / ───────────┘
               Message queue
```

### Comparison Table

| Aspect                  | SOA                              | Microservices                     |
|--------------------------|----------------------------------|-----------------------------------|
| Communication            | ESB (heavy middleware)           | API Gateway + direct/async calls  |
| Service granularity      | Coarser (business units)         | Finer (single responsibility)     |
| Data ownership           | Shared databases common          | Database per service              |
| Protocol                 | SOAP / WS-* (often XML)         | REST / gRPC / async messaging     |
| Governance               | Centralized                      | Decentralized                     |
| Reuse philosophy         | Maximize reuse (shared libs)     | Minimize sharing (duplication OK) |
| Deployment               | Often deployed together          | Independently deployable          |
| Team structure           | Organized by technology layer    | Organized by business domain      |
| Complexity source        | ESB becomes bottleneck           | Distributed system complexity     |
| Era                      | 2000s–2010s                      | 2010s–present                     |

---

## 10. Architecture Decision Framework

### Decision Matrix

| Factor                | Monolith | Microservices | Serverless | Event-Driven |
|-----------------------|----------|---------------|------------|--------------|
| Small team (< 10)     | ★★★★★   | ★★            | ★★★★       | ★★           |
| Large team (50+)      | ★★       | ★★★★★        | ★★★        | ★★★★         |
| Simple domain         | ★★★★★   | ★★            | ★★★★       | ★★           |
| Complex domain        | ★★       | ★★★★★        | ★★         | ★★★★         |
| Need fast MVP         | ★★★★★   | ★             | ★★★★       | ★★           |
| High scale needed     | ★★       | ★★★★★        | ★★★★       | ★★★★★       |
| Variable load         | ★★       | ★★★           | ★★★★★     | ★★★★         |
| Real-time processing  | ★★       | ★★★           | ★★         | ★★★★★       |
| Strict consistency    | ★★★★★   | ★★            | ★★         | ★★           |
| Low operational cost  | ★★★★    | ★              | ★★★★★     | ★★           |

### Scenario-Based Recommendations

| Scenario                                          | Recommended Architecture         |
|---------------------------------------------------|----------------------------------|
| Startup MVP, 3 engineers, unsure about product    | Monolith                         |
| E-commerce platform, 80 engineers, 10 teams       | Microservices                    |
| IoT event processing, variable spiky traffic      | Event-Driven + Serverless        |
| Internal dashboard, 5 users, simple CRUD          | Monolith (or even serverless)    |
| Real-time trading platform                        | Event-Driven                     |
| Social media feed with complex queries            | Microservices + CQRS             |
| Webhook processor, unpredictable volume           | Serverless                       |
| Legacy system modernization                       | Strangler Fig → Microservices    |
| ML pipeline with batch + real-time                | Event-Driven + Serverless        |
| Enterprise with existing SOAP services            | SOA → gradual Microservices      |

### The Golden Rule

> Start with the simplest architecture that meets your current needs.
> Evolve when the pain of the current architecture outweighs the cost
> of migration. Premature microservices have killed more startups than
> monoliths ever did.

```
Complexity vs Team Size:

Complexity
    ▲
    │                          ┌──────────────┐
    │                         ╱│ Microservices│
    │                        ╱ │  + Event     │
    │                       ╱  │  Driven      │
    │          ┌────────┐  ╱   └──────────────┘
    │         ╱│Modular │ ╱
    │        ╱ │Monolith│╱
    │       ╱  └────────┘
    │  ┌───┐╱
    │  │   │
    │  │MVP│
    │  └───┘
    └──────────────────────────────────────► Team Size
         5      15      30      50     100+
```

---

## Key Takeaways

1. **Monolith first** — start simple, extract when needed
2. **Microservices** solve organizational problems as much as technical ones
3. **Event-driven** is a communication pattern, not mutually exclusive with others
4. **Serverless** eliminates ops but introduces new constraints
5. **CQRS + Event Sourcing** are powerful but add significant complexity
6. **Architecture is not permanent** — expect it to evolve with your business
7. **The best architecture** is the one your team can effectively build and operate

---
