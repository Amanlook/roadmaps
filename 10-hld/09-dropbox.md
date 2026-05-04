# High-Level Design: Dropbox / Google Drive

## 1. Problem Statement

Design a cloud file storage and synchronization service like Dropbox or Google Drive that allows users to upload, download, and sync files across multiple devices. The system must handle large files efficiently, support real-time sync, and ensure data durability.

---

## 2. Functional Requirements

- Upload and download files from any device
- Automatic file sync across all user devices
- File and folder sharing with other users (view/edit permissions)
- File versioning: maintain revision history, allow rollback
- Support large files (up to 10 GB)
- Offline support: sync changes when device comes back online
- Conflict resolution when multiple devices edit the same file simultaneously
- File/folder CRUD operations (create, rename, move, delete)

## 3. Non-Functional Requirements

- **Durability**: 99.999999999% (11 nines) — no data loss, ever
- **Availability**: 99.9% uptime
- **Low Latency**: Small file uploads < 1s; sync notifications < 500ms
- **Bandwidth Efficiency**: Only transfer changed parts of a file (delta sync)
- **Consistency**: Strong consistency for metadata; eventual consistency for file propagation across devices
- **Scalability**: Support 500M users, 100M DAU

---

## 4. Capacity Estimation

### Traffic

```
Total users:          500 million
Daily active users:   100 million (DAU)
Files per user (avg): 200 files
Avg file size:        100 KB (documents, configs); some large (videos, images)

File operations per user per day: 5 (upload, edit, delete, rename, move)
Total operations/day: 100M * 5 = 500M ops/day
Write QPS: 500M / 86,400 ≈ 5,800 ops/sec
Peak:      5,800 * 3 ≈ 17,400 ops/sec

Sync notifications:  Each op notifies avg 2 devices = 11,600 notifications/sec
```

### Storage

```
Total files: 500M users * 200 files = 100 billion files

Storage per file (avg 100 KB): 100B * 100 KB = 10 PB
With 3 versions on avg:        10 PB * 3 = 30 PB
With replication (3x):         30 PB * 3 = 90 PB (raw storage needed)

Metadata per file:
  - file_id (8B) + name (256B) + size (8B) + hash (32B)
  - parent_folder (8B) + user_id (8B) + timestamps (24B)
  - permissions (50B) + version_info (50B) ≈ 450 bytes
Total metadata: 100B * 450 bytes = 45 TB
```

### Chunk Storage

```
Chunk size: 4 MB
Average file: 100 KB = 1 chunk (small files are single chunk)
Large file (1 GB): 1 GB / 4 MB = 256 chunks

Deduplication savings (estimated): 30-40% across all users
Effective storage with dedup: ~60 PB (down from 90 PB)
```

### Bandwidth

```
Upload: 5,800 ops/s * 100 KB avg = 580 MB/s
Download: ~3x uploads = 1.74 GB/s
With delta sync, actual transfer is ~20% of file size on edits
```

---

## 5. API Design

### REST APIs

