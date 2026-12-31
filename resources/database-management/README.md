# Database management systems

[Core resources](../README.md)

Start by drawing the relationships. Use them to predict how many rows a query should produce. Finally, consider what happens if two users change the same record or the system stops during an update.

## Study sequence

- [ ] [Relational model, keys and ER diagrams](relational-model.md) — map a joint account to tables.
- [ ] [Functional dependencies and normalization](normalization.md) — find keys, decompose a relation and check the result.
- [ ] [SQL tables, constraints and queries](sql.md) — create the practice data and write basic queries.
- [ ] [Joins, grouping and subqueries](reports.md) — include empty groups, avoid double counting and handle ties.
- [ ] [Attempt eight SQL problems](sql-practice.md) and [check the result sets](sql-answers.md).
- [ ] [Indexes and query cost](indexing.md) — choose an access path and estimate page reads.
- [ ] [Transactions and recovery](transactions.md) — trace a transfer through a rollback and a crash.
- [ ] [Concurrency control](concurrency.md) — identify anomalies, draw a precedence graph and analyze locks.

The [SQL setup](sql.md) uses SQLite in a fresh practice database. Run its first block once, then reuse that connection for the reports, index and transaction exercises. Amounts are fictional whole units. No bank policy is implied.

## Quick revision

| Question | First step | Final check |
|---|---|---|
| Design tables | Write what one row represents | Can one owner hold several accounts and vice versa? |
| Find a candidate key | Compute attribute closure | Can any attribute be removed? |
| Normalize | Mark determinants and prime attributes | Can you reconstruct the rows without spurious combinations? |
| Write a report | Identify the required output row | Do empty groups and ties survive? |
| Analyze a schedule | Mark conflicting pairs | Is there a directed cycle? |
| Recover after a crash | Identify durable commit records | Which effects must be repeated or undone under the stated policy? |

## Further reading

Silberschatz, Korth and Sudarshan, *Database System Concepts*, seventh edition, chapters 2–4 and 6–7 on relations, SQL and design, chapter 14 on indexing and chapters 17–19 on transactions, concurrency and recovery.
