# Binary Search — Classic, On Answer, Rotated Arrays

## 1. Concept Overview

**Binary search** eliminates half the search space each step, achieving O(log n) on any monotonic search space — not just sorted arrays.

### Core Insight
If you can define a **condition** that is `False` for all elements before some boundary and `True` for all elements after it (or vice versa), binary search finds that boundary in O(log n).

```
Sorted array: [1, 3, 5, 7, 9, 11, 13, 15]
Target: 7

Step 1:  lo=0, hi=7, mid=3 → arr[3]=7 → FOUND!

Search for 6:
Step 1:  [1, 3, 5, 7, 9, 11, 13, 15]
          lo           mid          hi
         arr[3]=7 > 6 → search left half

Step 2:  [1, 3, 5, 7]
          lo  mid  hi
         arr[1]=3 < 6 → search right half

Step 3:  [5, 7]
          lo  hi
          mid
         arr[2]=5 < 6 → search right

Step 4:  lo > hi → NOT FOUND
```

---

## 2. Template Code

### Template 1: `lo <= hi` (Classic — find exact target)

Use when you need to **find an exact match** or return -1.

```python
def binary_search_classic(arr: list[int], target: int) -> int:
    """
    Find exact index of target, or -1 if not found.
    
    Loop runs while search space is non-empty: lo <= hi.
    Each iteration eliminates mid from the search space.
    
    Time:  O(log n)
    Space: O(1)
    """
    lo, hi = 0, len(arr) - 1
    
    while lo <= hi:
        mid = lo + (hi - lo) // 2   # avoid overflow (matters in C++/Java)
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    
    return -1  # not found
```

**When to use:** Simple lookup. Target either exists or doesn't.

### Template 2: `lo < hi` (Boundary search — find first/last True)

Use when you need the **boundary** (first position where condition holds).

```python
def binary_search_boundary(arr: list[int], target: int) -> int:
    """
    Find the FIRST index where arr[index] >= target (lower bound).
    
    Loop invariant: answer is always in [lo, hi].
    When lo == hi, we've found the boundary.
    
    Time:  O(log n)
    Space: O(1)
    """
    lo, hi = 0, len(arr)  # hi = len(arr) means "target > all elements"
    
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if arr[mid] < target:
            lo = mid + 1    # mid can't be the answer
        else:
            hi = mid        # mid COULD be the answer, keep it
    
    return lo  # lo == hi == first index where arr[index] >= target
```

**When to use:** Finding insertion point, first/last occurrence, any boundary problem.

```
Comparison:

lo <= hi                        lo < hi
─────────                       ───────
• Search space: [lo, hi]        • Search space: [lo, hi)
• Terminates: lo > hi           • Terminates: lo == hi
• Returns: exact match or -1    • Returns: boundary position
• lo = mid+1, hi = mid-1        • lo = mid+1, hi = mid
• Good for: "find target"       • Good for: "find first X ≥ target"
```

---

## 3. Binary Search on Answer

### Concept

Sometimes the answer itself is the search space — not an array index. If you can write a function `feasible(x)` that checks whether a candidate answer `x` works, and the feasibility is monotonic (once feasible, always feasible for larger/smaller x), you can binary search on the answer.

```
Search space for the ANSWER:
 
lo ──────────────────────────────── hi
 ✗   ✗   ✗   ✗   ✗ │ ✓   ✓   ✓   ✓
                     ↑
               answer boundary
               (first feasible)

Binary search narrows this:

Iteration 1:  [lo ─────── mid ─────── hi]
              feasible(mid) = False → lo = mid + 1

Iteration 2:       [lo ── mid ── hi]
              feasible(mid) = True → hi = mid

Iteration 3:            [lo/hi]  → answer found!
```

### Template

