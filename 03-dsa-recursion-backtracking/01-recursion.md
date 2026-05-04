# Recursion

## Core Idea

A function that calls itself to solve smaller subproblems until it reaches a **base case**.

Every recursive function has exactly two parts:
1. **Base case** — stops the recursion
2. **Recursive case** — breaks the problem into a smaller version of itself

```
f(n) ──► solves a tiny piece ──► f(n-1) ──► ... ──► f(0) base case ──► returns
```

---

## Call Stack Visualization

When `factorial(4)` is called:

```
  CALL STACK (grows downward)              RETURN PHASE (unwinds upward)

  ┌──────────────────────┐
  │ factorial(4)         │  ←── first call      factorial(4) = 4 * 6  = 24  ▲
  │  return 4 * fact(3)  │                                                   │
  ├──────────────────────┤                                                   │
  │ factorial(3)         │                      factorial(3) = 3 * 2  = 6   ▲
  │  return 3 * fact(2)  │                                                   │
  ├──────────────────────┤                                                   │
  │ factorial(2)         │                      factorial(2) = 2 * 1  = 2   ▲
  │  return 2 * fact(1)  │                                                   │
  ├──────────────────────┤                                                   │
  │ factorial(1)         │  ←── base case       factorial(1) = 1        ────┘
  │  return 1            │
  └──────────────────────┘
```

```python
def factorial(n: int) -> int:
    if n <= 1:        # base case
        return 1
    return n * factorial(n - 1)   # recursive case
```

---

## Types of Recursion

### 1. Linear Recursion
One recursive call per invocation.

```
f(n) → f(n-1) → f(n-2) → ... → f(0)
```

Example: factorial, linked-list traversal.

### 2. Binary / Tree Recursion
Two recursive calls per invocation — forms a tree.

```
           f(4)
          /    \
       f(3)    f(2)
      /   \    /  \
    f(2) f(1) f(1) f(0)
    / \
  f(1) f(0)
```

Example: Fibonacci (naive), merge sort.

### 3. Multiple Recursion
More than two recursive calls (e.g., generating permutations, solving puzzles).

### 4. Tail Recursion
The recursive call is the **last** operation — no pending work after it returns. Some languages optimize this into a loop (Python does **not**).

```python
# NOT tail recursive — multiplication pending after return
def factorial(n):
    if n <= 1: return 1
    return n * factorial(n - 1)

# Tail recursive version — accumulator carries the result
def factorial_tail(n, acc=1):
    if n <= 1: return acc
    return factorial_tail(n - 1, acc * n)
```

---

## Recursion vs Iteration

| Aspect | Recursion | Iteration |
|---|---|---|
| Readability | Often cleaner for tree/graph problems | Simpler for linear tasks |
| Space | O(n) stack frames (unless tail-optimized) | O(1) extra space |
| Risk | Stack overflow on deep input | None |
| Speed | Function-call overhead | Generally faster |
| When to use | Trees, graphs, divide-and-conquer, backtracking | Simple loops, performance-critical paths |

**Rule of thumb:** If the problem has a recursive structure (trees, nested data, subsets), recursion is natural. Otherwise prefer iteration.

---

## Solved Examples

### Example 1: Fibonacci Number (LC 509)

```
F(0) = 0,  F(1) = 1
F(n) = F(n-1) + F(n-2)

Call tree for F(5):
                    F(5)
                   /    \
                F(4)     F(3)
               /   \     /  \
            F(3)  F(2) F(2) F(1)
            / \   / \   / \
         F(2) F(1) F(1) F(0) F(1) F(0)
         / \
       F(1) F(0)
```

