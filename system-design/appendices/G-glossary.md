# Appendix G — Glossary

Every term this book relies on, alphabetical. Each entry gives the precise meaning the book uses and links to the chapter that owns the concept, then to the chapters that apply it.

[A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) ·
[J](#j) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) ·
[S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [X](#x) · [Z](#z)

---

## A

**ABAC (Attribute-Based Access Control)** — Authorization decided from attributes of the subject, resource, action, and environment ("may read if same region and within business hours"). → [Ch 33](../chapters/33-security-architecture.md)

**Access pattern** — A named way data is read or written, with its rate and consistency need ("orders by customer, newest first, 2k/s"). The input from which data stores, keys, and indexes are chosen. → [Ch 11](../chapters/11-choosing-a-data-store.md), [Ch 12](../chapters/12-data-modeling.md)

**ACID** — Atomicity (abortability), consistency (application invariants hold), isolation (concurrent transactions don't see each other's partial work), durability (committed data survives crashes). → [Ch 15](../chapters/15-transactions-isolation.md)

**Active-active** — Several regions serve traffic and accept writes at once. Conflicts are avoided by giving each record a home region. → [Ch 32](../chapters/32-multi-region-dr.md)

**Active-passive** — One region serves; another stands by with replicated data and takes over on failover. → [Ch 32](../chapters/32-multi-region-dr.md)

**Adaptive bitrate (ABR)** — Streaming where the player picks each segment's quality from measured throughput and buffer level. → [Ch 40](../chapters/40-video-streaming.md)

**Alias (search)** — A stable name pointing at a concrete index, so reindexing can swap indexes atomically without clients changing. → [Ch 18](../chapters/18-search.md)

**Allowed lateness** — How long a stream processor keeps a window's state after the watermark passes it, so late events produce corrections instead of being dropped. → [Ch 25](../chapters/25-stream-batch-processing.md)

**Amdahl's law** — Speed-up from parallelism is capped by the fraction of work that is serial. → [Ch 3](../chapters/03-latency-throughput-queues.md)

**Amplification (read, write, space)** — Physical bytes read, written, or stored per logical byte. The axis on which storage engines differ. → [Ch 10](../chapters/10-storage-engines.md)

**Anti-entropy** — Background comparison and repair of replicas, typically by exchanging Merkle-tree hashes. → [Ch 39](../chapters/39-key-value-store.md)

**Anycast** — Announcing the same IP address from many locations, so routing delivers each client to the nearest one and fails over in seconds. → [Ch 6](../chapters/06-dns-cdn-edge.md)

**At-least-once delivery** — Messages may be delivered more than once but not lost; the guarantee you get by acknowledging after processing. Requires idempotent consumers. → [Ch 24](../chapters/24-queues-logs.md)

**At-most-once delivery** — Messages may be lost but are never delivered twice; the result of acknowledging before processing. → [Ch 24](../chapters/24-queues-logs.md)

**Availability** — The fraction of time, or of requests, that a system serves correctly. Distinct from durability. → [Ch 4](../chapters/04-availability-slos.md)

## B

**B-tree** — An on-disk balanced tree of fixed-size pages updated in place, with high fanout so lookups take a few page reads. The engine of most relational databases. → [Ch 10](../chapters/10-storage-engines.md)

**Backoff (exponential)** — Waiting longer after each failed attempt — base × 2ⁿ, capped — so retries don't hammer a struggling dependency. → [Ch 28](../chapters/28-resilience-patterns.md)

**Backpressure** — A signal from a consumer that it can't keep up, causing producers to slow down instead of growing a buffer. → [Ch 24](../chapters/24-queues-logs.md)

**Backup and restore** — The cheapest DR strategy: no running standby, only backups copied to another region; RPO and RTO in hours. → [Ch 32](../chapters/32-multi-region-dr.md)

**BFF (Backend for Frontend)** — A service tailored to one client type, aggregating calls to backend services. → [Ch 27](../chapters/27-service-architecture.md)

**Blast radius** — How much of the system or user base one failure or bad change can affect. Reduced by cells, canaries, and bulkheads. → [Ch 4](../chapters/04-availability-slos.md), [Ch 31](../chapters/31-deployment-change.md)

**Bloom filter** — A bit array with k hash functions answering "definitely not present" or "possibly present", using ~10 bits per item for 1% false positives. → [Ch 10](../chapters/10-storage-engines.md), [Ch 44](../chapters/44-web-crawler.md)

**Blue/green deployment** — Running the new version beside the old and switching all traffic at once, with instant switch-back. → [Ch 31](../chapters/31-deployment-change.md)

**BM25** — The standard text relevance function: rewards rare terms, saturates term frequency, and normalises for document length. → [Ch 18](../chapters/18-search.md)

**Bounded context** — A boundary within which a domain model has one consistent meaning; a natural service or module boundary. → [Ch 27](../chapters/27-service-architecture.md)

**Bulkhead** — A separate bounded pool of resources per dependency, so one slow dependency can't exhaust everything. → [Ch 28](../chapters/28-resilience-patterns.md)

**Burn rate** — How fast an SLO's error budget is being consumed, relative to the rate that would exactly exhaust it over the window. → [Ch 30](../chapters/30-observability.md)

## C

**Cache-aside** — The application reads the cache, fills it from the database on a miss, and invalidates on write. The default caching pattern. → [Ch 16](../chapters/16-caching.md)

**Cache key** — The value identifying a cached entry. Must include everything that changes the response, or the cache leaks data between users. → [Ch 6](../chapters/06-dns-cdn-edge.md), [Ch 16](../chapters/16-caching.md)

**Canary release** — Exposing a new version to a small share of traffic first and expanding only if it's measurably healthy. → [Ch 31](../chapters/31-deployment-change.md)

**CAP theorem** — During a network partition, a replicated system must choose, per operation, between linearizability and availability. → [Ch 20](../chapters/20-consistency-models.md)

**Cardinality (metrics)** — The number of distinct label combinations, each a separate time series. High cardinality drives metrics-system cost. → [Ch 30](../chapters/30-observability.md), [Ch 48](../chapters/48-metrics-monitoring.md)

**Causal consistency** — Operations related by cause and effect are seen in that order by everyone; concurrent ones may be seen in different orders. → [Ch 20](../chapters/20-consistency-models.md)

**CDC (Change Data Capture)** — Streaming a database's committed changes, usually from its log, to other systems. → [Ch 11](../chapters/11-choosing-a-data-store.md), [Ch 23](../chapters/23-distributed-transactions.md)

**CDN (Content Delivery Network)** — A network of edge caches near users that serves content without reaching the origin. → [Ch 6](../chapters/06-dns-cdn-edge.md)

**Cell (architecture)** — An independent, complete copy of a service stack serving a subset of users, limiting blast radius. → [Ch 4](../chapters/04-availability-slos.md), [Ch 31](../chapters/31-deployment-change.md)

**Checkpoint (stream processing)** — A consistent snapshot of operator state together with input offsets, from which a job recovers. → [Ch 25](../chapters/25-stream-batch-processing.md)

**Choreography** — Services reacting to each other's events with no central coordinator. → [Ch 23](../chapters/23-distributed-transactions.md), [Ch 26](../chapters/26-event-driven-architecture.md)

**Circuit breaker** — A wrapper that fails calls immediately after a dependency's failure rate crosses a threshold, then probes for recovery. → [Ch 28](../chapters/28-resilience-patterns.md)

**Coalescing** — Replacing queued updates for the same key with the latest, or batching many increments into one write. → [Ch 9](../chapters/09-real-time-delivery.md), [Ch 12](../chapters/12-data-modeling.md)

**Column store** — Storage laid out column by column, making scans of a few columns over billions of rows cheap. → [Ch 10](../chapters/10-storage-engines.md)

**Compaction** — Merging LSM-tree files to discard obsolete versions and tombstones; in time-series stores, merging blocks. → [Ch 10](../chapters/10-storage-engines.md), [Ch 48](../chapters/48-metrics-monitoring.md)

**Compensation** — An action that semantically undoes a completed saga step (a refund for a charge). → [Ch 23](../chapters/23-distributed-transactions.md)

**Consensus** — Getting a group of nodes to agree on a sequence of values despite crashes and message loss, as long as a majority is up. → [Ch 21](../chapters/21-consensus-coordination.md)

**Consistent hashing** — Placing nodes and keys on a hash ring so adding or removing a node moves only about 1/N of the keys. → [Ch 14](../chapters/14-partitioning.md), [Ch 39](../chapters/39-key-value-store.md)

**Consistent prefix reads** — Readers see writes in an order consistent with causality — never an answer before its question. → [Ch 13](../chapters/13-replication.md)

**Consumer group** — A set of consumers sharing a log's partitions, each partition read by one member. → [Ch 24](../chapters/24-queues-logs.md)

**Consumer lag** — How far a consumer is behind the head of a queue or log, best measured in time. → [Ch 24](../chapters/24-queues-logs.md)

**Coordinated omission** — A load-testing error where a closed-loop generator stops sending during stalls, hiding the slowest responses. → [Ch 3](../chapters/03-latency-throughput-queues.md)

**CQRS (Command Query Responsibility Segregation)** — Separating the model that enforces invariants on writes from query-shaped read models. → [Ch 26](../chapters/26-event-driven-architecture.md)

**CRDT (Conflict-free Replicated Data Type)** — A data type whose concurrent updates always merge deterministically, so replicas converge without coordination. → [Ch 13](../chapters/13-replication.md), [Ch 46](../chapters/46-collaborative-editing.md)

**Crypto-shredding** — Deleting data by destroying the key it was encrypted with. → [Ch 26](../chapters/26-event-driven-architecture.md), [Ch 33](../chapters/33-security-architecture.md)

**Cursor pagination** — Paging by "items after this position in a total order" rather than by offset. → [Ch 8](../chapters/08-api-design.md)

## D

**Data residency** — Requirements that certain data stays within a jurisdiction. → [Ch 32](../chapters/32-multi-region-dr.md)

**Dead-letter queue (DLQ)** — Where messages go after exhausting retries, for inspection and redrive. → [Ch 24](../chapters/24-queues-logs.md)

**Deadline propagation** — Passing the caller's remaining time budget downstream, so no service works on an abandoned request. → [Ch 28](../chapters/28-resilience-patterns.md)

**Debouncing** — Waiting for input to pause before acting — sending an autocomplete request after typing stops for ~100 ms. → [Ch 42](../chapters/42-search-autocomplete.md)

**Delta-of-delta encoding** — Storing the change in the difference between consecutive timestamps; regular intervals compress to almost nothing. → [Ch 48](../chapters/48-metrics-monitoring.md)

**Denormalisation** — Storing copies of data to avoid joins on a hot read path, accepting the cost of keeping copies updated. → [Ch 12](../chapters/12-data-modeling.md)

**Dirty read** — Reading another transaction's uncommitted write. → [Ch 15](../chapters/15-transactions-isolation.md)

**Distributed monolith** — Services that must deploy together, share databases, or call each other in deep synchronous chains. → [Ch 27](../chapters/27-service-architecture.md)

**Double-entry ledger** — Bookkeeping where every transaction is a set of postings to accounts that sum to zero. → [Ch 43](../chapters/43-payment-system.md)

**Downsampling** — Reducing time-series resolution for older data, keeping aggregates such as min, max, sum, and count. → [Ch 48](../chapters/48-metrics-monitoring.md)

**Drain (connection draining)** — Letting in-flight requests finish on an instance being removed, while sending it no new ones. → [Ch 7](../chapters/07-load-balancing.md)

**Dual write** — Writing to two systems (a database and a broker) as separate steps, so a crash between them leaves them inconsistent. → [Ch 23](../chapters/23-distributed-transactions.md)

**Durability** — The property that committed data survives failures. Distinct from availability. → [Ch 4](../chapters/04-availability-slos.md), [Ch 10](../chapters/10-storage-engines.md)

## E

**Edge computing** — Running small pieces of logic at CDN points of presence. → [Ch 6](../chapters/06-dns-cdn-edge.md)

**Envelope encryption** — Encrypting data with a data key, and the data key with a master key held in a KMS. → [Ch 33](../chapters/33-security-architecture.md)

**Error budget** — The allowed unreliability under an SLO (1 − SLO), spent by failures and risky changes. → [Ch 4](../chapters/04-availability-slos.md)

**ETag** — A version identifier for a resource, used for cache revalidation and, with `If-Match`, for optimistic concurrency. → [Ch 6](../chapters/06-dns-cdn-edge.md), [Ch 8](../chapters/08-api-design.md)

**Event** — A record of something that has happened, named in the past tense. Cannot be refused. → [Ch 26](../chapters/26-event-driven-architecture.md)

**Event-carried state transfer** — Events that carry the data consumers need, so they don't call back to the source. → [Ch 26](../chapters/26-event-driven-architecture.md)

**Event sourcing** — Storing state as the sequence of events that produced it and deriving current state by folding them. → [Ch 26](../chapters/26-event-driven-architecture.md)

**Event time** — When an event actually occurred, as opposed to when it is processed. → [Ch 25](../chapters/25-stream-batch-processing.md)

**Eventual consistency** — If writes stop, replicas eventually converge. Says nothing about what reads return meanwhile. → [Ch 20](../chapters/20-consistency-models.md)

**Exactly-once (effect)** — An operation's effect happening once, built from at-least-once delivery plus idempotency at each step. → [Ch 23](../chapters/23-distributed-transactions.md)

**Expand–migrate–contract** — Changing a schema in compatible steps: add the new form, migrate data and code, then remove the old. → [Ch 31](../chapters/31-deployment-change.md)

**External consistency** — Spanner's term for linearizability across a globally distributed database, achieved with bounded clock uncertainty. → [Ch 22](../chapters/22-clocks-ordering-ids.md)

## F

**Fail closed / fail open** — Whether a check denies (closed) or allows (open) when its dependency is unavailable. Security checks fail closed. → [Ch 28](../chapters/28-resilience-patterns.md), [Ch 29](../chapters/29-rate-limiting-load-shedding.md)

**Failover** — Promoting a standby to replace a failed primary, in a database or a region. → [Ch 13](../chapters/13-replication.md), [Ch 32](../chapters/32-multi-region-dr.md)

**Fallback** — A pre-decided degraded behaviour when a dependency fails. → [Ch 28](../chapters/28-resilience-patterns.md)

**Fan-out** — One request or event producing many downstream calls or writes. On write: precomputing timelines; on read: assembling them. → [Ch 3](../chapters/03-latency-throughput-queues.md), [Ch 36](../chapters/36-news-feed.md)

**Feature flag** — A runtime switch that enables behaviour independently of deployment. → [Ch 31](../chapters/31-deployment-change.md)

**Fencing token** — A monotonically increasing number issued with each lease, which the protected resource checks to reject stale holders. → [Ch 21](../chapters/21-consensus-coordination.md)

**Frontier (crawler)** — The set of URLs waiting to be fetched, organised by host for politeness. → [Ch 44](../chapters/44-web-crawler.md)

**`fsync`** — The system call forcing written data to stable storage; its latency bounds commit latency. → [Ch 10](../chapters/10-storage-engines.md)

**Full jitter** — Backoff where each delay is random between zero and the exponential ceiling. → [Ch 28](../chapters/28-resilience-patterns.md)

## G

**Gateway (API)** — An edge service handling routing, authentication, and rate limiting for backend services. → [Ch 27](../chapters/27-service-architecture.md)

**Gateway (connection)** — A tier holding long-lived client connections (WebSocket, SSE) and routing messages to them. → [Ch 9](../chapters/09-real-time-delivery.md), [Ch 37](../chapters/37-chat-messaging.md)

**GCRA (Generic Cell Rate Algorithm)** — A token-bucket-equivalent rate limiter storing one timestamp per key. → [Ch 29](../chapters/29-rate-limiting-load-shedding.md)

**Geohash** — Encoding a location as a string by alternately bisecting longitude and latitude; nearby points usually share a prefix. → [Ch 41](../chapters/41-ride-hailing-proximity.md)

**Global secondary index** — An index partitioned by the indexed value, so reads are targeted but writes span partitions. → [Ch 14](../chapters/14-partitioning.md)

**Gossip** — Nodes periodically exchanging state with random peers, spreading membership and health information. → [Ch 39](../chapters/39-key-value-store.md)

**Graceful degradation** — Continuing to serve core functionality with reduced features during partial failure. → [Ch 28](../chapters/28-resilience-patterns.md)

## H

**Half-open** — A circuit breaker's probing state, letting limited traffic through to test recovery. → [Ch 28](../chapters/28-resilience-patterns.md)

**Head-of-line blocking** — One slow or lost item delaying everything queued behind it — in TCP, HTTP/1.1, or a log partition. → [Ch 5](../chapters/05-networking.md), [Ch 24](../chapters/24-queues-logs.md)

**Health check** — A probe deciding whether an instance should receive traffic (readiness) or be restarted (liveness). → [Ch 7](../chapters/07-load-balancing.md)

**Hedged request** — Sending a duplicate request after a short delay and using whichever answers first, to cut tail latency. → [Ch 3](../chapters/03-latency-throughput-queues.md), [Ch 28](../chapters/28-resilience-patterns.md)

**Hinted handoff** — Writing a down replica's data to another node with a hint, to be handed back when it recovers. → [Ch 39](../chapters/39-key-value-store.md)

**Hit ratio** — The fraction of lookups served from a cache. → [Ch 16](../chapters/16-caching.md)

**HLC (Hybrid Logical Clock)** — A timestamp combining physical time with a logical counter: causal, close to wall time, 64 bits. → [Ch 22](../chapters/22-clocks-ordering-ids.md)

**Hot key / hot partition** — A key or partition receiving disproportionate traffic, capping throughput at one node. → [Ch 12](../chapters/12-data-modeling.md), [Ch 14](../chapters/14-partitioning.md)

**HTTP/3** — HTTP over QUIC: independent streams, one-round-trip setup, and connection migration across IP changes. → [Ch 5](../chapters/05-networking.md)

## I

**Idempotency** — Applying an operation more than once has the same effect as applying it once. → [Ch 8](../chapters/08-api-design.md), [Ch 23](../chapters/23-distributed-transactions.md)

**Idempotency key** — A client-generated identifier letting a server recognise and replay a retried request instead of repeating it. → [Ch 8](../chapters/08-api-design.md)

**Inbox table** — Processed-message IDs stored in the same transaction as a consumer's state change, for deduplication. → [Ch 23](../chapters/23-distributed-transactions.md)

**Inverted index** — A map from terms to the documents containing them; the core of full-text search. → [Ch 18](../chapters/18-search.md)

**Isolation level** — The set of concurrency anomalies a database prevents: read committed, snapshot/repeatable read, serializable. → [Ch 15](../chapters/15-transactions-isolation.md)

## J

**Jitter** — Randomness added to delays (backoff, expiry, schedules) so many clients don't act in lockstep. → [Ch 16](../chapters/16-caching.md), [Ch 28](../chapters/28-resilience-patterns.md), [Ch 45](../chapters/45-job-scheduler.md)

## K

**Kappa architecture** — One streaming pipeline; reprocessing replays the retained log into a new job. → [Ch 25](../chapters/25-stream-batch-processing.md)

**Keep-alive** — Reusing a TCP/TLS connection for many requests, avoiding handshake round trips. → [Ch 5](../chapters/05-networking.md)

## L

**L4 / L7 load balancing** — Balancing connections at the transport layer versus requests at the application layer. → [Ch 7](../chapters/07-load-balancing.md)

**Lambda architecture** — Parallel batch and streaming pipelines whose results are merged. → [Ch 25](../chapters/25-stream-batch-processing.md)

**Lamport clock** — A counter giving a total order consistent with causality, but unable to detect concurrency. → [Ch 22](../chapters/22-clocks-ordering-ids.md)

**Last-write-wins (LWW)** — Resolving conflicts by keeping the write with the highest timestamp, silently discarding the other. → [Ch 13](../chapters/13-replication.md), [Ch 39](../chapters/39-key-value-store.md)

**Latency budget** — The share of a user-facing latency target allotted to each step on the critical path. → [Ch 3](../chapters/03-latency-throughput-queues.md)

**Leader (replication)** — The replica that accepts writes and orders them for followers. → [Ch 13](../chapters/13-replication.md)

**Leaderless replication** — Any replica accepts writes; clients read and write quorums. → [Ch 13](../chapters/13-replication.md), [Ch 39](../chapters/39-key-value-store.md)

**Lease** — A time-limited grant of a right (leadership, a job, a lock), expiring unless renewed. → [Ch 21](../chapters/21-consensus-coordination.md), [Ch 45](../chapters/45-job-scheduler.md)

**Linearizability** — Replicated data behaves like a single copy, respecting real-time order. → [Ch 20](../chapters/20-consistency-models.md)

**Little's law** — Items in a system = arrival rate × time each spends there (L = λW). → [Ch 2](../chapters/02-estimation.md)

**Load shedding** — Rejecting work during measured overload to protect the system's capacity. → [Ch 29](../chapters/29-rate-limiting-load-shedding.md)

**Local secondary index** — An index stored alongside each partition's data: cheap writes, scatter-gather reads. → [Ch 14](../chapters/14-partitioning.md)

**Lost update** — Two read-modify-write cycles on the same value, one overwriting the other. → [Ch 15](../chapters/15-transactions-isolation.md)

**LSM tree (Log-Structured Merge tree)** — A storage engine that buffers writes in memory, flushes sorted immutable files, and merges them in the background. → [Ch 10](../chapters/10-storage-engines.md)

## M

**Merkle tree** — A tree of hashes over data ranges, letting two replicas find differences by exchanging hashes. → [Ch 39](../chapters/39-key-value-store.md)

**Misfire policy** — What a scheduler does with runs missed during an outage: fire all, fire once, or skip. → [Ch 45](../chapters/45-job-scheduler.md)

**Modular monolith** — One deployable with enforced internal module boundaries and module-owned data. → [Ch 27](../chapters/27-service-architecture.md)

**Monotonic clock** — A clock that only moves forward, used for durations and timeouts. → [Ch 19](../chapters/19-distributed-fundamentals.md)

**Monotonic reads** — A client never sees older data after having seen newer. → [Ch 13](../chapters/13-replication.md), [Ch 20](../chapters/20-consistency-models.md)

**MTBF / MTTR** — Mean time between failures / mean time to recovery. Availability ≈ MTBF ÷ (MTBF + MTTR). → [Ch 4](../chapters/04-availability-slos.md)

**Multi-leader replication** — Several replicas accept writes and replicate to each other, requiring conflict resolution. → [Ch 13](../chapters/13-replication.md)

**Multipart upload** — Uploading a large object in independently retried parts. → [Ch 17](../chapters/17-object-storage.md)

**MVCC (Multi-Version Concurrency Control)** — Keeping several versions of rows so readers see a snapshot without blocking writers. → [Ch 15](../chapters/15-transactions-isolation.md)

## N

**Negative caching** — Caching "not found" results so repeated lookups for missing keys don't reach the database. → [Ch 16](../chapters/16-caching.md), [Ch 35](../chapters/35-url-shortener.md)

**Non-functional requirement** — A quantified constraint on how a system performs: latency, availability, durability, cost. → [Ch 1](../chapters/01-what-system-design-is.md)

## O

**Object storage** — Cheap, durable, HTTP-accessible storage for immutable blobs addressed by key. → [Ch 17](../chapters/17-object-storage.md)

**Observability** — The ability to answer new questions about a system's behaviour from its emitted telemetry. → [Ch 30](../chapters/30-observability.md)

**Open-loop load test** — Sending requests at a fixed arrival rate regardless of responses, avoiding coordinated omission. → [Ch 3](../chapters/03-latency-throughput-queues.md)

**Operational transformation (OT)** — Rewriting concurrent edit operations against each other so replicas converge, usually via a central server. → [Ch 46](../chapters/46-collaborative-editing.md)

**Optimistic concurrency** — Detecting conflicting writes at commit with a version check, rather than locking in advance. → [Ch 8](../chapters/08-api-design.md), [Ch 15](../chapters/15-transactions-isolation.md)

**Orchestration** — A central coordinator directing the steps of a workflow or saga. → [Ch 23](../chapters/23-distributed-transactions.md)

**Outbox (transactional)** — An event table written in the same transaction as the state change, published asynchronously. → [Ch 23](../chapters/23-distributed-transactions.md)

**Outlier ejection** — Temporarily removing a backend from rotation after it shows abnormal errors or latency. → [Ch 7](../chapters/07-load-balancing.md)

## P

**P2C (Power of two choices)** — Load balancing by sampling two backends at random and picking the less loaded. → [Ch 7](../chapters/07-load-balancing.md)

**PACELC** — If partitioned, availability or consistency; else, latency or consistency. → [Ch 20](../chapters/20-consistency-models.md)

**Partial failure** — Some components failing while others work, with no certain way to tell which. → [Ch 19](../chapters/19-distributed-fundamentals.md)

**Partition (data)** — A subset of data stored and served by one node or replica group; a shard. → [Ch 14](../chapters/14-partitioning.md)

**Partition key** — The attribute deciding which partition a record lives on. → [Ch 12](../chapters/12-data-modeling.md), [Ch 14](../chapters/14-partitioning.md)

**Partition (network)** — A network fault that splits nodes into groups unable to communicate. → [Ch 19](../chapters/19-distributed-fundamentals.md), [Ch 20](../chapters/20-consistency-models.md)

**Percentile (p50, p99)** — The latency below which that percentage of requests fall. → [Ch 3](../chapters/03-latency-throughput-queues.md)

**Phantom** — A query's result set changing because another transaction inserted matching rows. → [Ch 15](../chapters/15-transactions-isolation.md)

**Phi accrual failure detector** — A detector outputting a suspicion level from observed heartbeat intervals instead of a fixed timeout. → [Ch 19](../chapters/19-distributed-fundamentals.md)

**Pilot light** — A DR strategy with data replicating to a standby region whose compute is minimal until failover. → [Ch 32](../chapters/32-multi-region-dr.md)

**Pivot (saga)** — The step after which a saga commits to completing rather than compensating. → [Ch 23](../chapters/23-distributed-transactions.md)

**Point of presence (PoP)** — A CDN or edge location. → [Ch 6](../chapters/06-dns-cdn-edge.md)

**Poison message** — A message that fails processing every time. → [Ch 24](../chapters/24-queues-logs.md)

**Postings list** — The list of documents (and positions) containing a term in an inverted index. → [Ch 18](../chapters/18-search.md)

**Pre-signed URL** — A time-limited URL granting direct access to one object-storage operation. → [Ch 17](../chapters/17-object-storage.md)

**Progressive delivery** — Rolling out changes in stages — canary, percentages, waves across cells and regions. → [Ch 31](../chapters/31-deployment-change.md)

## Q

**QUIC** — A UDP-based transport with built-in TLS 1.3 and independent streams; the basis of HTTP/3. → [Ch 5](../chapters/05-networking.md)

**Quorum** — The number of replicas (W for writes, R for reads, of N) that must respond. W + R > N guarantees overlap. → [Ch 13](../chapters/13-replication.md), [Ch 39](../chapters/39-key-value-store.md)

## R

**Raft** — A consensus algorithm based on terms, randomised leader elections, and a majority-replicated log. → [Ch 21](../chapters/21-consensus-coordination.md)

**Rate limiting** — Capping each client's request rate against a configured limit. → [Ch 29](../chapters/29-rate-limiting-load-shedding.md)

**RBAC (Role-Based Access Control)** — Permissions assigned to roles, and roles to users. → [Ch 33](../chapters/33-security-architecture.md)

**Read committed** — Isolation that prevents dirty reads only. PostgreSQL's default. → [Ch 15](../chapters/15-transactions-isolation.md)

**Read repair** — Fixing stale replicas found during a quorum read. → [Ch 13](../chapters/13-replication.md), [Ch 39](../chapters/39-key-value-store.md)

**Read skew** — Seeing some of another transaction's changes and not others in one read. → [Ch 15](../chapters/15-transactions-isolation.md)

**Read-your-writes** — A client always sees its own committed writes. → [Ch 13](../chapters/13-replication.md), [Ch 20](../chapters/20-consistency-models.md)

**Readiness** — Whether an instance should currently receive traffic. → [Ch 7](../chapters/07-load-balancing.md)

**ReBAC (Relationship-Based Access Control)** — Authorization derived from relationship tuples between subjects and objects, in the style of Google's Zanzibar. → [Ch 33](../chapters/33-security-architecture.md)

**Rebalancing** — Moving partitions between nodes when the cluster changes. → [Ch 14](../chapters/14-partitioning.md)

**Reconciliation** — Comparing records with an external source (a PSP, a bank) and resolving breaks. → [Ch 43](../chapters/43-payment-system.md)

**Recording rule** — A precomputed metrics query stored as a new, cheaper series. → [Ch 48](../chapters/48-metrics-monitoring.md)

**Redrive** — Moving messages from a dead-letter queue back to the main queue after a fix. → [Ch 24](../chapters/24-queues-logs.md)

**Rendition** — One encoded version of a video at a given resolution and bitrate. → [Ch 40](../chapters/40-video-streaming.md)

**Replication lag** — How far a follower trails the leader. → [Ch 13](../chapters/13-replication.md)

**Retry budget** — A cap on retries as a fraction of normal traffic, preventing retry storms. → [Ch 28](../chapters/28-resilience-patterns.md)

**Robots.txt** — A site's published rules for which paths crawlers may fetch. → [Ch 44](../chapters/44-web-crawler.md)

**Rolling deployment** — Replacing instances in batches, with old and new versions running together. → [Ch 31](../chapters/31-deployment-change.md)

**RPO / RTO** — Recovery point objective (tolerable data loss) / recovery time objective (tolerable downtime). → [Ch 32](../chapters/32-multi-region-dr.md)

## S

**Saga** — A long operation split into local transactions, each with a compensation run on failure. → [Ch 23](../chapters/23-distributed-transactions.md)

**Scatter-gather** — Sending a query to all partitions and merging the results. → [Ch 14](../chapters/14-partitioning.md), [Ch 18](../chapters/18-search.md)

**Semi-synchronous replication** — The leader waits for at least one follower before acknowledging a write. → [Ch 13](../chapters/13-replication.md)

**Serializable** — Isolation guaranteeing the outcome equals some serial order of transactions. → [Ch 15](../chapters/15-transactions-isolation.md)

**Session guarantees** — Read your writes, monotonic reads, monotonic writes, and writes follow reads — promises to one client. → [Ch 20](../chapters/20-consistency-models.md)

**Shard** — See *partition (data)*. → [Ch 14](../chapters/14-partitioning.md)

**Shield (origin shield)** — A tier of CDN caches between edges and the origin, collapsing misses. → [Ch 6](../chapters/06-dns-cdn-edge.md), [Ch 40](../chapters/40-video-streaming.md)

**SimHash** — A fingerprint where similar documents have similar hashes, used for near-duplicate detection. → [Ch 44](../chapters/44-web-crawler.md)

**Single-flight** — Ensuring concurrent requests for the same key trigger one load and share its result. → [Ch 16](../chapters/16-caching.md)

**SLI / SLO / SLA** — Service level indicator (a measured ratio), objective (a target for it), agreement (a contract). → [Ch 4](../chapters/04-availability-slos.md)

**Sloppy quorum** — Counting writes to stand-in nodes toward W when home replicas are unreachable. → [Ch 39](../chapters/39-key-value-store.md)

**Slow start (load balancing)** — Ramping a new backend's share of traffic gradually while it warms up. → [Ch 7](../chapters/07-load-balancing.md)

**Snapshot isolation** — Each transaction reads from a consistent snapshot; prevents most anomalies but allows write skew. → [Ch 15](../chapters/15-transactions-isolation.md)

**Snowflake ID** — A 64-bit ID of timestamp, worker ID, and sequence. → [Ch 22](../chapters/22-clocks-ordering-ids.md)

**Split brain** — Two nodes both believing they are the leader and accepting writes. → [Ch 13](../chapters/13-replication.md), [Ch 19](../chapters/19-distributed-fundamentals.md)

**SSE (Server-Sent Events)** — A one-way HTTP stream from server to client with built-in reconnection and resume. → [Ch 9](../chapters/09-real-time-delivery.md)

**SSI (Serializable Snapshot Isolation)** — Serializability built on snapshot isolation by detecting dangerous read-write dependencies and aborting. → [Ch 15](../chapters/15-transactions-isolation.md)

**SSRF (Server-Side Request Forgery)** — Tricking a server into making requests to internal addresses. → [Ch 33](../chapters/33-security-architecture.md)

**Stale-while-revalidate** — Serving a stale cached copy while refreshing it in the background. → [Ch 6](../chapters/06-dns-cdn-edge.md), [Ch 16](../chapters/16-caching.md)

**Stampede (thundering herd)** — Many clients doing the same expensive work at once — recomputing an expired key, reconnecting, retrying. → [Ch 9](../chapters/09-real-time-delivery.md), [Ch 16](../chapters/16-caching.md)

**Static stability** — Continuing to operate on last-known-good state when a control plane or dependency is down. → [Ch 32](../chapters/32-multi-region-dr.md)

**Strangler pattern** — Migrating from a legacy system by routing functionality to new components piece by piece behind a facade. → [Ch 27](../chapters/27-service-architecture.md)

**STRIDE** — Threat categories: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege. → [Ch 33](../chapters/33-security-architecture.md)

## T

**Tail latency** — The high percentiles of latency (p99, p99.9). → [Ch 3](../chapters/03-latency-throughput-queues.md)

**Threat model** — An analysis of what attackers could do at each trust boundary and how it's mitigated. → [Ch 33](../chapters/33-security-architecture.md)

**Timeline (feed)** — A capped, precomputed list of post IDs for one user. → [Ch 36](../chapters/36-news-feed.md)

**Timing wheel** — A circular array of time buckets for scheduling very many timers cheaply. → [Ch 45](../chapters/45-job-scheduler.md)

**Token bucket** — A rate limiter allowing bursts up to the bucket size while enforcing an average refill rate. → [Ch 29](../chapters/29-rate-limiting-load-shedding.md)

**Tombstone** — A marker recording a deletion, kept until replicas and compaction have processed it. → [Ch 10](../chapters/10-storage-engines.md), [Ch 39](../chapters/39-key-value-store.md)

**Total order** — An ordering in which any two items are comparable; required for correct cursor pagination. → [Ch 8](../chapters/08-api-design.md), [Ch 22](../chapters/22-clocks-ordering-ids.md)

**Trie** — A prefix tree. With precomputed top-k at each node, it serves autocomplete in a short walk. → [Ch 42](../chapters/42-search-autocomplete.md)

**Trust boundary** — A line on an architecture diagram where data or control passes between parties with different privileges. → [Ch 33](../chapters/33-security-architecture.md)

**Two-phase commit (2PC)** — An atomic-commit protocol in which participants vote, then the coordinator decides; blocks if the coordinator fails. → [Ch 23](../chapters/23-distributed-transactions.md)

## U

**Universal Scalability Law** — Throughput as a function of nodes, including contention and pairwise coordination costs that eventually make it fall. → [Ch 3](../chapters/03-latency-throughput-queues.md)

**Utilisation** — The fraction of time a resource is busy. Queueing delay grows as 1 ÷ (1 − utilisation). → [Ch 3](../chapters/03-latency-throughput-queues.md)

**UUIDv7** — A 128-bit time-ordered UUID (RFC 9562): 48 bits of Unix milliseconds plus random bits. → [Ch 22](../chapters/22-clocks-ordering-ids.md)

## V

**Version vector** — A per-replica counter map that detects whether two versions are ordered or concurrent. → [Ch 22](../chapters/22-clocks-ordering-ids.md), [Ch 39](../chapters/39-key-value-store.md)

**Virtual nodes** — Many ring positions per physical node in consistent hashing, evening out load and rebalancing. → [Ch 14](../chapters/14-partitioning.md), [Ch 39](../chapters/39-key-value-store.md)

**Visibility timeout** — How long a received queue message stays hidden from other consumers before redelivery. → [Ch 24](../chapters/24-queues-logs.md)

## W

**Waiting room** — A queue in front of a high-demand system that admits users at a controlled rate. → [Ch 47](../chapters/47-ticketing-flash-sales.md)

**WAL (Write-Ahead Log)** — An append-only log of changes written before data pages, used for crash recovery and replication. → [Ch 10](../chapters/10-storage-engines.md), [Ch 13](../chapters/13-replication.md)

**Warm standby** — A DR strategy with a scaled-down full stack running in the standby region. → [Ch 32](../chapters/32-multi-region-dr.md)

**Watermark** — A stream processor's estimate that no events older than a given time remain. → [Ch 25](../chapters/25-stream-batch-processing.md)

**WebSocket** — A persistent, bidirectional connection upgraded from HTTP. → [Ch 9](../chapters/09-real-time-delivery.md)

**Window (stream)** — A bounded slice of an unbounded stream: tumbling, sliding, or session. → [Ch 25](../chapters/25-stream-batch-processing.md)

**Workload identity** — Credentials issued automatically to a running service (certificates, short-lived tokens), replacing static secrets. → [Ch 33](../chapters/33-security-architecture.md)

**Write skew** — Two transactions read overlapping data and write different rows, together violating an invariant. → [Ch 15](../chapters/15-transactions-isolation.md)

## X

**XOR encoding** — Compressing floating-point time-series values by storing the XOR with the previous value. → [Ch 48](../chapters/48-metrics-monitoring.md)

## Z

**Zanzibar** — Google's relationship-based authorization system and the model for ReBAC services. → [Ch 33](../chapters/33-security-architecture.md)

**Zipf distribution** — A skewed popularity distribution where a few items receive most of the traffic. → [Ch 12](../chapters/12-data-modeling.md), [Ch 36](../chapters/36-news-feed.md)
