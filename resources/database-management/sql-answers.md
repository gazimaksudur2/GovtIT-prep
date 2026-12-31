# Worked answers for branch and ownership reports

[Original questions](sql-practice.md) · [SQL setup](sql.md) · [Join and grouping rules](reports.md)

## Essential — answers 1 to 4

### 1. Range and order

```sql
SELECT account_id, balance FROM account
WHERE balance BETWEEN 300 AND 900
ORDER BY balance DESC, account_id;
```

| account_id | balance |
|---:|---:|
| 101 | 900 |
| 201 | 900 |
| 202 | 500 |
| 102 | 300 |

Both endpoints qualify. Without the second sort key, either 900 row could appear first.

### 2. Empty groups

```sql
SELECT b.branch_name, COUNT(a.account_id) AS qualifying,
       COALESCE(SUM(a.balance), 0) AS total
FROM branch AS b
LEFT JOIN account AS a
  ON a.branch_id = b.branch_id AND a.balance >= 500
GROUP BY b.branch_id, b.branch_name
ORDER BY b.branch_id;
```

| Branch | Qualifying | Total |
|---|---:|---:|
| North | 1 | 900 |
| Central | 2 | 1400 |
| East | 0 | 0 |

The ON condition limits matches before unmatched branches receive a row with null account fields. A WHERE condition on the balance would remove East. COUNT(*) would count its placeholder row. See [SQLite SELECT processing](https://www.sqlite.org/lang_select.html).

### 3. Joint accounts

```sql
SELECT account_id, COUNT(*) AS owners
FROM ownership
GROUP BY account_id
HAVING COUNT(*) >= 2
ORDER BY account_id;
```

Only (101, 2) qualifies. The pair of customer and account IDs is unique, so each row in a group represents a different owner. Grouping by customer would instead find people with several accounts.

### 4. Dated ownership

```sql
SELECT customer_id, account_id, since_date
FROM ownership
WHERE since_date >= '2025-03-01' AND since_date < '2025-04-01'
ORDER BY customer_id, account_id;
```

The rows are (2, 101, 2025-03-01) and (2, 201, 2025-03-01). The exclusive upper limit removes the April row for account 103. The dataset uses consistently padded year-month-day text.

## Important — answers 5 to 8

### 5. Customer coverage

```sql
SELECT c.full_name, COUNT(DISTINCT a.branch_id) AS branches,
       COUNT(a.account_id) AS accounts
FROM customer AS c
LEFT JOIN ownership AS o ON o.customer_id = c.customer_id
LEFT JOIN account AS a ON a.account_id = o.account_id
GROUP BY c.customer_id, c.full_name
ORDER BY c.customer_id;
```

| Name | Branches | Accounts |
|---|---:|---:|
| Asha | 1 | 2 |
| Rafi | 2 | 2 |
| Mita | 2 | 2 |
| Rumi | 0 | 0 |

Asha owns 101 and 102 in North. Both joins must preserve Rumi. Group by customer ID even when the displayed names happen to be unique.

### 6. Local comparison

```sql
SELECT a.branch_id, a.account_id, a.balance
FROM account AS a
WHERE a.balance > (
    SELECT AVG(x.balance) FROM account AS x
    WHERE x.branch_id = a.branch_id
)
ORDER BY a.branch_id, a.account_id;
```

North averages (900 + 300 + 0)/3 = 400. Central averages (900 + 500)/2 = 700. Results are (1, 101, 900) and (2, 201, 900). The global average 2600/5 = 520 accidentally selects the same rows. To distinguish the queries on paper, change 102 to 500. North then averages 1400/3, below 500, while the global average becomes 560.

### 7. Equal amounts

```sql
SELECT COALESCE(SUM(a.balance), 0) AS total
FROM account AS a
WHERE EXISTS (
    SELECT 1 FROM ownership AS o WHERE o.account_id = a.account_id
);
```

The answer is 2600. The existence test keeps one row per eligible account. A direct join counts 101 twice, giving 2600 + 900 = 3500. SUM(DISTINCT balance) merges the two different accounts holding 900, giving 900 + 500 + 300 + 0 = 1700.

### 8. Missing relationships

```sql
SELECT c.customer_id, c.full_name
FROM customer AS c
WHERE EXISTS (
    SELECT 1 FROM ownership AS o WHERE o.customer_id = c.customer_id
)
AND NOT EXISTS (
    SELECT 1 FROM ownership AS o
    JOIN account AS a ON a.account_id = o.account_id
    WHERE o.customer_id = c.customer_id AND a.branch_id = 1
)
ORDER BY c.customer_id;
```

The result is empty. Asha, Rafi and Mita each own a North account. Rumi fails the first condition. Selecting rows outside North would return Rafi and Mita despite their North accounts.

**Revision.** Write the intended row identity, mark the table whose rows must survive, then check a duplicate, a missing match and a boundary value.
