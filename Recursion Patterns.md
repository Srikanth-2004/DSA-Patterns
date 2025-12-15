### Pattern 1: Divide and Conquer (The "Delegator")

**How to Identify:**
- **Input:** Array or String.
- **Goal:** Sort, Search, or Combine results from sub-problems.
- **Signal:** The problem can be split into two identical halves (Left and Right) that don't overlap.
- **Logic:**
    1. **Divide:** Cut the problem in half.
    2. **Delegate:** Call the function on both halves (Faith).
    3. **Merge:** Combine the results.

**Pseudocode Structure (Merge Sort Logic):**

```
def solve(nums):
    # 1. Base Case: Cannot split anymore
    if len(nums) <= 1:
        return nums
        
    # 2. Divide
    mid = len(nums) // 2
    left_half = solve(nums[:mid])  # Delegate Left
    right_half = solve(nums[mid:]) # Delegate Right
    
    # 3. Merge Results
    return merge(left_half, right_half)

def merge(l, r):
    # Logic to combine two sorted lists
    pass 
```

**Explanation of Questions:**
- **Merge Sort:** The classic example.
- **Maximum Subarray (Divide & Conquer):** Max sum is either in the Left half, Right half, or Crossing the middle.
- **Construct Quad Tree:** Split grid into 4 quadrants. If all 4 are same value, merge into one leaf; otherwise, keep as parent.

---

### Pattern 2: Backtracking (Choose-Explore-Unchoose)

**How to Identify:**
- **Input:** Array, String, or Board.
- **Goal:** Generate **All Permutations**, **All Combinations**, or Solve a Puzzle (Sudoku/N-Queens).
- **Signal:** "Find all possible...", "Generate permutations," "Valid configurations."
- **Logic:** Imagine a Decision Tree. You make a choice, go down that path, and when you return, you **Undo** that choice (Backtrack) to try a different path.

**Pseudocode Structure:**

```
def solve(nums):
    result = []
    
    def backtrack(path, remaining_options):
        # 1. Base Case: Goal reached
        if len(path) == len(nums):
            result.append(path[:]) # Append copy of path
            return
            
        # 2. Iterate through choices
        for i in range(len(remaining_options)):
            # A. Choose
            num = remaining_options[i]
            path.append(num)
            
            # B. Explore (Recurse with reduced options)
            new_options = remaining_options[:i] + remaining_options[i+1:]
            backtrack(path, new_options)
            
            # C. Unchoose (Backtrack)
            path.pop() # Remove last added item to try next loop iteration
            
    backtrack([], nums)
    return result
```

**Explanation of Questions:**
- **Permutations:** Generate all orderings of `[1, 2, 3]`.
- **N-Queens:** Place Q in row `r`. Recurse to `r+1`. If invalid, backtrack (remove Q) and try next column.
- **Word Search:** (Also in Tries/Graphs) Mark cell visited $\to$ Recurse $\to$ Mark unvisited.

---

### Pattern 3: Inclusion / Exclusion (The "Pick or Skip" Strategy)

**How to Identify:**
- **Input:** Array of numbers.
- **Goal:** Generate **Subsets** (Power Set) or check if a Sum is possible.
- **Signal:** For every element, you have exactly two choices: **Include it** in your current set, or **Exclude it**.

**Pseudocode Structure:**

```
def subsets(nums):
    result = []
    
    def dfs(index, current_path):
        # Base Case: Processed all numbers
        if index == len(nums):
            result.append(current_path[:])
            return
            
        # Choice 1: Exclude nums[index] (Skip)
        dfs(index + 1, current_path)
        
        # Choice 2: Include nums[index] (Pick)
        current_path.append(nums[index])
        dfs(index + 1, current_path)
        
        # Backtrack: Clean up for the parent call
        current_path.pop()
        
    dfs(0, [])
    return result
```

**Explanation of Questions:**
- **Subsets:** Generate all possible subsets.
- **Combination Sum:** Similar logic, but you can pick the same number multiple times (recurse with `index` instead of `index + 1` after picking).
- **Letter Case Permutation:** For `a1b2`, at index 0 ('a'), recurse with `a` (lower) and `A` (upper).

---

### Pattern 4: Recursion on Nested Structures

**How to Identify:**
- **Input:** Nested Lists, JSON-like data, or Strings with brackets.
- **Goal:** Flatten the list, Parse the string, or Calculate depth.
- **Signal:** The data structure is defined recursively (A list can contain numbers or _other lists_).

**Pseudocode Structure:**

```
def solve(nestedList):
    total = 0
    
    for item in nestedList:
        if item.isInteger():
            total += item.getInteger()
        else:
            # Item is a list, recurse on it!
            total += solve(item.getList())
            
    return total
```

**Explanation of Questions:**
- **Nested List Weight Sum:** Sum of integers weighted by depth.
- **Flatten Nested List Iterator:** Recursively unpack lists into a single flat list.
- **Decode String:** `3[a2[c]]`. Recursively solve the inner bracket `2[c]` $\to$ `cc`, then return to solve `3[acc]`.
---
