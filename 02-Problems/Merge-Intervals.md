---
tags: [problem]
pattern: Greedy
difficulty: Medium
company: Facebook, Google, Amazon
status: not-started
date: 
---

# Merge Intervals

## Problem
> Given a collection of intervals, merge all overlapping intervals.

## Examples
```
Input: intervals=[[1,3],[2,6],[8,10],[15,18]]
Output: [[1,6],[8,10],[15,18]]
```

## Approach
Sort intervals by start time, then greedily merge each interval into the last one in the result if they overlap; otherwise start a new interval.

## Code
```python
def merge(intervals):
    intervals.sort(key=lambda x: x[0])
    result = [intervals[0]]
    for start, end in intervals[1:]:
        if start <= result[-1][1]:
            result[-1][1] = max(result[-1][1], end)
        else:
            result.append([start, end])
    return result
```

## Complexity
- **Time:** O(n log n) — dominated by the initial sort
- **Space:** O(n) — the result list can hold up to n intervals

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Greedy]]

