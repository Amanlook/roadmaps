# Shortest Path Algorithms

## 1. Overview

| Algorithm | Graph Type | Negative Weights | Time | Space |
|-----------|-----------|-----------------|------|-------|
| BFS | Unweighted | N/A | O(V+E) | O(V) |
| Dijkstra's | Weighted, non-negative | No | O((V+E) log V) | O(V) |
| Bellman-Ford | Weighted, any | Yes | O(V*E) | O(V) |
| Floyd-Warshall | All pairs | Yes (no neg cycle) | O(V^3) | O(V^2) |

---

## 2. BFS for Unweighted Shortest Path

BFS naturally finds shortest path in unweighted graphs since it explores level by level.

```python
from collections import deque

def shortest_path_bfs(graph, start, end):
    """
    Returns shortest distance from start to end in an unweighted graph.
    Time: O(V + E)  Space: O(V)
    """
    if start == end:
        return 0
    visited = set([start])
    queue = deque([(start, 0)])
    
    while queue:
        node, dist = queue.popleft()
        for neighbor in graph[node]:
            if neighbor == end:
                return dist + 1
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, dist + 1))
    return -1  # unreachable
```

---

## 3. Dijkstra's Algorithm

Finds shortest path from a source to all other vertices in a **non-negative weighted** graph.

### Core Idea
Greedily pick the unvisited vertex with smallest known distance. Relax its neighbors.

### ASCII Step-by-Step Trace

```
Graph:
        1
    A -----> B
    |       / |
   4|     /2  |6
    |   /     |
    v v       v
    C ------> D
        3

Source: A

Step-by-step:

dist = {A:0, B:inf, C:inf, D:inf}
heap = [(0, A)]

Step 1: Pop (0, A)
  Relax A->B: dist[B] = min(inf, 0+1) = 1   heap: [(1,B), (4,C)]
  Relax A->C: dist[C] = min(inf, 0+4) = 4

Step 2: Pop (1, B)
  Relax B->C: dist[C] = min(4, 1+2) = 3     heap: [(3,C), (4,C), (7,D)]
  Relax B->D: dist[D] = min(inf, 1+6) = 7

Step 3: Pop (3, C)                            (4,C) is stale, skip later
  Relax C->D: dist[D] = min(7, 3+3) = 6     heap: [(4,C), (6,D), (7,D)]

Step 4: Pop (4, C) -> already visited, skip
Step 5: Pop (6, D) -> done

Final: dist = {A:0, B:1, C:3, D:6}

Shortest paths:
  A->A: 0
  A->B: 1  (A->B)
  A->C: 3  (A->B->C)
  A->D: 6  (A->B->C->D)
```

### Template Code

```python
import heapq
from collections import defaultdict

def dijkstra(graph, start, n):
    """
    graph: adjacency list, graph[u] = [(v, weight), ...]
    Returns dist array where dist[i] = shortest distance from start to i.
    
    Time: O((V + E) log V)  Space: O(V + E)
    """
    dist = [float('inf')] * n
    dist[start] = 0
    heap = [(0, start)]  # (distance, node)
    
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist[u]:  # stale entry, skip
            continue
        for v, w in graph[u]:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                heapq.heappush(heap, (dist[v], v))
    
    return dist

# With path reconstruction
def dijkstra_with_path(graph, start, end, n):
    dist = [float('inf')] * n
    dist[start] = 0
    prev = [-1] * n
    heap = [(0, start)]
    
    while heap:
        d, u = heapq.heappop(heap)
        if u == end:
            break
        if d > dist[u]:
            continue
        for v, w in graph[u]:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                prev[v] = u
                heapq.heappush(heap, (dist[v], v))
    
    # Reconstruct path
    path = []
    node = end
    while node != -1:
        path.append(node)
        node = prev[node]
    return dist[end], path[::-1]
```

---

## 4. Bellman-Ford Algorithm

Handles **negative weights**. Can detect negative cycles.

```python
def bellman_ford(n, edges, start):
    """
    edges: list of (u, v, weight)
    Returns dist array. dist[i] = -inf if in negative cycle.
    
    Time: O(V * E)  Space: O(V)
    """
    dist = [float('inf')] * n
    dist[start] = 0
    
    # Relax all edges V-1 times
    for _ in range(n - 1):
        for u, v, w in edges:
            if dist[u] != float('inf') and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
    
    # Check for negative cycles (one more pass)
    for u, v, w in edges:
        if dist[u] != float('inf') and dist[u] + w < dist[v]:
            return None  # negative cycle detected
    
    return dist
```

---

## 5. Solved Examples

### Example 1: Network Delay Time (LC 743)

