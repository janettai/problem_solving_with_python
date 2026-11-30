# 4. From Pseudocode to Python

## 1. Why This Exists

This book gives you algorithms as pseudocode and leaves the Python to you. That's the right division of labour: the hard part of a problem is the algorithm, and translating a correct algorithm should be mechanical. But "mechanical" only holds if you know, for every pseudocode operation, which Python tool does it, what that tool costs, and where the translation can quietly go wrong.

Translation bugs are real bugs. An inclusive loop bound written as Python's exclusive `range` skips the last element. A grid built the short way shares one row between every index. An index of `i − 1` at `i = 0` doesn't raise an error in Python; it reads the last element. None of these show up in the pseudocode, and all of them show up in the stress tester, usually as a confusing failure on a tiny input.

This chapter is the reference for that translation: the table you'll keep open while you implement the rest of the book, the Python tools worth knowing well, and the traps.

## 2. Mental Model

### Pseudocode says what; Python says how

Every line of pseudocode in this book describes an operation: assign, compare, loop over a range, look up a key, sort by something. Each one has a direct Python equivalent, usually one line. The translation adds no ideas; if you find yourself inventing logic while translating, either the pseudocode is unclear or you've drifted from it.

So translate **line by line**, keeping the same variable names and the same structure. It's tempting to "improve" the code as you go, compressing three lines into a clever one-liner. Don't, at least not the first time. Line-by-line translation is easy to check against the pseudocode, and when the stress tester finds a failure, you want to know whether the algorithm or the translation is at fault.

### Names point at objects

One fact about Python explains most of the traps. A variable doesn't *contain* a list; it *refers to* one. Two variables can refer to the same list, and a change made through one is visible through the other. The same is true of list elements: a list of lists is a list of references to other lists.

Pseudocode usually treats "a row" or "a copy" as a value of its own. In Python, you have to make the copy explicitly. Section 9 shows the trap this creates.

## 3. The Pattern

### The translation table

| Pseudocode | Python | Notes |
|---|---|---|
| `x ← e` | `x = e` | assignment |
| `a = b`, `a ≠ b` | `a == b`, `a != b` | comparison, never assignment |
| `and`, `or`, `not` | `and`, `or`, `not` | |
| `none` | `None` | test with `is None` |
| `n ← length of A` | `n = len(A)` | O(1) |
| `for i from 0 to n − 1` | `for i in range(n)` | `range` excludes its end |
| `for i from a to b` | `for i in range(a, b + 1)` | note the `+ 1` |
| `for i from n − 1 down to 0` | `for i in range(n - 1, -1, -1)` | stop is −1, not 0 |
| `for each x in A` | `for x in A` | |
| `for each (i, x) in A` | `for i, x in enumerate(A)` | index and value |
| `for each (x, y) in A and B together` | `for x, y in zip(A, B)` | stops at the shorter |
| `while c` | `while c:` | |
| `return (i, j)` | `return (i, j)` | a tuple |
| `a mod b`, `a div b` | `a % b`, `a // b` | `//` rounds *down*: `-7 // 2` is −4 |
| `∞`, `−∞` | `math.inf`, `-math.inf` | compares with any number |
| `swap a and b` | `a, b = b, a` | |
| `A sorted in increasing order` | `sorted(A)` | a new list; `A.sort()` sorts in place |
| `sort A by key` | `A.sort(key=...)` | stable: ties keep their order |
| `empty map` | `{}` or `dict()` | |
| `m[k] ← v`, `k is in m` | `m[k] = v`, `k in m` | O(1) average |
| `m[k], or 0 if absent` | `m.get(k, 0)` | or use a `defaultdict` / `Counter` |
| `empty set`, `add x to s` | `set()`, `s.add(x)` | `{}` is an empty *dict*, not a set |
| `empty list`, `append x to L` | `[]`, `L.append(x)` | |
| `an n × m grid of 0` | `[[0] * m for _ in range(n)]` | not `[[0] * m] * n` (section 9) |
| `the last element of A` | `A[-1]` | |
| `A[i..j]` (a piece of A) | `A[i:j + 1]` | a copy: O(length) |

The two rows that cause the most bugs are the `range` rows. Pseudocode in this book always includes both ends ("from 2 to 5" means 2, 3, 4 and 5). Python's `range` includes its start and *excludes* its stop:

