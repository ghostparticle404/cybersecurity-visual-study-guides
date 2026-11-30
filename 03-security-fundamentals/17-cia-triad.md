![The CIA triad illustrated through a security triangle, a library analogy, and a hospital patient portal](../00-visual-guides/03.17.cia-triad.png)

# 17 — The CIA Triad: Confidentiality, Integrity, Availability

**Cybersecurity Visual Study Guides | 03 — Security Fundamentals**  
**Estimated learning time:** 25 minutes  
**Prerequisites:** None required.

Security is not simply about keeping people out. It is about protecting information from unauthorized disclosure and improper modification while ensuring that authorized people can actually use it. The CIA triad gives us a framework for making those decisions.

## Why this matters

Imagine a hospital with an exceptionally secure patient portal. Nobody can steal its records. Nobody can change them. Unfortunately, nobody can open them either.

Would you call that a successful security system?

A security analyst needs to consider more than whether information has been stolen. Incorrect medication records and inaccessible clinical systems can also have serious consequences. The CIA triad helps analysts describe those different impacts, select controls, and communicate priorities.

## Learning objectives

By the end of this lesson, you will be able to:

- Explain confidentiality, integrity, and availability in your own words.
- Classify three security incidents according to the primary security objective affected.
- Match security controls to the objectives they support.
- Evaluate a security decision that creates competing confidentiality, integrity, and availability requirements.

## The big picture, in plain English

The CIA triad is a foundational information security model consisting of three complementary objectives:

| Objective | Core question | Example of failure |
| --- | --- | --- |
| Confidentiality | Is information disclosed only to authorized parties? | A stranger reads a patient's medical history. |
| Integrity | Is information protected against improper modification or destruction? | Someone changes a patient's medication dosage without authorization. |
| Availability | Can authorized users access information and services when needed? | A clinician cannot retrieve a patient's records during an emergency. |

The triad describes desired security outcomes, not three specific technologies or sequential stages of an attack. A single incident or control can affect multiple objectives.

## A memorable story: The library with three problems

Imagine a library whose director has hired three very different librarians.

The first guards confidential borrowing histories and restricted archives. She will happily help authorized readers, but she refuses to tell your neighbor which books you checked out last Tuesday. She is responsible for **confidentiality**.

The second checks that books contain the correct pages. Someone has replaced page 42 of a cookbook with instructions for assembling a bicycle. She is not amused. She is responsible for **integrity**.

The third makes sure the doors open on time, the catalogue works, and readers can obtain books when they need them. A perfectly organized library that is permanently closed is not much of a library. He is responsible for **availability**.

All three are doing security-related work. None can succeed entirely independently of the others.

### Where the analogy stops working

Digital information can be copied without removing the original. An attacker can disclose a record while leaving it accurate and accessible. Furthermore, integrity does not mean that information must never change: authorized updates are essential. Availability is also measured against service requirements, not necessarily continuous access for everyone.

## Translate the story into technical reality

| Story element | Real technical concept | Why it matters |
| --- | --- | --- |
| Restricted archive and private borrowing history | Authorization and confidentiality | Sensitive information is disclosed only to permitted parties. |
| Checking pages against a trusted edition | Integrity verification | Unexpected modifications can be detected. |
| Librarians authorized to update the catalogue | Controlled modification | Legitimate changes remain possible and accountable. |
| Open doors and functioning catalogue | Service availability | Authorized users can obtain resources when required. |
| Spare copies and alternative service locations | Backups and redundancy | Disruptions need not cause permanent loss or prolonged downtime. |

Now replace the library with a hospital patient portal. The same objectives apply, but the consequences and controls become more complex.

## How it actually works — step by step

### 1. Identify the asset and its users

The hospital stores patient records in a database and provides access through an application. Patients, clinicians, and administrators have different legitimate needs. Identify which data and services matter, who may use them, and what harm could result from disclosure, modification, or disruption.

### 2. Protect confidentiality

Confidentiality preserves authorized restrictions on access and disclosure.

