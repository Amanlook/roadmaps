# Strings - Complete Foundation Guide

## 1. Concept Overview

A **string** is a sequence of characters. In Python, strings are **immutable** — any modification creates a new string object.

### Why This Matters for DSA
- Concatenation in a loop is O(n^2) — use `"".join(list)` instead
- Slicing `s[i:j]` creates a new string in O(j-i) time and space
- Comparing two strings is O(min(len(s1), len(s2)))

### String Memory Layout

```
s = "hello"

Python string object:
+----------+---+---+---+---+---+
| metadata | h | e | l | l | o |
+----------+---+---+---+---+---+
  (type,      contiguous character storage
   length,    (immutable - cannot change in place)
   hash,
   etc.)

s[2] → 'l'   O(1) index access (like an array of chars)
```

### Immutability Visualized

```
s = "hello"
s = s + " world"    # does NOT modify original

Step 1:  s ──→ "hello"           (original object)
Step 2:  allocate new:  "hello world"
Step 3:  s ──→ "hello world"     (s now points to new object)
                "hello"          (old object, will be garbage collected)

This is why loop concatenation is O(n^2):
  s = ""
  for c in chars:    # n iterations
      s += c         # each creates new string of growing length
                     # total work: 1 + 2 + 3 + ... + n = O(n^2)
```

### Encoding Basics

| Encoding | Bytes/Char | Notes |
|---|---|---|
| ASCII | 1 | 128 characters (a-z, A-Z, 0-9, symbols) |
| UTF-8 | 1-4 | Variable width, backward compatible with ASCII |
| UTF-16 | 2-4 | Used by Java, JavaScript internally |

Python 3 strings are Unicode (UTF-8 by default for source files). `ord('a')` = 97, `chr(97)` = 'a'.

---

## 2. Core Operations & Complexities

| Operation | Time | Notes |
|---|---|---|
| `s[i]` access | O(1) | Direct index |
| `s[i:j]` slice | O(j-i) | Creates new string |
| `s + t` concatenate | O(len(s)+len(t)) | New string allocated |
| `s == t` compare | O(min(n,m)) | Character by character |
| `c in s` membership | O(n) | Linear scan |
| `s.find(t)` | O(n*m) | Naive; O(n) with KMP |
| `s.replace(a,b)` | O(n) | Scans and rebuilds |
| `"".join(list)` | O(total chars) | Efficient concatenation |

---

## 3. Key Techniques & Patterns

### Pattern 1: Palindrome Checking (Two Pointers)

```
s = "racecar"

left →               ← right
  r  a  c  e  c  a  r
  ^                 ^     r == r ✓
     ^           ^        a == a ✓
        ^     ^           c == c ✓
           ^              single char, done → palindrome!
```

```python
def is_palindrome(s: str) -> bool:
    """Check if string is palindrome. O(n) time, O(1) space."""
    left, right = 0, len(s) - 1
    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1
    return True
```

---

### Pattern 2: Anagram Detection (Frequency Count)

Two strings are anagrams if they have the same character frequencies.

```
"listen" → {l:1, i:1, s:1, t:1, e:1, n:1}
"silent" → {s:1, i:1, l:1, e:1, n:1, t:1}
Same frequencies → anagram ✓
```

```python
from collections import Counter

def is_anagram(s: str, t: str) -> bool:
    """Check if t is an anagram of s. O(n) time, O(1) space (26 chars max)."""
    return Counter(s) == Counter(t)

# Manual approach (interview-friendly):
def is_anagram_manual(s: str, t: str) -> bool:
    if len(s) != len(t):
        return False
    freq = [0] * 26
    for c in s:
        freq[ord(c) - ord('a')] += 1
    for c in t:
        freq[ord(c) - ord('a')] -= 1
    return all(f == 0 for f in freq)
```

---

### Pattern 3: KMP String Matching (Overview)

**Problem:** Find pattern `p` in text `t`.

**Naive:** O(n*m) — for each position in text, compare entire pattern.

**KMP:** O(n+m) — precompute a **failure function** (LPS array) to avoid re-comparing characters.

```
Text:    "ABABDABACDABABCABAB"
Pattern: "ABABCABAB"

LPS array for pattern:
Pattern:  A  B  A  B  C  A  B  A  B
LPS:      0  0  1  2  0  1  2  3  4

When mismatch at position j in pattern:
  → jump to LPS[j-1] instead of starting over
  → avoids redundant comparisons

Visualization of match:
Text:     A B A B D A B A C D A B A B C A B A B
Pattern:  A B A B C                              ✗ at index 4
              A B A B C                          ✗ (jumped using LPS)
                        ...
                              A B A B C A B A B  ✓ match found!
```

