# Queues

## Concept

A queue is a First-In, First-Out (FIFO) data structure. The first element added is the first one removed.

```
  Think of a line at a ticket counter:
  
                 FRONT                    BACK
  dequeue <---  | 1 | 2 | 3 | 4 |  <--- enqueue
                 ___________________
  
  enqueue(5):   | 1 | 2 | 3 | 4 | 5 |
  dequeue():    | 2 | 3 | 4 | 5 |      returns 1
```

### Operations & Complexities

| Operation | Time | Description |
|---|---|---|
| enqueue(x) | O(1) | Add element to back |
| dequeue() | O(1) | Remove and return front element |
| peek/front() | O(1) | View front element without removing |
| isEmpty() | O(1) | Check if queue is empty |
| size() | O(1) | Number of elements |

---

## Types of Queues

### 1. Simple Queue (FIFO)

```python
from collections import deque

# Python's deque is the standard queue implementation
# O(1) append and popleft (doubly linked list internally)
queue = deque()
queue.append(1)     # enqueue
queue.append(2)
queue.append(3)
val = queue.popleft()  # dequeue -> 1
front = queue[0]       # peek -> 2
```

**Why not use `list`?** `list.pop(0)` is O(n) because it shifts all elements. `deque.popleft()` is O(1).

### 2. Deque (Double-Ended Queue)

Supports insertion and removal at both ends in O(1).

```
  Operations:
  
  append_left    append_right
       |              |
       v              v
  +----+----+----+----+
  |  1 |  2 |  3 |  4 |
  +----+----+----+----+
       ^              ^
       |              |
  pop_left       pop_right
  
  Used for: sliding window problems, BFS optimizations (0-1 BFS)
```

```python
from collections import deque

dq = deque()
dq.append(1)        # right end:  [1]
dq.append(2)        # right end:  [1, 2]
dq.appendleft(0)    # left end:   [0, 1, 2]
dq.pop()            # right end:  [0, 1]     returns 2
dq.popleft()        # left end:   [1]        returns 0
```

### 3. Circular Queue

Fixed-size queue that wraps around using modular arithmetic. Avoids wasted space from dequeuing.

```
  Capacity = 5
  
  Initial:    [_, _, _, _, _]
               ^front    ^rear
  
  enqueue 1,2,3:
              [1, 2, 3, _, _]
               ^f        ^r
  
  dequeue twice:
              [_, _, 3, _, _]
                     ^f  ^r
  
  enqueue 4,5,6 (wraps around!):
              [6, _, 3, 4, 5]
                  ^r ^f
  
  front = (front + 1) % capacity
  rear  = (rear + 1) % capacity
```

### 4. Priority Queue

Elements are dequeued in priority order, not insertion order. Implemented using a heap (covered in 04-heaps.md).

```python
import heapq
pq = []
heapq.heappush(pq, 3)
heapq.heappush(pq, 1)
heapq.heappush(pq, 2)
print(heapq.heappop(pq))  # 1 (smallest first)
```

---

## Queue & BFS Connection

Queues are the backbone of Breadth-First Search. BFS explores nodes level by level, and a queue ensures we process nodes in the order they were discovered.

```
  BFS on a graph/grid:
  
  Level 0:      [start]
  Level 1:      [neighbors of start]
  Level 2:      [neighbors of level 1 nodes]
  ...
  
  Queue ensures level-by-level processing:
  
  queue = [A]
  Process A, enqueue B, C:     queue = [B, C]
  Process B, enqueue D:        queue = [C, D]
  Process C, enqueue E, F:     queue = [D, E, F]
  ...
```

```python
from collections import deque

def bfs(graph, start):
    """
    Standard BFS template.
    Time: O(V + E)
    Space: O(V)
    """
    visited = {start}
    queue = deque([start])
    
    while queue:
        node = queue.popleft()
        # process(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
```

---

## Solved Examples

### Example 1: Implement Queue using Stacks (LeetCode 232)

**Problem:** Implement a FIFO queue using only two stacks.

