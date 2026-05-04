# Mock DSA Interviews

Three complete walkthroughs showing how a strong candidate navigates coding interviews.

---

## Mock Interview 1: Two Sum (Easy)

**Problem:** Given an array of integers `nums` and an integer `target`, return indices of the two numbers such that they add up to target. You may assume each input has exactly one solution, and you may not use the same element twice.

### The Walkthrough

**Candidate:** "Let me make sure I understand the problem. I'm given an array of integers and a target sum, and I need to find two distinct elements whose sum equals the target. I return their indices, not the values themselves. A few questions — can the array contain negative numbers?"

**Interviewer:** "Yes, it can."

**Candidate:** "Can there be duplicate values in the array?"

**Interviewer:** "Yes."

**Candidate:** "And you mentioned exactly one solution exists, so I don't need to handle the no-solution case. Got it. Let me work through an example. If nums = [2, 7, 11, 15] and target = 9, then 2 + 7 = 9, so I return [0, 1]."

**Candidate:** "The brute force approach would be to check every pair. Two nested loops, O(n^2) time, O(1) space. But I can do better. If I'm looking at a number `x`, I need to find `target - x` somewhere else in the array. If I store numbers I've already seen in a hash map — mapping value to index — I can check for the complement in O(1) for each element. That gives me O(n) time, O(n) space."

**Interviewer:** "Sounds good, go ahead and implement it."

**Candidate:** "I'll iterate through the array once. For each number, I compute its complement. If the complement is already in my hash map, I've found the pair. Otherwise, I add the current number and its index to the map."

```python
def two_sum(nums, target):
    seen = {}  # value -> index
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []  # won't reach here per problem constraints
```

**Candidate:** "Let me trace through with my example. nums = [2, 7, 11, 15], target = 9.
- i=0, num=2, complement=7, seen={} — 7 not in seen, add {2:0}
- i=1, num=7, complement=2, seen={2:0} — 2 IS in seen at index 0, return [0, 1]

That's correct. Time complexity is O(n), space is O(n) for the hash map."

### Follow-up Questions

**Interviewer:** "What if the array is sorted?"

**Candidate:** "If sorted, I'd use two pointers — one at the start, one at the end. If the sum is too small, move the left pointer right. If too large, move the right pointer left. O(n) time, O(1) space. Better on space, but it requires sorted input."

**Interviewer:** "What if I asked for all pairs, not just one?"

**Candidate:** "I'd need to handle duplicates carefully. I'd use the two-pointer approach on a sorted array and skip duplicate values when moving pointers. The hash map approach works too but needs a set to track used indices."

---

## Mock Interview 2: LRU Cache (Medium)

**Problem:** Design a data structure that follows the constraints of a Least Recently Used (LRU) cache. Implement `get(key)` and `put(key, value)` in O(1) time.

### The Walkthrough

**Candidate:** "Let me think about what an LRU cache needs to do. It has a fixed capacity. On `get`, I return the value and mark the key as recently used. On `put`, I insert or update the key-value pair. If the cache is at capacity and I'm inserting a new key, I evict the least recently used item. Both operations need to be O(1)."

**Candidate:** "For O(1) lookup by key, I need a hash map. For O(1) insertion and removal by recency order, I need a data structure where I can move an element to the front (most recent) or remove from the back (least recent) in O(1). A doubly linked list gives me that."

**Candidate:** "So my plan is: a hash map mapping keys to linked list nodes, and a doubly linked list maintaining the recency order. The head of the list is the most recently used, the tail is the least recently used."

**Interviewer:** "Walk me through the operations before you code."

**Candidate:** "For `get(key)`:
1. Look up the key in the hash map — O(1)
2. If not found, return -1
3. If found, move the node to the head of the list — O(1) because I have a direct pointer to the node
4. Return the value

For `put(key, value)`:
1. If key exists: update the value, move node to head
2. If key doesn't exist: create new node, add to head, add to hash map
3. If capacity exceeded: remove the tail node, delete its key from the hash map

