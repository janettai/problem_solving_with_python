# Book Plan: Problem Solving from First Principles in Python

Status: **FIRST FULL DRAFT COMPLETE (2026-11-30): 23 chapters + appendices A–D, ~78k words, 114 Excalidraw-style diagrams, pseudocode only (no Python code blocks).** Every algorithm, bug and timing was verified with Python implementations in the session scratchpad (`ps/chNN.py`; diagrams from `ps/chNN_diagrams.py`). Published 2026-11-30 at https://janettai.github.io/problem_solving_with_python/. Consistency pass done (cross-references, section references, kit/patterns ↔ Appendix B, measured numbers ↔ Appendix A, n convention) and every Appendix C solution stress-tested against a brute force (`ps/vc1.py`–`vc3.py`). Open: user review of ch 2–23; title ("in Python"?) and author line.

## 1. Positioning

The fourth book in the series, after the two Rust books and *Designing AI Systems from First Principles in Python*. It stands alone and assumes none of them.

It's a book about **how to solve a problem you haven't seen before**: array, string, list, tree and graph problems of the kind that come up in programming interviews and in real code. It teaches a method and a small set of patterns, not a catalogue of memorized answers. Three ideas shape it:

1. **A method beats a memory.** Every problem is worked the same way: understand it, make examples, write the brute force, find the bottleneck, improve it, then verify. The book shows the thinking, including the dead ends, not just the final code.
2. **Patterns are answers to bottlenecks.** Hashing, two pointers, sliding windows, prefix sums, binary search, stacks, BFS, dynamic programming: each one exists to remove a specific kind of repeated work. Each chapter teaches the *signal* that suggests a pattern ("contiguous subarray" plus "longest" suggests a window), so the reader can recognize it in a problem worded differently.
3. **Trust comes from testing, not from staring.** Chapter 3 designs a stress tester that runs a fast solution against the brute force on thousands of random inputs and shrinks any disagreement to the smallest failing case. Every chapter after that uses it. Every Break It section is a real bug the stress tester found.

**Reader:** knows basic Python (loops, functions, lists, dicts, strings, simple classes) and is new to algorithms. No mathematics beyond school algebra. Complexity, recursion and proofs are taught from scratch.

**Goal:** a general problem-solving ability, with interview-style problems as the practice set. The final chapter covers solving unfamiliar problems under interview conditions: talking through the approach, managing time, and testing on a whiteboard.

**Not a goal:** competitive-programming techniques (segment trees, number theory, heavy combinatorics), a complete algorithms textbook, or a problem dump. Problems are stated in the book's own words; classic problems (two sum, merge intervals, edit distance) are named as such.

## 2. Chapter structure

**No code in the book: algorithms are pseudocode, and pictures do the explaining.** (User decision, 2026-11-30.) The book teaches the thinking; the reader writes the Python. So:

- **Pseudocode, not Python.** Every algorithm is written in a small, consistent pseudocode (defined in chapter 1, summarized in Appendix A): indentation for blocks, `←` for assignment, `for i from 0 to n-1`, `for each x in A`, `return`, plain-English operations where the detail doesn't matter ("sort A by start time"). It's close enough to Python to translate line by line, and far enough that the reader has to do the translating. Pseudocode goes in ```text blocks.
- **Python appears as a cost model, not as code.** Where the choice of structure matters, the text names the Python tool and its cost ("a `set`: membership in O(1) on average"; "`deque` pops from the left in O(1), `list.pop(0)` is O(n)"). Chapter 4 is the translation guide: each pseudocode operation, the Python built-in that implements it, and what it costs, as tables and prose.
- **Diagrams carry the mechanics.** Excalidraw-style diagrams (rendered by `tools/diagrams.py`, editable `.excalidraw` files alongside), 3–6 per chapter: the array with pointers at each step, the window growing and shrinking, the recursion tree, the DP table filling in, the graph frontier expanding. Wherever a trace table would be a wall of numbers, it's a sequence of frames instead.

Each chapter keeps the series' 12-section structure, adapted for problem solving (adapted sections marked *):

```text
 1. Why This Exists               the kind of problem, and where it shows up
 2. Mental Model                  the picture behind the pattern (a diagram)
 3. The Pattern                 * was "The Raw Interface": the pseudocode template, and the signals
                                  that suggest it
 4. Worked Problem              * a full walk: understand -> examples -> brute force -> bottleneck
                                  -> insight -> pseudocode
 5. Test It                     * was "Build and Run": examples, edge cases, stress test vs brute force
 6. What the Computer Did       * the state on a small input, drawn frame by frame; step counts
 7. Why It Works                * was "What the Compiler Proved": the invariant, a correctness argument,
                                  and the complexity
 8. Measure                       brute force vs pattern as n grows: steps counted, and times from
                                  the author's Python implementations (stated machine)
 9. Break It                      a classic bug (off-by-one, stale window, missing base case), found
                                  by the stress tester
