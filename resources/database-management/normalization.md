# Functional dependencies and normalization

[Database management systems](README.md) · [Core resources](../README.md)

## Essential — identify the rule behind the data

A functional dependency X → Y means that any two legal rows agreeing on X must agree on Y. Derive it from the business rule. A small sample can refute a proposed dependency but cannot prove that it will always hold.

Consider a register with one row per current owner and account. Use these abbreviations for a written solution.

| Symbol | Attribute |
|---|---|
| C, N | Customer ID, customer name |
| A, B, L | Account ID, branch ID, branch location |
| S | Date the customer joined this account |

Assume exactly these dependencies and their consequences.

```text
C  → N
A  → B
B  → L
CA → S
```

A branch location repeats in many rows. Moving a branch requires updating every copy (**update anomaly**). A new branch cannot be recorded without an account and owner (**insertion anomaly**). Removing the last ownership row of a branch could erase its location (**deletion anomaly**).

## Worked solution — find the key

The closure X⁺ contains all attributes determined by X. Start with X and repeatedly add the right side of every dependency whose left side is already known. Stop when nothing changes.

1. C and A never occur on the right, so neither can be derived from other attributes. Both must appear in every key.
2. Start with {C,A}. Add N from C, B from A and S from CA. Add L from B.
3. (CA)⁺ is {C,A,N,B,S,L}. C⁺ is {C,N} and A⁺ is {A,B,L}. Neither alone suffices.

CA is the sole candidate key. C and A are **prime** attributes because they belong to a candidate key. The others are non-prime.

## Worked solution — normalize in stages

**First normal form (1NF).** Keep one value per attribute from its domain and eliminate repeating groups. A list of owner IDs in an account cell becomes one row per owner-account pair. Our register already meets this condition.

**Second normal form (2NF).** Require 1NF and no dependency of a non-prime attribute on a proper subset of any candidate key. C → N and A → B violate 2NF. A also determines L indirectly. The split gives three relations.

- Customer(C,N), key C
- AccountInfo(A,B,L), key A
- Ownership(C,A,S), key CA

S depends on the entire pair and stays in Ownership. A relation with only single-attribute candidate keys has no partial dependency on part of a composite key.

**Third normal form (3NF).** For each nontrivial dependency X → Y with one attribute Y on the right, X must be a superkey or Y must be prime. In AccountInfo, B → L violates both conditions. Location depends transitively on A through B. Replace AccountInfo with Account(A,B) and Branch(B,L).

**Boyce–Codd normal form (BCNF).** Every determinant of a nontrivial dependency must be a superkey. The four resulting tables satisfy BCNF under the stated dependencies. Extra business rules could change that conclusion.

## Important — check the decomposition

A **lossless** decomposition reconstructs the original relation by natural join without adding false combinations. For a binary split governed by functional dependencies, check whether the common attributes determine all attributes of at least one side.

For Account(A,B) and Branch(B,L), the common B determines all of Branch. Similarly A identifies AccountInfo when splitting it from the ownership register, and C identifies Customer. Each split is lossless. The decomposition also **preserves dependencies** because every original dependency can be checked within one resulting table.

A bad split of Enrollment(Student, Course, Grade) into (Student, Course) and (Student, Grade) loses the pairing of grade and course. If one student has (Math, A) and (English, B), the join on Student yields four combinations, including the false (Math, B) and (English, A).

## Important — distinguish 3NF from BCNF

For R(Student, Course, Instructor), suppose each student-course pair determines one instructor and each instructor teaches only one course. The keys are (Student, Course) and (Student, Instructor). Instructor → Course has a prime right side, so 3NF permits it. Instructor cannot determine Student, so BCNF fails.

Splitting into (Instructor, Course) and (Student, Instructor) is lossless. Checking that each student-course pair still has only one instructor now requires comparing information across both tables. This illustrates why a dependency-preserving 3NF design may be preferable.

## Advanced — recognize higher forms

4NF addresses independent multivalued facts. If a person's skills and languages vary independently, store PersonSkill and PersonLanguage separately to avoid every skill-language combination. 5NF addresses more general join dependencies in which several projections can reconstruct a relation exactly. Establish the underlying business rule before splitting.

## Original written practice

**Question.** Given R(P,Q,R,S,T) with PQ → R, R → S and S → T, find all candidate keys, the highest normal form assuming atomic values, and a lossless BCNF decomposition.

**Model answer.** Both P and Q are necessary. Their closure adds R, then S and T. PQ is the only candidate key. No proper subset determines a non-prime attribute, so the relation meets 2NF. R → S violates 3NF because R is not a superkey and S is non-prime. Split off (S,T) on S and then (R,S) on R, leaving (P,Q,R). Each intersection determines the removed relation. Each original dependency remains enforceable in one table.

## Original written practice — preserve ownership history

Suppose an owner can leave and later rejoin the same account. In H(customer, account, start, name, branch, end), each customer has one name, each account belongs to one branch and each customer-account pair can start at most one period per date. Assume only customer → name, account → branch and (customer, account, start) → end and their consequences. Find the key and a lossless BCNF decomposition.

**Model answer.** Customer, account and start occur on no right side, so every key includes all three. Their closure adds name, branch and end, giving the only candidate key. The original two-column ownership key would reject a second period.

1. Split out Customer(customer, name). The shared customer determines the entire extracted table.
2. Split out AccountBranch(account, branch). The shared account determines that table.
3. Retain Period(customer, account, start, end). Its three-column determinant is a key.

Both splits are lossless by the shared determinant test. Each given dependency remains local and each nontrivial determinant in the resulting tables is a superkey. The key alone cannot prevent overlapping periods with different starts.
