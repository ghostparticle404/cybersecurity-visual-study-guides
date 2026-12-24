![CSRF versus SSRF: browser and server request flows](../00-visual-guides/05.33-CSRF-vs-SSRF.png)

# 33 — CSRF vs. SSRF

**Cybersecurity Visual Study Guides | 05 — Attacks & Vulnerabilities**  
**Estimated learning time:** 20–30 minutes

Both vulnerabilities involve requests made on someone else's behalf, but the component making the request and the trust being abused are different. This lesson helps you recognize those differences and select appropriate defenses.

## Why this matters

Imagine investigating an unexpected account change in a client portal. Now imagine investigating a portal server that unexpectedly contacts a restricted internal service. Both incidents involve HTTP requests, but they require different evidence and remediation. Knowing which component initiated the request helps you investigate the right logs and protect the right boundary.

## Learning objectives

By the end of this lesson, you can:

- Distinguish Cross-Site Request Forgery (CSRF) from Server-Side Request Forgery (SSRF).
- Trace the request flow and identify the trust boundary in each case.
- Explain origin, session, and internal endpoint terminology.
- Select appropriate defensive controls and classify realistic scenarios.

## The big picture, in plain English

CSRF abuses a browser's ability to send requests with a user's existing authentication context. A vulnerable application may accept an unwanted action as though the user intended it.

SSRF occurs when an application can be induced to make unintended server-side requests. The server may have access to resources that an external user cannot reach directly.

The common theme is misplaced trust. The distinction is whose request-making capability is being abused.

## A memorable story: the guest and the concierge

Imagine a hotel where guests wear wristbands identifying their rooms. A guest is misled into submitting a request to change a reservation. The front desk sees a valid wristband and assumes the request reflects the guest's wishes. That is the CSRF analogy: identity is not the same as intent.

Now imagine a concierge who can contact staff-only services. A visitor asks the concierge to retrieve something, and the concierge fails to check whether the destination is appropriate. That is the SSRF analogy: the ability to ask for a service is not permission to reach every destination.

### Where the analogy stops working

Browsers automatically attach some credentials under specific cookie and request policies; wristbands do not behave like browser credentials. Servers also have different network permissions, and SSRF does not necessarily involve an internal destination. Neither vulnerability guarantees a successful harmful outcome.

## Translate the story into technical reality

| Story element | Real technical concept | Why it matters |
|---|---|---|
| Guest | User's browser | Initiates the request in CSRF |
| Wristband | Session credential | Authentication does not prove intent |
| Front desk | Target application | Must verify sensitive actions appropriately |
| Concierge | Server-side request functionality | Initiates the request in SSRF |
| Staff-only service | Restricted endpoint | May be reachable from the server |
| Destination check | Request destination policy | Limits server-side access |

## How it actually works — step by step

### CSRF: the browser trust boundary

1. A user has an authenticated relationship with an application.
2. An external interaction causes the browser to attempt an unintended request to that application.
3. Depending on browser policy and credential configuration, authentication information may accompany the request.
4. If the application accepts the request without adequate protections, an unwanted state change may occur.

```text
External interaction → User's browser → Target application
                         Existing session    Intent check needed
```

A cross-origin request is not necessarily prohibited by the browser. The same-origin policy primarily restricts access to cross-origin resources and responses; it is not a universal prohibition on sending requests. Cookie policies, request types and application protections affect whether a particular request succeeds.

### SSRF: the server trust boundary

1. An application offers functionality that makes outbound requests, such as retrieving an approved external resource.
2. Untrusted input influences the request destination.
3. Inadequate destination restrictions permit an unintended request.
4. The server's network access and privileges determine the possible impact.

```text
User input → Application server → Destination
               Policy check needed
```

The response does not need to be returned to the user for SSRF to matter. Unintended outbound activity can itself have consequences.

### Compare the two

| Question | CSRF | SSRF |
|---|---|---|
| Who makes the relevant request? | User's browser | Application server |
| What trust is abused? | Existing authentication context | Server request capability and access |
| Typical consequence | Unwanted authenticated action | Unintended access or network interaction |
| Primary defensive focus | Verify request intent | Restrict destinations and outbound access |

### Defensive design

For CSRF, use framework-provided anti-CSRF protections, appropriate SameSite cookie settings, origin verification where appropriate, and avoid state-changing GET operations. Anti-CSRF tokens should be unpredictable and validated by the server. SameSite is an additional layer, not a universal substitute for request verification.

