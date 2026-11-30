# 18. Heaps and Priority Queues

## 1. Why This Exists

Many problems repeatedly need the smallest (or largest) item from a collection that keeps changing: the next task to run by priority, the closest unvisited city (Dijkstra, chapter 20), the k largest values seen so far in a stream, the earliest-finishing meeting room. Sorting answers "what's the smallest?" once, but every insertion would mean sorting again. Scanning for the minimum is O(n) per question.

A **priority queue** answers "give me the smallest" and "add this item" in O(log n) each. The standard implementation is a **binary heap**, and Python provides one in the `heapq` module. It's the third data structure in this book (after hash maps and deques) that turns an O(n) step inside a loop into something much cheaper, and it's behind a recognizable family of problems: **top k**, **k-th largest**, **merge k sorted lists**, **running median**, and scheduling.

## 2. Mental Model

### A tree that only promises one thing

A heap is a binary tree with one rule: **every parent is smaller than or equal to its children**. It doesn't promise that the left child is smaller than the right, or that the tree is sorted in any other way. That weak promise is enough to guarantee the smallest element is at the root, and weak enough to be cheap to maintain.

The tree is always **complete**: filled level by level, left to right. A complete tree can be stored in a plain list, with no pointers at all: the root at index 0, and the children of index `i` at `2i + 1` and `2i + 2`.

![The heap [1, 3, 2, 5, 9, 8] drawn as a tree and as a list: each parent is no larger than its children, the minimum is at index 0, and the children of index i are at 2i + 1 and 2i + 2](../diagrams/ch18-heap.svg)

### Push and pop restore the rule along one path

- **Push:** add the new item at the end of the list (the next free spot in the tree), then repeatedly swap it with its parent while it's smaller. It rises at most to the root: O(log n) swaps, because a complete tree of n nodes has about log₂ n levels.
- **Pop:** remove the root (the minimum). Move the last item into the root, then repeatedly swap it with its *smaller* child while it's larger than that child. O(log n).

![Pushing 0 onto the heap: it is added at the end and swapped upward past 2 and then 1 until it reaches the root, one swap per level, O(log n)](../diagrams/ch18-push.svg)

Building a heap from a list of n items all at once (`heapify`) takes only O(n), less than n separate pushes.

### Python's `heapq`

`heapq` works on an ordinary list: `heappush(h, x)`, `heappop(h)`, `h[0]` to peek at the minimum, `heapify(h)` to build. It's a **min-heap** only. For a max-heap, push negated numbers (and negate again when popping). To order items by a priority, push tuples `(priority, tie-breaker, item)`: tuples compare element by element (chapter 4), and the tie-breaker (a counter or an index) stops Python from ever comparing the items themselves, which might not be comparable.

## 3. The Pattern

| Problem shape | Heap use | Cost |
|---|---|---|
| k largest / k-th largest of n | min-heap of size k | O(n log k) time, O(k) space |
| k smallest / k-th smallest | max-heap of size k | O(n log k) |
| merge k sorted lists | min-heap of the k current fronts | O(N log k) for N total items |
| running median | max-heap for the lower half, min-heap for the upper | O(log n) per item |
| repeatedly process the "best" item, with new items arriving | priority queue | O(log n) per operation |

**Signals:** "k largest", "k closest", "top k frequent", "k-th smallest", "merge k", "median of a stream", "schedule by earliest/cheapest", and any greedy algorithm that repeatedly takes the best available option (chapters 20 and 21).

## 4. Worked Problem

**K-th largest element.** Given a list of n numbers and an integer k, find the k-th largest. For `[3, 2, 1, 5, 6, 4]` and k = 2, the answer is 5. n is up to 10⁶ and k is small (say, up to 100). The numbers may arrive as a stream, too large to keep in memory.

### Brute force

Sort and index: `sorted(A)[n − k]`. O(n log n) time and O(n) memory. Correct and simple, so it's the oracle. It's also a fine answer when n fits in memory: Python's sort is fast. The heap version is for when k is much smaller than n, or the data is a stream.

### The idea: keep only the k largest so far

To know the k-th largest, you only need to keep the k largest values seen so far. Every other value is irrelevant: it's beaten by at least k others. Among those k values, the k-th largest is the *smallest* of them, and when a new value arrives, the one to throw out (if any) is also the smallest. "Repeatedly find and remove the smallest of a changing set" is exactly what a min-heap does:

```text
function kth_largest(A, k):
    h ← empty min-heap
    for each x in A:
        push x onto h
        if size of h > k:
            pop the smallest from h          it can't be among the k largest
    return the smallest in h                 = the k-th largest overall
```

