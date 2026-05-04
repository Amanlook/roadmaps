# Trie (Prefix Tree)

## Structure

A trie stores strings character by character. Each node represents a prefix,
and edges represent characters.

```
Storing: ["apple", "app", "apt", "bat", "bad"]

                (root)
               /      \
              a        b
             /          \
            p            a
           / \          / \
          p   t        t   d
         /    ↑end     ↑end ↑end
        l
       /
      e
      ↑end

Node structure:
  ┌─────────────────────────────────┐
  │ TrieNode                        │
  │  children: dict[char, TrieNode] │
  │  is_end:   bool                 │
  └─────────────────────────────────┘
```

### Why Trie?

```
┌─────────────────────┬──────────────┬───────────────────┐
│ Operation           │ Hash Set     │ Trie              │
├─────────────────────┼──────────────┼───────────────────┤
│ Exact search        │ O(L) avg     │ O(L)              │
│ Prefix search       │ O(n·L) ✗    │ O(L) ✓           │
│ Autocomplete        │ Not natural  │ Natural           │
│ Lexicographic order │ No           │ Yes (DFS)         │
│ Space               │ O(n·L)       │ O(Σ · total chars)│
└─────────────────────┴──────────────┴───────────────────┘
L = word length, n = number of words, Σ = alphabet size
```

---

## Core Operations

### Insert

```
Insert "app" into trie:

Step 1:  root → 'a'?  No → create node
            (root)
              |
              a

Step 2:  a → 'p'?  No → create node
            (root)
              |
              a
              |
              p

Step 3:  p → 'p'?  No → create node, mark end
            (root)
              |
              a
              |
              p
              |
              p ← is_end = True
```

### Search vs StartsWith

```
Trie contains: "apple", "app"

search("app")      → True  (node exists AND is_end = True)
search("ap")       → False (node exists BUT is_end = False)
starts_with("ap")  → True  (node exists, is_end doesn't matter)
search("apex")     → False (no 'e' child from 'p')
```

---

## Solved Examples

### 1. Implement Trie (LC 208)

```python
class TrieNode:
    __slots__ = ['children', 'is_end']

    def __init__(self):
        self.children: dict[str, 'TrieNode'] = {}
        self.is_end = False


class Trie:
    """
    Insert:      O(L)  time, O(L) space worst case
    Search:      O(L)  time, O(1) space
    StartsWith:  O(L)  time, O(1) space
    L = length of word
    """

    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_end = True

    def search(self, word: str) -> bool:
        node = self._find(word)
        return node is not None and node.is_end

    def starts_with(self, prefix: str) -> bool:
        return self._find(prefix) is not None

    def _find(self, prefix: str) -> TrieNode | None:
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return None
            node = node.children[ch]
        return node


# Usage
trie = Trie()
trie.insert("apple")
trie.insert("app")
print(trie.search("apple"))       # True
print(trie.search("app"))         # True
print(trie.search("ap"))          # False
print(trie.starts_with("ap"))     # True
```

---

### 2. Word Search II (LC 212)

**Problem:** Given a 2D board and a list of words, find all words that can be
formed by adjacent cells (each cell used at most once per word).

**Strategy:** Build a trie from the word list, then DFS from every cell. The trie
prunes impossible paths early.

```
Board:              Words: ["oath","pea","eat","rain"]
  o  a  a  n
  e  t  a  e         Trie:
  i  h  k  r             (root)
  i  f  l  v             / |  \  \
                         o  p  e  r
                         |  |  |  |
                         a  e  a  a
                         |  |  |  |
                         t  a  t  i
                         |        |
                         h        n

Found: "oath", "eat"
```

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.word = None   # store complete word at end node


def find_words(board: list[list[str]], words: list[str]) -> list[str]:
    """
    Time:  O(M·N · 4^L) worst case, but trie pruning makes it much faster
    Space: O(total characters in words)
    M, N = board dimensions, L = max word length
    """
    # Build trie
    root = TrieNode()
    for w in words:
        node = root
        for ch in w:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.word = w

    result = []
    rows, cols = len(board), len(board[0])

    def dfs(r: int, c: int, parent: TrieNode):
        ch = board[r][c]
        node = parent.children.get(ch)
        if not node:
            return

        if node.word:
            result.append(node.word)
            node.word = None       # avoid duplicates

        board[r][c] = '#'          # mark visited
        for dr, dc in [(-1,0),(1,0),(0,-1),(0,1)]:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and board[nr][nc] != '#':
                dfs(nr, nc, node)
        board[r][c] = ch           # restore

        # Prune: remove leaf nodes to speed up future searches
        if not node.children:
            del parent.children[ch]

    for r in range(rows):
        for c in range(cols):
            if board[r][c] in root.children:
                dfs(r, c, root)

    return result


