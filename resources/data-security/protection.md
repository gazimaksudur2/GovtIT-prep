# Encryption, hashing and digital signatures

[Data security](README.md) · [Core resources](../README.md)

## Essential — pick the right property

A useful comparison identifies the input, the key material, who can verify the result and what it proves. These are conceptual distinctions for written answers. For implementation, use maintained libraries and approved protocols.

| Mechanism | Key arrangement | Main purpose | Limitation |
|---|---|---|---|
| Symmetric encryption | Communicating parties use a shared secret | Protect bulk data, for example with AES in an authenticated mode | The parties need controlled access to the correct key |
| Public-key encryption | A recipient's public key protects data for the matching private key holder | Confidential delivery, often of key material | Requires a trusted binding between the key and recipient |
| Cryptographic hash | No secret key | Compute a fixed-size digest, for example with SHA-256 | A digest alone provides no evidence of who supplied it |
| Message authentication code (MAC) | Authorized generators and verifiers share secret material | Check message integrity and origin within the sharing group | Any party able to generate the same tag could have produced it |
| Digital signature | The signer uses a private key and others use the corresponding public key | Verify signed content and its association with a signing key | Contents may remain readable to everyone |

Encoding such as Base64 changes representation. Anyone who knows the format can decode it. An error-detecting [CRC](../data-communication/error-control.md) helps detect accidental transmission errors. For evidence of message origin use an appropriate authentication mechanism. A MAC here means message authentication code. In [networking](../computer-networks/layers.md), a MAC address has a different meaning.

## Worked example — distribute a signed circular

Suppose a fictional issuer publishes a circular which any reader may download. Readers need to confirm who issued it and whether the signed document changed.

1. The issuer signs the agreed document using its controlled signing key.
2. A reader obtains the signed document and evidence linking the verification key to the issuer, such as a trusted certificate chain.
3. Verification software checks the relevant certificate policy, identity and validity, then checks the signature against the exact signed content.
4. If verification succeeds, the reader has evidence for origin and integrity under those trust assumptions. The document can remain public.

A signature cannot determine whether an authorized signer entered a correct amount or had the necessary business approval. Dispute resolution also depends on how keys were controlled and how approval evidence was preserved. See the [NIST Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final).

## Important — certificates, TLS and key management

A public key infrastructure (PKI) includes authorities, policies and processes for issuing, managing and validating certificates. A certificate binds a public key to identifiers under an issuer's policy. A certificate authority signs that binding. Trust depends on validation to a trusted authority and on matching the expected identity.

In a typical certificate-based HTTPS connection, the browser checks the server identity and the handshake establishes traffic keys. Symmetric authenticated encryption protects subsequent records for confidentiality and integrity. The [TLS 1.3 specification](https://www.rfc-editor.org/rfc/rfc8446.html) defines the channel protections. After TLS terminates, the receiving application can read the message. A separate connection from a proxy to an application needs its own protection as appropriate.

**Key life cycle.** Generate keys through approved facilities, restrict access by purpose, protect stored copies, manage version changes and plan retirement. A key management service (KMS) can manage access policy and key operations. A hardware security module (HSM) provides a protected hardware environment for selected key operations. A KMS can use an HSM. Both still depend on which callers are permitted to request an operation. See [NIST SP 800-57 Part 1 Rev. 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final).

**Recovery trap.** A backup may depend on an older encryption key version. Rotating to a new version does not automatically update old copies. Check recovery of retained backups before retiring their required decryption material.

## Original written practice

**Question 1.** A sender transmits a file and its digest together through an untrusted channel. The recipient computes the same digest. What assurance is missing?

**Model answer.** The file agrees with the supplied reference, but the source of that reference has not been established. Authenticate the reference through a trusted channel or verify a signature using an independently trusted issuer key.

**Question 2.** Why might a public notice use a signature while an internal report also needs encryption?

**Model answer.** Readers of the notice need origin and integrity evidence while public reading is intentional. The internal report has a restricted audience, so its confidentiality also requires protected delivery, controlled storage and permissions. Signing alone leaves the report readable.
