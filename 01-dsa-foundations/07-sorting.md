# Sorting Algorithms — Merge Sort, Quick Sort, Counting Sort

## 1. Concept Overview

Sorting is foundational — many problems reduce to sorting first, then applying a greedy/two-pointer/binary-search strategy. Know the trade-offs between algorithms.

### Complexity Comparison Table

| Algorithm | Best | Average | Worst | Space | Stable? | In-place? |
|---|---|---|---|---|---|---|
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | ✓ | ✗ |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | ✗ | ✓ |
| Counting Sort | O(n + k) | O(n + k) | O(n + k) | O(k) | ✓ | ✗ |
| Radix Sort | O(d·(n+k)) | O(d·(n+k)) | O(d·(n+k)) | O(n + k) | ✓ | ✗ |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | ✗ | ✓ |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | ✓ | ✓ |

**k** = range of values, **d** = number of digits

---

## 2. Merge Sort

### How It Works

Divide array in half, recursively sort each half, merge the sorted halves.

```
Divide Phase:
[38, 27, 43, 3, 9, 82, 10]
       /                \
[38, 27, 43, 3]    [9, 82, 10]
   /       \          /      \
[38, 27]  [43, 3]  [9, 82]  [10]
 /   \     /   \    /   \      |
[38] [27] [43] [3] [9] [82]  [10]

Merge Phase (conquer):
[38] [27] → [27, 38]
[43] [3]  → [3, 43]
[9] [82]  → [9, 82]

[27, 38] [3, 43] → [3, 27, 38, 43]
[9, 82] [10]     → [9, 10, 82]

[3, 27, 38, 43] [9, 10, 82] → [3, 9, 10, 27, 38, 43, 82]
```

### Merge Step Detail

```
Merging [3, 27, 38, 43] and [9, 10, 82]:

  i                  j
  ↓                  ↓
 [3, 27, 38, 43]   [9, 10, 82]     result = []

 Compare 3 vs 9 → take 3           result = [3]
    i                j
    ↓                ↓
 [3, 27, 38, 43]   [9, 10, 82]

 Compare 27 vs 9 → take 9          result = [3, 9]
    i                   j
    ↓                   ↓
 [3, 27, 38, 43]   [9, 10, 82]

 Compare 27 vs 10 → take 10        result = [3, 9, 10]
    i                       j
    ↓                       ↓
 [3, 27, 38, 43]   [9, 10, 82]

 Compare 27 vs 82 → take 27        result = [3, 9, 10, 27]
        i                   j
        ↓                   ↓
 Continue...                        result = [3, 9, 10, 27, 38, 43, 82]
```

### Implementation

```python
def merge_sort(arr: list[int]) -> list[int]:
    """
    Merge Sort — stable, O(n log n) guaranteed.
    
    Time:  O(n log n) — always
    Space: O(n)       — temporary arrays during merge
    """
    if len(arr) <= 1:
        return arr
    
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    
    return merge(left, right)

def merge(left: list[int], right: list[int]) -> list[int]:
    """Merge two sorted arrays into one sorted array."""
    result = []
    i = j = 0
    
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:   # <= makes it stable
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    
    result.extend(left[i:])
    result.extend(right[j:])
    return result
```

### In-place Merge Sort (interview variant)

```python
def merge_sort_inplace(arr: list[int], lo: int = 0, hi: int = None) -> None:
    """In-place merge sort using auxiliary array."""
    if hi is None:
        hi = len(arr) - 1
    if lo >= hi:
        return
    
    mid = lo + (hi - lo) // 2
    merge_sort_inplace(arr, lo, mid)
    merge_sort_inplace(arr, mid + 1, hi)
    
    # Merge in-place using temp array
    temp = arr[lo:hi + 1]
    i, j = 0, mid - lo + 1
    k = lo
    n = hi - lo + 1
    
    while i <= mid - lo and j < n:
        if temp[i] <= temp[j]:
            arr[k] = temp[i]
            i += 1
        else:
            arr[k] = temp[j]
            j += 1
        k += 1
    
    while i <= mid - lo:
        arr[k] = temp[i]
        i += 1
        k += 1
    while j < n:
        arr[k] = temp[j]
        j += 1
        k += 1
```

---

## 3. Quick Sort

### How It Works

Choose a pivot, partition array so elements < pivot are left and elements > pivot are right, recurse on each side.

