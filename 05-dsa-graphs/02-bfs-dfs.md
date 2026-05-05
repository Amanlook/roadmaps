# BFS and DFS: Graph Traversal

## 1. BFS (Breadth-First Search)

Explore level by level using a **queue**. Visits all nodes at distance d before distance d+1.

### Concept

```
Graph:          BFS from 0:
  0 --- 1       Level 0: [0]
  |   / |       Level 1: [1, 2]
  |  /  |       Level 2: [3]
  2 --- 3

Queue trace:
  Step 1: queue=[0],     visited={0}
  Step 2: pop 0, add 1,2 -> queue=[1,2], visited={0,1,2}
  Step 3: pop 1, add 3   -> queue=[2,3], visited={0,1,2,3}
  Step 4: pop 2, skip     -> queue=[3]
  Step 5: pop 3, skip     -> queue=[]
  
  Visit order: 0 -> 1 -> 2 -> 3
```

### Template Code

```python
from collections import deque

def bfs(graph, start):
    """
    graph: adjacency list (dict or list of lists)
    Returns list of visited nodes in BFS order.
    Time: O(V + E)  Space: O(V)
    """
    visited = set([start])
    queue = deque([start])
    order = []
    
    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    return order

# BFS with level tracking (very common in interviews)
def bfs_levels(graph, start):
    visited = set([start])
    queue = deque([start])
    level = 0
    
    while queue:
        size = len(queue)  # process entire level
        for _ in range(size):
            node = queue.popleft()
            # process node at this level
            for neighbor in graph[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)
        level += 1
    return level  # total levels traversed
```

---

## 2. DFS (Depth-First Search)

Go as deep as possible, then backtrack. Uses **stack** or **recursion**.

### Concept

```
Graph:          DFS from 0 (recursive):
  0 --- 1       Call stack trace:
  |   / |       
  |  /  |       dfs(0) -> visit 0
  2 --- 3         dfs(1) -> visit 1
                    dfs(2) -> visit 2
                      dfs(3) -> visit 3
                        neighbors 1,2 already visited
                      return
                    return
                  return
                return
  
  Visit order: 0 -> 1 -> 2 -> 3
```

### Template Code

```python
# Recursive DFS
def dfs_recursive(graph, start, visited=None):
    """
    Time: O(V + E)  Space: O(V) for recursion stack
    """
    if visited is None:
        visited = set()
    visited.add(start)
    # process start here
    for neighbor in graph[start]:
        if neighbor not in visited:
            dfs_recursive(graph, neighbor, visited)
    return visited

# Iterative DFS (avoids recursion limit)
def dfs_iterative(graph, start):
    visited = set()
    stack = [start]
    order = []
    
    while stack:
        node = stack.pop()
        if node in visited:
            continue
        visited.add(node)
        order.append(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                stack.append(neighbor)
    return order
```

---

## 3. BFS vs DFS: When to Use Which

