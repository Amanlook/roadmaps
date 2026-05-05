# Advanced Graph Algorithms — 0-1 BFS, Bridges, SCC

## 1. Concept Overview

These algorithms appear in hard interview problems and competitive programming. They extend basic BFS/DFS with specialized techniques.

```
This chapter covers:

1. 0-1 BFS          → shortest path when edges have weight 0 or 1
2. Bridges           → edges whose removal disconnects the graph
3. Articulation Pts  → vertices whose removal disconnects the graph
4. SCC (Kosaraju)    → strongly connected components in directed graphs
5. Euler Path        → visit every EDGE exactly once
```

---

## 2. 0-1 BFS

### When to Use

Shortest path in a graph where edge weights are only **0 or 1**. Dijkstra works but is O((V+E) log V). 0-1 BFS is **O(V + E)** using a **deque** instead of a priority queue.

### Why It Works

```
Insight: In normal BFS (unweighted), we use a queue — all neighbors
are 1 step away. With 0-1 weights:
  - Weight 0 edge → neighbor is at SAME distance → add to FRONT of deque
  - Weight 1 edge → neighbor is 1 more away    → add to BACK of deque

This maintains the invariant: deque is sorted by distance.

Deque at some point:
FRONT ← [d, d, d, d+1, d+1, d+1, d+2] → BACK
          ↑ process this first

Adding weight-0 neighbor (distance = d):
FRONT ← [d, d, d, d, d+1, d+1, d+1, d+2] → BACK
          ↑ inserted at front, maintains order!

Adding weight-1 neighbor (distance = d+1):
FRONT ← [d, d, d+1, d+1, d+1, d+1, d+2] → BACK
                                ↑ inserted at back
```

### Template

```python
from collections import deque

def bfs_01(graph: dict, src: int, n: int) -> list[int]:
    """
    0-1 BFS: shortest path with edge weights 0 or 1.
    graph[u] = [(v, w), ...] where w ∈ {0, 1}
    
    Time:  O(V + E)
    Space: O(V)
    """
    dist = [float('inf')] * n
    dist[src] = 0
    dq = deque([src])
    
    while dq:
        u = dq.popleft()
        
        for v, w in graph[u]:
            new_dist = dist[u] + w
            if new_dist < dist[v]:
                dist[v] = new_dist
                if w == 0:
                    dq.appendleft(v)  # same distance → front
                else:
                    dq.append(v)      # +1 distance → back
    
    return dist
```

### Solved: Minimum Cost to Make at Least One Valid Path in a Grid (LC #1368)

**Problem:** Grid with arrows. Moving in arrow direction costs 0, changing direction costs 1. Find min cost from (0,0) to (m-1, n-1).

```python
from collections import deque

def min_cost(grid: list[list[int]]) -> int:
    """
    0-1 BFS on grid. Weight 0 if following arrow, weight 1 if changing.
    Time:  O(m * n)
    Space: O(m * n)
    """
    m, n = len(grid), len(grid[0])
    # grid values: 1=right, 2=left, 3=down, 4=up
    directions = {1: (0, 1), 2: (0, -1), 3: (1, 0), 4: (-1, 0)}
    all_dirs = [(0, 1), (0, -1), (1, 0), (-1, 0)]
    
    dist = [[float('inf')] * n for _ in range(m)]
    dist[0][0] = 0
    dq = deque([(0, 0)])
    
    while dq:
        r, c = dq.popleft()
        
        for dr, dc in all_dirs:
            nr, nc = r + dr, c + dc
            if 0 <= nr < m and 0 <= nc < n:
                # Cost 0 if this direction matches the arrow, else 1
                arrow_dir = directions[grid[r][c]]
                w = 0 if (dr, dc) == arrow_dir else 1
                
                if dist[r][c] + w < dist[nr][nc]:
                    dist[nr][nc] = dist[r][c] + w
                    if w == 0:
                        dq.appendleft((nr, nc))
                    else:
                        dq.append((nr, nc))
    
    return dist[m - 1][n - 1]
```

