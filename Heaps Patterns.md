### Pattern 1: Top K Elements (The "Filter")

**How to Identify:**
- **Input:** Array of numbers, points, or strings.
- **Goal:** Find the **K Largest** or **K Smallest** elements.
- **Signal:** "Top K", "Kth Largest", "Most Frequent".
- **Logic:**
    - Find **K Largest** $\to$ Use **Min-Heap** of size K. (If heap > K, pop smallest; you are left with the giants).
    - Find **K Smallest** $\to$ Use **Max-Heap** of size K.

**Pseudocode Structure (K Largest):**

```
import heapq

def findKthLargest(nums, k):
    min_heap = []
    
    for num in nums:
        heapq.heappush(min_heap, num)
        
        # Maintain size K
        if len(min_heap) > k:
            heapq.heappop(min_heap) # Remove the smallest of the bunch
            
    return min_heap[0] # The "smallest" of the top K is the K-th largest
```

**Explanation of Questions:**
- **Kth Largest Element in an Array:** Standard Min-Heap usage.
- **Top K Frequent Elements:** Count frequencies with a Map, then heapify the entries based on count.
- **K Closest Points to Origin:** Calculate distance ($x^2 + y^2$), put `(-distance, x, y)` into a Max-Heap (Python heaps are min-heaps, so use negatives for max-heap behavior).

---

### Pattern 2: Merge K Sorted ... (Streams)

**How to Identify:**
- **Input:** **K** Sorted Arrays or Lists.
- **Goal:** Merge them into **one** big sorted list.
- **Signal:** Standard "Two Pointer" merge is too slow for K lists. You need to know the _minimum_ among K heads instantly.

**Pseudocode Structure:**

```
import heapq

def mergeKLists(lists):
    min_heap = []
    
    # 1. Initialize heap with the head of EACH list
    for i, l in enumerate(lists):
        if l:
            # Store (value, index_of_list, node)
            heapq.heappush(min_heap, (l.val, i, l))
            
    dummy = ListNode(0)
    curr = dummy
    
    # 2. Extract min, add next node from SAME list to heap
    while min_heap:
        val, idx, node = heapq.heappop(min_heap)
        curr.next = node
        curr = curr.next
        
        if node.next:
            heapq.heappush(min_heap, (node.next.val, idx, node.next))
            
    return dummy.next
```

**Explanation of Questions:**
- **Merge k Sorted Lists:** The classic problem. Time: $O(N \log K)$.
- **Find K Pairs with Smallest Sums:** Similar logic. Start with pairs `(nums1[0], nums2[0])` and expand.

---

### Pattern 3: Two Heaps (Median / Balancing)

**How to Identify:**
- **Input:** A stream of numbers.
- **Goal:** Find the **Median** dynamically.
- **Signal:** You need the middle element. Split data into two halves:
    - **Small Half (Max-Heap):** Stores the smaller numbers (top is the biggest of smalls).
    - **Large Half (Min-Heap):** Stores larger numbers (top is the smallest of bigs).

**Pseudocode Structure:**

```
class MedianFinder:
    def __init__(self):
        self.small = [] # Max Heap (invert values)
        self.large = [] # Min Heap
        
    def addNum(self, num):
        # Always push to small first
        heapq.heappush(self.small, -num)
        
        # Balance: Move biggest of small to large
        val = -heapq.heappop(self.small)
        heapq.heappush(self.large, val)
        
        # Balance sizes: Small can have at most 1 more than Large
        if len(self.small) < len(self.large):
            val = heapq.heappop(self.large)
            heapq.heappush(self.small, -val)
            
    def findMedian(self):
        if len(self.small) > len(self.large):
            return -self.small[0]
        else:
            return (-self.small[0] + self.large[0]) / 2.0
```

**Explanation of Questions:**
- **Find Median from Data Stream:** Implement the class above.
- **Sliding Window Median:** Same logic, but remove elements falling out of window (requires Lazy Deletion usually).

---

### Pattern 4: Scheduling / Greedy with Heap

**How to Identify:**
- **Input:** Tasks with `start`, `end`, or `cpu_cost`.
- **Goal:** Maximize tasks, Minimize machines, or Order tasks.
- **Signal:** "Available resources," "Next available time." You need to grab the _earliest_ finishing resource.

**Pseudocode Structure (Meeting Rooms II):**

```
def minMeetingRooms(intervals):
    intervals.sort(key=lambda x: x[0]) # Sort by Start Time
    min_heap = [] # Stores End Times of active meetings
    
    for start, end in intervals:
        # If earliest ending meeting is done before current starts
        if min_heap and min_heap[0] <= start:
            heapq.heappop(min_heap) # Reuse that room
            
        heapq.heappush(min_heap, end) # Occupy room (new or reused)
        
    return len(min_heap) # Heap size = concurrent rooms needed
```

**Explanation of Questions:**
- **Meeting Rooms II:** Sort by start, Heap stores end times.
- **Task Scheduler:** Order tasks to respect cooling time.
- **IPO (Maximize Capital):** Use two heaps (Min-Heap for project cost, Max-Heap for project profit). Move affordable projects to Profit Heap.
---