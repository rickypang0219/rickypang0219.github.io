## The Pain Point: Crossing a < 5 Mbps Wire

I run into a very concrete physical constraint when dealing with China futures market data: the egress link out of Shenzhen (SZ) can sit **below 5 Mbps**.

At that bandwidth, streaming the entire universe of China futures contracts in real time to Singapore (SGP) is simply not viable. You have to separate what needs to be *complete* from what needs to be *live*:

1. **Anchor full data collection in SZ.** Capture every contract locally and sync the complete dataset to SGP via an end-of-day (EOD) batch transfer (compressed Parquet + checksums).
2. **Subscribe selectively across regions.** When a strategy or tool in SGP needs real-time processing, subscribe only to the active near-month contracts that actually matter for calculation.

From there, the deployment topology becomes obvious: deploy a regional `livehub` instance in each region, let them operate independently, and bridge them with selective live subscriptions plus EOD sync.

Then comes the next unavoidable assumption:

> **Every network connection is unreliable and unstable.** It *will* drop. When it reconnects, how do I know where to resume?

That immediately leads to sequence numbers (`seqNum`). Once I started modeling `seqNum` recovery for cross-region subscriptions (SGP → SZ), I noticed the exact same pattern already existed *inside* each region: ClickHouse writers, UIs, and factor engines all need to track what they have seen and what they missed.

I saw **self-similarity** between intra-region and inter-region communication. It felt like a unifying *foundation model*: every component could communicate through the same cursor-and-sequence API.

Coming from a physics background, I have to stay suspicious of my own excitement whenever I find a clean symmetry. Real-world engineering is not mathematics. As Philip Anderson famously warned in *More Is Different* (1972), knowing the microscopic laws does not automatically let you predict macroscopic behavior when scale changes.

So before locking into this abstraction, I stepped back for a reverse-thinking review:

- Is this concept actually legit, or am I just chasing a pretty unified theory?
- Why does it work—and why is it good design?
- Where are the blind spots where symmetry breaks down?
- Have industry systems tried this, and where did they hit walls?

---

## Why the Foundation Model Is Legit

The short answer: **this concept is completely legitimate**, and it isn't a forced "pseudo-unified theory."

Working backward from a < 5 Mbps cross-border link and flaky connections, I independently re-derived the core primitive of distributed systems and low-latency trading infrastructure: **the immutable sequenced log**—the same fundamental shape behind Nasdaq MoldUDP64, CME MDP 3.0 `(Session, Stream, SeqNum)`, Aeron, and Kafka / JetStream.

Three properties make it genuinely good design:

### 1. Decoupling reliability from the transport

TCP only guarantees in-order delivery within the lifetime of a single socket. The moment a connection drops and reconnects, TCP forgets everything.

Lifting `(epoch, topic, seqNum)` up to the application layer turns the underlying socket into a disposable commodity. You can truly design under the assumption that every connection can die at any time without corrupting your system's mental model.

### 2. Separating state reconstruction (`fold`) from decision-making (`evaluate`)

For path-dependent state like an EWMA or an order book, the key algebraic property is associativity over appended slices:

$$\text{fold}(U, s, X \mathbin{\Vert} Y) = \text{fold}(U, \text{fold}(U, s, X), Y)$$

If events `103..107` are recovered after a gap, you can fold the missing updates in order and evaluate downstream signals once at `107` (only when the state is marked fresh again). That avoids firing stale, phantom signals while replaying through a gap.

### 3. Lowering cognitive and verification overhead

Without a shared cursor model, every subsystem invents its own retry loop: the UI writes one reconnect path, the ClickHouse writer writes another, and the SZ → SGP bridge writes a third ad-hoc backfill script. Sharing a single `(epoch, topic, seqNum)` state machine drastically reduces the surface area you have to reason about and test.

---

## Where Symmetry Breaks: Five Blind Spots (*More Is Different*)

Anderson's point in *More Is Different* is that even when the microscopic rules stay identical, shifting key parameters—latency, bandwidth, fan-out—by orders of magnitude produces **phase transitions** where new failure modes emerge.

Between intra-region (LAN / local memory) and inter-region (SZ ↔ SGP at < 5 Mbps), five concrete blind spots break naive self-similarity.

### Blind Spot 1: Downstream consumers don't share the same time-value function

