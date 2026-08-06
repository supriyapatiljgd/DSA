---
tags: [problem]
pattern: Greedy
difficulty: Medium
company: Amazon
status: not-started
date: 
---

# Gas Station

## Problem
> Given gas and cost arrays for a circular route, find the starting station index from which you can complete the circuit, or -1 if impossible.

## Examples
```
Input: gas=[1,2,3,4,5], cost=[3,4,5,1,2]
Output: 3
```

## Approach
If the total gas is less than total cost, no solution exists. Otherwise, greedily track a running tank; whenever it goes negative, the start must be after the current position (since none of the stations tried so far could work).

## Code
```python
def canCompleteCircuit(gas, cost):
    total = tank = start = 0
    for i in range(len(gas)):
        diff = gas[i] - cost[i]
        total += diff
        tank += diff
        if tank < 0:
            start = i + 1
            tank = 0
    return start if total >= 0 else -1
```

## Complexity
- **Time:** O(n) — single pass through the stations
- **Space:** O(1) — only a few running counters tracked

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Greedy]]

