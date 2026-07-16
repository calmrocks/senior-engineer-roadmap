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
| News feed / timeline | 🟢 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/news-feed-walkthrough/) |
| Chat / messaging system | 🟢 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/chat-system-walkthrough/) |
| Notification system | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/notification-system-walkthrough/) |
| Post / full-text search | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/post-search-walkthrough/) |

**Key concept:** fan-out on write vs. read; hybrid for celebrity accounts.

### 2. Counting, Ranking & Aggregation

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| Top-K / trending system | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/top-k-walkthrough/) |
| Ad click aggregation | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/ad-click-aggregation-walkthrough/) |
| Metrics & monitoring | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/metrics-monitoring-walkthrough/) |
| Recommendation system | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/recommendation-system-walkthrough/) |
| Full ranking system | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/full-ranking-system/) |

**Key concept:** exact counting is infeasible at stream scale; bounded-error approximation (Count-Min Sketch, HyperLogLog) is the answer.

### 3. Storage & Data Infrastructure

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| URL shortener | 🟢 | 🟢 | 🟡 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/url-shortener-walkthrough/) |
| Distributed key-value store | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/distributed-key-value-store-walkthrough/) |
| Distributed cache | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/distributed-cache-walkthrough/) |
| Distributed database | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/distributed-database-walkthrough/) |
| File storage & sync (Dropbox) | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/file-storage-walkthrough/) |
| CDN | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/cdn-walkthrough/) |

**Key concept:** partitioning + replication + consistency model is the spine of every storage answer.

### 4. Coordination & Distributed Primitives

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| Rate limiter | 🟢 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/rate-limiter-walkthrough/) |
| Distributed queue | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/distributed-queue-walkthrough/) |
| Distributed job scheduler | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/job-scheduler-walkthrough/) |
| Distributed lock | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/distributed-lock-walkthrough/) |

**Key concept:** delivery semantics (at-most / at-least / exactly-once) and when each is acceptable.

### 5. Real-Time, Geo & Media

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| Video streaming | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/video-streaming-walkthrough/) |
| Geospatial matching (Uber/Yelp) | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/geospatial-walkthrough/) |
| Collaborative editor (Google Docs) | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/collaborative-editor-walkthrough/) |

**Key concept:** real-time connection patterns (long poll / SSE / WebSocket); geospatial indexing (geohash, quadtree).

### 6. Commerce & Transactional Systems

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| Order processing | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/order-processing-walkthrough/) |
| Flash sale system | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/flash-deal-walkthrough/) |
| Auction system | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/auction-walkthrough/) |

**Key concept:** distributed transactions (saga, 2PC), idempotency keys, oversell prevention.

### 7. AI / ML Systems

The fastest-growing category — and the one most prep resources miss.

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| RAG system | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/rag-system-walkthrough/) |
| LLM serving platform | 🟡 | 🟢 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/llm-serving-walkthrough/) |
| Vector database | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/vector-database-walkthrough/) |
| AI agent orchestration | ⚪ | 🟡 | 🟢 | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/agent-orchestration-walkthrough/) |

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

- **Tradeoff thinking:** [System Design Tradeoffs →](https://calm.rocks/resources/prepare-interview/system-design/system-design-tradeoffs/)
- **Common decisions:** [System Design Decisions →](https://calm.rocks/resources/prepare-interview/system-design/concepts/system-design-decisions/)
- **Day-before review:** [Last-Minute Checklist →](https://calm.rocks/resources/prepare-interview/system-design/last-minute-review-checklist/)
