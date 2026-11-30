# 19. Graphs: BFS and DFS

## 1. Why This Exists

A **graph** is the most general structure in this book: a set of things (**vertices**) and connections between pairs of them (**edges**). Lists, trees and grids are all special graphs. So are road maps, social networks, the dependencies between tasks, the states of a puzzle with the moves between them, and the pages of a website with their links. When a problem talks about connections, reachability, routes, neighbours or steps, it's usually a graph problem, even if the word "graph" never appears.

Almost every graph algorithm starts from one of two ways of exploring: **breadth-first search** (BFS), which explores outward in rings of increasing distance, and **depth-first search** (DFS), which follows one path as far as it goes before backing up. Both visit every reachable vertex once, in O(vertices + edges). The difference is the *order*, and the order is what decides which one a problem needs. BFS finds **shortest paths** in unweighted graphs. DFS is the natural tool for exploring everything reachable, for structure (cycles, components, orderings), and for backtracking (chapter 16 was DFS over a tree of choices).

## 2. Mental Model

### Vertices, edges, and how to store them

![A graph with vertices A to E drawn with edges, the same graph as an adjacency list, and a grid whose open cells are vertices connected to their open neighbours](../diagrams/ch19-graph.svg)

Edges can be **undirected** (a road usable both ways, a friendship) or **directed** (a one-way street, "task A must come before task B"). They can carry **weights** (distances, costs); this chapter's graphs are unweighted, and chapter 20 handles weights.

The standard representation is an **adjacency list**: a map from each vertex to the list of its neighbours. It uses O(V + E) memory and lists a vertex's neighbours in time proportional to how many there are. Problems often give edges as a list of pairs; building the adjacency list is the first step (for an undirected edge, add it in both directions).

**Grids are graphs** that need no building at all. Each open cell is a vertex, and its neighbours are the cells up, down, left and right that are inside the grid and not walls. Compute them on the fly from the four direction offsets.

### Visited: the one thing every search needs

Unlike a tree, a graph can have cycles: A → B → D → C → A. A search that doesn't remember where it's been goes around forever. So every graph search keeps a **visited** set and never explores a vertex twice. That's what makes the total cost O(V + E): each vertex is processed once, and each edge is looked at once (twice if undirected, once from each end).

### Two orders

Both searches keep a collection of vertices that have been discovered but not yet explored, the **frontier**. Repeatedly take one out, and add its undiscovered neighbours. The only difference is which one you take out:

- **BFS** takes the *oldest* (a queue, first in, first out). It explores everything at distance 1 from the start, then everything at distance 2, and so on: rings.
- **DFS** takes the *newest* (a stack, last in, first out, or the call stack of a recursive function). It plunges down one path and backs up only when stuck.

## 3. The Pattern

**BFS** (shortest distances from a start vertex, unweighted):

```text
function bfs(start):
    dist ← map with dist[start] = 0          doubles as the visited set
    queue ← a deque containing start
    while queue is not empty:
        u ← take from the front of queue
        for each neighbour v of u:
            if v is not in dist:
                dist[v] ← dist[u] + 1
                add v at the back of queue
    return dist
```

