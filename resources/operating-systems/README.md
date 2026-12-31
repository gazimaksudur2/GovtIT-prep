# Operating systems

[Core resources](../README.md)

An operating system manages processors, memory, storage and devices. It gives programs useful abstractions such as processes, virtual addresses and files. In a numerical answer, state the policy before calculating. A different tie rule or initial state can change an otherwise correct trace.

## Study sequence

- [ ] [Processes, threads and system calls](processes.md) — draw the state transitions and predict process creation.
- [ ] [CPU scheduling](scheduling.md) — draw four Gantt charts from the same arrivals.
- [ ] [Recalculate schedules after changing a boundary rule](scheduling-practice.md).
- [ ] [Synchronization and IPC](synchronization.md) — identify a lost update and order semaphore operations.
- [ ] [Deadlocks and the Banker's algorithm](deadlocks.md) — compute remaining needs and a safe sequence.
- [ ] [Memory management and paging](memory.md) — allocate holes, split addresses and calculate translation time.
- [ ] [Virtual memory and page replacement](replacement.md) — trace FIFO, LRU and optimal replacement.
- [ ] [Compare three and four frames on one reference string](frame-practice.md).
- [ ] [File systems and disk scheduling](storage.md) — count block accesses and head movement.

## Quick revision

| Given | Write down first | Common mistake |
|---|---|---|
| CPU bursts | Arrival, burst and preemption rule | Selecting a job before it arrives |
| Allocation matrix | Need = Max − Allocation | Adding Need to Work when a process finishes |
| Virtual address | Page size in bytes | Replacing the offset during translation |
| Reference string | Empty frames and replacement policy | Reordering FIFO on a hit |
| Disk queue | Initial head, direction and endpoints | Charging LOOK for travel to the physical end |

## Further reading

Silberschatz, Galvin and Gagne, *Operating System Concepts*, tenth edition, chapters 2–10 on system interfaces, processes, concurrency and memory, and chapters 11–14 on storage and files. Arpaci-Dusseau and Arpaci-Dusseau, *Operating Systems: Three Easy Pieces*, sections on virtualization, concurrency and persistence.
