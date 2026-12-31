# Branch and ownership report practice

[Database management](README.md) · [SQLite setup](sql.md) · [Worked answers](sql-answers.md)

## Essential — prepare the answer sheet

Use the first setup block in the SQL lesson once on an empty database. Use its original rows throughout. All amounts are fictional whole units. Before writing a query, state what **one output row** represents. Write the expected rows by hand, then execute the query.

| Table | Columns used here |
|---|---|
| branch | branch_id, branch_name |
| account | account_id, branch_id, balance |
| customer | customer_id, full_name |
| ownership | customer_id, account_id, since_date |

### Original practice 1 — range and order

List account ID and balance for balances from 300 through 900 inclusive. Sort by decreasing balance, then increasing ID.

### Original practice 2 — empty groups

For every branch, return its name, the count of accounts with at least 500 units and their combined balance. Show two zeros where none qualify. Order by branch ID.

### Original practice 3 — joint accounts

List each account with at least two owners and its owner count. Explain whether a customer who owns two separate accounts makes either account joint.

### Original practice 4 — dated ownership

List customer ID, account ID and start date for ownerships starting in March 2025. Sort by customer and account. Explain how you exclude 1 April.

## Important — choose the right level of grouping

### Original practice 5 — customer coverage

For every customer in ID order show name, number of distinct branches represented and number of accounts. Include customers without accounts.

### Original practice 6 — local comparison

Find accounts strictly above the mean balance of their own branch. Include zero balances in the mean. Return branch ID, account ID and balance in branch and account order.

### Original practice 7 — equal amounts

Calculate the total balance of accounts with at least one owner, counting each account once. Explain why summing all joined rows and summing distinct balance values both fail. Give both incorrect totals.

### Original practice 8 — missing relationships

Find customers who own at least one account but have no ownership in branch 1. Return customer ID and name. Explain why filtering individual rows for a branch other than 1 gives a different result.

Check your answers against the [queries, results and explanations](sql-answers.md). For more work on design and concurrency, try the [ownership history exercise](normalization.md) and [conflict schedules](concurrency.md).
