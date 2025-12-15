### Pattern 1: 0/1 Knapsack (Subset Selection)

**How to Identify:**
- **Input:** Items with Values and Weights, and a Max Capacity `W`.
- **Goal:** Maximize value without exceeding capacity.
- **Constraint:** You can pick each item **at most once**.
- **Matrix:** `dp[i][w]` = Max value using first `i` items with capacity `w`.

**Pseudocode Structure:**

```
def solve(weights, values, W):
    n = len(values)
    # 1. Initialize Matrix
    # dp[i][w] -> i is item index (0 to n), w is current weight (0 to W)
    dp = [[0 for _ in range(W + 1)] for _ in range(n + 1)]
    
    # 2. Double For Loop
    for i in range(1, n + 1):
        for w in range(W + 1):
            curr_weight = weights[i-1]
            curr_val = values[i-1]
            
            if curr_weight <= w:
                # Choice: Max of (Exclude Item, Include Item)
                # Include: Add value + result of remaining weight from previous row
                dp[i][w] = max(dp[i-1][w], curr_val + dp[i-1][w - curr_weight])
            else:
                # Cannot include item, carry over previous result
                dp[i][w] = dp[i-1][w]
                
    return dp[n][W]
```

**Explanation of Questions:**
- **0/1 Knapsack:** The standard problem.
- **Partition Equal Subset Sum:** Can you fill a knapsack of capacity `TotalSum / 2`? (Returns True/False).
- **Target Sum:** Variation where you assign `+` or `-` to numbers.

---

### Pattern 2: Unbounded Knapsack (Infinite Supply)

**How to Identify:**
- **Input:** Items (Coins, Rods) and a Target (Amount, Length).
- **Goal:** Maximize value or Count ways.
- **Constraint:** You can use each item **unlimited times**.
- **Signal:** The logic is similar to 0/1, but when you include an item, you stay on the **same row** `i` (because you can pick it again).

**Pseudocode Structure (Coin Change Example):**

```
def solve(coins, amount):
    # 1. Initialize Array (Often 1D is sufficient, but 2D shown for consistency)
    # dp[w] = min coins to make amount w
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0 # Base case: 0 coins to make 0 amount
    
    # 2. Double For Loop
    for coin in coins:
        for w in range(coin, amount + 1):
            # Recurrence: 1 (current coin) + cost for (remaining weight)
            dp[w] = min(dp[w], 1 + dp[w - coin])
            
    return dp[amount] if dp[amount] != float('inf') else -1
```

**Explanation of Questions:**
- **Coin Change:** Min coins to make amount.
- **Coin Change II:** Number of ways to make amount (Summing `dp[w] += dp[w-coin]`).
- **Rod Cutting:** Maximize profit by cutting rod into pieces (unlimited cuts allowed).

---

### Pattern 3: Longest Common Subsequence (String Match)

**How to Identify:**
- **Input:** Two Strings `s1` and `s2`.
- **Goal:** Find the longest sequence of characters that appear in both in the same relative order.
- **Matrix:** `dp[i][j]` = LCS of `s1[0...i]` and `s2[0...j]`.

**Pseudocode Structure:**

```
def solve(text1, text2):
    n, m = len(text1), len(text2)
    
    # 1. Initialize Matrix with 0s (extra row/col for empty string base case)
    dp = [[0 for _ in range(m + 1)] for _ in range(n + 1)]
    
    # 2. Double For Loop
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            # If characters match
            if text1[i-1] == text2[j-1]:
                dp[i][j] = 1 + dp[i-1][j-1] # Diagonal + 1
            else:
                # If mismatch, take max from Left or Top
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
                
    return dp[n][m]
```

**Explanation of Questions:**
- **Longest Common Subsequence:** Standard problem.
- **Edit Distance:** (Levenshtein) Min operations to convert `s1` to `s2`. (Use Min instead of Max).
- **Longest Palindromic Subsequence:** Find LCS of `s` and `reverse(s)`.

---

### Pattern 4: Palindromic Substrings (Diagonal Traversal)

**How to Identify:**
- **Input:** One String.
- **Goal:** Find Longest Palindrome, Count Palindromes.
- **Signal:** You need to check if `s[i...j]` is a palindrome based on the inner `s[i+1...j-1]`.
- **Loop:** Unlike others, this loops by **Gap/Length**.

**Pseudocode Structure:**

```
def solve(s):
    n = len(s)
    # dp[i][j] is True if substring s[i...j] is a palindrome
    dp = [[False] * n for _ in range(n)]
    count = 0
    
    # 1. Base Case: Single characters are palindromes
    for i in range(n):
        dp[i][i] = True
        count += 1
        
    # 2. Double Loop (Outer = Length, Inner = Start Index)
    for length in range(2, n + 1): # Length 2 to N
        for i in range(n - length + 1):
            j = i + length - 1 # End index
            
            if s[i] == s[j]:
                # If length is 2, it's a palindrome. 
                # Otherwise, check the inner part dp[i+1][j-1]
                if length == 2 or dp[i+1][j-1]:
                    dp[i][j] = True
                    count += 1
                    
    return count
```

**Explanation of Questions:**
- **Palindromic Substrings:** Count total valid palindromes.
- **Longest Palindromic Substring:** Track `max_len` whenever `dp[i][j]` becomes True.

---

### Pattern 5: Grid Paths (Min/Max Path Sum)

**How to Identify:**
- **Input:** 2D Grid with costs or obstacles.
- **Goal:** Reach Bottom-Right from Top-Left with Min Cost or Count Unique Paths.
- **Signal:** Movement is restricted (usually Down and Right only). `dp[r][c]` depends on Top `dp[r-1][c]` and Left `dp[r][c-1]`.

**Pseudocode Structure:**

```
def solve(grid):
    rows, cols = len(grid), len(grid[0])
    
    # 1. Initialize DP Table (or overwrite grid)
    dp = [[0] * cols for _ in range(rows)]
    dp[0][0] = grid[0][0]
    
    # Initialize first row (can only come from left)
    for c in range(1, cols):
        dp[0][c] = dp[0][c-1] + grid[0][c]
        
    # Initialize first col (can only come from top)
    for r in range(1, rows):
        dp[r][0] = dp[r-1][0] + grid[r][0]
        
    # 2. Double For Loop (Fill the rest)
    for r in range(1, rows):
        for c in range(1, cols):
            # Current cost + min of (Top, Left)
            dp[r][c] = grid[r][c] + min(dp[r-1][c], dp[r][c-1])
            
    return dp[rows-1][cols-1]
```

**Explanation of Questions:**
- **Minimum Path Sum:** Find cheapest path.
- **Unique Paths:** Grid is empty. `dp[r][c] = dp[r-1][c] + dp[r][c-1]` (Count ways).
- **Unique Paths II:** Grid has obstacles (if obstacle, set `dp` to 0).
---
