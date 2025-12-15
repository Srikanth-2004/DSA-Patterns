### Pattern 1: Standard Search (Exact Match)

**How to Identify:**
- **Input:** **Sorted** Array.
- **Goal:** Find the index of a specific Target.
- **Signal:** "Search in sorted array," "O(log N) complexity."

**Pseudocode Structure:**

```
def solve(nums, target):
    left = 0
    right = len(nums) - 1
    
    while left <= right:
        mid = left + (right - left) // 2 # Avoid overflow
        
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
            
    return -1
```

**Explanation of Questions:**
- **Binary Search:** The standard implementation.
- **Search Insert Position:** If not found, `left` will point to the index where `target` _should_ be inserted to maintain order.

---

### Pattern 2: First / Last Occurrence (Boundary Check)

**How to Identify:**
- **Input:** **Sorted** Array with **Duplicates**.
- **Goal:** Find the **Starting** or **Ending** position of a target.
- **Signal:** "Find first and last position," "Count occurrences in sorted array."
- **Logic:** When you find `nums[mid] == target`, **do not stop**. Record the index and keep moving `left` (for first) or `right` (for last) to see if there are more.

**Pseudocode Structure:**

```
def findBound(nums, target, isFirst):
    left, right = 0, len(nums) - 1
    bound = -1
    
    while left <= right:
        mid = left + (right - left) // 2
        
        if nums[mid] == target:
            bound = mid
            if isFirst:
                right = mid - 1 # Try to find one to the left
            else:
                left = mid + 1  # Try to find one to the right
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
            
    return bound
```

**Explanation of Questions:**
- **Find First and Last Position of Element in Sorted Array:** Run the function twice (once with `True`, once with `False`).
- **First Bad Version:** (Variation) Find the first `True` in a sequence `[F, F, F, T, T]`.
- **H-Index II:** Find citation count where citations >= index.

---

### Pattern 3: Binary Search on Answer (The "Min-Max" Strategy)

**How to Identify:**
- **Input:** Unsorted Array or specific constraints.
- **Goal:** Find the **Minimum** capacity, **Smallest** divisor, or **Minimum** time.
- **Signal:** "Minimize the Maximum," "Maximum of Minimums," "Least capacity to ship within D days."
- **Logic:** You are not searching the array. You are searching the **Range of Possible Answers** (e.g., 1 to $10^9$). You write a helper function `canDo(val)` that returns True/False.

**Pseudocode Structure:**

```
def solve(weights, days):
    # 1. Define Answer Space
    low = max(weights) # Cannot be smaller than largest item
    high = sum(weights) # Worst case: 1 day
    ans = high
    
    # 2. Helper to check validity
    def canShip(capacity):
        days_needed = 1
        curr_load = 0
        for w in weights:
            if curr_load + w > capacity:
                days_needed += 1
                curr_load = 0
            curr_load += w
        return days_needed <= days

    # 3. Binary Search on Space
    while low <= high:
        mid = low + (high - low) // 2
        if canShip(mid):
            ans = mid
            high = mid - 1 # Try to find a smaller valid capacity
        else:
            low = mid + 1 # Capacity too small, increase it
            
    return ans
```

**Explanation of Questions:**
- **Capacity To Ship Packages Within D Days:** Search for the minimal ship capacity.
- **Koko Eating Bananas:** Search for the minimum eating speed `k` to finish pile in `h` hours.
- **Split Array Largest Sum:** Minimize the largest sum of a split subarray.
- **Aggressive Cows:** (Competitive Programming Classic) Maximize the minimum distance between cows.

---

### Pattern 4: Rotated Sorted Array

**How to Identify:**
- **Input:** A Sorted Array that has been **Rotated** (e.g., `[4,5,6,7,0,1,2]`).
- **Goal:** Search for a target or find the **Minimum** (Pivot).
- **Signal:** "Rotated sorted array," "O(log N)."
- **Logic:** One half of the array (Left or Right) is **always sorted**. Check if the target lies within the sorted half; if not, discard it.

**Pseudocode Structure (Search):**

```
def search(nums, target):
    left, right = 0, len(nums) - 1
    
    while left <= right:
        mid = left + (right - left) // 2
        if nums[mid] == target: return mid
        
        # Check if Left Half is sorted
        if nums[left] <= nums[mid]:
            # Is target in this range?
            if nums[left] <= target < nums[mid]:
                right = mid - 1
            else:
                left = mid + 1
        # Otherwise, Right Half must be sorted
        else:
            if nums[mid] < target <= nums[right]:
                left = mid + 1
            else:
                right = mid - 1
                
    return -1
```

**Explanation of Questions:**
- **Search in Rotated Sorted Array:** Standard search.
- **Find Minimum in Rotated Sorted Array:** Find the pivot point where the order breaks. (Compare `mid` with `right` instead of `target`).

---

### Pattern 5: Matrix Search (2D)

**How to Identify:**
- **Input:** Matrix where rows and columns are sorted.
- **Goal:** Find a number.
- **Signal:** "Row sorted, Column sorted."
- **Logic:**
    - **Type A (Purely Sorted):** Treat as a 1D array of size `m*n`. Map index `x` to `(x // col, x % col)`.
    - **Type B (Row/Col Sorted independently):** Start from **Top-Right** corner. If `target < curr`, move Left. If `target > curr`, move Down.

**Pseudocode Structure (Type B - Staircase Search):**

```
def searchMatrix(matrix, target):
    if not matrix: return False
    rows = len(matrix)
    cols = len(matrix[0])
    
    # Start Top-Right
    r = 0
    c = cols - 1
    
    while r < rows and c >= 0:
        if matrix[r][c] == target:
            return True
        elif matrix[r][c] > target:
            c -= 1 # Too big, eliminate column
        else:
            r += 1 # Too small, eliminate row
            
    return False
```

**Explanation of Questions:**
- **Search a 2D Matrix:** Rows are strictly sorted (End of Row 1 < Start of Row 2). Use 1D mapping.
- **Search a 2D Matrix II:** Rows and Cols are sorted independently. Use Staircase (Top-Right start).
---
