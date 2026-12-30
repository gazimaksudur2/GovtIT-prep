# Requirements, use cases and data flow diagrams

[Software engineering](README.md) · [Core resources](../README.md)

## Essential — make requirements testable

Elicit needs through interviews, observation, document review and prototypes. Analyze conflicts, document the agreed requirements and validate them with affected users. A software requirements specification (SRS) typically records scope, actors, interfaces, functional behaviour, quality constraints, assumptions and acceptance criteria.

A **functional requirement** specifies behaviour. A **non-functional requirement** specifies a quality or constraint such as response time, availability or portability. Both can be tested if their conditions and expected results are clear.

Consider a simplified withdrawal exercise. An identified active account starts with a nonnegative balance. Amounts are integers in whole units. Requests are processed one at a time. Physical cash handling and simultaneous updates are outside this example.

| ID | Requirement | Acceptance evidence |
|---|---|---|
| F1 | Accept a positive amount up to the available balance and subtract it exactly once per request | Starting at 500, requesting 500 succeeds and leaves 0 |
| F2 | Reject a nonpositive or excessive amount and preserve the balance | Starting at 500, requesting 501 fails and leaves 500 |
| Q1 | In a specified test environment, at least 95% of 1,000 sequential requests must receive a decision within 2 seconds each | Measure elapsed time from service entry to response for every request and count qualifying results |

Q1 is an original practice target. Exactly 950 qualifying responses pass. An average of two seconds cannot demonstrate this percentile requirement.

## Worked use case — withdraw an amount

| Element | Description |
|---|---|
| Primary actor | Teller |
| Precondition | Teller has selected an active account |
| Trigger | Teller submits the account ID and amount |
| Main flow | Load balance, validate amount, record the new balance and return confirmation |
| Alternative flow | On invalid amount return rejection without a balance update |
| Success postcondition | New balance equals old balance minus the request |
| Failure postcondition for F2 | Balance is unchanged |

A precondition should not assume the very condition the system is meant to check. Declaring that every amount is valid would remove the rejection path from this use case.

## Important — model data movement

A data flow diagram (DFD) shows what data moves between external entities, processes and stores. In these text diagrams square brackets denote an external entity, parentheses a process and double bars a data store. Use verb phrases for processes and nouns for data flows.

**Context diagram** with the whole service as one process.

```text
[Teller] -- account ID, amount --> (0 Withdrawal service)
[Teller] <-- decision, balance --- (0 Withdrawal service)
```

**First decomposition** of the same service. Repeated labels refer to the same element.

```text
[Teller] -- account ID, amount --> (1 Evaluate request)
(1 Evaluate request) -- account ID --> ||Accounts||
||Accounts|| -- current balance --> (1 Evaluate request)
(1 Evaluate request) -- approved balance update --> ||Accounts||
(1 Evaluate request) -- outcome, balance --> (2 Prepare response)
(2 Prepare response) -- decision, balance --> [Teller]
```

The external inputs and outputs match those of the context diagram. This is **balancing**. The approved update carries the account ID and new balance only for successful requests. A DFD does not specify the exact time order or program branches. Use a [sequence diagram](design.md) to show the order of calls. Avoid direct entity-to-store arrows that bypass a process.

## Original written practice

**Question 1.** Replace “the service should be reliable” with a measurable requirement. Compute the maximum downtime for 99.9% availability over 30 days, counting all downtime.

**Model answer.** Require availability of at least 99.9% during a 30-day observation window, measured as available time divided by total time. The window has 30 × 24 × 60 = 43,200 minutes. Allowed downtime is 0.001 × 43,200 = 43.2 minutes, or 43 minutes 12 seconds.

**Question 2.** A lower-level DFD adds an email receipt sent directly to a customer. What should change?

**Model answer.** Confirm the new actor and receipt requirement with stakeholders. If approved, add the customer and outgoing receipt flow to the context diagram, revise the relevant use case and add an acceptance check. Otherwise the diagrams disagree about the system boundary.
