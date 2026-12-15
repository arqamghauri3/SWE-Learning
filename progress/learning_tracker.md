# Learning Progress & Mastery Tracker

**Student:** FAST NUCES (2025) | Software Engineer at JobDiva  
**Active Track:** Track A — Balanced Mastery (6.5 hrs/wk | Backend / Distributed Systems / System Design / AI prioritized; Lean Next.js)  
**Environment:** Windows + WSL2 | Docker `28.5.1` | Maven `3.9.12` | JDK `8` (default) + `JDK 25` | Node `22.21` | `curl 8.21` | AWS Free Tier: Yes  
**Current Phase:** Phase 1 — Foundations, Systems Internals & Clean Object Design  
**Current Module:** Module 1.1 — OS & Networking Internals  
**Current Lesson:** Lesson 1.1.1 — End-to-End Request Lifecycle (DNS → TCP → TLS → HTTP → OS Kernel)  
**Note-Saving Rule:** Automatically save structured recall notes under `notes/phase-<P>/module-<P.M>/` after every lesson  

---

## Mastery Scale Reference
* **Level 0:** Not started
* **Level 1:** Basic awareness
* **Level 2:** Understands fundamental concepts
* **Level 3:** Can independently implement
* **Level 4:** Can solve real-world engineering problems
* **Level 5:** Can explain, optimize, and make informed architectural decisions

> *Rule: No mastery level is assigned without direct evidence from diagnostic, exercise, or project evaluation.*

---

## Diagnostic Baseline Calibration (Session 0 — 2026-12-16)
* **Strengths Observed:** Good engineering intuition for cache stampede / request coalescing (Q6); clear conceptual grasp of basic race conditions (Q2); solid Easy–Medium DSA foundation on Arrays, Hashing, Stacks, Two Pointers, Binary Search, Sliding Window (Q7).
* **Priority Gaps & Misconceptions Identified:**
  1. **OS & Networking (Q1 — Level 1):** Skipped DNS, TCP, TLS, OS kernel sockets, and web container layers; started mental model at Spring Security filter.
  2. **Java Memory Model (Q2 — Level 1):** Understood race condition intuition, but unfamiliar with `volatile`, memory visibility vs. atomicity, and CAS/locks.
  3. **Spring Boot Internals (Q3 — Level 1):** Unfamiliar with Spring AOP / dynamic proxies and `@Transactional` self-invocation pitfall.
  4. **DB Composite Indexing (Q4 — Level 1):** Held misconception that *all* columns in a composite index must be filtered (needs B+Tree leftmost-prefix rule).
  5. **DB Concurrency Control (Q5 — Level 1):** Proposed in-process mutex locks (fails across multiple app instances) rather than DB row locks (`FOR UPDATE`), optimistic locking (`@Version`), or atomic conditional updates.
  6. **DSA Weak Areas (Q7):** Linked Lists (quick check), Trees, Heaps/Priority Queues, Graphs, Backtracking, Dynamic Programming.

---

## Module Progress Matrix

