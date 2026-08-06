---
tags: [problem]
pattern: Greedy
difficulty: Medium
company: Amazon, Google
status: not-started
date: 
---

# Jump Game

## Problem
> Given an array where each element is the max jump length from that position, determine if you can reach the last index.

## Examples
```
Input: nums=[2,3,1,1,4]
Output: true
```

## Approach
Greedily track the farthest index reachable so far; if at any point the current index exceeds that farthest reach, it's impossible.

## Code
```python
def canJump(nums):
    farthest = 0
    for i, num in enumerate(nums):
        if i > farthest:
            return False
        farthest = max(farthest, i + num)
    return True
```

## Complexity
- **Time:** O(n) — single pass through the array
- **Space:** O(1) — only a running farthest-reach variable tracked

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Greedy]]

