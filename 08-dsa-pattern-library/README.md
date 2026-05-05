# DSA Pattern Library — Interview Quick Reference

A comprehensive catalog of algorithmic patterns. For each pattern: what it is,
how to recognize it, template code, visual, and real problems.

---

## Table of Contents

1. [Sliding Window](#1-sliding-window)
2. [Two Pointers](#2-two-pointers)
3. [Fast & Slow Pointer](#3-fast--slow-pointer)
4. [Merge Intervals](#4-merge-intervals)
5. [Top K Elements](#5-top-k-elements)
6. [Binary Search Patterns](#6-binary-search-patterns)
7. [Backtracking](#7-backtracking)
8. [Dynamic Programming Patterns](#8-dynamic-programming-patterns)
9. [Monotonic Stack](#9-monotonic-stack)
10. [BFS / DFS Patterns](#10-bfs--dfs-patterns)
11. [Prefix Sum](#11-prefix-sum)
12. [Cyclic Sort](#12-cyclic-sort)
13. [Trie Patterns](#13-trie-patterns)
14. [Union-Find / Disjoint Set Union](#14-union-find--disjoint-set-union)
15. [Greedy Patterns](#15-greedy-patterns)
16. [Matrix / Grid BFS-DFS](#16-matrix--grid-bfs-dfs)
17. [Linked List Manipulation](#17-linked-list-manipulation)
18. [Stack-Based Parsing](#18-stack-based-parsing)
19. [Binary Search on Answer](#19-binary-search-on-answer)
20. [Segment Tree / Binary Indexed Tree (BIT)](#20-segment-tree--binary-indexed-tree-bit)

---

## 1. Sliding Window

### Description

Maintain a window over a contiguous subarray/substring. Slide it right, adjusting
the left boundary to maintain a constraint.

### Recognition Cues

- "contiguous subarray/substring"
- "maximum/minimum length subarray with condition"
- "at most k distinct characters"
- "sum equals/exceeds target"

### Visualization

```
Fixed window (size 3):
  arr = [1, 3, 2, 6, -1, 4, 1, 8, 2]
         ├──────┤                       sum = 6
            ├──────┤                    sum = 11
               ├──────┤                 sum = 7
                  ...

Variable window (sum >= 7):
  arr = [2, 1, 5, 2, 3, 2]
         L     R              sum=8 ≥ 7, shrink left
            L  R              sum=6 < 7, expand right
            L     R           sum=8 ≥ 7, shrink left
               L  R           sum=7 ≥ 7, record len=2
```

### Template — Fixed Window

```python
def fixed_window(arr: list[int], k: int) -> int:
    window_sum = sum(arr[:k])
    best = window_sum
    for i in range(k, len(arr)):
        window_sum += arr[i] - arr[i - k]   # slide
        best = max(best, window_sum)
    return best
```

### Template — Variable Window

```python
def variable_window(s: str, k: int) -> int:
    """Longest substring with at most k distinct chars."""
    freq = {}
    left = 0
    best = 0
    for right in range(len(s)):
        freq[s[right]] = freq.get(s[right], 0) + 1

        while len(freq) > k:           # shrink until valid
            freq[s[left]] -= 1
            if freq[s[left]] == 0:
                del freq[s[left]]
            left += 1

        best = max(best, right - left + 1)
    return best
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Maximum Average Subarray I (LC 643) | Easy | Fixed |
| Longest Substring Without Repeating Characters (LC 3) | Medium | Variable |
| Minimum Window Substring (LC 76) | Hard | Variable, shrink to optimize |
| Permutation in String (LC 567) | Medium | Fixed, frequency match |
| Sliding Window Maximum (LC 239) | Hard | Deque-based |

---

## 2. Two Pointers

### Description

Use two pointers that move through the data, either from opposite ends or in
the same direction, to solve the problem in a single pass.

### Recognition Cues

- "sorted array" + "find pair with sum/difference"
- "remove duplicates in place"
- "compare from both ends" (palindrome)
- "partition elements"

### Visualization

```
Opposite direction (Two Sum II, sorted):
  arr = [1, 2, 4, 6, 8, 10]   target = 10
         L                 R   sum=11 > 10, R--
         L              R      sum=9  < 10, L++
            L           R      sum=12 > 10, R--
            L        R         sum=8  < 10, L++
               L     R         sum=10 = target ✓

Same direction (Remove Duplicates):
  arr = [1, 1, 2, 2, 3]
         S  F                  1==1, skip
         S     F               1!=2, write → [1,2,2,2,3], S++
            S     F            2==2, skip
            S        F         2!=3, write → [1,2,3,2,3], S++
  Result: first 3 elements = [1, 2, 3]
```

### Template — Opposite Direction

```python
def two_sum_sorted(arr: list[int], target: int) -> tuple[int, int]:
    left, right = 0, len(arr) - 1
    while left < right:
        s = arr[left] + arr[right]
        if s == target:
            return left, right
        elif s < target:
            left += 1
        else:
            right -= 1
    return -1, -1
```

### Template — Same Direction (Slow/Fast Write Pointer)

```python
def remove_duplicates(nums: list[int]) -> int:
    if not nums:
        return 0
    slow = 0
    for fast in range(1, len(nums)):
        if nums[fast] != nums[slow]:
            slow += 1
            nums[slow] = nums[fast]
    return slow + 1
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Two Sum II (LC 167) | Medium | Opposite |
| 3Sum (LC 15) | Medium | Fix one + opposite |
| Container With Most Water (LC 11) | Medium | Opposite |
| Trapping Rain Water (LC 42) | Hard | Opposite |
| Sort Colors (LC 75) | Medium | Dutch National Flag, 3 pointers |

---

## 3. Fast & Slow Pointer

### Description

Two pointers moving at different speeds through a linked list or sequence.
Detects cycles and finds midpoints.

### Recognition Cues

- "detect cycle in linked list"
- "find middle of linked list"
- "happy number"
- "find duplicate number" (Floyd's)

### Visualization

```
Cycle detection:
  1 → 2 → 3 → 4 → 5
              ↑         ↓
              8 ← 7 ← 6

  Step  Slow  Fast
   0     1     1
   1     2     3
   2     3     5
   3     4     7
   4     5     4
   5     6     6  ← meet! Cycle exists.

Finding middle:
  1 → 2 → 3 → 4 → 5 → None
  S         F              after 1 step
      S              F     after 2 steps
          S              F=None  → slow is at middle (3)
```

### Template

```python
def has_cycle(head) -> bool:
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            return True
    return False

def find_middle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow

def find_cycle_start(head):
    """Floyd's: after meeting, reset one pointer to head. Both move 1 step."""
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            break
    else:
        return None
    slow = head
    while slow is not fast:
        slow = slow.next
        fast = fast.next
    return slow
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Linked List Cycle (LC 141) | Easy | Detect |
| Linked List Cycle II (LC 142) | Medium | Find start |
| Middle of Linked List (LC 876) | Easy | Find middle |
| Happy Number (LC 202) | Easy | Cycle in sequence |
| Find the Duplicate Number (LC 287) | Medium | Floyd's on array |

---

## 4. Merge Intervals

### Description

Process intervals by sorting, then merging or comparing overlapping ones.

### Recognition Cues

- "merge overlapping intervals"
- "insert interval"
- "meeting rooms"
- "intervals" / "time ranges" in problem statement

### Visualization

```
Input:   [1,3]  [2,6]  [8,10]  [15,18]

Timeline:
  [===]
    [========]
                 [====]
                            [=====]
After sort by start:
  [1,3] overlaps [2,6] → merge → [1,6]
  [1,6] no overlap [8,10] → keep both
  [8,10] no overlap [15,18] → keep

Result:  [1,6]  [8,10]  [15,18]
```

### Template

```python
def merge_intervals(intervals: list[list[int]]) -> list[list[int]]:
    intervals.sort()
    merged = [intervals[0]]
    for start, end in intervals[1:]:
        if start <= merged[-1][1]:        # overlap
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])
    return merged
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Merge Intervals (LC 56) | Medium | Core |
| Insert Interval (LC 57) | Medium | Insert + merge |
| Non-overlapping Intervals (LC 435) | Medium | Min removals |
| Meeting Rooms II (LC 253) | Medium | Count overlaps |
| Interval List Intersections (LC 986) | Medium | Two sorted lists |

---

## 5. Top K Elements

### Description

Use a heap to efficiently find the k largest/smallest/most frequent elements.

### Recognition Cues

- "k largest / smallest"
- "k most frequent"
- "k closest points"
- "sort, but only need top k"

### Visualization

```
Find 3rd largest in [3, 2, 1, 5, 6, 4]:

Min-heap of size 3:
  Process 3: heap = [3]
  Process 2: heap = [2, 3]
  Process 1: heap = [1, 2, 3]
  Process 5: 5 > 1, replace → heap = [2, 3, 5]
  Process 6: 6 > 2, replace → heap = [3, 5, 6]
  Process 4: 4 > 3, replace → heap = [4, 5, 6]

  heap[0] = 4 → 3rd largest ✓
```

### Template

```python
import heapq

def top_k_largest(nums: list[int], k: int) -> list[int]:
    """Use min-heap of size k. Time: O(n log k)"""
    return heapq.nlargest(k, nums)

def top_k_frequent(nums: list[int], k: int) -> list[int]:
    """Bucket sort approach. Time: O(n)"""
    from collections import Counter
    count = Counter(nums)
    # Bucket: index = frequency, value = list of nums
    buckets = [[] for _ in range(len(nums) + 1)]
    for num, freq in count.items():
        buckets[freq].append(num)

    result = []
    for i in range(len(buckets) - 1, -1, -1):
        for num in buckets[i]:
            result.append(num)
            if len(result) == k:
                return result
    return result
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Kth Largest Element (LC 215) | Medium | Min-heap or quickselect |
| Top K Frequent Elements (LC 347) | Medium | Heap or bucket sort |
| K Closest Points to Origin (LC 973) | Medium | Max-heap of size k |
| Sort Characters By Frequency (LC 451) | Medium | Frequency + heap |
| Reorganize String (LC 767) | Medium | Max-heap, alternate chars |

---

## 6. Binary Search Patterns

### Description

Divide the search space in half each iteration. Works on sorted data or on
monotonic answer spaces.

### Recognition Cues

- "sorted array"
- "find minimum/maximum that satisfies condition"
- "search in rotated sorted array"
- "minimize the maximum" / "maximize the minimum"

### Visualization

```
Standard binary search for target=7:
  arr = [1, 3, 5, 7, 9, 11, 13]
         L        M           R    M=7, found!

Answer binary search (min capacity to ship in D days):
  weights = [1,2,3,4,5,6,7,8,9,10], D=5

  Search space: [max(weights)=10, sum(weights)=55]
  lo=10, hi=55
    mid=32 → can ship in 2 days  → hi=32
    mid=21 → can ship in 3 days  → hi=21
    mid=15 → can ship in 5 days  → hi=15
    mid=12 → can ship in 5 days  → hi=12
    mid=11 → can ship in 5 days  → hi=11
    mid=10 → can ship in 6 days  → lo=11
  Answer: 11 ✗ wait...
  (Exact answer is 15 for this specific problem)
```

### Template — Standard

```python
def binary_search(arr: list[int], target: int) -> int:
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

### Template — Left Boundary (first occurrence)

```python
def bisect_left(arr: list[int], target: int) -> int:
    lo, hi = 0, len(arr)
    while lo < hi:
        mid = (lo + hi) // 2
        if arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid
    return lo
```

### Template — Answer Binary Search

```python
def answer_binary_search():
    """Find minimum value that satisfies condition."""
    lo, hi = MIN_ANSWER, MAX_ANSWER
    while lo < hi:
        mid = (lo + hi) // 2
        if condition(mid):      # feasible?
            hi = mid            # try smaller
        else:
            lo = mid + 1        # need bigger
    return lo

def condition(value) -> bool:
    """Check if 'value' is a feasible answer."""
    ...
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Search in Rotated Sorted Array (LC 33) | Medium | Modified BS |
| Find First and Last Position (LC 34) | Medium | bisect_left + bisect_right |
| Capacity to Ship Packages (LC 1011) | Medium | Answer BS |
| Koko Eating Bananas (LC 875) | Medium | Answer BS |
| Median of Two Sorted Arrays (LC 4) | Hard | BS on partition |

---

## 7. Backtracking

### Description

Systematically explore all candidates. Build solutions incrementally, and
**backtrack** (undo) when a partial solution cannot lead to a valid answer.

### Recognition Cues

- "generate all subsets / permutations / combinations"
- "find all valid configurations"
- "N-Queens", "Sudoku"
- "word search", "path finding with constraints"

### Visualization — Decision Tree for Subsets

```
nums = [1, 2, 3]

                     []
              /       |       \
           [1]       [2]      [3]
          /   \       |
       [1,2] [1,3]  [2,3]
        |
     [1,2,3]

Each node = one valid subset
```

### Template — Subsets

```python
def subsets(nums: list[int]) -> list[list[int]]:
    result = []

    def backtrack(start: int, path: list[int]):
        result.append(path[:])              # record every node
        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()                      # backtrack

    backtrack(0, [])
    return result
```

### Template — Permutations

```python
def permutations(nums: list[int]) -> list[list[int]]:
    result = []

    def backtrack(path: list[int], used: set):
        if len(path) == len(nums):
            result.append(path[:])
            return
        for num in nums:
            if num not in used:
                used.add(num)
                path.append(num)
                backtrack(path, used)
                path.pop()
                used.remove(num)

    backtrack([], set())
    return result
```

### Template — Combinations (choose k from n)

```python
def combinations(n: int, k: int) -> list[list[int]]:
    result = []

    def backtrack(start: int, path: list[int]):
        if len(path) == k:
            result.append(path[:])
            return
        # Pruning: need (k - len(path)) more, so stop early
        for i in range(start, n - (k - len(path)) + 2):
            path.append(i)
            backtrack(i + 1, path)
            path.pop()

    backtrack(1, [])
    return result
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Subsets (LC 78) | Medium | Subsets |
| Permutations (LC 46) | Medium | Permutations |
| Combination Sum (LC 39) | Medium | Combinations with repeats |
| N-Queens (LC 51) | Hard | Constraint satisfaction |
| Word Search (LC 79) | Medium | Grid backtracking |

---

## 8. Dynamic Programming Patterns

> Full details in Module 06. This is a quick-reference summary.

### Core DP Categories

```
┌──────────────────────────┬─────────────────────────────────────────┐
│ Pattern                  │ Examples                                │
├──────────────────────────┼─────────────────────────────────────────┤
│ Linear DP (1D)           │ Climbing Stairs, House Robber,          │
│                          │ Maximum Subarray                        │
├──────────────────────────┼─────────────────────────────────────────┤
│ Grid DP (2D)             │ Unique Paths, Minimum Path Sum,         │
│                          │ Dungeon Game                            │
├──────────────────────────┼─────────────────────────────────────────┤
│ String DP                │ Longest Common Subsequence,             │
│                          │ Edit Distance, Palindrome Substring     │
├──────────────────────────┼─────────────────────────────────────────┤
│ Knapsack                 │ 0/1 Knapsack, Coin Change,              │
│                          │ Partition Equal Subset Sum               │
├──────────────────────────┼─────────────────────────────────────────┤
│ Interval DP              │ Burst Balloons, Matrix Chain Multiply   │
├──────────────────────────┼─────────────────────────────────────────┤
│ State Machine DP         │ Best Time to Buy and Sell Stock series   │
├──────────────────────────┼─────────────────────────────────────────┤
│ Bitmask DP               │ Travelling Salesman, Assign Cookies     │
├──────────────────────────┼─────────────────────────────────────────┤
│ Tree DP                  │ House Robber III, Diameter of Tree      │
└──────────────────────────┴─────────────────────────────────────────┘
```

### Recognition Cues

- "count number of ways"
- "minimum/maximum cost/profit"
- "can you reach / is it possible"
- Overlapping subproblems + optimal substructure

### Universal Template

```python
def dp_template(params):
    # 1. Define state: dp[i] = answer for subproblem ending at i
    # 2. Base case
    dp = [0] * (n + 1)
    dp[0] = base_value

    # 3. Transition
    for i in range(1, n + 1):
        dp[i] = some_function(dp[i-1], dp[i-2], ...)

    # 4. Answer
    return dp[n]
```

### Key Problems

| Problem | Pattern |
|---------|---------|
| Climbing Stairs (LC 70) | Linear DP |
| Coin Change (LC 322) | Unbounded knapsack |
| Longest Common Subsequence (LC 1143) | String DP |
| Edit Distance (LC 72) | String DP |
| Best Time to Buy/Sell Stock with Cooldown (LC 309) | State machine |

---

## 9. Monotonic Stack

### Description

A stack that maintains elements in strictly increasing or decreasing order.
Used to find the **next greater/smaller element** efficiently.

### Recognition Cues

- "next greater element"
- "next smaller element"
- "largest rectangle in histogram"
- "stock span" / "daily temperatures"

### Visualization

```
Find Next Greater Element for [2, 1, 2, 4, 3]:

Process right to left, maintain decreasing stack:

i=4: val=3, stack=[]        → NGE[4]=-1,  stack=[3]
i=3: val=4, stack=[3]       → pop 3 (≤4), stack=[] → NGE[3]=-1, stack=[4]
i=2: val=2, stack=[4]       → NGE[2]=4,   stack=[2,4]
i=1: val=1, stack=[2,4]     → NGE[1]=2,   stack=[1,2,4]
i=0: val=2, stack=[1,2,4]   → pop 1 (≤2), pop 2 (≤2) → NGE[0]=4, stack=[2,4]

Result: [4, 2, 4, -1, -1]
```

### Template — Next Greater Element

```python
def next_greater(nums: list[int]) -> list[int]:
    """
    Time: O(n)  Space: O(n)
    Each element pushed/popped at most once.
    """
    n = len(nums)
    result = [-1] * n
    stack = []  # stores indices

    for i in range(n - 1, -1, -1):
        while stack and nums[stack[-1]] <= nums[i]:
            stack.pop()
        if stack:
            result[i] = nums[stack[-1]]
        stack.append(i)
    return result
```

### Template — Largest Rectangle in Histogram

```python
def largest_rectangle(heights: list[int]) -> int:
    """
    Maintain increasing stack of indices.
    When we encounter a shorter bar, pop and calculate area.
    Time: O(n)  Space: O(n)
    """
    stack = []
    max_area = 0
    heights.append(0)  # sentinel

    for i, h in enumerate(heights):
        while stack and heights[stack[-1]] > h:
            height = heights[stack.pop()]
            width = i if not stack else i - stack[-1] - 1
            max_area = max(max_area, height * width)
        stack.append(i)

    heights.pop()  # remove sentinel
    return max_area
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Daily Temperatures (LC 739) | Medium | Next warmer day |
| Next Greater Element I (LC 496) | Easy | Hash + mono stack |
| Largest Rectangle in Histogram (LC 84) | Hard | Increasing stack |
| Maximal Rectangle (LC 85) | Hard | Histogram per row |
| Trapping Rain Water (LC 42) | Hard | Can also use mono stack |

---

## 10. BFS / DFS Patterns

### Description

Fundamental graph/tree traversal. BFS explores level by level (shortest path in
unweighted graphs). DFS goes deep first (path finding, cycle detection, topological sort).

### Recognition Cues

- BFS: "shortest path", "minimum steps", "level-order", "nearest"
- DFS: "all paths", "connected components", "cycle detection", "topological sort"

### Visualization

```
Graph:
    1 ─── 2
    |     |
    3 ─── 4 ─── 5

BFS from 1:  Queue          Visited
  [1]                       {1}
  [2, 3]    (neighbors of 1) {1,2,3}
  [3, 4]    (neighbor of 2)  {1,2,3,4}
  [4]       (neighbor 4 already queued)
  [5]       (neighbor of 4)  {1,2,3,4,5}

Level order:  Level 0: [1]
              Level 1: [2, 3]
              Level 2: [4]
              Level 3: [5]

DFS from 1 (recursive):  1 → 2 → 4 → 3 → 5
```

### Template — BFS (Level Order)

```python
from collections import deque

def bfs_levels(graph: dict, start: int) -> list[list[int]]:
    visited = {start}
    queue = deque([start])
    levels = []

    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node)
            for neighbor in graph[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)
        levels.append(level)
    return levels
```

### Template — DFS (Iterative)

```python
def dfs(graph: dict, start: int) -> list[int]:
    visited = set()
    stack = [start]
    order = []

    while stack:
        node = stack.pop()
        if node in visited:
            continue
        visited.add(node)
        order.append(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                stack.append(neighbor)
    return order
```

### Template — Topological Sort (Kahn's BFS)

```python
from collections import deque

def topological_sort(n: int, edges: list[tuple[int, int]]) -> list[int]:
    """edges: list of (u, v) meaning u → v"""
    adj = [[] for _ in range(n)]
    indegree = [0] * n
    for u, v in edges:
        adj[u].append(v)
        indegree[v] += 1

    queue = deque(i for i in range(n) if indegree[i] == 0)
    order = []

    while queue:
        node = queue.popleft()
        order.append(node)
        for v in adj[node]:
            indegree[v] -= 1
            if indegree[v] == 0:
                queue.append(v)

    return order if len(order) == n else []  # empty = cycle
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Binary Tree Level Order Traversal (LC 102) | Medium | BFS |
| Number of Islands (LC 200) | Medium | BFS/DFS flood fill |
| Course Schedule (LC 207) | Medium | Topological sort |
| Word Ladder (LC 127) | Hard | BFS shortest path |
| Clone Graph (LC 133) | Medium | BFS/DFS + hashmap |

---

## 11. Prefix Sum

### Description

Precompute cumulative sums to answer range-sum queries in O(1).

### Recognition Cues

- "subarray sum equals k"
- "range sum query"
- "number of subarrays with sum..."
- "contiguous subarray" + "sum"

### Visualization

```
arr        = [1, 2, 3, 4, 5]
prefix     = [0, 1, 3, 6, 10, 15]
              ↑
              sentinel (prefix[0] = 0)

Sum of arr[1..3] = prefix[4] - prefix[1] = 10 - 1 = 9
                 = 2 + 3 + 4 = 9  ✓

For "subarray sum = k":
  If prefix[j] - prefix[i] = k, then subarray [i..j-1] has sum k.
  → Store prefix sums in hashmap, look for (current_prefix - k).
```

### Template — Build Prefix Sum

```python
def build_prefix(arr: list[int]) -> list[int]:
    prefix = [0] * (len(arr) + 1)
    for i in range(len(arr)):
        prefix[i + 1] = prefix[i] + arr[i]
    return prefix

def range_sum(prefix: list[int], left: int, right: int) -> int:
    """Sum of arr[left..right] inclusive."""
    return prefix[right + 1] - prefix[left]
```

### Template — Subarray Sum Equals K

```python
def subarray_sum_k(nums: list[int], k: int) -> int:
    """
    Count subarrays with sum exactly k.
    Time: O(n)  Space: O(n)
    """
    count = 0
    prefix = 0
    seen = {0: 1}  # prefix_sum → frequency

    for num in nums:
        prefix += num
        count += seen.get(prefix - k, 0)
        seen[prefix] = seen.get(prefix, 0) + 1

    return count
```

### 2D Prefix Sum

```
Matrix:         Prefix:
1  2  3         0  0  0  0
4  5  6         0  1  3  6
7  8  9         0  5  12 21
                0  12 27 45

Sum of submatrix (r1,c1)→(r2,c2):
  = P[r2+1][c2+1] - P[r1][c2+1] - P[r2+1][c1] + P[r1][c1]
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Range Sum Query (LC 303) | Easy | Basic prefix sum |
| Subarray Sum Equals K (LC 560) | Medium | Prefix + hashmap |
| Continuous Subarray Sum (LC 523) | Medium | Prefix mod k |
| Product of Array Except Self (LC 238) | Medium | Prefix product |
| Range Sum Query 2D (LC 304) | Medium | 2D prefix sum |

---

## 12. Cyclic Sort

### Description

When given an array containing numbers in the range `[0, n]` or `[1, n]`, place
each number at its correct index by swapping. Then scan for mismatches.

### Recognition Cues

- "numbers in range 1 to n"
- "find the missing number"
- "find the duplicate"
- "first missing positive"
- Array length ≈ range of values

### Visualization

```
Find missing number in [3, 0, 1] (range 0..3):

Place each num at index = num:
  i=0: nums[0]=3, should be at index 3 (out of bounds), skip → i++
  i=1: nums[1]=0, should be at index 0, swap → [0, 3, 1], check again
  i=1: nums[1]=3, out of bounds, skip → i++
  i=2: nums[2]=1, should be at index 1, swap → [0, 1, 3]

After sort: [0, 1, 3]
Expected:   [0, 1, 2]  ← index 2 has wrong value → missing = 2
```

### Template

```python
def cyclic_sort(nums: list[int]) -> None:
    """Place nums[i] at index nums[i]. For range [0, n]."""
    i = 0
    while i < len(nums):
        correct = nums[i]
        if correct < len(nums) and nums[correct] != nums[i]:
            nums[i], nums[correct] = nums[correct], nums[i]
        else:
            i += 1

def find_missing(nums: list[int]) -> int:
    cyclic_sort(nums)
    for i in range(len(nums)):
        if nums[i] != i:
            return i
    return len(nums)
```

### Template — First Missing Positive

```python
def first_missing_positive(nums: list[int]) -> int:
    """
    Only care about values in [1, n]. Place val at index val-1.
    Time: O(n)  Space: O(1)
    """
    n = len(nums)
    i = 0
    while i < n:
        correct = nums[i] - 1  # target index
        if 0 < nums[i] <= n and nums[correct] != nums[i]:
            nums[i], nums[correct] = nums[correct], nums[i]
        else:
            i += 1

    for i in range(n):
        if nums[i] != i + 1:
            return i + 1
    return n + 1
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Missing Number (LC 268) | Easy | Range [0, n] |
| Find All Numbers Disappeared (LC 448) | Easy | Multiple missing |
| Find the Duplicate Number (LC 287) | Medium | Duplicate detection |
| First Missing Positive (LC 41) | Hard | Range [1, n] |
| Set Mismatch (LC 645) | Easy | One missing + one duplicate |

---

## 13. Trie Patterns

### Description

A tree-like data structure for storing strings where each node represents a
character. Enables efficient prefix-based operations.

### Recognition Cues

- "prefix"
- "autocomplete"
- "dictionary"
- "word search"
- "starts with"

### Visualization

```
Insert: ["apple", "app", "apt", "bat"]

            (root)
           /      \
          a        b
          |        |
          p        a
         / \       |
        p   t*     t*
        |
        l
        |
        e*

  * = end of word

  search("app")     → True  (ends at p*)
  search("ap")      → False (p not marked as end)
  startsWith("ap")  → True  (path exists)
  search("bat")     → True
  startsWith("ba")  → True
```

### Template

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_end = True

    def search(self, word: str) -> bool:
        node = self._find(word)
        return node is not None and node.is_end

    def startsWith(self, prefix: str) -> bool:
        return self._find(prefix) is not None

    def _find(self, prefix: str) -> TrieNode | None:
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return None
            node = node.children[ch]
        return node
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Implement Trie (LC 208) | Medium | Core |
| Word Search II (LC 212) | Hard | Trie + backtracking on grid |
| Add and Search Words (LC 211) | Medium | Trie + DFS with wildcards |
| Longest Common Prefix (LC 14) | Easy | Trie approach |
| Longest Word in Dictionary (LC 720) | Medium | Trie + BFS/DFS |

---

## 14. Union-Find / Disjoint Set Union

### Description

A data structure that tracks elements partitioned into disjoint sets. Supports
near-constant time union and find operations with path compression and union
by rank.

### Recognition Cues

- "connected components"
- "group"
- "merge"
- "connected"
- "redundant"

### Visualization

```
Union operations on elements {0, 1, 2, 3, 4, 5}:

Initial: each element is its own parent
  parent: [0, 1, 2, 3, 4, 5]
  rank:   [0, 0, 0, 0, 0, 0]

union(0, 1):        union(2, 3):        union(0, 2):
  0                   2                   0
  |                   |                  / \
  1                   3                 1   2
                                            |
                                            3

union(4, 5):        union(0, 4):
  4                   0
  |                 / | \
  5                1  2   4
                      |   |
                      3   5

After find(3) with path compression:
  0 ← 3 now points directly to 0
  parent: [0, 0, 0, 0, 0, 4]  (tree flattened)

  Before compression:     After compression:
      0                      0
     / \                  / | | \ \
    1   2                1  2  3  4  5
        |                
        3                
```

### Template

```python
class UnionFind:
    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank = [0] * n
        self.components = n

    def find(self, x: int) -> int:
        """Find root with path compression."""
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        """Union by rank. Returns False if already connected."""
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False
        if self.rank[rx] < self.rank[ry]:
            rx, ry = ry, rx
        self.parent[ry] = rx
        if self.rank[rx] == self.rank[ry]:
            self.rank[rx] += 1
        self.components -= 1
        return True

    def connected(self, x: int, y: int) -> bool:
        return self.find(x) == self.find(y)
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Number of Islands (LC 200) | Medium | UF approach (alternative to BFS/DFS) |
| Redundant Connection (LC 684) | Medium | Detect cycle with UF |
| Accounts Merge (LC 721) | Medium | Group by common emails |
| Number of Provinces (LC 547) | Medium | Connected components |
| Number of Operations to Make Network Connected (LC 1319) | Medium | Count components |

---

## 15. Greedy Patterns

### Description

Make the locally optimal choice at each step, hoping to find the global optimum.
Works when the problem has the greedy-choice property and optimal substructure.

### Recognition Cues

- "minimum/maximum"
- "optimal"
- "schedule"
- "interval"
- "jump"

### Sub-Patterns

```
1. Interval Scheduling: sort by end time, greedily pick non-overlapping
2. Fractional Selection: sort by value/weight ratio, pick best first
3. Jump/Reach: track the maximum reachable position as you scan
```

### Visualization — Interval Scheduling

```
Intervals:  [1,4] [2,3] [3,5] [4,7] [6,8]

Sort by end time:
  [2,3]  [1,4]  [3,5]  [4,7]  [6,8]

Greedy selection:
  Pick [2,3]  → last_end = 3
  Skip [1,4]  (1 < 3, overlaps)
  Pick [3,5]  → last_end = 5
  Skip [4,7]  (4 < 5, overlaps)
  Pick [6,8]  → last_end = 8

Maximum non-overlapping: 3 intervals
```

### Template — Interval Scheduling (Max Non-Overlapping)

```python
def max_non_overlapping(intervals: list[list[int]]) -> int:
    """
    Maximum number of non-overlapping intervals.
    Sort by end time, greedily pick earliest-ending non-overlapping.
    Time: O(n log n)  Space: O(1)
    """
    intervals.sort(key=lambda x: x[1])
    count = 0
    last_end = float('-inf')

    for start, end in intervals:
        if start >= last_end:
            count += 1
            last_end = end

    return count
```

### Template — Jump Game

```python
def can_jump(nums: list[int]) -> bool:
    """LC 55: Can you reach the last index?"""
    max_reach = 0
    for i in range(len(nums)):
        if i > max_reach:
            return False
        max_reach = max(max_reach, i + nums[i])
    return True

def jump_game_ii(nums: list[int]) -> int:
    """LC 45: Minimum jumps to reach end."""
    jumps = 0
    current_end = 0
    farthest = 0
    for i in range(len(nums) - 1):
        farthest = max(farthest, i + nums[i])
        if i == current_end:
            jumps += 1
            current_end = farthest
    return jumps
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Non-overlapping Intervals (LC 435) | Medium | Min removals = n - max_non_overlapping |
| Jump Game (LC 55) | Medium | Reachability |
| Jump Game II (LC 45) | Medium | Min jumps (BFS-like greedy) |
| Gas Station (LC 134) | Medium | Circular greedy |
| Partition Labels (LC 763) | Medium | Track last occurrence |

---

## 16. Matrix / Grid BFS-DFS

### Description

Traverse a 2D grid using BFS or DFS, treating each cell as a graph node with
edges to its 4 (or 8) neighbors.

### Recognition Cues

- "grid"
- "island"
- "path in matrix"
- "flood fill"
- "surrounded"

### Visualization — BFS Wave Expansion

```
Grid (0 = water, 1 = land):
  1 1 0 0 0          Step 0:     Step 1:     Step 2:
  1 1 0 0 0          * * . . .   * * . . .   * * . . .
  0 0 1 0 0          * * . . .   * * . . .   * * . . .
  0 0 0 1 1          . . . . .   . . . . .   . . * . .
                     . . . . .   . . . . .   . . . * *

  BFS from (0,0):
    Queue: [(0,0)]  → visit, add neighbors
    Queue: [(0,1), (1,0)]  → visit both
    Queue: [(1,1)]  → visit
    Island 1 complete (4 cells)

  Start new BFS from (2,2): Island 2 (1 cell)
  Start new BFS from (3,3): Island 3 (2 cells)
  Total islands: 3
```

### Template — BFS on Grid

```python
from collections import deque

def bfs_grid(grid: list[list[int]], start_r: int, start_c: int) -> None:
    """BFS flood fill from (start_r, start_c)."""
    rows, cols = len(grid), len(grid[0])
    queue = deque([(start_r, start_c)])
    grid[start_r][start_c] = 0  # mark visited (or use a visited set)

    directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]

    while queue:
        r, c = queue.popleft()
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                grid[nr][nc] = 0  # mark visited
                queue.append((nr, nc))

def count_islands(grid: list[list[int]]) -> int:
    """LC 200: Number of Islands."""
    count = 0
    for r in range(len(grid)):
        for c in range(len(grid[0])):
            if grid[r][c] == 1:
                bfs_grid(grid, r, c)
                count += 1
    return count
```

### Template — DFS on Grid (Recursive)

```python
def dfs_grid(grid: list[list[int]], r: int, c: int) -> None:
    """DFS flood fill from (r, c)."""
    rows, cols = len(grid), len(grid[0])
    if r < 0 or r >= rows or c < 0 or c >= cols or grid[r][c] == 0:
        return
    grid[r][c] = 0  # mark visited
    dfs_grid(grid, r + 1, c)
    dfs_grid(grid, r - 1, c)
    dfs_grid(grid, r, c + 1)
    dfs_grid(grid, r, c - 1)
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Number of Islands (LC 200) | Medium | BFS/DFS flood fill |
| Rotting Oranges (LC 994) | Medium | Multi-source BFS |
| Flood Fill (LC 733) | Easy | DFS/BFS basic |
| Surrounded Regions (LC 130) | Medium | Border-connected DFS |
| Shortest Path in Binary Matrix (LC 1091) | Medium | BFS shortest path, 8-dir |

---

## 17. Linked List Manipulation

### Description

Common techniques for manipulating singly linked lists: reversal, finding
middle, cycle detection, merging, and using dummy heads.

### Recognition Cues

- "reverse list"
- "merge lists"
- "cycle"
- "middle"
- "palindrome list"

### Sub-Patterns

```
1. Reversal:        iterative 3-pointer (prev, curr, next)
2. Fast/Slow:       find middle, detect cycle
3. Merge:           merge two sorted lists with dummy head
4. Dummy Head:      simplify edge cases (inserting/deleting at head)
```

### Template — Reverse Linked List (Iterative)

```python
def reverse_list(head):
    """
    Three pointers: prev, curr, next_node.
    Time: O(n)  Space: O(1)
    """
    prev = None
    curr = head
    while curr:
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node
    return prev  # new head
```

### Template — Find Middle

```python
def find_middle(head):
    """Fast/slow pointer. Returns first middle for even-length lists."""
    slow = fast = head
    while fast.next and fast.next.next:
        slow = slow.next
        fast = fast.next.next
    return slow
```

### Template — Merge Two Sorted Lists

```python
def merge_two_lists(l1, l2):
    """Dummy head technique to simplify merge logic."""
    dummy = ListNode(0)
    curr = dummy
    while l1 and l2:
        if l1.val <= l2.val:
            curr.next = l1
            l1 = l1.next
        else:
            curr.next = l2
            l2 = l2.next
        curr = curr.next
    curr.next = l1 or l2
    return dummy.next
```

### Template — Reverse Nodes in K-Group

```python
def reverse_k_group(head, k: int):
    """Reverse every k nodes. Leave remainder as-is."""
    # Check if k nodes available
    node = head
    for _ in range(k):
        if not node:
            return head
        node = node.next

    # Reverse k nodes
    prev = None
    curr = head
    for _ in range(k):
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node

    # head is now the tail of reversed segment
    head.next = reverse_k_group(curr, k)
    return prev
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Reverse Linked List (LC 206) | Easy | Iterative / recursive |
| Merge Two Sorted Lists (LC 21) | Easy | Dummy head merge |
| Reorder List (LC 143) | Medium | Middle + reverse + merge |
| Palindrome Linked List (LC 234) | Easy | Middle + reverse + compare |
| Reverse Nodes in K-Group (LC 25) | Hard | K-group reversal |

---

## 18. Stack-Based Parsing

### Description

Use a stack to process nested or paired structures: matching brackets,
evaluating expressions, decoding nested strings.

### Recognition Cues

- "valid parentheses"
- "calculator"
- "expression"
- "decode"
- "nested"

### Sub-Patterns

```
1. Balanced Brackets: push open brackets, pop and match on close
2. Calculator:        number stack + operator stack (or combined)
3. Nested Decode:     stack to save outer context when entering nesting
```

### Template — Valid Parentheses

```python
def is_valid(s: str) -> bool:
    stack = []
    pairs = {')': '(', ']': '[', '}': '{'}
    for ch in s:
        if ch in pairs:
            if not stack or stack[-1] != pairs[ch]:
                return False
            stack.pop()
        else:
            stack.append(ch)
    return not stack
```

### Template — Basic Calculator

```python
def calculate(s: str) -> int:
    """
    LC 224: Basic Calculator with +, -, (, ).
    Stack stores (result_so_far, sign_before_paren).
    """
    stack = []
    result = 0
    num = 0
    sign = 1

    for ch in s:
        if ch.isdigit():
            num = num * 10 + int(ch)
        elif ch in '+-':
            result += sign * num
            num = 0
            sign = 1 if ch == '+' else -1
        elif ch == '(':
            stack.append((result, sign))
            result = 0
            sign = 1
        elif ch == ')':
            result += sign * num
            num = 0
            prev_result, prev_sign = stack.pop()
            result = prev_result + prev_sign * result

    result += sign * num
    return result
```

### Template — Decode String

```python
def decode_string(s: str) -> str:
    """LC 394: e.g., '3[a2[c]]' → 'accaccacc'"""
    stack = []
    curr_str = ""
    curr_num = 0

    for ch in s:
        if ch.isdigit():
            curr_num = curr_num * 10 + int(ch)
        elif ch == '[':
            stack.append((curr_str, curr_num))
            curr_str = ""
            curr_num = 0
        elif ch == ']':
            prev_str, repeat = stack.pop()
            curr_str = prev_str + curr_str * repeat
        else:
            curr_str += ch

    return curr_str
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Valid Parentheses (LC 20) | Easy | Bracket matching |
| Basic Calculator (LC 224) | Hard | +, -, parentheses |
| Decode String (LC 394) | Medium | Nested encoding |
| Evaluate Reverse Polish Notation (LC 150) | Medium | Operand stack |
| Score of Parentheses (LC 856) | Medium | Nested scoring |

---

## 19. Binary Search on Answer

### Description

When the answer lies in a numeric range and you can check feasibility
monotonically (if `x` works, all values beyond `x` also work), binary search
on the answer space.

### Recognition Cues

- "minimum maximum"
- "maximum minimum"
- "smallest largest"
- "kth"
- Search space is the answer range, not the input array

### Visualization

```
LC 875: Koko Eating Bananas
  piles = [3, 6, 7, 11], h = 8 hours

  Answer space: speed k ∈ [1, 11]
  Feasibility: can Koko eat all piles in ≤ h hours at speed k?

  lo=1, hi=11
    mid=6:  hours = ⌈3/6⌉+⌈6/6⌉+⌈7/6⌉+⌈11/6⌉ = 1+1+2+2 = 6 ≤ 8 ✓  → hi=6
    mid=3:  hours = 1+2+3+4 = 10 > 8 ✗  → lo=4
    mid=5:  hours = 1+2+2+3 = 8 ≤ 8 ✓  → hi=5
    mid=4:  hours = 1+2+2+3 = 8 ≤ 8 ✓  → hi=4
    lo=4, hi=4 → answer = 4

  Search space narrowing:
    [1 ─────────────────── 11]     initial
    [1 ──────── 6]                 mid=6 feasible
         [4 ─── 6]                 mid=3 infeasible
         [4 ─ 5]                   mid=5 feasible
         [4]                       mid=4 feasible → answer
```

### Template

```python
import math

def binary_search_on_answer(piles: list[int], h: int) -> int:
    """
    Find minimum eating speed k such that Koko can finish in h hours.
    Generalize: replace feasibility check for any BS-on-answer problem.
    """
    def feasible(k: int) -> bool:
        hours = sum(math.ceil(p / k) for p in piles)
        return hours <= h

    lo, hi = 1, max(piles)
    while lo < hi:
        mid = (lo + hi) // 2
        if feasible(mid):
            hi = mid       # try smaller (minimize)
        else:
            lo = mid + 1   # need bigger
    return lo
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Koko Eating Bananas (LC 875) | Medium | Minimize speed |
| Capacity to Ship Packages (LC 1011) | Medium | Minimize capacity |
| Split Array Largest Sum (LC 410) | Hard | Minimize max subarray sum |
| Kth Smallest Number in Multiplication Table (LC 668) | Hard | Count ≤ mid |
| Minimize Max Distance to Gas Station (LC 774) | Hard | Float binary search |

---

## 20. Segment Tree / Binary Indexed Tree (BIT)

### Description

Advanced data structures for efficient range queries and point/range updates
on mutable arrays.

### Recognition Cues

- "range query"
- "range update"
- "mutable array"
- "sum of range"

### When to Use Which

```
Segment Tree:
  - Range query + point update: O(log n) each
  - Range query + range update: O(log n) with lazy propagation
  - More flexible (supports min, max, gcd, etc.)
  - More code, higher constant factor

BIT (Fenwick Tree):
  - Prefix sum + point update: O(log n) each
  - Simpler to implement
  - Lower constant factor
  - Limited to operations with inverse (sum, xor) — no min/max
```

### Visualization — Segment Tree

```
Array: [1, 3, 5, 7, 2, 4]

Segment Tree (sum):
                  [22]              range [0,5]
               /        \
           [9]            [13]      [0,2] [3,5]
          /    \         /    \
       [4]    [5]     [9]    [4]    [0,1] [2,2] [3,4] [5,5]
       / \            / \
     [1] [3]        [7] [2]        leaves

  query(1, 4) = sum of arr[1..4]
    = node[0,2].right + node[3,5].left
    = (3 + 5) + (7 + 2) = 17  ✓
```

### Visualization — BIT (Fenwick Tree)

```
Array:    [1, 3, 5, 7, 2, 4]
Index:     1  2  3  4  5  6   (1-indexed)

BIT:      [_, 1, 4, 5, 16, 2, 6]
           0  1  2  3   4  5  6

  bit[1] = arr[1]           = 1
  bit[2] = arr[1] + arr[2]  = 4
  bit[3] = arr[3]           = 5
  bit[4] = arr[1..4]        = 16
  bit[5] = arr[5]           = 2
  bit[6] = arr[5] + arr[6]  = 6

  prefix_sum(4) = bit[4] = 16
  prefix_sum(6) = bit[6] + bit[4] = 6 + 16 = 22
```

### Template — Segment Tree

```python
class SegmentTree:
    def __init__(self, nums: list[int]):
        self.n = len(nums)
        self.tree = [0] * (4 * self.n)
        if self.n > 0:
            self._build(nums, 1, 0, self.n - 1)

    def _build(self, nums, node, start, end):
        if start == end:
            self.tree[node] = nums[start]
            return
        mid = (start + end) // 2
        self._build(nums, 2 * node, start, mid)
        self._build(nums, 2 * node + 1, mid + 1, end)
        self.tree[node] = self.tree[2 * node] + self.tree[2 * node + 1]

    def update(self, idx: int, val: int):
        """Point update: set arr[idx] = val."""
        self._update(1, 0, self.n - 1, idx, val)

    def _update(self, node, start, end, idx, val):
        if start == end:
            self.tree[node] = val
            return
        mid = (start + end) // 2
        if idx <= mid:
            self._update(2 * node, start, mid, idx, val)
        else:
            self._update(2 * node + 1, mid + 1, end, idx, val)
        self.tree[node] = self.tree[2 * node] + self.tree[2 * node + 1]

    def query(self, left: int, right: int) -> int:
        """Range sum query: sum of arr[left..right]."""
        return self._query(1, 0, self.n - 1, left, right)

    def _query(self, node, start, end, left, right):
        if right < start or end < left:
            return 0
        if left <= start and end <= right:
            return self.tree[node]
        mid = (start + end) // 2
        return (self._query(2 * node, start, mid, left, right) +
                self._query(2 * node + 1, mid + 1, end, left, right))
```

### Template — BIT (Fenwick Tree)

```python
class BIT:
    def __init__(self, n: int):
        self.n = n
        self.tree = [0] * (n + 1)  # 1-indexed

    def update(self, i: int, delta: int):
        """Add delta to index i (1-indexed)."""
        while i <= self.n:
            self.tree[i] += delta
            i += i & (-i)

    def prefix_sum(self, i: int) -> int:
        """Sum of elements [1..i]."""
        s = 0
        while i > 0:
            s += self.tree[i]
            i -= i & (-i)
        return s

    def range_sum(self, left: int, right: int) -> int:
        """Sum of elements [left..right] (1-indexed)."""
        return self.prefix_sum(right) - self.prefix_sum(left - 1)
```

### Problems

| Problem | Difficulty | Variant |
|---------|-----------|---------|
| Range Sum Query - Mutable (LC 307) | Medium | Segment Tree or BIT |
| Count of Smaller Numbers After Self (LC 315) | Hard | BIT with coordinate compression |
| Reverse Pairs (LC 493) | Hard | Segment Tree or merge sort |

---

## Quick Pattern Selection Flowchart

```
                        Problem involves...
                              │
          ┌───────────────────┼───────────────────┐
          │                   │                   │
     Array/String          Graph/Tree         Optimization
          │                   │                   │
    ┌─────┼─────┐       ┌────┼────┐         ┌────┼────┐
    │     │     │       │         │         │         │
 Sorted? Subarray? Range[1,n]?  Shortest? Count/   Greedy
    │     │     │       │      Min/Max?   works?
    │     │     │       │         │         │
  Two   Sliding Cyclic  BFS      DP       Yes→Greedy
 Pointers Window  Sort                    No→DP
    │
 Binary
 Search?
    │
  Yes→BS

Need next greater/smaller?   → Monotonic Stack
Prefix/suffix operations?    → Prefix Sum
Generate all combos?         → Backtracking
Find top K?                  → Heap
Detect cycle?                → Fast & Slow Pointer
Overlapping intervals?       → Merge Intervals
Prefix matching on strings?  → Trie
Connected components/merge?  → Union-Find
"Minimize the maximum"?      → Binary Search on Answer
Range query + mutable array? → Segment Tree / BIT
Grid traversal / flood fill? → Matrix BFS-DFS
Reverse/reorder linked list? → Linked List Manipulation
Nested/paired structures?    → Stack-Based Parsing
Scheduling / interval greed? → Greedy Patterns
```

---

## Complexity Reference

```
┌───────────────────────┬─────────────────┬──────────────┐
│ Pattern               │ Typical Time    │ Typical Space│
├───────────────────────┼─────────────────┼──────────────┤
│ Sliding Window        │ O(n)            │ O(k) or O(1) │
│ Two Pointers          │ O(n)            │ O(1)         │
│ Fast & Slow           │ O(n)            │ O(1)         │
│ Merge Intervals       │ O(n log n)      │ O(n)         │
│ Top K (heap)          │ O(n log k)      │ O(k)         │
│ Binary Search         │ O(log n)        │ O(1)         │
│ Answer Binary Search  │ O(n log range)  │ O(1)         │
│ Backtracking          │ O(2^n) or O(n!) │ O(n)         │
│ DP (1D)               │ O(n)            │ O(n) or O(1) │
│ DP (2D)               │ O(n·m)          │ O(n·m)       │
│ Monotonic Stack       │ O(n)            │ O(n)         │
│ BFS / DFS             │ O(V + E)        │ O(V)         │
│ Prefix Sum (build)    │ O(n)            │ O(n)         │
│ Prefix Sum (query)    │ O(1)            │ O(1)         │
│ Cyclic Sort           │ O(n)            │ O(1)         │
│ Trie                  │ O(L) per op     │ O(Σ·L·n)     │
│ Union-Find            │ O(α(n)) per op  │ O(n)         │
│ Greedy                │ O(n log n)      │ O(1) - O(n)  │
│ Matrix BFS/DFS        │ O(R·C)          │ O(R·C)       │
│ Linked List           │ O(n)            │ O(1)         │
│ Stack-Based Parsing   │ O(n)            │ O(n)         │
│ BS on Answer          │ O(n log range)  │ O(1)         │
│ Segment Tree          │ O(n) build,     │ O(n)         │
│                       │ O(log n) query  │              │
│ BIT (Fenwick)         │ O(n) build,     │ O(n)         │
│                       │ O(log n) query  │              │
└───────────────────────┴─────────────────┴──────────────┘
```

---

## Pattern Recognition Quick Reference

> Read this before every practice session. Recognizing the pattern = solving the problem.

| If the problem asks for... | Think... |
|---|---|
| Subarray with max/min sum or length | Sliding Window or Kadane |
| Pair with target sum in sorted array | Two Pointers |
| Range sum query (static array) | Prefix Sum |
| Range sum query (with updates) | Fenwick Tree / Segment Tree |
| Shortest path (unweighted graph) | BFS |
| Shortest path (weighted, no negatives) | Dijkstra |
| Shortest path (with negative weights) | Bellman-Ford |
| Shortest path (weights 0 or 1 only) | 0-1 BFS (deque) |
| Topological ordering / cycle detection | Kahn's BFS or DFS coloring |
| Connected components | Union-Find or BFS/DFS |
| Top K elements | Min-Heap of size K |
| Median of a stream | Two Heaps (max + min) |
| Prefix matching / autocomplete | Trie |
| All combinations / permutations / subsets | Backtracking |
| Optimal substructure + overlapping subproblems | Dynamic Programming |
| Locally optimal → globally optimal | Greedy (verify exchangeability) |
| Unique element in pairs | XOR |
| Next greater/smaller element | Monotonic Stack |
| Sliding window max/min | Monotonic Deque |
| Pattern matching / prefix overlap | KMP / Z-function |
| Find critical edges in network | Tarjan bridges |
| Element in sorted/rotated array | Binary Search |
| "Is there a feasible X?" monotonic check | Binary Search on Answer |
| LCA in a tree | DFS post-order |
| n ≈ 40, subset enumeration | Meet-in-the-Middle |
| n ≤ 20, subset state DP | Bitmask DP |
| Count numbers in [0, N] with property | Digit DP |

---

## Complexity Cheat Sheet

### Data Structures

| Data Structure | Access | Search | Insert | Delete |
|---|---|---|---|---|
| Array | O(1) | O(n) | O(n) | O(n) |
| Linked List | O(n) | O(n) | O(1) | O(1) |
| HashMap | — | O(1) avg | O(1) avg | O(1) avg |
| BST (balanced) | O(log n) | O(log n) | O(log n) | O(log n) |
| Heap | O(1) peek | O(n) | O(log n) | O(log n) |
| Stack/Queue | O(n) | O(n) | O(1) | O(1) |
| Trie | — | O(m) | O(m) | O(m) |

### Algorithms

| Algorithm | Best | Average | Worst | Space |
|---|---|---|---|---|
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Binary Search | O(1) | O(log n) | O(log n) | O(1) |
| BFS/DFS | — | O(V+E) | O(V+E) | O(V) |
| Dijkstra | — | O((V+E) log V) | O((V+E) log V) | O(V) |
| Union-Find | — | O(α(n)) ≈ O(1) | O(α(n)) | O(n) |
| Topological Sort | — | O(V+E) | O(V+E) | O(V) |

### Complexity Decision Guide

| When you need | Use | Complexity |
|---|---|---|
| O(1) lookup | HashMap / HashSet | O(1) avg |
| Ordered + fast access | SortedList / TreeMap | O(log n) |
| Min/max repeatedly | Heap | O(log n) push/pop |
| Range queries with updates | Segment Tree / BIT | O(log n) |
| Frequent prefix sums (static) | Prefix Sum array | O(1) query |
| Prefix sums with updates | Fenwick Tree | O(log n) |
