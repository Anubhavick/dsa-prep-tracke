# CLAUDE.md

Guidance for Claude Code when working in this repository.

---

## 1. What this repo is

A personal DSA interview-prep system in **C++**. Not a code repo — a **learning system** made of
markdown. Two kinds of file, and they play different roles:

| File | Role |
|---|---|
| `README.md` | **The tracker.** 145 problems / 90 days, 5 phases. Checkboxes, confidence scores, trigger log, review/mock logs. This is the *schedule and the state*. |
| `<topic>-patterns-cpp.md` | **The topic guide.** One per topic. Deep, self-contained, pattern-first reference for one area (e.g. `hashing-and-counting-patterns-cpp.md`). This is the *understanding*. |

The reference implementation of a topic guide is **`hashing-and-counting-patterns-cpp.md`**.
Read it before writing a new one. Everything in §3 below is derived from it — when in doubt,
match that file, not this description.

### The thesis behind the whole system

> In a real interview nobody hands you the topic tag. You get ~30 seconds to map
> **problem text → pattern**. That mapping *is* the skill.

So every artifact here optimises for **recognition**, not for solution recall. That's why every
topic guide leads with "Recognise it by" phrases, why the tracker has a `T` (trigger) column,
and why the Trigger Log at the bottom of `README.md` is called "the single most important
artifact here". Anything that doesn't serve recognition is secondary.

---

## 2. File naming and scope

- Naming: `kebab-case-topic-patterns-cpp.md`, all lowercase, at repo root. Flat — no directories.
- **One topic per file.** A topic is a *recognition cluster*, not a data structure. "Hashing &
  counting" is one topic even though it spans sets, maps and arrays, because the same three
  questions (§1 of that guide) pick between them.
- Files are long by design (1,000–1,500 lines). Don't split for length. Split only if two halves
  are recognised by disjoint trigger phrases.
- Guides are **read top-to-bottom once, then jumped into** at the flowchart and cheat sheet.
  Write for both modes: linear on first read, indexable forever after.

---

## 3. Anatomy of a topic guide

Fixed 15-section skeleton. Keep the numbering and the ordering — muscle memory across files
matters more than a bespoke structure per topic.

```
 1. The one idea behind all of it     ← the single trade/insight, in ~1 page
 2. The C++ toolbox                   ← containers, complexity table, mechanical choice rule, idioms
 3–10. Pattern A … Pattern H          ← the patterns themselves, one section each
11. Decision flowchart                ← ASCII tree: problem → pattern. Plus trigger-phrase table
12. C++ pitfalls & performance        ← the stuff that actually bites, + correctness checklist
13. Complexity cheat sheet            ← two tables: container ops, then per-pattern time/space
14. Problem list, ordered by pattern  ← LC number + name + one-line "what it teaches"
15. How to actually practice this     ← the loop, "signals you've learned it", one-week plan
```

Open with a Table of Contents as a `| § | Topic |` table, preceded by a blockquote saying how to
use the file.

### 3.1 The pattern sections (3–10)

Patterns are lettered **A, B, C…** and referred to by letter everywhere else in the file.
Each pattern section has this internal shape, in this order:

1. **`### Recognise it by`** — a blockquote of literal phrases lifted from problem statements
   ("count", "how many times", "most/least frequent", …). This block is the reason the file
   exists. Write it first, before the code.
2. **`### The shape`** — a small ASCII diagram of the data flow / mental model.
3. **`### Template`** — the minimal reusable C++ skeleton, generic where sensible.
4. **`### X.1`, `X.2`, …** — worked problems, each titled `X.n — Problem Name (LC ###)` with a
   dash-suffix naming the *sub-technique*, e.g.
   `E.3 — Contiguous Array (LC 525) — the "map the values first" trick`.
   Order them so later ones build on earlier ones.

Mark the highest-value pattern explicitly (the hashing guide flags E — Prefix Sum + Hash Map with
⭐ **highest value**). Every topic has one pattern that carries most of the interview weight; say
which.

### 3.2 Diagrams

ASCII/box-drawing only — no image files, no mermaid. They must survive plain-text viewing in a
terminal and on GitHub inside a fenced block. Three recurring kinds:

- **The mechanism sketch** — how the structure physically works (the bucket/collision diagram
  in §1 of the hashing guide).
- **The mechanical choice rule** — a yes/no tree that picks a container, with the answer and the
  *reason* on the branch (§2.2 there).
