# Hashing & Counting — The Complete C++ Pattern Guide

> A revision reference. Read top-to-bottom once. After that, jump to §11 (decision flowchart)
> and §13 (cheat sheet) whenever you're stuck on a problem.

---

## Table of Contents

| §  | Topic |
|----|-------|
| 1  | The one idea behind all of it |
| 2  | The C++ toolbox — containers, complexity, when to use what |
| 3  | **Pattern A — Frequency Map** (counting) |
| 4  | **Pattern B — Seen-Set** (membership) |
| 5  | **Pattern C — Index Map / Complement Lookup** |
| 6  | **Pattern D — Group-by-Key** (canonical form) |
| 7  | **Pattern E — Prefix Sum + Hash Map** |
| 8  | **Pattern F — Sliding Window + Frequency Map** |
| 9  | **Pattern G — Bidirectional Mapping** |
| 10 | **Pattern H — Bucket by Count** (counting sort) |
| 11 | Decision flowchart — which pattern? |
| 12 | C++ pitfalls & performance (the stuff that bites you) |
| 13 | Complexity cheat sheet |
| 14 | Problem list, ordered by pattern |
| 15 | How to actually practice this |

---

## 1. The one idea behind all of it

Every hashing problem is the same trade:

```
          SPACE  ───────────────►  TIME
   "I will remember what I saw"      "so I never have to look for it again"
```

The brute-force version of almost every one of these problems is a nested loop:

```cpp
for (int i = 0; i < n; ++i)
    for (int j = 0; j < n; ++j)      // <-- "search backwards through what I already saw"
        if (some_relation(a[i], a[j])) ...
```

That inner loop is **re-scanning data you already walked past**. A hash container replaces it
with an O(1) lookup:

```cpp
for (int i = 0; i < n; ++i) {
    if (memory.count(what_i_need))   // O(1) instead of O(n)
        ...;
    memory.insert(a[i]);             // remember for the future
}
```

**O(n²) → O(n).** That's the whole trick. Everything below is a variation on *what* you choose
to remember.

### The three questions that pick your pattern

```
┌────────────────────────────────────────────────────────────┐
│  "Have I seen this before?"        → SET       (Pattern B)  │
│  "How many times have I seen it?"  → MAP<K,int>(Pattern A)  │
│  "Where / with what did I see it?" → MAP<K,V>  (Patterns C–H)│
└────────────────────────────────────────────────────────────┘
```

If you can answer that question for a problem, you've picked your container.
The remaining skill — and it *is* the hard part — is **key design**: deciding what the key
should be. Patterns D and E are entirely about key design.

### How a hash table actually works (30-second version)

```
   key "cat"
      │
      ▼
 ┌──────────┐   h("cat") = 8291043     8291043 % 8 = 3
 │   hash   │ ─────────────────────►  bucket index
 └──────────┘
                   buckets
                ┌────┬────┬────┬────┬────┬────┬────┬────┐
                │ 0  │ 1  │ 2  │ 3  │ 4  │ 5  │ 6  │ 7  │
                └────┴────┴──┬─┴──┬─┴────┴────┴──┬─┴────┘
                             │    │              │
                             ▼    ▼              ▼
                          ["ox"] ["cat"]→["act"] ["dog"]
                                    ▲       ▲
                                    └───────┴── collision: same bucket,
                                                walked as a linked list
```

- **Average** case: buckets hold O(1) items → O(1) insert/find/erase.
- **Worst** case: everything collides into one bucket → O(n) per op, O(n²) total.
  This is real (see §12.4), not just theory.
- Because the bucket index is `hash % bucket_count`, **iteration order is meaningless**.
  Never rely on it.

---

## 2. The C++ toolbox

### 2.1 The containers

| Container | Backing | find / insert / erase | Ordered? | Header |
|---|---|---|---|---|
| `std::unordered_map<K,V>` | hash table | **O(1)** avg, O(n) worst | ✗ | `<unordered_map>` |
| `std::unordered_set<K>` | hash table | **O(1)** avg, O(n) worst | ✗ | `<unordered_set>` |
| `std::unordered_multimap/set` | hash table | O(1) avg per element | ✗ | same |
| `std::map<K,V>` | red-black tree | **O(log n)** guaranteed | ✓ sorted by key | `<map>` |
| `std::set<K>` | red-black tree | O(log n) guaranteed | ✓ | `<set>` |
| `std::multiset<K>` | red-black tree | O(log n) | ✓, duplicates kept | `<set>` |
| `std::array<int,N>` / `vector<int>` | raw memory | **O(1)** true | ✓ by index | `<array>` |

### 2.2 Choosing — a rule you can apply mechanically

```
Are the keys small non-negative integers with a known bound?
   (chars 'a'–'z', ASCII, values ≤ 10^6, grid cells)
        │
        ├── YES ──► use std::array<int,N> or std::vector<int>.
        │           Fastest possible. No hashing, no allocation, cache-friendly.
        │           THIS IS UNDER-USED. Reach for it first.
        │
        └── NO ───► Do you need keys in sorted order, or need
                    lower_bound / "next greater key" / ordered iteration?
                        │
                        ├── YES ──► std::map / std::set  (O(log n), ordered)
                        │
                        └── NO ───► std::unordered_map / unordered_set  (O(1) avg)
```

A concrete example of the first branch — this is *better* than a hash map for lowercase strings:

```cpp
std::array<int, 26> cnt{};              // {} zero-initialises. Don't forget it.
for (char c : s) ++cnt[c - 'a'];
```

vs. the reflexive `unordered_map<char,int>` which is ~10x slower here for no benefit.

### 2.3 Idioms you should have in muscle memory

```cpp
#include <unordered_map>
#include <unordered_set>

std::unordered_map<int, int> freq;

// --- increment a counter -------------------------------------------------
++freq[x];                       // operator[] default-constructs int to 0 first. Safe.

// --- read WITHOUT inserting ---------------------------------------------
// operator[] INSERTS a default value if the key is missing. This is the #1 bug.
if (auto it = freq.find(x); it != freq.end()) use(it->second);   // C++17 init-statement
int v = freq.count(x) ? freq.at(x) : 0;                          // at() throws if missing

// --- C++20 ---------------------------------------------------------------
if (freq.contains(x)) { /* ... */ }

// --- insert only if absent (keep FIRST occurrence) ------------------------
freq.emplace(x, i);              // no-op if x already present
freq.try_emplace(x, i);          // same, but never constructs the value if present
freq[x] = i;                     // OVERWRITES — keeps LAST occurrence

// --- iterate (structured bindings, C++17) --------------------------------
for (const auto& [key, count] : freq) { /* ... */ }

// --- pre-size to avoid rehashing (do this; it's free speed) --------------
freq.reserve(n);
freq.max_load_factor(0.25f);     // fewer collisions, more memory. Optional.

// --- build a set from a range -------------------------------------------
std::unordered_set<int> seen(nums.begin(), nums.end());
```

