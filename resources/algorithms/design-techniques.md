# Greedy choice, dynamic programming and backtracking

[Algorithms](README.md) · [Core resources](../README.md)

## Essential — choose a strategy

Divide and conquer solves smaller independent parts and combines results, as in merge sort. Greedy algorithms commit to a local choice. Dynamic programming (DP) stores solutions to recurring states. Backtracking explores choices, undoing each before trying another and pruning infeasible branches.

**Greedy example.** Schedule the maximum number of non-overlapping activities with intervals [1,3), [2,5), [3,4), [4,7). Choose the earliest finish, discard conflicts and repeat. Select [1,3), [3,4), [4,7). Endpoints may touch. Replacing the first activity in any optimum by the earliest finisher leaves at least as much room for the rest. This exchange justifies the choice for equal-value activities.

## Important — 0/1 knapsack

Capacity is 5. Items A,B,C have (weight,value) pairs (2,3), (3,4), (4,6). Each can be taken once. Let D[i,w] be the best value with the first i items and capacity w. With no items or zero capacity, value is zero for these positive weights.

For item weight t and value v, copy D[i−1,w] if t > w. Otherwise choose the larger of skipping and taking.

```text
D[i,w] = max(D[i−1,w], v + D[i−1,w−t])
```

| Items / capacity | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| None | 0 | 0 | 0 | 0 | 0 | 0 |
| A | 0 | 0 | 3 | 3 | 3 | 3 |
| A,B | 0 | 0 | 3 | 4 | 4 | 7 |
| A,B,C | 0 | 0 | 3 | 4 | 6 | 7 |

At capacity 5, taking C gives 6 + 0. Skipping C retains 7 from A+B. Greedily taking the highest-value item would lose one unit. The previous row prevents reuse. The table takes Θ(nW) time and space for integer capacity W. To use one row, update capacities downwards.

Top-down memoization caches recursive answers when first needed. Bottom-up tabulation fills states in dependency order as above.

## Original written practice

**Question.** Show why largest-coin-first can fail for denominations 1,3,4 and target 6. Give a recurrence for unlimited coins.

**Model answer.** Greedy gives 4+1+1. Two coins 3+3 suffice and no single coin equals 6. Let M[0]=0. For x > 0 take M[x] = 1 + min M[x−c] over available denominations c ≤ x. Values from zero to six are 0,1,2,1,1,2,2.

**Question.** How can backtracking prune a subset-sum search for target 6 with positive items 4,3,2?

**Model answer.** After choosing 4 and 3 the sum is 7. No remaining positive item can reduce it. Undo 3 and try 2, reaching 6. Negative items would invalidate this pruning rule.

## Original written practice 3 — reconstruct a selection

Use the knapsack table above at capacities 5 and 4. Name the selected items. Explain with numbers why a left-to-right update of a single row can fail.

**Model answer.** At capacity 5 the last two rows both give 7. Skip C. The previous row improves on 3, so take B and reduce capacity to 2. Take A for a total value of 4 + 3 = 7. At capacity 4, C improves 4 to 6 and consumes all capacity.

For a single row initially filled with zeros, processing A upwards writes 3 at capacity 2. At capacity 4 it then reads that updated 3 and writes 3 + 3 = 6. This uses A twice. A descending scan reads the previous item's values and leaves 3 at capacity 4 after A alone.

## Original written practice 4 — challenge a greedy rule

For intervals [0,4), [3,5), [4,8), a student always picks the shortest available activity. Does this maximize the number scheduled?

**Model answer.** The shortest interval [3,5) blocks both others, yielding one activity. Earliest finish takes [0,4) and then [4,8), yielding two. Check the endpoint convention before rejecting the second activity.