- **The decision flowchart (§11)** — always present, always the same job: problem text → pattern
  letter. Terminal nodes use double-line boxes `╔═╝` and list the LC numbers that land there.
  End it with the escape hatch: *"If none of the above fit → this probably isn't the primary
  pattern. Consider: …"*.

The §11 flowchart is a **memorisation target** — §15 ends by asking you to redraw it from blank
paper. Design it to be redrawable: shallow, ≤ 6 decision nodes, one question per node.

### 3.3 Voice and style

- Second person, imperative, blunt. *"Reach for it first."* *"Don't skip it."*
  *"LC 76 is the boss fight."*
- Assert trade-offs with a number or a reason attached — *"~10x slower here for no benefit"*,
  not *"can be slower"*.
- Blockquote callouts (`> **Bold lead-in.**`) for the three things that earn interruption:
  a **semantic decision** (`emplace` vs `operator[]`), a **follow-up you will be asked** in an
  interview, or a **generalisable trick** that transfers to other problems.
- Name the bug class, don't hedge: *"This is the #1 bug."*
- Complexity is stated for every template and every worked problem. Always both time and space.
- Say when **not** to use the topic — the hashing guide's problem list flags LC 167 as
  *"sorted ⇒ two pointers instead. Know when NOT to hash."* Every guide needs at least one.

### 3.4 C++ conventions in code blocks

- Modern C++ (17/20), fully qualified `std::` in templates, `#include`s shown once per section.
- Prefer `std::array<int, 26>` / `std::vector<int>` over hash containers whenever keys are small
  bounded integers, and *say so*. This is a recurring theme, not a one-off.
- Show the C++17 init-statement (`if (auto it = m.find(x); it != m.end())`), structured bindings,
  and the C++20 alternative (`contains`, `erase_if`) where they apply.
- `std::string_view` for read-only string params.
- Comments carry the insight, not the syntax: `// t has a char s doesn't have enough of`.
- §12 must cover: silent-insert / default-construct traps, iterator invalidation, custom hashing
  (never plain XOR — use `hash_combine` with `0x9e3779b97f4a7c15`), adversarial worst cases,
  a performance-habits list in rough order of impact, and a pre-submit correctness checklist.

---

## 4. How the guides and the tracker connect

They are not independent. When a topic guide is added or changed:

1. **Trigger phrases flow up.** Every row of a guide's §11 trigger-phrase table belongs in the
   **Trigger Log** in `README.md` (`| Phrase in the problem | Pattern it means |`). The tracker's
   log is the union of every guide's triggers plus whatever solving surfaces.
2. **Problem lists must reconcile.** A guide's §14 list is *pattern-ordered and complete*; the
   tracker's section is *schedule-ordered and pruned to fit 90 days*. The tracker's problems for
   a topic should be a subset of the guide's. If the guide teaches something the tracker never
   schedules, that's a gap — flag it, don't silently fix it.
3. **Section names match.** Tracker section headings (`## Hashing / counting — 2 days, 4 Q`) name
   the same topic as the guide file. Keep the wording aligned so they're greppable together.
4. **Never fill in the tracker's user columns.** `✔`, `C`, `T`, and every log table
   (Trigger, Blind, Review Day, Mock Interview, Progress) are the user's handwriting. Claude adds
   *rows and structure*, never *answers*. The one exception: seed trigger rows that came from a
   guide's §11 table, since those are authored content, not self-assessment.

---

## 5. Roadmap — topic guides still to write

**Nothing here is a request to write now.** This is the backlog, in the order the tracker
schedules them, kept so the flow is recoverable later. Each entry records the *one idea* the
guide should be built around and the rough pattern split, because that framing is the hard part
and is easy to lose.

Write these **one at a time, on demand**, immediately after the user finishes that topic's
problems in the tracker — never in a batch, and never ahead of the work.

### Phase 1 — Array & Search Foundations