> **`emplace` vs `operator[]` is a real semantic decision, not style.**
> Two Sum wants the *first* index → `emplace`. "Last seen position" sliding windows want the
> *latest* → `operator[]`. Getting this backwards produces wrong answers on ~30% of problems.

---

## 3. Pattern A — Frequency Map

### Recognise it by

> "count", "how many times", "most/least frequent", "anagram", "permutation",
> "appears more than k times", "duplicate", "same elements in any order"

### The shape

```
  input:  [ a, b, a, c, b, a ]
             │
             │  one pass, tally
             ▼
        ┌─────────┐
        │ a → 3   │
        │ b → 2   │   ← now ANY count question is O(1)
        │ c → 1   │
        └─────────┘
```

### Template

```cpp
template <typename T>
std::unordered_map<T, int> frequency(const std::vector<T>& items) {
    std::unordered_map<T, int> freq;
    freq.reserve(items.size());
    for (const T& x : items) ++freq[x];
    return freq;
}
```

### A.1 — Valid Anagram (LC 242)

The key sub-technique: **build from one, decrement with the other, check for negatives.**
Decrementing lets you bail early and avoids a second map + comparison.

```cpp
bool isAnagram(std::string_view s, std::string_view t) {
    if (s.size() != t.size()) return false;          // cheap reject first

    std::array<int, 26> cnt{};
    for (char c : s) ++cnt[c - 'a'];
    for (char c : t) {
        if (--cnt[c - 'a'] < 0) return false;        // t has a char s doesn't have enough of
    }
    return true;                                     // sizes equal + no negatives ⇒ all zero
}
```

`O(n)` time, `O(1)` space. Sorting-based solutions are `O(n log n)` — mention that trade-off
in an interview, then write this one.

> **Follow-up you will be asked:** *"What if the input is Unicode?"*
> Answer: swap `std::array<int,26>` for `std::unordered_map<char32_t,int>` — the algorithm is
> unchanged, only the counting structure. Showing you know the array is an *optimisation over*
> the map, not a different algorithm, is the point.

### A.2 — Ransom Note (LC 383) — "can A be built from B?"

Same decrement trick, asymmetric:

```cpp
bool canConstruct(std::string_view note, std::string_view magazine) {
    if (note.size() > magazine.size()) return false;
    std::array<int, 26> have{};
    for (char c : magazine) ++have[c - 'a'];
    for (char c : note)
        if (--have[c - 'a'] < 0) return false;
    return true;
}
```

### A.3 — Top K Frequent Elements (LC 347)

Three ways to get the top-k out of a frequency map. Know all three; know why you'd pick each.

| Method | Time | When |
|---|---|---|
| Sort all pairs by count | `O(m log m)` | simplest, fine when m small |
| Min-heap of size k | `O(m log k)` | k ≪ m, or streaming input |
| **Bucket by count** | **`O(n)`** | counts are bounded by n — always true here |

Bucket version (this is Pattern H, previewed):

```cpp
std::vector<int> topKFrequent(const std::vector<int>& nums, int k) {
    std::unordered_map<int, int> freq;
    freq.reserve(nums.size());
    for (int x : nums) ++freq[x];

    // A count can never exceed nums.size(), so index buckets directly BY count.
    std::vector<std::vector<int>> buckets(nums.size() + 1);
    for (const auto& [val, c] : freq) buckets[c].push_back(val);

    std::vector<int> out;
    out.reserve(k);
    for (int c = static_cast<int>(buckets.size()) - 1; c >= 1; --c) {
        for (int v : buckets[c]) {
            out.push_back(v);
            if (static_cast<int>(out.size()) == k) return out;
        }
    }
    return out;
}
```

Heap version, for contrast:

```cpp
std::vector<int> topKFrequentHeap(const std::vector<int>& nums, int k) {
    std::unordered_map<int, int> freq;
    for (int x : nums) ++freq[x];

    using Entry = std::pair<int, int>;               // (count, value)
    std::priority_queue<Entry, std::vector<Entry>, std::greater<>> heap;  // min-heap

    for (const auto& [val, c] : freq) {
        heap.emplace(c, val);
        if (static_cast<int>(heap.size()) > k) heap.pop();   // evict smallest count
    }

    std::vector<int> out;
    out.reserve(k);
    while (!heap.empty()) { out.push_back(heap.top().second); heap.pop(); }
    return out;
}
```

### A.4 — Majority Element (LC 169) and the trap

The frequency-map answer is correct and O(n) time / O(n) space:

```cpp
int majorityElement(const std::vector<int>& nums) {
    std::unordered_map<int, int> freq;
    const int need = static_cast<int>(nums.size()) / 2;
    for (int x : nums)
        if (++freq[x] > need) return x;
    return -1;
}
```

But the *expected* answer is **Boyer–Moore voting** — O(1) space. Frequency map is the
"see the problem" solution; Boyer–Moore is the "solved the problem" solution.

```cpp
int majorityElementBoyerMoore(const std::vector<int>& nums) {
    int candidate = 0, count = 0;
    for (int x : nums) {
        if (count == 0) candidate = x;
        count += (x == candidate) ? 1 : -1;
    }
    return candidate;                 // valid only if a majority is guaranteed to exist
}
```

> **Lesson that generalises:** a frequency map is often the *first* correct answer, not the
> *best* one. Always ask "can I do this in O(1) space?" before you settle.

---

## 4. Pattern B — Seen-Set

### Recognise it by

> "contains duplicate", "is there any...", "does X exist", "distinct", "cycle",
> "already visited", "consecutive"

You need **membership only** — no counts, no positions. Use `unordered_set`. Using a map with
dummy values here is a small smell.

### The shape

```
   for each x:
       ┌─────────────────────────────┐
       │ is (something about x) in S?│──yes──► answer / act
       └──────────────┬──────────────┘
                      no
                      ▼
              S.insert(x)     ← remember it
```

### B.1 — Contains Duplicate (LC 217)

