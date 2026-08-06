---
tags: [problem]
pattern: Arrays
difficulty: Easy
company: Amazon, Facebook
status: not-started
date: 
---

# Best Time to Buy and Sell Stock

## Problem
> Given an array of prices, find the max profit from buying on one day and selling on a later day.

## Examples
```
Input: prices=[7,1,5,3,6,4]
Output: 5 (buy at 1, sell at 6)
```

## Approach
Track the minimum price seen so far while scanning left to right, and the max profit achievable at each step.

## Code
```python
def maxProfit(prices):
    min_price = float('inf')
    max_profit = 0
    for p in prices:
        min_price = min(min_price, p)
        max_profit = max(max_profit, p - min_price)
    return max_profit
```

## Complexity
- **Time:** O(n) — single pass through prices
- **Space:** O(1) — only two variables tracked, no extra structures

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Arrays]]

