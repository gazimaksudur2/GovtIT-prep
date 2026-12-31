# Choosing a route or connecting every branch

[Algorithms](README.md) · [Traversal and relaxation](graphs.md)

## Essential — identify the quantity being minimized

Four fictional branches share undirected links AB = 4, AC = 3, BC = 2, BD = 3 and CD = 6. Interpret weights as delay in milliseconds for routing, or as installation cost in thousands of taka for construction. Solve each problem separately.

```text
A ──4── B
│     ╱ │
3   2   3
│ ╱     │
C ──6── D
```

### Route from A with Dijkstra

Write each tentative distance with its predecessor. An entry such as 4/A means distance 4 via A. Each row follows relaxation from the selected vertex.

| Finalized | A | B | C | D |
|---|---|---|---|---|
| A | 0 | 4/A | 3/A | ∞ |
| C | 0 | 4/A | 3/A | 9/C |
| B | 0 | 4/A | 3/A | 7/B |
| D | 0 | 4/A | 3/A | 7/B |

At C, reaching B through C would cost 3 + 2 = 5, so keep 4. At B, replace 9 by 4 + 3 = 7. Reading backwards from D gives D ← B ← A. The fastest route takes 7 ms. The predecessor tree uses links AC, AB and BD.

### Connect the branches with Prim

Start with A. At each step compare individual links with exactly one endpoint in the current tree.

| Current vertices | Eligible links | Add | Running cost in thousands of taka |
|---|---|---|---:|
| A | AB 4, AC 3 | AC | 3 |
| A,C | AB 4, BC 2, CD 6 | BC | 5 |
| A,C,B | BD 3, CD 6 | BD | 8 |

The decisive difference is the choice at C. Prim pays only 2 for the new link to B. It does not charge the 3 already spent reaching C. Installing the shortest-path tree would cost 3 + 4 + 3 = 10 thousand taka. The cheaper tree gives an A-to-D delay of 3 + 2 + 3 = 8 ms.

**Cost bound.** With adjacency lists and an indexed binary heap, each algorithm scans O(E) edge entries and makes at most V removals and O(E) key decreases. Each heap change costs O(log V), giving O((V + E) log V) time and O(V) auxiliary space. With a matrix and linear minimum selection, V rounds each scan up to V entries for selection and V for updates, giving Θ(V²) on this connected graph.

## Important — directed edges with a negative weight

For a separate cost problem use directed edges in this order. There is no return edge.

```text
B → D (3)    C → B (−4)    A → C (5)    A → B (2)
```

Ordinary Dijkstra would finalize B at 2 before examining C, missing 5 − 4 = 1. Use Bellman–Ford. Start with distance zero at A. Scan all edges in the stated order, immediately recording each improvement.

| Completed passes | A | B | C | D | Changes |
|---|---:|---:|---:|---:|---|
| 0 | 0 | ∞ | ∞ | ∞ | Initial |
| 1 | 0 | 2 | 5 | ∞ | Only edges from A can improve a distance |
| 2 | 0 | 1 | 5 | 5 | D receives 2 + 3 before B improves |
| 3 | 0 | 1 | 5 | 4 | D receives 1 + 3 |

The path A → C → B → D costs 4. Without a reachable negative cycle a shortest simple path needs at most V − 1 edges. Each pass guarantees progress by at least one edge along such paths. The worst case uses V − 1 scans of E edges plus a final check, O(VE) time and O(V) extra storage. Skip edges whose source is unreachable.

## Original written practice 1

Apply Kruskal to the branch graph. Then change AB to 1 and recompute the minimum installation cost.

**Model answer.** Initially take BC, AC and BD for 2 + 3 + 3 = 8. Either order of the weight-three edges works. After the change take AB and BC. Skip AC because it closes a cycle. Take BD to reach D. Total cost is 1 + 2 + 3 = 6 thousand taka.

## Original written practice 2

Scan the directed edges in order A → C, C → B, B → D, A → B. How many passes until all distances first become correct? What if D → C with weight zero is added?

**Model answer.** One in-place pass gives C = 5, B = 1 and D = 4. A further unchanged pass can certify convergence. With the added edge, C → B → D → C costs −4 + 3 + 0 = −1. It is reachable from A, so repeated trips lower costs without bound for B, C and D.

**Revision.** Write the objective, direction, source and edge order. A spanning tree on four vertices must have three edges. For a path, sum only the edges along the requested route.

References — Princeton's [shortest paths](https://algs4.cs.princeton.edu/44sp/index.php) and [indexed-heap Prim implementation](https://algs4.cs.princeton.edu/code/edu/princeton/cs/algs4/PrimMST.java.html).
