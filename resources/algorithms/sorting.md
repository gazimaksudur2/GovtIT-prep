# Sorting methods and hand traces

[Algorithms](README.md) · [Core resources](../README.md)

## Essential — compare the methods

A stable sort keeps records with equal keys in their original relative order. For example, sorting by branch after sorting by time retains time order within each branch if the second sort is stable.

| Standard array method | Best | Average | Worst | Extra space | Stable |
|---|---|---|---|---|---|
| Bubble with early stop | Θ(n) | Θ(n²) | Θ(n²) | Θ(1) | Yes |
| Selection by swapping | Θ(n²) | Θ(n²) | Θ(n²) | Θ(1) | No |
| Insertion | Θ(n) | Θ(n²) | Θ(n²) | Θ(1) | Yes |
| Merge | Θ(n log n) | Θ(n log n) | Θ(n log n) | Θ(n) | Yes |
| Quicksort, two recursive calls | Θ(n log n) | Θ(n log n) | Θ(n²) | Θ(log n) balanced, Θ(n) worst stack | No |
| Heap, iterative repair and distinct keys | Θ(n log n) | Θ(n log n) | Θ(n log n) | Θ(1) | No |

Assume random permutations of distinct keys for average costs. Stable implementations avoid swapping equals or take the left equal key first in a merge.

## Worked passes

Sort [5,2,4,1] in ascending order.

| Pass | Insertion extends a sorted prefix | Selection places the smallest remaining key | Bubble moves largest right |
|---|---|---|---|
| 1 | 2 5 4 1 | 1 2 4 5 | 2 4 1 5 |
| 2 | 2 4 5 1 | 1 2 4 5 | 2 1 4 5 |
| 3 | 1 2 4 5 | 1 2 4 5 | 1 2 4 5 |

Selection still scans the suffix even when sorted. Insertion shifts only larger predecessors, making nearly sorted data inexpensive.

## Important — faster sorts

- **Merge sort** splits into halves, sorts each recursively, then repeatedly takes the smaller front item. Merging [2,5] and [1,4] takes 1,2,4 and copies 5.
- **Quicksort** partitions around a pivot and sorts the two sides. With last pivot 1, scan [5,2,4] for smaller keys. None qualifies, so swap 1 with 5 to obtain [1,2,4,5]. Repeated extreme pivots cost (n−1)+(n−2)+…+1 comparisons. Random pivot selection reduces the chance of repeatedly poor splits.
- **Heapsort** builds a [max-heap](../data-structures/heaps.md) bottom-up in Θ(n). Most nodes are near the leaves and require little repair. Exchange the root with the last active item, shrink the heap and restore order. Each removal places one maximum permanently.
- **Counting sort** counts occurrences across k possible integer keys. Cumulative counts give output positions. Scanning input backwards when filling output preserves ties. Time and space are Θ(n+k), which is expensive for a huge sparse range.

## Original written practice

**Question.** Show why swap-based selection sort can be unstable for [3a,3b,1]. Choose a stable alternative with guaranteed O(n log n) time.

**Model answer.** The first swap gives [1,3b,3a], reversing the equal keys. Merge sort with left-first tie handling preserves their order and meets the bound using Θ(n) auxiliary storage.

## Original written practice 2 — stable counting sort

Sort records [2a,0b,2c,1d,0e] by numeric key. Letters identify arrival order. Use one-based output positions.

**Model answer.** Counts for keys 0,1,2 are [2,1,2]. Prefix sums [2,3,5] give the last available position for each key. Scan backwards and decrement the selected position after use.

| Record | Position | Remaining end positions |
|---|---:|---|
| 0e | 2 | 1,3,5 |
| 1d | 3 | 1,2,5 |
| 2c | 5 | 1,2,4 |
| 0b | 1 | 0,2,4 |
| 2a | 4 | 0,2,3 |

Output [0b,0e,1d,2a,2c] keeps both ties in arrival order. A forward scan with these same decrementing positions would reverse both pairs.

## Original written practice 3 — partition costs

Use the last key as pivot and compare each other key once with it. For [1,2,3,4,5], count comparisons over the entire quicksort. Compare with stable insertion sort.

**Model answer.** Every pivot stays at the end. The remaining sizes are 4,3,2,1 and the partition comparisons total 4 + 3 + 2 + 1 = 10. Insertion sort compares each new key once with its predecessor, giving four key comparisons and no shifts. Exclude loop conditions from both counts.
