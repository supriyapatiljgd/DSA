# Dynamic Programming Flashcards

---

## **TIER 1: FUNDAMENTALS**

### Card 1: What is Dynamic Programming?
**Q: Define Dynamic Programming.**

A: A technique to solve problems by:
1. Breaking them into overlapping subproblems
2. Storing (memoizing) results to avoid recalculation
3. Building up solutions from base cases

**Key idea:** Solve each subproblem only once, reuse the result.

**Example:** Fibonacci — instead of recalculating fib(5) many times, store it.

---

### Card 2: When to Use DP?
**Q: What are the signs that a problem needs DP?**

A: 
- **Overlapping subproblems** — Same calculation happens multiple times
- **Optimal substructure** — Optimal solution built from optimal subproblems
- **Problem asks for:** Maximum, minimum, count, or "is it possible?"
- **Brute force is exponential** — O(2ⁿ) but DP can optimize

**Red flags:** Fibonacci, coin change, longest substring, paths in grid, etc.

---

### Card 3: Memoization vs Tabulation
**Q: What's the difference between memoization and tabulation?**

A:
| Aspect | Memoization | Tabulation |
|--------|-------------|-----------|
| **Approach** | Top-down (recursive) | Bottom-up (iterative) |
| **Data structure** | HashMap/Dictionary | Array/Table |
| **Order** | Compute needed subproblems | All subproblems in order |
| **Pros** | Only compute needed, intuitive | No recursion overhead |
| **Cons** | Recursion depth limit | Must compute all values |

**When to use:** Memoization = sparse problems; Tabulation = dense problems

---

### Card 4: The DP Formula
**Q: What's the general structure of a DP solution?**

A:
```
1. Define state: dp[i] = what does it represent?
2. Define recurrence: How does dp[i] depend on previous states?
3. Base case: What are the initial values?
4. Build solution: Fill the DP table/cache
5. Return answer: Final state that answers the problem
```

**Example (Fibonacci):**
- State: dp[i] = i-th Fibonacci number
- Recurrence: dp[i] = dp[i-1] + dp[i-2]
- Base: dp[0] = 0, dp[1] = 1
- Answer: dp[n]

---

### Card 5: How to Identify DP State?
**Q: How do you decide what the DP state should be?**

A: Ask yourself:
- **What changes?** (Positions, indices, counts, booleans?)
- **What needs to be tracked?** (Current position, remaining items, sum so far?)
- **What are the dimensions?** (1D, 2D, 3D?)

**Pattern:** dp[i] usually means "solution using first i elements"

**Examples:**
- dp[i] = max profit using first i items
- dp[i][j] = longest common subsequence of str1[0..i] and str2[0..j]
- dp[i][w] = max value with first i items and weight limit w

---

### Card 6: Recurrence Relation
**Q: What is a recurrence relation and why is it crucial?**

A: A **recurrence relation** is a formula showing how the current state depends on previous states.

**It's the heart of DP** — everything else follows from it.

**Examples:**
- Fibonacci: f(n) = f(n-1) + f(n-2)
- Coin change: dp[i] = min(dp[i-coin] + 1) for each coin
- LIS: dp[i] = max(dp[j] + 1) for all j < i where arr[j] < arr[i]

**Without a clear recurrence, you can't solve the problem.**

---

## **TIER 2: CLASSIC PATTERNS**

### Card 7: 0/1 Knapsack Pattern
**Q: Describe the 0/1 Knapsack problem and its DP approach.**

A: **Problem:** Given n items with weights and values, fill a knapsack of capacity W. Each item: take it or leave it (0/1).

**State:** dp[i][w] = max value using first i items with weight limit w

**Recurrence:** 
- Don't take item i: dp[i][w] = dp[i-1][w]
- Take item i: dp[i][w] = dp[i-1][w-weight[i]] + value[i]
- dp[i][w] = max(above two)

**Base:** dp[0][w] = 0 (no items = 0 value)

**Problems:** 0/1 Knapsack, subset sum, partition equal subset sum

