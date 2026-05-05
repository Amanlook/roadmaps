# Binary Trees

## Terminology

```
            1          ← root (no parent)
           / \
          2   3        ← children of 1; 2 is left child, 3 is right child
         / \   \
        4   5   6      ← leaves: 4, 5, 6 (no children)
       /
      7

  Depth of node 5: 2  (edges from root to node)
  Height of tree:  3  (edges from root to deepest leaf, root→2→4→7)
  Size: 7 nodes
  Node 2 is parent of 4 and 5
  Nodes 4 and 5 are siblings
```

---

## Types of Binary Trees

```
FULL                   COMPLETE               PERFECT              BALANCED
Every node has         All levels full         All internal nodes    Height of left &
0 or 2 children        except last, which      have 2 children,     right subtrees
                       fills left to right     all leaves same       differ by ≤ 1
                                               level

      1                    1                    1                    1
     / \                 / \                  / \                  / \
    2   3               2   3                2   3                2   3
   / \                 / \ /                / \ / \              /
  4   5               4  5 6              4  5 6  7            4
```

| Type | Property | Node Count |
|---|---|---|
| Full | 0 or 2 children | n is odd |
| Complete | All levels full except last (left-filled) | Used in heaps |
| Perfect | All leaves same depth, all internal nodes have 2 children | n = 2^(h+1) - 1 |
| Balanced | Height = O(log n) | Ensures efficient operations |

---

## Tree Node Definition

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

---

## Traversals

Given this tree:
```
        1
       / \
      2   3
     / \   \
    4   5   6
```

### Inorder (Left → Root → Right)

```
Visit order: 4 → 2 → 5 → 1 → 3 → 6

Step-by-step:
  go left from 1 → go left from 2 → visit 4 (leaf)
  ↑ back to 2 → visit 2
  go right from 2 → visit 5 (leaf)
  ↑ back to 1 → visit 1
  go right from 1 → visit 3
  go right from 3 → visit 6

Result: [4, 2, 5, 1, 3, 6]
```

```python
def inorder(root: TreeNode) -> list[int]:
    if not root:
        return []
    return inorder(root.left) + [root.val] + inorder(root.right)

# Iterative with explicit stack
def inorder_iterative(root: TreeNode) -> list[int]:
    result, stack = [], []
    current = root
    while current or stack:
        while current:           # go as far left as possible
            stack.append(current)
            current = current.left
        current = stack.pop()    # visit node
        result.append(current.val)
        current = current.right  # then go right
    return result
```

### Preorder (Root → Left → Right)

```
Visit order: 1 → 2 → 4 → 5 → 3 → 6
Result: [1, 2, 4, 5, 1, 3, 6]
```

```python
def preorder(root: TreeNode) -> list[int]:
    if not root:
        return []
    return [root.val] + preorder(root.left) + preorder(root.right)
```

### Postorder (Left → Right → Root)

```
Visit order: 4 → 5 → 2 → 6 → 3 → 1
Result: [4, 5, 2, 6, 3, 1]
```

```python
def postorder(root: TreeNode) -> list[int]:
    if not root:
        return []
    return postorder(root.left) + postorder(root.right) + [root.val]
```

### Level-Order (BFS)

```
Level 0: [1]
Level 1: [2, 3]
Level 2: [4, 5, 6]

Queue trace:
  queue: [1]         → process 1, add 2,3
  queue: [2, 3]      → process 2, add 4,5; process 3, add 6
  queue: [4, 5, 6]   → process 4,5,6 (leaves, add nothing)

Result: [[1], [2, 3], [4, 5, 6]]
```

```python
from collections import deque

def level_order(root: TreeNode) -> list[list[int]]:
    if not root:
        return []
    result = []
    queue = deque([root])
    while queue:
        level = []
        for _ in range(len(queue)):  # process entire level
            node = queue.popleft()
            level.append(node.val)
            if node.left:  queue.append(node.left)
            if node.right: queue.append(node.right)
        result.append(level)
    return result
```

---

## DFS vs BFS on Trees

| Aspect | DFS (inorder/pre/post) | BFS (level-order) |
|---|---|---|
| Data structure | Recursion stack / explicit stack | Queue |
| Space | O(h) where h = height | O(w) where w = max width |
| Best for | Path problems, BST operations | Level-by-level processing, shortest path |
| Skewed tree | O(n) space | O(1) space |
| Perfect tree | O(log n) space | O(n/2) = O(n) space |

---

## Solved Examples

### Example 1: Maximum Depth (LC 104)

```
        3
       / \
      9  20
         / \
        15  7

Max depth = 3 (root → 20 → 15 or root → 20 → 7)
```

```python
def max_depth(root: TreeNode) -> int:
    """
    O(n) time — visit every node once
    O(h) space — recursion stack, h = height
    """
    if not root:
        return 0
    return 1 + max(max_depth(root.left), max_depth(root.right))
```

**Trace:**
```
max_depth(3) = 1 + max(max_depth(9), max_depth(20))
  max_depth(9) = 1 + max(0, 0) = 1
  max_depth(20) = 1 + max(max_depth(15), max_depth(7))
    max_depth(15) = 1
    max_depth(7) = 1
  max_depth(20) = 1 + max(1, 1) = 2
max_depth(3) = 1 + max(1, 2) = 3
```

---

### Example 2: Invert Binary Tree (LC 226)

```
Input:       Output:
    4            4
   / \          / \
  2   7   →   7   2
 / \ / \     / \ / \
1  3 6  9   9  6 3  1
```