I'll use sentinel head and tail nodes to simplify edge cases with empty lists."

**Interviewer:** "Go ahead and implement it."

```python
class Node:
    def __init__(self, key=0, val=0):
        self.key = key
        self.val = val
        self.prev = None
        self.next = None

class LRUCache:
    def __init__(self, capacity):
        self.cap = capacity
        self.cache = {}  # key -> Node
        # Sentinel nodes to avoid null checks
        self.head = Node()
        self.tail = Node()
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node):
        """Remove a node from the doubly linked list."""
        node.prev.next = node.next
        node.next.prev = node.prev

    def _add_to_front(self, node):
        """Add a node right after the head sentinel."""
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node

    def get(self, key):
        if key not in self.cache:
            return -1
        node = self.cache[key]
        self._remove(node)
        self._add_to_front(node)
        return node.val

    def put(self, key, value):
        if key in self.cache:
            node = self.cache[key]
            node.val = value
            self._remove(node)
            self._add_to_front(node)
        else:
            if len(self.cache) == self.cap:
                # Evict LRU (node before tail sentinel)
                lru = self.tail.prev
                self._remove(lru)
                del self.cache[lru.key]
            new_node = Node(key, value)
            self.cache[key] = new_node
            self._add_to_front(new_node)
```

**Candidate:** "Let me trace through an example. Capacity = 2.

```
put(1, 1): cache={1:Node(1,1)}, list: head <-> [1] <-> tail
put(2, 2): cache={1:.., 2:..}, list: head <-> [2] <-> [1] <-> tail
get(1):    returns 1, moves 1 to front. list: head <-> [1] <-> [2] <-> tail
put(3, 3): at capacity, evict LRU which is node 2 (tail.prev).
           list: head <-> [3] <-> [1] <-> tail, cache={1:.., 3:..}
get(2):    returns -1 (evicted)
```

All operations are O(1). Space is O(capacity) for the hash map and linked list."

### Follow-up Questions

**Interviewer:** "How would you make this thread-safe?"

**Candidate:** "The simplest approach is a mutex around `get` and `put`. But that serializes all operations. A more performant approach is to use a read-write lock — multiple concurrent reads are fine as long as no write is happening. For even higher throughput, we could shard the cache by key hash, each shard with its own lock, so operations on different shards don't contend."

**Interviewer:** "What about an LFU cache instead?"

**Candidate:** "LFU evicts the least frequently used item. I'd use a hash map for key lookup, and maintain frequency buckets — each bucket is a doubly linked list of nodes with that frequency. I'd track the minimum frequency to find the eviction candidate in O(1). When a node is accessed, I move it from its current frequency bucket to the next one."

---

## Mock Interview 3: Merge K Sorted Lists (Hard)

**Problem:** You are given an array of `k` linked lists, each sorted in ascending order. Merge all the linked lists into one sorted linked list and return it.

### The Walkthrough

**Candidate:** "So I have k sorted linked lists and I need to merge them into a single sorted list. Let me clarify — can k be 0? Can any of the lists be empty?"

**Interviewer:** "Yes to both."

**Candidate:** "And how large can k be, and how long can the individual lists be?"

**Interviewer:** "k can be up to 10,000 and each list can have up to 500 nodes."

**Candidate:** "So total nodes N could be up to 5 million. Good to know for complexity analysis."

**Candidate:** "Let me think about approaches.

**Approach 1: Brute force.** Collect all values, sort them, build a new linked list. O(N log N) time, O(N) space. Works but doesn't leverage the sorted property.

**Approach 2: Merge one by one.** Repeatedly merge two lists until one remains. This is O(kN) because each merge pass touches potentially all N nodes, and I do k-1 merges.

**Approach 3: Min-heap.** Put the head of each list into a min-heap. Pop the smallest, add it to the result, and push that node's next into the heap. The heap always has at most k elements, so each push/pop is O(log k). I do this N times total, giving O(N log k) time, O(k) space for the heap.