---

## 3. Bridges and Articulation Points (Tarjan's Algorithm)

### Concept

A **bridge** is an edge whose removal disconnects the graph. An **articulation point** is a vertex whose removal disconnects the graph.

```
Graph:
    1 --- 2 --- 3
    |     |     |
    4 --- 5     6
                |
                7

Bridges: (3,6), (6,7)  — removing them disconnects the graph

    1 --- 2 --- 3     6     7
    |     |           
    4 --- 5           

Articulation points: 3, 6
  - Remove 3 → {6,7} disconnected from {1,2,4,5}
  - Remove 6 → {7} disconnected
```

### How Tarjan Works

DFS assigns each node a **discovery time** (`disc`) and a **low-link value** (`low`) — the minimum discovery time reachable via back edges.

```
DFS from node 1:

Node:  1   2   5   4   (backtrack)  3   6   7
disc:  0   1   2   3               4   5   6
low:   0   0   0   0               1   5   6

     disc  low
1:    0     0
2:    1     0    ← low=0 because 2→5→4→1 (back edge to 1)
5:    2     0    ← low=0 via 5→4→1
4:    3     0    ← low=0 via 4→1 (back edge)
3:    4     1    ← low=1 via 3→2
6:    5     5    ← no back edge to reach anything < 5
7:    6     6    ← no back edge

Bridge condition: edge (u,v) is a bridge if low[v] > disc[u]
  Edge (3,6): low[6]=5 > disc[3]=4 → BRIDGE ✓
  Edge (6,7): low[7]=6 > disc[6]=5 → BRIDGE ✓
  Edge (2,3): low[3]=1 > disc[2]=1 → 1 > 1 is False → NOT bridge ✓
```

### Implementation: Find Bridges (LC #1192)

```python
def critical_connections(n: int, connections: list[list[int]]) -> list[list[int]]:
    """
    LC 1192: Find all bridges in an undirected graph.
    
    Time:  O(V + E)
    Space: O(V + E)
    """
    graph = [[] for _ in range(n)]
    for u, v in connections:
        graph[u].append(v)
        graph[v].append(u)
    
    disc = [-1] * n
    low = [-1] * n
    bridges = []
    timer = [0]
    
    def dfs(u: int, parent: int):
        disc[u] = low[u] = timer[0]
        timer[0] += 1
        
        for v in graph[u]:
            if v == parent:
                continue
            if disc[v] == -1:
                # Tree edge
                dfs(v, u)
                low[u] = min(low[u], low[v])
                
                # Bridge condition
                if low[v] > disc[u]:
                    bridges.append([u, v])
            else:
                # Back edge
                low[u] = min(low[u], disc[v])
    
    for i in range(n):
        if disc[i] == -1:
            dfs(i, -1)
    
    return bridges
```

### Articulation Points

```python
def find_articulation_points(n: int, edges: list[list[int]]) -> list[int]:
    """
    Find all articulation points in an undirected graph.
    
    Root is AP if it has 2+ children in DFS tree.
    Non-root u is AP if some child v has low[v] >= disc[u].
    
    Time:  O(V + E)
    Space: O(V + E)
    """
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    
    disc = [-1] * n
    low = [-1] * n
    is_ap = [False] * n
    timer = [0]
    
    def dfs(u: int, parent: int):
        disc[u] = low[u] = timer[0]
        timer[0] += 1
        children = 0
        
        for v in graph[u]:
            if v == parent:
                continue
            if disc[v] == -1:
                children += 1
                dfs(v, u)
                low[u] = min(low[u], low[v])
                
                # Non-root: AP if child can't reach above u
                if parent != -1 and low[v] >= disc[u]:
                    is_ap[u] = True
                # Root: AP if 2+ children in DFS tree
                if parent == -1 and children > 1:
                    is_ap[u] = True
            else:
                low[u] = min(low[u], disc[v])
    
    for i in range(n):
        if disc[i] == -1:
            dfs(i, -1)
    
    return [i for i in range(n) if is_ap[i]]
```

