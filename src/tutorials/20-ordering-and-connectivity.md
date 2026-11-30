# 20. Ordering and Connectivity

## 1. Why This Exists

BFS and DFS (chapter 19) explore a graph. Many graph problems need a little more than exploration, and three classic algorithms built on top of it cover most of them:

- **Topological sort** puts the vertices of a directed graph in an order where every edge points forward: tasks before the tasks that depend on them, courses before the courses that require them. It also detects when no such order exists, because the dependencies form a cycle.
- **Union-find** (also called disjoint-set union) keeps track of which vertices are connected while edges are being *added*, answering "are these two in the same group?" in nearly constant time. It's the tool for "how many groups after these connections?" and "which connection would create a cycle?".
- **Dijkstra's algorithm** finds shortest paths when edges have **weights** (distances, costs, times), where BFS's "first discovery is shortest" no longer holds.

Each is short, each has a precise condition for when it applies, and each has a classic bug when that condition is ignored. This chapter works through the three, with Dijkstra as the main worked problem.

## 2. Mental Model

### Topological order: peel off what's ready

In a directed graph of dependencies (an arrow `a → b` means "a before b"), a task is **ready** when nothing points into it, that is, when its **in-degree** is 0. Take a ready task, put it next in the order, and remove its outgoing arrows; that may make other tasks ready. Repeat. This is **Kahn's algorithm**.

