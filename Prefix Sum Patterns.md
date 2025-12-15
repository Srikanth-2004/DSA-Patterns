### Pattern 1: Range Sum (Immutable Array)

**How to Identify:**
- **Input:** Array of numbers (which does not change).
- **Goal:** Calculate the sum of elements between indices `L` and `R` multiple times.
- **Signal:** "Range Sum Query," "Sum of subarray."
- **Logic:**
    - Build a `prefix` array where `prefix[i]` = Sum of `nums[0...i]`.
    - Sum of `nums[L...R]` = `prefix[R] - prefix[L-1]`.

**Pseudocode Structure:**

```
class NumArray:
    def __init__(self, nums):
        # Create array of size N+1 for easier indexing (0 at start)
        self.prefix = [0] * (len(nums) + 1)
        
        for i in range(len(nums)):
            self.prefix[i + 1] = self.prefix[i] + nums[i]

    def sumRange(self, left, right):
        # right + 1 is the accumulated sum up to right
        # left is the accumulated sum BEFORE left
        return self.prefix[right + 1] - self.prefix[left]
```

**Explanation of Questions:**
- **Range Sum Query - Immutable:** The standard implementation above.
- **Find Pivot Index:** Find index where sum of Left == sum of Right. (`left_sum == total_sum - left_sum - nums[i]`).
- **Product of Array Except Self:** (Variation) Use **Prefix Product** array and **Suffix Product** array. Result `i` is `prefix[i-1] * suffix[i+1]`.

---

### Pattern 2: Subarray Sum Equals K (HashMap Strategy)

**How to Identify:**
- **Input:** Array (often with negative numbers).
- **Goal:** Find the **Number of Subarrays** that sum to exactly `K`.
- **Signal:** "Total subarrays with sum K." (Sliding Window fails here if there are negative numbers).
- **Logic:**
    - `Sum(i, j) = Prefix[j] - Prefix[i]`.
    - If `Prefix[j] - Prefix[i] == K`, then `Prefix[i] = Prefix[j] - K`.
    - We store frequency of every `PrefixSum` seen so far. If `(CurrentSum - K)` exists in the map, we found valid subarrays.

**Pseudocode Structure:**

```
def subarraySum(nums, k):
    prefix_map = {0: 1} # Map: Sum -> Count. Base case: Sum 0 exists once.
    current_sum = 0
    count = 0
    
    for num in nums:
        current_sum += num
        
        # Check if we have seen a prefix that would make the difference K
        needed = current_sum - k
        if needed in prefix_map:
            count += prefix_map[needed]
            
        # Add current sum to map
        prefix_map[current_sum] = prefix_map.get(current_sum, 0) + 1
        
    return count
```

**Explanation of Questions:**
- **Subarray Sum Equals K:** Standard problem.
- **Subarray Sums Divisible by K:** Store `current_sum % k` in the map instead of the absolute sum.
- **Contiguous Array:** Find max length with equal 0s and 1s. Treat 0 as -1. Find subarray with Sum 0. Store `Sum -> Index` (only first occurrence) to maximize length.

---

### Pattern 3: 2D Prefix Sum (Matrix)

**How to Identify:**
- **Input:** 2D Matrix.
- **Goal:** Calculate the sum of a rectangle defined by `(row1, col1)` to `(row2, col2)`.
- **Signal:** "Range Sum Query 2D," "Maximum Sum Square Submatrix."
- **Logic:**
    - **Build:** `Sum[r][c] = val + Sum[r-1][c] + Sum[r][c-1] - Sum[r-1][c-1]` (Subtract overlap).
    - **Query:** `Total - TopChunk - LeftChunk + CornerChunk`.

**Pseudocode Structure:**

```
class NumMatrix:
    def __init__(self, matrix):
        rows, cols = len(matrix), len(matrix[0])
        # Padded matrix with 0s for easier boundary handling
        self.P = [[0] * (cols + 1) for _ in range(rows + 1)]
        
        for r in range(rows):
            for c in range(cols):
                self.P[r+1][c+1] = (matrix[r][c] 
                                    + self.P[r][c+1]    # Top
                                    + self.P[r+1][c]    # Left
                                    - self.P[r][c])     # Diagonal overlap

    def sumRegion(self, r1, c1, r2, c2):
        return (self.P[r2+1][c2+1] 
                - self.P[r1][c2+1]    # Subtract Top block
                - self.P[r2+1][c1]    # Subtract Left block
                + self.P[r1][c1])     # Add back Corner (double subtracted)
```

**Explanation of Questions:**
- **Range Sum Query 2D - Immutable:** Standard implementation.
- **Matrix Block Sum:** Calculate sum of square `k x k` surrounding every element.
- **Max Sum of Rectangle No Larger Than K:** (Hard) Flatten 2D to 1D columns + Prefix Sum.

---

### Pattern 4: Difference Array (Range Updates)

**How to Identify:**
- **Input:** Array initialized to 0.
- **Goal:** Apply `+K` to ranges `[L, R]` many times, then return final array.
- **Signal:** "Corporate Flight Bookings," "Add to range."
- **Logic:** instead of iterating `L` to `R`, do:
    - `arr[L] += K` (Start adding K)
    - `arr[R+1] -= K` (Stop adding K)
    - Finally, compute prefix sum of `arr` to get actual values.

**Pseudocode Structure:**

```
def solve(n, updates):
    diff = [0] * (n + 1)
    
    for first, last, seats in updates:
        diff[first - 1] += seats      # Start
        diff[last] -= seats           # End + 1
        
    # Reconstruct
    result = []
    curr = 0
    for i in range(n):
        curr += diff[i]
        result.append(curr)
        
    return result
```

**Explanation of Questions:**
- **Corporate Flight Bookings:** Add seats to flight ranges.
- **Range Addition:** Update array of 0s with increment operations.
- **Car Pooling:** Check if capacity is exceeded. Use Difference Array logic on timestamps (Start +passengers, End -passengers). Sort by time and scan.
---
