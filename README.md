# princeton-algorithms

My implementations and notes from Princeton's **Algorithms, Part I** (Sedgewick and Wayne,
Coursera), my first formal data structures and algorithms course and my first Java.

## What's implemented

| Area | Code |
| --- | --- |
| Union-find | Quick-find, quick-union, weighted quick-union with path compression; percolation Monte Carlo (`Percolation`, `PercolationStats`) |
| Stacks and queues | Array and linked-list stacks, `Deque`, `RandomizedQueue`, randomized priority queue |
| Sorting and selection | `Quicksort`, `QuickSelect`, nuts-and-bolts matching, dynamic median |
| Search trees | `BinarySearchTree`, left-leaning `RedBlackBST`, binary search |
| Geometry | Collinear points, brute force and sort-based (`collinearPoints/`); 2-d tree with range search and nearest neighbour (`kdtree/`) |
| Graph search | A* solver for the 8-puzzle with Hamming and Manhattan priorities (`8puzzle/`) |
| Interview questions | Social-network connectivity, successor with delete, 3-sum, number of islands (`interview-questions/solutions/`) |

Notebooks in `materials/` and `interview-questions/` hold my lecture and textbook notes.

## Running

The code uses the course's `algs4.jar` (in `src/`):

```bash
cd src
javac -cp algs4.jar Percolation.java PercolationStats.java
java -cp algs4.jar:. PercolationStats 200 100
```

In IntelliJ, mark `src/` as a source folder and add `src/algs4.jar` as a module dependency.
