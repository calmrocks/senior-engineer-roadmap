# System Design Core Concepts

## Overview

Every system design answer is assembled from these building blocks. If any concept below is unfamiliar, study it before drilling full questions — it will appear in almost every design.

---

## Data distribution

| Concept | What to know | Reference |
|---|---|---|
| **Partitioning / sharding** | Hash vs range vs directory; hot partitions; resharding | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/partitioning-strategies/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |
| **Replication** | Leader-follower, multi-leader, leaderless; sync vs async | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/replication-strategies/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |
| **Consistency models** | Strong, eventual, causal, read-your-writes; when each is acceptable | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/consistency-models/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |
| **Hot key mitigation** | Salting, key replication, request coalescing | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/nosql-hot-key/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |

## Storage & data modeling

| Concept | What to know | Reference |
|---|---|---|
| **SQL vs NoSQL** | Access-pattern-driven modeling; when to denormalize | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/sql-vs-nosql-schema-design/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |
| **Database indexing** | B-tree vs LSM; covering indexes; write amplification | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/database-indexing/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |
| **Distributed transactions** | Saga, 2PC, idempotency; why exactly-once is hard | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/distributed-transactions/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |

## Traffic & delivery

| Concept | What to know | Reference |
|---|---|---|
| **Caching patterns** | Cache-aside, read/write-through, TTL, invalidation | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/caching-patterns/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |
| **Rate limiting algorithms** | Token bucket, leaky bucket, sliding window | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/rate-limiting-algorithms/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |
| **Queue delivery semantics** | At-most / at-least / exactly-once; dedup; ordering | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/queue-delivery-semantics/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |
| **Real-time connection patterns** | Long poll, SSE, WebSocket; when to use each | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/real-time-connection-patterns/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |
| **API design patterns** | REST vs RPC vs GraphQL; pagination; versioning | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/api-design-patterns/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |
## LLM systems

| Concept | What to know | Reference |
|---|---|---|
| **LLM inference & KV cache** | Prefill vs decode; batching; prefix caching; quantization | [Full guide →](https://calm.rocks/resources/prepare-interview/ai-engineering/inference-performance-kv-cache/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |
| **GPU capacity math** | Does the model fit with its KV cache; decode speed; cards per load | [Full guide →](https://calm.rocks/resources/prepare-interview/ai-engineering/gpu-capacity-math/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |
| **Fine-tune vs RAG vs prompt** | Change the inputs or the weights; which lever comes first | [Full guide →](https://calm.rocks/resources/prepare-interview/ai-engineering/fine-tune-vs-rag-vs-prompt/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |

Evals, agents, and LLM security: see the [AI reference shelf](../ai-roles/README.md#reference-shelf).

## Interview method

| Concept | What to know | Reference |
|---|---|---|
| **Capacity estimation** | Back-of-envelope QPS, storage, bandwidth | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/capacity-estimation/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |
| **Common design decisions** | The recurring forks and how to reason about them | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/system-design-decisions/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |
| **Path patterns & decisions** | Ten path patterns and seven recurring decisions that decompose any question | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/system-design-framework/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |
| **Aggregation patterns** | Bucketing, sliding windows, retention counters | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/consecutive-activity-aggregation/?utm_source=github&utm_medium=repo&utm_campaign=sd-concepts) |
