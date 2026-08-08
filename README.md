# DSA Interview Prep Tracker

**Start date:** `____________`  **Target date:** `____________`
**Total:** 145 problems / 90 days

---

## How to use this file

- Put `x` in the **✔** column when solved unaided.
- **C** = confidence, 1–5, filled in *the day after* you solve it, not the same day. Same-day confidence is inflated.
- Anything at **C ≤ 3** goes into the review pool. Review days pull from the lowest C first.
- **T** = trigger phrase. One line: what in the problem text should have told you the pattern. This column is the real deliverable — see the Trigger Log at the bottom.

## The rules

1. **25 min** → stuck? Read *only* the topic tag or one hint. **40 min** → read the editorial, close it, reimplement from an empty file the same day.
2. **Every 5th day is a review day.** No new pattern. Re-solve 3 problems from ~2 weeks back, cold.
3. **From week 3: 2 blind problems/week.** Random, no topic tag. This is the only thing that trains recognition instead of execution.
4. **Stdlib fluency by week 4.** Heap, deque, counter, bisect — or your language's equivalents. Fumbling a priority queue API live reads as unprepared.
5. **State complexity out loud before you code.** Every problem. Build the habit now, not in the mock.

---

# Phase 1 — Array & Search Foundations
**Days 1–17 · 37 problems**

## Hashing / counting — 2 days, 4 Q
Freq maps, seen-sets, group-by-key.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Two Sum | E | | |
| | Valid Anagram | E | | |
| | Group Anagrams | M | | |
| | Longest Consecutive Sequence | M | | |

## Prefix sum — 2 days, 4 Q
Running sum + hashmap, difference arrays.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Find Pivot Index | E | | |
| | Range Sum Query – Immutable | E | | |
| | Product of Array Except Self | M | | |
| | Subarray Sum Equals K | M | | |

## Two pointers — 3 days, 6 Q
Opposite ends, same direction, in-place dedup.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Valid Palindrome | E | | |
| | Move Zeroes | E | | |
| | Two Sum II – Input Array Is Sorted | M | | |
| | 3Sum | M | | |
| | Container With Most Water | M | | |
| | Trapping Rain Water | H | | |

## Fast & slow pointers — 1 day, 3 Q
Floyd's cycle detection. Note that this is **not** only a linked-list technique.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Happy Number | E | | |
| | Linked List Cycle II | M | | |
| | Find the Duplicate Number | M | | |

## Sliding window — 3 days, 7 Q
Fixed vs. variable. The whole skill is knowing *when to shrink*.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Best Time to Buy and Sell Stock | E | | |
| | Longest Substring Without Repeating Characters | M | | |
| | Longest Repeating Character Replacement | M | | |
| | Max Consecutive Ones III | M | | |
| | Permutation in String | M | | |
| | Minimum Window Substring | H | | |
| | Sliding Window Maximum | H | | |

## Binary search — 4 days, 8 Q
Sorted array → rotated → **on the answer**. The last one is the interview-relevant version.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Binary Search | E | | |
| | Find First and Last Position of Element in Sorted Array | M | | |
| | Find Minimum in Rotated Sorted Array | M | | |
| | Search in Rotated Sorted Array | M | | |
| | Koko Eating Bananas | M | | |
| | Capacity To Ship Packages Within D Days | M | | |
| | Split Array Largest Sum | H | | |
| | Median of Two Sorted Arrays | H | | |

> **🔁 REVIEW DAY**

## Sorting variants — 2 days, 5 Q
Quickselect, bucket sort, cyclic sort, Dutch national flag.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Missing Number *(cyclic)* | E | | |
| | Find All Numbers Disappeared in an Array *(cyclic)* | E | | |
| | Sort Colors *(Dutch flag)* | M | | |
| | Kth Largest Element in an Array *(quickselect)* | M | | |
| | Top K Frequent Elements *(bucket)* | M | | |

---

# Phase 2 — Data Structures
**Days 18–33 · 35 problems**

## Linked list — 2 days, 5 Q
Dummy head, reverse, in-place surgery.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Reverse Linked List | E | | |
| | Merge Two Sorted Lists | E | | |
| | Remove Nth Node From End of List | M | | |
| | Reorder List | M | | |
| | Copy List with Random Pointer | M | | |

## Stack — parsing & expressions — 2 days, 4 Q
Nesting and state. Distinct from monotonic stack.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Valid Parentheses | E | | |
| | Evaluate Reverse Polish Notation | M | | |
| | Decode String | M | | |
| | Basic Calculator II | M | | |

