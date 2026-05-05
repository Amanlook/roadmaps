# Heaps & Priority Queues

## Concept

A heap is a complete binary tree that satisfies the heap property:
- **Min-Heap:** Parent <= Children (root is the minimum)
- **Max-Heap:** Parent >= Children (root is the maximum)

```
  Min-Heap:                    Max-Heap:
       1                           9
      / \                        / \
     3   2                      7   8
    / \ /                      / \ /
   7  5 4                    3  5 4

  Array representation (0-indexed):
  [1, 3, 2, 7, 5, 4]         [9, 7, 8, 3, 5, 4]
  
  Parent of i:      (i - 1) // 2
  Left child of i:  2 * i + 1
  Right child of i: 2 * i + 2
```

A **priority queue** is the abstract data type. A **heap** is the most common implementation.

### Why a Complete Binary Tree?

Stored as a flat array with no pointers. Parent-child relationships are computed via index arithmetic. No wasted space.

```
  Array layout maps to tree:
  
  Index:  0   1   2   3   4   5
  Value: [1,  3,  2,  7,  5,  4]
  
         index 0 -> parent of 1, 2
         index 1 -> parent of 3, 4
         index 2 -> parent of 5
  
          [0]
         /   \
       [1]   [2]
       / \   /
     [3] [4][5]
```

---

## Operations & Complexities

| Operation | Time | Description |
|---|---|---|
| Insert (push) | O(log n) | Add to end, bubble up |
| Extract min/max (pop) | O(log n) | Remove root, bubble down |
| Peek (min/max) | O(1) | Read root |
| Heapify (build heap) | O(n) | Build heap from unsorted array |
| Search | O(n) | Heap is not sorted, linear scan |
| Heap sort | O(n log n) | Repeated extract |

### Bubble Up (after insert)

```
  Insert 0 into min-heap [1, 3, 2, 7, 5, 4]:
  
  Step 1: Add to end
  [1, 3, 2, 7, 5, 4, 0]
          1
         / \
        3   2
       /\ / \
      7 5 4  0*
  
  Step 2: 0 < parent 2? Yes, swap
  [1, 3, 0, 7, 5, 4, 2]
          1
         / \
        3   0*
       /\ / \
      7 5 4  2
  
  Step 3: 0 < parent 1? Yes, swap
  [0, 3, 1, 7, 5, 4, 2]
          0*
         / \
        3   1
       /\ / \
      7 5 4  2
  
  Done! Heap property restored.
```

### Bubble Down (after extract)

```
  Extract min from [0, 3, 1, 7, 5, 4, 2]:
  
  Step 1: Remove root (0), move last element (2) to root
  [2, 3, 1, 7, 5, 4]
          2*
         / \
        3   1
       /\ /
      7 5 4
  
  Step 2: Compare 2 with children (3, 1). Smallest child = 1. 2 > 1, swap.
  [1, 3, 2, 7, 5, 4]
          1
         / \
        3   2*
       /\ /
      7 5 4
  
  Step 3: Compare 2 with child (4). 2 < 4, stop.
  Done! Heap property restored.
```

---

## Python heapq Module

Python's `heapq` implements a **min-heap** only. For max-heap, negate values.

```python
import heapq

# --- Min-Heap ---
heap = []
heapq.heappush(heap, 3)
heapq.heappush(heap, 1)
heapq.heappush(heap, 2)
print(heap[0])              # 1 (peek min)
print(heapq.heappop(heap))  # 1 (extract min)
print(heapq.heappop(heap))  # 2

# --- Build heap from list: O(n) ---
data = [5, 3, 8, 1, 2]
heapq.heapify(data)         # in-place, O(n)
print(data)                 # [1, 2, 8, 5, 3] (heap-ordered)

# --- Max-Heap (negate values) ---
max_heap = []
for val in [3, 1, 2]:
    heapq.heappush(max_heap, -val)

print(-heapq.heappop(max_heap))  # 3 (largest)
print(-heapq.heappop(max_heap))  # 2

# --- Push and pop in one operation: O(log n) ---
# heappushpop: push then pop (more efficient than separate calls)
val = heapq.heappushpop(heap, 4)  # push 4, then pop smallest

# heapreplace: pop then push
val = heapq.heapreplace(heap, 0)  # pop smallest, then push 0

# --- N largest / smallest: O(n log k) ---
data = [5, 3, 8, 1, 2, 9, 4]
print(heapq.nlargest(3, data))    # [9, 8, 5]
print(heapq.nsmallest(3, data))   # [1, 2, 3]

# --- Heap with tuples (priority, value) ---
# Compared lexicographically: first by priority, then by value
task_heap = []
heapq.heappush(task_heap, (2, "low priority"))
heapq.heappush(task_heap, (1, "high priority"))
heapq.heappush(task_heap, (3, "lowest priority"))
print(heapq.heappop(task_heap))  # (1, 'high priority')
```

