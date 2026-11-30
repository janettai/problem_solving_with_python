# 16. Backtracking

## 1. Why This Exists

Some problems ask for *every* arrangement that satisfies a rule: all subsets that sum to a target, all ways to place eight queens so none attack each other, all valid combinations of brackets, every path through a grid that spells a word. There's no shortcut that avoids looking at the possibilities, because the output itself can be huge. What you can do is look at them systematically, without repeats, and **abandon a partial arrangement the moment it can't lead anywhere**.

That's backtracking: recursion (chapter 15) over a tree of choices. Each level of the recursion makes one choice, explores everything that follows from it, then undoes it and tries the next. It's the brute force for a whole class of problems, done well. And "done well" matters: on 7 queens, exploring blindly visited 960,800 nodes of the choice tree; with pruning, 552.

The constraint table from chapter 2 tells you when backtracking is the intended solution: n up to about 20 means O(2ⁿ) is affordable, and n up to about 10 means O(n!). When a problem says "return all…" with small n, it's asking for this chapter.

## 2. Mental Model

### A tree of decisions

Any "choose a combination" problem can be drawn as a tree. The root is "no choices made yet". Each level decides one thing. Each leaf is one complete arrangement. For subsets of `[1, 2, 3]`, each level decides whether to skip or take one element:

![The decision tree for subsets of [1, 2, 3]: at each level the next element is skipped or taken, and the eight leaves are the eight subsets](../diagrams/ch16-subsets.svg)

The path from the root to a node *is* the partial solution at that node. A backtracking algorithm walks this tree depth-first: go down one branch as far as it goes, come back, take the next branch. It never builds the tree; the tree exists only as the pattern of recursive calls.

### One path, grown and shrunk

The walk keeps a single list, the current path. Going down a branch appends a choice; coming back removes it. So at every node, the list holds exactly the choices on the way to that node:

![A single path list during combination sum: values are appended as choices are made and removed on the way back, and a copy is recorded when the remaining target reaches zero](../diagrams/ch16-path.svg)

This is the **choose, explore, un-choose** rhythm, and it's the core of every backtracking algorithm. Using one shared list (instead of making a new list at every node) saves memory and time, at the cost of one rule: when you record a complete solution, **record a copy**, because the list will keep changing.

### Pruning: don't explore dead branches

If a partial path already breaks the rules (the sum is over the target; two queens already attack each other), nothing below it can be a solution. Stop there and go back. Every branch cut off near the root removes an entire subtree. Good pruning is the difference between a backtracking solution that runs in milliseconds and one that never finishes.

## 3. The Pattern

```text
function backtrack(state):
    if state is a complete solution:
        record a copy of it
        return
    for each choice available from state:
        if the choice can't lead to a solution: skip it         prune
        make the choice                                          choose
        backtrack(the new state)                                 explore
        undo the choice                                          un-choose
```

Three design decisions, made before writing anything:

