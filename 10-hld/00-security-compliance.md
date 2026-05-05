# Security and Compliance in System Design

This reference covers security and compliance topics that frequently arise in
system design interviews, especially at senior levels. Security is not a
separate concern — it should be woven into every layer of your design.

---

## 1. Authentication and Authorization

### AuthN vs AuthZ

| Aspect           | Authentication (AuthN)             | Authorization (AuthZ)              |
|------------------|------------------------------------|------------------------------------|
| Question         | "Who are you?"                     | "What can you do?"                 |
| Timing           | Happens first                      | Happens after AuthN                |
| Mechanism        | Password, token, biometric, cert   | Roles, policies, ACLs             |
| Failure response | 401 Unauthorized                   | 403 Forbidden                      |
| Example          | Login with username/password       | User X can read but not write      |
| Changes          | Rarely (credentials rotate)        | Often (permissions change)         |

### OAuth 2.0 / OIDC — Authorization Code Flow

This is the standard flow for web applications where a user logs in via a
third-party identity provider (Google, Okta, etc.).

```
  ┌──────────┐                                    ┌──────────────┐
  │          │  1. User clicks "Login"            │              │
  │  Browser │───────────────────────────────────▶│  Auth Server │
  │          │     (redirect to /authorize)       │  (IdP)       │
  │          │                                    │              │
  │          │  2. User enters credentials        │              │
  │          │◀───────────────────────────────────│              │
  │          │     (redirect back with auth code) │              │
  └────┬─────┘                                    └──────┬───────┘
       │                                                 │
       │ 3. Send auth code                               │
       ▼                                                 │
  ┌──────────┐                                           │
  │          │  4. Exchange code for tokens               │
  │  Backend │───────────────────────────────────────────▶│
  │  Server  │                                           │
  │          │  5. Receive access_token + id_token        │
  │          │◀──────────────────────────────────────────│
  │          │                                           │
  │          │  6. Use access_token to call APIs          │
  └──────────┘                                           │

  Tokens received:
  - access_token: short-lived (15min), used to call APIs
  - refresh_token: long-lived (days), used to get new access_token
  - id_token (OIDC): contains user identity claims
```

**Client Credentials Flow** (service-to-service, no user involved):

```
  ┌──────────┐                           ┌──────────────┐
  │ Service A│  1. POST /token           │  Auth Server │
  │          │     client_id + secret    │              │
  │          │──────────────────────────▶│              │
  │          │                           │              │
  │          │  2. access_token          │              │
  │          │◀─────────────────────────│              │
  │          │                           └──────────────┘
  │          │
  │          │  3. Call Service B with access_token
  │          │──────────────────────────▶ Service B
  └──────────┘
```

### JWT Structure

```
  Header              Payload                Signature
  ┌──────────┐       ┌───────────────────┐   ┌─────────────────┐
  │{         │       │{                  │   │ HMACSHA256(     │
  │ "alg":   │   .   │ "sub": "user123", │ . │   base64(hdr) + │
  │  "RS256", │       │ "role": "admin",  │   │   "." +         │
  │ "typ":   │       │ "exp": 171234567, │   │   base64(payload│
  │  "JWT"   │       │ "iss": "auth.co"  │   │   ), secret     │
  │}         │       │}                  │   │ )               │
  └──────────┘       └───────────────────┘   └─────────────────┘

  eyJhbGci...  .  eyJzdWIi...  .  SflKxwRJ...
```

**JWT Pros and Cons:**

| Pros                                    | Cons                                     |
|-----------------------------------------|------------------------------------------|
| Stateless — no server-side session store| Cannot be revoked before expiry          |
| Contains claims — reduces DB lookups    | Payload is readable (base64, not encrypted)|
| Works across services / domains         | Size grows with claims (header bloat)    |
| Standard, widely supported              | Clock skew can cause validation issues   |