```python
# Naive — O(2^n) time, O(n) space (call stack)
def fib(n: int) -> int:
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)

# Memoized — O(n) time, O(n) space
def fib_memo(n: int, memo: dict = {}) -> int:
    if n <= 1:
        return n
    if n in memo:
        return memo[n]
    memo[n] = fib_memo(n - 1, memo) + fib_memo(n - 2, memo)
    return memo[n]

# Iterative — O(n) time, O(1) space (best)
def fib_iter(n: int) -> int:
    if n <= 1:
        return n
    a, b = 0, 1
    for _ in range(2, n + 1):
        a, b = b, a + b
    return b
```

---

### Example 2: Power(x, n) — LC 50

Compute x^n efficiently using **binary exponentiation**.

```
x^10 = x^5 * x^5
x^5  = x * x^2 * x^2
x^2  = x * x

Only O(log n) multiplications instead of O(n).
```

```python
def my_pow(x: float, n: int) -> float:
    """
    O(log n) time, O(log n) space (call stack)
    """
    if n == 0:
        return 1.0
    if n < 0:
        return my_pow(1 / x, -n)

    # If n is even: x^n = (x^(n/2))^2
    # If n is odd:  x^n = x * (x^(n/2))^2
    half = my_pow(x, n // 2)
    if n % 2 == 0:
        return half * half
    else:
        return x * half * half
```

**Trace for x=2, n=10:**
```
pow(2,10) → half=pow(2,5)=32 → 32*32 = 1024
  pow(2,5) → half=pow(2,2)=4  → 2*4*4 = 32
    pow(2,2) → half=pow(2,1)=2  → 2*2 = 4
      pow(2,1) → half=pow(2,0)=1 → 2*1*1 = 2
        pow(2,0) → 1  (base case)
```

---

### Example 3: Generate Parentheses (LC 22)

Generate all valid combinations of `n` pairs of parentheses.

```
n=2 → ["(())", "()()" ]

Decision tree (n=2):
                      ""
                      |
                     "("         ← can open (open < n)
                    /    \
                 "(("    "()"    ← open or close
                  |       |
                "(()"    "()"   
                  |       |
                "(())"  "()()"  ← both valid, len == 2*n
```

```python
def generate_parenthesis(n: int) -> list[str]:
    """
    O(4^n / sqrt(n)) time (Catalan number), O(n) space (call stack)
    """
    result = []

    def backtrack(current: str, open_count: int, close_count: int):
        # Base case: used all parentheses
        if len(current) == 2 * n:
            result.append(current)
            return

        # Choice 1: add open paren if we haven't used all
        if open_count < n:
            backtrack(current + "(", open_count + 1, close_count)

        # Choice 2: add close paren if it won't make invalid
        if close_count < open_count:
            backtrack(current + ")", open_count, close_count + 1)

    backtrack("", 0, 0)
    return result
```

---

### Example 4: Flatten Nested List (LC 341 variant)

Given a nested list like `[1, [2, [3, 4], 5], 6]`, return `[1, 2, 3, 4, 5, 6]`.

```
Input:  [1, [2, [3, 4], 5], 6]

Recursion trace:
  flatten([1, [2, [3,4], 5], 6])
    1 → integer, add to result
    [2, [3,4], 5] → list, recurse
      2 → add
      [3,4] → list, recurse
        3 → add
        4 → add
      5 → add
    6 → add

Output: [1, 2, 3, 4, 5, 6]
```

```python
def flatten(nested: list) -> list[int]:
    """
    O(n) time where n = total elements, O(d) space where d = max depth
    """
    result = []
    for item in nested:
        if isinstance(item, list):
            result.extend(flatten(item))  # recurse into sublist
        else:
            result.append(item)
    return result
```

---

### Example 5: String Permutations (LC 46 — string version)

Generate all permutations of a string.

```
"abc" → ["abc","acb","bac","bca","cab","cba"]

                    ""
               /    |    \
             "a"   "b"   "c"         ← pick first char
            / \    / \    / \
          "ab" "ac" "ba" "bc" "ca" "cb"  ← pick second
           |    |    |    |    |    |
         "abc""acb""bac""bca""cab""cba"  ← pick third (base)
```

