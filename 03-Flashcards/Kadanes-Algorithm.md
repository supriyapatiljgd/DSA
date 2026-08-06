---
tags: [flashcard]
topic: Dynamic Programming
---

# Q: What is Kadane's Algorithm?

## Answer
> An algorithm to find the maximum sum contiguous subarray in O(n) time. At each index, decide whether to extend the previous subarray or start a new one: `max_ending_here = max(num, max_ending_here + num)`. Track the overall max seen so far.

## Tags
#flashcard #dynamic-programming

## Claude Generate More
*Ask Claude: "Generate 5 more flashcard-style Q&A pairs about Dynamic Programming, same difficulty level." Paste new ones as separate flashcard notes.*
