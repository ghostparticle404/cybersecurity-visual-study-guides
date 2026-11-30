![Password storage comparison and Argon2id workflow, illustrating unique salts and resistance to offline guessing](../00-visual-guides/04.27.password-hashing-salting-key-derivation.png)

# 27 — Password Hashing, Salting & Key Derivation

**Cybersecurity Visual Study Guides | 04 — Cryptography & Identity**  
**Estimated learning time:** 25–30 minutes  
**Prerequisite:** [Guide 23 — Encryption vs. Encoding vs. Hashing](23-encryption-encoding-hashing.md)

A website needs to check your password without keeping a readable copy of it. This lesson explains how modern password storage makes that possible and why ordinary hashing is not enough.

## Why this matters

Imagine a small business discovers that its customer database has been copied. Whether the stolen records contain plaintext passwords or carefully derived password verifiers can dramatically change the consequences. Secure storage cannot prevent every account compromise, but it can make recovering passwords from stolen records substantially more expensive.

## Learning objectives

By the end of this lesson, you can:

- Explain how password verification works without storing plaintext passwords.
- Distinguish the roles of salts and computationally expensive password derivation functions.
- Compare plaintext, fast hashing and modern password storage patterns.
- Recommend an appropriate storage design and explain its limitations against offline guessing.

## The big picture, in plain English

Instead of retaining the original password, a system stores a verifier derived from the password using a dedicated password-hashing function. At login, it processes the submitted password using the same salt and settings and checks whether the result matches.

A salt makes otherwise identical passwords produce different verifiers in practice. A deliberately expensive function makes each guess costly. These are complementary protections, not interchangeable ones.

## A memorable story: Different recipes for identical ingredients

Lucía and her colleague are testing recipes in a kitchen. Both start with the same flour. Each receives a different randomly selected seasoning mixture and follows a recipe that requires considerable time and workspace. Their finished products differ, even though the starting ingredient was identical.

Now imagine someone steals the finished products and the recipe cards. The cards reveal the seasonings and instructions, but not the original ingredient. The thief can try candidate ingredients, follow each recipe and compare the results. Unfortunately for the thief, each attempt requires work, and the different seasonings prevent one finished sample from being reused to check every recipe at once.

### Where the analogy stops working

Real cooking is not deterministic at the byte level; password derivation is. The same password, salt, algorithm and parameters produce the same verifier. A salt is not a secret spice, and it does not make a weak password strong. Unlike a cookie, a verifier is a sequence of bytes. Different inputs can theoretically produce the same output, although suitable cryptographic functions make accidental matches extremely unlikely.

## Translate the story into technical reality

| Story element | Real technical concept | Why it matters |
|---|---|---|
| Starting ingredient | Password | The secret the user supplies |
| Random seasoning | Salt | Makes precomputation and cross-account reuse less effective |
| Recipe | Password-hashing function | Defines how the verifier is derived |
| Time and workspace | Time and memory cost | Raises the cost of each guess |
| Recipe card and finished product | Stored parameters, salt and verifier | Allows later verification without storing the password |

## How it actually works — step by step

### 1. Choose a dedicated password-hashing function

Argon2id is a modern memory-hard password-hashing function. It requires configurable computation and memory, making large-scale guessing more expensive. Alternatives include scrypt and, where appropriate, PBKDF2 or bcrypt. A fast general-purpose hash such as SHA-256 alone is not an appropriate modern password-storage design.

### 2. Generate a salt

Use a cryptographically secure random generator to create a fresh salt for each newly stored password. A 16-byte random salt is a common choice. Salts need not be secret and should be retained with the verifier. Do not use a shared constant salt for every account.

### 3. Configure the cost

Argon2id exposes memory cost, time cost and parallelism settings. Select parameters using current security guidance and benchmarks on the actual authentication infrastructure. Higher costs can improve resistance to guessing but also consume server resources during legitimate logins. Rate limiting and capacity planning remain important.

### 4. Derive and store the verifier

Conceptually:

```text
password + random salt + cost parameters
                  |
                  v
               Argon2id
                  |
                  v
            derived verifier
```

Store the algorithm identifier, version, cost parameters, salt and derived verifier. Libraries commonly serialize these into one encoded string. Do not store the original password or log it. The infographic's instruction to store the result should be understood to include this verification metadata.

### 5. Verify a login

```text
Submitted password ----> Argon2id ----> candidate verifier
                             ^                    |
                     stored salt and              v
                     cost parameters       library verification
                                                  ^
                                           stored verifier
```

Use a maintained library's verification API rather than implementing comparisons or cryptographic primitives yourself. A match supports authentication; a mismatch rejects the password. Other checks, including multifactor authentication (MFA), may still be required. Do not generate a new salt for each login attempt: reuse the stored salt for verification.

### 6. Maintain and upgrade the design

When cost settings or algorithms become outdated, a system can rehash a password after successful authentication using the new settings and a fresh salt. Protect the database, restrict access, monitor suspicious activity and plan password resets if a breach occurs. Password hashing does not replace these controls.

### Compare storage patterns

| Storage pattern | What a stolen database reveals | Assessment |
|---|---|---|
| Plaintext | Immediately readable passwords | Unacceptable |
| Reversible encryption | Ciphertext that becomes readable if the decryption key is obtained | Generally inappropriate for login password storage |
| Unsalted SHA-256 | Fast verifiers; identical passwords produce identical hashes | Poor resistance to offline guessing and precomputation |
| Salted SHA-256 | Separate verifiers for different salts, but guesses remain fast | Better than unsalted hashing, still inadequate |
| Argon2id with fresh random salts and suitable costs | Verifiers and metadata; guesses require per-record computational work | Recommended modern pattern |

