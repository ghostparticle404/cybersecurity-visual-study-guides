![Authentication, authorization and accounting explained through a nightclub analogy and corporate access workflow](../00-visual-guides/03.18.authentication-authorization-accounting.png)

# 18 — Authentication vs. Authorization vs. Accounting

**Cybersecurity Visual Study Guides | 03 — Security Fundamentals**  
**Estimated learning time:** 25 minutes  
**Prerequisite:** Guide 17 — The CIA Triad

Getting into a system, being allowed to perform an action, and leaving a record of that action are three different things. This lesson will help you distinguish them and trace how they work together in a real access workflow.

## Why this matters

An employee successfully signs into a corporate application but discovers that they can read everyone else's salary records. Was the login system broken? Not necessarily. The system may have authenticated the employee correctly while failing to enforce appropriate permissions.

For security operations analysts, administrators and developers, distinguishing these functions helps identify where a control failed and what evidence is needed to investigate it.

## Learning objectives

By the end of this lesson, you can:

- Distinguish authentication, authorization and accounting (AAA).
- Map the three functions onto a login and resource-access workflow.
- Identify appropriate controls and evidence for each function.
- Interpret access logs without confusing account activity with proven human identity.

## The big picture, in plain English

AAA is a framework for managing access and recording relevant activity. Each function answers a different question:

| Function | Question | Example |
|---|---|---|
| Authentication | Are you who you claim to be? | Verify a password and security key. |
| Authorization | Are you permitted to do this? | Check whether your role permits reading a file. |
| Accounting | What activity was recorded? | Record a session start, access attempt or session duration. |

Authentication establishes confidence in a claimed identity. Authorization evaluates permissions. Accounting records relevant activity and resource usage to support monitoring, auditing and accountability.

## A memorable story: The nightclub with three jobs

Imagine arriving at a nightclub called The Triple A. At the entrance, a bouncer checks your ID. Your identity is accepted, and you are admitted.

Inside, another staff member checks your wristband. Yours is ordinary admission, not VIP. You may dance on the main floor, but the velvet rope remains firmly in place. Your perfectly valid ID does not magically upgrade your ticket.

Meanwhile, the guest log records your arrival and departure. Staff may also record refused entry attempts or attempts to enter restricted areas. When management investigates an incident the next morning, these records help reconstruct what happened.

Three jobs, three different questions. The bouncer checks identity, the wristband represents permission, and the guest log preserves evidence.

### Where the analogy stops working

Digital authentication does not necessarily establish someone's real-world legal identity; it may verify control of an account or credential. A wristband is a simplified representation of permissions: digital authorization can depend on the resource, requested action, device, time and other conditions. Accounting may occur before, during and after authentication and authorization, not just when someone leaves. Logs can also be incomplete or manipulated.

## Translate the story into technical reality

| Story element | Real technical concept | Why it matters |
|---|---|---|
| ID check | Authentication | Establishes confidence in the claimed identity. |
| Wristband and velvet rope | Authorization policy and enforcement | Restricts actions and resources independently of login success. |
| Guest log | Accounting and related audit logging | Provides evidence about sessions and activity. |

The three functions can be implemented by different services or combined within one system. AAA describes responsibilities, not a mandatory three-server architecture.

## How it actually works — step by step

Consider Maya, a fictional employee connecting to a corporate virtual private network (VPN) and opening an internal application.

### 1. Establish the claimed identity

Maya enters her username. This identifies the account she claims to control; the username alone does not authenticate her.

### 2. Authenticate the account

The authentication service verifies Maya's password and a registered security key. These represent different authentication factors: something she knows and something she possesses. Using distinct factors is multi-factor authentication (MFA).

If verification fails, access is denied and the failure may be logged. If it succeeds, the system establishes an authenticated session or issues an appropriate credential for subsequent requests.

### 3. Evaluate authorization

The VPN checks whether Maya is permitted to connect. Later, the internal application checks whether she may read a particular resource. Permission to connect to a network does not automatically grant permission to every application on it.

Role-based access control (RBAC) assigns permissions through roles. Attribute-based access control (ABAC) evaluates attributes of the subject, resource, action or environment. Both can support least privilege: granting only the access necessary for a task.

### 4. Enforce the decision

Maya can read the support knowledge base but cannot open payroll records. The application must enforce the decision on the server side; hiding a button in the interface is not sufficient.

### 5. Record relevant activity throughout

Depending on configuration, the VPN and application record authentication outcomes, session identifiers, access decisions, timestamps and session usage. Accounting in network AAA commonly includes session start, stop and usage records. Application audit logs may provide more detailed action-level evidence.

```text
Claim identity --> Verify credentials --> Evaluate access policy
                         |                       |
                    Fail / pass             Deny / allow
                         |                       |
                         +----> Event records <--+
                                                 |
                                      Allowed resource use
                                                 |
                                      Usage / audit records
```

Authorization can be evaluated repeatedly during a session. Logging can occur at every stage. The diagram is a conceptual workflow, not a required protocol sequence.

### AAA in network infrastructure

Remote Authentication Dial-In User Service (RADIUS) is commonly used for network access, including enterprise wireless and VPN deployments. RADIUS access messages support authentication and authorization, while RADIUS accounting messages report session and usage information. Terminal Access Controller Access-Control System Plus (TACACS+) is commonly used for network device administration and separates AAA functions at the protocol level.

These are examples of AAA protocols, not prerequisites for every application implementing AAA principles.

## Essential terminology and language of the field

