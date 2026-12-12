# Appendix B — Design Drills and Coding Challenges

Thirty-four exercises in two kinds. **Estimation drills** are the arithmetic a design round expects you to do out loud; each solution is a few lines of JavaScript so you can change the inputs and rerun it. **Building blocks** are the components the chapters keep reaching for — caches, filters, clocks, limiters, breakers — implemented small enough to write in an interview and correct enough to trust.

Every solution includes the reasoning and the wrong answer people usually give first. Attempt each one before opening the solution: reading a solution feels like learning in a way that doing one doesn't.

**Difficulty:** `easy` — five minutes. `medium` — twenty, with an edge case you'll miss the first time. `hard` — an hour, or a hint.

All code is Node 22+, ESM, and dependency-free. Every block runs with `node file.mjs` and prints what its trailing comments say. These are teaching implementations: in production you'd use the battle-tested library or managed service, but you should know what it does inside.

---

## Contents

| Section | Count |
|---|---|
| [1. Estimation Drills](#1-estimation-drills) | 8 |
| [2. Caching and Storage](#2-caching-and-storage) | 5 |
| [3. Distribution and Ordering](#3-distribution-and-ordering) | 7 |
| [4. Traffic and Resilience](#4-traffic-and-resilience) | 7 |
| [5. Data Structures From the Case Studies](#5-data-structures-from-the-case-studies) | 7 |

---

## 1. Estimation Drills

### 1. Requests per second from daily users  `easy`
A social app has 40 M daily active users. Each opens the app 8 times a day and each open loads a feed (1 read) and, one time in ten, posts (1 write). Peak is 3× average. What are peak reads and writes per second?
<details><summary>Solution</summary>

```js
const DAU = 40e6, opens = 8, peak = 3, DAY = 1e5; // 86,400 s, rounded to 10⁵ on purpose
const reads = (DAU * opens) / DAY * peak;
const writes = (DAU * opens * 0.1) / DAY * peak;
console.log(`peak reads ~${Math.round(reads / 1000)}k/s, peak writes ~${Math.round(writes / 1000)}k/s`); // peak reads ~10k/s, peak writes ~1k/s
```
**Why:** users × actions ÷ 10⁵, separately for reads and writes, then the peak factor. The 10:1 ratio tells you the read path gets the cache and replicas; 1k writes/s fits one well-provisioned primary.
**Common wrong answer:** dividing by 86,400 and reporting "3,703 reads/s" — false precision for an average that isn't the number you design for.
</details>

### 2. Five years of photo storage  `easy`
Users upload 2 M photos a day at an average 2 MB, stored with 3× replication. Thumbnails add 10%. How much raw storage after five years?
<details><summary>Solution</summary>

```js
const perDay = 2e6 * 2e6 * 1.1;          // bytes, including thumbnails
const fiveYears = perDay * 365 * 5;
const replicated = fiveYears * 3;
console.log(`${(fiveYears / 1e15).toFixed(1)} PB logical, ${(replicated / 1e15).toFixed(1)} PB replicated`); // 8.0 PB logical, 24.1 PB replicated
```
**Why:** petabytes means object storage, not a database (→ Ch 17), and at this size lifecycle tiering of old photos is the biggest cost lever.
**Common wrong answer:** forgetting replication — or applying it to an object store whose price already includes its internal redundancy. Say which you mean.
</details>

### 3. Video egress  `medium`
3 M concurrent viewers watch at an average 5 Mbit/s. What's the egress in Tbit/s, and how many 100 Gbit/s edge servers does that need at 60% utilisation?
<details><summary>Solution</summary>

```js
const tbps = (3e6 * 5e6) / 1e12;
const servers = Math.ceil((tbps * 1e12) / (100e9 * 0.6));
console.log(`${tbps} Tbit/s → ${servers} edge servers`); // 15 Tbit/s → 250 edge servers
```
**Why:** bandwidth, not compute, sizes a video platform (→ Ch 40); running edges at 60% leaves room for a PoP failure and the evening peak.
**Common wrong answer:** mixing bits and bytes. 5 Mbit/s is 0.625 MB/s; get it wrong and you're off by 8×.
</details>

### 4. Sizing a connection pool with Little's law  `easy`
A service makes 600 database queries per second at peak, each holding a connection for 15 ms. It runs on 12 instances, and the database allows 300 connections. Size the per-instance pool.
<details><summary>Solution</summary>

```js
const inFlight = 600 * 0.015;                       // L = λW across the whole fleet
const perInstance = Math.ceil((inFlight / 12) * 2); // ×2 headroom for bursts and uneven balancing
console.log(inFlight, perInstance, 12 * perInstance <= 300); // 9 2 true
```
**Why:** nine connections are busy on average across the whole fleet. A pool of 2 per instance (24 total) is plenty; the common default of 10–20 per instance would ask the database for 240 connections it would mostly hold idle — and during a slowdown, every one of them would be busy.
**Common wrong answer:** sizing pools by instance CPU count, or to "be safe" at 50 per instance, which exhausts the database's limit as soon as you scale out (→ Ch 5).
</details>

### 5. Availability of a request path  `medium`
A request passes through a load balancer (99.99%), an API tier (99.95%), and a database (99.95%). The database is then given a hot standby with independent failures. What's the path availability before and after?
<details><summary>Solution</summary>

```js
const series = (...a) => a.reduce((x, y) => x * y, 1);
const parallel = (...a) => 1 - a.reduce((x, y) => x * (1 - y), 1);
const before = series(0.9999, 0.9995, 0.9995);
const after = series(0.9999, 0.9995, parallel(0.9995, 0.9995));
const pct = (x) => (x * 100).toFixed(3) + '%';
console.log(pct(before), pct(after)); // 99.890% 99.940%
```
**Why:** series availabilities multiply, parallel unavailabilities multiply (→ Ch 4). The standby removes the database from the budget almost entirely; the API tier now dominates.
**Common wrong answer:** assuming the standby is independent when it shares a zone, a deploy, or a failover mechanism with its primary. Correlated failure is what the formula leaves out.
</details>

### 6. An error budget in minutes  `easy`
Your SLO is 99.9% of requests successful over 30 days. You serve a steady 2,000 requests/s. How many failed requests can you afford, and how long does a full outage take to spend it?
<details><summary>Solution</summary>

```js
const total = 2000 * 30 * 86_400;
const budget = total * 0.001;
console.log(`${(budget / 1e6).toFixed(2)} M failed requests ≈ ${budget / 2000 / 60} min of full outage`); // 5.18 M failed requests ≈ 43.2 min of full outage
```
**Why:** a request-based budget converts to time only under a full outage; a 5% error rate spends it 20× more slowly. Burn-rate alerts watch how fast it's being spent (→ Ch 30).
**Common wrong answer:** using 86,400 × 30 as "minutes" — check units on every line.
</details>

### 7. Queueing delay as utilisation rises  `medium`
A worker serves requests in 10 ms on average with random (exponential) arrivals and service times. Compute mean response time at 50%, 80%, 90%, and 95% utilisation.
<details><summary>Solution</summary>

```js
const S = 10; // ms
for (const rho of [0.5, 0.8, 0.9, 0.95]) {
  console.log(`${rho * 100}% → ${(S / (1 - rho)).toFixed(0)} ms`);
}
// 50% → 20 ms
// 80% → 50 ms
// 90% → 100 ms
// 95% → 200 ms
```
**Why:** in an M/M/1 queue, response time is S / (1 − ρ) (→ Ch 3). Going from 90% to 95% busy doubles latency for 5% more throughput. That's why latency-sensitive tiers are run well below saturation.
**Common wrong answer:** "it's at 90% CPU, so we have 10% headroom". Headroom in throughput isn't headroom in latency.
</details>

### 8. Tail latency under fan-out  `medium`
Each backend call is slower than 200 ms 1% of the time. A page fans out to 10, 50, then 100 backends in parallel. What fraction of page loads include at least one slow call?
<details><summary>Solution</summary>

```js
for (const n of [10, 50, 100]) {
  console.log(`${n} calls → ${((1 - 0.99 ** n) * 100).toFixed(0)}% of pages slow`);
}
// 10 calls → 10% of pages slow
// 50 calls → 39% of pages slow
// 100 calls → 63% of pages slow
```
**Why:** a backend's p99 becomes the page's p50 at around 70-way fan-out (→ Ch 3). The fixes are structural: fewer calls, hedged requests, or a deadline after which the page renders without the stragglers.
**Common wrong answer:** "each call is fast 99% of the time, so the page is too."
</details>

---

## 2. Caching and Storage

### 9. LRU cache with per-entry TTL  `medium`
Implement `get(key)` and `set(key, value, ttlMs)` with a capacity limit. Expired entries must never be returned, and eviction removes the least recently used entry. Take `now` as an injectable function.
<details><summary>Solution</summary>

```js
class LruTtlCache {
  #map = new Map(); // insertion order doubles as recency order
  constructor(capacity, now = Date.now) { this.capacity = capacity; this.now = now; }
  get(key) {
    const e = this.#map.get(key);
    if (!e) return undefined;
    if (e.expires <= this.now()) { this.#map.delete(key); return undefined; } // lazy expiry
    this.#map.delete(key); this.#map.set(key, e);                             // move to most recent
    return e.value;
  }
  set(key, value, ttlMs) {
    this.#map.delete(key);
    this.#map.set(key, { value, expires: this.now() + ttlMs });
    if (this.#map.size > this.capacity) this.#map.delete(this.#map.keys().next().value); // oldest
  }
}
let t = 0;
const c = new LruTtlCache(2, () => t);
c.set('a', 1, 100); c.set('b', 2, 100);
c.get('a');                 // a is now most recent
c.set('c', 3, 100);         // evicts b
t = 150;
console.log(c.get('b'), c.get('a'), c.get('c')); // undefined undefined undefined
c.set('d', 4, 1000);
console.log(c.get('d')); // 4
```
**Why:** a JavaScript `Map` iterates in insertion order, so delete-then-set moves a key to the end and the first key is the LRU. Expiry is lazy — checked on read — which is how most caches avoid a timer per key.
**Common wrong answer:** expiring only on eviction, so a stale value is served until the cache happens to fill up.
</details>

### 10. Single-flight loader  `medium`
Write `singleFlight(loader)` returning a function that, for concurrent calls with the same key, runs `loader(key)` once and gives every caller the same result — including the same rejection.
<details><summary>Solution</summary>

```js
function singleFlight(loader) {
  const inFlight = new Map();
  return (key) => {
    if (inFlight.has(key)) return inFlight.get(key);
    const p = Promise.resolve().then(() => loader(key))
      .finally(() => inFlight.delete(key)); // a later call after completion loads again
    inFlight.set(key, p);
    return p;
  };
}
let calls = 0;
const load = singleFlight(async (k) => { calls++; await new Promise((r) => setTimeout(r, 10)); return `v:${k}`; });
const results = await Promise.all([load('x'), load('x'), load('x'), load('y')]);
console.log(results.join(' '), calls); // v:x v:x v:x v:y 2
```
**Why:** this is the per-instance half of stampede protection (→ Ch 16): a hot key expiring triggers one database read per instance instead of one per request. Removing the entry in `finally` means failures aren't cached.
**Common wrong answer:** caching the promise forever — then a transient failure is served to everyone until restart.
</details>

### 11. Bloom filter  `medium`
Implement a Bloom filter with `m` bits and `k` hash functions, using double hashing from two 32-bit hashes. Then size one for 1 M items at a 1% false-positive rate.
<details><summary>Solution</summary>

```js
function hash32(str, seed) {
  let h = 0x811c9dc5 ^ seed;                                      // FNV-1a…
  for (let i = 0; i < str.length; i++) { h ^= str.charCodeAt(i); h = Math.imul(h, 0x01000193); }
  h ^= h >>> 16; h = Math.imul(h, 0x85ebca6b); h ^= h >>> 13;    // …plus an avalanche step, so the
  h = Math.imul(h, 0xc2b2ae35); h ^= h >>> 16;                   // two seeded hashes are independent
  return h >>> 0;
}
class BloomFilter {
  constructor(m, k) { this.m = m; this.k = k; this.bits = new Uint8Array(Math.ceil(m / 8)); }
  #positions(item) {
    const h1 = hash32(item, 0), h2 = (hash32(item, 0x5bd1e995) | 1) >>> 0; // `| 1` makes it signed: undo
    return Array.from({ length: this.k }, (_, i) => (h1 + i * h2) % this.m);
  }
  add(item) { for (const p of this.#positions(item)) this.bits[p >> 3] |= 1 << (p & 7); }
  mightContain(item) { return this.#positions(item).every((p) => this.bits[p >> 3] & (1 << (p & 7))); }
}
const size = (n, p) => {
  const m = Math.ceil((-n * Math.log(p)) / Math.LN2 ** 2);
  return { m, k: Math.round((m / n) * Math.LN2), MB: (m / 8 / 1e6).toFixed(2) };
};
console.log(size(1e6, 0.01)); // { m: 9585059, k: 7, MB: '1.20' }

const bf = new BloomFilter(9_585_059, 7);
for (let i = 0; i < 1e6; i++) bf.add(`url-${i}`);
let fp = 0;
for (let i = 0; i < 1e5; i++) if (bf.mightContain(`other-${i}`)) fp++;
console.log(bf.mightContain('url-42'), (fp / 1e5 * 100).toFixed(1) + '% false positives'); // true 1.0% false positives
```
**Why:** ~9.6 bits per item buys 1% false positives with no false negatives — 1.2 MB instead of storing a million URLs. It's how a crawler skips URLs it has seen and how an LSM tree skips files without the key (→ Ch 10, 44).
**Common wrong answer:** expecting to delete from it. Clearing bits would break other items that share them; use a counting Bloom filter or rebuild.
**Two bugs worth knowing:** in JavaScript, `x | 1` yields a *signed* 32-bit integer, so half of all hashes become negative, their positions go negative, and typed-array writes at negative indexes are silently ignored. That filter reports *false negatives*, the one thing a Bloom filter must never do. And double hashing needs two independent hashes: plain FNV with two seeds is correlated enough to skew the false-positive rate, so mix the bits first. Measure the rate you get; don't trust the formula.
</details>

### 12. Consistent hash ring with virtual nodes  `hard`
Build a ring where each node has `v` virtual nodes, with `nodeFor(key)` and `addNode`. Show that adding a fifth node to four moves roughly a fifth of 100,000 keys, against `hash % N`.
<details><summary>Solution</summary>

```js
const h32 = (s) => { let h = 0x811c9dc5; for (const c of s) { h ^= c.charCodeAt(0); h = Math.imul(h, 0x01000193); } h ^= h >>> 16; h = Math.imul(h, 0x85ebca6b); h ^= h >>> 13; return h >>> 0; };
class Ring {
  #points = []; // sorted [hash, node]
  constructor(vnodes) { this.vnodes = vnodes; }
  addNode(node) {
    for (let i = 0; i < this.vnodes; i++) this.#points.push([h32(`${node}#${i}`), node]);
    this.#points.sort((a, b) => a[0] - b[0]);
  }
  nodeFor(key) {
    const h = h32(key);
    let lo = 0, hi = this.#points.length;           // first point clockwise from h
    while (lo < hi) { const mid = (lo + hi) >> 1; if (this.#points[mid][0] < h) lo = mid + 1; else hi = mid; }
    return this.#points[lo % this.#points.length][1]; // wrap around the ring
  }
}
const keys = Array.from({ length: 100_000 }, (_, i) => `key-${i}`);
const ring = new Ring(200);
['n1', 'n2', 'n3', 'n4'].forEach((n) => ring.addNode(n));
const before = keys.map((k) => ring.nodeFor(k));
ring.addNode('n5');
const movedRing = keys.filter((k, i) => ring.nodeFor(k) !== before[i]).length;
const movedMod = keys.filter((k) => h32(k) % 4 !== h32(k) % 5).length;
console.log(`ring moved ${(movedRing / 1000).toFixed(0)}%, modulo moved ${(movedMod / 1000).toFixed(0)}%`); // ring moved 20%, modulo moved 80%
```
**Why:** adding one node to N moves about 1/(N+1) of keys with consistent hashing, and N/(N+1) with modulo (→ Ch 14). Virtual nodes even out the arc each node owns; with one point per node, the spread is lumpy.
**Common wrong answer:** forgetting the wrap-around, so keys hashing past the last point have no owner.
</details>

### 13. Percentiles from a mergeable histogram  `hard`
Record latencies into logarithmic buckets (each 10% wider than the last), support `merge(other)`, and estimate p50 and p99. Show that merging two servers' histograms gives the combined p99, while averaging their p99s doesn't.
<details><summary>Solution</summary>

```js
class LogHistogram {
  counts = new Map(); total = 0;
  static GROWTH = 1.1;
  #bucket(v) { return Math.floor(Math.log(Math.max(v, 1)) / Math.log(LogHistogram.GROWTH)); }
  record(v) { const b = this.#bucket(v); this.counts.set(b, (this.counts.get(b) ?? 0) + 1); this.total++; }
  merge(o) { for (const [b, c] of o.counts) this.counts.set(b, (this.counts.get(b) ?? 0) + c); this.total += o.total; return this; }
  percentile(p) {
    const target = Math.ceil(this.total * p);
    let seen = 0;
    for (const b of [...this.counts.keys()].sort((x, y) => x - y)) {
      seen += this.counts.get(b);
      if (seen >= target) return Math.round(LogHistogram.GROWTH ** (b + 1)); // bucket upper bound
    }
  }
}
const fast = new LogHistogram(), slow = new LogHistogram();
for (let i = 0; i < 9_900; i++) fast.record(20);            // a healthy server
for (let i = 0; i < 100; i++) fast.record(400);
for (let i = 0; i < 100; i++) slow.record(1_000);           // a struggling one, low traffic
const avgOfP99 = (fast.percentile(0.99) + slow.percentile(0.99)) / 2;
const merged = new LogHistogram().merge(fast).merge(slow);
console.log(fast.percentile(0.99), slow.percentile(0.99), avgOfP99, merged.percentile(0.99)); // 21 1051 536 405
```
**Why:** percentiles don't average (→ Ch 3). The struggling server carries 1% of traffic, so the fleet's true p99 is the fast server's tail, ~400 ms; averaging gives 536 ms. Fixed buckets make histograms mergeable across servers and time, with bounded relative error (here, ≤10%).
**Common wrong answer:** storing a p99 per server per minute and averaging those on the dashboard.
</details>

---

## 3. Distribution and Ordering

### 14. Lamport clocks  `easy`
Implement a Lamport clock with `tick()` for local events, `send()` returning a timestamp, and `receive(ts)`. Show that a message's receive time is always greater than its send time.
<details><summary>Solution</summary>

```js
class LamportClock {
  time = 0;
  tick() { return ++this.time; }
  send() { return this.tick(); }
  receive(ts) { this.time = Math.max(this.time, ts) + 1; return this.time; }
}
const a = new LamportClock(), b = new LamportClock();
a.tick(); a.tick();               // a: 2
const m = a.send();               // a: 3
b.tick();                         // b: 1 — b knows nothing yet
console.log(m, b.receive(m));     // 3 4
```
**Why:** taking the max on receive makes timestamps respect causality (→ Ch 22). But the converse fails: b's earlier event at 1 is smaller than a's 2 without either causing the other.
**Common wrong answer:** using Lamport timestamps to decide whether two writes were concurrent. They can't; version vectors can.
</details>

### 15. Comparing version vectors  `medium`
Write `compare(a, b)` for version vectors (objects of node → counter), returning `'before'`, `'after'`, `'equal'`, or `'concurrent'`.
<details><summary>Solution</summary>

```js
function compare(a, b) {
  let less = false, greater = false;
  for (const n of new Set([...Object.keys(a), ...Object.keys(b)])) {
    const x = a[n] ?? 0, y = b[n] ?? 0;          // a missing entry means "no updates from n"
    if (x < y) less = true;
    if (x > y) greater = true;
  }
  return less && greater ? 'concurrent' : less ? 'before' : greater ? 'after' : 'equal';
}
console.log(
  compare({ A: 1 }, { A: 2 }),
  compare({ A: 2, B: 1 }, { A: 2 }),
  compare({ A: 2 }, { A: 1, B: 1 }),
  compare({ A: 1, B: 1 }, { B: 1, A: 1 }),
); // before after concurrent equal
```
**Why:** "concurrent" is the case that matters: neither write saw the other, so a store must keep both as siblings rather than pick one (→ Ch 22, 39).
**Common wrong answer:** comparing the sums of the counters — that turns concurrent writes into a false order.
</details>

### 16. Snowflake-style IDs  `medium`
Generate 64-bit IDs as 41 bits of milliseconds since a custom epoch, 10 bits of worker ID, and 12 bits of per-millisecond sequence. Handle sequence overflow and a clock that moves backwards.
<details><summary>Solution</summary>

```js
class Snowflake {
  #last = -1n; #seq = 0n;
  constructor(workerId, { epoch = 1_767_225_600_000n, now = () => BigInt(Date.now()) } = {}) {
    if (workerId < 0 || workerId > 1023) throw new RangeError('workerId must fit in 10 bits');
    this.worker = BigInt(workerId); this.epoch = epoch; this.now = now;
  }
  next() {
    let t = this.now();
    if (t < this.#last) throw new Error(`clock moved back ${this.#last - t} ms`); // refuse, never reuse IDs
    if (t === this.#last) {
      this.#seq = (this.#seq + 1n) & 4095n;
      if (this.#seq === 0n) while ((t = this.now()) <= this.#last); // 4,096 used: wait for the next ms
    } else this.#seq = 0n;
    this.#last = t;
    return ((t - this.epoch) << 22n) | (this.worker << 12n) | this.#seq;
  }
}
let fake = 1_767_225_600_123n;
const gen = new Snowflake(7, { now: () => fake });
const [x, y] = [gen.next(), gen.next()];
console.log(x, y, y > x, (x >> 12n) & 1023n); // 515928064n 515928065n true 7n
fake -= 5n;
try { gen.next(); } catch (e) { console.log(e.message); } // clock moved back 5 ms
```
**Why:** time in the high bits makes IDs roughly sortable and index-friendly; the worker ID removes coordination (→ Ch 22). The two failure modes are duplicate worker IDs — assign them with leases — and a backwards clock, which must stop generation rather than risk duplicates.
**Common wrong answer:** using JavaScript `Number`, which loses precision above 2⁵³.
</details>

### 17. UUIDv7  `easy`
Generate RFC 9562 UUIDv7 strings: 48 bits of Unix milliseconds, version 7, the variant bits, and random bits elsewhere.
<details><summary>Solution</summary>

```js
import { randomBytes } from 'node:crypto';
function uuidv7(ms = Date.now()) {
  const b = randomBytes(16);
  b.writeUIntBE(ms, 0, 6);          // 48-bit timestamp, big-endian, so string order = time order
  b[6] = (b[6] & 0x0f) | 0x70;      // version 7
  b[8] = (b[8] & 0x3f) | 0x80;      // RFC variant (10xx)
  const h = b.toString('hex');
  return `${h.slice(0, 8)}-${h.slice(8, 12)}-${h.slice(12, 16)}-${h.slice(16, 20)}-${h.slice(20)}`;
}
const a = uuidv7(1_767_225_600_000), b = uuidv7(1_767_225_600_001);
console.log(a.slice(0, 13), a[14], a < b); // 019b76da-a800 7 true
```
**Why:** UUIDv7 is the sensible default entity ID (→ Ch 22): no coordination, and time-ordered so B-tree inserts land at the right edge of the index instead of on random pages.
**Common wrong answer:** writing the timestamp little-endian, which destroys the sort order that was the point.
</details>

### 18. Resolving a quorum read  `medium`
A read with R = 3 returns `{ replica, value, version }` from three replicas (versions are integers; higher is newer). Return the newest value and the replicas that need read repair.
<details><summary>Solution</summary>

```js
function resolveRead(responses) {
  const newest = responses.reduce((best, r) => (r.version > best.version ? r : best));
  const stale = responses.filter((r) => r.version < newest.version).map((r) => r.replica);
  return { value: newest.value, repair: stale };
}
console.log(resolveRead([
  { replica: 'r1', value: 'blue', version: 7 },
  { replica: 'r2', value: 'green', version: 8 },
  { replica: 'r3', value: 'blue', version: 7 },
])); // { value: 'green', repair: [ 'r1', 'r3' ] }
```
**Why:** with W + R > N at least one response carries the latest acknowledged write; read repair pushes it to the stale replicas so hot keys converge quickly (→ Ch 13, 39).
**Common wrong answer:** majority vote on values. Two stale replicas outvote the one that has the newest write.
</details>

### 19. A fenced lease  `hard`
Implement a lease service granting a lease with a monotonically increasing token, and a storage service that rejects writes with a token older than the newest it has seen. Show a paused client's late write being rejected.
<details><summary>Solution</summary>

```js
class LeaseService {
  #token = 0; #holder = null; #expires = 0;
  constructor(now) { this.now = now; }
  acquire(client, ttl) {
    if (this.#holder && this.#holder !== client && this.now() < this.#expires) return null;
    this.#holder = client; this.#expires = this.now() + ttl;
    return ++this.#token;                         // every grant gets a larger token
  }
}
class Storage {
  #maxToken = 0; data = [];
  write(token, value) {
    if (token < this.#maxToken) return `rejected ${value} (token ${token} < ${this.#maxToken})`;
    this.#maxToken = token; this.data.push(value); return `ok ${value}`;
  }
}
let t = 0;
const leases = new LeaseService(() => t), store = new Storage();
const tokA = leases.acquire('A', 10);   // A holds the lease…
t = 30;                                 // …then pauses for 30 ms (GC), and the lease expires
const tokB = leases.acquire('B', 10);
console.log(store.write(tokB, 'from B')); // ok from B
console.log(store.write(tokA, 'from A')); // rejected from A (token 1 < 2)
```
**Why:** A can't know it was paused, so it can't be trusted to stop itself. Only the resource, comparing tokens, can make the stale write harmless (→ Ch 21).
**Common wrong answer:** having the client check that its lease is still valid before writing — the pause can happen between the check and the write.
</details>

### 20. Merkle tree diff  `hard`
Two replicas hold the same 16 keys, a few with different values. Build a binary Merkle tree over key ranges on each and find the differing keys by comparing hashes top-down. Count how many hash comparisons it took.
<details><summary>Solution</summary>

```js
import { createHash } from 'node:crypto';
const hash = (s) => createHash('sha256').update(s).digest('hex').slice(0, 16);
function build(entries, lo = 0, hi = entries.length) { // entries sorted by key
  if (hi - lo === 1) return { lo, hi, h: hash(entries[lo].join('=')) };
  const mid = (lo + hi) >> 1, l = build(entries, lo, mid), r = build(entries, mid, hi);
  return { lo, hi, h: hash(l.h + r.h), l, r };
}
function diff(a, b, entries, out = [], stats = { compared: 0 }) {
  stats.compared++;
  if (a.h === b.h) return { out, stats };            // whole range identical: skip it
  if (!a.l) { out.push(entries[a.lo][0]); return { out, stats }; }
  diff(a.l, b.l, entries, out, stats); diff(a.r, b.r, entries, out, stats);
  return { out, stats };
}
const keys = Array.from({ length: 16 }, (_, i) => `k${String(i).padStart(2, '0')}`);
const r1 = keys.map((k) => [k, 'v1']);
const r2 = keys.map((k) => [k, k === 'k03' || k === 'k12' ? 'v2' : 'v1']);
const { out, stats } = diff(build(r1), build(r2), r1);
console.log(out, stats.compared); // [ 'k03', 'k12' ] 15
```
**Why:** replicas exchange hashes, not data, and descend only into ranges that differ — 15 comparisons here, and logarithmic in the number of keys per difference at scale. That's how anti-entropy repairs replicas without shipping whole datasets (→ Ch 39).
**Common wrong answer:** building trees over different key ranges on each replica; the trees must cover identical ranges for hashes to be comparable.
</details>

---

## 4. Traffic and Resilience

### 21. Token bucket  `easy`
Implement `allow()` for a token bucket with capacity `burst` refilling at `rate` tokens per second, with an injectable clock and no timers.
<details><summary>Solution</summary>

```js
class TokenBucket {
  constructor(rate, burst, now = () => performance.now() / 1000) {
    Object.assign(this, { rate, burst, now }); this.tokens = burst; this.last = now();
  }
  allow(cost = 1) {
    const t = this.now();
    this.tokens = Math.min(this.burst, this.tokens + (t - this.last) * this.rate); // refill lazily
    this.last = t;
    if (this.tokens < cost) return false;
    this.tokens -= cost; return true;
  }
}
let t = 0;
const tb = new TokenBucket(2, 5, () => t);  // 2/s, bursts of 5
const burst = Array.from({ length: 7 }, () => tb.allow());
t = 1.5;                                    // 3 tokens refilled
const later = Array.from({ length: 4 }, () => tb.allow());
console.log(burst.filter(Boolean).length, later.filter(Boolean).length); // 5 3
```
**Why:** state is two numbers per key, refill is computed on demand, and bursts are allowed up to the bucket size by design (→ Ch 29).
**Common wrong answer:** a `setInterval` adding tokens — one timer per key doesn't scale and drifts.
</details>

### 22. Sliding window counter  `medium`
Approximate a sliding window of `limit` requests per `windowMs` with two fixed-window counters, weighting the previous window by how much of it still overlaps.
<details><summary>Solution</summary>

```js
class SlidingWindowCounter {
  constructor(limit, windowMs, now = Date.now) { Object.assign(this, { limit, windowMs, now }); this.cur = { start: 0, count: 0 }; this.prev = 0; }
  allow() {
    const t = this.now(), start = Math.floor(t / this.windowMs) * this.windowMs;
    if (start !== this.cur.start) {
      this.prev = start - this.cur.start === this.windowMs ? this.cur.count : 0; // skipped windows count as 0
      this.cur = { start, count: 0 };
    }
    const overlap = 1 - (t - start) / this.windowMs;
    if (this.prev * overlap + this.cur.count >= this.limit) return false;
    this.cur.count++; return true;
  }
}
let t = 0;
const lim = new SlidingWindowCounter(10, 1000, () => t);
t = 900; const first = Array.from({ length: 10 }, () => lim.allow()).filter(Boolean).length;
t = 1100; const second = Array.from({ length: 10 }, () => lim.allow()).filter(Boolean).length;
console.log(first, second); // 10 1
```
**Why:** a fixed window would allow 20 requests in the 200 ms around the boundary; here at t = 1,100 the previous window still counts for 90%, so only one more request fits (→ Ch 29).
**Common wrong answer:** resetting `prev` to the current count even when a whole window was skipped, which carries stale traffic forward.
</details>

### 23. Circuit breaker  `medium`
Implement a breaker that opens after `threshold` failures in the last `windowSize` calls, fails fast while open, and after `cooldownMs` lets one probe through (half-open) to decide whether to close.
<details><summary>Solution</summary>

```js
class CircuitBreaker {
  #results = []; #state = 'closed'; #openedAt = 0; #probing = false;
  constructor({ threshold = 5, windowSize = 10, cooldownMs = 5000, now = Date.now } = {}) {
    Object.assign(this, { threshold, windowSize, cooldownMs, now });
  }
  get state() { return this.#state; }
  async call(fn) {
    if (this.#state === 'open') {
      if (this.now() - this.#openedAt < this.cooldownMs || this.#probing) throw new Error('circuit open');
      this.#state = 'half-open';
    }
    if (this.#state === 'half-open') {
      if (this.#probing) throw new Error('circuit open');
      this.#probing = true;                                      // exactly one probe at a time
    }
    try {
      const v = await fn();
      this.#record(true); return v;
    } catch (e) { this.#record(false); throw e; }
    finally { this.#probing = false; }
  }
  #record(ok) {
    if (this.#state === 'half-open') {
      this.#state = ok ? 'closed' : 'open';
      if (ok) this.#results = []; else this.#openedAt = this.now();
      return;
    }
    this.#results = [...this.#results, ok].slice(-this.windowSize);
    if (this.#results.filter((r) => !r).length >= this.threshold) { this.#state = 'open'; this.#openedAt = this.now(); }
  }
}
let t = 0;
const cb = new CircuitBreaker({ threshold: 3, windowSize: 5, cooldownMs: 1000, now: () => t });
const fail = () => Promise.reject(new Error('boom')), ok = () => Promise.resolve('ok');
for (let i = 0; i < 3; i++) await cb.call(fail).catch(() => {});
const fastFail = await cb.call(ok).catch((e) => e.message);
t = 1500;
const probe = await cb.call(ok);
console.log(fastFail, probe, cb.state); // circuit open ok closed
```
**Why:** while open, callers fail in microseconds instead of waiting on timeouts, and the dependency gets room to recover; the single half-open probe avoids hitting a recovering service with full traffic (→ Ch 28).
**Common wrong answer:** letting every request through in half-open, which re-creates the overload the breaker was protecting against.
</details>

### 24. Retries with a deadline and full jitter  `medium`
Write `retry(fn, { attempts, baseMs, deadline, isRetryable, sleep, rand, now })`: retry only retryable errors, with full-jitter backoff, never sleeping past the overall deadline.
<details><summary>Solution</summary>

```js
async function retry(fn, { attempts = 4, baseMs = 100, deadline, isRetryable = () => true,
  sleep = (ms) => new Promise((r) => setTimeout(r, ms)), rand = Math.random, now = Date.now } = {}) {
  for (let i = 0; ; i++) {
    try { return await fn(i); }
    catch (err) {
      if (i + 1 >= attempts || !isRetryable(err)) throw err;
      const delay = rand() * baseMs * 2 ** i;            // full jitter
      if (now() + delay >= deadline) throw err;          // no time left: fail now, don't sleep then fail
      await sleep(delay);
    }
  }
}
let t = 0; const log = [];
const flaky = async (i) => { log.push(i); if (i < 2) throw Object.assign(new Error('503'), { status: 503 }); return 'done'; };
const opts = { baseMs: 100, deadline: 1000, rand: () => 0.5, now: () => t, sleep: async (ms) => { t += ms; } };
console.log(await retry(flaky, { ...opts, isRetryable: (e) => e.status >= 500 }), log.join(','), t); // done 0,1,2 150
const bad = async () => { throw Object.assign(new Error('400'), { status: 400 }); };
console.log(await retry(bad, { ...opts, isRetryable: (e) => e.status >= 500 }).catch((e) => e.message)); // 400
```
**Why:** a retry that can't finish before the caller gives up is pure extra load; client errors never become successes by repetition (→ Ch 28).
**Common wrong answer:** retrying every error, including `400`s and non-idempotent `POST`s without idempotency keys.
</details>

### 25. Bulkhead  `easy`
Implement `bulkhead(limit, queueLimit)` returning `run(fn)` that allows at most `limit` concurrent executions, queues up to `queueLimit` more, and rejects the rest immediately.
<details><summary>Solution</summary>

```js
function bulkhead(limit, queueLimit) {
  let active = 0; const queue = [];
  const next = () => { if (active < limit && queue.length) queue.shift()(); };
  return function run(fn) {
    if (active >= limit && queue.length >= queueLimit) return Promise.reject(new Error('bulkhead full'));
    return new Promise((resolve, reject) => {
      const start = () => { active++; Promise.resolve().then(fn).then(resolve, reject).finally(() => { active--; next(); }); };
      active < limit ? start() : queue.push(start);
    });
  };
}
const run = bulkhead(2, 1);
const slow = () => new Promise((r) => setTimeout(() => r('ok'), 20));
const results = await Promise.allSettled([run(slow), run(slow), run(slow), run(slow)]);
console.log(results.map((r) => r.value ?? r.reason.message).join(' | ')); // ok | ok | ok | bulkhead full
```
**Why:** a slow dependency can now hold at most two slots of this service; everything beyond the small queue fails fast instead of piling up memory and latency (→ Ch 28).
**Common wrong answer:** an unbounded queue — that's not a bulkhead, just a slower way to run out of memory.
</details>

### 26. Power-of-two-choices balancing  `medium`
Simulate 10 backends where one is 10× slower. Route 10,000 requests by random choice and by power-of-two-choices on outstanding requests, and compare how many land on the slow backend.
<details><summary>Solution</summary>

```js
let seed = 42; const rand = () => ((seed = (seed * 1664525 + 1013904223) >>> 0) / 2 ** 32); // seeded LCG
function simulate(pick) {
  const outstanding = Array(10).fill(0), served = Array(10).fill(0), done = [];
  for (let t = 0; t < 10_000; t++) {
    for (let i = done.length - 1; i >= 0; i--) if (done[i][0] <= t) { outstanding[done[i][1]]--; done.splice(i, 1); }
    const b = pick(outstanding);
    outstanding[b]++; served[b]++;
    done.push([t + (b === 0 ? 50 : 5), b]); // backend 0 takes 10× longer
  }
  return served[0];
}
const random = () => Math.floor(rand() * 10);
const p2c = (o) => { const a = Math.floor(rand() * 10), b = Math.floor(rand() * 10); return o[a] <= o[b] ? a : b; };
console.log(`random: ${simulate(random)} to slow backend, p2c: ${simulate(p2c)}`); // random: 1005 to slow backend, p2c: 324
```
**Why:** comparing just two random candidates is enough to steer away from a backend that's accumulating work, without global coordination or herding (→ Ch 7).
**Common wrong answer:** always picking the global least-loaded backend from a stale view — many balancers then stampede the same "best" one.
</details>

### 27. Idempotency store  `hard`
Implement `handle(key, requestHash, operation)` for idempotent `POST`s: the first call claims the key and stores the response; a duplicate gets the stored response; a duplicate during processing gets `409`; a reuse with a different body gets `422`.
<details><summary>Solution</summary>

```js
class IdempotencyStore {
  #records = new Map(); // in production: a table with a unique key and a TTL
  async handle(key, requestHash, operation) {
    const existing = this.#records.get(key);
    if (existing) {
      if (existing.requestHash !== requestHash) return { status: 422, body: 'key reused with a different request' };
      if (existing.state === 'processing') return { status: 409, body: 'request in progress' };
      return { ...existing.response, replayed: true };
    }
    this.#records.set(key, { requestHash, state: 'processing' });      // atomic claim (INSERT … ON CONFLICT)
    try {
      const response = await operation();
      this.#records.set(key, { requestHash, state: 'done', response });
      return response;
    } catch (e) {
      this.#records.delete(key);                                        // failed before effect: allow a retry
      throw e;
    }
  }
}
const store = new IdempotencyStore();
let charges = 0;
const charge = async () => { charges++; await new Promise((r) => setTimeout(r, 10)); return { status: 201, body: 'charged' }; };
const [a, b] = await Promise.all([store.handle('k1', 'h1', charge), store.handle('k1', 'h1', charge)]);
const c = await store.handle('k1', 'h1', charge);
const d = await store.handle('k1', 'h2', charge);
console.log(a.status, b.status, c.status, c.replayed, d.status, charges); // 201 409 201 true 422 1
```
**Why:** the claim must be atomic and must happen before the effect, or two concurrent retries both charge (→ Ch 8). Comparing the request hash catches clients that reuse keys by mistake.
**Common wrong answer:** deleting the record when the operation fails *after* its effect — then a retry repeats the effect. Only release the claim when you know nothing happened.
</details>

---

## 5. Data Structures From the Case Studies

### 28. Base62 encoding  `easy`
Encode and decode non-negative `BigInt`s in base62 (`0-9a-zA-Z`). How many characters does 3.5 trillion need?
<details><summary>Solution</summary>

```js
const ALPHABET = '0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ';
function encode(n) {
  if (n === 0n) return '0';
  let s = '';
  while (n > 0n) { s = ALPHABET[Number(n % 62n)] + s; n /= 62n; }
  return s;
}
const decode = (s) => [...s].reduce((n, c) => n * 62n + BigInt(ALPHABET.indexOf(c)), 0n);
const id = 125_000_000_000n;
console.log(encode(id), decode(encode(id)) === id, encode(62n ** 7n - 1n).length, 62 ** 7); // 2crtgcg true 7 3521614606208
```
**Why:** seven base62 characters hold ~3.5 trillion keys (→ Ch 35). Sequential IDs encode to guessable keys, so the URL shortener permutes the number first.
**Common wrong answer:** using `Number` arithmetic, which silently loses precision past 2⁵³.
</details>

### 29. Geohash encoding  `medium`
Encode a latitude/longitude into a geohash of a given length by alternately bisecting longitude and latitude, five bits per base32 character.
<details><summary>Solution</summary>

```js
const BASE32 = '0123456789bcdefghjkmnpqrstuvwxyz';
function geohash(lat, lng, length = 7) {
  let latR = [-90, 90], lngR = [-180, 180], bits = 0, bitCount = 0, even = true, out = '';
  while (out.length < length) {
    const r = even ? lngR : latR, v = even ? lng : lat, mid = (r[0] + r[1]) / 2;
    if (v >= mid) { bits = (bits << 1) | 1; r[0] = mid; } else { bits <<= 1; r[1] = mid; }
    even = !even;
    if (++bitCount === 5) { out += BASE32[bits]; bits = 0; bitCount = 0; }
  }
  return out;
}
const lisbon = geohash(38.7223, -9.1393), nearby = geohash(38.7230, -9.1380), madrid = geohash(40.4168, -3.7038);
console.log(lisbon, nearby, madrid); // eycs210 eycs213 ezjmgtw
```
**Why:** nearby points usually share a prefix, so a cell is a key prefix and "drivers in this cell" is a lookup (→ Ch 41). "Usually" matters: points on either side of a cell edge share no prefix, which is why searches always include neighbouring cells.
**Common wrong answer:** searching only the rider's own cell and missing a driver ten metres away across the boundary.
</details>

### 30. A trie with precomputed top-k  `medium`
Build a trie from `[query, count]` pairs where each node stores its top `k` completions, so `suggest(prefix)` is a walk with no subtree search.
<details><summary>Solution</summary>

```js
class TopKTrie {
  root = { children: new Map(), top: [] };
  constructor(k) { this.k = k; }
  insert(query, count) {
    let node = this.root;
    const update = (n) => {
      n.top = [...n.top.filter(([q]) => q !== query), [query, count]]
        .sort((a, b) => b[1] - a[1] || a[0].localeCompare(b[0])).slice(0, this.k);
    };
    update(node);
    for (const ch of query) {
      if (!node.children.has(ch)) node.children.set(ch, { children: new Map(), top: [] });
      node = node.children.get(ch); update(node);
    }
  }
  suggest(prefix) {
    let node = this.root;
    for (const ch of prefix) { node = node.children.get(ch); if (!node) return []; }
    return node.top.map(([q]) => q);
  }
}
const t = new TopKTrie(3);
for (const [q, c] of [['system design', 900], ['system of a down', 700], ['systemd', 400], ['sysadmin', 300], ['system design interview', 650]]) t.insert(q, c);
console.log(t.suggest('sys'), t.suggest('system d')); // [ 'system design', 'system of a down', 'system design interview' ] [ 'system design', 'system design interview' ]
```
**Why:** lookup cost depends on prefix length, not on how many queries share the prefix — essential when "s" matches millions (→ Ch 42). The price is memory: k entries at every node.
**Common wrong answer:** collecting and sorting the whole subtree on each request, which is fastest for rare prefixes and slowest for the popular ones that get the traffic.
</details>

### 31. Keyset pagination  `medium`
Given rows sorted by `(createdAt desc, id desc)`, write `page(rows, limit, cursor)` that returns a page and an opaque cursor for the next one, correct even when rows share a timestamp.
<details><summary>Solution</summary>

```js
const encodeCursor = (r) => Buffer.from(JSON.stringify([r.createdAt, r.id])).toString('base64url');
const decodeCursor = (c) => JSON.parse(Buffer.from(c, 'base64url').toString());
function page(rows, limit, cursor) {
  // In SQL: WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT $3
  const after = cursor ? decodeCursor(cursor) : null;
  const items = rows
    .filter((r) => !after || r.createdAt < after[0] || (r.createdAt === after[0] && r.id < after[1]))
    .slice(0, limit);
  return { items: items.map((r) => r.id), next: items.length === limit ? encodeCursor(items.at(-1)) : null };
}
const rows = [[105, 'e'], [104, 'd'], [104, 'c'], [104, 'b'], [100, 'a']].map(([createdAt, id]) => ({ createdAt, id }));
const p1 = page(rows, 2), p2 = page(rows, 2, p1.next), p3 = page(rows, 2, p2.next);
console.log(p1.items, p2.items, p3.items, p3.next); // [ 'e', 'd' ] [ 'c', 'b' ] [ 'a' ] null
```
**Why:** the tie-breaking `id` makes the order total, so rows with equal timestamps are neither skipped nor repeated; the seek is an index range scan however deep you page (→ Ch 8).
**Common wrong answer:** a cursor on `createdAt` alone. With three rows at 104, a page boundary inside them silently drops rows.
</details>

### 32. Tumbling windows with a watermark  `hard`
Count events per key in 60-second event-time windows. The watermark is the maximum event time seen minus 10 seconds; emit a window once the watermark passes its end, and send events for already-emitted windows to a `late` list.
<details><summary>Solution</summary>

```js
function windowed(events, { sizeS = 60, maxDelayS = 10 } = {}) {
  const open = new Map(), emitted = [], late = [];
  let maxSeen = -Infinity;
  for (const { key, t } of events) {
    const start = Math.floor(t / sizeS) * sizeS;
    const watermarkBefore = maxSeen - maxDelayS;
    if (start + sizeS <= watermarkBefore) { late.push(`${key}@${t}`); continue; } // window already closed
    const id = `${start}|${key}`;
    open.set(id, (open.get(id) ?? 0) + 1);
    maxSeen = Math.max(maxSeen, t);
    const watermark = maxSeen - maxDelayS;
    for (const [w, count] of open) {
      const ws = Number(w.split('|')[0]);
      if (ws + sizeS <= watermark) { emitted.push(`[${ws},${ws + sizeS}) ${w.split('|')[1]}=${count}`); open.delete(w); }
    }
  }
  return { emitted, late };
}
const events = [{ key: 'a', t: 5 }, { key: 'a', t: 50 }, { key: 'b', t: 58 }, { key: 'a', t: 65 }, { key: 'a', t: 72 }, { key: 'b', t: 55 }];
console.log(windowed(events)); // { emitted: [ '[0,60) a=2', '[0,60) b=1' ], late: [ 'b@55' ] }
```
**Why:** event time makes results independent of arrival order up to the watermark; the event at 72 moves the watermark to 62, closing [0, 60), so the out-of-order event at 55 arrives too late (→ Ch 25). Allowed lateness would keep the window's state a little longer and emit a correction instead.
**Common wrong answer:** keying windows by arrival time — then every replay or delay changes the counts.
</details>

### 33. Checking a double-entry ledger  `medium`
Postings are `{ txn, account, amount }` in integer minor units, debits positive and credits negative. Verify that every transaction balances to zero, and compute account balances.
<details><summary>Solution</summary>

```js
function check(postings) {
  const byTxn = new Map(), balances = new Map();
  for (const { txn, account, amount } of postings) {
    if (!Number.isSafeInteger(amount)) throw new TypeError(`non-integer amount in ${txn}`); // never floats for money
    byTxn.set(txn, (byTxn.get(txn) ?? 0) + amount);
    balances.set(account, (balances.get(account) ?? 0) + amount);
  }
  const unbalanced = [...byTxn].filter(([, sum]) => sum !== 0).map(([t]) => t);
  return { unbalanced, balances: Object.fromEntries(balances) };
}
const { unbalanced, balances } = check([
  { txn: 't1', account: 'customer_cash', amount: 10_000 },  // customer pays 100.00
  { txn: 't1', account: 'merchant_payable', amount: -9_700 },
  { txn: 't1', account: 'fee_revenue', amount: -300 },
  { txn: 't2', account: 'merchant_payable', amount: 9_700 }, // payout, with a bug: credit missing
]);
console.log(unbalanced, balances); // [ 't2' ] { customer_cash: 10000, merchant_payable: 0, fee_revenue: -300 }
```
**Why:** if every transaction sums to zero, money can't appear or vanish through a bug without the check failing (→ Ch 43). In production the database enforces this on write, and integer minor units avoid `0.1 + 0.2` errors.
**Common wrong answer:** storing a mutable `balance` column and updating it, which loses the history needed to explain any number.
</details>

### 34. A seat hold with expiry  `medium`
Seats are rows `{ id, status, holder, holdUntil }`. Write `hold(seat, user, now, ttl)` and `confirm(seat, user, now)` as single conditional updates, so an expired hold can be taken by someone else and can't be confirmed by its old holder.
<details><summary>Solution</summary>

```js
// Each function is one atomic conditional update. In SQL:
//   UPDATE seats SET status='held', holder=$user, hold_until=$now+$ttl
//   WHERE id=$seat AND (status='available' OR (status='held' AND hold_until <= $now))
function hold(seat, user, now, ttl) {
  const free = seat.status === 'available' || (seat.status === 'held' && seat.holdUntil <= now);
  if (!free) return false;
  Object.assign(seat, { status: 'held', holder: user, holdUntil: now + ttl });
  return true;
}
//   UPDATE seats SET status='sold' WHERE id=$seat AND status='held' AND holder=$user AND hold_until > $now
function confirm(seat, user, now) {
  if (seat.status !== 'held' || seat.holder !== user || seat.holdUntil <= now) return false;
  seat.status = 'sold';
  return true;
}
const seat = { id: 'A12', status: 'available' };
const results = [
  hold(seat, 'ana', 0, 600),   // ana holds for 10 minutes
  hold(seat, 'bo', 300, 600),  // still held: bo is refused
  hold(seat, 'bo', 700, 600),  // ana's hold expired at 600: bo takes it, no reaper needed
  confirm(seat, 'ana', 710),   // ana paid too late
  confirm(seat, 'bo', 720),
];
console.log(results.join(' '), seat.status, seat.holder); // true false true false true sold bo
```
**Why:** expiry is enforced in the condition itself, so correctness never depends on a background job releasing holds on time (→ Ch 47). The background job exists only for tidiness.
**Common wrong answer:** checking availability in one query and writing in another — two buyers both see "available" and both hold the seat.
</details>

---

**Next:** [Appendix C — Projects →](C-projects.md)
