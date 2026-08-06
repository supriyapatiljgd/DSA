---
tags: [problem]
pattern: Two-Pointers
difficulty: Easy
company: Facebook
status: not-started
date: 
---

# Valid Palindrome II

## Problem
> Given a string, determine if it can become a palindrome after deleting at most one character.

## Examples
```
Input: s='abca'
Output: true (remove 'c' or 'b')
```

## Approach
Two pointers from both ends; on the first mismatch, try skipping either the left or right character and check if the remainder is a palindrome.

## Code
```python
def validPalindrome(s):
    def is_pal(l, r):
        while l < r:
            if s[l] != s[r]:
                return False
            l += 1
            r -= 1
        return True
    left, right = 0, len(s) - 1
    while left < right:
        if s[left] != s[right]:
            return is_pal(left + 1, right) or is_pal(left, right - 1)
        left += 1
        right -= 1
    return True
```

## Complexity
- **Time:** O(n) — at most one mismatch triggers two additional linear checks, still O(n) overall
- **Space:** O(1) — only pointers used, no extra structures

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Two-Pointers]]

