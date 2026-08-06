---
tags: [problem]
pattern: Greedy
difficulty: Hard
company: Google
status: not-started
date: 
---

# Candy

## Problem
> Given ratings for children in a line, distribute candies so each gets at least 1, and any child with a higher rating than a neighbor gets more candy. Minimize total candies.

## Examples
```
Input: ratings=[1,0,2]
Output: 5 (candies=[2,1,2])
```

## Approach
Two greedy passes: left-to-right, ensure each child has more candy than the left neighbor if their rating is higher; right-to-left, do the same for the right neighbor, taking the max of both passes.

## Code
```python
def candy(ratings):
    n = len(ratings)
    candies = [1] * n
    for i in range(1, n):
        if ratings[i] > ratings[i-1]:
            candies[i] = candies[i-1] + 1
    for i in range(n - 2, -1, -1):
        if ratings[i] > ratings[i+1]:
            candies[i] = max(candies[i], candies[i+1] + 1)
    return sum(candies)
```

## Complexity
- **Time:** O(n) — two linear passes through the ratings
- **Space:** O(n) — the candies array holds one entry per child

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Greedy]]

