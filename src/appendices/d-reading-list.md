# D. Reading List

Where to go after this book, grouped by what you want next.

## The method

- **George Pólya, *How to Solve It*** (1945). The original book on problem-solving method: understand the problem, devise a plan, carry it out, look back. Written about mathematics, and it applies to programming almost line for line. Chapter 1's six steps are a descendant.
- **Steven Skiena, *The Algorithm Design Manual*** (3rd ed., 2020). Half textbook, half catalogue. Its "war stories" show how real problems were recognized as known ones, and its catalogue of problems is the best place to look up "what is this problem called?".

## Algorithms in depth

- **Jon Kleinberg and Éva Tardos, *Algorithm Design*** (2005). The clearest treatment of greedy algorithms, divide and conquer, dynamic programming and network flow, with the emphasis on how to *design* and *prove* algorithms rather than memorize them. The natural next step after chapters 15 to 22.
- **Thomas Cormen, Charles Leiserson, Ronald Rivest and Clifford Stein, *Introduction to Algorithms*** (4th ed., 2022). The comprehensive reference: every algorithm in this book with full proofs, and much more. A book to consult rather than read cover to cover.
- **Robert Sedgewick and Kevin Wayne, *Algorithms*** (4th ed., 2011). Implementation-focused, with careful attention to data structures (heaps, hash tables, union-find, graphs) and their performance in practice.
- **Jeff Erickson, *Algorithms*** (2019, free online). Excellent chapters on recursion, backtracking and dynamic programming, with a strong focus on how to think about the recurrence.

## Interview preparation

- **Gayle Laakmann McDowell, *Cracking the Coding Interview*** (6th ed., 2015). The standard interview book: how interviews work, what interviewers look for, and a large problem set by topic.
- **Adnan Aziz, Tsung-Hsien Lee and Amit Prakash, *Elements of Programming Interviews in Python***. Harder problems than most interview books, with Python solutions and good discussion of variants.
- **Online judges** (LeetCode, HackerRank, Codeforces, AtCoder, Kattis). Practice with automatic testing. Use them the way this book suggests: before submitting, write the brute force and stress-test your solution locally; after solving, add a line to your pattern table.

## Competitive programming

- **Antti Laaksonen, *Competitive Programmer's Handbook*** (free online). A compact tour of the techniques contests use beyond this book: segment trees, bit tricks, number theory, string algorithms, advanced graph algorithms.
- **Steven Halim and Felix Halim, *Competitive Programming*** (4th ed., 2020). A thorough problem-oriented treatment, organized by technique, with thousands of practice problems.

## Testing

- **The Hypothesis documentation** (hypothesis.readthedocs.io). The industrial version of chapter 3's stress tester for Python: generators ("strategies"), properties and automatic shrinking. Once `kit/stress` is familiar, Hypothesis is the tool to use in real code.
- **John Hughes, "QuickCheck Testing for Fun and Profit"** (2007). The paper behind property-based testing, with stories of bugs found in real systems by random testing and shrinking.

## Python

- **Brett Slatkin, *Effective Python*** (3rd ed.). Idiomatic Python, including the built-ins and standard-library modules (`collections`, `heapq`, `bisect`, `itertools`, `functools`) that the book's translations rely on.
- **The Python documentation for `collections`, `heapq`, `bisect`, `itertools` and `functools`.** Short, precise, and worth reading in full once: each module has tools that turn a pseudocode line into one line of Python.
- **"TimeComplexity" on the Python wiki** (wiki.python.org/moin/TimeComplexity). The official-ish table of operation costs for lists, dicts, sets and deques, which Appendix A summarizes.