```
Quicksort trace (pivot = last element):

[3, 6, 8, 10, 1, 2, 1]   pivot = 1
 partition → [1, 1, 8, 10, 6, 2, 3]   pivot at index 1
              ───       ─────────────
              left      right

Recurse left:  [1]  → base case
Recurse right: [8, 10, 6, 2, 3]  pivot = 3
 partition → [2, 3, 6, 10, 8]  pivot at index 1
              ─     ─────────
Recurse...    [2]   [6, 10, 8]  pivot = 8
                     [6, 8, 10]

Result: [1, 1, 2, 3, 6, 8, 10]
```

### Lomuto Partition Scheme

```
[3, 6, 8, 10, 1, 2, 1]   pivot = arr[hi] = 1
 i                         i tracks the boundary of "< pivot" section
 j →                       j scans left to right

j=0: arr[0]=3 > 1 → skip
j=1: arr[1]=6 > 1 → skip
j=2: arr[2]=8 > 1 → skip
j=3: arr[3]=10 > 1 → skip
j=4: arr[4]=1 ≤ 1 → swap arr[0] and arr[4] → [1, 6, 8, 10, 3, 2, 1], i=1
j=5: arr[5]=2 > 1 → skip
Swap pivot (arr[6]) with arr[i=1]: [1, 1, 8, 10, 3, 2, 6]

Pivot '1' is now at index 1.
```

```python
def quicksort(arr: list[int], lo: int = 0, hi: int = None) -> None:
    """
    Quicksort with Lomuto partition.
    
    Time:  O(n log n) average, O(n²) worst case
    Space: O(log n) stack space (average)
    """
    if hi is None:
        hi = len(arr) - 1
    if lo >= hi:
        return
    
    pivot_idx = lomuto_partition(arr, lo, hi)
    quicksort(arr, lo, pivot_idx - 1)
    quicksort(arr, pivot_idx + 1, hi)

def lomuto_partition(arr: list[int], lo: int, hi: int) -> int:
    """
    Lomuto partition: pivot = arr[hi].
    All elements < pivot go to the left side.
    Returns final index of pivot.
    """
    pivot = arr[hi]
    i = lo  # boundary of elements < pivot
    
    for j in range(lo, hi):
        if arr[j] <= pivot:
            arr[i], arr[j] = arr[j], arr[i]
            i += 1
    
    arr[i], arr[hi] = arr[hi], arr[i]
    return i
```

### Hoare Partition Scheme

More efficient — fewer swaps on average. Two pointers move toward each other.

```python
def hoare_partition(arr: list[int], lo: int, hi: int) -> int:
    """
    Hoare partition: pivot = arr[lo].
    Returns index j such that arr[lo..j] <= pivot and arr[j+1..hi] >= pivot.
    """
    pivot = arr[lo]
    i = lo - 1
    j = hi + 1
    
    while True:
        i += 1
        while arr[i] < pivot:
            i += 1
        j -= 1
        while arr[j] > pivot:
            j -= 1
        if i >= j:
            return j
        arr[i], arr[j] = arr[j], arr[i]

def quicksort_hoare(arr: list[int], lo: int = 0, hi: int = None) -> None:
    if hi is None:
        hi = len(arr) - 1
    if lo >= hi:
        return
    p = hoare_partition(arr, lo, hi)
    quicksort_hoare(arr, lo, p)        # NOTE: p included in left
    quicksort_hoare(arr, p + 1, hi)
```

### Pivot Selection

```
Bad pivot  → one side has 0 elements → O(n²)
Good pivot → both sides roughly equal → O(n log n)

Strategies:
1. Always last/first element — O(n²) on sorted input (bad)
2. Random pivot — expected O(n log n)                (good)
3. Median-of-three — pick median of first, mid, last (good)
```

```python
import random

def randomized_partition(arr, lo, hi):
    """Pick random pivot to avoid worst case."""
    rand_idx = random.randint(lo, hi)
    arr[rand_idx], arr[hi] = arr[hi], arr[rand_idx]
    return lomuto_partition(arr, lo, hi)
```

---

## 4. Counting Sort

For integers in a known range [0, k). Not comparison-based → can beat O(n log n).

```
arr = [4, 2, 2, 8, 3, 3, 1]
Range: 0..8

Count array (size 9):
idx:   0  1  2  3  4  5  6  7  8
count: 0  1  2  2  1  0  0  0  1

Output by reading counts:
[1, 2, 2, 3, 3, 4, 8]
```

