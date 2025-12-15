### Pattern 1: Range Query & Point Update (Standard SegTree)

**How to Identify:**
- **Input:** Array of numbers.
- **Goal:** Calculate **Sum**, **Min**, or **Max** of a subarray `nums[L...R]` frequently.
- **Signal:** "Range Sum Query - Mutable." If the array were static, you'd use Prefix Sums. Since values change, you need a Segment Tree for $O(\log N)$ updates.
- **Logic:** Build a binary tree where leaves are the array elements. Internal nodes store the aggregate (Sum/Min) of their children.

**Pseudocode Structure (Sum Example):**

```
class SegmentTree:
    def __init__(self, nums):
        self.n = len(nums)
        # Tree size is roughly 4*n
        self.tree = [0] * (4 * self.n)
        self._build(nums, 0, 0, self.n - 1)

    def _build(self, nums, node, start, end):
        if start == end:
            self.tree[node] = nums[start]
        else:
            mid = (start + end) // 2
            self._build(nums, 2 * node + 1, start, mid)
            self._build(nums, 2 * node + 2, mid + 1, end)
            # Combine logic (Sum in this case)
            self.tree[node] = self.tree[2 * node + 1] + self.tree[2 * node + 2]

    def update(self, idx, val, node=0, start=0, end=None):
        if end is None: end = self.n - 1
        
        if start == end:
            self.tree[node] = val
        else:
            mid = (start + end) // 2
            if start <= idx <= mid:
                self.update(idx, val, 2 * node + 1, start, mid)
            else:
                self.update(idx, val, 2 * node + 2, mid + 1, end)
            self.tree[node] = self.tree[2 * node + 1] + self.tree[2 * node + 2]

    def query(self, L, R, node=0, start=0, end=None):
        if end is None: end = self.n - 1
        
        # 1. Range completely outside
        if R < start or L > end:
            return 0 # Identity value (0 for sum, inf for min)
        
        # 2. Range completely inside
        if L <= start and end <= R:
            return self.tree[node]
        
        # 3. Overlap: Split query
        mid = (start + end) // 2
        left_sum = self.query(L, R, 2 * node + 1, start, mid)
        right_sum = self.query(L, R, 2 * node + 2, mid + 1, end)
        return left_sum + right_sum
```

**Explanation of Questions:**
- **Range Sum Query - Mutable:** Standard implementation.
- **Range Minimum Query (RMQ):** Change `+` to `min()` and identity to `infinity`.
- **Count of Smaller Numbers After Self:** Discretize values (Pattern 2) and use SegTree to count occurrences.

---

### Pattern 2: Range Update (Lazy Propagation)

**How to Identify:**
- **Input:** Array.
- **Goal:** Update an entire range `[L, R]` (e.g., add +5 to all elements) and query ranges.
- **Signal:** "Add X to all numbers from index i to j."
- **Logic:** If you update every leaf node for a range, it takes $O(N)$. "Lazy Propagation" marks a node as "needs update" but postpones pushing it down to children until absolutely necessary.

**Pseudocode Structure (Concept Only - Complex to Implement):**

```
# Inside the Tree Class
self.lazy = [0] * (4 * n)

def push(self, node):
    # If there is a pending update
    if self.lazy[node] != 0:
        # Apply to children
        self.lazy[2*node+1] += self.lazy[node]
        self.tree[2*node+1] += self.lazy[node] # Adjust value based on logic
        
        self.lazy[2*node+2] += self.lazy[node]
        self.tree[2*node+2] += self.lazy[node]
        
        # Reset current node lazy
        self.lazy[node] = 0

# In update/query functions, call self.push(node) before processing children
```

**Explanation of Questions:**
- **Range Add Range Sum:** Add `val` to all nums in `[L, R]`, then ask for sum.
- **Falling Squares:** (Hard) Maintain max height in ranges. Coordinate compression usually needed.

---

### Pattern 3: Coordinate Compression (Handling Large Ranges)

**How to Identify:**
- **Input:** Values are very large (e.g., $10^9$) but the number of elements is small (e.g., $10^5$).
- **Goal:** Use a Segment Tree on the _values_ rather than indices.
- **Signal:** "Number of empty seats," "Rectangles area."
- **Logic:** Map the sorted unique values to indices `0, 1, 2...`. Build the tree on these compressed indices.

**Pseudocode Structure:**

```
def compress(nums):
    # Get unique sorted values
    unique_sorted = sorted(set(nums))
    # Map value -> rank
    rank_map = {val: i for i, val in enumerate(unique_sorted)}
    return rank_map

# Use rank_map[val] as the index for Segment Tree operations
```

**Explanation of Questions:**
- **Count of Smaller Numbers After Self:** Compress values to ranks. Iterate backwards. Query sum of range `[0, rank-1]`, then Update (increment) index `rank`.
- **The Skyline Problem:** Use compressed x-coordinates to manage heights over ranges.
---
