### Pattern 1: DFS (Recursion - The "leap of faith")

**How to Identify:**
- **Input:** Binary Tree.
- **Goal:** Calculate **Height**, Check if **Symmetric**, Invert the tree, or Validate structure.
- **Signal:** You need to visit every node or go as deep as possible before backtracking.
- **Logic:** Trust that the recursive call `solve(root.left)` _will_ return the correct answer for the left subtree.

**Pseudocode Structure:**

```
def dfs(node):
    # 1. Base Case: Leaf node or Empty
    if not node:
        return 0 # or None, True, False depending on q
    
    # 2. Recursive Step: Ask children for answers
    left_result = dfs(node.left)
    right_result = dfs(node.right)
    
    # 3. Logic: Combine answers for current node
    return max(left_result, right_result) + 1
```

**Explanation of Questions:**
- **Maximum Depth of Binary Tree:** `max(left, right) + 1`.
- **Balanced Binary Tree:** Check if heights differ by > 1. Return `-1` (error flag) if unbalanced.
- **Diameter of Binary Tree:** Find max `left_height + right_height` at any node (update a global max).

---

### Pattern 2: BFS (Level Order Traversal)

**How to Identify:**
- **Input:** Binary Tree.
- **Goal:** Process nodes **Row by Row**, find "Right Side View", or "Connect Next Pointers".
- **Signal:** Output requires grouping nodes by level (List of Lists). Uses a **Queue**.

**Pseudocode Structure:**

```
from collections import deque

def bfs(root):
    if not root: return []
    queue = deque([root])
    result = []
    
    while queue:
        level_size = len(queue) # Freeze size for current level
        current_level = []
        
        for _ in range(level_size):
            node = queue.popleft()
            current_level.append(node.val)
            
            if node.left: queue.append(node.left)
            if node.right: queue.append(node.right)
            
        result.append(current_level)
        
    return result
```

**Explanation of Questions:**
- **Binary Tree Level Order Traversal:** Standard BFS.
- **Binary Tree Right Side View:** Take only the _last_ element of `current_level` list.
- **Zigzag Level Order Traversal:** Reverse `current_level` list every odd iteration.

---

### Pattern 3: BST Property (Sorted Search)

**How to Identify:**
- **Input:** **Binary Search Tree (BST)** (Not just a generic tree).
- **Goal:** Validate BST, Find **K-th Smallest**, Search for value.
- **Signal:** Remember the rule: **Left < Root < Right**.
- **Logic:** In-order traversal (Left -> Root -> Right) of a BST gives a **Sorted Array**.

**Pseudocode Structure (Validation Example):**

```
def isValidBST(root, min_val=float('-inf'), max_val=float('inf')):
    if not root:
        return True
        
    # Check current node validity
    if not (min_val < root.val < max_val):
        return False
        
    # Recurse: Left must be < current, Right must be > current
    return (isValidBST(root.left, min_val, root.val) and 
            isValidBST(root.right, root.val, max_val))
```

**Explanation of Questions:**
- **Validate Binary Search Tree:** Use ranges (min, max) passed down recursively.
- **Kth Smallest Element in a BST:** Do In-order traversal; the k-th element visited is the answer.
- **Lowest Common Ancestor (BST):** If both p and q < root, go Left. If both > root, go Right. Else, split point is LCA.

---

### Pattern 4: Path Sum (Backtracking on Tree)

**How to Identify:**
- **Input:** Tree + Target Sum.
- **Goal:** Find if a path exists, Count paths, or Find Max Path Sum.
- **Signal:** You need to pass the "current history" or "current sum" down to children.

**Pseudocode Structure:**

```
def hasPathSum(node, current_sum, target):
    if not node:
        return False
        
    current_sum += node.val
    
    # Check Leaf Node condition
    if not node.left and not node.right:
        return current_sum == target
        
    return (hasPathSum(node.left, current_sum, target) or 
            hasPathSum(node.right, current_sum, target))
```

**Explanation of Questions:**
- **Path Sum:** Simple True/False if root-to-leaf equals target.
- **Path Sum II:** Return the actual list of paths `[[5,4,11,2], ...]`. (Pass `path_list + [node.val]` down).
- **Binary Tree Maximum Path Sum:** (Hard) A path can start and end anywhere. Compute `max_gain` from left and right, update global max with `left + right + root.val`, return `max(left, right) + root.val` to parent.

---

### Pattern 5: Tree Construction (Preorder + Inorder)

**How to Identify:**
- **Input:** Two arrays (e.g., Preorder & Inorder).
- **Goal:** **Reconstruct** the unique Binary Tree.
- **Signal:**
    - **Preorder:** `[Root, Left, Right]` -> First item is always Root.
    - **Inorder:** `[Left, Root, Right]` -> Root splits array into Left/Right subtrees.

**Pseudocode Structure:**

```
def buildTree(preorder, inorder):
    if not preorder or not inorder:
        return None
        
    # 1. Pick root from Preorder
    root_val = preorder[0]
    root = TreeNode(root_val)
    
    # 2. Find split point in Inorder
    mid = inorder.index(root_val)
    
    # 3. Recurse (Slicing arrays)
    root.left = buildTree(preorder[1 : mid+1], inorder[:mid])
    root.right = buildTree(preorder[mid+1 :], inorder[mid+1:])
    
    return root
```

**Explanation of Questions:**
- **Construct BT from Preorder and Inorder:** Classic question.
- **Serialize and Deserialize Binary Tree:** Convert tree to string (e.g., "1,2,X,X,3") and back. Use Preorder (DFS) or BFS.
---
