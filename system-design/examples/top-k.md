# Top-K / Trending System

> **This is the reference format for every question entry.** Terse map + drill here; full depth on calm.rocks.

**How it's asked:** *"Design a system that returns the top 100 trending hashtags over the last hour, with freshness in seconds."* Variants: trending videos, live leaderboards, most-viewed products.

**Level:** 🟡 mid · 🟢 senior · 🟢 staff

**Category:** Counting, Ranking & Aggregation at Scale

---

## Answer skeleton (the beats a strong answer hits)

1. **Clarify, then commit to approximate.** What are we counting, K size, window semantics, freshness SLA, exact-vs-approximate, global-vs-segmented, event volume. The single most important fork: **exact vs approximate** — for trending surfaces, approximate is acceptable and is what makes the system feasible.
2. **Estimate to justify the architecture.** 1M events/sec → ~3.6B events/hour. Exact per-key counts don't fit under the write rate + hot-key skew. State out loud: "storing raw events and aggregating on read is a non-starter; the design must approximate."
3. **Two API surfaces.** `POST /events` (firehose, `202 Accepted`) and `GET /top-k` (low-QPS, latency-sensitive, aggressively cached). Label counts `approx_count` — a correctness contract with the caller.
4. **Evolve the design, naming what breaks:** naive DB → Redis ZSet → Kafka + stream processor with per-minute buckets → **Count-Min Sketch + Space-Saving per bucket**. The evolution *is* the signal; jumping straight to CMS reads as memorized.
5. **The core mechanism:** CMS estimates any key's count in bounded memory; Space-Saving maintains the top-K candidate set. Both updated on every event, in parallel, no threshold between them. Neither alone suffices — name why.
6. **Sliding window + sharding:** bucketed window (merge last 60 per-minute sketches); shard by key; mergeability is why sharding is free. Hot-key salting for viral spikes.
7. **Failure modes + what degrades:** because the product tolerates small error, almost everything degrades to "slightly less accurate top-K," not "no top-K."

## The one insight that lands the question

Exact top-K at stream scale requires unbounded memory (the key space is unlimited). The architecture question is not "how do we count everything" but **"what bounded-error approximation is acceptable, and what does it unlock?"** Recognizing this in the first few minutes is what separates a strong answer from a naive `ORDER BY count LIMIT K`.

## Level guidance

- **mid:** lands a sharded counter + sliding window; reaches for approximation when prompted on memory.
- **senior:** walks the full evolution unprompted; explains why CMS alone is insufficient; pairs CMS + Space-Saving; picks bucketed windows with merge math; names hot-key salting.
- **staff:** surfaces the product contract ("if the true #1 shows as #3 for 30s, is that OK?"); names the silent risk (heavy-hitter eviction has no error signal); reasons about irreversibility (can't retrofit exact counts for compliance without a parallel batch pipeline).

## Common wrong answer to avoid

"Just use a Count-Min Sketch." CMS answers "count of key X?" but **not** "what are the top-K keys?" — it stores no key list. You need a heavy-hitters structure (Space-Saving) for the candidate set. Naming this limitation is itself a signal.

---

**Full walkthrough (the deep version — CMS internals, worked examples, sliding-window mechanics, follow-up variations):**
→ **[Designing a Top-K System on calm.rocks](https://calm.rocks/resources/prepare-interview/system-design/top-k-walkthrough/)**

**Related concepts:** [Partitioning](https://calm.rocks/resources/prepare-interview/system-design/concepts/partitioning-strategies/) · [Caching Patterns](https://calm.rocks/resources/prepare-interview/system-design/concepts/caching-patterns/) · [Hot Key Mitigation](https://calm.rocks/resources/prepare-interview/system-design/concepts/nosql-hot-key/)
