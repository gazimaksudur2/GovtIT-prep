# Clearing, settlement and reconciliation

[Fintech and banking](README.md) · [Core resources](../README.md)

## Essential — follow one payment

Consider a card purchase involving two institutions. The **issuer** provides the card to the customer. The **acquirer** provides merchant acceptance services. A gateway takes payment details from a checkout and passes the request to a processor. A switch routes messages between participants. A single organization may perform several roles.

```text
Customer → Merchant → Gateway or terminal → Acquirer → Switch → Issuer
Customer ← Merchant ←         Authorization response         ← Issuer

Accepted records → Clearing → Settlement of obligations → Reconciliation
```

1. **Initiation and authentication.** The customer supplies the instruction and any required proof.
2. **Authorization.** The issuer decides whether to approve the request. Approval may reserve funds. A merchant may subsequently submit the completed transaction for capture.
3. **Clearing.** Participants exchange, check and reconcile records to establish obligations. Some arrangements offset amounts through netting.
4. **Settlement.** Funds move to discharge obligations. Finality is determined under the governing rules. Timing of customer credit, merchant payout and interbank settlement can differ.
5. **Reconciliation.** Compare internal postings with independent records, identify differences and resolve them through approved adjustments.

The precise stages vary by instrument. A credit transfer need not use card capture. An immediate notification alone establishes little about the interbank settlement model. See the [BIS discussion of payment arrangements](https://www.bis.org/publications/innovations-payments_0.pdf#page=3).

## Worked numerical — multilateral netting

Suppose three banks exchange instructions in one cycle. Rows show the sender. Amounts are in thousands of taka.

| Sender | To A | To B | To C | Total sent |
|---|---:|---:|---:|---:|
| A | — | 100 | 40 | 140 |
| B | 30 | — | 20 | 50 |
| C | 50 | 10 | — | 60 |
| Total received | 80 | 110 | 60 | 250 |

Define net position = received − sent. A has 80 − 140 = −60, B has 110 − 50 = +60 and C has 60 − 60 = 0. A owes BDT 60,000 into settlement. B receives BDT 60,000. C has no net obligation even though it sent and received payments.

Check that positions sum to zero. Total gross instruction value is BDT 250,000. Total net debits are BDT 60,000. Adding the absolute values of all three positions would count the same settlement value twice.

## Important — gross versus deferred net settlement

| Criterion | Real-time gross settlement | Deferred net settlement |
|---|---|---|
| Unit | Each eligible instruction individually | Net positions for a cycle |
| Timing | When execution conditions are met | At the settlement point for the cycle |
| Liquidity | May require more funds during the day | Offsetting can reduce the amount to fund |
| Concern | Queues when liquidity is insufficient | Exposure until final settlement and handling a participant shortfall |

Gross value does not equal the opening liquidity required. Suppose A must send 100 to B and later receives 80 from B. If A pays first and has no credit facility, it needs 100 available for that payment. If the 80 settles first, A needs only 20 of its own opening funds for the same outgoing transfer. Order matters.

## Worked scenario — an uncertain result

A customer's app times out after submitting a payment. The internal record shows a debit and the external statement is still pending. A timeout describes the communication result. Mark the business outcome as unresolved until the authoritative status is known.

Match the stable transaction reference, amount, currency, business date and status. Distinguish delayed records, missing postings, duplicates and amount mismatches. Use the scheme's permitted status and adjustment procedures. Preserve the original history. A later refund can be a separate payment even if the first transfer settled finally. Compare [duplicate-resistant processing](../secure-programming/assurance.md).

## Original written practice

**Question 1.** Add a transfer of 15 thousand from C to A to the matrix. Recompute positions.

**Model answer.** A receives 95 and sends 140, giving −45. B remains +60. C receives 60 and sends 75, giving −15. Total net debits remain 60 thousand although gross value rises to 265 thousand.

**Question 2.** The bank and switch both show 100 payments totaling BDT 80,000. Does that prove a match?

**Model answer.** No. One missing payment and one duplicated payment of the same amount could cancel in both totals. Compare individual references and their final states, then investigate unmatched items.
