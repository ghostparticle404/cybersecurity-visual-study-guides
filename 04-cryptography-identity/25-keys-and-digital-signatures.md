![Public and private keys and the digital signature signing and verification workflow](../00-visual-guides/04.25.keys-and-digital-signatures.png)

# 25 — Public Keys, Private Keys & Digital Signatures

**Cybersecurity Visual Study Guides | 04 — Cryptography & Identity**  
**Estimated learning time:** 25–30 minutes  
**Prerequisite:** [Guide 24 — Symmetric vs. Asymmetric Encryption](24-symmetric-vs-asymmetric-encryption.md)

A digital signature helps you establish whether data was signed using a particular private key and whether the signed content has changed. In this lesson, you will learn how signing and verification work and what a successful verification actually establishes.

## Why this matters

Imagine downloading a software update that looks perfectly legitimate. The filename, logo and installation screen are all familiar. But appearances are easy to copy. How can your computer distinguish an authentic update from a modified one?

Digital signatures provide a cryptographic way to check the integrity and origin of signed data. They are used in software distribution, signed documents, email and certificate-based authentication. Understanding their limitations is just as important as understanding their strengths.

## Learning objectives

By the end of this lesson, you will be able to:

- Distinguish the roles of public and private signing keys.
- Trace signature generation and verification from sender to recipient.
- Explain how signatures support authenticity and integrity without providing confidentiality.
- Interpret verification results and identify the additional evidence needed to trust a signer.

## The big picture, in plain English

A digital signature is a cryptographic value generated from data and a private signing key. A verifier uses the corresponding public key, the data and the signature to determine whether the signature is valid.

The private key must remain protected. The public key can be distributed openly, but its association with the claimed signer must be established independently. A valid signature under an attacker's key is not evidence that a trusted publisher signed the data.

## A memorable story: A wax seal anyone can inspect

Nok manages correspondence for a busy office in Bangkok. She has a distinctive seal that she keeps locked in her desk. When she sends an important letter, she applies her seal. Recipients know what her seal should look like and inspect it before accepting the letter.

One morning, a colleague receives a letter with a broken seal. Another receives a beautifully sealed letter bearing an unfamiliar emblem. Neither should be accepted merely because it arrived in an impressive envelope.

The first raises concerns about tampering; the second raises concerns about identity. Nok's system works only if recipients know which seal to trust.

### Where the analogy stops working

A physical seal can be copied or transferred, and it does not mathematically bind every word of a letter. A digital signature binds the signed bytes to a cryptographic key through a verification algorithm. Unlike a sealed envelope, a signature does not conceal the contents. Nor does it establish who physically operated the signing device.

## Translate the story into technical reality

| Story element | Real technical concept | Why it matters |
|---|---|---|
| Nok's protected seal | Private signing key | Unauthorized possession can enable forged signatures |
| Trusted reference for the emblem | Authenticated public key | Connects verification to the expected signer |
| Letter | Signed message or file | The exact signed data matters |
| Applied wax seal | Digital signature | Cryptographically binds data to the signing key |
| Inspection | Signature verification | Determines whether the signature is valid for the data and key |

Now replace the physical seal with a mathematical signing algorithm.

## How it actually works — step by step

### 1. Generate a key pair

A signing algorithm generates mathematically related private and public keys. Examples of signature schemes include RSA-PSS, ECDSA (Elliptic Curve Digital Signature Algorithm) and Ed25519. Keys must be generated using appropriate cryptographic libraries and secure randomness where required.

### 2. Establish trust in the public key

The signer distributes the public key. A verifier may obtain it through a validated certificate chain, a trusted software distribution channel or an independently confirmed key fingerprint. Simply downloading a key alongside an untrusted file is not sufficient.

### 3. Prepare and sign the message

The signing operation takes the private key and message as inputs. Many signature schemes incorporate a cryptographic hash internally or operate on a digest according to the scheme's specification. A digest is a compact representation of data; a secure hash makes finding useful collisions computationally difficult.

Use the signing API as specified. Do not manually hash data unless the chosen API and scheme require it: some APIs hash internally, and accidental double hashing can produce incompatible results.

### 4. Distribute the message and signature

The signer sends the message and its signature. The signature may be detached (a separate file) or embedded in a signed container. Neither approach inherently encrypts the message.

### 5. Verify the signature

The recipient supplies the message, signature and authenticated public key to the verification algorithm. The algorithm returns a valid or invalid result (or an error).

```text
SIGNER                                VERIFIER
Message + private key                 Received message
         |                            + signature
         v                            + trusted public key
   Signing algorithm                           |
         |                                     v
         v                              Verification algorithm
      Signature                                |
         |                                     v
         +---- Message + signature ----> Valid / Invalid
```

The infographic depicts hashing and comparing hashes as a conceptual explanation. Actual verification is scheme-specific: ECDSA and Ed25519, for example, verify mathematical relationships rather than simply recovering a digest from a signature and comparing it.

### 6. Interpret the result in context

A valid result provides evidence that the signed data corresponds to the signature and public key, assuming the scheme and implementation are secure. It does not establish that the content is safe, that the key was never stolen, or that the signer intended a particular legal consequence.

An invalid result means the verifier could not validate that combination of message, signature and key. Possible causes include tampering, corruption, an incorrect key or incompatible algorithm settings.

### Signing versus encryption

| Question | Digital signature | Public-key encryption |
|---|---|---|
| Primary objective | Authenticity and integrity | Confidentiality |
| Private key role | Sign | Decrypt (in applicable schemes) |
| Public key role | Verify | Encrypt (in applicable schemes) |
| Is the message hidden? | No, not by signing alone | Yes, when properly encrypted |

