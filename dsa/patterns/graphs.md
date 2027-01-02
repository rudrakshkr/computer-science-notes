# Graphs in JavaScript · Adjacency lists, DFS and BFS

**The first question to ask at any node is “Where can I go in one step?”** The adjacency list gives you the choices. DFS and BFS decide which choice to explore next.

## 1. Read the graph

Imagine four people numbered 0 to 3. Each line is a friendship.

```mermaid
graph TD
    A((0)) --- B((1))
    A --- C((2))
    B --- D((3))
```

| Term | Meaning in this graph |
|---|---|
| Node or vertex | One person. There are 4 vertices, so V = 4. |
| Edge | One friendship. There are 3 edges, so E = 3. |
| Neighbours | People directly connected. The neighbours of 1 are 0 and 3. |
| Path | A route along edges. The path 0 → 1 → 3 takes 2 steps. |

A friendship works both ways, so this graph is **undirected**. In a **directed** graph, an edge from 0 to 1 only guarantees that you can go from 0 to 1.

## 2. Build an adjacency list

An **edge list** stores pairs of connected nodes. An **adjacency list** gives each node its own list of neighbours.

```js
function buildGraph(n, edges) {
    const graph = Array.from({ length: n }, () => []);

    for (const [u, v] of edges) {
        graph[u].push(v);
        graph[v].push(u);
    }

    return graph;
}

const graph = buildGraph(4, [[0, 1], [0, 2], [1, 3]]);
```

For the first pair, `u = 0` and `v = 1`. We put 1 in person 0's list and 0 in person 1's list. Each pair updates two lists because the edges are undirected.

| Pair processed | graph[0] | graph[1] | graph[2] | graph[3] |
|---|---|---|---|---|
| Start | [] | [] | [] | [] |
| [0, 1] | [1] | [0] | [] | [] |
| [0, 2] | [1, 2] | [0] | [0] | [] |
| [1, 3] | [1, 2] | [0, 3] | [0] | [1] |

**Read the index as “whose list?”** For example, `graph[1]` gives `[0, 3]`. Node 2 comes after 1 numerically, but there’s no edge between them. This is why traversal follows `neighbor` instead of `node + 1`.

Two implementation details to remember

- For an edge directed from u to v, keep only `graph[u].push(v)`.
- `Array.from` creates a separate array for each node. With `Array(n).fill([])`, every node shares the same array.

## 3. DFS · Follow one route, then come back

**Depth-first search** explores a neighbour’s entire branch before continuing the current node’s loop. The call stack remembers where each loop paused.

```js
function dfs(graph, node, visited) {
    if (visited.has(node)) return;
    visited.add(node);

    for (const neighbor of graph[node]) {
        dfs(graph, neighbor, visited);
    }
}

const visited = new Set();
dfs(graph, 0, visited);
console.log([...visited]); // [0, 1, 3, 2]
```

### Where does execution resume after return?

| Call | What happens | Visited in order |
|---|---|---|
| dfs(0) | Visit 0. Its loop tries 1 first. | [0] |
| dfs(1) | Visit 1. Its loop tries 0 first. | [0, 1] |
| dfs(0) | Already visited. Return to the loop at 1. | [0, 1] |
| dfs(3) | The next neighbour of 1 is 3. Visit it. | [0, 1, 3] |
| dfs(1) | Already visited. The loops at 3 and then 1 finish. | [0, 1, 3] |
| dfs(2) | The loop at 0 resumes with its second neighbour. | [0, 1, 3, 2] |
| dfs(0) | Already visited. Return and finish. | [0, 1, 3, 2] |

**Why keep nodes in the Set?** We want to remember every node we’ve reached, even after returning from a branch. In a backtracking problem like Word Search, a cell can become available again when we try a different path. That’s when we undo the mark.

**Why log the Set?** This DFS updates the shared Set. Calling `console.log(dfs(...))` directly prints `undefined` because there’s no returned value.

## 4. BFS · Visit one level at a time

**Breadth-first search** uses a queue. The first node added is the first node processed (FIFO). When we discover a node, we mark it visited and put it at the back of the queue.