```
POST /api/v1/files/upload/init
  Headers: Authorization: Bearer <token>
  Body: {
    "file_name": "report.pdf",
    "file_size": 52428800,        // 50 MB
    "parent_folder_id": "fld_123",
    "content_hash": "sha256:abc..."
  }
  Response 200: {
    "upload_id": "upl_789",
    "chunk_size": 4194304,         // 4 MB
    "chunk_count": 13,
    "already_uploaded_chunks": [1, 2, 5],  // resumable upload
    "upload_urls": [                        // pre-signed S3 URLs
      {"chunk_index": 0, "url": "https://s3.../chunk0?sig=..."},
      {"chunk_index": 3, "url": "https://s3.../chunk3?sig=..."}
    ]
  }

PUT /api/v1/files/upload/{upload_id}/chunk/{chunk_index}
  Headers: Content-Type: application/octet-stream
  Body: <binary chunk data>
  Response 200: { "chunk_index": 3, "status": "uploaded" }

POST /api/v1/files/upload/{upload_id}/complete
  Body: { "chunk_hashes": ["sha256:aaa", "sha256:bbb", ...] }
  Response 201: {
    "file_id": "file_456",
    "version": 1,
    "created_at": "2026-05-04T10:00:00Z"
  }

GET /api/v1/files/{file_id}/download?version=2
  Response 200: Redirect to pre-signed S3 URL or stream

GET /api/v1/files/{file_id}/metadata
  Response 200: {
    "file_id": "file_456",
    "name": "report.pdf",
    "size": 52428800,
    "versions": [
      {"version": 2, "modified_at": "2026-05-04T12:00:00Z", "size": 53000000},
      {"version": 1, "modified_at": "2026-05-04T10:00:00Z", "size": 52428800}
    ]
  }

GET /api/v1/folders/{folder_id}/contents?cursor=<cursor>
  Response 200: { "items": [...], "next_cursor": "..." }

POST /api/v1/files/{file_id}/share
  Body: {
    "user_email": "bob@example.com",
    "permission": "edit"            // "view" or "edit"
  }
  Response 200: { "share_id": "shr_999" }

DELETE /api/v1/files/{file_id}
  Response 204: No Content

GET /api/v1/sync/changes?cursor=<last_sync_cursor>
  Response 200: {
    "changes": [
      {"file_id": "file_456", "action": "modified", "version": 3},
      {"file_id": "file_789", "action": "deleted"}
    ],
    "cursor": "sync_cursor_new",
    "has_more": false
  }
```

---

## 6. System Architecture

```
  ┌──────────────────────────────────────────────────────────────────┐
  │                         Client Device                            │
  │                                                                  │
  │  ┌──────────────┐  ┌──────────────┐  ┌───────────────────────┐  │
  │  │  File Watcher │  │  Chunker     │  │  Local DB (SQLite)    │  │
  │  │  (inotify/    │  │              │  │  - file metadata      │  │
  │  │   FSEvents)   │──│  Split file  │  │  - chunk hashes       │  │
  │  │              │  │  into 4MB    │  │  - sync state          │  │
  │  │  Detect      │  │  chunks      │  │                       │  │
  │  │  changes     │  │  + SHA-256   │  │                       │  │
  │  └──────────────┘  └──────┬───────┘  └───────────────────────┘  │
  │                           │                                      │
  └───────────────────────────┼──────────────────────────────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │  Load Balancer    │
                    └────────┬─────────┘
                             │
          ┌──────────────────┼──────────────────────┐
          ▼                  ▼                       ▼
  ┌──────────────┐  ┌───────────────┐  ┌─────────────────────┐
  │  API Server  │  │ Block Server  │  │  Sync Service       │
  │              │  │               │  │                     │
  │  - Auth      │  │  - Receive    │  │  - Long polling /   │
  │  - Metadata  │  │    chunks     │  │    WebSocket        │
  │    CRUD      │  │  - Dedup      │  │  - Notify devices   │
  │  - Share     │  │    check      │  │    of changes       │
  │  - Versions  │  │  - Upload     │  │  - Cursor-based     │
  │              │  │    to S3      │  │    change feed       │
  └──────┬───────┘  └──────┬────────┘  └──────────┬──────────┘
         │                 │                       │
         │                 │                       │
         ▼                 ▼                       ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │                       Message Queue (Kafka)                      │
  │  Topics: file-events, sync-notifications, dedup-results          │
  └──────┬──────────────────────────────┬────────────────────────────┘
         │                              │
         ▼                              ▼
  ┌──────────────────┐    ┌──────────────────────────────────────────┐
  │  Metadata DB     │    │          Cloud Storage (S3)              │
  │  (MySQL Cluster) │    │                                          │
  │                  │    │  ┌──────────────────────────────────┐    │
  │  - files table   │    │  │  Content-Addressed Storage       │    │
  │  - chunks table  │    │  │                                  │    │
  │  - versions      │    │  │  Key = SHA-256(chunk_data)       │    │
  │  - shares        │    │  │  Value = raw chunk bytes         │    │
  │  - users         │    │  │                                  │    │
  │                  │    │  │  Same content = same key          │    │
  │  Sharded by      │    │  │  → automatic deduplication       │    │
  │  user_id         │    │  │                                  │    │
  │                  │    │  │  Replication: 3x across AZs      │    │
  └──────────────────┘    │  └──────────────────────────────────┘    │
                          └──────────────────────────────────────────┘
```

