# Written practice — payment cycle and delayed records

[AD (ICT) written guide](README.md) · [Syllabus](../syllabus.md)

**Original exercise, 15 suggested marks.** The cycle, amounts and processing rules below are fictional. The example does not describe the operating rules of any actual payment system.

## Case

A bank reviews four separate services. An employer sends a scheduled payroll file to several banks. A branch presents a cheque drawn on another bank using an image. A customer uses another bank's ATM. A treasury officer requests an eligible urgent transfer for individual settlement.

In a separate clearing exercise, three participants submit the following valid items. Values are in thousands of taka. The cycle includes transactions with event times from 09:00 inclusive to 10:00 exclusive. A dashboard displays arrivals immediately and accepts late corrections. A duplicate delivery of the same ID and content must have no second effect.

| ID | From | To | Amount | Event time | Arrival |
|---|---|---|---:|---|---|
| P1 | A | B | 120 | 09:10 | 09:11 |
| P2 | B | C | 70 | 09:20 | 09:21 |
| P3 | C | A | 40 | 09:30 | 09:31 |
| P2 | B | C | 70 | 09:20 | 09:34 |
| P4 | A | C | 30 | 09:59 | 10:03 |

A colleague claims that scanning a national QR code proves the payer used central bank digital currency. Another proposes using an AI model to decide which duplicate records to remove.

## Questions

1. **Infrastructure, 4 marks.** Match each of the four services to the most relevant Bangladesh payment system and give a reason.
2. **Processing, 3 marks.** Find the raw arrival total at 10:00, the deduplicated total at that instant and the corrected cycle total after 10:03. Explain whether a model is necessary for the stated duplicate rule.
3. **Settlement, 4 marks.** Calculate each bank's corrected net position using received minus sent. Check the positions and find the funding amount represented by total net debits.
4. **Digital money, 4 marks.** Evaluate the QR claim. Identify the defining property of retail CBDC and give one benefit and one limitation of an offline design.

[Open the model answers and marking guide](payment-solution.md)
