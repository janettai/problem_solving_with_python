# A. Pseudocode and Python Reference

This appendix collects the book's pseudocode conventions, their Python translations, and the costs of the Python operations the solutions rely on, in one place. Chapter 4 explains the traps behind several rows.

## Pseudocode conventions

```text
function name(A, k):            a function with its inputs; indentation shows blocks
    x ← value                   assignment
    if a = b and c ≠ d:         comparison (= never assigns)
    else if …: / else:
    for i from a to b:          both ends included
    for i from b down to a:     counting down, both ends included
    for each x in A:            every element, in order
    for each (i, x) in A:       with its index
    while condition:
    return value / return none
    stop the loop               leave the innermost loop
    continue                    skip to the next iteration
    A[i], A[i..j]               element; piece from i to j inclusive (a copy)
    length of A
    empty map, m[k] ← v, k is in m, (m[k], or 0 if absent)
    empty set, add x to s, x is in s
    empty list, append x to L, remove the last element of L
    deque: add at the back, take from the front, pop from the back
    min-heap: push x, pop the smallest, the smallest
    ∞, −∞
    a div b, a mod b            integer division (rounding down), remainder
```

From chapter 5 on, `n` means the length of the function's main input (list or string) without an explicit `n ← length of A` line.

Where a detail doesn't matter to the algorithm, the pseudocode says what to do in words ("sort A by end time").

## Translation table

| Pseudocode | Python |
|---|---|
| `x ← e` | `x = e` |
| `a = b`, `a ≠ b` | `a == b`, `a != b` |
| `none` | `None` (test with `is None`) |
| `for i from 0 to n − 1` | `for i in range(n)` |
| `for i from a to b` | `for i in range(a, b + 1)` |
| `for i from b down to a` | `for i in range(b, a - 1, -1)` |
| `for each (i, x) in A` | `for i, x in enumerate(A)` |
| `A[i..j]` | `A[i:j + 1]` |
| `length of A` | `len(A)` |
| `a div b`, `a mod b` | `a // b`, `a % b` (both round toward −∞) |
| `∞` | `math.inf` |
| `empty map` | `{}`; or `defaultdict(int)`, `Counter()` for counts |
| `(m[k], or 0 if absent)` | `m.get(k, 0)` |
| `empty set` | `set()` (not `{}`) |
| `swap a and b` | `a, b = b, a` |
| `sort A by key` | `A.sort(key=...)` or `sorted(A, key=...)` (stable) |
| deque operations | `collections.deque`: `append`, `popleft`, `pop` |
| min-heap operations | `heapq.heappush`, `heapq.heappop`, `h[0]` |
| binary search for the first position with `A[i] ≥ x` | `bisect.bisect_left(A, x)` |
| memoize a function | `@functools.cache` |
| an n × m grid of 0 | `[[0] * m for _ in range(n)]` |

## The translation checklist

1. Every inclusive bound has its `+ 1`.
2. Every downward loop stops at −1 to include 0.
3. Every `=` in a condition became `==`.
4. Every "or 0 if absent" became `.get(k, 0)`, a `defaultdict` or a `Counter`.
5. Every division is the one intended (`//` rounds down, including for negatives).
6. Every grid has a new row per index.
7. Every `A[i − 1]` and `A[i + 1]` is guarded at the ends.
8. No list is modified while being iterated over.

## Cost of common operations

| Operation | Cost |
|---|---|
| `A[i]`, `A[i] = x`, `len(A)` | O(1) |
| `A.append(x)`, `A.pop()` | O(1) amortized |
| `A.insert(0, x)`, `A.pop(0)`, `A.insert(i, x)` | O(n) |
| `x in A` (list), `A.index(x)`, `A.count(x)` | O(n) |
| `A[i:j]` | O(j − i) |
| `min(A)`, `max(A)`, `sum(A)` | O(n) |
| `sorted(A)`, `A.sort()` | O(n log n) |
| `x in S`, `S.add(x)`, `S.remove(x)` (set) | O(1) average |
| `D[k]`, `D[k] = v`, `k in D`, `del D[k]` (dict) | O(1) average |
| `set(A)`, `Counter(A)`, `dict` from n pairs | O(n) |
| `deque.append`, `appendleft`, `pop`, `popleft` | O(1) |
| `deque[i]` | O(n) in the middle |
| `heapq.heappush`, `heappop` | O(log n) |
| `heapq.heapify(A)` | O(n) |
| `heapq.nlargest(k, A)` | O(n log k) |
| `bisect.bisect_left(A, x)` | O(log n) |
| `bisect.insort(A, x)` | O(n) (the insertion shifts elements) |
| `s + t` (strings) | O(len(s) + len(t)) |
| `"".join(parts)` | O(total length) |
| `s[i:j]`, `s == t` | O(length) |

## Measured on this book's machine

Apple M5 laptop, Python 3.14. These are the numbers the chapters quote, collected:

| Measurement | Result | Chapter |
|---|---|---|
| simplest loop, 10⁷ additions | 0.135 s (about 74 million steps/s) | 2 |
| typical loop body (a dict lookup and store per step), 10⁶ steps | 0.055 s (about 18 million steps/s) | 1, 2 |
| `x in list` vs `x in set`, missing value, n = 10⁶ | 4,392 µs vs 0.015 µs | 2 |
| draining 200,000 items with `pop(0)` vs `deque.popleft` | 2.32 s vs 0.003 s | 2 |
| list resizes during 10⁶ appends | 86 | 2 |
| building a 10⁶-character string: `+=`, `+=` with an alias, `join` | 0.024 s, 6.8 s, 0.009 s | 2 |
| `sum(A)` vs a Python loop, 10⁶ integers | 0.0034 s vs 0.0086 s | 4 |
| `Counter(A)` vs a `dict.get` loop, 10⁶ integers | 0.020 s vs 0.028 s | 4 |
| `sorted`, 10⁶ random floats | 0.097 s | 15 |
| recursion depth limit | 990 deep worked; 1,000 raised `RecursionError` | 4 |
| 1,000 binary searches vs scans, list of 10⁶ | 0.002 s vs 18 s | 11 |

The rule of thumb for planning: about **20 million simple steps per second** in Python, and an expected running time of about a second for interview-sized inputs.

| n up to | affordable cost |
|---|---|
| ~10 | O(n!) |
| ~20 | O(2ⁿ) |
| a few hundred | O(n³) |
| a few thousand | O(n²) |
| 10⁵ to 10⁶ | O(n log n) or O(n) |
| larger | O(log n) or O(1) |