```js
function bfs(graph, start) {
    const visited = new Set([start]);
    const queue = [start];
    let head = 0;

    while (head < queue.length) {
        const node = queue[head];
        head++;

        for (const neighbor of graph[node]) {
            if (visited.has(neighbor)) continue;

            visited.add(neighbor);
            queue.push(neighbor);
        }
    }

    return [...visited];
}

console.log(bfs(graph, 0)); // [0, 1, 2, 3]
```

### How the head pointer works

`head` is the index of the next node to process. Everything before it has already been processed.

| After processing | Full queue array | head | Still waiting |
|---|---|---:|---|
| Start | [0] | 0 | [0] |
| 0 | [0, 1, 2] | 1 | [1, 2] |
| 1 | [0, 1, 2, 3] | 2 | [2, 3] |
| 2 | [0, 1, 2, 3] | 3 | [3] |
| 3 | [0, 1, 2, 3] | 4 | [] |

**Why does 2 come before 3?** When 1 discovers 3, node 2 is already waiting. Node 3 joins behind it.

**Why mark a node when adding it?** If two nodes share a neighbour, the first one queues it and the second one skips it. This prevents duplicate queue entries.

**Why avoid shift()?** Removing the first item can require moving the remaining items. Advancing `head` takes constant time. Stop when `head === queue.length`.

## 5. Why BFS finds the shortest path

Consider a different graph with two routes from 0 to 5. Each edge takes one step.

```mermaid
graph TD
    A((0)) --- B((1))
    A --- C((2))
    B --- D((3))
    D --- E((4))
    E --- F((5))
    C --- F
```

DFS starting with 1 can reach 5 by following **0 → 1 → 3 → 4 → 5**. That takes four steps.

BFS discovers nodes in order of their distance from 0.

| Steps from 0 | Newly discovered nodes |
|---:|---|
| 0 | 0 |
| 1 | 1, 2 |
| 2 | 3, 5 |

The first time BFS discovers 5, it has found a shortest route, **0 → 2 → 5**, in two steps. All one-step options have already been discovered.

**Traversal order and path are different.** The BFS function above returns the order of discovery. To recover a route, record which node first discovered each neighbour. The fewest steps guarantee applies when each edge has equal cost.

## 6. Time and space complexity

| Operation | Time | Space |
|---|---|---|
| Build the adjacency list | O(V + E) | O(V + E) for the graph |
| Recursive DFS | O(V + E) | O(V) for visited and the call stack |
| BFS with a head pointer | O(V + E) | O(V) for visited and the queue |
| BFS with repeated shift() | O(V² + E) worst case | O(V) |

**Why O(V + E)?** In the first graph we process 4 nodes. Their neighbour lists contain 2 + 2 + 1 + 1 = 6 entries. That’s twice the 3 edges because each friendship appears on both sides. In general, V + 2E simplifies to O(V + E), assuming average constant-time Set operations.

A traversal from one starting node reaches only its connected component. If a fifth person has no friends, starting at 0 will never visit them.

## 7. Grid Traversal

### Core Idea

A 2D grid can be treated as a graph where each cell represents a node and adjacent cells represent its neighbours.

There is no need to construct an adjacency list because neighbours can be calculated directly using coordinates.

### Traversing Neighbours

For a cell at position (r, c):

- Up: (r - 1, c)
- Down: (r + 1, c)
- Left: (r, c - 1)
- Right: (r, c + 1)

Diagonal traversal depends on the problem constraints.

### Base Cases

Stop exploring a cell when:

- It is outside the grid boundaries.
- It is already visited.
- It does not satisfy the traversal condition.

### Flood Fill

Flood fill is a technique used to explore and mark an entire connected region using DFS or BFS.

Starting from one valid cell, recursively or iteratively visit all connected valid neighbouring cells.

### Connected Components

A connected component is a group of nodes reachable from one another.

To count connected components:

1. Iterate through every cell in the grid.
2. Whenever an unvisited valid cell is found, increment the counter.
3. Perform DFS or BFS to mark the entire connected component as visited.
4. Continue traversing the grid.

### In-Place Visited Marking

Instead of maintaining an additional visited Set, modify the original grid to mark cells as visited when input modification is allowed.

Example: grid[r][c] = "#"

Always mark a cell before exploring its neighbours to prevent repeated traversal.

### DFS vs Backtracking

- DFS Traversal: Keep cells marked as visited to avoid processing them again.
- Backtracking: Restore visited cells when returning so they can be reused in other possible paths.

### Complexity