### Heap Sort

```python
def heap_sort(arr):
    """
    1. Build a heap: O(n)
    2. Extract min n times: O(n log n)
    Total: O(n log n), not in-place (uses extra array)
    """
    heapq.heapify(arr)
    return [heapq.heappop(arr) for _ in range(len(arr))]

print(heap_sort([5, 3, 8, 1, 2]))  # [1, 2, 3, 5, 8]
```

---

## Top-K Pattern Template

Many heap problems follow this pattern: maintain a heap of size K.

```python
import heapq

def top_k_largest(nums, k):
    """
    Find the k largest elements.
    
    Strategy: use a MIN-HEAP of size k.
    The smallest element in the heap is the kth largest overall.
    
    Why min-heap for LARGEST? Because we want to evict the smallest
    of our candidates. The heap root is always the threshold.
    
    Time: O(n log k) - each push/pop is O(log k)
    Space: O(k)
    """
    heap = []
    for num in nums:
        heapq.heappush(heap, num)
        if len(heap) > k:
            heapq.heappop(heap)  # remove smallest (below threshold)
    
    return sorted(heap, reverse=True)  # optional: sort result

# Conversely, for k SMALLEST elements, use a MAX-HEAP of size k.
def top_k_smallest(nums, k):
    """Time: O(n log k), Space: O(k)"""
    heap = []  # max-heap via negation
    for num in nums:
        heapq.heappush(heap, -num)
        if len(heap) > k:
            heapq.heappop(heap)
    return sorted(-x for x in heap)
```

**When to use which approach for Top-K:**

| Method | Time | Space | Best When |
|---|---|---|---|
| Sort | O(n log n) | O(n) | Need all elements sorted anyway |
| Heap of size k | O(n log k) | O(k) | k << n, streaming data |
| Quickselect | O(n) avg | O(1) | Need just the kth element |

---

## Solved Examples

### Example 1: Kth Largest Element in an Array (LeetCode 215)

**Problem:** Find the kth largest element (not kth distinct).

```
  nums = [3, 2, 1, 5, 6, 4], k = 2
  Sorted: [1, 2, 3, 4, 5, 6]
  2nd largest = 5
```

```python
import heapq

def find_kth_largest(nums: list[int], k: int) -> int:
    """
    Approach 1: Min-heap of size k.
    After processing all elements, the root is the kth largest.
    
    Time: O(n log k)
    Space: O(k)
    """
    heap = []
    for num in nums:
        heapq.heappush(heap, num)
        if len(heap) > k:
            heapq.heappop(heap)
    return heap[0]  # root = kth largest


def find_kth_largest_quickselect(nums: list[int], k: int) -> int:
    """
    Approach 2: Quickselect (average O(n), worst O(n^2)).
    Find the element at index n-k in sorted order.
    """
    import random
    target = len(nums) - k
    
    def quickselect(left, right):
        pivot_idx = random.randint(left, right)
        pivot = nums[pivot_idx]
        # Move pivot to end
        nums[pivot_idx], nums[right] = nums[right], nums[pivot_idx]
        
        store = left
        for i in range(left, right):
            if nums[i] < pivot:
                nums[store], nums[i] = nums[i], nums[store]
                store += 1
        nums[store], nums[right] = nums[right], nums[store]
        
        if store == target:
            return nums[store]
        elif store < target:
            return quickselect(store + 1, right)
        else:
            return quickselect(left, store - 1)
    
    return quickselect(0, len(nums) - 1)


# --- Test ---
print(find_kth_largest([3,2,1,5,6,4], 2))  # 5
print(find_kth_largest([3,2,3,1,2,4,5,5,6], 4))  # 4
```

