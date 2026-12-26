# Distributed Systems Cheatsheet

## Overview

The concepts that appear in nearly every system design interview. Use this as a quick review reference, not a learning resource — follow the links for depth.

---

## Consistency models

| Model | Guarantee | Use when |
|---|---|---|
| **Strong** | Every read sees the latest write | Financial transactions, inventory counts |
| **Causal** | Causally related reads are ordered | Comments, social graphs |
| **Read-your-writes** | You always see your own writes | User profile updates |
| **Eventual** | All replicas converge, no timing guarantee | DNS, shopping carts, likes |

CAP theorem in one line: under a network partition, you choose consistency or availability — you cannot have both.

[Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/consistency-models/?utm_source=github&utm_medium=repo&utm_campaign=ds-cheatsheet)

---

## Partitioning strategies

| Strategy | How | Good for | Watch out for |
|---|---|---|---|
| **Hash** | `hash(key) % N` | Uniform distribution | Resharding requires full reshuffle |
| **Range** | Key range per shard | Range queries | Hot partitions on sequential keys |
| **Directory** | Lookup table → shard | Flexible routing | Lookup table is a bottleneck |
| **Consistent hashing** | Virtual nodes on a ring | Minimal resharding on scale-out | Complexity; hot virtual nodes |

[Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/partitioning-strategies/?utm_source=github&utm_medium=repo&utm_campaign=ds-cheatsheet)

---

## Replication

| Pattern | Writes go to | Reads from | Notes |
|---|---|---|---|
| **Leader-follower** | Leader only | Leader or follower | Simple; leader is bottleneck |
| **Multi-leader** | Any leader | Any | Better write throughput; conflict resolution required |
| **Leaderless** | Quorum (W nodes) | Quorum (R nodes) | No single point of failure; tune W and R per workload |

Quorum rule: W + R > N means every read quorum overlaps the latest acknowledged write. That alone is not strong consistency — concurrent writes, sloppy quorums, and partially failed writes can still return stale or conflicting values.

[Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/replication-strategies/?utm_source=github&utm_medium=repo&utm_campaign=ds-cheatsheet)

---

## Caching patterns

| Pattern | How | Best for |
|---|---|---|
| **Cache-aside** | App reads cache; on miss, loads from DB and populates | Read-heavy; flexible |
| **Read-through** | Cache fetches from DB on miss automatically | Simpler app code |
| **Write-through** | Write to cache and DB synchronously | Consistency |
| **Write-behind** | Write to cache; async flush to DB | Write-heavy; risk of loss on crash |

Cache invalidation strategies: TTL (simple), event-driven invalidation (consistent), versioned keys (safe deploys).

[Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/caching-patterns/?utm_source=github&utm_medium=repo&utm_campaign=ds-cheatsheet)

---

## Queue delivery semantics

| Semantic | Guarantee | Risk |
|---|---|---|
| **At-most-once** | Delivered 0 or 1 times | Messages can be lost |
| **At-least-once** | Delivered 1 or more times | Duplicates possible — consumers must be idempotent |
| **Exactly-once** | Delivered exactly once | Hardest; requires coordination |

Default to at-least-once + idempotent consumers. Exactly-once is expensive and often not worth it.

[Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/queue-delivery-semantics/?utm_source=github&utm_medium=repo&utm_campaign=ds-cheatsheet)

---

## Real-time connection patterns

| Pattern | How | Latency | When to use |
|---|---|---|---|
| **Long polling** | Client holds request open until event or timeout, then reconnects | Near real-time; a reconnect gap after each response | Simple; works everywhere; extra request overhead per event |
| **SSE** | Server pushes events over HTTP stream | Real-time (about one network trip) | Server→client only; auto-reconnect; simple |
| **WebSocket** | Persistent bidirectional TCP connection | Real-time (about one network trip) | Chat, collaborative editing, live games |

[Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/real-time-connection-patterns/?utm_source=github&utm_medium=repo&utm_campaign=ds-cheatsheet)

---

## Distributed transaction patterns

| Pattern | How | Use when |
|---|---|---|
| **2PC (two-phase commit)** | Coordinator locks all participants then commits | Strong consistency needed; low throughput acceptable |
| **Saga** | Chain of local transactions; compensating actions on failure | Microservices; high throughput; eventual consistency OK |
| **Outbox pattern** | Write event to DB in same transaction; relay publishes async | Reliable event publishing without distributed transactions |

Idempotency key: include a unique `request_id` in every mutation so retries are safe.

[Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/distributed-transactions/?utm_source=github&utm_medium=repo&utm_campaign=ds-cheatsheet)

---

## Back-of-envelope cheat numbers

| Unit | Value |
|---|---|
| 1 million requests/day | ~12 requests/sec |
| 1 billion requests/day | ~12,000 requests/sec |
| 1 KB per event × 1M events/day | ~1 GB/day |
| SSD random read | ~100 µs |
| Network round trip (same DC) | ~0.5 ms |
| Network round trip (cross-continent) | ~100 ms |

[Full guide →](https://calm.rocks/resources/prepare-interview/system-design/concepts/capacity-estimation/?utm_source=github&utm_medium=repo&utm_campaign=ds-cheatsheet)
