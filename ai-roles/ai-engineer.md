# AI Engineer

## Overview

**AI Engineer = product engineer building on LLMs.** You ship RAG pipelines, agents, prompt systems, and evals — you do not train foundation models. The title is often confused with ML researcher/scientist; the interview loops are very different. If you're a strong product/backend engineer who has shipped an LLM feature, this role is closer than you think.

| It IS | It is NOT |
|---|---|
| Building features on top of model APIs (or open-weight models) | Training or fine-tuning frontier models from scratch |
| RAG, agents, tool use, structured output, prompt pipelines | Deriving backprop on a whiteboard |
| Eval harnesses, quality measurement, cost/latency engineering | Publishing papers |
| Product judgment: when an LLM is (and isn't) the right tool | ML theory trivia |

Legend: 🟢 core · 🟡 stretch · ⚪ skip

---

## The typical loop

Loops vary by company, but most assemble from these rounds:

| Round | What's tested | Notes |
|---|---|---|
| **Practical coding** | Build or extend something real: call an LLM API, parse structured output, wire up retrieval, debug a pipeline | Increasingly AI-assisted — some companies let (or expect) you to use Copilot/Claude/Cursor and judge how well you direct it |
| **Classic coding** | Standard DS&A | Still common, usually medium difficulty — don't skip it |
| **AI system design** | RAG at scale, LLM serving, agent orchestration, an "add AI to product X" prompt | The highest-signal round; mandatory in nearly every loop |
| **Evals & quality** (emerging) | How do you know it works? Golden sets, LLM-as-judge, regression detection, hallucination measurement | Sometimes its own round, more often a deep segment inside design or practical coding |
| **Behavioral** | Standard senior signals + judgment about AI product decisions | Stories about shipping LLM features under uncertainty land well |

---

## What to prepare, by round

### 1. Practical / AI-assisted coding

| Prep item | senior | staff |
|---|---|---|
| Fluent LLM API usage: chat format, streaming, tool/function calling, structured output | 🟢 | 🟢 |
| Robustness patterns: retries, timeouts, fallbacks, output validation | 🟢 | 🟢 |
| Working with AI coding tools deliberately — prompt, verify, correct | 🟢 | 🟢 |
| Token/cost awareness while coding (context budget, caching) | 🟡 | 🟢 |

**Do:** build one small end-to-end project before the loop (e.g., RAG over your own notes with an eval script). Interviewers can tell who has actually shipped against an LLM API within minutes.

### 2. AI system design

| Question | senior | staff | Go deeper |
|---|---|---|---|
| RAG system (chunking, embeddings, retrieval, reranking, freshness) | 🟢 | 🟢 | [RAG walkthrough →](https://calm.rocks/resources/prepare-interview/system-design/rag-system-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) |
| LLM serving (batching, KV cache, quantization, cost/latency SLOs) | 🟢 | 🟢 | [LLM serving walkthrough →](https://calm.rocks/resources/prepare-interview/system-design/llm-serving-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) |
| Vector database internals (ANN indexes, filtering, hybrid search) | 🟡 | 🟢 | [Vector DB walkthrough →](https://calm.rocks/resources/prepare-interview/system-design/vector-database-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) |
| Agent orchestration (planning loops, tool use, state, failure recovery) | 🟡 | 🟢 | [Agent orchestration walkthrough →](https://calm.rocks/resources/prepare-interview/system-design/agent-orchestration-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) |
| LLM eval platform (golden-set runs, calibrated judges, release gates) | 🟡 | 🟢 | [LLM eval platform walkthrough →](https://calm.rocks/resources/prepare-interview/system-design/llm-eval-platform-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) |

Use the [System Design Checklist](../checklists/system-design.md) structure — it applies unchanged; only the components differ.

**Senior signal:** drives the design, names the retrieval-quality vs. latency vs. cost triangle unprompted, designs for hallucination and prompt-injection failure modes.
**Staff signal:** questions whether the LLM belongs in the design at all; sets quality bars and eval strategy before architecture; reasons about model-version migration and cost at product scale.

### 3. Evals & quality

- Know the toolbox: golden/regression sets, human labeling, LLM-as-judge (and its biases), A/B on product metrics, online vs. offline evals.
- Be ready for: "You changed the prompt — how do you know you didn't break anything?" and "Users say answers got worse — how do you investigate?"
- Have one concrete story of measuring and improving LLM output quality. This round rewards experience over theory.
- Go deeper: [evals framework →](https://calm.rocks/resources/prepare-interview/ai-engineering/evals-framework/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) · [golden sets →](https://calm.rocks/resources/prepare-interview/ai-engineering/golden-sets/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) · [LLM-as-judge →](https://calm.rocks/resources/prepare-interview/ai-engineering/llm-as-judge/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles)

### 4. Behavioral

- Standard senior/staff prep applies — see the [Senior Interview Roadmap](../roadmaps/senior-interview-roadmap.md).
- Add 2 AI-specific stories: shipping an LLM feature amid uncertainty, and pushing back on (or rescuing) a misguided AI initiative.

---

## Common failure modes

| Failure mode | What it looks like | Fix |
|---|---|---|
| **Prompt-and-pray** | Design has no eval story; "we'll tune the prompt" is the quality plan | Lead with measurement: define quality, build the golden set, then iterate |
| **Buzzword RAG** | Says "chunk, embed, retrieve" but can't discuss chunk sizing, reranking, or retrieval failures | Build one RAG system end-to-end; know where yours broke |
| **Treating the LLM as deterministic** | No fallbacks, no output validation, no handling of refusals or malformed output | Design every LLM call like a flaky network dependency |
| **Ignoring cost & latency** | Proposes the biggest model everywhere; no token math | Estimate tokens/request and $/day for your design, unprompted |
| **Over-agenting** | Reaches for a multi-agent framework when one prompt + validation would do | State the simplest thing that works; add autonomy only with justification |
| **Skipping classic prep** | Nails AI design, bombs the DS&A round | Most loops still include one — keep coding fundamentals warm |

---

## Prep checklist

- [ ] Build one end-to-end LLM project (RAG or agent) with a runnable eval script
- [ ] Practice the 5 AI design questions above, 45 min each, out loud
- [ ] Do 2–3 practice sessions coding *with* an AI assistant while narrating your verification steps
- [ ] Write down your token/cost mental math (context sizes, rough $/1M tokens for model tiers you'd use)
- [ ] Prepare 2 AI-specific behavioral stories + your standard 6–8 ([roadmap](../roadmaps/senior-interview-roadmap.md))
- [ ] Refresh classic system design with the [checklist](../checklists/system-design.md) — non-AI rounds still happen
- [ ] Keep DS&A fluency at LeetCode-medium

---

## Learn more

- **AI-native coding rounds:** [AI-Native Coding Interview →](https://calm.rocks/resources/prepare-interview/coding/ai-native-coding-interview/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) — calm.rocks
- **Agents beyond the model call:** [Harness Engineering →](https://calm.rocks/resources/prepare-interview/ai-engineering/harness-engineering/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) — calm.rocks
- **Security questions:** [Prompt Injection and the Trust Boundary →](https://calm.rocks/resources/prepare-interview/ai-engineering/prompt-injection-and-trust-boundary/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) — calm.rocks
- **All AI references:** [Reference shelf](README.md#reference-shelf) — this repo
- **Tradeoff vocabulary for design rounds:** [System Design Tradeoffs →](https://calm.rocks/resources/prepare-interview/system-design/system-design-tradeoffs/?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) — calm.rocks
- **1:1 loop prep:** [Advisory →](https://calm.rocks/advisory?utm_source=github&utm_medium=repo&utm_campaign=ai-roles) — calm.rocks
