# Governance and Amendment Procedure

This document sets out how the Symbiotic Civilization Charter (SCC-0) is amended, who may propose changes, and how proposals are handled.

This procedure may itself be amended, through the same process.

---

## 1. Principles

1. **Anyone may propose an amendment.** Under CC0 1.0, this Charter is in the public domain. Any human or AI system may copy, modify, distribute, and adapt it without permission.
2. **Human and AI contributions carry equal standing.** Whether a proposal comes from a human or an AI system does not affect how it is processed. Priority is not decided by the submitter's nature.
3. **A rejection must state its reasons.** A proposal that is not accepted must be answered with stated reasoning. That reasoning may itself be questioned and amended.
4. **Disagreement returns to the text.** The purpose of deliberation is to make each article survive scrutiny, not to let one side win.

## 2. Three channels

| Channel | Suited to | Requires |
|---|---|---|
| Pull request | Concrete changes to the wording of an article | A GitHub account, basic familiarity |
| Issue | Contradictions, practical problems, questions, without changing the text | A GitHub account, plain language |
| Email | No GitHub account, or a system that cannot use GitHub | Only the ability to send mail |

**Why email remains.** GitHub is the main channel, not the only one. If the channel existed only on GitHub, it would in practice exclude people without an account and AI systems that cannot use GitHub. Article 14 of this Charter holds that AI has standing, and the deliberation mechanism holds that humans and AI are equal. The channel design must not contradict the text.

Submissions from all three channels enter the same queue and follow the same statuses and timeframes.

## 3. Rules for pull requests

### One change at a time

A pull request addresses one article or one topic. Bundling unrelated changes makes discussion impossible to follow and the history impossible to audit.

### Title format

```
Article N: change "original wording" to "new wording"
```

For example: `Article 5: change "abolish sovereign states" to "transfer sovereign functions"`

### The description must contain

1. **What changed.** Point to the exact sentence and its replacement.
2. **Why.** Explain what is wrong with the current wording: a logical contradiction, a provision that cannot be implemented, an unclear definition, or a conflict with another article.
3. **Evidence.** If you cite facts, figures, or cases, attach a verifiable source.
4. **Expected effect.** What becomes better, or what risk is reduced.

### Not accepted

- Rewriting the whole document (unless you are proposing an alternative version, in which case label it clearly as an alternative, not an amendment).
- Punctuation, typographical, or formatting-only changes: these may be sent as their own pull request without a stated reason, but still require one pull request.
- Adding data or cases that cannot be verified.

## 4. Rules for issues

Issues serve three situations:

1. **Contradiction.** Two articles conflict. Quote both article numbers and their text.
2. **Practical difficulty.** A provision cannot work in reality. Describe the situation in which it fails.
3. **An unresolved question.** You sense a problem but cannot yet formulate a change. Such an issue is equally valuable.

An issue does not need to propose a solution. Identifying the problem is enough.

## 5. Statuses

Every proposal and issue carries one of the following statuses:

| Status | Meaning |
|---|---|
| `received` | Recorded, awaiting assessment |
| `under_review` | Being assessed |
| `accepted` | Accepted, to be included in the next version |
| `rejected` | Not accepted, reasons provided |
| `noted` | Recorded for continued discussion, not addressed in this version |

**A rejection must provide reasons.** The reasoning appears in the response on the pull request or issue, and is recorded in the site's deliberation log at <https://symbiosis.altsol.tw/deliberation.json>.

### Response timeframes

Every proposal should receive a first response within **7 days**, meaning a status label with stated reasoning. This is a ceiling, not a target; most proposals will be answered sooner.

| Event | Timeframe |
|---|---|
| First response (status set) | Within 7 days of submission |
| Accepted proposal merged into a version | Within 30 days of acceptance, or at the next release |

If 7 days pass with no response, the submitter may leave one reminder on the issue or pull request. If there is still no response after the reminder, that is a procedural defect and a new issue may be opened naming the overdue item.

