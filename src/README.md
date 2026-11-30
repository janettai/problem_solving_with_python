# Problem Solving from First Principles in Python

This is a 23-chapter course on solving problems you haven't seen before: problems about arrays, strings, linked lists, trees and graphs, of the kind that come up in programming interviews and in real code. It teaches one method and a small set of patterns, and it shows the thinking that leads to each solution, including the wrong turns, instead of handing you finished answers to memorize.

Each chapter follows the same rhythm:

```text
problem -> examples -> brute force -> bottleneck -> pattern -> pseudocode
        -> stress test -> break -> fix -> recognize the signal next time
```

The questions it keeps coming back to: What work is being repeated? What do I need to remember to avoid repeating it? What stays true at every step? What's the smallest input that could break this? How would I explain this out loud?

## Three ideas

1. **A method beats a memory.** There are thousands of practice problems and a few dozen ideas behind them. Every problem in this book is worked the same way: understand it, make examples, write the obvious slow solution, find where it wastes work, remove the waste, and verify the result.
2. **Patterns are answers to bottlenecks.** Hashing, two pointers, sliding windows, prefix sums, binary search, stacks, breadth-first search and dynamic programming each exist to remove one kind of repeated work. Each chapter teaches the *signal* in a problem's wording that suggests its pattern, so you can recognize it in a problem you've never seen.
3. **Trust comes from testing, not from staring.** Chapter 3 designs a stress tester that runs your fast solution against your slow one on thousands of random inputs and reports the smallest input where they disagree. You'll use it in every chapter after that.

## Prerequisites

You should know basic Python: variables, loops, functions, lists, dictionaries, strings and simple classes. You don't need any algorithms background or any mathematics beyond school algebra. Complexity, recursion and correctness arguments are taught from scratch.

## How to read the algorithms

There's no Python code in this book. Algorithms are written in **pseudocode**, a small notation close to Python (chapter 1 introduces it and Appendix A summarizes it), and explained with **diagrams** that show what the algorithm does to its data, step by step.

That's deliberate. The skill this book teaches is getting from a problem to an algorithm. Turning the algorithm into Python is the part you do, and doing it is how the ideas stick. Chapter 4 is the translation guide: for each pseudocode operation, the Python tool that implements it and what it costs. Where the choice of data structure matters, the text names the Python type and its cost.

Every algorithm in the book has been implemented in Python from the pseudocode and tested against a brute-force solution on random inputs, and the timings come from those implementations, run on an Apple M5 laptop with Python 3.14.

## Read as an mdBook

```console
$ cargo install mdbook
$ mdbook serve --open
```

## What you'll build

You'll build two things as you read. One is a solution file for every problem. The other is a small toolkit that grows chapter by chapter:

```text
 kit/
   stress      run fast vs brute on random inputs; report the smallest failure  (ch 3)
   gen         random inputs: arrays, strings, intervals, trees, graphs         (ch 3, grows)
   timing      time a function as n doubles and report the ratio                (ch 2)
   structures  list node, tree node, union-find, trie, monotonic queue          (ch 13+)
   patterns    your own table: signal in the problem -> pattern -> example      (every chapter)
```

By the last chapter you'll use all of it to solve a mixed set of unfamiliar problems and two timed mock interviews.