![Scanning [3, 2, 1, 5, 6, 4] with a min-heap of size 2: each new number is pushed and the smallest is popped when the heap exceeds two, leaving 5 and 6; the minimum, 5, is the second largest](../diagrams/ch18-kth.svg)

Each push and pop costs O(log k), because the heap never holds more than k + 1 items. Total O(n log k) time and O(k) memory. For a stream, the heap is the only thing kept.

A small improvement: once the heap is full, a new value smaller than the heap's minimum can't make it into the top k, so skip it without pushing. (`heapq.heappushpop` pushes and pops in one step, cheaper than doing both.) Section 8 shows why it matters.

> **Say it out loud.** "I keep a min-heap of the k largest values seen so far. For each new value, I push it, and if the heap has more than k items I pop the smallest, which can't be in the top k. At the end the heap's minimum is the k-th largest. O(n log k) time, O(k) memory, and it works on a stream."

## 5. Test It

Against `sorted(A)[−k]`, on random lists of 1 to 8 values from 0 to 9 and k from 1 to n: 50,000 tries pass.

A version that uses a **max-heap** (by negating) and pops when it's too big fails on the 1st try and shrinks to `[0, 1]` with k = 1. Section 9.

The two other heap patterns, tested the same way:

- **Merge k sorted lists** (a heap of `(value, list index, position)` for each list's current front; pop the smallest, push the next item from the same list): against sorting everything, 30,000 tries pass.
- **Running median** (two heaps): against sorting each prefix, 30,000 tries pass. Forgetting one of the two rebalancing steps fails on the 2nd try and shrinks to `[0, 1, 1]`: the medians should be 0, 0.5, 1, and it reports 0, 0.5, 0.5.

## 6. What the Computer Did

The frames above trace the size-2 heap. After 3 and 2, it's full. Then 1 arrives: push makes it `{1, 2, 3}`, and popping the smallest removes 1 at once. Then 5: `{2, 3, 5}`, pop 2. Then 6: pop 3. Then 4: `{4, 5, 6}`, pop 4. The heap ends as `{5, 6}`, and its minimum, 5, is the answer.

Notice what the heap's minimum means at every step: the k-th largest *so far*. The algorithm can answer the question after every element, which is what makes it suitable for streams ("after each new score, report the k-th highest").

## 7. Why It Works

**Invariant:** after processing a prefix of A, the heap holds the k largest values of that prefix (or all of them, if the prefix is shorter than k).

- When x arrives, push it: the heap holds the k largest of the old prefix, plus x. The k largest of the new prefix are among these k + 1 values (any other value was already beaten by k values in the old prefix). The one value among the k + 1 that isn't in the new top k is the smallest of them, which is exactly what pop removes.
- At the end, the heap holds the k largest values, and the smallest of those is the k-th largest.

**Why the heap's minimum is at the root.** By the heap rule, every node is at least its parent, so following parents up from any node gives a non-increasing chain ending at the root. The root is no larger than anything.

**Why push and pop are O(log n).** Each restores the rule along one root-to-leaf path, swapping at most once per level, and a complete tree with n nodes has ⌊log₂ n⌋ + 1 levels.

## 8. Measure

**K-th largest, k = 10:**

| n | push every element | sort | `heapq.nlargest` |
|---|---|---|---|
| 100,000 | 0.008 s | 0.008 s | < 0.001 s |
| 1,000,000 | 0.067 s | 0.102 s | 0.004 s |

Pushing every element costs O(n log k), but it still does a push and a pop for almost every value. `heapq.nlargest` uses the improvement from section 4 (compare with the heap's minimum first, and skip values that can't make the top k), and after the first few thousand values, almost every value is skipped with a single comparison: 0.004 s at a million, 25 times faster than sorting. Same big-O on paper; much less work in practice.

**Running median:** recomputing the median by sorting each prefix is O(n² log n); the two-heap version is O(n log n).

| n | sort each prefix | two heaps |
|---|---|---|
| 1,000 | 0.013 s | 0.0002 s |
| 2,000 | 0.054 s | 0.0004 s |
| 4,000 | 0.249 s | 0.0008 s |
| 1,000,000 | | 0.263 s |

**Merging 1,000 sorted lists of 1,000 numbers each:** the heap merge took 0.30 s and `heapq.merge` 0.28 s, but simply concatenating everything and calling `sorted` took 0.072 s. Python's sort detects the sorted runs in its input and merges them in C. The heap merge earns its place when the lists are streams (files too big to load, results arriving over time) or when you only need the first few merged items.

## 9. Break It

**The wrong kind of heap:**

![To keep the k largest values, a min-heap evicts the smallest; using a max-heap evicts the largest and keeps the wrong values, as [0, 1] with k = 1 shows](../diagrams/ch18-wrong-heap.svg)

"I want the *largest*, so I need a *max*-heap" is the natural thought, and it's backwards. The heap's top is the element that gets *evicted*. To keep the k largest, you evict the smallest of them, so you need quick access to the smallest: a min-heap. On `[0, 1]` with k = 1, the max-heap version pushes 0 and 1, then pops the largest (1) and reports 0. Ask "what do I throw away?", and the heap type follows.

**Rebalancing the two heaps.** Here is the running median's structure after reading 5, 15, 1, 3, 8:

![The running median of 5, 15, 1, 3, 8 kept in two heaps: a max-heap holding the lower half 5, 3, 1 and a min-heap holding the upper half 8, 15; the median is the top of the lower half, 5](../diagrams/ch18-two-heaps.svg)

The running median keeps two invariants: every value in the lower half is at most every value in the upper half, and the lower half has the same size as the upper or one more. After inserting into one heap, *both* imbalances must be checked (lower too big: move its top up; upper too big: move its top down). Checking only one lets the sizes drift, and the shrunk input `[0, 1, 1]` shows the first moment it matters: after the third value, the upper heap holds two values and the lower one, so the "median" comes from the wrong place.

## 10. Variations

**Top k frequent elements.** Count with a map (chapter 6), then keep a min-heap of size k ordered by count. O(n log k). (Or bucket by count, O(n), since counts are at most n.)

**K closest points to the origin.** A max-heap (negated distances) of size k: evict the farthest. The same "what do I throw away?" rule.

**Merge k sorted lists.** Push each list's first item as `(value, list index, position)`. Pop the smallest, output it, and push the next item from the same list. Each item goes through the heap once: O(N log k). The list index in the tuple is the tie-breaker that keeps comparisons on numbers.

**Meeting rooms with a heap.** Sort meetings by start; keep a min-heap of end times of rooms in use. For each meeting, if the earliest-ending room is free by its start, reuse it (pop); then push this meeting's end. The heap's size at its largest is the number of rooms. It answers the same question as chapter 10's sweep, and generalizes to "which room?".

**Task scheduling by priority.** Any simulation where the next event to handle is the one with the smallest time or highest priority is a priority queue, with events pushed as they're created. Dijkstra's algorithm (chapter 20) is this, applied to a graph.

## 11. Exercises

Solutions are in Appendix C.

1. **K smallest.** Find the k smallest values with a heap of size k. Which heap, and why?
2. **Kth largest in a stream.** Design a structure with `add(x)` that returns the k-th largest value so far after each addition. What's the cost per `add`?
3. **Last stone.** Repeatedly smash the two heaviest stones; if they differ, the difference goes back. What's left at the end? Use a max-heap by negation.
4. **Reorganize a string.** Rearrange letters so that no two adjacent letters are equal, or report that it's impossible. *Hint: repeatedly place the most frequent remaining letter that isn't the one just placed.*
5. **Implement a heap.** Write push and pop yourself (sift up, sift down) on a list, and stress-test them against `heapq` on random sequences of operations.

## 12. Checkpoint

You should now be able to:

- Describe a binary heap: the parent ≤ children rule, the complete tree, and the list layout with children at `2i + 1` and `2i + 2`.
- Explain why push and pop are O(log n) and why the minimum is at the root.
- Use `heapq` as a min-heap, negate for a max-heap, and push tuples with a tie-breaker.
- Solve k-th largest with a min-heap of size k, and choose the heap type by asking what gets evicted.
- Keep a running median with two balanced heaps.
- Know when Python's `sorted` beats a heap in practice, and when a heap is the only option (streams, top k of huge data).

Add to `kit/patterns`:

```text
signal: "k largest/smallest/closest", "k-th largest", "top k frequent", streams
pattern: heap of size k; its top is what you evict (min-heap keeps the k largest)
example: k-th largest (ch 18)

signal: "median of a stream"
pattern: max-heap (lower half) + min-heap (upper half), rebalanced after each insert
example: running median (ch 18)
```

**Next:** [19. Graphs: BFS and DFS](19-graphs-bfs-and-dfs.md): the most general structure in the book, and the two ways of exploring it.
