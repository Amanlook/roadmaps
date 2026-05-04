# DSA Interview Strategy

## The 4-Step Problem-Solving Framework

### Step 1: Understand (3-5 minutes)
- Restate the problem in your own words
- Clarify input/output format, types, and constraints
- Ask about edge cases: empty input, single element, negative numbers, duplicates
- Ask about constraints: input size (determines acceptable time complexity), value ranges
- Write down 2-3 examples, including at least one edge case

**Questions to always ask:**
- Can the input contain duplicates?
- Is the input sorted?
- Can I modify the input in place?
- What should I return if no valid answer exists?
- What's the expected input size? (This hints at acceptable complexity)

### Step 2: Plan (5-8 minutes)
- Start with brute force: state it explicitly, analyze its complexity
- Identify the bottleneck in brute force
- Consider which data structure or technique eliminates that bottleneck
- State your optimized approach and walk through it with an example
- Confirm time and space complexity before coding

**Pattern recognition checklist:**
- Sorted array? -> Binary search or two pointers
- Finding pairs/triplets? -> Two pointers or hash map
- Subarray/substring? -> Sliding window
- Tree/graph traversal? -> BFS or DFS
- Optimal substructure + overlapping subproblems? -> DP
- "All permutations/combinations"? -> Backtracking
- "Top K" or "Kth largest"? -> Heap
- String matching? -> Trie or rolling hash
- Range queries? -> Segment tree or prefix sum
- Connected components? -> Union-Find

### Step 3: Implement (15-20 minutes)
- Write clean, modular code with meaningful variable names
- Use helper functions to keep logic readable
- Talk through what you're writing as you write it
- Don't optimize prematurely; get a correct solution first
- Handle edge cases explicitly at the start of the function

**Code quality signals interviewers notice:**
- Consistent naming conventions
- Helper functions for repeated logic
- Guard clauses for edge cases
- No magic numbers; use named constants

### Step 4: Verify (3-5 minutes)
- Trace through your code with the examples from Step 1
- Don't just say "this looks right"; actually walk through line by line
- Check off-by-one errors in loops and indices
- Verify edge cases mentally or by tracing
- State final time and space complexity

---

## Framework for Thinking Out Loud

Interviewers can't evaluate what they can't hear. Silence is the biggest mistake candidates make.

### What to say at each stage:

**While reading the problem:**
> "So the problem is asking me to... Let me make sure I understand the constraints..."

**While planning:**
> "My first instinct is brute force, which would be O(n^2) because... But I think we can do better by using a hash map to..."

**When stuck:**
> "Let me think about what information I'm recomputing. I notice that... which suggests I could use..."

**While coding:**
> "I'm initializing my hash map here to store... Now I'm iterating through the array, and for each element I check if..."

**When you make a mistake:**
> "Wait, I think there's an issue here. Let me re-examine this condition... Yes, it should be less-than, not less-than-or-equal because..."

### Things to avoid:
- Long silences (more than 30 seconds)
- Saying "I don't know" without following up with an attempt
- Jumping to code without explaining your approach
- Narrating syntax ("now I write open paren"); explain logic instead

---

## Time Management in 45-Minute Interviews

| Phase | Time | Activity |
|-------|------|----------|
| 0:00-0:05 | 5 min | Understand the problem, ask clarifying questions |
| 0:05-0:12 | 7 min | Discuss brute force, optimize, agree on approach |
| 0:12-0:30 | 18 min | Implement the solution |
| 0:30-0:35 | 5 min | Test with examples, fix bugs |
| 0:35-0:40 | 5 min | Follow-up questions or optimizations |
| 0:40-0:45 | 5 min | Your questions for the interviewer |

**If you're running behind:**
- At 20 minutes with no working approach: ask for a hint
- At 30 minutes with incomplete code: verbally explain remaining logic
- Never sacrifice correctness for speed; a partial correct solution beats a complete wrong one

---

## How to Handle Hints

Hints are not failures. Interviewers give hints because they want you to succeed.