---

### Card 8: Unbounded Knapsack Pattern
**Q: How does Unbounded Knapsack differ from 0/1 Knapsack?**

A: **Difference:** In unbounded, you can use the **same item multiple times**.

**State:** dp[w] = max value with weight limit w

**Recurrence:** 
dp[w] = max(dp[w - coin] + value) for each item

**Key difference from 0/1:**
- 0/1: dp[i][w] depends on dp[i-1][...] (previous item)
- Unbounded: dp[w] depends on dp[w - coin] (same item again!)

**Problems:** Coin change (min coins), coin change 2 (ways), unbounded knapsack

---

### Card 9: Longest Increasing Subsequence (LIS)
**Q: What is LIS and how do you solve it with DP?**

A: **Problem:** Find the longest subsequence (not contiguous) where elements are in increasing order.

**State:** dp[i] = length of LIS ending at index i

**Recurrence:**
dp[i] = max(dp[j] + 1) for all j < i where arr[j] < arr[i]
If no such j exists, dp[i] = 1

**Base:** dp[i] = 1 for all i (single element is LIS of length 1)

**Answer:** max(dp)

**Time:** O(n²) standard, O(n log n) with binary search optimization

---

### Card 10: Longest Common Subsequence (LCS)
**Q: Explain LCS and its DP approach.**

A: **Problem:** Find longest subsequence common to two strings.

**State:** dp[i][j] = length of LCS of str1[0..i-1] and str2[0..j-1]

**Recurrence:**
- If str1[i-1] == str2[j-1]: dp[i][j] = dp[i-1][j-1] + 1
- Else: dp[i][j] = max(dp[i-1][j], dp[i][j-1])

**Base:** dp[0][j] = 0, dp[i][0] = 0 (empty string case)

**Time:** O(m×n), **Space:** O(m×n)

**Related:** Edit distance, longest common substring

---

### Card 11: Edit Distance (Levenshtein)
**Q: What is Edit Distance and how is it solved?**

A: **Problem:** Minimum operations (insert, delete, replace) to convert str1 to str2.

**State:** dp[i][j] = min edits to convert str1[0..i-1] to str2[0..j-1]

**Recurrence:**
- If str1[i-1] == str2[j-1]: dp[i][j] = dp[i-1][j-1] (no edit needed)
- Else: dp[i][j] = 1 + min(
    - dp[i-1][j],      # delete from str1
    - dp[i][j-1],      # insert to str1
    - dp[i-1][j-1]     # replace
  )

**Base:** dp[0][j] = j, dp[i][0] = i (only insertions/deletions)

**Time:** O(m×n)

---

### Card 12: House Robber Pattern
**Q: What is the House Robber problem?**

A: **Problem:** Houses in a line. Robbing adjacent houses triggers alarm. Maximize money robbed.

**State:** dp[i] = max money robbing houses 0 to i

**Recurrence:**
- Rob house i: dp[i] = dp[i-2] + money[i]
- Don't rob: dp[i] = dp[i-1]
- dp[i] = max(above two)

**Base:** dp[0] = money[0], dp[1] = max(money[0], money[1])

**Variations:** 
- House Robber II (circular, first and last adjacent)
- House Robber III (tree structure)

**Pattern:** "Don't take adjacent items" problems

---

### Card 13: Coin Change Pattern
**Q: Explain the two Coin Change problems and their difference.**

A: **Problem 1: Minimum Coins**
- Goal: Fewest coins to make amount
- State: dp[i] = min coins to make amount i
- Recurrence: dp[i] = 1 + min(dp[i - coin]) for each coin
- Answer: dp[amount]

**Problem 2: Number of Ways**
- Goal: Count ways to make amount
- State: dp[i] = ways to make amount i
- Recurrence: dp[i] += dp[i - coin] for each coin
- Answer: dp[amount]

**Key difference:** Problem 1 minimizes, Problem 2 counts

**Time:** O(amount × coins) for both

---

