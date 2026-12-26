# Design an LLM Serving Platform

## Overview

Complete 45-minute walkthrough for "Design a platform that serves LLM inference" — the API layer behind a ChatGPT-style product or an internal model endpoint. Follows the phase structure in the [system design checklist](../../checklists/system-design.md).

**Who gets asked this:** senior/staff loops at AI infra teams, ML platform roles, and increasingly generalist loops at AI-forward companies. It tests whether you understand that GPU serving breaks the usual web-serving assumptions: requests are stateful, seconds-long, memory-bound, and the hardware costs dominate everything.

Prerequisites: [Core Concepts](../concepts.md) · [Distributed Systems Cheatsheet](../../cheatsheets/distributed-systems.md)

---

## Clarify (5 min)

| Question | Why it matters |
|---|---|
| Model size(s)? One model or many? | GPU memory layout, parallelism strategy, routing |
| Latency SLA — time-to-first-token (TTFT) vs tokens/sec? | These are *different* targets: TTFT is prefill-bound, tokens/sec is decode-bound |
| Throughput? Requests/day, typical prompt and output lengths | KV cache sizing, GPU count |
| Streaming responses required? | Almost always yes for chat → SSE, changes the whole API shape |
| Fine-tuned variants per customer? | LoRA adapter serving vs dedicated deployments |
| Batch/offline traffic too? | Cheap filler work for idle capacity, separate queue |
| Cost ceiling? | GPUs are the cost; utilization is the design goal |

**Reasonable working assumptions:** one 70B-class chat model; 1M requests/day; ~1,000-token prompts, ~500-token outputs; streaming required; p95 TTFT < 1 s; interactive decode ≥ 30 tokens/s per user.

---

## Estimate (3 min)

**Model memory.** 70B params × 2 B (fp16) = **140 GB** weights. An 80 GB GPU can't hold it → tensor-parallel across a node, e.g. 4 × 80 GB = 320 GB, leaving ~180 GB after weights for KV cache.

**KV cache per request.** Per token you store K and V per layer: 2 × layers × kv_heads × head_dim × 2 B. For a 70B-class model with grouped-query attention that's roughly **300 KB/token** (without GQA it would be ~2.5 MB/token — 8× worse; this is why GQA exists). A 4,000-token context ≈ 4,000 × 300 KB ≈ **1.2 GB per request**. So one 4-GPU node holds ~180 GB ÷ 1.2 GB ≈ **~150 concurrent requests** — KV cache, not compute, caps concurrency.

**GPU count.** 1M req/day ≈ 12 QPS average, ~3× peak = 40 QPS. Each request occupies a slot for ~500 output tokens ÷ 50 tokens/s ≈ 10 s → concurrency = 40 × 10 = **400 concurrent requests** → 400 ÷ 150 ≈ 3 nodes; provision **4–5 nodes (16–20 GPUs)** for headroom and failure.

**Named bottleneck:** GPU memory bandwidth during decode, and KV cache capacity for concurrency. State this — it drives every deep dive.

---

## High-level design (10 min)

**Request flow:** client → **API gateway** (auth, rate limits per tenant, token accounting) → **router/scheduler** (admission control, queue with bounded wait, picks a worker — prefer one already holding a matching prefix cache) → **GPU worker pool** (inference engine per node, e.g. vLLM-style, doing continuous batching) → tokens stream back to the client via **SSE** as they're generated.

Key points to narrate:
- **Queue in front of GPUs** with admission control — reject or shed early with a clear error rather than letting queue wait blow the TTFT SLA. Deadline-based scheduling beats plain FIFO.
- **Streaming (SSE)** is what makes 10-second responses feel fast: users see tokens in ~500 ms even though the full answer takes 10 s.
- **Workers are stateful mid-request** (KV cache lives on the GPU) — a request is pinned to its worker; load balancing happens at admission, not per-packet.
- **Separate pools per model** (and a spillover pool for batch/offline traffic to soak idle capacity).

```mermaid
flowchart LR
  C[Client] -->|HTTPS| G[API gateway<br/>auth · rate limit · usage]
  G --> R[Router / scheduler<br/>queue · admission · placement]
  R --> W1[GPU worker pool A<br/>model X · continuous batching]
  R --> W2[GPU worker pool B<br/>model Y / batch traffic]
  W1 -->|SSE token stream| C
  W1 --- K[(KV cache in GPU memory)]
```

---

## Deep dives (12 min) — pick 2–3

### 1. Continuous batching — the key throughput lever

- **Static batching:** collect N requests, run them to completion together. Terrible for LLMs: outputs finish at different lengths, so finished slots idle until the longest one ends.
- **Continuous (in-flight) batching:** scheduling happens *per decode step*. Finished sequences leave the batch immediately; queued requests join mid-flight. GPU stays saturated.
- This is the single biggest throughput win in LLM serving — order-of-magnitude class, not percent class — because decode is memory-bandwidth-bound and batching amortizes each weight read across many sequences.
- Tradeoff: bigger batches raise throughput but slow per-user tokens/sec and let long prefills stall decoders (see chunked prefill under failure modes).

### 2. KV cache management

- Naively pre-allocating each request's max context length wastes most of GPU memory on unused reservation. **Paged KV cache** (the PagedAttention idea from vLLM) allocates the cache in fixed-size blocks on demand, like virtual memory pages → near-zero fragmentation, far more concurrent requests in the same memory.
- **Prefix caching:** requests sharing a prefix (system prompt, few-shot examples, chat history) can share cached KV blocks. A shared 1,000-token system prompt means each request skips ~1,000 tokens of prefill — big TTFT and cost win. This is why the router should route same-prefix traffic to the same worker.
- **Preemption:** under memory pressure, evict a request's blocks and recompute (or swap to CPU) later — trading latency for not OOMing.

