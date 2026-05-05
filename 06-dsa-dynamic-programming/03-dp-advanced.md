# Advanced DP — Bitmask DP, Digit DP, Meet-in-the-Middle

## 1. Concept Overview

These techniques handle problems where standard DP dimensions (index, sum, count) aren't enough. They unlock problems with exponential state spaces by being clever about representation.

```
When to use which:

n ≤ 20     → Bitmask DP       (2^n states, each subset)
n ≈ 40     → Meet-in-the-Middle (2^(n/2) per half, combine)
count in [0,N] → Digit DP     (process digit by digit)
```

---

## 2. Bitmask DP

### Concept

Use a **bitmask** (integer) to represent which elements of a set are "used" or "included." Each bit corresponds to one element.

```
Set: {A, B, C, D}  →  4 elements  →  bitmask has 4 bits

mask = 0b1010 = 10  →  elements {B, D} are selected
mask = 0b1111 = 15  →  all elements selected
mask = 0b0000 = 0   →  empty set

Bit operations:
  Check if i-th element is in set:   mask & (1 << i)
  Add i-th element:                  mask | (1 << i)
  Remove i-th element:               mask & ~(1 << i)
  Toggle i-th element:               mask ^ (1 << i)
  Count elements in set:             bin(mask).count('1')
  Iterate over subsets of mask:      sub = mask; while sub: ...; sub = (sub-1) & mask
```

### Template

```python
def bitmask_dp_template(n: int, data) -> int:
    """
    Generic bitmask DP.
    
    State: dp[mask] = optimal value when subset 'mask' has been processed
    Transition: try adding each element not yet in mask
    
    Time:  O(2^n * n)  — 2^n states, n transitions each
    Space: O(2^n)
    """
    full_mask = (1 << n) - 1
    dp = [float('inf')] * (1 << n)
    dp[0] = 0  # base case: empty set
    
    for mask in range(1 << n):
        if dp[mask] == float('inf'):
            continue
        for i in range(n):
            if mask & (1 << i):
                continue  # already used
            new_mask = mask | (1 << i)
            dp[new_mask] = min(dp[new_mask], dp[mask] + cost(mask, i, data))
    
    return dp[full_mask]
```

### Solved 1: Partition to K Equal Sum Subsets (LeetCode #698)

**Problem:** Can you partition array into k subsets each with equal sum?

```
nums = [4, 3, 2, 3, 5, 2, 1], k = 4
total = 20, target per subset = 5

Bitmask represents which numbers are used.
State: dp[mask] = current sum of the current subset being filled

When current sum reaches target, start a new subset (reset to 0).
```

```python
def can_partition_k_subsets(nums: list[int], k: int) -> bool:
    """
    Bitmask DP: partition into k equal-sum subsets.
    Time:  O(n * 2^n)
    Space: O(2^n)
    """
    total = sum(nums)
    if total % k != 0:
        return False
    target = total // k
    n = len(nums)
    
    # dp[mask] = current sum in the subset being built (-1 = unreachable)
    dp = [-1] * (1 << n)
    dp[0] = 0
    
    nums.sort()  # optimization: prune large values early
    
    for mask in range(1 << n):
        if dp[mask] == -1:
            continue
        for i in range(n):
            if mask & (1 << i):
                continue
            if dp[mask] + nums[i] > target:
                break  # sorted, so all subsequent are larger
            new_mask = mask | (1 << i)
            if dp[new_mask] == -1:
                dp[new_mask] = (dp[mask] + nums[i]) % target
    
    return dp[(1 << n) - 1] == 0
```

### Solved 2: Shortest Path Visiting All Nodes (LeetCode #847)

**Problem:** Find shortest path that visits all nodes in an undirected graph. Can revisit nodes.

```
BFS with state = (current_node, visited_mask)
Start from every node. Goal: visited_mask = (1 << n) - 1.
```

```python
from collections import deque

def shortest_path_length(graph: list[list[int]]) -> int:
    """
    BFS + bitmask. State = (node, visited_mask).
    Time:  O(n * 2^n)
    Space: O(n * 2^n)
    """
    n = len(graph)
    full_mask = (1 << n) - 1
    
    # BFS: start from every node
    queue = deque()
    visited = set()
    
    for i in range(n):
        state = (i, 1 << i)
        queue.append((i, 1 << i, 0))  # (node, mask, distance)
        visited.add(state)
    
    while queue:
        node, mask, dist = queue.popleft()
        
        if mask == full_mask:
            return dist
        
        for neighbor in graph[node]:
            new_mask = mask | (1 << neighbor)
            state = (neighbor, new_mask)
            if state not in visited:
                visited.add(state)
                queue.append((neighbor, new_mask, dist + 1))
    
    return -1
```

---

## 3. Digit DP

### Concept

