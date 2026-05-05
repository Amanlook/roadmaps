# Hashing - Complete Foundation Guide

## 1. Concept Overview

A **hash table** maps keys to values using a **hash function** that converts keys into array indices. This gives O(1) average-case lookup, insert, and delete.

### Why Hashing Matters
- Fastest way to check membership / look up a value
- Converts O(n) search problems into O(1)
- Foundation for sets, caches, databases, and more

### How It Works

```
Key → Hash Function → Index → Bucket (stores key-value pair)

Example: hash("apple") = 3

Hash Table (size 7):
Index  Bucket
  0    [empty]
  1    [("banana", 2)]
  2    [empty]
  3    [("apple", 5)]    ← hash("apple") % 7 = 3
  4    [empty]
  5    [("cherry", 8)]
  6    [empty]

Lookup "apple":
  1. Compute hash("apple") % 7 = 3
  2. Go to index 3
  3. Compare key → match → return 5
  Time: O(1) average
```

### Hash Function Properties
1. **Deterministic** — same key always produces same hash
2. **Uniform distribution** — keys spread evenly across buckets
3. **Fast to compute** — O(1) for fixed-size keys

---

## 2. Collision Resolution

A **collision** occurs when two different keys hash to the same index.

### Method 1: Chaining (Separate Chaining)

Each bucket stores a linked list of all key-value pairs that hash to that index.

```
Hash Table with Chaining (size 5):

Index  Chain
  0    ∅
  1    → ("cat", 3) → ("dog", 7) → ∅     ← collision!
  2    ∅                                     both hash to index 1
  3    → ("fish", 1) → ∅
  4    ∅

Lookup "dog":
  1. hash("dog") % 5 = 1
  2. Go to index 1
  3. Traverse chain: "cat"? No. "dog"? Yes → return 7
  
Worst case: all n keys hash to same bucket → O(n)
Average case (good hash function): O(1 + n/m)  where m = table size
```

### Method 2: Open Addressing (Linear Probing)

On collision, probe the next available slot.

```
Insert sequence: hash(A)=2, hash(B)=2, hash(C)=3

Step 1: Insert A at index 2
  [_, _, A, _, _]

Step 2: Insert B, hash=2, collision! Probe index 3
  [_, _, A, B, _]

Step 3: Insert C, hash=3, collision! Probe index 4
  [_, _, A, B, C]

Lookup B:
  1. hash(B) = 2 → index 2 has A, not B
  2. Probe index 3 → has B → found!

Problem: clustering — long runs of occupied slots degrade performance
```

### Method 3: Open Addressing (Quadratic Probing)

Probe at offsets 1, 4, 9, 16, ... to reduce clustering.

### Method 4: Double Hashing

Use a second hash function for probe step size: `(hash1(key) + i * hash2(key)) % size`.

### Comparison

| Aspect | Chaining | Open Addressing |
|---|---|---|
| Space | Extra pointers (linked list) | No extra pointers |
| Load factor | Can exceed 1.0 | Must stay below ~0.7 |
| Cache performance | Poor (pointer chasing) | Good (contiguous memory) |
| Deletion | Easy (remove from chain) | Tricky (needs tombstones) |
| Implementation | Simpler | More complex |

---

## 3. Python's Built-in Hash Structures

```python
# dict — hash map (key → value)
d = {"apple": 5, "banana": 2}
d["cherry"] = 8          # O(1) insert
val = d.get("apple", 0)  # O(1) lookup, default if missing

# set — hash set (keys only, no values)
s = {1, 2, 3}
s.add(4)        # O(1) insert
2 in s          # O(1) membership check

# collections.Counter — frequency map
from collections import Counter
freq = Counter("abracadabra")  # {'a':5, 'b':2, 'r':2, 'c':1, 'd':1}

# collections.defaultdict — dict with default factory
from collections import defaultdict
groups = defaultdict(list)
groups["fruit"].append("apple")  # no KeyError, auto-creates empty list
```

---

## 4. When to Use Hashing

| Scenario | Data Structure | Example |
|---|---|---|
| Check if element exists | `set` | "Have we seen this before?" |
| Count frequencies | `Counter` / `dict` | "How many times does X appear?" |
| Group by property | `defaultdict(list)` | "Group anagrams together" |
| Cache computed results | `dict` | Memoization, LRU cache |
| Map one value to another | `dict` | Two Sum (value → index) |
| Remove duplicates | `set` | Unique elements in O(n) |
| Track sliding window | `dict` / `Counter` | Character frequencies in window |

---

## 5. Solved Examples

### Example 1: Two Sum — Hash Approach (LeetCode #1)

**Problem:** Find two indices whose values sum to target.

**Why hashing:** For each element, we need to check if its complement exists — a classic O(1) lookup need.

