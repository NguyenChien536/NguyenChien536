<h1 align="center">Nguyen Dinh Chien</h1>
<p align="center"><b>Java Backend Development · Applied AI</b></p>
<p align="center">Information Technology student at Hanoi University · Hanoi, Vietnam</p>
<p align="center">
  <a href="https://www.linkedin.com/in/%C4%91%C3%ACnh-chi%E1%BA%BFn-nguy%E1%BB%85n-48548a343/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://github.com/NguyenChien536?tab=repositories"><img alt="Repositories" src="https://img.shields.io/badge/GitHub-Repositories-24292f?style=flat-square&logo=github&logoColor=white"></a>
</p>

## About me

I'm an Information Technology student with hands-on backend development experience in Java, Spring Boot, PostgreSQL and Redis. I enjoy building reliable APIs, understanding how systems behave under concurrent requests, and turning AI research workflows into usable software.

- **Current focus:** backend architecture, database performance, asynchronous processing and LLM-powered applications.
- **Career interests:** Software Engineering, Java Backend and Applied AI internship opportunities.

## Featured projects

### [Korean Pathway CRM — Study Abroad Consulting Management Platform](https://github.com/NguyenChien536/Korean-Pathway-CRM/tree/develop)

`Java 17` · `Spring Boot` · `PostgreSQL` · `Redis` · `Flyway` · `Docker` · `GitHub Actions`

A CRM backend for managing prospective students, consultations, customer conversion and study-abroad profiles.

- JWT authentication, refresh-token rotation, role-based permissions and Redis-backed login rate limiting.
- Idempotent ingestion of simulated lead webhooks, with signature verification, PostgreSQL deduplication and an asynchronous worker using expiring leases and bounded retries.
- Redis cache-aside with version-based, post-commit invalidation for the lead dashboard.

**Benchmark:** dashboard p95 latency decreased from **366.76 ms to 20.15 ms (94.5%)** with warm Redis caching, measured locally on 100,000 synthetic leads, 4 concurrent clients and 300 measured requests per configuration. This is a controlled benchmark, not production traffic.

[Repository (develop)](https://github.com/NguyenChien536/Korean-Pathway-CRM/tree/develop) · [Benchmark methodology](https://github.com/NguyenChien536/Korean-Pathway-CRM/blob/develop/backend/DASHBOARD.md) · [Operations and recovery](https://github.com/NguyenChien536/Korean-Pathway-CRM/blob/develop/backend/OPS-07.md)

### [Synthia — Multi-Agent AI Research Platform](https://github.com/NguyenChien536/Multi-Agent-Research-System)

`Python` · `FastAPI` · `LangGraph` · `Celery` · `Redis` · `PostgreSQL` · `pgvector` · `Next.js` · `Docker`

An academic project that coordinates AI agents to discover literature, extract evidence and generate research drafts with traceable sources.

- LangGraph workflows for research, evidence analysis, writing and iterative critique, with human approval at selected stages.
- Asynchronous execution with Celery and Redis, persisted PostgreSQL checkpoints and source-to-evidence relationships.
- Supported tabular regression experiments with saved datasets, baseline results, evaluation metrics and experiment logs.

<a href="https://github.com/NguyenChien536/Multi-Agent-Research-System"><img src="https://raw.githubusercontent.com/NguyenChien536/Multi-Agent-Research-System/main/assets/readme/research-workspace.jpg" alt="Synthia research workspace using synthetic demo data" width="720"></a>

*Local Docker demo with synthetic test data; generated drafts require human verification.*

[Repository & demo setup](https://github.com/NguyenChien536/Multi-Agent-Research-System) · [Architecture & workflows](https://github.com/NguyenChien536/Multi-Agent-Research-System#c%C3%A1ch-h%E1%BB%87-th%E1%BB%91ng-ho%E1%BA%A1t-%C4%91%E1%BB%99ng) · [CI workflow](https://github.com/NguyenChien536/Multi-Agent-Research-System/actions/workflows/ci.yml)

## Technical skills

| Area | Technologies |
| --- | --- |
| Languages | Java, Python, SQL, JavaScript, TypeScript, HTML, CSS |
| Backend | Spring Boot, Spring Security, Spring Data JPA, Spring JDBC, FastAPI, REST APIs |
| AI & Data | LangGraph, retrieval-augmented generation (RAG), pgvector, evidence retrieval |
| Databases & Messaging | PostgreSQL, Redis, MySQL, MQTT, Celery |
| Frontend | React, Next.js |
| Cloud & DevOps | Docker, Docker Compose, GitHub Actions, AWS, Git, Maven, Flyway, Postman |
| Concepts | Modular monolith, JWT, RBAC, caching, concurrency control, locking, idempotency |

## Work experience

**AMZ Vietnam Joint Stock Company** — Backend Developer Intern  
June 2026 – October 2026

Worked on backend APIs, access control, Redis caching and MQTT-based telemetry for an IoT device management and broadcasting platform.

## Academic research

Participated in university research on power distribution network optimization, and interested in applied AI, information retrieval and reproducible experiments.

## Connect

[LinkedIn](https://www.linkedin.com/in/%C4%91%C3%ACnh-chi%E1%BA%BFn-nguy%E1%BB%85n-48548a343/) · [Explore my repositories](https://github.com/NguyenChien536?tab=repositories)
