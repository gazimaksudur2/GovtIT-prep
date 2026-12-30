# Fintech and digital banking

[Fintech and banking](README.md) · [Core resources](../README.md)

## Essential — identify the layer

Financial technology (fintech) applies computing and communications to financial products, operations or delivery. Examples include mobile payments, automated reconciliation and software that checks application forms. A traditional bank can use fintech internally. The term describes innovation in financial activity and does not identify a particular licensing category.

| Component | Responsibility | Example |
|---|---|---|
| Channel | Accept a customer instruction or present information | App, ATM, browser or agent interface |
| Application service | Check permissions, limits and business rules | Determine whether a transfer request can proceed |
| Core banking system | Maintain customer accounts, balances and postings across branches | Record the debit and preserve the transaction reference |
| Payment interface | Exchange instructions and results with other participants | Submit a permitted interbank instruction |
| Reporting and reconciliation | Check records across independent sources | Match the bank's totals to a settlement statement |

A centralized core lets authorized branches work from consistent account records. A shared outage can affect many channels, so the design also needs [tested recovery](../data-centres/recovery.md). A displayed available balance may reflect holds or reservations even before the final posting.

## Essential — mobile banking, MFS and agents

Mobile banking can provide phone access to a commercial bank deposit account. In a mobile financial services (MFS) example a customer holds electronic value and uses a phone to instruct the provider. A bank agent or MFS agent serves customers on behalf of a principal under the applicable arrangement. To compare two products, identify the account or balance being accessed and which institution maintains it.

Bangladesh Bank's [MFS Regulations, 2022](https://www.bb.org.bd/aboutus/regulationguideline/psd/mfs_regulations_2022.pdf#page=9) describe cash-in and cash-out through agents. The example below illustrates the direction of value. It ignores fees and assumes a prefunded agent balance.

| Event | Customer cash | Customer wallet | Agent cash | Agent electronic float |
|---|---:|---:|---:|---:|
| Start | 1,000 | 200 | 2,000 | 3,000 |
| Cash-in of 600 | 400 | 800 | 2,600 | 2,400 |
| Cash-out of 250 | 650 | 550 | 2,350 | 2,650 |

Cash-in raises the customer's electronic balance and the agent's physical cash. Cash-out reverses those directions. The customer retains 1,200 units across the two forms. An agent with plenty of electronic float but little physical cash may still be unable to complete a large cash-out.

## Important — explain a fintech design

An application programming interface (API) lets software request a defined operation. In an illustrative consent-based account information service, a customer authorizes a third party to read a limited set of balances for a period. The provider checks the scope on each call. Viewing balances should not imply permission to initiate payments. Record when access expires and what happens after revocation.

Electronic know-your-customer (e-KYC) processes collect and verify identity information at enrolment. Authentication later checks the returning user's credentials. Transaction monitoring examines activity for review. Regulatory technology (RegTech) can help a regulated institution prepare reports. Supervisory technology (SupTech) can help a supervisor analyze reports from several institutions. The distinction is the user and purpose.

## Original written practice

**Question 1.** A bank introduces a mobile app but keeps the existing account and ledger. Has it created a new form of money?

**Model answer.** The app introduces another channel for accessing the same deposit. The account provider and liability remain unchanged. Determine the nature of the underlying claim separately from the technology used to display it.

**Question 2.** After the example's last row, which resource limits a 2,500-unit cash-out by another eligible customer?

**Model answer.** The agent holds only 2,350 in cash, leaving a shortfall of 150. Electronic float cannot physically pay the customer. The agent needs cash replenishment or another approved service arrangement.