- Authentication establishes a claimed identity with appropriate assurance.
- Authorization determines which records and actions that identity is permitted to access.
- Encryption protects data in transit and at rest when properly implemented and when keys are protected.
- Least privilege limits access to what a role requires.

For example, a patient should not be able to retrieve another patient's record merely by changing a record identifier in a request. The application must enforce authorization on the server.

Encryption alone does not prevent an authorized account from misusing information it can legitimately decrypt.

### 3. Protect integrity

Integrity guards against improper modification or destruction of information. It also supports confidence in the authenticity of information.

- Write permissions restrict who may modify records.
- Database constraints help enforce defined rules about acceptable data.
- Audit logs record changes and support investigation, provided the logs themselves are protected.
- Cryptographic hashes can help detect changes when compared with a trusted reference. A hash alone does not prove authenticity if an attacker can replace both the data and its hash.
- Digital signatures can support verification of origin and integrity when the verification key is trusted.

A clinician correcting an inaccurate medication record is a legitimate modification. An unauthorized dosage change is an integrity violation. A record can also be inaccurate from the moment it is entered; integrity controls do not automatically establish factual truth.

### 4. Protect availability

Availability means timely and reliable access to information and services for authorized users.

- Redundancy reduces dependence on individual components.
- Failover allows a healthy component to take over from a failed one.
- Monitoring helps detect disruptions and capacity problems.
- Backups and tested restoration procedures support recovery.
- Rate limiting and denial-of-service mitigation can help protect service capacity.

Backups do not necessarily keep a service online. They help restore data or services after a disruption. Redundancy and failover address continuity more directly.

### 5. Evaluate the controls together

```text
                 Hospital patient portal
                           |
          +----------------+----------------+
          |                |                |
   Confidentiality      Integrity      Availability
          |                |                |
   Access controls    Write controls    Redundancy
   Encryption         Audit records     Failover
   Least privilege    Verification      Recovery
          |                |                |
          +----------------+----------------+
                           |
              Trustworthy, usable service
```

Suppose the hospital introduces stricter authentication. This may reduce unauthorized access, but a poorly designed recovery process could lock clinicians out during emergencies. The hospital might implement tightly controlled emergency access with limited permissions, logging, and subsequent review.

The aim is not to maximize every objective independently. It is to meet the security and operational requirements of the system while managing residual risk.

## Essential terminology and language of the field

| Term | Plain-English meaning | Example or implication |
| --- | --- | --- |
| Confidentiality | Protection against unauthorized disclosure | Private medical records remain restricted. |
| Integrity | Protection against improper modification or destruction | Unauthorized dosage changes are prevented or detected. |
| Availability | Timely, reliable access for authorized users | Clinicians can retrieve records when needed. |
| Authentication | Verification of a claimed identity | A clinician signs in using multifactor authentication. |
| Authorization | Determination of permitted actions | A patient can view their own record but not another patient's. |
| Least privilege | Granting only necessary permissions | A receptionist cannot edit prescriptions. |
| Redundancy | Providing alternative components or resources | A second application server can support service continuity. |
| Backup | A recoverable copy of data | Records can be restored after corruption. |
| Security control | A safeguard that manages security risk | Access restrictions, monitoring, or recovery procedures. |

## A realistic cybersecurity application

### SOC exercise: Classify three incidents

You are a security operations center (SOC) analyst reviewing three fictional hospital incident reports. Treat the observations below as supplied exercise evidence, not actual log output.

| Incident | Observed evidence | Primary objective affected | Reasoning |
| --- | --- | --- | --- |
| A: Unauthorized disclosure | Investigation confirms an unauthorized account downloaded patient records. | Confidentiality | Information reached an unauthorized party. |
| B: Unauthorized modification | Protected audit records and a trusted prior version confirm that a medication dosage was improperly changed. | Integrity | The record was modified without authorization. |
| C: Service disruption | Monitoring confirms that authorized clinicians cannot access the portal because its application service is unavailable. | Availability | Legitimate users cannot obtain a required service. |

These classifications describe the confirmed effects, not necessarily the complete scope or cause of each incident. For example, a service outage alone does not establish that a denial-of-service attack occurred.