### Card 14: Matrix Chain Multiplication
**Q: What is Matrix Chain Multiplication and why is it DP?**

A: **Problem:** Multiply matrices in optimal order (order matters for operations count).

**Key insight:** Different parenthesizations have different costs. Find minimum.

**State:** dp[i][j] = min multiplications to multiply matrices i to j

**Recurrence:**
dp[i][j] = min(dp[i][k] + dp[k+1][j] + cost[i][k][j]) for all k between i and j

**Insight:** Try every possible "split point" and take minimum.

**Pattern:** "Optimal way to partition" problems use this approach.

**Example problems:** Burst balloons, palindrome partitioning

---

### Card 15: Grid/Path Problems
**Q: How do you solve DP problems on grids (e.g., unique paths)?**

A: **Problem:** Find paths/min cost from top-left to bottom-right.

**State:** dp[i][j] = answer for grid up to position (i,j)

**Recurrence:**
- Unique paths: dp[i][j] = dp[i-1][j] + dp[i][j-1] (ways to reach)
- Min path sum: dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1])

**Base:** dp[0][0] = grid[0][0]

**Time:** O(rows × cols), **Space:** O(rows × cols) or O(cols) with rolling array

**Variations:** Obstacles, restricted movements, cherry pickup

---

## **TIER 3: PROBLEM RECOGNITION**

### Card 16: "Can we achieve X?" problems
**Q: How do you recognize and solve "is it possible?" DP problems?**

A: **Pattern:** "Can we achieve X?" or "Is it possible to..."

**Examples:**
- "Can we partition array into two equal sum subsets?"
- "Can we make amount X with coins?"
- "Can we form word from letters?"

**Approach:** Use boolean DP
- State: dp[i] = true/false if possible with first i items
- Recurrence: dp[i] = dp[i-1] OR (condition with item i)

**Example (Partition equal subset sum):**
- dp[i][s] = can we make sum s using first i numbers?
- dp[i][s] = dp[i-1][s] OR dp[i-1][s-num[i]]

---

### Card 17: "Count ways" problems
**Q: How do you approach "count the number of ways" DP problems?**

A: **Pattern:** "How many ways to...", "Count number of...", "Number of distinct..."

**Approach:** Use counting DP
- State: dp[i] = number of ways for position i
- Recurrence: dp[i] = sum of all valid transitions
- Answer: dp[final state]

**Examples:**
- Coin change (ways)
- Climbing stairs
- Decode ways
- Number of paths in grid

**Key:** Add up all valid ways (not take minimum or maximum)

---

### Card 18: "Max/Min" problems
**Q: How do you solve optimization DP problems?**

A: **Pattern:** "Maximum/Minimum...", "Best way to...", "Optimal..."

**Approach:** Use optimization DP
- State: dp[i] = best answer for position i
- Recurrence: dp[i] = max/min(all valid choices at i)
- Answer: dp[final state]

**Examples:**
- Maximum product subarray
- Maximum sum subarray
- Longest increasing subsequence
- Min cost to climb stairs

**Key:** Take max or min of all valid transitions

---

### Card 19: Identifying 2D vs 1D DP
**Q: When do you need 2D DP instead of 1D?**

A: **Use 1D when:**
- State depends on only one variable (index, amount, etc.)
- Example: dp[i] = max profit using first i items

**Use 2D when:**
- State depends on two variables
- Example: dp[i][j] = LCS of two strings
- Example: dp[i][w] = 0/1 Knapsack with weight

**Use 3D+ when:**
- Multiple independent variables
- Example: dp[i][j][k] = problem with 3 dimensions

**Rule of thumb:** Draw a table. If you need rows AND columns, it's 2D.

---

### Card 20: Top-Down vs Bottom-Up Choice
**Q: When should you use top-down (memoization) vs bottom-up (tabulation)?**

A: **Top-Down (Memoization):**
- Start from final answer, recursively call on subproblems
- Only compute needed subproblems (sparse)
- Pros: Intuitive, easier to code
- Cons: Recursion overhead, stack depth limit