```
  Two stacks: input_stack and output_stack
  
  push(1), push(2), push(3):
  input:  [1, 2, 3]    output: []
  
  pop() -> need to get 1 (first in):
  Transfer input to output (reverses order):
  input:  []            output: [3, 2, 1]
  pop from output -> 1
  
  push(4):
  input:  [4]           output: [3, 2]
  
  pop() -> pop from output -> 2
  (no transfer needed, output still has elements)
```

```python
class MyQueue:
    """
    Amortized O(1) per operation.
    
    Key insight: transferring between stacks reverses order.
    Stack (LIFO) reversed = Queue (FIFO).
    
    We only transfer when output is empty, so each element
    is moved at most once => amortized O(1).
    
    Time: push O(1), pop amortized O(1)
    Space: O(n)
    """
    
    def __init__(self):
        self.input_stack = []   # for push
        self.output_stack = []  # for pop/peek
    
    def push(self, x: int):
        self.input_stack.append(x)
    
    def _transfer(self):
        """Move all elements from input to output if output is empty."""
        if not self.output_stack:
            while self.input_stack:
                self.output_stack.append(self.input_stack.pop())
    
    def pop(self) -> int:
        self._transfer()
        return self.output_stack.pop()
    
    def peek(self) -> int:
        self._transfer()
        return self.output_stack[-1]
    
    def empty(self) -> bool:
        return not self.input_stack and not self.output_stack


# --- Test ---
q = MyQueue()
q.push(1); q.push(2)
print(q.peek())   # 1
print(q.pop())    # 1
print(q.empty())  # False
print(q.pop())    # 2
print(q.empty())  # True
```

---

### Example 2: Sliding Window Maximum (LeetCode 239)

**Problem:** Given an array and window size k, return the maximum value in each window position.

```
  nums = [1, 3, -1, -3, 5, 3, 6, 7], k = 3
  
  Window               Max
  [1  3  -1] -3  5  3  6  7    3
   1 [3  -1  -3] 5  3  6  7    3
   1  3 [-1  -3  5] 3  6  7    5
   1  3  -1 [-3  5  3] 6  7    5
   1  3  -1  -3 [5  3  6] 7    6
   1  3  -1  -3  5 [3  6  7]   7
  
  Output: [3, 3, 5, 5, 6, 7]
  
  Key: use a MONOTONIC DEQUE (decreasing) that stores indices.
  Front of deque = index of current window maximum.
  
  Deque trace (showing values at indices):
  i=0: deque=[0(1)]        add 1
  i=1: deque=[1(3)]        1<3, pop 0, add 1. Window not full yet.
  i=2: deque=[1(3),2(-1)]  3>-1, just add. Window full: max=nums[1]=3
  i=3: deque=[1(3),3(-3)]  pop 2(-1>-3? no, -1>-3 yes)... 
       Actually: -1 > -3, so -1 stays. deque=[1(3),2(-1),3(-3)]
       But index 1 is still in window [1,3]? window is [1,2,3]. Yes.
       max=nums[1]=3
  i=4: deque=[4(5)]        5>-3, pop 3. 5>-1, pop 2. 5>3, pop 1. add 4.
       max=nums[4]=5
  i=5: deque=[4(5),5(3)]   5>3, just add. max=nums[4]=5
  i=6: deque=[6(6)]        6>3, pop 5. 6>5, pop 4. add 6. max=6
  i=7: deque=[7(7)]        7>6, pop 6. add 7. max=7
```

