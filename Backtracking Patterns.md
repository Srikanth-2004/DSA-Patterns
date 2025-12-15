### Pattern 1: The "Start Index" Loop (Combinations & Subsets)

**How to Identify:**
- **Input:** Array of numbers.
- **Goal:** Find **Combinations** ($nCk$) or **Subsets**. Order does _not_ matter (e.g., `[1,2]` is same as `[2,1]`).
- **Signal:** "Find all unique combinations," "Subsets," "Sum equals target."
- **Logic:** To avoid duplicates (like `[1,2]` and `[2,1]`), you pass a `start_index` to the recursive call. You only allow picking elements _after_ the current index.

**Pseudocode Structure:**

```
def solve(nums, k):
    result = []
    
    def backtrack(start_index, path):
        # 1. Base Case: Check if constraint is met
        if len(path) == k:
            result.append(path[:]) # Deep copy
            return
            
        # 2. Iterate from 'start_index' (Forward only)
        for i in range(start_index, len(nums)):
            # Optional: Skip duplicates (if input has dupes & is sorted)
            if i > start_index and nums[i] == nums[i-1]:
                continue
                
            # A. Make Choice
            path.append(nums[i])
            
            # B. Recurse (Pass i + 1 to move forward)
            backtrack(i + 1, path)
            
            # C. Undo Choice (Backtrack)
            path.pop()
            
    # Sort is crucial for duplicate handling
    nums.sort()
    backtrack(0, [])
    return result
```

**Explanation of Questions:**
- **Combinations:** Generate all groups of size `k`.
- **Subsets II:** Input has duplicates `[1, 2, 2]`. The `if i > start...` check prevents generating the same subset twice.
- **Combination Sum:** Find numbers summing to `target`. (Variation: Pass `i` instead of `i+1` if you can reuse numbers).

---

### Pattern 2: The "Used" Array (Permutations)

**How to Identify:**
- **Input:** Array of distinct numbers.
- **Goal:** Find **Permutations**. Order **does** matter (e.g., `[1,2]` is different from `[2,1]`).
- **Signal:** "Find all possible orderings," "Rearrange numbers."
- **Logic:** Since order matters, every step can pick _any_ number from the array, as long as it wasn't **already used** in the current path.

**Pseudocode Structure:**

```
def permute(nums):
    result = []
    # Track usage for current path
    used = [False] * len(nums) 
    
    def backtrack(path):
        if len(path) == len(nums):
            result.append(path[:])
            return
            
        for i in range(len(nums)):
            # Skip if already used in this path
            if used[i]: continue
            
            # Handle duplicates (if sorted):
            # if i > 0 and nums[i] == nums[i-1] and not used[i-1]: continue
            
            used[i] = True
            path.append(nums[i])
            
            backtrack(path)
            
            path.pop()
            used[i] = False
            
    backtrack([])
    return result
```

**Explanation of Questions:**
- **Permutations:** Standard problem.
- **Permutations II:** Input contains duplicates. Requires sorting + specific skip logic to ensure unique permutations.

---

### Pattern 3: The "IsValid" Check (Game Solving)

**How to Identify:**
- **Input:** A Grid (N x N) or Board.
- **Goal:** Place items (Queens, Numbers) such that **Rules** are followed.
- **Signal:** "Sudoku Solver," "N-Queens."
- **Logic:** Before placing an item, run an `isValid()` function. If valid, place and recurse. If the recursion returns `False` (dead end), backtrack (remove item).

**Pseudocode Structure (N-Queens Logic):**

```
def solveNQueens(n):
    board = [['.' for _ in range(n)] for _ in range(n)]
    result = []
    
    def isValid(r, c):
        # Check column, diagonals...
        # Returns True/False
        pass 
    
    def backtrack(row):
        # Base Case: All rows filled successfully
        if row == n:
            result.append(["".join(r) for r in board])
            return
            
        # Try every column in current row
        for col in range(n):
            if isValid(row, col):
                board[row][col] = 'Q' # Place
                backtrack(row + 1)    # Explore
                board[row][col] = '.' # Remove (Backtrack)
                
    backtrack(0)
    return result
```

**Explanation of Questions:**
- **N-Queens:** Place N queens so no two attack each other.
- **Sudoku Solver:** Fill empty cells 1-9. `isValid` checks row, col, and 3x3 sub-box.
- **Valid Sudoku:** (Simpler) Just check validity, don't solve.

---

### Pattern 4: String Partitioning (The "Cut")

**How to Identify:**
- **Input:** A String.
- **Goal:** Split the string into substrings that satisfy a condition.
- **Signal:** "Palindrome Partitioning," "Restore IP Addresses."
- **Logic:** Instead of picking elements, you iterate on where to place the **Cut** (the vertical bar `|`).
    - `s = "aab"` $\to$ Cuts at: `a|ab`, `aa|b`, `aab|`

**Pseudocode Structure:**

```
def partition(s):
    result = []
    
    def backtrack(start_index, current_list):
        if start_index == len(s):
            result.append(current_list[:])
            return
            
        # Try cutting at every possible position from start
        for end in range(start_index + 1, len(s) + 1):
            substring = s[start_index : end]
            
            if isPalindrome(substring):
                current_list.append(substring)
                backtrack(end, current_list) # Next start is current end
                current_list.pop()
                
    backtrack(0, [])
    return result
```

**Explanation of Questions:**
- **Palindrome Partitioning:** Cut string such that every piece is a palindrome.
- **Restore IP Addresses:** Cut string into 4 parts. Each part must be `0-255` and no leading zeros.
- **Word Break II:** (Hard) Cut string such that every piece is a word in the dictionary. (Requires Memoization to pass).
---
