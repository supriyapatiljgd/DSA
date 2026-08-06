---
tags: [problem]
pattern: Strings
difficulty: Medium
company: Amazon, Microsoft
status: not-started
date: 
---

# Longest Palindromic Substring

## Problem
> Find the longest palindromic substring within a given string.

## Examples
```
Input: s='babad'
Output: 'bab' (or 'aba')
```

## Approach
Expand around center: for each index (and each gap between indices, for even-length palindromes), expand outward while characters match.

## Code
```python
def longestPalindrome(s):
    def expand(l, r):
        while l >= 0 and r < len(s) and s[l] == s[r]:
            l -= 1
            r += 1
        return s[l+1:r]
    result = ''
    for i in range(len(s)):
        odd = expand(i, i)
        even = expand(i, i + 1)
        result = max(result, odd, even, key=len)
    return result
```

## Complexity
- **Time:** O(n²) — n possible centers, each expansion can take up to O(n)
- **Space:** O(1) — only pointers used, no extra structures beyond the result string

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Strings]]

