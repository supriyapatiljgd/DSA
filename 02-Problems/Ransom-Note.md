---
tags: [problem]
pattern: Hashing
difficulty: Easy
company: Amazon
status: not-started
date: 
---

# Ransom Note

## Problem
> Given two strings ransomNote and magazine, determine if ransomNote can be built using letters from magazine.

## Examples
```
Input: ransomNote='aa', magazine='aab'
Output: true
```

## Approach
Count letters available in magazine, then subtract letters needed for ransomNote — if any count goes negative, it's not possible.

## Code
```python
from collections import Counter
def canConstruct(ransomNote, magazine):
    return not (Counter(ransomNote) - Counter(magazine))
```

## Complexity
- **Time:** O(m+n) — counting both strings is linear in their combined length
- **Space:** O(1) — counters bounded by the 26-letter alphabet

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Hashing]]