```cpp
bool containsDuplicate(const std::vector<int>& nums) {
    std::unordered_set<int> seen;
    seen.reserve(nums.size());
    for (int x : nums)
        if (!seen.insert(x).second) return true;   // .second == false ⇒ already present
    return false;
}
```

`insert()` returns `pair<iterator,bool>`. Using the `bool` gives you **check-and-insert in one
hash computation** instead of two (`count` then `insert`). Small, but it's the idiomatic form.

### B.2 — Longest Consecutive Sequence (LC 128) — the clever one

Naive: sort, then scan. `O(n log n)`.
Hash-set: `O(n)` — but only because of one insight.

**The insight:** only start counting from a number that is the *beginning* of a run, i.e. a
number `x` where `x-1` is not in the set. That bounds total work to O(n) even though there's a
`while` loop inside a `for` loop.

```
nums = [100, 4, 200, 1, 3, 2]
set  = {1, 2, 3, 4, 100, 200}

x=1   → is 0 in set? NO  → START. walk 1,2,3,4 → len 4  ✓
x=2   → is 1 in set? YES → skip (already counted inside the run above)
x=3   → is 2 in set? YES → skip
x=4   → is 3 in set? YES → skip
x=100 → is 99 in set? NO → START. walk 100 → len 1
x=200 → is 199 in set? NO→ START. walk 200 → len 1

Each element is walked at most once by a run ⇒ O(n) total.
```

```cpp
int longestConsecutive(const std::vector<int>& nums) {
    const std::unordered_set<int> s(nums.begin(), nums.end());
    int best = 0;
    for (int x : s) {
        if (s.count(x - 1)) continue;              // not a run start — skip
        long long cur = x;                         // long long: guards INT_MAX overflow
        int len = 0;
        while (s.count(static_cast<int>(cur))) { ++cur; ++len; }
        best = std::max(best, len);
    }
    return best;
}
```

> **Edge cases to state out loud:** empty input (returns 0), duplicates (the set collapses them
> — free), and `x = INT_MAX` (`x+1` is UB in `int`; hence `long long cur`). Also note `x - 1`
> when `x == INT_MIN` — in practice fine for LC constraints, but say it.

### B.3 — Happy Number (LC 202) — cycle detection

Seen-set as a **cycle detector**. This generalises: any "does this process repeat forever"
question is a seen-set on the state.

```cpp
namespace {
int squareDigitSum(int n) {
    int total = 0;
    while (n > 0) { const int d = n % 10; total += d * d; n /= 10; }
    return total;
}
}

bool isHappy(int n) {
    std::unordered_set<int> seen;
    while (n != 1 && seen.insert(n).second)      // insert fails ⇒ we've looped
        n = squareDigitSum(n);
    return n == 1;
}
```

> Floyd's tortoise-and-hare gives the same result in O(1) space. Same lesson as A.4.

---

## 5. Pattern C — Index Map / Complement Lookup

### Recognise it by

> "return the **indices**", "two numbers that sum to", "pair such that", "within distance k"

Same as Pattern B, but you store `value → index` (or `value → some payload`) instead of just
membership, because the answer requires the position.

### C.1 — Two Sum (LC 1)

The move that matters: **check before you insert.** Look for the complement among things you've
*already* stored, then store the current element. This automatically prevents using the same
index twice, with no extra `if (i != j)` check.

```
nums = [2, 7, 11, 15], target = 9

i=0, x=2   need 7  → map empty, not found        → map{2:0}
i=1, x=7   need 2  → FOUND at index 0            → return {0, 1}
                  ▲
                  └── we look BACKWARD only, so i≠j is guaranteed
```

```cpp
std::vector<int> twoSum(const std::vector<int>& nums, int target) {
    std::unordered_map<int, int> idx;              // value -> first index seen
    idx.reserve(nums.size());
    for (int i = 0; i < static_cast<int>(nums.size()); ++i) {
        const long long need = static_cast<long long>(target) - nums[i];   // overflow guard
        if (need >= std::numeric_limits<int>::min() &&
            need <= std::numeric_limits<int>::max()) {
            if (auto it = idx.find(static_cast<int>(need)); it != idx.end())
                return {it->second, i};
        }
        idx.emplace(nums[i], i);                   // emplace ⇒ keeps FIRST index
    }
    return {};
}
```

> `target - nums[i]` in plain `int` overflows when e.g. `target = -10^9, nums[i] = 10^9`.
> Most solutions online ignore this. Don't — it's exactly the kind of thing that separates
> "works on the test cases" from production-ready.

### C.2 — Contains Duplicate II (LC 219) — "duplicate within distance k"

Store the **most recent** index, so `operator[]` (overwrite) is correct here, not `emplace`.

```cpp
bool containsNearbyDuplicate(const std::vector<int>& nums, int k) {
    std::unordered_map<int, int> last;              // value -> last index
    for (int i = 0; i < static_cast<int>(nums.size()); ++i) {
        if (auto it = last.find(nums[i]); it != last.end() && i - it->second <= k)
            return true;
        last[nums[i]] = i;                          // overwrite: we want the NEAREST
    }
    return false;
}
```

Compare directly with C.1's `emplace`. Same skeleton, opposite insert semantics, because one
wants "earliest" and the other wants "nearest".

---

## 6. Pattern D — Group-by-Key

### Recognise it by

> "group", "categorise", "partition into", "all X that are equivalent under Y",
> "how many pairs are equivalent"

### The core idea: **canonical form**

You need a function `key(item)` such that two items belong together **iff** they produce the
same key. That's it. The map is trivial; **designing the key is the whole problem.**

```
   items ──► key(item) ──► unordered_map<Key, vector<Item>>

   "eat" ──► "aet" ─┐
   "tea" ──► "aet" ─┼──► buckets["aet"] = ["eat","tea","ate"]
   "ate" ──► "aet" ─┘
   "tan" ──► "ant" ─┐
   "nat" ──► "ant" ─┴──► buckets["ant"] = ["tan","nat"]
   "bat" ──► "abt" ────► buckets["abt"] = ["bat"]
```

### D.1 — Group Anagrams (LC 49)

Two valid key designs:

| Key | Build cost | Notes |
|---|---|---|
| sorted string `"aet"` | `O(L log L)` per word | trivial to write, works for any alphabet |
| count signature `"1#0#0#..#1#"` | `O(L + 26)` per word | better when `L > 26`; alphabet-bound |

