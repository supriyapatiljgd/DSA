---
tags: [problem]
pattern: Strings
difficulty: Easy
company: Facebook
status: not-started
date: 
---

# Valid Palindrome

## Problem
> Given a string, determine if it's a palindrome after removing non-alphanumeric characters and ignoring case.

## Examples
```
Input: s='A man, a plan, a canal: Panama'
Output: true
```

## Approach
Use two pointers from both ends, skipping non-alphanumeric characters, comparing lowercase characters.

## Code
```python
def isPalindrome(s):
    left, right = 0, len(s) - 1
    while left < right:
        while left < right and not s[left].isalnum():
            left += 1
        while left < right and not s[right].isalnum():
            right -= 1
        if s[left].lower() != s[right].lower():
            return False
        left += 1
        right -= 1
    return True
```

## Complexity
- **Time:** O(n) — two pointers each move inward at most n/2 times
- **Space:** O(1) — no extra data structures, done in-place on the string indices

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Strings]]