---

## 7. Chunking & Delta Sync

### File Chunking

```
Original file (20 MB):
┌──────┬──────┬──────┬──────┬──────┐
│ C1   │ C2   │ C3   │ C4   │ C5   │  (5 chunks × 4 MB)
│ 4MB  │ 4MB  │ 4MB  │ 4MB  │ 4MB  │
└──────┴──────┴──────┴──────┴──────┘

Each chunk: SHA-256 hash computed
  C1 → hash_aaa
  C2 → hash_bbb
  C3 → hash_ccc
  C4 → hash_ddd
  C5 → hash_eee
```

### Delta Sync (Only Upload Changed Chunks)

```
User edits file → only chunk C3 changes:

Before: C1(aaa) C2(bbb) C3(ccc) C4(ddd) C5(eee)
After:  C1(aaa) C2(bbb) C3(fff) C4(ddd) C5(eee)
                              ^
                          changed!

Client computes new hashes, compares with stored hashes:
  C1: aaa == aaa → skip
  C2: bbb == bbb → skip
  C3: ccc != fff → UPLOAD only C3
  C4: ddd == ddd → skip
  C5: eee == eee → skip

Result: Upload 4 MB instead of 20 MB → 80% bandwidth savings
```

### Content-Addressed Deduplication

```
User A uploads file with chunk hash "sha256:abc123"
User B uploads different file but one chunk also hashes to "sha256:abc123"

Storage layer:
  Key "sha256:abc123" already exists → skip upload
  Both users' metadata point to the same chunk in S3

Dedup saves ~30-40% storage across all users
```

---

## 8. Conflict Resolution

```
Timeline:
  t=0  Device A and Device B both have file v1
  t=1  Device A edits → creates v2a (offline)
  t=2  Device B edits → creates v2b (offline)
  t=3  Device A comes online → uploads v2a → server accepts as v2
  t=4  Device B comes online → uploads v2b → CONFLICT

Conflict detection:
  - Each file has a version number + expected_parent_version
  - Device B says "parent = v1, new = v2b"
  - Server sees current version is v2 (from Device A)
  - v1 != v2 → conflict detected

Resolution strategies:
  1. Last-writer-wins (LWW): Server accepts v2b, overwrites v2a
     → Simple but may lose Device A's changes
  
  2. Fork (Dropbox approach): Keep BOTH versions
     → "report.pdf" and "report (conflict copy - Device B).pdf"
     → User manually resolves
  
  3. Operational Transform / CRDT: Auto-merge changes
     → Complex, works for text; not practical for binary files

Dropbox uses strategy #2 — safest for general file types.
```

---

## 9. Sync Service & Notifications

```
Device connects to Sync Service:

Option A: Long Polling
  1. Client sends GET /api/v1/sync/poll?cursor=<last_cursor>
  2. Server holds connection open (up to 60 seconds)
  3. If change occurs → respond immediately with changes
  4. If timeout → respond with empty, client reconnects

Option B: WebSocket (preferred for desktop clients)
  1. Client establishes WebSocket connection
  2. Server pushes change events in real-time
  3. Client processes events, downloads changed chunks

Change feed implementation:
  - Each file modification creates an event in Kafka
  - Sync Service consumes events, routes to connected devices
  - Cursor = Kafka offset (or opaque token mapping to DB position)
  - Client stores cursor locally to resume after disconnect
```

