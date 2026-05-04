# Two Pointers - Complete Foundation Guide

## 1. Concept Overview

The **two pointers** technique uses two indices that move through a data structure (usually a sorted array or string) to solve problems efficiently, typically reducing O(n^2) brute force to O(n).

### When to Use Two Pointers
- Array is **sorted** (or can be sorted without losing information)
- You need to find **pairs or triplets** satisfying a condition
- You need to **partition** or **rearrange** elements in-place
- Problem involves **comparing elements from both ends**

### Two Main Variants

```
Variant 1: Opposite Direction (converging)
+---+---+---+---+---+---+---+
| 1 | 3 | 5 | 7 | 9 | 11| 15|
+---+---+---+---+---+---+---+
  ^                       ^
  L →                   ← R
  
  Move L right or R left based on condition.
  Use for: pair sum, palindrome, container problems.

Variant 2: Same Direction (fast & slow)
+---+---+---+---+---+---+---+
| 1 | 1 | 2 | 2 | 3 | 4 | 4 |
+---+---+---+---+---+---+---+
  ^   ^
  S   F →→→
  
  Fast pointer scans ahead, slow pointer tracks valid position.
  Use for: remove duplicates, partition, linked list cycle.
```

---

## 2. Template Code

### Template 1: Opposite Direction

```python
def two_pointer_opposite(arr: list, target) -> ...:
    """Template for converging two pointers on sorted array."""
    left, right = 0, len(arr) - 1
    
    while left < right:
        current = arr[left] + arr[right]  # or some condition
        
        if current == target:
            # Found answer
            return [left, right]
        elif current < target:
            left += 1    # need larger value
        else:
            right -= 1   # need smaller value
    
    return []  # no answer found
```

### Template 2: Same Direction (Fast & Slow)

```python
def two_pointer_same_direction(arr: list) -> int:
    """Template for fast/slow pointers (e.g., remove duplicates)."""
    slow = 0  # write position / boundary of valid region
    
    for fast in range(len(arr)):
        if some_condition(arr[fast]):
            arr[slow] = arr[fast]
            slow += 1
    
    return slow  # length of valid region
```

### Template 3: Three Pointers (for 3Sum-style)

```python
def three_pointer(arr: list, target) -> list:
    """Fix one element, use two pointers on the rest."""
    arr.sort()
    results = []
    
    for i in range(len(arr) - 2):
        if i > 0 and arr[i] == arr[i - 1]:
            continue  # skip duplicates for first element
        
        left, right = i + 1, len(arr) - 1
        while left < right:
            total = arr[i] + arr[left] + arr[right]
            if total == target:
                results.append([arr[i], arr[left], arr[right]])
                # Skip duplicates
                while left < right and arr[left] == arr[left + 1]:
                    left += 1
                while left < right and arr[right] == arr[right - 1]:
                    right -= 1
                left += 1
                right -= 1
            elif total < target:
                left += 1
            else:
                right -= 1
    
    return results
```

---

## 3. Solved Examples

### Example 1: Two Sum II — Input Array Is Sorted (LeetCode #167)

**Problem:** Given a **sorted** array, find two numbers that add up to target. Return 1-indexed.

**Why two pointers:** Sorted array + pair sum = classic opposite-direction pattern. Binary search would work but gives O(n log n) vs O(n).

```
numbers = [2, 7, 11, 15], target = 9

  L                 R
  2    7   11   15
  ^              ^     2 + 15 = 17 > 9 → R--
  ^         ^          2 + 11 = 13 > 9 → R--
  ^    ^               2 + 7  = 9  = target ✓  → [1, 2]
```

```python
def two_sum_sorted(numbers: list[int], target: int) -> list[int]:
    """
    Two Sum on sorted array using two pointers.
    
    Time:  O(n) — each pointer moves at most n times total
    Space: O(1) — no extra data structures
    """
    left, right = 0, len(numbers) - 1
    
    while left < right:
        current_sum = numbers[left] + numbers[right]
        
        if current_sum == target:
            return [left + 1, right + 1]  # 1-indexed
        elif current_sum < target:
            left += 1   # sum too small, need larger left value
        else:
            right -= 1  # sum too large, need smaller right value
    
    return []
```

---

### Example 2: 3Sum (LeetCode #15)

**Problem:** Find all unique triplets that sum to zero.

**Approach:** Sort, fix one element, use two pointers on the remaining subarray. Skip duplicates to avoid repeated triplets.

