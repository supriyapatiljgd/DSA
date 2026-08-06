---
tags: [problem]
pattern: Sliding-Window
difficulty: Hard
company: Google
status: not-started
date: 
---

# Longest Substring with At Most K Distinct Characters

## Problem
> Given a string, find the length of the longest substring containing at most k distinct characters.

## Examples
```
Input: s='eceba', k=2
Output: 3 ('ece')
```

## Approach
Sliding window with a frequency map; shrink from the left whenever the number of distinct characters exceeds k.

## Code
```python
from collections import defaultdict
def lengthOfLongestSubstringKDistinct(s, k):
    counts = defaultdict(int)
    left = result = 0
    for right in range(len(s)):
        counts[s[right]] += 1
        while len(counts) > k:
            counts[s[left]] -= 1
            if counts[s[left]] == 0:
                del counts[s[left]]
            left += 1
        result = max(result, right - left + 1)
    return result
```

## Complexity
- **Time:** O(n) — both pointers traverse the string at most once each
- **Space:** O(k) — the frequency map holds at most k+1 distinct characters before shrinking

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Sliding-Window]]