Count numbers in range `[0, N]` that satisfy some property. Process the number **digit by digit**, tracking:
- `pos`: current digit position
- `tight`: are we still bounded by N's digits? (can we place any digit 0-9, or only up to N's digit?)
- `started`: have we placed a non-zero digit yet? (for leading zeros)

```
Count numbers ≤ 3452 with some property:

Position:    0    1    2    3
N's digits:  3    4    5    2

At pos=0: if we pick 0,1,2 → rest can be anything (tight=False)
          if we pick 3     → next digit bounded by 4 (tight=True)

                    pos=0
                 /    |    \     \
               0      1     2     3 (tight)
              / \    / \   / \   / \
            0..9  0..9  0..9  0..4  ← bounded!
            free  free  free  tight
```

### Template

```python
from functools import lru_cache

def digit_dp_template(num: int) -> int:
    """
    Count numbers in [0, num] satisfying some property.
    
    Time:  O(digits * states * 10)
    Space: O(digits * states)
    """
    digits = list(str(num))
    n = len(digits)
    
    @lru_cache(maxsize=None)
    def dp(pos: int, tight: bool, started: bool, state) -> int:
        """
        pos:     current digit position (0 to n-1)
        tight:   True if we're still bounded by num's prefix
        started: True if we've placed a non-zero digit
        state:   problem-specific state (e.g., sum of digits, count of 1s)
        """
        if pos == n:
            return 1 if is_valid(state, started) else 0
        
        limit = int(digits[pos]) if tight else 9
        result = 0
        
        for d in range(0, limit + 1):
            new_tight = tight and (d == limit)
            new_started = started or (d != 0)
            new_state = transition(state, d, new_started)
            result += dp(pos + 1, new_tight, new_started, new_state)
        
        return result
    
    return dp(0, True, False, initial_state)
```

### Solved: Number of Digit One (LeetCode #233)

**Problem:** Count total number of digit '1' appearing in all numbers from 1 to n.

```
n = 13
Numbers: 1,2,3,4,5,6,7,8,9,10,11,12,13
Digit 1 appears: 1,10,11(twice),12,13 → total = 6
```

```python
from functools import lru_cache

def count_digit_one(n: int) -> int:
    """
    Count total occurrences of digit '1' in [1, n].
    Time:  O(log(n) * log(n))  — digits * possible count values
    Space: O(log(n)^2)
    """
    if n <= 0:
        return 0
    
    digits = list(str(n))
    length = len(digits)
    
    @lru_cache(maxsize=None)
    def dp(pos: int, count: int, tight: bool, started: bool) -> int:
        """count = number of 1s seen so far."""
        if pos == length:
            return count if started else 0
        
        limit = int(digits[pos]) if tight else 9
        result = 0
        
        for d in range(0, limit + 1):
            result += dp(
                pos + 1,
                count + (1 if d == 1 else 0),
                tight and (d == limit),
                started or (d != 0)
            )
        
        return result
    
    return dp(0, 0, True, False)
```

---

## 4. Meet-in-the-Middle

### Concept

When n ≈ 40, brute force 2^n is too slow (~10^12), but 2^(n/2) = 2^20 ≈ 10^6 is fine. **Split the input in half**, enumerate all possibilities for each half, then **combine** the results.

```
Array of 40 elements, find subset with sum closest to target:

Brute force: 2^40 ≈ 10^12 subsets  → TOO SLOW

Meet in the middle:
  Left half (20 elements):  enumerate 2^20 ≈ 10^6 subset sums
  Right half (20 elements): enumerate 2^20 ≈ 10^6 subset sums
  
  Sort one half, binary search to find best complement.
  
  Total: O(2^(n/2) * log(2^(n/2))) = O(2^(n/2) * n) ≈ 10^6 * 20 → FAST
```

### Solved: Closest Subsequence Sum (LeetCode #1755)

**Problem:** Given array `nums` and target `goal`, find subsequence whose sum is closest to `goal`.

```python
from bisect import bisect_left

def min_abs_difference(nums: list[int], goal: int) -> int:
    """
    Meet-in-the-middle: split array, enumerate both halves.
    Time:  O(2^(n/2) * n)
    Space: O(2^(n/2))
    """
    n = len(nums)
    mid = n // 2
    
    def get_all_sums(arr: list[int]) -> list[int]:
        """Generate all possible subset sums."""
        sums = [0]
        for num in arr:
            sums += [s + num for s in sums]
        return sums
    
    # Generate all subset sums for each half
    left_sums = get_all_sums(nums[:mid])
    right_sums = sorted(get_all_sums(nums[mid:]))
    
    best = float('inf')
    
    for ls in left_sums:
        # We need right_sum such that ls + rs ≈ goal → rs ≈ goal - ls
        remain = goal - ls
        
        # Binary search for closest value in right_sums
        idx = bisect_left(right_sums, remain)
        
        # Check idx and idx-1 (closest values)
        if idx < len(right_sums):
            best = min(best, abs(ls + right_sums[idx] - goal))
        if idx > 0:
            best = min(best, abs(ls + right_sums[idx - 1] - goal))
    
    return best
```

