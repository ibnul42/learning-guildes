# Appendix C — 16 Projects

Ordered easy to expert. Each names the chapters it exercises, the hard requirements, how to prove it works, stretch goals, and a realistic time estimate.

**No solutions.** That's deliberate. A system you've been shown is a diagram; a system you've built, measured, and broken is understanding. Build each one badly first, measure it, and then fix what the numbers say is wrong.

**Rules that apply to every project here:**

- **Write a one-page design document first** (→ [Ch 1](../chapters/01-what-system-design-is.md)): goals, non-goals, quantified requirements, the estimate, and the alternative you rejected.
- **Measure.** Every project has a load test, open-loop at a fixed arrival rate (→ [Ch 3](../chapters/03-latency-throughput-queues.md)), and reports p50/p99 from a histogram, not averages.
- **Break it on purpose.** Kill a process, add latency, drop messages, and write down what happened. A project isn't done until you've watched it fail.
- **Every network call has a timeout; every retry is bounded and jittered; every consumer is idempotent.**
- **Run locally.** Docker Compose is enough for every project here. No cloud account is required, though several are better with one.

Estimates assume you're comfortable building a web API and a database schema. Double them if containers, a message broker, or load testing are new to you.

---

## Contents

| # | Project | Difficulty | Chapters | Time |
|---|---------|-----------|----------|------|
| 1 | [Capacity Model](#1-capacity-model) | Easy | 2, 3, 4 | 4–6 h |
| 2 | [URL Shortener With a Cache Hierarchy](#2-url-shortener-with-a-cache-hierarchy) | Easy | 8, 16, 35 | 8–12 h |
| 3 | [Rate-Limited API Gateway](#3-rate-limited-api-gateway) | Easy | 7, 29 | 8–12 h |
| 4 | [Read-Your-Writes Replica Routing](#4-read-your-writes-replica-routing) | Medium | 13, 20 | 10–14 h |
| 5 | [Direct-to-Storage Upload Service](#5-direct-to-storage-upload-service) | Medium | 17 | 10–14 h |
| 6 | [Outbox and Idempotent Consumers](#6-outbox-and-idempotent-consumers) | Medium | 23, 24 | 12–16 h |
| 7 | [Resilient Dependency Client](#7-resilient-dependency-client) | Medium | 19, 28 | 10–14 h |
| 8 | [Search Index Kept in Sync](#8-search-index-kept-in-sync) | Medium | 11, 18 | 14–20 h |
| 9 | [Real-Time Notification Hub](#9-real-time-notification-hub) | Medium | 9, 38 | 14–20 h |
| 10 | [Sharded Key-Value Service](#10-sharded-key-value-service) | Hard | 14, 21 | 20–30 h |
| 11 | [Event-Time Stream Aggregator](#11-event-time-stream-aggregator) | Hard | 25 | 16–24 h |
| 12 | [Durable Job Scheduler](#12-durable-job-scheduler) | Hard | 21, 45 | 20–30 h |
| 13 | [Hybrid Fan-Out Feed](#13-hybrid-fan-out-feed) | Hard | 12, 16, 36 | 20–30 h |
| 14 | [Ticket On-Sale](#14-ticket-on-sale) | Hard | 15, 29, 47 | 24–36 h |
| 15 | [Dynamo-Style Store](#15-dynamo-style-store) | Expert | 13, 22, 39 | 40–60 h |
| 16 | [Production-Grade Service](#16-production-grade-service) | Expert | 4, 30–32 | 40–80 h |

---

## 1. Capacity Model

**Chapters:** 2, 3, 4 · **Difficulty:** Easy · **Time:** 4–6 h

Build a small command-line tool or spreadsheet-like script that turns product assumptions into infrastructure numbers.

**Requirements**

- Inputs: daily active users, actions per user per day by type, read/write mix, object sizes, peak factor, retention, replication factor.
- Outputs: average and peak requests per second per action, storage after 1, 3, and 5 years, egress bandwidth, cache size for a stated hot fraction, and concurrency via Little's law for a stated latency.
- An availability calculator for a path of components in series and parallel.
- Every output line shows its formula, so a reader can check it.

**Prove it:** reproduce the estimates of three case studies (35, 37, 48) to within the chapters' rounding, and explain any difference.

**Stretch:** a "what breaks first" report that compares each number against a configurable per-node capacity table; a sensitivity view showing which input moves the result most.

---

## 2. URL Shortener With a Cache Hierarchy

**Chapters:** 8, 16, 35 · **Difficulty:** Easy · **Time:** 8–12 h

**Requirements**

- `POST /links` with an idempotency key; `GET /:key` redirects with `302`.
- Collision-free key generation: either range leasing with a permutation, or random keys with a conditional insert. Justify the choice in your design doc.
- Read path: in-process LRU → Redis → database, with negative caching for unknown keys and single-flight on misses.
- Expiry and deletion invalidate every layer within a stated bound.
- Click events recorded asynchronously; redirects never wait on analytics.

**Prove it:** a load test at 10× your write rate in redirects with a Zipf-distributed key popularity. Report hit ratio per layer, p99 redirect latency, and database queries per second — then restart Redis mid-test and show what the database saw.

**Stretch:** abuse controls (target validation, creation rate limits, takedown propagation); a CDN-style edge cache in front with short TTLs.

---

## 3. Rate-Limited API Gateway

**Chapters:** 7, 29 · **Difficulty:** Easy · **Time:** 8–12 h

**Requirements**

- A reverse proxy in front of three instances of a toy service, balancing with power-of-two-choices on outstanding requests.
- Per-API-key token buckets stored in Redis and updated atomically (one script per check), with `429`, `Retry-After`, and rate-limit headers.
- A global concurrency limit that sheds with `503` before the backends saturate.
- Health checks with passive outlier ejection.

**Prove it:** make one backend 10× slower and show the share of traffic it receives with round robin versus P2C. Then overload the gateway and show that p99 for admitted requests stays flat while excess is shed.

**Stretch:** per-tenant fair queueing; a local-approximation mode that keeps working when Redis is down, with its measured inaccuracy documented.

---

## 4. Read-Your-Writes Replica Routing

**Chapters:** 13, 20 · **Difficulty:** Medium · **Time:** 10–14 h

**Requirements**

- PostgreSQL primary plus two streaming replicas.
- A data-access layer that sends writes to the primary and reads to replicas, except that a session that wrote recently reads only from replicas that have replayed past its last write's LSN, falling back to the primary.
- Monotonic reads within a session.
- Replicas lagging beyond a threshold are removed from rotation.

**Prove it:** inject replication lag (pause replay on one replica) and write a test that edits a profile and immediately reads it 1,000 times. Zero stale reads with the router; count the stale reads without it.

**Stretch:** make the guarantee work across a user's devices; publish the primary-fallback rate as a metric and alert on it.

---

## 5. Direct-to-Storage Upload Service

**Chapters:** 17 · **Difficulty:** Medium · **Time:** 10–14 h

**Requirements**

- Pre-signed URLs for upload and download against an S3-compatible store (MinIO is fine); the API server never handles file bytes.
- Multipart uploads for large files, resumable after a client restart.
- A `pending → active` state machine in the database, driven by storage event notifications or a completion call that verifies the object.
- A reaper that removes stale pending rows, orphaned objects, and incomplete multipart uploads.
- Content-addressed storage with deduplication of identical files.

**Prove it:** upload a 2 GB file over a throttled connection, kill the client halfway, resume, and verify the checksum. Then crash the API between "object uploaded" and "row activated" and show the system converges.

**Stretch:** lifecycle tiering with a cost estimate; image thumbnails generated asynchronously and idempotently.

---

## 6. Outbox and Idempotent Consumers

**Chapters:** 23, 24 · **Difficulty:** Medium · **Time:** 12–16 h

**Requirements**

- An orders service that writes an order and an `OrderPlaced` event in one transaction (transactional outbox).
- A relay that publishes outbox rows to a broker (Kafka, Redpanda, NATS JetStream, or RabbitMQ) at least once, in order per order ID.
- Two consumers: one naturally idempotent (sets state), one that uses an inbox table to make a non-idempotent effect happen once.
- Retries with backoff, a dead-letter queue, and a redrive tool.

**Prove it:** a chaos script that kills the relay and consumers at random during a run of 100,000 orders, and a checker that proves every order produced exactly one effect in each consumer. Report consumer lag in seconds throughout.

**Stretch:** replace the relay with CDC (Debezium or logical replication); add a poison message and show it reaching the DLQ without blocking its partition for long.

---

## 7. Resilient Dependency Client

**Chapters:** 19, 28 · **Difficulty:** Medium · **Time:** 10–14 h

**Requirements**

- A client library wrapping calls to a flaky dependency with: connect and request timeouts, deadline propagation, retries with full jitter and a retry budget, a circuit breaker, and a bulkhead.
- A fault-injecting proxy (or Toxiproxy) between client and dependency that can add latency, errors, and hangs.
- Metrics for each mechanism: retries, breaker state, bulkhead rejections.

**Prove it:** run the same load with and without the library while the dependency goes from healthy to 5-second hangs to 100% errors and back. Plot caller p99, caller error rate, and load on the dependency. The library should cap load amplification and recover without a restart.

**Stretch:** hedged requests for idempotent reads, with a measured effect on p99; an adaptive concurrency limit instead of a fixed bulkhead.

---

## 8. Search Index Kept in Sync

**Chapters:** 11, 18 · **Difficulty:** Medium · **Time:** 14–20 h

**Requirements**

- A product catalogue in PostgreSQL as the source of truth; an OpenSearch or Elasticsearch index derived from it via a change stream.
- Index writes carry external versions so redelivery and reordering can't regress a document; deletes are propagated.
- Reads and writes go through aliases; a reindex job builds a new index from a snapshot at a known stream position, catches up, verifies counts, and swaps the alias.
- Relevance: BM25 with field boosts, plus filters and facets.

**Prove it:** run a reindex with a mapping change while a writer updates 100 products per second, and show zero failed queries and zero lost updates (compare every document to the database afterwards).

**Stretch:** a nightly reconciliation job that finds and repairs drift; typo tolerance and synonyms with measured effect on a small set of judged queries.

---

## 9. Real-Time Notification Hub

**Chapters:** 9, 38 · **Difficulty:** Medium · **Time:** 14–20 h

**Requirements**

- Producers submit notifications with idempotency keys; a policy step applies opt-outs, quiet hours in the user's time zone, and frequency caps.
- Delivery to connected browsers over SSE through a gateway tier, with a routing registry so any service can reach any connected user.
- Durable, sequenced history per user; reconnecting clients resume with `Last-Event-ID` and miss nothing.
- Separate queues for critical and bulk traffic.

**Prove it:** 50,000 simulated SSE clients (from a load tool) while a bulk campaign of 1 M notifications runs; show that critical notifications' p99 latency is unaffected. Restart a gateway and show reconnects spread out and no messages are lost or duplicated.

**Stretch:** a digest mode; an email "provider" stub with rate limits, failures, and failover to a second stub.

---

## 10. Sharded Key-Value Service

**Chapters:** 14, 21 · **Difficulty:** Hard · **Time:** 20–30 h

**Requirements**

- A key-value API in front of several storage nodes, with keys mapped to a fixed number of slots and slots assigned to nodes.
- The slot map lives in etcd; routers watch it and route by it.
- Online slot moves: copy, catch up, briefly block writes to the slot, switch ownership, and redirect stale clients.
- A move coordinator that holds a fenced lease, so two coordinators can never move the same slot.

**Prove it:** add a node under continuous load and show that only the moved slots' keys move, no writes are lost, and p99 stays within a stated bound during the move. Kill the coordinator mid-move and show the next one resumes or rolls back safely.

**Stretch:** split hot slots automatically; replicate each slot to two nodes.

---

## 11. Event-Time Stream Aggregator

**Chapters:** 25 · **Difficulty:** Hard · **Time:** 16–24 h

**Requirements**

- Consume a partitioned stream of click events with event timestamps, some out of order and some late.
- Tumbling one-minute windows per key, emitted when the watermark passes; allowed lateness produces corrected results.
- State checkpointed together with input offsets; recovery after a crash produces the same results as an uninterrupted run.
- Idle-partition detection so one quiet partition doesn't stall output.

**Prove it:** generate a deterministic event stream with known per-window counts, crash the job at random points, and compare its output with the expected counts. Then replay the whole stream into a fresh job and show identical output.

**Stretch:** a stream–table join against a changelog-fed local table; exactly-once output to a database using transactional or idempotent writes.

---

## 12. Durable Job Scheduler

**Chapters:** 21, 45 · **Difficulty:** Hard · **Time:** 20–30 h

**Requirements**

- One-off and recurring jobs (cron expressions with an IANA time zone), stored in PostgreSQL.
- Workers claim due jobs with `FOR UPDATE SKIP LOCKED` and a lease; each claim carries a fencing token checked on heartbeat and completion.
- Expired leases are reclaimed and counted as attempts; retries back off with jitter; poison jobs dead-letter.
- Misfire policies (fire-all, fire-once, skip) and correct DST handling.
- Per-tenant fairness so one tenant's burst can't delay everyone else.

**Prove it:** schedule 1 M jobs at the same second across 100 tenants with 20 workers; kill workers randomly; prove every job ran at least once, report duplicates, and show per-tenant start-latency percentiles. Include a test for the 01:30 occurrence on a fall-back day.

**Stretch:** time-bucketed storage for very large backlogs; a dashboard of due-versus-started lag.

---

## 13. Hybrid Fan-Out Feed

**Chapters:** 12, 16, 36 · **Difficulty:** Hard · **Time:** 20–30 h

**Requirements**

- Users, follows, and posts with a skewed follower distribution (a few accounts with 1 M followers).
- Fan-out on write into capped per-user timelines (Redis sorted sets or lists of post IDs) for authors below a follower threshold; fan-out on read for authors above it.
- Feed reads merge the timeline with recent posts from followed celebrities, hydrate in batches from a cache, and filter deleted and blocked content.
- Fan-out skips inactive users; their timelines are rebuilt on demand.

**Prove it:** generate 100,000 users with a power-law follow graph, post continuously, and report fan-out write rate, fan-out lag, and feed-read p99. Show the write rate with and without the threshold when a celebrity posts.

**Stretch:** two-stage ranking with a timeout fallback to chronological order; per-session pagination snapshots.

---

## 14. Ticket On-Sale

**Chapters:** 15, 29, 47 · **Difficulty:** Hard · **Time:** 24–36 h

**Requirements**

- An event with 10,000 assigned seats and 20,000 general-admission tickets.
- Seat holds via atomic conditional updates with expiry enforced in the query; GA stock in sharded counters.
- A waiting room that issues signed admission tokens at a rate tied to backend health, with randomised order for everyone who arrived before the on-sale.
- Checkout with a payment stub that is sometimes slow and sometimes ambiguous; holds that expire can never be confirmed.

**Prove it:** simulate 500,000 buyers arriving in the first minute, with a fraction of bots refreshing aggressively. Prove there's no oversell (seats sold ≤ seats, each seat to one buyer), report the time to sell out, and show the backend never exceeded its admission budget.

**Stretch:** a lottery mode; per-account and per-card purchase limits enforced across accounts.

---

## 15. Dynamo-Style Store

**Chapters:** 13, 22, 39 · **Difficulty:** Expert · **Time:** 40–60 h

**Requirements**

- At least five nodes, each able to coordinate any request.
- Consistent hashing with virtual nodes; replication factor N = 3 across distinct "zones".
- Tunable W and R per request; sloppy quorums with hinted handoff when replicas are down.
- Version vectors; concurrent writes return siblings to the client, which merges and writes back.
- Read repair, and Merkle-tree anti-entropy between replicas; tombstones with a grace period.
- Gossip-based membership with an adaptive failure detector.

**Prove it:** a Jepsen-style test harness that partitions nodes, kills processes, and skews clocks while clients read and write, then checks that no acknowledged write is lost (at W = 2, R = 2 without sloppy quorums) and that every sibling set is explained by real concurrency.

**Stretch:** a CRDT counter and set; a deterministic simulation mode that replays a failing seed.

---

## 16. Production-Grade Service

**Chapters:** 4, 30, 31, 32 · **Difficulty:** Expert · **Time:** 40–80 h

Take any earlier project — or a real service you own — and make it operable.

**Requirements**

- SLIs and SLOs written down, with multi-window burn-rate alerts and a runbook for each alert.
- Metrics (RED and USE), structured logs correlated by trace ID, and distributed traces propagated through every queue.
- Canary deploys judged automatically against a baseline; feature flags for risky behaviour; expand–migrate–contract for one real schema change.
- Point-in-time backups to a separate account, with a timed restore drill.
- A second region in warm-standby with a written failover procedure, fenced promotion, and a measured RTO and RPO.

**Prove it:** run a game day. Inject three failures you didn't tell yourself about in advance (have someone else choose them), respond using only your dashboards and runbooks, and write a blameless postmortem for each with what the system and the process got wrong.

**Stretch:** active-active with home regions; continuous profiling; a cost dashboard per request type.

---

**Next:** [Appendix D — Roadmap →](D-roadmap.md)
