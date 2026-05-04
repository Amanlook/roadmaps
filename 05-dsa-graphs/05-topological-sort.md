# Topological Sort & Cycle Detection

## 1. Topological Sort

A **linear ordering** of vertices in a DAG such that for every edge u->v, u comes before v. Only possible if the graph has **no cycles**.

```
Graph:                    Valid topological orders:
  5 ---> 0 <--- 4          5, 4, 2, 3, 1, 0
  |             |           4, 5, 2, 3, 1, 0
  v             v           5, 2, 3, 4, 1, 0
  2 ---> 3 ---> 1           (multiple valid orderings exist)
```

Use cases: build systems, course scheduling, dependency resolution, task ordering.

---

## 2. Kahn's Algorithm (BFS-based)

### Idea
1. Compute in-degree of all nodes
2. Add all nodes with in-degree 0 to queue
3. Pop from queue, reduce in-degree of neighbors, add new zero-in-degree nodes
4. If all nodes processed, valid ordering exists (no cycle)

### ASCII Trace

```
Graph: 0->1, 0->2, 1->3, 2->3
  0 ---> 1
  |      |
  v      v
  2 ---> 3

In-degrees: {0:0, 1:1, 2:1, 3:2}

Step 1: queue=[0] (in-degree 0)         order=[]
Step 2: pop 0, decrement 1,2            order=[0]
        in-degrees: {1:0, 2:0, 3:2}
        queue=[1, 2]
Step 3: pop 1, decrement 3              order=[0,1]
        in-degrees: {2:0, 3:1}
        queue=[2]
Step 4: pop 2, decrement 3              order=[0,1,2]
        in-degrees: {3:0}
        queue=[3]
Step 5: pop 3                           order=[0,1,2,3]
        queue=[]

All 4 nodes processed -> valid topological order: [0,1,2,3]
```

### With a Cycle

```
Graph: 0->1, 1->2, 2->0
  0 ---> 1
  ^      |
  |      v
  +------2

In-degrees: {0:1, 1:1, 2:1}
No node has in-degree 0 -> queue starts empty -> processed=0 < 3
-> Cycle detected!
```

### Template Code

```python
from collections import deque, defaultdict

def topological_sort_kahn(n, edges):
    """
    Kahn's algorithm (BFS-based topological sort).
    
    Args:
        n: number of nodes (0-indexed)
        edges: list of [u, v] meaning u -> v
    
    Returns:
        Topological order, or empty list if cycle exists.
    
    Time: O(V + E)  Space: O(V + E)
    """
    graph = defaultdict(list)
    in_degree = [0] * n
    
    for u, v in edges:
        graph[u].append(v)
        in_degree[v] += 1
    
    queue = deque([i for i in range(n) if in_degree[i] == 0])
    order = []
    
    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    
    if len(order) != n:
        return []  # cycle detected
    return order
```

---

## 3. DFS-based Topological Sort

### Idea
Run DFS. When a node is fully processed (all descendants visited), add it to the result. Reverse the result at the end.

### ASCII Trace

```
Graph: 0->1, 0->2, 1->3, 2->3
  0 ---> 1
  |      |
  v      v
  2 ---> 3

DFS from 0:
  visit(0)
    visit(1)
      visit(3) -> no unvisited neighbors -> post_order: [3]
    -> post_order: [3, 1]
    visit(2)
      3 already visited -> post_order: [3, 1, 2]
  -> post_order: [3, 1, 2, 0]

Reverse: [0, 2, 1, 3]  <- valid topological order
```

### Template Code

```python
from collections import defaultdict

def topological_sort_dfs(n, edges):
    """
    DFS-based topological sort.
    Uses 3-color marking for cycle detection.
    
    Colors: 0=white(unvisited), 1=gray(in progress), 2=black(done)
    
    Time: O(V + E)  Space: O(V + E)
    """
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
    
    color = [0] * n  # 0=unvisited, 1=in-progress, 2=done
    order = []
    has_cycle = False
    
    def dfs(node):
        nonlocal has_cycle
        if has_cycle:
            return
        color[node] = 1  # mark in-progress
        for neighbor in graph[node]:
            if color[neighbor] == 1:  # back edge -> cycle
                has_cycle = True
                return
            if color[neighbor] == 0:
                dfs(neighbor)
        color[node] = 2  # mark done
        order.append(node)
    
    for i in range(n):
        if color[i] == 0:
            dfs(i)
    
    if has_cycle:
        return []
    return order[::-1]  # reverse post-order
```

---

## 4. Cycle Detection Summary

### Directed Graph

| Method | How |
|--------|-----|
| Kahn's (BFS) | If processed nodes < total nodes, cycle exists |
| DFS 3-color | If we visit a gray (in-progress) node, cycle exists |

### Undirected Graph

```python
def has_cycle_undirected(n, edges):
    """DFS with parent tracking. If we reach a visited node that isn't our parent, cycle."""
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    
    visited = set()
    
    def dfs(node, parent):
        visited.add(node)
        for neighbor in graph[node]:
            if neighbor == parent:
                continue
            if neighbor in visited:
                return True  # cycle
            if dfs(neighbor, node):
                return True
        return False
    
    for i in range(n):
        if i not in visited:
            if dfs(i, -1):
                return True
    return False
```

---

## 5. Solved Examples

### Example 1: Course Schedule (LC 207)

Can you finish all courses? (Cycle detection in prerequisite graph.)

