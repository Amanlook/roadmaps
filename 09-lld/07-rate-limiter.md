# Low-Level Design: Rate Limiter

## 1. Requirements Clarification

**Functional Requirements:**
- Limit requests per client (by API key, IP, user ID)
- Support multiple algorithms: Token Bucket, Sliding Window Log, Sliding Window Counter, Fixed Window
- Configurable rate (requests per time window)
- Return allow/deny decision with remaining quota info

**Non-Functional Requirements:**
- O(1) per request for token bucket and fixed window
- Thread-safe for concurrent requests
- Minimal memory footprint per client

**Assumptions:**
- Single-node rate limiter (not distributed)
- Clock is monotonic (`time.monotonic`)
- Each client identified by a string key

## 2. Use Cases

| Actor   | Use Case                          |
|---------|-----------------------------------|
| Client  | Send API request                  |
| System  | Check rate limit, allow or reject |
| System  | Return headers: remaining, retry-after |
| Admin   | Configure limits per endpoint     |

## 3. Class Diagram (ASCII)

```
+---------------------+       +-------------------------+
|  RateLimiterManager |1----*>|  RateLimiter (ABC)      |
|---------------------|       |-------------------------|
| limiters: dict      |       | allow(key) -> Response  |
| get_limiter(key)    |       +-------------------------+
+---------------------+              ^  ^  ^  ^
                            +---------+  |  |  +----------+
                            |            |  |             |
                    +-------+---+ +------+------+ +------+-------+
                    |TokenBucket| |SlidingWindow| |FixedWindow   |
                    |  Limiter  | |  Log        | |  Counter     |
                    +-----------+ +-------------+ +--------------+

+--------------------+
| RateLimitResponse  |
|--------------------|
| allowed: bool      |
| remaining: int     |
| retry_after: float |
+--------------------+
```

## 4. OOP & SOLID Principles

| Principle | Application |
|-----------|-------------|
| **SRP** | Each limiter class handles one algorithm only |
| **OCP** | New algorithms added by subclassing `RateLimiter` |
| **LSP** | All limiters return `RateLimitResponse`, fully interchangeable |
| **DIP** | `RateLimiterManager` depends on abstract `RateLimiter` |

## 5. Design Patterns

- **Strategy Pattern** -- pluggable rate limiting algorithms
- **Factory Pattern** -- create limiter by algorithm name

## 6. Implementation

