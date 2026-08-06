---
tags: [problem]
pattern: Sliding-Window
difficulty: Medium
company: Amazon, Google
status: not-started
date: 
---

# Longest Repeating Character Replacement

## Problem
> Given a string and an integer k, find the longest substring achievable by replacing at most k characters with any other character, such that all characters become the same.

## Examples
```
Input: s='ABAB', k=2
Output: 4
```

## Approach
Sliding window with a frequency count; the window is valid as long as (window length - count of most frequent char) <= k. Shrink from the left when invalid.

## Code
```python
from collections import defaultdict
def characterReplacement(s, k):
    counts = defaultdict(int)
    left = max_count = result = 0
    for right in range(len(s)):
        counts[s[right]] += 1
        max_count = max(max_count, counts[s[right]])
        while (right - left + 1) - max_count > k:
            counts[s[left]] -= 1
            left += 1
        result = max(result, right - left + 1)
    return result
```

## Complexity
- **Time:** O(n) — right pointer moves n times, left pointer moves at most n times total
- **Space:** O(1) — frequency map bounded by the 26-letter alphabet

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Sliding-Window]]