```python
def two_sum(nums: list[int], target: int) -> list[int]:
    """
    Two Sum using hash map for O(1) complement lookup.
    
    Time:  O(n) — single pass, O(1) lookups
    Space: O(n) — hash map
    """
    seen = {}  # value → index
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []

# Walkthrough: nums = [3, 2, 4], target = 6
#
# i=0: num=3, comp=3, seen={} → miss, seen={3:0}
# i=1: num=2, comp=4, seen={3:0} → miss, seen={3:0, 2:1}
# i=2: num=4, comp=2, seen={3:0, 2:1} → hit! return [1, 2]
```

---

### Example 2: Subarray Sum Equals K (LeetCode #560)

**Problem:** Count the number of contiguous subarrays that sum to `k`.

**Key insight:** `sum(arr[i..j]) = prefix[j] - prefix[i]`. If `prefix[j] - k` has been seen before, we found a valid subarray.

```
nums = [1, 1, 1], k = 2

Index:    0    1    2
Value:    1    1    1
Prefix:   0    1    2    3
               ^    ^
               |    |
    prefix[2] - prefix[0] = 2 - 0 = 2 = k ✓
               prefix[3] - prefix[1] = 3 - 1 = 2 = k ✓
Count = 2
```

```python
from collections import defaultdict

def subarray_sum(nums: list[int], k: int) -> int:
    """
    Count subarrays with sum equal to k.
    
    Time:  O(n) — single pass
    Space: O(n) — hash map of prefix sums
    """
    count = 0
    prefix_sum = 0
    # Maps prefix_sum → how many times we've seen it
    sum_count = defaultdict(int)
    sum_count[0] = 1  # empty prefix has sum 0
    
    for num in nums:
        prefix_sum += num
        # If (prefix_sum - k) was seen, those are valid subarrays
        count += sum_count[prefix_sum - k]
        sum_count[prefix_sum] += 1
    
    return count

# Walkthrough: nums = [1, 2, 3], k = 3
# prefix=0, sum_count={0:1}
# num=1: prefix=1, check 1-3=-2 → 0 hits, sum_count={0:1, 1:1}
# num=2: prefix=3, check 3-3=0  → 1 hit!  count=1, sum_count={0:1, 1:1, 3:1}
# num=3: prefix=6, check 6-3=3  → 1 hit!  count=2, sum_count={0:1, 1:1, 3:1, 6:1}
# Answer: 2 → subarrays [1,2] and [3]
```

---

### Example 3: Longest Consecutive Sequence (LeetCode #128)

**Problem:** Find the length of the longest consecutive elements sequence. Must run in O(n).

**Approach:** Put all numbers in a set. For each number that is the *start* of a sequence (i.e., `num - 1` not in set), count how far the sequence extends.

```python
def longest_consecutive(nums: list[int]) -> int:
    """
    Find longest consecutive sequence.
    
    Time:  O(n) — each element visited at most twice
                  (once in loop, once in while extension)
    Space: O(n) — hash set
    """
    num_set = set(nums)
    longest = 0
    
    for num in num_set:
        # Only start counting from the beginning of a sequence
        if num - 1 not in num_set:
            current = num
            length = 1
            
            while current + 1 in num_set:
                current += 1
                length += 1
            
            longest = max(longest, length)
    
    return longest

# Walkthrough: nums = [100, 4, 200, 1, 3, 2]
# num_set = {1, 2, 3, 4, 100, 200}
#
# num=1: 0 not in set → start! 1→2→3→4, length=4
# num=2: 1 in set → skip (not a sequence start)
# num=3: 2 in set → skip
# num=4: 3 in set → skip
# num=100: 99 not in set → start! length=1
# num=200: 199 not in set → start! length=1
# Answer: 4
```

---

### Example 4: Group Anagrams (LeetCode #49)

**Problem:** Group words that are anagrams of each other.

```python
from collections import defaultdict

def group_anagrams(strs: list[str]) -> list[list[str]]:
    """
    Group anagrams using sorted string as hash key.
    
    Time:  O(n * k log k) — n words, k = max word length
    Space: O(n * k)
    """
    groups = defaultdict(list)
    for s in strs:
        key = tuple(sorted(s))
        groups[key].append(s)
    return list(groups.values())

# Frequency-based key (O(n * k) time):
def group_anagrams_v2(strs: list[str]) -> list[list[str]]:
    groups = defaultdict(list)
    for s in strs:
        freq = [0] * 26
        for c in s:
            freq[ord(c) - ord('a')] += 1
        groups[tuple(freq)].append(s)
    return list(groups.values())
```

---

### Example 5: Top K Frequent Elements (LeetCode #347)

**Problem:** Return the k most frequent elements.

**Approach:** Count frequencies, then use bucket sort for O(n) solution.