### 3. Quantization

| Precision | 70B weights | Tradeoff |
|---|---|---|
| fp16/bf16 | 140 GB | Quality baseline; needs multi-GPU |
| int8 | ~70 GB | Near-baseline quality; halves memory. Fits one 80 GB GPU only on paper: ~10 GB left for KV cache is ~8 requests at 4K context, so plan on 2+ GPUs |
| int4 | ~35 GB | Noticeable quality risk — must re-run evals per task |

Fewer bytes also = faster decode (memory-bandwidth-bound). Staff-level nuance: quantize the KV cache too (fp8/int8) — it's often the bigger memory consumer at high concurrency; and never ship a quantized model without task-level eval comparison.

### 4. Autoscaling on GPUs

- Cold start is **minutes**, not seconds: provision node + pull a multi-GB image + load 140 GB of weights. Reactive CPU-style autoscaling arrives after the spike is over.
- Mitigations: scale on **queue depth/wait time** (leading indicator) not GPU utilization; keep a warm pool; pre-load weights from fast local/network storage; scale down slowly (scale-up is expensive to reverse).
- Cost lever: fill idle capacity with preemptible batch/offline traffic instead of scaling to zero.

---

## Failure modes & scaling

| Failure | Mitigation |
|---|---|
| OOM on long contexts | Admission control on token count; paged KV + preemption; hard per-request context cap |
| Head-of-line blocking (one 100K-token prefill stalls the batch) | Chunked prefill (interleave prefill pieces with decode steps); separate long-context pool or queue |
| Tail latency | Deadline-aware scheduling; cap batch size when p95 tokens/sec degrades; shed load early with 429s rather than queueing forever |
| GPU/worker failure mid-stream | KV cache is lost — client sees a dropped stream; gateway retries idempotently on another worker (regenerates from the prompt); health-check and drain workers |
| Thundering herd on deploy | Rolling restart with drain — never restart a whole pool at once (each node takes minutes to reload weights) |
| Abuse / runaway costs | Per-tenant token budgets and rate limits at the gateway; max-output-token caps |

**Scaling out:** replicate node-sized model shards; router balances across replicas. Multi-model → pool per model; many small fine-tunes → serve LoRA adapters multiplexed on shared base-model workers instead of dedicated pools per customer.

---

## Senior vs staff on this question

| Dimension | Senior | Staff |
|---|---|---|
| Latency | Separates TTFT from tokens/sec, ties to prefill vs decode | Also proposes distinct SLAs and scheduling policies per phase (chunked prefill, deadline scheduling) |
| Memory | Does weights + KV cache math; identifies KV as the concurrency cap | Also brings GQA, paged allocation, prefix sharing, and KV quantization as levers on the same budget |
| Throughput | Explains continuous batching and why it wins | Also reasons about the batch-size vs per-user-latency dial and utilization economics ($/1M tokens) |
| Operations | Handles worker failure, retries, streaming reconnects | Also designs deploys (drain + reload minutes), warm pools, and multi-tenancy (LoRA multiplexing) |
| Business | Notes GPUs are expensive | Connects utilization to unit economics; proposes batch traffic as a margin lever; flags capacity procurement lead time as a real constraint |

---

## Common mistakes

- Treating it as a stateless web service — load-balancing per request mid-stream, ignoring that KV cache pins a request to its worker
- One latency number for the whole response instead of TTFT + tokens/sec
- Skipping the memory math — GPU count guesses with no weights/KV arithmetic behind them
- Not knowing continuous batching; proposing "just add more replicas" as the throughput answer
- Ignoring queueing/admission control — the system falls over via queue wait, not GPU compute
- CPU-style autoscaling assumptions (seconds-fast scale-up, scale-to-zero)
- Quantizing to int4 "for free" without mentioning quality evaluation
- No streaming story, or hand-waving SSE/WebSocket without picking one (SSE is the default: server→client only, HTTP-native, auto-reconnect)

---

## Learn more

- **Extended version with more diagrams and variations:** [LLM Serving Walkthrough →](https://calm.rocks/resources/prepare-interview/system-design/llm-serving-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-walkthroughs)
- **The levers in depth:** [LLM Inference Performance and the KV Cache →](https://calm.rocks/resources/prepare-interview/ai-engineering/inference-performance-kv-cache/?utm_source=github&utm_medium=repo&utm_campaign=sd-walkthroughs)
- **The estimate, step by step:** [GPU Capacity Math →](https://calm.rocks/resources/prepare-interview/ai-engineering/gpu-capacity-math/?utm_source=github&utm_medium=repo&utm_campaign=sd-walkthroughs)
- **Related questions:** [Batched Inference API →](https://calm.rocks/resources/prepare-interview/system-design/batched-inference-api-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-walkthroughs) · [Model Weight Distribution →](https://calm.rocks/resources/prepare-interview/system-design/model-weight-distribution-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-walkthroughs)
- **The retrieval side:** [RAG system](rag-system.md) (in this repo)
- **Multi-step LLM systems:** [Agent Orchestration Walkthrough →](https://calm.rocks/resources/prepare-interview/system-design/agent-orchestration-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-walkthroughs)
- **Tradeoff framework:** [System Design Tradeoffs →](https://calm.rocks/resources/prepare-interview/system-design/system-design-tradeoffs/?utm_source=github&utm_medium=repo&utm_campaign=sd-walkthroughs)