**When NOT to use JWT:**
- When you need instant revocation (use opaque tokens + token store instead)
- When token payload would be very large
- When you need to track active sessions server-side
- For long-lived sessions (use server-side sessions + cookies)

### RBAC vs ABAC

```
  RBAC (Role-Based Access Control):
  ┌─────────────────────────────────────────────────────────┐
  │  User ──has──▶ Role ──has──▶ Permissions                │
  │                                                         │
  │  Example:                                               │
  │  Alice ──▶ "editor"  ──▶ [read, write, publish]         │
  │  Bob   ──▶ "viewer"  ──▶ [read]                         │
  │  Carol ──▶ "admin"   ──▶ [read, write, publish, delete] │
  │                                                         │
  │  Simple, easy to audit, works for most applications     │
  └─────────────────────────────────────────────────────────┘

  ABAC (Attribute-Based Access Control):
  ┌─────────────────────────────────────────────────────────┐
  │  Policy evaluates ATTRIBUTES of:                        │
  │  - Subject (user department, clearance level)           │
  │  - Resource (classification, owner)                     │
  │  - Action (read, write, delete)                         │
  │  - Environment (time of day, IP address)                │
  │                                                         │
  │  Example policy:                                        │
  │  "Allow if user.department == resource.department       │
  │   AND user.clearance >= resource.classification          │
  │   AND time.hour BETWEEN 9 AND 17"                       │
  │                                                         │
  │  Powerful but complex, harder to audit and debug        │
  └─────────────────────────────────────────────────────────┘
```

| Criteria       | RBAC                    | ABAC                           |
|----------------|-------------------------|--------------------------------|
| Complexity     | Low                     | High                           |
| Granularity    | Coarse (role-level)     | Fine (attribute-level)         |
| Auditability   | Easy                    | Harder                         |
| Flexibility    | Limited                 | Very flexible                  |
| Best for       | Most web apps           | Healthcare, gov, multi-tenant  |
| Example tools  | Casbin, Keycloak        | OPA, XACML, Cedar              |

### Service-to-Service Auth

```
  ┌──────────────────────────────────────────────────────────────┐
  │                                                              │
  │  1. mTLS (Mutual TLS)                                       │
  │     Both client and server present certificates              │
  │     ┌─────────┐  client cert  ┌─────────┐                   │
  │     │ Svc A   │──────────────▶│ Svc B   │                   │
  │     │         │◀──────────────│         │                   │
  │     └─────────┘  server cert  └─────────┘                   │
  │     Managed by service mesh (Istio, Linkerd)                 │
  │     Certs rotated automatically                              │
  │                                                              │
  │  2. JWT Propagation                                          │
  │     User's JWT passed along the call chain                   │
  │     Client → API GW → Svc A → Svc B                         │
  │     Each service validates the JWT                           │
  │     Pro: preserves user identity context                     │
  │     Con: token might expire mid-chain for long operations    │
  │                                                              │
  │  3. Service Accounts                                         │
  │     Each service has its own credentials                     │
  │     Uses client credentials OAuth flow                       │
  │     Tokens are service-scoped, not user-scoped               │
  └──────────────────────────────────────────────────────────────┘
```

### Session Management

```
  ┌────────────────────────────────────────────────────────────────┐
  │  Approach       │ Storage    │ Scalability │ Revocation       │
  │  ───────────────┼────────────┼─────────────┼───────────────── │
  │  Server session │ Redis/DB   │ Need shared │ Instant          │
  │  + cookie       │            │ session     │ (delete session) │
  │                 │            │ store       │                  │
  │  ───────────────┼────────────┼─────────────┼───────────────── │
  │  JWT in cookie  │ None       │ Stateless,  │ Hard (wait for   │
  │  or header      │ (client)   │ scales well │ expiry or use    │
  │                 │            │             │ blocklist)       │
  │  ───────────────┼────────────┼─────────────┼───────────────── │
  │  Hybrid: short  │ Redis for  │ Good — few  │ Don't renew      │
  │  JWT + refresh  │ refresh    │ lookups     │ refresh token    │
  │  token in DB    │ tokens     │             │ = effective      │
  │                 │            │             │ revocation       │
  └────────────────────────────────────────────────────────────────┘
```