```cpp
std::vector<std::vector<std::string>>
groupAnagrams(std::vector<std::string>& strs) {
    std::unordered_map<std::string, std::vector<std::string>> groups;
    groups.reserve(strs.size());

    for (auto& s : strs) {
        std::array<int, 26> cnt{};
        for (char c : s) ++cnt[c - 'a'];

        std::string key;                       // canonical form
        key.reserve(52);
        for (int c : cnt) { key += static_cast<char>('0' + std::min(c, 9)); key += '#'; }
        // NOTE: for counts > 9 use std::to_string(c) instead of the char trick.

        groups[key].push_back(std::move(s));
    }

    std::vector<std::vector<std::string>> out;
    out.reserve(groups.size());
    for (auto& [_, group] : groups) out.push_back(std::move(group));
    return out;
}
```

Safer key builder when counts can exceed 9:

```cpp
std::string key;
for (int c : cnt) { key += '#'; key += std::to_string(c); }
```

> The separator `#` is not decorative. Without it, counts `[1,11]` and `[11,1]` both stringify
> to `"111"` — a **key collision that silently produces a wrong answer**. Any time you
> concatenate numbers into a string key, use a delimiter.

### D.2 — Key-design examples worth memorising

This table *is* the pattern. When a new problem shows up, ask "what is the canonical form?"

| Problem | Key |
|---|---|
| Group anagrams | sorted chars, or 26-count signature |
| Group by "same shape" of numbers | differences from the first element |
| Points on the same line through origin | reduced slope `(dy/g, dx/g)` with `g = gcd`, sign-normalised |
| Group identical binary trees | serialised subtree string |
| Sudoku validity (LC 36) | `("row", i, v)`, `("col", j, v)`, `("box", i/3, j/3, v)` |
| Group by frequency signature | sorted vector of counts |
| Equivalent strings under a shift | normalised shift distances |

Sudoku is a nice one because the key encodes *which constraint* as part of the key:

```cpp
bool isValidSudoku(const std::vector<std::vector<char>>& board) {
    std::unordered_set<std::string> seen;
    for (int i = 0; i < 9; ++i) {
        for (int j = 0; j < 9; ++j) {
            const char v = board[i][j];
            if (v == '.') continue;
            if (!seen.insert("r" + std::to_string(i) + v).second) return false;
            if (!seen.insert("c" + std::to_string(j) + v).second) return false;
            if (!seen.insert("b" + std::to_string(i / 3) + std::to_string(j / 3) + v).second)
                return false;
        }
    }
    return true;
}
```

(Faster in practice: three `array<array<bool,9>,9>` bitsets. But the string-key version shows
the pattern clearly, and the bitset version is a mechanical optimisation of it.)

---

## 7. Pattern E — Prefix Sum + Hash Map

**This is the highest-value pattern in the whole topic.** It converts a huge family of
"count/find subarrays with property P" problems from O(n²) to O(n). Learn it properly.

### The algebra

Let `P[i] = a[0] + a[1] + ... + a[i-1]` (so `P[0] = 0`, the empty prefix).

```
   sum(a[i..j-1]) = P[j] - P[i]
```

So "find a subarray summing to `k`" becomes "find two prefix values differing by `k`":

```
   P[j] - P[i] = k    ⟺    P[i] = P[j] - k
                              └────────────┘
                       At each j, ask the map: "how many earlier prefixes equal P[j] - k?"
```

### The walkthrough — burn this in

```
nums = [ 3,  4,  7,  2, -3,  1,  4,  2 ]        k = 7

prefix P:  0   3   7  14  16  13  14  18  20
           ▲
           └─ seed the map with {0 : 1}  ← the empty prefix. FORGETTING THIS IS THE #1 BUG.

step  x   pre   need = pre-7   map has need?   ans   map after
────  ──  ────  ────────────   ─────────────   ───   ─────────────────────────
 0     3    3       -4             no           0    {0:1, 3:1}
 1     4    7        0             YES ×1       1    {0:1, 3:1, 7:1}
 2     7   14        7             YES ×1       2    {..., 14:1}
 3     2   16        9             no           2    {..., 16:1}
 4    -3   13        6             no           2    {..., 13:1}
 5     1   14        7             YES ×1       3    {..., 14:2}
 6     4   18       11             no           3    {..., 18:1}
 7     2   20       13             YES ×1       4    {..., 20:1}

answer = 4:  [3,4]   [7]   [7,2,-3,1]   [1,4,2]
```

### E.1 — Subarray Sum Equals K (LC 560) — **count** them

```cpp
int subarraySum(const std::vector<int>& nums, int k) {
    std::unordered_map<long long, int> count{{0, 1}};   // seed: empty prefix
    count.reserve(nums.size());

    long long prefix = 0;
    int answer = 0;
    for (int x : nums) {
        prefix += x;
        if (auto it = count.find(prefix - k); it != count.end())
            answer += it->second;            // ADD the count, not 1
        ++count[prefix];
    }
    return answer;
}
```

Two things people get wrong here:
1. **Seeding `{0,1}`** — without it you miss every subarray that starts at index 0.
2. **Order matters.** Look up *before* you insert the current prefix. If `k == 0`, inserting
   first would let a subarray match itself (length 0).
3. Store **counts**, not booleans, because multiple earlier prefixes can have the same value
   (see step 5 above: prefix `14` appears twice).

> Note this problem **cannot** be done with a sliding window, because negative numbers break
> monotonicity. If all values were positive, a two-pointer window would work in O(1) space.
> Saying this in an interview is a strong signal.

### E.2 — Longest Subarray with Sum K — **longest**, so store *first* index

When you want the **longest**, store the **earliest** index for each prefix value and never
overwrite it.

```cpp
int longestSubarraySumK(const std::vector<int>& nums, long long k) {
    std::unordered_map<long long, int> firstIdx{{0, -1}};   // prefix 0 "ends" before index 0
    long long prefix = 0;
    int best = 0;

    for (int i = 0; i < static_cast<int>(nums.size()); ++i) {
        prefix += nums[i];
        if (auto it = firstIdx.find(prefix - k); it != firstIdx.end())
            best = std::max(best, i - it->second);
        firstIdx.emplace(prefix, i);          // emplace ⇒ never overwrite ⇒ earliest kept
    }
    return best;
}
```

**Count → store counts. Longest → store earliest index. Shortest → store latest index.**
Memorise that line; it resolves most variants.

### E.3 — Contiguous Array (LC 525) — the "map the values first" trick

