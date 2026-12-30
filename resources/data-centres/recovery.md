# Business continuity and disaster recovery

[Data centres and recovery](README.md) · [Core resources](../README.md)

## Essential — define the objectives before choosing technology

A **business impact analysis (BIA)** identifies essential activities, dependencies, effects of disruption and restoration priorities. A **business continuity plan (BCP)** keeps essential work going through disruption. A **disaster recovery plan (DRP)** describes how to restore technology and data. For example, an approved fallback register supports continuity while technicians recover the reporting system.

| Objective | Question | Measurement |
|---|---|---|
| Recovery point objective (RPO) | How much recent work could be lost in time terms? | Look backwards from the disruption to the required data point |
| Recovery time objective (RTO) | How quickly must the agreed service level return? | Measure forward from the agreed start to verified restoration |

Use the start and acceptance criteria specified in the problem. These are targets. Record actual results separately. See the NIST definitions of [RPO](https://csrc.nist.gov/glossary/term/recovery_point_objective) and [RTO](https://csrc.nist.gov/glossary/term/recovery_time_objective).

## Worked timeline — test both targets

A fictional service requires an RPO of 15 minutes and an RTO of 60 minutes. The exercise defines restoration as a usable service with reconciled records. Assume there is no later usable log replay.

```text
09:50             10:10             10:45                11:05
Latest valid      Outage            Login page           Records checked,
data point        begins            responds             service accepted
    ← 20 min →       └──────────────── 55 min ────────────────┘
```

- Data gap = 10:10 − 09:50 = 20 minutes. The required point was 09:55 or later. The gap exceeds the RPO by five minutes.
- Restoration time = 11:05 − 10:10 = 55 minutes. The deadline was 11:10. The result meets the RTO by five minutes.
- The 10:45 login proves partial technical progress. It does not satisfy the stated acceptance criterion.

A 20-minute gap describes potential loss in time. Count the actual missing items by comparing identifiers and totals with reliable independent records.

## Essential — choose a recoverable copy

| Method | What each run copies in this model | Restore after Wednesday's run |
|---|---|---|
| Full | All selected data | Wednesday full copy |
| Incremental | Changes since the most recent backup in the chain | Sunday full plus Monday, Tuesday and Wednesday increments in order |
| Differential | Changes since the most recent full | Sunday full plus Wednesday differential |

Suppose Sunday has a 100 GB full backup and Monday through Wednesday introduce 5, 8 and 3 GB of changes to distinct blocks. Ignore compression and metadata.

- Incremental chain uses 100 + 5 + 8 + 3 = 116 GB across four retained copies.
- Differential sizes are 5, 13 and 16 GB. Keeping the full and all three differentials takes 134 GB. Restoring Wednesday needs only 100 + 16 = 116 GB across two copies.

If the same blocks change repeatedly, a differential's size need not equal the sum of daily changes. A backup schedule also needs successful completion, integrity checks and tested restores.

## Important — availability, replication and recovery sites

**High availability** keeps a service running through selected failures. **Disaster recovery** restores the service after a wider disruption. A standby can replicate an erroneous deletion, so keep independent historical backups. A snapshot tied to the same storage can become unavailable with that storage.

Synchronous replication waits for the required remote acknowledgment before confirming a write. This can reduce potential data loss while adding latency and dependence on the remote path. Asynchronous replication allows a lag between local completion and the remote copy. Measure that lag against the RPO.

| Site | Typical state before an incident | Recovery work |
|---|---|---|
| Cold | Space, power and basic facilities | Bring in equipment, configure and restore |
| Warm | Some systems and data prepared | Complete configuration and catch up data |
| Hot | Systems ready with current or near-current data | Activate service and verify consistency |

A hot site can still miss an RTO if identity, network routes or keys are unavailable. Include restoration dependencies, authorized failover decisions, communication, checks of pending transactions and a controlled return to the primary site. See [NIST SP 800-34 Rev. 1](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) for contingency planning principles.

## Worked calculation — allowed downtime

For a time-based availability target A, allowed downtime = measured period × (1 − A). Assume continuous coverage, all outages count and the month has 30 days. At 99.95%, allowed downtime is 30 × 24 × 60 × 0.0005 = 21.6 minutes, or 21 minutes 36 seconds.

One 25-minute outage exceeds this monthly allowance even if the single-incident RTO is one hour. Availability measures accumulated service loss over the period. RTO limits the duration of a recovery under its stated scenario.

## Original written practice

**Question 1.** A service fails at 14:30. Its last full backup is from 02:00. Verified logs allow recovery through 14:27. Service is accepted at 15:10. Did it meet a five-minute RPO and 30-minute RTO?

**Model answer.** The recoverable point is 14:27 because the logs can be replayed. The gap is three minutes, meeting the RPO. Restoration takes 40 minutes, missing the RTO by ten. A faster restore process addresses the observed failure.

**Question 2.** In the Wednesday example the Tuesday incremental is unreadable and no alternative recovery source exists. Can the Wednesday incremental substitute for it?

**Model answer.** No. The Wednesday incremental contains only changes since Tuesday. The intact chain reaches Monday. In the differential design, an intact Wednesday differential plus Sunday's full copy would still reconstruct Wednesday.
