### Pattern 1: Standard BIT (Point Update & Prefix Sum)

**How to Identify:**
- **Input:** Array of numbers.
- **Goal:** Calculate **Prefix Sums** frequently while updating individual values.
- **Signal:** "Range Sum Query - Mutable." Faster to code than Segment Tree.
- **Logic:**
    - **Update:** Add `delta` to index `i`, then jump to the _next_ responsible node by adding the "Last Set Bit" (`i += i & -i`).
    - **Query:** Sum from `0` to `i` by stripping the "Last Set Bit" (`i -= i & -i`) to go to the _parent_.

**Pseudocode Structure:**

```
class FenwickTree:
    def __init__(self, size):
        self.tree = [0] * (size + 1) # 1-based indexing is standard
        
    def update(self, i, delta):
        i += 1 # Convert 0-based to 1-based
        while i < len(self.tree):
            self.tree[i] += delta
            i += (i & -i) # Add LSB to climb up
            
    def query(self, i):
        i += 1 # Convert 0-based to 1-based
        s = 0
        while i > 0:
            s += self.tree[i]
            i -= (i & -i) # Subtract LSB to climb down
        return s
        
    def queryRange(self, L, R):
        return self.query(R) - self.query(L - 1)
```

**Explanation of Questions:**
- **Range Sum Query - Mutable:** Standard usage.
- **Range Sum 2D:** (Advanced) 2D BIT can handle matrix updates and rectangle sums.

---

### Pattern 2: Inversion Counting (Frequency BIT)

**How to Identify:**
- **Input:** Array of integers.
- **Goal:** Count pairs `(i, j)` where `i < j` but `nums[i] > nums[j]` (Inversions).
- **Signal:** "Count smaller numbers after self," "Global inversions."
- **Logic:**
    1. Coordinate Compression (if numbers are large).
    2. Traverse array from right to left (or left to right).
    3. `query(val - 1)` tells you how many numbers smaller than `val` have been seen so far.
    4. `update(val, 1)` marks the current number as seen.

**Pseudocode Structure:**

```
def countInversions(nums):
    # 1. Coordinate Compression (Map values to ranks 1..N)
    ranks = {val: i + 1 for i, val in enumerate(sorted(set(nums)))}
    
    ft = FenwickTree(len(nums))
    inversions = 0
    
    # Traverse from Right to Left
    for num in reversed(nums):
        rank = ranks[num]
        # Count numbers smaller than current seen so far
        inversions += ft.query(rank - 1)
        # Add current number to BIT
        ft.update(rank - 1, 1) # Note: Use update(rank-1, 1) for 0-based index wrapper
        
    return inversions
```

**Explanation of Questions:**
- **Count of Smaller Numbers After Self:** Use the logic above. Result for each index is the query result.
- **Reverse Pairs:** Similar, but check for `nums[i] > 2 * nums[j]`. (Requires querying specific ranges).
- **Queue Reconstruction by Height:** Use BIT to find the "k-th empty slot" to place people (Binary Search on BIT).

---

### Pattern 3: Range Update, Point Query (Difference Array)

**How to Identify:**
- **Input:** Array initialized with zeros (usually).
- **Goal:** Add `k` to range `[L, R]` many times, then find the value at a specific index `i`.
- **Signal:** Updates are Ranges, Query is a Point.
- **Logic:**
    - Update `[L, R]` with `+val` $\to$ `update(L, val)` and `update(R+1, -val)`.
    - The value at index `i` is simply the prefix sum `query(i)`.

**Pseudocode Structure:**

```
# Use the same FenwickTree class from Pattern 1

def rangeUpdatePointQuery(n, updates, query_index):
    ft = FenwickTree(n)
    
    for L, R, val in updates:
        ft.update(L, val)      # Add val to start
        ft.update(R + 1, -val) # Subtract val after end
        
    return ft.query(query_index)
```

**Explanation of Questions:**
- **Corporate Flight Bookings:** Add seats to flights in range `[i, j]`. Return final seats for all flights.
- **Range Addition:** Standard application of Difference Array logic using BIT.
---
