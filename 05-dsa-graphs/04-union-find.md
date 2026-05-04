# Union-Find (Disjoint Set Union)

## 1. Concept

Union-Find tracks a collection of disjoint sets. Supports two operations:
- **Find(x)**: which set does x belong to? (returns representative/root)
- **Union(x, y)**: merge the sets containing x and y

```
Initial: each element is its own set
  {0} {1} {2} {3} {4}

Union(0, 1):
  {0, 1} {2} {3} {4}
  
Union(2, 3):
  {0, 1} {2, 3} {4}

Union(1, 3):
  {0, 1, 2, 3} {4}

Find(0) == Find(3)?  Yes (same set)
Find(0) == Find(4)?  No  (different sets)
```

### Internal Tree Representation

```
After Union(0,1), Union(2,3), Union(1,3):

Without optimization:     With path compression:
      0                       0
     / \                    / | \ \
    1   2                  1  2  3  (flat)
        |
        3

Find(3): walk up to root 0    Find(3): directly returns 0
```

---

## 2. Template Code

```python
class UnionFind:
    """
    Union-Find with path compression and union by rank.
    
    Time per operation: O(α(n)) ≈ O(1) amortized
    Space: O(n)
    """
    def __init__(self, n):
        self.parent = list(range(n))  # each node is its own parent
        self.rank = [0] * n           # tree height upper bound
        self.count = n                # number of connected components
    
    def find(self, x):
        """Find root of x with path compression."""
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # compress
        return self.parent[x]
    
    def union(self, x, y):
        """
        Merge sets containing x and y. Returns False if already same set.
        Uses union by rank to keep trees balanced.
        """
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False  # already connected
        # Attach smaller tree under larger tree
        if self.rank[rx] < self.rank[ry]:
            rx, ry = ry, rx
        self.parent[ry] = rx
        if self.rank[rx] == self.rank[ry]:
            self.rank[rx] += 1
        self.count -= 1
        return True
    
    def connected(self, x, y):
        return self.find(x) == self.find(y)
```

### Path Compression Trace

```
Before find(4):          After find(4):
    0                       0
    |                     / | \
    1                    1  2  4
    |
    2
    |
    4

find(4) -> find(2) -> find(1) -> find(0) -> returns 0
Then: parent[4]=0, parent[2]=0, parent[1]=0  (all point to root)
```

### Union by Rank Trace

```
Union(0,1): rank[0]=0, rank[1]=0 -> attach 1 under 0, rank[0]=1
    0          
    |          
    1          

Union(2,3): rank[2]=0, rank[3]=0 -> attach 3 under 2, rank[2]=1
    2
    |
    3

Union(0,2): rank[0]=1, rank[2]=1 -> attach 2 under 0, rank[0]=2
    0
   / \
  1   2
      |
      3
```

---

## 3. Complexity

| Operation | Naive | With rank only | With rank + path compression |
|-----------|-------|---------------|------------------------------|
| Find | O(n) | O(log n) | O(α(n)) ≈ O(1) |
| Union | O(n) | O(log n) | O(α(n)) ≈ O(1) |

α(n) = inverse Ackermann function, effectively constant for all practical inputs.

---

## 4. Solved Examples

### Example 1: Number of Connected Components (LC 323)

Given n nodes and undirected edges, find number of connected components.

```
n=5, edges=[[0,1],[1,2],[3,4]]

Initial: {0} {1} {2} {3} {4}   count=5
Union(0,1): {0,1} {2} {3} {4}  count=4
Union(1,2): {0,1,2} {3} {4}    count=3
Union(3,4): {0,1,2} {3,4}      count=2

Answer: 2
```

```python
def countComponents(n: int, edges: list[list[int]]) -> int:
    """
    Union all edges, return remaining component count.
    Time: O(E * α(V))  Space: O(V)
    """
    uf = UnionFind(n)
    for u, v in edges:
        uf.union(u, v)
    return uf.count
```

---

### Example 2: Redundant Connection (LC 684)

Find the edge that, when removed, makes the graph a tree. Return the last such edge.

```
edges = [[1,2],[1,3],[2,3]]

Graph:
  1 --- 2
   \   /
    \ /
     3

Process edges:
  Union(1,2): OK, different components
  Union(1,3): OK, different components
  Union(2,3): 2 and 3 already connected! -> This is the redundant edge

Answer: [2, 3]
```

```python
def findRedundantConnection(edges: list[list[int]]) -> list[int]:
    """
    The edge that connects two already-connected nodes creates a cycle.
    That's the redundant edge. Return the last one found.
    
    Time: O(E * α(V))  Space: O(V)
    """
    n = len(edges)
    uf = UnionFind(n + 1)  # 1-indexed nodes
    
    for u, v in edges:
        if not uf.union(u, v):  # already connected -> redundant
            return [u, v]
    
    return []
```

---

### Example 3: Accounts Merge (LC 721)

Merge accounts that share emails. Each account = [name, email1, email2, ...].

