---
tags: [problem]
pattern: Hashing
difficulty: Easy
company: Amazon
status: not-started
date: 
---

# Isomorphic Strings

## Problem
> Determine if two strings are isomorphic — characters in s can be replaced to get t, with a consistent one-to-one mapping.

## Examples
```
Input: s='egg', t='add'
Output: true
```

## Approach
Maintain two hashmaps for the mapping in both directions; a mismatch in either direction means it's not isomorphic.

## Code
```python
def isIsomorphic(s, t):
    map_s, map_t = {}, {}
    for a, b in zip(s, t):
        if a in map_s and map_s[a] != b:
            return False
        if b in map_t and map_t[b] != a:
            return False
        map_s[a] = b
        map_t[b] = a
    return True
```

## Complexity
- **Time:** O(n) — single pass through both strings
- **Space:** O(1) — maps bounded by the alphabet size, not input length

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Hashing]]