*Longest subarray with equal numbers of 0s and 1s.*

Transform `0 → -1`. Now "equal counts" means "sum == 0", and it's exactly E.2 with `k = 0`.

```cpp
int findMaxLength(const std::vector<int>& nums) {
    std::unordered_map<int, int> firstIdx{{0, -1}};
    int balance = 0, best = 0;

    for (int i = 0; i < static_cast<int>(nums.size()); ++i) {
        balance += nums[i] == 1 ? 1 : -1;
        if (auto it = firstIdx.find(balance); it != firstIdx.end())
            best = std::max(best, i - it->second);
        else
            firstIdx.emplace(balance, i);
    }
    return best;
}
```

> **Generalisable trick:** re-encode the values so that "property P" becomes "sum == 0" or
> "sum == k". This unlocks a lot of problems that don't look like sum problems at all.

### E.4 — Subarray Sums Divisible by K (LC 974) — key on the *remainder*

`sum(i..j) % k == 0  ⟺  P[j] % k == P[i] % k`. So key the map by remainder, not by prefix.

```cpp
int subarraysDivByK(const std::vector<int>& nums, int k) {
    std::vector<int> count(k, 0);          // remainders are bounded ⇒ use an array (§2.2)
    count[0] = 1;

    int prefix = 0, answer = 0;
    for (int x : nums) {
        prefix = ((prefix + x) % k + k) % k;   // C++ % can be negative — normalise it
        answer += count[prefix]++;
    }
    return answer;
}
```

Note the `((a % k) + k) % k` idiom. In C++, `-7 % 3 == -1`, not `2`. This silently breaks
modular hashing solutions and is a classic bug.

### E.5 — The general prefix-hash template

```cpp
// "Count / find subarrays whose <aggregate> satisfies <relation> with target"
//
//   1. Define an invertible running aggregate A (sum, xor, balance, remainder, count-parity...)
//   2. Express the property as   A[j] ⊕ A[i] == target   for some invertible ⊕
//   3. Seed the map with the empty-prefix value
//   4. For each j: query for the required A[i], THEN insert A[j]

// XOR variant — "count subarrays with XOR == k":
int subarrayXor(const std::vector<int>& nums, int k) {
    std::unordered_map<int, int> count{{0, 1}};
    int prefix = 0, answer = 0;
    for (int x : nums) {
        prefix ^= x;
        if (auto it = count.find(prefix ^ k); it != count.end()) answer += it->second;
        ++count[prefix];
    }
    return answer;
}
```

Works because XOR is its own inverse: `P[j] ^ P[i] == k  ⟺  P[i] == P[j] ^ k`.

---

## 8. Pattern F — Sliding Window + Frequency Map

### Recognise it by

> "longest/shortest **substring** / **subarray**", "at most k distinct", "contains all of",
> "window", "consecutive elements such that..."

The frequency map here describes **the contents of the current window**. Expand right, shrink
left while the window is invalid.

```
      ┌──────── window ────────┐
  ... │ a  b  c  b  d  a  b  c │ ...
      L                        R
      │                        │
   shrink                   expand
   while invalid              always

  freq = { contents of [L..R] }   ← maintained incrementally, O(1) per move
```

### F.1 — Longest Substring Without Repeating Characters (LC 3)

Two implementations. The second is strictly better; know why.

**Version 1 — count map + shrink loop (general, works for "at most k of each"):**

```cpp
int lengthOfLongestSubstring(std::string_view s) {
    std::array<int, 128> count{};
    int best = 0, left = 0;

    for (int right = 0; right < static_cast<int>(s.size()); ++right) {
        const unsigned char c = static_cast<unsigned char>(s[right]);
        ++count[c];
        while (count[c] > 1) {                        // window invalid
            --count[static_cast<unsigned char>(s[left])];
            ++left;
        }
        best = std::max(best, right - left + 1);
    }
    return best;
}
```

**Version 2 — last-index map, jump instead of shrink:**

```cpp
int lengthOfLongestSubstringJump(std::string_view s) {
    std::array<int, 128> lastSeen;
    lastSeen.fill(-1);
    int best = 0, left = 0;

    for (int right = 0; right < static_cast<int>(s.size()); ++right) {
        const unsigned char c = static_cast<unsigned char>(s[right]);
        left = std::max(left, lastSeen[c] + 1);       // never move left backwards
        lastSeen[c] = right;
        best = std::max(best, right - left + 1);
    }
    return best;
}
```

> `std::max` on `left` is load-bearing. Without it, a stale `lastSeen` entry from *before* the
> current window drags `left` backwards and you get a wrong (too large) answer. Test it on
> `"abba"`: without the `max`, you get 3 instead of 2.

### F.2 — Longest Substring with At Most K Distinct Characters (LC 340)

The map size *is* the distinct count. That's the whole idea.

```cpp
int lengthOfLongestSubstringKDistinct(std::string_view s, int k) {
    if (k <= 0) return 0;
    std::unordered_map<char, int> count;
    int best = 0, left = 0;

    for (int right = 0; right < static_cast<int>(s.size()); ++right) {
        ++count[s[right]];
        while (static_cast<int>(count.size()) > k) {
            if (--count[s[left]] == 0) count.erase(s[left]);   // MUST erase, else size lies
            ++left;
        }
        best = std::max(best, right - left + 1);
    }
    return best;
}
```

> **Critical:** erase the key when its count hits 0. If you leave zero-count keys in the map,
> `count.size()` no longer equals the number of distinct characters in the window, and the
> algorithm is silently wrong. This is the single most common bug in this pattern.

### F.3 — Minimum Window Substring (LC 76) — the `formed` counter trick

Comparing two maps every step is O(alphabet) per step. Instead maintain an integer `formed`
= how many *distinct required characters* currently have enough copies in the window.
Validity check becomes `formed == required`, O(1).

```cpp
std::string minWindow(std::string_view s, std::string_view t) {
    if (s.size() < t.size() || t.empty()) return "";

    std::array<int, 128> need{};
    int required = 0;
    for (char c : t) {
        if (need[static_cast<unsigned char>(c)]++ == 0) ++required;
    }

    std::array<int, 128> window{};
    int formed = 0, left = 0;
    int bestLen = std::numeric_limits<int>::max(), bestStart = 0;

    for (int right = 0; right < static_cast<int>(s.size()); ++right) {
        const unsigned char c = static_cast<unsigned char>(s[right]);
        if (++window[c] == need[c]) ++formed;         // == not >=, so it fires exactly once

        while (formed == required) {
            if (right - left + 1 < bestLen) {
                bestLen = right - left + 1;
                bestStart = left;
            }
            const unsigned char d = static_cast<unsigned char>(s[left]);
            if (window[d]-- == need[d]) --formed;     // dropping below the requirement
            ++left;
        }
    }
    return bestLen == std::numeric_limits<int>::max()
         ? std::string{}
         : std::string(s.substr(bestStart, bestLen));
}
```

