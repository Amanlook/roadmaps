# Learning Roadmap

> A 22-week structured plan to go from beginner to interview-ready in DSA, LLD, and HLD.

---

## Visual Roadmap

```
  PHASE 1: BEGINNER            PHASE 2: INTERMEDIATE
  Weeks 1-4                    Weeks 5-10
  ┌─────────────────┐          ┌─────────────────────┐
  │ Arrays & Strings │─────────▶│ Stacks & Queues      │
  │ Hashing          │          │ Heaps                │
  │ Two Pointers     │          │ Recursion            │
  │ Sliding Window   │          │ Backtracking         │
  │ Binary Search    │          │ Binary Trees & BST   │
  │ Sorting          │          │ Graphs (BFS/DFS)     │
  └─────────────────┘          └──────────┬──────────┘
                                          │
                                          ▼
  PHASE 4: EXPERT              PHASE 3: ADVANCED
  Weeks 17-22                  Weeks 11-16
  ┌─────────────────────┐      ┌─────────────────────┐
  │ HLD Systems          │◀─────│ Dynamic Programming  │
  │ Mock Interviews      │      │ Greedy & Bits        │
  │ Company-Specific Prep│      │ Trie & Adv. Graphs   │
  │ Revision & Patterns  │      │ LLD Systems          │
  └─────────────────────┘      └─────────────────────┘

  Difficulty ──────────────────────────────────────────▶
  ░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓▓████████████████████████████████
  Easy       Medium              Hard         Expert
```

---

## Prerequisites

Before starting this course, you should be comfortable with:

- **One programming language** (Python, Java, C++, or JavaScript) — you can write functions, use loops, and handle basic I/O.
- **Time & Space complexity basics** — you understand what O(n) and O(n^2) mean, even if you can't yet analyze every algorithm.
- **Basic math** — modular arithmetic, logarithms, combinatorics at a high school level.

If you're missing any of these, spend a few days on them before Week 1.

---

## How to Use This Course

