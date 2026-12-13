# Distributed Systems Fundamentals and Free Learning Resources

**Date:** 2026-12-14 (IST)  
**Focus:** Senior/Staff Backend Engineering and System Design Interviews

## 1. CAP and PACELC

- **CAP:** During a network partition, trade off availability (every request to a non-failing node receives a response) against consistency (linearizability).
- **PACELC:** If Partition (P), choose Availability (A) vs Consistency (C); Else (E), trade off Latency (L) vs Consistency (C).
- **PA/EL:** Availability during partitions; low latency normally. Classic examples: Cassandra, Amazon Dynamo (configuration-dependent).
- **PC/EC:** Consistency during partitions and normal operation. Examples: Google Spanner; MongoDB under appropriate consistency settings. These are simplified classifications, not universal guarantees.
- **Banking example (Mumbai/Delhi replicas):** During a partition, serve potentially stale balances or reject/delay operations requiring consistent data. Normally, coordinate replicas for stronger guarantees or respond faster with potentially stale data. Balance display and money transfers can have different requirements.
- MySQL, Oracle and Microsoft SQL Server also offer consistency mechanisms; distributed deployments depend on configuration and replication protocol.
- CAP covers partition scenarios; PACELC additionally addresses healthy-network latency/consistency trade-offs.