The `== need[c]` (rather than `>= need[c]`) is deliberate: it makes `formed` increment exactly
once per character type, at the moment the requirement is first satisfied.

### F.4 — Find All Anagrams in a String (LC 438) — fixed-size window

When the window size is fixed, you don't need a shrink loop — just slide.

```cpp
std::vector<int> findAnagrams(std::string_view s, std::string_view p) {
    std::vector<int> result;
    if (s.size() < p.size()) return result;

    std::array<int, 26> need{}, window{};
    for (char c : p) ++need[c - 'a'];

    const int m = static_cast<int>(p.size());
    for (int i = 0; i < static_cast<int>(s.size()); ++i) {
        ++window[s[i] - 'a'];
        if (i >= m) --window[s[i - m] - 'a'];        // drop the element leaving the window
        if (i >= m - 1 && window == need) result.push_back(i - m + 1);
    }
    return result;
}
```

`std::array` has `operator==` — comparing 26 ints is O(1) with a tiny constant. Clean and fast.

---

## 9. Pattern G — Bidirectional Mapping

### Recognise it by

> "isomorphic", "one-to-one", "bijection", "pattern matches", "consistent mapping"

One map is not enough. You need to enforce injectivity in **both** directions.

```
   "egg" vs "add"          e→a, g→d       ✓ and a→e, d→g       ✓
   "foo" vs "bar"          f→b, o→a, o→r  ✗  (o maps to two things)
   "badc" vs "baba"        b→b,a→a,d→b    ✗  (b and d both map to b — needs REVERSE map)
                                              ^^^ the case a single map misses
```

```cpp
bool isIsomorphic(std::string_view s, std::string_view t) {
    if (s.size() != t.size()) return false;

    std::array<int, 128> forward, backward;
    forward.fill(-1);
    backward.fill(-1);

    for (std::size_t i = 0; i < s.size(); ++i) {
        const unsigned char a = static_cast<unsigned char>(s[i]);
        const unsigned char b = static_cast<unsigned char>(t[i]);

        if (forward[a] == -1 && backward[b] == -1) {
            forward[a] = b;
            backward[b] = a;
        } else if (forward[a] != b || backward[b] != a) {
            return false;
        }
    }
    return true;
}
```

**Word Pattern (LC 290)** is the same algorithm with `char → string` and `string → char` maps.
Recognising them as the same problem is the point of learning patterns.

---

## 10. Pattern H — Bucket by Count

### Recognise it by

> "top k frequent", "sort by frequency", "most common", and counts are **bounded by n**

When the thing you'd sort by is a small bounded integer, don't sort — **index by it**.
`O(n log n) → O(n)`.

```
   freq: {a:3, b:1, c:3, d:2}          n = 9

   buckets[count]:
     0 │
     1 │ [b]
     2 │ [d]
     3 │ [a, c]
     4 │
     …
     9 │
        └─ walk from the top for descending frequency order
```

### H.1 — Sort Characters By Frequency (LC 451)

```cpp
std::string frequencySort(const std::string& s) {
    std::array<int, 128> freq{};
    for (char c : s) ++freq[static_cast<unsigned char>(c)];

    std::vector<std::string> buckets(s.size() + 1);
    for (int c = 0; c < 128; ++c)
        if (freq[c] > 0)
            buckets[freq[c]].append(freq[c], static_cast<char>(c));

    std::string out;
    out.reserve(s.size());
    for (int c = static_cast<int>(buckets.size()) - 1; c >= 1; --c)
        out += buckets[c];
    return out;
}
```

---

## 11. Decision flowchart — which pattern?

```
                        ┌──────────────────────────────┐
                        │  Am I re-scanning data I      │
                        │  already walked past?         │
                        └───────────────┬───────────────┘
                                       YES
                                        ▼
              ┌─────────────────────────────────────────────────┐
              │  Is the question about a CONTIGUOUS subarray /    │
              │  substring?                                      │
              └────────────┬────────────────────┬────────────────┘
                          YES                   NO
                           │                     │
         ┌─────────────────┴──────┐              │
         │ All values positive AND │              │
         │ property is monotonic?  │              │
         └────┬───────────────┬────┘              │
             YES              NO                  │
              │                │                  │
              ▼                ▼                  │
    ╔═════════════════╗  ╔═════════════════════╗ │
    ║ F: SLIDING       ║  ║ E: PREFIX SUM +      ║ │
    ║    WINDOW + freq ║  ║    HASH MAP          ║ │
    ║ LC 3, 76, 340,   ║  ║ LC 560, 525, 974,    ║ │
    ║    438, 424      ║  ║    523, 1590         ║ │
    ╚═════════════════╝  ╚═════════════════════╝ │
                                                  │
                    ┌─────────────────────────────┘
                    ▼
    ┌───────────────────────────────────────────┐
    │ Do I need to find a PAIR / complement?     │
    └──────┬─────────────────────────────┬──────┘
          YES                            NO
           ▼                              │
  ╔═══════════════════════╗              │
  ║ C: INDEX MAP /         ║              │
  ║    COMPLEMENT LOOKUP   ║              │
  ║ LC 1, 219, 454, 1        ║             │
  ╚═══════════════════════╝              │
                    ┌───────────────────────┘
                    ▼
    ┌───────────────────────────────────────────┐
    │ Do items need to be GROUPED / categorised? │
    └──────┬─────────────────────────────┬──────┘
          YES                            NO
           ▼                              │
  ╔═══════════════════════╗              │
  ║ D: GROUP-BY-KEY        ║              │
  ║    (design canonical    ║              │
  ║     form!)              ║              │
  ║ LC 49, 249, 36, 652     ║              │
  ╚═══════════════════════╝              │
                    ┌───────────────────────┘
                    ▼
    ┌───────────────────────────────────────────┐
    │ Do I need HOW MANY TIMES, not just         │
    │ whether it exists?                         │
    └──────┬─────────────────────────────┬──────┘
          YES                            NO
           ▼                              ▼
  ╔═══════════════════════╗   ╔═══════════════════════╗
  ║ A: FREQUENCY MAP       ║   ║ B: SEEN-SET            ║
  ║    (+ H if you then     ║   ║    O(1) membership     ║
  ║     need top-k)         ║   ║ LC 217, 128, 202, 141  ║
  ║ LC 242, 383, 347, 169   ║   ╚═══════════════════════╝
  ╚═══════════════════════╝

    If none of the above fit → hashing probably isn't the primary pattern.
    Consider: sorting, two pointers, monotonic stack, DP, or a heap.
```

