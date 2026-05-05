# Linked Lists

## Concept

A linked list is a linear data structure where elements are stored in nodes, each pointing to the next. Unlike arrays, elements are not stored contiguously in memory.

**Why linked lists?**
- Dynamic size (no need to declare size upfront)
- Efficient insertions/deletions at arbitrary positions (O(1) if you have the pointer)
- No wasted memory from pre-allocation

**Trade-off:** No random access. To reach node `i`, you must traverse from head.

---

## Types of Linked Lists

### 1. Singly Linked List

Each node has data and a pointer to the next node.

```
  Node Structure:
  +-------+------+
  | data  | next |--->
  +-------+------+

  Full List:
  head
   |
   v
  +---+------+    +---+------+    +---+------+
  | 1 | next |--->| 2 | next |--->| 3 | None |
  +---+------+    +---+------+    +---+------+
```

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next
```

### 2. Doubly Linked List

Each node has pointers to both the next and previous nodes.

```
  Node Structure:
  +------+-------+------+
  | prev | data  | next |
  +------+-------+------+

  Full List:
  head                                          tail
   |                                             |
   v                                             v
  +------+---+------+    +------+---+------+    +------+---+------+
  | None | 1 | next |--->| prev | 2 | next |--->| prev | 3 | None |
  +------+---+------+    +------+---+------+    +------+---+------+
                     <---|             <---|
```

```python
class DoublyListNode:
    def __init__(self, val=0, prev=None, next=None):
        self.val = val
        self.prev = prev
        self.next = next
```

### 3. Circular Linked List

The last node points back to the head (singly or doubly).

```
  Singly Circular:
  head
   |
   v
  +---+------+    +---+------+    +---+------+
  | 1 | next |--->| 2 | next |--->| 3 | next |---+
  +---+------+    +---+------+    +---+------+   |
   ^                                              |
   |______________________________________________|

  Doubly Circular:
  +--------------------------------------------------+
  |   head                                    tail   |
  |    |                                       |     |
  |    v                                       v     |
  +-->+---+------+    +------+---+------+    +---+---+
      | 1 | next |--->| prev | 2 | next |--->| 3 |
      +---+------+    +------+---+------+    +---+---+
       ^          <---|             <---|         |
       |_________________________________________|
```

---

## Operations & Time Complexities

| Operation | Singly | Doubly | Notes |
|---|---|---|---|
| Access by index | O(n) | O(n) | Must traverse |
| Search | O(n) | O(n) | Linear scan |
| Insert at head | O(1) | O(1) | Just update pointers |
| Insert at tail | O(n) / O(1)* | O(1) | *O(1) if tail pointer maintained |
| Insert at position | O(n) | O(n) | Traverse to position first |
| Delete at head | O(1) | O(1) | Update head pointer |
| Delete at tail | O(n) | O(1) | Singly needs prev node traversal |
| Delete by value | O(n) | O(n) | Search + delete |
| Space | O(n) | O(n) | Doubly uses more per node |

### Core Operations Implementation

```python
class SinglyLinkedList:
    def __init__(self):
        self.head = None

    def insert_at_head(self, val):
        """O(1) time, O(1) space"""
        new_node = ListNode(val)
        new_node.next = self.head
        self.head = new_node

    def insert_at_tail(self, val):
        """O(n) time, O(1) space"""
        new_node = ListNode(val)
        if not self.head:
            self.head = new_node
            return
        curr = self.head
        while curr.next:
            curr = curr.next
        curr.next = new_node

    def delete_value(self, val):
        """O(n) time, O(1) space"""
        # Use dummy node to handle head deletion uniformly
        dummy = ListNode(0)
        dummy.next = self.head
        prev, curr = dummy, self.head
        while curr:
            if curr.val == val:
                prev.next = curr.next  # bypass the node
                break
            prev = curr
            curr = curr.next
        self.head = dummy.next

    def search(self, val):
        """O(n) time, O(1) space. Returns node or None."""
        curr = self.head
        while curr:
            if curr.val == val:
                return curr
            curr = curr.next
        return None
