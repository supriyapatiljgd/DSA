---
tags: [problem]
pattern: Strings
difficulty: Easy
company: Amazon
status: not-started
date: 
---

# Valid Anagram

## Problem
> Given two strings, determine if one is an anagram of the other.

## Examples
```
Input: s='anagram', t='nagaram'
Output: true
```

## Approach
Count character frequencies in both strings and compare — anagrams have identical frequency counts.

## Code
```python
from collections import Counter
def isAnagram(s, t):
    return Counter(s) == Counter(t)
```

## Complexity
- **Time:** O(n) — counting characters is a single pass over each string
- **Space:** O(1) — the counter holds at most 26 letters (constant alphabet size)

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Strings]]

