### Pattern 1: Prefix Sum (Cumulative Sum)

**How to Identify:**
- **Input:** An Array of numbers.
- **Goal:** You need to calculate the **Sum of a Subarray** (range `i` to `j`) multiple times or find a subarray with a specific sum.
- **Constraint:** You cannot iterate through the subarray every time (needs $O(1)$ lookup).

**Pseudocode Structure:**

```
def solve(nums, k):
    prefix_sum_map = {0: 1} # Initialize with 0 sum count
    current_sum = 0
    count = 0
    
    for num in nums:
        current_sum += num
        
        # Check if (current_sum - k) exists in map
        # If yes, it means a subarray ending here sums to k
        if (current_sum - k) in prefix_sum_map:
            count += prefix_sum_map[current_sum - k]
            
        # Add current sum to map
        prefix_sum_map[current_sum] = prefix_sum_map.get(current_sum, 0) + 1
        
    return count
```

**Explanation of Questions:**
- **Range Sum Query (Immutable):** Calculate sum of `nums[i...j]` instantly. Formula: `P[j] - P[i-1]`.
- **Subarray Sum Equals K:** Find total number of subarrays that sum up to `K`.
- **Product of Array Except Self:** (Variation) Use Prefix Product and Suffix Product.

---

### Pattern 2: Kadane’s Algorithm (Max Subarray)

**How to Identify:**
- **Input:** Array with positive and negative numbers.
- **Goal:** Find the **Maximum Sum** of a contiguous subarray.
- **Signal:** You need to decide whether to "start fresh" at the current number or "carry over" the previous sum.

**Pseudocode Structure:**

```
def maxSubArray(nums):
    current_max = nums[0]
    global_max = nums[0]
    
    for i in range(1, len(nums)):
        # Decision: Start new at nums[i] OR extend previous sum
        current_max = max(nums[i], current_max + nums[i])
        
        # Update the best result found so far
        global_max = max(global_max, current_max)
        
    return global_max
```

**Explanation of Questions:**
- **Maximum Subarray:** Find the largest sum.
- **Maximum Sum Circular Subarray:** Apply Kadane's on the array and the inverted array (min subarray).
- **Best Time to Buy and Sell Stock:** (Variation) Tracks the minimum price so far to maximize profit (similar logic).

---

### Pattern 3: Cyclic Sort (Missing/Duplicate Numbers)

**How to Identify:**
- **Input:** An Array containing numbers in a specific range **`1` to `N`** (or `0` to `N`).
- **Goal:** Find the **Missing Number** or **Duplicate Number**.
- **Signal:** The value of the number dictates its correct index (e.g., Value `3` belongs at Index `2`). O(1) Space required.

**Pseudocode Structure:**

```
def solve(nums):
    i = 0
    while i < len(nums):
        correct_index = nums[i] - 1  # Value 1 goes to index 0
        
        # If number is not in correct spot, swap it
        if nums[i] != nums[correct_index]:
            # SWAP nums[i] and nums[correct_index]
            nums[i], nums[correct_index] = nums[correct_index], nums[i]
        else:
            i += 1 # Move to next only if current is correct
            
    # After sorting, scan for the mismatch
    for i in range(len(nums)):
        if nums[i] != i + 1:
            return i + 1 # This is the missing number
    return -1
```

**Explanation of Questions:**
- **Missing Number:** Array `[3, 0, 1]`, find `2`.
- **Find All Duplicates in an Array:** Sort it cyclically; any number not in its index is a duplicate.
- **First Missing Positive:** Similar logic, ignore negatives and numbers > N.

---

### Pattern 4: Dutch National Flag (3-Way Partitioning)

**How to Identify:**
- **Input:** Array with 3 distinct categories (e.g., 0s, 1s, 2s OR Low, Mid, High).
- **Goal:** **Sort** them in-place with $O(N)$ time and $O(1)$ space.
- **Signal:** You need to group elements: Small ones to the left, Large to the right, Middle stays in center.

**Pseudocode Structure:**

```
def solve(nums):
    low = 0
    mid = 0
    high = len(nums) - 1
    
    while mid <= high:
        if nums[mid] == 0: # Small Value
            # Swap mid and low, move both forward
            nums[low], nums[mid] = nums[mid], nums[low]
            low += 1
            mid += 1
        elif nums[mid] == 1: # Middle Value
            # Just move forward
            mid += 1
        else: # Large Value (2)
            # Swap mid and high, shrink high window
            nums[mid], nums[high] = nums[high], nums[mid]
            high -= 1
            # Do NOT increment mid here; we need to check the swapped value
```

**Explanation of Questions:**
- **Sort Colors:** Sort array of 0s, 1s, and 2s.
- **Move Zeroes:** (Simplified variation) Shift all 0s to the end while maintaining order.
- **Partition Array:** Partition elements less than `K` to left, greater to right.

---

### Pattern 5: Matrix Simulation (2D Array Traversal)

**How to Identify:**
- **Input:** 2D Matrix (Grid).
- **Goal:** Traverse the grid in a specific order (Spiral, Diagonal, Rotate).
- **Signal:** Requires **Direction Vectors** `[(0,1), (1,0), (0,-1), (-1,0)]` to change movement.

**Pseudocode Structure (Spiral Example):**

```
def solve(matrix):
    top, bottom = 0, len(matrix) - 1
    left, right = 0, len(matrix[0]) - 1
    result = []
    
    while top <= bottom and left <= right:
        # Traverse Right
        for i in range(left, right + 1):
            result.append(matrix[top][i])
        top += 1
        
        # Traverse Down
        for i in range(top, bottom + 1):
            result.append(matrix[i][right])
        right -= 1
        
        if top <= bottom:
            # Traverse Left
            for i in range(right, left - 1, -1):
                result.append(matrix[bottom][i])
            bottom -= 1
            
        if left <= right:
            # Traverse Up
            for i in range(bottom, top - 1, -1):
                result.append(matrix[i][left])
            left += 1
            
    return result
```

**Explanation of Questions:**
- **Spiral Matrix:** Print elements in a spiral order.
- **Rotate Image:** Rotate matrix by 90 degrees (Transpose + Reverse Rows).
- **Set Matrix Zeroes:** If `cell[i][j]` is 0, set entire row `i` and col `j` to 0.

---
