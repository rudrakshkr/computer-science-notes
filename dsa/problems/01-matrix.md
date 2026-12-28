# 01 Matrix

Difficulty: Medium

---

## Pattern

Graph Traversal (Multi-Source BFS)

---

## Intuition

Start BFS from all `0` cells at the same time.

Each time we reach an unvisited neighbour, its distance is one more than the current cell's distance.

Because BFS explores level by level, the first distance assigned to a cell is its shortest distance to a `0`.

---

## Algorithm

1. Create a result matrix filled with `-1` to represent unvisited cells.
2. Scan the input matrix. For each `0`, set its result to `0` in the matrix and add its coordinates to the queue.
3. Process cells from the queue using a head pointer.
4. Check each cell's four neighbours.
5. For every unvisited neighbour, set its distance to the current cell's distance plus `1`.
6. Add the neighbour to the queue.
7. Return the result matrix after the queue is processed.

---

## Complexity

Time: O(m × n), where m is the number of rows and n is the number of columns.

Space: O(m × n) for the result matrix and queue.

---

## Takeaway

Use multi-source BFS to find the shortest distance from each cell to its nearest starting point.

Assign a cell's distance before adding it to the queue so it is not added multiple times.