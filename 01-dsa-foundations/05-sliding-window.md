# Sliding Window - Complete Foundation Guide

## 1. Concept Overview

The **sliding window** technique maintains a window (contiguous subarray/substring) that expands or contracts as it slides across the input. It converts O(n*k) or O(n^2) brute-force approaches into O(n).

### Core Insight
Instead of recomputing everything for each window position, **add the new element and remove the old element** — incremental update in O(1).

### Two Types

```
Type 1: FIXED-SIZE Window (size k)
+---+---+---+---+---+---+---+---+
| 1 | 3 | 2 | 6 | 2 | 8 | 1 | 5 |
+---+---+---+---+---+---+---+---+
[---k=3--]                          sum = 6
    [---k=3--]                      sum = 6 - 1 + 6 = 11
        [---k=3--]                  sum = 11 - 3 + 2 = 10
            ...slide...

Remove leftmost, add rightmost → O(1) per slide

Type 2: VARIABLE-SIZE Window
+---+---+---+---+---+---+---+---+
| a | b | c | a | b | c | b | b |
+---+---+---+---+---+---+---+---+
[--]                                expand → all unique
[------]                            expand → all unique
[---------]                         expand → 'a' repeats!
    [------]                        shrink from left until valid
    [---------]                     expand again...

Expand right to include more, shrink left when constraint violated.
```

---

## 2. Template Code

### Template 1: Fixed-Size Window

```python
def fixed_window(arr: list, k: int) -> ...:
    """
    Template for fixed-size sliding window.
    
    Time:  O(n)
    Space: O(1) (or O(k) if tracking window contents)
    """
    # Initialize first window
    window_sum = sum(arr[:k])
    best = window_sum
    
    # Slide the window
    for i in range(k, len(arr)):
        window_sum += arr[i]       # add new element (right end)
        window_sum -= arr[i - k]   # remove old element (left end)
        best = max(best, window_sum)
    
    return best
```

### Template 2: Variable-Size Window (Longest/Maximum)

```python
def variable_window_longest(s: str) -> int:
    """
    Find LONGEST window satisfying a condition.
    
    Pattern: expand right always, shrink left only when invalid.
    
    Time:  O(n) — each element added and removed at most once
    Space: O(k) — window state (hash map, counter, etc.)
    """
    window_state = {}  # track whatever the problem needs
    left = 0
    best = 0
    
    for right in range(len(s)):
        # EXPAND: add s[right] to window state
        update_state_add(window_state, s[right])
        
        # SHRINK: while window is invalid, remove from left
        while not is_valid(window_state):
            update_state_remove(window_state, s[left])
            left += 1
        
        # UPDATE: window [left..right] is valid
        best = max(best, right - left + 1)
    
    return best
```

### Template 3: Variable-Size Window (Shortest/Minimum)

```python
def variable_window_shortest(s: str, target) -> int:
    """
    Find SHORTEST window satisfying a condition.
    
    Pattern: expand right until valid, then shrink left as much as possible.
    
    Time:  O(n)
    Space: O(k)
    """
    window_state = {}
    left = 0
    best = float('inf')
    
    for right in range(len(s)):
        # EXPAND: add s[right] to window state
        update_state_add(window_state, s[right])
        
        # SHRINK: while window IS valid, try to minimize
        while is_valid(window_state):
            best = min(best, right - left + 1)
            update_state_remove(window_state, s[left])
            left += 1
    
    return best if best != float('inf') else 0
```

**Key difference:** For longest → update AFTER shrinking. For shortest → update BEFORE shrinking.

---

## 3. Visualizing Window Movement

```
Problem: Longest substring without repeating characters
s = "abcabcbb"

Step-by-step window:

right=0: [a]bcabcbb       chars={a}           len=1
right=1: [ab]cabcbb       chars={a,b}         len=2
right=2: [abc]abcbb       chars={a,b,c}       len=3
right=3: [abca]bcbb       'a' repeats!
          → shrink: a[bca]bcbb   still has 'a' at right
          → shrink: ab[ca]bcbb   chars={c,a}   len=2
          wait — let's use the optimized approach:
          
Optimized (jump left to last_seen[char]+1):
right=3: char='a', last at 0 → left = max(left, 0+1) = 1
         window = "bca", len=3
right=4: char='b', last at 1 → left = max(left, 1+1) = 2
         window = "cab", len=3
right=5: char='c', last at 2 → left = max(left, 2+1) = 3
         window = "abc", len=3
right=6: char='b', last at 4 → left = max(left, 4+1) = 5
         window = "cb", len=2
right=7: char='b', last at 6 → left = max(left, 6+1) = 7
         window = "b", len=1

Answer: 3
```

