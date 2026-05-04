# Greedy Algorithms

## Core Principle

A greedy algorithm makes the **locally optimal choice** at each step, hoping to
find the **globally optimal solution**. It never reconsiders past decisions.

---

## Two Properties That Must Hold

### 1. Greedy Choice Property
A globally optimal solution can be arrived at by making a locally optimal (greedy)
choice at each step.

### 2. Optimal Substructure
An optimal solution to the problem contains optimal solutions to its subproblems.

> If **either** property fails, greedy will give wrong answers — use DP instead.

---

## Greedy vs Dynamic Programming

```
┌──────────────────┬──────────────────────┬──────────────────────┐
│                  │       Greedy         │         DP           │
├──────────────────┼──────────────────────┼──────────────────────┤
│ Decisions        │ One choice per step  │ Explores all choices │
│ Revisits?        │ Never                │ Yes (memoization)    │
│ Time             │ Usually O(n log n)   │ Often O(n²) or more  │
│ Proof needed?    │ Yes (exchange arg.)  │ Recurrence suffices  │
│ Example          │ Activity Selection   │ 0/1 Knapsack         │
└──────────────────┴──────────────────────┴──────────────────────┘
```

### When Greedy Fails — The 0/1 Knapsack

```
Items: [(value=60, weight=10), (value=100, weight=20), (value=120, weight=30)]
Capacity = 50

Greedy by value/weight ratio:
  Item1 (6.0) → Item2 (5.0) → Item3 (4.0)
  Pick Item1 (w=10) + Item2 (w=20) + Item3 (w=30) → 60 total weight > 50
  Pick Item1 + Item2 = 160  (greedy answer)

Optimal (DP):
  Pick Item2 + Item3 = 220  ✓

Greedy fails because items can't be split (0/1 constraint).
Fractional knapsack DOES work with greedy.
```

---

## ASCII Diagram — Interval Scheduling

```
Timeline:  0   1   2   3   4   5   6   7   8   9  10  11  12
           ├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤

Activity A: [=======]                                  (0-3)
Activity B:     [===========]                          (1-5)
Activity C:         [===]                              (2-4)
Activity D:             [=======]                      (3-6)
Activity E:                 [=======]                  (4-7)
Activity F:                     [=======]              (5-8)
Activity G:                         [=======]          (6-9)
Activity H:                             [=======]      (7-10)
Activity I:                                 [=======]  (8-11)

Sort by end time:  A(3), C(4), B(5), D(6), E(7), F(8), G(9), H(10), I(11)

Greedy picks:
  ✓ A (ends 3)
  ✗ C (starts 2 < 3, overlaps)
  ✗ B (starts 1 < 3, overlaps)
  ✓ D (starts 3 >= 3)
  ✗ E (starts 4 < 6, overlaps)
  ✗ F (starts 5 < 6, overlaps)
  ✓ G (starts 6 >= 6)
  ✗ H (starts 7 < 9, overlaps)
  ✓ I (starts 8 < 9 ... wait, 8 < 9 overlaps)

Result: A, D, G → 3 non-overlapping activities  ✓ (maximum possible)
```

---

## Solved Examples

### 1. Activity Selection (Interval Scheduling Maximisation)

**Problem:** Given n activities with start/end times, find the maximum number of
non-overlapping activities.

**Greedy strategy:** Always pick the activity that **ends earliest** and doesn't
conflict with the last selected activity.

```python
def activity_selection(activities: list[tuple[int, int]]) -> list[tuple[int, int]]:
    """
    activities: list of (start, end) tuples
    Returns: maximum set of non-overlapping activities
    Time:  O(n log n)   Space: O(1) extra
    """
    activities.sort(key=lambda x: x[1])  # sort by end time
    selected = [activities[0]]
    last_end = activities[0][1]

    for start, end in activities[1:]:
        if start >= last_end:
            selected.append((start, end))
            last_end = end

    return selected


# Example
acts = [(0,3),(1,5),(2,4),(3,6),(4,7),(5,8),(6,9),(7,10),(8,11)]
print(activity_selection(acts))
# [(0, 3), (3, 6), (6, 9)]   → 3 activities
```

**Why it works (exchange argument):** If the optimal solution picks an activity
that ends later, we can swap it with the one that ends earlier without causing
conflicts — the solution stays valid and stays the same size.

---

### 2. Jump Game (LC 55)

**Problem:** Given array `nums`, where `nums[i]` is the max jump length from
position `i`, determine if you can reach the last index.

```
nums = [2, 3, 1, 1, 4]

Position:  0    1    2    3    4
Jump:      2    3    1    1    4
           │    │    │    │
           ├──→ can reach 1,2
                ├──→ can reach 2,3,4  ✓ reached end!
```

```python
def can_jump(nums: list[int]) -> bool:
    """
    Track the farthest reachable index.
    Time: O(n)   Space: O(1)
    """
    farthest = 0
    for i, jump in enumerate(nums):
        if i > farthest:
            return False          # stuck
        farthest = max(farthest, i + jump)
        if farthest >= len(nums) - 1:
            return True
    return True


print(can_jump([2, 3, 1, 1, 4]))  # True
print(can_jump([3, 2, 1, 0, 4]))  # False
```

---

### 3. Gas Station (LC 134)

**Problem:** `n` gas stations in a circle. `gas[i]` fuel gained, `cost[i]` fuel
to travel to station `i+1`. Find the starting station index for a full loop,
or -1 if impossible.

```
gas  = [1, 2, 3, 4, 5]
cost = [3, 4, 5, 1, 2]
net  = [-2,-2,-2, 3, 3]   (gas - cost at each station)

Total net = 0 → a solution exists.

Try starting at index 3:
  Station 3: tank = 0 + 4 - 1 = 3
  Station 4: tank = 3 + 5 - 2 = 6
  Station 0: tank = 6 + 1 - 3 = 4
  Station 1: tank = 4 + 2 - 4 = 2
  Station 2: tank = 2 + 3 - 5 = 0  ✓ made it back
```