---

## 2. Data Security

### Encryption at Rest

```
  ┌──────────────────────────────────────────────────────────┐
  │  Full-Disk Encryption (FDE)                              │
  │  ┌────────────────────────────────────┐                  │
  │  │ Encrypted Volume                   │                  │
  │  │  ┌──────┐ ┌──────┐ ┌──────┐       │                  │
  │  │  │File A│ │File B│ │DB    │       │                  │
  │  │  └──────┘ └──────┘ └──────┘       │                  │
  │  │  All data encrypted with AES-256   │                  │
  │  └────────────────────────────────────┘                  │
  │  Good for: stolen disk protection                        │
  │  Not enough for: protecting data from DB compromises     │
  │                                                          │
  │  Column-Level Encryption                                 │
  │  ┌────────────────────────────────────┐                  │
  │  │ users table                        │                  │
  │  │ ┌──────┬────────┬────────────────┐ │                  │
  │  │ │ id   │ name   │ ssn (encrypted)│ │                  │
  │  │ │ 1    │ Alice  │ aX8k...j2=     │ │                  │
  │  │ │ 2    │ Bob    │ pQ3m...f7=     │ │                  │
  │  │ └──────┴────────┴────────────────┘ │                  │
  │  │  Only sensitive columns encrypted   │                  │
  │  └────────────────────────────────────┘                  │
  │  Good for: PCI DSS compliance, protecting PII            │
  │  Trade-off: cannot query encrypted columns directly      │
  └──────────────────────────────────────────────────────────┘
```

### Encryption in Transit

```
  ┌──────────┐         TLS 1.3          ┌──────────┐
  │  Client  │◀════════════════════════▶│  Server  │
  └──────────┘   encrypted channel      └──────────┘

  TLS 1.3 Handshake (simplified):
  ┌──────────┐                          ┌──────────┐
  │  Client  │── ClientHello ──────────▶│  Server  │
  │          │   (supported ciphers,    │          │
  │          │    key share)            │          │
  │          │                          │          │
  │          │◀── ServerHello ─────────│          │
  │          │   (chosen cipher,       │          │
  │          │    key share, cert)     │          │
  │          │                          │          │
  │          │   1-RTT handshake!       │          │
  │          │   (TLS 1.2 was 2-RTT)    │          │
  └──────────┘                          └──────────┘

  Certificate management:
  - Use Let's Encrypt for public certs (auto-renewal)
  - Use internal CA (Vault PKI) for service-to-service
  - Monitor cert expiry — expired certs cause outages
```

### Key Management and Envelope Encryption

```
  Envelope Encryption:
  ┌────────────────────────────────────────────────────────┐
  │                                                        │
  │  ┌─────────────┐                                       │
  │  │ Master Key  │  Stored in KMS (AWS KMS, Vault)       │
  │  │ (KEK)       │  Never leaves KMS                     │
  │  └──────┬──────┘                                       │
  │         │ encrypts                                     │
  │         ▼                                              │
  │  ┌─────────────┐                                       │
  │  │ Data Key    │  Generated per object / per table     │
  │  │ (DEK)       │  Encrypted copy stored with data      │
  │  └──────┬──────┘                                       │
  │         │ encrypts                                     │
  │         ▼                                              │
  │  ┌─────────────┐                                       │
  │  │ Actual Data │                                       │
  │  └─────────────┘                                       │
  │                                                        │
  │  Why: You only send the small DEK to KMS for           │
  │  decrypt, not the entire data blob. Faster and safer.  │
  └────────────────────────────────────────────────────────┘

  Key Rotation:
  - Rotate master keys periodically (90 days)
  - Re-encrypt DEKs with new master key
  - No need to re-encrypt all data (just the DEKs)
```

### Secrets Management