```python
from collections import deque

def max_sliding_window(nums: list[int], k: int) -> list[int]:
    """
    Monotonic decreasing deque stores indices.
    
    Invariants:
    1. Deque indices are in increasing order
    2. Values at those indices are in DECREASING order
    3. Front of deque is always the window maximum
    
    For each new element:
    - Remove indices outside the window from the front
    - Remove indices with smaller values from the back
      (they can never be the max while current element exists)
    - Add current index
    
    Time: O(n) - each element added/removed from deque at most once
    Space: O(k) - deque holds at most k elements
    """
    dq = deque()  # stores indices
    result = []
    
    for i in range(len(nums)):
        # Remove indices outside the window
        while dq and dq[0] < i - k + 1:
            dq.popleft()
        
        # Remove indices with values smaller than current
        # (they will never be the maximum while nums[i] is in window)
        while dq and nums[dq[-1]] <= nums[i]:
            dq.pop()
        
        dq.append(i)
        
        # Window is fully formed starting at i = k-1
        if i >= k - 1:
            result.append(nums[dq[0]])
    
    return result


# --- Test ---
print(max_sliding_window([1,3,-1,-3,5,3,6,7], 3))
# [3, 3, 5, 5, 6, 7]

print(max_sliding_window([1], 1))  # [1]
print(max_sliding_window([1, -1], 1))  # [1, -1]
```

---

### Example 3: Rotting Oranges (LeetCode 994)

**Problem:** In a grid, fresh oranges (1) rot if adjacent to a rotten orange (2). Each minute, all adjacent fresh oranges become rotten. Return the time until no fresh orange remains, or -1 if impossible.

```
  Initial:          After 1 min:      After 2 min:      After 3 min:
  2  1  1           2  2  1           2  2  2            2  2  2
  1  1  0           2  1  0           2  2  0            2  2  0
  0  1  1           0  1  1           0  2  1            0  2  2
  
  After 4 min:
  2  2  2           Answer: 4 minutes
  2  2  0
  0  2  2
  
  This is multi-source BFS: start from ALL rotten oranges simultaneously.
```

```python
from collections import deque

def oranges_rotting(grid: list[list[int]]) -> int:
    """
    Multi-source BFS:
    1. Find all initially rotten oranges and count fresh ones
    2. BFS from all rotten oranges simultaneously (add all to queue first)
    3. Each BFS level = 1 minute
    4. Track remaining fresh oranges
    
    Time: O(m * n) - visit each cell at most once
    Space: O(m * n) - queue can hold all cells
    """
    rows, cols = len(grid), len(grid[0])
    queue = deque()
    fresh = 0
    
    # Initialize: find all rotten oranges and count fresh
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue.append((r, c))
            elif grid[r][c] == 1:
                fresh += 1
    
    if fresh == 0:
        return 0  # no fresh oranges to begin with
    
    minutes = 0
    directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]
    
    while queue and fresh > 0:
        minutes += 1
        # Process all oranges that are currently rotten (this level)
        for _ in range(len(queue)):
            r, c = queue.popleft()
            for dr, dc in directions:
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                    grid[nr][nc] = 2  # rot it
                    fresh -= 1
                    queue.append((nr, nc))
    
    return minutes if fresh == 0 else -1


# --- Test ---
grid1 = [[2,1,1],[1,1,0],[0,1,1]]
print(oranges_rotting(grid1))  # 4

grid2 = [[2,1,1],[0,1,1],[1,0,1]]
print(oranges_rotting(grid2))  # -1 (bottom-left can't be reached)

grid3 = [[0,2]]
print(oranges_rotting(grid3))  # 0 (no fresh oranges)
```

---

### Example 4: Design Circular Queue (LeetCode 622)

**Problem:** Design a circular queue with fixed capacity.

```
  Circular queue of capacity 4:
  
  State after enqueue(1), enqueue(2), enqueue(3):
  
  Index:   0    1    2    3
         [ 1 ][ 2 ][ 3 ][   ]
           ^front         ^rear (next insert position)
  
  dequeue() -> returns 1:
  
  Index:   0    1    2    3
         [   ][ 2 ][ 3 ][   ]
                ^front    ^rear
  
  enqueue(4), enqueue(5) -> wraps around:
  
  Index:   0    1    2    3
         [ 5 ][ 2 ][ 3 ][ 4 ]
           ^rear
                ^front
  
  Queue is now full (size == capacity).
  The order is: 2, 3, 4, 5 (following front -> wrapping around)
```

