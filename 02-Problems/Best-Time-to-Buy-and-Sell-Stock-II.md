---
tags: [problem]
pattern: Greedy
difficulty: Easy
company: Amazon
status: not-started
date: 
---

# Best Time to Buy and Sell Stock II

## Problem
> Given prices, maximize profit by buying/selling multiple times (must sell before buying again).

## Examples
```
Input: prices=[7,1,5,3,6,4]
Output: 7 (buy at 1 sell at 5, buy at 3 sell at 6)
```

## Approach
Greedily capture every price increase — add up all positive day-to-day differences, since that equals the max achievable profit from unlimited transactions.

## Code
```python
def maxProfit(prices):
    profit = 0
    for i in range(1, len(prices)):
        if prices[i] > prices[i-1]:
            profit += prices[i] - prices[i-1]
    return profit
```

## Complexity
- **Time:** O(n) — single pass through the prices
- **Space:** O(1) — only a running profit variable tracked

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Greedy]]

