# Stacks

## Concept

A stack is a Last-In, First-Out (LIFO) data structure. The last element added is the first one removed.

```
  Think of a stack of plates:
  
  push(3)    push(7)    push(1)    pop() -> 1
  
  |   |      |   |      | 1 |      |   |
  |   |      |   |      | 7 |      | 7 |
  |   |      | 7 |      | 3 |      | 3 |
  | 3 |      | 3 |      |___|      |___|
  |___|      |___|
```

### Operations & Complexities

| Operation | Time | Description |
|---|---|---|
| push(x) | O(1) | Add element to top |
| pop() | O(1) | Remove and return top element |
| peek/top() | O(1) | View top element without removing |
| isEmpty() | O(1) | Check if stack is empty |
| size() | O(1) | Number of elements |

---

## Implementations

### Array-Based Stack

```python
class ArrayStack:
    """
    Stack using a Python list.
    Amortized O(1) push/pop since list.append() and list.pop()
    are amortized O(1) in Python (dynamic array).
    """
    def __init__(self):
        self._data = []
    
    def push(self, val):
        self._data.append(val)
    
    def pop(self):
        if self.is_empty():
            raise IndexError("pop from empty stack")
        return self._data.pop()
    
    def peek(self):
        if self.is_empty():
            raise IndexError("peek from empty stack")
        return self._data[-1]
    
    def is_empty(self):
        return len(self._data) == 0
    
    def size(self):
        return len(self._data)
```

### Linked List-Based Stack

```
  push(3): head -> [3] -> None
  push(7): head -> [7] -> [3] -> None
  push(1): head -> [1] -> [7] -> [3] -> None
  pop():   head -> [7] -> [3] -> None   (returns 1)
  
  Push/pop always at head => O(1), no amortization needed.
```

```python
class LinkedStack:
    """Stack using a singly linked list. True O(1) push/pop."""
    
    class _Node:
        def __init__(self, val, next=None):
            self.val = val
            self.next = next
    
    def __init__(self):
        self._head = None
        self._size = 0
    
    def push(self, val):
        self._head = self._Node(val, self._head)
        self._size += 1
    
    def pop(self):
        if self.is_empty():
            raise IndexError("pop from empty stack")
        val = self._head.val
        self._head = self._head.next
        self._size -= 1
        return val
    
    def peek(self):
        if self.is_empty():
            raise IndexError("peek from empty stack")
        return self._head.val
    
    def is_empty(self):
        return self._head is None
    
    def size(self):
        return self._size
```

### Comparison

| | Array Stack | Linked List Stack |
|---|---|---|
| Push | O(1) amortized | O(1) worst case |
| Pop | O(1) amortized | O(1) worst case |
| Memory | Contiguous, cache-friendly | Node overhead, scattered |
| Resize | Occasional O(n) copy | Never |
| Practical choice | **Usually preferred** (Python list) | When worst-case O(1) matters |

**In interviews:** Just use Python's `list` as a stack (`append` / `pop`).

---

## Key Applications

### 1. Parentheses / Bracket Matching

```
  Input: "({[]})"
  
  Stack trace:
  char  action       stack
  (     push         [(]
  {     push         [(, {]
  [     push         [(, {, []
  ]     pop [, match [(, {]
  }     pop {, match [(]
  )     pop (, match []         <- empty = valid!
```

### 2. Expression Evaluation

```
  Infix:    3 + 4 * 2
  Postfix:  3 4 2 * +   (Reverse Polish Notation)
  
  Evaluation using stack:
  Token   Action              Stack
  3       push                [3]
  4       push                [3, 4]
  2       push                [3, 4, 2]
  *       pop 2,4; push 4*2   [3, 8]
  +       pop 8,3; push 3+8   [11]
  Result: 11
```

### 3. Monotonic Stack

A stack that maintains elements in strictly increasing or decreasing order. Used to find the "next greater/smaller element" efficiently.

```
  Next Greater Element:
  Input:  [2, 1, 2, 4, 3]
  Output: [4, 2, 4,-1,-1]
  
  Process RIGHT to LEFT, maintain decreasing stack:
  
  i=4: val=3, stack=[]       -> push 3, result=-1    stack=[3]
  i=3: val=4, stack=[3]      -> pop 3 (3<4), push 4  stack=[4], result=-1
  i=2: val=2, stack=[4]      -> push 2               stack=[4,2], result=4
  i=1: val=1, stack=[4,2]    -> push 1               stack=[4,2,1], result=2
  i=0: val=2, stack=[4,2,1]  -> pop 1 (1<2), push 2  stack=[4,2], result=4
```

