---
tags: [problem]
pattern: Strings
difficulty: Medium
company: Facebook
status: not-started
date: 
---

# String to Integer atoi

## Problem
> Implement atoi to convert a string to a 32-bit signed integer, handling whitespace, sign, and overflow.

## Examples
```
Input: s='   -42'
Output: -42
```

## Approach
Skip leading whitespace, read an optional sign, read digits while accumulating the number, then clamp to the 32-bit integer range.

## Code
```python
def myAtoi(s):
    s = s.strip()
    if not s:
        return 0
    i, sign, num = 0, 1, 0
    if s[0] in '+-':
        sign = -1 if s[0] == '-' else 1
        i += 1
    while i < len(s) and s[i].isdigit():
        num = num * 10 + int(s[i])
        i += 1
    num *= sign
    return max(-2**31, min(2**31 - 1, num))
```

## Complexity
- **Time:** O(n) — single pass through the string
- **Space:** O(1) — only a few counters, no extra structures

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Strings]]

