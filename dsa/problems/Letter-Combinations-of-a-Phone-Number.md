# 17. Letter Combinations of a Phone Number

**Difficulty:** Medium  
**Pattern:** Backtracking

## Problem Summary
Given a string of digits from `2` to `9`, return all possible letter combinations represented by those digits on a phone keypad.

Each digit maps to a group of letters. Select exactly one letter from each digit.

## Core Idea
Use backtracking to explore every possible letter choice for each digit.

Process one digit at a time:
1. Get the letters mapped to the current digit.
2. Loop through those letters.
3. Add a letter to `current`.
4. Recursively process the next digit.
5. Undo the choice before trying the next letter.

## Approach

- Use a mapping object to store digit-to-letter relationships.
- `index` represents the current digit being processed.
- `current` stores the combination being built.
- When `index === digits.length`, all digits have been processed, so save `current` in `result`.
- Backtrack by removing the last selected character.

Since strings are immutable in JavaScript, use reassignment with `slice(0, -1)` to undo a choice.

## Code

```js
letterCombinations(digits) {
    if (digits.length === 0) return [];

    const phoneMap = {
        2: "abc",
        3: "def",
        4: "ghi",
        5: "jkl",
        6: "mno",
        7: "pqrs",
        8: "tuv",
        9: "wxyz"
    };

    const result = [];
    let current = "";

    function backtrack(index) {
        if (index === digits.length) {
            result.push(current);
            return;
        }

        const word = phoneMap[digits[index]];

        for (const char of word) {
            current += char;

            backtrack(index + 1);

            current = current.slice(0, -1);
        }
    }

    backtrack(0);
    return result;
}
```

## Complexity

Let `n` be the number of digits.

- **Time:** O(n · 4ⁿ), at most four choices per digit, with each completed string taking up to O(n) to create.
- **Auxiliary Space:** O(n) for recursion and the current combination, excluding output.
- **Output Space:** O(n · 4ⁿ) in the worst case.

## Key Takeaway

This is backtracking over multiple choices at each position.

- `index` determines which digit to process.
- The loop explores every letter mapped to that digit.
- `backtrack(index + 1)` moves to the next digit.
- The base case saves a complete combination.
- Undoing the last choice allows the next letter to be explored.

Unlike Combination Sum, there is no target or remaining value to track. We simply need to select one letter from each digit.