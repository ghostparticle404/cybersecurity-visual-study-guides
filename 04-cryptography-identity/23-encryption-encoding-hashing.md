![Comparison of encryption, encoding and hashing, including reversibility, keys and practical uses](../00-visual-guides/04.23.encryption-encoding-hashing.png)

# 23 — Encryption vs. Encoding vs. Hashing

**Cybersecurity Visual Study Guides | 04 — Cryptography & Identity**  
**Estimated learning time:** 25–30 minutes

Three transformations can make familiar text look completely unfamiliar. Only one of them is designed to keep that text confidential. This lesson will help you choose the right transformation for the job.

## 1. Why this matters

A developer stores customer information in Base64 and calls it encrypted. A colleague downloads an installer and calculates its hash without checking it against a trusted reference. Another developer stores passwords using a fast, general-purpose hash. All three have transformed data, but none has necessarily achieved the intended security objective.

Recognizing these differences helps security practitioners evaluate applications, investigate incidents and recommend appropriate controls.

## 2. Learning objectives

By the end of this lesson, you can:

- Compare encryption, encoding and cryptographic hashing by purpose, reversibility and key requirements.
- Explain plaintext, ciphertext, representation and digest.
- Select an appropriate transformation for confidentiality, compatibility, integrity checking or password verification.
- Interpret sample operations and identify misleading security claims.

## 3. The big picture

Encryption protects confidentiality by transforming plaintext into ciphertext using a cryptographic algorithm and key. Authorized parties can recover the plaintext using the appropriate decryption key.

Encoding changes how information is represented so another system can store, transmit or interpret it. It is not designed to keep information secret.

Cryptographic hashing maps input data to a digest. A conventional cryptographic hash such as SHA-256 produces a fixed-length result and is designed to make recovering an input from its digest computationally infeasible.

## 4. A locked box, a translation and a fingerprint

Imagine a museum conservator preparing a valuable manuscript for transport. She has three problems: the manuscript must remain private, the receiving museum needs a compatible digital copy, and she wants to check whether that copy changes during transit.

First, she puts the manuscript in a locked box. Only someone with the appropriate key can open it. That is encryption.

Next, she converts a digital copy into a representation the receiving system understands. Think of this as translating a message into a shared language. That is encoding. Anyone who understands the representation can decode it.

Finally, she records a fingerprint of the digital copy. If the received copy has a different fingerprint, something has changed. That is hashing.

The locked box, translation and fingerprint solve three different problems. Giving the manuscript a fingerprint does not hide its contents, and translating it does not lock it away.

### Where the analogy stops working

Digital encoding is generally an exact, reversible representation of bytes, unlike natural-language translation. Cryptographic keys are mathematical values, not physical keys. Hash digests are not guaranteed unique: distinct inputs can produce the same digest. A matching digest provides strong evidence of matching data only when the reference is trustworthy and the algorithm is suitable.

## 5. Translate the story into technical reality

| Story element | Technical concept | Why it matters |
|---|---|---|
| Locked box | Encryption | Protects confidentiality |
| Appropriate key | Decryption key | Enables authorized recovery |
| Shared language | Encoding scheme | Enables compatible representation |
| Fingerprint | Cryptographic digest | Supports integrity checking |
| Trusted fingerprint record | Trusted reference digest | Gives a meaningful comparison |

## 6. How it actually works

### Encryption: protect confidentiality

```text
Plaintext + encryption key → encryption → ciphertext
Ciphertext + appropriate decryption key → decryption → plaintext
```

Symmetric encryption uses a shared secret key, as with AES. Asymmetric encryption uses a public/private key pair; for confidentiality, a sender can encrypt using the recipient's public key and the recipient decrypts with the corresponding private key, using an appropriate scheme. In practice, hybrid systems commonly use asymmetric mechanisms to establish or protect symmetric keys.

Encryption alone does not necessarily detect tampering. Authenticated encryption, such as AES-GCM when correctly implemented, provides confidentiality and integrity/authenticity of protected data under the key. Secure key management and correct nonce handling matter.

### Encoding: change representation

```text
Original bytes → Base64 encoder → Base64 text
Base64 text → Base64 decoder → original bytes
```

Base64 represents binary data using printable characters. It is useful in text-oriented protocols and formats. No secret key is required. For example, the UTF-8 bytes of `Hello` encode to `SGVsbG8=`.

### Hashing: create a digest

```text
Original bytes → SHA-256 → 256-bit digest
Received bytes → SHA-256 → second digest
Compare second digest with trusted original digest
```

The same input bytes produce the same digest with the same algorithm. Even a small input change typically produces a substantially different digest. SHA-256 outputs 256 bits, commonly displayed as 64 hexadecimal characters. The digest is not encrypted data and there is no decryption key.

Because the output space is finite, collisions are possible. A secure cryptographic hash is designed to make finding collisions and preimages computationally difficult. Guessable inputs can still be recovered by testing guesses.

### Side-by-side comparison

| Property | Encryption | Encoding (e.g., Base64) | Cryptographic hashing (e.g., SHA-256) |
|---|---|---|---|
| Main purpose | Confidentiality | Representation | Digest for integrity-related uses |
| Reversible? | With appropriate key | With decoding rules | No practical general inverse |
| Key required? | Yes | No | No for ordinary unkeyed hashes |
| Example | AES-GCM | Base64 | SHA-256 |
| Protects secrecy by itself? | When securely implemented | No | No |

### Passwords are a special case

Password verification generally uses a dedicated password-hashing function such as Argon2id, with a unique random salt and appropriately configured resource costs. The salt need not be secret. It prevents identical passwords from automatically producing identical stored values and frustrates precomputed attacks. A slow, resource-intensive password-hashing function makes guessing more expensive. Ordinary SHA-256 with a salt is not an adequate substitute for a dedicated password-hashing scheme.