```

---

## Key Techniques

### 1. Dummy Head (Sentinel Node)

Simplifies edge cases where the head might change.

```python
# Without dummy: must special-case head deletion
# With dummy: uniform logic
dummy = ListNode(0)
dummy.next = head
# ... operate on list ...
return dummy.next  # new head
```

### 2. Fast and Slow Pointers (Floyd's Tortoise & Hare)

```
  Detecting cycle:
  slow moves 1 step, fast moves 2 steps

  Step 0:  S,F -> [1] -> [2] -> [3] -> [4] -> [5]
                                  ^              |
                                  |______________|

  Step 1:  [1]   S->[2]   F->[3] -> [4] -> [5]
  Step 2:  [1]   [2]   S->[3]   [4]   F->[5]
  Step 3:  [1]   [2]   [3]   S->[4]   F->[3]  (fast entered cycle)
  ...eventually they meet inside the cycle.
```

### 3. Reversal (Iterative)

```
  Before: 1 -> 2 -> 3 -> None
  
  Step 1: prev=None, curr=1
          None <- 1    2 -> 3 -> None
                 curr
  
  Step 2: prev=1, curr=2
          None <- 1 <- 2    3 -> None
                      curr
  
  Step 3: prev=2, curr=3
          None <- 1 <- 2 <- 3    None
                            curr
  
  After:  3 -> 2 -> 1 -> None
```

### 4. Merge Two Lists

```
  List A:  1 -> 3 -> 5
  List B:  2 -> 4 -> 6

  Compare heads, pick smaller, advance that pointer:
  Result:  1 -> 2 -> 3 -> 4 -> 5 -> 6
```

---

## Solved Examples

### Example 1: Reverse Linked List (LeetCode 206)

**Problem:** Reverse a singly linked list.

```
  Input:  1 -> 2 -> 3 -> 4 -> 5 -> None
  Output: 5 -> 4 -> 3 -> 2 -> 1 -> None
```

```python
def reverse_list(head: ListNode) -> ListNode:
    """
    Iteratively reverse by flipping pointers one by one.
    
    At each step:
    1. Save next node (so we don't lose it)
    2. Point current node backward to prev
    3. Move prev and curr forward
    
    Time: O(n) - single pass
    Space: O(1) - only pointer variables
    """
    prev = None
    curr = head
    
    while curr:
        next_node = curr.next   # save next
        curr.next = prev        # reverse pointer
        prev = curr             # advance prev
        curr = next_node        # advance curr
    
    return prev  # prev is new head


def reverse_list_recursive(head: ListNode) -> ListNode:
    """
    Recursive approach: reverse the rest, then fix pointers.
    
    Time: O(n)
    Space: O(n) - recursion stack
    """
    # Base case: empty list or single node
    if not head or not head.next:
        return head
    
    # Reverse everything after head
    new_head = reverse_list_recursive(head.next)
    
    # head.next is the last node of the reversed sublist
    # Make it point back to head
    head.next.next = head
    head.next = None  # head is now the tail
    
    return new_head


# --- Test ---
def build_list(vals):
    dummy = ListNode(0)
    curr = dummy
    for v in vals:
        curr.next = ListNode(v)
        curr = curr.next
    return dummy.next

def to_list(head):
    result = []
    while head:
        result.append(head.val)
        head = head.next
    return result

head = build_list([1, 2, 3, 4, 5])
print(to_list(reverse_list(head)))  # [5, 4, 3, 2, 1]
```

---

### Example 2: Detect Cycle (LeetCode 141 & 142)

**Problem:** Determine if a linked list has a cycle. If yes, find the cycle start node.

```
  3 -> 2 -> 0 -> -4
       ^          |
       |__________|
  Cycle starts at node with value 2
