# Data security

[Core resources](../README.md)

Follow one record through collection, storage, processing, sharing and disposal. At each step ask who needs it, how much they need and what evidence would reveal a mistake.

## Study sequence

- [ ] [Classification and the data life cycle](life-cycle.md) — choose fields for a report and protect working copies.
- [ ] [Encryption, hashing and digital signatures](protection.md) — match a mechanism to the required assurance and explain what remains unprotected.

## Quick revision

| Aim | Useful starting point |
|---|---|
| Let reviewers see totals without seeing individual records | Aggregate and restrict the output |
| Hide a field in a display | Mask it and check what other interfaces still expose |
| Protect a message on the network | Use an authenticated protected channel |
| Verify an issuer after a document leaves the channel | Validate the document signature and the issuer's trusted key binding |
| Recover an encrypted backup | Test access to the backup and its authorized key recovery process |

Related lessons cover [access management](../cybersecurity/access.md), [application logging](../secure-programming/assurance.md) and [backup and recovery](../data-centres/recovery.md).