| Topic | File | The one idea it's built around | Rough pattern split |
|---|---|---|---|
| Hashing / counting | `hashing-and-counting-patterns-cpp.md` ✅ **done** | Space → time: remember what you saw so you never search backwards | A freq map · B seen-set · C index map · D group-by-key · E prefix+hash · F window+freq · G bidirectional · H bucket |
| Prefix sum | `prefix-sum-patterns-cpp.md` | `P[j] − P[i]` turns any range question into two lookups | 1D prefix · difference array · prefix product (left/right) · 2D prefix rectangle · prefix XOR · prefix + hash (cross-ref hashing §7, don't duplicate) |
| Two pointers | `two-pointers-patterns-cpp.md` | Sortedness (or monotonic structure) lets one pointer's move permanently exclude possibilities | opposite ends · same direction (read/write) · in-place dedup · pair-sum on sorted · 3Sum = sort + fix one + two-pointer · partition |
| Fast & slow pointers | fold into two-pointers guide as its own pattern section | Cycle detection is about *state* sequences, not linked lists | Floyd detect · find entry (the 2·distance proof) · middle of list · LC 287 as an array-is-a-graph reframe |
| Sliding window | `sliding-window-patterns-cpp.md` | The whole skill is knowing **when to shrink** | fixed size · variable "longest valid" · variable "shortest valid" · at-most-k ⇒ exactly-k by subtraction · window + freq map (cross-ref hashing §8) · monotonic deque window (LC 239) |
| Binary search | `binary-search-patterns-cpp.md` | Binary search needs a **monotonic predicate**, not a sorted array | exact match · lower/upper bound · first-true (predicate form) · rotated array · **binary search on the answer** ⭐ · search a 2D matrix · fractional/real-valued |
| Sorting variants | `sorting-variants-patterns-cpp.md` | When you don't need full order, don't pay `n log n` | counting/bucket · cyclic sort (values are `1..n` ⇒ index = value − 1) · Dutch national flag · quickselect · custom comparators · stability |

### Phase 2 — Data Structures

| Topic | File | The one idea | Rough pattern split |
|---|---|---|---|
| Linked list | `linked-list-patterns-cpp.md` | Dummy head removes every head/empty special case | dummy head · reverse (iterative + recursive) · runner/gap · split-reverse-merge · deep copy with a map |
| Stack — parsing | `stack-parsing-patterns-cpp.md` | A stack *is* the recursion you didn't write | bracket matching · RPN eval · nested decode (push state, not chars) · two-stack calculator · precedence |
| Stack — monotonic | `monotonic-stack-patterns-cpp.md` | Pop the moment an element can never be the answer again | next greater/smaller · previous greater/smaller · histogram (span both ways) · the sentinel trick · contribution/counting technique |
| Heap / top-K | `heap-topk-patterns-cpp.md` | A heap gives you the extreme in O(1) and nothing else — that limit is the point | k-th via size-k heap · max-heap by negation · k-way merge · two-heap running median · heap vs quickselect vs bucket (when each wins) |
| Intervals | `intervals-patterns-cpp.md` | Sort by start; then only the previous interval's end matters | merge · insert · min-removals (sort by *end* — the greedy proof) · sweep line / event counting · interval intersection |
| Design | `design-patterns-cpp.md` | Composition: pick two structures whose weaknesses cancel | hash + doubly linked list (LRU) · hash + vector with swap-erase (O(1) random) · aux stack (min stack) · two stacks (queue) · hash + sorted vector + binary search (time-based KV) · LFU as freq buckets |
| Matrix mechanics | fold into an appendix of the two-pointers or sorting guide | Index arithmetic under pressure, nothing deeper | layer/boundary walk · transpose + reverse · first row/col as flag storage |

### Phase 3 — Trees, Graphs, Recursion

| Topic | File | The one idea | Rough pattern split |
|---|---|---|---|
| Tree traversal | `tree-traversal-patterns-cpp.md` | Pick the traversal by *when* you need the node's value relative to its children | pre/in/post recursive · iterative with explicit stack · level order (size-snapshot loop) · build from traversals (index map) · serialize/deserialize |
| BST | fold into the tree-traversal guide | **Inorder traversal of a BST is sorted** — that's the whole topic | validate with (lo, hi) bounds not parent compare · k-th via inorder counter · LCA by value comparison · insert/delete |
| Tree DP | `tree-dp-patterns-cpp.md` | **Return one value up, track another in a global** — the non-obvious idiom that shows up constantly | height-and-answer · rob/skip pair return · path sum through node vs down one side · post-order aggregation |
| Graph traversal | `graph-traversal-patterns-cpp.md` | Grid problems *are* graph problems; the adjacency list is implicit | grid DFS flood fill · BFS shortest path on unweighted · visited placement (on push, not pop) · clone with a map · reverse thinking (start from borders) · **multi-source BFS** (seed the queue with all sources) · bidirectional BFS |
| Topological sort | `topological-sort-patterns-cpp.md` | A topological order exists iff there's no cycle — the sort *is* the cycle check | Kahn's (indegree queue) · DFS post-order + 3-colour cycle detect · lexicographically smallest via priority queue · implicit graphs (LC 269 alien dictionary) |
| Union find | `union-find-patterns-cpp.md` | Connectivity questions answered incrementally, in near-O(1) | the template (path compression + union by rank/size) — **memorise it** · component counting · cycle detection in undirected · union-by-key with a string→id map (accounts merge) · when DSU beats DFS (incremental/online input) |
| Trie | `trie-patterns-cpp.md` | Shared prefixes stored once — cost moves from per-word to per-character | array-26 node vs map node · insert/search/startsWith · wildcard search (DFS over children) · trie + grid DFS (word search II) with pruning · bitwise trie for max-XOR |
| Backtracking | `backtracking-patterns-cpp.md` | **Choose → recurse → un-choose**; pruning is what separates passing from TLE | subsets (include/exclude vs index-loop) · permutations (used[] vs swap) · combinations with reuse · **duplicate handling: sort + skip `i > start && a[i]==a[i-1]`** · grid path with in-place marking · constraint sets (N-Queens diagonals) · complexity of the search tree |

### Phase 4 — Hard

| Topic | File | The one idea | Rough pattern split |
|---|---|---|---|
| DP 1D | `dp-1d-patterns-cpp.md` | **Write the recurrence in words before writing code. If you can't say it, you can't code it.** | state definition discipline · memo → tabulate → rolling variables · take/skip · Kadane (and why it's DP) · min-coins vs count-ways (loop order!) · LIS O(n²) then O(n log n) with `lower_bound` · decode/partition-string family |
| DP 2D | `dp-2d-patterns-cpp.md` | Two sequences ⇒ a grid; the recurrence is "match or skip one" | grid paths · edit distance family · LCS/LPS · 0/1 knapsack (iterate capacity **descending**) vs unbounded (**ascending**) — the one-line difference to burn in · state machine DP (buy/sell/cooldown) · interval DP |
| Greedy | `greedy-patterns-cpp.md` | Greedy needs an **exchange argument**; without one you're guessing | sort-then-scan · reachability/furthest-reach · local swap proof · when greedy fails and DP is required (the contrast is the lesson) |
| Bit manipulation | `bit-manipulation-patterns-cpp.md` | XOR is self-inverse and commutative — that alone solves a whole problem class | mask idioms (`n & (n−1)`, `n & −n`) · XOR pairing · bit-count DP · subset enumeration over a bitmask · adder without `+` · UB traps (shifting into the sign bit, `1 << 31`) |
| Math | `math-patterns-cpp.md` | Number theory in interviews is 4 tricks, not a field | gcd/lcm + the "repeated pattern" reframe · fast exponentiation (+ negative exponent, overflow) · sieve · modular arithmetic hygiene |

### Optional add-on (only if graph-heavy / HFT / quant)

`advanced-graph-patterns-cpp.md` — Dijkstra with `priority_queue` and the lazy-deletion idiom,
Bellman-Ford / k-stops layering, Dijkstra-variants (min-effort, swim-in-water), plus
`segment-tree-and-bit-patterns-cpp.md` for range-query-with-updates and bitmask DP.

### Cross-cutting note

Several patterns legitimately live in two topics (prefix+hash, window+freq, fast/slow pointers,
BST inorder). **Teach it fully in one guide, cross-reference from the other** — e.g.
"see hashing §7". Duplicated explanations drift apart and the drift is what breaks trust in
the notes.

---

## 6. Working rules for Claude in this repo

- **Don't write a topic guide unless asked for that specific topic.** The backlog in §5 is memory,
  not a queue to burn down.
- **Match the reference file's density.** If a draft is 400 lines where the hashing guide is 1,400,
  it's a summary, not a guide — the value is in the worked problems and the pitfalls, and those
  are exactly what's tempting to cut.
- **Every code block must be compilable C++** as written (given the stated includes). No
  pseudo-code in a `cpp` fence, no `...` standing in for a body.
- **Use real LeetCode numbers and verify the problem name matches the number.** A wrong LC number
  in these notes is worse than no number.
- **Preserve the user's markdown formatting** — the `| ✔ | Problem | Diff | C | T |` column widths,
  the `> **🔁 REVIEW DAY**` markers, the `---` phase separators. Don't reformat or "tidy" tables.
- The prose is the user's own voice and their study material. When editing existing files, make
  the smallest change that does the job; don't rewrite sentences that already work.

---

## 7. Git

Plain markdown repo, no build, no tests, no CI. Remote: `origin` →
`github.com/Anubhavick/dsa-prep-tracke.git`, branch `main`.

Commit messages: one line, present tense, naming the topic —
`add sliding window pattern guide`, `add trigger rows for prefix sum`. Commit and push only when
asked.