---

## Monotonic Stack Template

```python
def next_greater_element(nums):
    """
    For each element, find the next element that is greater.
    Returns -1 if no greater element exists.
    
    Pattern: process from right to left, maintain a decreasing stack.
    Pop elements smaller than current (they can never be the answer
    for anything to the left of current).
    
    Time: O(n) - each element pushed and popped at most once
    Space: O(n)
    """
    n = len(nums)
    result = [-1] * n
    stack = []  # stores values, decreasing from bottom to top
    
    for i in range(n - 1, -1, -1):
        # Pop elements that are not greater than nums[i]
        while stack and stack[-1] <= nums[i]:
            stack.pop()
        
        # If stack is not empty, top is the next greater element
        if stack:
            result[i] = stack[-1]
        
        stack.append(nums[i])
    
    return result


def next_greater_element_left_to_right(nums):
    """
    Alternative: process left to right using indices.
    Stack stores indices of elements waiting for their next greater.
    
    Time: O(n), Space: O(n)
    """
    n = len(nums)
    result = [-1] * n
    stack = []  # stores indices
    
    for i in range(n):
        # Current element is the "next greater" for all smaller
        # elements waiting in the stack
        while stack and nums[stack[-1]] < nums[i]:
            idx = stack.pop()
            result[idx] = nums[i]
        stack.append(i)
    
    return result
```

---

## Solved Examples

### Example 1: Valid Parentheses (LeetCode 20)

**Problem:** Given a string containing `()[]{}`, determine if it's valid.

```python
def is_valid(s: str) -> bool:
    """
    Push opening brackets. On closing bracket, check if top
    of stack has the matching opening bracket.
    
    Time: O(n) - single pass
    Space: O(n) - stack can hold all opening brackets
    """
    stack = []
    matching = {')': '(', ']': '[', '}': '{'}
    
    for char in s:
        if char in matching:
            # Closing bracket: check match
            if not stack or stack[-1] != matching[char]:
                return False
            stack.pop()
        else:
            # Opening bracket: push
            stack.append(char)
    
    return len(stack) == 0  # all brackets must be matched


# --- Tests ---
print(is_valid("()[]{}"))    # True
print(is_valid("(]"))        # False
print(is_valid("([)]"))      # False
print(is_valid("{[]}"))      # True
print(is_valid(""))          # True  (edge case: empty string)
```

---

### Example 2: Min Stack (LeetCode 155)

**Problem:** Design a stack that supports push, pop, top, and retrieving the minimum element, all in O(1) time.

```
  Idea: maintain a parallel stack tracking the minimum at each level.
  
  Operations:     push(5)  push(3)  push(7)  push(2)  pop()
  Main stack:     [5]      [5,3]    [5,3,7]  [5,3,7,2] [5,3,7]
  Min stack:      [5]      [5,3]    [5,3,3]  [5,3,3,2] [5,3,3]
  getMin():        5        3        3        2         3
```

```python
class MinStack:
    """
    Two stacks: one for values, one tracking the running minimum.
    Every push adds the current minimum to the min stack.
    Every pop removes from both stacks.
    
    Time: O(1) for all operations
    Space: O(n) - two stacks of equal size
    """
    
    def __init__(self):
        self.stack = []
        self.min_stack = []
    
    def push(self, val: int):
        self.stack.append(val)
        # Push the smaller of val and current min
        current_min = min(val, self.min_stack[-1] if self.min_stack else val)
        self.min_stack.append(current_min)
    
    def pop(self):
        self.stack.pop()
        self.min_stack.pop()
    
    def top(self) -> int:
        return self.stack[-1]
    
    def getMin(self) -> int:
        return self.min_stack[-1]


# --- Test ---
ms = MinStack()
ms.push(-2); ms.push(0); ms.push(-3)
print(ms.getMin())  # -3
ms.pop()
print(ms.top())     # 0
print(ms.getMin())  # -2
```

---

### Example 3: Daily Temperatures - Monotonic Stack (LeetCode 739)

**Problem:** Given daily temperatures, find how many days you have to wait for a warmer temperature. Return 0 if no future day is warmer.

