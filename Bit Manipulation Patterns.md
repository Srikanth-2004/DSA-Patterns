### Pattern 1: XOR Properties (The "Odd One Out")

**How to Identify:**
- **Input:** Array of integers.
- **Goal:** Find the unique number, missing number, or find duplicates.
- **Signal:** "Every element appears twice except for one," "O(1) Space."
- **Logic:**
    1. `A ^ A = 0` (Self-cancellation).
    2. `A ^ 0 = A` (Identity).
    3. Order doesn't matter: `A ^ B ^ A` becomes `(A ^ A) ^ B` $\to$ `0 ^ B` $\to$ `B`.

**Pseudocode Structure:**

```
def solve(nums):
    result = 0
    for num in nums:
        result ^= num
    return result
```

**Explanation of Questions:**
- **Single Number:** Find the one number that appears once (all others twice).
- **Missing Number:** XOR all numbers in array `[0...n]` with all indices `[0...n]`. The result is the missing index.
- **Single Number III:** (Hard) Two numbers appear once. XORing all gives `a ^ b`. Find a set bit in `a ^ b` to separate the array into two groups and run Single Number logic on each.

---

### Pattern 2: Bit Masking (Subsets & State)

**How to Identify:**
- **Input:** Array of unique elements.
- **Goal:** Generate **All Subsets** (Power Set).
- **Signal:** Input size is small (N <= 20).
- **Logic:** A binary number represents a subset. If the $i$-th bit is `1`, include `nums[i]`. If `0`, exclude it.
    - Example: `5` is `101` $\to$ Pick `nums[0]` and `nums[2]`.

**Pseudocode Structure:**

```
def subsets(nums):
    n = len(nums)
    output = []
    
    # Iterate from 0 to 2^n - 1 (e.g., 000 to 111)
    for i in range(1 << n):
        subset = []
        for j in range(n):
            # Check if j-th bit is set
            if (i >> j) & 1:
                subset.append(nums[j])
        output.append(subset)
        
    return output
```

**Explanation of Questions:**
- **Subsets:** Generate the power set using bit masks.
- **Generalized Abbreviation:** "word" $\to$ "1ord", "w1rd", etc. Use bit mask to decide which characters to keep vs. turn into numbers.

---

### Pattern 3: Brian Kernighan’s Algorithm (Counting Set Bits)

**How to Identify:**
- **Input:** Integer.
- **Goal:** Count the number of `1`s (Hamming Weight) or check if Power of Two.
- **Signal:** "Number of 1 bits," "Check if n is power of 2."
- **Logic:** `n & (n - 1)` removes the **rightmost set bit** (turns the last `1` into `0`).
    - `12 (1100)` & `11 (1011)` = `8 (1000)`.

**Pseudocode Structure:**

```
def hammingWeight(n):
    count = 0
    while n > 0:
        n = n & (n - 1) # Drops the lowest set bit
        count += 1
    return count
```

**Explanation of Questions:**
- **Number of 1 Bits:** Count set bits efficiently.
- **Power of Two:** A power of two has exactly one bit set. Return `n > 0 and (n & (n - 1)) == 0`.
- **Counting Bits:** Count bits for all numbers from `0` to `n`. (Can use DP: `dp[i] = dp[i >> 1] + (i & 1)`).

---

### Pattern 4: Low-Level Logic (Adder & Extraction)

**How to Identify:**
- **Input:** Two numbers.
- **Goal:** Add them **without `+` operator**, or Reverse bits.
- **Signal:** "Sum of two integers," "Reverse bits."
- **Logic:**
    - **Sum:** `a ^ b` simulates addition without carry. `(a & b) << 1` simulates the carry.
    - **Extract LSB:** `x & -x` gives the rightmost 1 bit isolated.

**Pseudocode Structure (Sum):**

```
def getSum(a, b):
    # Python handles large integers automatically, so we need a mask for 32-bit simulation
    mask = 0xFFFFFFFF
    
    while (b & mask) > 0:
        carry = (a & b) << 1
        a = a ^ b
        b = carry
        
    # Handle negative overflow for Python
    return (a & mask) if b > 0 else a
```

**Explanation of Questions:**
- **Sum of Two Integers:** Implement `+` using XOR and AND.
- **Reverse Bits:** Iterate 32 times. Shift result to left, add last bit of input (`n & 1`), shift input to right.
- **Divide Two Integers:** Implement division using bit shifting (repeated subtraction using powers of 2).
---
