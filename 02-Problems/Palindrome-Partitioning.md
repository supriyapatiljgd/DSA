---
tags: [problem]
pattern: Backtracking
difficulty: Medium
company: Amazon
status: not-started
date: 
---

# Palindrome Partitioning

## Problem
> Given a string, partition it such that every substring is a palindrome, and return all possible partitions.

## Examples
```
Input: s='aab'
Output: [['a','a','b'],['aa','b']]
```

## Approach
Backtrack over possible cut points; at each position, try every substring starting there, and only recurse further if that substring is itself a palindrome.

## Code
```python
def partition(s):
    result = []
    def is_pal(sub):
        return sub == sub[::-1]
    def backtrack(start, path):
        if start == len(s):
            result.append(path[:])
            return
        for end in range(start + 1, len(s) + 1):
            substr = s[start:end]
            if is_pal(substr):
                path.append(substr)
                backtrack(end, path)
                path.pop()
    backtrack(0, [])
    return result
```

## Complexity
- **Time:** O(n·2ⁿ) — in the worst case there are 2ⁿ possible partitions, with O(n) palindrome checks along the way
- **Space:** O(n) — recursion depth and current path are bounded by string length n

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Backtracking]]

