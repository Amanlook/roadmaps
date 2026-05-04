# Dynamic Programming — All Patterns

> This is a comprehensive reference. Each pattern includes recognition cues, state
> definition, recurrence, base cases, template code, space optimization, and fully
> solved problems with ASCII DP table traces.

---

## Table of Contents

1. [0/1 Knapsack](#1-01-knapsack)
2. [Unbounded Knapsack](#2-unbounded-knapsack)
3. [Longest Common Subsequence (LCS)](#3-longest-common-subsequence-lcs)
4. [Longest Increasing Subsequence (LIS)](#4-longest-increasing-subsequence-lis)
5. [Grid/Matrix DP](#5-gridmatrix-dp)
6. [String DP](#6-string-dp)
7. [Interval DP](#7-interval-dp)
8. [State Machine DP](#8-state-machine-dp)
9. [Tree DP](#9-tree-dp)
10. [Bitmask DP](#10-bitmask-dp)
11. [Practice Problems](#practice-problems)

---

## 1. 0/1 Knapsack

### Recognition Cues

```
- You have a set of items, each used AT MOST ONCE
- You make a binary choice per item: INCLUDE or EXCLUDE
- There is a constraint (capacity, target sum)
- You want to maximize value, or count subsets, or check feasibility
```

### State, Recurrence, Base Cases

```
State:      dp[i][w] = best result considering items 0..i-1 with capacity w
Recurrence: dp[i][w] = max(dp[i-1][w],                    # skip item i
                          dp[i-1][w - wt[i]] + val[i])     # take item i
                        (only if wt[i] <= w)
Base:       dp[0][w] = 0 for all w  (no items)
            dp[i][0] = 0 for all i  (no capacity)
```

### Template

```python
def knapsack_01(weights: list, values: list, capacity: int) -> int:
    n = len(weights)
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        for w in range(capacity + 1):
            dp[i][w] = dp[i - 1][w]  # skip
            if weights[i - 1] <= w:
                dp[i][w] = max(dp[i][w],
                               dp[i - 1][w - weights[i - 1]] + values[i - 1])
    return dp[n][capacity]
```

### Space Optimization — O(W)

Key insight: each row only depends on the previous row. Iterate `w` **right to left**
to avoid using updated values from the current row.

```python
def knapsack_01_optimized(weights: list, values: list, capacity: int) -> int:
    n = len(weights)
    dp = [0] * (capacity + 1)

    for i in range(n):
        for w in range(capacity, weights[i] - 1, -1):  # RIGHT to LEFT
            dp[w] = max(dp[w], dp[w - weights[i]] + values[i])
    return dp[capacity]
```

Why right to left?

```
If we go left to right, dp[w - wt[i]] might already be updated in THIS row,
meaning we'd use item i TWICE. Right to left ensures we read from the
"previous row" values.

  w →  0  1  2  3  4  5  6  7
       ─────────────────────────
       0  0  0  0  0  0  0  0    ← previous row (all zeros)

  Processing item with wt=3, val=4, going RIGHT to LEFT:
  w=7: dp[7] = max(dp[7], dp[7-3]+4) = max(0, dp[4]+4)
       dp[4] hasn't been touched yet → still reading "old" value ✓
```

---

### Solved Problem 1: 0/1 Knapsack (Classic)

**Problem**: Items with weights [1, 3, 4, 5] and values [1, 4, 5, 7]. Capacity = 7.
Find maximum value.

```
Items: (wt=1,val=1), (wt=3,val=4), (wt=4,val=5), (wt=5,val=7)

DP Table (rows = items considered, cols = capacity):

        w=0  w=1  w=2  w=3  w=4  w=5  w=6  w=7
       ┌────┬────┬────┬────┬────┬────┬────┬────┐
  {}   │  0 │  0 │  0 │  0 │  0 │  0 │  0 │  0 │
       ├────┼────┼────┼────┼────┼────┼────┼────┤
  {1}  │  0 │  1 │  1 │  1 │  1 │  1 │  1 │  1 │
       ├────┼────┼────┼────┼────┼────┼────┼────┤
  {3}  │  0 │  1 │  1 │  4 │  5 │  5 │  5 │  5 │
       ├────┼────┼────┼────┼────┼────┼────┼────┤
  {4}  │  0 │  1 │  1 │  4 │  5 │  6 │  6 │  9 │
       ├────┼────┼────┼────┼────┼────┼────┼────┤
  {5}  │  0 │  1 │  1 │  4 │  5 │  7 │  8 │  9 │
       └────┴────┴────┴────┴────┴────┴────┴────┘

Answer: dp[4][7] = 9  (take items with wt=3,val=4 and wt=4,val=5)

Trace for dp[4][7]:
  dp[4][7] = max(dp[3][7], dp[3][7-5]+7) = max(9, dp[3][2]+7) = max(9, 1+7) = 9
  The max came from the previous row → item 5 NOT taken.
  Backtrack: dp[3][7] = max(dp[2][7], dp[2][3]+5) = max(5, 4+5) = 9 → item 4 TAKEN.
  Remaining capacity: 7-4 = 3. dp[2][3] = 4 → item 3 (wt=3) TAKEN.
  Items taken: wt=3 + wt=4 = 7, val=4 + val=5 = 9 ✓
```

---

### Solved Problem 2: Subset Sum (LC 416 — Partition Equal Subset Sum)

**Problem**: Given [1, 5, 11, 5], can you partition into two subsets with equal sum?

```python
def can_partition(nums: list[int]) -> bool:
    """
    LC 416. Partition Equal Subset Sum.
    Reduce to: does a subset exist that sums to total // 2?
    This is a 0/1 knapsack where we check feasibility.
    """
    total = sum(nums)
    if total % 2 != 0:
        return False
    target = total // 2

    dp = [False] * (target + 1)
    dp[0] = True  # empty subset sums to 0

    for num in nums:
        for t in range(target, num - 1, -1):  # right to left
            dp[t] = dp[t] or dp[t - num]

    return dp[target]
```

```
nums = [1, 5, 11, 5], total = 22, target = 11

dp after each item (T=True, .=False):

         t=0  1  2  3  4  5  6  7  8  9  10  11
init:      T  .  .  .  .  .  .  .  .  .   .   .
after 1:   T  T  .  .  .  .  .  .  .  .   .   .
after 5:   T  T  .  .  .  T  T  .  .  .   .   .
after 11:  T  T  .  .  .  T  T  .  .  .   .   T ← found!
                                                    (but continue)
after 5:   T  T  .  .  .  T  T  .  .  .   T   T

dp[11] = True → answer is YES
Subset: {11} and {1, 5, 5}
```

---

### Solved Problem 3: Target Sum (LC 494)

**Problem**: Given nums = [1, 1, 1, 1, 1], target = 3. Assign + or - to each number.
Count the number of ways to reach the target.

```python
def find_target_sum_ways(nums: list[int], target: int) -> int:
    """
    LC 494. Target Sum.
    Let P = set of numbers with +, N = set with -.
    P - N = target, P + N = total
    → P = (target + total) / 2
    Reduce to: count subsets that sum to P. This is a 0/1 knapsack counting problem.
    """
    total = sum(nums)
    if (target + total) % 2 != 0 or abs(target) > total:
        return 0
    new_target = (target + total) // 2

    dp = [0] * (new_target + 1)
    dp[0] = 1  # one way to reach sum 0: pick nothing

    for num in nums:
        for t in range(new_target, num - 1, -1):
            dp[t] += dp[t - num]

    return dp[new_target]
```

```
nums = [1,1,1,1,1], target = 3
total = 5, new_target = (3+5)//2 = 4

         t=0  1  2  3  4
init:      1  0  0  0  0
after 1:   1  1  0  0  0
after 1:   1  2  1  0  0
after 1:   1  3  3  1  0
after 1:   1  4  6  4  1
after 1:   1  5 10 10  5

dp[4] = 5 → 5 ways to assign +/- to reach target 3
```

---

## 2. Unbounded Knapsack

### Recognition Cues

```
- Similar to 0/1 knapsack BUT each item can be used UNLIMITED times
- "Minimum number of coins", "number of ways to make change"
- "Cut a rod into pieces to maximize profit"
```

### Key Difference from 0/1

```
0/1 Knapsack:       dp[i][w] uses dp[i-1][w - wt[i]]   (previous row)
Unbounded Knapsack: dp[i][w] uses dp[i][w - wt[i]]      (SAME row — reuse item)

Space-optimized:
  0/1:       iterate w RIGHT to LEFT  (prevent reuse)
  Unbounded: iterate w LEFT to RIGHT  (allow reuse)
```

### Template

```python
def unbounded_knapsack(weights: list, values: list, capacity: int) -> int:
    dp = [0] * (capacity + 1)
    for w in range(capacity + 1):
        for i in range(len(weights)):
            if weights[i] <= w:
                dp[w] = max(dp[w], dp[w - weights[i]] + values[i])
    return dp[capacity]
```

---

### Solved Problem 1: Coin Change — Minimum Coins (LC 322)

**Problem**: coins = [1, 3, 4], amount = 6. Find minimum coins needed.

```python
def coin_change(coins: list[int], amount: int) -> int:
    """
    LC 322. Coin Change.
    State:      dp[a] = minimum coins to make amount a
    Recurrence: dp[a] = min(dp[a - c] + 1) for each coin c <= a
    Base:       dp[0] = 0
    """
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0

    for a in range(1, amount + 1):
        for c in coins:
            if c <= a and dp[a - c] != float('inf'):
                dp[a] = min(dp[a], dp[a - c] + 1)

    return dp[amount] if dp[amount] != float('inf') else -1
```

```
coins = [1, 3, 4], amount = 6

  a=0  1  2  3  4  5  6
┌────┬──┬──┬──┬──┬──┬──┐
│  0 │ 1│ 2│ 1│ 1│ 2│ 2│
└────┴──┴──┴──┴──┴──┴──┘

Trace:
  dp[0] = 0
  dp[1] = dp[1-1]+1 = 1                    (use coin 1)
  dp[2] = dp[2-1]+1 = 2                    (use coin 1)
  dp[3] = min(dp[2]+1, dp[0]+1) = min(3,1) = 1  (use coin 3)
  dp[4] = min(dp[3]+1, dp[1]+1, dp[0]+1) = min(2,2,1) = 1  (use coin 4)
  dp[5] = min(dp[4]+1, dp[2]+1, dp[1]+1) = min(2,3,2) = 2  (coins 4+1 or 3+1+1)
  dp[6] = min(dp[5]+1, dp[3]+1, dp[2]+1) = min(3,2,3) = 2  (coins 3+3)

Answer: 2 coins (3 + 3)
```

---

### Solved Problem 2: Coin Change 2 — Count Ways (LC 518)

**Problem**: coins = [1, 2, 5], amount = 5. Count combinations (not permutations).

```python
def change(amount: int, coins: list[int]) -> int:
    """
    LC 518. Coin Change II.
    Key: iterate coins in OUTER loop to avoid counting permutations.
    If we put amount in outer loop, [1,2] and [2,1] are counted separately.
    """
    dp = [0] * (amount + 1)
    dp[0] = 1  # one way to make 0: use no coins

    for c in coins:              # outer: each coin considered once
        for a in range(c, amount + 1):  # inner: left to right (unbounded)
            dp[a] += dp[a - c]

    return dp[amount]
```

```
coins = [1, 2, 5], amount = 5

         a=0  1  2  3  4  5
init:      1  0  0  0  0  0
after c=1: 1  1  1  1  1  1    (only using 1s)
after c=2: 1  1  2  2  3  3    (using 1s and 2s)
after c=5: 1  1  2  2  3  4    (using 1s, 2s, and 5s)

Answer: 4 combinations
  {5}, {2+2+1}, {2+1+1+1}, {1+1+1+1+1}
```

---

### Solved Problem 3: Rod Cutting

**Problem**: Rod of length 5. Prices: length 1=$2, 2=$5, 3=$7, 4=$8, 5=$10.
Maximize revenue.

```python
def rod_cutting(prices: list[int], n: int) -> int:
    """
    prices[i] = price of rod of length i+1.
    dp[l] = max revenue for rod of length l.
    """
    dp = [0] * (n + 1)
    for l in range(1, n + 1):
        for cut in range(1, l + 1):
            dp[l] = max(dp[l], prices[cut - 1] + dp[l - cut])
    return dp[n]
```

```
prices = [2, 5, 7, 8, 10], n = 5

  l=0  1  2  3   4   5
┌────┬──┬──┬───┬───┬───┐
│  0 │ 2│ 5│ 7 │ 10│ 12│
└────┴──┴──┴───┴───┴───┘

dp[4] = max(p[1]+dp[3], p[2]+dp[2], p[3]+dp[1], p[4]+dp[0])
       = max(2+7, 5+5, 7+2, 8+0) = max(9,10,9,8) = 10  (two pieces of length 2)
dp[5] = max(2+10, 5+7, 7+5, 8+2, 10+0) = max(12,12,12,10,10) = 12
       (length 2 + length 3, or 2+2+1, etc.)

Answer: 12
```

---

## 3. Longest Common Subsequence (LCS)

### Recognition Cues

```
- Two sequences (strings/arrays) involved
- Looking for longest/shortest common structure
- Edit distance, diff algorithms
- Matching, aligning, transforming one sequence to another
```

### State, Recurrence, Base Cases

```
State:      dp[i][j] = LCS length of s1[0..i-1] and s2[0..j-1]
Recurrence: if s1[i-1] == s2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1       # match → extend
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])  # skip one char
Base:       dp[0][j] = 0, dp[i][0] = 0             # empty string
```

### Template

```python
def lcs(s1: str, s2: str) -> int:
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i - 1] == s2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    return dp[m][n]
```

### Space Optimization — O(min(m,n))

Each row depends only on the previous row.

```python
def lcs_optimized(s1: str, s2: str) -> int:
    if len(s1) < len(s2):
        s1, s2 = s2, s1  # ensure s2 is shorter
    m, n = len(s1), len(s2)
    prev = [0] * (n + 1)

    for i in range(1, m + 1):
        curr = [0] * (n + 1)
        for j in range(1, n + 1):
            if s1[i - 1] == s2[j - 1]:
                curr[j] = prev[j - 1] + 1
            else:
                curr[j] = max(prev[j], curr[j - 1])
        prev = curr

    return prev[n]
```

---

### Solved Problem 1: Longest Common Subsequence (LC 1143)

**Problem**: s1 = "abcde", s2 = "ace". Find LCS length.

```
DP Table:

         ""  a  c  e
      ┌────┬──┬──┬──┐
  ""  │  0 │ 0│ 0│ 0│
      ├────┼──┼──┼──┤
  a   │  0 │ 1│ 1│ 1│  a==a → dp[0][0]+1 = 1
      ├────┼──┼──┼──┤
  b   │  0 │ 1│ 1│ 1│  b≠a,c,e → carry max from above/left
      ├────┼──┼──┼──┤
  c   │  0 │ 1│ 2│ 2│  c==c → dp[2][1]+1 = 2
      ├────┼──┼──┼──┤
  d   │  0 │ 1│ 2│ 2│  d≠a,c,e → carry
      ├────┼──┼──┼──┤
  e   │  0 │ 1│ 2│ 3│  e==e → dp[4][2]+1 = 3
      └────┴──┴──┴──┘

Answer: 3  (LCS = "ace")

Reconstructing the LCS (backtrack from dp[5][3]):
  dp[5][3]=3, s1[4]='e'==s2[2]='e' → take 'e', go diagonal to dp[4][2]
  dp[4][2]=2, s1[3]='d'≠s2[1]='c' → go up (dp[3][2]=2 ≥ dp[4][1]=1)
  dp[3][2]=2, s1[2]='c'==s2[1]='c' → take 'c', go diagonal to dp[2][1]
  dp[2][1]=1, s1[1]='b'≠s2[0]='a' → go up (dp[1][1]=1 ≥ dp[2][0]=0)
  dp[1][1]=1, s1[0]='a'==s2[0]='a' → take 'a', go diagonal to dp[0][0]
  LCS (reversed): e, c, a → "ace" ✓
```

---

### Solved Problem 2: Edit Distance (LC 72)

**Problem**: word1 = "horse", word2 = "ros". Find minimum operations (insert, delete, replace).

```python
def min_distance(word1: str, word2: str) -> int:
    """
    LC 72. Edit Distance.
    State:      dp[i][j] = min ops to convert word1[0..i-1] to word2[0..j-1]
    Recurrence: if word1[i-1] == word2[j-1]:
                    dp[i][j] = dp[i-1][j-1]         # no op needed
                else:
                    dp[i][j] = 1 + min(dp[i-1][j],    # delete from word1
                                       dp[i][j-1],    # insert into word1
                                       dp[i-1][j-1])  # replace
    Base:       dp[i][0] = i  (delete all chars)
                dp[0][j] = j  (insert all chars)
    """
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i - 1] == word2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = 1 + min(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1])

    return dp[m][n]
```

```
word1 = "horse", word2 = "ros"

         ""  r  o  s
      ┌────┬──┬──┬──┐
  ""  │  0 │ 1│ 2│ 3│
      ├────┼──┼──┼──┤
  h   │  1 │ 1│ 2│ 3│  h≠r → 1+min(1,1,0) = 1
      ├────┼──┼──┼──┤
  o   │  2 │ 2│ 1│ 2│  o==o → dp[1][1] = 1
      ├────┼──┼──┼──┤
  r   │  3 │ 2│ 2│ 2│  r==r at (3,1) → dp[2][0] = 2
      ├────┼──┼──┼──┤
  s   │  4 │ 3│ 3│ 2│  s==s → dp[3][2] = 2
      ├────┼──┼──┼──┤
  e   │  5 │ 4│ 4│ 3│  e≠s → 1+min(2,4,2) = 3
      └────┴──┴──┴──┘

Answer: 3 operations
  horse → rorse (replace h→r) → rose (delete r) → ros (delete e)
```

---

### Solved Problem 3: Longest Common Substring

**Problem**: s1 = "abcde", s2 = "abfce". Find longest common **contiguous** substring.

```python
def longest_common_substring(s1: str, s2: str) -> int:
    """
    Difference from LCS: substring must be CONTIGUOUS.
    If chars don't match, reset to 0 (no skip allowed).
    """
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    result = 0

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i - 1] == s2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
                result = max(result, dp[i][j])
            # else: dp[i][j] = 0 (already initialized)

    return result
```

```
s1 = "abcde", s2 = "abfce"

         ""  a  b  f  c  e
      ┌────┬──┬──┬──┬──┬──┐
  ""  │  0 │ 0│ 0│ 0│ 0│ 0│
  a   │  0 │ 1│ 0│ 0│ 0│ 0│
  b   │  0 │ 0│ 2│ 0│ 0│ 0│  ← "ab" is common, length 2
  c   │  0 │ 0│ 0│ 0│ 1│ 0│
  d   │  0 │ 0│ 0│ 0│ 0│ 0│
  e   │  0 │ 0│ 0│ 0│ 0│ 1│
      └────┴──┴──┴──┴──┴──┘

Answer: 2 (substring "ab")
```

---

## 4. Longest Increasing Subsequence (LIS)

### Recognition Cues

```
- Single sequence (not two)
- Looking for longest/count of increasing (or decreasing) subsequence
- Envelope nesting, chain problems
- Often combined with binary search for O(n log n)
```

### State, Recurrence, Base Cases

```
State:      dp[i] = length of LIS ending at index i
Recurrence: dp[i] = max(dp[j] + 1) for all j < i where nums[j] < nums[i]
Base:       dp[i] = 1 for all i (each element is a subsequence of length 1)
```

### Template — O(n²)

```python
def lis(nums: list[int]) -> int:
    n = len(nums)
    if n == 0:
        return 0
    dp = [1] * n

    for i in range(1, n):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j] + 1)

    return max(dp)
```

### Optimized — O(n log n) with Binary Search

```python
import bisect

def lis_binary_search(nums: list[int]) -> int:
    """
    Maintain a 'tails' array where tails[i] = smallest tail element
    for an increasing subsequence of length i+1.
    """
    tails = []
    for num in nums:
        pos = bisect.bisect_left(tails, num)
        if pos == len(tails):
            tails.append(num)
        else:
            tails[pos] = num
    return len(tails)
```

---

### Solved Problem 1: Longest Increasing Subsequence (LC 300)

**Problem**: nums = [10, 9, 2, 5, 3, 7, 101, 18]

```
O(n²) approach — dp table:

  Index:  0    1   2   3   4   5    6    7
  nums: [10,  9,  2,  5,  3,  7, 101,  18]
  dp:   [ 1,  1,  1,  2,  2,  3,   4,   4]

  dp[0] = 1 (just [10])
  dp[1] = 1 (just [9], no j<1 with nums[j]<9... wait, 10>9, skip)
  dp[2] = 1 (just [2])
  dp[3] = max over j<3 where nums[j]<5:
          j=2: nums[2]=2<5 → dp[2]+1 = 2  → dp[3]=2
  dp[4] = j=2: 2<3 → dp[2]+1 = 2  → dp[4]=2
  dp[5] = j=2: 2<7 → 2, j=3: 5<7 → 3, j=4: 3<7 → 3  → dp[5]=3
  dp[6] = j=5: 7<101 → 4  → dp[6]=4
  dp[7] = j=5: 7<18 → 4   → dp[7]=4

  Answer: max(dp) = 4  (e.g., [2, 3, 7, 101] or [2, 3, 7, 18])


O(n log n) approach — tails array trace:

  num=10:  tails=[] → append → [10]
  num=9:   bisect_left([10], 9) = 0 → replace → [9]
  num=2:   bisect_left([9], 2) = 0 → replace → [2]
  num=5:   bisect_left([2], 5) = 1 → append → [2, 5]
  num=3:   bisect_left([2,5], 3) = 1 → replace → [2, 3]
  num=7:   bisect_left([2,3], 7) = 2 → append → [2, 3, 7]
  num=101: bisect_left([2,3,7], 101) = 3 → append → [2, 3, 7, 101]
  num=18:  bisect_left([2,3,7,101], 18) = 3 → replace → [2, 3, 7, 18]

  len(tails) = 4 ✓

  Note: tails is NOT the actual LIS — it's a tool for computing the length.
```

---

### Solved Problem 2: Russian Doll Envelopes (LC 354)

**Problem**: envelopes = [[5,4],[6,4],[6,7],[2,3]]. Find max nesting.

```python
def max_envelopes(envelopes: list[list[int]]) -> int:
    """
    LC 354. Sort by width ascending, then height DESCENDING.
    Then find LIS on heights.
    Why descending height? For same width, we can't nest, so descending
    prevents picking multiple envelopes with same width.
    """
    envelopes.sort(key=lambda x: (x[0], -x[1]))
    heights = [e[1] for e in envelopes]
    return lis_binary_search(heights)
```

```
Input:  [[5,4],[6,4],[6,7],[2,3]]
Sorted: [[2,3],[5,4],[6,7],[6,4]]   (width asc, height desc for same width)
                                      Note: [6,7] before [6,4]
Heights: [3, 4, 7, 4]
LIS of heights: [3, 4, 7] → length 3

Answer: 3 (envelopes [2,3] → [5,4] → [6,7])
```

---

## 5. Grid/Matrix DP

### Recognition Cues

```
- 2D grid traversal
- Move only right/down (or limited directions)
- Count paths, minimize/maximize cost
- Robot moving from top-left to bottom-right
```

### Template

```python
def grid_dp(grid: list[list[int]]) -> int:
    m, n = len(grid), len(grid[0])
    dp = [[0] * n for _ in range(m)]
    dp[0][0] = grid[0][0]

    # Fill first row and first column
    for j in range(1, n):
        dp[0][j] = dp[0][j - 1] + grid[0][j]
    for i in range(1, m):
        dp[i][0] = dp[i - 1][0] + grid[i][0]

    # Fill rest
    for i in range(1, m):
        for j in range(1, n):
            dp[i][j] = grid[i][j] + min(dp[i - 1][j], dp[i][j - 1])

    return dp[m - 1][n - 1]
```

### Space Optimization — O(n)

```python
def grid_dp_optimized(grid: list[list[int]]) -> int:
    m, n = len(grid), len(grid[0])
    dp = [0] * n
    dp[0] = grid[0][0]
    for j in range(1, n):
        dp[j] = dp[j - 1] + grid[0][j]

    for i in range(1, m):
        dp[0] += grid[i][0]
        for j in range(1, n):
            dp[j] = grid[i][j] + min(dp[j], dp[j - 1])
            #                         ↑ top     ↑ left

    return dp[n - 1]
```

---

### Solved Problem 1: Unique Paths (LC 62)

**Problem**: m×n grid, move only right or down. Count paths from (0,0) to (m-1,n-1).

```python
def unique_paths(m: int, n: int) -> int:
    dp = [1] * n  # first row is all 1s
    for i in range(1, m):
        for j in range(1, n):
            dp[j] += dp[j - 1]  # dp[j] (from above) + dp[j-1] (from left)
    return dp[n - 1]
```

```
m=3, n=4

  ┌───┬───┬───┬───┐
  │ 1 │ 1 │ 1 │ 1 │
  ├───┼───┼───┼───┤
  │ 1 │ 2 │ 3 │ 4 │
  ├───┼───┼───┼───┤
  │ 1 │ 3 │ 6 │10 │
  └───┴───┴───┴───┘

dp[2][3] = dp[1][3] + dp[2][2] = 4 + 6 = 10

Answer: 10 paths
```

---

### Solved Problem 2: Minimum Path Sum (LC 64)

**Problem**: grid = [[1,3,1],[1,5,1],[4,2,1]]. Find min cost path top-left to bottom-right.

```
Grid:           DP Table:
┌───┬───┬───┐   ┌───┬───┬───┐
│ 1 │ 3 │ 1 │   │ 1 │ 4 │ 5 │
├───┼───┼───┤   ├───┼───┼───┤
│ 1 │ 5 │ 1 │   │ 2 │ 7 │ 6 │
├───┼───┼───┤   ├───┼───┼───┤
│ 4 │ 2 │ 1 │   │ 6 │ 8 │ 7 │
└───┴───┴───┘   └───┴───┴───┘

dp[1][2] = grid[1][2] + min(dp[0][2], dp[1][1]) = 1 + min(5,7) = 6
dp[2][2] = grid[2][2] + min(dp[1][2], dp[2][1]) = 1 + min(6,8) = 7

Answer: 7  (path: 1→3→1→1→1)
```

---

### Solved Problem 3: Dungeon Game (LC 174)

**Problem**: Grid with health values. Find min initial HP to reach bottom-right alive.

```python
def calculate_minimum_hp(dungeon: list[list[int]]) -> int:
    """
    LC 174. Work BACKWARDS from bottom-right to top-left.
    dp[i][j] = min HP needed when entering cell (i,j).
    """
    m, n = len(dungeon), len(dungeon[0])
    dp = [[float('inf')] * (n + 1) for _ in range(m + 1)]
    dp[m][n - 1] = dp[m - 1][n] = 1  # need at least 1 HP to be alive

    for i in range(m - 1, -1, -1):
        for j in range(n - 1, -1, -1):
            min_hp_on_exit = min(dp[i + 1][j], dp[i][j + 1])
            dp[i][j] = max(min_hp_on_exit - dungeon[i][j], 1)

    return dp[0][0]
```

```
dungeon:           dp (min HP needed):
┌────┬────┬────┐   ┌────┬────┬────┐
│ -2 │ -3 │  3 │   │  7 │  5 │  2 │
├────┼────┼────┤   ├────┼────┼────┤
│ -5 │-10 │  1 │   │  6 │ 11 │  5 │
├────┼────┼────┤   ├────┼────┼────┤
│ 10 │ 30 │ -5 │   │  1 │  1 │  6 │
└────┴────┴────┘   └────┴────┴────┘

dp[2][2] = max(1 - (-5), 1) = 6
dp[2][1] = max(min(inf,6) - 30, 1) = max(-24, 1) = 1
dp[0][0] = max(min(6,5) - (-2), 1) = max(7, 1) = 7

Answer: 7 initial HP
```

---

## 6. String DP

### Recognition Cues

```
- String matching, partitioning, or validation
- Palindrome problems
- Regular expression / wildcard matching
- Word segmentation
```

---

### Solved Problem 1: Word Break (LC 139)

**Problem**: s = "leetcode", wordDict = ["leet", "code"]. Can s be segmented?

```python
def word_break(s: str, word_dict: list[str]) -> bool:
    """
    LC 139.
    State:      dp[i] = True if s[0..i-1] can be segmented
    Recurrence: dp[i] = any(dp[j] and s[j:i] in wordSet) for j in 0..i-1
    Base:       dp[0] = True (empty string)
    """
    word_set = set(word_dict)
    n = len(s)
    dp = [False] * (n + 1)
    dp[0] = True

    for i in range(1, n + 1):
        for j in range(i):
            if dp[j] and s[j:i] in word_set:
                dp[i] = True
                break

    return dp[n]
```

```
s = "leetcode", dict = {"leet", "code"}

  i=0  1  2  3  4  5  6  7  8
  dp:  T  F  F  F  T  F  F  F  T
                    ↑              ↑
            dp[0]=T and            dp[4]=T and
            s[0:4]="leet"∈dict     s[4:8]="code"∈dict

Answer: True
```

---

### Solved Problem 2: Palindrome Partitioning II (LC 132)

**Problem**: s = "aab". Find minimum cuts for palindrome partitioning.

```python
def min_cut(s: str) -> int:
    """
    LC 132. Min cuts so every substring is a palindrome.
    Two DPs:
      1. is_pal[i][j] = True if s[i..j] is palindrome
      2. dp[i] = min cuts for s[0..i]
    """
    n = len(s)
    # Precompute palindromes
    is_pal = [[False] * n for _ in range(n)]
    for i in range(n - 1, -1, -1):
        for j in range(i, n):
            if s[i] == s[j] and (j - i <= 2 or is_pal[i + 1][j - 1]):
                is_pal[i][j] = True

    dp = list(range(n))  # worst case: cut after every char
    for i in range(1, n):
        if is_pal[0][i]:
            dp[i] = 0
            continue
        for j in range(1, i + 1):
            if is_pal[j][i]:
                dp[i] = min(dp[i], dp[j - 1] + 1)

    return dp[n - 1]
```

```
s = "aab"

is_pal table:
       a  a  b
  a  [ T  T  F ]
  a  [ .  T  F ]
  b  [ .  .  T ]

dp: [0, 0, 1]
  dp[0] = 0 ("a" is palindrome, no cut)
  dp[1] = 0 ("aa" is palindrome, no cut)
  dp[2]: "aab" not palindrome.
         j=1: is_pal[1][2]="ab"? No
         j=2: is_pal[2][2]="b"? Yes → dp[1]+1 = 1
         dp[2] = 1

Answer: 1 cut → "aa" | "b"
```

---

### Solved Problem 3: Regular Expression Matching (LC 10)

**Problem**: s = "aab", p = "c*a*b". Does p match s?

```python
def is_match(s: str, p: str) -> bool:
    """
    LC 10. '.' matches any char, '*' matches zero or more of preceding.
    State:      dp[i][j] = True if s[0..i-1] matches p[0..j-1]
    """
    m, n = len(s), len(p)
    dp = [[False] * (n + 1) for _ in range(m + 1)]
    dp[0][0] = True

    # Base: empty string can match patterns like "a*b*c*"
    for j in range(2, n + 1):
        if p[j - 1] == '*':
            dp[0][j] = dp[0][j - 2]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if p[j - 1] == '.' or p[j - 1] == s[i - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            elif p[j - 1] == '*':
                dp[i][j] = dp[i][j - 2]  # zero occurrences
                if p[j - 2] == '.' or p[j - 2] == s[i - 1]:
                    dp[i][j] = dp[i][j] or dp[i - 1][j]  # one+ occurrences

    return dp[m][n]
```

```
s = "aab", p = "c*a*b"

         ""  c  *  a  *  b
      ┌────┬──┬──┬──┬──┬──┐
  ""  │  T │ F│ T│ F│ T│ F│  c* and a* can match empty
      ├────┼──┼──┼──┼──┼──┤
  a   │  F │ F│ F│ T│ T│ F│  a matches a; a* matches "a"
      ├────┼──┼──┼──┼──┼──┤
  a   │  F │ F│ F│ F│ T│ F│  a* matches "aa"
      ├────┼──┼──┼──┼──┼──┤
  b   │  F │ F│ F│ F│ F│ T│  b matches b ✓
      └────┴──┴──┴──┴──┴──┘

Answer: True
```

---

## 7. Interval DP

### Recognition Cues

```
- Problem involves merging/splitting a sequence
- Optimal result depends on where you split/partition
- "Matrix chain multiplication" style
- Typically O(n³) time
- Keywords: "merge", "burst", "remove", "partition range"
```

### State, Recurrence

```
State:      dp[i][j] = optimal result for the subarray/interval [i..j]
Recurrence: dp[i][j] = optimize over all split points k in [i..j]:
                dp[i][j] = best(dp[i][k] + dp[k+1][j] + cost(i, k, j))
Base:       dp[i][i] = base value (single element)
```

### Template

```python
def interval_dp(arr: list) -> int:
    n = len(arr)
    dp = [[0] * n for _ in range(n)]

    # Base cases: length 1
    for i in range(n):
        dp[i][i] = 0  # or appropriate base value

    # Fill by increasing interval length
    for length in range(2, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1
            dp[i][j] = float('inf')
            for k in range(i, j):
                dp[i][j] = min(dp[i][j],
                               dp[i][k] + dp[k + 1][j] + cost(i, k, j))

    return dp[0][n - 1]
```

---

### Solved Problem 1: Burst Balloons (LC 312)

**Problem**: nums = [3, 1, 5, 8]. Burst all balloons to maximize coins.
Bursting balloon i gives nums[left] * nums[i] * nums[right] coins.

```python
def max_coins(nums: list[int]) -> int:
    """
    LC 312. Burst Balloons.
    Key insight: think of balloon k as the LAST one to burst in interval [i,j].
    Add boundary balloons with value 1.
    """
    nums = [1] + nums + [1]
    n = len(nums)
    dp = [[0] * n for _ in range(n)]

    for length in range(2, n):  # gap between boundaries
        for i in range(n - length):
            j = i + length
            for k in range(i + 1, j):  # k is last to burst
                dp[i][j] = max(dp[i][j],
                               dp[i][k] + dp[k][j] +
                               nums[i] * nums[k] * nums[j])

    return dp[0][n - 1]
```

```
nums = [3,1,5,8] → with boundaries: [1, 3, 1, 5, 8, 1]
Indices:                               0  1  2  3  4  5

dp[i][j] = max coins from bursting all balloons strictly between i and j,
           where k is the LAST balloon popped.

dp[0][5] (full range):
  k=1: dp[0][1] + dp[1][5] + 1*3*1 = 0 + dp[1][5] + 3
  k=2: dp[0][2] + dp[2][5] + 1*1*1 = 3 + dp[2][5] + 1
  k=3: dp[0][3] + dp[3][5] + 1*5*1 = ...
  k=4: dp[0][4] + dp[4][5] + 1*8*1 = ...

  (Computing all sub-intervals... the final answer is 167)

Answer: 167
```

---

### Solved Problem 2: Matrix Chain Multiplication

**Problem**: Matrices with dimensions [10, 30, 5, 60]. Find min multiplications.

```python
def matrix_chain_order(dims: list[int]) -> int:
    """
    Matrix i has dimensions dims[i] x dims[i+1].
    dp[i][j] = min scalar multiplications to compute product of matrices i..j.
    """
    n = len(dims) - 1  # number of matrices
    dp = [[0] * n for _ in range(n)]

    for length in range(2, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1
            dp[i][j] = float('inf')
            for k in range(i, j):
                cost = dp[i][k] + dp[k + 1][j] + dims[i] * dims[k + 1] * dims[j + 1]
                dp[i][j] = min(dp[i][j], cost)

    return dp[0][n - 1]
```

```
dims = [10, 30, 5, 60]
Matrices: A(10x30), B(30x5), C(5x60)

dp table (matrices indexed 0,1,2):

       0      1      2
  0 [  0   1500   ??? ]
  1 [  -      0   9000 ]
  2 [  -      -      0 ]

dp[0][1] = 10*30*5 = 1500        (A*B)
dp[1][2] = 30*5*60 = 9000        (B*C)
dp[0][2] = min(
    dp[0][0]+dp[1][2]+10*30*60,  = 0+9000+18000 = 27000  ((A)(BC))
    dp[0][1]+dp[2][2]+10*5*60    = 1500+0+3000  = 4500   ((AB)(C))
) = 4500

Answer: 4500 (multiply A*B first, then result*C)
```

---

## 8. State Machine DP

### Recognition Cues

```
- Problem has distinct STATES you transition between
- "Buy and sell stock" problems
- Cooldown periods, transaction limits
- State transitions are well-defined (hold/not hold, resting/active)
```

### Framework

```
Define states explicitly and model transitions.

Stock trading example:
  States: REST (no stock), HOLD (have stock), COOLDOWN (just sold)

  REST → HOLD  (buy)
  HOLD → REST  (sell)
  HOLD → HOLD  (do nothing)
  REST → REST  (do nothing)

  Transition diagram:

       buy              sell
  REST ────→ HOLD ────→ SOLD/REST
   ↑ │        │ │           │
   │ └────────┘ └───────────┘
   │  (do nothing) (do nothing)
   └────────────────────────┘
            (cooldown)
```

---

### Solved Problem 1: Best Time to Buy and Sell Stock (LC 121) — One Transaction

```python
def max_profit_one(prices: list[int]) -> int:
    """Track min price seen so far, maximize profit."""
    min_price = float('inf')
    max_profit = 0
    for price in prices:
        min_price = min(min_price, price)
        max_profit = max(max_profit, price - min_price)
    return max_profit
```

---

### Solved Problem 2: Best Time to Buy and Sell Stock II (LC 122) — Unlimited Transactions

```python
def max_profit_unlimited(prices: list[int]) -> int:
    """Collect every upswing."""
    return sum(max(prices[i] - prices[i - 1], 0) for i in range(1, len(prices)))
```

---

### Solved Problem 3: Best Time to Buy and Sell Stock III (LC 123) — At Most 2 Transactions

```python
def max_profit_two(prices: list[int]) -> int:
    """
    State machine with 4 states:
      buy1:  max profit after 1st buy
      sell1: max profit after 1st sell
      buy2:  max profit after 2nd buy
      sell2: max profit after 2nd sell
    """
    buy1 = buy2 = float('-inf')
    sell1 = sell2 = 0

    for price in prices:
        buy1 = max(buy1, -price)
        sell1 = max(sell1, buy1 + price)
        buy2 = max(buy2, sell1 - price)
        sell2 = max(sell2, buy2 + price)

    return sell2
```

```
prices = [3, 3, 5, 0, 0, 3, 1, 4]

Step   price  buy1  sell1  buy2  sell2
────   ─────  ────  ─────  ────  ─────
  0      3     -3     0     -3     0
  1      3     -3     0     -3     0
  2      5     -3     2     -3     2
  3      0     -3     2      2     2
  4      0     -3     2      2     2
  5      3     -3     2      2     5
  6      1     -3     2      2     5
  7      4     -3     2      2     6

Answer: 6  (buy at 0, sell at 3, buy at 1, sell at 4)
```

---

### Solved Problem 4: Best Time to Buy and Sell Stock IV (LC 188) — At Most k Transactions

```python
def max_profit_k(k: int, prices: list[int]) -> int:
    """
    General case: at most k transactions.
    If k >= n//2, it's equivalent to unlimited transactions.
    """
    n = len(prices)
    if k >= n // 2:
        return sum(max(prices[i] - prices[i - 1], 0) for i in range(1, n))

    # buy[j] = max profit having done j-th buy (holding stock)
    # sell[j] = max profit having done j-th sell (not holding)
    buy = [float('-inf')] * (k + 1)
    sell = [0] * (k + 1)

    for price in prices:
        for j in range(1, k + 1):
            buy[j] = max(buy[j], sell[j - 1] - price)
            sell[j] = max(sell[j], buy[j] + price)

    return sell[k]
```

---

### Solved Problem 5: With Cooldown (LC 309)

```python
def max_profit_cooldown(prices: list[int]) -> int:
    """
    After selling, must wait one day before buying.
    States: hold, sold, rest
    """
    hold = float('-inf')  # holding stock
    sold = 0               # just sold (cooldown next day)
    rest = 0               # not holding, free to buy

    for price in prices:
        prev_hold = hold
        hold = max(hold, rest - price)       # buy or keep holding
        rest = max(rest, sold)               # do nothing or come off cooldown
        sold = prev_hold + price             # sell

    return max(sold, rest)
```

```
State transitions:

  ┌──────┐   buy    ┌──────┐   sell   ┌──────┐
  │ REST │ ───────→ │ HOLD │ ───────→ │ SOLD │
  │      │ ←─────── │      │          │      │
  └──┬───┘ (can't   └──┬───┘          └──┬───┘
     │      go back)    │                 │
     │ do nothing       │ do nothing      │ cooldown
     └─────→ REST ←─────┘                 │
                    ←──────────────────────┘
```

---

### Solved Problem 6: With Transaction Fee (LC 714)

```python
def max_profit_fee(prices: list[int], fee: int) -> int:
    """Unlimited transactions, but each costs a fee."""
    hold = -prices[0]  # holding stock
    cash = 0            # not holding

    for price in prices[1:]:
        hold = max(hold, cash - price)
        cash = max(cash, hold + price - fee)

    return cash
```

---

## 9. Tree DP

### Recognition Cues

```
- Problem on a tree (binary tree or general tree)
- Each node makes a decision that depends on children's results
- DFS/post-order traversal naturally gives bottom-up DP
- Return multiple values from each subtree (e.g., rob/not rob)
```

### Framework

```
def tree_dp(node):
    if not node:
        return base_case

    left = tree_dp(node.left)
    right = tree_dp(node.right)

    # Combine results from children
    include_node = f(node.val, left_exclude, right_exclude)
    exclude_node = g(left_best, right_best)

    return (include_node, exclude_node)
```

---

### Solved Problem 1: House Robber III (LC 337)

**Problem**: Binary tree of houses. Can't rob two directly-linked houses. Maximize loot.

```python
def rob(root) -> int:
    """
    Returns (rob_this, skip_this) for each node.
    """
    def dfs(node):
        if not node:
            return (0, 0)

        left = dfs(node.left)
        right = dfs(node.right)

        # Rob this node: can't rob children
        rob_this = node.val + left[1] + right[1]
        # Skip this node: take best of each child
        skip_this = max(left) + max(right)

        return (rob_this, skip_this)

    return max(dfs(root))
```

```
Tree:
        3
       / \
      2    3
       \    \
        3    1

DFS (post-order):
  Node 3 (left leaf):  rob=3, skip=0 → (3, 0)
  Node 1 (right leaf): rob=1, skip=0 → (1, 0)
  Node 2:  rob = 2 + 0 + 0 = 2     (skip children)
           skip = max(3,0) + 0 = 3  (best of left child)
           → (2, 3)
  Node 3 (right): rob = 3 + 0 + 0 = 3
                  skip = 0 + max(1,0) = 1
                  → (3, 1)
  Root 3: rob = 3 + 3 + 1 = 7      (rob root, skip both children)
          skip = max(2,3) + max(3,1) = 3 + 3 = 6
          → (7, 6)

Answer: max(7, 6) = 7  (rob root=3, left grandchild=3, right child=3... wait)
  Actually: rob nodes 3(root) + 3(left grandchild) + 1(right grandchild)? No.
  rob root(3) + skip left child's result(3) + skip right child's result(1) = 7
  That means: rob root=3, rob left-grandchild=3, rob right-grandchild=1 → 7 ✓
```

---

### Solved Problem 2: Diameter of Binary Tree (LC 543)

```python
def diameter_of_binary_tree(root) -> int:
    """
    Diameter = longest path between any two nodes (in edges).
    At each node, diameter through it = left_depth + right_depth.
    """
    result = 0

    def depth(node):
        nonlocal result
        if not node:
            return 0
        left = depth(node.left)
        right = depth(node.right)
        result = max(result, left + right)
        return 1 + max(left, right)

    depth(root)
    return result
```

```
Tree:
        1
       / \
      2    3
     / \
    4    5

  depth(4) = 0+0 → diameter=0, return 1
  depth(5) = 0+0 → diameter=0, return 1
  depth(2): left=1, right=1 → diameter=max(0, 1+1)=2, return 2
  depth(3) = 0+0 → diameter=2, return 1
  depth(1): left=2, right=1 → diameter=max(2, 2+1)=3, return 3

Answer: 3 (path: 4 → 2 → 1 → 3  or  5 → 2 → 1 → 3)
```

---

### Solved Problem 3: Binary Tree Maximum Path Sum (LC 124)

```python
def max_path_sum(root) -> int:
    """Any path in the tree (not necessarily through root)."""
    result = float('-inf')

    def dfs(node):
        nonlocal result
        if not node:
            return 0
        left = max(dfs(node.left), 0)   # ignore negative paths
        right = max(dfs(node.right), 0)
        result = max(result, node.val + left + right)  # path through node
        return node.val + max(left, right)  # best single-side path

    dfs(root)
    return result
```

---

## 10. Bitmask DP

### Recognition Cues

```
- Small n (typically n ≤ 20)
- Need to track which elements have been "used" or "visited"
- Permutation/assignment problems
- Traveling Salesman Problem (TSP)
- State is a SUBSET of items, encoded as a bitmask
```

### Concept

```
For n items, a bitmask is an integer where bit i indicates item i is included.

n = 4 items: {A, B, C, D}

  mask = 0b1010 = 10  →  items B and D are in the set
  mask = 0b1111 = 15  →  all items in the set
  mask = 0b0000 =  0  →  empty set

Common operations:
  Check if i-th bit set:   mask & (1 << i)
  Set i-th bit:            mask | (1 << i)
  Clear i-th bit:          mask & ~(1 << i)
  Count set bits:          bin(mask).count('1')
  Iterate subsets:         submask = mask; while submask > 0: submask = (submask-1) & mask
```

### Template — Assignment Problem

```python
def min_cost_assignment(cost: list[list[int]]) -> int:
    """
    Assign n workers to n jobs, minimizing total cost.
    cost[i][j] = cost of assigning worker i to job j.
    State: dp[mask] = min cost when the set of assigned jobs = mask
           (we assign workers 0..popcount(mask)-1 in order)
    """
    n = len(cost)
    dp = [float('inf')] * (1 << n)
    dp[0] = 0

    for mask in range(1 << n):
        worker = bin(mask).count('1')  # next worker to assign
        if worker >= n:
            continue
        for job in range(n):
            if not (mask & (1 << job)):  # job not yet assigned
                new_mask = mask | (1 << job)
                dp[new_mask] = min(dp[new_mask],
                                   dp[mask] + cost[worker][job])

    return dp[(1 << n) - 1]
```

---

### Solved Problem: Traveling Salesman (TSP)

**Problem**: 4 cities, find min cost Hamiltonian cycle.

```python
def tsp(dist: list[list[int]]) -> int:
    """
    dp[mask][i] = min cost to visit all cities in mask, ending at city i.
    Start and end at city 0.
    """
    n = len(dist)
    INF = float('inf')
    dp = [[INF] * n for _ in range(1 << n)]
    dp[1][0] = 0  # start at city 0, only city 0 visited

    for mask in range(1, 1 << n):
        for u in range(n):
            if dp[mask][u] == INF:
                continue
            if not (mask & (1 << u)):
                continue
            for v in range(n):
                if mask & (1 << v):
                    continue  # already visited
                new_mask = mask | (1 << v)
                dp[new_mask][v] = min(dp[new_mask][v],
                                      dp[mask][u] + dist[u][v])

    full_mask = (1 << n) - 1
    return min(dp[full_mask][i] + dist[i][0] for i in range(n))
```

```
4 cities, distance matrix:
     0   1   2   3
0 [  0, 10, 15, 20 ]
1 [ 10,  0, 35, 25 ]
2 [ 15, 35,  0, 30 ]
3 [ 20, 25, 30,  0 ]

States: mask is 4-bit.
  mask=0001 (city 0): dp[0001][0] = 0
  mask=0011: dp[0011][1] = dp[0001][0] + dist[0][1] = 10
  mask=0101: dp[0101][2] = dp[0001][0] + dist[0][2] = 15
  mask=1001: dp[1001][3] = dp[0001][0] + dist[0][3] = 20
  ...continue until mask=1111...

  dp[1111][1] + dist[1][0] = min cost ending at 1, return to 0
  dp[1111][2] + dist[2][0] = ...
  dp[1111][3] + dist[3][0] = ...

  Answer: 80 (0→1→3→2→0: 10+25+30+15)

Time:  O(n² · 2^n)
Space: O(n · 2^n)
```

---

## Practice Problems

### 0/1 Knapsack

| #    | Problem                     | LC   | Difficulty |
|------|-----------------------------|------|------------|
| 1    | Partition Equal Subset Sum  | 416  | Medium     |
| 2    | Target Sum                  | 494  | Medium     |
| 3    | Last Stone Weight II        | 1049 | Medium     |

### Unbounded Knapsack

| #    | Problem                     | LC   | Difficulty |
|------|-----------------------------|------|------------|
| 4    | Coin Change                 | 322  | Medium     |
| 5    | Coin Change II              | 518  | Medium     |
| 6    | Perfect Squares             | 279  | Medium     |

### LCS

| #    | Problem                     | LC   | Difficulty |
|------|-----------------------------|------|------------|
| 7    | Longest Common Subsequence  | 1143 | Medium     |
| 8    | Edit Distance               | 72   | Medium     |
| 9    | Shortest Common Superseq.   | 1092 | Hard       |

### LIS

| #    | Problem                     | LC   | Difficulty |
|------|-----------------------------|------|------------|
| 10   | Longest Increasing Subseq.  | 300  | Medium     |
| 11   | Russian Doll Envelopes      | 354  | Hard       |
| 12   | Longest String Chain        | 1048 | Medium     |

### Grid DP

| #    | Problem                     | LC   | Difficulty |
|------|-----------------------------|------|------------|
| 13   | Unique Paths                | 62   | Medium     |
| 14   | Minimum Path Sum            | 64   | Medium     |
| 15   | Dungeon Game                | 174  | Hard       |

### String DP

| #    | Problem                     | LC   | Difficulty |
|------|-----------------------------|------|------------|
| 16   | Word Break                  | 139  | Medium     |
| 17   | Palindrome Partitioning II  | 132  | Hard       |
| 18   | Regular Expression Matching | 10   | Hard       |

### Interval DP

| #    | Problem                     | LC   | Difficulty |
|------|-----------------------------|------|------------|
| 19   | Burst Balloons              | 312  | Hard       |
| 20   | Min Cost to Merge Stones    | 1000 | Hard       |

### State Machine / Stock

| #    | Problem                     | LC   | Difficulty |
|------|-----------------------------|------|------------|
| 21   | Best Time Buy/Sell Stock    | 121  | Easy       |
| 22   | BTBSS II                    | 122  | Medium     |
| 23   | BTBSS III                   | 123  | Hard       |
| 24   | BTBSS IV                    | 188  | Hard       |
| 25   | BTBSS with Cooldown         | 309  | Medium     |
| 26   | BTBSS with Fee              | 714  | Medium     |

### Tree DP

| #    | Problem                     | LC   | Difficulty |
|------|-----------------------------|------|------------|
| 27   | House Robber III            | 337  | Medium     |
| 28   | Binary Tree Max Path Sum    | 124  | Hard       |
| 29   | Diameter of Binary Tree     | 543  | Easy       |

### Bitmask DP

| #    | Problem                     | LC   | Difficulty |
|------|-----------------------------|------|------------|
| 30   | Shortest Path Visiting All  | 847  | Hard       |

---

## Quick Reference — Pattern Selection

```
┌─────────────────────────────────────────────────────────────────────┐
│                    WHICH DP PATTERN DO I USE?                        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Items + capacity/target?                                           │
│    ├── Each item used once?        → 0/1 Knapsack                  │
│    └── Items reusable?             → Unbounded Knapsack             │
│                                                                     │
│  Two strings/sequences?                                             │
│    ├── Common structure?           → LCS                            │
│    └── Transform one to other?     → Edit Distance (LCS variant)    │
│                                                                     │
│  Single sequence, ordering?        → LIS                            │
│                                                                     │
│  2D grid traversal?                → Grid DP                        │
│                                                                     │
│  String partitioning/matching?     → String DP                      │
│                                                                     │
│  Merging/splitting a range?        → Interval DP                    │
│                                                                     │
│  Distinct states + transitions?    → State Machine DP               │
│                                                                     │
│  Tree structure?                   → Tree DP (DFS)                  │
│                                                                     │
│  Small n, track used elements?     → Bitmask DP                     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```
