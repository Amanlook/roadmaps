# Low-Level Design: LRU Cache

## 1. Requirements Clarification

**Functional Requirements:**
- `get(key)` -- return value if key exists, else -1; mark as recently used
- `put(key, value)` -- insert or update; evict least recently used if at capacity
- Both operations must be O(1) time complexity

**Non-Functional Requirements:**
- Thread-safe for concurrent access
- Memory-efficient (no duplicate storage)

**Constraints (LeetCode 146):**
- `1 <= capacity <= 3000`
- `0 <= key <= 10^4`
- `0 <= value <= 10^5`
- At most `2 * 10^5` calls to get and put

## 2. Use Cases

| Operation | Input | Output | Side Effect |
|-----------|-------|--------|-------------|
| `put(1,1)` | key=1, val=1 | None | Insert node |
| `put(2,2)` | key=2, val=2 | None | Insert node |
| `get(1)` | key=1 | 1 | Move to head |
| `put(3,3)` | key=3, val=3 (cap=2) | None | Evict key=2, insert key=3 |
| `get(2)` | key=2 | -1 | Cache miss |

## 3. Data Structure (ASCII)

```
HashMap: { key -> Node pointer }
    |          |          |
    v          v          v

Doubly Linked List (MRU ← → LRU):

    +-------+     +-------+     +-------+     +-------+
    | HEAD  |<--->| Node1 |<--->| Node2 |<--->| TAIL  |
    | dummy |     | k=1   |     | k=3   |     | dummy |
    +-------+     | v=1   |     | v=3   |     +-------+
                  +-------+     +-------+
                  (most recent)  (least recent → evict)

GET key=1:
  1. HashMap lookup → O(1) → find Node1
  2. Remove Node1 from current position → O(1)
  3. Insert Node1 right after HEAD → O(1)

PUT key=4 (at capacity):
  1. Remove node before TAIL (LRU) → O(1)
  2. Delete from HashMap → O(1)
  3. Create new node, insert after HEAD → O(1)
  4. Add to HashMap → O(1)
```

## 4. OOP & SOLID Principles

| Principle | Application |
|-----------|-------------|
| **SRP** | `Node` stores data; `LRUCache` manages eviction policy |
| **OCP** | Can extend to LFU by changing eviction logic without altering `Node` |
| **Encapsulation** | Internal DLL operations hidden behind `get`/`put` API |

## 5. Design Patterns

- **Proxy/Decorator** -- thread-safe wrapper can be layered on top
- **Template Method** -- eviction logic can be overridden for LFU/MRU variants

## 6. Implementation

### Core LRU Cache (LeetCode 146)

```python
class Node:
    __slots__ = ('key', 'val', 'prev', 'next')

    def __init__(self, key: int = 0, val: int = 0):
        self.key = key
        self.val = val
        self.prev: 'Node | None' = None
        self.next: 'Node | None' = None


class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache: dict[int, Node] = {}
        # Sentinel nodes to avoid null checks
        self.head = Node()  # MRU side
        self.tail = Node()  # LRU side
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node: Node):
        """Remove node from its current position in DLL."""
        node.prev.next = node.next
        node.next.prev = node.prev

    def _insert_after_head(self, node: Node):
        """Insert node right after head (mark as most recently used)."""
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        node = self.cache[key]
        self._remove(node)
        self._insert_after_head(node)
        return node.val

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            node = self.cache[key]
            node.val = value
            self._remove(node)
            self._insert_after_head(node)
            return

        if len(self.cache) >= self.capacity:
            # Evict LRU (node before tail)
            lru = self.tail.prev
            self._remove(lru)
            del self.cache[lru.key]

        node = Node(key, value)
        self.cache[key] = node
        self._insert_after_head(node)
```

### Thread-Safe Version

```python
import threading


class ThreadSafeLRUCache:
    def __init__(self, capacity: int):
        self._cache = LRUCache(capacity)
        self._lock = threading.Lock()

    def get(self, key: int) -> int:
        with self._lock:
            return self._cache.get(key)

    def put(self, key: int, value: int) -> None:
        with self._lock:
            self._cache.put(key, value)
```

### Generic Version with TTL

```python
import time
from typing import TypeVar, Generic, Optional

K = TypeVar('K')
V = TypeVar('V')


class GenericNode(Generic[K, V]):
    __slots__ = ('key', 'val', 'prev', 'next', 'expire_at')

    def __init__(self, key: K, val: V, ttl: Optional[float] = None):
        self.key = key
        self.val = val
        self.prev: Optional['GenericNode[K, V]'] = None
        self.next: Optional['GenericNode[K, V]'] = None
        self.expire_at = (time.time() + ttl) if ttl else None

    def is_expired(self) -> bool:
        return self.expire_at is not None and time.time() > self.expire_at


class GenericLRUCache(Generic[K, V]):
    def __init__(self, capacity: int, default_ttl: Optional[float] = None):
        self.capacity = capacity
        self.default_ttl = default_ttl
        self.cache: dict[K, GenericNode[K, V]] = {}
        self.head: GenericNode = GenericNode(None, None)
        self.tail: GenericNode = GenericNode(None, None)
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node: GenericNode):
        node.prev.next = node.next
        node.next.prev = node.prev

    def _insert_after_head(self, node: GenericNode):
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node

    def get(self, key: K) -> Optional[V]:
        if key not in self.cache:
            return None
        node = self.cache[key]
        if node.is_expired():
            self._remove(node)
            del self.cache[key]
            return None
        self._remove(node)
        self._insert_after_head(node)
        return node.val

    def put(self, key: K, value: V, ttl: Optional[float] = None):
        if key in self.cache:
            self._remove(self.cache[key])
            del self.cache[key]
        if len(self.cache) >= self.capacity:
            lru = self.tail.prev
            self._remove(lru)
            del self.cache[lru.key]
        node = GenericNode(key, value, ttl or self.default_ttl)
        self.cache[key] = node
        self._insert_after_head(node)


# ── Demo ───────────────────────────────────────────────

if __name__ == "__main__":
    # LeetCode example
    cache = LRUCache(2)
    cache.put(1, 1)
    cache.put(2, 2)
    assert cache.get(1) == 1
    cache.put(3, 3)           # evicts key 2
    assert cache.get(2) == -1
    cache.put(4, 4)           # evicts key 1
    assert cache.get(1) == -1
    assert cache.get(3) == 3
    assert cache.get(4) == 4
    print("All LeetCode tests passed!")

    # Generic with TTL
    gc = GenericLRUCache[str, str](2, default_ttl=1.0)
    gc.put("a", "alpha")
    assert gc.get("a") == "alpha"
    time.sleep(1.1)
    assert gc.get("a") is None  # expired
    print("TTL tests passed!")
```

## 7. Complexity Analysis

| Operation | Time | Space |
|-----------|------|-------|
| `get` | O(1) | — |
| `put` | O(1) | — |
| Overall space | — | O(capacity) |

## 8. Trade-offs

| Decision | Pro | Con |
|----------|-----|-----|
| Sentinel head/tail | Eliminates null checks | 2 extra nodes |
| `__slots__` on Node | Memory savings | Can't add attrs dynamically |
| Single lock (thread-safe) | Simple correctness | Bottleneck under heavy concurrency |
| Lazy TTL expiry | No background thread needed | Expired items linger until accessed |

## 9. Extensibility

- **LFU Cache** -- replace DLL with frequency-bucketed DLLs
- **Segmented LRU** -- hot/cold segments (like Linux page cache)
- **Distributed cache** -- consistent hashing across nodes
- **Write-through/write-back** -- integrate with persistent storage
