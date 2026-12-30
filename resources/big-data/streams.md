# Batch processing, streaming and reconciliation

[Big data](README.md) · [Core resources](../README.md)

## Essential — match timing to purpose

Batch processing works on a bounded collection, for example all cleared items for one completed cycle. Stream processing handles events continuously, for example a live estimate of queued items. A stream result can be provisional while delayed events are still arriving. Both approaches can coexist.

| Term | Meaning |
|---|---|
| Event time | When the business event occurred |
| Processing time | When a worker handled the event |
| Tumbling window | Consecutive non-overlapping intervals, for example every five minutes |
| Sliding window | Overlapping periods, for example the last ten minutes recalculated every minute |
| Watermark | An estimate of event-time progress used to decide when to produce window results |
| Backpressure | Slowing input or upstream work when a downstream stage cannot keep up |

An event at 09:04:58 arriving at 09:06 belongs to the 09:00–09:05 event-time window if the start is inclusive and the end exclusive. A late-data policy might revise the result or direct the event to a correction process. State the policy before calculating totals.

## Worked program — duplicate delivery and a reversal

A worker receives a repeated event after a retry. A reversal has its own unique event ID and a negative amount. Assume the upstream ledger already validated each reversal. All amounts use one currency in whole units.

```python
def totals(events):
    seen = {}
    result = {}
    for event_id, branch, amount in events:
        value = (branch, amount)
        if event_id in seen:
            if seen[event_id] != value:
                raise ValueError("conflicting event")
            continue
        seen[event_id] = value
        result[branch] = result.get(branch, 0) + amount
    return result

events = [
    ("E1", "North", 100),
    ("E2", "East", 50),
    ("E1", "North", 100),
    ("E3", "North", -100),
    ("E4", "North", 25),
]
print(totals(events))
```

| Delivery | North total | East total | Reason |
|---|---:|---:|---|
| E1 | 100 | 0 | Initial posting |
| E2 | 100 | 50 | New branch |
| E1 again | 100 | 50 | Same ID and content |
| E3 | 0 | 50 | Distinct reversal |
| E4 | 25 | 50 | New posting |

The output contains North 25 and East 50. The raw sum is 175, but the accepted total is 75. Two separate customers can pay the same amount. Deduplicating by amount alone would discard legitimate activity.

This program keeps all seen IDs in process memory for one bounded input. A real stream must handle restarts, growing state, correction references and coordination between input checkpoints and durable output. At-least-once delivery allows retries. To avoid duplicate business effects, record the event identity and result atomically or use an equivalent idempotent destination. See [transaction handling](../secure-programming/assurance.md).

## Important — distributed consistency

When communication between replicas is interrupted, a system cannot simultaneously guarantee both a single up-to-date view in the linearizable sense and a successful response to every request at every non-failed node. This is the partition case of the CAP theorem. In a design question, specify the operation. A dashboard may tolerate a clearly labelled older snapshot. An operation requiring an authoritative current balance may need to wait until that state can be established.

## Original written practice

**Question 1.** E2 arrives again with amount 70. Should the program silently replace 50?

**Model answer.** No. The same identity now has conflicting content. The example raises an exception. A production workflow should isolate the discrepancy for review and preserve evidence of both records. Apply any approved correction as a traceable event.

**Question 2.** Incoming work is 1,200 events/s for five minutes and workers handle 1,000/s. Then arrivals fall to 800/s. Starting with an empty queue, calculate peak backlog and time to drain it.

**Model answer.** The queue gains 200 × 300 = 60,000 events. During recovery the spare processing rate is 1,000 − 800 = 200 events/s. Draining takes 60,000/200 = 300 seconds or five minutes, assuming sufficient buffering and constant rates.
