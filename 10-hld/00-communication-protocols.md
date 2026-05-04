# Communication Protocols & Networking in System Design

> Every distributed system is ultimately about components talking to each other.
> The choice of communication protocol shapes your system's latency, reliability,
> scalability, and developer experience.

---

## Table of Contents

1. HTTP / HTTPS
2. WebSockets
3. Server-Sent Events (SSE)
4. Long Polling
5. Short Polling
6. gRPC
7. GraphQL
8. Message Protocols (AMQP, MQTT)
9. DNS (Domain Name System)
10. Protocol Selection Guide

---

## 1. HTTP / HTTPS

### Request/Response Model

HTTP is a **stateless, request-response** protocol. The client sends a request,
the server processes it, and returns a response. The connection is (logically)
closed after each exchange.

```
Client                          Server
  │                               │
  │──── GET /api/users ──────────►│
  │                               │ (process)
  │◄──── 200 OK + JSON ──────────│
  │                               │
```

### HTTP Methods

| Method  | Purpose                          | Idempotent | Safe | Has Body |
|---------|----------------------------------|------------|------|----------|
| GET     | Retrieve a resource              | Yes        | Yes  | No       |
| POST    | Create a resource / trigger      | No         | No   | Yes      |
| PUT     | Replace a resource entirely      | Yes        | No   | Yes      |
| PATCH   | Partially update a resource      | No*        | No   | Yes      |
| DELETE  | Remove a resource                | Yes        | No   | Optional |
| HEAD    | GET without response body        | Yes        | Yes  | No       |
| OPTIONS | Discover allowed methods (CORS)  | Yes        | Yes  | No       |

*PATCH can be idempotent depending on implementation.

### HTTP Status Codes

| Code | Name                    | Meaning                                         |
|------|-------------------------|--------------------------------------------------|
| 100  | Continue                | Server received headers, client should continue  |
| 101  | Switching Protocols     | Upgrading to WebSocket or HTTP/2                 |
| 200  | OK                      | Request succeeded                                |
| 201  | Created                 | Resource created (POST)                          |
| 202  | Accepted                | Request accepted, processing async               |
| 204  | No Content              | Success, no body to return (DELETE)              |
| 206  | Partial Content         | Range request fulfilled                          |
| 301  | Moved Permanently       | Resource permanently at new URL                  |
| 302  | Found                   | Temporary redirect                               |
| 304  | Not Modified            | Cached version is still valid (ETag match)       |
| 307  | Temporary Redirect      | Redirect preserving method                       |
| 308  | Permanent Redirect      | Permanent redirect preserving method             |
| 400  | Bad Request             | Malformed request syntax                         |
| 401  | Unauthorized            | Authentication required                          |
| 403  | Forbidden               | Authenticated but not authorized                 |
| 404  | Not Found               | Resource does not exist                          |
| 405  | Method Not Allowed      | HTTP method not supported for this endpoint      |
| 408  | Request Timeout         | Server timed out waiting for request             |
| 409  | Conflict                | Request conflicts with current state             |
| 413  | Payload Too Large       | Request body exceeds server limits               |
| 422  | Unprocessable Entity    | Validation error (semantically invalid)          |
| 429  | Too Many Requests       | Rate limit exceeded                              |
| 500  | Internal Server Error   | Unexpected server failure                        |
| 502  | Bad Gateway             | Upstream server returned invalid response        |
| 503  | Service Unavailable     | Server overloaded or in maintenance              |
| 504  | Gateway Timeout         | Upstream server didn't respond in time            |

### Important Headers

| Header          | Purpose                                              | Example                          |
|-----------------|------------------------------------------------------|----------------------------------|
| Content-Type    | Media type of the body                               | application/json                 |
| Authorization   | Credentials for authentication                       | Bearer eyJhbGci...               |
| Cache-Control   | Caching directives                                   | max-age=3600, no-cache           |
| ETag            | Version identifier for caching                       | "abc123"                         |
| If-None-Match   | Conditional GET (send ETag)                          | "abc123"                         |
| CORS headers    | Cross-origin access control                          | Access-Control-Allow-Origin: *   |
| Accept          | Acceptable response media types                      | application/json                 |
| X-Request-ID    | Trace ID for distributed tracing                     | uuid-v4                          |

