# Data centres and recovery

[Core resources](../README.md)

A data centre combines computing equipment with the power, cooling, physical protection and connectivity needed to operate it. Follow the service through a failure. Ask which component remains available, which data survives and when users can resume verified work.

## Study sequence

- [ ] [Facilities, redundancy and efficiency](facilities.md) — draw a power path, compare Tier objectives and calculate PUE.
- [ ] [Storage systems and RAID](storage.md) — choose file, block or object storage and calculate usable capacity.
- [ ] [Business continuity and disaster recovery](recovery.md) — compare backup methods, measure recovery and reconcile work after an outage.

## Quick revision

| Measure | Question answered |
|---|---|
| N+1 | Can one capacity unit be unavailable while the remaining units support the design load? |
| PUE | How much total facility energy is used per unit of IT energy? |
| RAID usable capacity | How much space remains after redundancy, under the given disk assumptions? |
| RPO | How far back in time can the recovered data point fall? |
| RTO | How long can restoration to the required service level take? |
| Availability | What share of the measurement period did the service meet the agreed condition? |

For virtual workloads, continue with [cloud computing and virtualization](../cloud-computing/README.md).
