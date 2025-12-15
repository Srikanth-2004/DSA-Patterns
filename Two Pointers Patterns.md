### Pattern 1: Collision (Left & Right Convergence)

**How to Identify:**
- **Input:** **Sorted** Array.
- **Goal:** Find a Pair with a specific Sum, or Reverse a structure.
- **Signal:** You need to find two numbers that satisfy a condition (`A + B == Target`). Since it is sorted, if the sum is too small, move Left; if too big, move Right.

**Pseudocode Structure:**

```
def solve(nums, target):
    # Sort is required (if not already sorted)
    nums.sort() 
    left = 0
    right = len(nums) - 1
    
    while left < right:
        curr = nums[left] + nums[right]
        
        if curr == target:
            return [left, right]
        
        elif curr < target:
            left += 1  # Need larger value
        else:
            right -= 1 # Need smaller value
            
    return -1
```

**Explanation of Questions:**
- **Two Sum II (Input Sorted):** Find indices. Use 1-based indexing if asked.
- **3Sum:** Iterate with `i`, then use Two Pointers (Collision) on the remainder of the array to find `j, k`.
- **Container With Most Water:** Find lines with max area. Condition: Always move the pointer of the _shorter_ line to try and find a taller one.

---

### Pattern 2: Read / Write (Slow & Fast Pointers)

**How to Identify:**
- **Input:** Array.
- **Goal:** **Modify in-place** (Remove duplicates, Move elements, overwrite).
- **Signal:** "Remove duplicates in-place," "Move Zeroes to end."
- **Logic:**
    - **Fast Pointer (`read`):** Scans the array.
    - **Slow Pointer (`write`):** Points to the position where the _next valid_ element should go.

**Pseudocode Structure:**

```
def solve(nums, val):
    write = 0 # Slow pointer
    
    for read in range(len(nums)): # Fast pointer
        # If current element is valid (should be kept)
        if nums[read] != val:
            nums[write] = nums[read] # Overwrite
            write += 1
            
    return write # New length of valid data
```

**Explanation of Questions:**
- **Remove Duplicates from Sorted Array:** If `nums[read] != nums[write-1]`, write it.
- **Move Zeroes:** If `nums[read] != 0`, write it to `nums[write]`, then swap or zero out the rest.
- **Remove Element:** Remove all instances of `val` in-place (Logic above).

---

### Pattern 3: Merge / Intersect (Sequential Logic)

**How to Identify:**
- **Input:** **Two** Sorted Arrays.
- **Goal:** Merge them, Find Intersection, or Check Subsequence.
- **Signal:** You have two independent sources of data. You compare `A[i]` and `B[j]`, then move the pointer of the _smaller_ value (or match).

**Pseudocode Structure:**

```
def solve(nums1, nums2):
    i, j = 0, 0
    result = []
    
    while i < len(nums1) and j < len(nums2):
        if nums1[i] < nums2[j]:
            i += 1 # nums1 is smaller, catch up
        elif nums1[i] > nums2[j]:
            j += 1 # nums2 is smaller
        else:
            # Match found
            result.append(nums1[i])
            i += 1
            j += 1
            
    return result
```

**Explanation of Questions:**
- **Intersection of Two Arrays:** Find common elements (use logic above).
- **Merge Sorted Array:** Merge `nums2` into `nums1` (Start pointers from the _end_ to avoid overwriting).
- **Is Subsequence:** Check if `s` is in `t`. Only increment pointer for `s` if `t[j]` matches `s[i]`.

---

### Pattern 4: Partitioning (Dutch National Flag)

**How to Identify:**
- **Input:** Array with 3 categories (e.g., Low, Mid, High).
- **Goal:** Group elements **in-place**.
- **Signal:** "Sort Colors," "Partition array around pivot."
- **Logic:** Use 3 pointers: `low` (boundary of small), `mid` (scanner), `high` (boundary of large).

**Pseudocode Structure:**

```
def solve(nums):
    low = 0
    mid = 0
    high = len(nums) - 1
    
    while mid <= high:
        if nums[mid] == 0: # Small
            nums[low], nums[mid] = nums[mid], nums[low]
            low += 1
            mid += 1
        elif nums[mid] == 1: # Middle
            mid += 1
        else: # Large
            nums[mid], nums[high] = nums[high], nums[mid]
            high -= 1
            # Do NOT increment mid; check the swapped value
```

**Explanation of Questions:**
- **Sort Colors:** Sort 0s, 1s, 2s.
- **Partition Array:** Move elements `< K` to left, `> K` to right.
- **Wiggle Sort:** Reorder array such that `nums[0] <= nums[1] >= nums[2] <= ...` (Uses local swaps).
---
