# Longest Valid Parentheses

A Python solution to find the length of the longest valid parentheses substring using a stack-based approach.

## Problem Statement

Given a string `s` containing only `(` and `)`, return the length of the longest contiguous substring of well-formed parentheses.

## Examples

| Input | Output | Longest Valid Substring |
|-------|--------|-------------------------|
| `(()` | 2 | `()` |
| `)()())` | 4 | `()()` |
| `""` | 0 | Empty string |
| `(())` | 4 | `(())` |
| `()(())` | 6 | `()(())` |

## Constraints

- `0 <= len(s) <= 30000`
- Each character in `s` is either `(` or `)`.

## Approach

The solution uses a stack to store the indices of parentheses instead of the characters themselves. This allows us to calculate the length of valid substrings efficiently.

1. Initialize the stack with `-1` as the starting boundary and set the maximum length to zero.
2. Traverse the string character by character.
3. If the current character is `(`, push its index onto the stack.
4. If the current character is `)`, pop the top index from the stack.
5. If the stack becomes empty, push the current index as the new boundary.
6. Otherwise, calculate the valid substring length using `i - stack[-1]` and update the maximum length if necessary.
7. Return the maximum length after traversing the entire string.

## Complexity Analysis

| Complexity | Value |
|------------|-------|
| Time Complexity | O(n) |
| Space Complexity | O(n) |

- **Time Complexity:** Each character is processed once.
- **Space Complexity:** In the worst case, the stack stores O(n) indices.

## How to Run

Python 3 is required. No external libraries are needed.

Run the following command:

```bash
python3 solution.py
```

### Sample Input

```text
)()())
```

### Expected Output

```text
4
```

## Edge Cases

The solution handles the following edge cases:

- Empty strings
- Strings containing only opening parentheses
- Strings containing only closing parentheses
- Fully balanced parentheses
- Nested parentheses
- Multiple valid substrings separated by unmatched parentheses
