# System Design Roadmap

## Overview

Complete map of system design questions that appear in senior and staff loops — organized by category, level-tagged, and linked to full walkthroughs.

**How to use:** pick a question at your target level, attempt it for 45 minutes end-to-end, then read the walkthrough and diff your answer. The gap is your study list.

Start with [Core Concepts](concepts.md) if any building blocks below are unfamiliar.

Legend: 🟢 core · 🟡 stretch / differentiator · ⚪ skip at this level

---

## Question map

### 1. Feeds, Timelines & Social

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| News feed / timeline | 🟢 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/news-feed-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Chat / messaging system | 🟢 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/chat-system-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Notification system | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/notification-system-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Post / full-text search | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/post-search-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |

**Key concept:** fan-out on write vs. read; hybrid for celebrity accounts.

### 2. Counting, Ranking & Aggregation

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| Top-K / trending system | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/top-k-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Ad click aggregation | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/ad-click-aggregation-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Metrics & monitoring | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/metrics-monitoring-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Recommendation system | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/recommendation-system-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Full ranking system | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/full-ranking-system/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |

**Key concept:** exact counting is infeasible at stream scale; bounded-error approximation (Count-Min Sketch, HyperLogLog) is the answer.

### 3. Storage & Data Infrastructure

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| URL shortener | 🟢 | 🟢 | 🟡 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/url-shortener-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Distributed key-value store | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/distributed-key-value-store-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Distributed cache | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/distributed-cache-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Distributed database | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/distributed-database-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| File storage & sync (Dropbox) | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/file-storage-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Distributed file system (GFS/HDFS) | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/distributed-file-system-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| CDN | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/cdn-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |

**Key concept:** partitioning + replication + consistency model is the spine of every storage answer.

### 4. Coordination & Distributed Primitives

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| Rate limiter | 🟢 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/rate-limiter-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Distributed queue | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/distributed-queue-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Distributed job scheduler | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/job-scheduler-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Distributed lock | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/distributed-lock-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |

**Key concept:** delivery semantics (at-most / at-least / exactly-once) and when each is acceptable.

### 5. Real-Time, Geo & Media

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| Video streaming | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/video-streaming-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Geospatial matching (Uber/Yelp) | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/geospatial-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Collaborative editor (Google Docs) | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/collaborative-editor-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |

**Key concept:** real-time connection patterns (long poll / SSE / WebSocket); geospatial indexing (geohash, quadtree).

### 6. Commerce & Transactional Systems

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| Order processing | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/order-processing-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Flash sale system | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/flash-deal-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Auction system | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/auction-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Price aggregator (partner fan-out) | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/price-aggregator-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |

**Key concept:** distributed transactions (saga, 2PC), idempotency keys, oversell prevention.

### 7. AI / ML Systems

The fastest-growing category — and the one most prep resources miss.

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| RAG system | 🟡 | 🟢 | 🟢 | [**Free walkthrough (in repo) →**](walkthroughs/rag-system.md) · [extended →](https://calm.rocks/resources/prepare-interview/system-design/rag-system-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| LLM serving platform | 🟡 | 🟢 | 🟢 | [**Free walkthrough (in repo) →**](walkthroughs/llm-serving.md) · [extended →](https://calm.rocks/resources/prepare-interview/system-design/llm-serving-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Vector database | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/vector-database-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| AI agent orchestration | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/agent-orchestration-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Batched inference API | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/batched-inference-api-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Model weight distribution (GPU fleet) | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/model-weight-distribution-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| LLM evaluation platform | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/llm-eval-platform-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| LLM red-teaming harness | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/red-team-harness-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |
| Prompt playground (product design) | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/prompt-playground-walkthrough/?utm_source=github&utm_medium=repo&utm_campaign=sd-map) |

**Key concept:** embedding + ANN retrieval, the RAG pipeline, LLM serving tradeoffs (batching, KV cache, quantization).

---

## What separates the levels

| Level | Signal |
|---|---|
| **mid** | Produces a working design when guided; knows standard components |
| **senior** | Drives unprompted; names tradeoffs; deep-dives one component; identifies failure modes |
| **staff** | Surfaces implicit requirements; connects design to business constraints; reasons about long-term evolution |

---

## Learn more

- **Patterns + tradeoffs framework:** [System Design Framework →](https://calm.rocks/resources/prepare-interview/system-design/system-design-framework/?utm_source=github&utm_medium=repo&utm_campaign=sd-map)
- **LLM concepts behind §7:** [AI engineering references](../ai-roles/README.md#reference-shelf) — this repo
- **Tradeoff thinking:** [System Design Tradeoffs →](https://calm.rocks/resources/prepare-interview/system-design/system-design-tradeoffs/?utm_source=github&utm_medium=repo&utm_campaign=sd-map)
- **Common decisions:** [System Design Decisions →](https://calm.rocks/resources/prepare-interview/system-design/concepts/system-design-decisions/?utm_source=github&utm_medium=repo&utm_campaign=sd-map)
- **Day-before review:** [Last-Minute Checklist →](https://calm.rocks/resources/prepare-interview/system-design/last-minute-review-checklist/?utm_source=github&utm_medium=repo&utm_campaign=sd-map)
