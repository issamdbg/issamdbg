<div align="center">

<img src="assets/banner.gif" alt="ISSAM — Cybersecurity × Full-Stack Developer" width="100%" />

### Cybersecurity × Full-Stack Developer

I design and build **secure, production-grade web platforms** — from data models and concurrency invariants to polished, accessible interfaces.

[![GitHub](https://img.shields.io/badge/GitHub-issamdbg-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/issamdbg)

</div>

---

## 🛡️ Flagship Project

### [SentinelOps](https://github.com/issamdbg/sentinelops) — Secure Vulnerability & Log Analysis Platform

> A self-hosted, defensive-security platform ("mini SIEM") where security teams register assets, ingest vulnerability scan results and application logs, and triage findings through an RBAC-protected dashboard with a tamper-evident audit trail.

- **Vulnerability management** — Trivy/ZAP/generic JSON importers, CVSS score-based severity, OWASP Top 10:2025 mapping, fingerprint deduplication, SLA tracking, guarded triage state machine
- **Log analytics** — per-asset API-key ingestion, explainable rules R1–R4 (brute force, impossible travel, off-hours privilege change, rate anomaly), 30-minute alert dedup, live WebSocket feed
- **Security engineering** — Argon2id, JWT access + rotating refresh tokens with reuse detection, TOTP MFA + backup codes, RBAC (admin/analyst/viewer), hash-chained audit log with verify endpoint, STRIDE threat model
- **DevSecOps** — CI on PostgreSQL 18 + Redis 8 (migrations, seed, smoke test, coverage gate), Semgrep, pip-audit, npm audit, Trivy, Gitleaks, Dependabot, hardened non-root containers
- **Stack:** `FastAPI` · `Python 3.12` · `Next.js 16` · `React 19` · `TypeScript` · `PostgreSQL 18` · `Redis 8` · `Docker` · `GitHub Actions`

> ✅ **Implemented & published** — backend, frontend, Alembic migrations, 53 backend tests, Vitest suite, Docker Compose stack, CI security gates and a detailed threat model are in the repository. Run locally with `docker compose up --build` (no hosted demo instance).

---

## 🧪 Security Labs & Tools

| Repository | What it is | Stack |
| :--- | :--- | :--- |
| **[php-lab-rfi](https://github.com/issamdbg/php-lab-rfi)** | Deliberately vulnerable RFI lab: vuln vs. fixed diff, dynamic flags + validation, hints, write-up, exploit automation, E2E test, localhost-only | PHP (from scratch, no Composer) · Docker |
| **[php-lab-lfi](https://github.com/issamdbg/php-lab-lfi)** | Local File Inclusion lab with the same guided lab structure | PHP · Docker |
| **[php-lab-session-hijack](https://github.com/issamdbg/php-lab-session-hijack)** | Session hijacking via predictable session identifiers, with exploit automation and remediation diff | PHP · Docker |
| **[php-lab-sql-injection](https://github.com/issamdbg/php-lab-sql-injection)** | SQL injection in a realistic inventory portal; parameterised-query fix and E2E check | PHP · SQLite · Docker |
| **[php-lab-jwt](https://github.com/issamdbg/php-lab-jwt)** | JWT `alg:none` bypass lab with a JWT implementation written in pure PHP (no libraries) | PHP · Docker |
| **[qt-process-manager](https://github.com/issamdbg/qt-process-manager)** | **ProcPilot** — native Qt 6 / C++17 desktop process manager: search, inspect, control and export processes | Qt 6 Widgets · C++17 · CMake · Ninja |

---

## 🚀 Full-Stack Portfolio

Ten production-grade TypeScript monorepos, each built around a hard engineering problem: **data integrity, concurrency, security and privacy**.

| Project | Engineering Highlights | Core Stack |
| :--- | :--- | :--- |
| **[TeamForge](https://github.com/issamdbg/teamforge)**<br>Multi-tenant project management & collaboration | Hard tenant isolation · optimistic concurrency control · transactional issue numbering · outbox + BullMQ notifications | NestJS · Next.js · Prisma · PostgreSQL · Redis · MinIO |
| **[MarketNest](https://github.com/issamdbg/marketnest)**<br>Inventory-aware e-commerce & idempotent payments | Atomic stock reservation · server-reconciled pricing · idempotent payment webhooks · exact minor-unit money | NestJS · Next.js · Prisma · PostgreSQL · Redis · MinIO · BullMQ |
| **[TalentBridge](https://github.com/issamdbg/talentbridge)**<br>Structured recruiting & candidate pipeline | Multi-sided RBAC · collision-free interview scheduling · blind peer scorecards · GDPR erasure & export | NestJS · Next.js · Prisma · PostgreSQL · Redis · MinIO · BullMQ |
| **[Ledgerly](https://github.com/issamdbg/ledgerly)**<br>Reconciled personal budgeting & finance tracking | Double-entry ledger in integer minor units · transfer neutrality · CSV deduplication · reconciliation locking | NestJS · Next.js · Prisma · PostgreSQL · Redis · MinIO · BullMQ |
| **[SlotWise](https://github.com/issamdbg/slotwise)**<br>Real-time booking & scheduling | Buffer-isolated appointment intervals · OCC rescheduling · tokenized self-service management | NestJS · Next.js · Prisma · PostgreSQL · Redis · MinIO · BullMQ |
| **[DocuVault](https://github.com/issamdbg/docuvault)**<br>Versioned knowledge publishing | Immutable revisions · anti-cycle hierarchy · review governance · permission-scoped full-text search | NestJS · Next.js · Prisma · PostgreSQL · Redis · MinIO · BullMQ |
| **[RoutePulse](https://github.com/issamdbg/routepulse)**<br>Delivery dispatch & shipment tracking | Deterministic shipment FSM · idempotent client events · driver assignment security · privacy-safe public tracking | NestJS · Next.js · Prisma · PostgreSQL · Redis · MinIO · BullMQ |
| **[SkillPath](https://github.com/issamdbg/skillpath)**<br>Course publishing & progress-based learning | Immutable course versions · server-authoritative assessments · transactional attempt limits · verifiable certificates | NestJS · Next.js · Prisma · PostgreSQL · Redis · MinIO |
| **[SignalDesk](https://github.com/issamdbg/signaldesk)**<br>Incident response & service status publishing | Internal/public data separation · immutable first-ack timestamp · FSM + OCC · transparent MTTA/MTTR | NestJS · Next.js · Prisma · PostgreSQL · Redis · MinIO |
| **[ImpactHub](https://github.com/issamdbg/impacthub)**<br>Volunteer coordination | Atomic fair capacity allocation · FIFO waitlist auto-promotion · dual check-in/out attendance · immutable audit trail | NestJS · Next.js · Prisma · PostgreSQL · Redis · MinIO · BullMQ |

---

## 🧠 What I Focus On

- **Correctness under concurrency** — optimistic concurrency control, atomic reservations, idempotency, transactional outbox, finite state machines
- **Security & privacy by design** — RBAC, data redaction, audit trails, OWASP Top 10 / ASVS alignment
- **End-to-end ownership** — NestJS APIs, BullMQ workers, Next.js App Router frontends, Prisma data models, automated tests
- **Verification discipline** — documented invariants, unit & integration suites with Vitest, typechecks and production builds

---

## 🧰 Tech Stack

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

**Backend & Data**

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![BullMQ](https://img.shields.io/badge/BullMQ-FF6B35?style=for-the-badge&logo=redis&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=for-the-badge&logo=minio&logoColor=white)

**Frontend**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**DevOps, Security & Testing**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![OWASP Top 10](https://img.shields.io/badge/OWASP_Top_10-2025-000000?style=for-the-badge&logo=owasp&logoColor=white)

---

## 📊 GitHub Analytics

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=issamdbg&show_icons=true&hide_border=true&bg_color=0B1220&title_color=67E8F9&icon_color=38BDF8&text_color=CBD5E1&include_all_commits=true&count_private=true" alt="issamdbg GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=issamdbg&layout=compact&langs_count=8&hide_border=true&bg_color=0B1220&title_color=67E8F9&text_color=CBD5E1" alt="Top languages" />

<img src="https://streak-stats.demolab.com?user=issamdbg&hide_border=true&background=0B1220&ring=38BDF8&fire=67E8F9&currStreakLabel=67E8F9&sideLabels=CBD5E1&dates=64748B&currStreakNum=FFFFFF&sideNums=FFFFFF" alt="GitHub streak" />

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=issamdbg&theme=github_dark" alt="Profile summary" width="100%" />

</div>

---

## 🐍 Contribution Snake

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/issamdbg/issamdbg/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/issamdbg/issamdbg/output/github-snake.svg" />
  <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/issamdbg/issamdbg/output/github-snake-dark.svg" />
</picture>

</div>

---

<div align="center">

Thanks for visiting — feel free to explore the repositories!

</div>
