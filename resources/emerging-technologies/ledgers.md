# Blockchain and distributed ledgers

[Emerging technologies](README.md) · [Core resources](../README.md)

## Essential — separate the design choices

A distributed ledger maintains records across participating nodes under agreed update rules. A blockchain groups records into ordered blocks linked to preceding blocks through cryptographic references. Other distributed ledgers can use different structures. A replicated database can also have many copies while remaining under one administrative authority.

| Concept | Function | Limitation |
|---|---|---|
| Digital signature | Provides evidence that a key holder authorized specified data | Cannot establish that a physical event happened |
| Validation | Checks whether a proposed update satisfies the rules | The rules can omit a business condition |
| Consensus | Lets nodes agree on accepted history under the protocol assumptions | Has communication, governance and failure assumptions |
| Finality | Identifies when an accepted result can be treated as settled under the relevant rules | Technical acceptance and legal settlement can involve different criteria |
| Smart contract | Runs programmed rules when invoked under defined conditions | Depends on correct code and trustworthy external inputs |

A permissioned network restricts designated roles to approved participants. In a permissionless model participation follows open protocol rules. Proof of work uses computational effort in deciding which history to follow. Proof of stake uses economic stake in validator selection and incentives. Some permissioned designs use agreement among identified validators. Access policy and the choice of consensus are separate decisions. See [NISTIR 8202, Blockchain Technology Overview](https://csrc.nist.gov/pubs/ir/8202/final).

## Worked choice — shared document status

Three institutions exchange status updates about a trade document. They want a consistent record of submission, review and correction. The document itself contains restricted information.

1. Establish who may submit or approve an update, who must see each record and who resolves disputes.
2. If all accept one operator, a transactional database with controlled access, an audit history and replicas may meet the need at lower complexity.
3. If they require independent validation under shared governance, evaluate a permissioned ledger. Define membership, decision rules and handling of outages before selecting a platform.
4. Keep unnecessary sensitive content out of replicated records. A correction can reference the original event, preserving the reason and approval history.

An **oracle** supplies external information to a smart contract. Suppose a carrier reports delivery. Even unanimous agreement that the message was recorded cannot verify the physical delivery. Require a trusted evidence process and a route for dispute resolution.

## Important — distinguish tokenization and currency

An asset token can represent a claim under an arrangement. Its economic meaning depends on the issuer, underlying rights and redemption conditions. A transferable digital record does not automatically confer legal ownership of an external asset. Similarly, [CBDC](../fintech-and-banking/cbdc.md) is distinguished by the central bank liability. A blockchain is one possible technology choice.

## Original written practice

**Question 1.** A bank controls every branch and wants consistent internal records during hardware failures. Is blockchain necessary?

**Model answer.** A single trusted operator can use database transactions, replication, backups and audit records. Hardware resilience alone does not require independent parties to agree on each update. Establish the governance need before adding a distributed consensus layer.

**Question 2.** A ledger permanently records an incorrect shipping date. Explain the difference between record integrity and input accuracy.

**Model answer.** The history can faithfully preserve the incorrect entry. Verify the original evidence and add a linked correction under the approved procedure. The original date's persistence provides no proof of its accuracy.