Given a network of n nodes and directed weighted edges `times[i] = [u, v, w]`, send a signal from node k. Return time for all nodes to receive it, or -1 if impossible.

```
n=4, times=[[2,1,1],[2,3,1],[3,4,1]], k=2

Graph:
  2 --1--> 1
  2 --1--> 3 --1--> 4

Dijkstra from 2:
  dist = {2:0, 1:1, 3:1, 4:2}
  
  Answer = max(dist.values()) = 2
```

```python
import heapq
from collections import defaultdict

def networkDelayTime(times: list[list[int]], n: int, k: int) -> int:
    """
    Standard Dijkstra. Answer = max shortest distance.
    If any node unreachable, return -1.
    
    Time: O((V + E) log V)  Space: O(V + E)
    """
    graph = defaultdict(list)
    for u, v, w in times:
        graph[u].append((v, w))
    
    dist = {k: 0}
    heap = [(0, k)]
    
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist.get(u, float('inf')):
            continue
        for v, w in graph[u]:
            new_dist = d + w
            if new_dist < dist.get(v, float('inf')):
                dist[v] = new_dist
                heapq.heappush(heap, (new_dist, v))
    
    if len(dist) < n:
        return -1  # some nodes unreachable
    return max(dist.values())
```

---

### Example 2: Cheapest Flights Within K Stops (LC 787)

Find cheapest price from src to dst with at most k stops.

```
n=4, flights=[[0,1,100],[1,2,100],[2,0,100],[1,3,600],[2,3,200]]
src=0, dst=3, k=1

Graph:
  0 --100--> 1 --600--> 3
  ^         |
  |--100----|--100--> 2 --200--> 3
  
  With k=1 (at most 1 stop, i.e., 2 edges):
    0->1->3 = 700  (1 stop) ✓
    0->1->2->3 = 400 (2 stops) ✗ exceeds k
    
  Answer: 700
```

```python
import heapq
from collections import defaultdict

def findCheapestPrice(n, flights, src, dst, k):
    """
    Modified Dijkstra tracking stops. Key insight: we might revisit
    a node via a path with fewer stops (even if costlier), because
    it might lead to a cheaper total path within the stop limit.
    
    Time: O(E * K * log(E*K))  Space: O(V*K)
    """
    graph = defaultdict(list)
    for u, v, w in flights:
        graph[u].append((v, w))
    
    # (cost, node, stops_remaining)
    heap = [(0, src, k + 1)]
    # visited[node] = min stops remaining when we visited it
    visited = {}
    
    while heap:
        cost, u, stops = heapq.heappop(heap)
        if u == dst:
            return cost
        if u in visited and visited[u] >= stops:
            continue  # already visited with more/equal stops remaining
        visited[u] = stops
        if stops > 0:
            for v, w in graph[u]:
                heapq.heappush(heap, (cost + w, v, stops - 1))
    
    return -1

# Bellman-Ford approach (simpler, often preferred for this problem)
def findCheapestPrice_bf(n, flights, src, dst, k):
    """
    Run Bellman-Ford for exactly k+1 iterations.
    Time: O(K * E)  Space: O(V)
    """
    dist = [float('inf')] * n
    dist[src] = 0
    
    for _ in range(k + 1):
        prev = dist[:]  # copy to avoid using updates from this round
        for u, v, w in flights:
            if prev[u] != float('inf') and prev[u] + w < dist[v]:
                dist[v] = prev[u] + w
    
    return dist[dst] if dist[dst] != float('inf') else -1
```

---

### Example 3: Path with Minimum Effort (LC 1631)

Find a path from top-left to bottom-right of a grid minimizing the maximum absolute difference in heights between adjacent cells.

```
heights = [[1,2,2],
           [3,8,2],
           [5,3,5]]

Path: 1->2->2->2->5  max_diff = |2-5| = 3
      (0,0)->(0,1)->(0,2)->(1,2)->(2,2)

This is a "minimax path" problem -> modified Dijkstra where
distance = max effort along path.
```

```python
import heapq

def minimumEffortPath(heights: list[list[int]]) -> int:
    """
    Modified Dijkstra: instead of summing weights, track max weight on path.
    dist[r][c] = minimum possible max-effort to reach (r,c).
    
    Time: O(M*N * log(M*N))  Space: O(M*N)
    """
    rows, cols = len(heights), len(heights[0])
    dist = [[float('inf')] * cols for _ in range(rows)]
    dist[0][0] = 0
    heap = [(0, 0, 0)]  # (effort, row, col)
    
    while heap:
        effort, r, c = heapq.heappop(heap)
        if r == rows - 1 and c == cols - 1:
            return effort
        if effort > dist[r][c]:
            continue
        for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols:
                new_effort = max(effort, abs(heights[nr][nc] - heights[r][c]))
                if new_effort < dist[nr][nc]:
                    dist[nr][nc] = new_effort
                    heapq.heappush(heap, (new_effort, nr, nc))
    
    return 0
```

