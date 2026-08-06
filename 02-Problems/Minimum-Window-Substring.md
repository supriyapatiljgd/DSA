---
tags: [problem]
pattern: Strings
difficulty: Hard
company: Facebook, Uber
status: not-started
date: 
---

# Minimum Window Substring

## Problem
> Given strings s and t, find the minimum window in s that contains all characters of t (with frequency).

## Examples
```
Input: s='ADOBECODEBANC', t='ABC'
Output: 'BANC'
```

## Approach
Sliding window with a frequency counter for t: expand right until the window is valid, then shrink left as much as possible while staying valid, tracking the smallest valid window.

## Code
```python
from collections import Counter
def minWindow(s, t):
    if not t:
        return ''
    need = Counter(t)
    missing = len(t)
    left = start = end = 0
    for right, char in enumerate(s, 1):
        if need[char] > 0:
            missing -= 1
        need[char] -= 1
        if missing == 0:
            while left < right and need[s[left]] < 0:
                need[s[left]] += 1
                left += 1
            if end == 0 or right - left < end - start:
                start, end = left, right
            need[s[left]] += 1
            missing += 1
            left += 1
    return s[start:end]
```

## Complexity
- **Time:** O(n) — each character is visited by right pointer once and left pointer at most once, so the window moves linearly
- **Space:** O(k) — the frequency counter holds at most k unique characters from t

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Strings]]