---

## 4. Solved Examples

### Example 1: Maximum Sum Subarray of Size K

**Problem:** Find maximum sum of any contiguous subarray of size k.

```
arr = [2, 1, 5, 1, 3, 2], k = 3

Window slides:
[2, 1, 5] 1  3  2    sum = 8
 2 [1, 5, 1] 3  2    sum = 8 - 2 + 1 = 7
 2  1 [5, 1, 3] 2    sum = 7 - 1 + 3 = 9  ← max
 2  1  5 [1, 3, 2]   sum = 9 - 5 + 2 = 6

Answer: 9
```

```python
def max_sum_subarray_k(arr: list[int], k: int) -> int:
    """
    Maximum sum of subarray of size k.
    
    Time:  O(n) — single pass after initial window
    Space: O(1)
    """
    if len(arr) < k:
        return 0
    
    # Initialize first window
    window_sum = sum(arr[:k])
    max_sum = window_sum
    
    # Slide the window
    for i in range(k, len(arr)):
        window_sum += arr[i] - arr[i - k]
        max_sum = max(max_sum, window_sum)
    
    return max_sum
```

---

### Example 2: Longest Substring Without Repeating Characters (LeetCode #3)

**Problem:** Find length of longest substring without repeating characters.

```python
def length_of_longest_substring(s: str) -> int:
    """
    Longest substring without repeating characters.
    
    Time:  O(n) — right pointer visits each char once,
                  left pointer only moves forward
    Space: O(min(n, 26)) — hash map of characters in window
    """
    char_index = {}  # char → most recent index
    left = 0
    max_len = 0
    
    for right in range(len(s)):
        char = s[right]
        
        # If char is in window, jump left past the previous occurrence
        if char in char_index and char_index[char] >= left:
            left = char_index[char] + 1
        
        char_index[char] = right
        max_len = max(max_len, right - left + 1)
    
    return max_len

# Alternative using set (more explicit shrinking):
def length_of_longest_substring_set(s: str) -> int:
    char_set = set()
    left = 0
    max_len = 0
    
    for right in range(len(s)):
        while s[right] in char_set:
            char_set.remove(s[left])
            left += 1
        char_set.add(s[right])
        max_len = max(max_len, right - left + 1)
    
    return max_len
```

---

### Example 3: Minimum Window Substring (LeetCode #76)

**Problem:** Find the minimum window in `s` that contains all characters of `t`.

**Approach:** Variable window, shrink when valid (shortest window pattern).

```
s = "ADOBECODEBANC", t = "ABC"

Need: {A:1, B:1, C:1}

Expand until we have all chars, then shrink:

ADOBECODEBANC
[ADOBEC]            → has A,B,C → len=6, shrink
 [DOBEC]            → missing A → expand
 [DOBECODEB]        → missing A → expand
 [DOBECODEBANC]     → has A,B,C → len=12, too long, shrink
  ...
         [BANC]     → has A,B,C → len=4 ← answer
```

```python
from collections import Counter

def min_window(s: str, t: str) -> str:
    """
    Minimum window substring containing all chars of t.
    
    Time:  O(n + m) — n=len(s), m=len(t)
    Space: O(m)     — frequency maps
    """
    if not t or not s:
        return ""
    
    need = Counter(t)         # characters we need
    have = 0                  # how many unique chars we have enough of
    required = len(need)      # how many unique chars we need
    
    window = {}               # current window character counts
    left = 0
    best = (float('inf'), 0, 0)  # (length, left, right)
    
    for right in range(len(s)):
        char = s[right]
        window[char] = window.get(char, 0) + 1
        
        # Check if this char's requirement is now fully met
        if char in need and window[char] == need[char]:
            have += 1
        
        # Shrink window while it's valid
        while have == required:
            # Update best
            window_len = right - left + 1
            if window_len < best[0]:
                best = (window_len, left, right)
            
            # Remove left char from window
            left_char = s[left]
            window[left_char] -= 1
            if left_char in need and window[left_char] < need[left_char]:
                have -= 1
            left += 1
    
    length, start, end = best
    return s[start:end + 1] if length != float('inf') else ""
```