| Term | Plain-English meaning | Example or implication |
|---|---|---|
| AAA | Authentication, authorization and accounting | Framework for access management and activity records. |
| Identity | Representation of a subject | Employee account or service identity. |
| Credential | Information or evidence used to establish identity or access | Password or registered cryptographic credential. |
| Authentication | Verification of a claimed identity | Successful security-key challenge. |
| Authorization | Decision about permitted access or actions | Allow reading but deny editing. |
| Accounting | Recording relevant session activity or resource usage | VPN session start and stop records. |
| Audit trail | Records that help reconstruct events | Timestamped access decisions. |
| MFA | Authentication using distinct factor types | Password plus security key. |
| RBAC | Role-based access control | Support staff receive support permissions. |
| ABAC | Attribute-based access control | Access depends on role, resource sensitivity and device status. |
| Least privilege | Limit access to what is necessary | Read-only access for a reviewer. |
| Session | Context linking interactions over time | Authenticated VPN connection. |

## A realistic cybersecurity application: Map a login workflow

A security operations center (SOC) analyst investigates an alert involving Maya's account. The following records are fictional and simplified for practice; they are not actual product output.

| Time (UTC) | Event | Result | Session |
|---|---|---|---|
| 09:00 | Password verification | Success | S42 |
| 09:01 | Security-key verification | Success | S42 |
| 09:01 | VPN access policy | Allow | S42 |
| 09:02 | VPN session start | Recorded | S42 |
| 09:05 | Knowledge-base read | Allow | S42 |
| 09:07 | Payroll read | Deny | S42 |
| 09:20 | VPN session stop | Recorded | S42 |

### Your task

1. Label the credential checks as authentication, the access decisions as authorization, and the session start/stop records as accounting. Recognize that all rows are also recorded evidence.
2. Draw a workflow connecting identity verification, VPN admission, application access checks and activity recording.
3. Decide whether the payroll denial demonstrates an authentication failure or an authorization decision.
4. Identify additional evidence needed to investigate whether the account was misused.

### Worked analysis

The credential checks succeeded and the VPN policy permitted admission. The payroll request was denied by an authorization control. The session records help correlate events and establish a recorded duration of approximately 18 minutes.

The denial alone does not establish malicious intent or prove that Maya personally made the request. An analyst should examine identity-provider records, endpoint telemetry, session correlation, policy configuration and surrounding events. Confirm timestamp consistency and log coverage before drawing conclusions.

Protect logs with restricted access, appropriate retention, integrity controls and reliable time synchronization. Avoid recording passwords, secret tokens or unnecessary sensitive information.

## Common misconceptions and pitfalls

| Myth | More accurate explanation |
|---|---|
| Successful login means full access. | Authentication does not determine every permission. |
| MFA fixes broken authorization. | MFA strengthens authentication; resource-level access still needs enforcement. |
| Accounting happens only after logout. | Session and activity records may be generated throughout a workflow. |
| Logs prove who physically performed an action. | Logs associate activity with recorded identities and sessions; attribution requires corroboration. |
| Accounting prevents unauthorized access. | Accounting primarily provides records; authorization controls enforce access decisions. Monitoring can use records to trigger separate defensive actions. |

## Check your understanding

1. What three questions does AAA answer?
2. Is entering a username alone authentication? Explain.
3. An employee signs in successfully but is denied access to a restricted document. Which function denied the request?
4. A developer hides the administrator button from ordinary users but the server still accepts their administrative requests. Which control is missing, and why does the interface not solve the problem?
5. A VPN records session start, stop and bytes transferred. Which AAA function does this illustrate?
6. An analyst finds a successful login followed by a denied payroll request. Does this prove the account owner attempted to steal data? Explain what additional evidence is needed.
7. Map a workflow in which a password and security key are verified, network access is granted, a restricted file request is denied, and session activity is recorded. Identify where logging can occur.

## Answer key with explanations

<details>
<summary>Show answers and explanations</summary>

1. Authentication asks whether the claimed identity can be verified; authorization asks what access is permitted; accounting asks what activity or usage was recorded.
2. No. A username identifies an account but does not by itself establish control of that account.
3. Authorization. The employee passed authentication, but the policy did not permit the requested resource access.
4. Server-side authorization enforcement is missing. Interface elements are not a security boundary; the server must independently check permissions before executing an action.
5. Accounting. These records describe session activity and resource usage.
6. No. The records indicate activity associated with an account and a denied request, not proven personal identity or intent. Correlate identity, endpoint, application and session evidence and check for compromised credentials or other explanations.
7. Credential verification is authentication; network admission and the restricted-file decision are authorization; session records are accounting. Authentication outcomes, authorization decisions and usage can all be logged at their respective stages.

</details>

## Teach it back in 60 seconds

Without looking at the infographic, explain:

- How the nightclub ID, wristband and guest log map to AAA.
- Why a successful login does not imply permission to read every file.
- Why accounting records are useful but do not independently prove human identity or intent.

## Key takeaways

- Authentication verifies a claimed identity; authorization controls permitted actions.
- Accounting records relevant activity and usage to support accountability.
- Access decisions can recur throughout a session, and logging is not restricted to the final step.
- Strong authentication cannot compensate for missing authorization enforcement.
- Reliable investigations require protected records and corroborating evidence.

## Further learning and references

- [RFC 2865 — Remote Authentication Dial In User Service (RADIUS)](https://www.rfc-editor.org/rfc/rfc2865)
- [RFC 2866 — RADIUS Accounting](https://www.rfc-editor.org/rfc/rfc2866)
- [RFC 8907 — The TACACS+ Protocol](https://www.rfc-editor.org/rfc/rfc8907)
- [Guide 17 — The CIA Triad](17-cia-triad.md)

**Optional practice:** In an owned or explicitly authorized lab, inspect authentication and access logs after a successful login and a denied resource request. Compare which events are captured and which details are absent. Do not use real credentials or sensitive production data in shared exercises.

---

© 2026 GhostParticle404.