```python
def binary_search_on_answer(lo: int, hi: int) -> int:
    """
    Search for minimum feasible answer in range [lo, hi].
    
    feasible(x) returns True if x is a valid answer.
    The key insight: feasible is monotonic.
      - For MINIMUM answer: False...False|True...True → find first True
      - For MAXIMUM answer: True...True|False...False → find last True
    
    Time:  O(log(hi - lo) * cost_of_feasible)
    Space: O(1) + space of feasible()
    """
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if feasible(mid):
            hi = mid        # mid works, try smaller
        else:
            lo = mid + 1    # mid doesn't work, need larger
    
    return lo  # minimum feasible answer
```

---

## 4. Search in 2D Matrix

```
Matrix (sorted row-by-row, each row starts after previous row ends):

     col 0  col 1  col 2  col 3
row 0: [ 1,    3,    5,    7 ]
row 1: [10,   11,   16,   20 ]
row 2: [23,   30,   34,   60 ]

Treat as 1D array of length m*n:
index:  0  1  2  3  4  5  6  7  8  9  10 11
value:  1  3  5  7 10 11 16 20 23 30  34 60

Convert: row = idx // cols,  col = idx % cols
```

```python
def search_matrix(matrix: list[list[int]], target: int) -> bool:
    """LC 74: Search a 2D Matrix. Time: O(log(m*n)), Space: O(1)."""
    if not matrix:
        return False
    rows, cols = len(matrix), len(matrix[0])
    lo, hi = 0, rows * cols - 1
    
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        val = matrix[mid // cols][mid % cols]
        if val == target:
            return True
        elif val < target:
            lo = mid + 1
        else:
            hi = mid - 1
    
    return False
```

---

## 5. Solved Examples

### Example 1: Binary Search (LeetCode #704)

**Problem:** Given sorted array and target, return index or -1.

```python
def search(nums: list[int], target: int) -> int:
    """
    Classic binary search.
    Time:  O(log n)
    Space: O(1)
    """
    lo, hi = 0, len(nums) - 1
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

---

### Example 2: Find Minimum in Rotated Sorted Array (LeetCode #153)

**Problem:** Array sorted then rotated. Find the minimum element.

```
Original: [1, 2, 3, 4, 5, 6, 7]
Rotated:  [4, 5, 6, 7, 1, 2, 3]
                       ↑ minimum

Insight: compare mid with hi.
  - arr[mid] > arr[hi] → min is in right half (rotation point is right)
  - arr[mid] <= arr[hi] → min is in left half (including mid)

         7
      6  ●
   5  ●
4  ●                 3
●              2  ●
            1  ●
            ●
   LEFT       RIGHT
  (higher)   (lower)
```

```python
def find_min(nums: list[int]) -> int:
    """
    Find minimum in rotated sorted array (no duplicates).
    Time:  O(log n)
    Space: O(1)
    """
    lo, hi = 0, len(nums) - 1
    
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if nums[mid] > nums[hi]:
            lo = mid + 1     # min is strictly to the right
        else:
            hi = mid         # mid could be the min
    
    return nums[lo]
```

---

### Example 3: Search in Rotated Sorted Array (LeetCode #33)

**Problem:** Search for target in rotated sorted array. Return index or -1.

```
[4, 5, 6, 7, 0, 1, 2], target = 0

Step 1: lo=0, hi=6, mid=3, arr[mid]=7
        Left half [4,5,6,7] is sorted (arr[lo] <= arr[mid])
        target=0 not in [4,7] → go right: lo=4

Step 2: lo=4, hi=6, mid=5, arr[mid]=1
        Left half [0,1] is sorted (arr[lo]=0 <= arr[mid]=1)
        target=0 in [0,1] → go left: hi=5

Step 3: lo=4, hi=5, mid=4, arr[mid]=0 → FOUND at index 4
```

```python
def search_rotated(nums: list[int], target: int) -> int:
    """
    Search in rotated sorted array.
    Key: one half is always sorted. Check if target is in the sorted half.
    Time:  O(log n)
    Space: O(1)
    """
    lo, hi = 0, len(nums) - 1
    
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if nums[mid] == target:
            return mid
        
        # Left half is sorted
        if nums[lo] <= nums[mid]:
            if nums[lo] <= target < nums[mid]:
                hi = mid - 1
            else:
                lo = mid + 1
        # Right half is sorted
        else:
            if nums[mid] < target <= nums[hi]:
                lo = mid + 1
            else:
                hi = mid - 1
    
    return -1