```
nums = [1,1,1,2,2,3], k = 2

Step 1: Count frequencies
  {1: 3, 2: 2, 3: 1}

Step 2: Bucket sort by frequency
  Index (freq):  0    1    2    3    4    5    6
  Bucket:        []  [3]  [2]  [1]  []   []   []
                           ↑    ↑
Step 3: Collect from right → [1, 2]   (top 2 frequent)
```

```python
from collections import Counter

def top_k_frequent(nums: list[int], k: int) -> list[int]:
    """
    Find k most frequent elements using bucket sort.
    
    Time:  O(n) — counting + bucket sort
    Space: O(n) — frequency map + buckets
    """
    freq = Counter(nums)
    
    # Buckets: index = frequency, value = list of elements with that frequency
    buckets = [[] for _ in range(len(nums) + 1)]
    for num, count in freq.items():
        buckets[count].append(num)
    
    # Collect top k from highest frequency buckets
    result = []
    for i in range(len(buckets) - 1, 0, -1):
        for num in buckets[i]:
            result.append(num)
            if len(result) == k:
                return result
    
    return result

# Alternative using heap (O(n log k)):
import heapq

def top_k_frequent_heap(nums: list[int], k: int) -> list[int]:
    freq = Counter(nums)
    return [x for x, _ in heapq.nlargest(k, freq.items(), key=lambda x: x[1])]
```

---

## 6. Practice Problems

| # | Problem | Difficulty | LeetCode | Key Technique |
|---|---------|-----------|----------|---------------|
| 1 | Contains Duplicate | Easy | #217 | Hash set |
| 2 | Valid Anagram | Easy | #242 | Frequency count |
| 3 | Ransom Note | Easy | #383 | Frequency count |
| 4 | Isomorphic Strings | Easy | #205 | Bidirectional mapping |
| 5 | Word Pattern | Easy | #290 | Bidirectional mapping |
| 6 | Longest Substring Without Repeating | Medium | #3 | Hash map + sliding window |
| 7 | 4Sum II | Medium | #454 | Hash map (pair sums) |
| 8 | Encode and Decode TinyURL | Medium | #535 | Hash map |
| 9 | LRU Cache | Medium | #146 | Hash map + doubly linked list |
| 10 | Minimum Window Substring | Hard | #76 | Hash map + sliding window |

---

## 7. Common Mistakes

1. **Unhashable keys** — Lists and dicts can't be dict keys or set elements. Use `tuple(sorted(list))` instead.
2. **Defaulting to `dict[key]`** — Raises `KeyError` if missing. Use `dict.get(key, default)` or `defaultdict`.
3. **Forgetting initial state** — In prefix sum + hash map patterns, always initialize `{0: 1}` or `{0: -1}`.
4. **Mutating keys** — If a key object is mutable and changes, the hash changes and lookup fails. Use immutable keys.
5. **Ignoring hash collisions in complexity** — Worst case is O(n) for hash table operations, not O(1).
6. **Using Counter incorrectly** — `Counter("abc")["z"]` returns 0, not `KeyError`. This is actually a feature.

---

## 8. Edge Cases Checklist

- Empty input
- Single element
- All elements the same
- All elements unique
- Negative numbers as keys
- Zero as a key (falsy but valid)
- Very large input (memory considerations)
- Negative values in prefix sum problems

---

## 9. Complexity Summary

| Operation | Average | Worst (bad hash) |
|---|---|---|
| Insert | O(1) | O(n) |
| Delete | O(1) | O(n) |
| Search | O(1) | O(n) |
| Space | O(n) | O(n) |

Python's dict/set use open addressing with random probing. Load factor is kept below 2/3 by resizing.

---

## 10. Real-World Applications

| Application | How Hashing Is Used |
|---|---|
| Database indexing | Hash indexes for O(1) row lookup |
| Caching (Redis, Memcached) | Key-value stores for fast retrieval |
| Load balancing | Consistent hashing to distribute requests |
| Deduplication | Hash fingerprints to detect duplicates |
| Compilers | Symbol tables mapping variable names to info |
| Git | SHA-1 hashes to identify commits and objects |
| Password storage | Salted hashes (bcrypt, argon2) |

---

## Interview Insights (From Real Interviews)

- When you need O(1) lookup + O(1) ordering → combine HashMap + Doubly Linked List (LRU pattern)
- `Counter` in Python is your best friend for frequency problems
- `collections.defaultdict` and `collections.OrderedDict` are interview utilities — know when to reach for each
- For "first unique" problems: maintain insertion-order with `OrderedDict` and mark as non-unique
- Python `dict` preserves insertion order (3.7+) — useful in LRU

### Common Mistakes Checklist
- Using a list for O(1) lookup (use `set` or `dict`)
- Confusing `defaultdict(list)` with `defaultdict(int)` — declare the right default type
- Not handling hash collisions in custom implementations
