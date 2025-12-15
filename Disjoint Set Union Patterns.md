### Pattern 1: The Standard Template (Path Compression + Union by Rank)

**How to Identify:**
- **Input:** Edges, Pairs, or Connections in an **Undirected Graph**.
- **Goal:** Group elements together, count **Connected Components**, or check if node `A` is connected to node `B`.
- **Signal:** "Friend Circles," "Number of Provinces," "Merging communities."
- **Logic:** Every set has a "Parent" (leader). When connecting `u` and `v`, find their leaders. If different, attach one leader to the other.

**Pseudocode Structure:**

```
class DSU:
    def __init__(self, n):
        # Initially, everyone is their own parent
        self.parent = list(range(n))
        # Rank helps keep the tree flat (optimization)
        self.rank = [1] * n
        self.count = n # Tracks number of distinct components

    def find(self, x):
        # Path Compression: Point directly to the ultimate leader
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x, y):
        rootX = self.find(x)
        rootY = self.find(y)

        if rootX != rootY:
            # Union by Rank: Attach smaller tree to larger tree
            if self.rank[rootX] > self.rank[rootY]:
                self.parent[rootY] = rootX
            elif self.rank[rootX] < self.rank[rootY]:
                self.parent[rootX] = rootY
            else:
                self.parent[rootY] = rootX
                self.rank[rootX] += 1
            
            self.count -= 1 # Two components merged into one
            return True # Merge successful
        return False # Already connected
```

**Explanation of Questions:**
- **Number of Provinces:** Initialize DSU. For every connection `isConnected[i][j] == 1`, call `union(i, j)`. Return `self.count`.
- **Graph Valid Tree:** A valid tree must have 1 component (`self.count == 1`) and no cycles (see Pattern 2).
- **Accounts Merge:** Treat emails as nodes. Union emails belonging to the same account.

---

### Pattern 2: Cycle Detection (Redundant Connection)

**How to Identify:**
- **Input:** List of Edges adding to a graph one by one.
- **Goal:** Find the edge that creates a **Loop/Cycle**.
- **Signal:** "Redundant Connection," "Critical Edge."
- **Logic:** Before calling `union(u, v)`, check `find(u)` and `find(v)`. If they share the **same leader**, adding this edge closes a loop.

**Pseudocode Structure:**

```
def findRedundantConnection(edges):
    dsu = DSU(len(edges) + 1)
    
    for u, v in edges:
        # Check if they are already connected
        if dsu.find(u) == dsu.find(v):
            return [u, v] # This edge creates the cycle
        
        # Otherwise, merge them
        dsu.union(u, v)
        
    return []
```

**Explanation of Questions:**
- **Redundant Connection:** Return the first edge where `find(u) == find(v)`.
- **Kruskal’s Algorithm (MST):** Sort edges by weight. Iterate through them. If `find(u) != find(v)`, include the edge (no cycle) and `union` them.

---

### Pattern 3: Component Size Tracking (The "Largest" Set)

**How to Identify:**
- **Input:** Dynamic merges.
- **Goal:** Find the size of the **Largest Component** at any given time.
- **Signal:** "Longest Consecutive Sequence," "Area of largest island" (Dynamic).
- **Logic:** Add a `self.size` array. When merging `rootY` into `rootX`, add `size[rootY]` to `size[rootX]`.

**Pseudocode Structure:**

```
class DSU_Size:
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n # Track size of each set
        self.max_size = 1   # Track global max

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x, y):
        rootX = self.find(x)
        rootY = self.find(y)

        if rootX != rootY:
            # Merge Y into X
            self.parent[rootY] = rootX
            self.size[rootX] += self.size[rootY] # Add sizes
            self.max_size = max(self.max_size, self.size[rootX])
            return True
        return False
```

**Explanation of Questions:**
- **Longest Consecutive Sequence:** (Advanced) Put all numbers in a set. If `num-1` exists, union them. Track the max size.
- **Largest Component Size by Common Factor:** Union numbers that share a prime factor. Track the largest set size.

---

### Pattern 4: 2D Grid Flattening (Islands II)

**How to Identify:**
- **Input:** A 2D Grid where cells turn from Water to Land dynamically.
- **Goal:** Count islands after every operation.
- **Signal:** **"Number of Islands II"** (Online queries). BFS/DFS is too slow to run every time a cell changes.
- **Logic:** Map 2D coordinates `(r, c)` to a 1D ID: `index = r * TotalCols + c`. Use DSU on indices.

**Pseudocode Structure:**

```
def numIslands2(m, n, positions):
    dsu = DSU(m * n)
    grid = [[0] * n for _ in range(m)]
    result = []
    count = 0
    directions = [(0,1), (0,-1), (1,0), (-1,0)]
    
    for r, c in positions:
        if grid[r][c] == 1: # Duplicate land addition
            result.append(count)
            continue
            
        grid[r][c] = 1 # Mark land
        count += 1
        index = r * n + c
        
        # Check 4 neighbors
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < m and 0 <= nc < n and grid[nr][nc] == 1:
                neighbor_index = nr * n + nc
                
                # If they were separate islands, merge them
                if dsu.find(index) != dsu.find(neighbor_index):
                    dsu.union(index, neighbor_index)
                    count -= 1 # 2 islands became 1
                    
        result.append(count)
        
    return result
```

**Explanation of Questions:**
- **Number of Islands II:** Standard application of 2D Mapping + DSU.
- **Making A Large Island:** Change one `0` to `1` to maximize island size. Use DSU to pre-calculate sizes of existing islands, then try connecting neighbors.
---