**When you receive a hint:**
1. Pause and actually think about it (don't just say "oh yeah")
2. Connect it to what you already know: "Oh, so if I use a stack here, I can track the previous minimums because..."
3. Acknowledge it naturally: "That's a good point, I hadn't considered using that structure"
4. Integrate it into your solution and continue

**When you're stuck and need a hint:**
- Share your thought process: "I'm thinking about using X but I'm running into Y"
- Ask targeted questions: "Would a greedy approach work here?" rather than "What do I do?"
- Show partial progress: "I can solve this in O(n^2) but I feel like there's a way to use sorted order to do better"

**What interviewers think about hints:**
- 0 hints: Strong signal, but not required for a hire
- 1-2 hints: Completely normal, still a hire if you execute well after
- 3+ major hints: Yellow flag, depends on how you used them
- Ignoring hints: Red flag

---

## Common FAANG DSA Questions (Top 30)

### Google (known for: graphs, DP, string manipulation)
1. Word Ladder (BFS on implicit graph)
2. Longest Increasing Path in a Matrix (DFS + memoization)
3. Median of Two Sorted Arrays (binary search)
4. Serialize and Deserialize Binary Tree (preorder traversal)
5. Minimum Window Substring (sliding window)
6. Course Schedule (topological sort)

### Meta/Facebook (known for: arrays, strings, trees, graphs)
1. Valid Palindrome II (two pointers with skip)
2. Binary Tree Vertical Order Traversal (BFS + column tracking)
3. Random Pick with Weight (prefix sum + binary search)
4. Lowest Common Ancestor of Binary Tree (recursive DFS)
5. Alien Dictionary (topological sort)
6. Buildings with Ocean View (monotonic stack / reverse scan)

### Amazon (known for: BFS/DFS, arrays, design-heavy coding)
1. Number of Islands (BFS/DFS grid traversal)
2. LRU Cache (hash map + doubly linked list)
3. Word Search II (trie + backtracking)
4. Merge Intervals (sort + sweep)
5. Two Sum / Three Sum (hash map / two pointers)
6. Min Cost to Connect All Points (Prim's / Kruskal's MST)

### Apple (known for: arrays, linked lists, trees)
1. Three Sum (sort + two pointers)
2. Trapping Rain Water (two pointers or stack)
3. Valid Parentheses (stack)
4. Merge K Sorted Lists (min-heap)
5. Spiral Matrix (simulation)
6. Flatten Nested List Iterator (stack + iterator pattern)

### Microsoft (known for: arrays, trees, DP, design)
1. Add Two Numbers (linked list arithmetic)
2. Group Anagrams (hash map with sorted key)
3. Reverse Nodes in K-Group (linked list manipulation)
4. Maximum Subarray (Kadane's algorithm)
5. Longest Substring Without Repeating Characters (sliding window)
6. Clone Graph (BFS/DFS with visited map)

---

## What Interviewers Are Really Looking For

### The evaluation rubric (what most companies use internally):

**1. Problem Solving (40% of evaluation)**
- Can you break down an unfamiliar problem?
- Do you recognize patterns and apply the right technique?
- Can you optimize from brute force to efficient solution?
- How do you handle being stuck?

**2. Coding Ability (30% of evaluation)**
- Is your code correct on the first pass?
- Is it clean and readable?
- Do you handle edge cases?
- Can you translate your plan to code quickly?

**3. Communication (20% of evaluation)**
- Do you explain your thought process clearly?
- Do you ask good clarifying questions?
- Can you discuss trade-offs between approaches?
- Do you respond well to hints and feedback?

**4. Verification (10% of evaluation)**
- Do you test your own code?
- Can you identify and fix bugs?
- Do you analyze time and space complexity correctly?

### What does NOT matter (as much as you think):
- Memorizing the exact optimal solution
- Writing syntactically perfect code (minor syntax errors are fine)
- Solving every problem without any hints
- Speed of arriving at the answer (quality > speed)

---

## How to Practice Effectively

### The 3-Phase Practice Plan

**Phase 1: Pattern Building (Weeks 1-4)**
- Study one pattern per day (two pointers, sliding window, BFS, etc.)
- Solve 3-5 problems per pattern
- Focus on recognizing when to apply each pattern
- Don't time yourself yet

**Phase 2: Mixed Practice (Weeks 5-8)**
- Solve problems randomly (use LeetCode random or curated lists)
- Time yourself: 25 minutes per medium, 40 minutes per hard
- After each problem, write a one-line summary of the key insight
- Review problems you got wrong every weekend

**Phase 3: Simulation (Weeks 9-12)**
- Do full mock interviews (use Pramp, interviewing.io, or a friend)
- Practice thinking out loud with every problem
- Simulate real conditions: no IDE autocomplete, whiteboard or plain editor
- Record yourself and review for communication gaps

### Practice rules:
1. **Don't look at solutions before spending 30 minutes.** Struggling is where learning happens.
2. **After solving, always read the editorial.** There's almost always a cleaner approach.
3. **Revisit problems you struggled with after 3 days, then after 7 days.** Spaced repetition works.
4. **Track your patterns.** Keep a spreadsheet: problem name, pattern used, got it right (y/n), time taken.
5. **Quality over quantity.** 200 problems solved well beats 500 problems speed-run with solutions open.

### Recommended problem lists:
- Blind 75 (the original curated list, covers all major patterns)
- NeetCode 150 (expanded version with better organization)
- LeetCode company-tagged problems (sort by frequency, last 6 months)
- Sean Prashad's LeetCode Patterns (organized by technique)

### Weekly schedule example:
| Day | Focus |
|-----|-------|
| Mon | 2 new problems (timed) |
| Tue | 2 new problems (timed) |
| Wed | Review Monday's problems + 1 new hard |
| Thu | 2 new problems (timed) |
| Fri | Review the week's mistakes |
| Sat | 1 full mock interview |
| Sun | Rest or light review |
