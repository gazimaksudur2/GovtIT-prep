# CPU scheduling with idle time and simultaneous arrivals

[Operating systems](README.md) · [Scheduling formulas and policies](scheduling.md)

## Essential — original written practice 1

Four requests need one CPU burst each. All times are milliseconds. There is one processor, no I/O and no switching overhead. For equal remaining times choose the earlier arrival. In round robin (RR), put arrivals at a slice boundary ahead of the job returning to the queue.

| Job | Arrival | Burst |
|---|---:|---:|
| P1 | 1 | 5 |
| P2 | 3 | 2 |
| P3 | 4 | 1 |
| P4 | 11 | 2 |

Draw schedules for first come first served (FCFS), shortest remaining time first (SRTF) and RR with quantum 2. Find mean waiting and response time. Which policy starts every request within one millisecond of arrival?

### Worked reasoning

Include idle intervals on the same time axis. The left number begins a segment and the right number ends it.

```text
FCFS  0 idle 1 P1 6 P2 8 P3 9 idle 11 P4 13
SRTF  0 idle 1 P1 3 P2 5 P3 6 P1 9 idle 11 P4 13
RR    0 idle 1 P1 3 P2 5 P1 7 P3 8 P1 9 idle 11 P4 13
```

For SRTF, P1 has three milliseconds left at time 3. P2 needs two and preempts it. At time 4, P2 and P3 each need one. The arrival rule keeps P2 running. At time 5, P3 beats P1.

For RR, list the ready queue immediately before dispatch, with its head on the left.

| Time | Queue | Explanation |
|---:|---|---|
| 1 | P1 | First arrival |
| 3 | P2, P1 | P2 arrives at the boundary |
| 5 | P1, P3 | P2 finishes, P3 joined during its slice |
| 7 | P3, P1 | P1 still needs one unit |
| 8 | P1 | P3 finishes |
| 9 | Empty | No ready work until time 11 |
| 11 | P4 | Last arrival |

Waiting = completion − arrival − burst. Response = first start − arrival. For P1 under RR these give 9 − 1 − 5 = 3 and 1 − 1 = 0. A job can wait after its first response.

### Model answer

Each vector follows P1, P2, P3, P4 order. All times are in ms.

| Policy | Completion | Waiting | Response | Mean wait | Mean response |
|---|---|---|---|---:|---:|
| FCFS | 6,8,9,13 | 0,3,4,0 | 0,3,4,0 | 7/4 = 1.75 | 7/4 = 1.75 |
| SRTF | 9,5,6,13 | 3,0,1,0 | 0,0,1,0 | 4/4 = 1 | 1/4 = 0.25 |
| RR | 9,5,8,13 | 3,0,3,0 | 0,0,3,0 | 6/4 = 1.5 | 3/4 = 0.75 |

Only SRTF meets the one-millisecond response target for every job here. The RR **mean** is below one, but P3 waits three milliseconds.

## Important — original written practice 2

Change only the RR boundary rule. Put the expired job back before processing arrivals at the same instant. Recompute mean waiting time.

**Model answer.** At time 3 the order becomes P1,P2. P3 arrives at 4, before P1 returns again at 5.

```text
0 idle 1 P1 3 P1 5 P2 7 P3 8 P1 9 idle 11 P4 13
```

Completions are 9,7,8,13. Waiting times are 3,2,3,0. The mean rises to 8/4 = 2 ms. Mark the slice boundary even when the same job immediately resumes.

## Original written practice 3 — choose the measurement interval

Calculate utilization from time 0 through completion and again starting at the first arrival.

**Model answer.** Busy time is 5 + 2 + 1 + 2 = 10 ms. The full interval gives 10/13 ≈ 76.92%. Starting at time 1 gives 10/12 ≈ 83.33%. Both include the idle gap from 9 to 11.

**Revision.** Add burst lengths and idle time to verify the last endpoint. Check the maximum response individually when a target applies to every job.

Further reading — [Operating Systems: Three Easy Pieces, Scheduling](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf).
