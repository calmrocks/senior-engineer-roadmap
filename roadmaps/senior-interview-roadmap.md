# Senior Engineer Interview Roadmap

## Overview

A complete senior (L5/E5) interview loop typically has 4–6 rounds across 3–4 distinct types. This roadmap maps each round, what's tested, and how the bar scales from mid to senior to staff.

---

## The rounds

| Round | What's tested | mid | senior | staff |
|---|---|---|---|---|
| **Coding** | Data structures, algorithms, problem solving | LeetCode medium | Medium/hard; clean code; edge cases | Hard; design choices; tradeoffs at the seam of coding + design |
| **System Design** | Architecture, scalability, tradeoffs | Guided; standard components | Drive unprompted; deep dive; failure modes | Product contract; operational risk; org/business constraints |
| **Behavioral (BQ)** | Leadership, impact, collaboration | Basic STAR stories | Scope and ownership signals; conflict resolution | Cross-org influence; staff-level ownership; ambiguity |
| **OO / Low-Level Design** | Class design, patterns, extensibility | Common patterns | Extensibility; single-responsibility; testability | Rarely tested at staff; design philosophy matters |

Some companies add a domain-specific round (ML fundamentals, SRE/systems, security) for relevant roles.

---

## What changes at each level

### mid → senior
- Drives the discussion instead of responding to prompts
- Names tradeoffs before being asked
- Writes production-quality code (error handling, edge cases, clean API)
- Identifies failure modes in their own design

### senior → staff
- Surfaces requirements the question left implicit
- Connects the design to business constraints, not just technical problems
- Recognizes what the system needs to look like in 2 years, not just now
- Demonstrates cross-team/org influence in BQ stories

---

## What to prepare, by priority

### 1. System Design (highest weight at senior+)
- Learn the [Core Concepts](../system-design/concepts.md) first
- Work through the [System Design Roadmap](../system-design/README.md) by category
- Practice 1–2 designs per week, full 45-min sessions

### 2. Coding
- Pattern recognition over problem memorization
- Aim for medium fluency; hard problem awareness
- Know time/space complexity for everything you write
- Follow the [Coding Roadmap](../coding/README.md) — pattern taxonomy with level tags; see also [AI-native rounds](../coding/ai-native-rounds.md) since many loops now include an AI-assisted round
- Working list: [70 LeetCode problems by pattern →](https://calm.rocks/resources/prepare-interview/coding/leetcode-faang/?utm_source=github&utm_medium=repo&utm_campaign=roadmap)

### 3. Behavioral (BQ)
- Prepare 6–8 core stories covering: ownership, conflict, influence, failure, ambiguity, cross-team
- Map each story to the level signal you want to show
- Follow the [Behavioral Guide](../behavioral/README.md) — story archetypes and the senior/staff signal guide
- Deciding what each story should show: [Behavioral Framework →](https://calm.rocks/resources/prepare-interview/behavioral/behavioral-framework/?utm_source=github&utm_medium=repo&utm_campaign=roadmap)

### 4. OO / Low-Level Design
- Know the top 5 design patterns (Strategy, Observer, Factory, Decorator, Command)
- Practice 2–3 classic OO problems (parking lot, elevator, chess)
- Less weight at senior; low weight at staff
- [OO Design Framework →](https://calm.rocks/resources/prepare-interview/object-oriented/oo-design-framework/?utm_source=github&utm_medium=repo&utm_campaign=roadmap)
- Amazon tests this inside a coding round: [Logical & Maintainable →](https://calm.rocks/resources/prepare-interview/coding/amazon-logical-maintainable/?utm_source=github&utm_medium=repo&utm_campaign=roadmap)

---

## Timeline guidance

| Time to interview | Focus |
|---|---|
| 12+ weeks | Full plan — all rounds, no shortcuts. See [12-week plan](../interview-plan/12-week.md) |
| 6–8 weeks | System design (priority) + coding refresh + BQ stories |
| 3–4 weeks | System design checklist + top 20 coding patterns + BQ stories |
| 1–2 weeks | [Last-minute review checklist](https://calm.rocks/resources/prepare-interview/system-design/last-minute-review-checklist/?utm_source=github&utm_medium=repo&utm_campaign=roadmap) + BQ stories only |

---

## Learn more

- **Full guide:** [Senior Backend Interview Prep Plan](https://calm.rocks/resources/prepare-interview/prep-plans/prep-plan-senior-backend/?utm_source=github&utm_medium=repo&utm_campaign=roadmap) — calm.rocks
- **Managing the loop:** [Interview Energy Management](https://calm.rocks/resources/prepare-interview/interview-energy-management/?utm_source=github&utm_medium=repo&utm_campaign=roadmap) — calm.rocks
