# Forward Deployed Engineer (FDE)

## Overview

**FDE = a real engineer embedded with a customer, shipping working AI solutions on their data, their infra, their timeline.** Palantir originated the role; OpenAI, Anthropic, Scale, and a growing list of AI companies now hire FDEs heavily, because turning a model API into customer value takes engineering on-site (or at least deep in the customer's context).

You write production code. You also sit in customer meetings, scope ambiguous problems, and own outcomes — not tickets. It's one of the fastest-growing AI roles and one of the least understood.

Legend: 🟢 core · 🟡 stretch · ⚪ skip

---

## FDE vs. adjacent roles

| Dimension | FDE | Solutions Architect | Consultant |
|---|---|---|---|
| **Writes production code** | 🟢 Daily — it's the job | 🟡 Demos, POCs, reference code | 🟡 Varies; often slides > code |
| **Owns a shipped outcome** | 🟢 Yes — "it works in prod" is the bar | ⚪ Advises; customer's team ships | 🟡 Deliverable-owned, not system-owned |
| **Customer-facing** | 🟢 Embedded, weeks–months per customer | 🟢 Broad, many accounts, shallower each | 🟢 Engagement-based |
| **Tied to one product/platform** | 🟢 Deep expert in employer's stack | 🟢 Yes | ⚪ Usually vendor-neutral |
| **Feeds product roadmap** | 🟢 Field pain becomes product features | 🟡 Sometimes | ⚪ Rarely |

**One-liner:** an SA tells the customer how to build it; a consultant writes the plan; an FDE builds it.

---

## The loop shape

FDE loops blend a senior SWE loop with heavy behavioral/situational screening. Common rounds:

| Round | What's tested | Notes |
|---|---|---|
| **Practical build** | Ship something small end-to-end: wire an LLM into a workflow, build against a messy dataset or API | Judged on working > elegant; scoping and pragmatism are the signal |
| **Coding** | Standard DS&A, usually medium | Bar is real but rarely the deciding round |
| **System design (customer-shaped)** | Deliberately ambiguous prompt: "A bank wants to use LLMs on its documents — design it." Vague requirements, compliance constraints, legacy systems | Requirement extraction IS the test — interviewers play a customer who doesn't know what they want |
| **Behavioral / situational (heavy)** | Customer conflict, ambiguity, ownership, delivering bad news, scope creep, unblocking yourself with no support | Often 2+ rounds; many loops weight this as heavily as technical |
| **Case / product sense** (some loops) | "Is this customer problem actually solvable with our product? What would you build first?" | Tests judgment about value, not just feasibility |

---

## What to prepare

### Technical

| Prep item | senior | staff |
|---|---|---|
| End-to-end LLM integration skills (APIs, RAG, structured output, evals) — see [AI Engineer prep](ai-engineer.md) | 🟢 | 🟢 |
| Rapid prototyping: get something working against an unfamiliar API/dataset in an hour | 🟢 | 🟢 |
| Enterprise realities: SSO, VPCs, data residency, on-prem constraints, security review survival | 🟡 | 🟢 |
| Classic system design fluency ([checklist](../checklists/system-design.md)) | 🟢 | 🟢 |
| Data wrangling: messy CSVs, legacy schemas, undocumented APIs | 🟢 | 🟢 |

### The ambiguous design round

- Practice designs where you must **interrogate the prompt first**: budget, data sensitivity, existing systems, who the users are, what "success" means to the customer.
- Anchor on business value: "what's the smallest thing that proves value in 2 weeks?" beats a grand architecture.
- Name constraints a real customer would have (compliance, procurement, legacy integration) before the interviewer does.
- Work through [Scoping a Vague Customer AI Ask →](https://calm.rocks/resources/prepare-interview/ai-engineering/scoping-customer-ai-asks/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) — discovery questions, eval-first metrics, and the scoping doc.
- The AI/ML design set still applies — [RAG](https://calm.rocks/resources/prepare-interview/system-design/rag-system-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) and [agent orchestration](https://calm.rocks/resources/prepare-interview/system-design/agent-orchestration-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) prompts are natural FDE material.

### Behavioral / situational (do not under-prepare this)

Prepare stories for each — real ones, with outcomes:

- [ ] A customer (or stakeholder) demanded something wrong/impossible — how you handled it
- [ ] Delivering bad news: slipped timeline, a demo that failed, a feature that can't exist
- [ ] Shipping with almost no requirements — how you scoped and sequenced
- [ ] Scope creep you contained (or should have)
- [ ] Being the only engineer in the room — decisions without backup
- [ ] Turning field feedback into a product or process change

Map each to standard senior signals (ownership, conflict, influence) using the [Senior Interview Roadmap](../roadmaps/senior-interview-roadmap.md).

---

## Who thrives / who hates it

| Thrives | Hates it |
|---|---|
| Energized by ambiguity and blank-page problems | Wants a groomed backlog and clear specs |
| Enjoys customers — even difficult ones | Drained by meetings and stakeholder management |
| Pragmatic: ships the 80% solution, iterates | Perfectionist about architecture and code polish |
| Fine with travel / on-site stints (varies by company — ask!) | Needs routine and home base |
| Wants ownership of an outcome, end to end | Prefers deep focus on one system for years |
| Comfortable being the face of the company under pressure | Anxious when a demo breaks in front of a VP |

**Ask in your interviews:** actual travel expectations, on-site vs. remote embed, how long a typical customer engagement lasts, and how field work maps to promotion. These vary widely between companies and even teams.

---

## Level expectations

| Level | Signal |
|---|---|
| **senior** | Owns one customer engagement end-to-end; scopes ambiguous asks into a plan; ships working solutions; handles difficult conversations without escalating everything |
| **staff** | Runs the hardest/largest accounts; sets patterns other FDEs reuse; influences product roadmap from field evidence; de-risks deals — knows when to say "we shouldn't build this" |

---

## Learn more

- **LLM serving design (common FDE deep-dive):** [LLM Serving Walkthrough →](https://calm.rocks/resources/prepare-interview/system-design/llm-serving-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) — calm.rocks
- **All AI references:** [Reference shelf](README.md#reference-shelf) — this repo
- **Tradeoff vocabulary for ambiguous rounds:** [System Design Tradeoffs →](https://calm.rocks/resources/prepare-interview/system-design/system-design-tradeoffs/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) — calm.rocks
- **1:1 role targeting and loop prep:** [Advisory →](https://calm.rocks/advisory?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) — calm.rocks
