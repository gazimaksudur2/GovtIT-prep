# Written practice — branch reporting during an outage

[AD (ICT) written guide](README.md) · [Syllabus](../syllabus.md)

**Original practice, 15 suggested marks.** All people, service rules, timings and marks in this case are fictional. This short exercise covers part of the ICT syllabus. It is independent of the official section allocation.

## Case

A bank's internal portal shows a branch name, account count and combined balance. The download also includes customer names and contact numbers, although the report's stated purpose is to compare branch totals. Staff may read reports only for their current branch. A separate checker must approve each adjustment. A staff member has transferred from North to Central. The directory reflects the move but an older application session still lists North.

At 10:00 the monitoring team sees a successful sign-in and a denied North report request from that staff account. At 10:05 a separate power fault at one host stops the service. No evidence connects the two events. Three application VMs currently share that host.

| Quantity | Exercise value |
|---|---|
| RPO | 10 minutes |
| RTO from interruption to accepted service | 45 minutes |
| Latest verified recoverable data point | 09:52 |
| Login becomes available | 10:32 |
| Report totals reconciled and service accepted | 10:54 |
| Peak request rate | 240 requests per second |
| Planned capacity of one VM | 90 requests per second |
| Available independent hosts after redesign | Two |

Assume no additional log replay. Each host can run three VMs. Each surviving VM can carry its planned load, traffic can be redirected immediately, and database and network capacity are sufficient.

## Questions

1. **Identity and evidence, 3 marks.** Explain why a successful sign-in can coexist with the denial. Identify one action to take about the old session and one conclusion the observed events do not justify.
2. **Data and software controls, 4 marks.** Specify the minimum export fields. Give one server-side authorization rule, one rule for adjustment approval and one test that checks the transfer of the staff member.
3. **Recovery, 4 marks.** Calculate the data gap and restoration time. State whether each target was met and quantify the margin. Explain which event ends the recovery interval.
4. **Virtualization and resilience, 4 marks.** Calculate the minimum number of VMs needed to serve the peak after either host fails. Show placement. Give one remaining dependency to investigate and one reason to keep an independent backup.

Write the decisions and calculations before opening the [model answers and marking guide](report-service-solution.md).