### From classification to action

For incident A, investigate the access path, contain unauthorized access, and determine the disclosure scope. For incident B, preserve evidence, investigate the modification, and coordinate safe restoration of trustworthy records. For incident C, investigate the outage and activate appropriate continuity or recovery procedures.

A ransomware incident could affect all three objectives if records are stolen, improperly encrypted or modified, and rendered inaccessible. Do not assume data theft occurred without supporting evidence.

## Common misconceptions and pitfalls

| Myth | More accurate explanation |
| --- | --- |
| Security means confidentiality. | Integrity and availability are equally fundamental objectives, although their relative priority depends on context. |
| Integrity means data never changes. | Authorized changes are legitimate; improper modification or destruction is the concern. |
| Encryption guarantees all three objectives. | Encryption can support confidentiality; authenticated encryption can also support integrity, but neither guarantees service availability. |
| Having backups means a service is always available. | Recovery takes time, and backups must be usable and tested. |
| Every incident belongs to exactly one category. | An incident can affect multiple objectives; classification should follow evidence. |

## Check your understanding

1. Define each of the three CIA objectives without using the word security in your definitions.
2. A staff member accidentally emails a confidential patient report to an unauthorized recipient. The original remains unchanged. Which objective is primarily affected, and why?
3. An attacker changes a hospital appointment date without permission. The portal remains accessible. Which objective is primarily affected?
4. A failed storage component makes the patient portal inaccessible to authorized users. No disclosure or improper modification has been established. Which objective is confirmed to be affected?
5. Why is comparing a file with a trusted hash different from comparing it with a hash supplied by an untrusted party?
6. A hospital proposes disabling all emergency access to reduce unauthorized disclosure. Explain the competing objectives and propose a safer design.
7. Investigators confirm that ransomware operators copied records and encrypted the originals, making them unusable. Which objectives are affected? Explain your reasoning.

## Answer key with explanations

<details>
<summary>Show answers and explanations</summary>

1. Confidentiality restricts unauthorized disclosure; integrity protects against improper modification or destruction; availability ensures timely, reliable access for authorized users.
2. **Confidentiality.** The report reached an unauthorized recipient even though its contents were not changed.
3. **Integrity.** An unauthorized change undermines trust in the appointment record.
4. **Availability.** Authorized users cannot access the service. The evidence does not establish a confidentiality or integrity violation.
5. A trusted reference provides a basis for detecting unexpected changes. An untrusted party could modify the file and calculate a new matching hash, so a match alone would not establish that the file is legitimate.
6. Disabling emergency access may support confidentiality but harm availability during urgent care. A controlled emergency-access mechanism with limited permissions, protected logging, and review can help address both requirements. Its suitability depends on the hospital's risk and clinical requirements.
7. **All three.** Copying records without authorization violates confidentiality; improper encryption modifies the records and affects integrity; inability to use the records affects availability.

</details>

## Teach it back in 60 seconds

Without looking at the lesson, explain:

- How the three librarians represent different security objectives.
- How an incident can violate one objective without necessarily violating the others.
- Why a hospital needs to consider all three when choosing controls.

## Key takeaways

- Confidentiality asks who may see information; integrity asks whether it has been improperly changed; availability asks whether authorized users can access it when needed.
- The CIA triad describes objectives, not a fixed list of controls.
- Controls and incidents can affect more than one objective.
- Classify confirmed impacts separately from suspected causes.
- Good security protects information while preserving its legitimate use.

## Further learning and references

- [NIST FIPS 199 — Standards for Security Categorization of Federal Information and Information Systems](https://doi.org/10.6028/NIST.FIPS.199): foundational definitions and impact-based categorization.
- [NIST SP 800-53 Rev. 5 — Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5): a broader catalogue of security controls.

**Optional practice:** Choose a familiar service, such as an online banking application or university learning platform. Identify one confidentiality, integrity, and availability failure and propose a control for each. Explain one trade-off your controls might introduce.

---

© 2026 GhostParticle404.