**Bottom-Up (Tabulation):**
- Build table from base cases up
- Compute all subproblems (dense)
- Pros: No recursion overhead, iterative
- Cons: Must compute everything, less intuitive

**Choose:** Memoization if few subproblems needed; tabulation for dense problems or when you need iterative solution.

---

## **TIER 4: ADVANCED CONCEPTS**

### Card 21: Breaking Down New DP Problems
**Q: What's the process to solve a new DP problem?**

A:
1. **Verify it's a DP problem** — overlapping subproblems? Optimal substructure?
2. **Define state** — What variables uniquely identify a subproblem?
3. **Write recurrence** — How does current state depend on previous states?
4. **Identify base cases** — Smallest subproblems with known answers
5. **Choose approach** — Top-down (memoization) or bottom-up (tabulation)?
6. **Code solution** — Implement the recurrence
7. **Optimize space** — Can you reduce dimensions (rolling array)?
8. **Test edge cases** — Empty input, single element, large values

---

### Card 22: Space Optimization in DP
**Q: How do you optimize space complexity in DP?**

A: **Common techniques:**

1. **Rolling Array:** Keep only last row/column instead of entire table
   - 2D DP → 1D DP if current row depends only on previous row
   - Example: dp[i][j] depending only on dp[i-1][j]

2. **Two Arrays:** Keep only current and previous instead of all
   - Useful when you need two previous values

3. **1D Array:** Many 2D problems reducible to 1D
   - Example: Knapsack can be 1D if you iterate backwards

**Example:** 0/1 Knapsack
- Original: O(n×w) space
- Optimized: O(w) space (iterate backwards)

**Trade-off:** Space vs code complexity

---

### Card 23: DP with Constraints
**Q: How do you handle DP problems with additional constraints?**

A: **Strategy:** Add constraint as additional dimension to state.

**Examples:**
- "Max profit with at most 2 transactions" → Add transaction count to state
- "Max profit with cooldown" → Add state tracking if cooling down
- "Longest subsequence with constraint X" → Track constraint in state

**Pattern:** If problem adds "at most k X's" or "with condition Y", add dimension.

**Example (Best time to buy/sell with cooldown):**
- dp[i][0] = max profit on day i if not holding stock
- dp[i][1] = max profit on day i if holding stock
- Track constraint in state instead of handling separately

---

### Card 24: DP on Trees
**Q: How do you apply DP to tree problems?**

A: **Key insight:** Use recursion on subtrees, memoize results.

**Approach:**
1. Define state: dp[node] = answer for subtree rooted at node
2. Recurrence: Combine answers from children
3. Base case: Leaf nodes

**Examples:**
- Maximum path sum in binary tree
- House Robber III (tree version)
- Tree diameter

**Pattern:** DFS with memoization on tree nodes.

---

### Card 25: DP Time Complexity Analysis
**Q: How do you calculate time complexity for DP solutions?**

