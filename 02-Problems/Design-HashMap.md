---
tags: [problem]
pattern: Hashing
difficulty: Hard
company: Google
status: not-started
date: 
---

# Design HashMap

## Problem
> Design a HashMap without using any built-in hash table libraries, supporting put/get/remove.

## Examples
```
Input: put(1,1), put(2,2), get(1)
Output: 1
```

## Approach
Use an array of buckets (linked lists), and hash each key to a bucket index. Handle collisions by chaining within each bucket.

## Code
```python
class MyHashMap:
    def __init__(self):
        self.size = 1000
        self.buckets = [[] for _ in range(self.size)]
    def _hash(self, key):
        return key % self.size
    def put(self, key, value):
        bucket = self.buckets[self._hash(key)]
        for i, (k, v) in enumerate(bucket):
            if k == key:
                bucket[i] = (key, value)
                return
        bucket.append((key, value))
    def get(self, key):
        bucket = self.buckets[self._hash(key)]
        for k, v in bucket:
            if k == key:
                return v
        return -1
    def remove(self, key):
        bucket = self.buckets[self._hash(key)]
        self.buckets[self._hash(key)] = [(k, v) for k, v in bucket if k != key]
```

## Complexity
- **Time:** O(1) average — with a good hash distribution, each bucket stays small so operations are near constant time; worst case O(n) if all keys collide
- **Space:** O(n) — stores up to n key-value pairs across all buckets

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Hashing]]

