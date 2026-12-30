# Deadlock and the Banker's algorithm

[Operating systems](README.md) · [Core resources](../README.md)

## Essential — distinguish blocked systems

A deadlock is a set of tasks each waiting for an event that only another blocked member can cause. A cycle between two single-instance resources is enough. For example, P holds the printer and waits for the scanner, while Q holds the scanner and waits for the printer.

| Necessary condition | Meaning | A way to break it |
|---|---|---|
| Mutual exclusion | A resource is usable by only one holder at a time | Share where feasible, for example by serving immutable copies |
| Hold and wait | A task keeps resources while requesting more | Request the whole set before starting |
| No preemption | A resource cannot be forcibly reclaimed | Reclaim resources whose state can be saved safely |
| Circular wait | A closed chain of tasks waits on one another | Acquire resources in a common increasing order |

In a resource allocation graph, P → R is a request and R → P is an assignment. With one instance per resource type, a cycle indicates deadlock. With multiple instances, an outside holder may release another instance and allow progress. A cycle alone is then insufficient.

## Important — choose a handling strategy

- **Prevention** structurally breaks at least one necessary condition. Ordering devices is simple but can reduce flexibility.
- **Avoidance** tests a proposed grant using information about possible future demand. The Banker's algorithm needs each process's maximum claim.
- **Detection and recovery** allow blocking, detect deadlock using actual outstanding requests, then reclaim resources, roll back or terminate a victim. Consider the cost of lost work and avoid repeatedly choosing the same victim.

Starvation can affect one process while the system keeps progressing. In livelock, contenders actively react to each other, for example repeatedly backing off in step, yet complete no useful work.

## Worked numerical — safety test

Resources are reusable and each process releases its allocation after finishing. Each pair lists units of resource types A and B. Total resources are (4,3). Sum the allocations, (3,2), and subtract to get Available = (1,1).

| Process | Allocation | Max | Need = Max − Allocation |
|---|---|---|---|
| P0 | (1,0) | (3,2) | (2,2) |
| P1 | (1,1) | (2,1) | (1,0) |
| P2 | (1,1) | (4,3) | (3,2) |

Start Work = Available. Pick an unfinished process whose Need is no greater than Work **in every component**. Simulate its completion by adding its current Allocation to Work. Mark it finished and repeat.

| Work before | Eligible process chosen | Allocation returned | Work after |
|---|---|---|---|
| (1,1) | P1 | (1,1) | (2,2) |
| (2,2) | P0 | (1,0) | (3,2) |
| (3,2) | P2 | (1,1) | (4,3) |

The sequence P1 → P0 → P2 establishes safety. Work ends at the original total. To see why Work increases by Allocation, imagine lending Need and then receiving both Need and Allocation back. The loan cancels out.

## Worked request — available but unsafe

P0 requests (1,0). It is within Need and Available. Tentatively subtract it from Available, add it to P0's Allocation and subtract it from P0's Need.

- New Work = (0,1).
- P0 now needs (1,2). P1 still needs (1,0) and P2 needs (3,2).
- Every remaining need requires at least one A. The safety test cannot start. Restore the original state and defer the grant.

An unsafe state lacks a guaranteed completion sequence under the maximum claims. It does not establish that all processes are already deadlocked.

## Original written practice

**Question.** From the original state, P1 requests (1,0). Can the system grant it? What if P1 requests (0,1) instead?

**Model answer.** For (1,0), tentative Work is (0,1). P1 needs (0,0) and can release its updated allocation (2,1), giving Work (2,2). P0 then P2 can finish. Grant the first request. The alternative (0,1) exceeds P1's remaining claim for B, which is zero, so reject it before running the safety test.