### Trigger-phrase lookup table

| You read... | Reach for |
|---|---|
| "count occurrences", "most frequent" | A — frequency map |
| "anagram", "permutation of", "same characters" | A — freq map (+ D if grouping) |
| "contains duplicate", "distinct", "exists" | B — seen-set |
| "cycle", "repeats forever", "visited" | B — seen-set on state |
| "return the indices", "two numbers that sum to" | C — index map |
| "group", "categorise", "all X equivalent to Y" | D — group-by-key |
| "subarray/submatrix sums to k", "divisible by k" | E — prefix + hash |
| "equal number of 0s and 1s" | E — remap to ±1 |
| "longest/shortest substring such that…" | F — sliding window + freq |
| "at most k distinct" | F — window, `map.size()` is the constraint |
| "isomorphic", "pattern matches", "one-to-one" | G — two maps |
| "top k frequent", "sort by frequency" | A → H — bucket |

---

## 12. C++ pitfalls & performance

### 12.1 `operator[]` silently inserts

```cpp
std::unordered_map<int,int> m;
if (m[5] == 0) { }        // BUG: m now CONTAINS key 5 with value 0. size() == 1.
```

This corrupts anything that depends on `m.size()` or on iteration — e.g. Pattern F.2, where
`size()` is the distinct-character count. Use `find` / `count` / `contains` to read.

### 12.2 Iterator invalidation

| Operation | `unordered_map` | `map` |
|---|---|---|
| insert causing rehash | **all iterators invalid** (references stay valid) | nothing invalidated |
| insert, no rehash | iterators invalid, references valid | nothing invalidated |
| erase | only the erased element's | only the erased element's |

Never mutate a container while range-for-ing over it. Safe erase-while-iterating:

```cpp
for (auto it = m.begin(); it != m.end(); ) {
    if (it->second == 0) it = m.erase(it);   // erase returns the NEXT iterator
    else ++it;
}
// C++20: std::erase_if(m, [](const auto& kv){ return kv.second == 0; });
```

### 12.3 Hashing a `pair` / custom key

`std::hash` has no specialisation for `std::pair` or `std::tuple`. You must supply one.
**Do not use plain XOR** — `hash(a) ^ hash(b)` makes `(x,y)` and `(y,x)` collide and maps
`(x,x)` to 0. Use Boost's `hash_combine`:

```cpp
#include <cstdint>
#include <functional>
#include <utility>

struct PairHash {
    template <typename T1, typename T2>
    std::size_t operator()(const std::pair<T1, T2>& p) const noexcept {
        std::size_t seed = 0;
        hash_combine(seed, p.first);
        hash_combine(seed, p.second);
        return seed;
    }

private:
    template <typename T>
    static void hash_combine(std::size_t& seed, const T& v) noexcept {
        seed ^= std::hash<T>{}(v) + 0x9e3779b97f4a7c15ULL + (seed << 6) + (seed >> 2);
    }
};

std::unordered_map<std::pair<int, int>, int, PairHash> grid;
```

For grid coordinates specifically, **packing into a single integer is faster and simpler**:

```cpp
// works when 0 <= r, c < 2^20 or so
const auto key = static_cast<std::int64_t>(r) * 1'000'003 + c;
std::unordered_map<std::int64_t, int> grid;
```

### 12.4 `unordered_map` can be forced to O(n²) — and it's exploited in practice

libstdc++ hashes integers with the **identity function** and buckets with `hash % prime`.
Insert many multiples of the right prime and every key lands in one bucket. On Codeforces
this is a standard hack; competitors deliberately submit anti-hash tests.

Fix: randomise your hash with a time-seeded `splitmix64`.

```cpp
#include <chrono>
#include <cstdint>

struct SafeHash {
    static std::uint64_t splitmix64(std::uint64_t x) noexcept {
        x += 0x9e3779b97f4a7c15ULL;
        x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9ULL;
        x = (x ^ (x >> 27)) * 0x94d049bb133111ebULL;
        return x ^ (x >> 31);
    }

    std::size_t operator()(std::uint64_t x) const noexcept {
        static const std::uint64_t kSeed =
            std::chrono::steady_clock::now().time_since_epoch().count();
        return static_cast<std::size_t>(splitmix64(x + kSeed));
    }
};

std::unordered_map<std::int64_t, int, SafeHash> safe;
```

Also: calling `.clear()` repeatedly does **not** shrink the bucket array, so `clear()` in a
multi-test-case loop is O(buckets) each time and can TLE on its own. Reassign instead:

```cpp
m = std::unordered_map<int,int>{};    // actually releases the buckets
```

In interviews you can ignore all of this — but knowing it is a differentiator, and on
Codeforces it's the difference between AC and hacked.

### 12.5 Performance habits (in rough order of impact)

1. **Use an array when keys are bounded.** Often a 5–20× speedup over `unordered_map`.
2. **`reserve(n)`** — avoids O(log n) rehashes, each of which re-hashes everything.
3. **`emplace` / `try_emplace`** over `insert(make_pair(...))` — avoids a temporary.
4. **`find` once, reuse the iterator** — don't do `count(k)` then `at(k)` (two hashes).
5. **`std::string_view`** for read-only string params — no allocation, no copy.
6. **`std::move`** values into the map when you're done with them (see D.1).
7. `unordered_map` has a **large constant factor**. For `n ≤ ~1000`, `std::map` or even a
   sorted vector can beat it. Measure before assuming.

### 12.6 Correctness checklist before you submit

- [ ] Prefix-sum problems: did you seed the map with `{0, 1}` or `{0, -1}`?
- [ ] Prefix-sum problems: do you query **before** inserting the current prefix?
- [ ] `emplace` (keep first) vs `operator[]` (keep last) — which does this problem need?
- [ ] Window problems: are you erasing zero-count keys when relying on `map.size()`?
- [ ] String keys built from numbers: is there a delimiter?
- [ ] Modulo: did you normalise with `((x % k) + k) % k`?
- [ ] Overflow: `target - nums[i]`, `x + 1` at `INT_MAX`, prefix sums exceeding `int`.
- [ ] Empty input, single element, all-identical elements.

