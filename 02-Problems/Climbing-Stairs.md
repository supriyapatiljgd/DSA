---
tags: [problem]
pattern: Dynamic-Programming
difficulty: Easy
company: Amazon, Adobe
status: not-started
date: 
---

# Climbing Stairs

## Problem
> You can climb 1 or 2 steps at a time. Given n steps, how many distinct ways can you climb to the top?

## Examples
```
Input: n=3
Output: 3 (1+1+1, 1+2, 2+1)
```

## Approach
This is the Fibonacci sequence in disguise: ways(n) = ways(n-1) + ways(n-2), since the last move was either a 1-step or a 2-step.

## Code
```python
def climbStairs(n):
    if n <= 2:
        return n
    a, b = 1, 2
    for _ in range(3, n + 1):
        a, b = b, a + b
    return b
```

## Complexity
- **Time:** O(n) — single loop from 3 to n
- **Space:** O(1) — only two variables tracked instead of a full DP array

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Dynamic-Programming]]