### HTTPS: TLS Handshake

HTTPS = HTTP + TLS encryption. Every HTTPS connection begins with a TLS
handshake to establish a secure channel.

```
Client                              Server
  │                                   │
  │──── ClientHello ─────────────────►│  (supported ciphers, TLS version)
  │                                   │
  │◄──── ServerHello ────────────────│  (chosen cipher, TLS version)
  │                                   │
  │◄──── Certificate ───────────────│  (server's public key + CA chain)
  │                                   │
  │  (verify certificate chain)       │
  │                                   │
  │──── Key Exchange ────────────────►│  (pre-master secret, encrypted
  │                                   │   with server's public key)
  │                                   │
  │  (both derive session keys)       │  (both derive session keys)
  │                                   │
  │◄──── Finished ──────────────────│
  │──── Finished ────────────────────►│
  │                                   │
  │════ Encrypted Application Data ══│
  │════ (HTTP over TLS) ═════════════│
```

### HTTP/1.1 vs HTTP/2 vs HTTP/3

| Feature               | HTTP/1.1                | HTTP/2                   | HTTP/3                     |
|------------------------|-------------------------|--------------------------|----------------------------|
| Transport              | TCP                     | TCP                      | QUIC (over UDP)            |
| Multiplexing           | No (one req per conn)   | Yes (streams over 1 conn)| Yes (streams, no HOL)      |
| Head-of-line blocking  | Yes (per connection)    | Yes (at TCP level)       | No (per-stream)            |
| Header compression     | None                    | HPACK                    | QPACK                      |
| Server push            | No                      | Yes                      | Yes                        |
| Connection setup       | TCP + TLS (2-3 RTT)    | TCP + TLS (2-3 RTT)     | 0-1 RTT (QUIC integrates)  |
| Encryption             | Optional                | Effectively required     | Always (built into QUIC)   |
| Adoption               | Universal               | ~60% of web              | ~30% of web (growing)      |

---

## 2. WebSockets

### What Is It?

A protocol providing **full-duplex, persistent** communication over a single
TCP connection. Both client and server can send messages at any time.

### Connection Lifecycle

```
Client                              Server
  │                                   │
  │──── HTTP GET /chat ──────────────►│  (Upgrade: websocket)
  │     Connection: Upgrade           │  (Sec-WebSocket-Key: ...)
  │                                   │
  │◄──── 101 Switching Protocols ────│  (Sec-WebSocket-Accept: ...)
  │                                   │
  │  ═══════ WebSocket Open ═══════  │
  │                                   │
  │──── "Hello server!" ────────────►│
  │◄──── "Hello client!" ───────────│
  │◄──── "New notification" ────────│  (server-initiated)
  │──── "Send message to room" ─────►│
  │                                   │
  │  ... bidirectional messages ...    │
  │                                   │
  │──── Close frame ────────────────►│
  │◄──── Close frame ──────────────│
  │                                   │
  │  ═══════ Connection Closed ═════  │
```

### When to Use

- **Chat applications**: real-time messaging
- **Live updates**: dashboards, sports scores
- **Multiplayer games**: real-time state sync
- **Collaborative editing**: Google Docs-style co-editing
- **Financial feeds**: stock price tickers
- **IoT**: device-to-server real-time communication

### Scaling WebSockets

WebSocket connections are **stateful** — each client is connected to a specific
server. This creates challenges with horizontal scaling.

```
Without coordination:
┌────────┐     ┌────────┐
│Client A│────►│Server 1│  Client A sends to Room X
└────────┘     └────────┘  but Client B is on Server 2
┌────────┐     ┌────────┐
│Client B│────►│Server 2│  Client B never gets the message!
└────────┘     └────────┘

With Redis Pub/Sub coordination:
┌────────┐     ┌────────┐
│Client A│────►│Server 1│──┐
└────────┘     └────────┘  │
                           ▼
                    ┌────────────┐
                    │   Redis    │  Pub/Sub across servers
                    │  Pub/Sub   │
                    └────────────┘
                           ▲
┌────────┐     ┌────────┐  │
│Client B│────►│Server 2│──┘
└────────┘     └────────┘
```

