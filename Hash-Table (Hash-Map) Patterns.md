### Pattern 1: The "Seen It Before" Check (Two Sum Logic)

**How to Identify:**
- **Input:** Array or String.
- **Goal:** Find pairs, check for duplicates, or verify if a complement exists.
- **Signal:** "Find two numbers that...", "First repeating character", "Intersection of arrays". You need to check existence instantly.

**Pseudocode Structure:**

```
def solve(nums, target):
    seen = {} # Map value -> index (or count)
    
    for i, num in enumerate(nums):
        complement = target - num
        
        if complement in seen:
            return [seen[complement], i] # Found the pair
            
        seen[num] = i # Store current number for future checks
    
    return -1
```

**Explanation of Questions:**
- **Two Sum:** The classic example.
- **First Unique Character in a String:** Count frequencies first, then scan string to find the first with count 1.
- **Contains Duplicate II:** Check if `nums[i] == nums[j]` and `abs(i - j) <= k`. Store `value -> index` in map.

---

### Pattern 2: Subarray State Tracking (Prefix Sum + Map)

**How to Identify:**
- **Input:** Array of numbers (often with negatives).
- **Goal:** Find a **Subarray** with a specific Sum `K`, or a specific property (like equal 0s and 1s).
- **Signal:** You need to find a range `[i, j]` sum, but $O(N^2)$ is too slow.
- **Logic:** If `PrefixSum[j] - PrefixSum[i] == K`, then the subarray between `i` and `j` is `K`. We store `PrefixSum -> Index`.

**Pseudocode Structure:**

```
def subarraySum(nums, k):
    prefix_map = {0: 1} # Base case: sum 0 exists once
    curr_sum = 0
    count = 0
    
    for num in nums:
        curr_sum += num
        
        # If (curr_sum - k) was seen before, we found a valid subarray
        if (curr_sum - k) in prefix_map:
            count += prefix_map[curr_sum - k]
            
        prefix_map[curr_sum] = prefix_map.get(curr_sum, 0) + 1
        
    return count
```

**Explanation of Questions:**
- **Subarray Sum Equals K:** Find total subarrays summing to K.
- **Contiguous Array:** Find max length subarray with equal 0s and 1s. (Hint: Treat 0 as -1, find subarray with sum 0).
- **Longest Subarray with Sum K:** Store only the _first_ occurrence of a sum to maximize length (`i - seen[sum]`).

---

### Pattern 3: Grouping (Bucketing by Key)

**How to Identify:**
- **Input:** List of Strings or Objects.
- **Goal:** Group items that are "equivalent" in some way.
- **Signal:** "Group Anagrams", "Group shifted strings". You need to define a **Key** that represents the group.

**Pseudocode Structure (Group Anagrams):**

```
def groupAnagrams(strs):
    groups = {} # Key -> List of strings
    
    for s in strs:
        # Create a key (e.g., sorted string "aet" for "eat")
        # Or a tuple of character counts for O(N)
        key = tuple(sorted(s)) 
        
        if key not in groups:
            groups[key] = []
        groups[key].append(s)
        
    return list(groups.values())
```

**Explanation of Questions:**
- **Group Anagrams:** Key is the sorted string or char-count tuple.
- **Isomorphic Strings:** Check if structure matches (e.g., "egg" and "add"). Use two maps: `s -> t` and `t -> s`.
- **Custom Sort String:** Build a frequency map of `s`, then write characters in the order defined by `order`.

---

### Pattern 4: Design with Composite Structures

**How to Identify:**
- **Input:** Custom Class requirements.
- **Goal:** Implement a structure with $O(1)$ operations that usually require $O(N)$.
- **Signal:** **LRU Cache**, **LFU Cache**, **O(1) Insert/Delete/Random**.
- **Logic:** HashMap gives $O(1)$ access; Linked List or Array gives order/randomness. Connect them!

**Pseudocode Structure (Insert Delete GetRandom O(1)):**

```
import random

class RandomizedSet:
    def __init__(self):
        self.data_map = {} # val -> index
        self.data_list = [] # List of vals
        
    def insert(self, val):
        if val in self.data_map: return False
        
        # Add to end of list and record index
        self.data_map[val] = len(self.data_list)
        self.data_list.append(val)
        return True
        
    def remove(self, val):
        if val not in self.data_map: return False
        
        # Swap element to be removed with the LAST element
        last_element = self.data_list[-1]
        idx_to_remove = self.data_map[val]
        
        self.data_list[idx_to_remove] = last_element
        self.data_map[last_element] = idx_to_remove
        
        # Pop the last element (O(1))
        self.data_list.pop()
        del self.data_map[val]
        return True
        
    def getRandom(self):
        return random.choice(self.data_list)
```

**Explanation of Questions:**
- **LRU Cache:** HashMap + Doubly Linked List. Map stores `key -> Node`. List maintains order of usage.
- **Insert Delete GetRandom O(1):** HashMap + Dynamic Array (Swap-and-Pop technique).
- **Time Based Key-Value Store:** HashMap where Value is a List of `(timestamp, value)`. Use Binary Search on the list.
---
