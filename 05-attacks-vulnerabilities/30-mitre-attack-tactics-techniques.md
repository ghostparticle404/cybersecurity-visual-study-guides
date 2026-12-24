![MITRE ATT&CK: tactics, techniques, sub-techniques and observed procedures](../00-visual-guides/05.30-MITRE-ATTACK-Tactics-vs-Techniques.png)

# 30 — MITRE ATT&CK: Tactics vs. Techniques

**Cybersecurity Visual Study Guides | 05 — Attacks & Vulnerabilities**  
**Estimated learning time:** 20–30 minutes  
**Learning outcome:** Differentiate adversary goals and methods.

An alert tells you something happened. ATT&CK helps you describe what that behavior means in a shared language. In this lesson, you'll learn to distinguish goals from methods and map evidence without jumping to conclusions.

## Why this matters

Imagine two analysts reviewing the same suspicious email. One calls it a malicious message; the other calls it an attempted intrusion. Both descriptions may be reasonable, but neither provides a standardized way to compare the event with other incidents. MITRE ATT&CK helps teams communicate consistently, organize detection coverage, and investigate observed behavior.

## Learning objectives

By the end of this lesson, you can:

- Distinguish tactics, techniques, sub-techniques, and procedures.
- Explain how ATT&CK differs from the Cyber Kill Chain.
- Map an observed behavior to an appropriate ATT&CK entry.
- Identify evidence gaps and distinguish attempted behavior from successful outcomes.

## The big picture, in plain English

MITRE ATT&CK (Adversarial Tactics, Techniques, and Common Knowledge) is a publicly available knowledge base of adversary behavior grounded in real-world observations. We will focus on its Enterprise domain.

- A **tactic** describes why an adversary performs an action: the tactical objective. 
- A **technique** describes how that objective may be pursued. 
- A **sub-technique** describes a more specific form of a technique. 
- A **procedure** is a concrete implementation or observed use of a technique or sub-technique.

ATT&CK is a vocabulary for behavior, not a prediction that every adversary will follow the same sequence.

## A memorable story: The villain's performance review

Imagine a movie villain standing in front of a whiteboard. Her assistant has written “STEAL THE DIAMOND” in enormous letters. The villain points out that this is the goal, not the method. The assistant has essentially submitted a wish list as a project plan.

The security team watching the fictional scene separates the villain's objective from her method. They also distinguish the general method from the particular behavior captured by the museum's security records. The goal answers *why*, the method answers *how*, and the records show *what actually happened*.

### Where the analogy stops working

ATT&CK tactics describe tactical objectives, not necessarily an adversary's ultimate motivation. A single technique may support more than one tactic, and not every technique has sub-techniques. Procedures are examples of behavior, not a mandatory fourth level with a universal identifier. Real incidents do not follow a movie script.

## Translate the story into technical reality

| Story element | Real technical concept | Why it matters |
|---|---|---|
| Villain's immediate objective | Tactic | Describes the purpose of an action |
| General method | Technique | Categorizes behavior |
| More specific method | Sub-technique | Adds precision when evidence supports it |
| Behavior recorded by security staff | Procedure example | Grounds the classification in concrete observations |

## How it actually works — step by step

### 1. Understand the matrix

The Enterprise ATT&CK matrix organizes techniques under tactic columns. A column is not a mandatory step in an attack. Techniques can appear under multiple tactics, and a technique may have more specific sub-techniques.

### 2. Separate the four concepts

| Concept | Question | Example |
|---|---|---|
| Tactic | Why? | Initial Access (TA0001) |
| Technique | How, broadly? | Phishing (T1566) |
| Sub-technique | Which specific form? | Spearphishing Link (T1566.002) |
| Procedure | What concrete behavior was observed? | An incident record describing a targeted deceptive email containing a link |

```text
Tactical objective: Initial Access (TA0001)
        |
        +-- Technique: Phishing (T1566)
                |
                +-- Sub-technique: Spearphishing Link (T1566.002)
                        |
                        +-- Concrete observed behavior
```

This is one illustrative relationship, not a universal tree or a sequence of events. The identifiers help analysts refer to the same entries consistently.

### 3. Start with evidence, not a label

Read the incident record and identify the behavior that is actually supported. A suspicious email alone does not establish that an account was compromised. A link alone does not establish that it was malicious or targeted. Record the evidence, then choose the most specific classification it supports.

### 4. Check the official entry

Read the relevant ATT&CK description and compare its scope with the observation. If evidence is insufficient for a sub-technique, retain a broader classification or mark the mapping as provisional. Document uncertainty rather than forcing a match.

### 5. Use the mapping defensively

A mapping helps a team organize its investigation, review relevant detection coverage, and communicate findings. It does not prove who performed the behavior, whether the action succeeded, or whether the organization has effective defenses.

### ATT&CK versus the Cyber Kill Chain

| Cyber Kill Chain | MITRE ATT&CK |
|---|---|
| Describes a conceptual progression of an intrusion | Categorizes adversary behavior and tactical objectives |
| Highlights opportunities to interrupt stages | Supports behavior-based analysis and detection coverage |
| Uses seven stages in the original model | Uses tactics, techniques, sub-techniques and procedure examples |

