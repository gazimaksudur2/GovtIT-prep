# Secure development, errors and audit records

[Secure programming](README.md) · [Core resources](../README.md)

## Essential — build security into the development cycle

The [NIST Secure Software Development Framework, version 1.1](https://csrc.nist.gov/pubs/sp/800/218/final) groups practices around preparing the organization, protecting software, producing well-secured software and responding to vulnerabilities. Apply these concerns to the [software life cycle](../software-engineering/life-cycle.md) from requirements onward.

| Stage | Decision | Evidence |
|---|---|---|
| Requirements | Which roles can request and approve an adjustment? | Permission matrix and rejection criteria |
| Design | Where does a request cross a trust boundary? | Data flow from browser to service to database |
| Implementation | How are inputs, permissions and failures handled? | Reviewed checks, parameterized operations and limited errors |
| Testing | What happens on rejection, duplicate delivery and interruption? | Automated results and reconciliation checks |
| Release | Who can change the code and which dependencies ship? | Approved build, component inventory and rollback plan |
| Maintenance | Who evaluates updates and verifies fixes? | Assigned owner, review record and regression tests |

A **trust boundary** is a point where the level of trust or control changes. A branch ID arriving from a form crosses such a boundary. For a brief threat model, draw the data flow, identify assets and assumptions at each crossing, state what could go wrong and assign a control and test.

## Worked design — one approval, one effect

A report adjustment must be pending, approved by an eligible checker and posted once. A network interruption can hide the success response from the user. The client may repeat the same logical request. See [HTTP idempotency](../web-technologies/http.md) for why the method alone cannot settle this case.

For this classroom scenario, keep the adjustment, posting and outcome in the same transactional database.

1. Authenticate the caller and check the current branch and operation permissions.
2. Use a request reference scoped to that caller and operation. A repeated reference must match the original inputs. Return a prior result only if the caller is still authorized to see it.
3. In one transaction, enforce a unique request record and condition the status change on pending state, correct branch and a different approver from the creator. Require exactly one successful transition.
4. Record the posting once under a unique adjustment reference. Save the decision and outcome with it. Roll back failed changes together.
5. Confirm success after commit. For concurrent duplicates, resolve the uniqueness conflict using the authoritative committed result. If the commit outcome is uncertain, reconcile before taking further action.

The request reference recognizes retried delivery. The unique adjustment constraint also protects against two distinct requests trying to post one adjustment. Merely checking for a previous row and inserting later can race under concurrency. An external payment system would require additional coordination beyond this single-database exercise.

## Important — audit without exposing the report

An internal audit event for an approval request could look like this.

```text
time=2026-01-15T09:14:00Z  request=R42  actor=S17
action=approve  object=J51  result=denied  reason=self_approval
```

The event describes a denied self-approval attempt. It records enough references for an authorized reviewer to locate the relevant records. Avoid recording passwords, session identifiers, tokens or full sensitive payloads. Restrict log access, protect against alteration, synchronize clocks and follow the retention policy. Denials and failed attempts also need a logging path that survives rollback of business changes. See the [OWASP logging guide](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html).

Show a caller a brief explanation appropriate to their permissions and a reference for support. Avoid exposing internal file paths, queries or stack traces. A timeout can leave the result unknown. A message such as “Status pending confirmation, reference R42” is more accurate than reporting a definite failure without evidence.

## Original written practice

**Question 1.** An approval commits but the response is lost. The same checker retries with the same reference and unchanged inputs. Give three expected test assertions.

**Model answer.** After checking the caller's current permission, the service returns the stored outcome. The adjustment remains approved and there is exactly one posting. A retry may produce an additional audit event without a second monetary effect.

**Question 2.** Distinguish static review, dynamic tests and dependency review for this change.

**Model answer.** Static review inspects the decision logic and transaction boundaries without running the program. Dynamic tests exercise approved and rejected cases in a controlled test environment. Dependency review identifies the components and versions used, evaluates relevant maintenance notices and plans tested updates.
