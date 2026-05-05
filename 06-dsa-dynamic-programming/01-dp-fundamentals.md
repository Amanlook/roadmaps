# Dynamic Programming — Fundamentals

## What is Dynamic Programming?

Dynamic Programming (DP) is an **optimization technique** that solves complex problems by
breaking them into simpler, overlapping subproblems and storing results to avoid redundant
computation.

DP is NOT a data structure. It is a **strategy** that applies when a problem has two properties:

```
┌─────────────────────────────────────────────────────────┐
│           TWO PILLARS OF DYNAMIC PROGRAMMING            │
├────────────────────────┬────────────────────────────────┤
│  Overlapping           │  Optimal Substructure          │
│  Subproblems           │                                │
│                        │                                │
│  The same subproblem   │  An optimal solution to the    │
│  is solved multiple    │  problem can be constructed    │
│  times during          │  from optimal solutions of     │
│  recursion.            │  its subproblems.              │
│                        │                                │
│  Example: fib(3) is    │  Example: shortest path A→C    │
│  computed twice when   │  through B = shortest(A→B)     │
│  computing fib(5).     │  + shortest(B→C).              │
└────────────────────────┴────────────────────────────────┘
```

### Overlapping Subproblems — Visualized

When computing `fib(5)`, the naive recursion tree looks like this:

```
                         fib(5)
                        /      \
                   fib(4)       fib(3)      ← fib(3) computed TWICE
                  /      \      /    \
             fib(3)   fib(2) fib(2) fib(1)  ← fib(2) computed THREE times
            /    \     /  \   /  \
        fib(2) fib(1) f(1) f(0) f(1) f(0)
        /   \
     fib(1) fib(0)

Total calls: 15  (exponential blowup)

With memoization (store results after first computation):

                         fib(5)
                        /      \
                   fib(4)       fib(3) ← CACHED, return immediately
                  /      \
             fib(3)    fib(2) ← CACHED
            /    \
        fib(2)  fib(1)
        /   \
     fib(1) fib(0)

Total calls: 9  (linear)
```

### Optimal Substructure — Explained

A problem has optimal substructure if the optimal solution **contains** optimal solutions
to its subproblems.

```
Example: Shortest path from A to D through intermediate nodes

  A ---3--- B ---2--- C ---4--- D

  shortest(A, D) = shortest(A, B) + shortest(B, C) + shortest(C, D)
                 = 3 + 2 + 4 = 9

  You can build the global optimum from local optima.

Counter-example (NO optimal substructure):
  Longest simple path — you can't combine longest sub-paths because
  they might reuse vertices, violating the "simple" constraint.
```

---

## Top-Down (Memoization) vs Bottom-Up (Tabulation)

These are the two implementation strategies for DP. They produce the same results but
differ in direction and mechanics.

```
┌──────────────────────────────┬──────────────────────────────┐
│     TOP-DOWN (Memoization)   │    BOTTOM-UP (Tabulation)    │
├──────────────────────────────┼──────────────────────────────┤
│ Start from the big problem   │ Start from smallest          │
│ and recurse down             │ subproblems and build up     │
│                              │                              │
│ Uses recursion + cache       │ Uses iteration + table       │
│                              │                              │
│ Only solves subproblems      │ Solves ALL subproblems       │
│ that are actually needed     │ (some may be unnecessary)    │
│                              │                              │
│ Easier to write (just add   │ Usually faster (no recursion  │
│ memoization to recursion)    │ overhead, better cache       │
│                              │ locality)                    │
│                              │                              │
│ Risk of stack overflow for   │ No stack overflow risk        │
│ deep recursion               │                              │
│                              │                              │
│ Direction: n → 0             │ Direction: 0 → n             │
└──────────────────────────────┴──────────────────────────────┘

DIRECTION OF COMPUTATION:

  Top-Down:   fib(5) → fib(4) → fib(3) → fib(2) → fib(1) → fib(0)
              ════════════════════════════════════════════════════►
              Start here                              Base cases

  Bottom-Up:  fib(0) → fib(1) → fib(2) → fib(3) → fib(4) → fib(5)
              ════════════════════════════════════════════════════►
              Base cases                              Answer here
```

---

## How to Identify DP Problems

Use this checklist:

```
┌─────────────────────────────────────────────────────────────┐
│              DP IDENTIFICATION CHECKLIST                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. □ Problem asks for OPTIMUM (min/max/longest/shortest)   │
│       or COUNT of ways                                      │
│                                                             │
│  2. □ Problem has CHOICES at each step                      │
│       (include/exclude, go left/right, use/skip)            │
│                                                             │
│  3. □ Future decisions depend on EARLIER decisions          │
│       (not just the current state)                          │
│                                                             │
│  4. □ Brute force would involve exploring ALL combinations  │
│       → exponential time                                    │
│                                                             │
│  5. □ Subproblems OVERLAP (same state is reached multiple   │
│       times via different paths)                            │
│                                                             │
│  COMMON KEYWORDS:                                           │
│  "minimum cost"  "maximum profit"  "number of ways"         │
│  "is it possible"  "longest/shortest"  "count all"          │
│  "can you reach"   "partition into"                         │
│                                                             │
│  NOT DP if:                                                 │
│  - Greedy works (no need to explore all choices)            │
│  - No overlapping subproblems (use divide & conquer)        │
│  - Need to find the actual set/path (DP finds value,        │
│    but you can reconstruct the path with backtracking)      │
└─────────────────────────────────────────────────────────────┘
```

---

## The DP Framework — 4 Steps

Every DP problem follows this framework:

```
Step 1: DEFINE THE STATE
   What does dp[i] (or dp[i][j]) represent?
   The state must capture all information needed to make future decisions.

Step 2: FIND THE RECURRENCE (Transition)
   How does dp[i] relate to smaller subproblems?
   dp[i] = f(dp[i-1], dp[i-2], ...)

Step 3: IDENTIFY BASE CASES
   What are the trivially solvable smallest subproblems?
   dp[0] = ?, dp[1] = ?

Step 4: DETERMINE COMPUTATION ORDER & OPTIMIZE SPACE
   Bottom-up: which direction to fill the table?
   Can we reduce from O(n²) space to O(n) or O(1)?
```

### Applying the Framework — Fibonacci

```
Step 1: State
   dp[i] = the i-th Fibonacci number

Step 2: Recurrence
   dp[i] = dp[i-1] + dp[i-2]

Step 3: Base cases
   dp[0] = 0, dp[1] = 1

Step 4: Order & Space
   Fill left to right. Only need last 2 values → O(1) space.
```

---

## Fibonacci — Full Evolution

### Version 1: Brute Force Recursion — O(2^n) time, O(n) space

```python
def fib_brute(n: int) -> int:
    """
    Exponential time — recomputes the same subproblems.
    Time:  O(2^n)  — each call branches into 2
    Space: O(n)    — max recursion depth
    """
    if n <= 1:
        return n
    return fib_brute(n - 1) + fib_brute(n - 2)
```

Call tree for `fib_brute(5)`:

```
                          fib(5)                    Level 0: 1 call
                         /      \
                    fib(4)      fib(3)              Level 1: 2 calls
                   /    \       /    \
              fib(3)  fib(2) fib(2) fib(1)          Level 2: 4 calls
             /    \   /   \  /   \
         fib(2) fib(1) f(1) f(0) f(1) f(0)         Level 3: 6 calls
         /   \
      fib(1) fib(0)                                 Level 4: 2 calls
                                                    ─────────────
                                                    Total: 15 calls

  Unique subproblems: 6  (fib(0) through fib(5))
  Total calls:       15  ← WASTED WORK
```

### Version 2: Top-Down Memoization — O(n) time, O(n) space

```python
def fib_memo(n: int, memo: dict = None) -> int:
    """
    Store results in a dictionary. Each subproblem solved ONCE.
    Time:  O(n)
    Space: O(n) — memo dict + recursion stack
    """
    if memo is None:
        memo = {}
    if n <= 1:
        return n
    if n in memo:
        return memo[n]
    memo[n] = fib_memo(n - 1, memo) + fib_memo(n - 2, memo)
    return memo[n]


# Alternative using functools (Pythonic)
from functools import lru_cache

@lru_cache(maxsize=None)
def fib_memo_v2(n: int) -> int:
    if n <= 1:
        return n
    return fib_memo_v2(n - 1) + fib_memo_v2(n - 2)
```

Execution trace with memoization:

```
fib_memo(5)
  → fib_memo(4)
      → fib_memo(3)
          → fib_memo(2)
              → fib_memo(1) = 1
              → fib_memo(0) = 0
              memo[2] = 1
          → fib_memo(1) = 1        ← base case, no lookup needed
          memo[3] = 2
      → fib_memo(2) = 1            ← CACHE HIT ✓
      memo[4] = 3
  → fib_memo(3) = 2                ← CACHE HIT ✓
  memo[5] = 5

  Total function calls: 9 (vs 15 without memoization)
  Cache hits: 2
```