| Phase | Module | Priority | Status | Mastery (0–5) | Gate Passed? | Notes / Weaknesses |
|---|---|---|---|---:|---|---|
| Parallel | DSA in Java (Continuous) | Must-Master | Active (Start: Trees/Heaps/Graphs) | 2 | No | Arrays/Hash/2P/BS/SW solid; focus on Trees, Heaps, Graphs, DP |
| Phase 1 | 1.1 OS & Networking Internals | Must-Master | **In Progress (Lesson 1.1.1)** | 1 | No | Diagnostic Q1 gap: full stack below Spring Security |
| Phase 1 | 1.2 Advanced Java, JVM & Concurrency | Must-Master | Pending | 1 | No | Diagnostic Q2 gap: JMM, `volatile`, atomics, GC |
| Phase 1 | 1.3 Low-Level Design & Refactoring | Must-Master | Pending | 0 | No | Not yet assessed |
| Phase 1 | 1.4 Spring Boot Internals & REST APIs | Must-Master | Pending | 1 | No | Diagnostic Q3 gap: Spring AOP proxies & `@Transactional` |
| Phase 2 | 2.1 Relational DB Internals & Performance | Must-Master | Pending | 1 | No | Diagnostic Q4/Q5: leftmost prefix rule, DB-level locking |
| Phase 2 | 2.2 Scaling Databases, NoSQL & Storage | Must-Master | Pending | 0 | No | — |
| Phase 2 | 2.3 Caching Architecture & Redis | Must-Master | Pending | 2 | No | Good stampede intuition (Q6); deepen invalidation & Redis internals |
| Phase 2 | 2.4 Messaging, Kafka & Event-Driven | Must-Master | Pending | 0 | No | — |
| Phase 3 | 3.1 Distributed Systems Theory (+4h) | Must-Master | Pending | 0 | No | Expanded depth |
| Phase 3 | 3.2 Traffic, Microservices, Resilience & Obs. | Must-Master | Pending | 0 | No | — |
| Phase 3 | 3.3 Core System Design Case Studies (+6h) | Must-Master | Pending | 0 | No | Expanded depth |
| Phase 3 | 3.4 Advanced Case Studies & Blogs | Working Knowledge | Pending | 0 | No | — |
| Phase 4 | 4.1 Linux Debugging & Docker Internals | Must-Master | Pending | 0 | No | Docker 28.5.1 + WSL2 ready |
| Phase 4 | 4.2 AWS Core, CI/CD & K8s Fundamentals | Must-Master / WK | Pending | 0 | No | AWS Free Tier confirmed |
| Phase 4 | 4.3 Lean Next.js Backend Integration | Working Knowledge | Pending | 0 | No | Condensed to 1.5 wks (BFF, Auth, SSE) |
| Phase 4 | 4.4 Security, GDPR & Cloud FinOps | Working Knowledge | Pending | 0 | No | — |
| Phase 5 | 5.1 Practical AI Engineering (+6h) | Must-Master (Target) | Pending | 0 | No | Expanded depth (Spring AI, RAG, evals) |
| Phase 5 | 5.2 International Interview & Career Prep | Must-Master | Pending | 0 | No | Target: Germany / EU / US / Remote |

---

## Capstone Projects Tracker

| Project | Phase | Status | Key Engineering Challenges |
|---|---|---|---|
| 1. Rate-Limited Multi-Tenant Notification API | Phase 1 | Not Started | Custom token bucket, JWT filter chain, idempotency, JVM profiling |
| 2. High-Concurrency Ticket Booking & Ledger | Phase 2 | Not Started | Pessimistic/optimistic locking, Redis holds, Kafka + Transactional Outbox, load test |
| 3. Resilience & Observability Upgrade | Phase 3 | Not Started | Resilience4j, OpenTelemetry tracing, Prometheus/Grafana, fault injection |
| 4. Cloud & CI/CD Production Deployment + Lean UI | Phase 4 | Not Started | Multi-stage Docker, GitHub Actions + Testcontainers, K8s/AWS, BFF/SSE |
| 5. Enterprise RAG & Job Intelligence Platform | Phase 5 | Not Started | Spring AI, `pgvector` hybrid search, semantic caching, automated evals |

---

## Spaced Repetition & Revision Queue
* **[Due: +7 days]** Q4 Correction — Composite B+Tree leftmost-prefix rule (`(customer_id, created_at)`).
* **[Due: +7 days]** Q5 Correction — Why in-process mutex locks fail in horizontally scaled backends vs. DB row locks / optimistic concurrency.

---

## Session Log
* **Session 0 (2026-12-16):** Audited 14-sheet workbook, finalized Track A (customized for backend/distributed/system design/AI priority & lean frontend), inspected local dev environment (JDK 8 + JDK 25, Maven 3.9.12, Docker 28.5.1, WSL2, Node 22.21, AWS Free Tier), evaluated 7-question diagnostic, and launched **Module 1.1 — Lesson 1.1.1**.