```
  Input:  [73, 74, 75, 71, 69, 72, 76, 73]
  Output: [ 1,  1,  4,  2,  1,  1,  0,  0]
  
  Stack visualization (stores indices, showing values for clarity):
  
  i=0: 73, stack=[]           -> push 0            stack=[0(73)]
  i=1: 74, stack=[0(73)]      -> 74>73, pop 0,     result[0]=1-0=1
                                  push 1            stack=[1(74)]
  i=2: 75, stack=[1(74)]      -> 75>74, pop 1,     result[1]=2-1=1
                                  push 2            stack=[2(75)]
  i=3: 71, stack=[2(75)]      -> push 3            stack=[2(75),3(71)]
  i=4: 69, stack=[...,3(71)]  -> push 4            stack=[2,3,4(69)]
  i=5: 72, stack=[...,4(69)]  -> 72>69 pop 4       result[4]=5-4=1
                                  72>71 pop 3       result[3]=5-3=2
                                  push 5            stack=[2(75),5(72)]
  i=6: 76, stack=[2(75),5(72)]-> 76>72 pop 5       result[5]=6-5=1
                                  76>75 pop 2       result[2]=6-2=4
                                  push 6            stack=[6(76)]
  i=7: 73, stack=[6(76)]      -> push 7            stack=[6(76),7(73)]
  
  Remaining in stack get 0 (no warmer day).
```

```python
def daily_temperatures(temperatures: list[int]) -> list[int]:
    """
    Monotonic decreasing stack of indices.
    When we find a warmer day, we pop all cooler days from the stack
    and calculate the distance.
    
    Time: O(n) - each index pushed/popped at most once
    Space: O(n) - stack size
    """
    n = len(temperatures)
    result = [0] * n
    stack = []  # stores indices, temperatures are decreasing
    
    for i in range(n):
        # Current temp is the answer for all colder days in stack
        while stack and temperatures[i] > temperatures[stack[-1]]:
            prev_idx = stack.pop()
            result[prev_idx] = i - prev_idx
        stack.append(i)
    
    return result


# --- Test ---
temps = [73, 74, 75, 71, 69, 72, 76, 73]
print(daily_temperatures(temps))  # [1, 1, 4, 2, 1, 1, 0, 0]
```

---

### Example 4: Evaluate Reverse Polish Notation (LeetCode 150)

**Problem:** Evaluate an expression in Reverse Polish Notation (postfix).

```
  Input: ["2","1","+","3","*"]
  
  Token   Stack         Action
  "2"     [2]           push
  "1"     [2, 1]        push
  "+"     [3]           pop 1,2 -> 2+1=3, push
  "3"     [3, 3]        push
  "*"     [9]           pop 3,3 -> 3*3=9, push
  
  Output: 9
```

```python
def eval_rpn(tokens: list[str]) -> int:
    """
    Push numbers. On operator, pop two operands, compute, push result.
    Note: second popped value is the LEFT operand.
    
    Important: Python's // does floor division, but the problem wants
    truncation toward zero. Use int(a/b) instead.
    
    Time: O(n)
    Space: O(n)
    """
    stack = []
    operators = {'+', '-', '*', '/'}
    
    for token in tokens:
        if token in operators:
            b = stack.pop()  # right operand (popped first)
            a = stack.pop()  # left operand
            if token == '+':
                stack.append(a + b)
            elif token == '-':
                stack.append(a - b)
            elif token == '*':
                stack.append(a * b)
            elif token == '/':
                # Truncate toward zero (not floor division)
                stack.append(int(a / b))
        else:
            stack.append(int(token))
    
    return stack[0]


# --- Tests ---
print(eval_rpn(["2","1","+","3","*"]))              # 9
print(eval_rpn(["4","13","5","/","+"]))              # 6
print(eval_rpn(["10","6","9","3","+","-11","*",
                "/","*","17","+","5","+"]))           # 22
```

---

### Example 5: Largest Rectangle in Histogram (LeetCode 84)

**Problem:** Find the largest rectangular area in a histogram.

```
  heights = [2, 1, 5, 6, 2, 3]
  
        6
     5  __
     __|  |
    |  |  |     3
  2 |  |  |  2  __
  __|  |  |__|  |  |
 |  |  |  |  |  |  |
 |__|__|__|__|__|__|
  0  1  2  3  4  5
  
  Largest rectangle: height=5, width=2 (indices 2-3) => area=10
  
  Key insight: for each bar, find how far LEFT and RIGHT it can
  extend (i.e., find the nearest shorter bar on each side).
  This is exactly the "next smaller element" problem => monotonic stack.
```

