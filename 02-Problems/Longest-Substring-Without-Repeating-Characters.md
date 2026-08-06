---
tags: [problem]
pattern: Strings
difficulty: Medium
company: Amazon, Bloomberg
status: not-started
date: 
---

# Longest Substring Without Repeating Characters

## Problem
> Find the length of the longest substring without repeating characters.

## Examples
```
Input: s='abcabcbb'
Output: 3 ('abc')
```

## Approach
Sliding window with a set: expand the right pointer, and when a duplicate is found, shrink from the left until it's removed.

## Code
```python
def lengthOfLongestSubstring(s):
    seen = set()
    left = max_len = 0
    for right in range(len(s)):
        while s[right] in seen:
            seen.remove(s[left])
            left += 1
        seen.add(s[right])
        max_len = max(max_len, right - left + 1)
    return max_len
```

## Complexity
- **Time:** O(n) — each character is added and removed from the window at most once
- **Space:** O(n) — the set can hold up to n unique characters

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Strings]]