```

---

### Example 4: Koko Eating Bananas (LeetCode #875)

**Problem:** Koko eats bananas at speed `k` bananas/hour. Each pile takes `ceil(pile/k)` hours. Find minimum `k` to finish within `h` hours.

**Pattern:** Binary Search on Answer. Search space = `[1, max(piles)]`.

```
piles = [3, 6, 7, 11], h = 8

feasible(k) = can Koko finish in ≤ h hours at speed k?
  hours_needed = sum(ceil(pile / k) for pile in piles)

k=1:  3+6+7+11 = 27 hours > 8  ✗
k=4:  1+2+2+3  = 8 hours  ≤ 8  ✓
k=3:  1+2+3+4  = 10 hours > 8  ✗
k=4 is the minimum → answer = 4

Search space:
k: 1  2  3  4  5  6  ...  11
   ✗  ✗  ✗  ✓  ✓  ✓  ...  ✓
            ↑ first feasible
```

```python
import math

def min_eating_speed(piles: list[int], h: int) -> int:
    """
    Binary search on answer: minimum eating speed.
    Time:  O(n * log(max(piles))) — n piles checked per feasibility test
    Space: O(1)
    """
    def feasible(speed: int) -> bool:
        hours = sum(math.ceil(p / speed) for p in piles)
        return hours <= h
    
    lo, hi = 1, max(piles)
    
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if feasible(mid):
            hi = mid
        else:
            lo = mid + 1
    
    return lo
```

---

### Example 5: Median of Two Sorted Arrays (LeetCode #4)

**Problem:** Find median of two sorted arrays in O(log(min(m,n))).

**Approach:** Binary search on the partition position in the smaller array.

```
nums1 = [1, 3, 8, 9, 15]     (m=5)
nums2 = [7, 11, 18, 19, 21, 25]  (n=6)

Total = 11, half = 5

We partition both arrays so left side has exactly 'half' elements:

nums1:  [1, 3 | 8, 9, 15]        partition1 = 2
nums2:  [7, 11, 18 | 19, 21, 25] partition2 = half - partition1 = 3

Left side:  {1, 3, 7, 11, 18}     (5 elements)
Right side: {8, 9, 15, 19, 21, 25} (6 elements)

Valid if: maxLeft1 <= minRight2 AND maxLeft2 <= minRight1
         3 <= 19 ✓  AND  18 <= 8 ✗ → move partition1 right

Binary search on partition1 in range [0, m].
```

```python
def find_median_sorted_arrays(nums1: list[int], nums2: list[int]) -> float:
    """
    Median of two sorted arrays.
    Time:  O(log(min(m, n)))
    Space: O(1)
    """
    # Ensure nums1 is the shorter array
    if len(nums1) > len(nums2):
        nums1, nums2 = nums2, nums1
    
    m, n = len(nums1), len(nums2)
    half = (m + n + 1) // 2
    
    lo, hi = 0, m
    
    while lo <= hi:
        i = lo + (hi - lo) // 2   # partition in nums1
        j = half - i               # partition in nums2
        
        left1 = nums1[i - 1] if i > 0 else float('-inf')
        right1 = nums1[i] if i < m else float('inf')
        left2 = nums2[j - 1] if j > 0 else float('-inf')
        right2 = nums2[j] if j < n else float('inf')
        
        if left1 <= right2 and left2 <= right1:
            # Valid partition
            if (m + n) % 2 == 1:
                return max(left1, left2)
            else:
                return (max(left1, left2) + min(right1, right2)) / 2
        elif left1 > right2:
            hi = i - 1
        else:
            lo = i + 1
    
    return 0.0  # unreachable for valid input