```python
def largest_rectangle_area(heights: list[int]) -> int:
    """
    Monotonic increasing stack.
    
    When we encounter a bar shorter than the stack top, we pop
    and calculate the area with the popped bar as the shortest bar.
    
    The width extends from the current index (right boundary, exclusive)
    to the new stack top (left boundary, exclusive).
    
    We append -1 as a sentinel at the end to flush remaining bars.
    
    Time: O(n) - each bar pushed and popped at most once
    Space: O(n)
    """
    stack = []  # stores indices, heights are increasing
    max_area = 0
    
    for i, h in enumerate(heights + [0]):  # append 0 to flush stack
        while stack and heights[stack[-1]] > h:
            height = heights[stack.pop()]
            # Width: from current index to previous stack top
            width = i if not stack else i - stack[-1] - 1
            max_area = max(max_area, height * width)
        stack.append(i)
    
    return max_area


# --- Test ---
print(largest_rectangle_area([2, 1, 5, 6, 2, 3]))  # 10
print(largest_rectangle_area([2, 4]))                # 4

# Step-by-step for [2, 1, 5, 6, 2, 3, 0(sentinel)]:
# i=0, h=2: push 0.                          stack=[0]
# i=1, h=1: h[0]=2>1, pop 0. area=2*1=2.     stack=[], push 1. stack=[1]
# i=2, h=5: push 2.                          stack=[1,2]
# i=3, h=6: push 3.                          stack=[1,2,3]
# i=4, h=2: h[3]=6>2, pop 3. w=4-2-1=1, area=6.  stack=[1,2]
#            h[2]=5>2, pop 2. w=4-1-1=2, area=10. stack=[1]
#            push 4.                          stack=[1,4]
# i=5, h=3: push 5.                          stack=[1,4,5]
# i=6, h=0: pop 5. w=6-4-1=1, area=3.        stack=[1,4]
#            pop 4. w=6-1-1=4, area=8.        stack=[1]
#            pop 1. w=6, area=6.              stack=[]
# max_area = 10
```

---

## Edge Cases to Watch

1. **Empty stack pop** - Always check `if stack` before `stack[-1]` or `stack.pop()`
2. **Single element** - Many stack problems have trivial answers for length 1
3. **All same elements** - E.g., monotonic stack with `[3,3,3,3]`
4. **Strictly increasing/decreasing input** - Stack grows to full size or pops immediately
5. **Integer division toward zero** - `int(-7/2) = -3`, not `-4` (Python's `//` gives `-4`)

---

## Real-World Applications

| Application | How Stack is Used |
|---|---|
| Function call stack | Stores return addresses, local variables |
| Undo mechanism (Ctrl+Z) | Push actions, pop to undo |
| Browser back button | Push visited URLs |
| Expression parsing (compilers) | Operator precedence, postfix conversion |
| DFS (iterative) | Stack replaces recursion |
| Syntax checking (linters, IDEs) | Bracket matching |
| Memory management | Stack allocation for local variables |

---

## Practice Problems

| # | Problem | Difficulty | Key Concept |
|---|---|---|---|
| 1 | [Implement Stack using Queues](https://leetcode.com/problems/implement-stack-using-queues/) (LC 225) | Easy | Data structure design |
| 2 | [Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/) (LC 496) | Easy | Monotonic stack |
| 3 | [Baseball Game](https://leetcode.com/problems/baseball-game/) (LC 682) | Easy | Basic stack operations |
| 4 | [Decode String](https://leetcode.com/problems/decode-string/) (LC 394) | Medium | Nested structure with stack |
| 5 | [Asteroid Collision](https://leetcode.com/problems/asteroid-collision/) (LC 735) | Medium | Simulation with stack |
| 6 | [Remove All Adjacent Duplicates In String II](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string-ii/) (LC 1209) | Medium | Stack with counts |
| 7 | [Online Stock Span](https://leetcode.com/problems/online-stock-span/) (LC 901) | Medium | Monotonic stack |
| 8 | [Simplify Path](https://leetcode.com/problems/simplify-path/) (LC 71) | Medium | Stack for path components |
| 9 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) (LC 42) | Hard | Stack or two pointers |
| 10 | [Maximal Rectangle](https://leetcode.com/problems/maximal-rectangle/) (LC 85) | Hard | Histogram stack per row |

---

## Interview Insights (From Real Interviews)

- Monotonic stack signal: "find next/previous greater/smaller element" or "area of histogram"
- For bracket problems: push opening brackets, pop on closing — check match
- Deque (`collections.deque`) in Python supports O(1) append/pop from both ends
- Min Stack: maintain a separate stack of `(value, current_min)` tuples — O(1) getMin without extra computation
- Monotonic stack direction: use increasing stack for "next smaller", decreasing for "next greater"

### Common Mistakes Checklist
- Popping from empty stack — always check before pop
- Using a stack when a deque is needed (for sliding window max, need both ends)
