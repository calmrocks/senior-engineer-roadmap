# AI Roles for Senior Engineers

## Overview

A new family of engineering roles has formed around LLMs — and almost no structured interview prep exists for them. This section maps the roles, how their loops differ from a classic senior loop, and exactly what to prepare.

**Who this is for:** senior/staff engineers targeting AI-flavored roles — you don't need an ML PhD for most of these. Strong product engineering plus applied-LLM fluency is the actual bar.

Legend: 🟢 core · 🟡 stretch · ⚪ skip

---

## The role landscape

| Role | What you build | Who employs | Loop shape | Comp notes |
|---|---|---|---|---|
| **[AI Engineer](ai-engineer.md)** | LLM-powered product features: RAG, agents, evals, prompt pipelines | AI labs, startups, increasingly every product company | Practical coding (often AI-assisted) + AI system design + evals + BQ | Typically mapped to standard SWE bands; hot startups may pay above band |
| **[Forward Deployed Engineer](forward-deployed-engineer.md)** | Custom AI solutions embedded with a customer, on their data and constraints | Palantir (originated it), OpenAI, Anthropic, Scale, and a growing list | Practical build rounds + ambiguous customer-shaped design + heavy behavioral | Often SWE-comparable base; some orgs add variable/field components |
| **ML Platform / Infra Engineer** | Training/serving infrastructure: GPU clusters, inference platforms, feature and data pipelines | AI labs, big tech, ML-heavy scale-ups | Classic senior loop + deep infra design (LLM serving, distributed training) | Standard senior/staff SWE bands; infra depth commands staff scope |
| **Research Engineer (adjacent)** | Experiment infrastructure, training code, model tooling alongside researchers | AI labs, research-heavy orgs | Strong coding bar + ML fundamentals + research-taste discussion | Lab comp can exceed big-tech bands; bar is correspondingly high |

**Dedicated pages exist for the first two** — they're the highest-volume, lowest-resource roles. ML Platform maps closely to the existing [System Design Roadmap](../system-design/README.md) (see [§7 AI/ML Systems](../system-design/README.md#7-ai--ml-systems)); Research Engineer loops are lab-specific and lean on ML fundamentals beyond this repo's scope.

---

## Which role fits you?