---

### Example 4: Sliding Window Maximum (LeetCode #239)

**Problem:** Return array of maximum values in each window of size k.

**Approach:** Use a **monotonic deque** — maintain indices in decreasing order of their values. The front of the deque is always the max.

```
nums = [1, 3, -1, -3, 5, 3, 6, 7], k = 3

Window           Deque (indices)     Deque (values)    Max
[1, 3, -1]       [1, 2]             [3, -1]            3
[3, -1, -3]      [1, 2, 3]          [3, -1, -3]        3
[-1, -3, 5]      [4]                [5]                 5
[-3, 5, 3]       [4, 5]             [5, 3]              5
[5, 3, 6]        [6]                [6]                 6
[3, 6, 7]        [7]                [7]                 7

Output: [3, 3, 5, 5, 6, 7]

Monotonic deque invariant:
  - Values in deque are always DECREASING
  - Before adding new element, remove all smaller elements from back
  - Front element is always the maximum of current window
```

```python
from collections import deque

def max_sliding_window(nums: list[int], k: int) -> list[int]:
    """
    Maximum in each sliding window of size k using monotonic deque.
    
    Time:  O(n) — each element added and removed from deque at most once
    Space: O(k) — deque holds at most k indices
    """
    dq = deque()   # stores indices, values in decreasing order
    result = []
    
    for i in range(len(nums)):
        # Remove indices outside the window
        while dq and dq[0] < i - k + 1:
            dq.popleft()
        
        # Remove indices of elements smaller than current
        # (they can never be the max while current is in window)
        while dq and nums[dq[-1]] < nums[i]:
            dq.pop()
        
        dq.append(i)
        
        # Window is fully formed starting at i = k-1
        if i >= k - 1:
            result.append(nums[dq[0]])  # front is always the max
    
    return result
```

---

### Example 5: Permutation in String (LeetCode #567)

**Problem:** Check if any permutation of `s1` is a substring of `s2`.

**Approach:** Fixed-size window of `len(s1)` sliding over `s2`, comparing character frequencies.

```python
def check_inclusion(s1: str, s2: str) -> bool:
    """
    Check if s2 contains any permutation of s1.
    
    Time:  O(n) — n = len(s2), each step is O(1) with frequency array
    Space: O(1) — two arrays of size 26
    """
    if len(s1) > len(s2):
        return False
    
    k = len(s1)
    s1_freq = [0] * 26
    window_freq = [0] * 26
    
    # Build frequency of s1 and first window of s2
    for i in range(k):
        s1_freq[ord(s1[i]) - ord('a')] += 1
        window_freq[ord(s2[i]) - ord('a')] += 1
    
    if s1_freq == window_freq:
        return True
    
    # Slide the window
    for i in range(k, len(s2)):
        window_freq[ord(s2[i]) - ord('a')] += 1        # add right
        window_freq[ord(s2[i - k]) - ord('a')] -= 1    # remove left
        
        if window_freq == s1_freq:
            return True
    
    return False

# Optimized: instead of comparing arrays each time, track match count
def check_inclusion_optimized(s1: str, s2: str) -> bool:
    if len(s1) > len(s2):
        return False
    
    k = len(s1)
    s1_freq = [0] * 26
    window_freq = [0] * 26
    
    for i in range(k):
        s1_freq[ord(s1[i]) - ord('a')] += 1
        window_freq[ord(s2[i]) - ord('a')] += 1
    
    # Count how many of 26 chars have matching frequency
    matches = sum(1 for i in range(26) if s1_freq[i] == window_freq[i])
    
    if matches == 26:
        return True
    
    for i in range(k, len(s2)):
        # Add right character
        idx = ord(s2[i]) - ord('a')
        window_freq[idx] += 1
        if window_freq[idx] == s1_freq[idx]:
            matches += 1
        elif window_freq[idx] == s1_freq[idx] + 1:
            matches -= 1
        
        # Remove left character
        idx = ord(s2[i - k]) - ord('a')
        window_freq[idx] -= 1
        if window_freq[idx] == s1_freq[idx]:
            matches += 1
        elif window_freq[idx] == s1_freq[idx] - 1:
            matches -= 1
        
        if matches == 26:
            return True
    
    return False
```

