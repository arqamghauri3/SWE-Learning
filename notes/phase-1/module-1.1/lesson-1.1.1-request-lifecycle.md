# Lesson 1.1.1 — End-to-End Request Lifecycle (DNS → TCP → TLS → HTTP → OS Kernel)

- **Module:** Phase 1 / Module 1.1 — OS & Networking Internals
- **Date Started:** 2026-12-16
- **Status:** `In Progress` *(Exercises pending — will update with verified takeaways & mistakes upon completion)*
- **Workbook References:**
  - `Skills Matrix` (Networking Rows 14–16)
  - `Books & Docs` Row 23: *High Performance Browser Networking* (`https://hpbn.co/`, Ch. 2 & Ch. 4)
  - `Books & Docs` Row 34: *Latency Numbers Every Programmer Should Know* (`https://gist.github.com/jboner/2841832`)

---

## 1. Core Problem & Motivation
When a backend API spikes to multi-second latency or fails with `504 Gateway Timeout` / `Connection reset by peer` while Spring controller logs show `12ms`, the bottleneck lives **below Java**: in DNS, TCP handshakes, TLS negotiation, OS kernel socket queues, or Tomcat's thread pool.

## 2. Mental Model (The 6 Layers Before Spring Security)
```mermaid
sequenceDiagram
    participant C as Client
    participant DNS as DNS Resolver
    participant LB as Reverse Proxy / LB
    participant OS as Server OS Kernel
    participant TC as Tomcat (JVM)
    participant SB as Spring Security & Controller

    C->>DNS: 1. Resolve hostname -> IP (cached by TTL)
    C->>LB: 2. TCP 3-Way Handshake (SYN / SYN-ACK / ACK) [1 RTT]
    C->>LB: 3. TLS 1.3 Handshake (Cert + Session Keys) [1 RTT]
    C->>LB: 4. Encrypted HTTP Request
    LB->>OS: 5. Forward -> Kernel SYN Queue & Accept Queue
    OS->>TC: 6. accept() FD -> Worker Thread reads bytes
    TC->>SB: 7. Parse HTTP -> DispatcherServlet -> Security Filter -> Controller
```

## 3. Key Internal Mechanisms
1. **DNS Resolution & TTL:**
   - Hierarchy: App/Browser cache → OS cache → Recursive Resolver → Root → TLD → Authoritative NS.
   - Trade-off: High TTL reduces lookup latency; low TTL enables faster IP failover.
2. **TCP 3-Way Handshake (`1 RTT`):**
   - `SYN` → `SYN-ACK` → `ACK` establishes a reliable, ordered byte stream over unreliable IP.
   - Latency cost is bound by physical Round-Trip Time (e.g., ~120ms cross-continent).
3. **TLS Handshake (`1 RTT` TLS 1.3 / `2 RTTs` TLS 1.2):**
   - Verifies server identity (X.509 cert) and negotiates symmetric session keys (ECDHE).
   - Often terminated at the Load Balancer / Reverse Proxy (Nginx, AWS ALB, Cloudflare) for CPU offload and L7 HTTP inspection/routing.
4. **OS Kernel Socket Queues (`socket()` → `bind()` → `listen()` → `accept()`):**
   - **SYN Queue:** Holds half-open connections awaiting final `ACK`.
   - **Accept Queue:** Holds completed TCP handshakes waiting for Tomcat to call `accept()`. Bounded by `server.tomcat.accept-count` (default `100`) and OS `somaxconn`.
   - If the Accept Queue overflows, the OS drops/resets connections **before Java ever sees them** (silent in Spring logs).
5. **Tomcat User-Space Handoff:**
   - `accept()` returns a File Descriptor (FD).
   - Tomcat worker thread (default `server.tomcat.threads.max = 200`) reads bytes from the OS kernel receive buffer into JVM heap, parses HTTP into `HttpServletRequest`, and enters the Servlet Filter Chain (Spring Security → `DispatcherServlet` → `@RestController`).
6. **HTTP Keep-Alive (Connection Pooling):**
   - Reuses an established TCP+TLS socket across multiple HTTP requests, amortizing the 2-RTT handshake cost.
   - Anti-pattern: Instantiating a fresh HTTP client without pooling per request wastes handshakes and exhausts ephemeral ports (`TIME_WAIT`).

## 4. Enterprise & Production Connections
- **Silent Timeouts:** When downstream DB locks pin all 200 Tomcat worker threads, incoming connections pile up in the OS Accept Queue and overflow—causing load balancer timeouts even on lightweight endpoints.
- **Latency Debugging:** Always separate DNS, TCP connect, TLS handshake, and Time-To-First-Byte (TTFB) via `curl` timing metrics before blaming application code.

## 5. Active-Recall Flashcards (Review Without Looking Above)
1. **Q:** Why does a brand-new HTTPS request over TLS 1.3 take at least **2 RTTs** before the HTTP payload even gets processed?
2. **Q:** What is the difference between the OS kernel's **SYN Queue** and **Accept Queue**?
3. **Q:** Why might clients see `Connection refused` or timeouts while your Spring Boot application logs show zero errors?
4. **Q:** What latency and resource problems occur if a Java microservice creates a new unpooled HTTP connection for every outbound API call?

---

## 6. Student Exercise Notes & Reflections
*(To be filled in after completing Test 1, Task 2, and Task 3.)*