| If you… | Look at |
|---|---|
| Love shipping product features and have (or want) LLM API experience | [AI Engineer](ai-engineer.md) |
| Want ownership of customer outcomes, thrive in ambiguity, don't mind travel | [Forward Deployed Engineer](forward-deployed-engineer.md) |
| Are an infra/backend engineer who wants GPUs and scale, not prompts | ML Platform / Infra — prep via [§7 AI/ML Systems](../system-design/README.md#7-ai--ml-systems) |
| Have strong ML fundamentals and want to work next to researchers | Research Engineer — lab-specific loops, heavy coding + ML depth |

**Do you need an ML background?** For AI Engineer and FDE: no — applied-LLM fluency (RAG, evals, cost/latency reasoning) plus a strong senior SWE foundation is the bar at most companies. ML Platform expects deep infra, not ML theory. Research Engineer is the exception: real ML fundamentals are tested.

---

## How these loops differ from a classic senior loop

| Dimension | Classic senior loop | AI-role loop |
|---|---|---|
| **Coding** | LeetCode-style algorithms | Increasingly practical: build a small pipeline, integrate an API, debug real-ish code — sometimes with AI tools allowed or expected |
| **System design** | Distributed systems staples | AI/ML system design is mandatory, not optional: RAG, LLM serving, agent orchestration |
| **Evals & quality** | Not a round | Emerging as its own round or a heavy design segment — how do you know the LLM feature works? |
| **Behavioral** | Ownership, conflict, influence | Same, plus (for FDE) product sense, customer conflict, and thriving in ambiguity |
| **Domain knowledge** | Nice to have | Expected: context windows, embeddings, hallucination mitigation, cost/latency tradeoffs |

**The big shift:** classic loops test whether you can build *reliable* systems. AI loops also test whether you can build reliable systems *on top of an unreliable component* — the model. Interviewers probe how you handle non-determinism, quality measurement, and cost.

---

## What to prepare (all AI roles)

| Prep item | mid | senior | staff |
|---|---|---|---|
| RAG pipeline design (chunking, embedding, retrieval, reranking) | 🟡 | 🟢 | 🟢 |
| LLM serving fundamentals (batching, KV cache, streaming, cost/latency) | 🟡 | 🟢 | 🟢 |
| Agent orchestration (tool use, planning loops, failure handling) | ⚪ | 🟡 | 🟢 |
| Eval design (golden sets, LLM-as-judge, regression detection) | 🟡 | 🟢 | 🟢 |
| Practical coding with LLM APIs (prompting, structured output, retries) | 🟢 | 🟢 | 🟢 |
| Classic system design foundation | 🟢 | 🟢 | 🟢 |

Don't skip the classic foundation — AI-role loops still include standard rounds, and the [Senior Interview Roadmap](../roadmaps/senior-interview-roadmap.md) covers those. Fold AI topics into the [12-week plan](../interview-plan/12-week.md) by swapping 2–3 of the later system design weeks for the AI/ML category.

---

## Reference shelf

Short references for the prep items above, all on calm.rocks.

| Topic | What it covers | Link |
|---|---|---|
| **Evals mindset** | One-variable comparisons, gates, turning failures into tests | [Read →](https://calm.rocks/resources/prepare-interview/ai-engineering/evals-framework/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) |
| **Golden sets** | What to pin, which cases to cover, metrics, regression use | [Read →](https://calm.rocks/resources/prepare-interview/ai-engineering/golden-sets/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) |
| **LLM-as-judge** | Judge prompts, rubric anchoring, calibration against humans | [Read →](https://calm.rocks/resources/prepare-interview/ai-engineering/llm-as-judge/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) |
| **Fine-tune vs RAG vs prompt** | The order of levers and what each costs | [Read →](https://calm.rocks/resources/prepare-interview/ai-engineering/fine-tune-vs-rag-vs-prompt/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) |
| **Harness engineering** | Context, tools, verification loops, budgets, MCP and Skills | [Read →](https://calm.rocks/resources/prepare-interview/ai-engineering/harness-engineering/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) |
| **Inference & KV cache** | Prefill vs decode, batching, prefix caching, quantization | [Read →](https://calm.rocks/resources/prepare-interview/ai-engineering/inference-performance-kv-cache/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) |
| **GPU capacity math** | Model fit, decode speed, cards per load | [Read →](https://calm.rocks/resources/prepare-interview/ai-engineering/gpu-capacity-math/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) |
| **Prompt injection & trust boundary** | Direct and indirect injection, PII, excessive agency | [Read →](https://calm.rocks/resources/prepare-interview/ai-engineering/prompt-injection-and-trust-boundary/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) |
| **Best practices & anti-patterns** | Do/don't sheet across the applied-LLM stack | [Read →](https://calm.rocks/resources/prepare-interview/ai-engineering/llm-best-practices-anti-patterns/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) |
| **Scoping a customer AI ask** | Discovery, eval-first metrics, the scoping doc | [Read →](https://calm.rocks/resources/prepare-interview/ai-engineering/scoping-customer-ai-asks/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) |

---

## Role pages

- **[AI Engineer →](ai-engineer.md)** — the product engineer building on LLMs: loop breakdown, round-by-round prep, failure modes, checklist
- **[Forward Deployed Engineer →](forward-deployed-engineer.md)** — the customer-embedded builder: how it differs from SA/consulting, who thrives, what the loop actually tests

---

## Learn more

- **RAG design:** [RAG System Walkthrough →](https://calm.rocks/resources/prepare-interview/system-design/rag-system-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) — calm.rocks
- **Serving design:** [LLM Serving Walkthrough →](https://calm.rocks/resources/prepare-interview/system-design/llm-serving-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) — calm.rocks
- **AI-native coding rounds:** [AI-Native Coding Interview →](https://calm.rocks/resources/prepare-interview/coding/ai-native-coding-interview/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) — calm.rocks
- **1:1 guidance on role targeting:** [Advisory →](https://calm.rocks/advisory?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) — calm.rocks
