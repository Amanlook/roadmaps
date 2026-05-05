# Arrays - Complete Foundation Guide

## 1. Concept Overview

An **array** is a contiguous block of memory storing elements of the same type, accessed by index in O(1) time. Arrays are the most fundamental data structure and the building block for many others.

### Why Arrays Matter
- Direct index access in O(1) — no other structure gives this for free
- Cache-friendly due to spatial locality (contiguous memory)
- Foundation for strings, heaps, hash tables, matrices, and more

### Memory Layout

```
Index:     0       1       2       3       4
         +-------+-------+-------+-------+-------+
Value:   |  10   |  20   |  30   |  40   |  50   |
         +-------+-------+-------+-------+-------+
Address: 0x100   0x104   0x108   0x10C   0x110

address(arr[i]) = base_address + i * element_size

For arr[3]: 0x100 + 3 * 4 = 0x10C  --> O(1) access
```

### Python Arrays vs Lists

```
Python list (dynamic array):
+------+------+------+------+------+------+------+
| ptr0 | ptr1 | ptr2 | ptr3 |      |      |      |  <-- internal buffer
+------+------+------+------+------+------+------+
   |      |      |      |
   v      v      v      v
  obj0  obj1   obj2   obj3

len = 4, capacity = 7   (overallocated for amortized O(1) append)
```

---

## 2. Core Operations & Complexities

| Operation | Array (fixed) | Python list | Notes |
|---|---|---|---|
| Access `arr[i]` | O(1) | O(1) | Direct address calculation |
| Search (unsorted) | O(n) | O(n) | Linear scan |
| Search (sorted) | O(log n) | O(log n) | Binary search |
| Insert at end | O(1)* | O(1) amortized | May trigger resize |
| Insert at index i | O(n) | O(n) | Shift elements right |
| Delete at end | O(1) | O(1) | Simple length decrement |
| Delete at index i | O(n) | O(n) | Shift elements left |
| Append | O(1)* | O(1) amortized | Dynamic resizing |

### Insert at Index — Visualized

```
Insert 25 at index 2:

Before: [10, 20, 30, 40, 50]
                  ^
                  shift right from here

Step 1: [10, 20, 30, 40, 50, __]   # make space
Step 2: [10, 20, __, 30, 40, 50]   # shift 30,40,50 right
Step 3: [10, 20, 25, 30, 40, 50]   # place 25
```

### Delete at Index — Visualized

```
Delete at index 1:

Before: [10, 20, 30, 40, 50]
              ^
              remove this

Step 1: [10, 30, 40, 50, __]   # shift left
Step 2: [10, 30, 40, 50]       # shrink
```

---

## 3. Key Techniques & Patterns

### Pattern 1: Prefix Sum

Use when you need **range sum queries** repeatedly.

```
Array:        [2,  4,  1,  3,  5]
Prefix Sum:   [0,  2,  6,  7, 10, 15]
                ^
                sentinel 0 for cleaner code

sum(arr[i..j]) = prefix[j+1] - prefix[i]
sum(arr[1..3]) = prefix[4] - prefix[1] = 10 - 2 = 8  (4+1+3=8) ✓
```

```python
def build_prefix_sum(arr: list[int]) -> list[int]:
    """Build prefix sum array with sentinel 0 at front."""
    prefix = [0] * (len(arr) + 1)
    for i in range(len(arr)):
        prefix[i + 1] = prefix[i] + arr[i]
    return prefix

def range_sum(prefix: list[int], left: int, right: int) -> int:
    """Get sum of arr[left..right] inclusive in O(1)."""
    return prefix[right + 1] - prefix[left]
```

**When to use:** Subarray sum problems, range queries, cumulative frequency.

---

### Pattern 2: Kadane's Algorithm

Find **maximum subarray sum** in O(n).

```
arr = [-2, 1, -3, 4, -1, 2, 1, -5, 4]

Index:    0    1    2    3    4    5    6    7    8
Value:   -2    1   -3    4   -1    2    1   -5    4
curr:    -2    1   -2    4    3    5    6    1    5
best:    -2    1    1    4    4    5    6    6    6
                        ^---------^
                   max subarray = [4, -1, 2, 1] = 6

Key insight: if current_sum < 0, reset to 0 (start fresh).
             A negative prefix can never improve a future subarray.
```

```python
def kadane(arr: list[int]) -> int:
    """Maximum subarray sum using Kadane's algorithm. O(n) time, O(1) space."""
    max_sum = arr[0]
    current_sum = arr[0]
    for i in range(1, len(arr)):
        current_sum = max(arr[i], current_sum + arr[i])
        max_sum = max(max_sum, current_sum)
    return max_sum
```

---

### Pattern 3: Dutch National Flag (3-Way Partition)

Sort array of 0s, 1s, 2s in single pass.

