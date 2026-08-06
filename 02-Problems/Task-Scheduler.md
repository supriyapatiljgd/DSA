---
tags: [problem]
pattern: Greedy
difficulty: Medium
company: Facebook, Amazon
status: not-started
date: 
---

# Task Scheduler

## Problem
> Given tasks and a cooldown period n between same tasks, find the minimum time needed to complete all tasks (allowing idle slots).

## Examples
```
Input: tasks=['A','A','A','B','B','B'], n=2
Output: 8 (A B idle A B idle A B)
```

## Approach
The most frequent task determines the schedule's skeleton — greedily place the most frequent task with n-sized gaps, filling gaps with other tasks; the answer is bounded below by total task count.

## Code
```python
from collections import Counter
def leastInterval(tasks, n):
    counts = Counter(tasks)
    max_count = max(counts.values())
    max_count_tasks = sum(1 for c in counts.values() if c == max_count)
    return max(len(tasks), (max_count - 1) * (n + 1) + max_count_tasks)
```

## Complexity
- **Time:** O(t) — t is the number of tasks; counting frequencies is a single pass
- **Space:** O(1) — the counter is bounded by the number of distinct task types (constant if task types are limited, e.g. 26 letters)

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Greedy]]

