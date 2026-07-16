# System Design Core Concepts

## Overview

Every system design answer is assembled from these building blocks. If any concept below is unfamiliar, study it before drilling full questions — it will appear in almost every design.

---

## Data distribution

| Concept | What to know | Reference |
|---|---|---|
| **Partitioning / sharding** | Hash vs range vs directory; hot partitions; resharding | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/partitioning-strategies/) |
| **Replication** | Leader-follower, multi-leader, leaderless; sync vs async | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/replication-strategies/) |
| **Consistency models** | Strong, eventual, causal, read-your-writes; when each is acceptable | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/consistency-models/) |
| **Hot key mitigation** | Salting, key replication, request coalescing | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/nosql-hot-key/) |

## Storage & data modeling

| Concept | What to know | Reference |
|---|---|---|
| **SQL vs NoSQL** | Access-pattern-driven modeling; when to denormalize | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/sql-vs-nosql-schema-design/) |
| **Database indexing** | B-tree vs LSM; covering indexes; write amplification | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/database-indexing/) |
| **Distributed transactions** | Saga, 2PC, idempotency; why exactly-once is hard | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/distributed-transactions/) |

## Traffic & delivery

| Concept | What to know | Reference |
|---|---|---|
| **Caching patterns** | Cache-aside, read/write-through, TTL, invalidation | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/caching-patterns/) |
| **Rate limiting algorithms** | Token bucket, leaky bucket, sliding window | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/rate-limiting-algorithms/) |
| **Queue delivery semantics** | At-most / at-least / exactly-once; dedup; ordering | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/queue-delivery-semantics/) |
| **Real-time connection patterns** | Long poll, SSE, WebSocket; when to use each | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/real-time-connection-patterns/) |
| **API design patterns** | REST vs RPC vs GraphQL; pagination; versioning | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/api-design-patterns/) |

## Interview method

| Concept | What to know | Reference |
|---|---|---|
| **Capacity estimation** | Back-of-envelope QPS, storage, bandwidth | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/capacity-estimation/) |
| **Common design decisions** | The recurring forks and how to reason about them | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/system-design-decisions/) |
| **Aggregation patterns** | Bucketing, sliding windows, retention counters | [Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/consecutive-activity-aggregation/) |