```

```python
def has_cycle(head: ListNode) -> bool:
    """
    Floyd's algorithm: slow moves 1 step, fast moves 2 steps.
    If there's a cycle, they must meet.
    If fast reaches None, no cycle.
    
    Why it works: Once both are in the cycle, the gap between
    them decreases by 1 each step, so they must collide.
    
    Time: O(n)
    Space: O(1)
    """
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False


def detect_cycle_start(head: ListNode) -> ListNode:
    """
    After slow and fast meet inside the cycle:
    - Move one pointer back to head
    - Advance both by 1 step
    - They meet at the cycle start
    
    Math proof:
      Let L = distance from head to cycle start
      Let C = cycle length
      Let K = distance from cycle start to meeting point
      
      slow traveled:  L + K
      fast traveled:  L + K + nC  (for some n >= 1)
      fast = 2 * slow => L + K + nC = 2(L + K) => L = nC - K
      
      So starting from head and from meeting point,
      both walking L steps lands at cycle start.
    
    Time: O(n)
    Space: O(1)
    """
    slow = fast = head
    
    # Phase 1: detect cycle
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            break
    else:
        return None  # no cycle
    
    # Phase 2: find start
    slow = head
    while slow != fast:
        slow = slow.next
        fast = fast.next
    
    return slow  # cycle start node


# --- Test ---
# Build: 3 -> 2 -> 0 -> -4 -> (back to 2)
n1 = ListNode(3)
n2 = ListNode(2)
n3 = ListNode(0)
n4 = ListNode(-4)
n1.next = n2; n2.next = n3; n3.next = n4; n4.next = n2

print(has_cycle(n1))                   # True
print(detect_cycle_start(n1).val)      # 2
```

---

### Example 3: Merge Two Sorted Lists (LeetCode 21)

**Problem:** Merge two sorted linked lists into one sorted list.

```
  List A:  1 -> 2 -> 4
  List B:  1 -> 3 -> 4
  Result:  1 -> 1 -> 2 -> 3 -> 4 -> 4
```

```python
def merge_two_lists(l1: ListNode, l2: ListNode) -> ListNode:
    """
    Use a dummy head and compare nodes from both lists.
    Always pick the smaller one and advance that pointer.
    
    Time: O(n + m) where n, m are lengths of the two lists
    Space: O(1) - we reuse existing nodes
    """
    dummy = ListNode(0)
    tail = dummy
    
    while l1 and l2:
        if l1.val <= l2.val:
            tail.next = l1
            l1 = l1.next
        else:
            tail.next = l2
            l2 = l2.next
        tail = tail.next
    
    # Attach the remaining nodes (one list may still have elements)
    tail.next = l1 if l1 else l2
    
    return dummy.next


# --- Test ---
l1 = build_list([1, 2, 4])
l2 = build_list([1, 3, 4])
print(to_list(merge_two_lists(l1, l2)))  # [1, 1, 2, 3, 4, 4]
```

---

### Example 4: Remove Nth Node From End (LeetCode 19)

**Problem:** Remove the nth node from the end of the list in one pass.

```
  Input:  1 -> 2 -> 3 -> 4 -> 5,  n = 2
  
  Strategy: advance 'fast' by n steps, then move both.
  When fast hits end, slow is at the node before target.
  
  Step 0: dummy -> 1 -> 2 -> 3 -> 4 -> 5
          S,F
  Step 1: (advance fast by 2)
          dummy -> 1 -> 2 -> 3 -> 4 -> 5
          S              F
  Step 2: (move both until fast.next is None)
          dummy -> 1 -> 2 -> 3 -> 4 -> 5
                              S              F
  
  slow.next = slow.next.next  =>  skip node 4
  Output: 1 -> 2 -> 3 -> 5