```python
def counting_sort(arr: list[int]) -> list[int]:
    """
    Counting sort for non-negative integers.
    
    Time:  O(n + k)  where k = max value
    Space: O(k)
    """
    if not arr:
        return []
    
    max_val = max(arr)
    count = [0] * (max_val + 1)
    
    for num in arr:
        count[num] += 1
    
    result = []
    for val, cnt in enumerate(count):
        result.extend([val] * cnt)
    
    return result
```

---

## 5. Radix Sort

Sort digit by digit from least significant to most significant, using a stable sort (counting sort) at each digit.

```
arr = [170, 45, 75, 90, 802, 24, 2, 66]

Sort by ones digit:  [170, 90, 802, 2, 24, 45, 75, 66]
Sort by tens digit:  [802, 2, 24, 45, 66, 170, 75, 90]
Sort by hundreds:    [2, 24, 45, 66, 75, 90, 170, 802]
```

```python
def radix_sort(arr: list[int]) -> list[int]:
    """
    Radix sort for non-negative integers.
    Time:  O(d * (n + 10)) where d = number of digits
    Space: O(n + 10)
    """
    if not arr:
        return []
    
    max_val = max(arr)
    exp = 1  # current digit place
    
    result = arr[:]
    while max_val // exp > 0:
        # Counting sort by current digit
        buckets = [[] for _ in range(10)]
        for num in result:
            digit = (num // exp) % 10
            buckets[digit].append(num)
        result = [num for bucket in buckets for num in bucket]
        exp *= 10
    
    return result
```

---

## 6. When to Use Which Sort

```
Decision guide:

Need stable sort?
├── Yes + O(n log n) guaranteed → Merge Sort
├── Yes + integers in small range → Counting Sort
└── No
    ├── Need in-place? → Quick Sort (randomized)
    ├── Need guaranteed O(n log n)? → Heap Sort
    └── Nearly sorted data? → Insertion Sort (O(n) best case)

Interview context:
  • "Sort this array" → usually Python's sorted() / .sort() (Timsort)
  • "Sort linked list" → Merge Sort (no random access needed)
  • "Sort colors / 0-1-2" → Dutch National Flag (partition)
  • "K-th largest" → Quickselect (partial quicksort)
```

---

## 7. Solved Examples

### Example 1: Sort Colors — Dutch National Flag (LeetCode #75)

**Problem:** Sort array of 0s, 1s, 2s in-place in one pass.

```
[2, 0, 2, 1, 1, 0]

Three pointers: lo (next 0), mid (current), hi (next 2)

mid=0: arr[0]=2 → swap with hi → [0, 0, 2, 1, 1, 2] hi--
mid=0: arr[0]=0 → lo++, mid++   → [0, 0, 2, 1, 1, 2]
mid=1: arr[1]=0 → lo++, mid++   → [0, 0, 2, 1, 1, 2]
mid=2: arr[2]=2 → swap with hi → [0, 0, 1, 1, 2, 2] hi--
mid=2: arr[2]=1 → mid++         → [0, 0, 1, 1, 2, 2]
mid=3: arr[3]=1 → mid++         → [0, 0, 1, 1, 2, 2]
mid=4: mid > hi → DONE

Result: [0, 0, 1, 1, 2, 2]
```

```python
def sort_colors(nums: list[int]) -> None:
    """
    Dutch National Flag partition. One pass, in-place.
    Time:  O(n)
    Space: O(1)
    """
    lo, mid, hi = 0, 0, len(nums) - 1
    
    while mid <= hi:
        if nums[mid] == 0:
            nums[lo], nums[mid] = nums[mid], nums[lo]
            lo += 1
            mid += 1
        elif nums[mid] == 1:
            mid += 1
        else:  # nums[mid] == 2
            nums[mid], nums[hi] = nums[hi], nums[mid]
            hi -= 1
            # Don't advance mid — swapped element needs inspection
```

---

### Example 2: Merge Intervals (LeetCode #56)

**Problem:** Merge overlapping intervals.

```
Input:  [[1,3],[2,6],[8,10],[15,18]]
Sort by start: already sorted
Merge: [1,3] + [2,6] → [1,6] (overlap since 2 ≤ 3)
       [1,6] + [8,10] → no overlap (8 > 6), push [1,6], start [8,10]
       [8,10] + [15,18] → no overlap, push [8,10], start [15,18]
       Push [15,18]
Output: [[1,6],[8,10],[15,18]]
```

```python
def merge_intervals(intervals: list[list[int]]) -> list[list[int]]:
    """
    Merge overlapping intervals.
    Time:  O(n log n) — dominated by sort
    Space: O(n)       — output
    """
    intervals.sort(key=lambda x: x[0])
    merged = [intervals[0]]
    
    for start, end in intervals[1:]:
        if start <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])
    
    return merged
```