**Solutions**:
- **Sticky sessions**: load balancer routes same client to same server
- **Redis Pub/Sub**: broadcast messages across all servers
- **Dedicated WebSocket service**: use managed services (Ably, Pusher, AWS API Gateway WebSocket)

### Socket.IO

A library that wraps WebSockets with additional features:
- Automatic reconnection with exponential backoff
- Fallback to long polling if WebSocket unavailable
- Room/namespace support for organizing connections
- Built-in acknowledgment (request-response over WebSocket)
- Works with Node.js, Python, Java, and more

---

## 3. Server-Sent Events (SSE)

### What Is It?

A **unidirectional** protocol where the server pushes events to the client
over a standard HTTP connection. The client uses the `EventSource` API.

```
Client                              Server
  │                                   │
  │──── GET /events ─────────────────►│
  │     Accept: text/event-stream     │
  │                                   │
  │◄──── 200 OK ────────────────────│
  │      Content-Type: text/event-stream
  │                                   │
  │◄──── data: {"price": 150.2} ────│
  │                                   │
  │◄──── data: {"price": 151.0} ────│
  │                                   │
  │  (connection drops)               │
  │──── GET /events?lastId=42 ───────►│  (auto-reconnect with last ID)
  │◄──── data: {"price": 151.5} ────│
  │                                   │
```

### When to Use

- Live news / social media feeds
- Stock tickers and price updates
- Server-side notifications
- Build/deployment progress updates
- Any scenario where server pushes and client only listens

### SSE vs WebSocket

| Aspect                | SSE                           | WebSocket                        |
|------------------------|-------------------------------|----------------------------------|
| Direction              | Server → Client only          | Bidirectional                    |
| Protocol               | HTTP (standard)               | ws:// (upgrade from HTTP)        |
| Auto-reconnect         | Built-in                      | Manual implementation            |
| Binary data            | No (text only)                | Yes                              |
| Browser support        | All modern browsers           | All modern browsers              |
| Firewall friendliness  | Excellent (standard HTTP)     | Sometimes blocked                |
| Max connections         | 6 per domain (HTTP/1.1)       | No browser limit                 |
| Complexity              | Very simple                   | More complex                     |

**Rule of thumb**: If you only need server → client, use SSE. If you need
bidirectional, use WebSocket.

---

## 4. Long Polling

### What Is It?

The client sends a request, and the server **holds the connection open** until
it has new data to send (or a timeout occurs). Once the client receives a
response, it immediately sends another request.

```
Client                              Server
  │                                   │
  │──── GET /updates ────────────────►│
  │                                   │  (no data yet, hold...)
  │                                   │  (still waiting...)
  │                                   │  (new data arrives!)
  │◄──── 200 OK + new data ─────────│
  │                                   │
  │──── GET /updates ────────────────►│  (immediately re-request)
  │                                   │  (hold again...)
  │                                   │
  │  (timeout after 30s, no data)     │
  │◄──── 204 No Content ────────────│
  │                                   │
  │──── GET /updates ────────────────►│  (re-request)
  │                                   │
```

### Pros

- Works with any HTTP infrastructure (proxies, load balancers, CDNs)
- Simple to implement on the client side
- No special protocol support needed
- Good fallback when WebSocket is unavailable

### Cons

- Resource-intensive: each client holds a server connection open
- Latency: slight delay between data availability and delivery
- Server must manage many held connections
- Not truly real-time (near real-time)

---

## 5. Short Polling

### What Is It?

The client sends requests at **fixed intervals** (e.g., every 5 seconds)
to check for new data.

