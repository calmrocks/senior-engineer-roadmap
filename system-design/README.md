# The System Design Map

The complete set of system design questions and topics that appear in senior and staff loops, organized so nothing is a blind spot. Each question is level-tagged (🟢 core · 🟡 stretch · ⚪ skip at this level) and links to a full walkthrough where one exists.

**How to practice:** pick a question at your target level, give yourself 45 minutes, work it end to end (requirements → estimate → API → data model → high-level → deep dive → failure modes), *then* read the walkthrough and diff your answer against it. The gap is your study list.

New to system design? Read the **[Core Concepts](concepts.md)** first — every design below is assembled from those building blocks.

Legend: 🟢 core at this level · 🟡 stretch / differentiator · ⚪ skip for now

---

## 1. Feeds, Timelines & Social

The fan-out family. Almost every senior loop includes one of these.

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| Design a news feed / timeline | 🟢 | 🟢 | 🟢 | [News Feed →](https://calm.rocks/resources/prepare-interview/system-design/news-feed-walkthrough/) |
| Design a chat / messaging system | 🟢 | 🟢 | 🟢 | [Chat System →](https://calm.rocks/resources/prepare-interview/system-design/chat-system-walkthrough/) |
| Design a notification system | 🟡 | 🟢 | 🟢 | [Notification System →](https://calm.rocks/resources/prepare-interview/system-design/notification-system-walkthrough/) |
| Design a post / full-text search | 🟡 | 🟢 | 🟢 | [Post Search →](https://calm.rocks/resources/prepare-interview/system-design/post-search-walkthrough/) |

**Core idea to master:** fan-out on write vs. fan-out on read, and the hybrid for celebrity accounts. If you can only prep one design, prep the news feed.

## 2. Counting, Ranking & Aggregation at Scale

The "approximation at scale" family. This is where senior/staff separation is sharpest.

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| Design a top-K / trending system | 🟡 | 🟢 | 🟢 | [Top-K →](https://calm.rocks/resources/prepare-interview/system-design/top-k-walkthrough/) · [worked example](examples/top-k.md) |
| Design ad click aggregation | 🟡 | 🟢 | 🟢 | [Ad Click Aggregation →](https://calm.rocks/resources/prepare-interview/system-design/ad-click-aggregation-walkthrough/) |
| Design a metrics & monitoring system | 🟡 | 🟢 | 🟢 | [Metrics & Monitoring →](https://calm.rocks/resources/prepare-interview/system-design/metrics-monitoring-walkthrough/) |
| Design a recommendation system | ⚪ | 🟡 | 🟢 | [Recommendation System →](https://calm.rocks/resources/prepare-interview/system-design/recommendation-system-walkthrough/) |
| Design a full ranking system | ⚪ | 🟡 | 🟢 | [Full Ranking System →](https://calm.rocks/resources/prepare-interview/system-design/full-ranking-system/) |

**Core idea to master:** exact counting is infeasible at stream scale; bounded-error approximation (Count-Min Sketch + heavy hitters, HyperLogLog) is the answer, and *knowing when approximation is acceptable* is the signal.

## 3. Storage & Data Infrastructure

The "build the primitive" family. Common at senior+; staff loops go deep on internals.

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| Design a URL shortener | 🟢 | 🟢 | 🟡 | [URL Shortener →](https://calm.rocks/resources/prepare-interview/system-design/url-shortener-walkthrough/) |
| Design a distributed key-value store | 🟡 | 🟢 | 🟢 | [Distributed KV Store →](https://calm.rocks/resources/prepare-interview/system-design/distributed-key-value-store-walkthrough/) |
| Design a distributed cache | 🟡 | 🟢 | 🟢 | [Distributed Cache →](https://calm.rocks/resources/prepare-interview/system-design/distributed-cache-walkthrough/) |
| Design a distributed database | ⚪ | 🟡 | 🟢 | [Distributed Database →](https://calm.rocks/resources/prepare-interview/system-design/distributed-database-walkthrough/) |
| Design a file storage & sync service (Dropbox) | 🟡 | 🟢 | 🟢 | [File Storage & Sync →](https://calm.rocks/resources/prepare-interview/system-design/file-storage-walkthrough/) |
| Design a CDN | ⚪ | 🟡 | 🟢 | [CDN →](https://calm.rocks/resources/prepare-interview/system-design/cdn-walkthrough/) |

**Core idea to master:** partitioning + replication + consistency model is the spine of every storage answer. See [Core Concepts](concepts.md).

## 4. Coordination & Distributed Primitives

The "hard distributed systems" family. Differentiator at senior; expected at staff.

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| Design a distributed lock | ⚪ | 🟡 | 🟢 | [Distributed Lock →](https://calm.rocks/resources/prepare-interview/system-design/distributed-lock-walkthrough/) |
| Design a distributed queue | 🟡 | 🟢 | 🟢 | [Distributed Queue →](https://calm.rocks/resources/prepare-interview/system-design/distributed-queue-walkthrough/) |
| Design a distributed job scheduler | 🟡 | 🟢 | 🟢 | [Job Scheduler →](https://calm.rocks/resources/prepare-interview/system-design/job-scheduler-walkthrough/) |
| Design a rate limiter | 🟢 | 🟢 | 🟢 | [Rate Limiter →](https://calm.rocks/resources/prepare-interview/system-design/rate-limiter-walkthrough/) |

**Core idea to master:** consensus, leader election, and the delivery-semantics tradeoff (at-most-once / at-least-once / exactly-once). Rate limiter is the most common; the rest are differentiators.

## 5. Real-Time, Geo & Media

The "latency and location" family.

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| Design a video streaming platform | 🟡 | 🟢 | 🟢 | [Video Streaming →](https://calm.rocks/resources/prepare-interview/system-design/video-streaming-walkthrough/) |
| Design a geospatial matching system (Uber/Yelp) | 🟡 | 🟢 | 🟢 | [Geospatial Matching →](https://calm.rocks/resources/prepare-interview/system-design/geospatial-walkthrough/) |
| Design a collaborative editor (Google Docs) | ⚪ | 🟡 | 🟢 | [Collaborative Editor →](https://calm.rocks/resources/prepare-interview/system-design/collaborative-editor-walkthrough/) |

**Core idea to master:** real-time connection patterns (long poll / SSE / WebSocket), geospatial indexing (geohash / quadtree / S2), and conflict resolution (OT / CRDT).

## 6. Commerce & Transactional Systems

The "money and correctness" family. Consistency and idempotency matter most here.

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| Design an order processing system | 🟡 | 🟢 | 🟢 | [Order Processing →](https://calm.rocks/resources/prepare-interview/system-design/order-processing-walkthrough/) |
| Design a flash sale / flash deal system | 🟡 | 🟢 | 🟢 | [Flash Deal →](https://calm.rocks/resources/prepare-interview/system-design/flash-deal-walkthrough/) |
| Design an auction system | ⚪ | 🟡 | 🟢 | [Auction →](https://calm.rocks/resources/prepare-interview/system-design/auction-walkthrough/) |

**Core idea to master:** distributed transactions (saga, 2PC), idempotency keys, and handling the inventory-oversell / double-charge failure modes.

## 7. AI / ML Systems

The fastest-growing category — and the one most legacy resources miss entirely. Increasingly core at senior+, especially for AI-adjacent roles.

| Question | mid | senior | staff | Walkthrough |
|---|---|---|---|---|
| Design a RAG (retrieval-augmented generation) system | 🟡 | 🟢 | 🟢 | [RAG System →](https://calm.rocks/resources/prepare-interview/system-design/rag-system-walkthrough/) |
| Design an LLM serving platform | 🟡 | 🟢 | 🟢 | [LLM Serving →](https://calm.rocks/resources/prepare-interview/system-design/llm-serving-walkthrough/) |
| Design a vector database | ⚪ | 🟡 | 🟢 | [Vector Database →](https://calm.rocks/resources/prepare-interview/system-design/vector-database-walkthrough/) |
| Design an AI agent orchestration system | ⚪ | 🟡 | 🟢 | [Agent Orchestration →](https://calm.rocks/resources/prepare-interview/system-design/agent-orchestration-walkthrough/) |

**Core idea to master:** embedding + ANN retrieval, the RAG pipeline (chunk → embed → retrieve → rerank → generate), and serving tradeoffs (batching, KV cache, quantization). See [how AI/ML system design differs](https://calm.rocks/resources/career-development/ai-ml-system-design-differences/).

---

## The interview itself (method, not topics)

Coverage of the *questions* isn't enough — you also need the *process* that works across all of them.

- **[Tradeoff thinking framework →](https://calm.rocks/resources/prepare-interview/system-design/system-design-tradeoffs/)** — the mental model for reasoning about any design decision.
- **[Common system design decisions →](https://calm.rocks/resources/prepare-interview/system-design/concepts/system-design-decisions/)** — the recurring forks (SQL vs NoSQL, sync vs async, …) and how to pick.
- **[Last-minute review checklist →](https://calm.rocks/resources/prepare-interview/system-design/last-minute-review-checklist/)** — the day-before scan.
- **[Managing energy during interview loops →](https://calm.rocks/resources/prepare-interview/interview-energy-management/)** — the non-technical differentiator over a full loop.

## What separates the levels (across every question)

- **mid (SDE II):** produces a working design when guided; knows the standard components; reaches for the right tradeoff when prompted.
- **senior (SDE III / L5 / E5):** drives the design unprompted; names tradeoffs before being asked; goes deep on at least one component; identifies the failure modes.
- **staff (L6+ / E6+):** surfaces the product contract and requirements the question left implicit; reasons about operational risk and long-term evolution; connects the design to org/business constraints, not just the technical problem.

## Coverage gaps (honest status)

This map is **complete for topic coverage** — every category above is a real thing that gets asked, and nothing that appears in senior/staff loops is missing. What's still filling in:

- **Worked examples in this repo:** only [Top-K](examples/top-k.md) is built out so far. The rest link directly to the full calm.rocks walkthroughs, which are complete.
- **Not yet a dedicated walkthrough:** payment systems (Stripe-style) and a dedicated API gateway design — on the calm.rocks roadmap. If you're asked one before it's published, the [distributed transactions](https://calm.rocks/resources/prepare-interview/system-design/concepts/distributed-transactions/) and [API design patterns](https://calm.rocks/resources/prepare-interview/system-design/concepts/api-design-patterns/) references cover the core.

Found a question type that isn't on this map? [Open an issue](https://github.com/calmrocks/senior-engineer-interview-prep/issues) — keeping the map complete is the whole point.
