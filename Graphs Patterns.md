### Pattern 1: DFS (Flood Fill / Connectivity)

**How to Identify:**
- **Input:** Matrix (Grid) or Adjacency List.
- **Goal:** Count **Islands**, Find connected regions, or Check if a path exists.
- **Signal:** "Connected components," "Number of provinces," "Change color of region."
- **Logic:** Go deep into one path, mark nodes as visited, then backtrack.

**Pseudocode Structure (Island Problem on Grid):**

```
def solve(grid):
    if not grid: return 0
    rows, cols = len(grid), len(grid[0])
    count = 0
    
    def dfs(r, c):
        # Boundary Check + Visited/Water Check
        if (r < 0 or c < 0 or r >= rows or c >= cols or 
            grid[r][c] == '0'):
            return
        
        grid[r][c] = '0' # Mark visited (sink the island)
        
        # Explore neighbors (Up, Down, Left, Right)
        dfs(r+1, c)
        dfs(r-1, c)
        dfs(r, c+1)
        dfs(r, c-1)

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1': # Found new land
                count += 1
                dfs(r, c) # Erase the entire island
                
    return count
```

**Explanation of Questions:**
- **Number of Islands:** Iterate grid, launch DFS on '1's, increment count.
- **Max Area of Island:** Same logic, but DFS returns sum of `1 + dfs(neighbors)`.
- **Pacific Atlantic Water Flow:** Run DFS from Ocean borders inward. Intersection is the answer.

---

### Pattern 2: BFS (Shortest Path in Unweighted Graph)

**How to Identify:**
- **Input:** Graph or Matrix.
- **Goal:** Find the **Shortest Path** (minimum steps) from A to B.
- **Signal:** "Shortest distance," "Nearest 0," "Minimum moves."
- **Logic:** Expand in concentric circles layer-by-layer using a Queue.

**Pseudocode Structure:**

```
from collections import deque

def shortestPath(grid):
    queue = deque([(0, 0, 0)]) # (row, col, steps)
    visited = set([(0, 0)])
    directions = [(0,1), (0,-1), (1,0), (-1,0)]
    
    while queue:
        r, c, steps = queue.popleft()
        
        if (r, c) == target: return steps
        
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if isValid(nr, nc) and (nr, nc) not in visited:
                visited.add((nr, nc))
                queue.append((nr, nc, steps + 1))
                
    return -1
```

**Explanation of Questions:**
- **01 Matrix:** Find distance of nearest 0 for each cell. (Multi-source BFS: add all 0s to queue first).
- **Rotting Oranges:** Time to rot all. (Multi-source BFS).
- **Word Ladder:** Shortest transformation path. (Graph is words; neighbors differ by 1 char).

---

### Pattern 3: Topological Sort (Dependencies)

**How to Identify:**
- **Input:** Directed Graph (often represented as "Prerequisites" or "Pairs").
- **Goal:** Find a valid **Ordering** of tasks or check for **Cycles** (Deadlock).
- **Signal:** "Course Schedule," "Build order," "A depends on B."
- **Logic (Kahn's Algo):** Track **In-Degree** (number of parents). Process nodes with 0 In-Degree first.

**Pseudocode Structure:**

```
from collections import deque

def canFinish(numCourses, prerequisites):
    adj = {i: [] for i in range(numCourses)}
    in_degree = [0] * numCourses
    
    # 1. Build Graph
    for course, pre in prerequisites:
        adj[pre].append(course)
        in_degree[course] += 1
        
    # 2. Add sources (0 in-degree) to queue
    queue = deque([i for i in range(numCourses) if in_degree[i] == 0])
    count = 0
    
    # 3. Process
    while queue:
        curr = queue.popleft()
        count += 1 # Took one course
        
        for neighbor in adj[curr]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
                
    return count == numCourses # True if no cycle
```

**Explanation of Questions:**
- **Course Schedule I:** Detect cycle (True/False).
- **Course Schedule II:** Return the actual order (list `result` instead of `count`).
- **Alien Dictionary:** Derive alphabet order from sorted word list (Advanced Topo Sort).

---

### Pattern 4: Union-Find (Disjoint Set Union - DSU)

**How to Identify:**
- **Input:** Edges or Connections in an Undirected Graph.
- **Goal:** Group elements, Count **Components**, or Validate a **Tree**.
- **Signal:** "Mergers," "Friend circles," "Redundant connection." Faster than DFS for dynamic connectivity.

**Pseudocode Structure:**

```
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        
    def find(self, x):
        if self.parent[x] != x:
            # Path Compression
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]
        
    def union(self, x, y):
        rootX = self.find(x)
        rootY = self.find(y)
        if rootX != rootY:
            self.parent[rootX] = rootY
            return True # Successful union
        return False # Cycle detected / Already connected

def solve(n, edges):
    dsu = DSU(n)
    components = n
    for u, v in edges:
        if dsu.union(u, v):
            components -= 1
    return components
```

**Explanation of Questions:**
- **Number of Provinces:** Count connected sub-graphs.
- **Redundant Connection:** If `union(u, v)` returns False, that edge creates a cycle (is redundant).
- **Graph Valid Tree:** Must have `N-1` edges and 1 connected component (no cycles).

---

### Pattern 5: Dijkstra’s (Shortest Path Weighted)

**How to Identify:**
- **Input:** Weighted Graph (Edges have costs/times).
- **Goal:** Find **Minimum Cost/Time** from Source to Target.
- **Signal:** BFS is insufficient because edges have different weights.
- **Logic:** BFS + Priority Queue. Always explore the "cheapest" current path first.

**Pseudocode Structure:**

```
import heapq

def networkDelayTime(times, n, k):
    adj = {i: [] for i in range(1, n + 1)}
    for u, v, w in times:
        adj[u].append((v, w))
        
    # Min Heap: (current_dist, node)
    min_heap = [(0, k)] 
    visited = {}
    
    while min_heap:
        dist, node = heapq.heappop(min_heap)
        
        if node in visited: continue
        visited[node] = dist
        
        for neighbor, weight in adj[node]:
            if neighbor not in visited:
                heapq.heappush(min_heap, (dist + weight, neighbor))
                
    return max(visited.values()) if len(visited) == n else -1
```

**Explanation of Questions:**
- **Network Delay Time:** Time for signal to reach all nodes.
- **Cheapest Flights Within K Stops:** Dijkstra with a constraint (modified to track steps).
- **Path with Maximum Probability:** Max-Heap variant (multiply probabilities).
---
