# Graph Basics: Terminology, Types, and Representations

## 1. What Is a Graph?

A graph G = (V, E) consists of:
- **V** (vertices/nodes): the entities
- **E** (edges/arcs): connections between entities

```
  A --- B        A ---> B
  |     |        |      ^
  |     |        v      |
  C --- D        C ---> D

 Undirected       Directed
```

---

## 2. Core Terminology

| Term | Meaning |
|------|---------|
| **Vertex (Node)** | A point in the graph |
| **Edge (Arc)** | A connection between two vertices |
| **Degree** | Number of edges incident to a vertex |
| **In-degree** | (Directed) Number of incoming edges |
| **Out-degree** | (Directed) Number of outgoing edges |
| **Path** | Sequence of vertices connected by edges |
| **Cycle** | Path that starts and ends at the same vertex |
| **Connected** | Every vertex reachable from every other (undirected) |
| **Strongly Connected** | Every vertex reachable from every other (directed) |
| **Component** | Maximal connected subgraph |
| **Weighted** | Edges carry a cost/weight |
| **Dense graph** | E close to V^2 |
| **Sparse graph** | E close to V |

---

## 3. Types of Graphs

### 3a. Undirected Graph
Edges have no direction. If A-B exists, you can go A->B and B->A.

```
    0 --- 1
    |   / |
    |  /  |
    2 --- 3
```

### 3b. Directed Graph (Digraph)
Each edge has a direction.

```
    0 ---> 1
    |      ^
    v      |
    2 ---> 3
```

### 3c. Weighted Graph
Edges carry numerical weights.

```
    0 --5-- 1
    |       |
    2       3
    |       |
    0 --1-- 4
         (weights on edges)
```

### 3d. Directed Acyclic Graph (DAG)
A directed graph with **no cycles**. Critical for topological sort, scheduling, dependency resolution.

```
    0 ---> 1 ---> 3
    |             ^
    v             |
    2 ------------+
    
    (No way to follow edges and return to start)
```

### 3e. Tree
A connected, acyclic undirected graph. |E| = |V| - 1.

### 3f. Bipartite Graph
Vertices split into two sets; edges only go between sets.

```
  Set A    Set B
    0 ------ 3
    1 ------ 4
    2 ------ 5
```

---

## 4. Graph Representations

### 4a. Adjacency Matrix

A 2D array where `matrix[i][j] = 1` (or weight) if edge i->j exists.

```
Graph:                  Adjacency Matrix:
    0 --- 1               0  1  2  3
    |   / |           0 [ 0  1  1  0 ]
    |  /  |           1 [ 1  0  1  1 ]
    2 --- 3           2 [ 1  1  0  1 ]
                      3 [ 0  1  1  0 ]
```

**Properties:**
- Space: O(V^2)
- Check edge exists: O(1)
- Find all neighbors: O(V)
- Add edge: O(1)
- Best for: dense graphs, quick edge lookups

```python
# Build adjacency matrix (undirected, unweighted)
def build_adj_matrix(n: int, edges: list[list[int]]) -> list[list[int]]:
    matrix = [[0] * n for _ in range(n)]
    for u, v in edges:
        matrix[u][v] = 1
        matrix[v][u] = 1  # remove for directed
    return matrix

# Weighted version
def build_weighted_matrix(n: int, edges: list[list[int]]) -> list[list[int]]:
    INF = float('inf')
    matrix = [[INF] * n for _ in range(n)]
    for i in range(n):
        matrix[i][i] = 0
    for u, v, w in edges:
        matrix[u][v] = w
        matrix[v][u] = w  # remove for directed
    return matrix
```

### 4b. Adjacency List

Each vertex stores a list of its neighbors.

```
Graph:                  Adjacency List:
    0 --- 1             0: [1, 2]
    |   / |             1: [0, 2, 3]
    |  /  |             2: [0, 1, 3]
    2 --- 3             3: [1, 2]
```

