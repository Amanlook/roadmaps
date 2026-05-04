# Bit Manipulation

## Binary Representation

```
Decimal 13 in binary:

  8   4   2   1       (powers of 2)
  ┌───┬───┬───┬───┐
  │ 1 │ 1 │ 0 │ 1 │   = 8 + 4 + 0 + 1 = 13
  └───┴───┴───┴───┘
  bit3 bit2 bit1 bit0

  MSB ──────────► LSB
  (most significant)  (least significant)

Negative numbers (two's complement, 8-bit):
   13 = 0000 1101
  -13 = 1111 0011   (flip all bits, add 1)
```

---

## Bitwise Operators

### AND (`&`) — both bits must be 1

```
    1 0 1 1  (11)        Use cases:
  & 1 1 0 1  (13)        - Check if bit is set:  n & (1 << k)
  ---------              - Clear bits:  n & mask
    1 0 0 1  (9)         - Check even/odd:  n & 1
```

### OR (`|`) — either bit is 1

```
    1 0 1 1  (11)        Use cases:
  | 1 1 0 1  (13)        - Set a bit:  n | (1 << k)
  ---------              - Combine flags
    1 1 1 1  (15)
```

### XOR (`^`) — bits must differ

```
    1 0 1 1  (11)        Use cases:
  ^ 1 1 0 1  (13)        - Toggle a bit:  n ^ (1 << k)
  ---------              - Find unique element (a ^ a = 0)
    0 1 1 0  (6)         - Swap without temp: a ^= b; b ^= a; a ^= b
```

### NOT (`~`) — flip all bits

```
  ~ 0000 1101  (13)      In Python (arbitrary precision):
    1111 0010  (-14)        ~n == -(n+1)
```

### Left Shift (`<<`) — multiply by 2^k

```
    0000 1101 << 2        Use case:
    0011 0100  (52)       - Fast multiply: n << k == n * 2^k
                          - Create mask: 1 << k
```

### Right Shift (`>>`) — divide by 2^k (floor)

```
    0000 1101 >> 2        Use case:
    0000 0011  (3)        - Fast divide: n >> k == n // 2^k
```

---

## Cheat Sheet of Bit Tricks

```
┌───────────────────────────────┬───────────────────────┬──────────────────┐
│ Operation                     │ Formula               │ Example (n=12)   │
│                               │                       │ 12 = 1100        │
├───────────────────────────────┼───────────────────────┼──────────────────┤
│ Check if even                 │ (n & 1) == 0          │ 1100 & 1 = 0 ✓  │
│ Check if odd                  │ (n & 1) == 1          │                  │
│ Check if power of 2           │ n > 0 and n&(n-1)==0  │ 1100&1011=1000 ✗│
│ Check if k-th bit set         │ (n >> k) & 1          │ k=2: 11 & 1 = 1 │
│ Set k-th bit                  │ n | (1 << k)          │ k=0: 1100|1=1101│
│ Clear k-th bit                │ n & ~(1 << k)         │ k=2: 1100&1011  │
│                               │                       │       = 1000    │
│ Toggle k-th bit               │ n ^ (1 << k)          │ k=2: 1100^0100  │
│                               │                       │       = 1000    │
│ Isolate rightmost set bit     │ n & (-n)              │ 1100&0100=0100  │
│ Turn off rightmost set bit    │ n & (n - 1)           │ 1100&1011=1000  │
│ Count set bits (Brian K.)     │ while n: n&=n-1; c+=1 │ 2 iterations    │
│ Check if all bits set (k bits)│ n == (1 << k) - 1     │                  │
│ Swap a and b                  │ a^=b; b^=a; a^=b      │                  │
│ Get lowest set bit position   │ (n & -n).bit_length()-1│ = 2             │
│ Multiply by 2^k               │ n << k                │ n<<1 = 11000=24 │
│ Divide by 2^k                 │ n >> k                │ n>>1 = 110 = 6  │
│ Modulo 2^k                    │ n & ((1 << k) - 1)    │ n&3 = 1100&11=0 │
└───────────────────────────────┴───────────────────────┴──────────────────┘
```

### Visual: Isolate Rightmost Set Bit

```
n       = 1 0 1 0 0   (20)
-n      = 0 1 1 0 0   (two's complement)
n & -n  = 0 0 1 0 0   (4)  ← rightmost set bit isolated
```

### Visual: Turn Off Rightmost Set Bit

```
n       = 1 0 1 0 0   (20)
n - 1   = 1 0 0 1 1   (19)
n&(n-1) = 1 0 0 0 0   (16) ← rightmost 1 turned off
```

---

## Solved Examples

### 1. Single Number (LC 136)

