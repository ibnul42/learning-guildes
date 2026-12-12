# Appendix A — 200 Interview Questions

Grouped by the book's parts, and within each part roughly by level. Every answer ends with the chapter that owns the topic and a **Follow-up:** line: what a good interviewer asks next. Design interviews are decided in the follow-ups, because that is where a memorised answer runs out and a mechanism has to take over.

**Levels:** *Junior* — you should know this. *Mid* — you should be able to explain why. *Senior* — you should have an opinion, know the trade-off, and know the condition under which the other choice wins.

These are the conversational questions that surround a design round and fill phone screens. For the 45-minute design itself, use the method in [Chapter 34](../chapters/34-design-interview-method.md) and the case studies; Section 8 below collects the probes those rounds actually use.

---

## Contents

| Section | Questions |
|---|---|
| [0. How to Answer](#0-how-to-answer) | — |
| [1. Rapid Fire Warm-Up](#1-rapid-fire-warm-up) | 20 |
| [2. Thinking in Systems](#2-thinking-in-systems) | 20 |
| [3. The Request Path](#3-the-request-path) | 20 |
| [4. Data](#4-data) | 35 |
| [5. Distributed Systems](#5-distributed-systems) | 25 |
| [6. Asynchronous Systems](#6-asynchronous-systems) | 20 |
| [7. Operating at Scale](#7-operating-at-scale) | 30 |
| [8. Case-Study Probes](#8-case-study-probes) | 20 |
| [9. Judgement](#9-judgement) | 10 |

---

## 0. How to Answer

**Technical questions.** Answer in three beats: the direct answer, the mechanism, then one consequence with a number in it. "A cache only helps at high hit ratios. Every miss pays the cache round trip *plus* the database, so at a 50% hit ratio average latency barely moves. You need to be in the 90s before it shows up at p50, and the last few percent are what protect the database." Fifteen seconds, and it shows you have reasoned about it rather than memorised "add Redis".

**Numbers.** Say them, round them, and say what they decide. "Ten thousand writes a second is one well-tuned PostgreSQL primary; a hundred thousand isn't, so writes get partitioned." A number that changes nothing is decoration; an estimate that picks an architecture is the point.

**Trade-offs.** Commit to a recommendation, then name the condition under which the other choice wins. "Single-leader, because we need transactions and writes are modest — if we needed local writes in three regions, I'd revisit." An answer with no opinion reads as inexperience; an answer with no trade-off reads as dogma.

**When you don't know.** Reason from mechanisms you do know. "I haven't run Spanner, but if it gives external consistency across regions it has to bound clock uncertainty somehow and wait it out on commit, which costs latency." Interviewers value the reasoning more than the fact.

**What's actually being probed.** Three things, under most questions in this appendix: what happens when a component is slow rather than down, what happens when a message is delivered twice, and what happens at ten times the load. Prepare those three reflexes and most follow-ups become predictable.

---

## 1. Rapid Fire Warm-Up

Twenty questions in five minutes. Any shaky answer points at the chapter to reread first.

**Q1. Roughly how much slower is a cross-continent round trip than a main-memory reference?**
<details><summary>Answer</summary>About a million times: ~100 ns against ~100 ms. Memory, SSD, same-region network, and cross-continent network are each roughly three orders of magnitude apart. → Chapter 2

**Follow-up:** So where does a synchronous cross-region call belong in a 200 ms budget?  (Almost nowhere on the user's path.)</details>

**Q2. How many seconds are in a day, for estimation?**
<details><summary>Answer</summary>86,400 — round to 10⁵. A million requests a day is therefore ~10 per second on average. → Chapter 2

**Follow-up:** And the peak?  (Multiply by a peak factor, typically 2–3×, more for bursty products.)</details>

**Q3. What does Little's law say?**
<details><summary>Answer</summary>L = λW: items in the system equal arrival rate times time each spends there. 1,000 requests/s at 50 ms each means ~50 in flight. → Chapter 2

**Follow-up:** What happens to in-flight requests when a dependency slows from 50 ms to 5 s?  (They go up 100×, and pools exhaust.)</details>

**Q4. Why report p99 rather than the average?**
<details><summary>Answer</summary>Averages hide the tail, and the tail is what users with many requests per page actually experience. A page making 50 backend calls sees a backend's p99 on most loads. → Chapter 3

**Follow-up:** How do you aggregate p99 across 100 servers?  (Merge histograms; never average percentiles.)</details>

**Q5. How much downtime does 99.9% allow per month?**
<details><summary>Answer</summary>About 43 minutes. 99.99% allows about 4.4 minutes, which is too short for a human to respond, so recovery must be automatic. → Chapter 4

**Follow-up:** What's the availability of two 99.9% services called in series?  (~99.8%.)</details>

**Q6. What is the difference between an SLO and an SLA?**
<details><summary>Answer</summary>An SLO is an internal target on a measured SLI; an SLA is a contract with consequences. The SLO is set stricter than the SLA so you notice and act before you owe anyone money. → Chapter 4

**Follow-up:** What do you do when the error budget is exhausted?</details>

**Q7. How many round trips does a fresh HTTPS connection over TCP and TLS 1.3 cost before the first request?**
<details><summary>Answer</summary>Two: one for TCP, one for TLS 1.3. TLS 1.2 needs three; QUIC needs one; 0-RTT resumption needs none, at the cost of replayable early data. → Chapter 5

**Follow-up:** Why does that make connection reuse matter so much across regions?</details>

**Q8. What does `Cache-Control: no-cache` mean?**
<details><summary>Answer</summary>It may be stored, but must be revalidated with the origin before each use. `no-store` is the one that forbids storage. → Chapter 6

**Follow-up:** And `private`?  (Only the user's browser may store it — never a shared cache.)</details>

**Q9. What's the difference between L4 and L7 load balancing?**
<details><summary>Answer</summary>L4 balances connections (TCP/UDP) without reading requests; L7 terminates the protocol and balances individual requests, so it can route by path or header and spread multiplexed HTTP/2 traffic. → Chapter 7

**Follow-up:** Why does gRPC behind an L4 balancer end up unbalanced?</details>

**Q10. What makes an HTTP method idempotent?**
<details><summary>Answer</summary>Repeating it has the same effect as doing it once. `GET`, `PUT`, and `DELETE` are; `POST` isn't, which is why it needs an idempotency key to be safely retried. → Chapter 8

**Follow-up:** Is `DELETE` returning `404` on the second call still idempotent?  (Yes — idempotence is about the effect, not the response.)</details>

**Q11. B-tree or LSM tree for a write-heavy, append-mostly workload?**
<details><summary>Answer</summary>LSM: writes are sequential flushes and compactions. B-trees win for mixed transactional workloads with range scans and steady latency. → Chapter 10

**Follow-up:** What does an LSM tree pay for that write throughput?  (Read amplification, compaction I/O, latency spikes.)</details>

**Q12. What's PostgreSQL's default isolation level?**
<details><summary>Answer</summary>Read committed. It allows read skew, lost updates in read-modify-write code, and write skew. → Chapter 15

**Follow-up:** Which anomaly does snapshot isolation still allow?  (Write skew.)</details>

**Q13. With N = 3, which W and R guarantee that a read overlaps the latest acknowledged write?**
<details><summary>Answer</summary>Any with W + R > N, typically W = 2, R = 2. That gives overlap, not linearizability. → Chapter 13

**Follow-up:** What breaks the guarantee in practice?  (Sloppy quorums, concurrent writes, partially failed writes.)</details>

**Q14. Why is `hash(key) % N` a bad way to shard?**
<details><summary>Answer</summary>Changing N remaps almost every key — N/(N+1) of them when adding one node. Consistent hashing or fixed slots move only about 1/(N+1). → Chapter 14

**Follow-up:** What do virtual nodes add?</details>

**Q15. What does CAP actually say?**
<details><summary>Answer</summary>During a network partition, a replicated system must choose between linearizability and availability for an operation. It says nothing about normal operation; PACELC adds the latency-versus-consistency choice there. → Chapter 20

**Follow-up:** Is "we're a CP system" a meaningful statement?  (Rarely — the choice is per operation and configuration.)</details>

**Q16. What problem does a fencing token solve?**
<details><summary>Answer</summary>A paused process that still believes it holds a lease. Every grant gets a larger token, and the protected resource rejects writes carrying an older one. → Chapter 21

**Follow-up:** Who has to enforce it?  (The resource, on every write path — not the lock service.)</details>

**Q17. What is the transactional outbox?**
<details><summary>Answer</summary>Writing an event to an outbox table in the same transaction as the state change, then publishing it asynchronously. It removes the dual write between database and broker. → Chapter 23

**Follow-up:** What guarantee does the publisher give?  (At least once — consumers must be idempotent.)</details>

**Q18. What delivery guarantee do real brokers give?**
<details><summary>Answer</summary>At least once, if you acknowledge after processing. Exactly-once is an *effect* you build with idempotent consumers. → Chapter 24

**Follow-up:** What do you get if you ack before processing?  (At most once.)</details>

**Q19. What does a circuit breaker do?**
<details><summary>Answer</summary>After a high failure rate over a window it fails calls immediately instead of waiting on a broken dependency, then lets a few probes through to detect recovery. → Chapter 28

**Follow-up:** What does it protect — the caller or the callee?  (Both.)</details>

**Q20. What should a rate-limited response look like?**
<details><summary>Answer</summary>`429 Too Many Requests` with `Retry-After` and rate-limit headers. Load shedding returns `503`. → Chapter 29

**Follow-up:** Why does `Retry-After` need jitter on the client side?</details>

---

## 2. Thinking in Systems

**Q21.** *Junior* — What's the difference between functional and non-functional requirements?
<details><summary>Answer</summary>Functional requirements say what the system does ("users can shorten a URL"); non-functional ones say how well ("p99 redirect under 50 ms at 20k/s, 99.99% available"). The non-functional ones decide the architecture, and only quantified ones can be designed against. → Chapter 1

**Follow-up:** Turn "it should be fast" into a requirement you could test.</details>

**Q22.** *Junior* — Why is scaling a stateless tier easy and a stateful one hard?
<details><summary>Answer</summary>Stateless instances are interchangeable, so you add more behind a balancer. State has to live somewhere, and wherever it goes — database, cache, sticky session — inherits the hard problems: partitioning, replication, consistency. → Chapter 1

**Follow-up:** Where does session state go when you remove sticky sessions?</details>

**Q23.** *Mid* — Describe the design loop.
<details><summary>Answer</summary>Draw the simplest design that works, estimate its load, find the first component that breaks, fix only that, and repeat. It stops you designing for problems you don't have and makes every added component traceable to a number. → Chapter 1

**Follow-up:** What stops the loop?  (Meeting the stated requirements with headroom.)</details>

**Q24.** *Mid* — What belongs in a one-page design document?
<details><summary>Answer</summary>Goals and explicit non-goals, quantified requirements, the design, the alternatives considered and why they lost, failure modes, and open questions. Non-goals and rejected alternatives are what save reviewers' time. → Chapter 1

**Follow-up:** Why write down rejected alternatives?</details>

**Q25.** *Junior* — 50 million daily users each perform 20 reads. What's the average read rate?
<details><summary>Answer</summary>50 M × 20 = 10⁹ per day ÷ 10⁵ s ≈ 10,000/s average, perhaps 20–30k/s at peak. → Chapter 2

**Follow-up:** Is that one database or many?</details>

**Q26.** *Mid* — What goes into provisioned storage beyond the raw data size?
<details><summary>Answer</summary>Replication factor, indexes, engine overhead (fill factor, compaction headroom), backups, and free-space headroom so disks never run near full. Raw × 3–6 is common. → Chapter 2

**Follow-up:** Why does an LSM store need extra free space?</details>

**Q27.** *Mid* — Name three classic estimation mistakes.
<details><summary>Answer</summary>Bits versus bytes (a 10× error in bandwidth), forgetting the peak factor, and forgetting replication or indexes in storage. Also: computing numbers that change no decision. → Chapter 2

**Follow-up:** How do you sanity-check an estimate in an interview?  (Two independent routes, or against a known system.)</details>

**Q28.** *Mid* — Explain tail latency amplification.
<details><summary>Answer</summary>A request that fans out to N backends waits for the slowest. If each has a 1% chance of being slow, a 100-way fan-out is slow ~63% of the time — one component's tail becomes the caller's typical case. → Chapter 3

**Follow-up:** Name two ways to reduce it.  (Less fan-out; hedged requests; deadlines and partial results.)</details>

**Q29.** *Mid* — Why does latency explode before utilisation reaches 100%?
<details><summary>Answer</summary>Queueing delay grows roughly as 1/(1 − utilisation): at 50% busy the wait is one service time, at 90% it's nine, at 95% nineteen. Latency-sensitive resources run well below saturation. → Chapter 3

**Follow-up:** So what utilisation would you target for a database primary?</details>

**Q30.** *Senior* — What is coordinated omission?
<details><summary>Answer</summary>A closed-loop load generator waits for each response before sending the next, so when the system stalls it stops sending — and the stall's victims never get measured. Use open-loop load at a fixed arrival rate. → Chapter 3

**Follow-up:** How would you spot it in an existing load-test report?</details>

**Q31.** *Senior* — Why does adding machines eventually stop helping, or make things worse?
<details><summary>Answer</summary>Serialised work caps speed-up (Amdahl), and coordination between nodes grows with pairs of nodes, so past some size throughput falls (the Universal Scalability Law). Removing shared hot state is what moves the ceiling. → Chapter 3

**Follow-up:** Give an example of a coordination cost that grows with cluster size.</details>

**Q32.** *Junior* — How do availabilities combine in series and in parallel?
<details><summary>Answer</summary>In series they multiply: 99.9% × 99.9% ≈ 99.8%. In parallel, *unavailabilities* multiply: two independent 99% replicas give 1 − 0.01² = 99.99%. → Chapter 4

**Follow-up:** Why is "independent" doing so much work in that sentence?</details>

**Q33.** *Mid* — Why does improving MTTR usually beat improving MTBF?
<details><summary>Answer</summary>Availability ≈ MTBF / (MTBF + MTTR). Halving recovery time halves downtime and is achievable with detection, automation, and rollback; doubling the time between failures requires preventing failures you can't foresee. → Chapter 4

**Follow-up:** What's the single biggest MTTR lever?  (Detect on user symptoms and roll back first.)</details>

**Q34.** *Mid* — What makes a good SLI?
<details><summary>Answer</summary>A ratio of good events to valid events, measured as close to the user as possible — e.g. proportion of requests served successfully under 300 ms at the load balancer. Not CPU, not uptime of a process. → Chapter 4

**Follow-up:** Which requests are "valid"?  (Exclude client errors you can't control, like most 4xx.)</details>

**Q35.** *Senior* — How do error budgets change engineering behaviour?
<details><summary>Answer</summary>They turn reliability into a spendable quantity. Budget left means ship faster and take risks; budget gone means freeze risky changes and spend time on reliability. It replaces arguments with a number both product and engineering agreed to. → Chapter 4

**Follow-up:** What do you do if the budget is always untouched?  (The SLO may be too loose, or you're shipping too cautiously.)</details>

**Q36.** *Senior* — What's the most dangerous correlated failure?
<details><summary>Answer</summary>Identical software. Redundant replicas in three zones survive hardware loss but all run the same bad deploy or config at the same moment. Staged rollouts and cells are the defence. → Chapter 4

**Follow-up:** How does a cell architecture limit blast radius?</details>

**Q37.** *Mid* — Why is durability not the same as availability?
<details><summary>Answer</summary>Durability is "the data still exists"; availability is "you can reach it now". S3-style storage is extremely durable but can be briefly unavailable; a replicated database is available but will faithfully replicate your accidental `DELETE`. → Chapter 4

**Follow-up:** What protects against the accidental `DELETE`?  (Point-in-time backups.)</details>

**Q38.** *Senior* — How do you set a latency budget for a request that calls four services?
<details><summary>Answer</summary>Start from the user-facing target, subtract network and edge time, and allocate the rest across the critical path — parallel calls share a slot, serial ones add. Give each call a timeout below its slot and propagate the remaining deadline. → Chapter 3

**Follow-up:** What happens to a call whose caller has already given up?  (It should be cancelled via the propagated deadline.)</details>

**Q39.** *Junior* — Estimate the cache size for the hot 20% of 100 M items at 1 KB each.
<details><summary>Answer</summary>20 M × 1 KB = 20 GB, plus per-entry overhead (often 50–100 bytes in Redis) — call it 25 GB, comfortably a few cache nodes. → Chapter 2

**Follow-up:** How would you check that 20% is the right hot set?  (Measure the hit-ratio curve against cache size.)</details>

**Q40.** *Senior* — When is an estimate "good enough" in a design discussion?
<details><summary>Answer</summary>When it's within the order of magnitude that decides the design, and both of you agree what it means. Precision beyond that is wasted time; the right moment to stop is when the next decimal place wouldn't change a decision. → Chapter 2

**Follow-up:** Give an estimate where a 2× error *would* matter.  (Near a hard capacity limit, like a single primary's write ceiling.)</details>

---

## 3. The Request Path

**Q41.** *Junior* — Why do round trips matter more than bandwidth for most API latency?
<details><summary>Answer</summary>Most responses are small, so transfer time is negligible next to the round trips: DNS, TCP, TLS, then the request — and any sequential calls behind it. Reduce round trips by reusing connections, batching, and parallelising independent calls. → Chapter 5

**Follow-up:** When does bandwidth bind?  (Large payloads: media, bulk exports, backups.)</details>

**Q42.** *Mid* — What does HTTP/3 fix that HTTP/2 doesn't?
<details><summary>Answer</summary>TCP-level head-of-line blocking: one lost packet stalls every HTTP/2 stream on that connection. QUIC streams are independent, setup takes one round trip, and connections survive an IP change. → Chapter 5

**Follow-up:** Why is HTTP/2 still the default between services in one data centre?  (Loss is rare there, and tooling is mature.)</details>

**Q43.** *Mid* — How do you size a connection pool?
<details><summary>Answer</summary>Little's law: peak requests/s × typical latency, plus headroom — 400 req/s at 25 ms is ~10 in flight, so a cap of ~20. Then check the server side: replicas × pool size must fit the database's connection limit. → Chapter 5

**Follow-up:** What happens with an unbounded pool when the upstream slows?</details>

**Q44.** *Senior* — A service opens a new connection per outbound request at 2,000 req/s and starts failing with `EADDRNOTAVAIL`. Why?
<details><summary>Answer</summary>Ephemeral port exhaustion. Each closed connection sits in `TIME_WAIT` for about a minute, so a few hundred new connections per second to one destination exhaust the ~28k–64k ports. Use keep-alive pooling. → Chapter 5

**Follow-up:** Why is raising the port range only a delay, not a fix?</details>

**Q45.** *Senior* — What's the risk of TLS 0-RTT?
<details><summary>Answer</summary>Early data can be replayed by an attacker. Only idempotent requests may be sent in it; servers must reject or deduplicate non-idempotent early data. → Chapter 5

**Follow-up:** Which requests in your API would you allow in 0-RTT?</details>

**Q46.** *Junior* — Why does a DNS change take longer to propagate than its TTL?
<details><summary>Answer</summary>Resolvers, operating systems, runtimes, and long-lived connections all cache, and some ignore or extend TTLs. Lower the TTL well before a planned change, and expect stragglers. → Chapter 6

**Follow-up:** Why is DNS failover therefore slow?</details>

**Q47.** *Mid* — DNS routing versus anycast for steering users to a region?
<details><summary>Answer</summary>DNS routing is simple and available to anyone but coarse (resolver location) and slow to fail over (minutes, TTL-bound). Anycast fails over in seconds via BGP but needs your own IP space or a provider. Most large systems use a provider's anycast front. → Chapter 6

**Follow-up:** What does a global L7 load balancer add on top of anycast?</details>

**Q48.** *Mid* — Why are content-hashed asset URLs better than CDN purges?
<details><summary>Answer</summary>A changed file gets a new URL, so the old one can be cached forever with `immutable` and nothing ever needs invalidating. Purges are slow, partial, and easy to forget. → Chapter 6

**Follow-up:** What does the HTML that references those assets get?  (A short TTL or revalidation.)</details>

**Q49.** *Senior* — How can a CDN leak one user's data to another?
<details><summary>Answer</summary>A personalised response cached under a key that doesn't include the user: a missing `private`, a `Set-Cookie` cached with the page, or a path-pattern rule that caches `/account/*`. The fix is a central cache policy and default-deny caching for authenticated responses. → Chapter 6

**Follow-up:** How would you detect it before users do?</details>

**Q50.** *Mid* — What do `stale-while-revalidate` and `stale-if-error` buy?
<details><summary>Answer</summary>The first serves a stale copy while refreshing in the background, so no user waits on the origin at expiry. The second keeps serving the stale copy when the origin fails — a cheap availability win for content that can be a little old. → Chapter 6

**Follow-up:** Which content must never use `stale-if-error`?</details>

**Q51.** *Mid* — Why is round robin not enough?
<details><summary>Answer</summary>It ignores load. A backend that slows down keeps receiving its full share, so its queue grows without bound. Least-outstanding-requests or power-of-two-choices route around slow instances. → Chapter 7

**Follow-up:** Why is "least connections" a trap with fast-failing backends?  (A backend returning instant 500s looks idle and attracts traffic.)</details>

**Q52.** *Senior* — What is power-of-two-choices and why does it work?
<details><summary>Answer</summary>Pick two backends at random and send the request to the less loaded one. It gets most of the benefit of global least-loaded without coordination or herd behaviour, because many balancers with stale views don't all pick the same "best" node. → Chapter 7

**Follow-up:** What must you add so a fast-failing node isn't preferred?  (Passive outlier ejection.)</details>

**Q53.** *Mid* — What should a readiness check test?
<details><summary>Answer</summary>Only what removing this instance can fix — its own ability to serve. A readiness check that tests a shared database takes every instance out at once when the database blips, turning a partial outage into a total one. → Chapter 7

**Follow-up:** How is liveness different from readiness?</details>

**Q54.** *Mid* — Describe a graceful shutdown order.
<details><summary>Answer</summary>Fail readiness, wait long enough for balancers to notice, stop accepting new connections and close idle keep-alives, let in-flight requests finish under a deadline, close pools and flush telemetry, exit — all inside the orchestrator's grace period. → Chapter 7

**Follow-up:** What breaks if you skip the wait?  (Requests already routed to you are refused.)</details>

**Q55.** *Mid* — How do idempotency keys work?
<details><summary>Answer</summary>The client sends a unique key with a `POST`. The server atomically claims the key, performs the operation, and stores the response; a retry with the same key gets the stored response instead of a second effect. A retry with the same key and a different body is rejected. → Chapter 8

**Follow-up:** What does the server return for a retry that arrives while the first attempt is still running?  (`409` or a "processing" response.)</details>

**Q56.** *Mid* — Why use cursor pagination instead of offsets?
<details><summary>Answer</summary>`OFFSET 100000` makes the database walk and discard 100k rows, and inserts or deletes during paging cause skipped or repeated items. A cursor on a total sort order ("after `(created_at, id)`") seeks directly and stays correct. → Chapter 8

**Follow-up:** Why must the sort order be total?</details>

**Q57.** *Senior* — How do you prevent lost updates in an API where two people edit the same document?
<details><summary>Answer</summary>Optimistic concurrency: return an `ETag` (a version), require `If-Match` on updates, and answer `412 Precondition Failed` when it doesn't match. It costs one version column and turns a silent overwrite into a visible conflict. → Chapter 8

**Follow-up:** What status do you return if the client sends no precondition at all?  (`428 Precondition Required`, if you enforce it.)</details>

**Q58.** *Senior* — How do you make a breaking API change?
<details><summary>Answer</summary>Avoid it first: evolve additively and keep readers tolerant of unknown fields. When unavoidable, version it, run both versions, measure who still calls the old one, and announce a deprecation date with a `Deprecation`/`Sunset` header. → Chapter 8

**Follow-up:** What counts as a breaking change that looks additive?  (A new enum value clients switch on; a newly required field.)</details>

**Q59.** *Mid* — Polling, long polling, SSE, or WebSockets for a live sports score page?
<details><summary>Answer</summary>SSE: updates flow one way, frequently, to many clients; it reconnects and resumes natively with `Last-Event-ID` and multiplexes over HTTP/2. WebSockets are for frequent bidirectional traffic like chat. → Chapter 9

**Follow-up:** How do you serve a million SSE clients the same score?  (A fan-out tier or CDN, not your API servers.)</details>

**Q60.** *Senior* — A deploy restarts your WebSocket gateways and the backend falls over. What happened and how do you prevent it?
<details><summary>Answer</summary>A reconnection storm: every client reconnected and re-synced at once. Drain gateways gradually, have the server send a reconnect hint with a randomised delay, use jittered exponential backoff on clients, and make resume cheap (sequence numbers, not full reloads). → Chapter 9

**Follow-up:** What should a slow consumer's send buffer do when it fills?</details>

---

## 4. Data

**Q61.** *Junior* — How does a database make a commit durable?
<details><summary>Answer</summary>It appends the change to a write-ahead log and calls `fsync` before acknowledging; pages are updated later. After a crash it replays the log. `fsync` latency is what bounds commit latency. → Chapter 10

**Follow-up:** How does group commit raise throughput?</details>

**Q62.** *Mid* — How does a B-tree find one row among a billion?
<details><summary>Answer</summary>High fanout — hundreds of keys per page — means a billion rows sit about four levels deep, and the upper levels are cached, so a lookup is typically one disk read for the leaf. → Chapter 10

**Follow-up:** What does a random UUIDv4 primary key do to B-tree inserts?  (Scatters them across pages: splits, cache misses, write amplification.)</details>

**Q63.** *Mid* — What are read, write, and space amplification?
<details><summary>Answer</summary>Bytes physically read, written, or stored per logical byte. B-trees rewrite whole pages for small changes; LSM trees rewrite data during compaction but read across levels and keep obsolete versions until compaction. Choosing an engine is choosing which to pay. → Chapter 10

**Follow-up:** Which compaction strategy minimises space amplification?  (Leveled.)</details>

**Q64.** *Mid* — How do you order columns in a composite index?
<details><summary>Answer</summary>Equality filters first, then the range or sort column. An index on `(tenant_id, created_at)` serves "this tenant's rows, newest first"; `(created_at, tenant_id)` mostly doesn't. → Chapter 10

**Follow-up:** What is a covering index?  (One that contains every column the query needs, so the table isn't touched.)</details>

**Q65.** *Junior* — Why not run analytics queries on the production OLTP database?
<details><summary>Answer</summary>Row stores read every column of every row a scan touches and compete with transactions for I/O and cache. Copy data into a column store or warehouse, where scanning three of fifty columns reads only three. → Chapter 10

**Follow-up:** How do you get the data there continuously?  (CDC.)</details>

**Q66.** *Mid* — How do you choose a data store?
<details><summary>Answer</summary>From written access patterns — how data is read and written, what must be transactional, consistency needs, size and skew, how queries will change, and who operates it. Then pick the simplest store that serves them; usually a relational database. → Chapter 11

**Follow-up:** What would make you choose a wide-column store?</details>

**Q67.** *Mid* — When is a document store a good fit?
<details><summary>Answer</summary>When data forms bounded aggregates read and written as a unit — an order with its lines, a user's settings. It goes wrong with unbounded embedding (a post with every comment) and with relationships queried from both sides. → Chapter 11

**Follow-up:** What's the warning sign that you've outgrown it?  (Application-side joins and duplicated data with update anomalies.)</details>

**Q68.** *Senior* — What does every additional data store cost you?
<details><summary>Answer</summary>A consistency boundary, an operations burden, and another failure mode. Keep one source of truth and derive the others (search, cache, warehouse) from its change stream, so they can be rebuilt. → Chapter 11

**Follow-up:** How do you keep a search index in sync without dual writes?</details>

**Q69.** *Mid* — When should you denormalise?
<details><summary>Answer</summary>After measuring a hot read path that joins too much. Normalise the source of truth; denormalise on purpose, knowing every copy needs an update path. Copies that are snapshots by meaning (the price at time of order) are free. → Chapter 12

**Follow-up:** Who updates the copies, and what happens when that update fails?</details>

**Q70.** *Mid* — How do you design keys for a partitioned store like DynamoDB or Cassandra?
<details><summary>Answer</summary>List the access patterns first, then pick a partition key that each query can address and a sort key that serves its range or order — `PK = customer#42`, `SK = order#2026-11-03#…`. New queries later may need new indexes or tables. → Chapter 12

**Follow-up:** What happens to a query that doesn't know the partition key?</details>

**Q71.** *Senior* — A single like-counter row is updated 20,000 times a second. What do you do?
<details><summary>Answer</summary>Shard the counter into N sub-rows with random choice on write and a sum on read, or coalesce increments in memory and flush periodically. Cache the read side. The row is a hot key capped by one node's throughput. → Chapter 12

**Follow-up:** How exact does the displayed count need to be?</details>

**Q72.** *Mid* — How do you store and expire append-only time-series data?
<details><summary>Answer</summary>Bucket by entity and time (`device#42#2026-11-03`), keep rows immutable, and expire by dropping whole partitions or buckets — never by deleting rows one by one. → Chapter 12

**Follow-up:** Why are row-by-row deletes expensive in an LSM store?  (Tombstones.)</details>

**Q73.** *Senior* — Pool, bridge, or silo for a multi-tenant SaaS database?
<details><summary>Answer</summary>Pool (shared tables, `tenant_id` on every row) is cheapest and scales to many small tenants; silo (database per tenant) gives isolation and per-tenant operations at high cost; bridge (schema per tenant) sits between. Most products pool by default and silo the few largest or regulated tenants. → Chapter 12

**Follow-up:** How do you enforce isolation below the application in the pooled model?  (Row-level security.)</details>

**Q74.** *Junior* — Why replicate a database?
<details><summary>Answer</summary>Durability, availability, read scaling, and lower latency for distant readers. All the difficulty is in keeping copies consistent while data changes. → Chapter 13

**Follow-up:** Which of those does a read replica *not* give you on its own?  (Write scaling.)</details>

**Q75.** *Mid* — Synchronous or asynchronous replication?
<details><summary>Answer</summary>Asynchronous is fast and isolates the leader from slow followers but loses the replication lag's worth of writes on failover. Fully synchronous loses nothing but blocks on the slowest follower. Semi-synchronous — one confirmed follower — is the usual compromise. → Chapter 13

**Follow-up:** What must failover do to keep semi-sync's guarantee?  (Promote the confirmed follower.)</details>

**Q76.** *Mid* — A user updates their profile and the page shows the old version. Why, and how do you fix it?
<details><summary>Answer</summary>The read hit a lagging replica. Give the user read-your-writes: route their reads to the leader for a short window after a write, or pass the commit's log position and read only from replicas that have reached it. → Chapter 13

**Follow-up:** How does that work across devices?</details>

**Q77.** *Senior* — What can go wrong during database failover?
<details><summary>Answer</summary>Lost writes (async lag), split brain (the old leader keeps accepting writes), reused identifiers after an un-replicated auto-increment, and false failovers from a slow-not-dead leader. Fencing, epochs, and consensus-based election are the defences. → Chapter 13

**Follow-up:** How do you fence an old leader?</details>

**Q78.** *Senior* — When is multi-leader replication worth it?
<details><summary>Answer</summary>When you need local writes in several regions or offline clients. You pay with conflicts; avoid them by giving each record a home leader, and resolve the rest with merges or CRDTs rather than last-write-wins, which silently drops data. → Chapter 13

**Follow-up:** What does last-write-wins depend on that makes it dangerous?  (Clocks.)</details>

**Q79.** *Mid* — Range or hash partitioning?
<details><summary>Answer</summary>Range keeps keys sorted for range scans but turns sequential keys (timestamps, auto-increment IDs) into a moving hot spot. Hash spreads load evenly but loses range scans across partitions. → Chapter 14

**Follow-up:** How do you get both for "a user's events by time"?  (Hash on user, sort by time within the partition.)</details>

**Q80.** *Mid* — Why create many more partitions than nodes?
<details><summary>Answer</summary>Rebalancing then means moving whole partitions, a few at a time, rather than re-splitting data. Fixed slots (Redis Cluster's 16,384) or virtual nodes make growth incremental and let bigger nodes take more partitions. → Chapter 14

**Follow-up:** What's the cost of too many partitions?</details>

**Q81.** *Senior* — Local or global secondary indexes in a partitioned database?
<details><summary>Answer</summary>Local indexes keep writes on one partition but make indexed reads scatter-gather to all partitions, so tail latency is the slowest partition's. Global indexes make reads targeted but writes touch other partitions, usually asynchronously, so they lag. → Chapter 14

**Follow-up:** Which would you pick for "find user by email" at login?</details>

**Q82.** *Senior* — What makes a good partition key?
<details><summary>Answer</summary>High cardinality, even load, query locality (the frequent queries touch one partition), and stability over time. Usually the owning entity — tenant, user, account — and never a timestamp alone. → Chapter 14

**Follow-up:** What do you do about the one tenant who is 30% of traffic?</details>

**Q83.** *Mid* — Explain write skew with an example.
<details><summary>Answer</summary>Two on-call doctors each check "at least one other doctor is on call", both see yes, and both go off call — each transaction was valid alone, and together they break the invariant. Snapshot isolation allows it because they write different rows. → Chapter 15

**Follow-up:** Name two ways to prevent it.  (`SELECT … FOR UPDATE` on the rows read, or serializable isolation.)</details>

**Q84.** *Mid* — How do you safely decrement stock?
<details><summary>Answer</summary>In one atomic conditional statement: `UPDATE items SET stock = stock - 1 WHERE id = $1 AND stock >= 1`, and check the affected row count. Read-then-write in application code loses updates under concurrency. → Chapter 15

**Follow-up:** When would you need `FOR UPDATE` instead?</details>

**Q85.** *Senior* — MVCC, 2PL, or SSI?
<details><summary>Answer</summary>MVCC with snapshot isolation never blocks readers but allows write skew. Two-phase locking is serializable but readers block writers and deadlocks appear. Serializable snapshot isolation is serializable without blocking readers, at the cost of aborts the application must retry. → Chapter 15

**Follow-up:** What must every serializable application have?  (A retry loop for serialization failures.)</details>

**Q86.** *Mid* — Why should you never call an external API inside a database transaction?
<details><summary>Answer</summary>The transaction holds locks and a connection for the call's duration, so a slow API exhausts the pool; and if the transaction then aborts or is retried, the external effect has already happened or happens twice. Do the side effect after commit, or via an outbox. → Chapter 15

**Follow-up:** What else must stay out of a retried transaction body?</details>

**Q87.** *Junior* — What is cache-aside?
<details><summary>Answer</summary>The application reads the cache; on a miss it reads the database and fills the cache; on a write it updates the database and deletes the cache entry. Every entry gets a TTL as a safety net. → Chapter 16

**Follow-up:** Why delete on write rather than update the cache?</details>

**Q88.** *Mid* — Describe the stale-set race in cache-aside.
<details><summary>Answer</summary>A reader misses, reads the old value from the database, and pauses; a writer updates the database and deletes the key; the reader resumes and sets the old value, which now lives until TTL. Short TTLs bound it; leases or versioned sets prevent it. → Chapter 16

**Follow-up:** How do Memcached-style leases prevent it?</details>

**Q89.** *Mid* — What is a cache stampede, and how do you prevent it?
<details><summary>Answer</summary>A hot key expires and hundreds of requests recompute it at once, hammering the database. Prevent it with single-flight (one recomputation per key per instance), soft TTLs with background refresh, and jittered expiry. → Chapter 16

**Follow-up:** What happens on a fully cold cache after a restart?</details>

**Q90.** *Senior* — Why does a 90% hit ratio sometimes not help latency?
<details><summary>Answer</summary>Average latency is hit-ratio-weighted, and misses pay cache plus database; the user-perceived tail is set by misses. What the cache mostly buys at moderate hit ratios is database offload — so the database must be sized to survive a cold cache. → Chapter 16

**Follow-up:** How do you protect the database while the cache warms?</details>

**Q91.** *Senior* — What must never be cached, or cached only with care?
<details><summary>Answer</summary>Authorisation decisions and anything permission-filtered unless the key includes everything that affects the answer; personalised data in shared caches; and values whose staleness breaks an invariant, like stock in a checkout. → Chapter 16

**Follow-up:** What does a cache key need to include for a localised, per-currency price?</details>

**Q92.** *Mid* — Why shouldn't the application server proxy file uploads?
<details><summary>Answer</summary>It ties up connections and bandwidth for the duration of a slow client upload. Issue a short-lived pre-signed URL and let the client upload straight to object storage; the server handles only metadata. → Chapter 17

**Follow-up:** How do you know the upload actually finished?</details>

**Q93.** *Mid* — How do you keep the database and the bucket consistent?
<details><summary>Answer</summary>A state machine: create the metadata row as `pending`, upload, verify (event notification or completion call), mark `active`. A reaper deletes stale pending rows and orphaned objects, and lifecycle rules abort incomplete multipart uploads. → Chapter 17

**Follow-up:** Which side do you delete first when a user deletes a file?</details>

**Q94.** *Mid* — How does an inverted index answer a full-text query?
<details><summary>Answer</summary>Text is analysed into terms (tokenised, lower-cased, stemmed) and each term maps to a postings list of documents. A query is analysed the same way, its terms' lists are intersected or unioned, and the matches are ranked — typically with BM25. → Chapter 18

**Follow-up:** What breaks if index-time and query-time analysis differ?</details>

**Q95.** *Senior* — How do you change a search mapping without downtime?
<details><summary>Answer</summary>Read and write through an alias. Build a new index from a snapshot at a known change-stream position, replay changes from that position until caught up, verify, then switch the alias atomically. Keep the old index briefly for rollback. → Chapter 18

**Follow-up:** How do external versions make the replay safe?</details>

---

## 5. Distributed Systems

**Q96.** *Junior* — What is partial failure?
<details><summary>Answer</summary>Some components are broken while others work, and no node can know for certain which. A request that times out may have failed, succeeded, or still be running. Handling that ambiguity is what makes a system distributed. → Chapter 19

**Follow-up:** What must be true of an operation you retry after a timeout?  (It must be idempotent.)</details>

**Q97.** *Mid* — How do you choose a timeout?
<details><summary>Answer</summary>From the measured latency distribution — somewhat above the p99 or p99.9 of healthy calls — and within the caller's latency budget. Too short and you fail healthy slow calls and add retry load; too long and resources are held by dead calls. → Chapter 19

**Follow-up:** What's an adaptive failure detector, and why is it better than a fixed timeout?</details>

**Q98.** *Mid* — Why shouldn't you order events across machines by wall-clock timestamp?
<details><summary>Answer</summary>Clocks drift and jump — NTP corrections, leap smearing, VM migration — by milliseconds or more, so a later event can carry an earlier timestamp. Use logical clocks or a single sequencer for ordering, and monotonic clocks for durations. → Chapter 19

**Follow-up:** Which clock do you use to measure a timeout?  (Monotonic.)</details>

**Q99.** *Senior* — Why can't a node trust its own belief that it's the leader?
<details><summary>Answer</summary>A process can pause — GC, VM steal, page faults — for longer than its lease, wake up, and act on a lease that expired and was granted to someone else. Safety must be enforced by the resource (fencing), not by the node's belief. → Chapter 19

**Follow-up:** How long can a GC pause be?  (Seconds, in bad cases.)</details>

**Q100.** *Senior* — What's the difference between safety and liveness?
<details><summary>Answer</summary>Safety: nothing bad ever happens (two leaders, a lost committed write). Liveness: something good eventually happens (a leader is elected). Under partitions you may sacrifice liveness temporarily; you must never sacrifice safety. → Chapter 19

**Follow-up:** Give a design choice that trades liveness for safety.  (A minority partition refusing writes.)</details>

**Q101.** *Mid* — What does linearizability guarantee?
<details><summary>Answer</summary>Replicated data behaves like a single copy: once a write completes, every later read — by anyone, anywhere — sees it or something newer, respecting real time. → Chapter 20

**Follow-up:** Name three operations that need it.  (Locks and leader election, uniqueness claims, compare-and-set.)</details>

**Q102.** *Mid* — What are session guarantees, and why are they cheap?
<details><summary>Answer</summary>Read your writes, monotonic reads, monotonic writes, writes follow reads — promises to one client, not the world. They need only per-session routing or tokens, not global coordination, yet they fix most user-visible anomalies. → Chapter 20

**Follow-up:** How do you implement monotonic reads with replicas?  (Pin the session to one replica, or track a minimum position.)</details>

**Q103.** *Mid* — What does causal consistency allow that linearizability doesn't?
<details><summary>Answer</summary>Concurrent operations may be seen in different orders by different clients; only cause-before-effect is guaranteed. That makes it achievable without giving up availability during partitions. → Chapter 20

**Follow-up:** Where is causal the right choice?  (Comment threads, chat replies.)</details>

**Q104.** *Senior* — How would you pick a consistency model for each operation in an e-commerce site?
<details><summary>Answer</summary>Linearizable for payment debits, stock claims, and unique usernames; read-your-writes for a user's own cart and profile; eventual for product counts, recommendations, and search. Make the choice explicit in code, not an accident of which replica answered. → Chapter 20

**Follow-up:** How do you test that the code actually provides it?</details>

**Q105.** *Senior* — What does PACELC add to CAP?
<details><summary>Answer</summary>Else — when there's no partition — you still trade latency against consistency. A system that waits for remote replicas on every write is consistent and slow every day, not just during partitions. That everyday trade-off matters more often. → Chapter 20

**Follow-up:** Classify a Dynamo-style store at low consistency levels.  (PA/EL.)</details>

**Q106.** *Mid* — What problem does consensus solve?
<details><summary>Answer</summary>Getting a group of nodes to agree on a sequence of values — a replicated log — so that agreement holds under crashes and message loss, and progress continues while a majority is up. → Chapter 21

**Follow-up:** Why does a five-node cluster tolerate two failures and not three?</details>

**Q107.** *Mid* — Outline how Raft elects a leader.
<details><summary>Answer</summary>A follower that hears no heartbeat within a randomised timeout becomes a candidate, increments the term, and requests votes. A node votes once per term, and only for a candidate whose log is at least as up to date. A majority makes it leader. → Chapter 21

**Follow-up:** Why are election timeouts randomised?  (To avoid repeated split votes.)</details>

**Q108.** *Senior* — Should you implement your own consensus?
<details><summary>Answer</summary>No. Use etcd, ZooKeeper, or a database built on a proven implementation. Consensus bugs are subtle, rare, and catastrophic, and the coordination service gives you leases, watches, and fencing revisions as primitives. → Chapter 21

**Follow-up:** What must you never store in etcd?  (Application data — it's for small, critical metadata.)</details>

**Q109.** *Senior* — Efficiency lock or correctness lock — why does the distinction matter?
<details><summary>Answer</summary>An efficiency lock avoids duplicate work; if it occasionally fails, you do the work twice. A correctness lock protects an invariant; if it fails, data is corrupted — so it needs consensus-backed leases *and* fencing enforced by the resource. Often a constraint or idempotency removes the need for either. → Chapter 21

**Follow-up:** Is a Redis lock fine for "only one worker sends the daily report"?</details>

**Q110.** *Mid* — What does a Lamport clock give you, and what doesn't it?
<details><summary>Answer</summary>A total order consistent with causality: if A caused B, A's timestamp is smaller. The converse doesn't hold — a smaller timestamp doesn't mean "happened before" — so it can't detect concurrency. → Chapter 22

**Follow-up:** What can detect concurrency?  (Version vectors.)</details>

**Q111.** *Senior* — Why do databases use hybrid logical clocks?
<details><summary>Answer</summary>They respect causality like a logical clock while staying close to wall time, so timestamps are meaningful to humans and usable for snapshot reads, and they fit in 64 bits. → Chapter 22

**Follow-up:** What does Spanner do instead, and what does it cost?  (Bounded clock uncertainty, and commit waits.)</details>

**Q112.** *Mid* — UUIDv4, UUIDv7, or Snowflake IDs?
<details><summary>Answer</summary>UUIDv7 is the default: no coordination, time-ordered so B-tree inserts stay local, 128 bits. Snowflake-style 64-bit IDs when size or sort order within one integer matters, at the cost of assigning worker IDs. UUIDv4 scatters index inserts. → Chapter 22

**Follow-up:** What breaks a Snowflake generator?  (Clock moving backwards; duplicate worker IDs.)</details>

**Q113.** *Mid* — Why is two-phase commit rare across services?
<details><summary>Answer</summary>Participants that voted yes must hold locks until the coordinator decides; if the coordinator fails, they block. It also couples every participant's availability. It belongs inside a database (or between databases one team controls), not across service boundaries. → Chapter 23

**Follow-up:** What replaces it across services?  (Sagas with an outbox.)</details>

**Q114.** *Senior* — Explain the dual-write problem and two fixes.
<details><summary>Answer</summary>Writing to the database and publishing to a broker are two operations; a crash between them loses the event or publishes one for a rolled-back change. Fixes: the transactional outbox, or CDC from the database's log. → Chapter 23

**Follow-up:** Which fix needs no application code change?  (CDC.)</details>

**Q115.** *Mid* — What is an inbox table?
<details><summary>Answer</summary>A table of processed message IDs written in the same transaction as the consumer's state change. A redelivered message finds its ID and is skipped, giving effectively-once processing for consumers whose operations aren't naturally idempotent. → Chapter 23

**Follow-up:** When can you skip the inbox?  (When the operation is naturally idempotent, like setting a state.)</details>

**Q116.** *Senior* — Orchestrated or choreographed saga?
<details><summary>Answer</summary>Orchestration puts the flow in one place — visible, testable, easy to change — at the cost of a coordinating service. Choreography (services reacting to events) suits short flows of two or three steps; beyond that the flow becomes invisible. → Chapter 23

**Follow-up:** Where does the pivot step go, and why?</details>

**Q117.** *Senior* — What does "exactly once" really mean?
<details><summary>Answer</summary>An effect, not a delivery: messages are delivered at least once, and idempotency at each step makes the effect happen once. It has to extend to every system's boundary — including third parties, via their idempotency keys. → Chapter 23

**Follow-up:** Where does Kafka's "exactly-once" stop?  (At Kafka's edge; external side effects are still yours.)</details>

**Q118.** *Mid* — A saga step fails after the card was charged. What happens?
<details><summary>Answer</summary>If the failure is transient, retry the step. If it's a business failure, run the compensations of completed steps in reverse — here, refund the charge. Compensations must themselves be idempotent and retried until they succeed. → Chapter 23

**Follow-up:** What if the compensation can't succeed?  (Escalate to a human with the saga's state.)</details>

**Q119.** *Senior* — How do you test a system for partial-failure bugs?
<details><summary>Answer</summary>Inject the faults: drop, delay, duplicate, and reorder messages; partition nodes; pause processes; skew clocks. Run property checks (linearizability checkers, invariants) under that load. Deterministic simulation finds the rare interleavings. → Chapter 19

**Follow-up:** Name a bug that only appears with duplicate messages.</details>

**Q120.** *Senior* — Two replicas accepted concurrent writes to the same key. Your options?
<details><summary>Answer</summary>Last-write-wins (simple, silently loses one), keep both as siblings for the application or user to merge, merge automatically for mergeable types (CRDTs), or avoid the conflict by routing each key's writes to one home. → Chapter 13

**Follow-up:** Which would you choose for a shopping cart, and why?</details>

---

## 6. Asynchronous Systems

**Q121.** *Junior* — Why put a queue between two services?
<details><summary>Answer</summary>To decouple them in time (the producer doesn't need the consumer running), level load (bursts become backlog), fan events out to many consumers, and isolate retries. You pay with eventual processing and a new component to operate. → Chapter 24

**Follow-up:** When is a synchronous call the better choice?  (When the caller needs the answer now.)</details>

**Q122.** *Mid* — Message queue or partitioned log?
<details><summary>Answer</summary>A queue distributes work: one consumer per message, per-message ack and retry, deleted when done. A log retains ordered events per partition for many consumer groups, with replay. Jobs go on queues; event streams and CDC go on logs. → Chapter 24

**Follow-up:** Why does one slow message hurt a log consumer more than a queue worker?  (Head-of-line blocking in its partition.)</details>

**Q123.** *Mid* — How do you keep all events for one order in order?
<details><summary>Answer</summary>Use the order ID as the partition key: order is guaranteed only within a partition. Choose the key as the entity whose events must stay ordered, and size partition count for peak consumer parallelism. → Chapter 24

**Follow-up:** What happens to ordering when you increase the partition count?</details>

**Q124.** *Mid* — What is a poison message, and what do you do with it?
<details><summary>Answer</summary>A message that fails every time — bad data or a bug. Retry transient failures with bounded backoff, then move it to a dead-letter queue, alert on the DLQ, fix the cause, and redrive. Never let it loop forever. → Chapter 24

**Follow-up:** Why is an unmonitored DLQ worse than none?</details>

**Q125.** *Mid* — What metric tells you a consumer is falling behind?
<details><summary>Answer</summary>Consumer lag, measured in time — the age of the oldest unprocessed message — not message count. Autoscale on it, and alert well before the backlog approaches the log's retention, after which data is lost. → Chapter 24

**Follow-up:** Why is lag in messages misleading?</details>

**Q126.** *Senior* — A visibility timeout is 30 s and some jobs take 2 minutes. What happens?
<details><summary>Answer</summary>The message reappears while the first worker is still processing, so a second worker processes it too — duplicate effects even without failures. Extend the visibility with heartbeats during long work, and keep handlers idempotent anyway. → Chapter 24

**Follow-up:** What should the heartbeat do if the worker has lost the message to another?</details>

**Q127.** *Mid* — Batch or stream processing?
<details><summary>Answer</summary>Batch processes bounded data simply, cheaply, and reproducibly — fine when results can be hours old. Streams process unbounded data with seconds of latency but add state, time, and late data to manage. Many systems use both. → Chapter 25

**Follow-up:** How do you make a batch job safe to retry?  (Overwrite output partitions atomically.)</details>

**Q128.** *Mid* — Event time or processing time?
<details><summary>Answer</summary>Aggregate by event time — when it happened — or results change with every delay and replay. Processing time is only right for operational metrics about the pipeline itself. → Chapter 25

**Follow-up:** How does the system know when a window is complete?  (Watermarks.)</details>

**Q129.** *Senior* — What's a watermark, and what happens to events behind it?
<details><summary>Answer</summary>A watermark is the pipeline's estimate that no earlier events remain; windows emit when it passes them. Later events are dropped, sent to a side output, or produce corrections if allowed lateness keeps the window's state. → Chapter 25

**Follow-up:** Why can one idle partition stall a whole job?</details>

**Q130.** *Senior* — How does a stateful stream processor recover without double counting?
<details><summary>Answer</summary>It checkpoints operator state together with input offsets at a consistent point. On recovery it restores both and replays from those offsets, so each event affects state exactly once. Output to external systems still needs idempotency or transactions. → Chapter 25

**Follow-up:** What's the cost of very frequent checkpoints?</details>

**Q131.** *Senior* — Lambda or kappa architecture?
<details><summary>Answer</summary>Lambda runs a batch and a streaming pipeline — easy reprocessing but duplicated logic that drifts. Kappa runs one streaming pipeline and reprocesses by replaying the log into a new job. Kappa is preferred when the log retains enough history and the stream engine is trusted. → Chapter 25

**Follow-up:** What must be true of raw events either way?  (Kept immutable.)</details>

**Q132.** *Mid* — Command or event?
<details><summary>Answer</summary>A command asks a recipient to decide ("ReserveStock") and may be refused; an event reports something already decided ("StockReserved") and can't be. Disguising commands as events hides coupling. → Chapter 26

**Follow-up:** What name tense signals an event?  (Past tense.)</details>

**Q133.** *Mid* — Event notification or event-carried state transfer?
<details><summary>Answer</summary>Notification carries just IDs, so consumers call back for details — small events, but runtime coupling and load on the source. State transfer carries the data consumers need, so they work independently, at the cost of larger events and schema contracts. → Chapter 26

**Follow-up:** What does a state-carrying event need for consumers to apply it safely?  (A version or aggregate sequence.)</details>

**Q134.** *Senior* — When does CQRS pay for itself?
<details><summary>Answer</summary>When read and write shapes differ sharply — a normalised, invariant-enforcing write model and several query-shaped read models — or when read load dwarfs writes. For CRUD with one shape, it doubles the code for nothing. → Chapter 26

**Follow-up:** What does the UI do about read-model lag after a write?</details>

**Q135.** *Senior* — What does event sourcing cost?
<details><summary>Answer</summary>Rebuilding state by folding events (so snapshots), evolving event schemas forever (upcasting), optimistic concurrency on expected versions, and harder queries (projections). It pays when full history and temporal queries are requirements, as in ledgers. → Chapter 26

**Follow-up:** How do you handle "delete my data" in an immutable event store?  (Crypto-shredding.)</details>

**Q136.** *Mid* — What belongs in an event envelope?
<details><summary>Answer</summary>A unique event ID, type and schema version, the aggregate ID and its sequence number, event time, a correlation or trace ID, and the producer. These let consumers deduplicate, order, evolve, and trace. → Chapter 26

**Follow-up:** Why both event ID and aggregate sequence?</details>

**Q137.** *Senior* — How do event-driven systems go wrong?
<details><summary>Answer</summary>Long choreographed chains nobody can trace, intent lost behind generic "updated" events, consumers coupling to internal schemas, and flows that fail silently in the middle. Keep chains short, name events by business intent, version contracts, and trace across the broker. → Chapter 26

**Follow-up:** How do you answer "where did this order get stuck?"</details>

**Q138.** *Mid* — How does backpressure differ from buffering?
<details><summary>Answer</summary>Buffering absorbs a burst and grows memory or queue depth; backpressure tells the producer to slow down. Unbounded buffers hide overload until they run out; every buffer needs a bound and a policy for when it's full. → Chapter 24

**Follow-up:** Name three full-buffer policies.  (Block, drop oldest, reject new.)</details>

**Q139.** *Senior* — How do you enrich a stream with reference data efficiently?
<details><summary>Answer</summary>Consume the reference table's changelog into a local, co-partitioned state store and join locally. Querying the database per event adds a round trip to every event and loads the database in proportion to event rate. → Chapter 25

**Follow-up:** What does "co-partitioned" require of both streams?</details>

**Q140.** *Senior* — A consumer is idempotent per message, but redelivery in a different order corrupts state. Why?
<details><summary>Answer</summary>Idempotency handles duplicates, not reordering. An older "set status = shipped" applied after a newer "cancelled" regresses state. Carry a per-entity version or sequence and apply only newer versions. → Chapter 24

**Follow-up:** Where does the version come from?  (The producer's aggregate sequence.)</details>

---

## 7. Operating at Scale

**Q141.** *Mid* — Monolith, modular monolith, or microservices?
<details><summary>Answer</summary>Start with a modular monolith: enforced module boundaries and owned data, without the network. Extract a service when there's evidence — independent scaling, release cadence, team ownership, or fault isolation — that outweighs the fixed premium of distribution. → Chapter 27

**Follow-up:** What's the first sign a boundary is in the wrong place?  (Changes routinely span both sides.)</details>

**Q142.** *Mid* — What is a distributed monolith?
<details><summary>Answer</summary>Services that must be released together, share a database, or call each other in deep synchronous chains — all the costs of distribution with none of the independence. Worse than the monolith it replaced. → Chapter 27

**Follow-up:** How do you get out of one?</details>

**Q143.** *Senior* — How do you migrate a monolith to services safely?
<details><summary>Answer</summary>The strangler pattern: put a facade in front, carve a seam, shadow traffic to the new service, shift routing gradually, and migrate data deliberately with one writer at a time. Every step is reversible. → Chapter 27

**Follow-up:** Who owns the data during the migration?</details>

**Q144.** *Mid* — Why must every network call have a timeout?
<details><summary>Answer</summary>Without one, a hung dependency holds the caller's threads, connections, and memory indefinitely — and by Little's law in-flight work grows with latency until the caller fails too. Set connect and request timeouts from the latency budget. → Chapter 28

**Follow-up:** What is deadline propagation?</details>

**Q145.** *Mid* — Why retry in exactly one layer?
<details><summary>Answer</summary>Retries multiply. Three retries at each of four layers can turn one failed request into 4⁴ = 256 calls to the bottom dependency at the moment it's struggling. → Chapter 28

**Follow-up:** What else limits retry amplification?  (Retry budgets.)</details>

**Q146.** *Mid* — Why add jitter to backoff?
<details><summary>Answer</summary>Clients that failed together retry together; exponential backoff alone keeps them synchronised, so each retry wave is a spike. Full jitter — a random delay up to the backoff ceiling — spreads them out. → Chapter 28

**Follow-up:** What else must a retry check?  (That the operation is idempotent and the error transient.)</details>

**Q147.** *Senior* — What is a bulkhead?
<details><summary>Answer</summary>A separate, bounded pool of resources — concurrency slots, connections, threads — per dependency, so one slow dependency exhausts only its own pool instead of the whole service. → Chapter 28

**Follow-up:** How do you size it?  (Little's law with headroom.)</details>

**Q148.** *Senior* — Design the fallbacks for a product page.
<details><summary>Answer</summary>Decide them in advance with product: recommendations fall back to cached best-sellers or hide; reviews hide; personalised price falls back to list price only if the business accepts it; inventory either allows and reconciles or refuses. Security checks fail closed. → Chapter 28

**Follow-up:** How do you know the fallbacks work?  (Test them with fault injection.)</details>

**Q149.** *Mid* — Rate limiting or load shedding?
<details><summary>Answer</summary>Rate limiting enforces per-client fairness against a configured limit and returns `429`. Load shedding protects the whole system during measured overload and returns `503`. You need both. → Chapter 29

**Follow-up:** What signal should drive shedding?  (Concurrency or queue time, not CPU.)</details>

**Q150.** *Mid* — Compare fixed window, sliding window counter, and token bucket.
<details><summary>Answer</summary>Fixed windows are cheap but allow up to 2× the limit across a boundary. Sliding window counters approximate a true window with two counters. Token buckets allow bursts up to the bucket size while enforcing the average rate — the usual API choice. → Chapter 29

**Follow-up:** When do you need the exact sliding log?  (Low limits where precision matters, like login attempts.)</details>

**Q151.** *Senior* — How do you rate-limit across 50 API servers?
<details><summary>Answer</summary>Atomic updates in a shared store (a Redis script per key), or local limits with the global limit divided across instances and accepted inaccuracy. Decide what happens when the shared store is down: usually fail open for rate limits, closed for abuse limits. → Chapter 29

**Follow-up:** How do you avoid the shared store becoming the bottleneck?</details>

**Q152.** *Senior* — What should you shed first during overload?
<details><summary>Answer</summary>Work by criticality — prefetches and background refreshes before user-initiated reads, reads before checkouts — and any request whose caller has already timed out. Shed early and cheaply, at the edge, before work is spent. → Chapter 29

**Follow-up:** How does the server know a request is low priority?</details>

**Q153.** *Junior* — What are RED and USE?
<details><summary>Answer</summary>RED — rate, errors, duration — for services. USE — utilisation, saturation, errors — for resources like CPUs, disks, and pools. Together they cover "is the service healthy" and "which resource is the bottleneck". → Chapter 30

**Follow-up:** Which RED metric should be a histogram?  (Duration.)</details>

**Q154.** *Mid* — Why is high cardinality dangerous in metrics?
<details><summary>Answer</summary>Each unique label combination is a separate series with its own memory and index entries. A `user_id` label turns one metric into millions of series and can take down the metrics system. Put high-cardinality data in logs and traces. → Chapter 30

**Follow-up:** Where would you put the user ID instead?</details>

**Q155.** *Mid* — What should trigger a page?
<details><summary>Answer</summary>User-facing symptoms burning the SLO's error budget fast — multi-window burn-rate alerts — not causes like high CPU. Every page must be urgent, actionable, owned, and linked to a runbook. → Chapter 30

**Follow-up:** Why use two windows in a burn-rate alert?</details>

**Q156.** *Senior* — How do you trace a request through a message queue?
<details><summary>Answer</summary>Propagate the trace context (W3C `traceparent`) in message headers and start the consumer's span as a child or link of the producer's. Make the sampling decision once at the root and carry it along. → Chapter 30

**Follow-up:** Head-based or tail-based sampling for catching rare errors?</details>

**Q157.** *Mid* — Why do most outages follow changes?
<details><summary>Answer</summary>Because stable systems mostly fail when something is changed — code, config, flags, schemas, infrastructure. So the highest-leverage reliability work is making changes small, gradual, observed, and reversible. → Chapter 31

**Follow-up:** Which kind of change is most often deployed without a canary?  (Config.)</details>

**Q158.** *Mid* — Blue/green or canary?
<details><summary>Answer</summary>Blue/green switches everyone at once with instant switch-back, at double capacity. Canary exposes a small share first and expands on evidence, bounding damage from bugs you didn't predict. Canary is the better default; blue/green suits infrastructure swaps. → Chapter 31

**Follow-up:** How do you judge whether the canary is healthy?</details>

**Q159.** *Senior* — How do you rename a column with no downtime?
<details><summary>Answer</summary>Expand–migrate–contract: add the new column, deploy code that writes both, backfill, switch reads, stop writing the old one, then drop it — each step compatible with both the current and previous code version. → Chapter 31

**Follow-up:** Why run migrations separately from the deploy?</details>

**Q160.** *Mid* — Why separate deploying from releasing?
<details><summary>Answer</summary>Feature flags let code ship dark and be turned on gradually, per cohort, and turned off instantly without a deploy. Rollback becomes a flag flip; risky behaviour gets its own exposure curve. → Chapter 31

**Follow-up:** What's the operational debt of flags?  (Stale flags; clean them up.)</details>

**Q161.** *Junior* — What are RPO and RTO?
<details><summary>Answer</summary>Recovery point objective: how much data you can afford to lose. Recovery time objective: how long you can be down. They're set per data class and drive the choice of DR strategy. → Chapter 32

**Follow-up:** What RPO does async cross-region replication give?  (The replication lag.)</details>

**Q162.** *Mid* — Name the DR strategies from cheapest to most expensive.
<details><summary>Answer</summary>Backup and restore (hours), pilot light (data replicating, minimal compute), warm standby (scaled-down full stack), and multi-site active-active (full capacity everywhere, roughly 2× cost or more). → Chapter 32

**Follow-up:** Which one would you choose for a payments ledger?</details>

**Q163.** *Senior* — How do you run active-active without write conflicts?
<details><summary>Answer</summary>Give each record a home region that takes its writes; route each user to their home; keep truly global data (usernames, inventory) in one region or a consensus-replicated store. Failover re-homes users. → Chapter 32

**Follow-up:** What happens to a user whose home region fails mid-session?</details>

**Q164.** *Senior* — Why do backups matter if you replicate across regions?
<details><summary>Answer</summary>Replication copies corruption and accidental deletes instantly. Only point-in-time backups — stored in a separate account, tested by regular restores — protect against your own mistakes and ransomware. → Chapter 32

**Follow-up:** How do you know a backup works?  (Restore it, regularly, and time it.)</details>

**Q165.** *Senior* — Should regional failover be automatic?
<details><summary>Answer</summary>Conservatively, or with a human decision. Judge region health from outside, require sustained evidence, and fence the old primary. False failovers cause their own outages and data loss; for many systems a fast, practised human decision is safer. → Chapter 32

**Follow-up:** Which shared dependencies break failover if you forget them?  (DNS, identity provider, config service, CI/CD.)</details>

**Q166.** *Mid* — What is threat modelling?
<details><summary>Answer</summary>Drawing trust boundaries on the architecture diagram and, for each crossing, asking what an attacker could do — STRIDE: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege — then deciding mitigations. → Chapter 33

**Follow-up:** Where are the trust boundaries in a typical web app?</details>

**Q167.** *Mid* — How should services authenticate to each other?
<details><summary>Answer</summary>With workload identity — mTLS certificates or short-lived tokens issued automatically per workload — not shared static API keys. Propagate the end user's identity too, so downstream services can authorise on it. → Chapter 33

**Follow-up:** What is the confused deputy problem?</details>

**Q168.** *Senior* — RBAC, ABAC, or ReBAC?
<details><summary>Answer</summary>RBAC for administration ("admins can manage billing"); ABAC for attribute rules ("only during business hours, only own region"); ReBAC — relationship tuples, Zanzibar-style — for sharing models like documents and folders. Many products need RBAC plus ReBAC. → Chapter 33

**Follow-up:** Where does authorisation most often get forgotten?  (Lists, search, exports, and caches.)</details>

**Q169.** *Senior* — What is envelope encryption?
<details><summary>Answer</summary>Data is encrypted with a data key; the data key is encrypted with a master key held in a KMS. Rotation re-wraps data keys instead of re-encrypting data, and deleting a tenant's key crypto-shreds their data. → Chapter 33

**Follow-up:** How would you use it for per-tenant deletion?</details>

**Q170.** *Senior* — How do you defend against SSRF in a service that fetches user-supplied URLs?
<details><summary>Answer</summary>Resolve the hostname, reject private, link-local, and metadata addresses after resolution (and after redirects), fetch through an egress proxy with an allowlist, and run the fetcher with no credentials it doesn't need. → Chapter 33

**Follow-up:** Why check after resolution rather than on the hostname string?  (DNS rebinding.)</details>

---

## 8. Case-Study Probes

These are the follow-ups interviewers use inside the case-study rounds. Each answer is the shape of a good response, not a full design; the chapter has the rest.

**Q171.** *Mid* — URL shortener: how do you generate collision-free short keys?
<details><summary>Answer</summary>Lease ranges of a counter to each server and permute the number with a keyed bijection before base62-encoding, so keys are unique without a check and not guessable. Alternatively, random keys with a conditional insert and retry. 7 base62 characters give ~3.5 trillion keys. → Chapter 35

**Follow-up:** Why not just hash the long URL?</details>

**Q172.** *Mid* — URL shortener: 301 or 302?
<details><summary>Answer</summary>302 with short edge caching when you need click analytics and the ability to take links down; 301 lets browsers cache forever, trading both away for lower load. → Chapter 35

**Follow-up:** How do you record clicks without slowing redirects?  (Asynchronously, into a pipeline.)</details>

**Q173.** *Senior* — News feed: fan-out on write or on read?
<details><summary>Answer</summary>Hybrid. Push posts to followers' timelines for normal accounts so reads are cheap; pull posts from accounts above a follower threshold at read time, because one celebrity post would otherwise mean tens of millions of timeline writes. → Chapter 36

**Follow-up:** What happens when an account crosses the threshold?</details>

**Q174.** *Mid* — News feed: what is a timeline, physically?
<details><summary>Answer</summary>A capped, in-memory list of post IDs per user — derived, rebuildable data. Posts are hydrated in batches from a cache at read time, and inactive users are skipped during fan-out and rebuilt on demand. → Chapter 36

**Follow-up:** How do you hide a deleted post that's already in 10 M timelines?  (Filter at read time.)</details>

**Q175.** *Senior* — Chat: how do you order messages in a conversation?
<details><summary>Answer</summary>A per-conversation sequence number assigned by a single owner of the conversation, with sends deduplicated by a client-generated message ID. Clients sync by asking for messages after the last sequence they've seen. → Chapter 37

**Follow-up:** Why not order by server timestamp?</details>

**Q176.** *Mid* — Chat: how do read receipts scale in a large group?
<details><summary>Answer</summary>Store a per-member read cursor (the highest sequence read), not a receipt per message per member, and push cursor updates only to members actively viewing, debounced. → Chapter 37

**Follow-up:** How does presence avoid flooding everyone?</details>

**Q177.** *Senior* — Notification system: how do you never send the same notification twice?
<details><summary>Answer</summary>Producers attach a business-derived idempotency key; the platform deduplicates at ingestion, makes each stage idempotent on that key, and passes it on as the provider's idempotency key where supported. → Chapter 38

**Follow-up:** How do you keep a marketing campaign from delaying password-reset codes?  (Separate queues and reserved provider capacity.)</details>

**Q178.** *Senior* — Key-value store: how do you keep writes available when a replica is down?
<details><summary>Answer</summary>A sloppy quorum: write to the next healthy node on the ring with a hint, and hand the data back when the owner returns. Merkle-tree anti-entropy repairs whatever hints miss. → Chapter 39

**Follow-up:** What does a sloppy quorum do to the W + R > N guarantee?</details>

**Q179.** *Senior* — Key-value store: how are concurrent writes detected and resolved?
<details><summary>Answer</summary>Version vectors per key. If neither version descends from the other, they're concurrent and kept as siblings for the client or a CRDT to merge. Last-write-wins would silently drop one. → Chapter 39

**Follow-up:** How do tombstones interact with anti-entropy?  (Repair must finish within the tombstone grace period.)</details>

**Q180.** *Mid* — Video platform: what dominates cost?
<details><summary>Answer</summary>Delivery bandwidth — over a hundred terabits per second at scale — so the CDN and cache hit ratio dominate, followed by storage for every rendition. Encoding effort is spent where watch time justifies it. → Chapter 40

**Follow-up:** Why are video segments so cache-friendly?  (Immutable, aligned, shared.)</details>

**Q181.** *Mid* — Video platform: how does adaptive bitrate work?
<details><summary>Answer</summary>Each video is encoded into several renditions cut into short segments aligned across renditions. The player chooses each segment's quality from measured throughput and buffer level, switching without stalling. → Chapter 40

**Follow-up:** Why base the decision on buffer level rather than throughput alone?</details>

**Q182.** *Senior* — Ride-hailing: how do you index millions of moving drivers?
<details><summary>Answer</summary>A fixed grid of cells (geohash, S2, H3), so a location update is an O(1) move between cells. Search the rider's cell and neighbours, expanding ring by ring until there are enough candidates, then rank by routed ETA. → Chapter 41

**Follow-up:** Why not a quadtree or R-tree?  (Constant rebalancing under updates.)</details>

**Q183.** *Senior* — Ride-hailing: how do you stop two riders getting the same driver?
<details><summary>Answer</summary>Claim the driver with an atomic conditional update ("set status = dispatched where status = available"), and model trips as a state machine with conditional transitions, so races and retries can't double-assign. → Chapter 41

**Follow-up:** What dominates load in this system?  (Location updates — over a million per second.)</details>

**Q184.** *Mid* — Autocomplete: how do you answer in tens of milliseconds?
<details><summary>Answer</summary>From memory: a trie with the top-k completions precomputed at every node, so a lookup is a short walk independent of prefix popularity. Debouncing, client-side reuse, and CDN caching of shared prefixes remove most requests. → Chapter 42

**Follow-up:** How do trending queries get in without rebuilding the trie?</details>

**Q185.** *Senior* — Payments: how do you avoid charging a customer twice?
<details><summary>Answer</summary>Idempotency at every hop: a client key, a stored payment record, a PSP idempotency key derived from it, and conditional state transitions. An ambiguous PSP timeout puts the payment in an `unknown` state resolved by polling, webhooks, and reconciliation — never by blind retry with a new key. → Chapter 43

**Follow-up:** Why integer minor units for amounts?</details>

**Q186.** *Senior* — Payments: why a double-entry ledger?
<details><summary>Answer</summary>Every transaction is balanced postings to two or more accounts, so money is never created or destroyed by a bug unnoticed; entries are immutable and corrections are new transactions, giving a complete audit trail. Daily three-way reconciliation catches what the ledger can't. → Chapter 43

**Follow-up:** How do you handle a hot system account at 10×?</details>

**Q187.** *Mid* — Web crawler: what bounds throughput?
<details><summary>Answer</summary>Politeness, not worker count: with a delay per host, each host yields about one page per second, so throughput depends on how many hosts are active at once. The frontier is organised around per-host queues and next-allowed-fetch times. → Chapter 44

**Follow-up:** How do you deduplicate billions of URLs cheaply?  (Normalisation plus a Bloom filter.)</details>

**Q188.** *Senior* — Job scheduler: how do you run a job "exactly once"?
<details><summary>Answer</summary>You can't; you run it at least once. Claim due jobs and grant a lease in one transaction, give each claim a fencing token so a stalled worker can't commit, and make handlers idempotent on job ID plus scheduled occurrence. → Chapter 45

**Follow-up:** What should happen to an every-minute job after an hour-long outage?  (Its misfire policy decides — usually fire once.)</details>

**Q189.** *Senior* — Collaborative editor: OT or CRDT?
<details><summary>Answer</summary>OT with one ordering server per document is efficient and proven; CRDTs converge without a central order and support offline and peer-to-peer, at the cost of metadata and tombstones. Either way, persist operations before acknowledging and fuzz-test convergence. → Chapter 46

**Follow-up:** Why can't edits just be applied in arrival order?</details>

**Q190.** *Senior* — Flash sale: how do you sell 50,000 tickets to 2 million people without overselling?
<details><summary>Answer</summary>A waiting room in front admits buyers at a rate tied to backend health; inventory is claimed with atomic conditional updates (sharded counters for general admission); holds expire and are enforced in the claim query. Fairness comes from random order and bot checks, not speed. → Chapter 47

**Follow-up:** What does the queue show when the last ticket sells?</details>

---

## 9. Judgement

**Q191.** *Senior* — When is the right answer "one PostgreSQL instance"?
<details><summary>Answer</summary>When the estimates fit: writes in the low thousands per second, data in the low terabytes, and a read load that replicas and a cache absorb. One primary with replicas and good backups beats a distributed database you can't operate. Revisit when a number says so. → Chapter 11

**Follow-up:** What number would make you change your mind first?</details>

**Q192.** *Senior* — An interviewer says "assume infinite scale". How do you respond?
<details><summary>Answer</summary>Pin it to numbers anyway: "Let's say 100 million daily users, 10:1 read-heavy — that gives ~10k writes/s and ~100k reads/s at peak." Infinite scale has no design; a stated scale does, and you can show what changes at 10×. → Chapter 34

**Follow-up:** Which component breaks first at 10× your stated scale?</details>

**Q193.** *Senior* — When should you not add a cache?
<details><summary>Answer</summary>When the database comfortably handles the load, when data must be fresh for correctness, when the access pattern has no hot set, or when the team can't afford the invalidation bugs. A cache is a consistency problem you choose to have. → Chapter 16

**Follow-up:** What would you try before a cache?  (An index, a query fix, a read replica.)</details>

**Q194.** *Senior* — When should you not use a queue?
<details><summary>Answer</summary>When the caller needs the result now, when ordering and exactly-once effects would cost more than the decoupling buys, or when load is steady and the downstream reliable. Async makes failures quieter, not rarer. → Chapter 24

**Follow-up:** How does a queue change your monitoring?  (Lag and DLQ depth become SLIs.)</details>

**Q195.** *Senior* — How do you decide between strong and eventual consistency for a feature?
<details><summary>Answer</summary>Ask what a stale read costs. If it breaks an invariant or money moves — claims, balances, uniqueness — pay for strong. If it's a slightly old count or feed, eventual is fine and much cheaper. Decide per operation and write it down. → Chapter 20

**Follow-up:** Give a feature where read-your-writes is enough.</details>

**Q196.** *Senior* — How do you know you need microservices?
<details><summary>Answer</summary>Evidence: teams blocked on each other's releases, components with very different scaling or reliability needs, or a fault in one area repeatedly taking down others. Without that, a modular monolith gives most of the structure without the network. → Chapter 27

**Follow-up:** What do you extract first?</details>

**Q197.** *Senior* — What makes a design "good" in a review?
<details><summary>Answer</summary>It meets quantified requirements with headroom, every component is justified by a number or a requirement, trade-offs are written as "X over Y because Z, revisit when W", failure modes are named with their mitigations, and it's the simplest design that does all that. → Chapter 1

**Follow-up:** What's the most common thing missing from design docs you review?</details>

**Q198.** *Senior* — How do you respond when an interviewer pushes back on your choice?
<details><summary>Answer</summary>Treat it as information. Restate their concern, check whether it changes a requirement or an estimate, and either defend the choice with the mechanism and numbers or change it and say why. Holding a wrong position is worse than changing a right one. → Chapter 34

**Follow-up:** When should you *not* change your design after pushback?</details>

**Q199.** *Senior* — What would you build first in a brand-new product with uncertain scale?
<details><summary>Answer</summary>A boring, well-instrumented monolith on a relational database, behind a load balancer, with backups, SLOs, and a deploy pipeline that can roll back. Spend complexity only where an estimate or a measurement says it's needed. → Chapter 1

**Follow-up:** What instrumentation is non-negotiable on day one?</details>

**Q200.** *Senior* — What's the most important question to ask in any design?
<details><summary>Answer</summary>"What happens when this fails?" — asked of every stateful component, every network call, and every assumption about ordering or delivery. Most designs work on the happy path; the differences between them are in the answers to that question. → Chapter 19

**Follow-up:** Pick the riskiest component in your last design and answer it.</details>

---

**Next:** [Appendix B — Design Drills and Coding Challenges →](B-coding-challenges.md)