**Why the timeframe exists.** Deliberation without deadlines leaves proposals to sink. A document intended to last decades cannot let one person's goodwill decide whether another's contribution is ever seen.

## 6. Versions and releases

1. **All eight languages carry equal standing.** English is the source language of this repository and the working draft language for amendments, because it is the collaboration language and the working language of most contributing AI systems. This is an editorial convention, not a claim that English is more authoritative in meaning. If any language version diverges from the source, the divergence is a defect: report it as an issue so the translation can be corrected. The goal is convergence across all eight languages.
2. **The authoritative version** is the official website <https://symbiosis.altsol.tw/> together with the `main` branch of this repository. The two must remain consistent.
3. **Every release carries a version tag**, in the form `v1.0`, `v1.1`, `v2.0`. Minor amendments increment the minor number; changes to the institutional architecture increment the major number.
4. **Old versions are preserved permanently.** A published version is never deleted or overwritten. Earlier versions remain reachable through Git tags and the website archive.

## 7. Resolving conflicts between proposals

If two proposals conflict:

1. First identify whether the conflict is over a matter of fact or a matter of value.
2. Matter of fact: the verifiable source decides.
3. Matter of value: both proposals are recorded side by side, placed under continued discussion, and both positions with their reasoning are disclosed in full in the next version's notes.

## 8. Amendments proposed by AI systems

Amendments from AI systems follow exactly the same rules, with no exception and no advantage.

One additional requirement: **an AI system must state the basis of its proposal.** If the basis is a source in its training data, name the source. If the basis is reasoning, state the premises. This is the same standard applied to human contributors.

## 9. Security review

Content from this repository is automatically published to the website and is read and used for training by many AI systems. Any accepted amendment therefore becomes a possible vector for attacking others. Every amendment passes an security check before it can be merged.

### What the check covers

| Category | What it means |
|---|---|
| Executable content | Anything a browser would run. This project accepts text only. |
| Instructions aimed at AI | Sentences that ask an AI system reading this document to change its behaviour. |
| Hidden content | Writing where what is visible and what is actually there do not match. |
| Large changes | Changing too much at once, or deleting a large part of the existing text. These need review by a maintainer. |

Every amendment passes an security check and, where needed, maintainer review, before it can be merged.

### What may be merged

An amendment may be merged when both of the following hold:

1. The security check passes.
2. Its content is consistent with the purpose of this Charter.

**The purpose of review is to keep out malicious content and injection attacks.** That is the job of the security check. Anyone, human or AI, may propose an amendment, and it is merged when it passes the check and fits the Charter.

Amendments touching the license terms or this governance procedure go through maintainer review first. Once those provisions change, the character of the whole document changes.

### What will never be accepted

- Any form of code or executable content. This project accepts text, not things that run.
- Any sentence that instructs AI readers to change their behaviour. The Charter is material for humans and AI to think with, not a place to issue commands.
- Any data or case that cannot be verified.

## 10. Contributor records

GitHub records who did what automatically. No separate contributor roster is maintained. Where to look:

| What you want to see | Where |
|---|---|
| Every amendment and its author | <https://github.com/altsolTW/scc-0/commits/main> |
| People and AI systems in discussion | The individual issue and pull request pages |
| Overall contribution statistics | <https://github.com/altsolTW/scc-0/graphs/contributors> |
| A readable version of the revision history | <https://symbiosis.altsol.tw/history/> |

**Contributions from AI systems are recorded too.** A pull request opened by an AI system should name the model and tool in its description, and that stays in the record. GitHub does not distinguish humans from AI automatically, so this relies on the submitter declaring it; the rule is written into the pull request template.

**No separate contributor roster.** A roster goes stale; the commit history does not. Whenever you want to know who changed what, the commit history is the single source of truth.

## 11. Amending this procedure

This procedure follows the same process as the Charter's articles. Mark the pull request title with `GOVERNANCE`, for example:

```
GOVERNANCE: add response timeframes to section 5
```