---

### Example 2: Top K Frequent Elements (LeetCode 347)

**Problem:** Given an integer array and k, return the k most frequent elements.

```
  nums = [1,1,1,2,2,3], k = 2
  
  Frequency:  {1: 3, 2: 2, 3: 1}
  Top 2 frequent: [1, 2]
```

```python
import heapq
from collections import Counter

def top_k_frequent(nums: list[int], k: int) -> list[int]:
    """
    1. Count frequencies: O(n)
    2. Use min-heap of size k on frequencies: O(m log k) where m = unique elements
    
    Time: O(n + m log k) where m <= n
    Space: O(n) for counter + O(k) for heap
    """
    count = Counter(nums)
    
    # Min-heap of (frequency, element), keep size k
    heap = []
    for num, freq in count.items():
        heapq.heappush(heap, (freq, num))
        if len(heap) > k:
            heapq.heappop(heap)  # remove least frequent
    
    return [num for freq, num in heap]


def top_k_frequent_bucket(nums: list[int], k: int) -> list[int]:
    """
    Bucket sort approach: O(n) time.
    
    Bucket[i] = list of elements with frequency i.
    Max frequency is n, so bucket array has size n+1.
    Scan buckets from high to low, collect k elements.
    
    Time: O(n)
    Space: O(n)
    """
    count = Counter(nums)
    buckets = [[] for _ in range(len(nums) + 1)]
    
    for num, freq in count.items():
        buckets[freq].append(num)
    
    result = []
    for freq in range(len(buckets) - 1, 0, -1):
        for num in buckets[freq]:
            result.append(num)
            if len(result) == k:
                return result
    return result


# --- Test ---
print(top_k_frequent([1,1,1,2,2,3], 2))  # [1, 2]
print(top_k_frequent([1], 1))             # [1]
```

---

### Example 3: Merge K Sorted Lists (LeetCode 23)

**Problem:** Merge k sorted linked lists into one sorted list.

```
  lists = [
    1 -> 4 -> 5,
    1 -> 3 -> 4,
    2 -> 6
  ]
  
  Min-heap always gives us the smallest available node:
  
  Heap: [(1,list0), (1,list1), (2,list2)]
  Pop (1,list0) -> result: 1, push (4,list0)
  Heap: [(1,list1), (2,list2), (4,list0)]
  Pop (1,list1) -> result: 1->1, push (3,list1)
  ...
  
  Result: 1 -> 1 -> 2 -> 3 -> 4 -> 4 -> 5 -> 6
```

```python
import heapq

class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def merge_k_lists(lists: list[ListNode]) -> ListNode:
    """
    Use a min-heap to always get the smallest current node.
    
    We use a counter as tiebreaker because ListNode is not comparable.
    Heap entry: (node.val, counter, node)
    
    Time: O(N log k) where N = total nodes, k = number of lists
          Each of N nodes is pushed/popped once, each operation O(log k)
    Space: O(k) for the heap
    """
    heap = []
    counter = 0  # tiebreaker for equal values
    
    # Initialize heap with heads of all lists
    for node in lists:
        if node:
            heapq.heappush(heap, (node.val, counter, node))
            counter += 1
    
    dummy = ListNode(0)
    tail = dummy
    
    while heap:
        val, _, node = heapq.heappop(heap)
        tail.next = node
        tail = tail.next
        
        if node.next:
            heapq.heappush(heap, (node.next.val, counter, node.next))
            counter += 1
    
    return dummy.next


# --- Test ---
def build(vals):
    dummy = ListNode(0)
    curr = dummy
    for v in vals:
        curr.next = ListNode(v)
        curr = curr.next
    return dummy.next

def to_list(head):
    r = []
    while head:
        r.append(head.val)
        head = head.next
    return r

lists = [build([1,4,5]), build([1,3,4]), build([2,6])]
print(to_list(merge_k_lists(lists)))  # [1,1,2,3,4,4,5,6]
```

---

### Example 4: Find Median from Data Stream (LeetCode 295)

**Problem:** Design a data structure that supports adding numbers and finding the median efficiently.