```
  BAD: Secrets in code or env files
  ┌──────────────────────────────────────────┐
  │  DB_PASSWORD=hunter2                     │  ← in .env
  │  api_key = "sk-abc123"                   │  ← in code
  │  Committed to git = leaked forever       │
  └──────────────────────────────────────────┘

  GOOD: Secrets in a vault
  ┌────────────────────────────────────────────────────────┐
  │                                                        │
  │  ┌──────────┐    ┌───────────────┐    ┌──────────┐    │
  │  │ Service  │───▶│ Secrets       │───▶│ Secret   │    │
  │  │          │    │ Manager       │    │ Store    │    │
  │  │ (needs   │    │ (Vault, AWS   │    │ (encryp- │    │
  │  │  DB pass)│    │  Secrets Mgr) │    │  ted)    │    │
  │  └──────────┘    └───────────────┘    └──────────┘    │
  │                                                        │
  │  Features:                                             │
  │  - Access control: which service can read which secret │
  │  - Audit log: who accessed what, when                  │
  │  - Automatic rotation                                  │
  │  - Dynamic secrets: generate DB creds on demand        │
  │  - Lease-based: secrets expire, must be renewed        │
  └────────────────────────────────────────────────────────┘
```

### Tokenization and Data Masking

```
  Tokenization (for PCI DSS):
  ┌──────────────────────────────────────────────────────┐
  │  Original:  4111-1111-1111-1111                      │
  │  Token:     tok_a8f3k2m9                             │
  │                                                      │
  │  Token vault maps tok_a8f3k2m9 → real card number    │
  │  Application only stores token                       │
  │  Only payment processor has real number              │
  │                                                      │
  │  Benefit: reduces PCI DSS scope — most services      │
  │  never touch real card data                          │
  └──────────────────────────────────────────────────────┘

  Data Masking:
  ┌──────────────────────────────────────────────────────┐
  │  Full SSN:     123-45-6789                           │
  │  Masked:       ***-**-6789                           │
  │                                                      │
  │  Full card:    4111-1111-1111-1111                    │
  │  Masked:       ****-****-****-1111                    │
  │                                                      │
  │  Full email:   alice@example.com                      │
  │  Masked:       a****@example.com                      │
  │                                                      │
  │  Use in: customer support UIs, logs, analytics       │
  │  Rule: mask by default, unmask only with privilege    │
  └──────────────────────────────────────────────────────┘
```

---

## 3. Application Security

### Input Validation and Output Encoding

```
  XSS Attack:
  ┌──────────────────────────────────────────────────────────┐
  │  User submits:  <script>steal(document.cookie)</script>  │
  │                                                          │
  │  Without encoding:                                       │
  │  Page renders: <script>steal(document.cookie)</script>   │
  │  → Script executes! Cookies stolen!                      │
  │                                                          │
  │  With output encoding:                                   │
  │  Page renders: &lt;script&gt;steal(...)&lt;/script&gt;   │
  │  → Displayed as text, not executed                       │
  └──────────────────────────────────────────────────────────┘

  Defense layers:
  1. Input validation: reject unexpected characters
  2. Output encoding: escape HTML/JS/URL contexts
  3. Content-Security-Policy header: restrict script sources
  4. HttpOnly cookies: JS cannot access session cookie
```

### SQL Injection Prevention

```
  VULNERABLE:
  ┌──────────────────────────────────────────────────────────┐
  │  query = "SELECT * FROM users WHERE id = " + user_input │
  │                                                          │
  │  Input: "1; DROP TABLE users; --"                        │
  │  Result: SELECT * FROM users WHERE id = 1;               │
  │          DROP TABLE users; --                             │
  │          → TABLE DELETED                                  │
  └──────────────────────────────────────────────────────────┘

  SAFE (parameterized query):
  ┌──────────────────────────────────────────────────────────┐
  │  query = "SELECT * FROM users WHERE id = ?"              │
  │  params = [user_input]                                   │
  │                                                          │
  │  Input: "1; DROP TABLE users; --"                        │
  │  Result: looks for id literally equal to                 │
  │          "1; DROP TABLE users; --"                        │
  │          → No injection, no results, safe                │
  └──────────────────────────────────────────────────────────┘
```