---

## 4. Strongly Connected Components (Kosaraju's Algorithm)

### Concept

In a **directed** graph, an SCC is a maximal set of vertices where every vertex is reachable from every other. Kosaraju uses **two DFS passes**.

```
Directed graph:

1 → 2 → 3 → 1     (cycle: SCC {1,2,3})
         ↓
         4 → 5 → 6 → 4   (cycle: SCC {4,5,6})
                  ↓
                  7        (SCC {7})

SCCs: {1,2,3}, {4,5,6}, {7}

Condensation graph (DAG of SCCs):
[1,2,3] → [4,5,6] → [7]
```

### Algorithm

```
Step 1: DFS on original graph. Push nodes to stack in finish order.
Step 2: Transpose the graph (reverse all edges).
Step 3: Pop from stack, DFS on transposed graph. Each DFS tree = one SCC.
```

```python
def kosaraju_scc(n: int, edges: list[list[int]]) -> list[list[int]]:
    """
    Find all SCCs in a directed graph using Kosaraju's algorithm.
    
    Time:  O(V + E)
    Space: O(V + E)
    """
    # Build graph and reverse graph
    graph = [[] for _ in range(n)]
    rev_graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        rev_graph[v].append(u)
    
    # Pass 1: DFS on original graph, record finish order
    visited = [False] * n
    order = []
    
    def dfs1(u):
        visited[u] = True
        for v in graph[u]:
            if not visited[v]:
                dfs1(v)
        order.append(u)
    
    for i in range(n):
        if not visited[i]:
            dfs1(i)
    
    # Pass 2: DFS on reversed graph in reverse finish order
    visited = [False] * n
    sccs = []
    
    def dfs2(u, component):
        visited[u] = True
        component.append(u)
        for v in rev_graph[u]:
            if not visited[v]:
                dfs2(v, component)
    
    for u in reversed(order):
        if not visited[u]:
            component = []
            dfs2(u, component)
            sccs.append(component)
    
    return sccs
```

### When It's Useful

- **Condensation graph:** collapse each SCC into a single node → get a DAG → apply topo sort / DP.
- **2-SAT:** build implication graph, check if `x` and `¬x` are in the same SCC.
- Any problem asking about "groups of mutually reachable nodes."

---

## 5. Euler Path (Hierholzer's Algorithm)

### Concept

An **Euler path** visits every **edge** exactly once. An **Euler circuit** starts and ends at the same vertex.

```
Existence conditions:
  Undirected graph:
    - Euler circuit: all vertices have even degree
    - Euler path:    exactly 0 or 2 vertices have odd degree
  
  Directed graph:
    - Euler circuit: in-degree = out-degree for all vertices
    - Euler path:    at most one vertex has out - in = 1 (start)
                     at most one vertex has in - out = 1 (end)
                     all others: in-degree = out-degree
```

### Solved: Reconstruct Itinerary (LeetCode #332)

**Problem:** Given airline tickets `[from, to]`, reconstruct itinerary starting from "JFK" using all tickets exactly once. If multiple valid itineraries, return lexicographically smallest.

```
tickets = [["JFK","SFO"],["JFK","ATL"],["SFO","ATL"],["ATL","JFK"],["ATL","SFO"]]

Graph (sorted reverse for greedy):
JFK → [SFO, ATL]   (process ATL first for lex order)
SFO → [ATL]
ATL → [SFO, JFK]

Hierholzer DFS:
Visit JFK → ATL → JFK → SFO → ATL → SFO (dead end, add to result)
                                      ← backtrack, add ATL
                               ← add SFO
                        ← add JFK
              ← add ATL
       ← add JFK

Result (reversed): ["JFK","ATL","JFK","SFO","ATL","SFO"]
```

