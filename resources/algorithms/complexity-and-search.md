# Complexity, recursion and searching

[Algorithms](README.md) · [Core resources](../README.md)

## Essential — count operations

For input size n, O gives an asymptotic upper bound, Ω a lower bound and Θ a matching pair of bounds. These symbols describe growth. Choose the best, average or worst case separately. For example, successful linear search takes one comparison in the best case and n in the worst. With equally likely positions its mean is (n+1)/2.

```text
for i = 1 through n
    for j = 1 through i
        visit(i, j)
```

For constant-time visits the total is 1 + 2 + … + n = n(n+1)/2, hence Θ(n²). Doubling a counter from 1 until it reaches n instead takes ceil(log₂ n) iterations. Add costs of consecutive phases. For nested loops count how many times the inner work actually runs.

## Essential — binary search

For ascending arrays, discard half the remaining positions after comparing the middle key. Start with inclusive bounds. If the key exists it remains inside the interval until found. Every failed comparison eliminates at least the midpoint, so the loop terminates.

```text
lo = 0
hi = length(A) - 1
while lo <= hi
    mid = lo + floor((hi - lo) / 2)
    if A[mid] == key
        return mid
    if A[mid] < key
        lo = mid + 1
    else
        hi = mid - 1
return -1
```

Search [2,5,8,12,16,23,38] for 16.

| lo | hi | mid | Value | Decision |
|---|---|---|---|---|
| 0 | 6 | 3 | 12 | Search 4–6 |
| 4 | 6 | 5 | 23 | Search 4–4 |
| 4 | 4 | 4 | 16 | Return 4 |

The iterative version uses Θ(1) extra space and Θ(log n) worst-case time. With duplicates it can return any match. To find the first, save each matching index and continue left.

## Important — recurrence trees

Recursive binary search on indices takes T(n) = T(n/2) + Θ(1), with Θ(1) at size one. There are about log₂ n halvings and one active call per level on descent. Without tail-call elimination, stack space is Θ(log n). Merge sort makes two half-size calls and spends Θ(n) merging. At depth d, 2ᵈ subarrays each cost proportional to n/2ᵈ, giving Θ(n) per level and Θ(n log n) overall.

## Original written practice

**Question.** For each of n rows a loop starts at j = 1 and doubles j while j ≤ n. How many visits for n = 8? Give a tight bound.

**Model answer.** Each row visits 1,2,4,8. There are 32 visits. In general the count is n(floor(log₂ n)+1), so the running time is Θ(n log n) for constant work per visit.
