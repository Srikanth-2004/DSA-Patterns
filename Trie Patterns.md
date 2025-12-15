### Pattern 1: The Standard Trie (Prefix Storage)

**How to Identify:**
- **Input:** A list of words (Dictionary).
- **Goal:** Implement **Autocomplete**, Spell Checker, or efficiently check if a string (or prefix) exists.
- **Signal:** "Implement a data structure," "Search for words," "Startswith."
- **Logic:** Instead of storing whole strings, store characters as nodes. Common prefixes share the same path.

**Pseudocode Structure:**

```
class TrieNode:
    def __init__(self):
        self.children = {} # Map char -> TrieNode
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()
        
    def insert(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True
        
    def search(self, word): # Returns True if word exists
        node = self.root
        for char in word:
            if char not in node.children:
                return False
            node = node.children[char]
        return node.is_end
        
    def startsWith(self, prefix): # Returns True if prefix exists
        node = self.root
        for char in prefix:
            if char not in node.children:
                return False
            node = node.children[char]
        return True
```

**Explanation of Questions:**
- **Implement Trie (Prefix Tree):** The standard class above.
- **Design Search Autocomplete System:** Store "hotness" (frequency) at each node to return top 3 suggestions.
- **Replace Words:** Find the shortest root (prefix) in the dictionary for every word in a sentence.

---

### Pattern 2: Bitwise Trie (Maximum XOR)

**How to Identify:**
- **Input:** Array of numbers.
- **Goal:** Find the **Maximum XOR** of two numbers.
- **Signal:** $O(N^2)$ is too slow. You need to verify bits efficiently.
- **Logic:** Store numbers as **32-bit Binary Strings**. To maximize XOR, for every bit `b`, try to go to the opposite bit `1-b` (if 0, look for 1).

**Pseudocode Structure:**

```
class TrieNode:
    def __init__(self):
        self.children = {} # Keys are '0' or '1'

def findMaximumXOR(nums):
    root = TrieNode()
    
    # 1. Build Trie with binary representation
    for num in nums:
        node = root
        # Format as 32-bit binary string
        for bit in format(num, '032b'): 
            if bit not in node.children:
                node.children[bit] = TrieNode()
            node = node.children[bit]
            
    # 2. Query Max XOR
    max_xor = 0
    for num in nums:
        node = root
        current_xor = 0
        for bit in format(num, '032b'):
            # We want the OPPOSITE bit to maximize XOR (0^1 = 1)
            target = '1' if bit == '0' else '0'
            
            if target in node.children:
                current_xor = (current_xor << 1) | 1
                node = node.children[target]
            else:
                current_xor = (current_xor << 1) # | 0
                node = node.children[bit] # Forced to take same bit
        
        max_xor = max(max_xor, current_xor)
        
    return max_xor
```

**Explanation of Questions:**
- **Maximum XOR of Two Numbers in an Array:** The classic problem.
- **Maximum XOR With an Element From Array:** Offline queries + Bitwise Trie.

---

### Pattern 3: Trie + DFS (Word Search on Grid)

**How to Identify:**
- **Input:** A 2D Board of characters and a List of Words.
- **Goal:** Find **all words** from the list that exist on the board.
- **Signal:** "Boggle," "Word Search II." Checking every word individually ($O(W \times Rows \times Cols)$) is too slow.
- **Logic:** Put _all_ target words into a Trie. Then run DFS on the grid. If the current path on the grid doesn't exist in the Trie, stop immediately (Pruning).

**Pseudocode Structure:**

```
def findWords(board, words):
    # 1. Build Trie
    root = TrieNode()
    for w in words:
        root.insert(w) # Standard insert
        
    result = set()
    rows, cols = len(board), len(board[0])
    
    def dfs(r, c, node, path):
        if node.is_end:
            result.add(path)
            # Optimization: node.is_end = False (avoid dupes)
            
        if r<0 or r>=rows or c<0 or c>=cols or board[r][c] not in node.children:
            return
            
        temp = board[r][c]
        board[r][c] = '#' # Mark visited
        
        # Move to next Trie Node
        next_node = node.children[temp]
        
        dfs(r+1, c, next_node, path + temp)
        dfs(r-1, c, next_node, path + temp)
        dfs(r, c+1, next_node, path + temp)
        dfs(r, c-1, next_node, path + temp)
        
        board[r][c] = temp # Backtrack
        
    for r in range(rows):
        for c in range(cols):
            if board[r][c] in root.children:
                dfs(r, c, root, "")
                
    return list(result)
```

**Explanation of Questions:**
- **Word Search II:** Find all words from a dictionary in a grid.
- **Design Add and Search Words Data Structure:** Supports `.` as a wildcard (requires DFS inside the Trie search function).
---
