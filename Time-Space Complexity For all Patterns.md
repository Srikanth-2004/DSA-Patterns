### **Big-O Complexity Cheat Sheet**

| **Topic**            | **Pattern**               | **Time Complexity**        | **Space Complexity** | **Why?**                                                  |
| -------------------- | ------------------------- | -------------------------- | -------------------- | --------------------------------------------------------- |
| **HashMaps**         | Two Sum / Seen Check      | $O(N)$                     | $O(N)$               | One pass through array; Map stores up to N elements.      |
|                      | Subarray Sum (Prefix Map) | $O(N)$                     | $O(N)$               | Iterate once; Map stores distinct prefix sums.            |
|                      | Grouping Anagrams         | $O(N \cdot K \log K)$      | $O(N \cdot K)$       | $N$ strings of length $K$. Sorting key takes $K \log K$.  |
| **Trees**            | DFS (Recursion)           | $O(N)$                     | $O(H)$               | Visit every node once. Stack depth = Height ($H$).        |
|                      | BFS (Level Order)         | $O(N)$                     | $O(W)$               | Visit every node. Queue stores widest level ($W$).        |
|                      | BST Search / Insert       | $O(H)$                     | $O(1)$               | Skip half the tree each step. Best: $\log N$, Worst: $N$. |
| **Heaps**            | Top K Elements            | $O(N \log K)$              | $O(K)$               | Push $N$ times into heap of size $K$.                     |
|                      | Merge K Sorted Lists      | $O(N \log K)$              | $O(K)$               | $N$ total elements. Heap only holds $K$ heads at once.    |
|                      | Median Finder             | $O(\log N)$                | $O(N)$               | Insert takes $\log N$. Storing all elements takes $N$.    |
| **Graphs**           | DFS / BFS (Matrix)        | $O(R \cdot C)$             | $O(R \cdot C)$       | Visit every cell once.                                    |
|                      | DFS / BFS (Adj List)      | $O(V + E)$                 | $O(V)$               | Visit every vertex and edge.                              |
|                      | Topological Sort          | $O(V + E)$                 | $O(V)$               | Process all nodes and edges (Kahn's Algo).                |
|                      | Dijkstra's Algo           | $O(E \log V)$              | $O(V + E)$           | Each edge pushes to heap ($\log V$).                      |
|                      | Union-Find (DSU)          | $O(N \cdot \alpha(N))$     | $O(N)$               | $\alpha$ is Inverse Ackermann (effectively $O(1)$).       |
| **Tries**            | Insert / Search           | $O(L)$                     | $O(N \cdot L)$       | $L$ is word length. Space is total characters stored.     |
|                      | Max XOR (Bitwise Trie)    | $O(N \cdot 32)$            | $O(N \cdot 32)$      | Constant depth (32 bits) for every number.                |
| **DP**               | 0/1 Knapsack              | $O(N \cdot W)$             | $O(N \cdot W)$       | Fill matrix of Items $\times$ Capacity.                   |
|                      | Unbounded Knapsack        | $O(N \cdot W)$             | $O(W)$               | 1D Array optimization possible.                           |
|                      | LCS / Edit Distance       | $O(N \cdot M)$             | $O(N \cdot M)$       | Fill matrix of String1 $\times$ String2.                  |
|                      | Palindromic Substrings    | $O(N^2)$                   | $O(N^2)$             | Check every substring range $[i, j]$.                     |
| **Segment Tree**     | Build                     | $O(N)$                     | $O(N)$               | 4 nodes per element.                                      |
|                      | Update / Query            | $O(\log N)$                | $O(N)$               | Traverse height of the tree.                              |
| **Fenwick Tree**     | Update / Query            | $O(\log N)$                | $O(N)$               | Traverse bits (height is $\log N$).                       |
| **Two Pointers**     | Collision / Slow-Fast     | $O(N)$                     | $O(1)$               | Pass through array at most twice.                         |
|                      | Merge Two Sorted          | $O(N + M)$                 | $O(1)$               | Iterate both arrays once.                                 |
| **Sliding Window**   | Fixed / Variable          | $O(N)$                     | $O(1)$               | Left and Right pointers move only forward.                |
| **Binary Search**    | Standard Search           | $O(\log N)$                | $O(1)$               | Halve search space every step.                            |
|                      | Search on Answer          | $O(N \log (\text{Range}))$ | $O(1)$               | Check function takes $O(N)$, called $\log R$ times.       |
| **Recursion**        | Subsets                   | $O(2^N)$                   | $O(N)$               | $2^N$ total subsets. Stack depth $N$.                     |
|                      | Permutations              | $O(N!)$                    | $O(N)$               | $N!$ total permutations.                                  |
|                      | N-Queens                  | $O(N!)$                    | $O(N^2)$             | Search space roughly factorial. Board is $N^2$.           |
| **Greedy**           | Interval Scheduling       | $O(N \log N)$              | $O(1)$               | Dominated by Sorting. Scan is linear.                     |
|                      | Jump Game                 | $O(N)$                     | $O(1)$               | Single pass tracking max reach.                           |
| **Bit Manipulation** | Single Number (XOR)       | $O(N)$                     | $O(1)$               | Single pass.                                              |
|                      | Subsets (Mask)            | $O(2^N \cdot N)$           | $O(2^N \cdot N)$     | $2^N$ states, each takes $N$ to build.                    |
| **Geometry**         | Convex Hull               | $O(N \log N)$              | $O(N)$               | Sorting points by angle/coord dominates.                  |
| **Intervals**        | Merge Intervals           | $O(N \log N)$              | $O(N)$               | Sorting takes $N \log N$. Output list takes $N$.          |

---

### **Quick Rules of Thumb**
1. **$N \le 1,000,000$**: You need **$O(N)$** or **$O(N \log N)$**. ($O(N^2)$ will TLE).
2. **$N \le 10,000$**: **$O(N^2)$** might pass, but risk. Aim for better.
3. **$N \le 20$**: **$O(2^N)$** or **$O(N!)$** (Recursion/Backtracking) is fine.
4. **Sorted Array**: Look for **Binary Search** ($O(\log N)$) or **Two Pointers**.
5. **"K" Items**: Look for **Heaps** ($O(N \log K)$).
6. **Subarrays/Substrings**: Look for **Sliding Window** ($O(N)$).
7. **Permutations/Combinations**: It will be exponential. Space is stack depth ($O(N)$).