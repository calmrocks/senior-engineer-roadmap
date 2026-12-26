# Behavioral (BQ) Interview Guide

## Overview

BQ is the most under-prepared round at senior+ — and at many companies it's where your **level is actually decided**. A strong system design round with weak BQ stories is a classic down-level: the committee sees senior-level technical work and mid-level scope, and offers the lower level.

Treat stories as **prepared assets, not improvisation**. You need 6–8 written, rehearsed stories that cover the archetypes below and carry explicit level signals. This guide gives you the archetypes, the senior/staff signal guide, and a story matrix to fill in.

Where this fits: [Senior Interview Roadmap](../roadmaps/senior-interview-roadmap.md) · [12-week plan](../interview-plan/12-week.md) (draft one story a week from week 3; week 10 is for finishing and mapping them).

---

## The 8 story archetypes

Every BQ question is a variation of one of these. Cover all 8 and you're ready for any phrasing.

| Archetype | What the interviewer is probing | Senior answer | Staff answer |
|---|---|---|---|
| **Ownership beyond scope** | Do you act on problems that aren't assigned to you? | Fixed a problem outside your ticket queue and drove it to done | Identified a gap no one owned, made it an org priority, got it staffed |
| **Conflict with a peer/manager** | Can you disagree productively without escalating or caving? | Addressed the conflict directly, found common ground, preserved the relationship | Reframed the conflict as a misaligned incentive/goal and fixed the underlying structure |
| **Technical disagreement you lost** | Are you committed after decisions, or bitter? Ego check | Argued your case with data, disagreed-and-committed, helped make the chosen path succeed | Same — plus what you learned about *why* you read the situation wrong, and how it changed your future judgment |
| **Failure/mistake with real cost** | Do you own failures honestly and learn systemically? | Owned the mistake, quantified the impact, fixed the immediate cause | Fixed the class of failure — process, tooling, or review change that protects other teams too |
| **Ambiguity (no clear requirements)** | Can you make progress when no one tells you what "done" means? | Defined requirements yourself, validated with stakeholders, shipped | Created clarity for *others* — a framework, doc, or decision that unblocked multiple teams |
| **Cross-team influence without authority** | Can you move people who don't report to you? | Convinced another team to prioritize your dependency through data and relationship-building | Aligned multiple teams around a direction they initially resisted; changed a roadmap you didn't own |
| **Mentoring/growing others** | Do you multiply others or just produce yourself? | Grew a specific engineer measurably (promotion, ownership, skill) | Built a mechanism — onboarding, review culture, guild — that grows engineers without you in the loop |
| **Deadline/pressure tradeoff** | Do you make deliberate tradeoffs under pressure or just work harder? | Cut scope explicitly, communicated the risk, hit the date with a documented plan to pay it back | Renegotiated the constraint itself — changed the date, scope, or success criteria at the org level |

---

## The signal guide: senior vs staff

Interviewers calibrate level from the *shape* of your stories, not the words "senior" or "staff". Know which signals your stories carry.

| Senior signals | Staff signals |
|---|---|
| Owns outcomes, not tasks — "I was responsible for X shipping" | Org-level influence — affected teams beyond your own |
| Drives without being asked; doesn't wait for direction | Changes *how teams work* — processes, standards, mechanisms outlive the project |
| Handles conflict directly and early | Navigates ambiguity others can't — creates clarity where none existed |
| Scope: a feature, a service, a team's deliverable | Scope: a system, a domain, multiple teams' direction |
| Impact measured in team metrics | Connects technical decisions to business outcomes (revenue, cost, risk) |
| Learns from failure personally | Prevents the failure class for the org |

**Down-level check:** if every story in your set fits the left column and you're targeting staff, the committee will offer senior. Fix the story set before the interview, not the delivery.

---

## Story construction

STAR (Situation, Task, Action, Result) is table stakes — everyone at senior+ uses it. The differentiators:

1. **The signal sentence.** One line, early in the story, that names your scope and the stakes. *"I owned the migration for a service handling all payment traffic, across three teams."* Without it, the interviewer has to guess your level — and guesses low.
2. **Quantified outcomes.** Every story ends with a number: latency, revenue, incidents avoided, engineers unblocked, weeks saved. "It went well" is not a result.
3. **A reflection beat.** One sentence on what you'd do differently. It's the most common follow-up — pre-empt it.

