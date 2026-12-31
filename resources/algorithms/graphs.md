# Graph traversal, shortest paths and spanning trees

[Algorithms](README.md) · [Core resources](../README.md)

## Essential — traversal

Use the [adjacency lists](../data-structures/hashing-and-graphs.md) for undirected edges AB, AC, BD, CD. Start at A and consider neighbours alphabetically.

- **BFS** marks each vertex when enqueuing it. Remove the front and enqueue unseen neighbours. Queue states are [A] → [B,C] → [C,D] → [D] → []. Order A,B,C,D. The first discovery of D through B gives distance 2. FIFO processes vertices in increasing edge distance.
- **DFS** marks on entry and recursively visits each unseen neighbour before returning. The call path A → B → D → C gives order A,B,D,C. DFS supports cycle detection. In a directed graph an edge to a vertex still on the recursion stack indicates a cycle.

For disconnected graphs restart at unseen vertices. With adjacency lists each vertex and edge is examined a constant number of times across a full traversal. Time is Θ(V+E), auxiliary space O(V). With a matrix, scanning every row costs Θ(V²).

## Important — weighted graph

Consider undirected edges AB=4, AC=1, CB=2, BD=1, CD=5. Dijkstra’s algorithm starts with source distance zero and all others infinite. Finalize the unsettled vertex with least tentative distance. For each neighbour v of u, replace d[v] and its predecessor if d[u] + weight(u,v) is smaller. This update is called relaxation.

| Just finalized | A | B | C | D |
|---|---|---|---|---|
| A | 0 | 4 | 1 | ∞ |
| C | 0 | 3 | 1 | 6 |
| B | 0 | 3 | 1 | 4 |
| D | 0 | 3 | 1 | 4 |

Follow predecessors backwards to recover A → C → B → D. Nonnegative weights ensure later paths cannot improve a finalized distance. With adjacency lists and an indexed binary heap the time bound is O((V+E) log V). For directed graphs with negative edges, Bellman–Ford relaxes every edge up to V−1 rounds. A further possible improvement signals a reachable negative cycle.

## Important — minimum spanning tree

A minimum spanning tree connects all vertices of a connected undirected graph with V−1 edges at minimum total weight. Kruskal sorts edges and accepts each that connects separate components. Here AC and BD cost 1 each. CB costs 2 and joins the components. Stop at three edges, total 4. Sorting dominates at O(E log E) with efficient disjoint sets. Prim instead grows one tree by repeatedly taking the cheapest edge crossing from the tree to an outside vertex.

## Original written practice

**Question.** With AB=2, AC=2 and BC=1, must a shortest-path tree from A minimize total edge weight?

**Model answer.** No. Direct routes AB and AC each cost 2, giving a shortest-path tree of total 4. A minimum spanning tree uses BC and either direct edge, total 3. The indirect route from A then costs 3.

Continue with [weighted graph traces](weighted-graph-traces.md) to compare the choices on one network.
