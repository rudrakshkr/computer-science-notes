# Number of Islands

Difficulty: Medium

---

## Pattern

Graph Traversal (DFS + Flood Fill)

---

## Intuition

Treat the grid as a graph where each land cell is a node connected to its four adjacent cells.

Whenever we encounter unvisited land, increment the island counter and use DFS to mark all connected land cells as visited, preventing the same island from being counted again.

---

## Algorithm

1. Initialize an island counter to 0.
2. Iterate through every cell using two nested loops.
3. Whenever an unvisited land cell ("1") is found, increment the counter and call DFS.
4. Return from DFS if the cell is out of bounds, water or already visited.
5. Mark the current cell as visited by changing "1" to "#".
6. Recursively explore all four directions (up, down, left and right).
7. Return the island counter after traversing the entire grid.

---

## Complexity

Time: O(m × n), where m is the number of rows and n is the number of columns. Each land cell is processed once.

Space: O(m × n) in the worst case due to the recursion stack.

---

## Takeaway

Use DFS to explore an entire connected component before continuing the traversal. Each new unvisited land cell encountered by the outer loops represents a separate island.

Modifying the grid in place eliminates the need for an additional visited Set.