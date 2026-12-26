# Coding Interview Roadmap

## Overview

Complete map of coding interview patterns for senior and staff loops — level-tagged, with representative problems per pattern. The core idea: **pattern recognition over problem memorization**. There are thousands of problems but only ~15 patterns; learn to see the pattern and any variant becomes solvable.

At senior+, the coding round tests more than getting the answer:

- **Clean code** — naming, structure, error handling; code a teammate could review
- **Edge cases** — found and tested unprompted, not after a hint
- **Communication** — narrating the approach, tradeoffs, and complexity as you go
- **Judgment** — choosing the right structure and knowing why, not pattern-matching blindly

Many loops, big tech included, now add an AI-assisted round next to the classic one. Ask your recruiter, then read [AI-Native Coding Rounds](ai-native-rounds.md) — the evaluation signal is different.

Legend: 🟢 core · 🟡 stretch / differentiator · ⚪ skip at this level

---

## Pattern taxonomy

### 1. Arrays & two pointers

| Pattern | mid | senior | staff | Representative problems |
|---|---|---|---|---|
| Two pointers (opposite ends) | 🟢 | 🟢 | 🟢 | Two Sum II, Container With Most Water, 3Sum |
| Fast/slow pointers & in-place transforms | 🟢 | 🟢 | 🟢 | Move Zeroes, Sort Colors |

### 2. Sliding window

| Pattern | mid | senior | staff | Representative problems |
|---|---|---|---|---|
| Fixed-size window | 🟢 | 🟢 | 🟢 | Maximum Average Subarray, Sliding Window Maximum |
| Variable-size window | 🟢 | 🟢 | 🟢 | Longest Substring Without Repeating Characters, Minimum Window Substring |

### 3. Binary search & variants

| Pattern | mid | senior | staff | Representative problems |
|---|---|---|---|---|
| Classic + boundaries | 🟢 | 🟢 | 🟢 | Binary Search, Find First and Last Position |
| Rotated / modified arrays | 🟡 | 🟢 | 🟢 | Search in Rotated Sorted Array, Find Minimum in Rotated Sorted Array |
| Binary search on answer space | ⚪ | 🟡 | 🟢 | Koko Eating Bananas, Split Array Largest Sum |

### 4. Hash maps & sets

| Pattern | mid | senior | staff | Representative problems |
|---|---|---|---|---|
| Lookup / frequency counting | 🟢 | 🟢 | 🟢 | Two Sum, Group Anagrams, Longest Consecutive Sequence |
| Prefix sum + hash map | 🟡 | 🟢 | 🟢 | Subarray Sum Equals K, Contiguous Array |
| Design with hash structures | 🟡 | 🟢 | 🟢 | LRU Cache, Insert Delete GetRandom O(1) |

### 5. Stacks & monotonic stack

| Pattern | mid | senior | staff | Representative problems |
|---|---|---|---|---|
| Classic stack | 🟢 | 🟢 | 🟢 | Valid Parentheses, Min Stack |
| Monotonic stack | 🟡 | 🟢 | 🟢 | Daily Temperatures, Largest Rectangle in Histogram |

### 6. Linked lists

| Pattern | mid | senior | staff | Representative problems |
|---|---|---|---|---|
| Reversal, cycles, pointer surgery | 🟢 | 🟢 | 🟡 | Reverse Linked List, Linked List Cycle, Reorder List |
| Merge & split | 🟡 | 🟢 | 🟢 | Merge K Sorted Lists, Copy List with Random Pointer |

### 7. Trees & BST

| Pattern | mid | senior | staff | Representative problems |
|---|---|---|---|---|
| Traversals (DFS/BFS, recursion) | 🟢 | 🟢 | 🟢 | Binary Tree Level Order Traversal, Maximum Depth |
| BST properties | 🟢 | 🟢 | 🟢 | Validate BST, Kth Smallest Element in a BST |
| Path & subtree problems | 🟡 | 🟢 | 🟢 | Lowest Common Ancestor, Binary Tree Maximum Path Sum |

### 8. Graphs

| Pattern | mid | senior | staff | Representative problems |
|---|---|---|---|---|
| BFS/DFS on grids & graphs | 🟢 | 🟢 | 🟢 | Number of Islands, Clone Graph, Rotting Oranges |
| Topological sort | 🟡 | 🟢 | 🟢 | Course Schedule, Alien Dictionary |
| Union-find | 🟡 | 🟢 | 🟢 | Number of Connected Components, Accounts Merge |
| Shortest path (Dijkstra/BFS) | ⚪ | 🟡 | 🟢 | Network Delay Time, Cheapest Flights Within K Stops |

### 9. Heaps & top-K

| Pattern | mid | senior | staff | Representative problems |
|---|---|---|---|---|
| Top-K with a heap | 🟢 | 🟢 | 🟢 | Kth Largest Element in an Array, Top K Frequent Elements, Task Scheduler |
| Two heaps | ⚪ | 🟡 | 🟢 | Find Median from Data Stream, Sliding Window Median |

### 10. Intervals