| Scenario | BFS | DFS |
|----------|-----|-----|
| Shortest path (unweighted) | **Yes** | No |
| Level-order traversal | **Yes** | No |
| Finding connected components | Either | Either |
| Cycle detection | Yes | **Yes** (simpler) |
| Topological sort | Yes (Kahn's) | **Yes** |
| Path existence | Either | Either |
| All paths between two nodes | No | **Yes** |
| Maze solving (any path) | Either | **Yes** (less memory) |
| Word ladder / transformation | **Yes** | No |
| Deep/tall tree | **Yes** (no stack overflow) | Risky |
| Memory-constrained, wide graph | No | **Yes** |

---

## 4. Solved Examples

### Example 1: Number of Islands (LC 200)

Given a 2D grid of '1' (land) and '0' (water), count islands.

```
Grid:           Islands = 3
  1 1 0 0 0
  1 1 0 0 0     Island 1: top-left 2x2 block
  0 0 1 0 0     Island 2: center '1'
  0 0 0 1 1     Island 3: bottom-right pair
```

```python
def numIslands(grid: list[list[str]]) -> int:
    """
    BFS/DFS from each unvisited '1', mark all connected '1's as visited.
    Each BFS/DFS call = one island.
    
    Time: O(M*N)  Space: O(M*N)
    """
    if not grid:
        return 0
    
    rows, cols = len(grid), len(grid[0])
    count = 0
    
    def dfs(r, c):
        # boundary check + water check
        if r < 0 or r >= rows or c < 0 or c >= cols or grid[r][c] == '0':
            return
        grid[r][c] = '0'  # mark visited by sinking
        dfs(r+1, c)
        dfs(r-1, c)
        dfs(r, c+1)
        dfs(r, c-1)
    
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1':
                dfs(r, c)
                count += 1
    return count

# BFS version
from collections import deque

def numIslands_bfs(grid):
    if not grid:
        return 0
    rows, cols = len(grid), len(grid[0])
    count = 0
    
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1':
                count += 1
                queue = deque([(r, c)])
                grid[r][c] = '0'
                while queue:
                    cr, cc = queue.popleft()
                    for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
                        nr, nc = cr+dr, cc+dc
                        if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == '1':
                            grid[nr][nc] = '0'
                            queue.append((nr, nc))
    return count
```

---

### Example 2: Clone Graph (LC 133)

Deep copy a graph. Each node has val and list of neighbors.

```
Original:       Clone (new objects, same structure):
  1 --- 2       1' --- 2'
  |     |       |      |
  4 --- 3       4' --- 3'
```

```python
class Node:
    def __init__(self, val=0, neighbors=None):
        self.val = val
        self.neighbors = neighbors if neighbors else []

def cloneGraph(node: Node) -> Node:
    """
    BFS + hashmap: old_node -> cloned_node.
    For each neighbor, clone if not seen, then link.
    
    Time: O(V + E)  Space: O(V)
    """
    if not node:
        return None
    
    old_to_new = {node: Node(node.val)}
    queue = deque([node])
    
    while queue:
        curr = queue.popleft()
        for neighbor in curr.neighbors:
            if neighbor not in old_to_new:
                old_to_new[neighbor] = Node(neighbor.val)
                queue.append(neighbor)
            old_to_new[curr].neighbors.append(old_to_new[neighbor])
    
    return old_to_new[node]
```

**Trace:**
```
Start: node=1, old_to_new={1:1'}, queue=[1]

Pop 1: neighbors [2,4]
  2 not cloned -> clone 2', queue=[2]
  4 not cloned -> clone 4', queue=[2,4]
  1'.neighbors = [2', 4']

Pop 2: neighbors [1,3]
  1 already cloned
  3 not cloned -> clone 3', queue=[4,3]
  2'.neighbors = [1', 3']

Pop 4: neighbors [1,3]
  1 already cloned, 3 already cloned
  4'.neighbors = [1', 3']

Pop 3: neighbors [2,4]
  both cloned
  3'.neighbors = [2', 4']

Result: fully cloned graph
```

---

### Example 3: Course Schedule (LC 207)

Can you finish all courses? Detect if prerequisite graph has a cycle.

```
n=4, prerequisites=[[1,0],[2,0],[3,1],[3,2]]

Graph (prereq -> course):
  0 ---> 1 ---> 3
  |             ^
  v             |
  2 ------------+

This is a DAG (no cycle) -> return True
```

```python
from collections import defaultdict, deque

def canFinish(numCourses: int, prerequisites: list[list[int]]) -> bool:
    """
    Kahn's algorithm (BFS topological sort).
    If we can process all nodes, no cycle exists.
    
    Time: O(V + E)  Space: O(V + E)
    """
    graph = defaultdict(list)
    in_degree = [0] * numCourses
    
    for course, prereq in prerequisites:
        graph[prereq].append(course)
        in_degree[course] += 1
    
    # Start with courses that have no prerequisites
    queue = deque([i for i in range(numCourses) if in_degree[i] == 0])
    processed = 0
    
    while queue:
        node = queue.popleft()
        processed += 1
        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    
    return processed == numCourses

# DFS cycle detection version
def canFinish_dfs(numCourses, prerequisites):
    graph = defaultdict(list)
    for course, prereq in prerequisites:
        graph[prereq].append(course)
    
    # 0=unvisited, 1=in current path, 2=fully processed
    state = [0] * numCourses
    
    def has_cycle(node):
        if state[node] == 1:  # back edge -> cycle
            return True
        if state[node] == 2:  # already processed
            return False
        state[node] = 1  # mark as in-progress
        for neighbor in graph[node]:
            if has_cycle(neighbor):
                return True
        state[node] = 2  # mark as done
        return False
    
    for i in range(numCourses):
        if has_cycle(i):
            return False
    return True
```

---

### Example 4: Word Ladder (LC 127)

Find shortest transformation from beginWord to endWord, changing one letter at a time.

```
beginWord = "hit", endWord = "cog"
wordList = ["hot","dot","dog","lot","log","cog"]

BFS levels:
  Level 0: hit
  Level 1: hot           (h->h, i->o, t->t => hot)
  Level 2: dot, lot      (change one letter from hot)
  Level 3: dog, log      (change one letter)
  Level 4: cog           (found! answer = 5)
```

```python
def ladderLength(beginWord: str, endWord: str, wordList: list[str]) -> int:
    """
    BFS where each word is a node. Two words are connected if they
    differ by exactly one letter.
    
    Optimization: build pattern map. "hot" -> ["*ot", "h*t", "ho*"]
    
    Time: O(M^2 * N) where M=word length, N=number of words
    Space: O(M^2 * N)
    """
    word_set = set(wordList)
    if endWord not in word_set:
        return 0
    
    queue = deque([(beginWord, 1)])
    visited = set([beginWord])
    
    while queue:
        word, length = queue.popleft()
        for i in range(len(word)):
            for c in 'abcdefghijklmnopqrstuvwxyz':
                next_word = word[:i] + c + word[i+1:]
                if next_word == endWord:
                    return length + 1
                if next_word in word_set and next_word not in visited:
                    visited.add(next_word)
                    queue.append((next_word, length + 1))
    
    return 0  # no path found
```

---

### Example 5: Pacific Atlantic Water Flow (LC 417)

Water can flow to Pacific (top/left edges) and Atlantic (bottom/right edges). Find cells that can reach both.

```
Grid:
  P  P  P  P  P
  P  1  2  2  3  A
  P  3  2  3  4  A
  P  2  4  5  3  A
  P  6  7  1  4  A
  P  5  1  1  2  A
     A  A  A  A

Start BFS from ocean edges inward (reverse flow: go uphill).
Pacific reachable:  cells reachable from top/left edges
Atlantic reachable: cells reachable from bottom/right edges
Answer = intersection
```

```python
from collections import deque

def pacificAtlantic(heights: list[list[int]]) -> list[list[int]]:
    """
    Reverse BFS from each ocean. A cell can flow to an ocean if we can
    reach it by going from ocean edge cells to equal-or-higher neighbors.
    
    Time: O(M*N)  Space: O(M*N)
    """
    if not heights:
        return []
    
    rows, cols = len(heights), len(heights[0])
    
    def bfs(starts):
        reachable = set(starts)
        queue = deque(starts)
        while queue:
            r, c = queue.popleft()
            for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
                nr, nc = r+dr, c+dc
                if (0 <= nr < rows and 0 <= nc < cols 
                    and (nr, nc) not in reachable
                    and heights[nr][nc] >= heights[r][c]):  # can flow downhill to current
                    reachable.add((nr, nc))
                    queue.append((nr, nc))
        return reachable
    
    # Pacific: top row + left col
    pacific_starts = [(0, c) for c in range(cols)] + [(r, 0) for r in range(1, rows)]
    # Atlantic: bottom row + right col
    atlantic_starts = [(rows-1, c) for c in range(cols)] + [(r, cols-1) for r in range(rows-1)]
    
    pacific = bfs(pacific_starts)
    atlantic = bfs(atlantic_starts)
    
    return [[r, c] for r, c in pacific & atlantic]
```

---

## 5. Grid BFS/DFS Template

Many interview problems use grids as implicit graphs.

```python
from collections import deque

def grid_bfs(grid, start_r, start_c):
    """Generic BFS on a 2D grid."""
    rows, cols = len(grid), len(grid[0])
    visited = set()
    visited.add((start_r, start_c))
    queue = deque([(start_r, start_c)])
    directions = [(0,1),(0,-1),(1,0),(-1,0)]
    
    while queue:
        r, c = queue.popleft()
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if (0 <= nr < rows and 0 <= nc < cols 
                and (nr, nc) not in visited
                and grid[nr][nc] != 0):  # adjust condition
                visited.add((nr, nc))
                queue.append((nr, nc))
    return visited

def grid_dfs(grid, r, c, visited):
    """Generic DFS on a 2D grid."""
    rows, cols = len(grid), len(grid[0])
    if (r < 0 or r >= rows or c < 0 or c >= cols 
        or (r, c) in visited or grid[r][c] == 0):
        return
    visited.add((r, c))
    for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
        grid_dfs(grid, r+dr, c+dc, visited)
```

---

## 6. Common Patterns

| Pattern | Technique |
|---------|-----------|
| Shortest path in unweighted graph | BFS |
| Connected components | DFS/BFS from each unvisited node |
| Cycle detection (undirected) | DFS with parent tracking |
| Cycle detection (directed) | DFS with 3-color marking |
| Level-order / minimum steps | BFS with level counting |
| Flood fill / island problems | DFS/BFS on grid |
| Bi-directional BFS | Start from both ends (word ladder) |
| Multi-source BFS | Initialize queue with all sources |

---

## 7. Practice Problems

| # | Problem | Difficulty | Key Concept |
|---|---------|-----------|-------------|
| 1 | LC 733 - Flood Fill | Easy | Grid DFS/BFS |
| 2 | LC 695 - Max Area of Island | Medium | Grid DFS + counting |
| 3 | LC 994 - Rotting Oranges | Medium | Multi-source BFS |
| 4 | LC 542 - 01 Matrix | Medium | Multi-source BFS |
| 5 | LC 130 - Surrounded Regions | Medium | Border BFS/DFS |
| 6 | LC 785 - Is Graph Bipartite? | Medium | BFS/DFS 2-coloring |
| 7 | LC 841 - Keys and Rooms | Medium | DFS reachability |
| 8 | LC 1091 - Shortest Path in Binary Matrix | Medium | BFS shortest path |
| 9 | LC 863 - All Nodes Distance K in Tree | Medium | BFS + parent map |
| 10 | LC 1293 - Shortest Path in Grid with Obstacles | Hard | BFS with state |

---

## 8. Edge Cases Checklist

- Empty graph / no edges
- Single node
- Disconnected components (run BFS/DFS from every unvisited node)
- Cycles (need visited set to avoid infinite loops)
- Self-loops
- Very large graphs (use iterative DFS to avoid stack overflow)
- Grid problems: single row, single column, all same values

---

## Interview Insights (From Real Interviews)

- BFS = shortest path in unweighted graphs. DFS = connectivity, paths, cycles
- Union-Find is faster than BFS/DFS for connected components: O(α(n)) ≈ O(1)
- Kahn's algorithm for topological sort: track in-degree, process nodes with in-degree 0 first
- Multi-source BFS: push ALL starting nodes into queue at the start (not just one) — used for "Rotting Oranges" pattern
- Graph on grid: 4-directional BFS/DFS using `dx, dy = [0,0,1,-1], [1,-1,0,0]`

### Common Mistakes Checklist
- Forgetting to mark visited BEFORE pushing to queue (leads to infinite loops)
- Using DFS for "minimum steps" problems (use BFS!)
- Not handling disconnected graphs (need to visit all nodes, not just from node 0)
- Dijkstra with negative edge weights (use Bellman-Ford instead)