If you force every consumer onto the exact same strict `ORDERED` gap-repair policy, you introduce **head-of-line (HoL) blocking**:

- **ClickHouse DB** cares about **100% completeness**. Arriving 10 seconds late—or even at EOD—is completely acceptable.
- **Trading UI** cares about **liveness and conflation**. If `seqNum = 103` is dropped, freezing the order book for 2 seconds to wait for `103..104` before rendering `105` is the wrong behavior. A trader wants the latest depth immediately, overwriting in place.
- **FactorEngine** cares about **path correctness with a freshness gate**. On a gap, it should hold or withdraw its output, repair if the state is still within its age budget, and only evaluate once caught up.

You can unify **event identity** (the envelope), but you cannot unify **delivery policy**.

### Blind Spot 2: Repair amplification and congestion collapse under < 5 Mbps

This is the clearest *More Is Different* phase transition:

- **Intra-region (LAN, > 1 Gbps, < 0.5 ms RTT):** Link capacity $C$ dwarfs event rate $r$. Fetching a couple of dropped ticks costs almost nothing and converges instantaneously.
- **Inter-region (SZ → SGP, < 5 Mbps WAN):** Suppose the link drops for 20 seconds right at the 09:00 futures open. When SGP reconnects, the live event rate $r$ is peaking *at the exact same moment* SGP sends a backfill request for backlog $B$.

By basic queuing math, catch-up time is bounded below by:

$$\text{Catch-up time} \ge \frac{B}{C - r}$$

When live traffic plus repair traffic saturates the 5 Mbps pipe ($r + r_{\text{repair}} \ge C$), repair frames starve fresh frames, causing timeouts, new drops, and another round of repair requests. The system enters a **metastable congestion spiral** that never converges.

On a constrained WAN, you cannot replay `seqNum` history without bound. Past a threshold (too many missing ticks or too many seconds behind), the only safe move is to **bail out**: leave the historical gap to the EOD sync, send a fresh snapshot, bump the cursor / re-seed state, and immediately restore real-time flow.

### Blind Spot 3: The `seqNum` event horizon starts at SZ, not at the exchange

If the upstream price adaptor in SZ does not provide a native, lossless exchange sequence number—for instance, when trades are inferred by diffing consecutive snapshots—any updates missed during an upstream drop are gone permanently.

That means `seqNum` is **stamped by SZ `livehub`**, not by the exchange. If SZ briefly disconnects from its upstream adaptor and continues issuing `500 → 501` to SGP, downstream consumers see an apparently seamless sequence while their EWMA and volume state have silently drifted.

**Fix:** Whenever SZ's upstream adaptor starts a new session after a disconnect, SZ must **bump `epoch`** (or emit an explicit `RESET` / `BASELINE` event) and honestly tell every downstream consumer that continuity was broken.

### Blind Spot 4: Per-topic ordering ≠ cross-region factor ordering

For a single contract, `(epoch, topic, seqNum)` defines a clean total order. But as soon as SGP computes a cross-venue or cross-region factor—say, SHFE copper from SZ paired with LME copper received locally in SGP—each topic has its own independent sequence number and completely different transport delay.

Both streams can have 100% gap-free, strictly contiguous `seqNum`s while producing **phantom spread spikes** from timestamp skew (300 ms jitter from SZ vs. 5 ms local LME). A unified sequence API does not solve event-time alignment or skew budgets across streams.

### Blind Spot 5: Reverse coupling (flaky WAN taking down the SZ collector)

The highest-priority invariant of the SZ node is simple: **reliably record the full market locally so the EOD sync to SGP succeeds.**

If inter-region recovery reuses the exact same unbounded RPC backfill path as local clients, a flapping SZ ↔ SGP link can trigger waves of reconnects and backfill queries. If SZ ever hits local disk or ClickHouse—or lets memory buffers grow unboundedly—to serve SGP during trading hours, the flaky cross-border link can destabilize local collection.

**Fix:** Isolate SZ's egress strictly. Serve near-month replay only from a **fixed-size in-memory ring buffer** behind an **egress rate limiter**. If a request falls behind the ring buffer window, immediately return `GAP_TOO_OLD` and force a snapshot reset—never scan disk intraday to rescue a cross-border client.

---

## Thinking Like Effective Field Theory: What to Unify, What to Break

