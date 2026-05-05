# Backtracking

## Core Idea

Backtracking = recursion + **undo**. Build a solution incrementally, and when you hit a dead end, **undo the last choice** and try the next option.

Three components of every backtracking problem:

```
1. CHOICE      — What decisions can I make at this step?
2. CONSTRAINT  — What rules eliminate invalid choices?
3. GOAL        — When is the solution complete?
```

---

## Decision Tree Visualization

For generating subsets of `[1, 2, 3]`:

```
                            []
                    /                 \
               [1]                     []           ← include 1 or not?
             /      \               /      \
          [1,2]     [1]          [2]       []       ← include 2 or not?
          /   \     / \          / \       / \
     [1,2,3] [1,2] [1,3] [1] [2,3] [2] [3] []     ← include 3 or not?

     Each leaf is a valid subset → 2^n = 8 subsets
```

---

## Universal Backtracking Template

```python
def backtrack(candidate, state, result):
    """
    candidate: current partial solution
    state: tracks what's available / what constraints exist
    result: collects all valid solutions
    """
    # GOAL: is the candidate a complete solution?
    if is_solution(candidate):
        result.append(candidate.copy())  # IMPORTANT: copy!
        return

    for choice in get_choices(state):
        # CONSTRAINT: skip invalid choices
        if not is_valid(choice, candidate, state):
            continue

        # MAKE the choice
        candidate.append(choice)
        update_state(state, choice)

        # RECURSE
        backtrack(candidate, state, result)

        # UNDO the choice (backtrack)
        candidate.pop()
        undo_state(state, choice)
```

---

## Solved Examples

### Example 1: Subsets (LC 78)

Given `nums = [1, 2, 3]`, return all subsets.

```
Decision at each index: include nums[i] or skip it.

Path trace:
  start=0, current=[]
    include 1 → [1]
      include 2 → [1,2]
        include 3 → [1,2,3] ✓ add
        skip 3    → [1,2]   ✓ add
      skip 2 → [1]
        include 3 → [1,3]   ✓ add
        skip 3    → [1]     ✓ add
    skip 1 → []
      ... (same pattern)

Result: [[], [1], [2], [3], [1,2], [1,3], [2,3], [1,2,3]]
```

```python
def subsets(nums: list[int]) -> list[list[int]]:
    """
    O(n * 2^n) time — 2^n subsets, each up to length n to copy
    O(n) space — recursion depth
    """
    result = []

    def backtrack(start: int, current: list[int]):
        result.append(current[:])  # add every node (not just leaves)

        for i in range(start, len(nums)):
            current.append(nums[i])       # choose
            backtrack(i + 1, current)      # explore
            current.pop()                  # un-choose

    backtrack(0, [])
    return result
```

---

### Example 2: Permutations (LC 46)

Given `nums = [1, 2, 3]`, return all permutations.

```
Decision tree:
                       []
                /       |       \
             [1]       [2]      [3]        ← pick any unused
            /   \     /   \    /   \
         [1,2] [1,3] [2,1] [2,3] [3,1] [3,2]
          |     |     |     |     |     |
       [1,2,3] [1,3,2] [2,1,3] [2,3,1] [3,1,2] [3,2,1]

  6 leaves = 3! = 6 permutations
```

```python
def permute(nums: list[int]) -> list[list[int]]:
    """
    O(n! * n) time, O(n) space
    """
    result = []

    def backtrack(current: list[int], used: set):
        if len(current) == len(nums):
            result.append(current[:])
            return

        for num in nums:
            if num in used:
                continue            # constraint: no repeats
            current.append(num)     # choose
            used.add(num)
            backtrack(current, used)  # explore
            current.pop()           # un-choose
            used.discard(num)

    backtrack([], set())
    return result
```

---

### Example 3: N-Queens (LC 51)

Place `n` queens on an `n x n` board so no two attack each other.

```
4-Queens: One solution

    col  0   1   2   3
row 0   .   Q   .   .       Queen at (0,1)
row 1   .   .   .   Q       Queen at (1,3)
row 2   Q   .   .   .       Queen at (2,0)
row 3   .   .   Q   .       Queen at (3,2)

Backtracking tree (row by row, pruning invalid placements):

Row 0:  try col 0        try col 1 ✓      try col 2 ...
             |                |
Row 1:  col 0 ✗ (diag)   col 0 ✗(diag)
        col 1 ✗ (col)    col 1 ✗(col)
        col 2 ✓           col 2 ✗(diag)
           |              col 3 ✓
Row 2:  col 0 ✗(diag)       |
        col 1 ✗(col)     Row 2: col 0 ✓
        col 2 ✗(col)            |
        col 3 ✗(diag)    Row 3: col 2 ✓  → SOLUTION FOUND
        ↑ dead end, BACKTRACK
```

