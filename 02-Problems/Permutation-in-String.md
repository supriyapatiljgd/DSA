---
tags: [problem]
pattern: Sliding-Window
difficulty: Medium
company: Microsoft
status: not-started
date: 
---

# Permutation in String

## Problem
> Given strings s1 and s2, determine if s2 contains a permutation of s1 as a substring.

## Examples
```
Input: s1='ab', s2='eidbaooo'
Output: true ('ba' is a permutation of 'ab')
```

## Approach
Use a fixed-size sliding window of length len(s1) over s2, comparing character frequency counts as the window slides.

## Code
```python
from collections import Counter
def checkInclusion(s1, s2):
    need = Counter(s1)
    window = Counter(s2[:len(s1)])
    if window == need:
        return True
    for i in range(len(s1), len(s2)):
        window[s2[i]] += 1
        left_char = s2[i - len(s1)]
        window[left_char] -= 1
        if window[left_char] == 0:
            del window[left_char]
        if window == need:
            return True
    return False
```

## Complexity
- **Time:** O(n) — single pass sliding the fixed-size window across s2
- **Space:** O(1) — counters bounded by the 26-letter alphabet

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Sliding-Window]]