```python
import time
import threading
from abc import ABC, abstractmethod
from collections import defaultdict, deque
from dataclasses import dataclass
from enum import Enum
from typing import Optional


# ── Response ───────────────────────────────────────────

@dataclass
class RateLimitResponse:
    allowed: bool
    remaining: int
    retry_after: float  # seconds until next allowed request (0 if allowed)


# ── Abstract Rate Limiter ─────────────────────────────

class RateLimiter(ABC):
    @abstractmethod
    def allow(self, key: str) -> RateLimitResponse:
        pass


# ── 1. Token Bucket ───────────────────────────────────
# Tokens added at steady rate. Each request consumes one token.
# Allows bursts up to bucket capacity.
#
#  Bucket: [●●●●●○○○○○]  capacity=10, tokens=5
#           ↑ tokens      ↑ empty slots
#  Refill rate: r tokens/sec
#  On request: if tokens > 0 → consume, allow. Else deny.

class TokenBucketLimiter(RateLimiter):
    def __init__(self, capacity: int, refill_rate: float):
        """
        capacity: max tokens (burst size)
        refill_rate: tokens added per second
        """
        self.capacity = capacity
        self.refill_rate = refill_rate
        self._buckets: dict[str, list[float]] = {}  # key -> [tokens, last_refill]
        self._lock = threading.Lock()

    def _get_bucket(self, key: str) -> list[float]:
        if key not in self._buckets:
            self._buckets[key] = [float(self.capacity), time.monotonic()]
        return self._buckets[key]

    def _refill(self, bucket: list[float]):
        now = time.monotonic()
        elapsed = now - bucket[1]
        tokens_to_add = elapsed * self.refill_rate
        bucket[0] = min(self.capacity, bucket[0] + tokens_to_add)
        bucket[1] = now

    def allow(self, key: str) -> RateLimitResponse:
        with self._lock:
            bucket = self._get_bucket(key)
            self._refill(bucket)
            if bucket[0] >= 1:
                bucket[0] -= 1
                return RateLimitResponse(True, int(bucket[0]), 0.0)
            else:
                retry = (1 - bucket[0]) / self.refill_rate
                return RateLimitResponse(False, 0, round(retry, 3))


# ── 2. Fixed Window Counter ──────────────────────────
# Divide time into fixed windows. Count requests per window.
#
#  |--- window 1 ---|--- window 2 ---|--- window 3 ---|
#  |  ●●●●● (5)     |  ●●● (3)       |  ● (1)         |
#  limit = 5 per window

class FixedWindowLimiter(RateLimiter):
    def __init__(self, max_requests: int, window_seconds: float):
        self.max_requests = max_requests
        self.window_seconds = window_seconds
        self._windows: dict[str, list] = {}  # key -> [window_start, count]
        self._lock = threading.Lock()

    def _current_window(self) -> float:
        now = time.monotonic()
        return now - (now % self.window_seconds)

    def allow(self, key: str) -> RateLimitResponse:
        with self._lock:
            window_start = self._current_window()
            if key not in self._windows or self._windows[key][0] != window_start:
                self._windows[key] = [window_start, 0]
            entry = self._windows[key]
            if entry[1] < self.max_requests:
                entry[1] += 1
                return RateLimitResponse(True, self.max_requests - entry[1], 0.0)
            else:
                retry = self.window_seconds - (time.monotonic() - window_start)
                return RateLimitResponse(False, 0, round(max(retry, 0), 3))


# ── 3. Sliding Window Log ────────────────────────────
# Store timestamp of each request. Count requests in last N seconds.
# Most accurate but highest memory usage.

class SlidingWindowLogLimiter(RateLimiter):
    def __init__(self, max_requests: int, window_seconds: float):
        self.max_requests = max_requests
        self.window_seconds = window_seconds
        self._logs: dict[str, deque[float]] = defaultdict(deque)
        self._lock = threading.Lock()

    def allow(self, key: str) -> RateLimitResponse:
        with self._lock:
            now = time.monotonic()
            log = self._logs[key]
            cutoff = now - self.window_seconds

            # Remove expired entries
            while log and log[0] <= cutoff:
                log.popleft()

            if len(log) < self.max_requests:
                log.append(now)
                return RateLimitResponse(True, self.max_requests - len(log), 0.0)
            else:
                retry = log[0] + self.window_seconds - now
                return RateLimitResponse(False, 0, round(max(retry, 0), 3))


# ── 4. Sliding Window Counter ────────────────────────
# Hybrid: weighted average of current and previous fixed window.
# Lower memory than log, more accurate than fixed window.
#
#  prev_window: 8 reqs | curr_window: 3 reqs (40% elapsed)
#  estimated = 3 + 8 * (1 - 0.4) = 3 + 4.8 = 7.8

class SlidingWindowCounterLimiter(RateLimiter):
    def __init__(self, max_requests: int, window_seconds: float):
        self.max_requests = max_requests
        self.window_seconds = window_seconds
        # key -> {window_start: count}
        self._counters: dict[str, dict[float, int]] = defaultdict(dict)
        self._lock = threading.Lock()

    def _window_start(self, t: Optional[float] = None) -> float:
        t = t or time.monotonic()
        return t - (t % self.window_seconds)

    def allow(self, key: str) -> RateLimitResponse:
        with self._lock:
            now = time.monotonic()
            curr_start = self._window_start(now)
            prev_start = curr_start - self.window_seconds
            elapsed_ratio = (now - curr_start) / self.window_seconds

            counters = self._counters[key]
            prev_count = counters.get(prev_start, 0)
            curr_count = counters.get(curr_start, 0)

            estimated = curr_count + prev_count * (1 - elapsed_ratio)

            if estimated < self.max_requests:
                counters[curr_start] = curr_count + 1
                # Clean old windows
                for ws in list(counters.keys()):
                    if ws < prev_start:
                        del counters[ws]
                remaining = int(self.max_requests - estimated - 1)
                return RateLimitResponse(True, max(remaining, 0), 0.0)
            else:
                retry = self.window_seconds * (1 - elapsed_ratio)
                return RateLimitResponse(False, 0, round(retry, 3))


# ── Factory ────────────────────────────────────────────

class Algorithm(Enum):
    TOKEN_BUCKET = "token_bucket"
    FIXED_WINDOW = "fixed_window"
    SLIDING_LOG = "sliding_log"
    SLIDING_COUNTER = "sliding_counter"


def create_limiter(algo: Algorithm, max_requests: int = 10,
                   window_seconds: float = 1.0) -> RateLimiter:
    if algo == Algorithm.TOKEN_BUCKET:
        return TokenBucketLimiter(capacity=max_requests, refill_rate=max_requests / window_seconds)
    elif algo == Algorithm.FIXED_WINDOW:
        return FixedWindowLimiter(max_requests, window_seconds)
    elif algo == Algorithm.SLIDING_LOG:
        return SlidingWindowLogLimiter(max_requests, window_seconds)
    elif algo == Algorithm.SLIDING_COUNTER:
        return SlidingWindowCounterLimiter(max_requests, window_seconds)
    raise ValueError(f"Unknown algorithm: {algo}")


# ── Rate Limiter Manager ──────────────────────────────

class RateLimiterManager:
    """Manages per-endpoint rate limiters."""
    def __init__(self):
        self.limiters: dict[str, RateLimiter] = {}

    def register(self, endpoint: str, limiter: RateLimiter):
        self.limiters[endpoint] = limiter

    def check(self, endpoint: str, client_key: str) -> RateLimitResponse:
        limiter = self.limiters.get(endpoint)
        if limiter is None:
            return RateLimitResponse(True, -1, 0.0)  # no limit
        return limiter.allow(client_key)


# ── Demo ───────────────────────────────────────────────

if __name__ == "__main__":
    print("=== Token Bucket (5 req, refill 5/sec) ===")
    tb = create_limiter(Algorithm.TOKEN_BUCKET, 5, 1.0)
    for i in range(8):
        r = tb.allow("user1")
        print(f"  Req {i+1}: {'ALLOW' if r.allowed else 'DENY'} remaining={r.remaining} retry={r.retry_after}s")

    time.sleep(0.5)
    r = tb.allow("user1")
    print(f"  After 0.5s: {'ALLOW' if r.allowed else 'DENY'} remaining={r.remaining}")

    print("\n=== Sliding Window Log (3 req / 1 sec) ===")
    sw = create_limiter(Algorithm.SLIDING_LOG, 3, 1.0)
    for i in range(5):
        r = sw.allow("user1")
        print(f"  Req {i+1}: {'ALLOW' if r.allowed else 'DENY'} remaining={r.remaining} retry={r.retry_after}s")

    print("\n=== Manager: per-endpoint limits ===")
    mgr = RateLimiterManager()
    mgr.register("/api/search", create_limiter(Algorithm.TOKEN_BUCKET, 10, 1.0))
    mgr.register("/api/login", create_limiter(Algorithm.FIXED_WINDOW, 3, 60.0))

    for i in range(5):
        r = mgr.check("/api/login", "ip-192.168.1.1")
        print(f"  Login {i+1}: {'ALLOW' if r.allowed else 'DENY'}")
```

## 7. Algorithm Comparison

| Algorithm | Memory | Accuracy | Burst Handling | Time |
|-----------|--------|----------|----------------|------|
| Token Bucket | O(1)/key | Good | Allows controlled bursts | O(1) |
| Fixed Window | O(1)/key | Low (boundary spike) | No burst control | O(1) |
| Sliding Log | O(n)/key | Exact | No bursts | O(n) cleanup |
| Sliding Counter | O(1)/key | Approximate | Smooth | O(1) |

## 8. Trade-offs

| Decision | Pro | Con |
|----------|-----|-----|
| Per-key lock via global lock | Simple, correct | Contention at scale |
| In-memory storage | Fast, no I/O | Lost on restart; not distributed |
| Monotonic clock | No clock skew issues | Can't correlate to wall time |
| Factory pattern | Easy algorithm switching | Need to restart to change strategy |

## 9. Extensibility

- **Distributed limiting** -- use Redis with Lua scripts for atomic operations
- **Hierarchical limits** -- per-user + per-IP + global tiers
- **Adaptive rate limiting** -- adjust limits based on server load
- **Rate limit headers** -- middleware returns `X-RateLimit-*` headers
- **Leaky Bucket** -- variant that processes requests at fixed rate (queue overflow = reject)
