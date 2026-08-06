---
tags: [problem]
pattern: Strings
difficulty: Hard
company: Google, Facebook
status: not-started
date: 
---

# Regular Expression Matching

## Problem
> Implement regex matching supporting '.' (any character) and '*' (zero or more of preceding element).

## Examples
```
Input: s='aa', p='a*'
Output: true
```

## Approach
Dynamic programming: dp[i][j] = does s[:i] match p[:j]? Handle '*' by considering both 'zero occurrences' and 'one more occurrence' cases.

## Code
```python
def isMatch(s, p):
    dp = [[False] * (len(p)+1) for _ in range(len(s)+1)]
    dp[0][0] = True
    for j in range(1, len(p)+1):
        if p[j-1] == '*':
            dp[0][j] = dp[0][j-2]
    for i in range(1, len(s)+1):
        for j in range(1, len(p)+1):
            if p[j-1] in (s[i-1], '.'):
                dp[i][j] = dp[i-1][j-1]
            elif p[j-1] == '*':
                dp[i][j] = dp[i][j-2] or (dp[i-1][j] and p[j-2] in (s[i-1], '.'))
    return dp[len(s)][len(p)]
```

## Complexity
- **Time:** O(m·n) — fills an m×n DP table, each cell computed in O(1)
- **Space:** O(m·n) — the DP table itself is m×n (reducible to O(n) with rolling rows)

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Strings]]

