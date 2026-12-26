# System Design Interview Checklist

## Overview

Use this checklist to structure every system design practice session and real interview. A strong answer covers all sections below in 45 minutes.

---

## The 45-minute structure

| Phase | Time | What to do |
|---|---|---|
| Clarify | 5 min | Requirements, constraints, scale, SLAs |
| Estimate | 3 min | QPS, storage, bandwidth — derive the architecture |
| API design | 5 min | External interfaces; name the contract |
| Data model | 5 min | Schema; storage choice; why |
| High-level design | 10 min | Components + data flow diagram |
| Deep dive | 12 min | 1–2 components in detail; failure modes |
| Wrap up | 5 min | Summary; what you'd do differently; what you deferred |

---

## Clarification checklist (do this before drawing anything)

- [ ] What exactly are we counting / storing / serving?
- [ ] What is the scale? (QPS, users, data volume)
- [ ] What is the freshness / latency SLA?
- [ ] Exact or approximate? Read-heavy or write-heavy?
- [ ] Global or regional? Any segmentation?
- [ ] What can we simplify or defer?

---

## Estimation checklist

- [ ] Calculated peak QPS (read and write separately)
- [ ] Estimated storage per day / per year
- [ ] Estimated bandwidth
- [ ] Named the bottleneck that the estimate reveals

---

## Design quality checklist

- [ ] Named the primary tradeoff driving every major decision
- [ ] Justified storage choice (SQL / NoSQL / blob / in-memory)
- [ ] Addressed the sliding window / time-based query if relevant
- [ ] Addressed consistency model and why
- [ ] Addressed partitioning strategy and hot keys
- [ ] Addressed caching layer and invalidation
- [ ] Named at least 3 failure modes and how the system degrades

---

## Senior signal checklist (did you do these unprompted?)

- [ ] Drove the requirements phase without being asked
- [ ] Named tradeoffs before the interviewer asked
- [ ] Proposed the deep dive yourself
- [ ] Identified a non-obvious failure mode
- [ ] Said explicitly what you're deferring and why

---

## Staff signal checklist

- [ ] Surfaced a requirement the question left implicit
- [ ] Connected a design decision to a business / product constraint
- [ ] Reasoned about how the system needs to evolve over 1–2 years
- [ ] Named an irreversible architectural choice and its long-term implications

---

## Learn more

- **Common decisions:** [System Design Decisions →](https://calm.rocks/resources/prepare-interview/system-design/concepts/system-design-decisions/?utm_source=github&utm_medium=repo&utm_campaign=sd-checklist)
- **Patterns + tradeoffs framework:** [System Design Framework →](https://calm.rocks/resources/prepare-interview/system-design/system-design-framework/?utm_source=github&utm_medium=repo&utm_campaign=sd-checklist)
- **Tradeoff framework:** [Thinking About Tradeoffs →](https://calm.rocks/resources/prepare-interview/system-design/system-design-tradeoffs/?utm_source=github&utm_medium=repo&utm_campaign=sd-checklist)
- **Day-before review:** [Last-Minute Checklist →](https://calm.rocks/resources/prepare-interview/system-design/last-minute-review-checklist/?utm_source=github&utm_medium=repo&utm_campaign=sd-checklist)
