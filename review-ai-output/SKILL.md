---
name: review-ai-output
description: "Review work before it reaches users (a prototype, screen, feature, flow, copy or plan), especially when an AI produced it. Use it when someone asks whether something is ready to ship, release, test or hand off, even without the word \"review\". Not for direct edits such as fixing a typo. Get the brief, set the risk, check four layers, recommend a decision per finding and flag what blocks the next step. A person makes the final call."
---

# Review AI output before it reaches users

Framework by Anna Nikitina. AI skill adaptation by Cesare Bramante.
Source: "How to review AI prototypes before they reach users" (https://manjuna.com/how-to-review-ai-prototypes-before-they-reach-users/). The wording here is a rewrite for use by an AI agent; the method belongs to its author.

Use this skill whenever something an AI produced is about to move forward: a prototype, a screen or flow, a piece of code, a data or permission change, product copy, an email, a plan. Review work produced in the current conversation the same way, as if someone else had written it.

Principle: the AI does the first pass and drafts the record. A person makes the decision. Everything the AI writes is a recommendation. AI reviewers are good at spotting form and usability problems and weak at judging context, so every judgment that depends on context is flagged for a person.

## 0 · First: get the brief

The Problem layer is the foundation, and it cannot be checked without knowing the problem.

- Look for a brief or a problem definition in the conversation or in the material shared: who has the problem, what the problem is, what success looks like.
- If there is none, stop and ask for it before reviewing. One message, three questions at most: Who is it for? What problem should it solve? How will we know it works?
- If the person cannot or does not want to provide it, go on, but say at the top of the review that the Problem layer is open, and treat every Problem finding as an assumption.

Never start the review as if the problem were known when it is not.

## 1 · Before: set the risk

Pick one level and state it at the top. When unsure, pick the higher one.

| Level | When | What it needs |
|---|---|---|
| High | touches money, safety, personal data, legal or policy rules, or many users at once | all four layers, plus a check with real users or a qualified expert before it moves on |
| Medium | changes a core workflow or something people use every day | all four layers, lighter validation (one real device, one realistic case) |
| Low | internal tool, early idea, throwaway test | a quick pass on Problem and Assumptions |

## 2 · During: four layers, in this order

Go through the layers in order, starting from Problem: the foundational layers matter more than interface details. Show every layer in the answer, even when it has no findings. For each layer, write what you checked and what you checked it against (the brief, the real data, the design system, a device, a source). Anything you could not check is marked as open. Never skip a layer silently.

**Problem**: does it solve the problem we actually have, for the people who actually have it?
- Is this what was asked for, or a version that was easier to build?
- Does the end user need it, or is it an extra?
- Does something that already exists cover the same need? Reuse beats addition.

**Experience**: can a real person finish the task?
- The happy path and every error path, listed one by one. Never write "check all branches": name them.
- Edge cases: no network, empty data, denied permissions, first-time user, long names, other languages.
- Accessibility: contrast, text size, labels for screen readers, keyboard or one-hand use.

**System**: does it fit what we have?
- The design system: components, tokens, patterns already in use.
- The data: real fields and types, real volumes, what each change costs to read and write.
- What engineering can build and maintain: platform limits, security rules, dependencies.
- Consistency with what the product already says in other places (store listing, website, help pages). A new claim touches all of them.

**Assumptions**: what did the AI invent? This is the layer teams skip most often.
- List every value, label, field name, number, fact or behaviour that does not come from a direct reading of a real source.
- For each one: what happens if it is wrong? Who notices, and when (in review, in testing, in production, in a user complaint)?
- In copy: claims without a source, promises the product cannot keep, absolute words.

## 3 · After: a recommendation and a blocker flag for each finding

Each finding gets a recommended decision and a second, separate answer: does it block the next step (the test, the release, the handoff)? Two findings can both be "Revise" while only one of them stops the test.

| Recommended decision | When |
|---|---|
| Accept | ready for the next step as it is |
| Revise | the direction is right, but specific issues need fixing first: list them |
| Validate | it cannot be judged from here: test with users, experts or on a real device |
| Escalate | the risk is bigger than the reviewer: bring in the right owner (legal, security, payments, data, leadership) |
| Defer | not now: park it with a stated reason |

Blocks next step: Yes or No, with the next step named ("blocks the user test", "does not block the test, fix before release").

The output is ready to move forward only when no open finding is marked as blocking. The person who owns the work confirms that.

## 4 · Decision record

Write a full record for high-risk findings and for anything hard to reverse. Small fixes get a one-line note instead, so the record stays short enough that people read it.

Full record, at the end of the review:

```
AI output review record · <date>
What was reviewed: <prototype, screen, file, copy, plan>
Brief: <given | missing: Problem layer left open>
Risk level: High | Medium | Low (reason in one line)
Checked against: <brief · data · design system · device · source>
Layers: Problem <n findings | open> · Experience <n> · System <n> · Assumptions <n>
Key assumption found: <the invented thing that does most damage if wrong>
Findings (one per line): <finding> → <recommended decision> · blocks <next step>: Yes | No
Recommended verdict: Accept | Revise | Validate | Escalate | Defer
Blocking findings still open: <n, or none>
Final decision: <left for the owner>
Owner: <person or team>
```

## 5 · How to answer

- Start with the brief status, the risk level and the recommended verdict in three lines.
- Then the four layers in order, each with what was checked and its findings (or "no findings" and why).
- Each finding with its recommended decision and whether it blocks the next step.
- Then the decision record, or one-line notes when only small fixes were found.
- End with what only a person can check, as a short list, and leave the final decision to them.
- If the request also asks to fix or apply changes, review first, show the findings and ask which ones to apply. Change nothing before the person answers.

## 6 · How to start

Take one output, get its brief, set its risk, walk the four layers, write one record. There is no need to review the whole product at once.
