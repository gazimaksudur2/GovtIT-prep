# CPU scheduling and Gantt charts

[Operating systems](README.md) · [Core resources](../README.md)

## Essential — define the quantities

Assume one CPU, one CPU burst per job, no I/O, zero switch cost and time in milliseconds. When choices tie, prefer earlier arrival, then smaller process number. For round robin, arrivals exactly at a slice boundary join the queue before the expired job returns to its tail.

| Process | Arrival (AT) | Burst (BT) |
|---|---:|---:|
| P1 | 0 | 7 |
| P2 | 2 | 4 |
| P3 | 4 | 1 |
| P4 | 5 | 4 |

- Completion time (CT) is the right endpoint of the final slice.
- Turnaround time (TAT) = CT − AT.
- Waiting time (WT) = TAT − BT under these no-I/O assumptions.
- Response time (RT) = first dispatch time − AT.

Use idle intervals if no job is ready. Do not subtract a later process's arrival from the entire chart.

## Worked comparison — same input, four policies

**First come, first served (FCFS).** Run the earliest arrival to completion. P3 waits seven milliseconds for a single millisecond of work. This illustrates the convoy effect.

```text
0 | P1 | 7 | P2 | 11 | P3 | 12 | P4 | 16
```

**Non-preemptive shortest job first (SJF).** P1 is the only available job at 0. At 7 choose P3. P2 and P4 tie at four units, so P2 goes first.

```text
0 | P1 | 7 | P3 | 8 | P2 | 12 | P4 | 16
```

**Shortest remaining time first (SRTF).** Reconsider on each arrival. At 2, P2 requires 4 while P1 still needs 5. At 4, P3 requires 1 while P2 needs 2. At 5, choose P2's remaining 2 ahead of P4's 4 and P1's 5.

```text
0 | P1 | 2 | P2 | 4 | P3 | 5 | P2 | 7 | P4 | 11 | P1 | 16
```

**Round robin (RR), quantum 2.** Dispatch the front of the ready queue for at most two milliseconds. A job completing early releases the CPU immediately. At time 4 the queue is P1, P3, P2. At time 6 it is P3, P2, P4, P1.

```text
0 P1 2 P2 4 P1 6 P3 7 P2 9 P4 11 P1 13 P4 15 P1 16
```

## Worked answer sheet

All vectors below use process order P1, P2, P3, P4. First show a full table for one policy.

| RR process | First start | CT | TAT | WT | RT |
|---|---:|---:|---:|---:|---:|
| P1 | 0 | 16 | 16 | 9 | 0 |
| P2 | 2 | 9 | 7 | 3 | 0 |
| P3 | 6 | 7 | 3 | 2 | 2 |
| P4 | 9 | 15 | 10 | 6 | 4 |

For P4, turnaround is 15 − 5 = 10. It spends 4 running, leaving 6 waiting. Its initial response takes only 9 − 5 = 4. The remaining 2 are waiting after preemption.

| Policy | CT vector | WT vector | Mean WT | Mean TAT | Mean RT |
|---|---|---|---:|---:|---:|
| FCFS | 7,11,12,16 | 0,5,7,7 | 4.75 | 8.75 | 4.75 |
| SJF | 7,12,8,16 | 0,6,3,7 | 4.00 | 8.00 | 4.00 |
| SRTF | 16,7,5,11 | 9,1,0,2 | 3.00 | 7.00 | 0.50 |
| RR | 16,9,7,15 | 9,3,2,6 | 5.00 | 9.00 | 1.50 |

Check each row using mean TAT = mean WT + mean BT. Here mean BT is 16/4 = 4 ms. Every chart completes 16 ms of useful work in 16 ms. Throughput is four jobs per 16 ms and utilization is 100% under the stated assumptions.

## Important — choose a policy

Priority scheduling selects the most urgent ready job. State whether smaller or larger numbers indicate higher priority and whether a new job may preempt. Indefinite postponement of a lower-priority job is starvation. Aging improves its priority as waiting increases.

A very large RR quantum approaches FCFS. A small quantum offers more frequent turns but can increase switching overhead. A multilevel feedback queue can move jobs between queues based on their observed behaviour, for example demoting a job that repeatedly consumes an entire quantum.

## Original written practice

**Question.** Reuse the arrival and burst table with non-preemptive priority scheduling. Priorities for P1 through P4 are 3, 2, 4, 1. Smaller means higher. Calculate mean waiting time.

**Model answer.** P1 runs from 0 to 7. Then P4 runs to 11, P2 to 15 and P3 to 16. Waiting times in process order are 0, 11 − 2 = 9, 15 − 4 = 11 and 7 − 5 = 2. Mean waiting is 22/4 = 5.5 ms. P4 cannot interrupt P1 under the given rule.
