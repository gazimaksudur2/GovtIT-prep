# Data architecture and analytics

[Big data](README.md) · [Core resources](../README.md)

## Essential — explain the five Vs

Big data refers to workloads whose scale, arrival speed or complexity calls for different storage and processing techniques than a conventional single system can conveniently provide. There is no universal size threshold. The five Vs provide one useful teaching framework.

| Characteristic | Payment example | Consequence |
|---|---|---|
| Volume | Years of transactions across many branches | Partition and plan retention |
| Velocity | Concentrated arrival of messages near a deadline | Buffer bursts and monitor processing lag |
| Variety | Relational postings, JSON events and scanned forms | Track schemas, formats and identifiers |
| Veracity | Duplicate records, missing dates and conflicting status | Validate, reconcile and preserve provenance |
| Value | Earlier discovery of missing settlement records | Measure whether investigations improve |

Structured data follows a fixed model, such as account rows. Semi-structured records such as JSON can carry named fields with optional elements. Images and free text are unstructured for ordinary relational analysis until relevant features are extracted.

## Essential — OLTP versus OLAP

| Dimension | Online transaction processing (OLTP) | Online analytical processing (OLAP) |
|---|---|---|
| Question | Did this posting commit? | How did payment volumes vary across quarters? |
| Workload | Frequent short reads and writes | Large scans, joins and aggregates |
| Design emphasis | Transaction integrity and low latency | Consistent historical dimensions and efficient analysis |
| Typical layout | Normalized operational tables | Fact and dimension tables, often column-oriented |

A **data warehouse** integrates curated records for analysis. A **data lake** can retain varied source files for processing later. A **lakehouse** adds management and table features such as schema enforcement and transactional updates to lake-style storage. These terms describe design choices. A report needs trustworthy definitions and lineage whichever platform stores it.

A key-value store suits retrieval by exact key, a document store groups related fields, a wide-column store organizes distributed rows around access patterns and a graph database emphasizes relationships. NoSQL systems vary in transaction guarantees and consistency. Choose by workload and required guarantees.

## Worked design — branch reports

Define one fact row per accepted posting event. The fact stores a stable event ID, date key, branch key, channel key and signed amount. Date, Branch and Channel dimension tables supply readable attributes. This structure is a star schema. One event per row is its **grain**.

- Roll up daily totals to months. Drill down from a month to individual dates.
- Slice by one channel. Dice by several branches, a date interval and selected channels.
- Keep currencies separate unless a documented conversion rule applies. Avoid summing daily closing balances to calculate a month-end balance.

In **ETL**, extract from sources, transform before loading and place the prepared result into the target. In **ELT**, load into a controlled target first and transform there. For either design, track file or event origin, ingestion time, conversion rules, rejected records and reconciliation totals. The [DBMS example](../database-management/reports.md) shows why joining ownership rows before aggregation can inflate a total.

## Original written practice

**Question 1.** A platform averages 250 events per second, 800 bytes per event. Estimate 30 days of raw payload and three-copy storage in decimal units.

**Model answer.** Each day has 250 × 86,400 = 21,600,000 events. Daily bytes = 17,280,000,000. Thirty days require 518.4 GB. Three copies total 1,555.2 GB or 1.5552 TB before overhead, compression and spare capacity.

**Question 2.** Yesterday's dashboard shows fewer postings than the operational ledger. Which checks precede any correction?

**Model answer.** Compare the cutoff, time zone, eligible statuses, branch filters and last successful ingestion time. Check rejected rows, duplicates and reversals using stable IDs. A difference may be caused by a delayed analytical refresh while the original transaction remains correct.