```

```python
def remove_nth_from_end(head: ListNode, n: int) -> ListNode:
    """
    Two-pointer gap technique:
    1. Create a gap of n between fast and slow
    2. When fast reaches the end, slow is right before the target
    3. Skip the target node
    
    Dummy node handles the edge case of removing the head.
    
    Time: O(L) where L is list length - single pass
    Space: O(1)
    """
    dummy = ListNode(0)
    dummy.next = head
    slow = fast = dummy
    
    # Advance fast by n+1 steps to create the gap
    for _ in range(n + 1):
        fast = fast.next
    
    # Move both until fast hits the end
    while fast:
        slow = slow.next
        fast = fast.next
    
    # slow is now right before the target node
    slow.next = slow.next.next
    
    return dummy.next


# --- Test ---
head = build_list([1, 2, 3, 4, 5])
print(to_list(remove_nth_from_end(head, 2)))  # [1, 2, 3, 5]

# Edge case: remove head (only node)
head = build_list([1])
print(to_list(remove_nth_from_end(head, 1)))  # []
```

---

### Example 5: LRU Cache - Linked List Component (LeetCode 146)

**Problem:** Design a Least Recently Used cache with O(1) get and put.

```
  Doubly Linked List maintains access order:
  
  Most Recent                              Least Recent
  head                                     tail
   |                                        |
   v                                        v
  [dummy] <-> [key3] <-> [key1] <-> [key5] <-> [dummy]
   head                                        tail
  
  On access: move node to front (right after head dummy)
  On eviction: remove node from back (right before tail dummy)
  
  HashMap: key -> Node   (for O(1) lookup)
```

```python
class DNode:
    """Doubly linked list node for LRU Cache."""
    def __init__(self, key=0, val=0):
        self.key = key
        self.val = val
        self.prev = None
        self.next = None


class LRUCache:
    """
    Combines a hash map with a doubly linked list.
    - Hash map: O(1) key lookup -> node reference
    - Doubly linked list: O(1) move-to-front and remove-from-back
    
    Time: O(1) for both get and put
    Space: O(capacity)
    """
    
    def __init__(self, capacity: int):
        self.cap = capacity
        self.cache = {}  # key -> DNode
        
        # Dummy head and tail to avoid null checks
        self.head = DNode()  # most recently used side
        self.tail = DNode()  # least recently used side
        self.head.next = self.tail
        self.tail.prev = self.head
    
    def _remove(self, node: DNode):
        """Remove a node from its current position. O(1)."""
        node.prev.next = node.next
        node.next.prev = node.prev
    
    def _add_to_front(self, node: DNode):
        """Insert node right after head (most recent). O(1)."""
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node
    
    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        node = self.cache[key]
        # Move to front (mark as most recently used)
        self._remove(node)
        self._add_to_front(node)
        return node.val
    
    def put(self, key: int, value: int):
        if key in self.cache:
            # Update existing: remove old position
            self._remove(self.cache[key])
            del self.cache[key]
        
        node = DNode(key, value)
        self.cache[key] = node
        self._add_to_front(node)
        
        if len(self.cache) > self.cap:
            # Evict least recently used (right before tail)
            lru = self.tail.prev
            self._remove(lru)
            del self.cache[lru.key]


# --- Test ---
cache = LRUCache(2)
cache.put(1, 1)
cache.put(2, 2)
print(cache.get(1))    # 1 (moves key 1 to front)
cache.put(3, 3)        # evicts key 2 (least recently used)
print(cache.get(2))    # -1 (not found)
cache.put(4, 4)        # evicts key 1
print(cache.get(1))    # -1
print(cache.get(3))    # 3
print(cache.get(4))    # 4
```

---

## Common Mistakes

### 1. Losing References (The #1 Bug)

```python
# WRONG: loses the rest of the list
curr.next = new_node
new_node.next = curr.next  # curr.next is already new_node!

# CORRECT: save reference first
temp = curr.next
curr.next = new_node
new_node.next = temp

