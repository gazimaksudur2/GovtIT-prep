# Effort estimates, critical paths and PERT

[Software engineering](README.md) · [Core resources](../README.md)

## Essential — keep the units visible

Effort measures labour, often in person-months. Duration measures calendar time. Cost combines labour rates and other expenses. Productivity measures delivered output per unit of effort.

Suppose an exercise estimates 24 person-months and a duration of six months. Average staffing is 24/6 = 4 full-time equivalents. At BDT 80,000 per person-month the labour budget is BDT 1,920,000. For 120 function points, estimated productivity is 120/24 = 5 function points per person-month.

Lines of code measure implementation size and depend on language and style. Function points estimate user-visible functionality from inputs, outputs, queries and data groups. Either approach needs relevant historical data for a credible effort estimate. Doubling staffing need not halve the duration because some activities depend on others.

## Worked example — critical path method

Assume activities start as soon as prerequisites finish. Time starts at day 0. All durations are in days. There are sufficient people to run parallel activities.

| Task | Work | Predecessors | Duration |
|---|---|---|---:|
| A | Agree scope | None | 2 |
| B | Build service | A | 5 |
| C | Build screen | A | 3 |
| D | Integrate | B and C | 2 |
| E | Acceptance | D | 1 |

```text
         B (5)
       /       \
A (2)           D (2) → E (1)
       \       /
         C (3)
```

For the forward pass take the maximum predecessor finish as the earliest start (ES). Add duration to get earliest finish (EF). D waits for both branches, so it starts at max(7,5) = 7.

For the backward pass set the last task's latest finish (LF) to the earliest project completion. Subtract duration to get latest start (LS). With multiple successors take the minimum successor LS as the current LF. Total float is LS − ES.

| Task | ES | EF | LS | LF | Total float |
|---|---:|---:|---:|---:|---:|
| A | 0 | 2 | 0 | 2 | 0 |
| B | 2 | 7 | 2 | 7 | 0 |
| C | 2 | 5 | 4 | 7 | 2 |
| D | 7 | 9 | 7 | 9 | 0 |
| E | 9 | 10 | 9 | 10 | 0 |

The critical path is A → B → D → E, taking 10 days. The other path takes 8 days. Adding all durations would incorrectly count overlapping work twice. A delay of two days to C consumes its float and makes both paths critical.

## Important — uncertain activity durations

The classical PERT approximation uses an optimistic estimate a, most likely estimate m and pessimistic estimate b. The expected time is (a + 4m + b)/6. The approximate variance is ((b − a)/6)².

For a = 2, m = 5 and b = 14 days, the expected time is (2 + 20 + 14)/6 = 6 days. The standard deviation is 2 days and the variance is 4 days². For independent activities on a fixed path, add variances before taking the square root to obtain the path's standard deviation.

## Original written practice

**Question 1.** Task C now takes six days instead of three. Recalculate the completion time and identify the new critical path.

**Model answer.** C finishes at day 8 while B finishes at day 7. D starts at 8 and finishes at 10. E finishes at 11. The critical path is A → C → D → E. The three-day increase consumes two days of float and delays completion by one day.

**Question 2.** A problem supplies the effort model E = 2.4 × K^1.05 person-months for size K in thousands of lines. Estimate the effort for 10,000 lines, and average staffing for a nine-month schedule.

**Model answer.** K = 10. Effort is approximately 2.4 × 11.22 = 26.93 person-months. Average staffing is 26.93/9 ≈ 2.99 full-time equivalents. Use the coefficients supplied for the model and preserve units when converting from lines.
