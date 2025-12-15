### Pattern 1: Merge Intervals (Sort by Start)

**How to Identify:**
- **Input:** Collection of intervals.
- **Goal:** Combine overlapping intervals into fewer, larger intervals.
- **Signal:** "Merge overlapping intervals," "Union of time ranges."
- **Logic:**
    1. Sort by **Start Time**. This ensures that if intervals overlap, they are adjacent in the list.
    2. Iterate: If `current_start <= previous_end`, they overlap $\to$ Merge them (`end = max(prev_end, curr_end)`).

**Pseudocode Structure:**

```
def merge(intervals):
    # 1. Sort by Start Time
    intervals.sort(key=lambda x: x[0])
    
    merged = [intervals[0]]
    
    for current_start, current_end in intervals[1:]:
        last_end = merged[-1][1]
        
        # 2. Check Overlap
        if current_start <= last_end:
            # Merge: Extend the previous interval's end
            merged[-1][1] = max(last_end, current_end)
        else:
            # No Overlap: Add as new interval
            merged.append([current_start, current_end])
            
    return merged
```

**Explanation of Questions:**
- **Merge Intervals:** The standard problem.
- **Non-overlapping Intervals:** (Greedy Variation) Instead of merging, you count how many to _remove_. (Sort by _End Time_ for removal, Sort by _Start Time_ for merging).
- **Data Stream as Disjoint Intervals:** Dynamic merging (often requires a TreeMap/BST for efficiency, but logic remains "Merge if touching").

---

### Pattern 2: Insert Interval (The "Three-Stage" Linear Scan)

**How to Identify:**
- **Input:** A list of **Non-Overlapping, Sorted** intervals and one New Interval.
- **Goal:** Place the new interval into the list, merging if necessary, while keeping the list sorted.
- **Signal:** "Insert and merge," "Sorted disjoint intervals."
- **Logic:** Since the input is sorted, you don't need to re-sort ($O(N \log N)$). You can do it in $O(N)$ by handling three stages:
    1. **Left:** Intervals strictly before the new one.
    2. **Middle:** Intervals that overlap the new one (Merge them: `min(starts)` and `max(ends)`).
    3. **Right:** Intervals strictly after the merged one.

**Pseudocode Structure:**

```
def insert(intervals, newInterval):
    result = []
    i = 0
    n = len(intervals)
    
    # 1. Add all intervals ending BEFORE newInterval starts
    while i < n and intervals[i][1] < newInterval[0]:
        result.append(intervals[i])
        i += 1
        
    # 2. Merge all overlapping intervals
    # While current interval starts BEFORE newInterval ends
    while i < n and intervals[i][0] <= newInterval[1]:
        newInterval[0] = min(newInterval[0], intervals[i][0])
        newInterval[1] = max(newInterval[1], intervals[i][1])
        i += 1
    result.append(newInterval) # Add the merged result
    
    # 3. Add remaining intervals
    while i < n:
        result.append(intervals[i])
        i += 1
        
    return result
```

**Explanation of Questions:**
- **Insert Interval:** The standard implementation above.
- **Range Module:** (Hard) Requires inserting/removing ranges dynamically.

---

### Pattern 3: Interval Intersection (Two Pointer Sweep)

**How to Identify:**
- **Input:** Two lists of sorted disjoint intervals.
- **Goal:** Find the intersection (common time slots) between them.
- **Signal:** "Common free time," "Intersecting times."
- **Logic:**
    - **Intersection Start:** `max(start1, start2)`
    - **Intersection End:** `min(end1, end2)`
    - **Valid?:** If `start <= end`, add to result.
    - **Move Pointer:** Increment the pointer of the interval that **ends first** (because that interval can no longer intersect with anything further).

**Pseudocode Structure:**

```
def intervalIntersection(A, B):
    i = 0
    j = 0
    result = []
    
    while i < len(A) and j < len(B):
        # Let's check if A[i] intersects B[j]
        # lo - the start of the potential intersection
        # hi - the end of the potential intersection
        lo = max(A[i][0], B[j][0])
        hi = min(A[i][1], B[j][1])
        
        if lo <= hi:
            result.append([lo, hi])
            
        # Remove the interval with the smallest endpoint
        if A[i][1] < B[j][1]:
            i += 1
        else:
            j += 1
            
    return result
```

**Explanation of Questions:**
- **Interval List Intersections:** Standard implementation.
- **Employee Free Time:** (Hard) Merge all employee shifts into one sorted list, merge them, then the "gaps" between merged intervals are the free time.

---

### Pattern 4: Meeting Rooms (Chronological Sweep)

**How to Identify:**
- **Input:** Intervals representing meetings.
- **Goal:** Find **Minimum Rooms** needed or **Max Concurrent** meetings.
- **Signal:** "Min resources," "Max population at a time."
- **Logic:**
    1. Separate Start times and End times into two arrays.
    2. Sort both arrays.
    3. Use Two Pointers. If `start[i] < end[j]`, a meeting has started but none finished $\to$ **Count++**. Else, a meeting finished $\to$ **Count--**.

**Pseudocode Structure:**

```
def minMeetingRooms(intervals):
    starts = sorted([i[0] for i in intervals])
    ends = sorted([i[1] for i in intervals])
    
    res = 0
    count = 0
    s_ptr, e_ptr = 0, 0
    
    while s_ptr < len(intervals):
        # If a meeting starts before the earliest ending meeting finishes
        if starts[s_ptr] < ends[e_ptr]:
            count += 1
            s_ptr += 1
        else:
            # A meeting finished
            count -= 1
            e_ptr += 1
        
        res = max(res, count)
        
    return res
```

**Explanation of Questions:**
- **Meeting Rooms II:** Min conference rooms required.
- **Minimum Number of Platforms:** (Train station variant) Same logic.
- **Car Pooling:** Similar logic, but adds `capacity` instead of just `+1`. (Often solved with a Difference Array/Bucket Sort if range is small, or this Sweep Line if range is large).
