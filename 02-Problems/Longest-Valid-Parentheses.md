---
tags: [problem]
pattern: Dynamic-Programming
difficulty: Hard
company: Google, Amazon
status: not-started
date: 
---

# Longest Valid Parentheses

## Problem
> Given a string containing only '(' and ')', find the length of the longest valid (well-formed) parentheses substring.

## Examples
```
Input: s=')()())'
Output: 4 ('()()')
```

## Approach
dp[i] = length of the longest valid substring ending at index i. When s[i] is ')', check if it closes a matching '(' directly before it, or extends a valid run that ended just before a matching '('.

## Code
```python
def longestValidParentheses(s):
    dp = [0] * len(s)
    max_len = 0
    for i in range(1, len(s)):
        if s[i] == ')':
            if s[i-1] == '(':
                dp[i] = (dp[i-2] if i >= 2 else 0) + 2
            elif i - dp[i-1] - 1 >= 0 and s[i - dp[i-1] - 1] == '(':
                dp[i] = dp[i-1] + 2 + (dp[i - dp[i-1] - 2] if i - dp[i-1] - 2 >= 0 else 0)
            max_len = max(max_len, dp[i])
    return max_len
```

## Complexity
- **Time:** O(n) — single pass through the string, O(1) work per character
- **Space:** O(n) — the dp array has one entry per character in the string

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Dynamic-Programming]]