# Or in one line:
new_node.next = curr.next; curr.next = new_node
```

### 2. Null Pointer Access

```python
# WRONG: if curr is None, this crashes
while curr.next:  # AttributeError if curr is None

# CORRECT: check curr first
while curr and curr.next:
```

### 3. Not Using a Dummy Node

```python
# Without dummy: head deletion is a special case
def delete_head(head, val):
    if head and head.val == val:
        return head.next  # special case
    curr = head
    while curr.next:
        if curr.next.val == val:
            curr.next = curr.next.next
            break
        curr = curr.next
    return head

# With dummy: uniform logic, no special cases
def delete_head_clean(head, val):
    dummy = ListNode(0)
    dummy.next = head
    curr = dummy
    while curr.next:
        if curr.next.val == val:
            curr.next = curr.next.next
            break
        curr = curr.next
    return dummy.next
```

### 4. Infinite Loops in Circular Lists

```python
# WRONG: never terminates for circular list
curr = head
while curr:
    curr = curr.next

# CORRECT: stop when you return to head
curr = head
while True:
    curr = curr.next
    if curr == head:
        break
```

### 5. Off-By-One in Two-Pointer Gap

```python
# To remove the nth node from end, you need slow to stop
# ONE BEFORE the target. So advance fast n+1 times, not n.
for _ in range(n + 1):  # not range(n)
    fast = fast.next
```

---

## Real-World Applications

| Application | Why Linked List |
|---|---|
| Browser back/forward | Doubly linked list of pages |
| Undo/Redo | Doubly linked list of states |
| Music playlist | Circular doubly linked list |
| OS process scheduling | Circular linked list (round-robin) |
| LRU Cache (Redis, Memcached) | Doubly linked list + hash map |
| Polynomial arithmetic | Each term is a node (coefficient + exponent) |
| Memory allocator free list | Linked list of free blocks |
| Hash map chaining | Each bucket is a linked list |

---

## Practice Problems

| # | Problem | Difficulty | Key Technique |
|---|---|---|---|
| 1 | [Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/) (LC 234) | Easy | Fast/slow + reverse second half |
| 2 | [Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/) (LC 876) | Easy | Fast/slow pointers |
| 3 | [Intersection of Two Linked Lists](https://leetcode.com/problems/intersection-of-two-linked-lists/) (LC 160) | Easy | Two pointers, length difference |
| 4 | [Add Two Numbers](https://leetcode.com/problems/add-two-numbers/) (LC 2) | Medium | Carry arithmetic |
| 5 | [Swap Nodes in Pairs](https://leetcode.com/problems/swap-nodes-in-pairs/) (LC 24) | Medium | Pointer manipulation |
| 6 | [Reorder List](https://leetcode.com/problems/reorder-list/) (LC 143) | Medium | Find mid + reverse + merge |
| 7 | [Copy List with Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer/) (LC 138) | Medium | Hash map or interleaving |
| 8 | [Sort List](https://leetcode.com/problems/sort-list/) (LC 148) | Medium | Merge sort on linked list |
| 9 | [Flatten a Multilevel Doubly Linked List](https://leetcode.com/problems/flatten-a-multilevel-doubly-linked-list/) (LC 430) | Medium | DFS / stack |
| 10 | [Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/) (LC 25) | Hard | Reverse sublists iteratively |

---

## Interview Insights (From Real Interviews)

- Dummy/sentinel node: `dummy = ListNode(0); dummy.next = head` — removes edge case handling for head deletion
- For "find middle": fast/slow where `while fast and fast.next` gives the left-middle of even-length lists
- Virtually all linked list problems can be solved by drawing the pointer state before and after on paper first
- In cycle detection: starting both pointers from `head` but checking `slow == fast` before advancing causes false positive at start

### Common Mistakes Checklist
- Losing reference to next before cutting pointer
- Not handling single-node or empty list edge cases
- For reverse: forgetting to set `head.next = None` — the new tail must point to null