Both can support defensive reasoning. Neither is a guarantee that a real incident will unfold in a particular order.

## Essential terminology and language of the field

| Term | Plain-English meaning | Example or implication |
|---|---|---|
| ATT&CK | Knowledge base of adversary behavior | Shared vocabulary for analysts |
| Tactic | Tactical objective | Initial Access |
| Technique | General method | Phishing |
| Sub-technique | More specific form of a technique | Spearphishing Link |
| Procedure | Concrete implementation or observed use | Behavior described in an incident report |
| Mapping | Associating evidence with a relevant ATT&CK entry | Documenting a provisional classification |
| Detection coverage | Ability to observe or identify relevant behavior | A mapping alone does not demonstrate coverage |
| Attribution | Assessing who is responsible | A technique alone cannot identify an actor |

## A realistic cybersecurity application

### Case study: A suspicious message at a law firm

A fictional law firm's security team receives a report of a targeted deceptive email containing a link. The email gateway quarantined the message. The incident record confirms the targeted nature of the message and the presence of the deceptive link. There is no evidence that the recipient opened it or that an account was compromised.

| Evidence | Defensive interpretation |
|---|---|
| Targeted deceptive email with link | Supports a mapping to Spearphishing Link (T1566.002), under Phishing (T1566) |
| Gateway quarantine record | Supports the conclusion that this message was intercepted |
| No confirmed interaction or compromise | Successful initial access is not established |

The team records Initial Access (TA0001) as the relevant tactical objective in this scenario, documents the mapping as an attempted behavior, and reviews the effectiveness of its email defenses. It does not attribute the incident to a particular group or assume later activity occurred.

### Practice: Map the behavior

Using the fictional record above, write a four-line incident note containing the tactic, technique, sub-technique, and concrete observed behavior. Add one sentence explaining what remains unknown. Compare your classification with the official ATT&CK entries linked below.

## Common misconceptions and pitfalls

| Myth | More accurate explanation |
|---|---|
| Tactics are chronological attack stages. | Tactics describe objectives; the matrix is not a mandatory timeline. |
| Every technique belongs to exactly one tactic. | Some techniques support multiple tactical objectives. |
| Every technique has a sub-technique. | Sub-techniques exist where the knowledge base defines them. |
| A technique identifies the attacker. | Different actors may use the same technique. |
| A mapped attempt proves compromise. | Success requires separate supporting evidence. |

## Check your understanding

1. What question does a tactic answer?
2. How does a technique differ from a sub-technique?
3. What distinguishes a procedure from a technique?
4. A report confirms a targeted deceptive email containing a link, but no recipient interaction. Which classification from this lesson is supported, and what is not established?
5. Two incident reports describe the same technique. Can you conclude the same actor was responsible? Explain your reasoning.
6. An analyst has only a vague alert with insufficient detail to identify a specific sub-technique. What should the analyst do?
7. Why is the ATT&CK matrix not equivalent to the Cyber Kill Chain?

## Answer key with explanations

<details>
<summary>Show answers and explanations</summary>

1. A tactic answers why an adversary performs an action, in terms of a tactical objective.
2. A technique describes a general method; a sub-technique describes a more specific form where one is defined.
3. A procedure describes concrete implementation or observed use rather than an abstract category of behavior.
4. Spearphishing Link (T1566.002), under Phishing (T1566), is supported by the described evidence. Successful initial access is not established because the record does not confirm interaction or compromise.
5. No. Techniques can be shared by many actors. Attribution requires additional evidence and careful analysis.
6. Record the evidence and uncertainty. Use a broader classification only if supported, or leave the mapping unresolved until more information is available.
7. The Cyber Kill Chain models intrusion progression; ATT&CK categorizes behavior and tactical objectives without requiring a fixed sequence.

</details>

## Teach it back in 60 seconds

Without looking at the lesson, explain:

- Why a tactic is different from a technique.
- How a sub-technique differs from a concrete procedure.
- Why mapping an observed behavior does not establish a successful attack or identify its author.

## Key takeaways

- Tactics are the why; techniques are the how.
- Sub-techniques add specificity; procedures describe concrete behavior.
- ATT&CK is a behavior knowledge base, not a mandatory attack sequence.
- Map evidence at the level of detail it supports.
- Use mappings to support defensive investigation and coverage assessment, not to substitute for evidence.

## Further learning and references

Primary documentation (URLs should be checked before publication):

- [MITRE ATT&CK](https://attack.mitre.org/) — official knowledge base.
- [Enterprise matrix](https://attack.mitre.org/matrices/enterprise/) — explore the relationship between tactics and techniques.
- [Initial Access — TA0001](https://attack.mitre.org/tactics/TA0001/) — tactical objective.
- [Phishing — T1566](https://attack.mitre.org/techniques/T1566/) — technique reference.
- [Spearphishing Link — T1566.002](https://attack.mitre.org/techniques/T1566/002/) — sub-technique reference.
- [Guide 29 — The Cyber Kill Chain](29-cyber-kill-chain.md) — related lesson.

**Optional practice:** Read the official entries and explain the differences between their descriptions using your own words. Focus on evidence classification and defensive implications.

---

© 2026 GhostParticle404.