```python
def solve_n_queens(n: int) -> list[list[str]]:
    """
    O(n!) time (pruning reduces from n^n), O(n) space
    """
    result = []
    # Track which columns and diagonals are under attack
    cols = set()
    diag1 = set()   # row - col  (main diagonals)
    diag2 = set()   # row + col  (anti-diagonals)

    board = [["." for _ in range(n)] for _ in range(n)]

    def backtrack(row: int):
        if row == n:
            # All queens placed — record solution
            result.append(["".join(r) for r in board])
            return

        for col in range(n):
            # Constraint: column or diagonal already occupied?
            if col in cols or (row - col) in diag1 or (row + col) in diag2:
                continue

            # Place queen
            board[row][col] = "Q"
            cols.add(col)
            diag1.add(row - col)
            diag2.add(row + col)

            backtrack(row + 1)

            # Remove queen (backtrack)
            board[row][col] = "."
            cols.discard(col)
            diag1.discard(row - col)
            diag2.discard(row + col)

    backtrack(0)
    return result
```

---

### Example 4: Combination Sum (LC 39)

Given `candidates = [2, 3, 6, 7]` and `target = 7`, find all unique combinations that sum to target. Numbers can be reused.

```
Target = 7, candidates = [2, 3, 6, 7]

                              [] t=7
                    /        |       \        \
                 [2] t=5   [3] t=4  [6] t=1  [7] t=0 ✓
                / | \       / \       ✗
           [2,2] [2,3] [2,6] [3,3] [3,6]
           t=3   t=2    ✗    t=1    ✗
           / \     |
      [2,2,2] [2,2,3] [2,3,?]
       t=1     t=0 ✓     ...
        ✗

Solutions: [2,2,3] and [7]
```

```python
def combination_sum(candidates: list[int], target: int) -> list[list[int]]:
    """
    O(n^(t/m)) time where t=target, m=min candidate
    O(t/m) space (max recursion depth)
    """
    result = []
    candidates.sort()  # sort to enable early termination

    def backtrack(start: int, current: list[int], remaining: int):
        if remaining == 0:
            result.append(current[:])
            return

        for i in range(start, len(candidates)):
            c = candidates[i]
            if c > remaining:
                break  # pruning: sorted, so all future candidates too large

            current.append(c)
            backtrack(i, current, remaining - c)  # i, not i+1: reuse allowed
            current.pop()

    backtrack(0, [], target)
    return result
```

---

### Example 5: Sudoku Solver (LC 37)

Fill a 9x9 grid so each row, column, and 3x3 box contains digits 1-9.

```
Input:                          Output:
5 3 . | . 7 . | . . .          5 3 4 | 6 7 8 | 9 1 2
6 . . | 1 9 5 | . . .          6 7 2 | 1 9 5 | 3 4 8
. 9 8 | . . . | . 6 .          1 9 8 | 3 4 2 | 5 6 7
------+-------+------          ------+-------+------
8 . . | . 6 . | . . 3          8 5 9 | 7 6 1 | 4 2 3
4 . . | 8 . 3 | . . 1          4 2 6 | 8 5 3 | 7 9 1
7 . . | . 2 . | . . 6          7 1 3 | 9 2 4 | 8 5 6
------+-------+------          ------+-------+------
. 6 . | . . . | 2 8 .          9 6 1 | 5 3 7 | 2 8 4
. . . | 4 1 9 | . . 5          2 8 7 | 4 1 9 | 6 3 5
. . . | . 8 . | . 7 9          3 4 5 | 2 8 6 | 1 7 9
```

```python
def solve_sudoku(board: list[list[str]]) -> None:
    """
    Modifies board in-place.
    O(9^(empty_cells)) worst case, heavily pruned in practice.
    """
    rows = [set() for _ in range(9)]
    cols = [set() for _ in range(9)]
    boxes = [set() for _ in range(9)]

    # Initialize constraint sets from existing numbers
    for r in range(9):
        for c in range(9):
            if board[r][c] != ".":
                num = board[r][c]
                rows[r].add(num)
                cols[c].add(num)
                boxes[(r // 3) * 3 + c // 3].add(num)

    def backtrack(pos: int) -> bool:
        # Find next empty cell
        while pos < 81:
            r, c = divmod(pos, 9)
            if board[r][c] == ".":
                break
            pos += 1
        else:
            return True  # no empty cells left — solved!

        r, c = divmod(pos, 9)
        box_id = (r // 3) * 3 + c // 3

        for num in "123456789":
            if num in rows[r] or num in cols[c] or num in boxes[box_id]:
                continue  # constraint: already used

            # Place number
            board[r][c] = num
            rows[r].add(num)
            cols[c].add(num)
            boxes[box_id].add(num)

            if backtrack(pos + 1):
                return True

            # Undo
            board[r][c] = "."
            rows[r].discard(num)
            cols[c].discard(num)
            boxes[box_id].discard(num)

        return False  # no valid number — trigger backtrack

    backtrack(0)
```