**Properties:**
- Space: O(V + E)
- Check edge exists: O(degree)
- Find all neighbors: O(degree)
- Add edge: O(1)
- Best for: sparse graphs (most real-world graphs), traversals

```python
from collections import defaultdict

# Method 1: defaultdict
def build_adj_list_defaultdict(edges: list[list[int]]) -> dict:
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)  # remove for directed
    return graph

# Method 2: dict with fixed vertex set
def build_adj_list(n: int, edges: list[list[int]]) -> list[list[int]]:
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)  # remove for directed
    return graph

# Method 3: Weighted adjacency list
def build_weighted_adj_list(n: int, edges: list[list[int]]) -> list[list[tuple]]:
    graph = [[] for _ in range(n)]
    for u, v, w in edges:
        graph[u].append((v, w))
        graph[v].append((u, w))  # remove for directed
    return graph
```

### 4c. Edge List

Simply store all edges. Useful for Union-Find algorithms.

```python
edges = [(0, 1), (0, 2), (1, 2), (1, 3), (2, 3)]

# Weighted
weighted_edges = [(0, 1, 5), (0, 2, 3), (1, 3, 2)]
```

---

## 5. When to Use Which Representation

| Criteria | Adjacency Matrix | Adjacency List |
|----------|------------------|----------------|
| Dense graph (E ~ V^2) | Yes | No |
| Sparse graph (E ~ V) | No | **Yes** |
| Check if edge exists | **O(1)** | O(degree) |
| Iterate neighbors | O(V) | **O(degree)** |
| Space | O(V^2) | **O(V+E)** |
| BFS/DFS traversal | OK | **Better** |
| Floyd-Warshall | **Yes** | No |
| Most interview problems | Rarely | **Almost always** |

**Rule of thumb:** Use adjacency list unless you specifically need O(1) edge lookup or the graph is dense.

---

## 6. Building Graphs from Common Input Formats

### From edge list (most common in interviews)
```python
def build_graph(n, edges, directed=False):
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        if not directed:
            graph[v].append(u)
    return graph

# Example: n=4, edges=[[0,1],[1,2],[2,3]]
# graph = {0:[1], 1:[0,2], 2:[1,3], 3:[2]}
```

### From 2D grid (islands, mazes)
```python
def grid_to_graph(grid):
    """Treat each cell as a node, 4-directional neighbors as edges."""
    rows, cols = len(grid), len(grid[0])
    directions = [(0,1),(0,-1),(1,0),(-1,0)]
    
    def neighbors(r, c):
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols:
                yield nr, nc
    
    return neighbors  # use as: for nr, nc in neighbors(r, c)
```

### From prerequisite pairs (course schedule style)
```python
def build_prereq_graph(num_courses, prerequisites):
    # prerequisites[i] = [course, prereq]  means prereq -> course
    graph = defaultdict(list)
    in_degree = [0] * num_courses
    for course, prereq in prerequisites:
        graph[prereq].append(course)
        in_degree[course] += 1
    return graph, in_degree
```

---

## 7. Edge Cases to Watch For

1. **Disconnected graph** - not all nodes reachable from a single source
2. **Self-loops** - edge from a node to itself
3. **Parallel/multiple edges** - more than one edge between same pair
4. **Empty graph** - no edges
5. **Single node** - V=1, E=0
6. **Node labels not 0-indexed** - may need mapping
7. **Implicit graphs** - graph is not given explicitly (e.g., word ladder, grid)

---

## 8. Complexity Reference

| Operation | Adj Matrix | Adj List |
|-----------|-----------|----------|
| Space | O(V^2) | O(V + E) |
| Add edge | O(1) | O(1) |
| Remove edge | O(1) | O(E) |
| Query edge | O(1) | O(V) |
| BFS/DFS | O(V^2) | O(V + E) |
| All neighbors | O(V) | O(degree) |
