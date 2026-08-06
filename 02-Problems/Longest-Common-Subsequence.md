---
tags: [problem]
pattern: Dynamic-Programming
difficulty: Medium
company: Amazon, Google
status: not-started
date: 
---

# Longest Common Subsequence

## Problem
> Given two strings, find the length of their longest common subsequence.

## Examples
```
Input: text1='abcde', text2='ace'
Output: 3 ('ace')
```

## Approach
dp[i][j] = LCS length of text1[:i] and text2[:j]. If characters match, extend the diagonal; otherwise take the best of skipping a character from either string.

## Code
```python
def longestCommonSubsequence(text1, text2):
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i-1] == text2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
    return dp[m][n]
```

## Complexity
- **Time:** O(m·n) — fills an m×n table, each cell computed in O(1)
- **Space:** O(m·n) — the full 2D DP table is stored (reducible to O(min(m,n)) with rolling rows)

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Dynamic-Programming]]