**Approach 4: Divide and conquer.** Pair up lists and merge them in rounds, like merge sort. log(k) rounds, each round processes all N nodes. O(N log k) time, O(1) extra space if done iteratively.

Both approaches 3 and 4 are optimal at O(N log k). I'll go with the min-heap approach since it's clean to implement."

**Interviewer:** "Go ahead."

```python
import heapq

class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def merge_k_lists(lists):
    if not lists:
        return None

    heap = []
    # Use index as tiebreaker since ListNode isn't comparable
    for i, head in enumerate(lists):
        if head:
            heapq.heappush(heap, (head.val, i, head))

    dummy = ListNode(0)
    current = dummy
    idx = len(lists)  # counter for unique tiebreaker

    while heap:
        val, _, node = heapq.heappop(heap)
        current.next = node
        current = current.next
        if node.next:
            heapq.heappush(heap, (node.next.val, idx, node.next))
            idx += 1

    return dummy.next
```

**Candidate:** "A few things to note about the implementation:
1. I use a dummy head node to simplify list construction — I don't need special logic for the first element.
2. The heap stores tuples of (value, tiebreaker_index, node). The tiebreaker is necessary because Python's heapq will try to compare the second element if the first elements are equal, and ListNode doesn't support comparison.
3. I use an incrementing counter `idx` as the tiebreaker to ensure uniqueness.

Let me trace through a small example:
```
lists = [[1,4,5], [1,3,4], [2,6]]

Initial heap: [(1, 0, node_1a), (1, 1, node_1b), (2, 2, node_2)]

Pop (1, 0, node_1a) -> result: 1, push (4, 3, node_4a)
Pop (1, 1, node_1b) -> result: 1->1, push (3, 4, node_3)
Pop (2, 2, node_2) -> result: 1->1->2, push (6, 5, node_6)
Pop (3, 4, node_3) -> result: 1->1->2->3, push (4, 6, node_4b)
Pop (4, 3, node_4a) -> result: 1->1->2->3->4, push (5, 7, node_5)
Pop (4, 6, node_4b) -> result: 1->1->2->3->4->4, no next
Pop (5, 7, node_5) -> result: 1->1->2->3->4->4->5, no next
Pop (6, 5, node_6) -> result: 1->1->2->3->4->4->5->6, no next
```

Final result: 1->1->2->3->4->4->5->6. Correct.

Time: O(N log k) where N is total nodes across all lists. Space: O(k) for the heap."

### Follow-up Questions

**Interviewer:** "Can you implement the divide and conquer approach?"

**Candidate:** "Sure. I pair up the lists and merge each pair using standard 2-list merge. Then I repeat with the merged results until one list remains."

```python
def merge_k_lists_dc(lists):
    if not lists:
        return None
    if len(lists) == 1:
        return lists[0]

    while len(lists) > 1:
        merged = []
        for i in range(0, len(lists), 2):
            l1 = lists[i]
            l2 = lists[i + 1] if i + 1 < len(lists) else None
            merged.append(merge_two(l1, l2))
        lists = merged

    return lists[0]

def merge_two(l1, l2):
    dummy = ListNode(0)
    curr = dummy
    while l1 and l2:
        if l1.val <= l2.val:
            curr.next = l1
            l1 = l1.next
        else:
            curr.next = l2
            l2 = l2.next
        curr = curr.next
    curr.next = l1 or l2
    return dummy.next
```

**Candidate:** "Same O(N log k) time complexity. The advantage here is O(1) extra space — no heap needed. The disadvantage is that it modifies the input lists. If that's not acceptable, the heap approach is safer."

**Interviewer:** "When would you choose one approach over the other in production?"

**Candidate:** "In production, the divide-and-conquer approach is better for large datasets because it has better cache locality — you're working with two lists at a time. The heap approach is better when lists arrive as a stream and you can't wait for all k lists before starting. It's also simpler to parallelize the divide-and-conquer approach since each pair merge is independent."