---

## 13. Complexity cheat sheet

| Operation | `unordered_map/set` | `map/set` | `array/vector` |
|---|---|---|---|
| insert | O(1) avg, O(n) worst | O(log n) | O(1) |
| find | O(1) avg, O(n) worst | O(log n) | O(1) |
| erase | O(1) avg, O(n) worst | O(log n) | — |
| min / max key | O(n) | **O(1)** | O(n) |
| ordered iteration | must sort: O(n log n) | **O(n)** | O(n) |
| `lower_bound` | ✗ not available | **O(log n)** | O(log n) if sorted |
| memory per element | high (~32–56 B) | high (~40–48 B) | **4 B** |

| Pattern | Time | Space |
|---|---|---|
| A — Frequency map | O(n) | O(k) distinct |
| B — Seen-set | O(n) | O(n) |
| C — Index map | O(n) | O(n) |
| D — Group-by-key | O(n · cost(key)) | O(n) |
| E — Prefix + hash | O(n) | O(n) |
| F — Window + freq | O(n) | O(alphabet) |
| G — Bidirectional map | O(n) | O(alphabet) |
| H — Bucket by count | O(n) | O(n) |

---

## 14. Problem list, ordered by pattern

Do them **in this order**. Within a pattern, the later ones build on the earlier ones.

### A — Frequency Map
| # | Problem | Note |
|---|---|---|
| 242 | Valid Anagram | the decrement trick |
| 383 | Ransom Note | asymmetric decrement |
| 387 | First Unique Character | two passes over the same map |
| 169 | Majority Element | then learn Boyer–Moore |
| 1002 | Find Common Characters | min across many freq maps |
| 1512 | Number of Good Pairs | `ans += freq[x]++` — the counting identity |
| 2610 | Convert Array Into 2D Array | max frequency = number of rows |

### B — Seen-Set
| # | Problem | Note |
|---|---|---|
| 217 | Contains Duplicate | `insert().second` |
| 202 | Happy Number | cycle detection |
| 141 | Linked List Cycle | seen-set of pointers, then Floyd |
| 128 | Longest Consecutive Sequence | **the run-start insight** |
| 349 | Intersection of Two Arrays | set intersection |
| 2query | Design HashSet (705) | implement it yourself once |

### C — Index Map / Complement
| # | Problem | Note |
|---|---|---|
| 1 | Two Sum | the canonical one |
| 219 | Contains Duplicate II | overwrite semantics |
| 454 | 4Sum II | split into 2+2, map the sums |
| 1indices | Two Sum II (167) | sorted ⇒ two pointers instead. Know when NOT to hash |

### D — Group-by-Key
| # | Problem | Note |
|---|---|---|
| 49 | Group Anagrams | sorted vs count signature |
| 36 | Valid Sudoku | constraint encoded into the key |
| 249 | Group Shifted Strings | difference-vector key |
| 652 | Find Duplicate Subtrees | serialised-subtree key |
| 149 | Max Points on a Line | reduced-slope key, sign normalisation |

### E — Prefix Sum + Hash Map ⭐ **highest value**
| # | Problem | Note |
|---|---|---|
| 560 | Subarray Sum Equals K | count variant |
| 525 | Contiguous Array | remap 0 → −1 |
| 974 | Subarray Sums Divisible by K | key on remainder |
| 523 | Continuous Subarray Sum | remainder + index, length ≥ 2 |
| 1524 | Subarrays With Odd Sum | parity as the key |
| 1590 | Make Sum Divisible by P | *shortest* variant ⇒ store latest index |
| 437 | Path Sum III | prefix-hash on a **tree**, with backtracking |

### F — Sliding Window + Frequency
| # | Problem | Note |
|---|---|---|
| 3 | Longest Substring Without Repeating | both versions |
| 438 | Find All Anagrams | fixed window, `array ==` |
| 567 | Permutation in String | same as 438 |
| 424 | Longest Repeating Character Replacement | maxcount trick |
| 340 | Longest Substring With At Most K Distinct | erase-on-zero |
| 76 | Minimum Window Substring | the `formed` counter |

### G — Bidirectional
| # | Problem |
|---|---|
| 205 | Isomorphic Strings |
| 290 | Word Pattern |
| 890 | Find and Replace Pattern |

### H — Bucket by Count
| # | Problem |
|---|---|
| 347 | Top K Frequent Elements |
| 451 | Sort Characters By Frequency |
| 692 | Top K Frequent Words (tie-break by lexicographic order) |

---

## 15. How to actually practice this

**Don't** solve these once and move on. The goal isn't 40 solved problems; it's that when you
read a new problem statement, the right pattern surfaces in under 30 seconds.

### The loop

1. **Read the problem. Do not code yet.** Say out loud: *"What do I need to remember, and
   what question will I ask about it?"* That sentence picks your container and your key.
2. **State the brute force and its complexity.** Then identify the redundant work.
3. **Name the pattern** (A–H) before writing a line.
4. Code it. Then check §12.6.
5. **Afterwards, ask two questions:**
   - Can I do this in O(1) space? (Boyer–Moore, Floyd, in-place marking)
   - Would an array beat the hash map here?

### Signals you've actually learned it

- You see "subarray sums to k" and immediately think `P[j] - P[i] = k`, not "loop over all
  subarrays".
- You reach for `std::array<int,26>` before `unordered_map<char,int>` without thinking.
- You can say *why* `emplace` and not `operator[]` in a given problem.
- You can explain the O(n) argument for LC 128 (the run-start insight) unprompted.

### The one-week plan

| Day | Focus |
|---|---|
| 1 | §1–2 + Pattern A (4 problems) |
| 2 | Pattern B + C (5 problems) — include LC 128, don't skip it |
| 3 | Pattern D (3 problems) — spend the time on key design |
| 4 | **Pattern E** (4 problems) — hardest and highest value |
| 5 | **Pattern E** again (3 more) + Pattern F (2) |
| 6 | Pattern F (4 problems) — LC 76 is the boss fight |
| 7 | G + H (4 problems), then re-derive the §11 flowchart from memory on blank paper |

If you can redraw the flowchart in §11 without looking, and correctly explain the `{0, 1}` seed
in §7, you know this topic.
