# 22. Dynamic Programming

## 1. Why This Exists

Chapter 21 ended with a problem greedy couldn't solve: paying 6 with coins of 1, 3 and 4. Taking the largest coin first gives 4 + 1 + 1; the best answer is 3 + 3. Every choice matters, so the only safe approach is to consider every choice. Considered naively, that's backtracking (chapter 16), and it's exponential: paying 30 with those coins makes 2.5 million recursive calls.

But look at what those calls ask. "What's the fewest coins for 30?" asks about 29, 27 and 26. Those ask about 28, 26, 25, 26, 24, 23, 25, 23, 22, and so on. There are only 31 different questions (the amounts 0 to 30), asked millions of times. **Dynamic programming** (DP) answers each distinct question once, stores the answer, and looks it up afterwards. The 2.5 million calls become 31 small computations.

That's the whole idea: **recursion with memory**. What makes DP feel hard is the step before it: deciding what the questions *are*. Chapter 15 said the hard part of recursion is choosing what each call returns. In DP, that choice is called the **state**, and choosing it well is most of the work. This chapter gives a recipe for finding the state, and works through the classic problems where the recipe applies.

## 2. Mental Model

### Overlapping subproblems

A problem is a good fit for DP when its recursive solution keeps solving the **same subproblems**:

![The recursion tree for paying 6 with coins 1, 3 and 4, drawn three levels deep: the same remaining amounts, such as 2, appear in many branches, so plain recursion solves them repeatedly](../diagrams/ch22-overlap.svg)

Merge sort (chapter 15) also recurses, but its subproblems (the two halves) never overlap, so memory wouldn't help. Fibonacci and coin change recurse into the same subproblems repeatedly, so memory helps enormously. The second requirement is **optimal substructure**: the best answer to the whole problem is built from best answers to subproblems. The fewest coins for 6 is one coin plus the fewest coins for what's left.

### Three ways to write the same thing

![Three stages: plain recursion that is correct but exponential, memoized recursion that stores each answer, and a bottom-up table filled in dependency order](../diagrams/ch22-stages.svg)

1. **Recursion.** Write the recurrence as a recursive function. It's correct and usually exponential.
2. **Memoization (top-down).** Keep the recursion, but store each result in a map (or use `functools.cache`) and return the stored result when the same input comes again. One line changes, and the cost drops to (number of distinct states) × (work per state).
3. **Tabulation (bottom-up).** Fill a table of answers in an order where everything a cell needs is already filled. No recursion, so no recursion limit (memoized recursion for an amount of 5,000 raised `RecursionError` on this machine). It also makes space optimizations visible: often only the last row or two of the table are needed.

Steps 2 and 3 do the same work. Write step 1 first, always, because it's where the thinking happens, and it doubles as the oracle for testing.

## 3. The Pattern

**The DP recipe:**

1. **Define the state** in words: "`f(x)` = the fewest coins that pay exactly x". The state is whatever information a subproblem needs, and nothing more.
2. **Write the recurrence**: how `f(x)` is computed from smaller states. Usually: try every choice for the *last* (or first) step, and take the best: `f(x) = 1 + min over coins c ≤ x of f(x − c)`.
3. **Base cases**: the smallest states, with answers known directly: `f(0) = 0`. And the value for impossible states: ∞ (or "none").
4. **Order**: which states depend on which, so the table can be filled in a valid order (here, increasing x).
5. **Answer**: which state (or combination of states) is the final answer: `f(amount)`.
6. **Cost**: number of states × work per state.

**Signals:**

- "Minimum/maximum/number of ways" over choices that interact (greedy fails on small examples).
- "Can you…" over sequences of choices (reach a target sum, segment a string).
- Two sequences compared position by position (edit distance, longest common subsequence).
- A brute force that recurses and recomputes the same inputs.
- n up to a few thousand (for 2-D states) or 10⁵–10⁶ (for 1-D states).

**Common state shapes:**

