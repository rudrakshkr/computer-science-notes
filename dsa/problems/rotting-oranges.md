# Rotting Oranges

Difficulty: Medium

---

## Pattern

Graph Traversal (Multi-Source BFS)

---

## Intuition

Start BFS from all initially rotten oranges at the same time.

Each BFS level represents one minute. During that minute, every rotten orange in the current level can rot its fresh neighbours.

---

## Algorithm

1. Scan the grid, count fresh oranges and add all rotten oranges to a queue.
2. While the queue has unprocessed oranges and fresh oranges remain:
   - Save the number of oranges in the current level.
   - Process each orange in that level and check its four neighbours.
   - Mark every fresh neighbour as rotten, decrease the fresh count and add it to the queue.
   - Increment the minutes after processing the level.
3. If no fresh oranges remain, return the minutes. Otherwise, return `-1`.

With a queue head pointer, the current level size is `queue.length - head`.

---

## Complexity

Time: O(m × n), where m is the number of rows and n is the number of columns. Each cell is added to the queue at most once.

Space: O(m × n) in the worst case for the queue.

---

## Takeaway

Use multi-source BFS when a process spreads simultaneously from multiple starting points.

Mark cells when adding them to the queue to avoid processing the same cell multiple times.