# 131. Palindrome Partitioning

**Difficulty:** Medium  
**Pattern:** Backtracking · String Partitioning

## Problem Summary
Given a string `s`, partition it so that every substring in the partition is a palindrome.

Return all possible valid partitions.

## Core Idea
Use backtracking to explore every possible next substring.

At each position:
1. Generate a substring using `start` and `end`.
2. Check whether it is a palindrome.
3. If valid, add it to `current`.
4. Recursively process the remaining string.
5. Backtrack using `current.pop()`.

## Approach

- `start` represents the beginning index of the next substring.
- `end` represents the ending index of the substring currently being considered.
- `current` stores the current partition.
- When `start === s.length`, the entire string has been partitioned, so save a copy of `current`.
- Only recurse when the extracted substring is a palindrome.

### Palindrome Check

Use two pointers:
- `left` starts at index `0`.
- `right` starts at the last index.
- Compare characters and move both pointers towards the center.
- If any characters differ, return `false`.

## Code

```js
class Solution {
    isPalindrome(str) {
        let left = 0;
        let right = str.length - 1;

        while (left < right) {
            if (str[left] !== str[right]) return false;

            left++;
            right--;
        }

        return true;
    }

    partition(s) {
        const result = [];
        const current = [];

        const backtrack = (start) => {
            if (start === s.length) {
                result.push([...current]);
                return;
            }

            for (let end = start; end < s.length; end++) {
                const part = s.slice(start, end + 1);

                if (this.isPalindrome(part)) {
                    current.push(part);

                    backtrack(end + 1);

                    current.pop();
                }
            }
        };

        backtrack(0);

        return result;
    }
}
```

## Complexity

Let `n` be the length of the string.

- **Time:** O(n · 2ⁿ), including construction of the output.
- **Auxiliary Space:** O(n) for the recursion stack and current partition, excluding output.

## Key Takeaway

- `start` determines where the next partition begins.
- `end` explores possible ending positions.
- `s.slice(start, end + 1)` generates candidate substrings.
- Only palindromes are added to `current`.
- `backtrack(end + 1)` processes the remaining string.
- `current.pop()` restores the previous state.
- Save a copy of `current` when the entire string has been processed.