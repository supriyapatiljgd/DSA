# Data Structures — Overview

A quick reference for the core data structures used across almost every FAANG interview problem. Know what each one is good at (and bad at) — that's usually the actual thing being tested.

## Array
- Contiguous memory, index-based access.
- **Good at:** O(1) read/write by index.
- **Bad at:** O(n) insert/delete in the middle (everything shifts).
- Used in: sorting problems, two pointers, sliding window, prefix sums.

## Linked List
- Nodes with a value + pointer(s) to next (and prev, for doubly linked).
- **Good at:** O(1) insert/delete at a known position (no shifting).
- **Bad at:** O(n) random access (must traverse from head).
- Used in: reverse a list, cycle detection, merge k sorted lists, LRU cache.

## Stack (LIFO)
- Push/pop from one end only.
- **Good at:** O(1) push/pop, tracking "most recent" state.
- Used in: valid parentheses, undo functionality, DFS (iterative), monotonic stack problems (next greater element).

## Queue (FIFO)
- Add at the back, remove from the front.
- **Good at:** O(1) enqueue/dequeue, processing in arrival order.
- Used in: BFS, task scheduling, sliding window maximum (with a deque).

## Hash Table (Map/Set)
- Key → value storage using a hash function.
- **Good at:** O(1) average lookup/insert/delete.
- **Bad at:** No inherent order; worst case O(n) if many collisions.
- Used in: two sum, grouping, frequency counting, deduplication.

## Binary Tree / BST
- Hierarchical nodes, each with up to 2 children. In a BST, left child < parent < right child.
- **Good at:** O(log n) search/insert/delete in a *balanced* BST.
- **Bad at:** Degrades to O(n) if unbalanced (becomes a linked list shape).
- Used in: hierarchical data, range queries, autocomplete (with tries).

## Heap (Priority Queue)
- A tree-based structure where the min (or max) element is always at the root.
- **Good at:** O(log n) insert, O(1) peek at min/max, O(log n) remove min/max.
- Used in: top-K problems, merge k sorted lists, scheduling, Dijkstra's algorithm.

## Graph
- Nodes (vertices) connected by edges — can be directed/undirected, weighted/unweighted.
- Represented as: adjacency list (most common, space-efficient) or adjacency matrix (fast edge lookup, more space).
- Used in: BFS/DFS, shortest path, cycle detection, topological sort.

## Trie (Prefix Tree)
- A tree where each path from root to a node represents a string prefix.
- **Good at:** O(m) search/insert where m = length of the word, regardless of how many words are stored.
- Used in: autocomplete, spell checkers, word search problems.

---

## Quick decision guide
| Need | Structure |
|---|---|
| Fast lookup by key | Hash Table |
| Fast lookup by position | Array |
| Frequent insert/delete at ends | Linked List, Deque |
| Track "most recent" | Stack |
| Process in arrival order | Queue |
| Always get min/max fast | Heap |
| Relationships between items | Graph |
| Prefix-based string search | Trie |
| Sorted data + fast search | BST / balanced tree |

See individual pattern notes in [[01-Algorithms]] for how these structures power specific problem-solving techniques.