```python
def can_complete_circuit(gas: list[int], cost: list[int]) -> int:
    """
    If total gas >= total cost, a solution exists.
    Start from the station after the point where running sum is lowest.
    Time: O(n)   Space: O(1)
    """
    total = 0
    tank = 0
    start = 0

    for i in range(len(gas)):
        diff = gas[i] - cost[i]
        total += diff
        tank += diff
        if tank < 0:
            # Can't start from any station 0..i → try i+1
            start = i + 1
            tank = 0

    return start if total >= 0 else -1


print(can_complete_circuit([1,2,3,4,5], [3,4,5,1,2]))  # 3
```

---

### 4. Meeting Rooms II (LC 253)

**Problem:** Given meeting intervals, find the minimum number of conference rooms
required.

```
Meetings: [0,30], [5,10], [15,20]

Timeline:
Room 1:  [=============================]   (0-30)
Room 2:       [====]     [====]             (5-10, 15-20)

Sort events:
  0  start  → rooms = 1
  5  start  → rooms = 2  ← peak
  10 end    → rooms = 1
  15 start  → rooms = 2
  20 end    → rooms = 1
  30 end    → rooms = 0

Answer: 2 rooms
```

```python
import heapq

def min_meeting_rooms(intervals: list[list[int]]) -> int:
    """
    Use a min-heap to track the earliest ending meeting.
    Time: O(n log n)   Space: O(n)
    """
    if not intervals:
        return 0

    intervals.sort(key=lambda x: x[0])   # sort by start
    heap = [intervals[0][1]]              # end time of first meeting

    for start, end in intervals[1:]:
        if start >= heap[0]:
            heapq.heapreplace(heap, end)  # reuse room
        else:
            heapq.heappush(heap, end)     # need new room

    return len(heap)


# Alternative: sweep line (often cleaner)
def min_meeting_rooms_sweep(intervals: list[list[int]]) -> int:
    events = []
    for s, e in intervals:
        events.append((s, 1))    # +1 at start
        events.append((e, -1))   # -1 at end

    events.sort()
    rooms = max_rooms = 0
    for _, delta in events:
        rooms += delta
        max_rooms = max(max_rooms, rooms)
    return max_rooms


print(min_meeting_rooms([[0,30],[5,10],[15,20]]))  # 2
```

---

### 5. Minimum Platforms (GFG)

**Problem:** Given arrival and departure times of trains, find the minimum number
of platforms required at a railway station.

```
arr  = [9:00, 9:40, 9:50, 11:00, 15:00, 18:00]
dep  = [9:10, 12:00, 11:20, 11:30, 19:00, 20:00]

Events sorted:
  9:00  arr  → plat = 1
  9:10  dep  → plat = 0
  9:40  arr  → plat = 1
  9:50  arr  → plat = 2
  11:00 arr  → plat = 3  ← peak
  11:20 dep  → plat = 2
  11:30 dep  → plat = 1
  12:00 dep  → plat = 0
  15:00 arr  → plat = 1
  18:00 arr  → plat = 2
  19:00 dep  → plat = 1
  20:00 dep  → plat = 0

Answer: 3 platforms
```

```python
def min_platforms(arrivals: list[int], departures: list[int]) -> int:
    """
    Two-pointer sweep after sorting both arrays independently.
    Time: O(n log n)   Space: O(1)
    """
    arrivals.sort()
    departures.sort()

    plat = 0
    max_plat = 0
    i = j = 0

    while i < len(arrivals):
        if arrivals[i] <= departures[j]:
            plat += 1
            max_plat = max(max_plat, plat)
            i += 1
        else:
            plat -= 1
            j += 1

    return max_plat


print(min_platforms(
    [900, 940, 950, 1100, 1500, 1800],
    [910, 1200, 1120, 1130, 1900, 2000]
))  # 3
```

---

## Complexity Summary

```
┌─────────────────────┬──────────────┬───────────┐
│ Problem             │ Time         │ Space     │
├─────────────────────┼──────────────┼───────────┤
│ Activity Selection  │ O(n log n)   │ O(1)      │
│ Jump Game           │ O(n)         │ O(1)      │
│ Gas Station         │ O(n)         │ O(1)      │
│ Meeting Rooms II    │ O(n log n)   │ O(n)      │
│ Minimum Platforms   │ O(n log n)   │ O(1)      │
└─────────────────────┴──────────────┴───────────┘
```

---

## Practice Problems

| # | Problem | Difficulty | Key Idea |
|---|---------|-----------|----------|
| 1 | Jump Game II (LC 45) | Medium | BFS / greedy farthest reach |
| 2 | Task Scheduler (LC 621) | Medium | Most frequent first, idle slots |
| 3 | Partition Labels (LC 763) | Medium | Track last occurrence of each char |
| 4 | Queue Reconstruction by Height (LC 406) | Medium | Sort desc height, insert by k |
| 5 | Non-overlapping Intervals (LC 435) | Medium | Activity selection variant |
| 6 | Minimum Number of Arrows to Burst Balloons (LC 452) | Medium | Interval greedy |
| 7 | Candy (LC 135) | Hard | Two-pass left-right |
| 8 | IPO (LC 502) | Hard | Two heaps: min on capital, max on profit |

---

## Common Greedy Proof Technique: Exchange Argument

1. Assume an optimal solution `OPT` that differs from greedy solution `G`.
2. Find the first point of difference.
3. Show you can swap OPT's choice with G's choice without making the solution worse.
4. Repeat until `OPT` equals `G` → greedy is optimal.