---

## 5. Practice Problems

| # | Problem | Difficulty | LeetCode | Key Technique |
|---|---------|-----------|----------|---------------|
| 1 | Maximum Average Subarray I | Easy | #643 | Fixed window |
| 2 | Contains Duplicate II | Easy | #219 | Fixed window + set |
| 3 | Permutation in String | Medium | #567 | Fixed window + freq |
| 4 | Fruit Into Baskets | Medium | #904 | Variable window (at most 2 types) |
| 5 | Longest Repeating Character Replacement | Medium | #424 | Variable window + freq |
| 6 | Max Consecutive Ones III | Medium | #1004 | Variable window (at most k flips) |
| 7 | Subarrays with K Different Integers | Hard | #992 | Exactly K = atMost(K) - atMost(K-1) |
| 8 | Minimum Window Substring | Hard | #76 | Variable window (shortest) |
| 9 | Sliding Window Maximum | Hard | #239 | Monotonic deque |
| 10 | Substring with Concatenation of All Words | Hard | #30 | Fixed window + hash map |

---

## 6. Pattern Recognition

**How to identify a sliding window problem:**

| Signal | Window Type | Example |
|---|---|---|
| "Subarray/substring of size k" | Fixed | Max sum subarray of size k |
| "Longest subarray/substring with condition" | Variable (expand) | Longest without repeating |
| "Shortest/minimum subarray with condition" | Variable (shrink) | Min window substring |
| "At most K distinct" | Variable | Fruit Into Baskets |
| "Exactly K" → atMost(K) - atMost(K-1) | Variable | Subarrays with K different |
| "Contiguous" + "optimize" | Either | Most sliding window problems |
| "Permutation/anagram in string" | Fixed | Permutation in String |

### Decision Flowchart

```
Is it about contiguous subarray/substring?
├── No → Not sliding window
└── Yes
    ├── Fixed size given (k)?
    │   └── Yes → Fixed window
    └── No
        ├── Find LONGEST valid?
        │   └── Expand first, shrink when invalid
        └── Find SHORTEST valid?
            └── Expand until valid, shrink while valid
```

---

## 7. Common Mistakes

1. **Wrong initial window** — For fixed window, initialize with first k elements, not element 0.
2. **Off-by-one in window size** — Window `[left..right]` has size `right - left + 1`, not `right - left`.
3. **Not shrinking enough** — Use `while` (not `if`) when shrinking the window.
4. **Updating answer at wrong time** — For longest: update after shrinking. For shortest: update before shrinking.
5. **Forgetting to remove left element** — When shrinking, update the window state (decrement count, remove from set).
6. **Confusing "at most K" with "exactly K"** — `exactly(K) = atMost(K) - atMost(K-1)`.
7. **Not handling window smaller than k** — Check `len(arr) < k` upfront for fixed windows.

---

## 8. Edge Cases Checklist

- Array length < k (no valid window)
- k = 1 (each element is its own window)
- k = n (entire array is the window)
- All elements the same
- Empty array or string
- No valid window exists (return 0 or "")
- Window needs to contain specific elements that don't exist in input
- Single character string with k = 1

---

## 9. Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Brute force (check all subarrays) | O(n * k) or O(n^2) | O(1) | Recomputes for each window |
| Fixed sliding window | O(n) | O(1) | Incremental update |
| Variable sliding window | O(n) | O(k) | Each element enters/exits once |
| Sliding window + monotonic deque | O(n) | O(k) | For min/max in window |

The key invariant: **each element is added to the window at most once and removed at most once**, giving O(n) total even though there's a nested while loop.

---

## 10. Real-World Applications

| Application | How Sliding Window Is Used |
|---|---|
| Network monitoring | Compute throughput/latency over last N seconds |
| Stock analysis | Moving averages (SMA, EMA) over k-day windows |
| Rate limiting | Track requests in a time window |
| Text analysis | N-gram extraction (sliding window of N words) |
| Video streaming | Buffer management, frame processing in chunks |
| Anomaly detection | Detect spikes in metrics over rolling windows |
| DNA analysis | Finding motifs in fixed-length subsequences |
