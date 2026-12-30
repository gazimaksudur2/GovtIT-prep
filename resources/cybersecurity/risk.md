# Security goals, threats and risk

[Cybersecurity](README.md) · [Core resources](../README.md)

## Essential — name the property at risk

A branch service produces a daily report. Three incidents affect the same file in different ways.

| Property | Meaning | Failure | Illustrative control |
|---|---|---|---|
| Confidentiality | Only authorized parties learn the contents | A report goes to the wrong branch | Restrict access by assignment and limit exported fields |
| Integrity | Protect information from improper changes or destruction | A posting is omitted from the total | Reconcile with the approved ledger and record adjustments |
| Availability | Authorized users can obtain the service when needed | An outage blocks the morning report | Provide an alternate service path and test recovery |

These three goals form the **CIA triad**. A single event can affect all three. For example, ransomware can interrupt service, alter files and accompany data disclosure. A restored copy can address availability without resolving who obtained the original data.

**Authenticity** concerns whether the source is genuine. **Accountability** links an action to an identifiable actor through evidence such as an audit record. **Non-repudiation** concerns evidence that supports resolving a later dispute about an action. The strength of that evidence depends on identity checks, key custody, timestamps and record integrity.

## Essential — separate the terms

| Term | Meaning in the report example |
|---|---|
| Asset | The report, the service and the records it summarizes |
| Threat | An event or actor capable of causing harm, including a mistake |
| Vulnerability | Staff assignments are never updated after transfers |
| Risk | A transferred employee could see reports for a former branch, exposing restricted information |
| Control | Remove old assignments during transfers and periodically review access |
| Residual risk | A delay in the staff directory can leave an old grant active until reconciled |

For the wider process of identifying threats, vulnerabilities, likelihood and impact, see [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final).

A control may **prevent** an event, **detect** one or **correct** the result. For example, an approval rule prevents an unreviewed change, a discrepancy alert detects one and an approved reversal corrects the ledger. These functions are distinct from the form of the control. A training policy is administrative, an access check is technical and a restricted server room is physical.

Risk responses include avoiding an unnecessary activity, reducing its likelihood or impact, transferring some financial consequences by contract, or explicitly accepting a remaining risk. Outsourcing an activity still leaves decisions about acceptable service and information use with the organization.

## Worked numerical — annualized loss

Use this simplified classroom model when a problem supplies an asset value, loss fraction and expected frequency. All amounts are fictional.

1. A disruption affects 25% of an asset valued at BDT 800,000. The single loss expectancy (SLE) is 800,000 × 0.25 = BDT 200,000 per event.
2. One event every four years on average gives an annualized rate of occurrence (ARO) of 0.25 events per year.
3. Annualized loss expectancy (ALE) = SLE × ARO = BDT 50,000 per year.
4. A safeguard reduces expected frequency to 0.05 per year with the same loss per event. New ALE = BDT 10,000. The expected reduction is BDT 40,000 per year.
5. If the safeguard costs BDT 24,000 per year, the estimated net annual benefit is BDT 16,000.

Frequency is an average. The calculation does not predict exactly when an incident will occur. A decision may also depend on rare severe outcomes, privacy, service commitments and uncertainty in the estimates.

## Important — organize a longer answer

The [NIST Cybersecurity Framework 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) groups security outcomes into six functions. Apply them together. They describe ongoing responsibilities rather than a one-time sequence.

| Function | Application to the branch service |
|---|---|
| Govern | Assign responsibility for access decisions and acceptable disruption |
| Identify | Inventory reports, users and dependencies |
| Protect | Enforce permission checks and protect stored data |
| Detect | Review unusual access or failed reconciliation |
| Respond | Contain an incident and coordinate communications |
| Recover | Restore trusted service and check results with users |

## Original written practice

**Question 1.** A signed report contains incorrect totals because the source data was incomplete. Which goal failed, and why did signing fail to prevent it?

**Model answer.** The business record lacks integrity. A valid signature can show that the signed contents remain unchanged and link them to a signing key. It cannot establish that every required posting was present before signing. Reconcile counts and totals against the source before release.

**Question 2.** A recovery improvement cuts the loss per event from BDT 200,000 to BDT 80,000. Frequency remains 0.25 per year. Find the break-even annual cost using only expected loss.

**Model answer.** Annual loss falls from BDT 50,000 to 80,000 × 0.25 = BDT 20,000. The expected reduction, BDT 30,000 per year, is the break-even annual cost in this model.