```
nums = [-1, 0, 1, 2, -1, -4]
sorted: [-4, -1, -1, 0, 1, 2]

Fix i=0, nums[i]=-4:
  [-4, -1, -1, 0, 1, 2]
        L              R    -1+2=1, need 4, too small → skip

Fix i=1, nums[i]=-1:
  [-4, -1, -1, 0, 1, 2]
             L        R    -1+2=1, need 0, yes! → [-1,-1,2] but wait...
             ... -1+0=-1+1=0 → [-1,0,1] ✓

Fix i=2, nums[i]=-1, same as i=1 → skip duplicate
```

```python
def three_sum(nums: list[int]) -> list[list[int]]:
    """
    Find all unique triplets summing to zero.
    
    Time:  O(n^2) — outer loop O(n) × inner two-pointer O(n)
    Space: O(1)   — ignoring output storage (sort is in-place)
    """
    nums.sort()
    result = []
    
    for i in range(len(nums) - 2):
        # Skip duplicate values for the first element
        if i > 0 and nums[i] == nums[i - 1]:
            continue
        
        # Early termination: if smallest triplet > 0, no solution possible
        if nums[i] > 0:
            break
        
        left = i + 1
        right = len(nums) - 1
        
        while left < right:
            total = nums[i] + nums[left] + nums[right]
            
            if total == 0:
                result.append([nums[i], nums[left], nums[right]])
                # Skip duplicates for second and third elements
                while left < right and nums[left] == nums[left + 1]:
                    left += 1
                while left < right and nums[right] == nums[right - 1]:
                    right -= 1
                left += 1
                right -= 1
            elif total < 0:
                left += 1
            else:
                right -= 1
    
    return result
```

---

### Example 3: Container With Most Water (LeetCode #11)

**Problem:** Given array of heights, find two lines that form a container holding the most water.

**Why two pointers work:** Start with the widest container. Moving the taller line inward can only decrease width without guaranteeing height increase. So always move the shorter line inward.

```
height = [1, 8, 6, 2, 5, 4, 8, 3, 7]

    8                   8
    |   6               |
    |   |       5   4   |       7
    |   |   2   |   |   |   3   |
  1 |   |   |   |   |   |   |   |
  | |   |   |   |   |   |   |   |
  +-+---+---+---+---+---+---+---+--
  0 1   2   3   4   5   6   7   8
  ^                             ^
  L                             R

  area = min(1, 7) * (8-0) = 8
  height[L]=1 < height[R]=7 → move L
  
  L=1, R=8: area = min(8,7)*7 = 49  ← max
  height[R]=7 < height[L]=8 → move R
  ...
```

```python
def max_area(height: list[int]) -> int:
    """
    Container with most water using two pointers.
    
    Time:  O(n) — each pointer moves at most n times
    Space: O(1)
    
    Correctness: we never skip the optimal pair because:
    - Moving the shorter line is the only way to potentially find a taller line
    - Moving the taller line can only decrease the area (width shrinks, 
      height is bounded by the shorter line which stays the same)
    """
    left, right = 0, len(height) - 1
    best = 0
    
    while left < right:
        width = right - left
        h = min(height[left], height[right])
        best = max(best, width * h)
        
        # Move the shorter line inward
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1
    
    return best
```

---

### Example 4: Trapping Rain Water (LeetCode #42)

**Problem:** Given elevation map, compute how much rain water can be trapped.

**Approach:** At each position, water level = `min(max_left, max_right) - height[i]`. Two pointers with running max from each side avoids precomputing.

```
height = [0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]

              +---+
      +---+   |   +---+   +---+
      |   | W | W |   | W |   |
  +---+ W +---+   +---+---+   +---+
  |   |   |   |   |   |   |   |   |
--+---+---+---+---+---+---+---+---+---
  0   1   0   2   1   0   1   3   2   1   2   1

W = trapped water = 6 units

Key insight with two pointers:
  - If left_max < right_max: water at left depends only on left_max
  - If right_max <= left_max: water at right depends only on right_max
```

```python
def trap(height: list[int]) -> int:
    """
    Trapping rain water with two pointers.
    
    Time:  O(n) — single pass
    Space: O(1) — four variables
    """
    if not height:
        return 0
    
    left, right = 0, len(height) - 1
    left_max, right_max = height[left], height[right]
    water = 0
    
    while left < right:
        if left_max < right_max:
            left += 1
            left_max = max(left_max, height[left])
            water += left_max - height[left]
        else:
            right -= 1
            right_max = max(right_max, height[right])
            water += right_max - height[right]
    
    return water

# Why this works:
# When left_max < right_max:
#   We KNOW the water at position 'left' is bounded by left_max
#   (because right_max is already >= left_max, so min(left_max, right_max) = left_max)
#   We don't need to know the exact right_max.
```