```python
from collections import defaultdict

def find_itinerary(tickets: list[list[str]]) -> list[str]:
    """
    LC 332: Reconstruct Itinerary using Hierholzer's algorithm.
    
    Time:  O(E log E) — sorting adjacency lists
    Space: O(E)
    """
    graph = defaultdict(list)
    
    # Sort in reverse so we can pop from the end (O(1)) in lex order
    for src, dst in sorted(tickets, reverse=True):
        graph[src].append(dst)
    
    route = []
    
    def dfs(airport: str):
        while graph[airport]:
            next_airport = graph[airport].pop()
            dfs(next_airport)
        route.append(airport)
    
    dfs("JFK")
    return route[::-1]
```

### Iterative version (avoids stack overflow):

```python
def find_itinerary_iterative(tickets: list[list[str]]) -> list[str]:
    graph = defaultdict(list)
    for src, dst in sorted(tickets, reverse=True):
        graph[src].append(dst)
    
    stack = ["JFK"]
    route = []
    
    while stack:
        while graph[stack[-1]]:
            stack.append(graph[stack[-1]].pop())
        route.append(stack.pop())
    
    return route[::-1]
```

---

## 6. Practice Problems

| # | Problem | Difficulty | LeetCode | Key Technique |
|---|---------|-----------|----------|---------------|
| 1 | Critical Connections in a Network | Hard | #1192 | Bridges (Tarjan) |
| 2 | Min Cost to Make Valid Path in Grid | Hard | #1368 | 0-1 BFS |
| 3 | Reconstruct Itinerary | Hard | #332 | Euler path (Hierholzer) |
| 4 | Minimum Obstacle Removal to Reach Corner | Hard | #2290 | 0-1 BFS |
| 5 | Swim in Rising Water | Hard | #778 | Binary search + BFS or 0-1 BFS variant |
| 6 | Network Delay Time (revisit) | Medium | #743 | Dijkstra, compare with 0-1 BFS |
| 7 | Redundant Connection II | Hard | #685 | Directed graph cycle/SCC awareness |
| 8 | Valid Arrangement of Pairs | Hard | #2097 | Euler path in directed graph |

---

## 7. Common Mistakes

1. **0-1 BFS: using `append` for weight-0 edges** — Must use `appendleft` for weight 0. Appending to back breaks the distance ordering.
2. **Bridges: not handling parent correctly** — In multigraph (multiple edges between same pair), track parent by edge index, not by node.
3. **Tarjan: confusing `low[v] > disc[u]` vs `low[v] >= disc[u]`** — `>` for bridges, `>=` for articulation points.
4. **Kosaraju: forgetting to reverse the graph** — The second DFS must be on the transposed graph.
5. **Euler path: not checking existence conditions** — Before running Hierholzer, verify degree conditions hold.
6. **Euler path: wrong start vertex** — For directed Euler path, start from the vertex with `out-degree - in-degree = 1`.
7. **Python recursion limit** — Tarjan and Kosaraju DFS on large graphs will hit Python's default recursion limit. Use `sys.setrecursionlimit` or convert to iterative.

---

## 8. Interview Insights

- **"Critical edges/connections"** → bridges (Tarjan). This is the most interview-relevant topic here.
- **Weights are 0 and 1** → 0-1 BFS, not Dijkstra. O(V+E) vs O((V+E) log V).
- **"Visit every edge exactly once"** → Euler path. Rare in interviews but appears in contest problems.
- **SCC** is more common in competitive programming than interviews. Know the concept and when it applies, but detailed implementation is less critical.
- For bridges/articulation points, the key insight is the `low-link` value — understand it conceptually even if you can't write Tarjan from scratch under pressure.
- **Grid problems with 0/1 costs** are a common disguise for 0-1 BFS — look for "free to move in one direction, costs 1 to change."

---

## 9. Complexity Summary

| Algorithm | Time | Space | Use Case |
|---|---|---|---|
| 0-1 BFS | O(V + E) | O(V) | Shortest path, weights ∈ {0, 1} |
| Tarjan (bridges) | O(V + E) | O(V) | Find bridges or articulation points |
| Kosaraju (SCC) | O(V + E) | O(V + E) | Strongly connected components |
| Hierholzer (Euler) | O(E) | O(E) | Euler path/circuit |
