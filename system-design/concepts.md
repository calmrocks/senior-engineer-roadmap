# Core Concepts

The building blocks every system design answer is assembled from. If a concept below is unfamiliar, that's a blind spot — learn it before drilling full questions. Each links to a full reference on calm.rocks.

Legend: 🟢 must know at senior · 🟡 differentiator / staff-depth

## Data distribution

| Concept | Level | What to know | Reference |
|---|---|---|---|
| Partitioning / sharding | 🟢 | Hash vs. range vs. directory; hot partitions; resharding | [Partitioning Strategies →](https://calm.rocks/resources/prepare-interview/system-design/concepts/partitioning-strategies/) |
| Replication | 🟢 | Leader-follower, multi-leader, leaderless; sync vs async | [Replication Strategies →](https://calm.rocks/resources/prepare-interview/system-design/concepts/replication-strategies/) |
| Consistency models | 🟢 | Strong, eventual, causal, read-your-writes; when each is acceptable | [Consistency Models →](https://calm.rocks/resources/prepare-interview/system-design/concepts/consistency-models/) |
| Hot key mitigation | 🟡 | Salting, replication of hot keys, request coalescing | [NoSQL Hot Key →](https://calm.rocks/resources/prepare-interview/system-design/concepts/nosql-hot-key/) |

## Storage & data modeling

| Concept | Level | What to know | Reference |
|---|---|---|---|
| SQL vs NoSQL schema design | 🟢 | Access-pattern-driven modeling; when to denormalize | [SQL vs NoSQL →](https://calm.rocks/resources/prepare-interview/system-design/concepts/sql-vs-nosql-schema-design/) |
| Database indexing | 🟢 | B-tree vs LSM; covering indexes; write amplification | [Database Indexing →](https://calm.rocks/resources/prepare-interview/system-design/concepts/database-indexing/) |
| Distributed transactions | 🟡 | Saga, 2PC, idempotency; why exactly-once is hard | [Distributed Transactions →](https://calm.rocks/resources/prepare-interview/system-design/concepts/distributed-transactions/) |

## Traffic & delivery

| Concept | Level | What to know | Reference |
|---|---|---|---|
| Caching patterns | 🟢 | Cache-aside, read/write-through, TTL, invalidation | [Caching Patterns →](https://calm.rocks/resources/prepare-interview/system-design/concepts/caching-patterns/) |
| Rate limiting algorithms | 🟢 | Token bucket, leaky bucket, sliding window | [Rate Limiting Algorithms →](https://calm.rocks/resources/prepare-interview/system-design/concepts/rate-limiting-algorithms/) |
| Queue delivery semantics | 🟢 | At-most / at-least / exactly-once; dedup; ordering | [Queue Delivery Semantics →](https://calm.rocks/resources/prepare-interview/system-design/concepts/queue-delivery-semantics/) |
| Real-time connection patterns | 🟢 | Long poll, SSE, WebSocket; when to use each | [Real-Time Connections →](https://calm.rocks/resources/prepare-interview/system-design/concepts/real-time-connection-patterns/) |
| API design patterns | 🟡 | REST vs RPC vs GraphQL; pagination; versioning | [API Design Patterns →](https://calm.rocks/resources/prepare-interview/system-design/concepts/api-design-patterns/) |

## Method

| Concept | Level | What to know | Reference |
|---|---|---|---|
| Capacity estimation | 🟢 | Back-of-envelope QPS, storage, bandwidth math | [Capacity Estimation →](https://calm.rocks/resources/prepare-interview/system-design/concepts/capacity-estimation/) |
| Common design decisions | 🟢 | The recurring forks and how to reason about them | [System Design Decisions →](https://calm.rocks/resources/prepare-interview/system-design/concepts/system-design-decisions/) |
| Aggregation patterns | 🟡 | Consecutive-activity / retention windows; bucketing | [Activity Aggregation →](https://calm.rocks/resources/prepare-interview/system-design/concepts/consecutive-activity-aggregation/) |
