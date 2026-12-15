# Master Software Engineering Curriculum & Workbook Audit

**Student:** FAST NUCES (BS SE, 2025) | Software Engineer at JobDiva (Java, Spring Boot, JSP/Servlets, JS/React/Next.js, Oracle/MySQL)  
**Target:** Globally competitive Mid-to-Senior Backend-Heavy Software Engineer (Germany, US, EU, Global Remote) — **heavy emphasis on Backend, Distributed Systems, System Design, and Practical AI; lean Frontend**  
**Study Budget:** 5–8 hours/week (**Track A — Balanced Mastery**, 6.5 hrs/week baseline)  
**Confirmed Environment:** Windows + WSL2 | Docker `28.5.1` | Maven `3.9.12` | Java `8` (default for JobDiva) + `JDK 25` (`C:\Program Files\Java\jdk-25`) | Node `v22.21.0` | Git `2.51.1` | `curl 8.21.0` | **AWS Free Tier: Available**  
**Primary Source of Truth:** [System Design Resource KIT _ Lets Code.xlsx](../System%20Design%20Resource%20KIT%20_%20Lets%20Code.xlsx)

---

## STEP 1 — Comprehensive Workbook Analysis

All **14 worksheets** and **290 embedded hyperlinks** were extracted and audited.

| # | Worksheet | Non-Empty Rows | Hyperlinks | Core Content | Assessment for Your Goals |
|---|---|---:|---:|---|---|
| 1 | **Read Me** | 41 | 0 | Usage guide, interview philosophy, level key (`Foundation`, `Core`, `Advanced`) | Solid interview principles ("no correct design, only justified ones", "say what breaks"). Slight India-market slant. |
| 2 | **Skills Matrix** | 102 | 0 | **99 concepts** across 13 categories (Fundamentals, Networking, Load Balancing, Caching, Databases, Storage, Messaging, Architecture, Reliability, Observability, Security, Performance, LLD, Practice) | Strong backbone for System Design & LLD vocabulary. |
| 3 | **Roadmap** | 17 | 0 | 52-week, 7-phase (Phase 0–6) sequence | Needs reordering (LLD and Reliability placed too late) and pacing adjustment for 5–8 hrs/week. |
| 4 | **Case Studies** | 39 | 0 | **36 worked prompts** (Warm-up → Core → Advanced → Expert) with *Clarify First*, *Components*, *Bottleneck*, and *Follow-ups* | Excellent blank-page practice bank. |
| 5 | **Building Blocks** | 45 | 0 | **42 components** with *What it does*, *When to use*, *When NOT to use*, and *Tools* | High-value reference for trade-off thinking. |
| 6 | **Engineering Blogs** | 38 | 35 | 35 production engineering blogs (Netflix, Uber, Stripe, Discord, Notion, Cloudflare, etc.) | Top-tier bridge from textbook theory to production engineering. |
| 7 | **Free Courses** | 49 | 46 | 46 courses/docs (CMU 15-445, MIT 6.824, Kleppmann Cambridge, Google SRE, AWS/Azure/GCP, Redis/Kafka/K8s docs, Refactoring Guru) | High quality; mixes 5 paid interview courses (Educative, DesignGurus, InterviewReady, Exponent) into a sheet titled "Free Courses". |
| 8 | **YouTube** | 39 | 36 | 36 playlists/videos (Gaurav Sen, Kleppmann, MIT 6.824, CMU DB, Confluent Kafka, TechPrimers, TechWorld with Nana, MIT 6.006) | Contains strong university courses, but **several TechPrimers Java/Spring videos are outdated** (details below). |
| 9 | **GitHub Resources** | 38 | 35 | 35 repositories (`system-design-primer`, `awesome-low-level-design`, `ftgo-application`, `napkin-math`, `build-your-own-x`, `papers-we-love`, etc.) | Very strong curated references; 1 duplicate link inside the sheet. |
| 10 | **Books & Docs** | 40 | 37 | 37 books, papers, and newsletters (DDIA, Database Internals, Google SRE, HPBN, Kafka Definitive Guide, Jepsen, Jay Kreps's *The Log*) | Outstanding reading list; clearly marks free vs. paid. |
| 11 | **Interview Prep** | 70 | 0 | **67 interview questions** across 13 categories with *What they are really testing* | Great diagnostic and retrieval-practice question bank. |
| 12 | **Communities** | 40 | 37 | Forums, creators, mock platforms (Pramp, interviewing.io, Hello Interview), podcasts, conferences | Useful selectively in Phase 5 (avoid social-media distraction early). |
| 13 | **Companies Hiring** | 70 | 67 | 67 companies across Big Tech, FinTech, Data Platforms, India, Europe, Remote | Very useful once filtered to your **Germany/EU/US/Remote** targets (e.g., Zalando, Klarna, Snowflake Berlin, Apple Munich, Google Zurich, Booking.com, Stripe, Uber, Confluent, Datadog, Cloudflare). |
| 14 | **Lets Code Resources** | 37 | 34 | Creator's AI tools, DSA links, placement materials, social channels | Keep DSA links & general tools; skip fresher/BTech/TCS PYQ links. |

> [!NOTE]
> **Resource Verification Policy:** This audit analyzed all 14 sheets, titles, creators, and URLs in the workbook. Live HTTP verification and content inspection of individual links will be done right before each module/lesson is assigned, so you are never sent to a dead or low-value link.

---

## STEP 2 — Curriculum Assessment (Gaps, Redundancies & Reordering)

### 1. Critical Scope Gaps (Missing from Workbook vs. Your Career Profile)
This workbook is a **System Design (HLD + LLD) & Interview Prep Kit**, not a full-stack backend engineering curriculum. The following **7 high-priority areas** from your goals are missing or only superficially mentioned and are added explicitly as structured modules:

1. **Operating Systems Internals** *(Missing)* — Processes/threads, virtual memory, page cache, syscalls, I/O multiplexing (`epoll`), context switching. Essential before truly understanding database engines, Kafka zero-copy, or JVM performance.
2. **Advanced Java & JVM Internals** *(Missing)* — Class loading, Heap/Metaspace, GC (G1/ZGC), Java Memory Model (`volatile`, happens-before), `java.util.concurrent`, Virtual Threads (Java 21+), JFR/thread-dump debugging.
3. **Modern Spring Boot Internals** *(Missing / Outdated)* — IoC/DI, Bean lifecycle, dynamic proxies (`@Transactional` pitfalls), DispatcherServlet lifecycle, Spring Security filter chain, JPA/Hibernate performance traps.
4. **Structured DSA Track** *(Pointer links only)* — Mentioned via 3 external links (`MIT 6.006`, `Awesome-DSA-Resource`, `100 Days DSA`) without integration into the weekly roadmap.
5. **Hands-On Linux, Docker, AWS & CI/CD** *(Minimal)* — Only 2 Kubernetes playlists and cloud architecture whitepapers; lacks practical containerization, Linux debugging, AWS VPC/IAM/ECS/RDS/SQS, and GitHub Actions CI/CD.
6. **React & Next.js Architecture** *(Missing)* — Needed for your backend-heavy full-stack profile (rendering model, RSC, BFF integration, state/caching, auth flows).
7. **Practical AI Engineering** *(1 expert HLD prompt only)* — Lacks LLM APIs, structured outputs, tool calling, RAG, `pgvector`, Spring AI, evaluation harnesses, and guardrails.
8. **Hands-On Implementation Projects** *(Missing)* — Row 6 of `Lets Code Resources` references *"the Projects sheet"*, which **does not exist** in the workbook. We replace passive reading with progressive, non-CRUD engineering projects.

### 2. Outdated, Contradictory, or Duplicated Workbook Items
* **Outdated Spring Cloud Netflix Stack (YouTube sheet):**
  * Row 18: *Spring Cloud, Eureka and **Zuul*** — Netflix Zuul 1 is deprecated; modern equivalent is **Spring Cloud Gateway**.
  * Row 30: *What is **Hystrix** (circuit breakers)* — Netflix Hystrix is EOL (maintenance mode since 2018); modern Java standard is **Resilience4j** (note: the workbook's own `Building Blocks` sheet lists Resilience4j).
  * Row 31: *Distributed log tracing using **Spring Cloud Sleuth*** — Retired in Spring Boot 3+; replaced by **Micrometer Tracing + OpenTelemetry**.
* **Duplicates inflating the "585 resources" count:**
  * `awesome-scalability` appears **twice** on `GitHub Resources` (Row 8 & Row 24, identical URL).
  * ~15 flagship links (`system-design-primer`, `Google SRE Book`, `ByteByteGo`, `Jepsen`, `Napkin Math`, `Latency Numbers`, `awesome-low-level-design`, etc.) are repeated across 2–3 sheets.
  * Case Studies overlap: TinyURL (Row 5) vs. Twitter-scale URL shortener (Row 38); Rate Limiter (Row 6) vs. Public Rate-Limited API Platform (Row 31). We merge these into progressive warm-up → deep-dive pairs.

### 3. Pedagogical Reordering (Why We Change the Workbook's 52-Week Sequence)

| Workbook Sequence | Issue for You | Our Reorganized Sequence |
|---|---|---|
| **LLD in Phase 5 (Weeks 38–42)** | Waiting 9 months to master SOLID, design patterns, and thread-safe object design wastes daily leverage on your 20-year-old JobDiva codebase and delays SDE-2 readiness. | **Moved to Phase 1 (Module 1.3)** right after Java Concurrency. |
| **Observability & Reliability in Phase 4 (Weeks 32–38)** *after* all 36 HLD Case Studies | You cannot produce strong HLD failure stories in Phase 3 without first knowing circuit breakers, bulkheads, backpressure, SLOs, and distributed tracing. | **Moved to Phase 3 (Module 3.2)** *before* HLD Case Studies. |
| **Distributed Systems (MIT 6.824 + Kleppmann + DDIA) in 4 weeks (Weeks 14–18)** | At 5–8 hrs/week (20–32 hrs total), trying to absorb MIT 6.824 + Kleppmann + DDIA without OS/concurrency depth leads to superficial memorization. | **Sequenced after OS, JVM Concurrency, DB Internals, Caching, and Kafka** with scoped, high-leverage chapters & lectures. |
| **36 Case Studies in 10 weeks** | Rushing 3.6 designs/week guarantees shallow pattern matching. | **12 Core Case Studies in depth + 4–6 targeted Advanced Case Studies**, each defended 3 levels deep. |

---

## STEP 3 & STEP 4 — Master Learning Roadmap & Resource Map

### Priority Classification Key
* **[MUST-MASTER]**: Deep internal mechanics, hands-on coding, zero-compromise assessment gate.
* **[WORKING KNOWLEDGE]**: Solid practical competence, architectural trade-offs, production usage.
* **[SPECIALIZED / OPTIONAL]**: Study selectively based on target company or domain.

### Curriculum Dependency Map

```mermaid
flowchart TD
    DSA["Continuous Track: DSA in Java (1.5-2 hrs/wk)"]
    P1["Phase 1: CS, JVM, LLD & Spring Internals (Wks 1-16)"]
    P2["Phase 2: DB Internals, Caching & Kafka (Wks 17-30)"]
    P3["Phase 3: Distributed Systems, Reliability & HLD (Wks 31-48)"]
    P4["Phase 4: Linux, Docker, AWS, CI/CD & Next.js (Wks 49-64)"]
    P5["Phase 5: Practical AI & International Hiring (Wks 65-76)"]

    P1 --> P2 --> P3 --> P4 --> P5
    DSA -.-> P1
    DSA -.-> P2
    DSA -.-> P3
    DSA -.-> P5
```

---

### Continuous Parallel Track — Data Structures & Algorithms (Java)
* **Priority:** `[MUST-MASTER]` | **Cadence:** 1.5–2 hrs/week across Phases 1–4 (3–4 problems/week with spaced repetition)
* **Workbook Resources:** `MIT 6.006: Intro to Algorithms` (YouTube Row 40), `Awesome-DSA-Resource` (GitHub Row 27), `coding-interview-university` (GitHub Row 26), `100 Days DSA Challenge` (Let's Code Row 14).
* **Gap Supplement:** Structured pattern order (Hashing → Two Pointers/Sliding Window → Binary Search → Stacks/Queues → Trees/BST → Heaps → Graphs/BFS/DFS/Shortest Path → Backtracking → Dynamic Programming) implemented strictly in Java using clean idioms and explicit complexity analysis.

---

### PHASE 1: Foundations, Systems Internals & Clean Object Design (Weeks 1–16 | ~104 hrs)

#### Module 1.1 — OS & Computer Networking Internals `[MUST-MASTER]`
1. **What you will learn:** How the OS executes code and manages memory/I/O, and the full network journey of an HTTP/TLS request.
2. **Why it matters:** Every backend bottleneck (connection exhaustion, high p99 latency, slow disk I/O, thread starvation) is ultimately an OS or networking phenomenon.
3. **Prerequisites:** Basic programming & web exposure (satisfied).
4. **Topics & Subtopics:**
   * *OS:* Processes vs. threads, context switching, virtual memory, page cache, user vs. kernel space, syscalls, blocking I/O vs. non-blocking I/O (`epoll`/selectors).
   * *Networking:* DNS resolution, TCP 3-way handshake, flow/congestion control, `TIME_WAIT` & ephemeral ports, TLS 1.3 handshake, HTTP/1.1 keep-alive vs. HTTP/2 multiplexing vs. HTTP/3 (QUIC), WebSockets vs. SSE vs. long polling.
   * *Sizing:* Latency numbers every programmer should know; back-of-the-envelope QPS/bandwidth math.
5. **Workbook Resources & Supplements:**
   * *Workbook:* `High Performance Browser Networking` (`hpbn.co`, Books Row 23), `Cloudflare Learning Center` (Free Courses Row 41), `Latency Numbers` (Books Row 34), `Napkin Math` (GitHub Row 28), `Skills Matrix` (Networking Rows 14–17).
   * *Gap Supplement:* *Operating Systems: Three Easy Pieces (OSTEP)* — selected free chapters on Processes, Scheduling, Paging, Concurrency.
6. **Practical Exercises:** Trace an HTTPS API request end-to-end (`dig`, `curl -v --trace-time`, `ss`); build a tiny single-threaded, thread-per-connection, and Java NIO selector server and compare behavior under concurrent load; estimate QPS/bandwidth for 2 real systems.
7. **Expected Outcomes:** Explain what happens from keystroke to server socket to response byte; reason accurately about latency vs. throughput and I/O bottlenecks.
8. **Estimated Study Time:** **4 weeks (~26 hrs)**.
9. **Assessment Criteria:** End-to-end URL/API walkthrough without gaps; debugging scenario on socket/port exhaustion; 5-minute estimation check.
10. **Gate to Progress:** Reach **Mastery Level 3** on TCP/HTTP/TLS lifecycle, OS threads/page cache, and latency sizing.

#### Module 1.2 — Advanced Java, JVM Internals & Concurrency `[MUST-MASTER]` *(Workbook Gap)*
1. **What you will learn:** How the JVM loads, compiles, allocates, garbage-collects, and synchronizes Java code under concurrency.
2. **Why it matters:** Separates "Java syntax user" from senior JVM backend engineer; immediately helps you debug production memory leaks, GC pauses, and race conditions at JobDiva.
3. **Prerequisites:** Module 1.1 (OS threads & virtual memory).
4. **Topics & Subtopics:**
   * *JVM Internals:* Class loading delegation, bytecode → JIT (C1/C2, tiered compilation), Heap (Young/Old), Metaspace, Stack, Direct ByteBuffers, G1GC & ZGC mechanics, reading GC logs & heap dumps.
   * *Concurrency:* Java Memory Model (visibility, reordering, `volatile`, happens-before), intrinsic locks vs. `ReentrantLock`/`ReadWriteLock`, CAS & atomics, `ThreadPoolExecutor` queues & rejection policies, `CompletableFuture`, `ConcurrentHashMap` internals, Java 21+ Virtual Threads & carrier thread pinning.
5. **Workbook Resources & Supplements:**
   * *Workbook:* `Skills Matrix` (Concurrency in object design, Row 96), `every-programmer-should-know` (GitHub Row 39).
   * *Gap Supplement:* OpenJDK / Java SE official concurrency & GC tuning guides; JEP 444 (Virtual Threads); *Java Concurrency in Practice* core mental models.
6. **Practical Exercises:** Diagnose a seeded memory leak and thread-pool deadlock using `jstack`/VisualVM/JFR; implement a thread-safe bounded blocking queue (`wait/notify` and `Lock/Condition`) and a thread-safe LRU cache with TTL.
7. **Expected Outcomes:** Write deadlock-free concurrent Java; size thread pools for CPU-bound vs. I/O-bound workloads; interpret GC pauses and thread dumps.
8. **Estimated Study Time:** **5 weeks (~32 hrs)**.
9. **Assessment Criteria:** Code review of concurrent data structure; live bug-hunt on a broken multi-threaded Java snippet; JMM conceptual defense.
10. **Gate to Progress:** Reach **Mastery Level 3** on JVM memory/GC and thread safety.

#### Module 1.3 — Low-Level Design (LLD), SOLID & Legacy Refactoring `[MUST-MASTER]` *(Reordered from Workbook Phase 5)*
1. **What you will learn:** Designing extensible, testable, thread-safe object-oriented modules and safely refactoring legacy enterprise code.
2. **Why it matters:** Directly applicable to refactoring JobDiva's 20-year-old codebase AND directly tested in SDE-2 / international machine-coding rounds.
3. **Prerequisites:** Module 1.2 (Java concurrency).
4. **Topics & Subtopics:** SOLID principles with concrete enterprise violations/fixes; Creational (Factory, Builder, Singleton pitfalls), Structural (Adapter, Decorator, Proxy, Facade), Behavioral (Strategy, State, Observer, Chain of Responsibility); UML class/sequence diagrams; composition over inheritance; Strangler Fig & seam-based legacy refactoring; unit testing with JUnit 5 & Mockito.
5. **Workbook Resources & Supplements:**
   * *Workbook:* `Refactoring Guru` (Free Courses Row 44), `awesome-low-level-design` (GitHub Row 11), `low-level-design-primer` (GitHub Row 12), `TechPrimers: Strangler application pattern` (YouTube Row 24), `Interview Prep` (LLD Rows 60–67), `Head First Design Patterns` (Books Row 24).
6. **Practical Exercises:** Design UML + implement in Java (with unit tests & concurrency safety): (1) Multi-channel Notification Engine, (2) Parking Lot, (3) In-memory Rate Limiter library (Token Bucket + Sliding Window), (4) Movie Seat Booking core (BookMyShow-style concurrency).
7. **Expected Outcomes:** Produce clean, modular, SOLID-compliant class designs and defend every abstraction trade-off.
8. **Estimated Study Time:** **4 weeks (~26 hrs)**.
9. **Assessment Criteria:** Timed 60-minute LLD problem + refactoring critique of a bloated legacy-style class.
10. **Gate to Progress:** Reach **Mastery Level 3–4** on SOLID, core GoF patterns, and thread-safe LLD.

#### Module 1.4 — Spring Boot Internals & Production REST APIs `[MUST-MASTER]` *(Workbook Gap)*
1. **What you will learn:** What Spring Boot actually does under the hood and how to build resilient, secure, well-contracted REST APIs.
2. **Why it matters:** Spring Boot is your flagship backend framework; knowing proxy/lifecycle/security internals prevents subtle production bugs.
3. **Prerequisites:** Modules 1.2 & 1.3 (Reflection/Proxies, DI, HTTP/TLS).
4. **Topics & Subtopics:** IoC container & `ApplicationContext`, Bean lifecycle & scopes, JDK Dynamic Proxy vs. CGLIB (and why self-invocation breaks `@Transactional`/`@Async`/`@Cacheable`), Spring MVC `DispatcherServlet` lifecycle, Filters vs. Interceptors vs. ControllerAdvice, REST semantics & versioning, pagination (offset vs. cursor/keyset), idempotency keys, OpenAPI/API-first design, Spring Security filter chain + OAuth2/OIDC/JWT validation.
5. **Workbook Resources & Supplements:**
   * *Workbook:* `Skills Matrix` (API design Row 59, Auth/OAuth2/JWT Rows 80–81), `TechPrimers` (API First/OpenAPI Row 34, OAuth2 Row 36, JWT Row 37), `Stripe Engineering` blog (API design & idempotency).
   * *Gap Supplement:* Official Spring Framework & Spring Boot 3.x reference docs.
6. **Practical Exercises:** Build **Phase 1 Capstone Project** — *Rate-Limited Multi-Tenant Notification API* (Java 21, Spring Boot, OpenAPI, JWT auth, custom rate-limiter filter, cursor pagination, idempotency key store, integration tests, JFR load profile).
7. **Expected Outcomes:** Trace any Spring request from Tomcat/Netty socket through Security Filters, Proxies, Controller, and Serialization; diagnose proxy and auth bugs.
8. **Estimated Study Time:** **3 weeks (~20 hrs)**.
9. **Assessment Criteria:** Capstone code & architecture review + debugging scenarios (`@Transactional` self-invocation, JWT verification trade-offs).
10. **Gate to Progress:** Ship Phase 1 Capstone with passing tests and reach **Mastery Level 3** on Spring internals.

---

### PHASE 2: Database Engineering, Caching & Event-Driven Backend (Weeks 17–30 | ~90 hrs)

#### Module 2.1 — Relational Database Internals & Query Performance `[MUST-MASTER]`
1. **What you will learn:** How RDBMS engines store rows, execute queries, isolate concurrent transactions, and scale on a single node before sharding.
2. **Why it matters:** Databases are the #1 bottleneck in production systems and your daily work on Oracle/MySQL.
3. **Prerequisites:** Module 1.1 (Page cache, disk I/O) & Module 1.4 (Spring Boot).
4. **Topics & Subtopics:** Page layout & buffer pool, B+Trees vs. LSM-Trees, WAL (Write-Ahead Log), clustered vs. secondary indexes, composite index left-prefix rule & covering indexes, reading `EXPLAIN ANALYZE`, join strategies (Nested Loop, Hash, Merge), ACID & MVCC, isolation levels (Read Committed, Repeatable Read, Serializable, anomalies like write skew/phantom reads), row/gap locks & deadlocks, HikariCP connection pool sizing, JPA/Hibernate internals (N+1, fetch joins, batching, OSIV), expand-contract zero-downtime schema migrations.
5. **Workbook Resources & Supplements:**
   * *Workbook:* `CMU 15-445 Intro to Database Systems` (Free Courses Row 22 / YouTube Row 11 — selected storage/index/concurrency lectures), `Keerti Purswani: Databases in Depth` (YouTube Row 13), `Skills Matrix` (Databases Rows 32–45), `Interview Prep` (Rows 18–24), `Database Internals` (Books Row 11, reference).
6. **Practical Exercises:** Seed 5M rows in PostgreSQL (Docker); diagnose slow queries via `EXPLAIN ANALYZE` and reduce latency from seconds to <10ms; reproduce lost-update and deadlock bugs in Spring Boot and fix with optimistic (`@Version`) vs. pessimistic (`FOR UPDATE`) locking.
7. **Expected Outcomes:** Tune slow SQL methodically, choose correct isolation levels/locks, size connection pools, and plan zero-downtime migrations.
8. **Estimated Study Time:** **5 weeks (~32 hrs)**.
9. **Assessment Criteria:** Query-plan optimization challenge + concurrency anomaly diagnosis + zero-downtime migration design for a 500M-row table.
10. **Gate to Progress:** Reach **Mastery Level 4** on indexing, execution plans, and transaction isolation.

#### Module 2.2 — Scaling Databases, NoSQL Models & Storage `[MUST-MASTER]`
1. **What you will learn:** How to scale reads and writes beyond a single node, select among database families, and architect blob/file storage.
2. **Why it matters:** Core to every mid/senior backend and system design decision ("Postgres or Cassandra? How do you shard?").
3. **Prerequisites:** Module 2.1.
4. **Topics & Subtopics:** Leader-follower, multi-leader, and leaderless replication; replication lag & read-your-writes consistency; partitioning & sharding strategies, partition keys, hot partitions/skew, consistent hashing with virtual nodes; NoSQL families (Key-Value, Document, Wide-Column, Graph, Search/Elasticsearch, Time-Series, OLAP); Object vs. Block vs. File storage, presigned URLs, lifecycle tiering.
5. **Workbook Resources & Supplements:**
   * *Workbook:* `Building Blocks` (Rows 12–22), `Skills Matrix` (Databases Rows 35–44, Storage Rows 46–48), `Notion Engineering` (Postgres sharding, Blogs Row 29), `Discord Engineering` (Cassandra→ScyllaDB, Blogs Row 9), `awesome-databases` (GitHub Row 31).
6. **Practical Exercises:** Set up Postgres primary + read replica in Docker Compose with Spring read/write routing; implement a consistent hashing ring with virtual nodes in Java and verify key movement % when adding/removing a node; design schemas + shard keys for 3 contrasting workloads.
7. **Expected Outcomes:** Defend SQL vs. NoSQL choices from access patterns, design resilient partition keys, and mitigate hot shards.
8. **Estimated Study Time:** **4 weeks (~26 hrs)**.
9. **Assessment Criteria:** Defense of 3 database/sharding architectures under adversarial follow-ups (celebrity user skew, cross-shard joins, replication lag).
10. **Gate to Progress:** Reach **Mastery Level 3** on replication, sharding, and NoSQL selection.

#### Module 2.3 — Caching Architecture & Redis Internals `[MUST-MASTER]`
1. **What you will learn:** Multi-tier caching strategy, Redis internal architecture, and defending against cache failure modes.
2. **Why it matters:** Caching solves 80% of read-scale bottlenecks—and causes catastrophic outages when misdesigned (stampede, stale data, eviction storms).
3. **Prerequisites:** Modules 2.1 & 2.2.
4. **Topics & Subtopics:** Multi-level caching (Browser, CDN, In-process/Caffeine, Distributed/Redis); cache-aside, write-through, write-back; eviction (LRU, LFU, TTL); invalidation strategies; cache penetration, avalanche, and stampede (thundering herd); Redis internals (single-threaded event loop, I/O multiplexing, RDB vs. AOF persistence, Sorted Sets, Streams, Lua atomicity, Redis Cluster); Redis vs. Memcached.
5. **Workbook Resources & Supplements:**
   * *Workbook:* `Redis Documentation` (Free Courses Row 38), `Skills Matrix` (Caching Rows 26–31), `Building Blocks` (Rows 10–11), `TechPrimers: What is Redis?` (YouTube Row 29), `Interview Prep` (Rows 25–28).
6. **Practical Exercises:** Implement cache-aside with stampede protection (distributed lock/single-flight + jittered TTL) and an atomic Lua-script rate limiter + Redis Sorted Set leaderboard in Spring Boot.
7. **Expected Outcomes:** Choose the right cache layer and write strategy, handle invalidation honestly, and prevent DB collapse on cache miss spikes.
8. **Estimated Study Time:** **2.5 weeks (~16 hrs)**.
9. **Assessment Criteria:** Failure-mode walkthrough (Redis goes down; hot key expires under 10k QPS) + code review of Lua/Spring cache integration.
10. **Gate to Progress:** Reach **Mastery Level 3–4** on caching strategies and Redis mechanics.

#### Module 2.4 — Asynchronous Messaging, Kafka & Event-Driven Systems `[MUST-MASTER]`
1. **What you will learn:** Designing decoupled, fault-tolerant asynchronous pipelines using message brokers and distributed logs.
2. **Why it matters:** Modern backend ecosystems rely heavily on Kafka/RabbitMQ/SQS for reliability, throughput, and microservice decoupling.
3. **Prerequisites:** Modules 2.1–2.3.
4. **Topics & Subtopics:** When to queue vs. call synchronously; RabbitMQ/SQS (smart broker, dumb consumer) vs. Apache Kafka (append-only log, consumer offsets); Kafka internals (brokers, topics, partitions, ISR, `acks`, consumer groups, rebalancing, zero-copy); delivery guarantees (at-most, at-least, end-to-end "exactly-once" via idempotency); **Transactional Outbox Pattern**; Dead Letter Queues (DLQ) & poison messages; Event Sourcing & CQRS trade-offs.
5. **Workbook Resources & Supplements:**
   * *Workbook:* `The Log: What every engineer should know` (Jay Kreps, Books Row 36), `Kafka Documentation: Design` (Free Courses Row 37), `Confluent Kafka 101` (YouTube Row 16), `Kafka: The Definitive Guide` (Free PDF, Books Row 22), `Skills Matrix` (Messaging Rows 49–56), `Interview Prep` (Rows 33–37).
6. **Practical Exercises:** Build **Phase 2 Capstone Project** — *High-Concurrency Event Ticket Booking & Payment Ledger* (Spring Boot + PostgreSQL with locking + Redis seat-hold TTL + Kafka + Transactional Outbox + idempotent consumer + DLQ + load test proving zero double-bookings).
7. **Expected Outcomes:** Architect reliable event flows, reason about partition ordering vs. parallelism, and eliminate dual-write bugs.
8. **Estimated Study Time:** **2.5 weeks (~16 hrs)** (+ capstone integration).
9. **Assessment Criteria:** Capstone verification under concurrent load + failure injection (consumer crash mid-batch, duplicate webhook).
10. **Gate to Progress:** Ship Phase 2 Capstone and reach **Mastery Level 3–4** on Kafka & messaging reliability.

---

### PHASE 3: Distributed Systems, Reliability & System Design Mastery (Weeks 31–48 | ~115 hrs)

#### Module 3.1 — Distributed Systems Theory (Pragmatic Depth) `[MUST-MASTER]`
1. **What you will learn:** Why distributed systems fail in counterintuitive ways—and the formal models engineers use to reason about them.
2. **Why it matters:** Separates memorizing architecture boxes from genuine senior engineering judgment.
3. **Prerequisites:** Phase 2 complete.
4. **Topics & Subtopics:** Partial failures & unreliable networks; physical vs. logical clocks (NTP drift, Lamport/Vector clocks, fencing tokens); CAP & PACELC in practice; consistency models (linearizability, sequential, causal, eventual); quorums (`W + R > N`, sloppy quorums, hinted handoff, Merkle trees); consensus & leader election (Raft intuition); Two-Phase Commit (2PC) limits vs. Saga pattern (orchestration & choreography).
5. **Workbook Resources & Supplements:**
   * *Workbook:* `Martin Kleppmann Distributed Systems Lectures + PDF` (YouTube Row 8 / Free Courses Row 20), `Designing Data-Intensive Applications` (Ch. 5, 7, 8, 9 — Books Row 5), `Jepsen Analyses` (Books Row 37), `awesome-falsehood` (GitHub Row 33), `TechPrimers: SAGA pattern` (YouTube Row 21), `Microservices.io` (Free Courses Row 10).
   * *Optional Deepening:* Selected MIT 6.824 papers (Dynamo, Raft — `papers-we-love`, GitHub Row 18).
6. **Practical Exercises:** Analyze a split-brain Redis lock bug and fix it with monotonic fencing tokens; design & implement a Saga with compensating actions across 2 Spring Boot services (Order + Payment).
7. **Expected Outcomes:** Reason rigorously about consistency, partitions, clocks, and distributed failure modes without hand-waving.
8. **Estimated Study Time:** **4.5 weeks (~30 hrs)** *(+4 hrs reinvested from frontend reduction for deeper consensus, replication anomalies, and distributed locking drills)*.
9. **Assessment Criteria:** Explain CAP/PACELC, fencing tokens, and Saga vs. 2PC using Feynman Technique + solve 3 distributed failure scenarios.
10. **Gate to Progress:** Reach **Mastery Level 3** on distributed consistency, quorums, and failure reasoning.

#### Module 3.2 — Traffic Engineering, Microservices, Resilience & Observability `[MUST-MASTER]` *(Reordered BEFORE Case Studies)*
1. **What you will learn:** Edge/traffic layers, pragmatic service decomposition, stability patterns, and production observability.
2. **Why it matters:** Every production system and system design interview requires failure containment and "how do you know it's broken?".
3. **Prerequisites:** Module 3.1.
4. **Topics & Subtopics:**
   * *Traffic:* L4 vs. L7 Load Balancers, Reverse Proxy, CDN, API Gateway & BFF, Service Discovery, Service Mesh (when NOT to use it).
   * *Architecture:* Monolith vs. Modular Monolith vs. Microservices, DDD bounded contexts, API styles (REST vs. gRPC vs. GraphQL).
   * *Resilience:* Timeouts, retries with exponential backoff + jitter, **Resilience4j** circuit breakers, bulkheads, load shedding, backpressure, graceful degradation, RTO/RPO, chaos engineering.
   * *Observability:* Structured logs, Metrics (Micrometer/Prometheus/Grafana), Distributed Tracing (**OpenTelemetry** + correlation IDs), SLIs/SLOs/Error Budgets, symptom-based alerting.
   * *(Explicit Replacement: Uses Spring Cloud Gateway, Resilience4j, and OpenTelemetry instead of the workbook's deprecated Zuul, Hystrix, and Sleuth videos.)*
5. **Workbook Resources & Supplements:**
   * *Workbook:* `Google SRE Book` (selected chapters, Free Courses Row 17), `Segment Engineering` (microservices→monolith, Blogs Row 31), `Cloudflare Blog` (post-mortems, Blogs Row 13), `Netflix Tech Blog` (chaos, Blogs Row 5), `Building Blocks` (Rows 5–9, 32–43), `Skills Matrix` (Load Balancing, Architecture, Reliability, Observability).
   * *Gap Supplement:* Resilience4j & OpenTelemetry official Spring Boot 3+ integration docs.
6. **Practical Exercises:** Add Resilience4j circuit breakers/bulkheads + Micrometer/Prometheus/Grafana + OpenTelemetry tracing to your Phase 2 Capstone; inject downstream latency and verify zero cascading failure; write an SLO spec & alerting rules.
7. **Expected Outcomes:** Instrument any backend for full observability, defend monolith-vs-microservices honestly, and engineer failure boundaries.
8. **Estimated Study Time:** **4 weeks (~26 hrs)**.
9. **Assessment Criteria:** Live observability & chaos demo on your project + defense of SLO/alerting choices.
10. **Gate to Progress:** Reach **Mastery Level 3–4** on resilience patterns and observability pillars.

#### Module 3.3 — HLD Framework & Core System Design Case Studies (12 Deep Dives) `[MUST-MASTER]`
1. **What you will learn:** End-to-end 45-minute architectural design under constraints, bottlenecks, and adversarial follow-ups.
2. **Why it matters:** Directly governs mid/senior hiring level, compensation band, and architectural leadership.
3. **Prerequisites:** Modules 3.1 & 3.2.
4. **Topics & Subtopics:** 5-step HLD framework (Requirements → Estimation → High-Level → Deep Dive → Failures/Wrap-up) applied blank-page first to **12 canonical systems** from the `Case Studies` sheet:
   1. URL Shortener (Warm-up + Global/Twitter-scale deep dive)
   2. Distributed Rate Limiter (+ Multi-tenant API quota follow-up)
   3. Distributed Key-Value Store (Consistent hashing, quorums, Merkle trees)
   4. Notification System (Multi-channel, retries, deduplication)
   5. News Feed (Fan-out on write vs. read, celebrity problem)
   6. Real-Time Chat (WhatsApp — WebSockets, presence, offline delivery)
   7. Search Autocomplete (Trie, sub-100ms caching, updates)
   8. Payment System (Double-entry ledger, idempotency, reconciliation)
   9. Ticket Booking (BookMyShow — flash concurrency, seat locks)
   10. Distributed Job Scheduler (Exactly-once execution, worker crash)
   11. Metrics & Logging Pipeline (High-write ingestion, cardinality, tiering)
   12. Ride-Hailing / Proximity Service (Uber/Yelp — Geohash vs. QuadTree)
5. **Workbook Resources & Supplements:**
   * *Workbook:* `Case Studies` sheet (Rows 5–25, 29, 31, 38), `System Design Primer` (GitHub Row 5), `Hello Interview` (Free Courses Row 8), `ByteByteGo Blog` (Blogs Row 38), `Interview Prep` sheet, relevant `Engineering Blogs` (Stripe, Discord, Uber, Twitter, Shopify).
6. **Practical Exercises:** For each case study: spend 40 mins designing on a blank page BEFORE reading references → present to me for a 3-level-deep Staff Engineer interrogation → write a concise 1-page RFC summarizing trade-offs and failure modes.
7. **Expected Outcomes:** Independently design scalable, fault-tolerant systems from scratch and justify every component with trade-offs.
8. **Estimated Study Time:** **7 weeks (~45 hrs; ~1.7 systems/week)** *(+6 hrs reinvested from frontend reduction for deeper bottleneck & multi-region drills)*.
9. **Assessment Criteria:** Rubric scoring on Requirements, Sizing, Data Model, Bottleneck identification, Failure modes, and Time management.
10. **Gate to Progress:** Score ≥ 80% on 3 consecutive unseen timed designs (**Mastery Level 4**).

#### Module 3.4 — Advanced Case Studies & Real-World Architecture Synthesis `[WORKING KNOWLEDGE]`
1. **What you will learn:** Navigating complex multi-domain architectures and contrasting textbook designs with real production trade-offs.
2. **Why it matters:** Differentiates senior candidates ("Have you read how a real company actually solved this?").
3. **Prerequisites:** Module 3.3.
4. **Topics & Subtopics:** Pick **4–6 targeted Advanced/Expert Case Studies** (Video Streaming/CDN, Distributed File Storage/Dropbox, E-Commerce Flash Sales, Distributed Message Queue/Kafka internals, Collaborative Editor/CRDTs, Ad Click Aggregation). Begin permanent habit: **2 engineering blog dissections/week**.
5. **Workbook Resources:** `Case Studies` (remaining rows), `Engineering Blogs` sheet (Netflix, Dropbox, Figma, Flipkart, Hotstar, Zerodha, Meta, Airbnb), `awesome-scalability` (GitHub Row 8).
6. **Practical Exercises:** Write 1-paragraph architectural critiques ("What surprised me? What trade-off did they accept?") for 8 production engineering blog posts + 4 advanced blank-page designs.
7. **Expected Outcomes:** Cite real production architectures accurately and avoid textbook over-engineering.
8. **Estimated Study Time:** **4 weeks (~24 hrs)**.
9. **Assessment Criteria:** Oral synthesis of 2 production migration stories + 1 advanced design deep dive.
10. **Gate to Progress:** Reach **Mastery Level 4** on trade-off articulation.

---

### PHASE 4: DevOps, Cloud Infrastructure & Full-Stack Integration (Weeks 49–64 | ~100 hrs)

#### Module 4.1 — Linux Production Debugging & Docker Internals `[MUST-MASTER]` *(Workbook Gap)*
1. **What you will learn:** Operating, diagnosing, and containerizing JVM backend services on Linux.
2. **Why it matters:** You cannot run reliable cloud systems if Linux and containers are black boxes.
3. **Prerequisites:** Module 1.1 (OS & Networking).
4. **Topics & Subtopics:** Linux process/memory/disk/network diagnostics (`ps`, `top`, `vmstat`, `iostat`, `ss`, `lsof`, `journalctl`, `curl`/`dig`), signals (`SIGTERM` graceful shutdown in Spring Boot), namespaces & cgroups (how Docker actually isolates processes), Docker layers & multi-stage builds for Java (container-aware JVM heap flags `-XX:MaxRAMPercentage`, non-root users, distroless images), Docker Compose networking & healthchecks.
5. **Workbook Resources & Supplements:**
   * *Workbook:* `The Twelve-Factor App` (Free Courses Row 19), `the-book-of-secret-knowledge` (GitHub Row 19).
   * *Gap Supplement:* Official Docker docs; Brendan Gregg's USE method checklist.
6. **Practical Exercises:** Optimize a Spring Boot Docker image from >600MB to <150MB with multi-stage builds, non-root user, and graceful shutdown; diagnose a simulated OOMKilled container and port conflict.
7. **Expected Outcomes:** Build secure, lean production containers and debug Linux host/container failures systematically.
8. **Estimated Study Time:** **3 weeks (~20 hrs)**.
9. **Assessment Criteria:** Dockerfile security/size review + live Linux troubleshooting scenario.
10. **Gate to Progress:** Reach **Mastery Level 3** on Linux diagnostics and Docker containerization.

#### Module 4.2 — AWS Core Infrastructure, CI/CD & Kubernetes Fundamentals `[MUST-MASTER: AWS & CI/CD | WORKING KNOWLEDGE: K8s]` *(Workbook Gap)*
1. **What you will learn:** Deploying, automating, scaling, and operating containerized backends in the cloud.
2. **Why it matters:** Required baseline for international backend/full-stack roles (especially US & Germany).
3. **Prerequisites:** Modules 3.2 & 4.1.
4. **Topics & Subtopics:**
   * *AWS Core:* IAM least privilege, VPC (public/private subnets, NAT, Security Groups), ALB, EC2 vs. ECS Fargate, RDS (Multi-AZ, backups), ElastiCache, S3 + CloudFront, SQS/SNS, Secrets Manager, CloudWatch.
   * *CI/CD:* GitHub Actions pipelines (lint, unit + Testcontainers integration tests, container build/scan, deployment strategies: rolling, blue/green, canary).
   * *Kubernetes:* Control plane & worker architecture, Pods, Deployments, Services, Ingress, ConfigMaps/Secrets, Liveness vs. Readiness vs. Startup probes, HPA, resource requests/limits (and why JVM needs them aligned).
5. **Workbook Resources & Supplements:**
   * *Workbook:* `AWS Architecture Center` & `Well-Architected Framework` (Free Courses Rows 12–13), `Kubernetes Docs: Concepts` (Free Courses Row 39), `TechWorld with Nana: K8s Playlist` (YouTube Row 39), `TechPrimers: Blue/Green deployment` (YouTube Row 28), `free-for-dev` (GitHub Row 36).
   * *Gap Supplement:* AWS official docs, GitHub Actions docs, Testcontainers docs, local K8s (`kind`/`minikube`).
6. **Practical Exercises:** Deploy your Phase 2 backend via automated GitHub Actions CI/CD (with Testcontainers) into a local K8s cluster (`kind`) AND an AWS free-tier/low-cost setup (or Terraform plan + ECS/EC2), complete with readiness/liveness probes and secrets injection.
7. **Expected Outcomes:** Take a Spring Boot service from commit to live, monitored, auto-tested deployment with zero hardcoded secrets.
8. **Estimated Study Time:** **6 weeks (~39 hrs)**.
9. **Assessment Criteria:** Working CI/CD pipeline + K8s manifest review + AWS VPC/security architecture defense.
10. **Gate to Progress:** Reach **Mastery Level 3** on AWS core & CI/CD, **Level 2–3** on Kubernetes.

#### Module 4.3 — Lean React & Next.js Integration for Backend Engineers `[WORKING KNOWLEDGE — CONDENSED]` *(Workbook Gap)*
1. **What you will learn:** Only the high-leverage Next.js/React architecture points that directly intersect with Java/Spring Boot backends.
2. **Why it matters:** Keeps you credible as a backend-heavy full-stack engineer while reinvesting 16 hours into Distributed Systems, System Design, and Practical AI.
3. **Prerequisites:** Module 1.4 (REST/Auth) & prior JS/React exposure.
4. **Topics & Subtopics:** Backend-for-Frontend (BFF) pattern with Next.js App Router (Server vs. Client Component boundary), secure auth integration (`HttpOnly` cookies vs. JWT storage, CORS, CSRF), server-state caching (TanStack Query), consuming real-time SSE/WebSocket streams (including LLM token streaming), CDN caching headers.
5. **Workbook Resources & Supplements:**
   * *Workbook:* `Skills Matrix` (CDN, Browser caching, BFF, Auth).
   * *Gap Supplement:* Official Next.js App Router docs (selected BFF/Auth/Streaming sections).
6. **Practical Exercises:** Build a minimal, clean Next.js client for your Capstone API focused on secure auth flow and live SSE streaming.
7. **Expected Outcomes:** Wire secure, non-leaky full-stack integrations between Next.js and Spring Boot without frontend rabbit holes.
8. **Estimated Study Time:** **1.5 weeks (~10 hrs)** *(condensed from 26 hrs per student goal)*.
9. **Assessment Criteria:** Auth cookie/CORS/CSRF security audit + streaming integration check.
10. **Gate to Progress:** Reach **Mastery Level 2–3** on BFF/Auth/Streaming integration.

#### Module 4.4 — Application Security, GDPR & Cloud Cost Engineering `[WORKING KNOWLEDGE]`
1. **What you will learn:** Securing production APIs, architecting for data privacy regulations, and estimating cloud costs.
2. **Why it matters:** GDPR data residency/deletion is heavily valued in **Germany/EU**; cost awareness is a major senior differentiator.
3. **Prerequisites:** Modules 4.2 & 4.3.
4. **Topics & Subtopics:** OWASP API Security Top 10 (BOLA/IDOR, injection, SSRF, mass assignment), encryption in transit (TLS) & at rest (KMS), secrets rotation, WAF/DDoS basics, GDPR architectural requirements (data residency, right-to-erasure across backups/logs/Kafka, audit trails), monthly cloud cost estimation (compute, egress, storage tiering).
5. **Workbook Resources:** `Skills Matrix` (Security Rows 80–85), `Interview Prep` (Security & Cost Rows 46–55), `awesome-api-security` (GitHub Row 35).
6. **Practical Exercises:** Security-audit your Capstone API against OWASP Top 10; design a GDPR "delete user" workflow across Postgres + S3 + Kafka; estimate monthly AWS cost for 1M MAU.
7. **Expected Outcomes:** Catch vulnerabilities proactively and answer EU privacy and FinOps design questions credibly.
8. **Estimated Study Time:** **3 weeks (~15 hrs)**.
9. **Assessment Criteria:** Security audit checklist + GDPR architecture walkthrough + monthly cost calculation.
10. **Gate to Progress:** Reach **Mastery Level 3** on API security and privacy/cost trade-offs.

---

### PHASE 5: Practical AI Engineering & International Career Readiness (Weeks 65–76 | ~75 hrs)

#### Module 5.1 — Practical AI Engineering for Backend Systems `[WORKING KNOWLEDGE → MUST-MASTER FOR AI ROLES]` *(Workbook Gap)*
1. **What you will learn:** Integrating LLMs reliably, affordably, and observably into production Java/Spring Boot backends.
2. **Why it matters:** Modern international backend roles increasingly expect practical AI integration (RAG, tool calling, evals), not just model hype.
3. **Prerequisites:** Phase 2 (Postgres, Redis) & Phase 4 (Next.js, Docker, Observability).
4. **Topics & Subtopics:** LLM API fundamentals (tokens, context windows, temperature, SSE streaming, latency/cost modeling), structured JSON outputs & schema validation, Tool Calling / Function Calling agents, Embeddings & Vector Search (`pgvector` in PostgreSQL), RAG pipeline (chunking, hybrid BM25 + vector search, reranking, grounding/citations), **Spring AI** (or LangChain4j) architecture, Semantic Caching in Redis, Guardrails & Prompt Injection defense, Automated Evals (golden datasets, precision/recall/faithfulness), LLM inference serving architecture (batching, KV cache, GPU utilization).
5. **Workbook Resources & Supplements:**
   * *Workbook:* `Case Studies` Row 40 (*Design an LLM inference serving platform*).
   * *Gap Supplement:* Official Spring AI documentation, `pgvector` docs, Anthropic/OpenAI production RAG & evaluation guides.
6. **Practical Exercises:** Build **Phase 5 Flagship Capstone** — *Enterprise Technical Knowledge & Resume/Job Intelligence Platform* (Spring Boot + Spring AI + PostgreSQL/`pgvector` hybrid RAG + Redis semantic cache + Next.js streaming UI + OpenTelemetry token/cost/latency metrics + automated eval test suite + Docker/GitHub Actions CI/CD).
7. **Expected Outcomes:** Build, evaluate, monitor, and cost-control real AI-powered backend features in Java.
8. **Estimated Study Time:** **6 weeks (~38 hrs)** *(+6 hrs reinvested from frontend reduction for deeper agentic tool-calling, hybrid retrieval/reranking, and automated eval harnesses)*.
9. **Assessment Criteria:** Capstone demo + eval metrics report + HLD defense of LLM serving at scale.
10. **Gate to Progress:** Ship Phase 5 Flagship Capstone with documented architecture & eval results (**Mastery Level 3–4**).

#### Module 5.2 — International Interview Execution & Career Positioning `[MUST-MASTER]`
1. **What you will learn:** Performing consistently under timed interview pressure across DSA, LLD, HLD, and behavioral/architecture-deep-dive rounds for US/EU/Remote employers.
2. **Why it matters:** Converts genuine engineering competence into international offers.
3. **Prerequisites:** Phases 1–4 + Flagship Capstone.
4. **Topics & Subtopics:** Timed 45-min HLD mocks, 60-min LLD/machine-coding mocks, timed DSA sets, "Architecture of a System You Built" deep-dive stories (JobDiva production engineering + your Capstones), STAR behavioral stories (conflict, outage post-mortem, trade-off ownership), Resume/GitHub/LinkedIn engineering positioning (quantified impact), Target Company profiling from the workbook's `Companies Hiring` sheet:
   * **Germany / DACH:** Zalando (Berlin), Klarna (Berlin), Snowflake (Berlin), Apple (Munich), Google (Zurich), Oracle (Zurich), Nubank (Berlin).
   * **Europe Hubs:** Booking.com (Amsterdam), Uber (Amsterdam), Atlassian (Amsterdam), Stripe (Dublin), Meta/Google/Amazon (London/Dublin), Datadog (Paris/Dublin), Revolut (London/Barcelona).
   * **US / Global Remote:** Confluent (Remote), Netflix (Remote), BrowserStack (Remote), Turing (Remote), Cloudflare, GitHub, Datadog.
5. **Workbook Resources:** `Companies Hiring` sheet (Rows 5–71), `Interview Prep` sheet (Rows 68–71), `Communities` (Pramp, interviewing.io, Hello Interview, Pragmatic Engineer), `tech-interview-handbook` (GitHub Row 25), `Google Technical Writing Courses` (Free Courses Row 49).
6. **Practical Exercises:** 8 recorded mock interviews (4 HLD, 2 LLD, 2 DSA/Behavioral); write 3 polished architecture story docs from JobDiva & your Capstones; ship portfolio READMEs with Mermaid architecture diagrams & benchmarks.
7. **Expected Outcomes:** Consistent, calm, structured performance across all international interview loops.
8. **Estimated Study Time:** **7 weeks (~43 hrs)**.
9. **Assessment Criteria:** Pass 3 consecutive full mock loops (DSA + LLD/HLD + Behavioral) with actionable feedback addressed.
10. **Gate to Progress:** Ready for active international application pipeline.

---

## STEP 5 — Sustainable Weekly Study Schedule (5–8 Hours/Week)

Designed around a **6.5-hour realistic baseline** (flexes down to 5 hrs during heavy JobDiva sprints, up to 8 hrs on lighter weeks). Every week pairs **active recall + conceptual depth + hands-on coding** so you never slip into passive video watching.

### Standard Weekly Rhythm (6.5 hrs/week)

| Day / Slot | Duration | Focus | Activity |
|---|---:|---|---|
| **Tue Evening** | 1.5 hrs | **Core Module Lesson** | Active Recall warm-up (10m) → Lesson & Internals study (50m) → Small implementation/trace drill (30m) |
| **Thu Evening** | 1.5 hrs | **Core Module Practice** | Coding exercise / debugging challenge / blank-page design attempt (75m) → Assessment & review with me (15m) |
| **Sat Morning** | 2.0 hrs | **Deep Build / Capstone** | Uninterrupted engineering block: Capstone project milestone, DB/Docker lab, or 45-min timed HLD + RFC write-up |
| **Sun Morning** | 1.5 hrs | **DSA + Spaced Repetition** | 2–3 Java DSA problems (60m) + Spaced-repetition review & 1 Engineering Blog post (30m) |
| **Total** | **6.5 hrs** | | *Zero Monday/Friday burnout; Wednesday & weekend afternoons free for recovery.* |

### Three Pacing Track Options (Choose Your Preference)

| Option | Weekly Load | Timeline | Trade-Offs |
|---|---:|---:|---|
| **Track A — Balanced Mastery (Recommended)** | **6.5 hrs/wk** | **~18 months (76 wks)** | Sustainable alongside full-time work; true depth across CS, Java/Spring, DBs, HLD/LLD, DevOps, Next.js, and AI. Major interview readiness milestone at Month 11 (end of Phase 3). |
| **Track B — Backend & System Design Fast-Track** | **6.5 hrs/wk** | **~12 months (52 wks)** | Completes Phases 1–3 + Docker/AWS basics + Interview Prep; defers Next.js (4.3) and AI Engineering (5.1) until after landing your next role. Fastest route to an international backend offer. |
| **Track C — Intensive Sprint** | **8 hrs/wk** | **~14 months (60 wks)** | Covers the full 5-phase curriculum faster, but leaves little buffer for overtime weeks at JobDiva—higher burnout risk. |