```
Client                              Server
  │                                   │
  │──── GET /updates ────────────────►│
  │◄──── 200 (no new data) ─────────│
  │                                   │
  │  (wait 5 seconds)                 │
  │                                   │
  │──── GET /updates ────────────────►│
  │◄──── 200 (no new data) ─────────│
  │                                   │
  │  (wait 5 seconds)                 │
  │                                   │
  │──── GET /updates ────────────────►│
  │◄──── 200 + new data ────────────│  (finally!)
  │                                   │
```

### When Acceptable

- Low-frequency updates (weather, daily reports)
- Simple dashboards refreshing every 30–60 seconds
- Systems where slight staleness is acceptable
- Quick prototypes where simplicity matters most

### Why It's Wasteful

If you poll every 5 seconds and data changes once per minute on average,
11 out of 12 requests return nothing useful. That's **92% wasted requests**.

---

## 6. gRPC

### What Is It?

A high-performance RPC framework built on **HTTP/2** and **Protocol Buffers**
(protobuf). Developed by Google, it's designed for efficient service-to-service
communication.

### Protocol Buffers

Protobuf is a binary serialization format — smaller and faster than JSON.

```protobuf
// user.proto
syntax = "proto3";

service UserService {
  rpc GetUser (GetUserRequest) returns (User);
  rpc ListUsers (ListUsersRequest) returns (stream User);
}

message GetUserRequest {
  string id = 1;
}

message User {
  string id = 1;
  string name = 2;
  string email = 3;
  int32 age = 4;
}
```

### 4 Communication Patterns

**1. Unary (Request-Response)**
```
Client                    Server
  │── GetUser(id=123) ───►│
  │◄── User{...} ────────│
```

**2. Server Streaming**
```
Client                    Server
  │── ListUsers(filter) ──►│
  │◄── User 1 ────────────│
  │◄── User 2 ────────────│
  │◄── User 3 ────────────│
  │◄── (end of stream) ───│
```

**3. Client Streaming**
```
Client                    Server
  │── Location 1 ─────────►│
  │── Location 2 ─────────►│
  │── Location 3 ─────────►│
  │── (end) ──────────────►│
  │◄── RouteResult{...} ──│
```

**4. Bidirectional Streaming**
```
Client                    Server
  │── Message ────────────►│
  │◄── Response ──────────│
  │── Message ────────────►│
  │── Message ────────────►│
  │◄── Response ──────────│
  │◄── Response ──────────│
```

### When to Use

- **Microservice-to-microservice** communication (internal APIs)
- **Low-latency** requirements (binary protocol, HTTP/2)
- **Streaming** data (real-time feeds, large dataset transfers)
- **Polyglot services** (auto-generated clients for many languages)

### gRPC vs REST

| Aspect              | gRPC                             | REST                              |
|----------------------|----------------------------------|-----------------------------------|
| Protocol             | HTTP/2                           | HTTP/1.1 or HTTP/2               |
| Data format          | Protobuf (binary)                | JSON (text)                      |
| Contract             | .proto file (strict)             | OpenAPI/Swagger (optional)       |
| Streaming            | Native (4 patterns)              | Not native (SSE, WebSocket)      |
| Browser support      | Limited (needs grpc-web proxy)   | Universal                        |
| Code generation      | Built-in (many languages)        | Optional tooling                 |
| Payload size         | Small (binary)                   | Larger (text + keys)             |
| Human readability    | Not readable (binary)            | Easy to read/debug (JSON)        |
| Tooling              | Specialized (grpcurl, Bloom)     | Universal (curl, Postman)        |
| Performance          | Higher                           | Lower (but often sufficient)     |
| Learning curve       | Steeper                          | Gentle                           |

---

## 7. GraphQL

### What Is It?

A **query language for APIs** where the client specifies exactly what data
it needs. Developed by Facebook (2015), it provides a single endpoint that
serves flexible queries.

### The Problem It Solves

**REST over-fetching**:
```
GET /users/123
→ Returns ALL fields: id, name, email, address, phone, avatar, bio, ...
  (but you only needed name and email)
```

**REST under-fetching**:
```
GET /users/123        → user data
GET /users/123/posts  → user's posts (separate request)
GET /posts/456/comments → post comments (another request!)
  (3 round trips for one view)
```