**DFS** (everything reachable; iterative, so deep graphs don't hit the recursion limit):

```text
function dfs(start):
    visited ← set containing start
    stack ← [start]
    while stack is not empty:
        u ← pop from stack
        for each neighbour v of u:
            if v is not in visited:
                add v to visited
                push v onto stack
    return visited
```

In both, a vertex is marked as visited **when it's discovered** (added to the frontier), not when it's explored. Section 9 shows why.

**Signals:**

- "Shortest path", "minimum number of steps/moves/transformations" in an unweighted graph or grid: **BFS**.
- "Can you reach", "connected", "number of islands/components/groups", "flood fill": either; DFS is common.
- "Cycle", "order the tasks", "is it possible to finish": DFS-based structure (and topological sort, chapter 20).
- "All paths", "every arrangement": backtracking DFS (chapter 16).
- A puzzle with states and moves (word ladder, sliding puzzle, lock combinations): BFS over states.

## 4. Worked Problem

**Shortest path in a grid.** A grid has open cells (`.`) and walls (`#`). Moving one step up, down, left or right costs 1. What's the fewest steps from the top-left cell to the bottom-right cell, or −1 if it can't be reached? The grid is up to 1,000 × 1,000.

### Brute force

Try every path: a DFS that explores every simple path (never revisiting a cell *on the current path*), and keeps the shortest that reaches the target. It's correct, and it's exponential: on an open 6 × 6 grid it took 5.9 s, against 0.027 s for 5 × 5. Useless beyond tiny grids, but a fine oracle for them, because it obviously considers every path.

### Bottleneck

The brute force re-explores the same cell many times, once for every path that reaches it. But the shortest distance to the target only depends on the shortest distance to each cell: if a cell can be reached in 5 steps, a path reaching it in 7 is useless. So each cell only needs to be reached **once, by a shortest route**. BFS does exactly that: it discovers cells in order of distance, so the first time it reaches a cell is along a shortest path.

### BFS on the grid

```text
function shortest_path(G):
    R ← number of rows; C ← number of columns
    dist ← map with dist[(0, 0)] = 0
    queue ← a deque containing (0, 0)
    while queue is not empty:
        (r, c) ← take from the front of queue
        if (r, c) = (R − 1, C − 1):
            return dist[(r, c)]
        for each (dr, dc) in up, down, left, right:
            (nr, nc) ← (r + dr, c + dc)
            if (nr, nc) is inside the grid and G[nr][nc] is open and (nr, nc) is not in dist:
                dist[(nr, nc)] ← dist[(r, c)] + 1
                add (nr, nc) at the back of queue
    return −1
```

![Breadth-first search distances on a small grid with walls: cells are numbered by their distance from the top-left start in rings, and the bottom-right corner is at distance 14, the length of a shortest path](../diagrams/ch19-bfs.svg)

Each cell is added to the queue at most once and each has at most four neighbours: O(R × C) time and memory.

> **Say it out loud.** "It's an unweighted shortest path, so BFS. I treat each open cell as a vertex with up to four neighbours, start a queue at the top-left, and record each cell's distance the first time I discover it. BFS discovers cells in order of distance, so the first time I pop the target, its distance is the answer. Every cell is processed once: O(rows × columns)."

## 5. Test It

Against the exhaustive brute force, on random grids up to 4 × 4 with about 30% walls (start and target kept open): BFS passes 30,000 tries.

Then a tempting shortcut: use DFS instead, and return the depth at which it first reaches the target. With BFS as the oracle (it's now trusted, and fast enough for bigger grids), on grids up to 6 × 6, DFS fails on the 8th try, on a 5 × 2 grid with no walls at all. Section 9.

Edge cases: a 1 × 1 grid (distance 0), a target walled off (−1), a single row or column, a grid that's all open.

## 6. What the Computer Did

The distance diagram above *is* the trace: BFS labels cells in the order 0, 1, 1, 2, 2, 2, 3, … because the queue always holds cells of at most two consecutive distances, d and d + 1, with all the d's in front. Look at the wall in the middle column: cells just to its right (distance 7, 8, 9) are close in space but far in steps, because the only way around is through the bottom row. BFS doesn't know anything about geometry; it just expands the frontier one ring at a time, and the rings bend around walls.

On a 1,000 × 1,000 grid with 20% walls, the search took 0.39 s and found the corner at distance 1,998, the length of a straight-ish path (999 steps down plus 999 across).

## 7. Why It Works

**BFS discovers vertices in order of distance.** The invariant: the queue holds vertices whose recorded distances are non-decreasing from front to back, and differ by at most 1. Taking a vertex at distance d from the front and appending its new neighbours at distance d + 1 keeps that true. So vertices come out of the queue in non-decreasing order of recorded distance.

**Recorded distances are shortest distances.** Suppose some vertex v had a recorded distance larger than its true shortest distance, and take the closest such v. Let u be the vertex just before v on a true shortest path; u is closer, so its recorded distance is correct, and it's one less than v's true distance. When u was taken from the queue, v was either already discovered (with a distance at most u's + 1, since vertices are discovered in order) or discovered right then with exactly u's + 1. Either way v's recorded distance is at most its true distance, a contradiction.

**Why DFS doesn't give shortest paths.** DFS discovers vertices in an order determined by which direction it tries first, not by distance. The first path it finds to the target is just the first one that order happened to produce.

**Cost.** Each vertex enters the frontier at most once (that's what marking on discovery guarantees) and each edge is examined once per endpoint: O(V + E). For a grid, V = R × C and E ≤ 4V, so O(R × C).

## 8. Measure

| grid | BFS | result |
|---|---|---|
| 250 × 250 | 0.018 s | 498 |
| 500 × 500 | 0.087 s | 998 |
| 1,000 × 1,000 | 0.39 s | 1,998 |

Linear in the number of cells: each doubling of the side quadruples the cells and the time. The exhaustive brute force, by contrast: 0.027 s at 5 × 5 and 5.9 s at 6 × 6, growing by a factor of 200 for 11 more cells.

## 9. Break It

**DFS for shortest paths.** Here's what DFS finds on the 5 × 2 open grid where it failed:

![On a 5 by 2 grid without walls, BFS distances reach the far corner at 5, while the path depth-first search happens to find first has 7 steps, because DFS order does not respect distance](../diagrams/ch19-dfs-bug.svg)

BFS's rings reach the far corner at distance 5. DFS, following its direction order, snakes back and forth and first arrives after 7 steps. Its answer is a real path, which is why it passes many tests (on most small grids, the snake happens to be shortest). The stress tester needed 8 tries and a grid with room to wander. DFS answers "can I get there?"; only BFS answers "how fast?".

**Marking visited too late.** If a cell is marked visited only when it's taken *out* of the queue, a cell discovered from two neighbours before being explored is added twice:

![Marking cells as visited when they are added to the queue adds each of 90,000 cells once; marking them only when removed adds 179,401 entries, because a cell with two explored neighbours is added twice](../diagrams/ch19-visited.svg)

On an open 300 × 300 grid, marking on discovery added 90,000 entries to the queue (one per cell); marking on removal added 179,401. The answer is still right (the duplicate is skipped when it comes out), but the queue holds up to twice as much, and in graphs with many edges per vertex, far more. With *no* visited set at all, the search never ends on any graph with a cycle. The stress tester catches that with a step limit (chapter 11).

**Recursive DFS on big grids.** A recursive flood fill on an all-land 100 × 100 grid raised `RecursionError` on this machine: the recursion follows a path that can be 10,000 cells long. Use the iterative version with an explicit stack for anything large.

## 10. Variations

**Number of islands.** Scan every cell; at each land cell that hasn't been visited, count one island and flood it (BFS or DFS) to mark all of its cells. O(R × C). Stress-tested against a union-find count (chapter 20) on 30,000 random grids.

![A 5 by 5 grid of land and water with each island coloured and numbered; a search started at each unvisited land cell marks one whole island, and the number of searches is the number of islands](../diagrams/ch19-islands.svg)

**Multi-source BFS.** "Every rotten orange rots its neighbours each minute; how long until all are rotten?" Put *all* the starting cells in the queue at distance 0. BFS then computes each cell's distance to the *nearest* source in one pass.

**Word ladder.** Change one letter at a time, each step a real word, from "hit" to "cog": the fewest steps. Words are vertices, one-letter changes are edges, and BFS finds the shortest chain. Generating neighbours (try each position with each letter, keep the ones in the word set) is the main work.

**Bipartite check.** Can the vertices be coloured with two colours so every edge joins different colours? BFS or DFS, colouring each newly discovered vertex the opposite of its discoverer; a conflict (an edge between same colours) means no.

**Cycle detection in a directed graph.** DFS with three states per vertex: unvisited, in progress (on the current path), done. An edge to an *in-progress* vertex closes a cycle. (In an undirected graph, any edge to a visited vertex other than the parent does.)

**Clone a graph.** BFS or DFS with a map from original vertex to its copy, creating each copy on first discovery (the same idea as copying a linked list with random pointers, chapter 13).

## 11. Exercises

Solutions are in Appendix C.

1. **Flood fill.** Change a cell's colour and every cell connected to it of the same colour. Iterative DFS. What happens if the new colour equals the old one, and how do you avoid an endless loop?
2. **Shortest path, with the path.** Extend `shortest_path` to return the cells on a shortest path, not just its length. *Hint: record each cell's parent when it's discovered.*
3. **Rotting oranges.** Implement multi-source BFS and return the minutes until every fresh orange is rotten, or −1. Stress-test it against a simulation that rots one minute at a time.
4. **Is the graph a tree?** Given n vertices and a list of undirected edges, decide whether they form a tree (connected, no cycles). What's the quick check on the number of edges?
5. **Knight moves.** The fewest knight moves between two squares on an n × n board. BFS over squares with eight move offsets. Check your answer for the corners of an 8 × 8 board.

## 12. Checkpoint

You should now be able to:

- Recognize graph problems from words like connected, reachable, steps, neighbours and routes, including grids and puzzle states.
- Build an adjacency list from an edge list, and generate grid neighbours on the fly.
- Write BFS with a queue and DFS with a stack, marking vertices visited on discovery.
- Choose BFS for shortest paths in unweighted graphs, and explain why DFS can't guarantee them.
- State and use the O(V + E) cost of both searches.
- Count connected components, run multi-source BFS, and avoid the recursion limit with iterative DFS.

Add to `kit/patterns`:

```text
signal: "fewest steps/moves", unweighted graph or grid
pattern: BFS with a queue; record distance on discovery; first arrival = shortest
example: shortest path in a grid (ch 19)

signal: "connected", "islands", "components", "reachable", "flood fill"
pattern: iterative DFS (or BFS) from each unvisited vertex; count the starts
example: number of islands (ch 19)
```

**Next:** [20. Ordering and Connectivity](20-ordering-and-connectivity.md): three classic algorithms on top of these searches: topological sort, union-find, and Dijkstra's shortest paths with weights.