**Problem:** Every element appears twice except one. Find it.

**Key insight:** `a ^ a = 0` and `a ^ 0 = a`. XOR all elements.

```python
def single_number(nums: list[int]) -> int:
    """
    Time: O(n)   Space: O(1)
    """
    result = 0
    for n in nums:
        result ^= n
    return result

# [4, 1, 2, 1, 2]
# 4 ^ 1 ^ 2 ^ 1 ^ 2
# = 4 ^ (1^1) ^ (2^2)
# = 4 ^ 0 ^ 0 = 4
print(single_number([4, 1, 2, 1, 2]))  # 4
```

---

### 2. Number of 1 Bits / Hamming Weight (LC 191)

**Problem:** Count the number of set bits in an integer.

```python
def hamming_weight(n: int) -> int:
    """
    Brian Kernighan's algorithm: n & (n-1) drops the lowest set bit.
    Time: O(k) where k = number of set bits   Space: O(1)
    """
    count = 0
    while n:
        n &= n - 1   # clear lowest set bit
        count += 1
    return count

# n = 11 (1011) → 1010 → 1000 → 0  →  3 set bits
print(hamming_weight(11))  # 3
```

---

### 3. Counting Bits (LC 338)

**Problem:** For every number in `[0, n]`, count the number of 1 bits.

```
i:    0   1   2   3   4   5   6   7   8
bin: 000 001 010 011 100 101 110 111 1000
ans:  0   1   1   2   1   2   2   3   1

Pattern: dp[i] = dp[i >> 1] + (i & 1)
  dp[6] = dp[3] + 0 = 2 + 0 = 2   (110 → shift right → 11=3, LSB=0)
  dp[7] = dp[3] + 1 = 2 + 1 = 3   (111 → shift right → 11=3, LSB=1)
```

```python
def count_bits(n: int) -> list[int]:
    """
    DP using the relation: bits(i) = bits(i >> 1) + (i & 1)
    Time: O(n)   Space: O(n)
    """
    dp = [0] * (n + 1)
    for i in range(1, n + 1):
        dp[i] = dp[i >> 1] + (i & 1)
    return dp

print(count_bits(8))  # [0,1,1,2,1,2,2,3,1]
```

---

### 4. Subsets Using Bitmask (LC 78)

**Problem:** Generate all subsets of a given set.

**Idea:** For n elements, there are 2^n subsets. Each subset is represented by
an n-bit number where bit `j` indicates whether element `j` is included.

```
nums = [a, b, c]     n = 3,  2^3 = 8 subsets

mask  binary  subset
 0    000     []
 1    001     [a]
 2    010     [b]
 3    011     [a, b]
 4    100     [c]
 5    101     [a, c]
 6    110     [b, c]
 7    111     [a, b, c]
```

```python
def subsets(nums: list[int]) -> list[list[int]]:
    """
    Time: O(n * 2^n)   Space: O(n * 2^n) for output
    """
    n = len(nums)
    result = []
    for mask in range(1 << n):          # 0 to 2^n - 1
        subset = []
        for j in range(n):
            if mask & (1 << j):         # j-th bit set?
                subset.append(nums[j])
        result.append(subset)
    return result

print(subsets([1, 2, 3]))
# [[], [1], [2], [1,2], [3], [1,3], [2,3], [1,2,3]]
```

---

## Complexity Summary

```
┌──────────────────────┬──────────────┬───────────┐
│ Problem              │ Time         │ Space     │
├──────────────────────┼──────────────┼───────────┤
│ Single Number        │ O(n)         │ O(1)      │
│ Number of 1 Bits     │ O(k), k=bits │ O(1)      │
│ Counting Bits        │ O(n)         │ O(n)      │
│ Subsets (bitmask)    │ O(n · 2^n)   │ O(n · 2^n)│
└──────────────────────┴──────────────┴───────────┘
```

---

## Practice Problems

| # | Problem | Difficulty | Key Idea |
|---|---------|-----------|----------|
| 1 | Reverse Bits (LC 190) | Easy | Shift and build result bit by bit |
| 2 | Missing Number (LC 268) | Easy | XOR [0..n] with all elements |
| 3 | Power of Two (LC 231) | Easy | `n & (n-1) == 0` |
| 4 | Bitwise AND of Numbers Range (LC 201) | Medium | Common prefix of m and n |
| 5 | Single Number II (LC 137) | Medium | Count bits mod 3 |
| 6 | Single Number III (LC 260) | Medium | XOR all, split by a differing bit |
| 7 | Maximum XOR of Two Numbers (LC 421) | Medium | Trie on bit prefixes |
| 8 | Minimum Flips to Make a OR b Equal c (LC 1318) | Medium | Check each bit position |
