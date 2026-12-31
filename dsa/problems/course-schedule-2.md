# Course Schedule II

Difficulty: Medium

---

## Pattern

Directed Graph (DFS + Cycle Detection + Topological Sort)

---

## Intuition

Each prerequisite pair [course, pre] creates a directed edge from pre to course.

Use DFS to detect cycles. If a cycle exists, return an empty array because no valid course order is possible.

After exploring all neighbours of a course, add it to the order array. Since the graph points from prerequisites to courses, reverse the array at the end to get a valid order.

---

## Algorithm

1. Build an adjacency list with edges from prerequisites to courses.
2. Create currentPath and completed Sets, plus an order array.
3. Run DFS from every course to cover disconnected parts of the graph.
4. In DFS:
   - If the course is in currentPath, return true because a cycle exists.
   - If the course is in completed, return false.
   - Add the course to currentPath and explore its neighbours.
   - If a neighbour finds a cycle, return true.
   - Otherwise, remove the course from currentPath, mark it completed and add it to order.
5. If any DFS finds a cycle, return an empty array.
6. Otherwise, reverse and return order.

---

## Complexity

Time: O(V + E), where V is the number of courses and E is the number of prerequisite pairs. Reversing the order takes O(V).

Space: O(V + E) for the adjacency list, Sets, recursion stack and output.

---

## Takeaway

Topological sorting produces an order where every prerequisite appears before the course that depends on it.

With edges from prerequisite to course, DFS adds courses in reverse order of when they must be taken, so reverse the result.