# Payment infrastructure in Bangladesh

[Fintech and banking](README.md) · [Core resources](../README.md)

## Essential — recognize the system from the task

This is a study map of documented functions, checked on 30 December 2026. It describes selected systems relevant to written questions. Use dated documents for historical comparisons and the applicable circular for any time-sensitive operational detail.

| Term | Expansion or meaning | Clue in a question |
|---|---|---|
| BACH | Bangladesh Automated Clearing House | Umbrella arrangement for automated cheque and electronic funds clearing |
| BACPS | Bangladesh Automated Cheque Processing System | Cheque images and associated data |
| BEFTN | Bangladesh Electronic Funds Transfer Network | Electronic credit and debit entries, including bulk instructions |
| BD-RTGS | Bangladesh Real Time Gross Settlement | Individual settlement in participant accounts when execution conditions are met |
| NPSB | National Payment Switch Bangladesh | Interoperability across participating institutions, including ATM, POS and Internet Banking Fund Transfer (IBFT) |
| Bangla QR | National interoperable QR standard for retail payments | A customer scans a merchant-presented code |
| MFS | Mobile Financial Services | Mobile-based service such as cash-in or cash-out through an agent |

Bangladesh Bank's [Annual Report 2019–20, chapter 12](https://www.bb.org.bd/pub/annual/anreport/ar1920/chap12.pdf#page=1) describes the two BACH wings. Its [payment systems overview](https://www.bb.org.bd/en/index.php/financialsystems/paysystems) describes NPSB channels. The [December 2025 payment systems report](https://www.bb.org.bd/pub/annual/psdreport/paymentreport_dec2025.pdf#page=16) provides historical context. Naming a service or an instrument alone does not identify its settlement route.

## Worked flow — a cheque from another bank

A customer deposits a cheque drawn on Bank B at Bank A. Bank A is the presenting bank. Bank B is the paying bank.

1. Bank A captures the cheque image and required data. Cheque truncation replaces routine onward movement of the paper item with electronic presentation.
2. BACPS exchanges the relevant image and information. Bank B performs the required checks and accepts or returns the item under the rules.
3. The clearing process calculates positions for participating banks. Settlement discharges the resulting obligations.
4. Bank A reconciles its customer record with the clearing and settlement results. An image captured successfully does not guarantee that the cheque will be paid.

## Worked flow — payroll versus an urgent transfer

**Payroll.** An employer wants to send scheduled salary credits to employees at several banks. In a BEFTN exercise, the originating bank receives approved credit instructions, the network distributes entries to receiving institutions and the receiving banks process the credits. Reconcile accepted and returned entries against the file. A debit entry works in the opposite direction and requires the applicable authorization.

**Urgent settlement.** A treasury department requests an eligible time-critical interbank transfer. In BD-RTGS the participant submits an instruction for individual settlement. Distinguish submission, a possible wait for liquidity, completed settlement in participant accounts and posting to the beneficiary's account.

**How can a gross system settle a net position?** The [BD-RTGS rules, version 2.1, pages 6–7](https://www.bb.org.bd/aboutus/regulationguideline/psd/rtgs_v2_1.pdf#page=6) address settlement instructions arising from other systems, including BACPS and NIKASH-BEFTN. Many retail entries may first yield a net obligation. RTGS then handles the resulting settlement instruction. The original retail entries did not each become separate RTGS transfers. Review the [netting matrix](settlement.md).

## Important — payment switch versus QR standard

For an interbank ATM withdrawal, the ATM belongs to an acquiring institution while the customer's card comes from the issuer. A switch can route a request to the issuer and return its decision. The ATM's record of cash dispensed must later agree with the financial records.

In a Bangla QR merchant example, a compatible app reads the merchant information, the payer checks the merchant and amount and confirms the payment. Participating services process the instruction. The merchant needs a reliable payment result associated with the order. Merely displaying or scanning the code initiates no final discharge of an interbank obligation.

Bangladesh Bank's [Bangla QR guideline, pages 5–6](https://www.bb.org.bd/mediaroom/circulars/psd/jan062021psd01.pdf#page=5) describes the interoperable merchant-presented design. Its [2024–25 annual report](https://www.bb.org.bd/pub/annual/anreport/ar2024-2025.pdf#page=171) also describes TakaPay card transactions routed through NPSB. A card scheme, a switch and a QR format have distinct roles.

## Original written practice

**Question 1.** Choose the relevant arrangement for each task. Explain why the first two share an umbrella despite using different inputs. The tasks are clearing a paper cheque electronically, distributing a salary file and routing an interbank ATM request.

**Model answer.** BACPS handles electronic cheque presentation and BEFTN handles the salary credit entries. Both belong to the BACH clearing arrangement. The ATM example points to NPSB for switching between participants. The input instrument and message path distinguish the three.

**Question 2.** A branch reports a successful ATM authorization but the customer says no cash was received. Which evidence would help reconcile the case?

**Model answer.** Match the transaction reference, amount and timestamp across the issuer's posting, switch status, acquirer's terminal journal and dispense outcome. Check for a reversal or adjustment already recorded. Authorization alone cannot establish that the physical dispense succeeded.
