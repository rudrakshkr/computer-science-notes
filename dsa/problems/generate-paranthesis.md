# 22. Generate Parentheses
**Pattern:** Backtracking · Constraint-Based Generation

## Problem Summary
Given `n` pairs of parentheses, generate all combinations of well-formed parentheses.

## Core Idea
Build valid combinations one character at a time using backtracking.

Track two counters:
- `open`: Number of opening parentheses used.
- `close`: Number of closing parentheses used.

Instead of generating every possible string and checking validity afterward, enforce the constraints while building the string.

## Approach

1. If `open === n` and `close === n`, save the completed string.
2. Add `(` only when `open < n`.
3. Add `)` only when `close < open`.
4. Recursively explore each valid choice.
5. Undo the choice using `current.slice(0, -1)`.

### Why These Conditions?

**Opening parenthesis:**
```js
if (open < n)
```
We cannot use more than `n` opening parentheses.

**Closing parenthesis:**
```js
if (close < open)
```
We cannot close a parenthesis unless an unmatched opening parenthesis exists.

These conditions prune invalid branches before they are explored.

## Code

```js
generateParenthesis(n) {
    const result = [];
    let current = "";

    function backtrack(open, close) {
        if (open === n && close === n) {
            result.push(current);
            return;
        }

        // Add opening parenthesis
        if (open < n) {
            current += "(";

            backtrack(open + 1, close);

            current = current.slice(0, -1);
        }

        // Add closing parenthesis
        if (close < open) {
            current += ")";

            backtrack(open, close + 1);

            current = current.slice(0, -1);
        }
    }

    backtrack(0, 0);

    return result;
}
```

## Complexity

Let `Cₙ` represent the nth Catalan number, which is the number of valid parenthesis combinations.

- **Time:** O(n · Cₙ), including constructing the output strings.
- **Auxiliary Space:** O(n) for the recursion stack and current string, excluding output.
- **Output Space:** O(n · Cₙ), since there are Cₙ strings, each containing 2n characters.
- **Total Space:** O(n · Cₙ), including output.

Catalan number formula:

Cₙ = (1 / (n + 1)) × (2n choose n)

Its asymptotic growth is approximately 4ⁿ / (n√n).

**Important:** This is an example of pruning — eliminating invalid branches early instead of exploring them completely.