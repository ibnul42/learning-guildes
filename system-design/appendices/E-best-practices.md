# Appendix E — Best Practices Checklist

A design-review checklist, item by item. Every line is specific enough to check against a real design document or a running system — "Every outbound call has a connect and a request timeout, set from the latency budget" rather than "handle failures properly".

Use it three ways: as a self-review before circulating a design, as a reviewer's prompt when something feels wrong but you can't name it, and as an audit of a system you've just inherited.

**Not every item applies to every system.** A prototype doesn't need multi-region failover. Skip items deliberately, and write down which ones you skipped and why.

🔒 marks items where getting it wrong is a security problem rather than a reliability or quality one.

---

## Contents

| Section | Items |
|---|---|
| [Requirements and the Design Document](#requirements-and-the-design-document) | 10 |
| [Estimation and Capacity](#estimation-and-capacity) | 9 |
| [Latency and Availability](#latency-and-availability) | 10 |
| [APIs](#apis) | 12 |
| [Networking and Load Balancing](#networking-and-load-balancing) | 11 |
| [Edge and CDN](#edge-and-cdn) | 8 |
| [Real-Time Delivery](#real-time-delivery) | 8 |
| [Data Stores and Modelling](#data-stores-and-modelling) | 12 |
| [Replication and Partitioning](#replication-and-partitioning) | 11 |
| [Transactions and Concurrency](#transactions-and-concurrency) | 10 |
| [Caching](#caching) | 11 |
| [Object Storage and Search](#object-storage-and-search) | 10 |
| [Coordination, Clocks, and IDs](#coordination-clocks-and-ids) | 9 |
| [Cross-Service Consistency](#cross-service-consistency) | 9 |
| [Messaging and Streams](#messaging-and-streams) | 13 |
| [Service Boundaries](#service-boundaries) | 8 |
| [Resilience](#resilience) | 12 |
| [Rate Limiting and Load Shedding](#rate-limiting-and-load-shedding) | 9 |
| [Observability](#observability) | 12 |
| [Deployment and Change](#deployment-and-change) | 11 |
| [Multi-Region and Disaster Recovery](#multi-region-and-disaster-recovery) | 10 |
| [Security](#security) | 14 |

---

## Requirements and the Design Document

- [ ] Every non-functional requirement is quantified: a statistic, a threshold, and a load ("p99 < 200 ms at 5k req/s"), not "fast".
- [ ] Non-goals are written down, so reviewers don't design for them.
- [ ] Read and write rates are stated separately, with a peak factor.
- [ ] Consistency requirements are stated per operation, not once for the whole system.
- [ ] The document names at least one alternative that was considered and says why it lost.
- [ ] Each trade-off is written as "X over Y, because Z" — and names the condition under which Y would win.
- [ ] Every component in the diagram traces back to a requirement or an estimate.
- [ ] Failure modes are listed for each stateful component, each with a mitigation or an accepted risk.
- [ ] The design is the simplest one that meets the requirements with headroom; extra machinery is justified by a number.
- [ ] Open questions are listed with an owner, rather than hidden in prose.

## Estimation and Capacity

- [ ] Traffic is estimated as users × actions ÷ 10⁵ seconds, then multiplied by a stated peak factor.
- [ ] Storage includes replication, indexes, engine overhead, backups, and free-space headroom — not just raw bytes.
- [ ] Bandwidth estimates use consistent units; bits and bytes are labelled on every line.
- [ ] Concurrency (connections, threads, in-flight requests) is sized with Little's law at peak latency, not normal latency.
- [ ] Every estimate is cross-checked by a second route or against a known system.
- [ ] Each capacity number is compared with a per-node limit, so "what breaks first" is explicit.
- [ ] Latency-sensitive resources are planned to run well below saturation (typically 50–70%).
- [ ] Growth is projected to the next decision point (one year, or the next 10×), not forever.
- [ ] Load tests are open-loop at fixed arrival rates, so stalls aren't hidden by coordinated omission.

## Latency and Availability

- [ ] Latency is reported as percentiles from mergeable histograms; no dashboard averages percentiles.
- [ ] SLIs are measured as close to the user as practical, as good events over valid events.
- [ ] SLOs are stricter than any SLA, and the error budget policy says what happens when it's spent.
- [ ] Every user-facing operation has a latency budget, allocated across its critical path.
- [ ] Fan-out is minimised on the request path; unavoidable fan-out has deadlines and returns partial results.
- [ ] Path availability is computed with series and parallel arithmetic, and correlated failures are named.
- [ ] No single zone, deploy, or configuration change can take out all replicas at once.
- [ ] Detection is on user-visible symptoms, so time-to-detect is minutes, not hours.
- [ ] The system degrades instead of failing: non-essential features have defined fallbacks.
- [ ] Durability and availability are treated as separate requirements with separate mechanisms.

## APIs

- [ ] Resources are designed for consumers' use cases, not mirrored from database tables.
- [ ] `GET` is safe and `PUT`/`DELETE` are idempotent, because caches, prefetchers, and retries assume it.
- [ ] Every non-idempotent `POST` accepts an idempotency key, claimed atomically before the effect.
- [ ] A reused idempotency key with a different body is rejected, not silently replayed.
- [ ] List endpoints use cursor pagination over a total sort order, with a maximum page size.
- [ ] Concurrent edits are protected with `ETag` and `If-Match`, returning `412` on mismatch.
- [ ] Errors have one shape with a machine-readable code, and distinguish retryable from non-retryable.
- [ ] Changes are additive by default; clients are tolerant readers that ignore unknown fields.
- [ ] Breaking changes are versioned, old-version usage is measured, and deprecation dates are announced.
- [ ] Long-running work returns `202` with a status resource rather than holding a request open.
- [ ] Webhooks are signed, carry an event ID for deduplication, and are retried with backoff. 🔒
- [ ] Request size, depth, and batch size are bounded at the API edge.

## Networking and Load Balancing

- [ ] Connections to upstreams are pooled and reused; nothing opens a connection per request.
- [ ] Pool sizes are capped from Little's law, and replicas × pool size fits the server's connection limit.
- [ ] Round trips per operation are counted, cold and warm, and sequential dependent calls are minimised.
- [ ] Multiplexed protocols (HTTP/2, gRPC) are balanced per request at L7, not per connection at L4.
- [ ] The balancing algorithm is load-aware (least outstanding or power-of-two-choices), not round robin.
- [ ] Load-aware balancing has passive outlier ejection, so fast-failing backends don't attract traffic.
- [ ] Readiness checks test only what removing the instance can fix — never a shared dependency.
- [ ] Shutdown is ordered: fail readiness, wait, stop accepting, drain in-flight work, exit within the grace period.
- [ ] New instances warm up (caches, pools, JIT) before reporting ready, or the balancer ramps them slowly.
- [ ] Session affinity, where used, is an optimisation with consistent hashing, not a correctness requirement.
- [ ] TLS 0-RTT is enabled only for idempotent requests. 🔒

## Edge and CDN

- [ ] Static assets have content-hashed URLs and `Cache-Control: public, max-age=31536000, immutable`.
- [ ] HTML and API responses have explicit `Cache-Control`; nothing relies on a CDN's default heuristics.
- [ ] Authenticated or personalised responses are `private` or `no-store` unless the cache key includes everything that varies them. 🔒
- [ ] `Set-Cookie` responses are never cached by shared caches. 🔒
- [ ] Cache keys are normalised (parameter order, tracking parameters removed) to keep hit ratios high.
- [ ] `stale-while-revalidate` and `stale-if-error` are used where slightly stale content is acceptable.
- [ ] DNS TTLs are lowered well before planned changes, and failover plans don't depend on fast TTL expiry.
- [ ] The origin is shielded (tiered caching, request collapsing) so a purge or cold edge doesn't stampede it.

## Real-Time Delivery

- [ ] The technique matches update frequency and direction: polling for rare updates, SSE for server push, WebSockets for bidirectional.
- [ ] Gateways are sized by concurrent connections and memory per connection, with file-descriptor limits raised.
- [ ] Heartbeats keep connections alive through proxies and detect dead peers.
- [ ] Push is a fast path over durable, sequenced history; clients resume from their last sequence after reconnecting.
- [ ] Every per-connection send buffer is bounded, with a policy for slow consumers (disconnect, drop, or coalesce).
- [ ] Deploys drain gateways gradually and send reconnect hints with randomised delays.
- [ ] Clients reconnect with jittered exponential backoff.
- [ ] A routing registry lets any service reach any connected user without broadcasting to every gateway.

## Data Stores and Modelling

- [ ] The store was chosen from written access patterns, not from familiarity or fashion.
- [ ] A relational database is the default; any other store has a documented access pattern it serves better.
- [ ] There is one source of truth per piece of data; caches, search indexes, and warehouses are derived from it.
- [ ] Derived stores are fed from the change stream (CDC or outbox), not from dual writes in application code.
- [ ] Every index exists for a named query; composite indexes are ordered equality-first, then range.
- [ ] Write-heavy tables don't carry indexes for rare or offline queries.
- [ ] Denormalised copies each have a named update path and a plan for when that update fails.
- [ ] Hot keys are identified, and write-hot counters are sharded or coalesced.
- [ ] Append-only data is bucketed by entity and time, and expired by dropping partitions, not row deletes.
- [ ] In multi-tenant systems, every key leads with the tenant ID and isolation is enforced below the application. 🔒
- [ ] Schema changes are backward compatible with the currently deployed code.
- [ ] Analytics queries run against a column store or replica, never the OLTP primary.

## Replication and Partitioning

- [ ] The replication mode (async, semi-sync, sync) is chosen from a stated RPO, and failover respects it.
- [ ] Replication lag is monitored, and lagging replicas are removed from read rotation above a threshold.
- [ ] Users read their own writes, via leader routing after writes or log-position tokens.
- [ ] Failover fences the old leader (epochs or STONITH) so split brain can't accept writes.
- [ ] Failover is triggered on sustained evidence, not one missed heartbeat.
- [ ] Multi-leader setups avoid conflicts by giving each record a home; conflict resolution never silently uses last-write-wins for important data.
- [ ] Partitioning exists because size or write rate requires it, not by default.
- [ ] The partition key is high-cardinality, evenly loaded, query-local, and not time-based.
- [ ] There are many more partitions (slots, virtual nodes) than nodes, so rebalancing moves whole partitions.
- [ ] Rebalancing is throttled and observable, and can be paused.
- [ ] Queries that scatter-gather across partitions are known, bounded, and not on the hottest path.

## Transactions and Concurrency

- [ ] The isolation level in use is known (it's read committed by default in PostgreSQL), and the code is written for it.
- [ ] Counters and stock use single atomic conditional updates, never read-modify-write in application code.
- [ ] Edits with user think time use optimistic version checks.
- [ ] Uniqueness is enforced by a unique constraint, not by "check then insert".
- [ ] Invariants spanning rows use `FOR UPDATE` in a consistent order, or serializable isolation with retries.
- [ ] Every serializable or optimistic transaction has a bounded retry loop with jitter.
- [ ] Transactions never span a network call to another service.
- [ ] Side effects (emails, publishes, payments) happen after commit or through an outbox — never inside a retried body.
- [ ] Long-running transactions are prevented (statement and idle-in-transaction timeouts).
- [ ] Batch updates are chunked so they don't hold locks or bloat the WAL for minutes.

## Caching

- [ ] There's a measured reason for the cache: a hit-ratio estimate and the load it removes.
- [ ] Cache-aside with delete-on-write is the default, and every entry has a TTL as a safety net.
- [ ] Every write path that changes cached data invalidates it — including admin tools, migrations, and batch jobs.
- [ ] The stale-set race is bounded by short TTLs or prevented by leases or versioned keys.
- [ ] Hot keys are protected from stampedes with single-flight and soft TTLs; expiries are jittered.
- [ ] Cache calls have tight timeouts, and the service works (slower) with the cache unavailable.
- [ ] The database is sized, or protected by load shedding, to survive a cold cache.
- [ ] Cache size comes from the hot set and the hit-ratio curve; eviction policy matches the access pattern.
- [ ] Cache keys include every input that changes the value: tenant, user, locale, currency, permissions. 🔒
- [ ] Authorization decisions are not cached beyond their validity, and revocation reaches the cache. 🔒
- [ ] Values whose staleness breaks an invariant (stock in checkout, balances) are read from the source.

## Object Storage and Search

- [ ] Large binary data lives in object storage; the database holds metadata and status.
- [ ] Uploads and downloads use short-lived pre-signed URLs; API servers don't proxy file bytes. 🔒
- [ ] Large uploads use multipart or resumable protocols, and lifecycle rules abort incomplete ones.
- [ ] Database rows and objects stay consistent via a `pending → active` state machine and a reaper.
- [ ] Lifecycle tiering moves cold data to cheaper storage; tiny-object request costs are accounted for.
- [ ] Uploaded content is validated (type, size, scanning) before it's served to anyone else. 🔒
- [ ] The search index is derived from the source of truth via a change stream, with external versions.
- [ ] Index-time and query-time analysis are identical for every field.
- [ ] Reads and writes go through aliases, and a full reindex is a routine, tested operation.
- [ ] Search results are filtered by the caller's permissions at query time. 🔒

## Coordination, Clocks, and IDs

- [ ] Consensus comes from a proven system (etcd, ZooKeeper, a consensus database) — never a home-grown protocol.
- [ ] Coordination services hold small, critical metadata only, not application data.
- [ ] Every lease-protected resource enforces fencing tokens on every write path.
- [ ] Locks are classified as efficiency or correctness; correctness locks are replaced with constraints or idempotency where possible.
- [ ] Durations and timeouts are measured with monotonic clocks.
- [ ] Cross-machine ordering uses logical clocks, sequence numbers from one owner, or HLCs — not wall-clock timestamps.
- [ ] Entity IDs are UUIDv7 by default; 64-bit Snowflake-style IDs have leased worker IDs and refuse to run if the clock goes backwards.
- [ ] IDs exposed to users are not guessable where enumeration would leak information. 🔒
- [ ] Concurrent updates in replicated stores are detected (version vectors) rather than resolved by clock order.

## Cross-Service Consistency

- [ ] No code writes to a database and publishes to a broker as two independent steps.
- [ ] Events are published via a transactional outbox or CDC.
- [ ] Two-phase commit is not used across service boundaries.
- [ ] Multi-service workflows are sagas with explicit compensations, ordered around a pivot step.
- [ ] Sagas longer than two or three steps are orchestrated, with persisted state that survives the orchestrator's crash.
- [ ] Compensations are idempotent and retried until they succeed, with escalation to a human after a limit.
- [ ] Each saga step uses a stable idempotency key, including toward third parties.
- [ ] "Exactly once" in any document is restated as "at least once plus idempotency at …", naming the boundary.
- [ ] Ambiguous outcomes (timeouts to a third party) have an explicit `unknown` state and a resolution process.

## Messaging and Streams

- [ ] Each use of async messaging is justified: decoupling, load levelling, fan-out, or retry isolation.
- [ ] Queues are used for work distribution and logs for event streams, replay, and many consumers.
- [ ] Consumers acknowledge only after the effect is durable.
- [ ] Every consumer is idempotent; non-idempotent effects go through an inbox table.
- [ ] Consumers that apply state carry a per-entity version, so reordering can't regress state.
- [ ] The partition key is the entity whose events must stay ordered; partition count covers peak parallelism.
- [ ] Retries are bounded with backoff; poison messages go to a dead-letter queue that alerts and has a redrive tool.
- [ ] Visibility timeouts exceed processing time, or are extended by heartbeats.
- [ ] Consumer lag is measured in time, alerted on, and used for autoscaling.
- [ ] Backlog is kept well inside retention, with backpressure on producers if it isn't.
- [ ] Trace context is propagated in message headers.
- [ ] Stream aggregations use event time and watermarks, with a defined policy for late events.
- [ ] Batch jobs read immutable inputs and atomically overwrite output partitions, so reruns are safe.

## Service Boundaries

- [ ] The system started as, or is, a modular monolith unless there's evidence for services.
- [ ] Each service owns its data; no two services share tables.
- [ ] Boundaries follow business capabilities; transactional invariants live inside one boundary.
- [ ] A typical change touches one service, and services deploy independently.
- [ ] Synchronous call chains on the request path are shallow (two or three hops at most).
- [ ] Services communicate through versioned contracts, not shared libraries of internal models.
- [ ] Migrations from a monolith use the strangler pattern with reversible steps and one writer per data set.
- [ ] Each service has one owning team listed in a service catalogue.

## Resilience

- [ ] Every outbound call has a connect timeout and a request timeout, set from the latency budget.
- [ ] Deadlines propagate, so no service works on a request its caller has abandoned.
- [ ] Retries happen in exactly one layer, only for idempotent operations and transient errors.
- [ ] Retries use exponential backoff with full jitter and a retry budget.
- [ ] Circuit breakers fail fast on high failure rates and probe with a limited number of requests.
- [ ] Each dependency has a bulkhead: a bounded concurrency limit and a bounded queue.
- [ ] Fallbacks are decided with product in advance and tested; security checks fail closed. 🔒
- [ ] Queues and buffers everywhere are bounded, with a defined behaviour when full.
- [ ] Health checks and dependencies can't form a feedback loop that removes all capacity.
- [ ] Fault injection (latency, errors, hangs) runs in testing, and game days run in production or staging.
- [ ] Startup doesn't depend on every dependency being up (static stability).
- [ ] Each resilience mechanism exports metrics: retries, breaker state, bulkhead rejections.

## Rate Limiting and Load Shedding

- [ ] Rate limits exist per client, key, or tenant, sized from fairness and cost, not guessed.
- [ ] The algorithm matches the need: token bucket for bursts with a rate, sliding log for small exact limits.
- [ ] Distributed limits use atomic updates in a shared store, or documented local approximations.
- [ ] The behaviour when the limiter's store is down is decided: fail open for fairness limits, closed for abuse limits. 🔒
- [ ] Limited requests get `429` with `Retry-After` and rate-limit headers.
- [ ] Load shedding triggers on direct overload signals (concurrency, queue time), not CPU.
- [ ] Shedding prioritises by criticality and drops requests whose caller has already timed out.
- [ ] Shedding happens early and cheaply, at the edge and at every tier.
- [ ] Multi-tenant systems combine quotas, per-tenant concurrency limits, and fair queueing.

## Observability

- [ ] Services emit RED metrics; resources emit USE metrics.
- [ ] Latency is recorded as histograms, never pre-computed percentiles.
- [ ] Metric labels are low-cardinality; user IDs, request IDs, and URLs with IDs go in logs and traces.
- [ ] Logs are structured, levelled consistently, and include the trace ID.
- [ ] Logs are redacted of secrets and personal data at the source. 🔒
- [ ] Traces propagate W3C trace context through HTTP, gRPC, and queues.
- [ ] Sampling is decided once per trace, with errors and slow requests kept.
- [ ] Alerts page on symptoms (SLO burn rate, multi-window), not on causes like CPU.
- [ ] Every page is urgent, actionable, owned, and links to a runbook.
- [ ] Deploys, flag changes, and config changes appear as markers on dashboards.
- [ ] The monitoring system is itself monitored, including a dead man's switch.
- [ ] Telemetry volume and cost are budgeted per service.

## Deployment and Change

- [ ] Every change — code, config, flags, schema, infrastructure — goes through the same staged rollout.
- [ ] Canary or progressive delivery is the default, judged automatically against a concurrent baseline.
- [ ] Rollouts proceed in waves across cells and regions, never everywhere at once.
- [ ] Rollback is fast, rehearsed, and the first response to a bad deploy; diagnosis comes after.
- [ ] Feature flags separate deploying from releasing; percentage rollouts use stable hashing.
- [ ] Flags are evaluated locally from a cached config, and stale flags are removed.
- [ ] Schema changes use expand–migrate–contract; every intermediate state works with old and new code.
- [ ] Migrations run separately from application deploys, and large backfills are throttled.
- [ ] Interfaces (APIs, events, caches, queues) stay compatible across mixed versions during a rollout.
- [ ] Irreversible changes (data deletion, format changes) are identified and get extra review.
- [ ] Deploys are frozen when the error budget is exhausted, except for reliability fixes.

## Multi-Region and Disaster Recovery

- [ ] RPO and RTO are set per data class and drive the DR strategy.
- [ ] Point-in-time backups exist, stored in a separate account with restricted deletion. 🔒
- [ ] Restores are tested on a schedule, and their duration is measured against the RTO.
- [ ] Standby capacity is pre-provisioned and continuously exercised, not built during the incident.
- [ ] Failover fences the old primary before promoting the new one.
- [ ] Region health is judged from outside the region.
- [ ] Automatic failover is conservative, or a human makes the call with a practised procedure.
- [ ] Failover is drilled regularly, and the drill's findings are fixed.
- [ ] Shared global dependencies (DNS, identity, config, CI/CD, certificates) have their own failover story.
- [ ] Data residency rules are enforced by the data placement design, not by convention. 🔒

## Security

- [ ] Trust boundaries are drawn on the architecture diagram, and each crossing is threat-modelled (STRIDE). 🔒
- [ ] User authentication is centralised in an identity provider with short-lived tokens. 🔒
- [ ] Tokens are fully validated: signature, algorithm, issuer, audience, and expiry. 🔒
- [ ] Services authenticate to each other with workload identity (mTLS or issued tokens), not shared static keys. 🔒
- [ ] The end user's identity is propagated to downstream services, which authorize on it. 🔒
- [ ] Every object access is authorized — including lists, search, exports, and cached responses. 🔒
- [ ] RBAC covers administration; relationship-based or attribute-based checks cover per-object access. 🔒
- [ ] Secrets are not in code, images, or environment dumps; they're short-lived where possible and rotated otherwise. 🔒
- [ ] Data is encrypted in transit and at rest, with envelope encryption and keys in a KMS. 🔒
- [ ] Sensitive fields are minimised and tokenised; derived copies (logs, caches, warehouses) get the same protection. 🔒
- [ ] Tenants are isolated at the data layer, and blast radius is limited by least privilege. 🔒
- [ ] Egress is restricted, and user-supplied URLs are fetched through SSRF defences. 🔒
- [ ] Dependencies and images are pinned, scanned, and built in a verified pipeline. 🔒
- [ ] Administrative and data-access actions are written to an append-only audit log. 🔒

---

**Next:** [Appendix F — Cheat Sheet →](F-cheatsheet.md)