10. Variations                  * was "Improve It": three to five related problems, solved more briefly
11. Exercises                     graded, with hints (solutions in an appendix)
12. Checkpoint
```

Teaching loop:

```text
problem -> examples -> brute force -> bottleneck -> pattern -> pseudocode
        -> stress test -> break -> fix -> recognize the signal next time
```

Questions every chapter comes back to: What work is being repeated? What do I need to remember to avoid repeating it? What stays true at every step (the invariant)? What's the smallest input that could break this? How would I explain this out loud?

## 3. Destination: what the reader builds

The book describes these in pseudocode and prose; the reader implements them in Python.

```text
 kit/                          the reader's own toolkit, grown chapter by chapter
   stress.py                   brute vs fast on random inputs, shrinks failures   (ch 3)
   gen.py                      random input generators: arrays, strings, trees,
                               graphs, intervals                                   (ch 3, grows)
   timing.py                   time a function as n doubles, report the ratio      (ch 2)
   structures/                 ListNode, TreeNode, UnionFind, Trie, MonotonicQueue (ch 13+)
   patterns.md                 the reader's signal -> pattern table                (every chapter)
 solutions/                    one file per problem: brute(), fast(), tests
```

The capstone is the toolkit plus the habit: by chapter 23 the reader has a stress tester, generators for every input shape, reusable structures, and a personal pattern table, and uses them to solve a mixed set of unfamiliar problems and two timed mock interviews.

## 4. Outline (5 parts, 23 chapters, 4 appendices)

### Part I: How to Think About a Problem

1. **What Problem Solving Is.** The six-step method on one problem (find a pair with a given sum), from brute force to a hash set. Why memorizing solutions fails. What interviewers actually assess.
2. **Counting the Cost.** Big-O by counting steps, then by measuring: doubling n and watching the time. Python's real cost model: `list.append` vs `list.insert(0)`, `in` on a list vs a set, slicing copies, string concatenation. Reading constraints: n ≤ 10^5 means O(n log n) or better.
3. **Testing Your Own Solutions.** Examples and edge cases (empty, one element, duplicates, negatives, all equal). The brute force as an oracle. Building `kit/stress.py`: random inputs, compare, shrink to the smallest failure. Hypothesis as the industrial version.
4. **From Pseudocode to Python.** The translation guide, in tables and prose: each pseudocode operation and the Python tool that implements it (`enumerate`, `zip`, slicing, `sorted` with `key`, `Counter`, `defaultdict`, `deque`, `heapq`, `bisect`, `functools.cache`), what it costs, and the traps (the shared-row grid, mutable defaults, the recursion limit).

### Part II: Arrays and Strings

5. **One Pass and Running State.** Solving in a single scan by carrying the right state: running max, best-so-far, best time to buy and sell, maximum subarray (Kadane). The question "what do I need to remember?".
6. **Hashing: Remember What You've Seen.** Sets and dicts as memory: two sum, first duplicate, counting, grouping anagrams, longest consecutive run. Choosing the key.
7. **Two Pointers.** Opposite ends on sorted input (pair sum, container with most water, three sum), same direction (remove duplicates in place, partition, merge two sorted arrays). Why sorting first is often the move.
8. **Sliding Window.** Fixed and variable windows: max sum of k, longest substring without repeats, smallest subarray with sum ≥ target, minimum window containing all characters. The expand/shrink invariant.
9. **Prefix Sums.** Range sums in O(1), subarrays summing to k (prefix sum + hash map), 2-D prefix sums, difference arrays for range updates.
10. **Sorting as a Tool.** What sorting buys you: grouping, greedy order, two pointers. Intervals: merge, insert, meeting rooms. Custom keys and stability. Counting sort when values are small.
11. **Binary Search.** On a sorted array, with the invariant that makes it bug-free; first/last occurrence; rotated arrays; binary search on the answer (minimum capacity, square root, Koko-style rate problems).
12. **Strings.** Characters as data: palindromes (expand around center), anagrams and frequency arrays, parsing, string building in Python, rolling hash for substring search. When strings are just arrays.

### Part III: Linked and Recursive Structures

13. **Linked Lists.** Pointer manipulation drawn as boxes and arrows: reverse, merge, remove nth from end, dummy heads, fast/slow pointers (cycle detection, middle). Why lists appear in interviews.
14. **Stacks and Queues.** Matching brackets, evaluating expressions, monotonic stacks (next greater element, daily temperatures, largest rectangle), queues and `deque`, sliding window maximum.
15. **Recursion.** Thinking recursively: trust the smaller call. Base cases, the call tree, the cost of recursion, memoization preview. Divide and conquer: merge sort, quickselect.
16. **Backtracking.** Exploring a decision tree: subsets, permutations, combinations, combination sum, N-queens, word search. Choose / explore / un-choose, and pruning.
17. **Trees.** Traversals (recursive and iterative), depth and diameter, path sums, lowest common ancestor, level-order with BFS. Binary search trees: validate, search, kth smallest. Serialize and deserialize.
18. **Heaps and Priority Queues.** `heapq` as a tool: top-k, kth largest, merge k sorted lists, running median with two heaps, scheduling.

### Part IV: Graphs and Optimization

19. **Graphs: BFS and DFS.** Representations, grids as graphs, number of islands, flood fill, shortest path in an unweighted graph, cycle detection, bipartite check. Visited sets and why they matter.
20. **Ordering and Connectivity.** Topological sort (course schedule), union-find with path compression, Dijkstra's shortest path with a heap. Choosing between them.
21. **Greedy Algorithms.** When the locally best choice is globally best, and how to argue it (exchange argument). Interval scheduling, jump game, gas station, task scheduling, and greedy failures caught by the stress tester.
22. **Dynamic Programming.** From brute-force recursion to memoization to a table: climbing stairs, house robber, coin change, longest increasing subsequence, longest common subsequence, edit distance, 0/1 knapsack, grid paths. Defining the state is the whole problem.

### Part V: Putting It Together

23. **Solving Unfamiliar Problems.** Recognizing patterns from the wording, combining two patterns, what to do when stuck. Interview practice: clarifying, thinking aloud, writing it on a whiteboard, testing by hand. A mixed problem set and two timed mock interviews with worked debriefs.

### Appendices

- **A. Pseudocode and Python Reference.** The book's pseudocode conventions on one page, and the cost of common operations on `list`, `dict`, `set`, `str`, `deque`, `heapq`, measured.
- **B. Pattern Recognition Table.** Signal in the problem statement → pattern → chapter.
- **C. Exercise Solutions.** Worked solutions to every chapter's exercises.
- **D. Reading List.**

## 5. Decisions

| Date | Decision | Why |
|---|---|---|
| 2026-11-30 | Reader knows basic Python, new to algorithms | user choice |
| 2026-11-30 | Thinking method + interview practice, not contest programming | user choice |
| 2026-11-30 | No code in the book: pseudocode for algorithms, Python only as named tools and costs | user: "don't write actual code, let's use pseudocode to describe algorithms" |
| 2026-11-30 | Excalidraw diagrams throughout, 3–6 per chapter, frame-by-frame traces | user: diagrams "that make it easy to understand" |
| 2026-11-30 | Timings measured on the author's machine, stated with the machine | series rule: never invent numbers |

## 6. Verification

- Author-side only (scratchpad, never in the book): every algorithm is implemented in Python from the book's pseudocode, line by line, and stress-tested against its brute force. A mismatch means the pseudocode is wrong.
- Frame-by-frame diagrams are generated from the same implementation's state on the example input, so pictures and pseudocode can't disagree.
- Timings come from those implementations on one stated machine (Apple M5 laptop, Python 3.14).

## 7. Work plan

1. Lock the outline (this document).
2. Scaffold: `book.toml`, `README.md`, `SUMMARY.md`, chapter stubs, diagram tooling copied from the AI book.
3. Draft chapters in order, verifying samples as they're written.
4. Appendices.
5. Consistency read-through.