![Kahn's algorithm on six tasks: tasks with no incoming arrows (0 and 5) are taken first, each removal lowers the in-degree of the tasks after it, and the order produced is 0, 5, 1, 2, 3, 4](../diagrams/ch20-topo.svg)

If the graph has a cycle, the tasks on it each wait for another, and none ever becomes ready. So Kahn's algorithm doubles as a cycle detector: if it takes fewer than n tasks, there's a cycle. A graph with no directed cycle is a **DAG** (directed acyclic graph), and every DAG has at least one topological order (often many).

### Union-find: groups as trees

Union-find stores each group as a tree, with every element pointing to a parent and the root pointing to itself. The root is the group's name:

![Two groups stored as trees, with roots 0 and 4 naming them; find follows parent arrows to the root and compresses the path, and union attaches the smaller tree's root under the larger one's](../diagrams/ch20-union-find.svg)

- **find(x):** follow parents to the root. Along the way, make nodes point closer to the root (**path compression**), so the next find is faster.
- **union(a, b):** find both roots; if they differ, attach one root under the other. Attach the **smaller** tree under the larger (**union by size**), so trees stay shallow.

With both tricks, a sequence of m operations costs O(m × α(n)), where α is the inverse Ackermann function: at most 4 for any n that fits in this universe. In practice, each operation is constant time.

### Dijkstra: BFS with a priority queue

BFS works for unweighted graphs because the queue hands out vertices in order of distance. With weights, a path with more edges can be shorter, so a plain queue's order is wrong. Dijkstra's fix: replace the queue with a **priority queue** (chapter 18) ordered by tentative distance. Always take out the closest vertex not yet finalized; its distance is now final; then **relax** its edges (if going through it gives a neighbour a shorter tentative distance, record that and push the neighbour).

The requirement: **all weights must be non-negative.** Section 9 shows what breaks otherwise.

## 3. The Pattern

**Topological sort (Kahn):**

```text
function topological_order(n, edges):
    build adjacency lists; indegree[v] ← number of edges into v
    queue ← every v with indegree[v] = 0
    order ← empty list
    while queue is not empty:
        u ← take from queue
        append u to order
        for each v in adj[u]:
            indegree[v] ← indegree[v] − 1
            if indegree[v] = 0: add v to queue
    if length of order < n: return none           a cycle
    return order
```

**Union-find:**

```text
parent[x] ← x and size[x] ← 1 for every x
function find(x):
    while parent[x] ≠ x:
        parent[x] ← parent[parent[x]]             path halving: skip a level
        x ← parent[x]
    return x
function union(a, b):
    a ← find(a); b ← find(b)
    if a = b: return false                         already in the same group
    if size[a] < size[b]: swap a and b
    parent[b] ← a; size[a] ← size[a] + size[b]
    return true
```

**Signals:**

| Problem says | Tool |
|---|---|
| prerequisites, dependencies, "order the tasks", "can all courses be finished?" | topological sort |
| "connected after these edges", "number of groups", "redundant connection", merging accounts | union-find |
| weighted edges, "cheapest", "minimum time/cost", "network delay" | Dijkstra |
| unweighted, "fewest steps" | BFS (chapter 19) |

## 4. Worked Problem

**Network delay.** A network has n nodes joined by cables, each cable connecting two nodes in both directions with a travel time. A signal starts at node 0. How long until every node has received it? (The answer is the largest shortest-path distance from node 0, or −1 if some node is unreachable.) n is up to 10⁵, edges up to 3 × 10⁵, times are positive.

### Brute force

**Bellman–Ford** is the simple, slow, obviously correct algorithm: repeat n times, relaxing every edge (if `dist[a] + w < dist[b]`, improve `dist[b]`). After n rounds, every shortest path (which has at most n − 1 edges) has been found edge by edge. O(n × E). It also handles negative weights, which makes it the oracle for this chapter's Break It section.

### Why BFS isn't enough

BFS finalizes a vertex the first time it sees it. With weights, the first path seen might be a single expensive edge when a cheaper route uses two edges. The fix is to finalize vertices in order of *distance*, not discovery.

### Dijkstra

```text
function dijkstra(n, edges, source):
    build adjacency lists of (neighbour, weight)
    dist ← a list of n "none"; dist[source] ← 0
    heap ← [(0, source)]
    while heap is not empty:
        (d, u) ← pop the smallest from heap
        if d > dist[u]: continue                   a stale entry: u was already finalized closer
        for each (v, w) in adj[u]:
            if dist[v] is none or d + w < dist[v]:
                dist[v] ← d + w
                push (dist[v], v) onto heap
    return dist
```

![Dijkstra's algorithm from A on a weighted graph: A, C, B, D and E are finalized in order of distance 0, 1, 3, 8, 11; B's tentative distance improves from 4 to 3 through C before it is finalized](../diagrams/ch20-dijkstra.svg)

Python's `heapq` can't lower a value already in the heap, so instead of updating an entry, the algorithm pushes a new, smaller one and **skips stale entries** when they're popped (the `d > dist[u]` check). Each edge can push at most one entry, so the heap holds O(E) entries: O(E log E) time in total, which is O(E log V).

The network delay is then the maximum of `dist`, or −1 if any entry is still `none`.

> **Say it out loud.** "Weighted shortest paths with non-negative weights: Dijkstra. I keep a min-heap of (distance, node), pop the closest, skip it if it's stale, and relax its edges, pushing improved distances. Each edge pushes at most once, so it's O(E log V). The delay is the largest final distance, or −1 if some node is unreachable."

## 5. Test It

**Dijkstra** against Bellman–Ford, on random undirected graphs of 1 to 6 vertices, up to 9 edges, weights 1 to 9 (with repeated edges and unreachable vertices allowed): 30,000 tries pass.

**BFS with weights added up** (record `dist[u] + w` on first discovery) fails on the 1st try. Its shrunk input is two vertices joined by two edges, of weights 2 and 1: BFS takes whichever edge it sees first. The clearer illustration is a triangle (section 9).

**Topological sort** against a brute force that tries every permutation of the vertices and checks every edge points forward: 20,000 tries pass. The agreement check is a validity check (chapter 3): many orders can be correct, so it checks that the returned order contains every vertex once and every edge points forward, or that both agree no order exists.

**Union-find** (counting groups) against a DFS that counts connected components: 20,000 tries pass.

## 6. What the Computer Did

The Dijkstra frames above, as a table of heap pops:

| pop | finalized distance | relaxations |
|---|---|---|
| (0, A) | A = 0 | B ← 4, C ← 1 |
| (1, C) | C = 1 | B ← min(4, 1 + 2) = 3, D ← 1 + 8 = 9 |
| (3, B) | B = 3 | D ← min(9, 3 + 5) = 8 |
| (4, B) | stale (4 > 3): skipped | |
| (8, D) | D = 8 | E ← 11 |
| (9, D) | stale: skipped | |
| (11, E) | E = 11 | |

B was pushed twice, first with 4 and then with 3; the 3 came out first and finalized B, and the old 4 was discarded when popped. The same happened to D. That's the lazy-deletion approach, and it's why the stale check matters: without it, B's edges would be relaxed a second time with the wrong distance (harmless here, but wasted work, and with a different bug it can be wrong).

## 7. Why It Works

**Dijkstra's key claim:** when a vertex u is popped (non-stale), `dist[u]` is the true shortest distance. Suppose not: there's a shorter path to u. Follow it from the source; let y be the first vertex on it that isn't finalized, and x the finalized vertex just before it. When x was finalized, its edge to y was relaxed, so `dist[y]` ≤ (true distance to x) + w(x, y) = true distance to y ≤ length of the shorter path to u < `dist[u]`. (The middle step uses non-negative weights: the rest of the path from y to u can't be negative.) So y has a smaller tentative distance than u and would have been popped first, a contradiction.

