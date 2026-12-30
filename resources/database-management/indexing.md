# Indexes and query cost

[Database management systems](README.md) · [Core resources](../README.md)

## Essential — trade read cost against write cost

A database index is an auxiliary structure that maps search keys to records or record locations. Finding a few records by ID may require reading only a small number of pages. If a query needs most of a table, sequentially scanning it can be cheaper than repeatedly following scattered pointers. Every additional index consumes space and requires maintenance on relevant writes.

| Structure | Good fit | Limitation |
|---|---|---|
| Ordered B+ tree | Equality, ranges and ordered scans | Splits and maintenance on writes |
| Hash index | Equality lookup with a good distribution | Bucket order does not support ordered ranges |
| Clustered organization | Nearby key values frequently read together | Only one physical ordering at a time |
| Secondary index | Additional search keys | Matching rows may be spread over many pages |

A dense index represents every search-key value, possibly through lists of row pointers. A sparse index has entries for selected keys, often the first key of each ordered data page. With sparse indexing, locate the last boundary at or below the target and search the corresponding ordered region.

## Worked example — B+ tree page reads

A B-tree can keep record references at internal nodes. A B+ tree keeps data entries at the leaves and uses internal separator keys to route searches. All leaves are at the same depth. Linked leaves let a range scan continue from the first qualifying entry.

Suppose a B+ tree indexes 120,000 distinct IDs. Each leaf fits 100 entries and each internal page holds up to 100 child pointers. Assume full packing except for the last node on each level.

1. Leaf pages = ceiling(120,000 / 100) = 1,200.
2. Parent pages = ceiling(1,200 / 100) = 12.
3. One root reaches all 12 parents.

A cold lookup visits three index pages, root → parent → leaf. A separate data page raises the total to four reads if the row is absent from the index. With a cached root this drops to three physical reads. State whether height counts edges or levels. Here there are two edges and three levels.

## Important — composite indexes

Using the [SQL practice schema](sql.md), consider a report filtering by branch and then by a balance range.

```sql
CREATE INDEX idx_branch_balance ON account(branch_id, balance);

SELECT account_id, balance
FROM account
WHERE branch_id = 1 AND balance BETWEEN 200 AND 950
ORDER BY balance, account_id;
```

The result is (102,300), (101,900). Entries are ordered first by branch, then by balance within a branch. All qualifying entries lie in one continuous key range. A search on balance alone may need to examine multiple branch ranges. Reversing the index order changes which queries benefit. An optimizer may still choose a table scan for the five-row practice table.

A **covering index** supplies every column a query needs without fetching a separate table row. A **view** stores a named query definition. An ordinary view alone does not guarantee faster retrieval. A materialized view stores computed results that must be refreshed as the underlying data changes.

## Original written practice

**Question.** Records occupy 800 pages ordered by ID. A sparse index stores one entry per data page, with 80 entries per index page. A root can point to all first-level index pages. Find total index pages and cold reads for one record.

**Model answer.** The first level takes ceiling(800/80) = 10 pages. Add one root for 11 index pages. Read the root, one first-level page and one data page, giving three cold reads. Total index size and the number of pages on a lookup path answer different questions.