```python
class MyCircularQueue:
    """
    Fixed-size circular queue using an array.
    
    Uses front pointer and a count to track size.
    Rear is computed as (front + count) % capacity.
    
    Time: O(1) for all operations
    Space: O(k) where k is capacity
    """
    
    def __init__(self, k: int):
        self.data = [0] * k
        self.capacity = k
        self.front = 0
        self.count = 0  # current number of elements
    
    def enQueue(self, value: int) -> bool:
        if self.isFull():
            return False
        # Insert at rear position
        rear = (self.front + self.count) % self.capacity
        self.data[rear] = value
        self.count += 1
        return True
    
    def deQueue(self) -> bool:
        if self.isEmpty():
            return False
        # Move front forward (wrapping around)
        self.front = (self.front + 1) % self.capacity
        self.count -= 1
        return True
    
    def Front(self) -> int:
        if self.isEmpty():
            return -1
        return self.data[self.front]
    
    def Rear(self) -> int:
        if self.isEmpty():
            return -1
        rear = (self.front + self.count - 1) % self.capacity
        return self.data[rear]
    
    def isEmpty(self) -> bool:
        return self.count == 0
    
    def isFull(self) -> bool:
        return self.count == self.capacity


# --- Test ---
cq = MyCircularQueue(3)
print(cq.enQueue(1))  # True
print(cq.enQueue(2))  # True
print(cq.enQueue(3))  # True
print(cq.enQueue(4))  # False (full)
print(cq.Rear())      # 3
print(cq.isFull())    # True
print(cq.deQueue())   # True
print(cq.enQueue(4))  # True (now has space)
print(cq.Rear())      # 4
print(cq.Front())     # 2
```

---

## Edge Cases

1. **Empty queue operations** - Always check `isEmpty()` before `dequeue()` or `peek()`
2. **Single element** - After one enqueue + dequeue, queue should be empty
3. **Circular wrap-around** - Ensure modular arithmetic works at boundaries
4. **BFS on disconnected components** - Some nodes may never be reached
5. **Multi-source BFS** - Add ALL sources to queue before starting (not one at a time)
6. **Queue with duplicate values** - Doesn't affect queue behavior but may affect algorithms

---

## Real-World Applications

| Application | Queue Type | Why |
|---|---|---|
| Print job scheduling | Simple queue | FIFO order |
| CPU task scheduling | Circular queue | Round-robin |
| Web server request handling | Queue | Process requests in order |
| BFS in maps (shortest path) | Simple queue | Level-by-level exploration |
| Message queues (RabbitMQ, Kafka) | Queue | Async processing |
| Buffering (I/O, streaming) | Circular queue | Fixed-size buffer, overwrite old data |
| Call center systems | Priority queue | VIP customers first |
| Rate limiting | Queue with timestamps | Sliding window of requests |

---

## Practice Problems

| # | Problem | Difficulty | Key Concept |
|---|---|---|---|
| 1 | [Implement Stack using Queues](https://leetcode.com/problems/implement-stack-using-queues/) (LC 225) | Easy | Queue to simulate LIFO |
| 2 | [Number of Recent Calls](https://leetcode.com/problems/number-of-recent-calls/) (LC 933) | Easy | Queue with time window |
| 3 | [Walls and Gates](https://leetcode.com/problems/walls-and-gates/) (LC 286) | Medium | Multi-source BFS |
| 4 | [Open the Lock](https://leetcode.com/problems/open-the-lock/) (LC 752) | Medium | BFS shortest path |
| 5 | [Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix/) (LC 1091) | Medium | BFS on grid |
| 6 | [Number of Islands](https://leetcode.com/problems/number-of-islands/) (LC 200) | Medium | BFS/DFS on grid |
| 7 | [Course Schedule](https://leetcode.com/problems/course-schedule/) (LC 207) | Medium | Topological sort (BFS with queue) |
| 8 | [Shortest Bridge](https://leetcode.com/problems/shortest-bridge/) (LC 934) | Medium | DFS to find island + BFS to expand |
