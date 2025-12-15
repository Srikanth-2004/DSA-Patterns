**The Golden Rule of Greedy:** A Greedy algorithm makes the **locally optimal choice** at each step (e.g., "pick the biggest cake now") hoping it leads to the global optimum.

- **Key Signal:** If the problem asks for "Max/Min" and sorting the input usually reveals a strategy, it's likely Greedy.
---

### Pattern 1: Interval Scheduling (Sort by End Time)

**How to Identify:**
- **Input:** List of Intervals `[start, end]`.
- **Goal:** Select the **Maximum number of events** that don't overlap, or find the minimum number of arrows to burst balloons.
- **Signal:** "Non-overlapping intervals," "Max meetings in one room."
- **Logic:** To pack the most events, always pick the one that **ends earliest**. This leaves the most time for subsequent events.

**Pseudocode Structure:**

```
def solve(intervals):
    if not intervals: return 0
    
    # 1. Sort by END time
    # Why? Because finishing early frees up time for more tasks
    intervals.sort(key=lambda x: x[1])
    
    count = 1
    last_end = intervals[0][1]
    
    for start, end in intervals[1:]:
        # If current task starts AFTER the last one ended
        if start >= last_end:
            count += 1
            last_end = end # Update end time
            
    return count
```

**Explanation of Questions:**
- **Non-overlapping Intervals:** How many to remove? (Total - Max Compatible).
- **Minimum Number of Arrows to Burst Balloons:** Sort by end. Shoot an arrow at the end of the first balloon; it bursts all overlapping ones.
- **Activity Selection Problem:** Classic version of the code above.

---

### Pattern 2: Reachability / Jump Game (Max Reach)

**How to Identify:**
- **Input:** Array of non-negative integers.
- **Goal:** Check if you can reach the last index, or find minimum jumps.
- **Signal:** "Jump Game," "Can you reach the end?"
- **Logic:** You don't need DP. You just need to track the **farthest index** you can currently reach. If you are at index `i` and `i > max_reach`, you are stuck.

**Pseudocode Structure:**

```
def canJump(nums):
    max_reach = 0
    
    for i, jump_len in enumerate(nums):
        # If we are stuck (current index is beyond our reach)
        if i > max_reach:
            return False
            
        # Update the farthest we can go from here
        max_reach = max(max_reach, i + jump_len)
        
        # Optimization: Early exit
        if max_reach >= len(nums) - 1:
            return True
            
    return True
```

**Explanation of Questions:**
- **Jump Game:** Can you reach the last index? (True/False).
- **Jump Game II:** Minimum number of jumps. (Maintain a `current_end` of the jump; when you hit it, increment jumps and update `current_end` to `max_reach`).
- **Best Time to Buy and Sell Stock II:** (Variation) Greedy logic: capture every upward slope (`if prices[i] > prices[i-1]: profit += diff`).

---

### Pattern 3: Resource Allocation (Sort & Match)

**How to Identify:**
- **Input:** Two arrays (e.g., Children & Cookies, People & Boats).
- **Goal:** Satisfy as many entities as possible given constraints.
- **Signal:** "Assign cookies," "Boats to save people."
- **Logic:** Sort both arrays. Match the **smallest demand** with the **smallest valid supply**. This saves the "big resources" for the "big demands."

**Pseudocode Structure:**

```
def findContentChildren(greed_factors, cookie_sizes):
    greed_factors.sort()
    cookie_sizes.sort()
    
    child_i = 0
    cookie_j = 0
    
    while child_i < len(greed_factors) and cookie_j < len(cookie_sizes):
        # If current cookie is big enough for current child
        if cookie_sizes[cookie_j] >= greed_factors[child_i]:
            child_i += 1 # Child satisfied, move to next
        
        # Move to next cookie regardless (used or too small)
        cookie_j += 1
        
    return child_i
```

**Explanation of Questions:**
- **Assign Cookies:** Standard Sort & Match.
- **Boats to Save People:** Sort people. Try to pair the Heaviest person with the Lightest person. If they fit, boat takes 2. If not, Heaviest goes alone.
- **Bag of Tokens:** (Two Pointer Greedy) Buy tokens (Score++) with cheapest power, sell tokens (Power++) for most expensive cost.

---

### Pattern 4: Merge Intervals (Sorting by Start Time)

**How to Identify:**
- **Input:** List of Intervals.
- **Goal:** Merge overlapping intervals into one.
- **Signal:** "Merge intervals," "Insert interval."
- **Logic:** Sort by **Start Time**. If `current_start <= last_end`, they overlap $\to$ Merge them (`new_end = max(end1, end2)`).

**Pseudocode Structure:**

```
def merge(intervals):
    intervals.sort(key=lambda x: x[0]) # Sort by Start
    merged = [intervals[0]]
    
    for start, end in intervals[1:]:
        last_end = merged[-1][1]
        
        if start <= last_end:
            # Overlap: Merge by extending the end time
            merged[-1][1] = max(last_end, end)
        else:
            # No overlap: Add as new interval
            merged.append([start, end])
            
    return merged
```

**Explanation of Questions:**
- **Merge Intervals:** The standard problem.
- **Insert Interval:** Insert a new interval and merge if necessary (Can be done in $O(N)$ without full sort since list is sorted).
- **Partition Labels:** (Variation) Find chunks of string. "Merge" characters based on their first and last occurrence indices.
---
