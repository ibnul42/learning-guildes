# Appendix D — The System Design Roadmap

A staged plan, with checkpoints you can honestly test yourself against.

**Read this first, because it changes how you'll use everything below.** System design isn't learned by reading architectures; it's learned by predicting what a design will do and then finding out. Every phase below pairs reading with a project from [Appendix C](C-projects.md) and a set of checkpoints phrased as things you can *do*, not things you've *read*. If you can't do a checkpoint without the book open, you haven't finished the phase, whatever the calendar says.

The plan assumes **8–12 hours a week**, that you've built and deployed a web application, and that you're comfortable with SQL and one backend language. If you've never operated anything in production, add two weeks to Phase 6 and do Project 16 slowly — it's where that experience comes from.

Scale the durations to your time. The *order* matters more than the timeline.

---

## The Phases at a Glance

| Phase | Focus | Chapters | Project | Duration |
|---|---|---|---|---|
| 1 | Thinking in numbers | 1–4 | 1 | 2–3 weeks |
| 2 | The request path | 5–9 | 3 | 3–4 weeks |
| 3 | Data | 10–18 | 2, 4, 5, 8 | 6–8 weeks |
| 4 | Distributed systems | 19–23 | 10 | 4–5 weeks |
| 5 | Asynchronous systems | 24–26 | 6, 11 | 3–4 weeks |
| 6 | Operating at scale | 27–33 | 7, 16 | 5–6 weeks |
| 7 | Case studies | 34–48 | 12–15 | 6–8 weeks, then ongoing |

Roughly **7–9 months** at this pace to be the person on a team who can run a design review. Phases 1–7 are this book; the depth after that comes from operating real systems.