**GraphQL**:
```graphql
query {
  user(id: "123") {
    name
    email
    posts(limit: 5) {
      title
      comments {
        text
        author { name }
      }
    }
  }
}
→ Single request, exact data needed, no more, no less
```

### Core Concepts

- **Schema**: defines types and relationships (strongly typed)
- **Queries**: read data
- **Mutations**: write/modify data
- **Subscriptions**: real-time updates (over WebSocket)
- **Resolvers**: functions that fetch data for each field

### When to Use

- Complex frontends needing flexible data (dashboards, social feeds)
- Mobile apps where bandwidth savings matter
- Multiple clients consuming same API with different data needs
- Rapid frontend development (backend schema, frontend queries)

### When NOT to Use

- Simple CRUD APIs with fixed data shapes
- File uploads (awkward in GraphQL)
- Caching-heavy systems (REST has simpler HTTP caching)

### GraphQL vs REST

| Aspect               | GraphQL                          | REST                              |
|------------------------|----------------------------------|-----------------------------------|
| Endpoints              | Single (/graphql)                | Multiple (/users, /posts, etc.)  |
| Data fetching          | Client specifies shape           | Server determines shape          |
| Over-fetching          | Eliminated                       | Common                           |
| Under-fetching         | Eliminated                       | Common (multiple round trips)    |
| Caching                | Complex (POST requests)          | Simple (HTTP caching, ETags)     |
| Versioning             | Not needed (add fields)          | URL or header versioning         |
| File upload            | Awkward (multipart spec)         | Native (multipart/form-data)     |
| Error handling         | 200 OK with errors in body       | HTTP status codes                |
| Learning curve         | Moderate                         | Low                              |
| Tooling                | Apollo, Relay, GraphiQL          | curl, Postman, universal         |
| N+1 problem            | Common (needs DataLoader)        | Less common                      |

---

## 8. Message Protocols

### AMQP (Advanced Message Queuing Protocol)

Used by **RabbitMQ** and other enterprise message brokers.

```
┌──────────┐     ┌──────────────────────────────────┐     ┌──────────┐
│ Producer │────►│         RabbitMQ Broker           │────►│ Consumer │
└──────────┘     │                                   │     └──────────┘
                 │  Exchange ──► Binding ──► Queue    │
                 │                                   │     ┌──────────┐
                 │  Types:                           │────►│ Consumer │
                 │  - Direct (routing key match)     │     └──────────┘
                 │  - Fanout (broadcast to all)      │
                 │  - Topic  (pattern matching)      │
                 │  - Headers (header matching)      │
                 └──────────────────────────────────┘
```

**Key features**:
- Message acknowledgments (at-least-once delivery)
- Message persistence (survives broker restart)
- Dead letter exchanges for failed messages
- Priority queues
- Routing flexibility via exchange types

### MQTT (Message Queuing Telemetry Transport)

Lightweight protocol designed for **IoT** and constrained devices.

```
┌──────────┐                              ┌──────────┐
│  Sensor  │──── PUBLISH ────────────────►│  MQTT    │
│ (temp)   │     topic: home/temp         │  Broker  │
└──────────┘     payload: 22.5°C          │          │
                                          │          │
┌──────────┐                              │          │
│  Phone   │◄─── DELIVER ────────────────│          │
│  App     │     (subscribed to           │          │
└──────────┘      home/temp)              └──────────┘
```

**Key features**:
- Extremely lightweight (2-byte minimum header)
- 3 QoS levels: 0 (at most once), 1 (at least once), 2 (exactly once)
- Last Will and Testament (notify when client disconnects)
- Retained messages (new subscribers get last known value)
- Ideal for battery-powered devices and low-bandwidth networks

### AMQP vs MQTT Comparison

