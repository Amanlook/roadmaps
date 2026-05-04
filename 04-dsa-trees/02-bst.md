# Binary Search Trees (BST)

## The BST Property

For every node:
- All values in the **left** subtree are **less** than the node's value
- All values in the **right** subtree are **greater** than the node's value

```
        8            ✓ Valid BST
       / \
      3   10         3 < 8, 10 > 8  ✓
     / \    \
    1   6   14       1 < 3, 6 > 3, 14 > 10  ✓
       / \  /
      4  7 13        4 > 3 ∧ 4 < 6  ✓, etc.
```

**Key property:** Inorder traversal of a BST yields a **sorted** sequence.
Above tree inorder: `1, 3, 4, 6, 7, 8, 10, 13, 14`

---

## Operations

### Search — O(h)

```
Search for 6 in the BST:

        8       6 < 8 → go left
       / \
      3   10    6 > 3 → go right
     / \
    1   6  ✓    Found!
```

```python
def search(root: TreeNode, target: int) -> TreeNode:
    if not root or root.val == target:
        return root
    if target < root.val:
        return search(root.left, target)
    return search(root.right, target)
```

### Insert — O(h)

```
Insert 5 into BST:

        8       5 < 8 → left
       / \
      3   10    5 > 3 → right
     / \    \
    1   6   14  5 < 6 → left
       / \
      4   7
     \
      5  ← inserted here (new leaf)
```

```python
def insert(root: TreeNode, val: int) -> TreeNode:
    if not root:
        return TreeNode(val)
    if val < root.val:
        root.left = insert(root.left, val)
    elif val > root.val:
        root.right = insert(root.right, val)
    # if val == root.val, duplicate — skip or handle as needed
    return root
```

### Delete — O(h)

Three cases:

```
Case 1: Leaf node              Case 2: One child           Case 3: Two children
Delete 4                       Delete 10                    Delete 3

    8                              8                            8
   / \           →                / \           →              / \
  3   10                         3   14                       4   10
 / \    \                       / \  /                       / \    \
1   6   14                     1  6 13                      1   6   14
   /                              /                            / \  /
  4  ← remove                   4                            (4) 7 13
                                                      replace 3 with
                                                      inorder successor (4)
```

```python
def delete_node(root: TreeNode, key: int) -> TreeNode:
    """
    O(h) time, O(h) space
    """
    if not root:
        return None

    if key < root.val:
        root.left = delete_node(root.left, key)
    elif key > root.val:
        root.right = delete_node(root.right, key)
    else:
        # Found the node to delete
        # Case 1 & 2: zero or one child
        if not root.left:
            return root.right
        if not root.right:
            return root.left

        # Case 3: two children
        # Find inorder successor (smallest in right subtree)
        successor = root.right
        while successor.left:
            successor = successor.left
        root.val = successor.val
        root.right = delete_node(root.right, successor.val)

    return root
```

---

## Balanced BSTs Overview

An unbalanced BST degenerates to a linked list → all operations become O(n).

```
Balanced (h = log n):     Unbalanced (h = n):

        4                  1
       / \                  \
      2   6                  2
     / \ / \                  \
    1  3 5  7                  3
                                \
                                 4    ← basically a linked list
```

### AVL Tree
- Maintains balance factor (|height(left) - height(right)| ≤ 1) at every node
- Rebalances using **rotations** after insert/delete
- Strictly balanced → faster lookups than Red-Black

### Red-Black Tree
- Each node colored red or black with rules ensuring approximate balance
- Height ≤ 2 · log(n+1) — less strictly balanced than AVL
- Fewer rotations on insert/delete → faster modifications
- Used in: Python `sorted containers`, Java `TreeMap`, C++ `std::map`, Linux kernel

### When to Use
- **Interviews:** Understand the concept; you won't implement AVL/RB from scratch
- **Practice:** Use Python's `sortedcontainers.SortedList` for balanced BST behavior
- **Know:** All three operations (search, insert, delete) are **O(log n)** guaranteed

---

## Solved Examples

### Example 1: Validate BST (LC 98)

```
      5
     / \
    1   4       ← Invalid! 4 < 5 but is in right subtree...
       / \         wait, 3 < 5 too. Actually 4 is right child of 5
      3   6        but 3 < 5 → violates BST property.

Common mistake: only checking node vs parent.
Must check node against the VALID RANGE (min, max).
```

```python
def is_valid_bst(root: TreeNode) -> bool:
    """
    O(n) time, O(h) space
    Track the valid range [lo, hi] for each node.
    """
    def validate(node: TreeNode, lo: float, hi: float) -> bool:
        if not node:
            return True
        if node.val <= lo or node.val >= hi:
            return False
        return (validate(node.left, lo, node.val) and
                validate(node.right, node.val, hi))

    return validate(root, float('-inf'), float('inf'))
```

**Alternative — inorder traversal must be strictly increasing:**

```python
def is_valid_bst_inorder(root: TreeNode) -> bool:
    prev = float('-inf')

    def inorder(node):
        nonlocal prev
        if not node:
            return True
        if not inorder(node.left):
            return False
        if node.val <= prev:
            return False
        prev = node.val
        return inorder(node.right)

    return inorder(root)
```

---

### Example 2: Kth Smallest Element (LC 230)

Inorder traversal gives sorted order → kth element in inorder = kth smallest.

```
        5
       / \
      3   6
     / \
    2   4
   /
  1

Inorder: 1, 2, 3, 4, 5, 6
k=3 → answer is 3
```

```python
def kth_smallest(root: TreeNode, k: int) -> int:
    """
    O(h + k) time, O(h) space
    Stop as soon as we've visited k nodes.
    """
    stack = []
    current = root

    while current or stack:
        while current:
            stack.append(current)
            current = current.left

        current = stack.pop()
        k -= 1
        if k == 0:
            return current.val

        current = current.right
```