---

## 5. String Algorithms Bonus

### KMP (Knuth-Morris-Pratt) Pattern Matching

Build a **failure function** (longest proper prefix-suffix) to avoid re-scanning matched characters.

```
Pattern: "ABABC"
Failure function (lps array):

  A  B  A  B  C
  0  0  1  2  0

  lps[0] = 0  (single char, no proper prefix-suffix)
  lps[1] = 0  "AB" — no match
  lps[2] = 1  "ABA" — "A" is both prefix and suffix
  lps[3] = 2  "ABAB" — "AB" is both prefix and suffix
  lps[4] = 0  "ABABC" — no match

When mismatch at position j, jump to lps[j-1] instead of restarting.

Text:    A B A B A B C
Pattern: A B A B C
                 ↑ mismatch at j=4
                 lps[3]=2 → restart pattern from j=2
         
Text:    A B A B A B C
Pattern:     A B A B C
                     ↑ match!
```

```python
def kmp_search(text: str, pattern: str) -> int:
    """
    KMP pattern matching. Returns first occurrence index, or -1.
    Time:  O(n + m)
    Space: O(m)
    """
    if not pattern:
        return 0
    
    # Build failure function (LPS array)
    m = len(pattern)
    lps = [0] * m
    length = 0  # length of previous longest prefix suffix
    i = 1
    
    while i < m:
        if pattern[i] == pattern[length]:
            length += 1
            lps[i] = length
            i += 1
        elif length != 0:
            length = lps[length - 1]  # don't increment i
        else:
            lps[i] = 0
            i += 1
    
    # Search
    i = j = 0  # i for text, j for pattern
    while i < len(text):
        if text[i] == pattern[j]:
            i += 1
            j += 1
            if j == m:
                return i - j  # found at index i - j
        elif j != 0:
            j = lps[j - 1]
        else:
            i += 1
    
    return -1
```

### Z-Function

`Z[i]` = length of longest substring starting at `i` that matches a prefix of the string.

```
s = "aabxaab"
Z = [-, 1, 0, 0, 3, 1, 0]
     ↑ undefined (or len(s))

Z[1] = 1:  s[1..] = "abxaab",  matches prefix "a" (length 1)
Z[4] = 3:  s[4..] = "aab",     matches prefix "aab" (length 3)

Pattern matching: concatenate pattern + "$" + text, find Z[i] == len(pattern)
```

```python
def z_function(s: str) -> list[int]:
    """
    Build Z-array in O(n).
    Z[i] = length of longest substring starting at i matching prefix of s.
    """
    n = len(s)
    z = [0] * n
    z[0] = n
    l = r = 0  # [l, r) is the rightmost Z-box
    
    for i in range(1, n):
        if i < r:
            z[i] = min(r - i, z[i - l])
        while i + z[i] < n and s[z[i]] == s[i + z[i]]:
            z[i] += 1
        if i + z[i] > r:
            l, r = i, i + z[i]
    
    return z

def z_search(text: str, pattern: str) -> int:
    """Find first occurrence of pattern in text using Z-function."""
    combined = pattern + "$" + text
    z = z_function(combined)
    m = len(pattern)
    for i in range(m + 1, len(combined)):
        if z[i] == m:
            return i - m - 1
    return -1
```

### Rolling Hash (Rabin-Karp)

```python
def rabin_karp(text: str, pattern: str) -> int:
    """
    Rabin-Karp: rolling hash for pattern matching.
    Time:  O(n + m) expected, O(n * m) worst case (hash collisions)
    Space: O(1)
    """
    n, m = len(text), len(pattern)
    if m > n:
        return -1
    
    BASE = 31
    MOD = 10**9 + 7
    
    # Compute hash of pattern and first window
    pat_hash = 0
    win_hash = 0
    power = 1
    
    for i in range(m):
        pat_hash = (pat_hash * BASE + ord(pattern[i])) % MOD
        win_hash = (win_hash * BASE + ord(text[i])) % MOD
        if i < m - 1:
            power = (power * BASE) % MOD
    
    for i in range(n - m + 1):
        if win_hash == pat_hash and text[i:i + m] == pattern:
            return i
        
        # Roll the hash: remove leftmost char, add next char
        if i + m < n:
            win_hash = ((win_hash - ord(text[i]) * power) * BASE + ord(text[i + m])) % MOD
            win_hash = (win_hash + MOD) % MOD  # ensure non-negative
    
    return -1
```

### Solved: Implement strStr (LeetCode #28)