| Pattern | mid | senior | staff | Representative problems |
|---|---|---|---|---|
| Merge & insert | 🟢 | 🟢 | 🟢 | Merge Intervals, Insert Interval |
| Scheduling / sweep line | 🟡 | 🟢 | 🟢 | Meeting Rooms II, Non-overlapping Intervals |

### 11. Dynamic programming

| Pattern | mid | senior | staff | Representative problems |
|---|---|---|---|---|
| 1-D DP | 🟡 | 🟢 | 🟢 | Climbing Stairs, House Robber, Coin Change |
| 2-D / grid DP | ⚪ | 🟡 | 🟢 | Unique Paths, Longest Common Subsequence |
| Subsequence / partition DP | ⚪ | 🟡 | 🟢 | Longest Increasing Subsequence, Word Break |

### 12. Tries

| Pattern | mid | senior | staff | Representative problems |
|---|---|---|---|---|
| Build + prefix search | ⚪ | 🟡 | 🟢 | Implement Trie, Word Search II, Design Add and Search Words |

### 13. Backtracking

| Pattern | mid | senior | staff | Representative problems |
|---|---|---|---|---|
| Combinations & permutations | 🟡 | 🟢 | 🟢 | Subsets, Permutations, Combination Sum |
| Constraint search | ⚪ | 🟡 | 🟢 | Word Search, N-Queens |

---

## What changes at each level

| Level | Signal in the coding round |
|---|---|
| **mid** | Solves mediums, sometimes with hints; states big-O when asked; code works but may need cleanup |
| **senior** | Solves mediums cleanly and fast; tests edge cases unprompted; discusses time/space tradeoffs and picks between valid approaches with reasons |
| **staff** | Everything at senior, plus design choices at the coding/design seam: API shape, extensibility, what happens at 10x input, when the "right" algorithm is the wrong engineering choice |

The bar is not "harder problems at higher levels" — it's the same problems held to a higher standard of code quality, communication, and judgment.

---

## How to practice

- **Timed.** 25 minutes per medium, hard stop. Interviews don't grant extensions; untimed practice builds false confidence.
- **Out loud.** Narrate your approach before writing code, and your reasoning while writing. This is the single biggest gap between practice and the real round.
- **No autocomplete for classic rounds.** Most big-company loops still include at least one round in a bare shared editor (CoderPad-style). Drill without Copilot/IntelliSense so syntax is automatic. (Reverse this for [AI-native rounds](ai-native-rounds.md).)
- **Pattern-first review.** After every problem, write one line: "this was pattern X because Y." Missing the pattern is the real failure to fix, not the missed edge case.
- **Redo, don't collect.** Re-solving 50 problems until they're clean beats a first pass through 300.

---

## 8-week pattern study order

Runs as weeks 3–10 of the [12-week plan](../interview-plan/12-week.md), alongside system design. Compressing to 4 weeks? Do weeks 1–4 only.

| Week | Patterns | 12-week plan |
|---|---|---|
| 1 | Arrays & two pointers · Hash maps & sets | Plan week 3 |
| 2 | Sliding window · Binary search & variants | Plan week 4 |
| 3 | Trees & BST · Graphs (BFS/DFS) | Plan week 5 |
| 4 | Heaps & top-K · Intervals · Linked lists | Plan week 6 |
| 5 | Stacks & monotonic stack · Backtracking | Plan week 7 |
| 6 | Dynamic programming (1-D, then grid) | Plan week 8 |
| 7 | Graphs (topological sort, union-find, shortest path) · Tries | Plan week 9 |
| 8 | Mixed timed sets at random — simulate interview conditions | Plan week 10 |

---

## Learn more

- **AI-assisted rounds:** [AI-Native Coding Rounds](ai-native-rounds.md) — this repo
- **Problem list by pattern:** [70-Problem LeetCode List →](https://calm.rocks/resources/prepare-interview/coding/leetcode-faang/?utm_source=github&utm_medium=repo&utm_campaign=coding) — calm.rocks
- **Running the round:** [The Senior Coding Interview at Big Tech →](https://calm.rocks/resources/prepare-interview/coding/faang-coding-interview/?utm_source=github&utm_medium=repo&utm_campaign=coding) — calm.rocks
- **Multi-level practical rounds (CodeSignal-style):** [Practical Coding Round →](https://calm.rocks/resources/prepare-interview/coding/practical-coding-interview/?utm_source=github&utm_medium=repo&utm_campaign=coding) — calm.rocks
- **Amazon's clean-code round:** [Logical & Maintainable →](https://calm.rocks/resources/prepare-interview/coding/amazon-logical-maintainable/?utm_source=github&utm_medium=repo&utm_campaign=coding) — calm.rocks
- **Where coding fits in the full loop:** [Senior Interview Roadmap](../roadmaps/senior-interview-roadmap.md) — this repo
- **Full prep plan:** [Senior Backend Prep Plan →](https://calm.rocks/resources/prepare-interview/prep-plans/prep-plan-senior-backend/?utm_source=github&utm_medium=repo&utm_campaign=coding) — calm.rocks
- **Accountability + mock interviews:** [Cohort program →](https://calm.rocks/advisory?utm_source=github&utm_medium=repo&utm_campaign=coding) — calm.rocks