Time: O(m × n), where m is the number of rows and n is the number of columns, assuming each cell is processed once with a constant number of neighbours.

Space: O(m × n) in the worst case due to the recursion stack or BFS queue.

### Takeaway

Whenever a problem involves exploring connected regions in a matrix, consider treating the grid as a graph and applying DFS or BFS.

## Quick revision

| Question | Answer |
|---|---|
| How do I get the next choices? | Loop over `graph[node]`. |
| When do I use DFS? | To follow a branch deeply or check reachability. |
| When do I use BFS? | To explore by level or find the fewest equal-cost steps. |
| Can both check reachability? | Yes. Both visit every node reachable from the start. |
| Will the exact visit order always be the same? | It depends on the order of neighbours in each list. |

---

## Union-Find (Disjoint Set Union)

Union-Find (DSU) is a data structure used to manage groups of connected nodes.

### When to Use

- Detecting cycles in undirected graphs.
- Checking whether two nodes are connected.
- Finding and merging connected components.
- Finding redundant connections.

Unlike DFS/BFS, Union-Find focuses on connectivity rather than traversing actual paths.

### 1. Initialization

Initially, every node is its own parent and belongs to a group of size 1.

```js
const parent = [];
const size = [];

for (let i = 0; i <= n; i++) {
    parent.push(i);
    size.push(1);
}
```

For 4 nodes:

```js
parent = [0, 1, 2, 3, 4];
size   = [1, 1, 1, 1, 1];
```

- parent[node]: Parent of the node.
- size[root]: Number of nodes in the group.
- A node is a root when parent[node] === node.
- Index 0 is unused for 1-indexed nodes.

### 2. Find (with Path Compression)

Find returns the root of the group containing a node.

If two nodes have the same root, they are connected.

Path Compression updates every encountered node's parent to directly point to the root while returning from recursion.

```js
function find(node) {
    if (parent[node] === node) {
        return node;
    }

    parent[node] = find(parent[node]);

    return parent[node];
}
```

Before calling find(1):

    1 → 2 → 3 → 4

After calling find(1):

    1 → 4
    2 → 4
    3 → 4

```js
// Before
parent = [0, 2, 3, 4, 4];

// After
parent = [0, 4, 4, 4, 4];
```

Benefit: Avoids repeatedly travelling through deep trees.

### 3. Union (with Union by Size)

Union merges two separate groups.

Steps:

1. Find the roots of both nodes.
2. If both roots are equal, the nodes are already connected.
3. Otherwise, attach the smaller group to the larger group.
4. Update the larger group's size.

```js
function union(u, v) {
    const rootU = find(u);
    const rootV = find(v);

    if (rootU === rootV) return false;

    if (size[rootU] < size[rootV]) {
        parent[rootU] = rootV;
        size[rootV] += size[rootU];
    } else {
        parent[rootV] = rootU;
        size[rootU] += size[rootV];
    }

    return true;
}
```

Return values:

- true: Groups were successfully merged.
- false: Nodes were already connected.

Always attach the smaller group to the larger group to keep the tree shallow(less tree depth).

Only the size stored at a root needs to be accurate.

### 4. Cycle Detection

Adding an edge between two already connected nodes creates a cycle in an undirected graph.

```js
for (const [u, v] of edges) {
    if (!union(u, v)) {
        // Cycle detected
        return [u, v];
    }
}
```

Example:

```js
edges = [[1,2], [1,3], [3,4], [2,4]];
```

| Edge  | Roots | Action         |
|-------|-------|----------------|
| [1,2] | 1, 2  | Merge          |
| [1,3] | 1, 3  | Merge          |
| [3,4] | 1, 4  | Merge          |
| [2,4] | 1, 1  | Cycle detected |

### 5. Complexity

With Path Compression and Union by Size:

- Find: O(α(n)) amortized
- Union: O(α(n)) amortized
- Processing E edges: O(V + E × α(V))
- Space: O(V)

α(n) is the inverse Ackermann function, which grows extremely slowly.

Find and union are practically constant-time operations.

### Quick Revision

- Find → Find the representative of a group.
- Union → Merge two groups.
- Path Compression → Flatten the tree during find.
- Union by Size → Keep the tree shallow during union.
- Same root → Already connected.
- Different roots → Can be merged.

Remember: Find the roots, compare them, and merge if different.
