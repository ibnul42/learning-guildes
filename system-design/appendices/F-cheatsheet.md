# Appendix F — Cheat Sheet

Dense and scannable. Tables over prose. Meant to be kept open in a tab during design work and the week before an interview. Every number here comes from the chapter it links to; when they disagree, the chapter wins.

**Legend:** ⚠️ common trap · 🔒 security-relevant · 🐢 latency-relevant

---

## Contents

[Latency](#latency-numbers) · [Throughput](#throughput-planning-numbers) · [Time and Size](#time-and-size) ·
[Formulas](#formulas) · [Availability](#availability) · [Network](#network) · [HTTP Caching](#http-caching) ·
[APIs](#apis) · [Real-Time](#real-time) · [Storage Engines](#storage-engines) · [Choosing a Store](#choosing-a-store) ·
[Replication](#replication) · [Partitioning](#partitioning) · [Isolation](#isolation) · [Consistency](#consistency) ·
[Caching](#caching) · [Clocks and IDs](#clocks-and-ids) · [Messaging](#messaging) · [Resilience](#resilience) ·
[Rate Limiting](#rate-limiting) · [Deployment](#deployment) · [DR](#disaster-recovery) · [Interview Flow](#the-45-minute-interview) ·
[Traps](#the-traps-worth-memorising)

---

## Latency Numbers

→ [Ch 2](../chapters/02-estimation.md). Ratios matter more than exact values.

| Operation | Approx. time |
|---|---|
| L1 cache reference | 1 ns |
| Main memory reference | 100 ns |
| Compress 1 KB (LZ4/zstd-fast) | 1 µs |
| Read 1 MB sequentially from RAM | 10–50 µs |
| NVMe SSD random 4 KB read | 20–100 µs |
| Round trip, same data centre / zone | 0.1–0.5 ms |
| Read 1 MB sequentially from NVMe | 0.2–0.5 ms |
| Round trip, across zones in one region | 0.5–2 ms |
| HDD seek | 5–10 ms |
| Round trip, US East ↔ US West | 60–70 ms |
| Round trip, US East ↔ Western Europe | 75–90 ms |
| Round trip, US ↔ East Asia / Australia | 150–250 ms |

**Rule of thumb:** memory, SSD, same-region network, and cross-continent network are each roughly three orders of magnitude apart. 🐢 A synchronous cross-region call spends most of a 200 ms budget.

| Device | Typical `fsync` latency | → [Ch 10](../chapters/10-storage-engines.md) |
|---|---|---|
| Enterprise NVMe with power-loss protection | tens of µs | |
| Cloud network block storage | ~0.5–2 ms | |
| Consumer SSD | ~1 ms or more | |
| Spinning disk | ~5–10 ms | |

## Throughput Planning Numbers

Conservative planning figures per instance, not benchmarks. → [Ch 2](../chapters/02-estimation.md)

| Component | Rough capacity |
|---|---|
| Stateless app server (a few cores) | 1 k–10 k simple req/s |
| PostgreSQL / MySQL, simple indexed reads | 10 k–50 k queries/s |
| Same, durable writes | 1 k–20 k transactions/s |
| Redis, single instance | 100 k–200 k ops/s |
| Kafka partition (planning figure) | ~10 MB/s |
| 10 Gbps network interface | ~1.25 GB/s |
| NVMe SSD sequential | 2–7 GB/s |
| WebSocket/SSE gateway node | ~100 k connections (→ [Ch 37](../chapters/37-chat-messaging.md)) |

⚠️ A design that needs one component at the top of its range has a risk, not a plan.

## Time and Size

| Fact | Value | Shortcut |
|---|---|---|
| Seconds per day | 86,400 | **≈ 10⁵** |
| Seconds per month | ~2.6 M | ≈ 2.5 × 10⁶ |
| Seconds per year | ~31.5 M | ≈ π × 10⁷ |
| 1 M per day | ≈ 12/s | ≈ 10/s with 10⁵ |
| 1 B per day | ≈ 12 k/s | ≈ 10 k/s with 10⁵ |
| KB → PB | 10³ … 10¹⁵ bytes | ×1,000 per step |
| UUID | 16 bytes binary, 36 as text | store binary |
| int64 / timestamp | 8 bytes | |
| 1080p video at 5 Mbit/s | ~37 MB/min | bitrate ÷ 8 × seconds |
| 7 base62 characters | ~3.5 × 10¹² values | → [Ch 35](../chapters/35-url-shortener.md) |
| 2³² / 2⁶⁴ | ~4.3 × 10⁹ / ~1.8 × 10¹⁹ | |

⚠️ Bits vs bytes is an 8× error. Label every line.

## Formulas

| Quantity | Formula | Chapter |
|---|---|---|
| Requests/s | users × actions/day ÷ 10⁵ × peak factor (2–3×) | [2](../chapters/02-estimation.md) |
| Provisioned storage | raw × replication × (1 + indexes + overhead) + backups + headroom | [2](../chapters/02-estimation.md) |
| Concurrency (Little's law) | in-flight = arrival rate × time in system (L = λW) | [2](../chapters/02-estimation.md) |
| Queueing (M/M/1) | response time = service time ÷ (1 − utilisation) | [3](../chapters/03-latency-throughput-queues.md) |
| Fan-out tail | P(any of n slow) = 1 − (1 − p)ⁿ | [3](../chapters/03-latency-throughput-queues.md) |
| Series availability | A₁ × A₂ × … | [4](../chapters/04-availability-slos.md) |
| Parallel availability | 1 − (1 − A₁)(1 − A₂)… | [4](../chapters/04-availability-slos.md) |
| Steady-state availability | MTBF ÷ (MTBF + MTTR) | [4](../chapters/04-availability-slos.md) |
| Quorum overlap | W + R > N | [13](../chapters/13-replication.md) |
| Keys moved adding 1 node to N | modulo: N/(N+1) · consistent hashing: ~1/(N+1) | [14](../chapters/14-partitioning.md) |
| Bloom filter size | m = −n ln p ÷ (ln 2)², k = (m/n) ln 2 (~9.6 bits/item at 1%) | [B §11](B-coding-challenges.md#11-bloom-filter--medium) |
| Retry amplification | (retries + 1)^layers | [28](../chapters/28-resilience-patterns.md) |

| Utilisation | 50% | 80% | 90% | 95% |
|---|---|---|---|---|
| Response time (× service time) | 2× | 5× | 10× | 20× |

| Fan-out at 1% slow | 10 | 50 | 100 |
|---|---|---|---|
| Requests that hit a slow call | 10% | 39% | 63% |

## Availability

→ [Ch 4](../chapters/04-availability-slos.md)

| Availability | Per year | Per month | Per week | Implies |
|---|---|---|---|---|
| 99% | 3.7 days | 7.3 h | 1.7 h | Manual recovery is fine |
| 99.9% | 8.8 h | 43.8 min | 10.1 min | On-call humans fix most incidents in budget |
| 99.95% | 4.4 h | 21.9 min | 5.0 min | Automated failover for stateful parts |
| 99.99% | 52.6 min | 4.4 min | 1.0 min | Recovery must be automatic |
| 99.999% | 5.3 min | 26 s | 6 s | Multi-region active-active, near-perfect change management |

**SLI** = good events ÷ valid events, measured near the user · **SLO** = target for an SLI · **SLA** = contract, looser than the SLO · **Error budget** = 1 − SLO, spent by failures and risky changes.

## Network

→ [Ch 5](../chapters/05-networking.md)

| Setup | Round trips before the request |
|---|---|
| TCP + TLS 1.2 | 3 |
| TCP + TLS 1.3 | 2 |
| QUIC (HTTP/3) | 1 |
| 0-RTT resumption | 0 — replayable, idempotent requests only 🔒 |

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Concurrency per connection | One request at a time | Multiplexed streams | Independent streams |
| Head-of-line blocking | HTTP layer | TCP layer (one lost packet stalls all) | None across streams |
| Survives IP change | No | No | Yes |

| L4 load balancer | L7 load balancer |
|---|---|
| Balances connections | Balances requests |
| Can't see paths, headers | Routes by path, header, cookie |
| ⚠️ Unbalances long-lived HTTP/2 / gRPC | Spreads multiplexed traffic |

**Algorithms:** round robin ignores load · least outstanding requests follows load · **power-of-two-choices** gets most of the benefit without herding — add outlier ejection. → [Ch 7](../chapters/07-load-balancing.md)

**Graceful shutdown:** fail readiness → wait (> health-check interval × threshold) → stop accepting → drain in-flight → close pools, flush → exit.

## HTTP Caching

→ [Ch 6](../chapters/06-dns-cdn-edge.md)

| Directive | Meaning |
|---|---|
| `max-age=N` | Fresh for N s in any cache |
| `s-maxage=N` | Overrides `max-age` for shared caches only |
| `public` | Shared caches may store it |
| `private` | Browser only — never a shared cache 🔒 |
| `no-cache` | May store, must revalidate before each use ⚠️ |
| `no-store` | Must not store anywhere |
| `immutable` | Never changes during freshness — don't revalidate |
| `stale-while-revalidate=N` | Serve stale for N s while refreshing |
| `stale-if-error=N` | Serve stale for N s if origin errors |

**Recipes:** hashed assets → `public, max-age=31536000, immutable` · HTML → `no-cache` (with `ETag`) · personalised → `private, no-store` · ⚠️ never cache `Set-Cookie` in a shared cache.

| Key too specific | Key too broad |
|---|---|
| Low hit ratio, high origin load | User A's response served to user B 🔒 |
| Costly | Catastrophic |

## APIs

→ [Ch 8](../chapters/08-api-design.md)

| Method | Safe | Idempotent |
|---|---|---|
| `GET`, `HEAD` | ✅ | ✅ |
| `PUT`, `DELETE` | ❌ | ✅ |
| `POST` | ❌ | ❌ — needs an idempotency key |
| `PATCH` | ❌ | ❌ unless designed so |

| Status | Use |
|---|---|
| `202` | Accepted, work continues — return a status URL |
| `409` | Conflict, or the same idempotency key still processing |
| `412` | `If-Match` precondition failed |
| `422` | Idempotency key reused with a different body; validation failure |
| `428` | Precondition required |
| `429` | Rate limited — with `Retry-After` |
| `503` | Overloaded / shedding — with `Retry-After` |

**Pagination:** cursor on a total order `(created_at, id)` — never `OFFSET` on large tables. **Lost updates:** `ETag` + `If-Match`. **Evolution:** additive, tolerant readers; version only for breaking changes.

## Real-Time

→ [Ch 9](../chapters/09-real-time-delivery.md)

| | Short poll | Long poll | SSE | WebSocket |
|---|---|---|---|---|
| Direction | Pull | Pull, delayed | Server → client | Both |
| Latency | Up to interval | ~1 RTT | ~immediate | ~immediate |
| Resume built in | — | Manual | ✅ `Last-Event-ID` | Manual |
| Use for | Rare updates | Fallback | Feeds, scores, notifications | Chat, games, collaboration |

**Polling cost** = clients ÷ interval req/s, whatever the activity. Push is a fast path over durable, sequenced history.

## Storage Engines

→ [Ch 10](../chapters/10-storage-engines.md)

| | B-tree | LSM tree |
|---|---|---|
| Writes | In place; random page writes | Sequential flush + compaction |
| Point reads | ~1 leaf read | Memtable + Bloom-filtered files |
| Range scans | Excellent | Merge across levels |
| Latency | Steady | Compaction spikes 🐢 |
| Engines | PostgreSQL, InnoDB, SQL Server | RocksDB, Cassandra, ScyllaDB, Pebble |
| Choose for | Mixed OLTP, range scans | Write-heavy, append-mostly |

| Row store | Column store |
|---|---|
| OLTP: one row by key, cheap single-row writes | Analytics: scan few columns of billions of rows |
| PostgreSQL, MySQL | ClickHouse, BigQuery, Snowflake, DuckDB, Parquet |

**Composite index order:** equality columns first, then range/sort. Every index costs every write.

## Choosing a Store

→ [Ch 11](../chapters/11-choosing-a-data-store.md)

| Access pattern | Store |
|---|---|
| Transactions, constraints, ad-hoc queries (**the default**) | Relational |
| Key lookups at huge scale | Key-value (DynamoDB); in-memory for sub-ms (Redis, Valkey) |
| Bounded aggregates read/written whole | Document |
| Write-heavy, partition key + range | Wide-column (Cassandra, ScyllaDB) |
| Full-text relevance, facets | Search engine — [Ch 18](../chapters/18-search.md) |
| Timestamped metrics | Time-series — [Ch 48](../chapters/48-metrics-monitoring.md) |
| Multi-hop traversals | Graph |
| Nearest-neighbour over embeddings | Vector (pgvector, search engines) |
| Large immutable blobs | Object store — [Ch 17](../chapters/17-object-storage.md) |

⚠️ Every extra store is a consistency boundary. One source of truth; derive the rest via CDC.

## Replication

→ [Ch 13](../chapters/13-replication.md)

| Mode | Write latency | Lost on leader death |
|---|---|---|
| Asynchronous | Lowest | The lag's worth of writes |
| Semi-synchronous | Moderate | Nothing, if a confirmed follower is promoted |
| Synchronous (all) | Highest — slowest follower | Nothing; any follower failure blocks writes |

| Lag anomaly | Fix |
|---|---|
| Not seeing your own write | Read-your-writes: leader after write, or LSN token |
| Data going back in time | Monotonic reads: pin session or min position |
| Effect before cause | Consistent prefix: causal ordering |

| N = 3 | Write survives | Read survives | Sees latest ack'd write |
|---|---|---|---|
| W=1, R=1 | 2 down | 2 down | No |
| W=2, R=2 | 1 down | 1 down | Yes, normally |
| W=3, R=1 | 0 down | 2 down | Yes |
| W=1, R=3 | 2 down | 0 down | Yes |

⚠️ W + R > N is overlap, not linearizability; sloppy quorums break even overlap.

## Partitioning

→ [Ch 14](../chapters/14-partitioning.md)

| Range | Hash |
|---|---|
| Range scans across keys | Even load |
| ⚠️ Sequential keys → moving hot spot | No cross-key range scans |

| Local secondary index | Global secondary index |
|---|---|
| Cheap synchronous writes | Writes touch other partitions, usually async |
| Reads scatter-gather to all | Reads hit one partition |

**Good partition key:** high cardinality · even load · query-local · stable over time. Usually the owning entity (tenant, user). Many more partitions than nodes.

## Isolation

→ [Ch 15](../chapters/15-transactions-isolation.md)

| Level | Dirty read | Read skew | Lost update | Write skew / phantom | Default in |
|---|---|---|---|---|---|
| Read committed | ✅ prevented | ❌ | ❌ | ❌ | **PostgreSQL**, Oracle, SQL Server |
| Repeatable read / snapshot | ✅ | ✅ | PG ✅ · ⚠️ MySQL ❌ | ❌ | **MySQL InnoDB** |
| Serializable | ✅ | ✅ | ✅ | ✅ | CockroachDB, Spanner, FoundationDB |

| Problem | First choice |
|---|---|
| Counter / stock | `UPDATE … SET stock = stock - 1 WHERE stock >= 1` |
| Edit with think time | Optimistic version check |
| Uniqueness | Unique constraint |
| Non-overlapping ranges | Exclusion constraint |
| Invariant over rows | `FOR UPDATE` in a fixed order |
| Complex invariant | Serializable + retry |

## Consistency

→ [Ch 20](../chapters/20-consistency-models.md)

| Operation | Weakest correct model |
|---|---|
| Lock, leader election | Linearizable (consensus store) |
| Unique username, balance debit | Linearizable on that key |
| My profile after I edit it | Read your writes |
| Comment thread | Causal |
| Like counts | Eventual (bounded) |
| Search, recommendations, analytics | Eventual |

**CAP:** during a partition, choose linearizability or availability *per operation*. **PACELC:** else, latency vs consistency — the everyday trade-off. CAP's C is linearizability only; its A is "every non-failed node answers".

## Caching

→ [Ch 16](../chapters/16-caching.md)

| Pattern | Use |
|---|---|
| **Cache-aside** + delete on write + TTL | The default |
| Read-through | Loading logic in the cache layer |
| Write-through | Written keys always fresh; every write pays twice |
| Write-behind | Fast writes; ⚠️ loss if cache dies |
| Refresh-ahead | Hot keys never miss |

| Problem | Fix |
|---|---|
| Stale-set race | Short TTL; leases; versioned keys |
| Stampede | Single-flight; soft TTL + background refresh; jittered expiry |
| Cold cache after restart | Size the DB for it, or shed load while warming |
| Scan flushes hot set | W-TinyLFU / scan-resistant eviction |
| Cross-user leak | Key includes tenant, user, locale, permissions 🔒 |

## Clocks and IDs

→ [Ch 22](../chapters/22-clocks-ordering-ids.md)

| Tool | Gives | Doesn't give |
|---|---|---|
| Wall clock | Human time | Ordering across machines ⚠️ |
| Monotonic clock | Durations, timeouts | Comparable times across machines |
| Lamport clock | Total order consistent with causality | Concurrency detection |
| Version vector | Detects concurrent updates | Compactness |
| HLC | Causality + near wall time, 64 bits | Bounded-uncertainty external consistency |

| ID | Size | Coordination | Sortable | Use |
|---|---|---|---|---|
| UUIDv4 | 16 B | None | No — scatters B-tree inserts | Opaque tokens |
| **UUIDv7** | 16 B | None | Yes (ms) | **Default entity ID** |
| Snowflake | 8 B | Worker IDs | Yes | When 64-bit matters |
| DB sequence | 8 B | One DB | Yes | Single-database systems |

**Fencing:** every lease grant gets a larger token; the *resource* rejects older tokens. → [Ch 21](../chapters/21-consensus-coordination.md)

## Messaging

→ [Ch 23](../chapters/23-distributed-transactions.md), [Ch 24](../chapters/24-queues-logs.md)

| | Queue | Log |
|---|---|---|
| Consumed by | One worker | One consumer per group; many groups |
| After consumption | Deleted | Retained; replayable |
| Ordering | None / FIFO at cost | Per partition |
| Parallelism | Add workers | ≤ partitions per group |
| ⚠️ Slow message blocks | Its worker | Its partition |
| Fits | Jobs, tasks | Event streams, CDC, replay |

| Order of operations | Guarantee |
|---|---|
| Ack, then apply | At most once |
| Apply, then ack | At least once |
| Apply idempotently, then ack | Effectively once |

**Dual write fix:** transactional outbox or CDC. **Consumer:** idempotent + per-entity version. **Poison:** bounded retries → DLQ → alert → redrive. **Lag:** in time, not messages. **Streams:** event time + watermarks.

## Resilience

→ [Ch 28](../chapters/28-resilience-patterns.md)

| Pattern | Rule |
|---|---|
| Timeouts | Connect + request, from the latency budget; propagate deadlines |
| Retries | One layer, idempotent + transient only, exponential backoff + **full jitter**, retry budget |
| Circuit breaker | Fail fast on high failure rate; one probe in half-open |
| Bulkhead | Bounded concurrency + bounded queue per dependency |
| Fallback | Decided with product; stale over nothing for reads; fail closed for security 🔒 |
| Load shedding | On concurrency/queue time; by criticality; drop already-abandoned requests |

**Full jitter:** `delay = random(0, min(cap, base × 2^attempt))`. ⚠️ 3 retries × 4 layers = 4⁴ = 256 calls.

## Rate Limiting

→ [Ch 29](../chapters/29-rate-limiting-load-shedding.md)

| Algorithm | State/key | Boundary burst | Good for |
|---|---|---|---|
| Fixed window | 1 counter | ⚠️ up to 2× | Coarse, cheap |
| Sliding log | 1 entry/request | None | Small exact limits (logins) |
| Sliding window counter | 2 counters | Small | General API limits |
| Token bucket / GCRA | 2 numbers / 1 timestamp | Up to bucket size | Most APIs |
| Leaky bucket | Queue | Smoothed | Shaping to a fixed-rate downstream |

| Rate limiting | Load shedding |
|---|---|
| Per client, configured limit | Global, measured overload |
| `429` + `Retry-After` | `503` or degraded response |

## Deployment

→ [Ch 31](../chapters/31-deployment-change.md)

| Strategy | Blast radius | Rollback |
|---|---|---|
| Rolling | Grows batch by batch | Roll back in batches |
| Blue/green | Everyone, at the switch | Instant switch back |
| **Canary** | 1–5% first | Route away — **the default** |
| Shadow | None (side effects off) | Nothing to roll back |

**Schema change:** expand → dual-write → backfill → switch reads → stop old writes → contract. **Flags:** deploy ≠ release. **Bad deploy:** roll back first, diagnose later.

## Disaster Recovery

→ [Ch 32](../chapters/32-multi-region-dr.md)

| Strategy | RPO | RTO | Cost |
|---|---|---|---|
| Backup and restore | Hours | Hours to a day | Lowest |
| Pilot light | Seconds–minutes | Tens of minutes–1 h | Low |
| Warm standby | Seconds | Minutes | Medium |
| Active-active | ~0–seconds | Seconds–1 min | ≈2× or more |

**Active-active without conflicts:** each record has a home region. **Backups:** point-in-time, separate account, restore-tested. ⚠️ Replication is not a backup.

## The 45-Minute Interview

→ [Ch 34](../chapters/34-design-interview-method.md)

| Minutes | Phase | Output |
|---|---|---|
| 0–5 | Requirements and scope | 3–5 use cases, quantified NFRs, explicit exclusions |
| 5–9 | Estimation | Only the numbers that decide the design |
| 9–15 | API and data model | Key endpoints, entities, access patterns |
| 15–23 | High-level design | Simplest working diagram |
| 23–40 | Deep dives | 2–3 hard sub-problems: mechanism, numbers, trade-off |
| 40–45 | Bottlenecks, failures, 10× | What breaks first and what you'd do |

**Each case study's hard part:** shortener — key generation and cache hierarchy · feed — celebrity fan-out · chat — per-conversation ordering and sync · notifications — never twice, priorities · KV store — quorums and conflicts · video — delivery bandwidth · ride-hailing — moving-point index and claims · autocomplete — top-k trie in memory · payments — idempotency and ledger · crawler — politeness and dedup · scheduler — leases and misfires · editor — OT/CRDT convergence · ticketing — contention and the waiting room · metrics — cardinality and compression.

## The Traps Worth Memorising

| Trap | Reality | Chapter |
|---|---|---|
| "Average latency is fine" | The tail is what users with many requests feel | 3 |
| "70% CPU = 30% headroom" | Response time is already 3.3× service time | 3 |
| "Three replicas = highly available" | Not from a bad deploy to all three | 4, 31 |
| "Replicated = backed up" | Replication copies the `DELETE` | 4, 32 |
| "`no-cache` means don't cache" | It means revalidate | 6 |
| "Round robin is fine" | One slow backend's queue grows unbounded | 7 |
| "`OFFSET` pagination is fine" | Slow at depth, wrong under inserts | 8 |
| "Readiness should check the DB" | One DB blip removes every instance | 7 |
| "Snapshot isolation is serializable" | It allows write skew | 15 |
| "Read committed prevents lost updates" | Only for single-statement updates | 15 |
| "W + R > N = strongly consistent" | Overlap, not linearizability | 13, 20 |
| "We're a CP system" | The choice is per operation | 20 |
| "`hash % N` sharding" | Resizing moves almost every key | 14 |
| "90% hit ratio protects the DB" | Until the cache restarts | 16 |
| "Order by timestamp" | Clocks drift and jump | 19, 22 |
| "We hold the lock" | Not after a GC pause, without fencing | 21 |
| "Kafka is exactly-once" | Inside Kafka only | 23, 24 |
| "Write DB, then publish" | Dual write — use an outbox | 23 |
| "Retry on every layer" | Multiplies load on the struggling dependency | 28 |
| "Backoff is enough" | Without jitter, retries stay synchronised | 28 |
| "Shed on CPU" | Shed on concurrency or queue time | 29 |
| "`user_id` as a metric label" | Cardinality explosion | 30, 48 |
| "Alert on high CPU" | Alert on user-facing symptoms | 30 |
| "Microservices from day one" | Fixed premium without the evidence | 27 |
| "LWW resolves conflicts" | It silently loses one write | 13, 39 |

---

**Next:** [Appendix G — Glossary →](G-glossary.md)