---

### Example 3: Largest Number (LeetCode #179)

**Problem:** Arrange numbers to form the largest number.

**Key insight:** Custom comparator — compare `a+b` vs `b+a` as strings.

```
nums = [3, 30, 34, 5, 9]

Compare "3" + "30" = "330" vs "30" + "3" = "303" → "3" > "30"
Compare "3" + "34" = "334" vs "34" + "3" = "343" → "34" > "3"

Sorted order: [9, 5, 34, 3, 30]
Result: "9534330"
```

```python
from functools import cmp_to_key

def largest_number(nums: list[int]) -> str:
    """
    Form largest number from array elements.
    Time:  O(n log n)
    Space: O(n)
    """
    strs = [str(n) for n in nums]
    
    def compare(a: str, b: str) -> int:
        if a + b > b + a:
            return -1
        elif a + b < b + a:
            return 1
        return 0
    
    strs.sort(key=cmp_to_key(compare))
    
    result = ''.join(strs)
    return '0' if result[0] == '0' else result
```

---

### Example 4: Sort List (LeetCode #148)

**Problem:** Sort a linked list in O(n log n) time and O(1) space.

**Approach:** Merge sort on linked list — split with slow/fast pointers, merge sorted halves.

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def sort_list(head: ListNode) -> ListNode:
    """
    Merge sort on linked list.
    Time:  O(n log n)
    Space: O(log n) recursion stack
    """
    if not head or not head.next:
        return head
    
    # Split list in half using slow/fast pointers
    slow, fast = head, head.next
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    
    mid = slow.next
    slow.next = None  # cut the list
    
    left = sort_list(head)
    right = sort_list(mid)
    
    return merge_lists(left, right)

def merge_lists(l1: ListNode, l2: ListNode) -> ListNode:
    """Merge two sorted linked lists."""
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

---

## 8. Practice Problems

| # | Problem | Difficulty | LeetCode | Key Technique |
|---|---------|-----------|----------|---------------|
| 1 | Sort Colors | Medium | #75 | Dutch National Flag |
| 2 | Merge Intervals | Medium | #56 | Sort + merge |
| 3 | Largest Number | Medium | #179 | Custom comparator |
| 4 | Sort List | Medium | #148 | Merge sort on linked list |
| 5 | Kth Largest Element | Medium | #215 | Quickselect |
| 6 | Top K Frequent Elements | Medium | #347 | Counting/bucket sort |
| 7 | Relative Sort Array | Easy | #1122 | Counting sort variant |
| 8 | Wiggle Sort II | Medium | #324 | Sort + interleave |

---

## 9. Common Mistakes

1. **Merge sort: forgetting to copy remaining elements** — After the main merge loop, one subarray still has elements. Always extend with `left[i:]` and `right[j:]`.
2. **Quicksort: always picking first/last pivot** — Leads to O(n²) on sorted input. Use randomized pivot.
3. **Hoare partition: wrong recursion boundaries** — Recurse on `(lo, p)` and `(p+1, hi)`, NOT `(lo, p-1)` and `(p+1, hi)` like Lomuto.
4. **Dutch National Flag: advancing `mid` after swapping with `hi`** — The swapped element hasn't been inspected yet. Don't increment `mid`.
5. **Counting sort on negative numbers** — Standard counting sort assumes non-negative. Offset values by `min(arr)` first.
6. **Unstable partition** — Lomuto and Hoare partitions are not stable. If stability matters, use merge sort.
7. **Custom comparator bugs** — When using `cmp_to_key`, ensure the comparator is consistent (transitive). `a+b > b+a` string comparison works for Largest Number.

---

## 10. Interview Insights

- **"Sort in O(n)"** → only possible with constraints (small range → counting sort, fixed digits → radix sort).
- **Merge sort** is preferred for linked lists (no random access needed, O(1) extra space for merging).
- **Quickselect** (partial quicksort) finds k-th element in O(n) average — know this for "K-th largest" problems.
- **Stability matters** when sorting objects by multiple keys — merge sort preserves relative order.
- Python's built-in `sorted()` uses **Timsort** (hybrid merge+insertion sort): O(n log n) worst case, O(n) on nearly sorted data, stable.
- When the interviewer asks "sort this", often the problem is really about the step AFTER sorting (merging intervals, binary search, two pointers). The sort itself is usually `arr.sort()`.
