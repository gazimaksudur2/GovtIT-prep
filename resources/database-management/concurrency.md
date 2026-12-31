# Concurrency control and serializability

[Database management systems](README.md) · [Core resources](../README.md)

## Essential — recognize anomalies

A schedule interleaves transaction operations while preserving each transaction's internal order. A serial schedule finishes one transaction before starting the next. A serializable schedule produces an outcome equivalent to some serial order under the chosen equivalence criterion.

| Anomaly | What happens |
|---|---|
| Lost update | Two users read 500. One writes 550 and the other writes 480 based on the old value. The intended 530 is lost. |
| Dirty read | T2 reads T1's uncommitted change, then T1 rolls back. |
| Non-repeatable read | T1 reads a row twice and sees different committed values after T2 updates it. |
| Phantom | Repeating a predicate query sees a changed set of matching rows after another transaction commits. |

For the usual textbook isolation levels, read uncommitted can allow dirty reads. Read committed excludes dirty reads. Repeatable read additionally prevents non-repeatable reads, while the standard minimum can still permit phantoms. Serializable requires equivalence to a serial execution. Engines may provide stronger guarantees than these minimums. Preventing dirty reads alone does not prevent a stale read-modify-write calculation.

## Worked problem — precedence graph

Write r1(X) for a read of X by T1 and w2(X) for a write by T2. Two operations conflict if they belong to different transactions, touch the same item and at least one is a write. For each conflict draw an edge from the earlier transaction to the later one. Read-read pairs add no edge.

```text
r1(X)  w1(X)  r2(X)  r2(Y)  w2(Y)  r1(Y)
```

1. On X, w1(X) precedes r2(X). Add T1 → T2.
2. On Y, w2(Y) precedes r1(Y). Add T2 → T1.
3. The cycle rules out conflict serializability. The X operations demand T1 first, while Y demands T2 first.

Acyclic graphs give a valid serial order by topological sorting. A cycle here concerns **conflict serializability**. A wait-for graph instead tracks who is currently blocked by whom.

## Important — lock protocols

A shared lock (S) permits reading. An exclusive lock (X) permits writing. Multiple shared holders can coexist. An exclusive request conflicts with either kind of lock held by another transaction.

Two-phase locking (2PL) has a growing phase for acquisition and a shrinking phase for release. Once a lock is released no new one may be acquired. This guarantees conflict serializability. Strict 2PL additionally retains exclusive locks until commit or abort, preventing others from reading or overwriting uncommitted writes. It can still deadlock.

Suppose T1 holds X(A) and requests X(B), while T2 holds X(B) and requests X(A). The wait-for edges form a cycle. Require both transfers to acquire accounts in increasing ID order to break circular wait. Alternatively detect the cycle, abort a victim and retry. Compare [OS deadlock handling](../operating-systems/deadlocks.md).

Multiversion concurrency control (MVCC) retains versions so readers can see an appropriate snapshot while updates proceed. The visibility and conflict rules determine the isolation guarantee. A snapshot alone does not guarantee serializability.

## Important — commit order

If T2 reads a value written by T1, a recoverable schedule requires T1 to commit before T2 commits. A cascadeless schedule further requires T1 to commit before T2 reads that value. A strict schedule also prevents another transaction from overwriting an uncommitted write. These tests concern recovery and should be checked separately from the precedence graph.

## Original written practice

**Question 1.** Analyze `r1(A) w1(A) r2(A) w2(B) r3(B) c1 c2 c3`, where c means commit. Give the conflict-equivalent serial order and decide whether the schedule is recoverable and cascadeless.

**Model answer.** The edges T1 → T2 on A and T2 → T3 on B give the serial order T1,T2,T3. The commits follow the dependencies, so the schedule is recoverable. Both dependent reads occur before the writers commit. It is therefore vulnerable to cascading aborts.

**Question 2.** A transaction locks A, locks B, releases A and then requests C. Which rule fails?

**Model answer.** Releasing A starts the shrinking phase. Acquiring C afterwards violates 2PL. Acquire all remaining required locks before the first release or keep locks through transaction completion.

## Original written practice — two accounts, two orders

Let X and Y be account balances. Read the schedule left to right. Each transaction reads both accounts and writes only one. Determine conflict serializability and repair the order without changing either transaction's internal steps.

```text
R1(X) R2(Y) R1(Y) R2(X) W1(X) W2(Y)
```

**Model answer.** R2(X) before W1(X) gives 2 → 1. R1(Y) before W2(Y) gives 1 → 2. The cycle rules out conflict serializability even though the writes target different accounts. Read-read pairs add no edges.

Move R2(X) just after W1(X). Now W1(X) precedes R2(X) and R1(Y) precedes W2(Y). Both edges point 1 → 2. The early R2(Y) conflicts with no action of transaction 1 because transaction 1 only reads Y. This argument concerns operation order alone. Commit and recovery rules require separate checks.
