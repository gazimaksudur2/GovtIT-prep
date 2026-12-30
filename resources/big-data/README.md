# Big data

[Core resources](../README.md)

Start with the question the report must answer. Daily settlement, immediate alerts and long-term trend analysis have different timing and correctness requirements.

## Study sequence

- [ ] [Data architecture and analytics](architecture.md) — distinguish operational transactions, analytical workloads and storage designs.
- [ ] [Hadoop and distributed computation](distributed.md) — calculate storage and trace a MapReduce job.
- [ ] [Batch and stream processing](streams.md) — handle duplicate, late and reversing events in a worked example.

## Quick revision

| Calculation | Check before answering |
|---|---|
| Events per day | Convert rate to the correct time interval |
| Replicated storage | State units, retention, copies and overhead |
| Grouped total | Define the key and whether the input has duplicates |
| Event window | State whether time follows the event or its arrival |
| Reporting correction | Keep a trace of both the original and the adjustment |