---

## 10. Data Flow

### Upload Path

```
1. Client file watcher detects file change
2. Chunker splits file into 4 MB chunks, computes SHA-256 per chunk
3. Client compares chunk hashes with local DB
4. Only changed chunks are identified
5. Client calls POST /files/upload/init with file metadata + chunk hashes
6. Block Server checks which chunks already exist in S3 (dedup)
7. Server returns pre-signed upload URLs for only missing/changed chunks
8. Client uploads chunks directly to S3 via pre-signed URLs
9. Client calls POST /files/upload/complete
10. Block Server verifies all chunks, updates metadata DB (new version)
11. Kafka event emitted → Sync Service notifies other devices
```

### Download / Sync Path

```
1. Sync Service pushes change notification to Device B
2. Device B calls GET /sync/changes?cursor=<last_cursor>
3. API Server returns list of changed files with chunk lists
4. Device B compares chunk hashes with local cache
5. Only downloads chunks it doesn't already have
6. Reassembles file from chunks locally
7. Updates local DB with new metadata + cursor
```

---

## 11. Database Schema

### MySQL — Metadata

```sql
CREATE TABLE users (
    user_id       BIGINT PRIMARY KEY AUTO_INCREMENT,
    email         VARCHAR(255) UNIQUE NOT NULL,
    storage_used  BIGINT DEFAULT 0,          -- bytes
    storage_limit BIGINT DEFAULT 2147483648, -- 2 GB free tier
    created_at    TIMESTAMP DEFAULT NOW()
);

CREATE TABLE files (
    file_id         BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id         BIGINT NOT NULL,
    parent_folder_id BIGINT,                 -- NULL = root
    file_name       VARCHAR(255) NOT NULL,
    file_size       BIGINT NOT NULL,
    is_folder       BOOLEAN DEFAULT FALSE,
    is_deleted      BOOLEAN DEFAULT FALSE,   -- soft delete
    current_version INT DEFAULT 1,
    content_hash    CHAR(64),                -- SHA-256 of full file
    created_at      TIMESTAMP DEFAULT NOW(),
    updated_at      TIMESTAMP DEFAULT NOW(),
    INDEX idx_user_parent (user_id, parent_folder_id),
    INDEX idx_user_name (user_id, file_name),
    UNIQUE KEY uk_parent_name (parent_folder_id, file_name, is_deleted)
);

CREATE TABLE file_versions (
    version_id    BIGINT PRIMARY KEY AUTO_INCREMENT,
    file_id       BIGINT NOT NULL,
    version_num   INT NOT NULL,
    file_size     BIGINT NOT NULL,
    content_hash  CHAR(64),
    modified_by   BIGINT,                    -- user_id
    created_at    TIMESTAMP DEFAULT NOW(),
    INDEX idx_file_version (file_id, version_num)
);

CREATE TABLE file_chunks (
    chunk_id      BIGINT PRIMARY KEY AUTO_INCREMENT,
    file_id       BIGINT NOT NULL,
    version_num   INT NOT NULL,
    chunk_index   INT NOT NULL,              -- 0-based order
    chunk_hash    CHAR(64) NOT NULL,         -- SHA-256 of chunk
    chunk_size    INT NOT NULL,
    INDEX idx_file_version_chunk (file_id, version_num, chunk_index),
    INDEX idx_chunk_hash (chunk_hash)        -- dedup lookup
);

CREATE TABLE shares (
    share_id      BIGINT PRIMARY KEY AUTO_INCREMENT,
    file_id       BIGINT NOT NULL,
    owner_id      BIGINT NOT NULL,
    shared_with   BIGINT NOT NULL,           -- user_id
    permission    ENUM('view', 'edit') NOT NULL,
    created_at    TIMESTAMP DEFAULT NOW(),
    UNIQUE KEY uk_file_user (file_id, shared_with)
);

CREATE TABLE sync_events (
    event_id      BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id       BIGINT NOT NULL,
    file_id       BIGINT NOT NULL,
    action        ENUM('created', 'modified', 'deleted', 'moved', 'renamed'),
    version_num   INT,
    created_at    TIMESTAMP DEFAULT NOW(),
    INDEX idx_user_event (user_id, event_id)  -- cursor = event_id
);
```