![Pseudocode loops include both ends; Python's range excludes its stop value, so from a to b becomes range(a, b + 1), from 0 to n - 1 becomes range(n), and counting down to 0 needs a stop of -1](../diagrams/ch04-range.svg)

The book chose inclusive bounds because they say what they mean: "from 0 to n − 1" is exactly the valid indices of a list of length n. The cost is a `+ 1` whenever a pseudocode bound isn't of the form "to n − 1".

### The toolbox

Most of the data structures the rest of the book uses already exist in Python's standard library. These are the ones to know well:

![Twelve pseudocode structures and their Python tools: map is dict, set is set, counts are Counter, default maps are defaultdict, queues are deque, stacks are lists, priority queues are heapq, sorted search is bisect, memoization is functools.cache, infinity is math.inf, combinations come from itertools, and sorting by a key uses sorted with key](../diagrams/ch04-toolbox.svg)

A few notes on each, with the chapter where it becomes central:

- **`dict`** is the map. Lookups, stores and membership are O(1) on average. Since Python 3.7, iterating a `dict` visits keys in the order they were first inserted, which is occasionally useful and never something to rely on in an algorithm that doesn't need it. Chapter 6.
- **`set`** is the set: `add`, `in` and `remove` in O(1) average. `set(A)` builds one from a list in O(n).
- **`Counter`** (from `collections`) counts: `Counter(A)` maps each value to how many times it appears, and a missing key reads as 0. It's a `dict` underneath.
- **`defaultdict`** (from `collections`) is a `dict` that creates a default value for a missing key on first access: `defaultdict(int)` for counts, `defaultdict(list)` for grouping. This is what "or 0 if absent" usually becomes.
- **`deque`** (from `collections`) is the queue: `append`, `appendleft`, `pop` and `popleft` are all O(1). Use it whenever the pseudocode takes from the front. Chapters 14 and 19.
- **A list** is the stack: `append` pushes, `pop` pops from the end, `A[-1]` peeks. Chapter 14.
- **`heapq`** turns a list into a **min-heap**: `heappush` and `heappop` in O(log n), and the smallest element is always at index 0. There's no max-heap; push negated values instead. Chapter 18.
- **`bisect`** does binary search on a sorted list: `bisect_left(A, x)` returns the first position where `x` could be inserted keeping `A` sorted. Chapter 11.
- **`functools.cache`** remembers a function's results: decorate a recursive function with it and each distinct input is computed once. Chapter 22.
- **`itertools`**: `combinations`, `permutations` and `product` generate the possibilities a brute force tries; `accumulate` gives running totals. Useful for brute forces and oracles.

## 4. Worked Problem

**Translate chapter 1's `count_pairs`.** Here's the pseudocode again:

```text
function count_pairs(A, target):
    count ← empty map                  number → how many times seen so far
    pairs ← 0
    for each x in A:
        pairs ← pairs + (count[target − x], or 0 if absent)
        count[x] ← (count[x], or 0 if absent) + 1
    return pairs
```

Line by line:

| Pseudocode line | Python |
|---|---|
| `function count_pairs(A, target):` | a `def` with the same two parameters |
| `count ← empty map` | an empty `dict` (or a `Counter`, which reads missing keys as 0) |
| `pairs ← 0` | an integer variable |
| `for each x in A:` | a `for` loop over `A` |
| `pairs ← pairs + (count[target − x], or 0 if absent)` | add `count.get(target - x, 0)` |
| `count[x] ← (count[x], or 0 if absent) + 1` | `count[x] = count.get(x, 0) + 1`, or `count[x] += 1` with a `Counter` |
| `return pairs` | `return pairs` |

Seven lines of pseudocode, seven lines of Python. Write it, then test it with your stress tester against a brute force that tries every pair `i < j` (with `itertools.combinations`, if you like). That's the workflow for every algorithm in the book.

Two choices along the way are worth noticing. First, `Counter` versus `dict.get`: both are correct, and the `Counter` version reads more like the pseudocode. Second, the order of the two lines in the loop matters, exactly as it did in chapter 1: counting before storing means `x` is never paired with itself. A translation that swaps them "because it looks tidier" is a different algorithm.

## 5. Test It

Before running the stress tester, read your translation against the pseudocode with this checklist. Each item is a bug that appears regularly in translations of this book's pseudocode:

1. **Every inclusive bound** has its `+ 1` (or is `range(n)` for "0 to n − 1").
2. **Every downward loop** stops at −1 to include 0.
3. **Every `=` in a condition** became `==`.
4. **Every "or 0 if absent"** became `.get(k, 0)`, a `defaultdict` or a `Counter`, not a plain `m[k]`, which raises `KeyError` for a missing key.
5. **Every division** is the one you meant: `//` for integer division (rounding down, including for negatives), `/` for exact division (always produces a float).
6. **Every grid** is built with a new row per index.
7. **Every `A[i − 1]` and `A[i + 1]`** is guarded at the ends of the list.
8. **No list is modified while a loop is iterating over it.**

Then run the stress tester. If it finds a failure, trace the shrunk input through the *pseudocode* by hand first. If the pseudocode gives the right answer and your Python doesn't, the bug is in the translation.

## 6. What the Computer Did

Some Python behaviours differ from what the pseudocode assumes, and they're worth seeing once, measured:

- **Integers never overflow.** `2 ** 100` is exactly 1267650600228229401496703205376. Python integers grow as needed, so you never have to worry about overflow the way C++ or Java programmers do. (Large integers are slower, but problems in this book rarely produce them.)
- **`//` rounds toward negative infinity.** `7 // 2` is 3, but `-7 // 2` is −4, while `int(-7 / 2)` is −3. And `-7 % 3` is 2, not −1. When negative numbers are divided, check which rounding the algorithm needs.
- **Sorting is stable.** Sorting `[("b", 2), ("a", 2), ("c", 1)]` by the number gives `[("c", 1), ("b", 2), ("a", 2)]`: the two entries with 2 stay in their original order. Chapter 10 uses this to sort by several keys.
- **Tuples compare element by element.** `(2, "a") < (2, "b") < (3, "a")`. That makes tuples useful as sort keys and as heap entries: the heap orders by the first element and breaks ties with the second.
- **The recursion limit is 1,000.** On this machine, a function that calls itself 990 deep worked, and 1,000 deep raised `RecursionError`. Recursive algorithms on inputs of 10⁵ need either an iterative version or a raised limit (`sys.setrecursionlimit`), which has its own risks. Chapter 15 discusses both.

### Built-ins are faster than hand-written loops

Python's built-in functions run in C, so they're faster than the same loop written in Python. Over a million random integers:

| Task | built-in | hand-written loop |
|---|---|---|
| total | `sum(A)`: 0.0034 s | 0.0086 s |
| count each value | `Counter(A)`: 0.020 s | `dict.get` loop: 0.028 s; `defaultdict` loop: 0.029 s |
| sort | `sorted(A)`: 0.070 s | |

The differences are constant factors: 1.4 to 2.5 times here. They never change the big-O, so they never rescue a wrong algorithm. But when the algorithm is already right, using the built-in is free speed and shorter code.

## 7. Why It Works

Why does stable sorting let you sort by several keys? Suppose you want people sorted by age, and people of the same age sorted by name. Sort by name first, then sort by age. The second sort puts everyone in age order, and because it's stable, people of equal age stay in the order the first sort left them: by name. (A single sort with the tuple `(age, name)` as the key does the same thing in one pass, using tuple comparison.)

Why is `{}` an empty dict and not an empty set? Because dicts came first in Python's history and took the brace syntax. `set()` is the only way to write an empty set. It's a small thing that causes real bugs: `seen = {}` followed by `seen.add(x)` raises an error, which at least fails loudly.

Why must you not modify a list while iterating over it? A `for` loop over a list walks an index forward. Removing an element shifts everything after it one position left, so the loop skips the element that moved into the current position. Removing the even numbers from `[2, 4, 6, 8]` that way leaves `[4, 8]`: each removal makes the loop skip the next element. Build a new list instead, or iterate over a copy.

## 8. Measure

A translation should keep the algorithm's big-O. The most common way to lose it is to replace an O(1) pseudocode operation with an O(n) Python one:

| Pseudocode | Correct Python | O(n) mistake |
|---|---|---|
| `x is in seen` (a set) | `x in seen` with `seen` a `set` | `seen` built as a list |
| take from the front of a queue | `deque.popleft()` | `list.pop(0)` |
| `A[i..j]` read once | a slice | slicing inside a loop that runs n times |
| `count[x], or 0 if absent` | `dict.get` | `A.count(x)`, which scans the list |
| append to a string being built | collect pieces, `"".join` at the end | `s = s + piece` in a loop (chapter 2) |

Chapter 2 measured the first two: at a million elements, a list lookup took about 4,400 µs against 0.015 µs for a set, and draining 200,000 elements with `pop(0)` took 2.3 s against 0.003 s with a `deque`. When a translated solution is unexpectedly slow, check this table before doubting the algorithm.

## 9. Break It

Three traps that pass the pseudocode check and fail at runtime.

**The shared-row grid.** `[[0] * 3] * 3` looks like a 3 × 3 grid of zeros. It's actually one row, referred to three times:

![Repeating one row three times makes three references to the same list, so writing grid[0][0] changes every row; building a new row for each index gives three independent lists](../diagrams/ch04-shared-rows.svg)

Set `grid[0][0]` to 1 and every row's first element becomes 1: the measured result is `[[1, 0, 0], [1, 0, 0], [1, 0, 0]]`. The multiplication copied the *reference* to the row, not the row. Build grids with a comprehension that creates a new row for each index. Dynamic programming tables (chapter 22) and grid searches (chapter 19) are where this bites.

**The wrapping index.** Many algorithms look at a neighbour: "if A[i] > A[i − 1]". At `i = 0`, many languages raise an error. Python doesn't:

![In Python, A[i - 1] with i = 0 reads A[-1], the last element, instead of failing, so an off-by-one at the start of a list gives a wrong answer silently](../diagrams/ch04-negative-index.svg)

`A[-1]` is the last element, so the comparison runs against the wrong neighbour and gives a plausible wrong answer. The stress tester catches it as a failure on an input where the first and last elements interact, and it's confusing until you remember negative indices. Start such loops at 1, or handle the first element separately.

**The mutable default.** A function with a default argument of `[]` or `{}` creates that list or dict *once*, when the function is defined, and reuses it on every call. A recursive helper with `memo={}` as a default keeps its memo between unrelated calls, so the second test case sees the first one's answers. Use `None` as the default and create the container inside the function, or use `functools.cache`.

## 10. Variations

Python features that make translations shorter without changing the algorithm:

- **Tuple unpacking.** `a, b = b, a` swaps. `lo, hi = 0, n - 1` sets two variables. `for i, (x, y) in enumerate(pairs)` unpacks nested structure.
- **Negative indices and reversed slices.** `A[-1]` is the last element, `A[::-1]` is a reversed copy. Useful, as long as you remember the wrapping trap.
- **`min` and `max` with a key.** `max(words, key=len)` is the longest word. Both are O(n).
- **`any` and `all`.** "If some element satisfies the condition" and "if every element does", stopping early as soon as the answer is known.
- **String methods.** `split`, `join`, `strip`, `isalnum`, `lower`, `ord` and `chr` (characters to numbers and back) cover most string processing. Chapter 12.
- **Comprehensions.** "The list of x², for each x in A that's positive" is a one-line list comprehension. They're fine for building a new list from an old one; they're not a replacement for a loop with state.

## 11. Exercises

Solutions are in Appendix C.

1. **Translate and test.** Translate `pair_sum` (chapter 1), `has_duplicate_sorted` (chapter 2) and `second_largest` (chapter 3) into Python, line by line, and stress-test each against its brute force with your `kit`.
2. **Find the translation bug.** Someone translates "for i from 1 to n − 1: if A[i] < A[i − 1]: return no" as a loop over `range(n)`. On what input does the result go wrong, and what does the stress tester's shrunk input look like?
3. **Grid trap.** Translate "grid ← an n × m grid of 0; for each (r, c) in cells: grid[r][c] ← 1" with the shared-row mistake. For `n = 3`, `m = 3` and one cell `(1, 2)`, what does the grid look like afterwards?
4. **Division.** For which pairs of integers `a` and `b` do `a // b` and `int(a / b)` differ? Find the rule, then check it with a stress-test style loop over small values.
5. **Max-heap.** `heapq` only gives the smallest element. Describe two ways to use it to repeatedly take the *largest* of a set of numbers, and say which works for values that aren't numbers.

## 12. Checkpoint

You should now be able to:

- Translate any pseudocode line in this book into Python, including inclusive bounds into `range`.
- Choose the right standard-library tool for maps, sets, counts, queues, stacks, priority queues, sorted search and memoization, and state each one's cost.
- Run the eight-point translation checklist before testing.
- Explain the shared-row grid, the wrapping negative index and the mutable default, and avoid them.
- Keep a translation's big-O by avoiding O(n) replacements for O(1) operations.

Add to `kit/patterns`:

```text
signal: implementing any pseudocode from this book
pattern: translate line by line, same names; run the 8-point checklist; then stress-test
example: count_pairs (ch 4)
```

**Next:** [5. One Pass and Running State](05-one-pass-and-running-state.md), the first of the pattern chapters: solving array problems in a single scan by deciding exactly what to remember.
