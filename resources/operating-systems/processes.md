# Processes, threads and system calls

[Operating systems](README.md) · [Core resources](../README.md)

## Essential — from program to running process

A program is a stored set of instructions. A process is an executing instance with an address space, resources and execution state. Two launches of the same program can have separate variables and file handles.

A process control block (PCB) holds or references information the kernel needs to manage a process, including its identifier, state, scheduling information, memory mappings and open resources. A context switch saves one execution context and restores another, including the program counter and registers. The time spent switching is overhead.

```text
New ──admit──→ Ready ──dispatch──→ Running ──exit──→ Terminated
                 ↑                    │
                 ├────preemption──────┤
                 │                    ↓ wait for I/O
                 └────I/O complete── Waiting
```

A ready process can run as soon as a CPU is allocated. A waiting process needs an event even if a CPU is free. A disk read may move a running process to waiting. When the device completes the request, the process becomes ready. The scheduler chooses when it runs next.

## Essential — process versus thread

| Property | Separate processes | Threads within one process |
|---|---|---|
| Address space | Normally distinct | Shared code, data and heap |
| Execution state | Each has at least one execution context | Each has its own registers, program counter and stack |
| Communication | Pipes, messages or mapped shared memory | Ordinary shared variables with synchronization |
| Failure isolation | Usually stronger | A faulty thread can damage shared state |

Concurrency means multiple tasks make progress over overlapping periods. Parallelism means simultaneous execution, for example on two cores. A time-shared single core can provide concurrency.

## Important — kernel services and execution modes

User mode restricts privileged operations. A system call requests a kernel service such as reading a file. A timer interrupt can return control to the kernel for scheduling. A page fault is a synchronous exception caused by the current instruction. A mode transition can return to the same thread, so it need not cause a context switch.

| System style | Goal | Example |
|---|---|---|
| Batch | Process queued work with little interaction | Overnight report generation |
| Time sharing | Give active users prompt responses | Interactive terminals |
| Hard real time | Meet mandatory deadlines | A controller with a strict response deadline |
| Soft real time | Limit deadline misses that reduce quality | Audio playback |

## Worked trace — process creation

In a POSIX-style model, a successful `fork()` returns zero in the new child and the child's positive process ID in the parent. Both continue after the call. `exec` replaces the calling process image on success, while `wait` lets a parent collect child status.

```text
x = 5
pid = fork()
if pid == 0
    x = x + 2
else
    x = x - 1
print x
```

Assume the fork succeeds and x is an ordinary process-local variable. The parent prints 4 and the child prints 7 in either order. Each updates its own copy. A system may initially share physical pages and copy them on a write. That optimization preserves separate logical values.

An exited child whose status has not been collected can remain as a zombie. A living child whose parent exits is an orphan and is adopted by another process in the Unix model.

## Original written practice

**Question.** Starting with one process, execute two unconditional successful fork calls followed by one print statement. How many processes reach the print? What if only the original parent executes the second call?

**Model answer.** The first call creates two execution paths and both fork again, giving four processes and three new children in total. If only the original parent forks the second time, there are three processes and two new children. Count paths reaching each call before multiplying.
