# Synchronization and interprocess communication

[Operating systems](README.md) · [Core resources](../README.md)

## Essential — find the critical section

Interprocess communication (IPC) lets tasks exchange data. With shared memory, participants access a common region and must coordinate concurrent operations. Message passing uses send and receive operations through a channel such as a pipe or message queue. A pipe provides a byte stream, so applications may need a rule to separate records.

A **race condition** occurs when correctness depends on the timing of unsynchronized operations. Consider a simplified machine model with atomic individual loads and stores. Two workers increment a shared counter starting at 10.

| Step | Worker A | Worker B | Shared value |
|---|---|---|---:|
| 1 | Read 10 | | 10 |
| 2 | | Read 10 | 10 |
| 3 | Compute 11 | Compute 11 | 10 |
| 4 | Store 11 | | 11 |
| 5 | | Store 11 | 11 |

The correct total is 12. Protect the entire read-modify-write operation with one common mutex, or use an appropriate atomic increment. Protecting only the final store leaves the stale reads possible. This is an abstract trace. An ordinary unsynchronized C or C++ data race has undefined behaviour.

A critical section accesses shared state that must be protected. A classical solution seeks **mutual exclusion** (only one inside), **progress** (a free section cannot be indefinitely denied to all contenders) and **bounded waiting** (a waiting contender cannot be bypassed indefinitely).

## Important — choose the primitive

| Primitive | Purpose | Example |
|---|---|---|
| Mutex | Exclusive access with ownership | Protect a queue's internal links |
| Counting semaphore | Track permits with atomic wait and signal | Limit simultaneous access to three devices |
| Binary semaphore | Represent a zero-or-one permit | Notify another task of completion |
| Condition variable | Sleep until a protected condition may have changed | Wait while a queue is empty |

In the model below, wait takes a permit if available or blocks until one can be taken. Signal returns a permit or wakes a waiter. A mutex should be released by its owner. A semaphore can be signalled by a different participant. A condition-variable wait releases its associated lock while sleeping and reacquires it before returning. Recheck the condition in a loop.

## Worked problem — bounded buffer

For a capacity-N queue, initialize `empty = N`, `full = 0` and an unlocked mutex. Each producer reserves an empty slot. Each consumer reserves a filled slot. The mutex protects insertion, removal and index updates.

```text
Producer                         Consumer
produce item                     wait(full)
wait(empty)                      lock(mutex)
lock(mutex)                      remove item
insert item                      unlock(mutex)
unlock(mutex)                    signal(empty)
signal(full)                     consume item
```

For N = 2, two completed insertions move (empty,full) from (2,0) to (1,1) to (0,2). A third producer blocks on empty. One completed removal makes a permit available to it. The permit counts sum to N at rest. During an operation some permits may be reserved.

**Ordering matters.** If a producer instead locks the mutex and then waits for an empty slot in a full buffer, the consumer cannot acquire the mutex to free space. This is [deadlock](deadlocks.md).

## Original written practice

**Question 1.** Two tasks must print A before B, although B's task may start first. Give the initial semaphore value and operations.

**Model answer.** Initialize done to 0. The first task prints A and signals done. The second waits on done before printing B. If the signal arrives first, the available permit lets the later wait proceed.

**Question 2.** A readers-writers policy admits new readers whenever any reader is active. What can happen to a waiting writer?

**Model answer.** A continuous stream of overlapping readers can prevent the writer from acquiring exclusive access. This is starvation because other tasks still progress. A fair admission queue can prevent newer readers from indefinitely overtaking the writer.
