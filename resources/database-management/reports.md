# Joins, grouping and subqueries

[Database management systems](README.md) · [Core resources](../README.md)

Use the [SQL setup](sql.md). Start each answer by deciding what one output row means. A branch total, an account total and an owner total count different things.

## Essential — choose a join

| Join | Rows kept |
|---|---|
| INNER JOIN | Matching pairs |
| LEFT JOIN | All left rows, with NULL right fields where unmatched |
| RIGHT JOIN | All right rows, with NULL left fields where unmatched |
| FULL OUTER JOIN | Matching pairs and unmatched rows from either side |
| CROSS JOIN | Every possible pair |

A self-join gives one table two aliases to compare different rows. A natural join automatically matches shared column names. An explicit ON condition makes the intended keys visible.

**Worked query.** For each branch, report the number of accounts and total balance, including branches with no accounts.

```sql
SELECT b.branch_id, b.branch_name,
       COUNT(a.account_id) AS accounts,
       COALESCE(SUM(a.balance), 0) AS total
FROM branch AS b
LEFT JOIN account AS a ON a.branch_id = b.branch_id
GROUP BY b.branch_id, b.branch_name
ORDER BY b.branch_id;
```

| ID | Branch | Accounts | Total |
|---|---|---:|---:|
| 1 | North | 3 | 1200 |
| 2 | Central | 2 | 1400 |
| 3 | East | 0 | 0 |

East produces one NULL-extended row. `COUNT(*)` would incorrectly give East one account. To count only accounts holding at least 500 and still keep all branches, put `AND a.balance >= 500` in the ON condition. The counts become 1, 2 and 0. A WHERE condition on that right-hand balance would remove East.

## Essential — WHERE and HAVING

Think through FROM and JOIN, WHERE, GROUP BY, HAVING, SELECT, then ORDER BY. This is a logical explanation. The optimizer may use a different physical execution plan.

**Worked query.** Consider only positive balances and show branches whose average exceeds 600.

```sql
SELECT branch_id, AVG(balance) AS mean_balance
FROM account
WHERE balance > 0
GROUP BY branch_id
HAVING AVG(balance) > 600
ORDER BY branch_id;
```

North's qualifying balances average (900 + 300)/2 = 600, so the strict comparison excludes it. Central averages 700 and is the only result. Filtering after aggregation cannot remove just one zero from an already calculated mean.

## Important — subqueries and ties

**Find accounts above their own branch average.** The inner query refers to the outer row through `a.branch_id`. This is a correlated subquery.

```sql
SELECT a.account_id, a.balance
FROM account AS a
WHERE a.balance > (
    SELECT AVG(x.balance)
    FROM account AS x
    WHERE x.branch_id = a.branch_id
)
ORDER BY a.account_id;
```

North now includes zero and averages 400. Central averages 700. Accounts 101 and 201 qualify.

**Find the second highest distinct balance.** The maximum is 900 and occurs twice. Exclude the maximum value before taking the next maximum.

```sql
SELECT MAX(balance) AS second_highest
FROM account
WHERE balance < (SELECT MAX(balance) FROM account);
```

The result is 500. A sorted list with the first row skipped would still begin with 900. If fewer than two distinct balances exist, this query returns NULL.

## Important — avoid double counting

Joining Account to Ownership gives six rows for five accounts. An unqualified sum after that join is 3,500 because 101 appears twice. `SUM(DISTINCT balance)` would give 1,700 because it merges the two different accounts holding 900. To total balances, sum the five account rows directly. If an ownership condition is required, test membership with EXISTS so each outer account contributes once.

`UNION` removes duplicate rows from combined query results, whereas `UNION ALL` preserves them. Use compatible columns on both sides. A join generally combines columns across related rows.

## Original written practice

**Question 1.** Find customers with no account. Explain one advantage of NOT EXISTS.

**Model answer.**

```sql
SELECT c.customer_id, c.full_name
FROM customer AS c
WHERE NOT EXISTS (
    SELECT 1 FROM ownership AS o
    WHERE o.customer_id = c.customer_id
)
ORDER BY c.customer_id;
```

Only (4, Rumi) remains. NOT EXISTS tests whether any matching row exists. In a schema allowing nulls, an unrelated NULL inside a NOT IN list could make the comparison unknown.

**Question 2.** Return the highest-balance accounts in each branch, keeping all ties.

**Model answer.**

```sql
WITH ranked AS (
    SELECT branch_id, account_id, balance,
           DENSE_RANK() OVER (
               PARTITION BY branch_id ORDER BY balance DESC
           ) AS position
    FROM account
)
SELECT branch_id, account_id, balance
FROM ranked
WHERE position = 1
ORDER BY branch_id, account_id;
```

The rows are (1,101,900) and (2,201,900). Equal top values within one branch would both receive rank 1. Adding account_id to the ranking order would break such ties. Use it only in the final display order.