```python
def canFinish(numCourses: int, prerequisites: list[list[int]]) -> bool:
    """
    If the prerequisite graph has a cycle, impossible to finish all courses.
    Use Kahn's: if we can topologically sort all nodes, no cycle.
    
    Time: O(V + E)  Space: O(V + E)
    """
    graph = defaultdict(list)
    in_degree = [0] * numCourses
    
    for course, prereq in prerequisites:
        graph[prereq].append(course)
        in_degree[course] += 1
    
    queue = deque([i for i in range(numCourses) if in_degree[i] == 0])
    count = 0
    
    while queue:
        node = queue.popleft()
        count += 1
        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    
    return count == numCourses
```

---

### Example 2: Course Schedule II (LC 210)

Return a valid course order, or empty if impossible.

```
numCourses=4, prerequisites=[[1,0],[2,0],[3,1],[3,2]]

Graph:
  0 ---> 1 ---> 3
  |             ^
  v             |
  2 ------------+

Kahn's trace:
  in_degree: [0, 1, 1, 2]
  queue: [0]
  
  Pop 0 -> order=[0], decrement 1,2 -> in_degree: [0,0,0,2], queue=[1,2]
  Pop 1 -> order=[0,1], decrement 3 -> in_degree: [0,0,0,1], queue=[2]
  Pop 2 -> order=[0,1,2], decrement 3 -> in_degree: [0,0,0,0], queue=[3]
  Pop 3 -> order=[0,1,2,3]
  
  Answer: [0,1,2,3]
```

```python
def findOrder(numCourses: int, prerequisites: list[list[int]]) -> list[int]:
    """
    Topological sort via Kahn's. Return order or [] if cycle.
    Time: O(V + E)  Space: O(V + E)
    """
    graph = defaultdict(list)
    in_degree = [0] * numCourses
    
    for course, prereq in prerequisites:
        graph[prereq].append(course)
        in_degree[course] += 1
    
    queue = deque([i for i in range(numCourses) if in_degree[i] == 0])
    order = []
    
    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    
    return order if len(order) == numCourses else []
```

---

### Example 3: Alien Dictionary (LC 269)

Given sorted words in an alien language, derive the character ordering.

```
words = ["wrt", "wrf", "er", "ett", "rftt"]

Compare adjacent words to extract ordering rules:
  "wrt" vs "wrf" -> t before f  (first diff at index 2)
  "wrf" vs "er"  -> w before e
  "er"  vs "ett" -> r before t
  "ett" vs "rftt"-> e before r

Edges: t->f, w->e, r->t, e->r

Graph:
  w -> e -> r -> t -> f

Topological sort: "wertf"
```

```python
def alienOrder(words: list[str]) -> str:
    """
    1. Extract ordering rules by comparing adjacent words.
    2. Topological sort the character graph.
    3. If cycle, return "". If ambiguous, any valid order.
    
    Time: O(C) where C = total chars across all words
    Space: O(1) since alphabet is bounded (26 letters)
    """
    # Build adjacency list and in-degree for all characters
    graph = defaultdict(set)
    in_degree = {c: 0 for word in words for c in word}
    
    # Compare adjacent words
    for i in range(len(words) - 1):
        w1, w2 = words[i], words[i + 1]
        min_len = min(len(w1), len(w2))
        
        # Edge case: "abc" before "ab" is invalid
        if len(w1) > len(w2) and w1[:min_len] == w2[:min_len]:
            return ""
        
        for j in range(min_len):
            if w1[j] != w2[j]:
                if w2[j] not in graph[w1[j]]:
                    graph[w1[j]].add(w2[j])
                    in_degree[w2[j]] += 1
                break  # only first difference matters
    
    # Kahn's topological sort
    queue = deque([c for c in in_degree if in_degree[c] == 0])
    order = []
    
    while queue:
        c = queue.popleft()
        order.append(c)
        for neighbor in graph[c]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    
    if len(order) != len(in_degree):
        return ""  # cycle
    return ''.join(order)
```

---

## 6. Kahn's vs DFS Topological Sort

| Aspect | Kahn's (BFS) | DFS |
|--------|-------------|-----|
| Cycle detection | Check if processed < n | Check for back edges (gray nodes) |
| Implementation | In-degree array + queue | Recursion + post-order reversal |
| Level information | Easy to track "layers" | Not natural |
| Parallel scheduling | Natural (each level = parallel batch) | Not natural |
| Interview preference | More common, easier to reason about | Also common |

---

## 7. Practice Problems

| # | Problem | Difficulty | Key Concept |
|---|---------|-----------|-------------|
| 1 | LC 207 - Course Schedule | Medium | Cycle detection |
| 2 | LC 210 - Course Schedule II | Medium | Topological order |
| 3 | LC 269 - Alien Dictionary | Hard | Build graph from constraints |
| 4 | LC 310 - Minimum Height Trees | Medium | Topological peeling |
| 5 | LC 802 - Find Eventual Safe States | Medium | Reverse topo / cycle detection |
| 6 | LC 1136 - Parallel Courses | Medium | Topo sort + level counting |

---

## 8. Edge Cases

- **No edges**: any permutation is a valid topological order
- **Single node**: trivially `[0]`
- **All nodes in one chain**: only one valid order
- **Disconnected DAG**: multiple valid orderings, all components independent
- **Self-loop**: always a cycle -> impossible
- **Alien Dictionary**: prefix conflict ("abc" before "ab") -> invalid input