```python
def kmp_search(text: str, pattern: str) -> int:
    """
    Find first occurrence of pattern in text using KMP.
    
    Time:  O(n + m) — n=len(text), m=len(pattern)
    Space: O(m)     — LPS array
    """
    if not pattern:
        return 0
    
    # Build LPS (Longest Proper Prefix which is also Suffix)
    lps = [0] * len(pattern)
    length = 0
    i = 1
    while i < len(pattern):
        if pattern[i] == pattern[length]:
            length += 1
            lps[i] = length
            i += 1
        elif length > 0:
            length = lps[length - 1]  # don't increment i
        else:
            lps[i] = 0
            i += 1
    
    # Search
    i = j = 0  # i for text, j for pattern
    while i < len(text):
        if text[i] == pattern[j]:
            i += 1
            j += 1
        elif j > 0:
            j = lps[j - 1]
        else:
            i += 1
        
        if j == len(pattern):
            return i - j  # match found at index i-j
    
    return -1  # no match
```

---

### Pattern 4: Character Frequency with Fixed Array

When dealing with lowercase English letters, use `[0] * 26` instead of a hash map for O(1) space (constant).

```python
def char_frequency(s: str) -> list[int]:
    """Count character frequencies using array. O(n) time, O(1) space."""
    freq = [0] * 26
    for c in s:
        freq[ord(c) - ord('a')] += 1
    return freq
```

---

## 4. Solved Examples

### Example 1: Valid Palindrome (LeetCode #125)

**Problem:** Check if string is a palindrome, considering only alphanumeric characters, ignoring case.

```python
def is_palindrome(s: str) -> bool:
    """
    Valid palindrome ignoring non-alphanumeric and case.
    
    Time:  O(n) — each character visited at most once
    Space: O(1) — two pointers only
    """
    left, right = 0, len(s) - 1
    
    while left < right:
        # Skip non-alphanumeric from left
        while left < right and not s[left].isalnum():
            left += 1
        # Skip non-alphanumeric from right
        while left < right and not s[right].isalnum():
            right -= 1
        
        if s[left].lower() != s[right].lower():
            return False
        
        left += 1
        right -= 1
    
    return True

# Walkthrough: s = "A man, a plan, a canal: Panama"
# After filtering: "amanaplanacanalpanama"
# Two pointers converge to center — all match → True
```

---

### Example 2: Longest Substring Without Repeating Characters (LeetCode #3)

**Problem:** Find the length of the longest substring without repeating characters.

**Approach:** Sliding window with a hash set / hash map.

```
s = "abcabcbb"

Window expansion and contraction:
  [a] b c a b c b b      → len=1
  [a b] c a b c b b      → len=2
  [a b c] a b c b b      → len=3
   a [b c a] b c b b     → 'a' repeated, shrink from left, len=3
   a b [c a b] c b b     → len=3
   a b c [a b c] b b     → len=3
   a b c a b [c b] b     → len=2
   a b c a b c [b] b     → len=1
                          → answer = 3
```

```python
def length_of_longest_substring(s: str) -> int:
    """
    Longest substring without repeating characters.
    
    Time:  O(n) — each character added/removed from window at most once
    Space: O(min(n, 26)) — character set in window
    """
    char_index = {}  # char -> most recent index
    max_len = 0
    left = 0
    
    for right, char in enumerate(s):
        # If char seen and its last position is within current window
        if char in char_index and char_index[char] >= left:
            left = char_index[char] + 1  # shrink window past duplicate
        
        char_index[char] = right
        max_len = max(max_len, right - left + 1)
    
    return max_len
```

---

### Example 3: Group Anagrams (LeetCode #49)

**Problem:** Group strings that are anagrams of each other.

**Approach:** Sorted string as key, or character frequency tuple as key.

```python
from collections import defaultdict

def group_anagrams(strs: list[str]) -> list[list[str]]:
    """
    Group anagrams together.
    
    Time:  O(n * k log k) — n strings, each of avg length k (for sorting)
    Space: O(n * k) — storing all strings in hash map
    
    Alternative: use frequency tuple as key for O(n * k) time.
    """
    groups = defaultdict(list)
    for s in strs:
        key = tuple(sorted(s))  # anagrams have same sorted form
        groups[key].append(s)
    return list(groups.values())

# O(n*k) version using frequency as key:
def group_anagrams_optimal(strs: list[str]) -> list[list[str]]:
    groups = defaultdict(list)
    for s in strs:
        freq = [0] * 26
        for c in s:
            freq[ord(c) - ord('a')] += 1
        groups[tuple(freq)].append(s)
    return list(groups.values())

# Example:
# Input: ["eat","tea","tan","ate","nat","bat"]
# Keys:  "aet" → ["eat","tea","ate"]
#        "ant" → ["tan","nat"]
#        "abt" → ["bat"]
```

---

### Example 4: Longest Palindromic Substring (LeetCode #5)

**Problem:** Find the longest palindromic substring.