| State | Example |
|---|---|
| a prefix: `f(i)` = answer for the first i elements | house robber, longest increasing subsequence, word break |
| an amount or capacity: `f(x)` | coin change, knapsack |
| two prefixes: `f(i, j)` | edit distance, longest common subsequence |
| a grid cell: `f(r, c)` | unique paths, minimum path sum |
| a range: `f(i, j)` = answer for `A[i..j]` | palindromic subsequence, burst balloons |

## 4. Worked Problem

**Coin change.** Given coin values (unlimited supply of each) and an amount, return the fewest coins that pay exactly the amount, or −1 if it can't be done. For coins `[1, 3, 4]` and amount 6, the answer is 2. The amount is up to 10⁴ and there are up to 12 coin values.

### Step 1: the recursion

Think about the **last coin** used. It's one of the coin values, say c. Before it, the coins paid exactly `amount − c`, and they must do that in the fewest coins possible (otherwise we could improve the whole). So:

```text
function fewest(x):                              fewest coins paying exactly x
    if x = 0: return 0
    best ← ∞
    for each coin c:
        if c ≤ x:
            best ← min(best, 1 + fewest(x − c))
    return best                                  ∞ means impossible
```

Correct, and exponential: 24 calls for amount 6, 2,550,408 for amount 30, because the same amounts are recomputed in different branches.

### Step 2: memoize

There are only `amount + 1` different values of x. Store each result the first time it's computed (in Python, decorate the function with `functools.cache`). Now each amount is computed once, trying each coin: O(amount × coins).

### Step 3: tabulate

`fewest(x)` depends only on smaller amounts, so fill a table from 0 upward:

```text
function coin_change(coins, amount):
    fewest ← a list of amount + 1 values, all ∞
    fewest[0] ← 0
    for x from 1 to amount:
        for each coin c:
            if c ≤ x and fewest[x − c] + 1 < fewest[x]:
                fewest[x] ← fewest[x − c] + 1
    if fewest[amount] = ∞: return −1
    return fewest[amount]
```

![The table of fewest coins for amounts 0 to 6 with coins 1, 3 and 4 is 0, 1, 2, 1, 1, 2, 2; cell 6 is one more than the minimum of cells 5, 3 and 2](../diagrams/ch22-table.svg)

O(amount × coins) time, O(amount) space.

> **Say it out loud.** "Greedy fails here, so DP. The state is the amount: fewest[x] is the fewest coins paying exactly x. The last coin is some c, so fewest[x] is one plus the minimum of fewest[x − c] over coins that fit. Base case fewest[0] = 0, impossible amounts are infinity. I fill the table from 0 up to the amount: O(amount × number of coins)."

## 5. Test It

The oracle is a backtracking search over combinations (chapter 16), which enumerates every way to pay and keeps the shortest. On random coin sets of 1 to 3 values from 1 to 7 and amounts from 0 to 15 (including amounts that can't be paid, since 1 isn't always a coin): plain recursion, memoization and the table all pass 20,000 tries.

One plausible mistake fails on the 10th try and shrinks to coins `[2]`, amount 7. Section 9.