```

---

## 6. Practice Problems

| # | Problem | Difficulty | LeetCode | Key Technique |
|---|---------|-----------|----------|---------------|
| 1 | Binary Search | Easy | #704 | Classic BS |
| 2 | First Bad Version | Easy | #278 | Boundary BS (`lo < hi`) |
| 3 | Search Insert Position | Easy | #35 | Lower bound |
| 4 | Find First and Last Position | Medium | #34 | Two boundary searches |
| 5 | Search in Rotated Sorted Array | Medium | #33 | Identify sorted half |
| 6 | Find Minimum in Rotated Sorted Array | Medium | #153 | Compare mid vs hi |
| 7 | Koko Eating Bananas | Medium | #875 | BS on answer |
| 8 | Capacity to Ship Packages | Medium | #1011 | BS on answer |
| 9 | Split Array Largest Sum | Hard | #410 | BS on answer + greedy check |
| 10 | Median of Two Sorted Arrays | Hard | #4 | Partition-based BS |

---

## 7. Pattern Recognition

```
How to identify binary search problems:

Is the input sorted or has monotonic property?
├── Yes, find exact element → Classic BS (lo <= hi)
├── Yes, find boundary/first occurrence → Boundary BS (lo < hi)
├── Rotated sorted array → Identify which half is sorted
└── No sorted array but...
    ├── "Minimum X such that condition" → BS on Answer (minimize)
    ├── "Maximum X such that condition" → BS on Answer (maximize)
    └── "Find the K-th smallest" → BS on value range

BS on Answer signals:
  • "Minimum speed/capacity/time to..."
  • "Maximum distance/value such that..."
  • The answer has a clear range [lo, hi]
  • You can verify a candidate in O(n) or O(n log n)
```

---

## 8. Common Mistakes

1. **Integer overflow in mid calculation** — Use `lo + (hi - lo) // 2`, not `(lo + hi) // 2`. (Python handles big ints, but it's good practice for portability.)
2. **Wrong loop condition** — `lo <= hi` for exact match (returns inside loop), `lo < hi` for boundary (returns after loop).
3. **Infinite loop with `lo < hi` and `lo = mid`** — When `hi = lo + 1`, `mid = lo`, so `lo = mid` doesn't shrink. Fix: use `mid = lo + (hi - lo + 1) // 2` (round up) when doing `lo = mid`.
4. **Off-by-one in `hi` initialization** — `hi = len(arr) - 1` for `lo <= hi`, `hi = len(arr)` for `lo < hi` (if answer could be "past the end").
5. **Not handling empty array** — Check `len(arr) == 0` upfront.
6. **Wrong half chosen in rotated array** — Must use `nums[lo] <= nums[mid]` (not `<`) because `lo` could equal `mid`.
7. **BS on Answer: wrong feasible function** — The monotonicity of `feasible()` must hold. If minimizing, `feasible(x)` should go `False → True`. If maximizing, `True → False`.

---

## 9. Interview Insights

- **"Search in sorted"** → always start with binary search, never linear scan.
- **BS on Answer** is one of the most common interview patterns. If the problem says "minimize the maximum" or "find the minimum speed/capacity such that...", think BS on answer immediately.
- **Rotated array** variants are popular: know both "find min" and "search for target" — they use different comparisons.
- **Median of two sorted arrays** is a classic Hard — practice the partition approach until it's second nature.
- When the interviewer says O(log n), they almost certainly want binary search.
- For 2D matrix search: if rows are independently sorted (not globally), use BS per row or the staircase approach (top-right corner) in O(m+n).

---

## 10. Complexity Summary

| Variant | Time | Space | Notes |
|---|---|---|---|
| Classic BS | O(log n) | O(1) | Sorted array, exact target |
| Boundary BS | O(log n) | O(1) | First/last occurrence |
| Rotated array | O(log n) | O(1) | One half always sorted |
| BS on Answer | O(n · log R) | O(1) | R = answer range, n = cost of feasible check |
| 2D matrix | O(log(m·n)) | O(1) | Treat as flattened sorted array |
| Median of 2 arrays | O(log(min(m,n))) | O(1) | Partition on smaller array |