The argument fails at exactly one step when a weight can be negative: the rest of the path from y to u might *reduce* the length. That's section 9's bug.

**Kahn's algorithm** takes a task only when everything before it has been taken, so every edge points forward in the order. If a cycle exists, no task on it can reach in-degree 0 (each waits for the previous one), so the order is short. If no cycle exists, there's always a task with in-degree 0 among those remaining (follow arrows backwards; without a cycle you must reach a task with nothing before it), so the algorithm takes all n.

**Union-find** keeps the invariant that two elements are in the same group exactly when they have the same root. `union` joins two roots, merging two groups; `find` with compression only shortens paths, never changing roots.

## 8. Measure

| vertices (edges = 3 × vertices) | Dijkstra |
|---|---|
| 10,000 | 0.010 s |
| 100,000 | 0.21 s |
| 1,000,000 | 5.3 s |

Bellman–Ford, the oracle, at 300 vertices took 0.018 s and at 600 vertices 0.079 s (against 0.0005 s for Dijkstra): its O(V × E) quadruples per doubling.

Union-find, counting groups after n random edges: 0.016 s for 100,000 elements, 0.33 s for a million.

## 9. Break It

**BFS on a weighted graph:**

![With edge weights 10 from 0 to 1 and 1 plus 1 through vertex 2, BFS records distance 10 for vertex 1 because it discovers it first, while the shortest path costs 2](../diagrams/ch20-bfs-weights.svg)