### SSRF (Server-Side Request Forgery)

```
  ┌──────────────────────────────────────────────────────────┐
  │  Attack: User submits URL to server for processing       │
  │                                                          │
  │  POST /fetch-image                                       │
  │  {"url": "http://169.254.169.254/meta-data/iam/creds"}   │
  │                                                          │
  │  Server fetches URL → retrieves cloud instance           │
  │  metadata → attacker gets AWS credentials                │
  │                                                          │
  │  Prevention:                                             │
  │  - Allowlist of permitted domains/IPs                    │
  │  - Block private IP ranges (10.x, 172.16.x, 169.254.x)  │
  │  - Use a dedicated egress proxy                          │
  │  - Disable HTTP redirects or validate redirect targets   │
  └──────────────────────────────────────────────────────────┘
```

### Rate Limiting

```
  ┌─────────────────────────────────────────────────────────┐
  │  Algorithms:                                            │
  │                                                         │
  │  Token Bucket:                                          │
  │  - Bucket holds N tokens, refills at rate R             │
  │  - Each request consumes 1 token                        │
  │  - If empty → reject (429 Too Many Requests)            │
  │                                                         │
  │  Sliding Window:                                        │
  │  - Count requests in rolling time window                │
  │  - More accurate than fixed window                      │
  │                                                         │
  │  Rate limit by:                                         │
  │  - IP address (unauthenticated)                         │
  │  - User ID / API key (authenticated)                    │
  │  - Endpoint (protect expensive operations)              │
  │                                                         │
  │  Response headers:                                      │
  │  X-RateLimit-Limit: 100                                 │
  │  X-RateLimit-Remaining: 23                              │
  │  X-RateLimit-Reset: 1705334400                          │
  │  Retry-After: 30                                        │
  └─────────────────────────────────────────────────────────┘
```

### Audit Trails

```
  ┌──────────────────────────────────────────────────────────────┐
  │  Immutable Audit Log Entry:                                  │
  │  {                                                           │
  │    "timestamp": "2025-01-15T10:30:00Z",                      │
  │    "actor": "user:alice@corp.com",                            │
  │    "action": "delete",                                       │
  │    "resource": "document:12345",                              │
  │    "source_ip": "10.0.0.5",                                  │
  │    "result": "success",                                      │
  │    "prev_hash": "a3f8c2..."   ← tamper-evident chain        │
  │  }                                                           │
  │                                                              │
  │  Properties:                                                 │
  │  - Append-only: never update or delete entries               │
  │  - Write to separate storage with restricted access          │
  │  - Hash chain or merkle tree for tamper detection            │
  │  - Retain for compliance period (7 years for financial)      │
  │  - Separate from application logs                            │
  └──────────────────────────────────────────────────────────────┘
```

### CORS and CSP Headers

```
  CORS (Cross-Origin Resource Sharing):
  ┌──────────────────────────────────────────────────────────┐
  │  Browser at app.example.com wants to call api.other.com  │
  │                                                          │
  │  Preflight request:                                      │
  │  OPTIONS /api/data                                       │
  │  Origin: https://app.example.com                         │
  │                                                          │
  │  Server response:                                        │
  │  Access-Control-Allow-Origin: https://app.example.com    │
  │  Access-Control-Allow-Methods: GET, POST                 │
  │  Access-Control-Allow-Headers: Authorization             │
  │                                                          │
  │  NEVER use: Access-Control-Allow-Origin: *               │
  │  (unless it's a truly public API)                        │
  └──────────────────────────────────────────────────────────┘

  CSP (Content-Security-Policy):
  ┌──────────────────────────────────────────────────────────┐
  │  Content-Security-Policy:                                │
  │    default-src 'self';                                   │
  │    script-src 'self' https://cdn.example.com;            │
  │    style-src 'self' 'unsafe-inline';                     │
  │    img-src *;                                            │
  │    connect-src 'self' https://api.example.com;           │
  │                                                          │
  │  Prevents: XSS, clickjacking, data injection             │
  │  Restricts where scripts, styles, images can load from   │
  └──────────────────────────────────────────────────────────┘
```