## Stack — monotonic — 3 days, 6 Q
"Next greater / smaller." Recognize it from *"nearest element that is larger…"*

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Next Greater Element I | E | | |
| | Daily Temperatures | M | | |
| | Car Fleet | M | | |
| | Remove K Digits | M | | |
| | Largest Rectangle in Histogram | H | | |
| | Maximal Rectangle | H | | |

> **🔁 REVIEW DAY**

## Heap / top-K — 3 days, 6 Q
Max-heap via negation, two-heap median. Know when quickselect beats the heap.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Last Stone Weight | E | | |
| | Kth Largest Element in a Stream | E | | |
| | K Closest Points to Origin | M | | |
| | Task Scheduler | M | | |
| | Merge k Sorted Lists | H | | |
| | Find Median from Data Stream | H | | |

## Intervals — 2 days, 5 Q
Sort by start, merge, sweep line.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Meeting Rooms | E | | |
| | Insert Interval | M | | |
| | Merge Intervals | M | | |
| | Non-overlapping Intervals | M | | |
| | Meeting Rooms II | M | | |

## Design — 3 days, 6 Q
Composing structures and keeping them consistent. **Highest interview hit-rate per problem in this list.**

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Min Stack | M | | |
| | Implement Queue using Stacks | E | | |
| | Time Based Key-Value Store | M | | |
| | Insert Delete GetRandom O(1) | M | | |
| | LRU Cache | M | | |
| | LFU Cache | H | | |

> **🔁 REVIEW DAY**

## Matrix mechanics — 1 day, 3 Q
Not deep, but easy to fumble on index arithmetic under pressure.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Spiral Matrix | M | | |
| | Rotate Image | M | | |
| | Set Matrix Zeroes | M | | |

---

# Phase 3 — Trees, Graphs, Recursion
**Days 34–54 · 42 problems**

## Tree DFS / BFS — 3 days, 6 Q

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Maximum Depth of Binary Tree | E | | |
| | Invert Binary Tree | E | | |
| | Binary Tree Level Order Traversal | M | | |
| | Binary Tree Right Side View | M | | |
| | Construct Binary Tree from Preorder and Inorder Traversal | M | | |
| | Serialize and Deserialize Binary Tree | H | | |

## BST-specific — 2 days, 3 Q
The one idea: **inorder traversal of a BST is sorted.**

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Lowest Common Ancestor of a BST | M | | |
| | Validate Binary Search Tree | M | | |
| | Kth Smallest Element in a BST | M | | |

## Tree DP — 2 days, 4 Q
Return one value up, track another in a global. Non-obvious idiom, shows up constantly.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Balanced Binary Tree | E | | |
| | Diameter of Binary Tree | E | | |
| | House Robber III | M | | |
| | Binary Tree Maximum Path Sum | H | | |

> **🔁 REVIEW DAY**

## Graph DFS / BFS — 3 days, 6 Q

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Number of Islands | M | | |
| | Max Area of Island | M | | |
| | Clone Graph | M | | |
| | Surrounded Regions | M | | |
| | Pacific Atlantic Water Flow | M | | |
| | Word Ladder | H | | |

## Multi-source BFS — 1 day, 2 Q
Seed the queue with **all** sources. Don't run n separate BFS passes.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Rotting Oranges | M | | |
| | 01 Matrix | M | | |

## Topological sort — 2 days, 4 Q
Kahn's algorithm + cycle detection.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Course Schedule | M | | |
| | Course Schedule II | M | | |
| | Minimum Height Trees | M | | |
| | Alien Dictionary | H | | |

## Union find — 2 days, 5 Q
Path compression + union by rank. Write it once, memorize the template.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Number of Provinces | M | | |
| | Number of Connected Components in an Undirected Graph | M | | |
| | Redundant Connection | M | | |
| | Graph Valid Tree | M | | |
| | Accounts Merge | M | | |

> **🔁 REVIEW DAY**

## Trie — 2 days, 4 Q

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Implement Trie (Prefix Tree) | M | | |
| | Replace Words | M | | |
| | Design Add and Search Words Data Structure | M | | |
| | Word Search II | H | | |

## Backtracking — 4 days, 8 Q
Choose → recurse → un-choose. Pruning is what separates passing from TLE.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Subsets | M | | |
| | Combination Sum | M | | |
| | Permutations | M | | |
| | Subsets II | M | | |
| | Combination Sum II | M | | |
| | Word Search | M | | |
| | Palindrome Partitioning | M | | |
| | N-Queens | H | | |

> **🔁 REVIEW DAY**

---

# Phase 4 — Hard
**Days 55–75 · 31 problems**

