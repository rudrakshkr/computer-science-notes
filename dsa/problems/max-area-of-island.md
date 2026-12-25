# Max Area of Island

Difficulty: Medium

---

## Pattern

Graph Traversal (DFS + Flood Fill)

---

## Intuition

Treat each land cell as a node connected to its four adjacent cells.

Use DFS to count all cells belonging to an island. Compare its area with the largest area found so far.

---

## Algorithm

1. Initialize `max` and `count` to 0.
2. Iterate through every cell in the grid.
3. When unvisited land is found, call DFS.
4. In DFS, return if the cell is out of bounds, water or already visited.
5. Increment `count` and mark the cell as visited.
6. Explore its four neighbours recursively.
7. After DFS finishes, update `max` with the island's area and reset `count` to 0.
8. Return `max`.

---

## Complexity

Time: O(m × n), where m is the number of rows and n is the number of columns.

Space: O(m × n) in the worst case due to the recursion stack.

---

## Takeaway

DFS can be used to measure a connected component by counting each cell as it is visited.

Mark cells as visited before exploring their neighbours to avoid counting them more than once.