---

## 4. Compliance Topics

### Data Residency

```
  ┌────────────────────────────────────────────────────────────┐
  │  Some jurisdictions require data to stay within borders:   │
  │                                                            │
  │  ┌──────────┐  EU user data    ┌──────────┐               │
  │  │  EU User │ ───────────────▶ │ EU Data  │               │
  │  └──────────┘  must stay in EU │ Center   │               │
  │                                └──────────┘               │
  │                                                            │
  │  ┌──────────┐  ✗ NOT allowed   ┌──────────┐               │
  │  │  EU User │ ──────────────▶  │ US Data  │               │
  │  └──────────┘                  │ Center   │               │
  │                                └──────────┘               │
  │                                                            │
  │  Implementation:                                           │
  │  - Route by user geography (GeoDNS)                        │
  │  - Separate DB clusters per region                         │
  │  - No cross-region replication of PII                      │
  │  - Metadata may be centralized if anonymized               │
  └────────────────────────────────────────────────────────────┘
```

### PII Handling

```
  ┌──────────────────────────────────────────────────────────┐
  │  PII (Personally Identifiable Information):              │
  │  - Direct: name, email, SSN, phone number                │
  │  - Indirect: IP address, device ID, location data        │
  │  - Sensitive: health records, financial data, biometrics │
  │                                                          │
  │  Principles:                                             │
  │  1. Identification: know where PII lives in your system  │
  │  2. Minimization: only collect what you need             │
  │  3. Pseudonymization: replace identifiers with tokens    │
  │  4. Access control: limit who can see PII                │
  │  5. Encryption: encrypt PII at rest and in transit       │
  │  6. Retention: delete PII when no longer needed          │
  └──────────────────────────────────────────────────────────┘
```

### GDPR Key Requirements

| Right               | System Implication                                    |
|----------------------|-------------------------------------------------------|
| Right to deletion    | Must delete all user data on request (all services)   |
| Data portability     | Export user data in machine-readable format (JSON/CSV) |
| Consent management   | Record what user consented to, allow withdrawal       |
| Data breach notify   | Notify authority within 72 hours of breach            |
| Privacy by design    | Build privacy into architecture from the start        |

```
  GDPR Deletion Pipeline:
  ┌──────────┐    ┌────────────┐    ┌────────────┐    ┌──────────┐
  │ User     │───▶│ Deletion   │───▶│ Fan-out to │───▶│ Verify   │
  │ requests │    │ Service    │    │ all data   │    │ deletion │
  │ deletion │    │ (validate, │    │ stores     │    │ complete │
  └──────────┘    │  audit)    │    │            │    └──────────┘
                  └────────────┘    │ - User DB  │
                                    │ - Analytics│
                                    │ - Logs     │
                                    │ - Backups  │ ← hardest part
                                    │ - Caches   │
                                    │ - CDN      │
                                    └────────────┘
```

### SOC2 / ISO 27001

```
  ┌──────────────────────────────────────────────────────────┐
  │  SOC2 Trust Service Criteria:                            │
  │  1. Security (required)     - access controls, firewalls │
  │  2. Availability            - uptime, DR plans           │
  │  3. Processing Integrity    - data processed correctly   │
  │  4. Confidentiality         - data protection            │
  │  5. Privacy                 - PII handling               │
  │                                                          │
  │  System design relevance:                                │
  │  - Audit logging is mandatory                            │
  │  - Access reviews must be periodic                       │
  │  - Encryption at rest and in transit                     │
  │  - Incident response plan documented                     │
  │  - Change management process (no cowboy deploys)         │
  └──────────────────────────────────────────────────────────┘

  ISO 27001:
  - International standard for information security mgmt
  - Requires risk assessment and treatment plan
  - Annual audits for certification
  - More prescriptive than SOC2
```