### Anti-patterns

- **"We" with no "I"** — the interviewer can't credit you for the team's work; say what *you* did
- **No metrics** — unquantified impact reads as no impact
- **Story too small for the level** — a bug fix is not a staff story, no matter how well told
- **Rehearsed-sounding delivery** — memorize the structure and the numbers, not the sentences
- **Blaming others** — even when accurate, it reads as low ownership; frame around what you controlled

---

## The story matrix

You need 6–8 stories, not 16 — one strong story covers 2–3 archetypes depending on which angle you lead with. Map yours:

| Story | Own beyond scope | Conflict | Disagreement lost | Failure | Ambiguity | Cross-team influence | Mentoring | Deadline tradeoff |
|---|---|---|---|---|---|---|---|---|
| 1. _(title)_ | ✅ | | | | ✅ | ✅ | | |
| 2. _(title)_ | | ✅ | ✅ | | | | | |
| 3. _(title)_ | | | | ✅ | | | | ✅ |
| 4. _(title)_ | | | | | ✅ | | ✅ | |
| 5. _(title)_ | | | | | | ✅ | | |
| 6. _(title)_ | | | | | | | | |

Copy the template, replace the example checkmarks with your own. Rules:

- [ ] Every archetype column has at least one ✅
- [ ] No story carries more than 3 archetypes (it gets diluted)
- [ ] At least 2 stories carry your target-level signals from the table above

---

## Amazon-style note

Some companies — Amazon most explicitly — map BQ to a fixed set of **leadership principles** and expect roughly **2 stories per principle**, probed with deep follow-ups ("tell me more about the data", "what did your manager say"). This doesn't require new stories — the archetypes above cover the principles. It requires **different indexing**: re-map your matrix columns to the company's principles and know which story you'll reach for on each. Do this per company, the week before the loop.

---

## Prep checklist

- [ ] 6–8 stories written down (bullets per STAR section, not scripts)
- [ ] Each story mapped to archetypes in the matrix — all 8 columns covered
- [ ] Each story has a signal sentence naming scope and stakes
- [ ] Each story has a quantified outcome
- [ ] Each story told **out loud** in under 3 minutes
- [ ] Follow-up depth: for each story you can answer "what would you do differently?"
- [ ] Story set audited against the signal guide for your target level

---

## Learn more

- **Roadmap context:** [Senior Interview Roadmap](../roadmaps/senior-interview-roadmap.md) — where BQ sits in the full loop
- **Week-by-week plan:** [12-Week Plan](../interview-plan/12-week.md) — one story a week from week 3, finished in week 10
- **What each story should show:** [Behavioral Framework for Senior+ →](https://calm.rocks/resources/prepare-interview/behavioral/behavioral-framework/?utm_source=github&utm_medium=repo&utm_campaign=behavioral) — calm.rocks
- **Leading without managing:** [Structuring Leadership Stories →](https://calm.rocks/resources/prepare-interview/behavioral/leadership-stories/?utm_source=github&utm_medium=repo&utm_campaign=behavioral) — calm.rocks
- **Meta loops:** [Meta Signals Decoded →](https://calm.rocks/resources/prepare-interview/behavioral/meta-signals-decoded/?utm_source=github&utm_medium=repo&utm_campaign=behavioral) — calm.rocks
- **Project-management round:** [Project Management Interview for Engineers →](https://calm.rocks/resources/prepare-interview/behavioral/project-management-interview/?utm_source=github&utm_medium=repo&utm_campaign=behavioral) — calm.rocks
- **Pacing the loop:** [Interview Energy Management](https://calm.rocks/resources/prepare-interview/interview-energy-management/?utm_source=github&utm_medium=repo&utm_campaign=behavioral) — calm.rocks
- **Mock BQ with feedback:** [Advisory / cohort program](https://calm.rocks/advisory?utm_source=github&utm_medium=repo&utm_campaign=behavioral) — calm.rocks