### Version 3: Bottom-Up Tabulation — O(n) time, O(n) space

```python
def fib_tab(n: int) -> int:
    """
    Build table iteratively from base cases.
    Time:  O(n)
    Space: O(n)
    """
    if n <= 1:
        return n
    dp = [0] * (n + 1)
    dp[0] = 0
    dp[1] = 1
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]
    return dp[n]
```

Table trace for `fib_tab(7)`:

```
Index:  0   1   2   3   4   5   6   7
      ┌───┬───┬───┬───┬───┬───┬───┬───┐
dp:   │ 0 │ 1 │ 1 │ 2 │ 3 │ 5 │ 8 │ 13│
      └───┴───┴───┴───┴───┴───┴───┴───┘
        ▲   ▲   ▲
       base  │  dp[2] = dp[1] + dp[0] = 1 + 0 = 1
       cases │
              dp[3] = dp[2] + dp[1] = 1 + 1 = 2
              dp[4] = dp[3] + dp[2] = 2 + 1 = 3
              ...
              dp[7] = dp[6] + dp[5] = 8 + 5 = 13
```

### Version 4: Space-Optimized — O(n) time, O(1) space

```python
def fib_optimized(n: int) -> int:
    """
    Only keep the last two values. No table needed.
    Time:  O(n)
    Space: O(1)
    """
    if n <= 1:
        return n
    prev2, prev1 = 0, 1
    for _ in range(2, n + 1):
        curr = prev1 + prev2
        prev2 = prev1
        prev1 = curr
    return prev1
```

Why this works — we only ever look back 2 positions:

```
 dp[i] = dp[i-1] + dp[i-2]
           ▲         ▲
          prev1     prev2      ← only these two matter

 Iteration trace for fib_optimized(7):

 Step  prev2  prev1  curr
 ────  ─────  ─────  ────
 init    0      1     -
 i=2     1      1     1    (0+1)
 i=3     1      2     2    (1+1)
 i=4     2      3     3    (2+1)
 i=5     3      5     5    (3+2)
 i=6     5      8     8    (5+3)
 i=7     8     13    13    (8+5)  ← answer
```

---

## Complexity Comparison

```
┌────────────────────────┬──────────┬──────────┐
│ Approach               │  Time    │  Space   │
├────────────────────────┼──────────┼──────────┤
│ Brute Force Recursion  │ O(2^n)   │ O(n)     │
│ Top-Down Memoization   │ O(n)     │ O(n)     │
│ Bottom-Up Tabulation   │ O(n)     │ O(n)     │
│ Space-Optimized        │ O(n)     │ O(1)     │
└────────────────────────┴──────────┴──────────┘
```

---

## When to Use Top-Down vs Bottom-Up

```
Use TOP-DOWN when:
  - The recursion is natural and easy to write
  - Not all subproblems need to be solved
  - The state space is sparse
  - You want to convert an existing recursive solution quickly

Use BOTTOM-UP when:
  - You need maximum performance (no recursion overhead)
  - Deep recursion could cause stack overflow
  - You want to apply space optimization (rolling array)
  - The problem has a clear iteration order
```

---

## Common Mistakes

```
1. WRONG STATE DEFINITION
   If your DP doesn't capture enough info, you'll get wrong answers.
   E.g., for coin change you need dp[amount], not just dp[num_coins].

2. WRONG BASE CASES
   Off-by-one errors are the #1 source of DP bugs.
   Always verify: does dp[0] make sense? What about dp[1]?

3. WRONG ITERATION ORDER
   Bottom-up must process dependencies BEFORE they're needed.
   If dp[i] depends on dp[i-1], iterate i from small to large.
   If dp[i] depends on dp[i+1], iterate i from large to small.

4. FORGETTING TO HANDLE EDGE CASES
   Empty string, zero amount, single element, etc.

5. NOT RECOGNIZING SPACE OPTIMIZATION
   If dp[i] only depends on dp[i-1] (and maybe dp[i-2]),
   you don't need the full table.
```

---

## Interview Insights (From Real Interviews)

- Start with brute force recursive → memoize → convert to bottom-up → optimize space
- Draw the DP table for small examples before coding
- State definition is the hardest part — ask "what info do I need to make each decision?"
- Common mistake: memoizing before understanding the recurrence
- Common mistake: wrong base case initialization
- Time to state upfront: "This is a DP problem because it has optimal substructure and overlapping subproblems"