```python
def invert_tree(root: TreeNode) -> TreeNode:
    """
    O(n) time, O(h) space
    """
    if not root:
        return None
    # Swap left and right children
    root.left, root.right = root.right, root.left
    # Recursively invert subtrees
    invert_tree(root.left)
    invert_tree(root.right)
    return root
```

---

### Example 3: Level Order Traversal (LC 102)

See the level-order section above for the full solution. Here's a DFS alternative:

```python
def level_order_dfs(root: TreeNode) -> list[list[int]]:
    """
    DFS approach — track depth, append to correct level.
    O(n) time, O(h) space
    """
    result = []

    def dfs(node: TreeNode, depth: int):
        if not node:
            return
        if depth == len(result):
            result.append([])       # new level
        result[depth].append(node.val)
        dfs(node.left, depth + 1)
        dfs(node.right, depth + 1)

    dfs(root, 0)
    return result
```

---

### Example 4: Lowest Common Ancestor (LC 236)

```
        3
       / \
      5   1
     / \ / \
    6  2 0  8
      / \
     7   4

LCA(5, 1) = 3   (one in left subtree, one in right)
LCA(5, 4) = 5   (5 is ancestor of 4)
```

```python
def lowest_common_ancestor(root: TreeNode, p: TreeNode, q: TreeNode) -> TreeNode:
    """
    O(n) time, O(h) space

    Key insight: if p and q are in different subtrees, current node is LCA.
    If both in same subtree, recurse into that subtree.
    """
    if not root or root == p or root == q:
        return root

    left = lowest_common_ancestor(root.left, p, q)
    right = lowest_common_ancestor(root.right, p, q)

    if left and right:
        return root    # p and q in different subtrees → root is LCA
    return left or right  # both in one subtree
```

**Trace for LCA(5, 1):**
```
lca(3, 5, 1)
  left = lca(5, 5, 1) → returns 5 (root == p)
  right = lca(1, 5, 1) → returns 1 (root == q)
  left AND right both non-null → return 3 ✓
```

---

### Example 5: Serialize and Deserialize Binary Tree (LC 297)

```
Tree:       1
           / \
          2   3
             / \
            4   5

Serialized: "1,2,null,null,3,4,null,null,5,null,null"
             (preorder with null markers)
```

```python
class Codec:
    def serialize(self, root: TreeNode) -> str:
        """Preorder traversal with 'null' for missing nodes. O(n) time/space."""
        result = []

        def dfs(node):
            if not node:
                result.append("null")
                return
            result.append(str(node.val))
            dfs(node.left)
            dfs(node.right)

        dfs(root)
        return ",".join(result)

    def deserialize(self, data: str) -> TreeNode:
        """Reconstruct from preorder sequence. O(n) time/space."""
        tokens = iter(data.split(","))

        def dfs():
            val = next(tokens)
            if val == "null":
                return None
            node = TreeNode(int(val))
            node.left = dfs()
            node.right = dfs()
            return node

        return dfs()
```

---

## Edge Cases

- **Empty tree** (`root is None`) — always handle as base case
- **Single node** — it is both root and leaf; depth = 1 (or 0 depending on definition)
- **Skewed tree** (all left or all right) — degenerates to a linked list, height = n
- **Very deep tree** — may cause stack overflow with recursion; use iterative approach
- **Duplicate values** — tree structure depends on insertion order, not just values

---

## Complexity Reference

| Operation | Time | Space |
|---|---|---|
| Any traversal | O(n) | O(h) recursive / O(w) BFS |
| Max depth | O(n) | O(h) |
| Invert tree | O(n) | O(h) |
| LCA | O(n) | O(h) |
| Serialize/Deserialize | O(n) | O(n) |
| Search (unbalanced) | O(n) | O(h) |
| Search (balanced) | O(log n) | O(log n) |

Where h = height (log n for balanced, n for skewed), w = max width (up to n/2 for perfect tree).

---

## Real-World Uses

- **DOM tree** — HTML document structure
- **File systems** — directory hierarchy
- **Expression trees** — compilers parse `(a + b) * c` into a tree
- **Decision trees** — machine learning classification
- **Huffman coding** — data compression
- **Database indexes** — B-trees, B+ trees

---

## Practice Problems

| # | Problem | Difficulty | Key Concept |
|---|---|---|---|
| 1 | Same Tree (LC 100) | Easy | Simultaneous recursion on two trees |
| 2 | Symmetric Tree (LC 101) | Easy | Mirror comparison |
| 3 | Path Sum (LC 112) | Easy | DFS with running sum |
| 4 | Count Complete Tree Nodes (LC 222) | Medium | O(log^2 n) using complete tree property |
| 5 | Binary Tree Right Side View (LC 199) | Medium | Level-order, take last per level |
| 6 | Flatten Binary Tree to Linked List (LC 114) | Medium | Preorder rearrangement |
| 7 | Construct from Preorder and Inorder (LC 105) | Medium | Divide and conquer reconstruction |
| 8 | Binary Tree Max Path Sum (LC 124) | Hard | DFS, track max through each node |
| 9 | Vertical Order Traversal (LC 987) | Hard | BFS + column tracking |
| 10 | Binary Tree Cameras (LC 968) | Hard | Greedy DFS on tree |

---

## Interview Insights (From Real Interviews)

- "Global variable" pattern: use `self.result` or nonlocal to track answer across recursive calls
- Most tree problems are solved by thinking about what each node needs to return to its parent
- Ask yourself: does this need the return value going UP (post-order) or the passed value going DOWN (pre-order)?
- DFS on tree: O(n) time, O(h) space where h = height. In worst case (skewed), O(n) space
- Confusing BST and BT problems — BST has ordering property, BT is general
- For path sum problems: not resetting state when backtracking
- LCA: checking only left/right independently instead of considering node as ancestor