---

### Example 5: Remove Duplicates from Sorted Array (LeetCode #26)

**Problem:** Remove duplicates in-place from sorted array, return new length.

```
nums = [0, 0, 1, 1, 1, 2, 2, 3, 3, 4]
         S  F
Step 1:  S     F    1 != 0 → S++, nums[S]=1 → [0,1,1,1,1,2,2,3,3,4]
Step 2:     S     F    1 == 1 → skip
Step 3:     S        F    1 == 1 → skip
Step 4:     S           F    2 != 1 → S++, nums[S]=2 → [0,1,2,1,1,2,2,3,3,4]
...
Result: [0, 1, 2, 3, 4, ...], return 5
```

```python
def remove_duplicates(nums: list[int]) -> int:
    """
    Remove duplicates in-place from sorted array.
    
    Time:  O(n) — single pass with fast pointer
    Space: O(1) — in-place
    """
    if not nums:
        return 0
    
    slow = 0  # last position of unique element
    
    for fast in range(1, len(nums)):
        if nums[fast] != nums[slow]:
            slow += 1
            nums[slow] = nums[fast]
    
    return slow + 1  # length of unique portion
```

---

## 4. Practice Problems

| # | Problem | Difficulty | LeetCode | Key Technique |
|---|---------|-----------|----------|---------------|
| 1 | Valid Palindrome | Easy | #125 | Opposite direction |
| 2 | Merge Sorted Array | Easy | #88 | Same direction (from back) |
| 3 | Move Zeroes | Easy | #283 | Fast/slow partition |
| 4 | Sort Colors | Medium | #75 | Three pointers (DNF) |
| 5 | Boats to Save People | Medium | #881 | Greedy + opposite direction |
| 6 | 4Sum | Medium | #18 | Fix two + two pointers |
| 7 | Remove Nth Node From End | Medium | #19 | Fast/slow with gap |
| 8 | Linked List Cycle II | Medium | #142 | Floyd's slow/fast |
| 9 | Trapping Rain Water | Hard | #42 | Opposite direction + running max |
| 10 | Shortest Unsorted Subarray | Medium | #581 | Opposite direction |

---

## 5. Pattern Recognition

**How to identify a two-pointer problem:**

| Signal | Pattern | Example |
|---|---|---|
| "Sorted array" + "find pair" | Opposite direction | Two Sum II |
| "Sum to target" | Opposite direction | 3Sum, 4Sum |
| "Remove/deduplicate in-place" | Fast/slow | Remove Duplicates |
| "Palindrome" | Opposite direction | Valid Palindrome |
| "Container/area" | Opposite direction | Container With Most Water |
| "Partition array" | Fast/slow | Move Zeroes, Sort Colors |
| "Linked list cycle" | Fast/slow (Floyd's) | Linked List Cycle |

---

## 6. Common Mistakes

1. **Forgetting to sort** — Two pointers on unsorted array gives wrong results for sum problems.
2. **Not skipping duplicates** — In 3Sum/4Sum, forgetting duplicate skipping leads to repeated triplets.
3. **Wrong loop condition** — `left < right` (not `<=`) for pair problems. `left <= right` causes double-counting.
4. **Moving wrong pointer** — In opposite direction, always move the pointer that helps approach the target.
5. **Off-by-one in same-direction** — Forgetting `slow + 1` for length (slow is last valid index, not count).
6. **Not handling edge cases** — Empty array, single element, all duplicates.

---

## 7. Edge Cases Checklist

- Empty array
- Single element
- Two elements
- All elements identical
- Already sorted / reverse sorted
- No valid answer exists
- Target is min/max possible sum
- Negative numbers in sum problems

---

## 8. Complexity Comparison

| Approach | Time | Space | Notes |
|---|---|---|---|
| Brute force (nested loops) | O(n^2) | O(1) | Check all pairs |
| Hash map | O(n) | O(n) | Extra space for map |
| Two pointers (sorted) | O(n) | O(1) | Requires sorted input |
| Two pointers + sort | O(n log n) | O(1) | When input is unsorted |

Two pointers is optimal when you need O(1) space and the array is already sorted (or sorting is acceptable).

---

## 9. Real-World Applications

| Application | How Two Pointers Are Used |
|---|---|
| Merge operations | Merging sorted files, database merge joins |
| Data deduplication | Removing duplicates from sorted logs |
| Range queries | Finding pairs in financial data |
| String processing | Palindrome validation, bracket matching |
| Memory management | Compacting memory (moving valid data forward) |
