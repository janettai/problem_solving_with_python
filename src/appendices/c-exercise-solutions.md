# C. Exercise Solutions

Worked solutions to every chapter's exercises. They give the key idea, the pseudocode where it's not a small change to the chapter's, and the cost. Treat them the way the book treats every solution: implement them, and stress-test them against a brute force before trusting them, including these.

Exercises that ask you to *measure* something have no fixed answer, since your machine differs from the book's; the solutions say what shape the numbers should have.

## Chapter 1: What Problem Solving Is

**1. Pair sum, two lists.** Brute force: all pairs, O(m × n). Better: put the *smaller* list's values in a map (value → position), then scan the larger list looking up `target − B[j]`. O(m + n) time, O(min(m, n)) extra space. The map goes on the smaller side because that's the memory you pay for.

**2. Nearby duplicate.** For each value, only its *most recent* position matters: an older one is even farther away. Keep `last[value] = position`; at position j with value x, if `x` is in `last` and `j − last[x] ≤ k`, answer yes; then set `last[x] ← j`. O(n).

**3. Pair product.** For each x, the partner is `target / x`, which must be an integer, and x ≠ 0. Zero needs its own cases: if the target is 0, any pair containing a 0 works (one 0 and any other element, as long as there are two positions). If the target isn't 0, zeros can never be used. Look up `target / x` only when `x ≠ 0` and `target mod x = 0`.

**4. Count the pairs, carefully.** `[5, 5, 5]` has 3 pairs. With "count, then store", the scan adds 0, 1, 2: total 3. With the lines swapped ("store, then count"), each 5 also pairs with itself and the scan adds 1, 2, 3: total 6. The order matters exactly as in section 9.

**5. Closest pair sum.** The map can only answer "is this exact value present?", not "what's the nearest value?". Brute force: all pairs, tracking the smallest `|A[i] + A[j] − target|`, O(n²). Chapter 7 solves it in O(n log n) with sorting and two pointers.

## Chapter 2: Counting the Cost

**1.** (a) O(n²): n iterations of an O(n) `max`. (b) O(n log n): the sort, then n searches of O(log n). (c) O(n log n). (d) O(n³).

**2.** (a) O(2ⁿ) or even O(n × 2ⁿ) is fine: try every team. (b) O(n²). (c) O(n log n) or O(n). (d) O(log n) or a formula: anything that touches each value is impossible.

**3.** Worst case O(n²), when all values are distinct: n distinct values, each counted with an O(n) scan. Fix: count everything once with a map (or `Counter`), then take the value with the largest count: O(n).

**4.** The ratios should be about 4 for the all-pairs version and a little over 2 for the other two. The all-pairs version passes one second somewhere in the low tens of thousands; the set version doesn't until tens of millions.

**5.** With `pop(0)`: O(n²) in total, each pop shifting the remaining list. With a `deque`: O(n). At n = 100,000, expect the list version to take a large fraction of a second or more and the deque version a few milliseconds (chapter 2 measured 0.57 s against 0.0015 s for draining 100,000 items).

## Chapter 3: Testing Your Own Solutions

**1.** Your tester should report a failure within the first few tries and shrink it to a one-element list such as `[1]` with target 2 (the element pairs with itself).

