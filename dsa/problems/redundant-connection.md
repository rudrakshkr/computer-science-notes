# Redundant Connection

Difficulty: Medium

---

## Pattern

Graphs – Union-Find (Disjoint Set Union)

---

## Intuition

A tree containing n nodes has n - 1 edges.
Adding one extra edge creates a cycle.

If two nodes are already connected, adding another edge between them creates a cycle.

Use Union-Find to efficiently check whether two nodes belong to the same group.

---

## Algorithm

1. Initialize a parent array where every node is its own parent.
2. Initialize a size array where every group has size 1.
3. Iterate through each edge [u, v].
4. Find the roots of both nodes using Path Compression.
5. If both roots are equal, return the current edge.
6. Otherwise, merge the smaller group into the larger group using Union by Size.
7. Update the size of the merged group.

---

## Example

Input: [[1,2], [1,3], [3,4], [2,4]]

| Edge  | Roots | Action         |
|-------|-------|----------------|
| [1,2] | 1, 2  | Merge          |
| [1,3] | 1, 3  | Merge          |
| [3,4] | 1, 4  | Merge          |
| [2,4] | 1, 1  | Cycle detected |

Output: [2,4]

---

## Complexity

Time: O(n × α(n)) ≈ O(n)

Space: O(n)

Where n is the number of edges and α(n) is the inverse Ackermann function.

---

## Takeaway

Use Union-Find to efficiently detect cycles in undirected graphs.

- Different roots → Merge the groups.
- Same root → Cycle detected.

Processing edges in input order ensures that the first failed union
identifies the last edge of the unique cycle in the input.