<h1 align="center">Rishabh Thakur</h1>

<p align="center"><strong>distributed backends · C++ optimization · search & caching · full-stack systems</strong></p>

<p align="center">
  <a href="https://www.linkedin.com/in/rsbhthakur"><img src="https://img.shields.io/badge/LinkedIn-rsbhthakur-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://codeforces.com/profile/RsbhThakur1"><img src="https://img.shields.io/badge/Codeforces-Specialist%201503-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces: Specialist 1503"></a>
  <a href="mailto:t.rishabh@iitg.ac.in"><img src="https://img.shields.io/badge/Email-t.rishabh%40iitg.ac.in-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://stiri.in"><img src="https://img.shields.io/badge/Stiri-stiri.in-111111?style=for-the-badge" alt="Stiri"></a>
</p>

<p>
B.Tech. Computer Science &amp; Engineering @ <strong>IIT Guwahati</strong> (<code>2025–2029</code>). I build deterministic, production-grade software across the stack: Solr and Memcached search pipelines at <strong>Internet Archive</strong>, <code>pgvector</code>-ranked full-stack AI systems at <strong>Stiri</strong>, OR-Tools constraint planners, real-time tournament arenas, and C++17 VRPTW metaheuristics.
</p>

---

## GitHub Engineering Activity

<p>
  <img src="https://img.shields.io/badge/Merged%20PRs-149-0969da?style=flat-square&logo=github" alt="Merged PRs: 149">
  <img src="https://img.shields.io/badge/Public%20Commits-480-1f883d?style=flat-square&logo=git&logoColor=white" alt="Public Commits: 480">
  <img src="https://img.shields.io/badge/Private%20Contributions-1%2C178-6e7781?style=flat-square" alt="Private Contributions: 1,178">
  <img src="https://img.shields.io/badge/Total%20Contributions-1%2C761-24292f?style=flat-square&logo=githubactions&logoColor=white" alt="Total Contributions: 1,761">
</p>

<sub>Measured across public and private repositories (2025–2026, checked 14 December 2026).</sub>

| Metric | Total | Breakdown |
| :--- | :--- | :--- |
| **Merged pull requests** | **149** | 29 public · 120 private |
| **Commits &amp; private activity** | **1,658** | 480 public commits · 1,178 private contributions |
| **Total GitHub contributions** | **1,761** | 62 in 2025 · 1,699 in 2026 |

---

