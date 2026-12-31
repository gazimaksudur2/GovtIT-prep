# From a fee change to an acceptance test

[Software engineering](README.md) · [Original requirements](requirements.md) · [C++ policy implementation](../object-oriented-programming/policy-trace.md)

## Essential — resolve an ambiguous request

A fictional branch asks, “Add a five-unit withdrawal fee, but keep the free service.” Does the fee come out of the requested payout? Is a declined request chargeable? Who chooses the policy? Each answer affects the implementation and tests.

For this exercise the branch assigns a policy before the call. Process one integer request at a time. The customer receives the full requested amount on success. The account pays the fee in addition. Ignore physical cash handling. These assumptions describe this exercise only.

| ID | Agreed behavior | Observable evidence |
|---|---|---|
| R1 | Free keeps the original rule. Flat charges five units on success. | With 100 available, requesting 10 leaves 90 under Free and 85 under Flat. |
| R2 | Accept a positive amount when the combined debit fits, including equality. | Flat accepts 95 against 100 and leaves zero. |
| R3 | Reject all other requests without charging or changing the balance. | Flat rejects 96 against 100 and leaves 100. |

The original rule allowed withdrawal of the entire balance. Qualify that rule by policy in the new specification. Leaving both versions unconditional would make the expected result for 100 ambiguous.

## Important — assign the work

Use an incremental [development process](life-cycle.md). Preserve the Free behavior in tests, introduce Flat behind the same interface and demonstrate both to a teller. This permits early review of the changed boundary. It also requires maintaining tests for both policies.

### Design and rejection sequence

```text
Caller             Account                    Flat policy
  │ withdraw(96)      │                            │
  ├──────────────────►│ check 0 < 96 ≤ 100         │
  │                   ├────── fee(96) ────────────►│
  │                   │◄──────── 5 ────────────────┤
  │                   │ 5 exceeds 100 − 96         │
  │◄──── false ───────┤ leave balance at 100       │
  ├── available() ───►│                            │
  │◄──── 100 ─────────┤                            │
```

The caller supplies the assigned policy. The policy quotes a fee. Only the account changes the balance. A request for zero stops before the fee call. If the caller also deducted fees, the same request could be charged twice.

### Estimate the change

Use the [critical path method](estimation.md). Assume one full-time person per active task, enough people for parallel tasks, a common working calendar and no overhead. Durations are fictional working days. Day 0 is the start.

| Task | Work | Depends on | Days | Earliest start | Earliest finish |
|---|---|---|---:|---:|---:|
| A | Agree R1–R3 | None | 1 | 0 | 1 |
| B | Implement policies and account checks | A | 3 | 1 | 4 |
| C | Prepare independent acceptance cases | A | 2 | 1 | 3 |
| D | Run integrated checks | B, C | 2 | 4 | 6 |
| E | Teller review | D | 1 | 6 | 7 |

D starts at max(4,3) = 4. Path A–B–D–E takes 7 days. A–C–D–E takes 6, leaving C one day of slack. Effort is 1 + 3 + 2 + 2 + 1 = 9 person-days. At BDT 4,000 per person-day the labour estimate is BDT 36,000. Multiplying the rate by seven would omit two days of parallel work.

## Important — choose tests that expose a defect

Reset the balance to 100 before every row. Under Flat the valid interval is 1 through 95. Choose the smallest and largest valid integers and their immediate neighbours. Check both return value and balance. See the [boundary analysis reference](https://istqb.org/wp-content/uploads/2025/10/Boundary-Value-Analysis-white-paper.pdf) and [test design lesson](testing.md).

| Test | Policy | Amount | Expected result | Balance | Requirement |
|---|---|---:|---|---:|---|
| T1 | Flat | 0 | Reject | 100 | R3 |
| T2 | Flat | 1 | Accept | 94 | R1, R2 |
| T3 | Flat | 2 | Accept | 93 | R1, R2 |
| T4 | Flat | 94 | Accept | 1 | R1, R2 |
| T5 | Flat | 95 | Accept | 0 | R2 |
| T6 | Flat | 96 | Reject | 100 | R3 |
| T7 | Free | 100 | Accept | 0 | R1, R2 |
| T8 | Free | 101 | Reject | 100 | R3 |

Suppose T6 returns success and leaves −1. The arithmetic 100 − 96 − 5 = −1 suggests the system checked only the amount before debiting both components. Inspect the guard before changing the code. Rerun T6 after repair to confirm the fix. Rerun T5 to detect an accidental rejection at equality and T7–T8 to catch regressions in Free.

## Original written practice 1 — test successive operations

A service passes every isolated case but sometimes uses the opening balance for later decisions. Write a two-request test under Flat that exposes this defect.

**Model answer.** Start at 100. Request 60, expect success and 35 left. Without resetting, request 31. Its debit is 36, so expect rejection and 35 left. A stale comparison with 100 would approve the second request. Read the stored balance after each call.

## Original written practice 2 — revise the schedule

Preparing cases now takes four days. Recalculate duration, critical path, effort and labour cost. What happens if only one person can perform both B and C?

**Model answer.** With parallel work C ends at day 5. D ends at 7 and E at 8. The controlling path is A–C–D–E. Effort is 9 + 2 = 11 person-days, costing BDT 44,000. With B and C sequential the project takes 1 + 3 + 4 + 2 + 1 = 11 working days. At the same rates and effort the labour cost stays unchanged.

## Original written practice 3 — evaluate a proposed fix

To prevent negative balances, a developer deducts the amount first and returns failure if the fee then exceeds the remainder. Which requirement could still fail? Give evidence.

**Model answer.** R3 requires unchanged state. For T6 the premature debit leaves 4. Reporting rejection with balance 4 still fails. Validate both components before changing the account.

**Revision.** Carry one requirement ID from the rule through the design to a test. At a join use the latest prerequisite finish. Sum labour separately.
