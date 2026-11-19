# 39. Combination Sum

**Difficulty:** Medium  
**Pattern:** Backtracking

## Problem Summary
Given an array of distinct positive integers and a target, find all unique combinations that sum to the target.

Each candidate can be used unlimited times. Different orderings of the same combination count as one answer.

## Core Idea
Use backtracking to build combinations while tracking the remaining target.

Unlike Permutations, we don't need a `used` array because candidates can be reused.

We use a `start` index to avoid generating duplicate combinations in different orders.

## Approach

1. Maintain `current` for the combination being built and `result` for valid combinations.
2. If `remaining < 0`, stop exploring that branch.
3. If `remaining === 0`, save a copy of `current`.
4. Loop from `start` to the end of `nums`.
5. Add the candidate, recursively explore with `i` (not `i + 1`), then remove it using `pop()`.

**Why pass `i` instead of `i + 1`?**

Passing `i` allows the same candidate to be selected again.

**Why loop from `start`?**

It prevents going backwards and generating duplicate combinations in different orders.

## Code

\`\`\`js
combinationSum(nums, target) {
    const result = [];
    let current = [];

    function backtrack(start, remaining) {
        if (remaining < 0) return;

        if (remaining === 0) {
            result.push([...current]);
            return;
        }

        for (let i = start; i < nums.length; i++) {
            current.push(nums[i]);

            backtrack(i, remaining - nums[i]);

            current.pop();
        }
    }

    backtrack(0, target);

    return result;
}
\`\`\`

## Complexity

Let:
- `n` = number of candidates
- `T` = target
- `m` = smallest candidate

- **Time:** O(n^(T/m)) Exponential in the worst case; the number of valid combinations can also be exponential.
- **Auxiliary Space:** O(T / m) for the recursion stack and current combination, excluding output.

## Key Takeaway

Combination Sum uses three essential operations:

- `start` prevents duplicate orderings.
- `backtrack(i, ...)` allows candidate reuse.
- `current.pop()` restores the previous state after exploring a choice.