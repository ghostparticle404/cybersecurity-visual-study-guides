![Certificate trust chain from root CA through intermediate CA to website certificate, with browser validation checks](../00-visual-guides/04.26.certificates-and-pki.png)

# 26 — Certificates & Public Key Infrastructure (PKI)

**Cybersecurity Visual Study Guides | 04 — Cryptography & Identity**  
**Estimated learning time:** 25–30 minutes  
**Prerequisites:** [Public Keys, Private Keys & Digital Signatures](25-keys-and-digital-signatures.md)

A public key can help you verify a signature, but how do you know whose key it is? This lesson explores how certificates and Public Key Infrastructure (PKI) answer that question at scale, and how to inspect the evidence yourself.

## 1. Why this matters

You open your company's payroll portal and encounter a certificate warning. The page looks familiar, but your browser cannot establish the expected trust relationship. Should you continue?

Understanding certificates helps security practitioners investigate expired certificates, misconfigured servers, unexpected certificate issuers and possible interception. It also helps distinguish an encrypted connection from an authenticated one.

## 2. Learning objectives

By the end of this lesson, you should be able to:

- Explain how a certificate binds an identity to a public key.
- Trace a certificate chain from a leaf certificate to a trusted root.
- Identify hostname, validity, signature and revocation checks.
- Inspect a website certificate and recommend a defensible response to a validation failure.

## 3. The big picture, in plain English

A digital certificate is a signed electronic document containing a public key and information about the identity associated with it. A certificate authority (CA) signs the certificate after performing the validation required by its issuance policy.

Public Key Infrastructure is the combination of technologies, policies, people and processes used to issue, distribute, validate, renew and revoke certificates. It enables parties that have never met to authenticate public keys using established trust relationships.

In web HTTPS, certificates commonly establish that a public key is associated with a particular domain name. They do not establish that the business behind that domain is honest.

## 4. A memorable story: A passport office for websites

Imagine that a website arrives at a border checkpoint carrying a passport. The officer does not simply admire the photograph and wave it through. She checks who issued the passport, whether it is valid, whether it belongs to the traveler and whether the issuing authority is recognized.

Now imagine that the local passport office has delegated authority from a national agency. The officer can trace that delegation back to an authority she already recognizes.

The website's certificate plays a similar role. The browser checks the document, its issuer and the chain of trust. A beautifully printed passport from an imaginary government is not enough.

### Where the analogy stops working

A certificate is not a physical identity document. Most public web certificates establish control of a domain rather than the identity of an individual. Furthermore, a server must demonstrate possession of the corresponding private key during a normal certificate-authenticated TLS handshake. Simply copying a public certificate is not sufficient to impersonate its holder.

## 5. Translate the story into technical reality

| Story element | Technical concept | Why it matters |
|---|---|---|
| Passport | Leaf certificate | Binds a name to a public key |
| Local passport office | Intermediate CA | Issues certificates under delegated authority |
| Recognized national authority | Root trust anchor | Provides a locally established starting point for trust |
| Border officer | Browser or TLS client | Evaluates the certificate and connection |
| Expiration date | Certificate validity period | Limits the time during which a certificate may be accepted |
| Cancelled passport | Revoked certificate | Indicates that a certificate should no longer be relied upon |

## 6. How it actually works — step by step

### Step 1: Generate a key pair and request a certificate

A server operator generates a public/private key pair and typically submits a certificate signing request (CSR) containing the public key and requested identity information. The private key remains protected by the operator or its authorized key-management service.

### Step 2: Validate and issue

The CA validates the requested identity according to its policy. For a domain-validated web certificate, this generally involves demonstrating control of the requested domain. The CA signs the certificate with its own private signing key.

### Step 3: Establish the chain

A typical public web certificate chain looks like this:

```text
Root CA (locally trusted anchor)
    | signs
    v
Intermediate CA certificate
    | signs
    v
Leaf certificate (portal.example.com)
```

The arrows show issuance. Validation works from the leaf toward a locally trusted anchor. A root is trusted because it is configured as a trust anchor, not because it signs itself. A self-signed certificate from an unknown source does not automatically become trusted.

### Step 4: Present certificates during TLS

When a browser connects using Transport Layer Security (TLS), the server normally presents its leaf certificate and relevant intermediate certificates. The root generally need not be sent because the client already has its trust anchors. Clients may build alternative valid paths depending on available certificates and trust configuration.

### Step 5: Validate the certificate and identity

The client evaluates several conditions:

| Check | Question |
|---|---|
| Signature and path | Can the certificate signatures be validated along an acceptable path to a trusted anchor? |
| Hostname | Does the requested hostname match an appropriate Subject Alternative Name (SAN)? |
| Validity | Is the current time within the certificate's not-before and not-after dates? |
| Constraints and usage | Are CA constraints, key usage and applicable policies satisfied? |
| Revocation | Is the certificate acceptable under the client's revocation policy? |

Revocation mechanisms include Certificate Revocation Lists (CRLs) and the Online Certificate Status Protocol (OCSP). Browser behavior varies; not every client performs a live OCSP check for every connection.

### Step 6: Authenticate the handshake and protect traffic

In a typical certificate-authenticated TLS 1.3 handshake, the server signs handshake data using its private key. The client verifies that signature using the authenticated public key. TLS then uses derived symmetric traffic keys to protect application data. Certificate validation alone does not encrypt traffic or prove that a website is harmless.

## 7. Essential terminology and language of the field

