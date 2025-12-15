### Pattern 1: Two Pointers (Convergence & Expansion)

**How to Identify:**
- **Input:** A String.
- **Goal:** Check for **Palindromes**, Reverse the string, or Swap characters.
- **Signal:** You need to compare characters from both ends moving inward OR expand from the center outward.

**Pseudocode Structure A (Convergence - Check Palindrome):**

```
def solve(s):
    left, right = 0, len(s) - 1
    
    while left < right:
        # Optional: Skip non-alphanumeric chars
        if not s[left].isalnum(): 
            left += 1
            continue
        if not s[right].isalnum():
            right -= 1
            continue
            
        if s[left].lower() != s[right].lower():
            return False # Mismatch found
        
        left += 1
        right -= 1
        
    return True
```

**Pseudocode Structure B (Expansion - Find Longest Palindrome):**

```
def expand(s, left, right):
    while left >= 0 and right < len(s) and s[left] == s[right]:
        left -= 1
        right += 1
    return s[left + 1 : right] # Return the valid palindrome part

# Use loop to trigger expansion for every character (odd and even centers)
# for i in range(len(s)): expand(i, i); expand(i, i+1)
```

**Explanation of Questions:**
- **Valid Palindrome:** Check if a string reads the same forward and backward.
- **Longest Palindromic Substring:** Expand from every index to find the widest palindrome.
- **Reverse String:** Swap `s[left]` and `s[right]` until they meet.

---

### Pattern 2: Sliding Window (Variable Size)

**How to Identify:**
- **Input:** A String.
- **Goal:** Find the **Longest** or **Shortest** substring that satisfies a condition (e.g., unique chars, specific counts).
- **Signal:** Keywords like "Longest substring without...", "Minimum window...", "At most K distinct".

**Pseudocode Structure:**

```
def solve(s):
    char_map = {} # Or set()
    left = 0
    max_len = 0
    
    for right in range(len(s)):
        char = s[right]
        # Add char to window/map
        char_map[char] = char_map.get(char, 0) + 1
        
        # While condition is broken (e.g., duplicate found), shrink window
        while is_invalid(char_map): 
            left_char = s[left]
            char_map[left_char] -= 1
            if char_map[left_char] == 0:
                del char_map[left_char]
            left += 1
            
        # Update result with current valid window size
        max_len = max(max_len, right - left + 1)
        
    return max_len
```

**Explanation of Questions:**

- **Longest Substring Without Repeating Characters:** Use a set. If `s[right]` exists in set, remove `s[left]` until valid.
- **Longest Repeating Character Replacement:** Replace up to `k` characters to make substring uniform.
- **Minimum Window Substring:** Find smallest substring containing all chars of pattern `t`.

---

### Pattern 3: Frequency Map / Array (Anagrams)

**How to Identify:**
- **Input:** Two Strings or a list of Strings.
- **Goal:** Check if they are **Anagrams** (same characters, different order) or Group them.
- **Signal:** Order doesn't matter, only the **Count** of characters matters. Often uses a fixed-size array `[0]*26` for lowercase English letters.

**Pseudocode Structure:**

```
def solve(s, t):
    if len(s) != len(t): return False
    
    # Using fixed array for efficiency (if only a-z)
    count = [0] * 26
    
    for char in s:
        count[ord(char) - ord('a')] += 1
        
    for char in t:
        count[ord(char) - ord('a')] -= 1
        
    # If all zeros, it's an anagram
    for val in count:
        if val != 0: return False
        
    return True
```

**Explanation of Questions:**
- **Valid Anagram:** Check if `s` and `t` have equal char counts.
- **Group Anagrams:** Sort each string to use as a Key in a HashMap `{'aet': ['eat', 'tea']}`.
- **Find All Anagrams in a String:** Fixed-size Sliding Window + Frequency Array comparison.

---

### Pattern 4: Trie (Prefix Tree)

**How to Identify:**
- **Input:** A list of words (Dictionary).
- **Goal:** Search for words, verify **Prefixes**, or Autocomplete.
- **Signal:** You need to search for a string but can stop early if the prefix doesn't match. Efficient storage of common prefixes.

**Pseudocode Structure:**

```
class TrieNode:
    def __init__(self):
        self.children = {} # Map char -> TrieNode
        self.is_end = False

def insert(root, word):
    curr = root
    for char in word:
        if char not in curr.children:
            curr.children[char] = TrieNode()
        curr = curr.children[char]
    curr.is_end = True

def search_prefix(root, prefix):
    curr = root
    for char in prefix:
        if char not in curr.children:
            return False
        curr = curr.children[char]
    return True # Prefix exists
```

**Explanation of Questions:**
- **Implement Trie (Prefix Tree):** Build the standard class.
- **Word Search II:** Find words from a dictionary in a 2D grid (Backtracking + Trie optimization).
- **Longest Common Prefix:** (Can also be solved by sorting, but Trie works).

---

### Pattern 5: String Formatting/Parsing (Simulation)

**How to Identify:**
- **Input:** String with spaces, special rules, or multiple lines.
- **Goal:** Justify text, Compress string, or Encode/Decode.
- **Signal:** "In-place" modification, or strictly following a set of formatting rules.

**Pseudocode (String Compression Example):**

```
def solve(chars):
    write = 0
    read = 0
    
    while read < len(chars):
        char = chars[read]
        count = 0
        
        # Count consecutive duplicates
        while read < len(chars) and chars[read] == char:
            read += 1
            count += 1
            
        # Write character
        chars[write] = char
        write += 1
        
        # Write count if > 1
        if count > 1:
            for digit in str(count):
                chars[write] = digit
                write += 1
                
    return write # New length
```

**Explanation of Questions:**
- **String Compression:** Turn `["a","a","b","b","c","c","c"]` into `["a","2","b","2","c","3"]`.
- **Text Justification:** Pack words into lines with even spacing (Greedy).
- **Zigzag Conversion:** Simulate writing the string in a zigzag pattern row by row.
---
