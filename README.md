<div align="center">

```
╔══════════════════════════════════════════════════════════════════╗
║                                                                  ║
║    ██████╗ ██████╗  █████╗ ██████╗ ██╗  ██╗                     ║
║   ██╔════╝ ██╔══██╗██╔══██╗██╔══██╗██║  ██║                     ║
║   ██║  ███╗██████╔╝███████║██████╔╝███████║                     ║
║   ██║   ██║██╔══██╗██╔══██║██╔═══╝ ██╔══██║                     ║
║   ╚██████╔╝██║  ██║██║  ██║██║     ██║  ██║                     ║
║    ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝╚═╝     ╚═╝  ╚═╝                    ║
║                                                                  ║
║          A L G O R I T H M S   &   P R O B L E M S              ║
║                                                                  ║
╚══════════════════════════════════════════════════════════════════╝
```

*Everything you need to master graph algorithms —*
*concepts, patterns, code, and curated problems.*

<br>

![Algorithms](https://img.shields.io/badge/Algorithms-8-7f77dd?style=for-the-badge&labelColor=0a0a0f)
![Problems](https://img.shields.io/badge/Problems-30+-1d9e75?style=for-the-badge&labelColor=0a0a0f)
![Language](https://img.shields.io/badge/Language-Python-d85a30?style=for-the-badge&labelColor=0a0a0f)
![License](https://img.shields.io/badge/License-MIT-6b6b80?style=for-the-badge&labelColor=0a0a0f)

</div>

---

## 🗺️ Navigation

| Topic | Difficulty | Category |
|-------|-----------|----------|
| [BFS — Breadth-First Search](#-bfs--breadth-first-search) | 🟢 Beginner | Traversal |
| [DFS — Depth-First Search](#-dfs--depth-first-search) | 🟢 Beginner | Traversal |
| [Cycle Detection](#-cycle-detection) | 🟡 Intermediate | Graph Property |
| [Topological Sort](#-topological-sort) | 🟡 Intermediate | Ordering |
| [Dijkstra's Algorithm](#-dijkstras-algorithm) | 🟡 Intermediate | Shortest Path |
| [Union Find](#-union-find--disjoint-set-union) | 🟡 Intermediate | Data Structure |
| [Minimum Spanning Tree](#-minimum-spanning-tree) | 🔴 Advanced | MST |
| [Problems & Solutions](#-problems--solutions) | 🟢🟡🔴 Mixed | Practice |

---

<br>

# 🔵 BFS — Breadth-First Search

```
Start at node A. Visit all neighbors first, then their neighbors.

  Level 0       Level 1         Level 2
  ┌───┐       ┌───┐ ┌───┐    ┌───┐ ┌───┐ ┌───┐
  │ A │──────▶│ B │ │ C │───▶│ D │ │ E │ │ F │
  └───┘       └───┘ └───┘    └───┘ └───┘ └───┘

  Queue: [A] → [B, C] → [D, E, F] → []
  Order:  A  →  B  →  C  →  D  →  E  →  F
```

### 💡 Core Idea
BFS uses a **queue (FIFO)** to explore nodes level by level. It guarantees the **shortest path** in an **unweighted graph** because it always visits closer nodes first.

### ⏱️ Complexity
| | Value |
|--|--|
| Time | `O(V + E)` — every vertex and edge visited once |
| Space | `O(V)` — queue holds at most all vertices |

### 🧠 When to Use BFS
- Shortest path in **unweighted** graphs
- Level-order traversal
- Finding all nodes within distance `k`
- Multi-source problems (start from multiple nodes at once)

### 📌 Template

```python
from collections import deque

def bfs(graph: dict, start: int) -> list:
    visited = set([start])
    queue   = deque([start])
    order   = []

    while queue:
        node = queue.popleft()
        order.append(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return order

# ── Build graph ──────────────────────────────
graph = {
    0: [1, 2],
    1: [0, 3],
    2: [0, 4],
    3: [1],
    4: [2],
}
print(bfs(graph, 0))   # [0, 1, 2, 3, 4]
```

### 🔑 Key Tricks
- `visited.add(node)` **before** pushing to queue (not after popping) — avoids duplicates
- For **shortest path**, store `(node, distance)` or a parent map in the queue
- For **grid problems**, treat each cell as a node with up to 4 neighbors

---

<br>

# 🟣 DFS — Depth-First Search

```
Start at A. Go as deep as possible, then backtrack.

  ┌───┐
  │ A │
  └─┬─┘
    │
  ┌─▼─┐
  │ B │
  └─┬─┘
    │
  ┌─▼─┐     ┌───┐
  │ D │     │ C │◀── backtracks here
  └───┘     └─┬─┘
              │
            ┌─▼─┐
            │ E │
            └───┘

  Stack/Recursion: A → B → D (backtrack) → C → E
```

### 💡 Core Idea
DFS uses a **stack** (or recursion) to go as deep as possible before backtracking. It explores one full path before trying another.

### ⏱️ Complexity
| | Value |
|--|--|
| Time | `O(V + E)` — every vertex and edge visited once |
| Space | `O(V)` — recursion stack depth |

### 🧠 When to Use DFS
- Detecting **cycles**
- **Topological sort** (DFS-based)
- Finding **connected components**
- **Maze / path existence** problems
- Generating all paths

### 📌 Template — Recursive

```python
def dfs(graph: dict, node: int, visited: set) -> None:
    visited.add(node)
    print(node)

    for neighbor in graph[node]:
        if neighbor not in visited:
            dfs(graph, neighbor, visited)

# ── Usage ─────────────────────────────────────
graph = {0: [1, 2], 1: [0, 3], 2: [0], 3: [1]}
visited = set()
dfs(graph, 0, visited)
```

### 📌 Template — Iterative

```python
def dfs_iterative(graph: dict, start: int) -> list:
    visited = set()
    stack   = [start]
    order   = []

    while stack:
        node = stack.pop()
        if node in visited:
            continue
        visited.add(node)
        order.append(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                stack.append(neighbor)

    return order
```

### 🔑 Key Tricks
- Use **iterative DFS** when recursion limit is a concern (Python default: 1000)
- Track **entry/exit timestamps** for advanced problems (bridge finding, SCC)
- **Pre-order** = process node before neighbors · **Post-order** = process after

---

<br>

# 🟠 Cycle Detection

```
Directed Graph — Cycle exists:        Undirected Graph — Cycle exists:

  ┌───┐   ┌───┐   ┌───┐               ┌───┐   ┌───┐
  │ 0 │──▶│ 1 │──▶│ 2 │               │ 0 │───│ 1 │
  └───┘   └───┘   └─┬─┘               └─┬─┘   └─┬─┘
                    │                   │         │
                    ▼                   └────────▶│
                  ┌───┐                         ┌─┴─┐
                  │ 0 │◀── CYCLE!               │ 2 │ ◀── CYCLE! (0-1-2-0)
                  └───┘                         └───┘
```

---

## 🔴 Directed Graph — DFS 3-Color Marking

### 💡 Core Idea
Track each node with **3 states**:
- `WHITE (0)` — not visited
- `GRAY (1)` — currently in the recursion stack
- `BLACK (2)` — fully processed

A cycle exists if we visit a **GRAY** node (back edge found).

```python
def has_cycle_directed(graph: dict, n: int) -> bool:
    color = [0] * n   # 0=white, 1=gray, 2=black

    def dfs(node: int) -> bool:
        color[node] = 1                      # mark GRAY

        for neighbor in graph[node]:
            if color[neighbor] == 1:         # back edge → cycle!
                return True
            if color[neighbor] == 0:
                if dfs(neighbor):
                    return True

        color[node] = 2                      # mark BLACK
        return False

    for node in range(n):
        if color[node] == 0:
            if dfs(node):
                return True
    return False
```

---

## ⚪ Undirected Graph — DFS with Parent Tracking

### 💡 Core Idea
In an undirected graph, every edge appears **twice** (A→B and B→A). Track the **parent** node so we don't confuse it with a cycle. A cycle exists if we reach an **already-visited** node that is **not** our parent.

```python
def has_cycle_undirected(graph: dict, n: int) -> bool:
    visited = set()

    def dfs(node: int, parent: int) -> bool:
        visited.add(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                if dfs(neighbor, node):
                    return True
            elif neighbor != parent:           # visited & not parent → cycle!
                return True

        return False

    for node in range(n):
        if node not in visited:
            if dfs(node, -1):
                return True
    return False
```

### 🔑 Key Difference
| | Directed | Undirected |
|--|--|--|
| Method | 3-color DFS | Parent-tracking DFS |
| Cycle signal | Back edge to GRAY node | Visited node ≠ parent |
| Alternative | Kahn's Algorithm (BFS) | Union-Find |

---

<br>

# 🟡 Topological Sort

```
Task dependencies → edges mean "must do before":

  ┌─────────┐     ┌─────────┐     ┌─────────┐
  │  Math   │────▶│ Physics │────▶│   Lab   │
  └─────────┘     └─────────┘     └─────────┘
       │                                ▲
       │           ┌─────────┐          │
       └──────────▶│  Stats  │──────────┘
                   └─────────┘

  Valid order: Math → Stats → Physics → Lab
```

### 💡 Core Idea
Topological sort gives a **linear ordering** of nodes in a **DAG** such that for every edge `u → v`, node `u` appears before `v`.

> ⚠️ Only works on **DAGs** — if a cycle exists, topological sort is impossible.

### ⏱️ Complexity
| | Value |
|--|--|
| Time | `O(V + E)` |
| Space | `O(V)` |

---

## Method 1 — Kahn's Algorithm (BFS · Indegree)

```python
from collections import deque

def topological_sort_kahn(graph: dict, n: int) -> list:
    indegree = [0] * n
    for node in graph:
        for neighbor in graph[node]:
            indegree[neighbor] += 1

    queue = deque([i for i in range(n) if indegree[i] == 0])
    order = []

    while queue:
        node = queue.popleft()
        order.append(node)

        for neighbor in graph[node]:
            indegree[neighbor] -= 1
            if indegree[neighbor] == 0:
                queue.append(neighbor)

    return order if len(order) == n else []   # [] means cycle exists
```

## Method 2 — DFS Post-order

```python
def topological_sort_dfs(graph: dict, n: int) -> list:
    visited = set()
    stack   = []

    def dfs(node: int) -> None:
        visited.add(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs(neighbor)
        stack.append(node)                   # push AFTER all neighbors done

    for node in range(n):
        if node not in visited:
            dfs(node)

    return stack[::-1]                       # reverse = topological order
```

### 🔑 Kahn's vs DFS
| | Kahn's (BFS) | DFS Post-order |
|--|--|--|
| Cycle detection | `len(order) != n` | Needs extra color tracking |
| Intuition | Remove zero-dependency nodes | Last to finish = first in order |
| Best for | Course schedule type problems | When you need all orderings |

---

<br>

# 🔴 Dijkstra's Algorithm

```
Find shortest path from node 0 to all others.

        1           3
  0 ──────▶ 1 ──────▶ 3
  │         │         ▲
  4         2         1
  │         │         │
  ▼         ▼         │
  2 ──────▶ 4 ─────────
        5

  Shortest distances from 0:
  ┌────┬────┬────┬────┬────┐
  │ 0  │ 1  │ 2  │ 3  │ 4  │
  ├────┼────┼────┼────┼────┤
  │ 0  │ 1  │ 4  │ 4  │ 3  │
  └────┴────┴────┴────┴────┘
```

### 💡 Core Idea
Dijkstra uses a **min-heap** to always process the closest unvisited node next — a greedy approach that works when all edge weights are **non-negative**.

> ⚠️ Does **not** work with negative edge weights. Use Bellman-Ford instead.

### ⏱️ Complexity
| | Value |
|--|--|
| Time | `O((V + E) log V)` |
| Space | `O(V)` |

### 📌 Template

```python
import heapq

def dijkstra(graph: dict, start: int) -> dict:
    # graph[u] = [(weight, v), ...]
    dist = {node: float('inf') for node in graph}
    dist[start] = 0
    heap = [(0, start)]                    # (distance, node)

    while heap:
        d, node = heapq.heappop(heap)

        if d > dist[node]:                 # stale entry — skip
            continue

        for weight, neighbor in graph[node]:
            new_dist = dist[node] + weight
            if new_dist < dist[neighbor]:
                dist[neighbor] = new_dist
                heapq.heappush(heap, (new_dist, neighbor))

    return dist
```

### 🔑 Key Tricks
- `if d > dist[node]: continue` — heap may have outdated entries, always skip them
- For **path reconstruction**, maintain a `parent = {}` dict alongside `dist`
- For **grid** shortest path with variable weights, treat cells as nodes

---

<br>

# 🟤 Union Find — Disjoint Set Union

```
Initially: 5 separate components
  {0}  {1}  {2}  {3}  {4}

After union(0,1) → union(2,3) → union(1,2):

  root: 0──┐         4
           1──┐
              2──┐
                 3

  All of {0,1,2,3} share one root. {4} is separate.

  find(0) == find(3) → True     connected!
  find(0) == find(4) → False    not connected
```

### 💡 Core Idea
Union Find tracks **connected components** efficiently with two operations:
- `find(x)` — get the root/representative of `x`'s component
- `union(x, y)` — merge the components containing `x` and `y`

Optimized with **path compression** + **union by rank** for near O(1) per operation.

### ⏱️ Complexity
| | Value |
|--|--|
| Time | `O(α(V))` ≈ `O(1)` amortized (α = inverse Ackermann) |
| Space | `O(V)` |

### 📌 Template

```python
class UnionFind:
    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank   = [0] * n

    def find(self, x: int) -> int:
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # path compression
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False                   # already same component

        if self.rank[rx] < self.rank[ry]:
            rx, ry = ry, rx
        self.parent[ry] = rx
        if self.rank[rx] == self.rank[ry]:
            self.rank[rx] += 1

        return True                        # merged successfully

    def connected(self, x: int, y: int) -> bool:
        return self.find(x) == self.find(y)

# ── Example ───────────────────────────────────
uf = UnionFind(5)
uf.union(0, 1)
uf.union(2, 3)
uf.union(1, 2)
print(uf.connected(0, 3))   # True
print(uf.connected(0, 4))   # False
```

### 🔑 When to Use Union Find
- Count **connected components**
- Detect **cycles in undirected graphs** (`union()` returns `False` = cycle)
- Kruskal's MST
- **Dynamic connectivity** — merge and query

---

<br>

# 🌲 Minimum Spanning Tree

```
Connect all nodes with minimum total edge weight.

  Original graph:            MST:

  0 ──4── 1                  0 ──4── 1
  │ ╲     │                  │
  3   8   2                  3
  │     ╲ │                  │
  3 ──5── 2                  3 ──5── 2

  All edges: 4+8+3+2+5 = 22      MST total: 3+4+2+5 = 14  ✓
```

### 💡 Core Idea
A **Minimum Spanning Tree** connects all `V` nodes using exactly `V-1` edges with the smallest possible total weight. Two classic algorithms:

---

## Method 1 — Kruskal's (Sort edges + Union Find)

Sort all edges by weight. Greedily pick the cheapest edge that **doesn't create a cycle**.

```python
def kruskal(n: int, edges: list) -> int:
    # edges = [(weight, u, v), ...]
    edges.sort()
    uf    = UnionFind(n)
    total = 0
    count = 0

    for weight, u, v in edges:
        if uf.union(u, v):                 # False = would create cycle, skip
            total += weight
            count += 1
            if count == n - 1:            # MST needs exactly n-1 edges
                break

    return total if count == n - 1 else -1
```

---

## Method 2 — Prim's (Grow from one node)

Start from node 0. Always extend the MST by the **cheapest available edge** to an unvisited node.

```python
import heapq

def prims(graph: dict, n: int) -> int:
    # graph[u] = [(weight, v), ...]
    visited = set([0])
    heap    = graph[0][:]
    heapq.heapify(heap)
    total   = 0

    while heap and len(visited) < n:
        weight, node = heapq.heappop(heap)

        if node in visited:
            continue

        visited.add(node)
        total += weight

        for edge in graph[node]:
            if edge[1] not in visited:
                heapq.heappush(heap, edge)

    return total if len(visited) == n else -1
```

### 🔑 Kruskal vs Prim
| | Kruskal | Prim |
|--|--|--|
| Approach | Sort all edges | Grow from one node |
| Core DS | Union Find | Min-heap |
| Time | `O(E log E)` | `O(E log V)` |
| Best for | Sparse graphs | Dense graphs |

---

<br>

---

# 🧩 Problems & Solutions

> All solutions in Python. Click any problem to expand.
> 🟢 Easy · 🟡 Medium · 🔴 Hard

---

## 📘 BFS Problems

<details>
<summary><b>🟢 Number of Islands — LC #200</b></summary>

**Problem:** Given a 2D grid of `'1'` (land) and `'0'` (water), return the number of islands.

**Approach:** For each unvisited `'1'`, launch a BFS that marks all connected land as visited. Count how many times we start a new BFS.

```python
from collections import deque

def numIslands(grid: list[list[str]]) -> int:
    if not grid: return 0
    rows, cols = len(grid), len(grid[0])
    visited    = set()
    islands    = 0

    def bfs(r, c):
        queue = deque([(r, c)])
        visited.add((r, c))
        while queue:
            row, col = queue.popleft()
            for dr, dc in [(1,0),(-1,0),(0,1),(0,-1)]:
                nr, nc = row+dr, col+dc
                if 0 <= nr < rows and 0 <= nc < cols \
                   and (nr,nc) not in visited and grid[nr][nc] == '1':
                    visited.add((nr, nc))
                    queue.append((nr, nc))

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1' and (r,c) not in visited:
                bfs(r, c)
                islands += 1

    return islands
```
**Time:** `O(m × n)` &nbsp; **Space:** `O(m × n)`

</details>

---

<details>
<summary><b>🟡 Rotting Oranges — LC #994</b></summary>

**Problem:** Grid has `0` (empty), `1` (fresh orange), `2` (rotten). Each minute, rotten oranges rot adjacent fresh ones. Return minutes until all rotten, or `-1` if impossible.

**Approach:** Multi-source BFS from all rotten oranges simultaneously. Time = number of BFS levels.

```python
from collections import deque

def orangesRotting(grid: list[list[int]]) -> int:
    rows, cols = len(grid), len(grid[0])
    queue = deque()
    fresh = 0

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue.append((r, c, 0))
            elif grid[r][c] == 1:
                fresh += 1

    time = 0
    while queue:
        r, c, t = queue.popleft()
        for dr, dc in [(1,0),(-1,0),(0,1),(0,-1)]:
            nr, nc = r+dr, c+dc
            if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                grid[nr][nc] = 2
                fresh -= 1
                time = t + 1
                queue.append((nr, nc, t+1))

    return time if fresh == 0 else -1
```
**Time:** `O(m × n)` &nbsp; **Space:** `O(m × n)`

</details>

---

<details>
<summary><b>🟡 Word Ladder — LC #127</b></summary>

**Problem:** Find the shortest transformation sequence from `beginWord` to `endWord` where each step changes exactly one letter and every intermediate word must be in `wordList`.

**Approach:** BFS where each word is a node. Try all single-character mutations — if the new word is in the word set, add it to the queue.

```python
from collections import deque

def ladderLength(beginWord: str, endWord: str, wordList: list[str]) -> int:
    word_set = set(wordList)
    if endWord not in word_set:
        return 0

    queue   = deque([(beginWord, 1)])
    visited = {beginWord}

    while queue:
        word, steps = queue.popleft()
        for i in range(len(word)):
            for c in 'abcdefghijklmnopqrstuvwxyz':
                new_word = word[:i] + c + word[i+1:]
                if new_word == endWord:
                    return steps + 1
                if new_word in word_set and new_word not in visited:
                    visited.add(new_word)
                    queue.append((new_word, steps+1))

    return 0
```
**Time:** `O(M² × N)` &nbsp; **Space:** `O(M² × N)`

</details>

---

## 📗 DFS Problems

<details>
<summary><b>🟢 Clone Graph — LC #133</b></summary>

**Problem:** Return a deep copy of a connected undirected graph given a reference to one node.

**Approach:** DFS with a `visited` map from original nodes to their clones.

```python
def cloneGraph(node):
    if not node: return None
    visited = {}

    def dfs(n):
        if n in visited:
            return visited[n]
        clone = Node(n.val)
        visited[n] = clone
        for neighbor in n.neighbors:
            clone.neighbors.append(dfs(neighbor))
        return clone

    return dfs(node)
```
**Time:** `O(V + E)` &nbsp; **Space:** `O(V)`

</details>

---

<details>
<summary><b>🟡 Pacific Atlantic Water Flow — LC #417</b></summary>

**Problem:** Find all cells from which water can flow to both the Pacific (top/left border) and Atlantic (bottom/right border) oceans.

**Approach:** Reverse DFS — flow **up** from each ocean border. The answer is the intersection of both reachable sets.

```python
def pacificAtlantic(heights: list[list[int]]) -> list[list[int]]:
    rows, cols = len(heights), len(heights[0])
    pac, atl   = set(), set()

    def dfs(r, c, visited, prev):
        if (r,c) in visited or r < 0 or c < 0 \
           or r >= rows or c >= cols or heights[r][c] < prev:
            return
        visited.add((r, c))
        for dr, dc in [(1,0),(-1,0),(0,1),(0,-1)]:
            dfs(r+dr, c+dc, visited, heights[r][c])

    for r in range(rows):
        dfs(r, 0,      pac, heights[r][0])
        dfs(r, cols-1, atl, heights[r][cols-1])
    for c in range(cols):
        dfs(0,      c, pac, heights[0][c])
        dfs(rows-1, c, atl, heights[rows-1][c])

    return [[r,c] for r in range(rows) for c in range(cols)
            if (r,c) in pac and (r,c) in atl]
```
**Time:** `O(m × n)` &nbsp; **Space:** `O(m × n)`

</details>

---

## 📙 Cycle Detection Problems

<details>
<summary><b>🟡 Course Schedule — LC #207</b></summary>

**Problem:** Given `n` courses with prerequisites `[a, b]` (b before a), can you finish all courses?

**Approach:** Detect cycle in a directed graph using 3-color DFS.

```python
def canFinish(numCourses: int, prerequisites: list[list[int]]) -> bool:
    graph = {i: [] for i in range(numCourses)}
    for a, b in prerequisites:
        graph[b].append(a)

    state = [0] * numCourses   # 0=unvisited, 1=visiting, 2=done

    def dfs(node: int) -> bool:
        if state[node] == 1: return False   # cycle
        if state[node] == 2: return True

        state[node] = 1
        for nei in graph[node]:
            if not dfs(nei): return False
        state[node] = 2
        return True

    return all(dfs(i) for i in range(numCourses))
```
**Time:** `O(V + E)` &nbsp; **Space:** `O(V + E)`

</details>

---

## 📒 Topological Sort Problems

<details>
<summary><b>🟡 Course Schedule II — LC #210</b></summary>

**Problem:** Return a valid course ordering, or `[]` if impossible.

**Approach:** DFS post-order topological sort. Reversed post-order = valid ordering.

```python
def findOrder(numCourses: int, prerequisites: list[list[int]]) -> list[int]:
    graph = {i: [] for i in range(numCourses)}
    for a, b in prerequisites:
        graph[b].append(a)

    state  = [0] * numCourses
    result = []

    def dfs(node: int) -> bool:
        if state[node] == 1: return False
        if state[node] == 2: return True
        state[node] = 1
        for nei in graph[node]:
            if not dfs(nei): return False
        state[node] = 2
        result.append(node)
        return True

    for i in range(numCourses):
        if not dfs(i): return []

    return result[::-1]
```
**Time:** `O(V + E)` &nbsp; **Space:** `O(V + E)`

</details>

---

<details>
<summary><b>🔴 Alien Dictionary — LC #269</b></summary>

**Problem:** Given a sorted list of alien-language words, find the character order of the alien alphabet.

**Approach:** Build a directed graph from adjacent word pairs, then topological sort. Detect cycles = invalid input.

```python
from collections import defaultdict, deque

def alienOrder(words: list[str]) -> str:
    adj      = defaultdict(set)
    indegree = {c: 0 for word in words for c in word}

    for i in range(len(words) - 1):
        w1, w2  = words[i], words[i+1]
        min_len = min(len(w1), len(w2))
        if len(w1) > len(w2) and w1[:min_len] == w2[:min_len]:
            return ""
        for j in range(min_len):
            if w1[j] != w2[j]:
                if w2[j] not in adj[w1[j]]:
                    adj[w1[j]].add(w2[j])
                    indegree[w2[j]] += 1
                break

    queue  = deque([c for c in indegree if indegree[c] == 0])
    result = []

    while queue:
        c = queue.popleft()
        result.append(c)
        for nei in adj[c]:
            indegree[nei] -= 1
            if indegree[nei] == 0:
                queue.append(nei)

    return "".join(result) if len(result) == len(indegree) else ""
```
**Time:** `O(C)` C = total characters &nbsp; **Space:** `O(1)` (26 chars max)

</details>

---

## 📕 Dijkstra Problems

<details>
<summary><b>🟡 Network Delay Time — LC #743</b></summary>

**Problem:** Signal sent from node `k`. Find the time for all nodes to receive it, or `-1` if any node unreachable.

**Approach:** Dijkstra from `k`. Answer = max shortest-path distance.

```python
import heapq

def networkDelayTime(times: list[list[int]], n: int, k: int) -> int:
    graph = defaultdict(list)
    for u, v, w in times:
        graph[u].append((w, v))

    dist = {i: float('inf') for i in range(1, n+1)}
    dist[k] = 0
    heap = [(0, k)]

    while heap:
        d, node = heapq.heappop(heap)
        if d > dist[node]: continue
        for w, nei in graph[node]:
            if dist[node] + w < dist[nei]:
                dist[nei] = dist[node] + w
                heapq.heappush(heap, (dist[nei], nei))

    result = max(dist.values())
    return result if result < float('inf') else -1
```
**Time:** `O((V + E) log V)` &nbsp; **Space:** `O(V + E)`

</details>

---

<details>
<summary><b>🔴 Swim in Rising Water — LC #778</b></summary>

**Problem:** Grid where `grid[i][j]` = elevation. At time `t`, you can swim to cells with elevation ≤ `t`. Find earliest time to reach bottom-right from top-left.

**Approach:** Dijkstra where cost to reach a cell = `max(current_cost, cell_elevation)`.

```python
import heapq

def swimInWater(grid: list[list[int]]) -> int:
    n    = len(grid)
    heap = [(grid[0][0], 0, 0)]
    dist = [[float('inf')] * n for _ in range(n)]
    dist[0][0] = grid[0][0]

    while heap:
        cost, r, c = heapq.heappop(heap)
        if r == n-1 and c == n-1:
            return cost
        for dr, dc in [(1,0),(-1,0),(0,1),(0,-1)]:
            nr, nc = r+dr, c+dc
            if 0 <= nr < n and 0 <= nc < n:
                new_cost = max(cost, grid[nr][nc])
                if new_cost < dist[nr][nc]:
                    dist[nr][nc] = new_cost
                    heapq.heappush(heap, (new_cost, nr, nc))

    return -1
```
**Time:** `O(n² log n)` &nbsp; **Space:** `O(n²)`

</details>

---

## 📔 Union Find Problems

<details>
<summary><b>🟡 Number of Provinces — LC #547</b></summary>

**Problem:** Given adjacency matrix of `n` cities, return number of provinces (connected components).

```python
def findCircleNum(isConnected: list[list[int]]) -> int:
    n  = len(isConnected)
    uf = UnionFind(n)

    for i in range(n):
        for j in range(i+1, n):
            if isConnected[i][j] == 1:
                uf.union(i, j)

    return len({uf.find(i) for i in range(n)})
```
**Time:** `O(n²)` &nbsp; **Space:** `O(n)`

</details>

---

<details>
<summary><b>🔴 Accounts Merge — LC #721</b></summary>

**Problem:** Merge accounts that share at least one email. Each account has a name + list of emails.

**Approach:** Union Find on account indices. Map each email to the first account index seen, union when email repeats.

```python
from collections import defaultdict

def accountsMerge(accounts: list[list[str]]) -> list[list[str]]:
    uf          = UnionFind(len(accounts))
    email_to_id = {}

    for i, account in enumerate(accounts):
        for email in account[1:]:
            if email in email_to_id:
                uf.union(i, email_to_id[email])
            else:
                email_to_id[email] = i

    groups = defaultdict(list)
    for email, i in email_to_id.items():
        groups[uf.find(i)].append(email)

    return [[accounts[root][0]] + sorted(emails)
            for root, emails in groups.items()]
```
**Time:** `O(N log N)` &nbsp; **Space:** `O(N)`

</details>

---

## 📓 MST Problems

<details>
<summary><b>🟡 Min Cost to Connect All Points — LC #1584</b></summary>

**Problem:** Given `n` points on a plane, find the minimum cost to connect all points using Manhattan distance.

**Approach:** Prim's algorithm — every point is a node, edge weight = Manhattan distance.

```python
import heapq

def minCostConnectPoints(points: list[list[int]]) -> int:
    n       = len(points)
    visited = set()
    heap    = [(0, 0)]
    total   = 0

    while len(visited) < n:
        cost, i = heapq.heappop(heap)
        if i in visited: continue
        visited.add(i)
        total += cost
        for j in range(n):
            if j not in visited:
                dist = abs(points[i][0]-points[j][0]) + \
                       abs(points[i][1]-points[j][1])
                heapq.heappush(heap, (dist, j))

    return total
```
**Time:** `O(n² log n)` &nbsp; **Space:** `O(n²)`

</details>

---

<br>

## 🧭 Decision Guide

```
What do I need?
─────────────────────────────────────────────────────────────────────
  Shortest path
  ├── Unweighted graph              →  BFS              O(V+E)
  ├── Weighted, non-negative        →  Dijkstra         O((V+E) log V)
  └── Weighted, with negatives      →  Bellman-Ford     O(V·E)

  Minimum spanning tree
  ├── Sparse / edge list given      →  Kruskal          O(E log E)
  └── Dense / adjacency given       →  Prim             O(E log V)

  Ordering
  └── Dependency ordering (DAG)     →  Topological Sort O(V+E)

  Cycle detection
  ├── Directed graph                →  DFS 3-color
  └── Undirected graph              →  DFS parent / Union Find

  Connectivity
  ├── Static components             →  BFS / DFS        O(V+E)
  └── Dynamic merge + query         →  Union Find       O(α(V))
─────────────────────────────────────────────────────────────────────
```

---

<div align="center">

```
  ┌─────┐       ┌─────┐       ┌─────┐
  │  A  │──────▶│  B  │──────▶│  D  │
  └─────┘       └─────┘       └─────┘
     │                            ▲
     │           ┌─────┐          │
     └──────────▶│  C  │──────────┘
                 └─────┘
```

*Built for learners. MIT License.*

⭐ **Star this repo if it helped you!**

</div>