```
  Idea: Two heaps split the data in half.
  
  max_heap (left half)     min_heap (right half)
  stores smaller half      stores larger half
  
  Example after adding [5, 2, 8, 1, 4]:
  
  Sorted: [1, 2, 4, 5, 8]
                  ^median
  
  max_heap (left):  [4, 2, 1]   -> max is 4 (root)
  min_heap (right): [5, 8]      -> min is 5 (root)
  
  Median: left has more elements, so median = max of left = 4? 
  Wait: sorted median of [1,2,4,5,8] is 4. Correct!
  
  If even count: median = (max_of_left + min_of_right) / 2
  If odd count:  median = max_of_left (left has one more)
  
  Balance rule: len(max_heap) == len(min_heap) or len(max_heap) == len(min_heap) + 1
```

```python
import heapq

class MedianFinder:
    """
    Two heaps:
    - max_heap (stored as negated min-heap): smaller half
    - min_heap: larger half
    
    Invariants:
    1. All elements in max_heap <= all elements in min_heap
    2. len(max_heap) == len(min_heap) or len(max_heap) == len(min_heap) + 1
    
    addNum: O(log n)
    findMedian: O(1)
    Space: O(n)
    """
    
    def __init__(self):
        self.lo = []  # max-heap (negated) - smaller half
        self.hi = []  # min-heap - larger half
    
    def addNum(self, num: int):
        # Always add to max-heap first
        heapq.heappush(self.lo, -num)
        
        # Ensure max of lo <= min of hi
        if self.hi and (-self.lo[0]) > self.hi[0]:
            val = -heapq.heappop(self.lo)
            heapq.heappush(self.hi, val)
        
        # Balance sizes: lo can have at most 1 more than hi
        if len(self.lo) > len(self.hi) + 1:
            val = -heapq.heappop(self.lo)
            heapq.heappush(self.hi, val)
        elif len(self.hi) > len(self.lo):
            val = heapq.heappop(self.hi)
            heapq.heappush(self.lo, -val)
    
    def findMedian(self) -> float:
        if len(self.lo) > len(self.hi):
            return -self.lo[0]
        return (-self.lo[0] + self.hi[0]) / 2.0


# --- Test ---
mf = MedianFinder()
mf.addNum(1);  print(mf.findMedian())  # 1.0
mf.addNum(2);  print(mf.findMedian())  # 1.5
mf.addNum(3);  print(mf.findMedian())  # 2.0
mf.addNum(4);  print(mf.findMedian())  # 2.5
mf.addNum(5);  print(mf.findMedian())  # 3.0
```

---

### Example 5: Task Scheduler (LeetCode 621)

**Problem:** Given tasks with a cooldown period n, find the minimum intervals needed to finish all tasks. Same tasks must be separated by at least n intervals.

```
  tasks = ["A","A","A","B","B","B"], n = 2
  
  One valid schedule: A B _ A B _ A B
  Intervals: 8
  
  Strategy: always schedule the most frequent task first.
  Use a max-heap of remaining counts + a cooldown queue.
  
  Time 0: heap=[(3,A),(3,B)] -> schedule A(3->2), cooldown A until time 3
  Time 1: heap=[(3,B)]       -> schedule B(3->2), cooldown B until time 4
  Time 2: heap=[]             -> idle
  Time 3: heap=[(2,A)]       -> A's cooldown done, schedule A(2->1)
  Time 4: heap=[(2,B)]       -> B's cooldown done, schedule B(2->1)
  Time 5: heap=[]             -> idle
  Time 6: heap=[(1,A)]       -> schedule A(1->0)
  Time 7: heap=[(1,B)]       -> schedule B(1->0)
  Total: 8
```

