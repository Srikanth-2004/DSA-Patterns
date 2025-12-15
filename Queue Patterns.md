
### Pattern 1: Breadth-First Search (BFS) - "Layer by Layer"

**How to Identify:**
- **Input:** A Graph, a Grid (Matrix), or a Tree.
- **Goal:** Find the **Shortest Path** (in an unweighted graph), or traverse level-by-level.
- **Signal:** "Shortest number of steps," "Minimum depth," or "Rotting Oranges" (simultaneous expansion).

**Pseudocode Structure:**

```
from collections import deque

def bfs(start_node):
    queue = deque([start_node])
    visited = set([start_node])
    steps = 0
    
    while queue:
        # Process level by level
        size = len(queue)
        for _ in range(size):
            curr = queue.popleft()
            
            if curr == target:
                return steps
            
            for neighbor in curr.neighbors:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)
        
        steps += 1
    return -1
```

**Explanation of Questions:**
- **Binary Tree Level Order Traversal:** Print tree nodes row by row.
- **Rotting Oranges:** How long until all oranges rot? (BFS allows "rot" to spread from all rotten oranges simultaneously).
- **Word Ladder:** Shortest transformation from "hit" to "cog" changing one letter at a time.

---

### Pattern 2: Monotonic Queue (Deque)

**How to Identify:**
- **Input:** An Array and a Window size `k`.
- **Goal:** Find the **Max** or **Min** in every sliding window of size `k` in **$O(N)$** time.
- **Signal:** A Heap ($O(N \log K)$) is too slow. You need linear time. You use a Double-Ended Queue (Deque) to store indices of "useful" candidates.

**Pseudocode Structure:**

```
from collections import deque

def maxSlidingWindow(nums, k):
    q = deque() # Stores INDICES
    result = []
    
    for i in range(len(nums)):
        # 1. Remove elements out of window (from the left)
        if q and q[0] == i - k:
            q.popleft()
            
        # 2. Maintain Monotonicity: Remove smaller elements (from the right)
        # Because nums[i] is newer and bigger, they are useless now
        while q and nums[q[-1]] < nums[i]:
            q.pop()
            
        q.append(i)
        
        # 3. Add to result if window is full size
        if i >= k - 1:
            result.append(nums[q[0]]) # The head is always the max
            
    return result
```

**Explanation of Questions:**
- **Sliding Window Maximum:** Find the max in every window `k`.
- **Longest Continuous Subarray With Absolute Diff <= Limit:** Use two deques (min and max) to track the range in the current window.
- **Shortest Subarray with Sum at Least K:** (Hard) Uses a monotonic deque to handle negative numbers in prefix sums.

---

### Pattern 3: Design / Stream Simulation

**How to Identify:**
- **Input:** A stream of incoming data or events.
- **Goal:** Calculate a **Moving Average**, manage a **Hit Counter**, or implement a custom data structure.
- **Signal:** "Last X seconds," "Rolling period," or managing resource availability in order.

**Pseudocode Structure (Moving Average Example):**

```
from collections import deque

class MovingAverage:
    def __init__(self, size):
        self.queue = deque()
        self.size = size
        self.window_sum = 0
        
    def next(self, val):
        self.queue.append(val)
        self.window_sum += val
        
        # If queue exceeds size, pop the oldest element
        if len(self.queue) > self.size:
            removed = self.queue.popleft()
            self.window_sum -= removed
            
        return self.window_sum / len(self.queue)
```

**Explanation of Questions:**
- **Moving Average from Data Stream:** Calculate average of last `k` integers.
- **Design Hit Counter:** Count hits in the past 5 minutes (timestamps).
- **Implement Queue using Stacks:** Classic interview problem (use two stacks: `input` and `output`).
---