---

### Example 4: Swim in Rising Water (LC 778)

Grid of elevations. At time t, water level is t. You can swim to adjacent cells with elevation <= t. Find minimum t to reach bottom-right from top-left.

```
grid = [[0,2],
        [1,3]]

t=0: can only be at (0,0) which has elevation 0
t=1: can reach (1,0) with elevation 1
t=2: can reach (0,1) with elevation 2
t=3: can reach (1,1) with elevation 3 -> answer = 3

This is another minimax problem: minimize the maximum elevation on the path.
```

```python
import heapq

def swimInWater(grid: list[list[int]]) -> int:
    """
    Modified Dijkstra: dist = max elevation along path.
    
    Time: O(N^2 * log N)  Space: O(N^2)
    """
    n = len(grid)
    visited = set()
    # (max_elevation_on_path, row, col)
    heap = [(grid[0][0], 0, 0)]
    visited.add((0, 0))
    
    while heap:
        t, r, c = heapq.heappop(heap)
        if r == n - 1 and c == n - 1:
            return t
        for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
            nr, nc = r + dr, c + dc
            if 0 <= nr < n and 0 <= nc < n and (nr, nc) not in visited:
                visited.add((nr, nc))
                heapq.heappush(heap, (max(t, grid[nr][nc]), nr, nc))
    
    return -1

# Binary search + BFS alternative
def swimInWater_bs(grid):
    """
    Binary search on answer t. For each t, BFS to check if path exists
    using only cells with elevation <= t.
    
    Time: O(N^2 * log(max_val))  Space: O(N^2)
    """
    from collections import deque
    n = len(grid)
    
    def can_reach(t):
        if grid[0][0] > t:
            return False
        visited = set([(0, 0)])
        queue = deque([(0, 0)])
        while queue:
            r, c = queue.popleft()
            if r == n-1 and c == n-1:
                return True
            for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
                nr, nc = r+dr, c+dc
                if (0 <= nr < n and 0 <= nc < n 
                    and (nr, nc) not in visited and grid[nr][nc] <= t):
                    visited.add((nr, nc))
                    queue.append((nr, nc))
        return False
    
    lo, hi = grid[0][0], n * n - 1
    while lo < hi:
        mid = (lo + hi) // 2
        if can_reach(mid):
            hi = mid
        else:
            lo = mid + 1
    return lo
```

---

## 6. Key Patterns

| Pattern | Approach |
|---------|----------|
| Shortest path, unweighted | BFS |
| Shortest path, positive weights | Dijkstra |
| Shortest path, negative weights | Bellman-Ford |
| Shortest path with constraint (k stops) | Bellman-Ford (k+1 rounds) or modified Dijkstra |
| Minimax path (minimize max edge) | Modified Dijkstra (max instead of sum) |
| All-pairs shortest path | Floyd-Warshall |
| Shortest path on grid | BFS or Dijkstra depending on weights |

---

## 7. Common Mistakes

1. **Using Dijkstra with negative weights** - does not work, use Bellman-Ford
2. **Not checking for stale heap entries** - always check `if d > dist[u]: continue`
3. **Forgetting 0-indexed vs 1-indexed nodes** - read problem carefully
4. **Not copying dist array in Bellman-Ford** with k-stop constraint - using current round's updates breaks the stop limit

---

## 8. Practice Problems

| # | Problem | Difficulty | Key Concept |
|---|---------|-----------|-------------|
| 1 | LC 743 - Network Delay Time | Medium | Standard Dijkstra |
| 2 | LC 787 - Cheapest Flights Within K Stops | Medium | Bellman-Ford / modified Dijkstra |
| 3 | LC 1631 - Path with Minimum Effort | Medium | Minimax Dijkstra |
| 4 | LC 778 - Swim in Rising Water | Hard | Minimax Dijkstra / binary search+BFS |
| 5 | LC 1514 - Path with Maximum Probability | Medium | Max-heap Dijkstra |
| 6 | LC 882 - Reachable Nodes in Subdivided Graph | Hard | Dijkstra |
| 7 | LC 1334 - Find the City With Smallest Number of Neighbors | Medium | Dijkstra from each / Floyd-Warshall |
| 8 | LC 1368 - Minimum Cost to Make at Least One Valid Path | Hard | 0-1 BFS (deque-based Dijkstra) |
