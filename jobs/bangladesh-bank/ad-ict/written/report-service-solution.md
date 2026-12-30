# Model answers — branch reporting during an outage

[Practice question](report-service-case.md) · [AD (ICT) written guide](README.md)

**Suggested marking guide for original practice.** Award credit for equivalent reasoning. The four parts total 3 + 4 + 4 + 4 = 15 marks.

## 1. Identity and evidence — 3 marks

- **1 mark.** Authentication confirms control of the account's authenticator. The current assignment permits Central reports. A North request can therefore be denied after a successful sign-in.
- **1 mark.** Refresh permissions or invalidate the stale session so its branch selection agrees with the current assignment. The server must enforce the current grant even before the interface refreshes.
- **1 mark.** The denial alone does not prove disclosure, malicious intent or a link to the power fault. Preserve the relevant events and investigate without asserting an unsupported cause.

Review [identity and access management](../../../../resources/cybersecurity/access.md) and [incident assessment](../../../../resources/cybersecurity/incidents.md).

## 2. Data and software controls — 4 marks

- **1 mark.** Export the branch name, account count and combined balance. Exclude customer names and contact numbers from this summary.
- **1 mark.** For both display and export, verify the caller's current permission for the operation and requested branch before releasing data.
- **1 mark.** Only an eligible checker distinct from the creator may approve a pending adjustment. Enforce the state change once in the transaction.
- **1 mark.** With the transferred employee's old session, check that a North request returns no report. After refreshing access, confirm the approved Central request succeeds. Check the download as well as the screen.

Review [data minimization](../../../../resources/data-security/life-cycle.md), [application authorization](../../../../resources/secure-programming/web.md) and [approval handling](../../../../resources/secure-programming/assurance.md).

## 3. Recovery — 4 marks

| Measure | Calculation, 1 mark each | Verdict, 1 mark each |
|---|---|---|
| Data gap | 10:05 − 09:52 = 13 minutes | RPO missed by 3 minutes |
| Restoration time | 10:54 − 10:05 = 49 minutes | RTO missed by 4 minutes |

The target requires accepted service. The login page at 10:32 demonstrates only partial recovery. At that time the totals have yet to be checked. The 10:00 access event is outside the outage interval. A better recoverable point and faster restoration address different shortfalls.

Review the [RPO and RTO timeline](../../../../resources/data-centres/recovery.md).

## 4. Virtualization and resilience — 4 marks

- **1 mark.** Peak requirement = ceiling(240/90) = 3 functioning VMs. Two would handle only 180 requests per second.
- **1 mark.** Each host must be able to carry the peak immediately after the other fails. Run three VMs on each host, six in total. The surviving three can handle 270 requests per second.
- **1 mark.** Check a shared dependency such as a single upstream power feed, network switch or database instance. Sufficient throughput does not guarantee independent failure paths.
- **1 mark.** A faulty update or deletion can reach all live replicas. An independent, tested historical copy provides a recovery option.

Review [VM placement](../../../../resources/cloud-computing/virtualization.md), [capacity calculations](../../../../resources/cloud-computing/scaling.md) and [storage redundancy](../../../../resources/data-centres/storage.md).
