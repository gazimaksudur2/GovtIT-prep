# Storage systems and RAID

[Data centres and recovery](README.md) · [Core resources](../README.md)

## Essential — distinguish how storage is accessed

| Form | What the client sees | Typical use |
|---|---|---|
| Block storage | Addressable blocks on a volume | A database server manages its own file system on a volume |
| File storage | Named files and directories | A group shares office documents |
| Object storage | Objects identified by keys with associated metadata | Retain report exports or backup objects through an API |

Direct-attached storage (DAS) connects storage to a host without a storage network. Network-attached storage (NAS) typically offers file sharing through protocols such as NFS or SMB. A storage area network (SAN) commonly presents block devices to servers over a dedicated storage fabric, for example Fibre Channel or iSCSI. Object storage exposes a different access interface. The underlying devices may still use the same physical media.

A hard disk drive (HDD) uses rotating media, so access depends partly on head travel and rotation. A solid-state drive (SSD) uses flash memory with no moving head. Compare latency, workload, endurance and cost for the application. See [file systems and disk scheduling](../operating-systems/storage.md).

## Essential — striping, mirroring and parity

A redundant array of independent disks (RAID) combines multiple drives into a logical storage arrangement. Striping spreads data across drives. Mirroring places copies on different drives. Parity stores recovery information derived from the data. During a rebuild the remaining drives must supply the data needed to recreate a lost member.

Assume n equal drives of capacity S, no spare, no metadata or formatting overhead and ordinary two-way mirrors. The table gives nominal capacity and tolerance of whole-drive failures in a healthy array.

| Level | Layout | Nominal minimum drives | Usable space | Failure tolerance |
|---|---|---:|---|---|
| RAID 0 | Stripe only | 2 | n × S | None |
| RAID 1 | One two-drive mirror | 2 | S for the pair | Either one drive |
| RAID 5 | Striping with distributed single parity | 3 | (n − 1) × S | Any one drive |
| RAID 6 | Striping with distributed double parity | 4 | (n − 2) × S | Any two drives |
| RAID 10 | Stripe across mirrored pairs | 4, even n | (n/2) × S | One drive in each pair can fail |

The minimums describe these textbook layouts. Actual controllers can impose additional requirements. Compare [IBM's RAID level descriptions](https://www.ibm.com/support/pages/raid-level-descriptions-servers).

## Worked problem — choose a layout

A service has eight drives of 4 TB each. It requires at least 20 TB usable and must tolerate **any** two simultaneous drive failures.

| Choice | Calculation | Meets both conditions? |
|---|---|---|
| RAID 5 | 7 × 4 = 28 TB | No, one-drive tolerance |
| RAID 6 | 6 × 4 = 24 TB | Yes under the assumptions |
| RAID 10 | 4 × 4 = 16 TB | No, insufficient space and pair-dependent tolerance |

To explain the RAID 10 case, label the mirror pairs AB, CD, EF and GH. Losing A and C leaves one member of each affected pair. Losing A and B removes both copies of that pair. Even though four carefully placed failures could be survived, arbitrary loss of two drives is not guaranteed.

If one of the original eight drives becomes a dedicated hot spare, seven drives contribute to RAID 6. Usable space becomes (7 − 2) × 4 = 20 TB. The spare can speed the start of rebuilding. It contributes no normal data capacity while reserved.

## Important — throughput and backup

I/O operations per second (IOPS) counts requests, throughput measures bytes per second and latency measures the time per request. For 2,000 completed operations per second of 8 KiB each, throughput is 16,000 KiB/s = 15.625 MiB/s. Latency also depends on queueing and concurrency.

RAID can keep storage running after certain hardware failures. Deletion or an incorrect update can affect every redundant copy. Keep independent, versioned recovery copies and test restoration. Storage management interfaces and backups need access controls of their own. See [NIST SP 800-209](https://csrc.nist.gov/pubs/sp/800/209/final) and [business recovery](recovery.md).

## Original written practice

**Question 1.** A six-drive RAID 5 set contains five 2 TB drives and one 4 TB drive. Assume equal member extents limited by the smallest drive. Find usable space.

**Model answer.** Each of six members contributes a 2 TB extent. One member's worth goes to parity, leaving (6 − 1) × 2 = 10 TB. The additional 2 TB on the larger drive does not contribute under the stated assumption.

**Question 2.** A department needs a shared folder for spreadsheets. A database server needs a network volume it can format. Select an interface for each.

**Model answer.** File sharing through NAS fits the shared folder. A SAN-provided block volume lets the database host manage its file system. Choose the access semantics first, then decide how to protect the underlying drives.
