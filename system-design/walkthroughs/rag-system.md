# Design a RAG System

## Overview

Complete 45-minute walkthrough for "Design a retrieval-augmented generation (RAG) system" — e.g., "design a chatbot that answers questions over our company's documents." Follows the phase structure in the [system design checklist](../../checklists/system-design.md).

**Who gets asked this:** senior/staff generalist loops at AI-forward companies, and nearly every AI infrastructure or applied ML role. It tests classic system design (pipelines, indexing, freshness) plus AI-specific judgment (chunking, retrieval quality, evaluation).

Prerequisites: [Core Concepts](../concepts.md) · [Distributed Systems Cheatsheet](../../cheatsheets/distributed-systems.md)

---

## Clarify (5 min)

Ask these before drawing anything — each answer changes the design:

| Question | Why it matters |
|---|---|
| Corpus size and type? (docs, tickets, code, PDFs?) | Sets index size, parsing complexity, chunking strategy |
| How fresh must answers be? (minutes? daily?) | Incremental indexing vs batch rebuild |
| Query volume and latency SLA? | Sync vs async, caching, how much reranking you can afford |
| Quality bar — is a wrong answer costly? | Reranking depth, groundedness checks, citation requirements |
| Multi-tenant? Per-user permissions on documents? | Filtering must happen **at retrieval**, not after generation |
| Do we control the LLM, or call an external API? | Cost model, latency budget, context window limits |

**Reasonable working assumptions** (state them out loud): 10M documents, mostly text, updated daily with some hot documents updated hourly; 1M queries/day; p95 end-to-end < 5 s; answers must cite sources; document-level ACLs exist.

---

## Estimate (3 min)

Show the arithmetic — the estimate reveals the bottleneck.

**Chunks.** 10M docs × ~2,000 tokens avg ÷ 500-token chunks = **~40M chunks** (call it 50M with overlap).

**Embedding storage.** 1536-dim float32 = 1536 × 4 B ≈ **6 KB per vector**. 50M × 6 KB = **300 GB** of raw vectors — plus roughly 1.5× for an ANN index like HNSW (graph links), so plan ~500 GB. Too big for one commodity node's RAM → **shard the vector index**.

**Chunk text.** 500 tokens ≈ 2 KB → 50M × 2 KB = **100 GB**. Trivial for blob/document storage.

**Query load.** 1M/day ≈ 12 QPS average, ~3× peak ≈ **40 QPS**. Each query = 1 embedding call + 1 ANN search (fan-out to shards) + rerank + 1 LLM call. The LLM call (2–4 s) dominates latency; the vector search (tens of ms) dominates infrastructure.

**Ingestion.** Full re-embed of 100 GB of text is an expensive batch job (hours of GPU time) — so incremental updates matter (see deep dive).

---

## High-level design (10 min)

Two independent paths that meet at the index — say this explicitly, it's the core structural insight.

**Ingestion pipeline (async, throughput-oriented):** connectors pull documents → parse to clean text → chunk (500 tokens, ~50-token overlap, attach metadata: source, ACL, timestamp) → embed in batches → upsert vectors into the ANN index and chunk text + metadata into a document store. Drive it from a queue so parsing/embedding failures retry without losing documents.

**Query path (sync, latency-oriented):** embed the query → retrieve top-k candidates with hybrid search (dense ANN + BM25 keyword), **applying ACL filters inside the retrieval query** → rerank candidates with a cross-encoder → assemble top chunks into the prompt with citations → call the LLM → stream the response.

```mermaid
flowchart LR
  subgraph Ingestion
    S[Sources] --> Q1[Queue] --> P[Parse] --> C[Chunk] --> E1[Embed] --> VI[(Vector index + BM25)]
    C --> DS[(Chunk store)]
  end
  subgraph Query
    U[User] --> G[API gateway] --> E2[Embed query] --> R[Hybrid retrieve + ACL filter]
    VI --> R --> RR[Rerank] --> CA[Context assembly]
    DS --> CA --> L[LLM] --> U
  end
```

Key decisions to name: hybrid retrieval (not dense-only), rerank stage (cheap retrieval wide, expensive rerank narrow), ACL filter at retrieval time, streaming response to hide LLM latency.

---

## Deep dives (12 min) — pick 2–3

### 1. Chunking strategy

| Strategy | How | Tradeoff |
|---|---|---|
| **Fixed-size** | 500 tokens, 10% overlap | Simple, predictable cost; splits mid-thought |
| **Semantic / structural** | Split on headings, paragraphs, sentences | Coherent chunks; variable size complicates budgeting |
| **Hierarchical** | Small chunks for retrieval, return parent section to LLM | Best precision *and* context; 2× storage, more moving parts |

Overlap exists so an answer spanning a boundary lands fully in at least one chunk. Strong answer: start fixed-size with overlap, measure retrieval quality, move to hierarchical only if evals show boundary failures.

### 2. Retrieval quality