### Data Classification

| Level        | Description                    | Examples                    | Controls                      |
|--------------|--------------------------------|-----------------------------|-------------------------------|
| Public       | No harm if exposed             | Marketing content, docs     | None special                  |
| Internal     | Internal use only              | Org charts, internal wikis  | Auth required                 |
| Confidential | Business-sensitive             | Revenue data, contracts     | Encryption, access control    |
| Restricted   | Regulated, severe harm if leak | PII, PCI data, health data  | Encryption, audit, DLP, vault |

### Retention and Deletion Policies

```
  ┌──────────────────────────────────────────────────────────┐
  │  Automated Data Lifecycle:                               │
  │                                                          │
  │  ┌─────────┐  30 days  ┌─────────┐  1 year  ┌────────┐  │
  │  │  Active  │─────────▶│ Archive │────────▶│ Delete │  │
  │  │  (hot)   │          │ (cold)  │         │        │  │
  │  └─────────┘           └─────────┘         └────────┘  │
  │                                                          │
  │  Rules by data type:                                     │
  │  - Session logs: 90 days then delete                     │
  │  - Transaction records: 7 years (financial regulation)   │
  │  - User PII: delete within 30 days of account closure    │
  │  - Audit logs: 3-7 years depending on jurisdiction       │
  │                                                          │
  │  Implementation: cron jobs or lifecycle policies          │
  │  (e.g., S3 lifecycle, Elasticsearch ILM)                 │
  └──────────────────────────────────────────────────────────┘
```

---

## 5. Security in System Design Interviews

### When to Bring Up Security

```
  Interview Flow:
  ┌────────────────────────────────────────────────────────────┐
  │                                                            │
  │  1. Requirements clarification                             │
  │  2. High-level design (core components)                    │
  │  3. Detailed design (data model, APIs)                     │
  │  4. Deep dive ◀── BRING UP SECURITY HERE                   │
  │     - "For authentication, I'd use OAuth 2.0 with..."      │
  │     - "Sensitive data would be encrypted at rest using..."  │
  │     - "Rate limiting at the API gateway prevents..."        │
  │  5. Trade-offs and scalability                             │
  │                                                            │
  │  Don't lead with security, but don't forget it either.     │
  │  Mentioning it shows senior-level thinking.                │
  └────────────────────────────────────────────────────────────┘
```

### Security Checklist for Interviews

```
  ┌──────────────────────────────────────────────────────────┐
  │  □ Authentication: How do users prove identity?          │
  │  □ Authorization: How are permissions enforced?          │
  │  □ Encryption in transit: TLS everywhere?                │
  │  □ Encryption at rest: sensitive columns, backups?       │
  │  □ Rate limiting: API gateway or per-service?            │
  │  □ Input validation: reject bad data early               │
  │  □ Audit logging: who did what, when?                    │
  │  □ Secrets management: no hardcoded credentials          │
  │  □ Data classification: what's PII, what's public?       │
  │  □ Compliance: GDPR deletion, data residency?            │
  └──────────────────────────────────────────────────────────┘
```

### Common Security Questions

| Question                                    | Key Points to Discuss                    |
|---------------------------------------------|------------------------------------------|
| "How do you handle user authentication?"    | OAuth 2.0/OIDC, JWT vs sessions, MFA     |
| "How do you secure service communication?"  | mTLS, service mesh, JWT propagation      |
| "How do you protect sensitive data?"        | Encryption at rest/transit, tokenization |
| "How do you prevent abuse?"                 | Rate limiting, CAPTCHA, IP blocklists    |
| "What about compliance?"                    | GDPR, data residency, audit trails       |
| "How do you handle a data breach?"          | Detection, containment, notification     |

---