---

## Pattern Recognition: When to Use Backtracking

| Signal | Example |
|---|---|
| "Find **all** combinations / permutations / subsets" | Subsets, Permutations |
| "Find **any** valid configuration" | Sudoku, N-Queens |
| "Partition into groups satisfying constraints" | Palindrome Partitioning |
| "Place items under constraints" | N-Queens, Word Search |
| Problem has **exponential** solution space but can be **pruned** | Most constraint satisfaction problems |
| Decision at each step with ability to **undo** | Any explore/un-choose pattern |

**Backtracking vs DP:**
- Backtracking explores the entire decision tree — use when you need **all solutions** or the problem has **no overlapping subproblems**.
- DP reuses subproblem results — use when subproblems **overlap** and you only need **one optimal answer**.

---

## Complexity Reference

| Problem | Time | Space |
|---|---|---|
| Subsets | O(n · 2^n) | O(n) |
| Permutations | O(n · n!) | O(n) |
| Combinations (C(n,k)) | O(k · C(n,k)) | O(k) |
| N-Queens | O(n!) | O(n) |
| Combination Sum | O(n^(t/m)) | O(t/m) |
| Sudoku | O(9^blanks) | O(blanks) |

---

## Edge Cases to Consider

- **Empty input** — `nums = []` → should return `[[]]` for subsets
- **Single element** — `nums = [1]` → `[[], [1]]`
- **Duplicates in input** — must skip duplicates to avoid duplicate results (sort first, then `if i > start and nums[i] == nums[i-1]: continue`)
- **Target = 0** — combination sum should return `[[]]`
- **No valid solution** — Sudoku/N-Queens may have no solution; return empty
- **Large n** — backtracking is exponential; ensure pruning is aggressive

### Handling Duplicates Pattern

```python
def subsets_with_dup(nums: list[int]) -> list[list[int]]:
    """LC 90: Subsets II — input may have duplicates."""
    nums.sort()  # MUST sort first
    result = []

    def backtrack(start, current):
        result.append(current[:])
        for i in range(start, len(nums)):
            # Skip duplicate at same decision level
            if i > start and nums[i] == nums[i - 1]:
                continue
            current.append(nums[i])
            backtrack(i + 1, current)
            current.pop()

    backtrack(0, [])
    return result
```

---

## Real-World Uses

- **Constraint solvers** — scheduling, resource allocation
- **Puzzle solvers** — Sudoku, crosswords, mazes
- **Compilers** — parsing ambiguous grammars
- **Game AI** — chess/checkers move generation with alpha-beta pruning
- **Bioinformatics** — DNA sequence alignment, protein folding
- **Configuration testing** — generating all valid test configurations

---

## Practice Problems

| # | Problem | Difficulty | Key Pattern |
|---|---|---|---|
| 1 | Subsets II (LC 90) | Medium | Subsets + duplicate handling |
| 2 | Permutations II (LC 47) | Medium | Permutations + duplicate handling |
| 3 | Combination Sum II (LC 40) | Medium | Combinations + no reuse + duplicates |
| 4 | Palindrome Partitioning (LC 131) | Medium | Partitioning + validation |
| 5 | Word Search (LC 79) | Medium | Grid backtracking |
| 6 | Letter Combinations of Phone (LC 17) | Medium | Multiple choices per step |
| 7 | Restore IP Addresses (LC 93) | Medium | String partitioning with constraints |
| 8 | N-Queens II (LC 52) | Hard | Count solutions, not enumerate |
| 9 | Word Search II (LC 212) | Hard | Backtracking + Trie |
| 10 | Expression Add Operators (LC 282) | Hard | String + backtracking + math |

---

## Interview Insights (From Real Interviews)

- Template: `def backtrack(start, path): if done: result.append(path[:]); return; for choice: path.append(choice); backtrack(next, path); path.pop()`
- Always sort input if you need to skip duplicates
- Time complexity: O(2^n) for subsets, O(n!) for permutations — state this upfront in interview
- Backtracking problems are essentially DFS on a decision tree — draw the tree before coding

### Common Mistakes Checklist
- Not making a copy on append: `result.append(path)` appends reference; use `result.append(path[:])`
- For permutations: not using a `used` boolean array or set to track in-use elements
- For duplicates: forgetting to sort input first before skipping `if i > start and nums[i] == nums[i-1]`
- Over-pruning: cutting branches that are still valid