---

### Example 3: BST Iterator (LC 173)

Implement an iterator that returns the next smallest element in O(1) amortized time.

```python
class BSTIterator:
    """
    Uses controlled inorder traversal.
    O(1) amortized time per next(), O(h) space for the stack.
    """
    def __init__(self, root: TreeNode):
        self.stack = []
        self._push_left(root)

    def _push_left(self, node: TreeNode):
        """Push node and all its left descendants onto stack."""
        while node:
            self.stack.append(node)
            node = node.left

    def next(self) -> int:
        node = self.stack.pop()
        # If node has a right child, push its left chain
        self._push_left(node.right)
        return node.val

    def has_next(self) -> bool:
        return len(self.stack) > 0
```

**Trace:**
```
Tree:    7
        / \
       3  15
          / \
         9  20

Init: push_left(7) → stack = [7, 3]
next() → pop 3, push_left(None) → return 3, stack = [7]
next() → pop 7, push_left(15) → stack = [15, 9] → return 7
next() → pop 9, push_left(None) → return 9, stack = [15]
next() → pop 15, push_left(20) → stack = [20] → return 15
next() → pop 20 → return 20, stack = []
```

---

### Example 4: Convert Sorted Array to BST (LC 108)

```
Input: [-10, -3, 0, 5, 9]

Pick middle as root → balanced tree.

        0
       / \
     -3    9
     /    /
   -10   5
```

```python
def sorted_array_to_bst(nums: list[int]) -> TreeNode:
    """
    O(n) time, O(log n) space (recursion on balanced tree)
    """
    def build(left: int, right: int) -> TreeNode:
        if left > right:
            return None
        mid = (left + right) // 2
        node = TreeNode(nums[mid])
        node.left = build(left, mid - 1)
        node.right = build(mid + 1, right)
        return node

    return build(0, len(nums) - 1)
```

---

### Example 5: Delete Node in BST (LC 450)

Full solution shown in the Operations section above. Key insight recap:

```
Delete 3 from:          Result (using inorder successor 4):

        5                       5
       / \                     / \
      3   6         →         4   6
     / \   \                 / \   \
    2   4   7               2   ■   7

Steps:
  1. Find node with val=3
  2. Node has two children → find inorder successor (4)
  3. Copy successor's value to current node
  4. Delete successor from right subtree
```

See the `delete_node` function in the Operations section for the complete code.

---

## Common Mistakes with BST Validation

### Mistake 1: Only Checking Parent-Child Relationship

```python
# WRONG — only checks immediate parent
def is_valid_wrong(root):
    if not root:
        return True
    if root.left and root.left.val >= root.val:
        return False
    if root.right and root.right.val <= root.val:
        return False
    return is_valid_wrong(root.left) and is_valid_wrong(root.right)
```

This fails on:
```
      5
     / \
    1   6
       / \
      3   7    ← 3 < 5, violates BST, but passes the wrong check
```

**Fix:** Pass valid range `(lo, hi)` as shown in Example 1.

### Mistake 2: Not Handling Equal Values

BST property is **strictly** less/greater (for most interview problems). If duplicates are allowed, define a convention: e.g., duplicates go left. State your assumption.

### Mistake 3: Forgetting to Reconnect After Delete

When deleting a node, always return the (possibly new) root from the recursive call and reconnect: `root.left = delete_node(root.left, key)`.

### Mistake 4: Using `float('inf')` Without Considering Integer Overflow

In Python this isn't an issue (`float('inf')` works). In other languages, use `None` / optional bounds or `INT_MIN` / `INT_MAX` carefully.

---

## Edge Cases

- **Empty tree** — return None / True / 0 as appropriate
- **Single node** — valid BST, kth smallest with k=1 is the root
- **All nodes same value** — not a valid BST (strict inequality)
- **Skewed tree** (sorted input inserted sequentially) — O(n) operations
- **Delete root** — must correctly return new root
- **Negative values** — BST property applies to all integers
- **Large trees** — iterative preferred over recursive for deep trees

---

## Complexity Reference

| Operation | Balanced BST | Unbalanced BST |
|---|---|---|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |
| Find min/max | O(log n) | O(n) |
| Inorder traversal | O(n) | O(n) |
| Space (tree storage) | O(n) | O(n) |

---

## Real-World Uses

- **Database indexing** — B-trees / B+ trees (generalized BSTs)
- **In-memory ordered maps** — C++ `std::map`, Java `TreeMap`
- **Auto-complete / prefix search** — Tries (related tree structure)
- **Priority queues with deletion** — balanced BSTs support arbitrary delete unlike heaps
- **Range queries** — find all elements between lo and hi in O(log n + k)
- **File system metadata** — ext4 uses extent trees

---

## Practice Problems

| # | Problem | Difficulty | Key Concept |
|---|---|---|---|
| 1 | Search in BST (LC 700) | Easy | Basic BST search |
| 2 | Insert into BST (LC 701) | Medium | Find correct leaf position |
| 3 | Lowest Common Ancestor of BST (LC 235) | Medium | Use BST property to go left/right |
| 4 | Convert BST to Greater Tree (LC 538) | Medium | Reverse inorder traversal |
| 5 | Trim a BST (LC 669) | Medium | Prune nodes outside range |
| 6 | Recover Binary Search Tree (LC 99) | Medium | Two swapped nodes; inorder detects |
| 7 | Balance a BST (LC 1382) | Medium | Inorder → sorted array → rebuild |
| 8 | Count of Smaller Numbers After Self (LC 315) | Hard | BST / merge sort with counting |
