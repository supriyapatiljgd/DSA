---
tags: [algorithm, pattern]
---

# Dynamic Programming (DP)

## Definition
A technique for solving problems by breaking them into overlapping subproblems, solving each subproblem once, and storing (caching) the result to avoid recomputation. Applies when a problem has:
1. **Optimal substructure** — the optimal solution can be built from optimal solutions of subproblems
2. **Overlapping subproblems** — the same subproblems get solved repeatedly in a naive recursive approach

## When to recognize it
- Problem asks for **min/max/count of ways** to do something
- A brute-force recursive solution would recompute the same subproblem many times
- Keywords: "minimum cost," "maximum profit," "number of ways," "can you reach," "longest/shortest"

## Two approaches
**Top-down (memoization):** write the natural recursive solution, add a cache (dict or array) to store results.
```python
def fib(n, memo={}):
    if n in memo:
        return memo[n]
    if n <= 1:
        return n
    memo[n] = fib(n - 1, memo) + fib(n - 2, memo)
    return memo[n]
```

**Bottom-up (tabulation):** build up the answer iteratively from the smallest subproblem to the largest, usually using an array/table.
```python
def fib(n):
    if n <= 1:
        return n
    dp = [0] * (n + 1)
    dp[1] = 1
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]
    return dp[n]
```

## How to approach a DP problem in an interview
1. Define what `dp[i]` (or `dp[i][j]`) represents in words first
2. Write the recurrence relation — how does `dp[i]` relate to smaller subproblems?
3. Identify the base case(s)
4. Decide the order of computation (bottom-up) or add memoization (top-down)
5. Figure out the final answer's location (often `dp[n]` or the max/min across the table)

## Variations
- **1D DP:** climbing stairs, house robber, coin change
- **2D DP:** longest common subsequence, edit distance, unique paths
- **Knapsack-style:** 0/1 knapsack, subset sum, partition equal subset sum
- **DP on strings:** palindrome problems, string matching

## Example problems
- [[Climbing-Stairs]]
- [[Coin-Change]]
- [[Longest-Common-Subsequence]]

## Claude Explain
*If stuck, ask Claude: "Explain Dynamic Programming as a DSA pattern like I'm preparing for a FAANG interview — include how to identify it, the top-down vs bottom-up approaches, and 2 example problems." Paste the response here if you want a second explanation alongside your own notes.*
