# Relational model, keys and ER diagrams

[Database management systems](README.md) · [Core resources](../README.md)

## Essential — what does a DBMS control?

A database stores related data. A database management system (DBMS) defines its structure, processes queries and coordinates access, integrity and recovery. With separate files, two programs might keep different addresses for one customer. A shared customer table lets both programs refer to the same record. This still requires a good design and consistent identifiers.

| Level | What it describes | Example |
|---|---|---|
| External | A particular user's view | A teller sees an account number and balance |
| Conceptual | The logical structure of the database | Accounts, customers and their relationships |
| Internal | Physical storage and access paths | Pages and an index on account number |

Physical data independence allows changes to storage without changing the logical schema. Logical data independence allows changes to the logical schema while preserving existing external views, for example by exposing the original columns through a view after splitting a table.

A relation has attributes (columns) and tuples (rows). A domain specifies allowed values. The **schema** describes the structure. An **instance** is the data at a particular time. Degree counts attributes and cardinality counts tuples. In an ER diagram, cardinality instead describes how many entities can participate in a relationship.

## Worked design — joint accounts

Assume each account belongs to exactly one branch. A branch may initially have no accounts. A customer may have several accounts, and an account may have multiple owners. Record the date each customer became an owner.

```text
Branch   (1) ─────── (0..*) Account
Customer (1) ─────── (0..*) Ownership (1..*) ─────── (1) Account
```

Each Ownership row links exactly one customer and one account. For this exercise each account must have at least one owner. A customer's record can exist before they open an account. The date belongs to the relationship because different owners may join on different dates.

| Relation | Primary key | Other attributes |
|---|---|---|
| Branch | branch_id | branch_name |
| Customer | customer_id | full_name |
| Account | account_id | branch_id (FK), balance |
| Ownership | customer_id, account_id | since_date |

Both parts of the Ownership key are also foreign keys (FKs). This design records one current membership per pair. If repeated membership periods must be preserved, add an identifying period or membership ID and define an overlap rule.

**Participation trap.** Foreign keys ensure every Ownership row points to existing entities. They alone do not require every account to have an Ownership row. Enforce that additional rule at the appropriate transaction boundary.

## Essential — keys and constraints

- A **superkey** uniquely identifies each tuple. A **candidate key** is a minimal superkey. Minimal means dropping any component destroys uniqueness.
- Choose one candidate as the **primary key**. The others are alternate keys. A **composite** key uses more than one attribute.
- A **foreign key** refers to an eligible unique key in a referenced table. Use a mandatory, non-null reference for an account's branch. Many accounts can share the same branch.
- **Entity integrity** requires a unique, non-null primary key. **Referential integrity** prevents an orphan reference. **Domain integrity** can reject a negative balance in the practice schema.

Map a one-to-many relationship by placing the parent key in the many-side table. For one-to-one, add uniqueness on the referencing key. For many-to-many, use a linking relation. A weak entity depends on its owner for identification. For example, installment number 3 identifies a payment only together with its loan ID.

## Important — relational algebra

Selection filters rows and projection chooses columns. To list branch names having an account above 500, first select qualifying Account rows, join with Branch on branch_id, then project branch_name.

```text
π branch_name (Branch ⋈ branch_id (σ balance>500 (Account)))
```

Here the join equates the two branch_id attributes. Classical relational algebra uses sets. SQL normally retains duplicate result rows unless you request `DISTINCT`. Union, intersection and difference require compatible relations. A Cartesian product of m and n rows forms m × n pairs before filtering.

## Original written practice

**Question.** A table Employee(emp_id, email, name, branch_id) has 80 rows. Both emp_id and email are individually unique and mandatory by rule. No other uniqueness constraint exists. Give the degree, cardinality, candidate keys and a nonminimal superkey.

**Model answer.** Degree is 4 and cardinality is 80. The singleton sets {emp_id} and {email} are candidate keys. The pair {emp_id, name} is a superkey because emp_id alone identifies the row. Removing name preserves uniqueness, so the pair is nonminimal. Observing distinct names in today's rows would not establish another candidate key.