## DP 1D — 5 days, 10 Q
For each: write the recurrence in words *before* writing code. If you can't say it, you can't code it.

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Climbing Stairs | E | | |
| | Min Cost Climbing Stairs | E | | |
| | House Robber | M | | |
| | House Robber II | M | | |
| | Maximum Subarray *(Kadane)* | M | | |
| | Maximum Product Subarray | M | | |
| | Decode Ways | M | | |
| | Coin Change | M | | |
| | Word Break | M | | |
| | Longest Increasing Subsequence | M | | |

> **🔁 REVIEW DAY**

## DP 2D / grid / knapsack — 5 days, 10 Q

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Unique Paths | M | | |
| | Minimum Path Sum | M | | |
| | Longest Palindromic Substring | M | | |
| | Longest Common Subsequence | M | | |
| | Partition Equal Subset Sum *(0/1 knapsack)* | M | | |
| | Target Sum *(0/1 knapsack)* | M | | |
| | Coin Change II *(unbounded)* | M | | |
| | Best Time to Buy and Sell Stock with Cooldown | M | | |
| | Edit Distance | H | | |
| | Distinct Subsequences | H | | |

> **🔁 REVIEW DAY**

## Greedy — 2 days, 4 Q
Always ask: *what's the exchange argument that proves this is safe?*

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Jump Game | M | | |
| | Jump Game II | M | | |
| | Gas Station | M | | |
| | Partition Labels | M | | |

## Bit manipulation — 2 days, 4 Q

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Single Number | E | | |
| | Counting Bits | E | | |
| | Reverse Bits | E | | |
| | Sum of Two Integers | M | | |

## Math — 2 days, 3 Q

| ✔ | Problem | Diff | C | T |
|---|---------|------|---|---|
| | Greatest Common Divisor of Strings | E | | |
| | Pow(x, n) *(fast exponentiation)* | M | | |
| | Count Primes *(sieve)* | M | | |

---

# Phase 5 — Interview Prep
**Days 76–90 · no new patterns**

- [ ] 15 blind problems (random, no topic tag)
- [ ] Full re-solve of every row still at **C ≤ 3**
- [ ] 4–6 mock interviews
- [ ] Rewrite the union find + trie + backtracking templates from memory, no reference
- [ ] Time yourself explaining Big-O for 10 random solved problems in under 30s each

---

# Optional Add-On
**Only if targeting graph-heavy, HFT, or quant roles.** Otherwise spend this time on a second DP pass.

| ✔ | Problem | Topic | C |
|---|---------|-------|---|
| | Network Delay Time | Dijkstra | |
| | Cheapest Flights Within K Stops | Bellman-Ford | |
| | Path With Minimum Effort | Dijkstra + binary search | |
| | Swim in Rising Water | Dijkstra variant | |
| | Range Sum Query – Mutable | Segment tree / BIT | |
| | Partition to K Equal Sum Subsets | Bitmask DP | |

---

# Trigger Log

The single most important artifact here. In a real interview nobody hands you the topic tag — you get 30 seconds to map problem text → pattern. **That mapping is the skill.** One line per problem, written immediately after solving.

| Phrase in the problem | Pattern it means |
|---|---|
| "longest substring with at most k distinct" | variable sliding window + freq map |
| "minimum largest / maximum smallest value" | binary search on the answer |
| "next warmer / nearest greater to the right" | monotonic stack |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |

---

# Blind Problem Log
Random, no topic shown. 2/week from week 3.

| Date | Problem | Pattern spotted in? | Solved unaided? | What tipped you off (or didn't) |
|------|---------|--------------------|-----------------|-------------------------------|
| | | | | |
| | | | | |
| | | | | |
| | | | | |
| | | | | |
| | | | | |
| | | | | |
| | | | | |
| | | | | |
| | | | | |
| | | | | |
| | | | | |
| | | | | |
| | | | | |
| | | | | |

---

# Review Day Log

| Date | Problems re-solved | Cold-solve success | Sent back to pool |
|------|-------------------|--------------------|-------------------|
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |

---

# Mock Interview Log

| Date | Problem(s) | Stated complexity first? | Talked throughout? | Clean code first pass? | Fix before next mock |
|------|-----------|--------------------------|--------------------|-----------------------|----------------------|
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |

---

# Progress

| Phase | Done | Total |
|-------|------|-------|
| 1 — Array & Search | | 37 |
| 2 — Data Structures | | 35 |
| 3 — Trees & Graphs | | 42 |
| 4 — Hard | | 31 |
| **Total** | | **145** |
