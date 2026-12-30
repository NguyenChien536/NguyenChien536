<h1 align="center">Nguyễn Đình Chiến</h1>

<p align="center">
  <strong>Backend Engineer (Java / Spring Boot) · Applied AI Builder</strong><br>
  Building reliable REST APIs, data-driven backend systems, and source-grounded AI applications.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/%C4%91%C3%ACnh-chi%E1%BA%BFn-nguy%E1%BB%85n-48548a343/">LinkedIn</a> ·
  <a href="mailto:chiennguyen18125@gmail.com">Email</a> ·
  <a href="https://github.com/NguyenChien536">GitHub</a>
</p>

---

## About

I am an Information Technology student at **Hanoi University** based in **Hanoi, Vietnam**, with backend development internship experience. I focus on understanding and building systems end to end — from API contracts and relational schema migrations to JWT/RBAC security, Redis caching, asynchronous workers, CI/CD pipelines, and practical LLM workflows.

- **Focus:** Java & Spring Boot backend engineering, distributed systems fundamentals, and applied AI.
- **Approach:** Clean modular design, explicit authorization & state rules, reproducible local Docker setups, and automated verification via GitHub Actions.
- **Currently exploring:** Cloud operations (AWS, Linux), system design, observability, and reliable multi-agent orchestration.

---

## Selected Projects

Original public repositories built from scratch *(forked and private repositories are excluded)*.

### 1. [Korean Pathway CRM](https://github.com/NguyenChien536/Korean-Pathway-CRM)
**Spring Boot CRM backend for a Korean study-abroad consulting center.**

`Java 17` · `Spring Boot 4` · `PostgreSQL 16` · `Redis 7.4` · `Flyway` · `Docker` · `AWS EC2`

- Implemented HS512 JWT authentication, refresh-token rotation, logout revocation, optional Redis JTI caching, and atomic Redis login rate limiting (`429` / fail-closed `503`).
- Designed role- and record-scoped RBAC with 25 application-managed permissions governing Lead, Customer, and Study-Abroad Student Profile lifecycles.
- Built HMAC-signed webhook intake with PostgreSQL deduplication and a background worker using expiring leases and bounded retries, plus a cached Manager Lead Dashboard.
- Automated verification, GHCR container publishing, and AWS OIDC/SSM EC2 deployment with health checks and rollback via GitHub Actions (`365` H2 tests passing + PostgreSQL/Redis CI).

<p align="center">
  <img src="assets/korean-pathway-crm.png" alt="Korean Pathway CRM Manager Dashboard UI Prototype from Figma" width="94%">
  <br>
  <sub><em>Companion <a href="https://www.figma.com/design/VgNPyTHOLGDMFxoZ1nhSyb/Korean-Pathway-CRM-%E2%80%94-Product-UI---Prototype?node-id=3-3">Figma Product UI Prototype</a> — Manager Dashboard (L2.1) designed around this backend's domain model and 25-permission RBAC schema.</em></sub>
</p>

---

### 2. [Synthia — Multi-Agent Research System](https://github.com/NguyenChien536/Multi-Agent-Research-System)
**Source-grounded multi-agent web platform for literature review and computational research workflows.**

`Python` · `FastAPI` · `LangGraph` · `Celery` · `Redis` · `PostgreSQL` · `pgvector` · `Next.js 15` · `Docker`

- Orchestrates specialized agent roles (Supervisor, Researcher, Evidence Analyst, Writer, Critic) via LangGraph, executed asynchronously outside HTTP requests through Celery and Redis.
- Supports three structured modes: Literature Review (`REVIEW`), tabular regression (`EMPIRICAL_COMPUTATIONAL`), and user-collected fieldwork (`EMPIRICAL_HUMAN`), with strict call/token/cost budgets.
- Stores checkpoints, sources, evidence citations, and draft revisions in PostgreSQL + `pgvector`; drafts explicitly require human review before use.
- Packaged as a reproducible local Docker release (`release.ps1`) with full CI covering Python tests, Next.js build, Compose build, and smoke verification.

<p align="center">
  <img src="assets/synthia-workspace.jpg" alt="Synthia research workspace showing manuscript sections and source evidence" width="94%">
  <br>
  <sub><em>Real workspace capture (synthetic smoke-test fixture): structured manuscript view, live agent monitor, and traceable citation evidence.</em></sub>
</p>

---

### 3. [API Abuse Detection](https://github.com/NguyenChien536/API-abuse-detection)
**Spring Boot & OAuth2 Resource Server identity foundation for API security.**

`Java 17` · `Spring Boot 4` · `Spring Security` · `OAuth2 RS` · `Nimbus JWT` · `MySQL` · `Flyway`

- Implements the authentication, RBAC, and token-revocation baseline (`POST /auth/token`, `/introspect`, `/refresh`, `/logout`, plus `/users`, `/roles`, and `/permission`) required prior to layering abuse-detection rules.
- Validates HS512 JWT signatures, expiry windows, and persisted `jti` revocations via a custom JWT decoder backed by MySQL and Flyway migrations (`V1`–`V5`).
- Designed as an extensible security base for planned rate limiting, replay/anomaly detection, and automated client throttling.

---

### 4. [WeatherNow (WeatherWeb)](https://github.com/NguyenChien536/WeatherWeb)
**Real-time weather dashboard aggregating OpenWeatherMap, WeatherAPI, and Windy.**

`React 19` · `Tailwind CSS` · `Recharts` · `Framer Motion` · `Axios`

- Normalizes parallel API responses inside a centralized service layer (`weatherService.js`) and `useWeather` hook with geolocation, debounced city search, and retryable error states.
- Features current conditions, hourly and 8-day forecasts, switchable 24-hour trend charts (Recharts), embedded Windy weather maps, lifestyle advice, and dark/light themes with saved cities in `localStorage`.

<p align="center">
  <img src="assets/weathernow-dashboard.png" alt="WeatherNow live React dashboard displaying Hanoi weather and hourly forecast" width="94%">
  <br>
  <sub><em>Live capture from the running React application showing normalized Hanoi weather data, metric cards, and hourly forecast strip.</em></sub>
</p>

---

## Core Tech Stack

| Domain | Technologies |
|---|---|
| **Backend & APIs** | Java 17, Spring Boot, Spring MVC, Spring Security, OAuth2 Resource Server, JWT, REST APIs, FastAPI |
| **Data & Caching** | PostgreSQL, MySQL, Redis, pgvector, Spring Data JPA, Hibernate, Flyway, Alembic |
| **Applied AI & Python** | Python, LangGraph, Celery, RAG fundamentals, NumPy, Pandas |
| **Cloud & DevOps** | Docker, Docker Compose, GitHub Actions, GHCR, AWS (EC2 / OIDC / SSM / S3 fundamentals), Linux |
| **Frontend & Tooling** | JavaScript, TypeScript, React, Next.js, Tailwind CSS, Recharts, Git, Maven, Postman |

---

## Contribution Streak

<p align="center">
  <img src="https://streak-stats.demolab.com?user=NguyenChien536&hide_border=true&theme=transparent" alt="NguyenChien536 GitHub streak">
</p>

---

<p align="center">
  Open to backend engineering internships, junior roles, and technical collaborations.<br>
  <a href="mailto:chiennguyen18125@gmail.com">chiennguyen18125@gmail.com</a> · <a href="https://www.linkedin.com/in/%C4%91%C3%ACnh-chi%E1%BA%BFn-nguy%E1%BB%85n-48548a343/">LinkedIn</a>
</p>
