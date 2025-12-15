### Pattern 1: The "Merge" Logic (Sort & Count)

**How to Identify:**
- **Input:** Array.
- **Goal:** Sort the array, Count "Inversions" (pairs out of order), or count Range Sums.
- **Signal:** The problem asks for pairs `(i, j)` where `i < j` and a condition applies. A brute force is $O(N^2)$, but you need $O(N \log N)$.
- **Logic:** The work happens during the **Merge** step. When you merge two sorted halves, you can calculate how many elements "jumped" over others.

**Pseudocode Structure:**

```
def divideAndConquer(nums):
    if len(nums) <= 1:
        return nums
    
    mid = len(nums) // 2
    left = divideAndConquer(nums[:mid])
    right = divideAndConquer(nums[mid:])
    
    return merge(left, right)

def merge(left, right):
    sorted_list = []
    i = j = 0
    
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            sorted_list.append(left[i])
            i += 1
        else:
            sorted_list.append(right[j])
            j += 1
            # CRITICAL: If left[i] > right[j], then EVERYTHING 
            # after left[i] is also > right[j] (since left is sorted).
            # This is where you count Inversions/Reverse Pairs.
            # count += (len(left) - i) 
            
    sorted_list.extend(left[i:])
    sorted_list.extend(right[j:])
    return sorted_list
```

**Explanation of Questions:**
- **Merge Sort:** The standard sorting algorithm.
- **Count of Smaller Numbers After Self:** Merge sort where you track indices. When you move an element from the Right to the sorted list, it "jumps" over the remaining elements in Left.
- **Reverse Pairs:** Count `i < j` where `nums[i] > 2 * nums[j]`. (Requires a custom counting loop inside the merge step).

---

### Pattern 2: Tree / Grid Construction (Midpoint Split)

**How to Identify:**
- **Input:** Sorted Array or Grid.
- **Goal:** Convert into a Binary Search Tree (BST) or Quad-Tree.
- **Signal:** "Convert sorted array to BST," "Construct Quad Tree."
- **Logic:**
    1. **Divide:** Find the middle element (for Array) or center lines (for Grid).
    2. **Conquer:** Make the middle element the **Root**.
    3. **Recurse:** Build Left child from left subarray, Right child from right subarray.

**Pseudocode Structure (Array to BST):**

```
def sortedArrayToBST(nums):
    def build(left, right):
        if left > right:
            return None
            
        # 1. Pick middle element as root (to ensure balance)
        mid = (left + right) // 2
        node = TreeNode(nums[mid])
        
        # 2. Conquer Left and Right
        node.left = build(left, mid - 1)
        node.right = build(mid + 1, right)
        
        return node
        
    return build(0, len(nums) - 1)
```

**Explanation of Questions:**
- **Convert Sorted Array to Binary Search Tree:** Uses the logic above.
- **Construct Quad Tree:** Split $N \times N$ grid into 4 sub-grids. If a sub-grid is uniform (all 1s or all 0s), make it a Leaf. Else, make it a Parent and recurse.
- **Construct Binary Tree from Preorder and Inorder:** Split Inorder array based on the root value found in Preorder.

---

### Pattern 3: The "Crossing" Subarray (Max Sum)

**How to Identify:**
- **Input:** Array (usually with negatives).
- **Goal:** Find the Maximum Sum Subarray.
- **Signal:** You need to solve this using D&C (though Kadane's Algorithm $O(N)$ is usually better, this is a classic D&C interview question).
- **Logic:** The max subarray is either:
    1. Entirely in the **Left** half.
    2. Entirely in the **Right** half.
    3. **Crossing** the midpoint (Part of Left + Part of Right).

**Pseudocode Structure:**

```
def maxSubArray(nums):
    def solve(left, right):
        if left == right: return nums[left]
        
        mid = (left + right) // 2
        
        # Recurse
        left_max = solve(left, mid)
        right_max = solve(mid + 1, right)
        
        # Handle Crossing Case
        # 1. Expand from mid to left
        curr = 0
        left_cross_max = float('-inf')
        for i in range(mid, left - 1, -1):
            curr += nums[i]
            left_cross_max = max(left_cross_max, curr)
            
        # 2. Expand from mid+1 to right
        curr = 0
        right_cross_max = float('-inf')
        for i in range(mid + 1, right + 1):
            curr += nums[i]
            right_cross_max = max(right_cross_max, curr)
            
        return max(left_max, right_max, left_cross_max + right_cross_max)
        
    return solve(0, len(nums) - 1)
```

**Explanation of Questions:**
- **Maximum Subarray:** The logic above.
- **Longest Substring with At Least K Repeating Characters:** (Hard) If a character `c` appears $< k$ times, it _cannot_ be in the answer. Split the string at `c` and recurse on the substrings.
---