**2.** Mirror the second-largest solution: track `first` (smallest) and `second` (smallest value strictly greater than `first`), both starting at "none". The checklist cases that matter: all equal (no answer), duplicates of the minimum (`[1, 1, 2]` → 2), and all positive values (a version starting at 0 fails, the mirror of the chapter's bug).

**3.** `[0, 0]` (or any two equal adjacent values): it's sorted in non-decreasing order, but `A[i] < A[i + 1]` fails, so the `<` version says "not sorted".

**4.** The broken version fails only when an element pairs with itself, which needs `target = 2x` for some x that appears once. A generator that always picks an *odd* target can never produce that (2x is even), so it never fails. Like the large-value generator, it can't produce the bug's trigger.

**5.** Valid if: both found nothing, or the fast answer `(i, j)` has `i < j` and `A[i] + A[j] = target` and the brute force also found something. With equality instead, false failures appear whenever several pairs work; chapter 1 measured 322 different-but-valid answers in 2,000 random lists of eight numbers, so expect roughly one in six tries to "fail".

## Chapter 4: From Pseudocode to Python

**1.** Straight translations; your stress tests should pass. Typical slips: `range(1, n)` written as `range(n)` in `has_duplicate_sorted`, and starting `first`/`second` at 0 instead of `None`.

**2.** At `i = 0`, it compares `A[0] < A[−1]`, the first element with the *last*. On `[0, 1]` it reports "not sorted" (0 < 1). The shrunk input is a two-element sorted list whose first element is smaller than its last.

**3.** Every row has a 1 in column 2: `[[0, 0, 1], [0, 0, 1], [0, 0, 1]]`, because all three rows are the same list.

**4.** They differ exactly when the result is negative and not exact: when a and b have opposite signs and b doesn't divide a. `//` rounds down (toward −∞), `int(a / b)` rounds toward 0. (For very large integers, `a / b` also loses precision, a second difference.)

**5.** Push negated numbers and negate when popping. For values that aren't numbers, push tuples `(−priority, counter, item)`, or wrap items in a class that reverses comparison. Negation only works for numbers.

## Chapter 5: One Pass and Running State

**1.** Minimum subarray sum: Kadane with `min` instead of `max`. Circular maximum: the larger of (the normal maximum) and (total − minimum subarray sum), *except* when every number is negative: then the "minimum subarray" is the whole list, total − minimum is 0 (an empty subarray), and the answer must be the normal maximum.

**2.** Carry `start` (start of the current run) alongside `cur`; when `cur` restarts at i, set `start ← i`. When `best` improves, record `(start, i)`. Validity check: the range's sum equals the oracle's best.

**3.** `hold` = best profit while holding a share, `free` = best while not. Start `hold ← −price[0]`, `free ← 0`. For each price p: `free ← max(free, hold + p − fee)`, `hold ← max(hold, free − p)` (using the old `free` is also correct here). Answer: `free`.

**4.** A fixed window: keep the sum of the current k elements; slide by adding the entering element and subtracting the leaving one. Track the largest sum; divide by k at the end.

**5.** Left pass: `left[i]` = product of everything before i. Right pass with a running product from the right, multiplying it into `left[i]`. O(n), and O(1) extra besides the output.

## Chapter 6: Hashing: Remember What You've Seen

**1.** Without multiplicity: put one list in a set, scan the other, output each common value once (track what you've output). With multiplicity: count the first list in a map; for each value in the second list with a positive count, output it and decrement.

**2.** Record the start when a run's length beats `best`. On ties, the problem should say which to return (first found, smallest start); by default, keep the first and only replace on strictly longer runs. Since sets have no order, "first found" isn't stable across runs; prefer "smallest start" and compare starts on ties.

**3.** Map pattern letter → word *and* word → pattern letter. With only the first map, `"ab"` and `"dog dog"` wrongly pass (a and b both map to "dog"). The smallest failing input for the single-map version is a two-letter pattern with two different letters and two equal words.

**4.** Key: the sorted tuple of the word's letter counts, ignoring which letters: `"aab"` → (1, 2), `"ccd"` → (1, 2). Two words share it exactly when their count multisets are equal, which is the grouping rule.

**5.** Zero sum: count how many times each value has been seen; at x, add `count[−x]`, then record x. Multiple of m: key = `x mod m`; at x with remainder r, add `count[(m − r) mod m]`, then record r. O(n).

## Chapter 7: Two Pointers

**1.** Sort. When `A[lo] + A[hi] < target`, every pair `(lo, j)` with `lo < j ≤ hi` also works (smaller partners), so add `hi − lo` and move `lo` right; otherwise move `hi` left. O(n log n), or O(n) if already sorted.

**2.** The largest squares are at the ends (most negative or most positive). Two pointers at the ends; repeatedly take the larger square, writing the output from the back.

**3.** As `three_sum`, but track the triple with the smallest `|sum − target|`, moving `lo` right when the sum is too small and `hi` left when too big. Validity check: the returned triple's distance equals the oracle's best distance.

**4.** Two outer loops (i, then j > i), then two pointers: O(n³). Skip duplicates for i (against i − 1), for j (against j − 1, only when `j > i + 1`), and for lo after each match.

**5.** Compare `A[r]` with `A[w − 2]`, not `A[w − 1]`: keep the element if it differs from the element two places back in the *kept* prefix. The obvious wrong version compares with `A[r − 2]` (the input position, which earlier writes may have overwritten). The stress tester (sorted inputs only) shrinks its failure to `[1, 1, 1, 2, 2]`: it returns `[1, 1, 2]` instead of `[1, 1, 2, 2]`, because by the time it compares `A[4]` with `A[2]`, that cell has been overwritten with a 2.

## Chapter 8: Sliding Window

**1.** Fixed window of k with a running sum; track the largest sum; divide by k once at the end.

**2.** A window of length `len(s)` over `t` with a 26-count array. Keep a counter `matches` = the number of letters whose window count equals the target count; each slide changes two letters' counts, so update `matches` for just those two. The answer is yes when `matches = 26`.

**3.** "At most two distinct fruit types in the window": summary = counts of each type in the window plus the number of types. The standard longest-window template.

**4.** With non-negative values, it passes. With negatives, it fails; your shrunk input should resemble `[−1, 4, 4]` with target 8 (a negative prefix that's never dropped).

**5.** `count_at_most(k)` counts windows by adding `right − left + 1` for each `right` after shrinking to at most k distinct. Exactly k is `count_at_most(k) − count_at_most(k − 1)`.

## Chapter 9: Prefix Sums

**1.** Compute the total. Scan with `left` = sum before i; i is a pivot if `left = total − left − A[i]`. Add `A[i]` to `left` and continue.

**2.** Map from prefix sum to the *first* position it appeared, starting with `{0: −1}`. At position j with prefix p, if `p − k` is in the map, the candidate length is `j − first[p − k]`. Only record p if it's not already there (keep the first).

**3.** Two keys: parity 0 and parity 1, starting with even seen once. At each position, the number of subarrays ending here with odd sum is the count of earlier prefixes with the *opposite* parity.

**4.** For each trip, add the passengers at `from` and subtract them at `to` in a difference array over positions. The running sum is the load at each position; the trips work if it never exceeds the capacity.

**5.** Build the 2-D prefix sums once. For the cell in row i and column j, clip the square to the grid, `r1 = max(0, i − r)`, `r2 = min(rows − 1, i + r)` and the same for columns, then use the four-corner formula. O(rows × columns).

## Chapter 10: Sorting as a Tool

**1.** Sort by start; for half-open meetings, meeting i overlaps the next if `next.start < this.end`. If no neighbours overlap, yes.

**2.** Pointers i and j. The intersection of `A[i]` and `B[j]` is from the later start to the earlier end, if non-empty. Then advance whichever interval ends first. O(m + n).

**3.** Key: `(−height, name)`. Two-pass: sort by name, then by height descending (stable). They should agree on every input.

**4.** Sorting the n pairs costs O(n log n) comparisons, each comparing signatures of length up to k: O(n k log n) plus O(n k log k) to build signatures. The hash version is O(n k log k) (or O(n k) with count keys). Both fine; hashing is faster.

**5.** Change the oracle's marking so touching endpoints don't connect (mark only the open interior at double resolution), then change the overlap test to `s < last end`. Both should agree.

## Chapter 11: Binary Search

**1.** `first_true(0, n, i ↦ A[i] ≥ x)`. That's `bisect_left`.

**2.** `bisect_right(A, b) − bisect_left(A, a)`, i.e. `first_true(0, n, i ↦ A[i] > b) − first_true(0, n, i ↦ A[i] ≥ a)`. One edge case: if `a > b` the range is empty, but the formula can go negative (the stress tester shrinks it to `[4]` with `a = 6`, `b = 3`, giving −1). Return 0 when `a > b`, or take `max(0, …)`.

**3.** `ok(i) = A[i] > A[i + 1]` on positions 0 to n − 2, with position n − 1 as the sentinel (true). `ok` isn't monotone (a list can rise and fall several times), but the search doesn't need it to be: it only keeps the invariant that `ok(lo − 1)` is false (or lo = 0) and `ok(hi)` is true. If `A[mid] < A[mid + 1]`, a peak exists to the right; otherwise at mid or to the left. Where it stops, the list rises into position lo and falls after it, so lo is a peak, though not necessarily the first one.

**4.** Range: 1 to `max(A)`. Check: `sum(ceil(A[i] / d)) ≤ threshold`. Monotone because each `ceil(A[i] / d)` can only decrease as d grows.

**5.** When `hi = lo + 1`, rounding up gives `mid = hi`. If `ok(mid)` is true, `hi ← mid` changes nothing: an infinite loop. And `ok(hi)` is always true (that's the invariant), so once the range reaches two positions the loop never ends unless the previous step jumped `lo` all the way to `hi`. (On a list search with the sentinel `hi = n`, `mid` can even equal n and read past the end.) The smallest input is any one-element list: lo = 0, hi = 1, mid = 1, and it loops whatever the target. The empty list stops at once; `[1, 2]` loops when searching for 2 but not for 9 (the first step sets lo = 2). Rounding up pairs only with the opposite updates, `lo ← mid` and `hi ← mid − 1`.

## Chapter 12: Strings

**1.** For each of the 2n − 1 centres, expand; each successful expansion step is one more palindrome. Count them. O(n²). `"aaa"` gives 6.

**2.** Count letters. Every pair contributes 2 (`count div 2 × 2` per letter); if any letter has an odd count, add 1 for the middle.

**3.** `len(s) = len(t)` and t is a substring of `s + s`. With Python's `in`, effectively O(n).

**4.** Your implementation should agree with `find` everywhere, including the empty pattern (position 0) and patterns longer than the text (−1).

**5.** Brute force: try deleting every subset of characters, smallest first, until the rest is a palindrome: exponential. Chapter 22's exercise 3 gives the O(n²) DP.

## Chapter 13: Linked Lists

**1.** `reverse(head)`: if the list has 0 or 1 nodes, return head; otherwise `new_head ← reverse(head.next)`, then `head.next.next ← head`, `head.next ← none`, return `new_head`. O(n) extra space on the call stack; Python's limit stops it at around 1,000 nodes.

**2.** Dummy node; walk to the node before position `left`; then reverse the next `right − left + 1` nodes by repeatedly moving the node after the current one to the front of the reversed section. The dummy makes `left = 1` work without a special case.

**3.** With a dummy: `prev ← dummy`; while `prev.next` exists, if its value is v, skip it (`prev.next ← prev.next.next`), else advance. Without a dummy, leading nodes with value v (including a list made entirely of v) need a separate loop first.

**4.** Walk both lists with a carry; each step adds the digits and the carry, creates a node with `sum mod 10`, and carries `sum div 10`. After both lists end, add a final node if the carry is 1.

**5.** After slow and fast meet, keep one still and step the other around the cycle, counting, until they meet again.

## Chapter 14: Stacks and Queues

**1.** Iterate i from 0 to 2n − 1, using index `i mod n`, with the usual monotonic stack; only push indices during the first pass.

**2.** Scan left to right with a stack of (price, span). For each new price, pop every entry with price ≤ today's and add their spans; push (today, span). The stack decreases from bottom to top.

**3.** Push each letter; if it equals the top, pop instead. The stack is the answer.

**4.** Same structure with the comparisons flipped: pop from the back while the back is ≥ the new element; the front is the minimum. Expiring indices is unchanged.

**5.** Stack: when a bar is higher than the top, pop the top as the "bottom" of a pool bounded by the new bar and the bar below it. Two pointers: move the side with the lower max inward, adding `max on that side − height` at each step. Both O(n).

## Chapter 15: Recursion

**1.** First-vs-rest: depth n, fails around n = 1,000 in Python (certainly at 5,000). Halves: depth log₂ n, about 13 for 5,000: fine.

**2.** `reverse(s) = reverse(s[1:]) + s[0]`. Each level slices and concatenates O(n) characters, so O(n²) in total, and depth n.

**3.** The merge-sort count should agree with the brute force on every random list.

**4.** `subsets([]) = [[]]`; `subsets([x] + rest)` = the subsets of rest, plus each of them with x added. 2ⁿ subsets, so at least O(2ⁿ) time.

**5.** 2T(n/2) + O(1) = O(n) (the tree has about 2n nodes, each O(1)). T(n/2) + O(n) = O(n) (n + n/2 + n/4 + … < 2n). 2T(n − 1) + O(1) = O(2ⁿ) (each level doubles).

## Chapter 16: Backtracking

**1.** Sort; recurse with `i + 1` (each position once) instead of `i`; and skip `candidates[i]` if `i > start` and it equals `candidates[i − 1]`, so equal values at the same level don't produce duplicate combinations.

**2.** One level per digit; it chooses one of that digit's letters. Results: the product of the letter counts.

**3.** A "used" list of booleans; each level chooses any unused element, marks it, recurses, unmarks. Should agree with `itertools.permutations` on every list.

**4.** A level chooses where the next piece ends: try every end j ≥ start; prune any `s[start..j]` that isn't a palindrome. Record when start reaches the end.

**5.** Counts should match: n = 4: 17 nodes; 5: 54; 6: 153; 7: 552; 8: 2,057 (counting the root and every placement, with columns tried left to right). Middle-first ordering doesn't change the count for finding all solutions, but it usually finds the *first* one sooner. Measured nodes to the first solution, left-to-right vs middle-first: n = 6: 32 vs 26; n = 8: 114 vs 15; n = 10: 103 vs 25; n = 12: 262 vs 18. Not always: at n = 7 it's 10 vs 16, and at n = 5 both take 6.

## Chapter 17: Trees

**1.** Return the height, or −1 as "already unbalanced". At each node: if either child returned −1 or their heights differ by more than 1, return −1; else return 1 + max. Balanced if the root's result isn't −1.

**2.** Swap children at every node. Preorder and postorder both work; inorder also works if you're careful (after swapping, the "right" subtree to visit is the original left).

**3.** Level order: record the last node of each level. Preorder visiting right before left: record the first node seen at each new depth.

**4.** Down: pass the maximum value on the path so far; a node is good if its value is at least that maximum.

**5.** Push left children to a stack until none; pop, visit, then move to the right child; repeat. Use it to check that values come out strictly increasing.

## Chapter 18: Heaps and Priority Queues

**1.** A max-heap of size k (negated values): evict the largest of the k smallest.

**2.** Keep a min-heap of size k. `add(x)`: push x, pop if size exceeds k, return the minimum. O(log k) per add.

**3.** Push negated weights. While two or more stones: pop the two largest; if they differ, push the difference. Return the remaining stone or 0.

**4.** Count letters; impossible if any count exceeds `(n + 1) div 2`. Otherwise repeatedly pop the most frequent letter from a max-heap, place it, and hold it out for one step (push it back after placing the next letter) so it isn't placed twice in a row.

**5.** Sift up: while the node is smaller than its parent at `(i − 1) div 2`, swap. Sift down: while a child at `2i + 1` or `2i + 2` is smaller, swap with the smaller child. A random sequence of pushes and pops should produce the same popped values as `heapq`.

## Chapter 19: Graphs: BFS and DFS

**1.** Iterative DFS from the start cell over cells with the original colour, recolouring as you go. If the new colour equals the old one, return immediately: otherwise recoloured cells still "match" and the search loops (or, with a visited set, does useless work).

**2.** Record `parent[v] = u` when v is discovered; walk back from the target to the start, then reverse.

**3.** Put every rotten orange in the queue at time 0; BFS; the answer is the largest time assigned, or −1 if any fresh orange remains. A minute-by-minute simulation is a good oracle.

**4.** A tree on n vertices has exactly n − 1 edges and is connected. Check the edge count first; then check connectivity with one BFS/DFS (or union-find: no edge joins two already-connected vertices).

**5.** BFS over squares with the eight knight offsets. On an 8 × 8 board, corner to opposite corner takes 6 moves.

## Chapter 20: Ordering and Connectivity

**1.** For each pair of adjacent words, the first position where they differ gives an edge (letter in the first word → letter in the second). Topologically sort the letters. Impossible inputs: a cycle, or a word followed by its own proper prefix (`"abc"` before `"ab"`).

**2.** Union-find: start with n groups; each union that joins two different roots decreases the count by one. O(α(n)) per edge, against O(V + E) per edge for rerunning DFS.

**3.** Same as `dijkstra` with edges added in one direction only. Bellman–Ford (directed) is the oracle.

**4.** Maximize the product of probabilities: use a max-heap on probability, and relax with `p[u] × prob(u, v)`. It's correct because probabilities are at most 1, so extending a path can only lower its probability, the same property non-negative weights give ordinary Dijkstra (equivalently, run Dijkstra on weights `−log p ≥ 0`).

**5.** Union in a chain, `union(i, i + 1)` with the new element always made the root, builds a path of length n, so each `find` from the far end is O(n). With compression and union by size, the same sequence stays shallow. Measured on the book's machine at n = 10⁵ (the n − 1 chain unions, then 1,000 finds from the far end): 0.93 s without the tricks, 0.012 s with them, and the gap grows with the number of finds.

## Chapter 21: Greedy Algorithms

**1.** The answer is n minus the maximum number of non-overlapping intervals (the worked problem). Equivalently: sort by end, keep greedily, count the ones you skip.

**2.** Track `current_end` (farthest reach with the jumps so far) and `farthest` (reach with one more jump). Scan i; update `farthest`; when i reaches `current_end`, take a jump: `jumps + 1`, `current_end ← farthest`.

**3.** Record each letter's last position. Scan, extending the current piece's end to the last position of each letter seen; when i reaches the end, close the piece.

**4.** Sort people by `cost_A − cost_B`; send the first n to A and the rest to B. The exchange argument: swapping a person sent to A with one sent to B can't lower the cost if the A-person has the smaller difference.

**5.** A search over coin sets containing 1 and amounts confirms {1, 3, 4} with amount 6 is the smallest failure (smallest amount, then smallest largest coin).

## Chapter 22: Dynamic Programming

**1.** `ways[0] = 1`; for each coin c (outer loop), for x from c to the amount (inner loop): `ways[x] += ways[x − c]`. Coins in the outer loop count each combination once. Swapping the loops counts ordered sequences (1 + 3 and 3 + 1 separately): with coins {1, 3} and amount 4, the swapped version gives 3 (1+1+1+1, 1+3, 3+1) instead of 2.

**2.** `cost_to[i]` = cheapest way to stand on step i: `cost_to[i] = cost[i] + min(cost_to[i − 1], cost_to[i − 2])`, with base cases for steps 0 and 1; the top is reached from either of the last two steps.

**3.** `P(i, j)` = longest palindromic subsequence of `s[i..j]`: `P(i, i) = 1`; if `s[i] = s[j]`, `P(i, j) = P(i + 1, j − 1) + 2`; else `max(P(i + 1, j), P(i, j − 1))`. Fill by increasing length (or i from n − 1 down, j from i up). Fewest deletions for a palindrome: `n − P(0, n − 1)`.

**4.** If the total is odd, no. Otherwise "can a subset reach total / 2?": a boolean one-row table, `can[0] = true`; for each value v, for c from target down to v: `can[c] ← can[c] or can[c − v]`. The downward loop uses each value once.

**5.** From `(n, m)`, step back: if the letters match, go diagonal (no edit); otherwise go to whichever of up (delete), left (insert) or diagonal (replace) gave the minimum, recording the edit. Reverse the recorded edits.

## Chapter 23: Solving Unfamiliar Problems

**1.** (a) Greedy BFS-by-levels (chapter 21, exercise 2). (b) Sliding window with counts (chapter 8). (c) BFS/DFS per island, recording each island's shape relative to its first cell, in a set (chapters 19 and 6). (d) Prefix sums plus a monotonic deque of prefix minima over the last k positions (chapters 9 and 14).

**2.** With negatives, a window's sum isn't monotone, so `left` can't be moved safely. Use prefix sums: for each j, the longest subarray ending at j with sum ≤ S starts at the earliest i with `P[i] ≥ P[j + 1] − S`. Keep the prefix *maxima* (a non-decreasing sequence of candidates) and binary search it: O(n log n).

**3.** No fixed answer. Compare where your time went with the 45-minute budget, and add what you learned to your table.

**4.** Your own words; the point is that next time, the signal triggers the pattern.

**5.** No. For shortest windows, the window must shrink as far as possible at each step to find the minimum; moving `left` only one step per new element misses shorter windows. The stress tester fails on the 3rd try with `[0, 4, 3, 6]` and target 13: the shortest is 3 (`[4, 3, 6]`), and the `if` version reports 4.