**References:**
- [DesignGurus — 17. PACELC Theorem](https://www.designgurus.io/learn-system-design/17-pacelc-theorem): System Design Patterns; Grokking the System Design Interview, Volume II; Hard; 5 min; reported updated Aug 2026. Intro public, remainder premium; full article not inspected.
- [Daniel J. Abadi — original PACELC article, 23 April 2010](https://dbmsmusings.blogspot.com/2010/04/problems-with-cap-and-yahoos-little.html)
- [Abadi — IEEE paper, 2012](https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf)

## 2. Quorum (N, R, W)

- **N:** replica count; **R:** read responses required; **W:** write acknowledgements required.
- **R + W > N:** guarantees overlap between fixed read/write replica sets, assuming successful operations. Does not alone guarantee linearizability; concurrent writes, versioning, failure handling and conflict resolution matter. Sloppy quorums may not have the same overlap property.
- **W > N/2:** guarantees overlap between write quorums (not by itself consensus).
- **Example:** N=3, W=2, X changes from 50 to 100; replicas 1 and 2 acknowledge X=100 while replica 3 still has X=50. R=2 must overlap at least one acknowledged replica; correct version selection is still necessary.
- Quorum is useful both during partitions and during normal operation. Smaller quorums can reduce latency; larger quorums may improve guarantees while reducing availability under failures.
- Cassandra: tunable consistency levels `ONE`, `QUORUM`, `ALL`; majority quorum = floor(N/2)+1.

| R | W | Read latency | Write latency | Guaranteed overlap (N=3) |
|--:|--:|---|---|---|
| 1 | 1 | Low | Low | No |
| 2 | 2 | Moderate | Moderate | Yes |
| 1 | 3 | Low | High | Yes |
| 3 | 1 | High | Low | Yes |
| 3 | 3 | High | High | Yes |

Latency labels are illustrative, assuming comparable replica response distributions and parallel requests; actual protocols may differ.

## 3. Latency and throughput

- **Latency:** elapsed time from request to response/completion, usually ms; lower is better.
- **Throughput:** completed requests per unit time (e.g., requests/s); higher is generally better.
- **Example:** Client → Server 20 ms + Server → DB 10 ms + DB → Server 10 ms + Server → Client 20 ms = 60 ms (ignoring extra processing).
- **Parallel replica example:** response times 10, 30, 80 ms; quorum 1 = 10 ms, quorum 2 = 30 ms, quorum 3 = 80 ms, ignoring coordination overhead.
- **P50/P95/P99:** latency thresholds at or below which 50%/95%/99% of measured requests complete; observe tail latency, not just averages.
- **EL:** favor latency; **EC:** favor consistency, via appropriate quorum or stronger coordination.

## 4. Top 10 free learning resources (prior chat ranking)

Popularity figures are approximate snapshots reported in the earlier discussion, not freshly verified or formal peer reviews. Rankings reflect learning suitability, not universal popularity. Public portions are free; some platforms sell additional courses.

| Rank | Resource / author | Reported recognition | Best use |
|--:|---|---|---|
| 1 | AlgoMaster — Ashish Pratap Singh (Amazon, Adobe, Morgan Stanley background; 8+ years reported) | 43.9K stars | Structured concepts |
| 2 | System Design Primer — Donne Martin (Facebook background) | 380.3K stars; 59.5K forks | Comprehensive fundamentals |
| 3 | Martin Kleppmann — Cambridge researcher, former LinkedIn engineer; author of Designing Data-Intensive Applications | 7h videos; 87-page notes; 80%+ students rated excellent (reported) | Distributed systems depth |
| 4 | Arpit Bhayani — Asli Engineering; former Google Staff Engineer (GCP Memorystore, Dataproc); Amazon/Razorpay background | 100+ blogs; 250+ videos (reported) | Engineering internals |
| 5 | Martin Fowler — Patterns of Distributed Systems by Unmesh Joshi (Thoughtworks) | Industry expertise | Architecture patterns |
| 6 | Hello Interview — Evan King, former Meta Staff Engineer/interviewer | 278K YouTube subscribers (reported) | Senior-level interviews |
| 7 | ByteByteGo — Alex Xu/team | 91.2K stars | Visual revision |
| 8 | Distributed Systems for Fun and Profit — Mikito Takada | 2.7K stars | Free theory book |
| 9 | Amazon Builders' Library — Amazon engineers | Industry expertise | Production architecture |
| 10 | DesignGurus — Grokking System Design | 474 stars (reported); 30 patterns | Interview patterns |

### Resource links and coverage

1. **AlgoMaster:** [GitHub](https://github.com/ashishps1/awesome-system-design-resources) · [30 concepts](https://blog.algomaster.io/p/30-system-design-concepts) · [CAP/PACELC/quorum](https://blog.algomaster.io/p/cap-theorem-explained) · [System design newsletter](https://blog.algomaster.io/t/system-design). Scalability, throughput, latency, replication, sharding, caching, indexing, consistent hashing, networking, proxies, queues, idempotency.
2. **System Design Primer:** [GitHub](https://github.com/donnemartin/system-design-primer) · [Performance vs scalability](https://github.com/donnemartin/system-design-primer#performance-vs-scalability) · [Latency vs throughput](https://github.com/donnemartin/system-design-primer#latency-vs-throughput) · [CAP](https://github.com/donnemartin/system-design-primer#cap-theorem) · [Consistency](https://github.com/donnemartin/system-design-primer#consistency-patterns) · [Databases](https://github.com/donnemartin/system-design-primer#database). Diagrams, Python examples, interview exercises, flashcards; some content is dated/simplified.
3. **Martin Kleppmann:** [Cambridge course](https://www.cst.cam.ac.uk/teaching/2122/ConcDisSys/materials.html) · [Personal site](https://martin.kleppmann.com/). Free lectures, notes and exercises: system models, clocks, replication, quorum, consistency, consensus, transactions, fault tolerance. DDIA book is separate.
4. **Arpit Bhayani:** [Blog](https://arpitbhayani.me/) · [GitHub](https://github.com/arpitbbhayani) · [YouTube](https://www.youtube.com/@AsliEngineering). Storage engines, Redis internals, distributed locking, indexing, concurrency, networking, microservices, consistent hashing, papers.
5. **Martin Fowler / Unmesh Joshi:** [Pattern catalog](https://martinfowler.com/articles/patterns-of-distributed-systems/) · [Majority quorum](https://martinfowler.com/articles/patterns-of-distributed-systems/majority-quorum.html) · [Leader and followers](https://martinfowler.com/articles/patterns-of-distributed-systems/leader-follower.html). Write-ahead log (durability), heartbeat (failure detection), generation clock (leadership generations), gossip (dissemination), Lamport clock (event order), high-water mark (committed entries), two-phase commit (transactions). Public summaries; expanded book paid.
6. **Hello Interview:** [System Design in a Hurry](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction) · [Core concepts](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts) · [CAP](https://www.hellointerview.com/learn/system-design/core-concepts/cap-theorem). Ticketmaster, WhatsApp, Uber, feeds, rate limiters. Positive Reddit feedback reported; distinguish founder promotion from independent reviews; some lessons paid.
7. **ByteByteGo:** [System Design 101](https://github.com/ByteByteGoHq/system-design-101) · [Latency numbers](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/which-latency-numbers-should-you-know.md). Visual networking, load balancers, APIs, replication, queues, benchmarks; supplement for depth.
8. **Mikito Takada:** [Free book](https://book.mixu.net/distsys/) · [GitHub](https://github.com/mixu/distsysbook). Replication, consistency, time, consensus, eventual consistency; some material older.
9. **Amazon Builders' Library:** [Articles](https://aws.amazon.com/builders-library/). Latency, network failures, availability, overload, idempotency, timeouts, retries, exponential backoff, jitter.
10. **DesignGurus:** [Free companion repository](https://github.com/design-gurus/grokking-system-design). Quorum, leader election, gossip, circuit breakers, event sourcing, sagas, idempotency, study plans, cheat sheets. Not the full premium course.

## 5. Topic-to-resource study index

| Topics | Preferred resource |
|---|---|
| Latency vs throughput; load balancing | System Design Primer |
| P50/P95/P99; idempotency; fault tolerance | Amazon Builders' Library |
| CAP; database sharding; forward/reverse proxy | AlgoMaster |
| PACELC | Daniel Abadi |
| N/R/W quorum; strong/eventual consistency; replication; Raft/Paxos; distributed transactions | Martin Kleppmann |
| Majority quorum; gossip; leader election; CQRS/event sourcing | Martin Fowler |
| Consistent hashing; database internals; microservices | Arpit Bhayani |
| HLD interview applications | Hello Interview |
| Visual revision | ByteByteGo |

Related fundamentals to study: horizontal vs vertical sharding, horizontal vs vertical scaling, reverse vs forward proxy, Command Query Responsibility Segregation (CQRS), service isolation, monolith vs microservices, real-time analytics, fraud detection, single points of failure, caching, queues, replication, availability, durability, observability and cost.

## 6. Comparative assessment (subjective prior-chat scores /10)

| Resource | Simplicity | Depth | Interview relevance |
|---|--:|--:|--:|
| AlgoMaster | 9.5 | 8.5 | 9 |
| System Design Primer | 9 | 8 | 9 |
| Martin Kleppmann | 8 | 10 | 8.5 |
| Arpit Bhayani | 9 | 9.5 | 9 |
| Martin Fowler | 8.5 | 9.5 | 8.5 |
| Hello Interview | 9.5 | 8.5 | 10 |
| ByteByteGo | 10 | 7.5 | 9 |
| Amazon Builders' Library | 8 | 10 | 8.5 |

These are editorial assessments, not actual user ratings.

## 7. Study roadmap — 52 days, 2 hours/day, 104 hours, ₹0 content cost

| Days | Duration | Resources | Objective |
|---|---:|---|---|
| 1–10 | 10 days | AlgoMaster + System Design Primer | Fundamentals and trade-offs |
| 11–20 | 10 days | Martin Kleppmann | Replication, quorum, consistency, consensus, transactions |
| 21–30 | 10 days | Martin Fowler + Arpit Bhayani | Patterns and engineering internals |
| 31–37 | 7 days | Amazon Builders' Library | Production reliability, scaling, failures |
| 38–52 | 15 days | Hello Interview + ByteByteGo | Interview applications and revision |

**Top three:** AlgoMaster (structured foundations), Martin Kleppmann (distributed systems depth), Arpit Bhayani (engineering internals). Use free material before paying for another subscription. Study each concept through its definition, mechanism, trade-offs, failure modes and example.

**Scope note:** This is a condensed summary of the chat, not a copy of the locked DesignGurus lesson. Links, credentials and popularity snapshots are retained from the earlier discussion; not all were independently rechecked for this note. GitHub stars indicate adoption/interest, not formal technical review. Technical caveats were added where necessary.
