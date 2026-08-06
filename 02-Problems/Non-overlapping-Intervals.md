---
tags: [problem]
pattern: Greedy
difficulty: Medium
company: Facebook
status: not-started
date: 
---

# Non overlapping Intervals

## Problem
> Given a collection of intervals, find the minimum number to remove so the rest don't overlap.

## Examples
```
Input: intervals=[[1,2],[2,3],[3,4],[1,3]]
Output: 1 (remove [1,3])
```

## Approach
Sort by end time, greedily keep an interval if it starts at or after the last kept interval's end (classic activity selection), counting removals otherwise.

## Code
```python
def eraseOverlapIntervals(intervals):
    intervals.sort(key=lambda x: x[1])
    removed = 0
    last_end = float('-inf')
    for start, end in intervals:
        if start >= last_end:
            last_end = end
        else:
            removed += 1
    return removed
```

## Complexity
- **Time:** O(n log n) — dominated by the initial sort by end time
- **Space:** O(1) — only a running counter and last-end variable tracked

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Greedy]]

