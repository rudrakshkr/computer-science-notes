# 51. N-Queens

**Difficulty:** Hard  
**Pattern:** Backtracking · Constraint-Based Search · Pruning

## Problem Summary
Place `n` queens on an `n × n` chessboard so that no two queens attack each other.

Return all distinct valid board arrangements.

Queens cannot share:
- The same column.
- The same diagonal.
- The same row.

## Core Idea
Use backtracking to place exactly one queen per row.

Since we place one queen per row, horizontal conflicts are automatically avoided.

Use three Sets to track occupied columns and diagonals:

- `cols`: Tracks occupied columns.
- `diag1`: Tracks `row - col` for the `\` diagonals.
- `diag2`: Tracks `row + col` for the `/` diagonals.

These formulas allow us to detect diagonal conflicts in O(1) average time.

## Diagonal Detection

**Diagonal `\`:**

Moving one step down and one step right increases both row and column by 1. Their difference remains constant.

```js
row - col
```

**Diagonal `/`:**

Moving one step down and one step left increases row by 1 and decreases column by 1. Their sum remains constant.

```js
row + col
```

## Approach

1. Create an `n × n` board filled with `"."`.
2. Start backtracking from row `0`.
3. Try every column in the current row.
4. Skip positions where the column or either diagonal is occupied.
5. Place the queen and register its column and diagonals in the Sets.
6. Recursively process the next row using `backtrack(row + 1)`.
7. Undo the placement by removing the queen and deleting its Set entries.
8. When `row === n`, all queens have been placed. Save a string representation of the board.

## Code

```js
solveNQueens(n) {
    const result = [];

    const board = Array.from(
        { length: n },
        () => Array(n).fill(".")
    );

    const cols = new Set();
    const diag1 = new Set();
    const diag2 = new Set();

    function backtrack(row) {
        if (row === n) {
            result.push(board.map(row => row.join("")));
            return;
        }

        for (let col = 0; col < n; col++) {
            if (
                cols.has(col) ||
                diag1.has(row - col) ||
                diag2.has(row + col)
            ) {
                continue;
            }

            // Choose: Place queen
            board[row][col] = "Q";

            cols.add(col);
            diag1.add(row - col);
            diag2.add(row + col);

            // Explore: Move to next row
            backtrack(row + 1);

            // Undo: Restore previous state
            cols.delete(col);
            diag1.delete(row - col);
            diag2.delete(row + col);

            board[row][col] = ".";
        }
    }

    backtrack(0);

    return result;
}
```

## Complexity

Let `n` be the board dimension and `S` be the number of valid solutions.

- **Time:** O(n!) search upper bound, plus O(S × n²) to construct and store the output boards.
- **Auxiliary Space:** O(n²) for the board, plus O(n) for recursion and Sets.
- **Output Space:** O(S × n²) for all valid board arrangements.

The search is bounded by O(n!) because each row can use at most one column, and occupied columns cannot be reused. Diagonal checks prune additional branches.

## Key Takeaway

N-Queens demonstrates constraint-based backtracking with pruning.

- Place one queen per row to eliminate horizontal conflicts.
- Use Sets for efficient column and diagonal checks.
- `row - col` identifies one diagonal direction.
- `row + col` identifies the other diagonal direction.
- Skip unsafe positions before exploring them.
- Always restore the board and Sets after a recursive call.
- Save a board when all `n` rows have been successfully filled.

**Backtracking sequence:**

1. Choose — Place a queen.
2. Explore — Recursively process the next row.
3. Undo — Remove the queen and restore the Sets.