### Online versus offline guessing

Online guessing sends login requests to the application, where throttling, monitoring and MFA can help. Offline guessing occurs against copied password verifiers without contacting the application. Login rate limits cannot directly constrain offline attempts. A strong password and an expensive derivation function are especially important in that situation.

## Essential terminology

| Term | Plain-English meaning | Example or implication |
|---|---|---|
| Password verifier | Derived value used to check a submitted password | Stored instead of plaintext |
| Salt | Random per-password value | Stored openly alongside the verifier |
| KDF | Key derivation function; derives key material from input | Password-based KDFs deliberately raise guessing cost |
| Argon2id | Memory-hard password-hashing function | Configurable memory, time and parallelism |
| Memory-hard | Designed to require substantial memory during computation | Raises resource costs for parallel guessing |
| Offline guessing | Testing candidates against copied verifiers | Does not require access to the login endpoint |
| Pepper | Optional additional secret used in a password-storage design | Kept separately from the password database |
| Work factor | Configurable computational cost | Can be increased as hardware and requirements change |

## A realistic cybersecurity application: Audit a small business

A security analyst reviews four fictional applications. No real credentials are involved.

| Application | Evidence | Recommended action |
|---|---|---|
| Customer portal | Plaintext password column | Eliminate plaintext storage; assess exposure and reset affected passwords as appropriate |
| Staff directory | Unsalted SHA-256 verifiers | Migrate to a dedicated password-hashing function; evaluate reset requirements |
| Inventory app | Unique salts with SHA-256 | Retain the per-password salt concept but migrate to an expensive password-hashing function |
| Billing portal | Argon2id records with random salts and documented costs | Validate settings, library use and operational controls; periodically review costs |

**Your task:** Rank the four designs by resistance to offline guessing, explain why salting alone is insufficient, and recommend two additional safeguards for the billing portal.

**Reasoning:** Plaintext requires no guessing. Unsalted fast hashes allow efficient reuse of candidate computations. Salted fast hashes reduce that reuse but remain cheap to compute. Properly configured Argon2id increases the cost per guess. Actual exposure and business impact still depend on the circumstances, password strength and other controls. MFA and database access restrictions are useful additional safeguards.

### Optional conceptual practice

Imagine two users choose the same password. Draw two records with different salts and the same Argon2id settings. Explain why their verifiers are expected to differ, and identify which fields must be retained to verify either user's next login. Use fictional labels rather than real passwords or fabricated digest values.

## Common misconceptions and pitfalls

| Myth | More accurate explanation |
|---|---|
| Hashing encrypts passwords. | Hashing is not reversible encryption; verification uses recomputation. |
| Salts must be secret. | Salts are normally stored with verifiers; a pepper is a separate optional secret. |
| Salted SHA-256 is sufficient. | Salting does not make a fast hash expensive to guess. |
| Argon2id makes passwords impossible to recover. | Weak passwords can still be guessed; cost settings and password strength matter. |
| Login rate limits stop all password guessing. | They help against online attempts, not direct offline testing of stolen verifiers. |

## Check your understanding

1. Why does a login system need to store a verifier rather than the original password?
2. What is the purpose of a unique random salt?
3. Which information must be retained alongside a derived verifier?
4. Two accounts have the same password but different random salts. Should their verifiers normally match? Explain.
5. A stolen database contains salted SHA-256 hashes. Why is this still a concern?
6. A company increases its Argon2id memory cost substantially. What security benefit and operational trade-off should it evaluate?
7. A manager argues that MFA and login throttling make password hashing unnecessary. Explain why this reasoning is incomplete.

## Answer key with explanations

<details>
<summary>Show answers and explanations</summary>

1. A verifier allows the system to check a submitted password without retaining a directly readable secret. This reduces the consequences of database disclosure.
2. A unique random salt makes candidate computations specific to a record and prevents efficient reuse of precomputed hash tables across different salts.
3. The algorithm, version where applicable, salt, cost parameters and derived verifier. These are needed to reproduce and check the derivation correctly.
4. No, normally they differ because the salt changes the input to the derivation. A theoretical collision remains possible, so uniqueness is not an absolute guarantee.
5. The salt reduces precomputation and cross-account reuse, but SHA-256 is designed to be fast. Offline candidate testing remains comparatively inexpensive.
6. More memory can increase the resources needed for each guess and reduce efficient parallel guessing. Legitimate logins also consume more memory, so benchmark latency, concurrency and service availability.
7. MFA and throttling help protect the online authentication process. A copied database can be tested offline without those controls, and recovered passwords may be reused elsewhere. Secure password storage remains necessary.

</details>

## Teach it back in 60 seconds

Without looking at the lesson, explain:

- How a website checks a password without storing the original.
- Why two identical passwords should normally have different stored verifiers.
- Why Argon2id is preferable to fast hashing for password storage.
- Why a database breach still matters even with good password hashing.

## Key takeaways

- Store password verifiers, never plaintext login passwords.
- Generate fresh random salts and retain them with the verifier and parameters.
- Use a dedicated, appropriately configured password-hashing function such as Argon2id.
- Salts reduce reusable guessing work; expensive derivation raises the cost of each guess.
- Secure storage is one layer of authentication security, not a guarantee against compromise.

## Further learning and references

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — implementation guidance and algorithm selection.
- [RFC 9106 — Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106.html) — algorithm and parameter guidance.
- [Guide 23 — Encryption vs. Encoding vs. Hashing](23-encryption-encoding-hashing.md) — review the distinctions between transformations.

---

© 2026 GhostParticle404.