**If you have four weeks and an interview,** go to [the sprint](#the-four-week-interview-sprint). Come back afterwards: the sprint teaches you to answer design questions, not to design systems, and the difference shows up in your first on-call rotation.

---

## Phase 1 — Thinking in Numbers

**Chapters 1–4 · 2–3 weeks · Project 1**

This is the phase most people skim and then regret. Every later chapter assumes you reach for an estimate before an opinion, read p99 rather than averages, and think of availability as arithmetic. Do the estimation questions in Chapter 2 by hand before running the code.

**You're ready to move on when you can:**

- Turn "100 M daily users, 20 reads and 2 writes each" into peak requests per second in your head, in under a minute.
- Recite the latency table's orders of magnitude — memory, SSD, same-zone, cross-region — and use them to rule out a design.
- Explain why a service at 90% utilisation has nine times the queueing delay of one at 50%.
- Compute the availability of a path with a redundant component, and name the assumption that makes the number wrong.
- Write an SLO as a ratio of good to valid events, and say what happens when its error budget runs out.

---

## Phase 2 — The Request Path

**Chapters 5–9 · 3–4 weeks · Project 3**

Follow a request from DNS to a response and count the round trips. Chapters 7 and 8 carry the most interview weight; Chapter 9 is the one people find they need when they build anything real-time.

**You're ready to move on when you can:**

- Count the round trips for a cold HTTPS request and say which of them connection reuse removes.
- Explain why round robin fails with one slow backend, and what power-of-two-choices does instead.
- Write the shutdown sequence that makes a deploy invisible to users.
- Implement idempotency keys and say what to return for a duplicate that arrives mid-flight.
- Choose between polling, SSE, and WebSockets for three different products, and justify each with the update rate.

---

## Phase 3 — Data

**Chapters 10–18 · 6–8 weeks · Projects 2, 4, 5, 8**

The longest phase, and the one design interviews lean on hardest. Don't rush Chapters 13–16: replication, partitioning, isolation, and caching are where most real outages and most interview follow-ups live. Build Project 4 before reading Chapter 20; it makes consistency models concrete.

**You're ready to move on when you can:**

- Explain why an LSM tree writes faster than a B-tree and reads slower, using amplification.
- Choose a data store from written access patterns, and argue for "just PostgreSQL" when the numbers allow it.
- Name the three replication-lag anomalies and the guarantee that prevents each.
- Design a partition key for a multi-tenant system with one very large tenant.
- Give a write-skew example and two ways to prevent it.
- Describe the cache-aside stale-set race and a stampede, and the fix for each.
- Rebuild a search index with a new mapping without downtime.

---

## Phase 4 — Distributed Systems

**Chapters 19–23 · 4–5 weeks · Project 10**

The most conceptually demanding phase. Read Chapter 19 twice; it reframes everything after it. Expect Chapter 21 to be slow, and resist implementing your own consensus — Project 10 uses etcd on purpose.

**You're ready to move on when you can:**

- Explain why a timeout doesn't tell you whether an operation happened, and what that forces on retries.
- Say what CAP actually claims, and correct two common misreadings of it.
- Explain why a lease alone can't guarantee mutual exclusion, and how fencing tokens fix it.
- Distinguish "happened before" from "concurrent" and say which clocks can detect each.
- Replace a two-phase commit across services with an outbox and a saga, including the compensations.

---

## Phase 5 — Asynchronous Systems

**Chapters 24–26 · 3–4 weeks · Projects 6, 11**

Short chapters with long consequences. Project 6 is the most valuable project in the appendix for its effort: if you build it carefully and break it with the chaos script, at-least-once delivery and idempotency stop being phrases.

**You're ready to move on when you can:**

- Choose between a queue and a log for a given workload, and explain head-of-line blocking in a partition.
- Prove, for a consumer you wrote, that a redelivered message has no second effect.
- Explain watermarks and what happens to a late event.
- Say when CQRS and event sourcing are worth their cost — and give an example where they aren't.

---

## Phase 6 — Operating at Scale

**Chapters 27–33 · 5–6 weeks · Projects 7, 16**

This phase is where designs meet production. Chapters 28 and 31 prevent the most outages; Chapter 33 is the one design reviews most often skip. Start Project 16 here and keep going with it into Phase 7.

**You're ready to move on when you can:**

- Argue for a modular monolith over microservices for a specific team, and name the evidence that would change your mind.
- Explain how retries in four layers turn one failure into hundreds of calls, and where to put the one retry layer.
- Design a rate limiter and a load shedder, and say why both exist.
- Write a burn-rate alert and the runbook it links to.
- Plan a zero-downtime column rename with expand–migrate–contract.
- Pick a DR strategy from an RPO and RTO, and list the shared dependencies that would break its failover.
- Draw the trust boundaries on a diagram and threat-model one crossing.

---

## Phase 7 — Case Studies

**Chapters 34–48 · 6–8 weeks, then ongoing · Projects 12–15**

Read Chapter 34 first, then treat each case study as a mock interview *before* you read it: set a 45-minute timer, design it on paper using the six phases, and only then read the chapter and compare. The comparison — what you missed, what you over-built — is where the learning is.

**You're ready when you can:**

- Run a 45-minute design for an unseen prompt, keeping to the time budget.
- Produce, for any case study, the estimate that decides its architecture, without notes.
- Name each case study's hardest sub-problem and the mechanism that solves it.
- Answer "what breaks at 10×?" for your own design before the interviewer asks.

After that, the work is ongoing: read postmortems from real companies, review designs at work, and redo a case study every few weeks with a different scale or constraint.

---

## The Four-Week Interview Sprint

For when an interview is close. About 12–15 hours a week. This builds interview fluency on top of whatever you already know; it does not replace the phases.

| Week | Read | Practise |
|---|---|---|
| 1 | Ch 1–4, 34 | The eight estimation drills in [Appendix B](B-coding-challenges.md) §1, out loud and timed. [Appendix A](A-interview-questions.md) §1–2. |
| 2 | Ch 13, 14, 16, 20, 24, 28 | Appendix A §4–6. One case study per day as a timed mock: 35, 36, 37. |
| 3 | Ch 8, 15, 23, 29 | Appendix A §7–8. Timed mocks: 38, 41, 43, 45, 47. |
| 4 | Skim [Appendix F](F-cheatsheet.md) daily | Two full mocks with a partner who interrupts and pushes back. Appendix A §9. Redo your weakest case study. |

**Every day of the sprint:** five rapid-fire questions from Appendix A §1, answered aloud in under fifteen seconds each, and one estimate done in your head.

**The week before:** stop learning new material. Re-run three case studies you've already done, faster, and practise the opening five minutes — requirements and estimate — until it's automatic. That's where nerves cost the most time.

**In the interview:** state requirements as numbers, estimate only what decides the design, draw the simplest working version first, and say "the hard part here is…" before the interviewer has to.

---

## Checkpoints That Catch People Out

These come up in reviews and interviews, and are easy to believe you know until someone asks:

- **"Our database is replicated, so we have backups."** Replication copies your accidental `DELETE` in milliseconds. → Ch 4, 32
- **"We use a quorum, so reads are consistent."** W + R > N gives overlap, not linearizability, and sloppy quorums remove even that. → Ch 13, 20
- **"Kafka gives us exactly-once."** Inside Kafka. Your database write and your email are yours. → Ch 23, 24
- **"We hold a lock, so only one worker writes."** Not after a GC pause, without a fencing token. → Ch 21
- **"The cache hit ratio is 90%, so the database is safe."** Until the cache restarts. → Ch 16
- **"We're at 70% CPU, so we have headroom."** In throughput, not in latency. → Ch 3
- **"We have three replicas in three zones, so we're highly available."** Not from a bad deploy pushed to all three. → Ch 4, 31

---

**Next:** [Appendix E — Best Practices Checklist →](E-best-practices.md)
