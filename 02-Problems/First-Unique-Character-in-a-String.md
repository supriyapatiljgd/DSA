---
tags: [problem]
pattern: Hashing
difficulty: Easy
company: Amazon
status: not-started
date: 
---

# First Unique Character in a String

## Problem
> Find the first non-repeating character in a string and return its index.

## Examples
```
Input: s='leetcode'
Output: 0 ('l')
```

## Approach
Count all character frequencies first, then scan again to find the first character with count 1.

## Code
```python
from collections import Counter
def firstUniqChar(s):
    counts = Counter(s)
    for i, c in enumerate(s):
        if counts[c] == 1:
            return i
    return -1
```

## Complexity
- **Time:** O(n) — two linear passes over the string
- **Space:** O(1) — the counter holds at most 26 letters (constant alphabet)

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Hashing]]

