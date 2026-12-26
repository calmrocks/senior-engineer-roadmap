# AI-Native Coding Rounds

## Overview

A growing number of companies, big tech included, run coding rounds where an AI assistant is permitted — or required. Some let you bring your own IDE (Copilot, Cursor, Claude); others provide a sandboxed assistant inside their interview platform. The problems are bigger and more realistic because the assistant handles boilerplate; the evaluation shifts from writing code to **directing and auditing** it.

**Know which loop you're walking into.** As a general pattern:

| Loop type | Who tends to run it | AI assistant policy |
|---|---|---|
| Classic algorithmic | Still common in FAANG-style loops, often alongside an AI-assisted round | Usually banned; bare shared editor |
| AI-assisted, company sandbox | Big tech — candidates report these at Meta, Stripe, and Amazon ([August 2026 digest](../digests/2026-08.md)) | Assistant provided in the platform; may be told not to emit full solutions |
| AI-permitted, your own IDE | Progressive startups, scale-ups | Allowed, evaluated on how you use it |
| AI-required | AI-native companies, AI-tooling teams | Expected; not using it is itself a negative signal |

Policies vary by company and change fast — **ask your recruiter directly** what tools are allowed before the round. Prepping only classic-style for an AI-native loop (or vice versa) is a common and avoidable mistake. See [../ai-roles/](../ai-roles/) for the broader AI-role interview landscape.

---

## How the evaluation signal shifts

| Classic round tests | AI-native round tests |
|---|---|
| Syntax and API recall | Problem decomposition — breaking work into promptable, verifiable chunks |
| Writing the algorithm | Reviewing AI output — spotting the subtle bug in plausible-looking code |
| Getting to a working answer | Test coverage — proving the answer works, not assuming it |
| Speed of typing | Judgment — knowing when the AI is wrong, and when to write it yourself |

The interviewer is watching **how you work**, not just what you produce: what you delegate vs. keep, how you verify, and whether you catch the assistant's mistakes.

---

## What to practice

Classic drills don't transfer directly. Practice working **with** an assistant on realistic tasks:

- **Feature in an unfamiliar codebase** — clone a mid-size open-source repo, pick an open issue, implement it with the assistant. Practice orienting fast: ask the AI to map the architecture, then verify its map yourself.
- **PR review** — take an open pull request, judge whether it should merge, and defend the call. Reviewing or repairing real code is the most commonly reported AI-round task.
- **Debugging** — take a failing test or reported bug and drive the assistant through hypothesis → instrumentation → fix. Don't accept the first proposed fix; make it prove the root cause.
- **Refactoring** — have the assistant restructure a module, then review the diff line by line as if it were a teammate's PR.
- **Prompting skills** — give context (constraints, style, edge cases) up front; ask for a plan before code on anything non-trivial; iterate in small verifiable steps.
- **Auditing skills** — for every generated block: does it handle the edge cases you'd test? Does it match the codebase's conventions? Would you approve this PR?

Time-box these sessions like real rounds (60–90 minutes) and narrate your reasoning out loud — communication is still a core signal.

---

## Preparation checklist

- [ ] Asked the recruiter which tools are allowed / expected
- [ ] IDE + assistant set up, authenticated, and tested on the machine you'll interview with
- [ ] Practiced 3+ timed sessions on realistic tasks (feature, debug, refactor)
- [ ] Have a default workflow: understand → plan → delegate → verify → test
- [ ] Comfortable writing tests first and running them frequently
- [ ] Can articulate *why* you accepted or rejected each AI suggestion
- [ ] Fallback ready: can still code fluently if the tool fails mid-interview

## Common failure modes

| Failure mode | What it looks like | Fix |
|---|---|---|
| Over-trusting output | Accepting plausible code without reading it; shipping the AI's subtle bug | Review every block; run tests before moving on |
| Letting the AI drive | Prompting aimlessly, following whatever it suggests, losing the plan | You own the plan; the AI executes steps of it |
| Not testing | Demo-ing happy path only; no edge-case coverage | Write or generate tests early; treat green tests as the definition of done |
| Prompt thrashing | Ten vague re-prompts instead of one specific one | Include constraints, context, and expected behavior in the first prompt |
| Silent workflow | Typing prompts in silence; interviewer can't see your judgment | Narrate: what you're delegating, what you're checking, and why |

---

## Level expectations

| Level | Signal in an AI-native round |
|---|---|
| **mid** | Uses the assistant productively; verifies output when prompted; completes the task with some guidance |
| **senior** | Owns the plan; decomposes cleanly; catches AI mistakes unprompted; tests as a habit; explains accept/reject decisions |
| **staff** | Everything at senior, plus system-level judgment: where AI-generated code is safe vs. risky in this codebase, what review/test structure keeps the workflow correct at team scale |

---

## Learn more

- **Full guide:** [The AI-Native Coding Interview →](https://calm.rocks/resources/prepare-interview/coding/ai-native-coding-interview/?utm_source=github&utm_medium=repo&utm_campaign=coding) — calm.rocks
- **Classic-round prep:** [Coding Roadmap](README.md) — this repo
- **Where this fits in the loop:** [Senior Interview Roadmap](../roadmaps/senior-interview-roadmap.md) — this repo
