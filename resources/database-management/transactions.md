# Transactions, ACID and recovery

[Database management systems](README.md) · [Core resources](../README.md)

## Essential — define one unit of work

A transaction groups operations into one logical change. Consider moving 200 units from account 101 to 202 in the [practice dataset](sql.md). The pair starts at (900,500) and should finish at (700,700). Their combined balance must remain 1,400.

| Property | Meaning | Failure the exercise must prevent |
|---|---|---|
| Atomicity | Commit all effects together or undo them | Debit survives without credit |
| Consistency | A correct transaction preserves declared constraints and business invariants | A transfer creates or destroys money |
| Isolation | Concurrent transactions see effects according to their isolation guarantees | A competing operation relies on a temporary debit |
| Durability | A successful commit survives failures covered by the recovery design | A confirmed transfer disappears after restart |

Nonnegative balances alone do not prove conservation of the total. The transaction logic must implement the cross-row rule. At serializable isolation, the combined result must agree with some serial execution.

## Worked SQL — reverse a practice transfer

Use the original five accounts. The two specific accounts exist, are distinct, and the source has sufficient funds. Run the entire block on the practice connection. The final rollback deliberately restores the dataset.

```sql
BEGIN;
UPDATE account SET balance = balance - 200 WHERE account_id = 101;
UPDATE account SET balance = balance + 200 WHERE account_id = 202;
SELECT account_id, balance FROM account
WHERE account_id IN (101, 202) ORDER BY account_id;
ROLLBACK;
SELECT account_id, balance FROM account
WHERE account_id IN (101, 202) ORDER BY account_id;
```

The first result shows (101,700) and (202,700). The second shows (101,900) and (202,500).

**Common mistake.** An update targeting a missing destination can succeed with zero changed rows. Checking only for SQL errors could let the debit commit alone. A general transfer must reject invalid amounts, ensure distinct accounts, check the source funds as part of the debit, verify one row changed on each side and roll back on failure.

```text
Reject invalid amount or identical accounts
Begin transaction
Debit source only if balance >= amount
If affected rows != 1, roll back and report failure
Credit destination
If affected rows != 1, roll back and report failure
Commit and report success only after confirmation
On an execution error before commit, abort the transaction
```

A savepoint marks a position for partial rollback inside a transaction. Releasing an internal savepoint does not by itself make an enclosing transaction durable.

## Important — log-based crash recovery

A running transaction is active. After its final instruction it can still be waiting for durable commit. A failure before commit can lead to rollback and an aborted state. Recovery after restart uses persistent evidence to distinguish committed work from incomplete work.

In a teaching model with write-ahead logging (WAL), the relevant log records must reach stable storage before a changed data page is written to persistent storage. For durable commit, flush the required log through the commit record before acknowledging success.

- **Steal** allows an uncommitted dirty page to reach storage. Recovery may need UNDO.
- **No-force** allows commit before every changed data page reaches storage. Recovery may need REDO.

Assume a simplified immediate-update, steal/no-force system. This trace is a textbook recovery exercise independent of the SQLite demonstration. Each change lists the old and new value.

```text
START T1
T1: X 900 → 700
T1: Y 500 → 700
COMMIT T1
START T2
T2: Z 300 → 350
CRASH
```

T1 has a durable commit, so ensure X = 700 and Y = 700 by redoing its effects where necessary. T2 was incomplete, so undo its change if it reached storage, restoring Z = 300. A checkpoint records recovery progress and can reduce log scanning. Backups remain necessary for loss of the database storage itself.

## Original written practice

**Question.** Suppose T1 has written the debit to disk, the credit remains in memory and no commit record is durable. What is the recovery goal? How does the answer change if the commit was durable?

**Model answer.** Without commit, restore the pair to (900,500), undoing any persisted part of the transaction. With durable commit, reproduce the complete transfer and obtain (700,700). Looking only at which data pages reached disk could misclassify the transaction.