1. **What does one level decide?** (Take or skip the next element; which candidate comes next; which column the queen in this row goes in.)
2. **How do you avoid producing the same arrangement twice?** (Usually by only choosing items at or after some position, so choices come in a fixed order.)
3. **What lets you prune?** (A sum that's already too big; a square that's already attacked; a prefix that can't be completed.)

**Signals:** "all subsets / combinations / permutations", "every way to", "generate all valid", small n (up to ~20, or ~10 for orderings), a puzzle with constraints (N-queens, sudoku, word search).

## 4. Worked Problem

**Combination sum.** Given distinct positive integers (candidates) and a target, return all combinations of candidates that sum to the target. Each candidate may be used any number of times. Combinations are unordered: `[2, 2, 3]` and `[3, 2, 2]` are the same and must appear once. For candidates `[2, 3, 6, 7]` and target 7, the answer is `[2, 2, 3]` and `[7]`.

### The three decisions

1. **One level** chooses the next number to add to the combination.
2. **No repeats:** to list each combination once, generate it in non-decreasing order. Then `[2, 2, 3]` can be produced, but `[3, 2, 2]` can't. In practice: sort the candidates, and let each level choose only candidates at or after the index of the previous choice. (At or after, not strictly after, because a candidate can be reused.)
3. **Pruning:** if a candidate is larger than what's left of the target, it's useless, and so is every later candidate (they're sorted). Stop the loop.

```text
function combination_sum(candidates, target):
    sort candidates
    results ← empty list
    path ← empty list
    function explore(start, remaining):
        if remaining = 0:
            append a copy of path to results
            return
        for i from start to length of candidates − 1:
            if candidates[i] > remaining:
                stop the loop                         prune: this and every later one are too big
            append candidates[i] to path              choose
            explore(i, remaining − candidates[i])     explore (i, not i + 1: reuse allowed)
            remove the last element of path           un-choose
    explore(0, target)
    return results
```

Here's the whole tree for candidates `[2, 3, 5]` and target 8:

![The backtracking tree for combination sum with candidates 2, 3, 5 and target 8: each edge subtracts a candidate no smaller than the previous one, and the three paths reaching 0 are 2+2+2+2, 2+3+3 and 3+5](../diagrams/ch16-combo-tree.svg)

Thirteen calls. Three reach 0. The dead ends marked ✗ have a remaining target smaller than any candidate they're allowed to use, so the loop stops at once.

> **Say it out loud.** "This is backtracking: I build combinations in non-decreasing order so each appears once. At each level I try candidates from the current index onward, recurse with the remaining target, and undo the choice afterwards. I stop the loop as soon as a candidate exceeds what's left, since the candidates are sorted. I record a copy of the path whenever the remainder hits zero."

## 5. Test It

What's the oracle for an algorithm that's already a search? A *dumber* search that's obviously complete: for each candidate `c`, try every count from 0 to `target div c`, take every combination of counts (with `itertools.product`), and keep those that sum to the target. It shares nothing with the backtracking code. The agreement check compares sorted lists of sorted tuples, so order doesn't matter.

On random inputs of 1 to 4 distinct candidates from 1 to 7 and targets from 1 to 10, `combination_sum` passes 20,000 tries. Three classic mistakes fail at once:

- **Recording `path` instead of a copy.** Fails on the 1st try with candidates `[1]`, target 5. Section 9.
- **Starting every level at index 0** instead of `start`. Fails on the 3rd try. Shrinking the list and the target by hand gives candidates `[1, 2]` and target 3: the right answer is `[1, 1, 1]` and `[1, 2]`; this version also lists `[2, 1]`. Without the "non-decreasing" rule, every ordering of a combination appears.
- **Forgetting to un-choose.** Fails on the 1st try; by hand, `[1, 2]` with target 2 gives `[1, 1]` and `[1, 1, 2]` instead of `[1, 1]` and `[2]`. The leftover choices from one branch leak into the next.

## 6. What the Computer Did

The path diagram in section 2 is the start of this run. Follow the path list through the left side of the tree: `[2]`, `[2, 2]`, `[2, 2, 2]`, `[2, 2, 2, 2]` (remaining 0: record a copy). Un-choose to `[2, 2, 2]` (remaining 2): the next candidate, 3, is bigger than 2, so the loop stops. Un-choose to `[2, 2]` (remaining 4): try 3, giving `[2, 2, 3]` with remaining 1: nothing fits. Un-choose; 5 > 4, stop. Back to `[2]` (remaining 6): try 3: `[2, 3]`, remaining 3, try 3 again: `[2, 3, 3]`, remaining 0, record. And so on.

At no point does the path hold anything but the choices leading to the current node, and at no point is a combination generated out of order.

## 7. Why It Works

**Completeness and no repeats.** Every combination that sums to the target can be written in non-decreasing order in exactly one way. That ordering is a path in the tree: at each level, the next number is a candidate at or after the previous one's index. The pruning only cuts branches where a candidate exceeds the remaining target; since all candidates are positive, such a branch can never get back down to exactly 0. So every valid combination is reached, exactly once, and nothing else reaches 0.

**Cost.** Backtracking's cost is the number of nodes in the tree it explores, times the work per node. That's hard to state precisely for combination sum (it depends on the candidates), but it's exponential in general: the output alone can be exponentially large. For subsets, the tree has 2ⁿ leaves, and generating them all took 0.004 s for n = 15 and 0.21 s for n = 20 (1,048,576 subsets). That's why n ≈ 20 is the practical ceiling for "all subsets", and why pruning matters: it doesn't change the worst case, but it can cut away most of the tree in practice.

## 8. Measure

**N-queens:** place n queens on an n × n board so that no two share a row, column or diagonal. One queen per row, so each level chooses a column. Without pruning (place all n, then check), the tree has nⁿ leaves. With pruning (skip any column or diagonal already attacked, tracked in three sets: columns `c`, diagonals `r − c`, anti-diagonals `r + c`), most branches die near the top:

![A 4-queens solution with queens in columns 1, 3, 0, 2, one per row; pruning attacked columns and diagonals with three sets cuts the search for n = 7 from 960,800 nodes to 552](../diagrams/ch16-queens.svg)

| n | solutions | nodes, pruned | time, pruned | nodes, no pruning | time, no pruning |
|---|---|---|---|---|---|
| 4 | 2 | 17 | < 0.0001 s | 341 | < 0.001 s |
| 6 | 4 | 153 | 0.0001 s | 55,987 | 0.008 s |
| 7 | 40 | 552 | 0.0003 s | 960,800 | 0.144 s |
| 8 | 92 | 2,057 | 0.001 s | | |
| 10 | 724 | 35,539 | 0.018 s | | |
| 12 | 14,200 | 856,189 | 0.49 s | | |

At n = 7, pruning visits 1,740 times fewer nodes. Same answers; the difference is entirely in when the search gives up on a branch.

## 9. Break It

**Recording the path instead of a copy.** It's the most common backtracking bug in Python, and it's invisible in the pseudocode, where "record the path" sounds harmless:

![Recording the path list itself stores a reference to the same list that later shrinks back to empty, so the recorded solution becomes the empty list; recording a copy fixes it](../diagrams/ch16-alias.svg)

With candidates `[1]` and target 5, the one solution is recorded when the path is `[1, 1, 1, 1, 1]`. But `results` now holds a *reference to the path list itself* (chapter 4: names point at objects). The un-choose steps on the way back remove all five elements from that same list, and when the search finishes, `results` is `[[]]`. Every recorded solution ends up as whatever the path looks like at the end: empty. Record `list(path)` (a copy), or build a tuple.

**Un-choose must exactly undo choose.** If "choose" adds a column to three sets, "un-choose" must remove it from all three. If "choose" marks a grid cell as visited (word search), "un-choose" must unmark it. A half-undone choice makes later branches see a state that never existed. The stress tester finds these quickly because they corrupt *later* results, not the current one.

## 10. Variations

**Subsets.** Each level decides whether to take element `i`; or, equivalently, each level picks the next element to add from positions after the last one. 2ⁿ results.

**Subsets with duplicates.** For `[1, 2, 2]`, the subsets `{1, 2}` (with the first 2) and `{1, 2}` (with the second) are the same. Sort, then at each level skip a candidate equal to the previous candidate *at the same level*: the same trick as three sum's duplicate skip (chapter 7).

**Permutations.** Each level chooses any unused element; track "used" with a set or a list of booleans, and un-mark on the way back. n! results; affordable up to n ≈ 10.

**Generate valid brackets.** All strings of n pairs of balanced brackets. Each level adds `(` if fewer than n have been opened, or `)` if fewer have been closed than opened. That rule prunes every invalid prefix, so every leaf is a valid string.

**Word search.** Does a word appear in a grid of letters along adjacent cells, using each cell once? Backtrack from each cell: match one letter per level, mark the cell visited, explore the four neighbours, unmark. Prune as soon as a letter doesn't match.

**Sudoku.** Each level fills one empty cell with a digit allowed by its row, column and box (three sets per cell, like N-queens). Choosing the cell with the fewest allowed digits first prunes enormously.

## 11. Exercises

Solutions are in Appendix C.

1. **Combination sum, each candidate once.** Candidates may repeat in the input but each position can be used at most once. What changes in the recursive call, and what duplicate skip is needed?
2. **Letter combinations of a phone number.** Each digit maps to letters (2 → "abc", …). Return all strings for a digit sequence. What does one level decide?
3. **Permutations, tested.** Implement permutations by backtracking and stress-test them against `itertools.permutations` on lists of 0 to 6 elements.
4. **Palindrome partitioning.** Split a string into pieces that are all palindromes, in every possible way. What's a choice, and what prunes?
5. **Count N-queens solutions.** Implement the pruned version with three sets. Reproduce the node counts in section 8 for n = 4 to 8. Then try ordering: does trying middle columns first change the node count for "find one solution"?

## 12. Checkpoint

You should now be able to:

- Draw a problem's choices as a decision tree, with partial solutions as paths.
- Write backtracking with the choose / explore / un-choose rhythm on one shared path.
- Avoid duplicate arrangements by choosing in a fixed order (a `start` index), and duplicate values by skipping equal candidates at the same level.
- Prune branches that can't lead to a solution, and measure the difference it makes.
- Record copies of the path, and make un-choose exactly undo choose.
- Recognize backtracking problems from "all…" and small n, and estimate their cost from the size of the tree.

Add to `kit/patterns`:

```text
signal: "all subsets/combinations/permutations", "every way", small n (≤ 20, or ≤ 10 for orderings)
pattern: backtracking: choose / explore / un-choose on one path; start index for no repeats; prune early
example: combination sum, N-queens (ch 16)
```

**Next:** [17. Trees](17-trees.md): recursive structures where recursion is not just a technique but the natural way to describe every answer.