board = [
    ["o","a","a","n"],
    ["e","t","a","e"],
    ["i","h","k","r"],
    ["i","f","l","v"]
]
print(find_words(board, ["oath","pea","eat","rain"]))
# ["oath", "eat"]
```

---

### 3. Design Add and Search Words (LC 211)

**Problem:** Support `addWord(word)` and `search(word)` where `search` can
contain `.` which matches any character.

```python
class WordDictionary:
    """
    addWord:  O(L)
    search:   O(L) without dots, O(26^d · L) worst case with d dots
    """

    def __init__(self):
        self.root = TrieNode()

    def add_word(self, word: str) -> None:
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_end = True

    def search(self, word: str) -> bool:
        def dfs(node: TrieNode, i: int) -> bool:
            if i == len(word):
                return node.is_end
            ch = word[i]
            if ch == '.':
                # Try every child
                return any(dfs(child, i + 1) for child in node.children.values())
            if ch not in node.children:
                return False
            return dfs(node.children[ch], i + 1)

        return dfs(self.root, 0)


wd = WordDictionary()
wd.add_word("bad")
wd.add_word("dad")
wd.add_word("mad")
print(wd.search(".ad"))    # True (matches bad, dad, mad)
print(wd.search("b.."))    # True (matches bad)
print(wd.search("b.d"))    # True
print(wd.search("..e"))    # False
```

---

### 4. Longest Word in Dictionary (LC 720)

**Problem:** Find the longest word that can be built one character at a time,
where each prefix is also a valid word. Among ties, pick lexicographically smallest.

```
words = ["a", "banana", "app", "ap", "apply", "apple", "appl"]

Valid build chains:
  a → ap → app → appl → apple  (length 5)  ✓
  a → ap → app → appl → apply  (length 5)
  "apple" < "apply" lexicographically → answer is "apple"
```

```python
def longest_word(words: list[str]) -> str:
    """
    Insert all words, then BFS/DFS keeping only nodes where is_end is True.
    Time: O(sum of word lengths)   Space: O(sum of word lengths)
    """
    # Build trie
    root = TrieNode()
    root.is_end = True  # empty prefix is valid starting point
    for w in words:
        node = root
        for ch in w:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_end = True
        node.word = w

    # BFS: only follow nodes that are end-of-word (buildable)
    from collections import deque
    queue = deque([root])
    result = ""

    while queue:
        node = queue.popleft()
        for ch in sorted(node.children):  # lexicographic order
            child = node.children[ch]
            if child.is_end:
                if child.word and len(child.word) > len(result):
                    result = child.word
                queue.append(child)

    return result


print(longest_word(["a","banana","app","ap","apply","apple","appl"]))
# "apple"
```

---

## Applications

```
┌──────────────────────┬─────────────────────────────────────────┐
│ Application          │ How Trie Helps                          │
├──────────────────────┼─────────────────────────────────────────┤
│ Autocomplete         │ starts_with(prefix) → DFS to find all  │
│                      │ completions                             │
│ Spell checker        │ Search with edit-distance tolerance     │
│ IP routing           │ Longest prefix match on bit-level trie  │
│ Word games           │ Validate words, prune invalid paths     │
│ Phone directory      │ T9 predictive text                      │
│ DNA sequence search  │ Alphabet = {A, C, G, T}, Σ = 4         │
└──────────────────────┴─────────────────────────────────────────┘
```

---

## Complexity Summary

```
┌──────────────────────────────┬──────────┬──────────────────────┐
│ Operation                    │ Time     │ Space                │
├──────────────────────────────┼──────────┼──────────────────────┤
│ Insert word of length L      │ O(L)     │ O(L) worst case      │
│ Search exact word            │ O(L)     │ O(1)                 │
│ Search with prefix           │ O(L)     │ O(1)                 │
│ Delete word                  │ O(L)     │ O(1)                 │
│ Build trie from N words      │ O(N·L)   │ O(N·L·Σ) worst case  │
│ Word Search II (M×N board)   │ O(MN·4^L)│ O(total chars)       │
└──────────────────────────────┴──────────┴──────────────────────┘
```

---

## Practice Problems

| # | Problem | Difficulty | Key Idea |
|---|---------|-----------|----------|
| 1 | Replace Words (LC 648) | Medium | Find shortest prefix in trie |
| 2 | Map Sum Pairs (LC 677) | Medium | Trie + store values at nodes |
| 3 | Maximum XOR of Two Numbers (LC 421) | Medium | Bit-level trie, greedy bit choice |
| 4 | Palindrome Pairs (LC 336) | Hard | Reverse words in trie, check complements |
| 5 | Search Suggestions System (LC 1268) | Medium | Trie + DFS for top 3 suggestions |
| 6 | Stream of Characters (LC 1032) | Hard | Reverse trie, match suffix |
