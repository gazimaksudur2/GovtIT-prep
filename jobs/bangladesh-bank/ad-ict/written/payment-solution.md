# Model answers — payment cycle and delayed records

[Practice question](payment-case.md) · [AD (ICT) written guide](README.md)

Suggested marking for this original exercise totals 4 + 3 + 4 + 4 = 15. Accept equivalent reasoning with consistent units.

## 1. Infrastructure — 4 marks

Award one mark for each explained match.

- **BEFTN** handles electronic credit entries such as the salary file.
- **BACPS** supports electronic presentation of cheque images and related data.
- **NPSB** provides switching between participating institutions for the interbank ATM request.
- **BD-RTGS** supports individual gross settlement of the eligible urgent transfer.

Review [Bangladesh payment infrastructure](../../../../resources/fintech-and-banking/bangladesh.md).

## 2. Processing — 3 marks

- **1 mark.** Raw arrivals at 10:00 sum to 120 + 70 + 40 + 70 = 300 thousand taka.
- **1 mark.** Count P2 once to get 230 thousand. Exact identity and matching content provide a deterministic rule. An AI classifier would add avoidable uncertainty here.
- **1 mark.** P4 belongs to this cycle because its event time is 09:59. Add 30 to obtain 260 thousand after correction. Retain the revision history.

Review [stream processing](../../../../resources/big-data/streams.md) and [choosing an AI task](../../../../resources/emerging-technologies/ai.md).

## 3. Settlement — 4 marks

Give one mark per correct position and one for the consistency and funding check. Units are thousands of taka.

| Participant | Received | Sent | Net position |
|---|---:|---:|---:|
| A | 40 | 150 | −110 |
| B | 120 | 70 | +50 |
| C | 100 | 40 | +60 |
| Total | 260 | 260 | 0 |

Only A is a net debtor. Total net debits are BDT 110,000. B and C together receive the same amount. The zero sum verifies the arithmetic but cannot detect every duplicate, since a duplicate can increase both a debit and a credit equally.

Review [netting and reconciliation](../../../../resources/fintech-and-banking/settlement.md).

## 4. Digital money — 4 marks

- **1 mark.** A QR code supplies payment information to an application. It does not establish the issuer of the balance.
- **1 mark.** Retail CBDC is a direct liability of the central bank for use by the public. A commercial bank deposit remains the bank's liability even when accessed through the same style of interface.
- **1 mark.** Offline use could support payments during a temporary connectivity outage.
- **1 mark.** Delayed synchronization complicates reconciliation. The design needs rules for limits, reconnection and conflicting records.

Review [CBDC and the Bangladesh research context](../../../../resources/fintech-and-banking/cbdc.md).
