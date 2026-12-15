# Resume Learning Here

> **For any AI session (Windows or Google Cloud Shell):** Read this file, `GEMINI.md`, and `progress/learning_tracker.md`, then continue directly from the **Active Checkpoint** below.

---

## Active Checkpoint
- **Current Phase:** Phase 1 — Foundations, Systems Internals & Clean Object Design
- **Current Module:** Module 1.1 — OS & Networking Internals
- **Current Lesson:** **Lesson 1.1.1 — End-to-End Request Lifecycle (DNS → TCP → TLS → HTTP → OS Kernel)**
- **Lesson Status:** Concept delivered; **awaiting student's answers to Exercises (Test 1, Task 2, Task 3, optional DSA warm-up)**
- **Lesson Notes File:** [lesson-1.1.1-request-lifecycle.md](notes/phase-1/module-1.1/lesson-1.1.1-request-lifecycle.md)
- **Next Lesson After Assessment:** Lesson 1.1.2 — OS Processes, Threads, Blocking I/O vs. `epoll`/NIO & Back-of-the-Envelope Estimation

### Pending Exercises to Resume With
1. **Test 1 (CLI Timing Trace):** Run the `curl` timing command against `https://api.github.com` and compute individual deltas for DNS, TCP handshake, TLS handshake, and Server/TTFB.
   - *On Linux / Google Cloud Shell:*
     ```bash
     curl -o /dev/null -s -w "DNS: %{time_namelookup}s\nTCP Connect: %{time_connect}s\nTLS Handshake: %{time_appconnect}s\nFirst Byte (TTFB): %{time_starttransfer}s\nTotal: %{time_total}s\n" https://api.github.com
     ```
   - *On Windows PowerShell:*
     ```powershell
     curl.exe -o NUL -s -w "DNS: %{time_namelookup}s`nTCP Connect: %{time_connect}s`nTLS Handshake: %{time_appconnect}s`nFirst Byte (TTFB): %{time_starttransfer}s`nTotal: %{time_total}s`n" https://api.github.com
     ```
2. **Task 2 (Production Debugging):** Spring Boot service has `server.tomcat.threads.max = 200` and `server.tomcat.accept-count = 100`. An Oracle lock slows `POST /candidates/search` to 15s, and `/health` (no DB calls) starts timing out. Explain step-by-step why, naming the exact Tomcat/OS queues.
3. **Task 3 (Feynman Check):** In 3–4 plain sentences, explain why terminating TLS at Nginx/ALB helps architecture/performance, and what trade-off it introduces between the LB and Spring Boot.
4. **Parallel DSA Warm-Up (Java — Due Sunday):** Binary Tree — return max depth AND check height-balance in a single `O(n)` bottom-up pass (Hint: sentinel return value `-1`).

---

## How to Continue From Google Cloud Shell (Anywhere)
1. Open [Google Cloud Shell](https://shell.cloud.google.com/) in any browser.
2. First time only: clone your **private** GitHub repo:
   ```bash
   git clone <YOUR_PRIVATE_REPO_URL> ~/swe-mastery
   cd ~/swe-mastery
   ```
3. Every subsequent session: pull latest progress before starting:
   ```bash
   cd ~/swe-mastery && git pull
   ```
4. Launch Antigravity CLI (`agy`) inside the repo (install first if missing via `curl -fsSL https://antigravity.google/cli/install.sh | bash`):
   ```bash
   agy
   ```
   *(Because `GEMINI.md` is at the repo root, `agy` automatically loads your Professor persona, rules, and tracking protocol!)*
5. Start the chat with:
   > `Read RESUME_HERE.md and progress/learning_tracker.md. Let's continue Lesson 1.1.1.`
6. At the end of every session, save your progress back to GitHub:
   ```bash
   git add . && git commit -m "Complete Lesson X.Y.Z + notes" && git push
   ```