- **Hybrid dense + BM25:** embeddings match paraphrases but miss exact identifiers (error codes, part numbers, names); BM25 is the reverse. Run both, merge with reciprocal rank fusion.
- **Rerank:** ANN retrieval is fast but approximate — pull top-50 cheaply, rerank to top-5 with a cross-encoder that scores (query, chunk) pairs jointly. Classic recall-then-precision funnel.
- **Choosing k:** larger k raises recall but adds tokens (cost + latency) and buries the answer in noise ("lost in the middle"). Tune with evals, not intuition; 3–8 final chunks is a sane starting range.

### 3. Index freshness

- **Incremental upserts** for the steady trickle: detect changed docs (content hash), re-chunk and re-embed only those, upsert. Delete-then-insert per document; tombstone old chunk IDs so stale chunks stop being served.
- **Full rebuild** still needed when the embedding model or chunking scheme changes — every vector is invalidated at once (see failure modes).
- ANN indexes degrade under heavy deletes/updates; schedule periodic compaction or segment merges.

### 4. Evaluation (staff-level differentiator)

Two layers, measured separately — otherwise you can't tell whether retrieval or generation failed:

| Layer | Metrics | How |
|---|---|---|
| Retrieval | recall@k, MRR | Golden set of (query → relevant chunks) pairs; run offline on every index/chunking change |
| Generation | groundedness (claims supported by retrieved text), answer relevance | LLM-as-judge on samples + human spot checks |

Most quality failures are **retrieval** failures — evaluate there first.

---

## Failure modes & scaling

| Failure | Mitigation |
|---|---|
| Hot documents (one policy doc in 30% of answers) | Cache (query embedding → retrieved chunk IDs) and full semantic answer cache for near-duplicate queries |
| Embedding model migration | Old + new vectors are incompatible — dual-write to a new index, backfill in batches, compare eval metrics, cut over, keep old index for rollback |
| Context window overflow | Enforce a token budget at assembly: truncate lowest-ranked chunks first; never truncate mid-chunk |
| Hallucination despite retrieval | Require citations; instruct "answer only from context"; groundedness check on sampled traffic; return "not found" when top rerank scores fall below threshold |
| Retrieval returns nothing relevant | Score threshold + honest fallback beats confidently wrong answers |
| Embedding API down | Queue buffers ingestion (fine); query path needs a fallback — BM25-only degraded mode |

**Scaling:** shard vectors by tenant (isolation + natural ACL boundary) or hash; queries fan out and merge. Ingestion scales horizontally on the queue. The LLM tier is the cost center — cache aggressively in front of it.

---

## Senior vs staff on this question

| Dimension | Senior | Staff |
|---|---|---|
| Requirements | Asks scale, latency, freshness | Also surfaces ACLs/permissions and cost-per-query unprompted |
| Retrieval | Proposes hybrid + rerank, explains why | Also frames k, rerank depth, and cache policy as cost/quality dials to tune with evals |
| Freshness | Incremental upserts vs rebuild | Also plans the embedding-model migration as a first-class, recurring operation |
| Quality | Names recall@k and groundedness | Designs the eval loop as the system's control loop — no retrieval change ships without it |
| Evolution | Solid steady-state design | Discusses corpus growth 10×, multi-region, and when to split tenants into dedicated indexes |

---

## Common mistakes

- Jumping straight to "vector DB + LLM" without clarifying corpus, freshness, or quality bar
- Dense-only retrieval — missing that exact-match queries (IDs, codes, names) need BM25
- Applying document permissions *after* generation instead of filtering at retrieval
- No reranking stage, or no explanation of the recall-then-precision funnel
- Ignoring ingestion entirely (interviewers probe it — it's half the system)
- Treating embedding model upgrades as a config change instead of a full re-index migration
- No evaluation story — "we'd check if answers look good" is not a mechanism
- Stuffing max chunks into the context "to be safe," ignoring cost, latency, and lost-in-the-middle

---

## Learn more

- **Extended version with more diagrams and variations:** [RAG System Walkthrough →](https://calm.rocks/resources/prepare-interview/system-design/rag-system-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-walkthroughs)
- **Deeper on the index itself:** [Vector Database Walkthrough →](https://calm.rocks/resources/prepare-interview/system-design/vector-database-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-walkthroughs)
- **Building the eval set:** [Golden Sets →](https://calm.rocks/resources/prepare-interview/ai-engineering/golden-sets/?utm_source=github&utm_medium=repo&utm_campaign=sd-walkthroughs) · [LLM-as-Judge →](https://calm.rocks/resources/prepare-interview/ai-engineering/llm-as-judge/?utm_source=github&utm_medium=repo&utm_campaign=sd-walkthroughs)
- **"Can't we just fine-tune it?":** [Fine-Tune vs RAG vs Prompt →](https://calm.rocks/resources/prepare-interview/ai-engineering/fine-tune-vs-rag-vs-prompt/?utm_source=github&utm_medium=repo&utm_campaign=sd-walkthroughs)
- **The serving side:** [LLM serving platform](llm-serving.md) (in this repo)
- **Tradeoff framework:** [System Design Tradeoffs →](https://calm.rocks/resources/prepare-interview/system-design/system-design-tradeoffs/?utm_source=github&utm_medium=repo&utm_campaign=sd-walkthroughs)