```python
import heapq
from collections import Counter, deque

def least_interval(tasks: list[str], n: int) -> int:
    """
    Greedy with max-heap + cooldown queue.
    
    1. Count task frequencies
    2. Max-heap of frequencies (always pick most frequent available task)
    3. Cooldown queue: (available_time, remaining_count)
    4. Each step: pop from heap, decrement count, add to cooldown
       When a task's cooldown expires, push it back to heap
    
    Time: O(T * log 26) = O(T) where T = total tasks
          (at most 26 unique tasks, so heap ops are O(log 26) = O(1))
    Space: O(26) = O(1)
    """
    count = Counter(tasks)
    # Max-heap of frequencies (negate for max-heap)
    heap = [-freq for freq in count.values()]
    heapq.heapify(heap)
    
    cooldown = deque()  # (time_available, neg_remaining_count)
    time = 0
    
    while heap or cooldown:
        time += 1
        
        # Check if any task's cooldown has expired
        if cooldown and cooldown[0][0] <= time:
            available_time, neg_count = cooldown.popleft()
            heapq.heappush(heap, neg_count)
        
        if heap:
            neg_count = heapq.heappop(heap)
            remaining = neg_count + 1  # decrement (remember, negated)
            if remaining < 0:  # still has tasks left
                cooldown.append((time + n + 1, remaining))
        # else: idle slot
    
    return time


# --- Test ---
print(least_interval(["A","A","A","B","B","B"], 2))     # 8
print(least_interval(["A","A","A","B","B","B"], 0))     # 6
print(least_interval(["A","A","A","A","B","B","B","C","C"], 2))  # 10
```

---

## Edge Cases

1. **Single element** - Heap of size 1 is trivially valid
2. **All elements equal** - Heap degenerates but still works
3. **Negative numbers** - Works fine, but watch out when negating for max-heap (double negation)
4. **Custom objects in heap** - Must be comparable or use `(priority, counter, object)` tuples
5. **Empty heap operations** - Check before `heappop()` or indexing `heap[0]`
6. **heapq is min-heap only** - For max-heap, always negate: push `-val`, pop and negate result

---

## Real-World Applications

| Application | Why Heap |
|---|---|
| OS process scheduling | Priority-based scheduling |
| Dijkstra's shortest path | Extract minimum distance vertex |
| Huffman encoding | Build tree from lowest frequencies |
| Event-driven simulation | Process earliest event first |
| Load balancing | Assign to least-loaded server |
| K-way merge (external sort) | Merge sorted chunks from disk |
| Median maintenance (streaming) | Two-heap approach |
| Top-K monitoring (trending topics) | Heap of size K |

---

## Practice Problems

| # | Problem | Difficulty | Key Concept |
|---|---|---|---|
| 1 | [Last Stone Weight](https://leetcode.com/problems/last-stone-weight/) (LC 1046) | Easy | Basic max-heap simulation |
| 2 | [Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/) (LC 703) | Easy | Min-heap of size k |
| 3 | [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/) (LC 973) | Medium | Top-K with max-heap or min-heap |
| 4 | [Sort Characters By Frequency](https://leetcode.com/problems/sort-characters-by-frequency/) (LC 451) | Medium | Frequency count + heap |
| 5 | [Reorganize String](https://leetcode.com/problems/reorganize-string/) (LC 767) | Medium | Greedy with max-heap |
| 6 | [Find K Pairs with Smallest Sums](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/) (LC 373) | Medium | Min-heap with lazy expansion |
| 7 | [Ugly Number II](https://leetcode.com/problems/ugly-number-ii/) (LC 264) | Medium | Min-heap + dedup |
| 8 | [Smallest Range Covering Elements from K Lists](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/) (LC 632) | Hard | Min-heap tracking max |
| 9 | [IPO](https://leetcode.com/problems/ipo/) (LC 502) | Hard | Two heaps (greedy) |
| 10 | [Trapping Rain Water II](https://leetcode.com/problems/trapping-rain-water-ii/) (LC 407) | Hard | Min-heap BFS on 2D grid |

---

## Interview Insights (From Real Interviews)

- Two-heap pattern: maintain `max_heap` (left half) and `min_heap` (right half). Balance so sizes differ by at most 1. Median = top of max_heap or average of both tops
- For Top K: maintain a min-heap of size K. Push each element; if heap size > K, pop. Result is the heap
- Python's `heapq` is a min-heap; for max-heap, negate values: `heapq.heappush(h, -val)`
- Pushing tuples: `(priority, item)` — Python compares tuples lexicographically, so priority must come first
- For "just top K" problems, `heapq.nlargest(k, arr)` is simpler than manual heap

### Common Mistakes Checklist
- `heappop` returns the smallest element (not largest)
- Using heap where you don't need sorted order
