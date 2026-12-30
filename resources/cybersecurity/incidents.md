# Incident response and business recovery

[Cybersecurity](README.md) · [Core resources](../README.md)

## Essential — distinguish observations from conclusions

An **event** is an observable occurrence. An **alert** signals something worth investigating. An **incident** involves an actual or imminent adverse security event that warrants a coordinated response under the organization's criteria. One alert may be a mistake. Several related observations can reveal a wider problem.

The [NIST incident response guidance, SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) connects incident response to the [six CSF functions](risk.md). Preparation includes assigning decision makers, knowing critical systems, protecting evidence sources and exercising recovery. Detection, response and recovery may overlap. Lessons learned inform future preparation.

## Worked scenario — interrupted reporting

At 09:10, staff report that several shared files are unreadable. At 09:12, monitoring shows unexpected file changes. At 09:16, the service owner confirms a reporting outage. The cause and extent of disclosure remain unknown.

| Task | Action in a written response | Evidence or output |
|---|---|---|
| Triage | Notify the designated response team, establish a timeline and assess affected workflows | Incident reference, known symptoms, scope and uncertainty |
| Contain | Coordinate isolation of affected systems through authorized responders, protect recovery copies and activate the approved fallback | Decisions, time, affected services and continuity status |
| Preserve and analyze | Retain relevant logs and evidence before rebuilding, record handling and investigate related systems | Correlated timeline and assessed cause |
| Remove the cause | Repair the confirmed problem, restore trusted configurations and review affected access | Verification that the condition was addressed |
| Recover | Restore validated data in a controlled environment, reconcile records, obtain service-owner acceptance and monitor | Recovery point, elapsed time and reconciliation results |
| Improve | Review decisions, assign corrective actions and repeat the exercise | Named owners and evidence that changes worked |

For a suspected ransomware event, coordinated containment and restoration from protected, tested copies are covered in the [CISA and MS-ISAC ransomware guide](https://www.cisa.gov/sites/default/files/2023-10/StopRansomware-Guide-508C-v3_1.pdf). The table is an exam exercise. Actual incident actions follow the organization's approved response and communication procedures.

## Important — preserve reliable evidence

A useful record states who observed what, the time and time zone, the affected service, the decision taken and who authorized it. Correlate application, identity, endpoint and infrastructure events. Distinguish the first known symptom from the actual start of the incident.

**Chain of custody** documents how evidence passed between people or systems. Record its identifier, collection context, handlers, handover times, purpose and storage location. Restrict access to originals and use controlled copies for analysis. Keep sensitive content out of broad status messages.

For the scenario above, a suitable first update is “The reporting service is unavailable. The incident team is assessing the scope. Use the approved fallback for time-sensitive work.” Claiming that customer records were stolen or that no disclosure occurred would go beyond the evidence.

## Important — restoration versus reconciliation

Restoring an application may bring up its login page before the data is fit for use. Compare totals against an independent source, identify activity after the restored point and account for work recorded during the fallback period. Avoid posting an item twice when normal processing resumes. See [recovery objectives](../data-centres/recovery.md).

## Original written practice

**Question 1.** At 09:45 the application responds again. A restored report has 997 rows while an approved source lists 1,000 distinct entries. Give a recovery decision.

**Model answer.** Keep the report pending verification. Compare the two sets by stable entry IDs, examine omissions and duplicates and reconcile totals. A count difference of three establishes a net discrepancy, not the identities or exact number of missing records. Obtain approval before resuming normal distribution.

**Question 2.** Which role does a business continuity plan play while technicians restore the report database?

**Model answer.** It specifies how essential work continues, who authorizes the alternate process and how pending work is recorded. Technical disaster recovery restores the systems. A reconciliation step connects the two before normal service resumes.
