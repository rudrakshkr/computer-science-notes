# Course Schedule

Difficulty: Medium

---

## Pattern

Directed Graph (DFS + Cycle Detection)

---

## Intuition

Each prerequisite pair [course, pre] creates a directed edge from pre to course.

If the graph contains a cycle, the courses in that cycle depend on one another and cannot all be completed.

Use two Sets during DFS:

- currentPath: Courses currently being explored.
- completed: Courses already checked without finding a cycle.

Reaching a course in currentPath means a cycle exists. Reaching a completed course means we can skip it.

---

## Algorithm

1. Build an adjacency list with an edge from each prerequisite to its course.
2. Create currentPath and completed Sets.
3. Run DFS from each course to cover disconnected parts of the graph.
4. In DFS:
   - If the course is in currentPath, return true because a cycle exists.
   - If the course is in completed, return false.
   - Add the course to currentPath and explore its neighbours.
   - If a neighbour finds a cycle, return true.
   - Otherwise, remove the course from currentPath and add it to completed.
5. If any DFS finds a cycle, return false from canFinish.
6. If no cycle is found, return true.

---

## Complexity

Time: O(V + E), where V is the number of courses and E is the number of prerequisite pairs.

Space: O(V + E) for the adjacency list, Sets and recursion stack.

---

## Takeaway

In a directed graph, reaching an already visited node does not always mean there is a cycle.

A cycle exists when DFS reaches a node that is still in the current recursion path.