A: **Formula:** Time = (# of subproblems) × (work per subproblem)

**Examples:**

1D DP:
- States: O(n)
- Work per state: O(1) or O(k)
- Total: O(n) or O(n×k)

2D DP:
- States: O(m×n)
- Work per state: O(1) or O(k)
- Total: O(m×n) or O(m×n×k)

**Examples:**
- Fibonacci: O(n) states × O(1) = O(n)
- 0/1 Knapsack: O(n×w) states × O(1) = O(n×w)
- LCS: O(m×n) states × O(1) = O(m×n)
- Coin change: O(amount) states × O(coins) = O(amount × coins)

---

## **TIER 5: INTERVIEW TIPS & TRICKS**

### Card 26: Common DP Mistakes
**Q: What are the most common mistakes when solving DP problems?**

A:
1. **Wrong state definition** — State doesn't uniquely capture subproblem
2. **Incorrect recurrence** — Missing a case or wrong logic
3. **Wrong base case** — Initial values don't match problem
4. **Off-by-one errors** — Index mistakes in loops
5. **Forgetting to memoize** — Computing same subproblem multiple times
6. **Not handling edge cases** — Empty input, single element, etc.
7. **Inefficient implementation** — Not optimizing space when possible

**Prevention:** Trace through small examples, verify recurrence, test edge cases.

---

### Card 27: DP Interview Red Flags
**Q: What phrases should alert you that DP might be needed?**

A:
- "Maximum/minimum number of..."
- "How many ways to..."
- "Can we achieve...?"
- "Longest/shortest..."
- "Optimal way to..."
- "Best strategy..."
- "Count number of..."
- "Constraints on choices" (can't take adjacent, at most k, etc.)

**When you hear these, think: overlapping subproblems? Optimal substructure?**

---

### Card 28: Explaining DP in Interview
**Q: How do you explain your DP solution to an interviewer?**

A: Structure your explanation:

1. **Verify the problem** — "So I need to find the maximum X such that..."
2. **Identify pattern** — "This looks like a DP problem because there are overlapping subproblems"
3. **Define state** — "I'll use dp[i] to represent..."
4. **Explain recurrence** — "The recurrence is... because..."
5. **Walk through example** — "Let me trace through [1,2,3]..."
6. **State complexity** — "This is O(n) time and O(n) space"
7. **Mention optimization** — "We could optimize space to O(1) by..."

**Key:** Be clear about state definition and recurrence — those are make-or-break.

---

### Card 29: DP Problem Patterns Summary
**Q: List the main DP problem patterns you should know.**

A:
1. **Linear DP** — Climb stairs, house robber (1D)
2. **2D DP** — LCS, edit distance, knapsack
3. **Optimization** — Max/min value
4. **Counting** — Number of ways
5. **Feasibility** — Can we achieve X?
6. **Range DP** — MCM, burst balloons
7. **Interval DP** — Palindrome problems
8. **Tree DP** — Max path sum, tree DP
9. **Bitmask DP** — TSP, subset problems
10. **Digit DP** — Count numbers with property

**Master these patterns and recognize which applies to new problems.**

---

### Card 30: When DP is NOT the Answer
**Q: When should you NOT use DP?**

A:
- **No overlapping subproblems** — Each subproblem solved once
- **No optimal substructure** — Optimal solution ≠ optimal of subproblems
- **Greedy works** — Greedy algorithm gives optimal solution
- **Problem requires exploring all possibilities** — With no overlap

**Examples:**
- Greedy interval scheduling (greedy is better)
- Graph traversal (BFS/DFS is simpler)
- Brute force with no repetition (just enumerate)

**Key:** DP solves *overlapping* subproblems efficiently. Without overlap, it's overkill.

---

## **QUICK REFERENCE**

### Common DP Problem Patterns at a Glance

| Pattern | State | Recurrence | Example |
|---------|-------|-----------|---------|
| Linear | dp[i] | dp[i] = f(dp[i-1], arr[i]) | Climb stairs |
| Knapsack | dp[i][w] | dp[i][w] = max(take, not take) | 0/1 Knapsack |
| Counting | dp[i] | dp[i] = sum of ways | Coin change 2 |
| LCS | dp[i][j] | If match: dp[i-1][j-1]+1, else: max | LCS |
| Path | dp[i][j] | dp[i][j] = min/max(paths to i,j) | Min path sum |
| Range | dp[i][j] | Depends on split point | MCM |
| Tree | dp[node] | Combine children results | Tree DP |

---

## **HOW TO USE THESE FLASHCARDS**

**Daily Study Routine:**
- Review 3-5 cards daily
- Try to recall before reading answer
- Focus on cards you struggle with

**Interview Prep:**
- Memorize cards 1-10 (fundamentals)
- Deeply understand cards 11-15 (patterns)
- Master cards 26-30 (mistakes & interview tips)

**Problem Solving:**
- See a new problem?
- Check card 16-19 (recognition)
- Apply the pattern, trace through example

**Optimization:**
- After solving, check card 22 (space optimization)
- Can you reduce dimensions?

---

**Good luck with your DP prep!** 🚀
