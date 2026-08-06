---
tags: [problem]
pattern: Dynamic-Programming
difficulty: Hard
company: Google, Amazon
status: not-started
date: 
---

# Edit Distance

## Problem
> Given two strings, find the minimum number of insert/delete/replace operations to convert one into the other.

## Examples
```
Input: word1='horse', word2='ros'
Output: 3
```

## Approach
dp[i][j] = edit distance between word1[:i] and word2[:j]. If characters match, no new operation needed; otherwise take 1 + the best of insert, delete, or replace.

## Code
```python
def minDistance(word1, word2):
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i-1] == word2[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])
    return dp[m][n]
```

## Complexity
- **Time:** O(m·n) — fills an m×n table, each cell computed in O(1) from three neighbors
- **Space:** O(m·n) — the full 2D DP table is stored (reducible to O(min(m,n)) with rolling rows)

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Dynamic-Programming]]

