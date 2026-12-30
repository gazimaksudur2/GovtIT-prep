# Identity and access management

[Cybersecurity](README.md) · [Core resources](../README.md)

## Essential — separate identity from permissions

A staff member requests the daily report for North branch.

1. **Identification** supplies a claimed identity such as an employee ID. Identity proofing at enrolment establishes who should receive the account.
2. **Authentication** verifies control of an authenticator associated with the account.
3. **Authorization** checks whether that principal may perform this action on this resource under the current conditions.
4. **Accounting** records relevant activity for review. An event might include staff reference, action, branch reference, time and outcome.

Authentication, authorization and accounting form AAA. A successful sign-in establishes a session. The report service must still evaluate the requested branch and operation on each request.

## Essential — recognize independent factors

| Factor | Example | Detail to explain |
|---|---|---|
| Knowledge | Password or memorized PIN | Two knowledge secrets still use one factor category |
| Possession | Registered security key or one-time code generator | The user demonstrates control of an enrolled device |
| Inherence | Fingerprint or facial characteristic | A biometric can locally activate a physical authenticator |

Multi-factor authentication (MFA) combines distinct factor types. A password followed by a PIN is two steps using the same factor. A registered security key activated by a PIN can combine possession and knowledge in one device. A time-limited code may still be disclosed to an impostor. A properly implemented phishing-resistant authenticator binds the authentication to the intended service.

For centrally verified passwords, store a per-password salt and the result of a suitable password hashing scheme with its parameters. Use a maintained password library. A salt can be stored alongside the verifier. A password verifier serves a different purpose from a recoverable encrypted document. See [NIST SP 800-63B-4, authentication and authenticator management](https://pages.nist.gov/800-63-4/sp800-63b.html).

## Important — choose an access model

| Model | Basis of a decision | Example |
|---|---|---|
| Discretionary access control (DAC) | An authorized owner grants access | A document owner shares a draft |
| Mandatory access control (MAC) | Centrally enforced labels and clearances | A user cannot override the classification policy |
| Role-based access control (RBAC) | Permissions attached to a job role | Auditors can read audit summaries |
| Attribute-based access control (ABAC) | Rules about the subject, action, object and environment | A reviewer may see a report only for an assigned branch and an active assignment |

The [NIST guide to ABAC](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) describes how a policy evaluates attributes of the subject, object, operation and environment.

**Least privilege** gives only the permissions needed for a task and only for the necessary period. **Separation of duties** divides conflicting responsibilities. Combining role and resource checks can implement both. The [OWASP authorization guide](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) emphasizes explicit grants and consistent checks across requests.

## Worked example — maker and checker

Assume a fictional rule for a report adjustment. A maker can prepare an adjustment. A checker can approve a pending adjustment in an assigned branch, provided the checker is a different person from the creator. One employee may hold different roles on separate assignments.

| Person and request | Result | Reason |
|---|---|---|
| North maker creates a North draft | Allow | Role and branch match |
| Same person later requests approval of that draft as a checker | Deny | The creator cannot approve the same adjustment |
| Independent Central checker requests approval of the North draft | Deny | Wrong branch |
| Independent North checker reviews a pending North draft | Allow | All required conditions hold |
| Same checker tries to approve the completed adjustment again | Deny | The draft is no longer pending |

The creator and current status must come from trusted records. Recheck the conditions when committing a change so two concurrent decisions cannot both act on stale state. Compare [transaction isolation](../database-management/concurrency.md).

## Original written practice

**Question 1.** An employee moves from North to Central and can still view North reports. Was authentication necessarily at fault? Propose a correction and evidence of success.

**Model answer.** The employee may have authenticated correctly. The stale authorization grant is the likely issue. Remove obsolete assignments, refresh or revoke affected sessions as required and verify that North access is denied while the approved Central access succeeds. Review the history of grants and relevant access events.

**Question 2.** Explain single sign-on (SSO) and MFA using one example.

**Model answer.** SSO lets a staff member authenticate through an identity provider and use that sign-in for several participating applications. MFA specifies the independent evidence used during authentication. The identity provider can require MFA once and then support SSO, while each application enforces its own permissions.