```
Three pointers: low, mid, high

[2, 0, 1, 2, 0, 1, 1]
 ^                 ^
low/mid           high

Rules:
  arr[mid] == 0 → swap(arr[low], arr[mid]), low++, mid++
  arr[mid] == 1 → mid++
  arr[mid] == 2 → swap(arr[mid], arr[high]), high--

Region: [0..low-1] = 0s | [low..mid-1] = 1s | [high+1..n-1] = 2s
```

```python
def dutch_national_flag(arr: list[int]) -> list[int]:
    """Sort array of 0s, 1s, 2s in-place. O(n) time, O(1) space."""
    low, mid, high = 0, 0, len(arr) - 1
    while mid <= high:
        if arr[mid] == 0:
            arr[low], arr[mid] = arr[mid], arr[low]
            low += 1
            mid += 1
        elif arr[mid] == 1:
            mid += 1
        else:  # arr[mid] == 2
            arr[mid], arr[high] = arr[high], arr[mid]
            high -= 1
    return arr
```

---

## 4. Solved Examples

### Example 1: Two Sum (LeetCode #1)

**Problem:** Given an array of integers and a target, return indices of two numbers that add up to target.

**Approach:** Use a hash map to store complement. As we iterate, check if the complement (`target - num`) has been seen.

**Why this works:** For each number, there is exactly one complement that would form the target sum. Hash map gives O(1) lookup.

```python
def two_sum(nums: list[int], target: int) -> list[int]:
    """
    Find two indices whose values sum to target.
    
    Time:  O(n) — single pass through array
    Space: O(n) — hash map stores up to n elements
    """
    seen = {}  # value -> index
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []  # no solution found

# Example walkthrough:
# nums = [2, 7, 11, 15], target = 9
#
# i=0: num=2, comp=7, seen={} → not found, seen={2:0}
# i=1: num=7, comp=2, seen={2:0} → found! return [0, 1]
```

---

### Example 2: Best Time to Buy and Sell Stock (LeetCode #121)

**Problem:** Given daily stock prices, find maximum profit from one buy and one sell (buy before sell).

**Approach:** Track minimum price seen so far, compute profit at each day.

```
prices = [7, 1, 5, 3, 6, 4]

Day:      0    1    2    3    4    5
Price:    7    1    5    3    6    4
Min:      7    1    1    1    1    1
Profit:   0    0    4    2    5    3
                              ^
                         max profit = 5 (buy@1, sell@6)
```

```python
def max_profit(prices: list[int]) -> int:
    """
    Maximum profit from single buy-sell transaction.
    
    Time:  O(n) — single pass
    Space: O(1) — two variables
    """
    min_price = float('inf')
    max_profit = 0
    
    for price in prices:
        min_price = min(min_price, price)
        profit = price - min_price
        max_profit = max(max_profit, profit)
    
    return max_profit
```

---

### Example 3: Product of Array Except Self (LeetCode #238)

**Problem:** Return array where `output[i]` is the product of all elements except `nums[i]`. No division allowed.

**Approach:** Two passes — build left products, then multiply by right products.

```
nums =    [1,  2,  3,  4]

Pass 1 (left products):
left =    [1,  1,  2,  6]      left[i] = product of nums[0..i-1]

Pass 2 (right products, accumulated in variable):
right =   [24, 12, 4,  1]     right[i] = product of nums[i+1..n-1]

result =  [24, 12, 8,  6]     result[i] = left[i] * right[i]
```

```python
def product_except_self(nums: list[int]) -> list[int]:
    """
    Product of all elements except self, without division.
    
    Time:  O(n) — two passes
    Space: O(1) — output array not counted as extra space
    """
    n = len(nums)
    result = [1] * n
    
    # Pass 1: fill result[i] with product of all elements to the left
    left_product = 1
    for i in range(n):
        result[i] = left_product
        left_product *= nums[i]
    
    # Pass 2: multiply result[i] by product of all elements to the right
    right_product = 1
    for i in range(n - 1, -1, -1):
        result[i] *= right_product
        right_product *= nums[i]
    
    return result
```

---

### Example 4: Maximum Subarray (LeetCode #53)

**Problem:** Find contiguous subarray with the largest sum.

```python
def max_subarray(nums: list[int]) -> int:
    """
    Kadane's algorithm for maximum subarray sum.
    
    Time:  O(n) — single pass
    Space: O(1) — two variables
    
    Key insight: a negative running sum can never help future subarrays.
    """
    max_sum = nums[0]
    current = nums[0]
    
    for i in range(1, len(nums)):
        # Either extend current subarray or start fresh at nums[i]
        current = max(nums[i], current + nums[i])
        max_sum = max(max_sum, current)
    
    return max_sum

# To also track the subarray boundaries:
def max_subarray_with_indices(nums: list[int]) -> tuple[int, int, int]:
    """Returns (max_sum, start_index, end_index)."""
    max_sum = current = nums[0]
    start = end = temp_start = 0
    
    for i in range(1, len(nums)):
        if nums[i] > current + nums[i]:
            current = nums[i]
            temp_start = i
        else:
            current += nums[i]
        
        if current > max_sum:
            max_sum = current
            start = temp_start
            end = i
    
    return max_sum, start, end
```