| Aspect              | AMQP (RabbitMQ)                | MQTT                             |
|----------------------|--------------------------------|----------------------------------|
| Designed for         | Enterprise messaging           | IoT / constrained devices        |
| Header overhead      | Larger                         | Minimal (2 bytes)                |
| QoS levels           | Acknowledgment-based           | 3 explicit levels (0, 1, 2)     |
| Routing              | Flexible (exchanges, bindings) | Topic-based only                 |
| Connection           | TCP                            | TCP (or WebSocket)               |
| Payload format       | Any                            | Any (typically JSON or binary)   |
| Broker examples      | RabbitMQ, ActiveMQ             | Mosquitto, HiveMQ, EMQX         |
| Best for             | Microservice communication     | Sensors, mobile, edge devices    |

---

## 9. DNS (Domain Name System)

### What Is It?

The DNS translates **human-readable domain names** (google.com) into
**IP addresses** (142.250.80.46) that computers use to route traffic.

### Hierarchical Resolution

```
User types: www.example.com

Browser                                    DNS Infrastructure
  │                                          │
  │  1. Check browser cache                  │
  │  2. Check OS cache                       │
  │  3. Query recursive resolver             │
  │──── "www.example.com?" ──────────────────►│ Recursive Resolver
  │                                          │ (ISP or 8.8.8.8)
  │                                          │
  │                                          │──► Root DNS Server (.)
  │                                          │◄── "Ask .com TLD server"
  │                                          │
  │                                          │──► TLD Server (.com)
  │                                          │◄── "Ask ns1.example.com"
  │                                          │
  │                                          │──► Authoritative Server
  │                                          │    (ns1.example.com)
  │                                          │◄── "A record: 93.184.216.34"
  │                                          │
  │◄──── "93.184.216.34" ──────────────────│
  │                                          │
  │──── TCP connection to 93.184.216.34 ───►│ Web Server
```

### DNS Record Types

| Record | Purpose                                      | Example                          |
|--------|----------------------------------------------|----------------------------------|
| A      | Maps domain to IPv4 address                  | example.com → 93.184.216.34     |
| AAAA   | Maps domain to IPv6 address                  | example.com → 2606:2800:...     |
| CNAME  | Alias pointing to another domain             | www.example.com → example.com   |
| MX     | Mail server for the domain                   | example.com → mail.example.com  |
| NS     | Authoritative name server for the domain     | example.com → ns1.example.com   |
| TXT    | Arbitrary text (SPF, DKIM, verification)     | "v=spf1 include:_spf.google..." |
| SRV    | Service location (host + port)               | _sip._tcp.example.com           |
| PTR    | Reverse DNS (IP to domain)                   | 34.216.184.93 → example.com     |
| SOA    | Start of Authority (zone metadata)           | Primary NS, admin email, serial |
| CAA    | Certificate Authority Authorization          | Which CAs can issue certs       |

### DNS Caching

Caching occurs at **every level** to reduce lookup latency:

```
┌──────────────┐   ┌──────────┐   ┌────────────┐   ┌──────────────┐
│   Browser    │──►│    OS     │──►│ Recursive  │──►│Authoritative │
│   Cache      │   │   Cache   │   │  Resolver  │   │   Server     │
│ (seconds)    │   │ (minutes) │   │   Cache    │   │ (source of   │
│              │   │           │   │ (hours)    │   │  truth)      │
└──────────────┘   └──────────┘   └────────────┘   └──────────────┘
```

### TTL (Time to Live)

Each DNS record has a **TTL** value (in seconds) that controls how long
resolvers and clients cache the record.

| TTL Value   | Duration  | Use Case                                       |
|-------------|-----------|------------------------------------------------|
| 60          | 1 min     | Failover, frequently changing IPs              |
| 300         | 5 min     | Active DNS management, CDN switching           |
| 3600        | 1 hour    | Standard web services                          |
| 86400       | 24 hours  | Stable services, rarely changing               |

**Trade-off**: Lower TTL = faster failover but more DNS queries.
Higher TTL = better caching but slower propagation of changes.

### DNS-Based Load Balancing

**Round-Robin DNS**: Return multiple A records; clients pick one.

