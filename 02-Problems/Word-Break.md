---
tags: [problem]
pattern: Dynamic-Programming
difficulty: Medium
company: Amazon, Facebook
status: not-started
date: 
---

# Word Break

## Problem
> Given a string and a word dictionary, determine if the string can be segmented into a space-separated sequence of dictionary words.

## Examples
```
Input: s='leetcode', wordDict=['leet','code']
Output: true
```

## Approach
dp[i] = can s[:i] be segmented? For each i, check if there's some j < i where dp[j] is true and s[j:i] is a dictionary word.

## Code
```python
def wordBreak(s, wordDict):
    words = set(wordDict)
    dp = [False] * (len(s) + 1)
    dp[0] = True
    for i in range(1, len(s) + 1):
        for j in range(i):
            if dp[j] and s[j:i] in words:
                dp[i] = True
                break
    return dp[len(s)]
```

## Complexity
- **Time:** O(n²) — for each end position i, we check all possible split points j before it
- **Space:** O(n) — the dp array has one entry per position in the string

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Dynamic-Programming]]

