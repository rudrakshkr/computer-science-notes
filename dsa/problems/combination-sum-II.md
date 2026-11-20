# 40. Combination Sum II

**Difficulty:** Medium  
**Pattern:** Backtracking

## Problem Summary
Given an array of candidates and a target, find all unique combinations that sum to the target.

Each candidate can be used only once. The input may contain duplicates, but the result must not contain duplicate combinations.

## Core Idea
Use backtracking to explore combinations while tracking the remaining target.

Sort the array to keep combinations in a consistent order and skip duplicate candidates at the same recursion level.

## Approach

1. Sort `candidates`.
2. Maintain `current` for the current combination and `result` for valid combinations.
3. If `remaining === 0`, save a copy of `current`.
4. If `remaining < 0`, stop exploring the branch.
5. Loop from `start` through the remaining candidates.
6. Skip duplicates at the same recursion level.
7. Use `i + 1` in the recursive call so each array position is used only once.
8. Backtrack using `current.pop()`.

### Duplicate Handling

```js
if (i > start && candidates[i] === candidates[i - 1]) {
    continue;
}
```

This skips duplicate values at the same recursion depth but allows the same value at a deeper level.

### Why `i + 1`?

Unlike Combination Sum (39), each candidate can be used only once.

## Code

```js
combinationSum2(candidates, target) {
    const result = [];
    let current = [];

    candidates.sort((a, b) => a - b);

    function backtrack(start, remaining) {
        if (remaining === 0) {
            result.push([...current]);
            return;
        }

        if (remaining < 0) return;

        for (let i = start; i < candidates.length; i++) {
            if (i > start && candidates[i] === candidates[i - 1]) {
                continue;
            }

            // Optional pruning because candidates are sorted
            if (candidates[i] > remaining) break;

            current.push(candidates[i]);

            backtrack(i + 1, remaining - candidates[i]);

            current.pop();
        }
    }

    backtrack(0, target);

    return result;
}
```

## Complexity

Let `n` be the number of candidates.

- **Sorting:** O(n log n)
- **Backtracking:** O(n · 2ⁿ) worst case, including copying valid combinations.
- **Overall Time:** O(n · 2ⁿ)
- **Auxiliary Space:** O(n) for recursion and the current combination, excluding output.

## Combination Sum I vs II

| Detail | Combination Sum (39) | Combination Sum II (40) |
|---|---|---|
| Candidate reuse | Allowed | Not allowed |
| Recursive call | `backtrack(i, ...)` | `backtrack(i + 1, ...)` |
| Sorting | Not required | Required for adjacent duplicate skipping |
| Duplicate handling | Not needed | Skip duplicates at same depth |

## Key Takeaway

- Sorting keeps combinations in a consistent order.
- `i > start` prevents duplicate choices at the same recursion level.
- `i + 1` prevents reusing an array position.
- `current.pop()` restores the previous state after exploring a choice.
- Since candidates are sorted, `break` can prune branches when a candidate exceeds the remaining target.