For SSRF, prefer fixed or explicitly approved destinations, enforce outbound network restrictions, and ensure destination policies account for redirects and name resolution. Apply least privilege to the requesting service. A URL being syntactically valid does not mean it is an authorized destination.

## Essential terminology

| Term | Plain-English meaning | Example or implication |
|---|---|---|
| CSRF | Cross-Site Request Forgery | Unwanted action using browser authentication context |
| SSRF | Server-Side Request Forgery | Unintended request initiated by a server |
| Origin | Scheme, host and port | Different ports can mean different origins |
| Session | Mechanism maintaining a user's interaction or authentication state | Often associated with a session cookie |
| SameSite | Cookie attribute governing cross-site cookie inclusion | Helps reduce some CSRF risks |
| Anti-CSRF token | Value used to verify requests against forgery | Validated by the application |
| Internal endpoint | Resource intended for restricted network access | An internal reporting service |
| Egress filtering | Restricting outbound network traffic | Limits destinations a service can contact |

## A realistic cybersecurity application

A fictional law firm operates a client portal. Two alerts arrive:

**Scenario A:** A signed-in client's notification preferences changed unexpectedly after an external browsing interaction. Application logs show a request associated with the client's session. Investigators should review request metadata, CSRF protection configuration and the user's account activity. CSRF is a plausible hypothesis, not a proven conclusion.

**Scenario B:** The portal's document-preview service contacted an unapproved internal reporting service. Investigators should review application logs, outbound network records and destination policy configuration. SSRF is a plausible hypothesis if untrusted input influenced the destination.

### Practice: classify the scenarios

For each scenario, identify the requesting component, the trust boundary, the relevant evidence and one preventive control. Compare your reasoning with the answer key below.

## Common misconceptions and pitfalls

| Myth | More accurate explanation |
|---|---|
| CSRF and SSRF are interchangeable. | They involve different request initiators and trust boundaries. |
| Authentication prevents CSRF. | Existing authentication is often precisely what CSRF abuses. |
| The same-origin policy blocks all cross-origin requests. | It restricts many cross-origin interactions but does not universally prevent requests. |
| SSRF always targets internal services. | It can involve unintended external destinations too. |
| A valid URL is a safe URL. | Syntax validation does not establish destination authorization. |

## Check your understanding

1. Expand CSRF and SSRF.
2. Which component initiates the relevant request in each vulnerability?
3. Why does a valid session not necessarily demonstrate user intent?
4. Classify scenario A and identify one preventive control.
5. Classify scenario B and identify one preventive control.
6. Why is SameSite not a universal replacement for anti-CSRF protections?
7. Explain why a server-side destination allowlist and outbound network restrictions complement each other.

## Answer key with explanations

<details>
<summary>Show answers and explanations</summary>

1. Cross-Site Request Forgery and Server-Side Request Forgery. The names distinguish the contexts in which requests are forged.
2. CSRF abuses the user's browser; SSRF abuses the application's server-side request capability.
3. A credential establishes authentication context, not whether the user knowingly authorized a particular action.
4. Suspected CSRF. The browser and existing session are relevant. Framework-provided anti-CSRF validation is an appropriate control. Further evidence is needed to confirm the cause.
5. Suspected SSRF. The server initiated an unexpected outbound request. Enforcing an approved destination policy and outbound network restrictions can reduce this risk. Further evidence is needed to establish input influence.
6. Cookie inclusion depends on configuration and request context. Other credentials or same-site interactions may also matter. Application-level request verification provides an additional protection.
7. An allowlist enforces application intent, while network restrictions limit actual connectivity even if application checks fail. Together they provide defense in depth.

</details>

## Teach it back in 60 seconds

Without looking at the guide, explain:

- Who makes the request in CSRF and SSRF?
- What trust does each vulnerability abuse?
- Which defensive control would you choose for each, and why?

## Key takeaways

- CSRF concerns unwanted browser-mediated actions; SSRF concerns unintended server-side requests.
- Authentication is not the same as user intent.
- Server connectivity is not the same as destination authorization.
- Match defenses to the trust boundary and use multiple layers.
- Investigate evidence before assigning a definitive vulnerability classification.

## Further learning and references

Primary documentation for further reading (URLs not live-verified):

- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [MDN Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy)
- [Related guide: Cross-Site Scripting](32-cross-site-scripting-xss.md)

---

© 2026 GhostParticle404.