---

### Example 5: Merge Sorted Array (LeetCode #88)

**Problem:** Merge `nums2` into `nums1` (which has enough space). Both sorted. Do it in-place.

**Approach:** Fill from the back to avoid overwriting unprocessed elements.

```
nums1 = [1, 2, 3, 0, 0, 0], m=3
nums2 = [2, 5, 6],           n=3

Fill from the right:
          p1       w        p2
          v        v        v
Step 1: [1, 2, 3, 0, 0, 6]  6 > 3, place 6
Step 2: [1, 2, 3, 0, 5, 6]  5 > 3, place 5
Step 3: [1, 2, 3, 3, 5, 6]  3 >= 2, place 3
Step 4: [1, 2, 2, 3, 5, 6]  2 == 2, place nums2's 2
Step 5: [1, 2, 2, 3, 5, 6]  p2 exhausted, done
```

```python
def merge(nums1: list[int], m: int, nums2: list[int], n: int) -> None:
    """
    Merge nums2 into nums1 in-place. Both are sorted.
    
    Time:  O(m + n) — each element placed exactly once
    Space: O(1)     — in-place
    """
    p1 = m - 1       # last real element in nums1
    p2 = n - 1       # last element in nums2
    write = m + n - 1 # write position (back of nums1)
    
    while p1 >= 0 and p2 >= 0:
        if nums1[p1] >= nums2[p2]:
            nums1[write] = nums1[p1]
            p1 -= 1
        else:
            nums1[write] = nums2[p2]
            p2 -= 1
        write -= 1
    
    # If nums2 has remaining elements, copy them
    # (if nums1 has remaining, they're already in place)
    while p2 >= 0:
        nums1[write] = nums2[p2]
        p2 -= 1
        write -= 1
```

---

## 5. Practice Problems

| # | Problem | Difficulty | LeetCode | Key Technique |
|---|---------|-----------|----------|---------------|
| 1 | Remove Duplicates from Sorted Array | Easy | #26 | Two pointers |
| 2 | Move Zeroes | Easy | #283 | Two pointers / partition |
| 3 | Contains Duplicate | Easy | #217 | Hash set |
| 4 | Rotate Array | Medium | #189 | Reverse trick |
| 5 | Spiral Matrix | Medium | #54 | Boundary simulation |
| 6 | Set Matrix Zeroes | Medium | #73 | In-place markers |
| 7 | Next Permutation | Medium | #31 | Observation + swap |
| 8 | Subarray Sum Equals K | Medium | #560 | Prefix sum + hash map |
| 9 | First Missing Positive | Hard | #41 | Cyclic sort / index as hash |
| 10 | Median of Two Sorted Arrays | Hard | #4 | Binary search on partition |

---

## 6. Common Mistakes

1. **Off-by-one errors** — Forgetting that `range(n)` goes from `0` to `n-1`. Mixing inclusive/exclusive bounds.
2. **Modifying array while iterating** — Leads to skipped elements. Iterate backwards or use a copy.
3. **Not handling empty arrays** — Always check `if not nums: return ...` at the start.
4. **Integer overflow** — Not a problem in Python, but matters in C++/Java. Be aware in interviews.
5. **Forgetting in-place constraint** — Some problems require O(1) extra space. Read carefully.
6. **Using `arr2 = arr1`** — This copies the reference, not the array. Use `arr1[:]` or `list(arr1)`.

---

## 7. Edge Cases Checklist

- Empty array `[]`
- Single element `[x]`
- Two elements (minimum for pair-based problems)
- All same elements `[5, 5, 5, 5]`
- Already sorted / reverse sorted
- Array with negatives, zeros, or very large values
- Duplicates when problem expects unique values

---

## 8. Real-World Applications

| Application | How Arrays Are Used |
|---|---|
| Image processing | 2D pixel grids stored as arrays |
| Database indexing | Sorted arrays for binary search lookups |
| Time series data | Sequential sensor readings, stock prices |
| Audio/video buffers | Circular arrays for streaming data |
| Machine learning | Feature vectors, weight matrices (NumPy arrays) |

---

## Interview Insights (From Real Interviews)

- Always clarify: is the array sorted? Are duplicates allowed? Must we modify in-place?
- Prefix sum is the go-to for range queries — recognize it fast
- Sliding window problems often disguise themselves as "find max/min in subarray"
- `s[l:r]` substring in inner loop has O(n) hidden cost — use indices instead
- In sliding window: not shrinking window correctly when constraint is violated is the #1 bug

### Common Mistakes Checklist
- Off-by-one in window boundaries — test with window size 1 and 2 manually
- Modifying a list while iterating it
- Forgetting to handle empty input
- Using `s[l:r]` substring in inner loop — O(n) hidden cost
