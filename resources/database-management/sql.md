# SQL tables, constraints and queries

[Database management systems](README.md) · [Core resources](../README.md)

## Essential — create the practice database

Use a new, empty SQLite database. Run this block once in the same connection used for the other SQL lessons. The practice data follows the [joint ownership design](relational-model.md). The first line enables foreign key checks in SQLite. In another database system, adapt that setting and the data types as needed.

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE branch (
    branch_id INTEGER PRIMARY KEY,
    branch_name TEXT NOT NULL UNIQUE
);
CREATE TABLE customer (
    customer_id INTEGER PRIMARY KEY,
    full_name TEXT NOT NULL
);
CREATE TABLE account (
    account_id INTEGER PRIMARY KEY,
    branch_id INTEGER NOT NULL REFERENCES branch(branch_id),
    balance INTEGER NOT NULL CHECK (balance >= 0)
);
CREATE TABLE ownership (
    customer_id INTEGER NOT NULL REFERENCES customer(customer_id),
    account_id INTEGER NOT NULL REFERENCES account(account_id),
    since_date TEXT NOT NULL,
    PRIMARY KEY (customer_id, account_id)
);

INSERT INTO branch VALUES (1, 'North'), (2, 'Central'), (3, 'East');
INSERT INTO customer VALUES
    (1, 'Asha'), (2, 'Rafi'), (3, 'Mita'), (4, 'Rumi');
INSERT INTO account VALUES
    (101, 1, 900), (102, 1, 300), (103, 1, 0),
    (201, 2, 900), (202, 2, 500);
INSERT INTO ownership VALUES
    (1, 101, '2025-01-01'), (1, 102, '2025-02-01'),
    (2, 101, '2025-03-01'), (2, 201, '2025-03-01'),
    (3, 103, '2025-04-01'), (3, 202, '2025-04-02');
```

Check the input before starting a query. There are five accounts totaling 2,600. Account 101 has two owners. East has no accounts and Rumi owns none. Dates use fixed-width year-month-day text, so lexical order matches chronological order for these values.

| SQL family | Purpose | Examples |
|---|---|---|
| DDL | Define or change schema | CREATE, ALTER, DROP |
| DML | Change rows | INSERT, UPDATE, DELETE |
| Query | Retrieve rows | SELECT, often called DQL or grouped under DML |
| DCL | Manage privileges where supported | GRANT, REVOKE |
| TCL | Control transaction boundaries | BEGIN, COMMIT, ROLLBACK |

`DELETE` with a condition removes matching rows. Omitting the condition targets all rows. `DROP TABLE` removes the table definition as well. Some engines offer `TRUNCATE` for clearing a table, with engine-specific transaction and identity behaviour. SQLite does not use that command.

## Worked query — filter, project and sort

List accounts with a balance from 300 to 900 inclusive. Sort by descending balance and then ascending account ID.

```sql
SELECT account_id, balance
FROM account
WHERE balance BETWEEN 300 AND 900
ORDER BY balance DESC, account_id ASC;
```

| account_id | balance |
|---:|---:|
| 101 | 900 |
| 201 | 900 |
| 202 | 500 |
| 102 | 300 |

`BETWEEN` includes both limits. The second sort expression makes the order of tied balances predictable. Without `ORDER BY` no particular output order is guaranteed.

For a set of alternatives use `IN (1, 2)`. For text patterns, `LIKE 'R%'` matches R followed by zero or more characters, while `LIKE 'R___'` requires exactly three following characters. Case sensitivity depends on the database and configuration.

## Important — NULL and aggregates

NULL represents missing or unknown information. A comparison such as `x = NULL` evaluates to unknown. A WHERE clause retains only true rows. Use `IS NULL` or `IS NOT NULL`. A zero balance is known and contributes to an average.

```sql
WITH amounts(x) AS (VALUES (0), (300), (NULL))
SELECT COUNT(*) AS rows_seen, COUNT(x) AS known,
       SUM(x) AS total, AVG(x) AS mean
FROM amounts;
```

Result is (3, 2, 300, 150.0). `COUNT(*)` counts rows. The other aggregates here skip NULL inputs. On an empty input without grouping, counts return zero while SUM and AVG return NULL. Use `COALESCE(SUM(x), 0)` when the intended empty total is zero.

## Original written practice

**Question 1.** List distinct branch IDs having accounts with at least 500 units. Explain what happens without DISTINCT.

**Model answer.**

```sql
SELECT DISTINCT branch_id
FROM account
WHERE balance >= 500
ORDER BY branch_id;
```

Branches 1 and 2 qualify. Without DISTINCT the answer would be 1, 2, 2 because two Central accounts qualify.

**Question 2.** Predict which constraint rejects each attempted change. Consider a second ownership row for (1,101), an account at nonexistent branch 9 and a balance of −1.

**Model answer.** The repeated pair violates the composite primary key, branch 9 violates the foreign key and −1 violates the balance check. The separate NOT NULL constraint also prevents an unknown balance from bypassing the comparison.