---

## 12. Scaling Strategies

### Block Server / Upload
- Stateless — scale horizontally behind load balancer
- Uploads go directly to S3 via pre-signed URLs (offload from block server)
- Multi-part upload for large files (parallel chunk uploads)

### Metadata DB (MySQL)
- Shard by user_id (range or hash-based)
- Read replicas for folder listing and metadata reads
- Hot users (heavy sync) may need dedicated shards

### Cloud Storage (S3)
- Virtually unlimited capacity
- Cross-region replication for durability (11 nines)
- Lifecycle policies: move old versions to Glacier after 90 days

### Sync Service
- Stateful (WebSocket connections) — harder to scale
- Use consistent hashing to assign users to sync servers
- If a sync server goes down, clients reconnect to a new one (cursor-based resume)
- Horizontally scale WebSocket servers; use Redis Pub/Sub for cross-server notification

### Deduplication
- Content-addressed storage provides automatic file-level and chunk-level dedup
- Chunk hash lookup in metadata DB (indexed) before uploading to S3
- Global dedup across all users: ~30-40% storage savings

---

## 13. Bottlenecks & Trade-offs

| Concern | Mitigation |
|---|---|
| **Large file upload failure** | Chunked + resumable upload; client tracks uploaded chunks |
| **Metadata DB bottleneck** | Shard by user_id; cache hot metadata in Redis |
| **Sync storm after long offline** | Batch changes; paginate sync endpoint; compress change feed |
| **Conflict on same file** | Fork-based resolution (Dropbox approach); user resolves manually |
| **Chunk size trade-off** | 4 MB: good balance between dedup granularity and overhead. Smaller = better delta sync but more metadata. Larger = less metadata but more re-upload on small edits |
| **Hot files (shared with 1000s)** | Cache file metadata; serve from CDN for read-only shares |
| **Storage cost** | Dedup + compression + lifecycle (Glacier for old versions) |
| **WebSocket at scale** | Sticky sessions via consistent hashing; fallback to long polling |

### Key Trade-offs

1. **Chunk size**: Smaller chunks → better delta sync, more dedup, but more metadata overhead and more S3 operations
2. **Push vs pull sync**: Push (WebSocket) = real-time but stateful. Pull (polling) = simpler but higher latency
3. **Strong vs eventual consistency**: Metadata uses strong consistency (MySQL); file propagation is eventually consistent across devices
4. **Version storage**: Keep all versions (expensive) vs last N versions (cheaper, less rollback range)

---

## 14. Monitoring & Observability

### Key Metrics

```
- Upload/download latency (p50, p95, p99) by file size bucket
- Chunk upload success rate and retry rate
- Sync notification latency (change to device notification)
- Deduplication hit ratio (% chunks skipped)
- Storage utilization per user tier
- Active WebSocket connections per sync server
- Metadata DB query latency and QPS
- S3 request rate and error rate
- Conflict rate (conflicts per 1000 file edits)
```

### Health Checks

```
- API server /health
- Block server chunk echo test
- Sync service WebSocket ping/pong
- MySQL primary and replica lag
- S3 connectivity check
- Kafka consumer lag for sync events
```

### Alerting

- Sync notification latency > 5 seconds
- Upload failure rate > 2%
- MySQL replication lag > 5 seconds
- S3 error rate > 0.1%
- WebSocket connection drop rate spike
- Storage utilization approaching quota threshold
- Dedup ratio drops significantly (possible data corruption)
- Kafka consumer lag > 50K events

---