BFS discovers vertex 1 directly from 0 and records 10. It never reconsiders, so the route through vertex 2, costing 2, is missed. The rule: BFS for equal weights (it's faster, O(V + E)); Dijkstra as soon as weights differ.

**A negative weight.** On a directed graph with edges 0 → 1 (5), 0 → 2 (2) and 1 → 2 (−10), the true shortest distance to 2 is 5 − 10 = −5. Dijkstra (in the version that never revisits a finalized vertex) pops 2 at distance 2, finalizes it, and later can't improve it: it reports 2. Bellman–Ford reports −5. Dijkstra's proof needs non-negative weights, and nothing in the code checks. With negative weights, use Bellman–Ford (O(V × E)); if a negative *cycle* is reachable, there's no shortest path at all, which Bellman–Ford detects by still improving in an extra round.

**Returning a partial topological order.** A version that returns `order` without checking its length fails on the 1st try, shrinking to two tasks that require each other:

![Two tasks that each require the other both have in-degree 1, so Kahn's algorithm takes nothing; an order shorter than the number of tasks signals a cycle](../diagrams/ch20-cycle.svg)

It returns the empty list, a valid-looking "order" for a schedule that can't exist. The length check is the cycle detector; skipping it turns "impossible" into a silently wrong answer.

**Union-find that doesn't find.** A version that decides whether two elements are already connected by comparing their *parents* (not their roots), and links an element instead of its root, fails on the 6th try with edges (1, 2), (2, 4), (3, 4), (1, 3) on 5 vertices: by the last edge, 1 and 3 are already connected, but their parents differ, so it merges again and counts one group too few. Always compare roots, and always link roots.

## 10. Variations

**Course schedule.** "Can all courses be finished?" is Kahn's length check. "In what order?" is the order itself. Equivalently, DFS with three states detects a cycle (chapter 19), and the reverse of DFS finishing order is a topological order.

**Redundant connection.** Edges arrive one by one in an undirected graph that started as a tree plus one extra edge; find the extra edge. Union-find: the first edge whose endpoints already have the same root closes a cycle.

**Number of provinces / accounts merge.** Union every pair that's connected (or shares an email), then count roots, or group elements by root.

**Minimum spanning tree (Kruskal).** Connect all vertices with the cheapest total edge weight: sort edges by weight and add each one whose endpoints are in different groups (union-find). A greedy algorithm (chapter 21) whose correctness rests on an exchange argument.

**Cheapest path with at most k stops.** Dijkstra's state becomes (vertex, stops used), or Bellman–Ford limited to k + 1 rounds. When a constraint is added to shortest paths, it usually becomes part of the state.

**Shortest path on a grid with costs.** A grid where entering each cell costs something: Dijkstra over cells, with neighbours generated on the fly like chapter 19's BFS. If costs are only 0 or 1, a deque-based "0-1 BFS" (push 0-cost moves to the front) does it in O(V + E).

## 11. Exercises

Solutions are in Appendix C.

1. **Alien dictionary.** Given words sorted in an unknown alphabet's order, recover a possible order of the letters. *Hint: compare adjacent words to find edges, then topologically sort. What input is impossible?*
2. **Count groups after each edge.** Edges arrive one at a time; after each, report the number of connected groups. Why is union-find better than rerunning DFS?
3. **Network delay, directed.** Adapt `dijkstra` for directed edges and compute the delay. Stress-test against Bellman–Ford, including graphs where some node is unreachable.
4. **Path with maximum probability.** Each edge has a success probability; find the most reliable path. How does Dijkstra change when you multiply probabilities instead of adding distances, and why is it still correct?
5. **Union-find without the tricks.** Remove path compression and union by size. Build an input of n unions that makes `find` O(n), and measure the difference at n = 10⁵.

## 12. Checkpoint

You should now be able to:

- Produce a topological order with Kahn's algorithm and use its length to detect cycles.
- Implement union-find with path compression and union by size, and use it to count groups and detect redundant edges.
- Run Dijkstra with a heap and lazy deletion of stale entries, and state its O(E log V) cost.
- Choose between BFS (equal weights), Dijkstra (non-negative weights) and Bellman–Ford (negative weights).
- Explain where Dijkstra's proof uses non-negative weights, and show a counterexample without them.
- Check topological orders with a validity check, since many are correct.

Add to `kit/structures`: union-find.

Add to `kit/patterns`:

```text
signal: prerequisites, dependencies, "order the tasks", "possible to finish?"
pattern: Kahn's topological sort; fewer than n taken = cycle
example: course schedule (ch 20)

signal: connections added over time, "same group?", "redundant edge", "number of groups"
pattern: union-find with path compression + union by size; compare roots
example: redundant connection, provinces (ch 20)

signal: weighted edges, "cheapest", "minimum time"
pattern: Dijkstra (heap, skip stale entries); weights must be non-negative
example: network delay (ch 20)
```

**Next:** [21. Greedy Algorithms](21-greedy-algorithms.md): when taking the locally best option at every step is globally best, how to argue it, and how the stress tester catches the times it isn't.