**Approach:** Expand around each center. A palindrome mirrors around its center. There are `2n-1` centers (each char + each gap between chars).

```
s = "babad"

Expand from each center:
  Center 'b'(0):   "b"       → len 1
  Center gap(0,1):  --        → len 0
  Center 'a'(1):   "bab"     → len 3  ← candidate
  Center gap(1,2):  --        → len 0
  Center 'b'(2):   "aba"     → len 3  ← candidate
  Center gap(2,3):  --        → len 0
  Center 'a'(3):   "a"       → len 1
  Center gap(3,4):  --        → len 0
  Center 'd'(4):   "d"       → len 1

Answer: "bab" or "aba" (length 3)
```

```python
def longest_palindrome(s: str) -> str:
    """
    Find longest palindromic substring via expand-around-center.
    
    Time:  O(n^2) — n centers, each expansion up to O(n)
    Space: O(1)   — only tracking start and length
    """
    if len(s) < 2:
        return s
    
    start = 0
    max_len = 1
    
    def expand(left: int, right: int) -> None:
        nonlocal start, max_len
        while left >= 0 and right < len(s) and s[left] == s[right]:
            if right - left + 1 > max_len:
                start = left
                max_len = right - left + 1
            left -= 1
            right += 1
    
    for i in range(len(s)):
        expand(i, i)      # odd-length palindromes
        expand(i, i + 1)  # even-length palindromes
    
    return s[start:start + max_len]
```

---

### Example 5: String to Integer (atoi) (LeetCode #8)

**Problem:** Implement `atoi` — convert string to 32-bit signed integer with edge case handling.

```python
def my_atoi(s: str) -> int:
    """
    Convert string to integer with overflow clamping.
    
    Time:  O(n)
    Space: O(1)
    """
    INT_MAX = 2**31 - 1   # 2147483647
    INT_MIN = -(2**31)    # -2147483648
    
    i = 0
    n = len(s)
    
    # Step 1: Skip leading whitespace
    while i < n and s[i] == ' ':
        i += 1
    
    if i == n:
        return 0
    
    # Step 2: Handle sign
    sign = 1
    if s[i] in ('+', '-'):
        sign = -1 if s[i] == '-' else 1
        i += 1
    
    # Step 3: Convert digits
    result = 0
    while i < n and s[i].isdigit():
        digit = int(s[i])
        
        # Check overflow before adding
        if result > (INT_MAX - digit) // 10:
            return INT_MAX if sign == 1 else INT_MIN
        
        result = result * 10 + digit
        i += 1
    
    return sign * result
```

---

## 5. Practice Problems

| # | Problem | Difficulty | LeetCode | Key Technique |
|---|---------|-----------|----------|---------------|
| 1 | Valid Anagram | Easy | #242 | Frequency count |
| 2 | First Unique Character in a String | Easy | #387 | Frequency count |
| 3 | Reverse String | Easy | #344 | Two pointers |
| 4 | Longest Common Prefix | Easy | #14 | Vertical/horizontal scan |
| 5 | String Compression | Medium | #443 | Two pointers |
| 6 | Longest Repeating Character Replacement | Medium | #424 | Sliding window |
| 7 | Palindromic Substrings | Medium | #647 | Expand around center |
| 8 | Decode Ways | Medium | #91 | Dynamic programming |
| 9 | Minimum Window Substring | Hard | #76 | Sliding window + freq map |
| 10 | Edit Distance | Hard | #72 | 2D dynamic programming |

---

## 6. Common Mistakes

1. **Loop concatenation** — `s += char` in a loop is O(n^2). Use `parts = []; parts.append(char); "".join(parts)`.
2. **Forgetting immutability** — Convert to list for in-place modifications: `chars = list(s)`.
3. **Case sensitivity** — Always clarify whether comparison is case-insensitive. Use `.lower()`.
4. **Not handling empty string** — Check `if not s` before accessing `s[0]`.
5. **Unicode surprises** — `len("cafe\u0301")` is 5, not 4. The accent is a separate code point.
6. **Off-by-one in slicing** — `s[i:j]` includes `i`, excludes `j`.

---

## 7. Edge Cases Checklist

- Empty string `""`
- Single character `"a"`
- All same characters `"aaaa"`
- String with spaces, special characters
- Very long strings (performance matters)
- Unicode / non-ASCII characters
- Palindromes of even and odd length
- Case: `"A"` vs `"a"`

---

## 8. Real-World Applications

| Application | How Strings Are Used |
|---|---|
| Search engines | Pattern matching, tokenization, indexing |
| Compilers | Lexical analysis, parsing source code |
| Bioinformatics | DNA sequence matching (KMP, suffix arrays) |
| Data validation | Regex matching for emails, URLs, formats |
| Compression | Huffman coding, LZ77 (repeated substring detection) |
| Cryptography | Hashing, encoding/decoding |