```python
def str_str(haystack: str, needle: str) -> int:
    """LC 28: Find first occurrence of needle in haystack."""
    return kmp_search(haystack, needle)
```

### Solved: Longest Happy Prefix (LeetCode #1392)

**Problem:** Find longest prefix of string that is also a suffix (non-equal to entire string).

```python
def longest_prefix(s: str) -> str:
    """
    LC 1392: Longest happy prefix = longest proper prefix that's also a suffix.
    This is exactly what the KMP failure function computes!
    Time:  O(n)
    Space: O(n)
    """
    n = len(s)
    lps = [0] * n
    length = 0
    i = 1
    
    while i < n:
        if s[i] == s[length]:
            length += 1
            lps[i] = length
            i += 1
        elif length != 0:
            length = lps[length - 1]
        else:
            lps[i] = 0
            i += 1
    
    return s[:lps[-1]]
```

---

## 6. Practice Problems

### Bitmask DP
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|-----------|----------|-------|
| 1 | Partition to K Equal Sum Subsets | Medium | #698 | Bitmask + modular sum |
| 2 | Shortest Path Visiting All Nodes | Hard | #847 | BFS + bitmask |
| 3 | Parallel Courses II | Hard | #1494 | Bitmask + prerequisite check |
| 4 | Find the Shortest Superstring | Hard | #943 | TSP-like bitmask DP |

### Digit DP
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|-----------|----------|-------|
| 5 | Number of Digit One | Hard | #233 | Count 1s across all numbers |
| 6 | Numbers At Most N Given Digit Set | Hard | #902 | Digit DP with restricted digits |

### Meet-in-the-Middle
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|-----------|----------|-------|
| 7 | Closest Subsequence Sum | Hard | #1755 | Split + binary search |
| 8 | Partition Array Into Two Arrays to Minimize Sum Difference | Hard | #2035 | Meet-in-middle + binary search |

### String Algorithms
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|-----------|----------|-------|
| 9 | Implement strStr() | Easy | #28 | KMP or Z-function |
| 10 | Longest Happy Prefix | Hard | #1392 | KMP failure function |
| 11 | Repeated Substring Pattern | Easy | #459 | KMP: check if lps[n-1] divides n |
| 12 | Shortest Palindrome | Hard | #214 | KMP on s + "#" + rev(s) |
| 13 | Sum of Scores of Built Strings | Hard | #2223 | Z-function sum |
| 14 | Distinct Echo Substrings | Hard | #1316 | Rolling hash |

---

## 7. Common Mistakes

1. **Bitmask DP: n > 20** — 2^20 ≈ 10^6 is fine. 2^25 ≈ 33M is borderline. n > 25 → bitmask DP is too slow.
2. **Digit DP: not handling leading zeros** — The `started` flag is essential. Without it, you count "007" as a 3-digit number.
3. **Digit DP: not memoizing `tight` as part of state** — `tight` affects which digits are available. It must be part of the cache key.
4. **Meet-in-the-middle: forgetting to sort one half** — You need binary search to combine efficiently. Sort one half.
5. **KMP: off-by-one in failure function** — When mismatch at `i` with `length > 0`, set `length = lps[length-1]` and do NOT increment `i`.
6. **Rolling hash: negative modular values** — After subtraction, add MOD before taking mod: `(hash + MOD) % MOD`.
7. **Bitmask DP: wrong base case** — Usually `dp[0] = 0` (empty set), not `dp[full_mask]`.

---

## 8. Interview Insights

- **n ≤ 20 with subsets** → immediately think bitmask DP. Classic signal: "partition into groups," "assign tasks to workers," "traveling salesman."
- **n ≈ 40** → meet-in-the-middle. The problem will hint at it by having n just too large for 2^n but feasible for 2^(n/2).
- **"Count numbers in range [L, R] with property"** → digit DP. Convert to `f(R) - f(L-1)`.
- **KMP** is the go-to for O(n+m) string matching. Interviewers rarely ask you to implement it from scratch, but knowing the concept helps with problems like LC #214 (Shortest Palindrome).
- **Z-function** is often interchangeable with KMP. Some find it more intuitive.
- **Rolling hash** is useful for multi-pattern matching and substring comparison. Watch out for collisions — always verify matches.

---

## 9. Complexity Summary

| Technique | Time | Space | Constraint |
|---|---|---|---|
| Bitmask DP | O(2^n · n) | O(2^n) | n ≤ 20 |
| Digit DP | O(d · S · 10) | O(d · S) | d = digits, S = state size |
| Meet-in-the-Middle | O(2^(n/2) · n) | O(2^(n/2)) | n ≤ 40 |
| KMP | O(n + m) | O(m) | Any n, m |
| Z-function | O(n) | O(n) | Any n |
| Rabin-Karp | O(n + m) avg | O(1) | Hash collisions possible |