## 7. Essential terminology

| Term | Plain-English meaning | Example or implication |
|---|---|---|
| Reversibility | Whether original data can be recovered through an inverse operation | Base64 decoding |
| Plaintext | Original unencrypted data | A readable message |
| Ciphertext | Output of encryption | Encrypted file contents |
| Key | Cryptographic value used by an algorithm | AES secret key or RSA public key |
| Representation | Format used to express data | Base64 text |
| Digest | Output of a hash function | SHA-256 digest |
| Collision | Different inputs producing the same digest | A possibility even with strong hashes |
| Salt | Random value used alongside a password | Stored with a password verifier |
| HMAC | Keyed message authentication code constructed using a hash | Checks message integrity and authenticity under a shared secret |

## 8. A realistic cybersecurity application

A small business receives a software installer. Its vendor publishes a SHA-256 digest through an authenticated official channel. The security analyst computes the digest of the downloaded file and compares it with that reference.

- A mismatch means the bytes do not match the reference (assuming the correct algorithm and reference were used). Investigate before installation.
- A match provides strong evidence that the file matches the referenced bytes, but does not prove the software is safe or that the vendor itself is trustworthy.
- If an attacker can replace both the file and the reference digest, an unkeyed hash alone cannot establish authenticity. A properly verified digital signature can provide additional assurance of origin and integrity.

### Safe hands-on practice

On macOS or a Linux system with Python 3, run the following with harmless sample data:

```bash
python3 - <<'PY'
import base64, hashlib
message = b'Hello'
encoded = base64.b64encode(message)
print('Encoded:', encoded.decode())
print('Decoded:', base64.b64decode(encoded))
print('Digest:', hashlib.sha256(message).hexdigest())
print('Changed digest:', hashlib.sha256(b'hello').hexdigest())
PY
```

Observe that decoding recovers the original bytes, while the two hashes differ. This exercise demonstrates encoding and hashing, not encryption. Do not paste confidential information into online transformation tools.

### Application: classify sample operations

| Operation | Intended purpose | Your classification |
|---|---|---|
| Convert an attachment to Base64 | Transport through a text-oriented system | ? |
| Protect a laptop's stored files with FileVault | Confidentiality at rest | ? |
| Compare an installer with a trusted SHA-256 digest | Detect changes | ? |
| Store an Argon2id password verifier with a salt | Password verification | ? |

Answers: encoding; encryption; cryptographic hashing; dedicated password hashing.

## 9. Common misconceptions and pitfalls

| Myth | More accurate explanation |
|---|---|
| Base64 is encryption. | Anyone can decode Base64 without a secret key. |
| Hashes are always unique. | Collisions are possible; secure algorithms make finding them difficult. |
| A hash proves a file is safe. | A trusted reference can support integrity checking, not a malware-free guarantee. |
| All cryptographic keys are secret. | Asymmetric public keys are intended to be shared. |
| Any salted hash is suitable for passwords. | Use a dedicated password-hashing function with appropriate costs and salts. |

## 10. Check your understanding

1. What is the primary purpose of each of the three transformations?
2. Which transformation can be reversed without a secret key when its representation rules are known?
3. What is a digest, and why is it not guaranteed unique?
4. A developer sends confidential customer records as Base64. Explain the problem and recommend a suitable control.
5. An installer and its reference digest are both downloaded from a compromised server. Why might matching hashes be insufficient?
6. A developer proposes storing passwords as salted SHA-256 digests. What would you recommend instead, and why?
7. A system encrypts records but needs to detect unauthorized modifications. What additional property should its encryption scheme provide?

## 11. Answer key with explanations

<details>
<summary>Show answers and explanations</summary>

1. Encryption protects confidentiality; encoding changes representation; hashing produces a digest useful for integrity-related applications.
2. Encoding, such as Base64, is reversible using its public decoding rules.
3. A digest is the output of a hash function. A finite output space cannot uniquely represent every possible input, so collisions exist.
4. Base64 provides no confidentiality. Use appropriate authenticated encryption for stored data or a secure transport protocol such as TLS for transmission, with proper key and access management.
5. The attacker may have replaced both values. Compare against an independently trustworthy reference or verify a trusted digital signature.
6. Use a dedicated password-hashing function such as Argon2id with unique salts and appropriate cost settings. Fast hashes allow attackers to test guesses cheaply.
7. Authenticated encryption provides integrity and authenticity under the key in addition to confidentiality, when implemented correctly.

</details>

## 12. Teach it back in 60 seconds

Without looking at the guide, explain:

- Why a locked box, a translation and a fingerprint represent different transformations.
- Which transformations are reversible and under what conditions.
- Why a trusted digest matters and why password hashing needs a specialized algorithm.

## 13. Key takeaways

- Encryption protects confidentiality using cryptographic keys.
- Encoding changes representation, not secrecy.
- Cryptographic hashing creates a digest, not a recoverable copy of the input.
- Integrity verification requires a trustworthy comparison or authentication mechanism.
- Choose the transformation based on the security or interoperability objective, not on how scrambled its output looks.

## 14. Further learning and references

- [RFC 4648 — Base-N Encodings](https://www.rfc-editor.org/rfc/rfc4648)
- [NIST FIPS 197 — Advanced Encryption Standard](https://csrc.nist.gov/pubs/fips/197/final)
- [NIST FIPS 180-4 — Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)
- [RFC 9106 — Argon2 Memory-Hard Function for Password Hashing](https://www.rfc-editor.org/rfc/rfc9106)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

Optional practice: repeat the local Python exercise with different harmless inputs and compare the encoded lengths and digest lengths.

---

© 2026 GhostParticle404.