Not every asymmetric key supports both operations. Ed25519 is a signature scheme, not an encryption scheme. Signing is not simply encryption with a private key.

## Essential terminology

| Term | Plain-English meaning | Example or implication |
|---|---|---|
| Key pair | Related public and private cryptographic keys | One key signs; the other verifies in a signature scheme |
| Signing | Generating a signature using a private key | A publisher signs a release |
| Verification | Checking a signature against data and a public key | An updater validates a release |
| Authenticity | Confidence in the claimed origin | Requires a trustworthy association between key and signer |
| Integrity | Protection against improper alteration | Modified signed bytes should fail verification |
| Digest | Output of a hash function | SHA-256 produces a 256-bit digest |
| Certificate | Signed structure binding a public key to a subject under a trust model | A TLS certificate binds a key to an identity such as a domain |
| Non-repudiation | Evidence supporting accountability for an action | Depends on key custody, identity assurance and other evidence |
| Detached signature | Signature stored separately from signed data | A release archive accompanied by a signature file |

## A realistic cybersecurity application

### Scenario: Verify a software release

A security analyst receives three hypothetical release packages. The organization has independently authenticated the publisher's signing key. Its policy requires valid signatures under that key before deployment.

| Package | Verification evidence | Decision |
|---|---|---|
| A | Valid signature under the trusted publisher key | Passes the signature check; continue other security checks |
| B | Invalid signature under the trusted publisher key | Do not deploy; investigate corruption, tampering or configuration errors |
| C | Valid signature under an unfamiliar key supplied with the package | Do not deploy until the key's identity and authorization are established |

Package C is the important trap: mathematical validity is not the same as trusted origin. Even Package A could contain vulnerable or malicious software if the publisher or build process was compromised.

### Optional conceptual practice

For each of these changes, predict whether the original signature should verify under the original public key:

1. Change one character in the signed message.
2. Keep the message unchanged but substitute an unrelated public key.
3. Keep the original message, signature and public key unchanged.

Expected results: invalid, invalid, valid, assuming a correctly implemented secure scheme and the same verification parameters. These are conceptual examples, not observed tool output.

## Common misconceptions and pitfalls

| Myth | More accurate explanation |
|---|---|
| Signing encrypts a message. | A signature does not provide confidentiality. |
| A valid signature proves a named person sent the message. | It establishes a cryptographic relationship to a key; identity and key custody require additional evidence. |
| Verification always decrypts a hash with the public key. | Verification depends on the signature scheme and is not generally decryption. |
| A valid signature means a file is safe. | Signed malware and vulnerable signed software are possible. |
| A signature guarantees non-repudiation. | It supports non-repudiation, but compromised keys and other circumstances can undermine the evidence. |

## Check your understanding

1. Which key creates a digital signature, and which key verifies it?
2. What two security properties does a digital signature primarily support?
3. Why does signing not provide confidentiality?
4. A colleague edits a signed contract after it is signed. What should happen when the original signature is checked against the edited signed content?
5. A download verifies successfully using a public key included by an unknown sender. Explain why this is not enough to establish trusted origin.
6. A publisher reports that its private signing key has been stolen. Why might signatures that verify successfully still require investigation?
7. Your team needs to send a confidential document and allow its recipient to verify its origin. Which cryptographic capabilities are required, and why?

## Answer key with explanations

<details>
<summary>Show answers and explanations</summary>

1. The private signing key creates the signature; the corresponding public key verifies it. The verifier does not need the private key.
2. Integrity and authenticity relative to the signing key. Connecting that key to a claimed identity requires a trust mechanism.
3. The signature is an additional cryptographic value, not a transformation that hides the message. Encryption is needed for confidentiality.
4. Verification should fail because the signature binds the original signed content. This assumes the edited portion is within the signature's coverage.
5. Anyone can generate their own key pair and sign a file. The successful check does not establish that the unfamiliar key belongs to an authorized publisher.
6. An attacker possessing the private key may generate valid signatures. Investigators need to consider the compromise timeline, trusted timestamps where available, revocation information and applicable policy.
7. Use encryption for confidentiality and a digital signature for authenticity and integrity, with appropriate key authentication and a well-designed protocol or signed-and-encrypted format. Do not invent a custom cryptographic construction.

</details>

## Teach it back in 60 seconds

Without looking at the lesson, explain:

- Why the signer protects the private key but shares the public key.
- What happens to verification when signed data changes.
- Why a valid signature under an unknown key is not sufficient evidence of identity.
- Why signing and encryption solve different problems.

## Key takeaways

- Private keys sign; corresponding public keys verify.
- Signatures bind signed data to a cryptographic key, supporting integrity and authenticity.
- Trust in the public key is essential to trust in the claimed signer.
- Signatures do not provide confidentiality or guarantee that signed content is safe.
- Non-repudiation depends on cryptography and the surrounding evidence and key-management practices.

## Further learning and references

Primary references for further study (confirm current links before publication):

- NIST FIPS 186-5, *Digital Signature Standard (DSS)* — https://doi.org/10.6028/NIST.FIPS.186-5
- RFC 8032, *Edwards-Curve Digital Signature Algorithm (EdDSA)* — https://www.rfc-editor.org/rfc/rfc8032
- RFC 8017, *PKCS #1: RSA Cryptography Specifications Version 2.2* — https://www.rfc-editor.org/rfc/rfc8017
- RFC 5280, *Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile* — https://www.rfc-editor.org/rfc/rfc5280

Related lesson: [Guide 24 — Symmetric vs. Asymmetric Encryption](24-symmetric-vs-asymmetric-encryption.md).

---

© 2026 GhostParticle404.