1. **Follow the weekly plan** — each week lists the topics and the module files to study.
2. **Read the theory**, then **implement the templates** from scratch (don't copy-paste).
3. **Solve 3-5 problems per topic** on LeetCode/Codeforces. Start with Easy, move to Medium.
4. **Revisit the Pattern Library** (Module 08) after finishing each DSA module to cement the patterns.
5. **For LLD/HLD**, write out your designs on paper or a whiteboard before looking at the solution.
6. **Weekly review** — every Sunday, revisit 2-3 problems from earlier weeks to fight the forgetting curve.

---

## Study Tips & Strategies

- **Understand before memorizing.** If you can't explain why an approach works, you don't know it yet.
- **Time-box problem solving.** Spend 20-30 minutes attempting a problem. If stuck, read hints, not the full solution. After 45 minutes, study the solution and re-implement it yourself.
- **Keep a mistake journal.** Write down every problem you got wrong and why. Review it weekly.
- **Spaced repetition.** Revisit solved problems after 1 day, 3 days, and 7 days.
- **Explain out loud.** Practice talking through your approach as if in an interview — this is a skill on its own.
- **Don't skip easy problems.** They build fluency and confidence. Speed on easy problems matters in interviews.
- **For system design**, read engineering blogs (Uber, Netflix, Instagram) to understand real-world trade-offs.

---

## Phase 1: Beginner — Weeks 1-4

**Goal:** Build a strong foundation in arrays, strings, and core patterns.

**Prerequisites:** Basic programming, loops, functions, time complexity awareness.

### Week 1 — Arrays & Strings

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | Array traversal, prefix sums, Kadane's algorithm | [arrays.md](../01-dsa-foundations/arrays.md) |
| 3-4 | String manipulation, anagram checks, palindromes | [strings.md](../01-dsa-foundations/strings.md) |
| 5 | Practice — 5 easy array/string problems | — |
| 6 | Review & mistake journal | — |

### Week 2 — Hashing & Two Pointers

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | HashMap, HashSet, frequency counting, Two Sum | [hashing.md](../01-dsa-foundations/hashing.md) |
| 3-4 | Two pointer — opposite ends, same direction, fast & slow | [two-pointers.md](../01-dsa-foundations/two-pointers.md) |
| 5 | Practice — 5 medium problems mixing hashing + two pointers | — |
| 6 | Review | — |

### Week 3 — Sliding Window & Binary Search

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | Fixed-size window, variable-size window, window + hashmap | [sliding-window.md](../01-dsa-foundations/sliding-window.md) |
| 3-4 | Classic binary search, search on answer, rotated arrays | [binary-search.md](../01-dsa-foundations/binary-search.md) |
| 5 | Practice — 5 problems | — |
| 6 | Review all of Module 01 | — |

### Week 4 — Sorting & Linked Lists

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | Merge sort, quick sort, counting sort | [sorting.md](../01-dsa-foundations/sorting.md) |
| 3-4 | Singly/doubly linked lists, reversal, cycle detection | [linked-lists.md](../02-dsa-linear-structures/linked-lists.md) |
| 5 | Practice — 5 problems | — |
| 6 | Phase 1 comprehensive review | — |

---

## Phase 2: Intermediate — Weeks 5-10

**Goal:** Master stacks, heaps, recursion, trees, and graphs.

**Prerequisites:** Comfortable with Phase 1 topics. Can solve most Medium array/string problems.

### Week 5 — Stacks & Queues

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | Stack fundamentals, monotonic stack, next greater element | [stacks.md](../02-dsa-linear-structures/stacks.md) |
| 3-4 | Queue, deque, circular queue, BFS with queue | [queues.md](../02-dsa-linear-structures/queues.md) |
| 5-6 | Practice + review | — |

### Week 6 — Heaps & Priority Queues

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | Min/max heap, heapify, top-K elements | [heaps.md](../02-dsa-linear-structures/heaps.md) |
| 3-4 | Merge K sorted lists, find median from data stream | [heaps.md](../02-dsa-linear-structures/heaps.md) |
| 5-6 | Practice + review | — |

### Week 7 — Recursion & Backtracking

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | Recursion fundamentals, "trust the recursion", tree recursion | [recursion.md](../03-dsa-recursion-backtracking/recursion.md) |
| 3-4 | Backtracking — subsets, permutations, combinations, N-Queens | [backtracking.md](../03-dsa-recursion-backtracking/backtracking.md) |
| 5-6 | Practice + review | — |

### Week 8 — Binary Trees

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | Traversals (inorder, preorder, postorder, level-order) | [binary-trees.md](../04-dsa-trees/binary-trees.md) |
| 3-4 | Height, diameter, LCA, path sum, serialization | [binary-trees.md](../04-dsa-trees/binary-trees.md) |
| 5-6 | Practice + review | — |

### Week 9 — BST & Advanced Trees

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | BST insert, delete, validate, inorder successor | [bst.md](../04-dsa-trees/bst.md) |
| 3-4 | Segment tree, Fenwick tree (overview) | [advanced-trees.md](../04-dsa-trees/advanced-trees.md) |
| 5-6 | Practice + review | — |

### Week 10 — Graphs: BFS & DFS

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | Graph representations, BFS, shortest path in unweighted graph | [bfs.md](../05-dsa-graphs/bfs.md) |
| 3-4 | DFS, connected components, cycle detection | [dfs.md](../05-dsa-graphs/dfs.md) |
| 5-6 | Practice + Phase 2 review | — |

---

## Phase 3: Advanced — Weeks 11-16

**Goal:** Conquer DP, advanced graphs, greedy, trie, and LLD.

**Prerequisites:** Can comfortably solve Medium tree/graph problems. Solid recursion skills.

### Week 11 — Graphs: Shortest Paths, Union-Find, Topo Sort

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | Dijkstra, Bellman-Ford | [shortest-paths.md](../05-dsa-graphs/shortest-paths.md) |
| 3-4 | Union-Find, topological sort | [union-find.md](../05-dsa-graphs/union-find.md), [topological-sort.md](../05-dsa-graphs/topological-sort.md) |
| 5-6 | MST (Kruskal, Prim) + practice | [mst.md](../05-dsa-graphs/mst.md) |

### Week 12 — DP Fundamentals & 1D DP

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | Memoization vs tabulation, identifying subproblems | [dp-fundamentals.md](../06-dsa-dynamic-programming/dp-fundamentals.md) |
| 3-4 | Climbing stairs, house robber, coin change | [dp-1d.md](../06-dsa-dynamic-programming/dp-1d.md) |
| 5-6 | Practice + review | — |

### Week 13 — 2D DP & Knapsack

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | Grid paths, unique paths, minimum path sum | [dp-2d.md](../06-dsa-dynamic-programming/dp-2d.md) |
| 3-4 | 0/1 knapsack, unbounded knapsack, subset sum | [dp-knapsack.md](../06-dsa-dynamic-programming/dp-knapsack.md) |
| 5-6 | Practice + review | — |

### Week 14 — String DP, Interval DP & Advanced DP

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | LCS, edit distance, palindromic subsequences | [dp-strings.md](../06-dsa-dynamic-programming/dp-strings.md) |
| 3-4 | Matrix chain multiplication, burst balloons, DP on trees | [dp-intervals.md](../06-dsa-dynamic-programming/dp-intervals.md), [dp-trees.md](../06-dsa-dynamic-programming/dp-trees.md) |
| 5-6 | Bitmask DP, state machine DP (stock problems) | [dp-bitmask.md](../06-dsa-dynamic-programming/dp-bitmask.md), [dp-state-machine.md](../06-dsa-dynamic-programming/dp-state-machine.md) |

### Week 15 — Greedy, Bit Manipulation & Trie

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | Greedy algorithms — activity selection, intervals, Huffman | [greedy.md](../07-dsa-greedy-bits-trie/greedy.md) |
| 3-4 | Bit manipulation — XOR tricks, masks, power of two | [bit-manipulation.md](../07-dsa-greedy-bits-trie/bit-manipulation.md) |
| 5-6 | Trie — insert, search, prefix match, XOR trie | [trie.md](../07-dsa-greedy-bits-trie/trie.md) |

### Week 16 — LLD: Foundations & First Systems

| Day | Focus | Module File |
|-----|-------|-------------|
| 1 | OOP principles, SOLID | [oop-solid.md](../09-lld/oop-solid.md) |
| 2 | Design patterns — Factory, Strategy, Observer | [design-patterns.md](../09-lld/design-patterns.md) |
| 3 | Parking Lot system | [parking-lot.md](../09-lld/parking-lot.md) |
| 4 | Elevator system | [elevator.md](../09-lld/elevator.md) |
| 5 | LRU Cache | [lru-cache.md](../09-lld/lru-cache.md) |
| 6 | Review + practice designing from scratch | — |

---

## Phase 4: Expert — Weeks 17-22

**Goal:** Complete LLD & HLD, build pattern mastery, prepare for interviews.

**Prerequisites:** Can solve most Medium and some Hard DP/graph problems. Understand OOP and SOLID.

### Week 17 — LLD: Remaining Systems

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | BookMyShow — ticket booking with concurrency | [bookmyshow.md](../09-lld/bookmyshow.md) |
| 3-4 | Splitwise — expense sharing & debt simplification | [splitwise.md](../09-lld/splitwise.md) |
| 5 | In-memory file system | [file-system.md](../09-lld/file-system.md) |
| 6 | Rate limiter | [rate-limiter.md](../09-lld/rate-limiter.md) |

### Week 18 — HLD Fundamentals & URL Shortener

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | Scalability, CAP theorem, load balancing, caching, sharding | [hld-fundamentals.md](../10-hld/hld-fundamentals.md) |
| 3-4 | Design URL Shortener (TinyURL) | [url-shortener.md](../10-hld/url-shortener.md) |
| 5-6 | Design WhatsApp — chat messaging at scale | [whatsapp.md](../10-hld/whatsapp.md) |

### Week 19 — HLD: Social & Streaming

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | Design Instagram — social feed, fan-out | [instagram.md](../10-hld/instagram.md) |
| 3-4 | Design YouTube — video upload, streaming, recommendations | [youtube.md](../10-hld/youtube.md) |
| 5-6 | Design Netflix — CDN, content delivery, adaptive streaming | [netflix.md](../10-hld/netflix.md) |

### Week 20 — HLD: Location & Caching

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | Design Uber — ride matching, location tracking | [uber.md](../10-hld/uber.md) |
| 3-4 | Distributed Cache (Redis-like system) | [distributed-cache.md](../10-hld/distributed-cache.md) |
| 5-6 | Review all HLD designs, practice drawing diagrams | — |

### Week 21 — Pattern Library & Revision

| Day | Focus | Module File |
|-----|-------|-------------|
| 1-2 | Review Pattern Library — all templates | [Pattern Library](../08-dsa-pattern-library/README.md) |
| 3-4 | Solve 2 Hard problems per day from weak areas | — |
| 5-6 | Revisit mistake journal, re-solve old problems | — |

### Week 22 — Mock Interviews & Final Prep

| Day | Focus | Module File |
|-----|-------|-------------|
| 1 | Interview strategy & time management | [interview-strategy.md](../11-interview-prep/interview-strategy.md) |
| 2 | How to approach DSA problems in interviews | [problem-solving.md](../11-interview-prep/problem-solving.md) |
| 3 | Mock DSA interview walkthrough | [mock-dsa.md](../11-interview-prep/mock-dsa.md) |
| 4 | Mock LLD interview walkthrough | [mock-lld.md](../11-interview-prep/mock-lld.md) |
| 5 | Mock HLD interview walkthrough | [mock-hld.md](../11-interview-prep/mock-hld.md) |
| 6 | Company-specific question review | [company-wise.md](../11-interview-prep/company-wise.md) |

---

## After Week 22

- Continue solving 1-2 problems daily to maintain sharpness.
- Do at least 1 full mock interview per week (with a friend or on Pramp/Interviewing.io).
- Read system design case studies from real engineering blogs.
- Revisit your mistake journal before every real interview.

Good luck.