```
Query: api.example.com

Response (rotated each query):
  api.example.com → 10.0.1.1    (Server A)
  api.example.com → 10.0.1.2    (Server B)
  api.example.com → 10.0.1.3    (Server C)
```

**Limitations**:
- No health checking (still returns dead servers)
- No awareness of server load
- Clients may cache and always use the same IP
- Not a replacement for proper load balancers

**Better alternatives**: Use DNS for geographic routing (Route 53 latency-based,
GeoDNS) + hardware/software load balancers for server-level distribution.

---

## 10. Protocol Selection Guide

### Decision Table

| Use Case                              | Recommended Protocol            | Why                                      |
|---------------------------------------|--------------------------------|------------------------------------------|
| Public API for web/mobile             | REST (HTTP/JSON)               | Universal, well-understood, cacheable    |
| Real-time bidirectional               | WebSocket                      | Full-duplex, low latency                 |
| Server push (notifications)           | SSE                            | Simple, auto-reconnect, HTTP-native      |
| Internal microservice calls           | gRPC                           | High performance, streaming, typed       |
| Complex frontend data needs           | GraphQL                        | Flexible queries, single endpoint        |
| IoT device communication             | MQTT                           | Lightweight, low bandwidth               |
| Async task processing                 | AMQP (RabbitMQ)                | Reliable delivery, routing, persistence  |
| Event streaming / log aggregation     | Kafka (custom protocol)        | High throughput, replay, ordering        |
| Simple, low-frequency updates         | Short Polling                  | Dead simple, works everywhere            |
| Near real-time, no WebSocket support  | Long Polling                   | Works through firewalls/proxies          |
| File transfer                         | HTTP (multipart)               | Standard, well-supported                 |
| Video/audio streaming                 | WebRTC / HLS / DASH            | Optimized for media                      |

### Quick Reference: Real-Time Communication

```
Need bidirectional?
  │
  ├── Yes ──► WebSocket
  │             (chat, games, collaboration)
  │
  └── No ──► Server push only?
               │
               ├── Yes ──► SSE
               │             (notifications, feeds)
               │
               └── No ──► How frequent are updates?
                            │
                            ├── Frequent ──► Long Polling
                            │                 (fallback option)
                            │
                            └── Infrequent ──► Short Polling
                                               (simplest)
```

### Quick Reference: API Style

```
Who is the consumer?
  │
  ├── External / Public ──► REST
  │                          (universal, documented, cacheable)
  │
  ├── Internal services ──► gRPC
  │                          (fast, typed, streaming)
  │
  └── Complex frontend ──► GraphQL
                            (flexible queries, single endpoint)
```

### Protocol Overhead Comparison

| Protocol        | Connection Setup  | Per-Message Overhead | Suitable Volume |
|-----------------|-------------------|----------------------|-----------------|
| HTTP/1.1        | TCP + TLS (3 RTT) | ~800 bytes headers   | Low-Medium      |
| HTTP/2          | TCP + TLS (2 RTT) | ~20 bytes (HPACK)    | Medium-High     |
| WebSocket       | HTTP upgrade (1x)  | 2-14 bytes frame     | Very High       |
| gRPC            | HTTP/2 (shared)    | ~5 bytes protobuf    | Very High       |
| MQTT            | TCP (1x)           | 2 bytes minimum      | Very High       |
| SSE             | HTTP (1x)          | ~50 bytes text       | Medium          |

---

## Key Takeaways

1. **HTTP/REST** is the default for external APIs — simple, cacheable, universal
2. **WebSocket** for bidirectional real-time; **SSE** for server-push only
3. **gRPC** wins for internal service-to-service communication (perf + types)
4. **GraphQL** shines when multiple clients need different data shapes
5. **Long/Short Polling** are fallbacks, not first choices
6. **MQTT** for IoT, **AMQP** for enterprise messaging
7. **DNS** is the invisible backbone — understand TTL and record types
8. **HTTP/3 (QUIC)** is the future — eliminates head-of-line blocking
9. Choose based on requirements: latency, direction, payload, compatibility
10. Protocols are often **combined** — REST for APIs, WebSocket for real-time, gRPC internally

---
