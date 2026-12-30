# Central bank digital currency

[Fintech and banking](README.md) · [Core resources](../README.md)

## Essential — start with the issuer

A central bank digital currency (CBDC) is digital money denominated in the national unit of account that represents a direct liability of the central bank. In this context a liability identifies who owes the monetary claim. A wallet can be operated by a different institution from the issuer.

| Form or service | Whose claim or liability matters? | Distinguishing point |
|---|---|---|
| Central bank banknote | Central bank | Physical bearer instrument |
| Commercial bank deposit | Commercial bank | A phone or card can provide access to the same deposit |
| Privately issued electronic money | The relevant issuer under its arrangement | A digital balance need not be central bank money |
| Retail CBDC | Central bank | Designed for households and businesses |
| Wholesale CBDC | Central bank | Restricted to eligible financial institutions for settlement uses |
| Fast payment service | Depends on the underlying balance | Moves value between parties and need not create a new monetary claim |

Central bank reserves are already digital in many systems. A wholesale CBDC proposal needs to explain what change in access, functionality or settlement design it introduces. See the [BIS CBDC executive summary](https://www.bis.org/publications/fsi-summary-central-bank-digital-currencies-executive-summary).

## Important — separate design decisions

- **Distribution.** In a direct model the central bank provides more of the customer-facing service. An intermediated design can assign wallets, onboarding and support to regulated providers while the user's claim remains on the central bank.
- **Verification.** Account-oriented designs emphasize authority to update a recorded balance. Token-oriented designs emphasize validation of a digital instrument and the right to transfer it. Real designs can combine features. Token terminology alone establishes neither anonymity nor decentralization.
- **Infrastructure.** A conventional central ledger or a permissioned distributed ledger can support a design. The issuer and access rules define the monetary arrangement. See [distributed ledgers](../emerging-technologies/ledgers.md).
- **Connectivity.** Online payments can check current state centrally. Offline capability can improve continuity but calls for value limits, rules for reconnection and handling of conflicting records.

The BIS [Project Aurum prototype](https://www.bis.org/project/aurum) illustrates why the issuer matters. A privately issued instrument backed by central bank assets and an intermediated CBDC can have distinct liabilities even if their user interfaces look similar.

## Worked numerical — a hypothetical conversion

Suppose a user converts BDT 1,000 from a deposit of BDT 5,000 into retail CBDC. Assume one-for-one conversion, no fees, no additional funding and settlement by reducing the commercial bank's reserves.

| Balance | Change |
|---|---:|
| Customer deposit at bank | −1,000 |
| Customer CBDC holding | +1,000 |
| Commercial bank reserve asset | −1,000 |
| Central bank reserve liability to the bank | −1,000 |
| Central bank CBDC liability to the customer | +1,000 |

The user now holds BDT 4,000 in the deposit and BDT 1,000 in CBDC. On the commercial bank balance sheet, both a deposit liability and a reserve asset fall. The central bank changes the composition of its liabilities. Do not count the two descriptions of the same reserve balance as separate transfers.

## Bangladesh context — research versus issuance

Bangladesh Bank's Chief Economist's Unit published [Working Paper 2601, *Central Bank Digital Currency (CBDC): Concepts and Prospects in Bangladesh*](https://www.bb.org.bd/pub/research/workingpaper/wp2601.pdf#page=1) in February 2026. The paper discusses potential applications and research questions, including [possible survey topics](https://www.bb.org.bd/pub/research/workingpaper/wp2601.pdf#page=20). Cite it as research. It does not establish a public launch, approved technical architecture or issue date.

For a Bangladesh-focused essay, connect each possible benefit to a design requirement and a measurable test.

| Possible goal | Trade-off | Illustrative evaluation |
|---|---|---|
| Inclusion in low-connectivity areas | Device access, usability and reconciliation after disconnection | Completion and reconciliation rates by connectivity group |
| Payment continuity | Operating another critical platform creates dependencies | Recovery time and duplicate-free restoration in a simulation |
| Privacy | Operational oversight and individual confidentiality must coexist | Review collected fields, purpose, retention and who can access them |
| Financial stability | Large shifts out of deposits could affect bank funding | Model different adoption and holding assumptions |

## Original written practice

**Question 1.** A bank offers a wallet under its own brand. Is the balance necessarily a bank deposit?

**Model answer.** The brand identifies the interface provider. Determine who issues the balance and whose liability the customer holds. A bank could give access to deposits or act as an intermediary in a hypothetical CBDC arrangement.

**Question 2.** Write a short answer to “Does a faster retail payment system remove every reason to study CBDC?”

**Model answer.** Faster transfers may address a speed problem using existing deposits. CBDC raises a separate question about direct access to digital central bank money. Compare the proposed benefits with existing payment services, then assess adoption, privacy, continuity and bank funding effects before drawing a conclusion.
