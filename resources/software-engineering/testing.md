# Test design, coverage and debugging

[Software engineering](README.md) · [Core resources](../README.md)

## Essential — classify the work

**Verification** checks whether a work product satisfies its specification. **Validation** checks whether the delivered behaviour meets the user's need. A design review can verify a rule before code exists. A teller trying a realistic scenario can uncover a missing user need even when all documented rules pass.

Static techniques examine work without executing the program, for example reviewing a specification for ambiguity. Dynamic testing runs software and compares actual outcomes with expected ones.

| Level | Main question | Example |
|---|---|---|
| Unit | Does one operation satisfy its contract? | Check the result of `withdraw(500)` on a fresh 500 balance |
| Integration | Do collaborators agree? | Confirm that the service saves the balance in the correct account |
| System | Does the whole application work? | Submit a request through the screen and verify the persisted result |
| Acceptance | Is the workflow suitable for its intended user? | Have a teller check the decision and displayed balance against business rules |

In integration testing, a **stub** stands in for a called dependency and can return a prepared record. A **driver** calls the component under test. Top-down integration often uses stubs while bottom-up integration often uses drivers.

## Essential — black-box tests

Select inputs from the [withdrawal requirements](requirements.md) without looking at the code. For an initial balance of 500, equivalence partitioning yields three classes of integers. Amounts ≤ 0 are invalid, 1 through 500 are valid, and amounts ≥ 501 exceed the balance. A representative from each class is a starting point. Boundary value analysis probes the edges where comparison mistakes arise.

Reset the balance to 500 before each row. Assert both the decision and the final state.

| Case | Amount | Expected decision | Expected balance | Rule |
|---|---:|---|---:|---|
| T1 | −1 | Reject | 500 | F2 |
| T2 | 0 | Reject | 500 | F2 |
| T3 | 1 | Accept | 499 | F1 |
| T4 | 2 | Accept | 498 | F1 |
| T5 | 499 | Accept | 1 | F1 |
| T6 | 500 | Accept | 0 | F1 |
| T7 | 501 | Reject | 500 | F2 |

T6 catches an incorrect strict upper bound. T2 catches a check that accidentally accepts zero, even if the balance still looks correct. A decision table summarizes combined conditions. A dash means that the condition cannot affect that decision.

| Condition or action | Rule A | Rule B | Rule C |
|---|---|---|---|
| Amount positive? | No | Yes | Yes |
| Amount ≤ balance? | — | No | Yes |
| Result | Reject | Reject | Accept and subtract |

## Important — white-box tests

Now select cases using control flow. Split the short-circuit condition in the [C++ method](../object-oriented-programming/classes.md) into two decisions for this graph.

```text
1 Start → 2 Amount ≤ 0?
2 Yes → 4 Reject
2 No  → 3 Amount > balance?
3 Yes → 4 Reject
3 No  → 5 Subtract and accept
4 → 6 End
5 → 6 End
```

For this connected graph, cyclomatic complexity is E − N + 2 = 7 − 6 + 2 = 3. Count the seven arrows and six numbered nodes. Two binary decisions plus one give the same result. State how compound conditions are counted because tools can model them differently.

| Independent path | Test |
|---|---|
| 1 → 2 → 4 → 6 | T2 |
| 1 → 2 → 3 → 4 → 6 | T7 |
| 1 → 2 → 3 → 5 → 6 | T3 |

Statement coverage counts executed statements divided by all executable statements. Branch coverage counts exercised branch outcomes divided by all branch outcomes. T2 and T3 reach both result blocks, yet they miss the true outcome at node 3. Even all three paths above miss the exact upper boundary of 500. Coverage alone cannot show that the specified boundaries are correct.

## Important — after a failure

Testing reveals a discrepancy. Debugging locates the cause, corrects it and checks the result. **Confirmation testing** reruns the failing scenario. **Regression testing** checks whether the change affected existing behaviour. For the [response time target](requirements.md), record every duration and count how many meet the threshold. Functional tests alone provide no performance evidence.

## Original written practice

**Question.** A developer changes the rejection condition from `amount > balance` to `amount >= balance`. Which listed test detects the change? Propose a follow-up test using two consecutive calls.

**Model answer.** Only T6 distinguishes those comparisons among the listed cases. From 500, withdraw 500 and then 1 without resetting. Expect success with zero remaining and then rejection with zero unchanged. Check the stored balance after both calls to detect a missing update.