## Upstream Open-Source — [Internet Archive (Open Library)](https://github.com/internetarchive/openlibrary)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Apache Solr](https://img.shields.io/badge/Apache%20Solr-D9411E?style=flat-square&logo=apachesolr&logoColor=white)
![Memcached](https://img.shields.io/badge/Memcached-24292f?style=flat-square)

- **Search &amp; Caching:** Built the headless **Solr**-backed FastAPI `/search/editions.json` service ([PR #13863](https://github.com/internetarchive/openlibrary/pull/13863)), unified 10s **Memcached** caching across `/trending/now` web &amp; API endpoints ([PR #13862](https://github.com/internetarchive/openlibrary/pull/13862)), and rewired the Work Page editions table to Solr + 5-min Memcached to lift the 1,000-edition cap ([PR #14019](https://github.com/internetarchive/openlibrary/pull/14019)).
- **FastAPI &amp; Template Modernization:** Migrated legacy `/status` handlers to FastAPI with unit and browser tests ([PR #13627](https://github.com/internetarchive/openlibrary/pull/13627)), added FastAPI parameter bounds and test suites ([PR #13156](https://github.com/internetarchive/openlibrary/pull/13156)), resolved Volumes Multiget parsing ([PR #13093](https://github.com/internetarchive/openlibrary/pull/13093)), and migrated core site shell templates from Templetor to **Jinja2** ([PR #13529](https://github.com/internetarchive/openlibrary/pull/13529), [#13546](https://github.com/internetarchive/openlibrary/pull/13546), [#13595](https://github.com/internetarchive/openlibrary/pull/13595), [#13703](https://github.com/internetarchive/openlibrary/pull/13703)).
- **Web Components &amp; Account UX:** Engineered a reusable **Lit** activity feed component ([PR #14015](https://github.com/internetarchive/openlibrary/pull/14015)), direct **FastAPI / Pillow / S3** avatar uploads with Memcached invalidation ([PR #13290](https://github.com/internetarchive/openlibrary/pull/13290)), and language/borrowable edition ranking ([PR #13289](https://github.com/internetarchive/openlibrary/pull/13289)).

---

## Selected Engineering Work

### 01 / [Stiri](https://stiri.in) · Lead Developer
<sub>Production codebase is private (`stiri-in/stiri`).</sub><br>
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React%2019-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL%20%2B%20pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Upstash%20Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![GCP](https://img.shields.io/badge/GCP%20Compute%20Engine-4285F4?style=flat-square&logo=googlecloud&logoColor=white)

**Architecture.** Full-stack wardrobe and outfit personalization platform built on React 19, TypeScript, Express.js, WebSockets, and Supabase (`PostgreSQL RLS` + `pgvector`). Combines a multi-signal cosine-similarity feed ranker (wardrobe, style, concierge, and behavioral affinity with cold-start weighting), client-side **ONNX Runtime (WASM)** segmentation, a Python `rembg` sidecar, **Vertex AI Gemini** studio flat-lay extraction (SHA-256 LRU cached), and an intent-routed RAG concierge.

**Production &amp; Reliability.** Deployed on GCP Compute Engine behind **Nginx** (32k JWT header buffers), **PM2**, and **GitHub Actions** CI/CD, hardened with Upstash Redis rate limiting, concurrency-bounded FIFO generation queues, immediate-ACK **Razorpay/Shopify** webhooks, N+1 query elimination, and **Vitest**/Node mock test suites.

---

### 02 / iki — Personalised Learning Buddy *(Inter-IIT Tech Meet 15.0 · Adobe PS)*
<sub>Competition codebase is private (`navratna-mixveg/active-dir`).</sub><br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js%2015-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=flat-square&logo=neo4j&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**Architecture.** Modular monolith (`FastAPI`, `Pydantic`, `AsyncIO`, `Next.js 15`) backed by PostgreSQL 17 (`pgvector`), Redis 7, and dual Neo4j knowledge graphs behind a streaming LiteLLM/LangGraph gateway. Follows a strict **model-proposes, code-decides** invariant:

```mermaid
flowchart LR
  A[LiteLLM / LangGraph] --> B[OR-Tools CP-SAT Planner]
  A --> C[No-Network Docker Sandbox]
  D[Assessment Evidence] --> E[Deterministic Mastery Engine]
  E --> F[3-Tier Memory: Buffer · Markdown · Neo4j]
```

**Verification.** Semester/daily optimizers enforce prerequisite DAGs and credit caps via **OR-Tools CP-SAT** with greedy fallbacks; the **Bloom-cell Mastery Engine** is strictly isolated from LLM/network calls and verified across **820 test files** (`Pytest`, contract, grader, and Docker sandbox-escape suites) with `Ruff`.

---

### 03 / [Coding Club IITG Platform (`CCW`)](https://github.com/Coding-Club-IITG/CCW) · Senior Coordinator

![Next.js](https://img.shields.io/badge/Next.js%2016-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Architecture.** Club-wide platform and workspace built with Next.js 16, TypeScript, MongoDB, Redis, Better Auth (Microsoft/Google SSO), and AWS S3 access-controlled sharing. Includes real-time competitive programming **Arena &amp; Blitz** contest rooms using **Server-Sent Events (SSE)** streaming, Redis presence tracking, deterministic tournament bracket generation, **BullMQ/Agenda** sync workers (Codeforces/AtCoder, POTD), an in-browser **Monaco + WASI** code runner, and **OpenTelemetry** tracing.

**Evidence.** Validated in GitHub Actions CI across **131 Vitest suites** running against an ephemeral **MongoDB replica set** and **Redis**.

---

### 04 / [Velora — Corporate Mobility Route Optimizer](https://github.com/aditya-prabhakar-13/Opti26_Backend) *(Kriti 2026)*

![C++17](https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**Architecture.** Solves corporate cab-pooling **VRPTW** using a native **C++17 Adaptive Large Neighborhood Search (ALNS)** engine (Simulated Annealing, 4 destroy and 3 repair heuristics including Greedy and Regret-2/3, plus **2-opt**, **Relocate**, and **Or-opt** local search) supporting `O(1)` incremental dynamic employee insertion across 6 solver variants.

**Verification &amp; Stack.** Paired with an independent **Python** constraint evaluator checking hard time-window, vehicle-capacity, and uniqueness rules plus soft preferences, orchestrated via **Django (`Docker`)** with Excel ingestion, **OSRM** road-geometry matrices, a **React + Leaflet** dashboard, and a **Capacitor Android APK**.

---

### 05 / AutoVision — RV32IM RISC-V ADAS SoC *(Course Project · Prof. Lokesh Siddhu)*
<sub>Source repository is private (`RsbhThakur/AutoVision`).</sub><br>
![Verilog](https://img.shields.io/badge/Verilog-AB1F24?style=flat-square)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**Architecture &amp; Evidence.** Pipelined **RV32IM** processor + MMIO hardware accelerators (9-MAC Conv2D line-buffer engine, edge classifier, V2X LFSR cipher, VGA 640×480 controller, UART, AEB actuator) synthesized on an **AMD Xilinx Artix-7 FPGA (`Nexys A7-100T`)**, driven by bare-metal **C** runtime firmware (`adas_runtime.c`) and validated against **Python golden reference models** and post-route Vivado timing/utilization reports.

---

<details>
<summary><b>More Public Repositories &amp; Campus Platforms</b></summary>

| Project | Summary | Repo |
| :--- | :--- | :--- |
| **CampusPulse** | Next.js 15 + Supabase `pgvector` deduplication + Gemini 2.5 Flash IITG event aggregator | [RsbhThakur/CampusPulse](https://github.com/RsbhThakur/CampusPulse) |
| **Chronos** | TypeScript multi-agent deadline rescue companion deployed on Google Cloud Run | [RsbhThakur/chronos](https://github.com/RsbhThakur/chronos) |
| **Jal-Sentinel** | TypeScript + Python optical drainage inundation &amp; evacuation engine (Cline Hackathon) | [RsbhThakur/jal-sentinel](https://github.com/RsbhThakur/jal-sentinel) |
| **HABit IITG &amp; CourseHub** | IIT Guwahati resident portal (`8,000+` active users) &amp; shared academic library | [HABit](https://github.com/Coding-Club-IITG/iitgHABapp) · [CourseHub](https://github.com/Coding-Club-IITG/CourseHub) |
| **Blinking Dead** | Godot 4.6 stealth action game — **Kriti 2026 Gamedev Rank 2** | [RsbhThakur/Kriti-Gamedev](https://github.com/RsbhThakur/Kriti-Gamedev) |
| **Momentum Strategy** | NSE 500 equity momentum strategy (`17.70%` CAGR, Numba JIT ~10× speedup) | [RsbhThakur/Kriti26-Quant](https://github.com/RsbhThakur/Kriti26-Quant) |
| **IRCTC Automation** | Real-browser Playwright + EasyOCR booking workflow with UPI QR handoff | [RsbhThakur/irctc-automation](https://github.com/RsbhThakur/irctc-automation) |

</details>

---

## Tech Stack

**Languages**

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![HTML/CSS](https://img.shields.io/badge/HTML%2FCSS-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Verilog](https://img.shields.io/badge/Verilog-AB1F24?style=for-the-badge)

**Frameworks &amp; Libraries**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![OR-Tools](https://img.shields.io/badge/OR--Tools-4285F4?style=for-the-badge&logo=google&logoColor=white)

**Databases, Cloud &amp; Tooling**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Apache Solr](https://img.shields.io/badge/Solr-D9411E?style=for-the-badge&logo=apachesolr&logoColor=white)
![Memcached](https://img.shields.io/badge/Memcached-24292f?style=for-the-badge)
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=for-the-badge&logo=neo4j&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS%20S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![BullMQ](https://img.shields.io/badge/BullMQ-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=for-the-badge&logo=opentelemetry&logoColor=white)

---

## Problem Solving &amp; Milestones

- **[Codeforces](https://codeforces.com/profile/RsbhThakur1)** — **Specialist** (`1503` max rating).
- **JEE (`2025`)** — **AIR 652** in JEE Advanced &amp; **AIR 852** in JEE Mains *(1.4M+ candidates)*.
- **Mathematical &amp; Computing Olympiads** — **Delhi Top 6** in RMO (`2024`) &amp; **2× INMO Qualifier** (`2024`, `2025`) · **INOI** (`ZIO Top 115`) &amp; **INPhO** (`NSEP Top 350`) Qualifier.
- **Entrances &amp; Competitions** — **CMI** Top 40 &amp; **ISI** Top 180 National Merit Lists · **Kriti 2026 Gamedev** Rank 2.
