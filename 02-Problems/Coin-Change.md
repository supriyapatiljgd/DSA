---
tags: [problem]
pattern: Dynamic-Programming
difficulty: Medium
company: Amazon, Google
status: not-started
date: 
---

# Coin Change

## Problem
> Given coin denominations and a target amount, find the fewest number of coins needed to make that amount (or -1 if impossible).

## Examples
```
Input: coins=[1,2,5], amount=11
Output: 3 (5+5+1)
```

## Approach
dp[a] = minimum coins to make amount a. For each amount from 1 to target, try every coin and take the best (dp[a - coin] + 1).

## Code
```python
def coinChange(coins, amount):
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0
    for a in range(1, amount + 1):
        for coin in coins:
            if coin <= a:
                dp[a] = min(dp[a], dp[a - coin] + 1)
    return dp[amount] if dp[amount] != float('inf') else -1
```

## Complexity
- **Time:** O(amount·coins) — for each amount, we try every coin denomination
- **Space:** O(amount) — the dp array has one entry per amount from 0 to target

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Dynamic-Programming]]