The foundation model doesn't need to be thrown away. Like an **effective field theory** in physics, the right move is to be explicit about which layer preserves symmetry and which layer intentionally breaks it as scale changes:

| Layer | Keep Unified (Symmetry) | Intentionally Break (*More Is Different*) |
| :--- | :--- | :--- |
| **Identity** | Single `(epoch, topic, seqNum, recv_ts)` envelope everywhere; bump `epoch` on every upstream adaptor reset. | Never pretend `seqNum` guarantees exchange-level losslessness; expose upstream resets explicitly. |
| **Delivery Policy** | Shared transport framing and cursor-tracking API. | Three distinct policies: **UI** uses `LatestConflated` (skip gaps, zero blocking); **FactorEngine** uses `OrderedWithBailout` (repair small gaps, snapshot-reset large ones); **DB / EOD** uses `CompleteBatch` (EOD compressed Parquet + checksum). |
| **Cross-Region Boundary** | SGP `livehub` treats SZ `livehub` as just another upstream publisher (self-similarity preserved at the API). | Strict egress guardrails on SZ: rate limiter + bounded in-memory ring buffer; bail out to snapshot on window overflow; never query local ClickHouse intraday for WAN replay. |

---

## Who Else Built This (and Where They Hit the Same Walls)

None of this intuition is isolated. The same mental model—and the exact same phase transitions—show up across classic distributed-systems papers and engineering blogs.

### Systems that validate the unified model

- **LinkedIn — Jay Kreps, *"The Log: What every software engineer should know about real-time data's unifying abstraction"* (2013):** The canonical framing behind Kafka. Replication, pub-sub, and cross-DC sync are all instances of an append-only sequenced log where consumers fold state forward from a cursor.
- **Trading Infra — Aeron, CME MDP 3.0, and Nasdaq MoldUDP64:** Built from day one on the assumption that transport drops packets. Every stream uses `(session/epoch, stream, seqNum)` with separate retransmit channels for small gaps. Aeron takes self-similarity even further by exposing the same publication/subscription API across shared-memory IPC, LAN UDP, and WAN.
- **Meta — *"Wormhole: Reliable Pub-Sub to Support Geo-Replicated Internet Services"* (USENIX NSDI 2015):** Streams local durable log updates using `(shard, datamarker)` cursors to remote regions and heterogeneous consumers—while explicitly isolating slow or reconnecting consumers so they cannot head-of-line block fast ones.
- **Discord — Gateway Protocol (`session_id` + `seq` Resume):** Keeps a bounded resume buffer per session. Short disconnects resume seamlessly with `(session_id, last_seq)`; expired or overflowed buffers return an invalid-session signal and force a full snapshot reset.

### Lessons from pushing self-similarity too far

- **Uber (`uReplicator`) & LinkedIn (`Brooklin`):** Teams initially assumed cross-region Kafka replication was just a standard consumer running across a WAN. Under high RTT and jitter, consumer-group rebalances and retries triggered rebalance storms. The API could stay similar, but flow control, batching, and failover had to be separated.
- **AWS — Marc Brooker, *"Queues Don't Fix Overload"*:** Shows why unbounded queues and automatic retries amplify transient hiccups into metastable failures once arrival plus retry load hits link capacity. Bounded buffers and load shedding (bailing out to a snapshot) are mandatory.
- **Google — Tyler Akidau, *"The World Beyond Batch: Streaming 101 & 102"*:** Separates log/processing order (`seqNum`) from **event time** (when the market actually moved). Joining streams with different latencies requires watermarks and freshness/skew budgets, not just per-topic sequence numbers.
- **Kappa vs. Hybrid architectures:** Pure streaming unification (Kappa) looks clean on paper, but under a < 5 Mbps physical constraint, **hybrid** wins every time: stream only the high-value near-month subset in real time (with snapshot bailout), and let a compressed EOD batch transfer serve as the 100% complete ground truth.

---

## Takeaway

Starting from a < 5 Mbps pipe and flaky sockets led naturally to a proven architecture: an `(epoch, topic, seqNum)` foundation model for identity and state recovery, paired with explicit *More Is Different* guardrails at consumer and cross-region boundaries.

Keep the abstraction clean where it lowers cognitive load—and respect the physics wherever bandwidth, latency, or failure domains change by an order of magnitude.
