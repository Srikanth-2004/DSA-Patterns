### Pattern 1: Fixed Size Window

**How to Identify:**
- **Input:** Array or String + integer `k`.
- **Goal:** Calculate a metric (Sum, Avg, Count) for every window of size exactly `k`.
- **Signal:** "Maximum sum of distinct subarrays of length k," "Check if any permutation of string A is in B."
- **Logic:**
    1. Initialize the window with the first `k` elements.
    2. Slide: Add one element (Right) and remove one element (Left).

**Pseudocode Structure:**

```
def solve(nums, k):
    # 1. Initialize first window
    current_sum = sum(nums[:k])
    max_sum = current_sum
    
    # 2. Slide the window
    # Start from k because index k is the first NEW element
    for i in range(k, len(nums)):
        # Add entering element, Subtract leaving element
        current_sum += nums[i] - nums[i - k]
        max_sum = max(max_sum, current_sum)
        
    return max_sum
```

**Explanation of Questions:**
- **Maximum Average Subarray I:** Find contiguous subarray of length `k` with max average.
- **Permutation in String:** Keep a frequency map of size `k`. When sliding, increment count of new char, decrement count of old char. If maps match, return True.
- **Find All Anagrams in a String:** Same logic as above, but store start indices.

---

### Pattern 2: Variable Size - Dynamic Shrink (Finding Max/Longest)

**How to Identify:**
- **Input:** Array or String.
- **Goal:** Find the **Longest** substring/subarray that meets a condition.
- **Signal:** "Longest substring without repeating characters," "Max consecutive ones with K flips."
- **Logic:**
    - **Expand (Right):** Add elements to grow the window.
    - **Shrink (Left):** If the window becomes **Invalid**, kick elements out from the left until it is valid again.

**Pseudocode Structure:**

```
def solve(nums, k):
    left = 0
    curr_sum = 0
    max_len = 0
    
    for right in range(len(nums)):
        curr_sum += nums[right]
        
        # While condition is BROKEN (e.g., sum > k), shrink from left
        while curr_sum > k:
            curr_sum -= nums[left]
            left += 1
            
        # Update result (Window is valid here)
        max_len = max(max_len, right - left + 1)
        
    return max_len
```

**Explanation of Questions:**
- **Max Consecutive Ones III:** You can flip `k` zeros. Keep count of zeros in window. If `zeros > k`, shrink.
- **Longest Substring Without Repeating Characters:** Use a Set/Map. If `s[right]` is in set, remove `s[left]` until duplicate is gone.
- **Longest Repeating Character Replacement:** Replace chars to make window uniform. Condition: `length - max_freq <= k`.

---

### Pattern 3: Variable Size - Dynamic Shrink (Finding Min/Shortest)

**How to Identify:**
- **Input:** Array or String.
- **Goal:** Find the **Shortest** or **Minimum** window that meets a condition.
- **Signal:** "Minimum size subarray sum," "Smallest substring containing all characters."
- **Logic:**
    - **Expand (Right):** Until the window becomes **Valid**.
    - **Shrink (Left):** While the window is **Valid**, try to make it smaller to find the optimal minimum.

**Pseudocode Structure:**

```
def solve(nums, target):
    left = 0
    curr_sum = 0
    min_len = float('inf')
    
    for right in range(len(nums)):
        curr_sum += nums[right]
        
        # While condition is MET (Valid), try to shrink
        while curr_sum >= target:
            min_len = min(min_len, right - left + 1)
            curr_sum -= nums[left]
            left += 1
            
    return min_len if min_len != float('inf') else 0
```

**Explanation of Questions:**
- **Minimum Size Subarray Sum:** Find smallest subarray with `sum >= target`.
- **Minimum Window Substring:** (Hard) Use a frequency map of the target string `t`. Expand until window has all chars of `t`. Shrink to remove excess characters while maintaining validity.

---

### Pattern 4: Counting Subarrays (The "Math" Slide)

**How to Identify:**
- **Input:** Array of numbers.
- **Goal:** **Count** total number of valid subarrays.
- **Signal:** "Subarray product less than K," "Number of subarrays with sum < K."
- **Logic:** For a valid window ending at `right`, the number of valid subarrays ending at that specific index is `right - left + 1`.

**Pseudocode Structure:**

```
def numSubarrayProductLessThanK(nums, k):
    if k <= 1: return 0
    left = 0
    product = 1
    count = 0
    
    for right in range(len(nums)):
        product *= nums[right]
        
        # Shrink until valid
        while product >= k:
            product //= nums[left]
            left += 1
            
        # All subarrays ending at 'right' starting from 'left' to 'right' are valid
        count += (right - left + 1)
        
    return count
```

**Explanation of Questions:**
- **Subarray Product Less Than K:** Count valid windows.
- **Count Complete Subarrays in an Array:** (Variation) Count subarrays where distinct element count equals total distinct count.
- **Subarrays with K Distinct Integers:** (Hard) Calculate `atMost(K) - atMost(K-1)`.
---
