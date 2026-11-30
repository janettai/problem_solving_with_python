# B. Pattern Recognition Table

Every `kit/patterns` entry from the book, in one table: the signal in a problem's wording, the pattern to try, and where the book teaches it. Use it the way chapter 23 describes: as a source of first guesses, each checked against the constraints and a small example before you commit.

## By signal

| Signal in the problem | Pattern | Chapter |
|---|---|---|
| "find two elements that combine to X" (sum, difference, match) | one pass + a map of what you've seen; look up before storing | 1, 6 |
| "n up to 10⁵ or 10⁶" | aim for O(n log n) or O(n) | 2 |
| `x is in <a list>` inside a loop | hidden O(n); keep a set beside the list | 2 |
| "track the top two / top k while scanning" | running state with an invariant per variable; use "none", not 0 | 3 |
| any pseudocode to implement | translate line by line; 8-point checklist; stress-test | 4 |
| "maximum/minimum contiguous subarray", "buy then sell later" | one pass carrying the best thing *ending at* i, plus the best overall | 5 |
| initial values of running state | make the invariant true before the loop: A[0] or ±∞, not 0 | 5 |
| "consecutive values", "appears in the list" (values, not positions) | set of values; act only at the start of each run | 6 |
| "group things that are equivalent" | map from canonical key to group; key equal *iff* equivalent | 6 |
| sorted input + "pair/triple summing to target" or "closest" | opposite-end two pointers; discard the end that can't be in any answer | 7 |
| "in place", "remove/move/keep some elements" | read pointer + write pointer | 7 |
| "longest/shortest contiguous subarray or substring" + a monotone condition | sliding window; summary updated in O(1) | 8 |
| window problem with negative numbers | the window rule may be wrong; think prefix sums | 8, 9 |
| "count/longest subarray with sum k" (negatives allowed), "divisible by m" | prefix sum + map of earlier prefixes; start with the empty prefix | 9 |
| many range queries / many range updates | prefix sums / difference array | 9 |
| intervals, meetings, schedules | sort by start (merge) or by end (greedy); scan with a "current" interval | 10, 21 |
| "how many at the same time", "peak overlap" | sweep: +1 at start, −1 at end; decide ties on purpose | 10 |
| sorted input + "first/last position", "how many ≤ x" | `first_true(lo, hi, ok)` with a monotone `ok` | 11 |
| "minimize the maximum", "smallest capacity/speed such that" | binary search on the answer with an O(n) check | 11 |
| "palindrome" (substring) | expand around 2n − 1 centres, odd *and* even | 12 |
| anagrams / letter counts over a small alphabet | a count array of 26 | 12 |
| linked list + "reverse", "remove", "insert" | prev/cur walk; save next before overwriting; dummy node | 13 |
| linked list + "middle", "cycle", "k-th from the end" | fast and slow pointers | 13 |
| brackets, nesting, "decode", "evaluate" | stack of unfinished things | 14 |
| "next greater/smaller", "days until", "span", "largest rectangle" | monotonic stack of indices | 14 |
| "max/min of every window of size k" | monotonic deque | 14 |
| a problem defined by smaller copies of itself | recursion: base case, reduction, combination | 15 |
| a recursion that recomputes the same inputs | add memory: dynamic programming | 15, 22 |
| "all subsets/combinations/permutations", small n | backtracking: choose / explore / un-choose; start index; prune | 16 |
| "longest/largest … anywhere in a tree" | postorder returning a downward summary; update a global best at every node | 17 |
| a property of whole subtrees, "path from the root" | pass information down (bounds, running sums) | 17 |
| "k largest/smallest/closest", "top k", streams | heap of size k; its top is what you evict | 18 |
| "median of a stream" | two heaps, rebalanced after each insert | 18 |
| "fewest steps/moves", unweighted graph or grid | BFS; first arrival is shortest | 19 |
| "connected", "islands", "components", "flood fill" | iterative DFS/BFS from each unvisited vertex | 19 |
| prerequisites, dependencies, "possible to finish?" | Kahn's topological sort; fewer than n taken means a cycle | 20 |
| connections added over time, "same group?", "redundant edge" | union-find with path compression and union by size | 20 |
| weighted edges, "cheapest", "minimum time" | Dijkstra (non-negative weights) | 20 |
| "maximum number of non-overlapping …" | greedy by end; prove with an exchange argument | 21 |
| a greedy rule that "seems obvious" | stress-test it against brute force with many tries | 21 |
| "min/max/number of ways" where greedy fails | DP: state in words, recurrence over the last choice, ∞ for impossible | 22 |
| two strings compared position by position | 2-D DP over prefixes | 22 |
| subset with a capacity, each item once | 0/1 knapsack; one row, capacity loop going down | 22 |
| a familiar pattern whose inner step is the bottleneck | combine two patterns | 23 |
| stuck: no signal matches | restate → brute force → what repeats? → sort / monotone? → change viewpoint → easier version → two patterns? | 23 |

## By constraint

| The problem says n is up to | Usually means |
|---|---|
| ~10 | permutations, backtracking over orderings |
| ~20 | subsets, backtracking, bitmask DP |
| a few hundred | O(n³): three nested loops, interval DP |
| a few thousand | O(n²): all pairs, 2-D DP |
| 10⁵ to 10⁶ | sorting, hashing, two pointers, windows, heaps, BFS/DFS, 1-D DP |
| 10⁹ or more | binary search, math |

## The bugs the stress tester found most often

| Bug | Chapters | The shrunk input usually looks like |
|---|---|---|
| storing before looking up (an element pairs with itself) | 1, 9 | one element |
| an initial value of 0 instead of none / ∞ / A[0] | 3, 5, 22 | all negative, or an impossible amount |
| `<` vs `≤` | 3, 10, 14 | two equal values |
| `if` where `while` was needed | 8 | a repeat that needs two removals |
| a pointer that moves backwards | 8 | `"baab"` |
| a missing case (even palindromes, the head node, the empty prefix) | 9, 12, 13 | the smallest input of that case |
| comparing with the next instead of the previous element | 7 | a duplicate at the start |
| a binary search update that doesn't shrink the range | 11 | one element |
| recursion that doesn't shrink | 15 | the smallest input that recurses |
| recording a reference instead of a copy | 16 | the first solution |
| checking a node only against its children | 17 | three nodes |
| the wrong heap type | 18 | two elements |
| DFS for shortest paths; BFS with weights | 19, 20 | a small grid; a triangle |
| a plausible greedy key | 21 | three intervals |
| a summary that can't handle removals | 8, 23 | the maximum leaving first |