| Term | Plain-English meaning | Example or implication |
|---|---|---|
| PKI | Infrastructure for managing public-key trust | Certificate issuance and renewal |
| CA | Certificate authority that issues signed certificates | An intermediate CA signs a website certificate |
| Trust anchor | Locally trusted starting point for path validation | A root in a browser or operating-system trust store |
| Leaf certificate | End-entity certificate | A certificate for portal.example.com |
| Certificate chain | Linked certificates supporting a trust path | Leaf, intermediate, root |
| SAN | Subject Alternative Name | DNS names covered by a certificate |
| Expiry | End of the certificate validity period | A certificate past its not-after date fails normal validation |
| Revocation | Withdrawal of a certificate before expiry | Response to private-key compromise |
| CSR | Certificate signing request | Contains the public key and requested identity information |
| TLS | Transport Layer Security | Authenticates peers and protects network traffic |

## 8. A realistic cybersecurity application

### Inspect a certificate chain

Use a public website such as `https://example.com` for ordinary, read-only inspection. Open the browser's site information or security panel and locate certificate details. The exact menu varies by browser; a padlock icon is not universal.

Record the following without copying any private information:

| Field | Your observation |
|---|---|
| Requested hostname | |
| Leaf certificate SAN | |
| Issuer | |
| Validity start and end | |
| Intermediate certificate(s) | |
| Trusted root or displayed trust anchor | |
| Browser validation result | |

Optional terminal inspection on macOS or Linux with OpenSSL installed:

```bash
openssl s_client -connect example.com:443 -servername example.com -showcerts </dev/null
```

This opens a normal TLS connection, supplies the hostname through Server Name Indication (SNI), and displays certificates sent by the server. It does not necessarily display the complete locally built trust path. The command is an inspection aid, not a substitute for browser validation; its trust store and verification behavior may differ.

### Apply your findings: the payroll portal

Consider this fictional evidence:

- Requested hostname: `payroll.example.com`
- Leaf SAN: `portal.example.com`
- Certificate dates: currently valid
- Issuer: recognized intermediate CA
- Chain signatures: valid

The hostname does not match. A trusted issuer and valid dates do not compensate for that failure. Do not enter credentials or bypass the warning. Verify the intended URL and report the discrepancy to the responsible IT team. A deployment mistake is possible, but the evidence alone does not establish its cause.

## 9. Common misconceptions and pitfalls

| Myth | More accurate explanation |
|---|---|
| HTTPS means a website is safe. | HTTPS protects the connection and authenticates the expected endpoint under the client's trust policy; malicious sites can obtain valid certificates. |
| A self-signed root is trusted because its signature is valid. | Trust is established through local configuration or policy. |
| A certificate contains the server's private key. | A certificate contains a public key; the private key must be protected separately. |
| An unexpired certificate is always acceptable. | Hostname, path, constraints and applicable revocation checks also matter. |
| Every certificate warning proves an attack. | Misconfiguration, clock errors and other causes are possible; investigate before concluding. |

## 10. Check your understanding

1. What does a digital certificate bind together?
2. What is the difference between a root CA and an intermediate CA?
3. Which certificate field is normally used to check a website's DNS hostname?
4. A certificate has valid dates and a trusted issuer, but its SAN covers a different hostname. Should the client accept it? Explain why.
5. A server's private key is stolen while its certificate remains unexpired. What actions should the operator take?
6. A phishing site has a valid HTTPS certificate for its own domain. Does this contradict PKI's purpose? Explain.
7. A server presents a leaf certificate but omits a required intermediate. Why might one client succeed while another fails?

## 11. Answer key with explanations

<details>
<summary>Show answers and explanations</summary>

1. A certificate binds identity information to a public key through a digital signature from its issuer.
2. A root may serve as a configured trust anchor. An intermediate receives delegated authority through a certificate issued by another CA and can issue certificates within its constraints.
3. The Subject Alternative Name (SAN), specifically an appropriate DNS name entry for ordinary DNS hostnames.
4. No. Hostname validation is independent of validity dates and issuer trust. The certificate must cover the requested identity.
5. Contain the compromise, generate a new key pair, obtain and deploy a replacement certificate, request revocation of the compromised certificate and investigate possible misuse. Renewal using the same compromised key is insufficient.
6. No. A valid certificate for the phishing site's own domain can establish control of that domain without endorsing its content or intentions.
7. One client may have a cached intermediate or be able to retrieve it, while another cannot construct an acceptable path. The server should provide the required intermediates rather than rely on client behavior.

</details>

## 12. Teach it back in 60 seconds

Without looking at the lesson, explain:

- Why a public key needs an authenticated identity binding.
- How a leaf certificate connects to a trusted root.
- What a browser checks before accepting a certificate.
- Why a valid HTTPS certificate does not guarantee a safe website.

## 13. Key takeaways

- Certificates bind identities to public keys; PKI manages the trust relationships around them.
- A chain must lead to a locally trusted anchor and satisfy applicable validation rules.
- Hostname matching, validity dates and certificate constraints are distinct checks.
- Certificate authentication and TLS traffic protection are complementary mechanisms.
- A certificate warning warrants investigation, not automatic bypass or an automatic conclusion that an attack occurred.

## 14. Further learning and references

Primary standards for further reading (URLs not live-verified in this session):

- [RFC 5280 — Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [RFC 9525 — Service Identity in TLS](https://www.rfc-editor.org/rfc/rfc9525)
- [RFC 6960 — Online Certificate Status Protocol](https://www.rfc-editor.org/rfc/rfc6960)

Related guide: [25 — Public Keys, Private Keys & Digital Signatures](25-keys-and-digital-signatures.md).

---

© 2026 GhostParticle404.
