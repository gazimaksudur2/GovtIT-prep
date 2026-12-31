# Hash tables and graph representations

[Data structures](README.md) · [Core resources](../README.md)

## Essential — direct lookup by key

A hash function maps a key to a bucket. Distinct keys can collide. For table size 7 and h(k) = k mod 7, keys 10,17,24 all start at index 3.

- **Separate chaining** keeps a collection at each index. With tail insertion bucket 3 holds 10 → 17 → 24.
- **Linear probing** checks successive slots modulo 7. These keys occupy 3,4,5. A search for 24 compares all three. Long runs of occupied slots increase search cost.
- **Double hashing** uses a second hash as a step. A step coprime to the capacity visits every slot before repeating.

The load factor is entries divided by buckets, here 3/7. With good distribution and controlled load, expected lookup is O(1). In the worst case it is Θ(n). Chaining can exceed load 1. Open addressing needs a vacant slot to add a new entry without reusing a deleted slot or resizing. When capacity changes, recompute positions.

## Important — represent connections

A graph consists of vertices and edges. Directed edges have an orientation. Weights may encode cost. For undirected edges AB, AC, BD, CD, store neighbours twice.

```text
List            Matrix   A B C D
A → B,C            A     0 1 1 0
B → A,D            B     1 0 0 1
C → A,D            C     1 0 0 1
D → B,C            D     0 1 1 0
```

A matrix takes Θ(V²) space and tests adjacency in Θ(1). Ordinary adjacency lists take Θ(V+E) space and scan only degree(v) neighbours at v. For weighted graphs distinguish missing edges from weight zero. For directed graphs store outgoing neighbours and count incoming edges separately. See [graph algorithms](../algorithms/graphs.md).

## Original written practice

**Question 1.** Why can clearing slot 4 after deleting 17 break the earlier lookup?

**Model answer.** Searching from slot 3 stops at a never-used slot. Mark 4 as deleted so the search continues to 5. A later insertion may reuse 4 after checking for duplicates.

**Question 2.** An undirected network has 1,000 vertices and 1,500 edges without loops. Compare storage counts.

**Model answer.** A matrix has 1,000,000 cells. Lists need 1,000 headers and 3,000 neighbour entries, two per edge. These are entry counts, not byte sizes.

## Original written practice 3 — wrap around the table

With capacity 7 and linear probing, insert 5,12,19,26. Delete 12 and try to insert 19 again. Keys must be unique. Show the probe sequence and final load.

**Model answer.** All keys start at 5. They occupy 5,6,0,1 respectively. Mark 6 deleted. For 19, inspect 5, remember 6 as reusable and continue to 0. The key already exists, so leave 6 marked deleted. Three live keys remain, giving load 3/7. Stopping at 6 would create a duplicate.

## Original written practice 4 — direction and weight

Store A → B with weight 0, B → A with weight 2 and B → C with weight 4. Write a matrix and find the indegree of B.

**Model answer.** Rows give sources, columns give destinations. A dash means absent.

| From / To | A | B | C |
|---|---|---|---|
| A | – | 0 | – |
| B | 2 | – | 4 |
| C | – | – | – |

Column B contains one edge, so its indegree is 1. Summing that column gives zero weight and would miss the edge if used as a count.

**Revision.** Keep deleted slots distinct from never-used slots and zero-weight edges distinct from missing edges.