```python
def permutations(s: str) -> list[str]:
    """
    O(n! * n) time, O(n) space (call stack)
    """
    if len(s) <= 1:
        return [s]

    result = []
    for i, char in enumerate(s):
        # Fix char at front, permute the rest
        remaining = s[:i] + s[i+1:]
        for perm in permutations(remaining):
            result.append(char + perm)
    return result
```

---

## Common Mistakes

### 1. Missing or Wrong Base Case
```python
# BUG: infinite recursion for n=0
def bad_factorial(n):
    return n * bad_factorial(n - 1)  # never stops

# FIX: add base case
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)
```

### 2. Stack Overflow on Large Input
Python's default recursion limit is ~1000. For deep recursion:
```python
import sys
sys.setrecursionlimit(10**6)  # increase limit (use cautiously)
```
Better solution: convert to iteration with an explicit stack.

### 3. Redundant Computation (Overlapping Subproblems)
Naive Fibonacci computes `F(3)` multiple times in `F(5)`. Fix with **memoization**:
```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n):
    if n <= 1: return n
    return fib(n - 1) + fib(n - 2)
```

### 4. Modifying Mutable Default Arguments
```python
# BUG: result persists between calls
def collect(n, result=[]):
    if n <= 0: return result
    result.append(n)
    return collect(n - 1, result)

# FIX: use None as default
def collect(n, result=None):
    if result is None:
        result = []
    if n <= 0: return result
    result.append(n)
    return collect(n - 1, result)
```

### 5. Not Returning the Recursive Call
```python
# BUG: returns None
def search(lst, target, i=0):
    if i >= len(lst): return -1
    if lst[i] == target: return i
    search(lst, target, i + 1)   # forgot 'return'!

# FIX
def search(lst, target, i=0):
    if i >= len(lst): return -1
    if lst[i] == target: return i
    return search(lst, target, i + 1)
```

---

## Edge Cases to Consider

- **n = 0 or empty input** — does your base case handle it?
- **Negative numbers** — e.g., Power(x, -n)
- **Very large n** — stack overflow risk; consider iteration or memoization
- **Single element** — should often just return itself
- **Duplicate elements** — affects permutations/combinations counts

---

## Complexity Quick Reference

| Problem | Time | Space | Notes |
|---|---|---|---|
| Factorial | O(n) | O(n) | Linear recursion |
| Fibonacci (naive) | O(2^n) | O(n) | Binary recursion, exponential |
| Fibonacci (memo) | O(n) | O(n) | Each subproblem solved once |
| Power(x,n) | O(log n) | O(log n) | Binary exponentiation |
| Permutations | O(n! * n) | O(n) | n! results, each length n |
| Generate Parens | O(4^n/√n) | O(n) | Catalan number |

---

## Real-World Uses

- **File system traversal** — recursively walk directories
- **JSON/XML parsing** — nested data structures are inherently recursive
- **Compilers** — recursive descent parsers
- **Fractals and graphics** — Sierpinski triangle, Koch snowflake
- **Divide and conquer algorithms** — merge sort, quicksort
- **Mathematical proofs** — structural induction mirrors recursion

---

## Practice Problems

| # | Problem | Difficulty | Key Concept |
|---|---|---|---|
| 1 | Reverse a string recursively | Easy | Linear recursion |
| 2 | Sum of digits (LC 258) | Easy | Reduce input each step |
| 3 | Climbing Stairs (LC 70) | Easy | Binary recursion → memoization |
| 4 | Power of Two (LC 231) | Easy | Divide by 2 each step |
| 5 | Merge Two Sorted Lists (LC 21) | Easy | Linked-list recursion |
| 6 | Letter Combinations of Phone (LC 17) | Medium | Multiple recursion, backtracking intro |
| 7 | Decode Ways (LC 91) | Medium | Recursion with memoization |
| 8 | Regular Expression Matching (LC 10) | Hard | Complex recursive structure |
