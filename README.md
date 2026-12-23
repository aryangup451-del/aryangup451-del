## Aryan Gupta

**Tech Undergrad focused on systems &amp; backend engineering** — building high-concurrency caching proxies, multi-engine SQL query analyzers, and workflow infrastructure from first principles. Active open-source contributor across **C++**, **Java**, **JavaScript**, and **Python**.

<p align="left">
  <a href="https://www.linkedin.com/in/aryan-gupta-a55865376/">
    <img width="28px" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" alt="LinkedIn" />
  </a>&nbsp;&nbsp;&nbsp;
  <a href="https://leetcode.com/u/aryangupta89/">
    <img width="28px" src="https://cdn.simpleicons.org/leetcode/FFA116" alt="LeetCode" />
  </a>&nbsp;&nbsp;&nbsp;
  <a href="https://codeforces.com/profile/aryangup451">
    <img width="28px" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/codeforces.svg" alt="Codeforces" />
  </a>&nbsp;&nbsp;&nbsp;
  <a href="mailto:aryangup451@gmail.com">
    <img width="28px" src="https://cdn.simpleicons.org/gmail/EA4335" alt="Gmail" />
  </a>&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/aryangup451-del">
    <img width="28px" src="https://cdn.simpleicons.org/github/181717/FFFFFF" alt="GitHub" />
  </a>
</p>

---

### Upstream Open-Source Contributions

| Project | Pull Request | Language | Status | Technical Contribution |
|---|---|---|---|---|
| **[aiwaf-project/aiwaf](https://github.com/aiwaf-project/aiwaf)** | **[#36](https://github.com/aiwaf-project/aiwaf/pull/36)** | `Python` | **Merged** | Added `PATCH` HTTP verb parsing across WAF access-log parsers and daily anomaly-retraining pipeline (listed upstream contributor). |
| **[deskflow/deskflow](https://github.com/deskflow/deskflow)** | **[#10378](https://github.com/deskflow/deskflow/pull/10378)** | `C++` | **Approved** | Fixed cross-OS US-International dead-key mapping (`0x0308` dead diaeresis vs. double-acute) in `KeyMap::getDeadKey` (+1 maintainer review). |
| **[PointCloudLibrary/pcl](https://github.com/PointCloudLibrary/pcl)** | **[#6559](https://github.com/PointCloudLibrary/pcl/pull/6559)** | `C++` | **In Review (CI Green)** | Prevented 32-bit unsigned overflow in LZF payload bounds checks, enforced Bayer `≥ 4` even-dimension validation across serial/OpenMP readers, and fixed Windows `mmap` handle leaks. |
| **[AlaSQL/alasql](https://github.com/AlaSQL/alasql)** | **[#3216](https://github.com/AlaSQL/alasql/pull/3216)** | `JavaScript` | **In Review** | Eliminated `Object.prototype` property collisions (`constructor`, `toString`, `valueOf`) across `SELECT *`, column projections, and `ORDER BY`. |

---

### Selected Systems &amp; Backend Projects

- **[AdaptCachePro](https://github.com/aryangup451-del/AdaptCachePro)** — *`Java 21` · `Virtual Threads` · `Zero Runtime Deps` · `Docker` · `Prometheus`*
  Adaptive HTTP reverse proxy with a custom lock-guarded O(1) priority-LRU cache, per-key `RingBuffer` (`λ`, `σ²`) workload classifier (`Hot` / `Bursty` / `One-Shot`), consistent-hash peer sharding, RFC 5861 `stale-while-revalidate` / `stale-if-error`, and lock-free `p50`/`p95`/`p99` latency telemetry (**95 JUnit 5 tests**).
- **[Database-Performance-Observatory](https://github.com/aryangup451-del/Database-Performance-Observatory)** — *`Node.js` · `PostgreSQL` · `MySQL` · `SQLite` · `MSSQL` · `Oracle` · `Redis` · `MongoDB`*
  Concurrent 6-engine SQL execution &amp; `EXPLAIN` analyzer that recursively traverses native plan trees, detects non-sargable SQL anti-patterns, synthesizes **B-tree ESR (Equality-Sort-Range)** composite `CREATE INDEX` DDL, and ships as a [GitHub Package (`v1.0.0`)](https://github.com/aryangup451-del/Database-Performance-Observatory/pkgs/npm/database-performance-observatory).
- **[VOLP-Automation](https://github.com/aryangup451-del/VOLP-Automation)** — *`Python` · `GitHub Actions` · `Document Templating`*
  Human-in-the-loop academic workflow engine actively used by students: detects newly scheduled coursework, scaffolds exact-format documents automatically, and gates final submission behind explicit user review &amp; approval.

---

### Technical Stack

| Domain | Technologies |
|---|---|
| **Systems &amp; Languages** | C++ (C++17/20, OpenMP, CMake), Java 21 (Virtual Threads, JMH, JUnit 5), JavaScript (Node.js), Python |
| **Databases &amp; Caching** | PostgreSQL, MySQL, MariaDB, SQLite, SQL Server, Oracle DB, Redis (Sorted Sets / Caching), MongoDB |
| **Infrastructure &amp; Web** | HTTP Reverse Proxies (RFC 5861 / 7232), Express.js, React, Docker, Docker Compose, AWS EC2, Prometheus |
| **Engineering &amp; CI/CD** | Git, GitHub Actions, Multi-OS Matrix CI, Memory/Bounds Safety, Automated Unit &amp; Integration Testing |
