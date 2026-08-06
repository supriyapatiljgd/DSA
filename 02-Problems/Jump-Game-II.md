---
tags: [problem]
pattern: Greedy
difficulty: Medium
company: Amazon
status: not-started
date: 
---

# Jump Game II

## Problem
> Given the same setup as Jump Game, find the minimum number of jumps to reach the last index.

## Examples
```
Input: nums=[2,3,1,1,4]
Output: 2
```

## Approach
Greedily track the farthest reachable index within the current jump's range; when you exhaust the current range, take a jump and extend to the new farthest reach.

## Code
```python
def jump(nums):
    jumps = current_end = farthest = 0
    for i in range(len(nums) - 1):
        farthest = max(farthest, i + nums[i])
        if i == current_end:
            jumps += 1
            current_end = farthest
    return jumps
```

## Complexity
- **Time:** O(n) — single pass through the array
- **Space:** O(1) — only a few running counters tracked

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Greedy]]