```
accounts = [
  ["John", "j1@", "j2@"],    # account 0
  ["John", "j3@"],           # account 1
  ["John", "j1@", "j4@"],    # account 2
  ["Mary", "m1@"]            # account 3
]

j1@ appears in accounts 0 and 2 -> merge them.
Result:
  ["John", "j1@", "j2@", "j4@"]   (merged 0+2)
  ["John", "j3@"]
  ["Mary", "m1@"]
```

```python
from collections import defaultdict

def accountsMerge(accounts: list[list[str]]) -> list[list[str]]:
    """
    1. Map each email to an ID.
    2. Union emails within same account.
    3. Group emails by root, sort, prepend name.
    
    Time: O(N * α(N) + N log N) where N = total emails
    Space: O(N)
    """
    email_to_id = {}
    email_to_name = {}
    uid = 0
    
    # Assign IDs to emails
    for account in accounts:
        name = account[0]
        for email in account[1:]:
            if email not in email_to_id:
                email_to_id[email] = uid
                uid += 1
            email_to_name[email] = name
    
    uf = UnionFind(uid)
    
    # Union all emails in the same account
    for account in accounts:
        first_id = email_to_id[account[1]]
        for email in account[2:]:
            uf.union(first_id, email_to_id[email])
    
    # Group emails by root
    groups = defaultdict(list)
    for email, eid in email_to_id.items():
        groups[uf.find(eid)].append(email)
    
    # Format result
    result = []
    for root, emails in groups.items():
        emails.sort()
        name = email_to_name[emails[0]]
        result.append([name] + emails)
    
    return result
```

---

### Example 4: Smallest String With Swaps (LC 1202)

Given a string and pairs of indices that can be swapped (unlimited times), return lexicographically smallest string.

```
s = "dcab", pairs = [[0,3],[1,2]]

Union(0,3): indices {0,3} can be rearranged
Union(1,2): indices {1,2} can be rearranged

Group {0,3}: chars 'd','b' -> sorted: 'b','d' -> positions 0,3
Group {1,2}: chars 'c','a' -> sorted: 'a','c' -> positions 1,2

Result: "bacd"
```

```python
from collections import defaultdict

def smallestStringWithSwaps(s: str, pairs: list[list[int]]) -> str:
    """
    Connected indices can be freely rearranged (transitive swaps).
    Group by component, sort chars within each group, place back.
    
    Time: O(N log N)  Space: O(N)
    """
    n = len(s)
    uf = UnionFind(n)
    
    for i, j in pairs:
        uf.union(i, j)
    
    # Group indices by component root
    groups = defaultdict(list)
    for i in range(n):
        groups[uf.find(i)].append(i)
    
    # Sort characters within each group and assign back
    result = list(s)
    for indices in groups.values():
        chars = sorted(result[i] for i in indices)
        for i, idx in enumerate(sorted(indices)):
            result[idx] = chars[i]
    
    return ''.join(result)
```

---

## 5. When to Use Union-Find

- **Connected components** in undirected graph
- **Cycle detection** in undirected graph (if union returns False, cycle found)
- **Dynamic connectivity** - process edges one by one, query connectivity
- **Kruskal's MST** - process edges in weight order, skip if creates cycle
- **Grouping/merging** equivalent items (accounts, synonyms)
- **Percolation** problems

Union-Find vs BFS/DFS for components:
- Union-Find: better when edges arrive **incrementally** (online)
- BFS/DFS: better when you have the full graph and need traversal order

---

## 6. Variations

### Union-Find with Weighted Edges (for relative relationships)
```python
class WeightedUnionFind:
    """Tracks relative weights between elements and their roots."""
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n
        self.weight = [0.0] * n  # weight[x] = ratio from x to parent[x]
    
    def find(self, x):
        if self.parent[x] != x:
            root = self.find(self.parent[x])
            self.weight[x] *= self.weight[self.parent[x]]
            self.parent[x] = root
        return self.parent[x]
```

---

## 7. Practice Problems

| # | Problem | Difficulty | Key Concept |
|---|---------|-----------|-------------|
| 1 | LC 323 - Number of Connected Components | Medium | Basic UF |
| 2 | LC 684 - Redundant Connection | Medium | Cycle detection |
| 3 | LC 721 - Accounts Merge | Medium | Grouping + merging |
| 4 | LC 1202 - Smallest String With Swaps | Medium | Component grouping |
| 5 | LC 547 - Number of Provinces | Medium | Basic UF |
| 6 | LC 399 - Evaluate Division | Medium | Weighted UF |
| 7 | LC 839 - Similar String Groups | Hard | Pairwise union |
| 8 | LC 1319 - Number of Operations to Make Network Connected | Medium | Components counting |

---

## 8. Edge Cases

- Single element (already its own component)
- All elements in one component
- No edges (n components)
- Duplicate edges (union returns False, no harm)
- Self-loops (union(x, x) returns False)
- 1-indexed vs 0-indexed nodes