Edge cases: amount 0 (0 coins), an amount smaller than every coin (−1), a single coin that divides the amount, and coin sets where greedy fails (the stress tester's generator produces plenty).

## 6. What the Computer Did

The table for coins `[1, 3, 4]` fills like this:

| x | candidates (1 + fewest[x − c]) | fewest[x] |
|---|---|---|
| 0 | base case | 0 |
| 1 | c=1: 1 + 0 | 1 |
| 2 | c=1: 1 + 1 | 2 |
| 3 | c=1: 1 + 2, c=3: 1 + 0 | 1 |
| 4 | c=1: 1 + 1, c=3: 1 + 1, c=4: 1 + 0 | 1 |
| 5 | c=1: 1 + 1, c=3: 1 + 2, c=4: 1 + 1 | 2 |
| 6 | c=1: 1 + 2, c=3: 1 + 1, c=4: 1 + 2 | 2 |

Each row reads only rows above it. To recover *which* coins, record for each x the coin that gave the minimum, then walk back from the amount: 6 used a 3, leaving 3, which used a 3.

## 7. Why It Works

**Correctness, by induction on x.** `fewest[0] = 0` is right. For x > 0, any way of paying x ends with some coin c, preceded by a way of paying `x − c`. The best way ending in c uses the best way of paying `x − c`, which by induction is `fewest[x − c]` (already filled, since `x − c < x`). Taking the minimum over all c covers every way of paying x. If no c leads to a payable amount, every candidate is ∞, and so is `fewest[x]`, correctly marking it impossible.

That's the general shape of every DP correctness argument: **the recurrence considers every possible last choice, and each choice is completed optimally by a smaller state.** If the recurrence misses a choice, or a smaller state doesn't capture everything the rest of the problem needs, the DP is wrong.

**Cost.** States × work per state. Here, `amount + 1` states with one step per coin: O(amount × coins). In general, count the states (the table's size) and the choices per state (the recurrence's loop).

## 8. Measure

| amount | plain recursion (calls) | table |
|---|---|---|
| 10 | 168 calls | |
| 20 | 20,736 calls | |
| 30 | 2,550,408 calls, 0.13 s | |
| 10,000 | | 0.001 s |
| 100,000 | | 0.015 s |
| 1,000,000 | | 0.15 s |

Coins `[1, 3, 4]` for the recursion; `[1, 3, 4, 7, 11]` for the table. The recursion's calls grow about 120 times for every 10 added to the amount: exponential. The table grows linearly with the amount: a million is 0.15 s.

## 9. Break It

**Treating "impossible" as 0.** A version that initializes the table with 0 instead of ∞ (so that "no way to pay" looks like "zero coins") fails on the 10th try and shrinks to coins `[2]`, amount 7:

![With coins [2], odd amounts are impossible; if impossible cells hold 0 instead of infinity, the table claims 7 can be paid with 3 coins](../diagrams/ch22-unreachable.svg)

`fewest[1]` can't be paid, but holds 0. Then `fewest[3] = fewest[1] + 1 = 1`, as if a single coin of 2 paid 3, and the error propagates: `fewest[7] = 3`. The base case and the "impossible" value are part of the recurrence, and the right "impossible" value for a minimum is ∞ (for a maximum, −∞; for a count of ways, 0, which then *is* correct). Chapter 5's lesson about initial values, again.

**The loop direction in 0/1 knapsack.** **0/1 knapsack:** items with weights and values; choose a subset with total weight at most the capacity and maximum value, each item used at most once. The state is `best[i][c]` = the best value using the first i items with capacity c. Since row i only reads row i − 1, one row can be reused, updating `best[c] ← max(best[c], best[c − w] + v)` for each item. The loop over c must run **downward**:

![In a one-row knapsack table, looping capacities upward lets an item of weight 1 be counted twice for capacity 2, while looping downward reads values from before the item was considered](../diagrams/ch22-knapsack.svg)

Looping upward reads `best[c − w]` after this item has already updated it, so the item can be used again: that's the *unbounded* knapsack (like coin change), not 0/1. The stress tester fails on the 3rd try; by hand, one item of weight 1 and value 1 with capacity 2 shows it (upward gives 2, the right answer is 1). When you compress a DP table, check that every cell still reads the version of its dependencies the recurrence intended.

## 10. Variations

Each of these is the recipe with a different state. Every one was stress-tested against a brute force on small random inputs.

**House robber.** Houses in a row with amounts; you can't take two adjacent houses. State: `best(i)` = the most from the first i houses. The last house is either skipped (`best(i − 1)`) or taken (`best(i − 2) + A[i − 1]`). Two variables suffice: O(n) time, O(1) space.

**Longest increasing subsequence.** State: `lis(i)` = the length of the longest strictly increasing subsequence *ending at* i (chapter 5's "ending here" idea). `lis(i) = 1 + max(lis(j))` over `j < i` with `A[j] < A[i]`. O(n²). (A cleverer O(n log n) version keeps, for each length, the smallest possible last element, updated with binary search.)

**Longest common subsequence.** Two strings; the longest sequence of characters appearing in both in order. State: `L(i, j)` for the first i characters of one and the first j of the other. If the last characters match, `L(i − 1, j − 1) + 1`; otherwise the better of dropping either last character. O(n × m). For `"abcde"` and `"ace"`, 3.

**Edit distance.** The fewest insertions, deletions and replacements turning one string into another. Same two-prefix state:

![The edit distance table between horse and ros: first row and column count deletions or insertions, each other cell copies the diagonal for matching letters or adds one to the smallest neighbour, and the bottom-right cell is 3](../diagrams/ch22-edit.svg)

If the last characters match, no edit: `D(i − 1, j − 1)`. Otherwise one edit plus the best of delete (`D(i − 1, j)`), insert (`D(i, j − 1)`) or replace (`D(i − 1, j − 1)`). Base cases: turning a prefix into the empty string takes as many deletions as its length. For `"horse"` → `"ros"`, 3.

**Grid paths.** The number of paths from top-left to bottom-right moving only right or down: `paths(r, c) = paths(r − 1, c) + paths(r, c − 1)`, with obstacles set to 0. Minimum path sum: the same with `min` and the cell's cost.

**Word break.** Can a string be split into dictionary words? `can(i)` = the first i characters can be split; `can(i)` is true if some `can(j)` is true and `s[j..i−1]` is a word.

## 11. Exercises

Solutions are in Appendix C.

1. **Coin change, number of ways.** Count the ways to pay an amount (order doesn't matter: 1 + 3 and 3 + 1 are the same way). *Hint: loop over coins in the outer loop, so each combination is counted once. What does the inner order do?*
2. **Climbing stairs with costs.** Each step has a cost; you may climb 1 or 2 steps at a time. Find the cheapest way to the top. State, recurrence, base cases.
3. **Longest palindromic subsequence.** Use the range state `P(i, j)` for `s[i..j]`. In what order must the table be filled? Then use it to answer chapter 12's exercise 5 (fewest deletions to make a palindrome).
4. **Partition into equal sums.** Can a list be split into two parts with equal sums? Reduce it to a 0/1 knapsack ("can a subset reach total / 2?") and use the one-row table with the downward loop.
5. **Recover the solution.** Extend edit distance to output the actual sequence of edits, by walking back through the table from the bottom-right cell.

## 12. Checkpoint

You should now be able to:

- Recognize DP problems: overlapping subproblems and optimal substructure, often after greedy fails.
- Apply the recipe: state in words, recurrence over the last choice, base cases and the "impossible" value, fill order, answer, cost.
- Move from recursion to memoization to a table, and say why the table avoids Python's recursion limit.
- Solve coin change, house robber, longest increasing subsequence, longest common subsequence, edit distance and 0/1 knapsack.
- Compress a table to one row safely, choosing the loop direction so each cell reads the right version of its dependencies.
- Test DP against a brute-force recursion or backtracking oracle.

Add to `kit/patterns`:

```text
signal: "min/max/number of ways" where greedy fails; brute-force recursion repeats inputs
pattern: DP: define the state in words; recurrence over the last choice; ∞ for impossible
example: coin change (ch 22)

signal: two strings/sequences compared position by position
pattern: 2-D DP over prefixes (i, j)
example: edit distance, LCS (ch 22)

signal: subset with a capacity, each item once
pattern: 0/1 knapsack; one-row table with the capacity loop going DOWN
example: knapsack, equal-sum partition (ch 22)
```

**Next:** [23. Solving Unfamiliar Problems](23-solving-unfamiliar-problems.md): putting everything together on problems that don't announce their pattern, under interview conditions.
