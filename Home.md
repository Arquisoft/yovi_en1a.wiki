<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a2e,50:16213e,100:e94560&height=150&section=header&text=%F0%9F%94%BA%20YOVI%20%F0%9F%94%BA&fontSize=55&fontColor=ffffff&fontAlignY=45&desc=Game%20Y%20at%20UniOvi&descAlignY=68&descSize=18&descColor=aaaaaa" width="100%"/>

[![Release](https://github.com/arquisoft/yovi_en1a/actions/workflows/release-deploy.yml/badge.svg)](https://github.com/arquisoft/yovi_en1a/actions/workflows/release-deploy.yml)
[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=Arquisoft_yovi_en1a&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=Arquisoft_yovi_en1a)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=Arquisoft_yovi_en1a&metric=coverage)](https://sonarcloud.io/summary/new_code?id=Arquisoft_yovi_en1a)

<p align="center">
  <img src="https://img.shields.io/badge/Project-yovi_en1a-blue?style=for-the-badge&logo=github" />
  <img src="https://img.shields.io/badge/Status-In_Development-green?style=for-the-badge" />
</p>

</div>

---

## Meeting Minutes & Sprints
*Click a sprint heading to expand the session logs.*

<details>
<summary><b>Sprint 0: Foundation (v0.1)</b></summary>
<br>

| Date | Event | Documentation |
| :--- | :--- | :--- |
| 02/02 | Week 1 | 📄 [Session 1](https://github.com/Arquisoft/yovi_en1a/wiki/Session-1) |
| 09/02 | Week 2 | 📄 [Session 2](https://github.com/Arquisoft/yovi_en1a/wiki/Session-2) |
| 16/02 | Week 3 | 📄 [Session 3](https://github.com/Arquisoft/yovi_en1a/wiki/Session-3) |
| 23/02 | **Week 4** | 🚩 [v0.1 Review](https://github.com/Arquisoft/yovi_en1a/wiki/Version-0.1-Review) |
</details>

<details>
<summary><b>Sprint 1: Prototype (v0.1 Prototype)</b></summary>
<br>

| Date | Event | Documentation |
| :--- | :--- | :--- |
| 02/03 | Week 5 | 📄 [Session 4](https://github.com/Arquisoft/yovi_en1a/wiki/Session-4) |
| 09/03 | Week 6 | 📄 [Session 5](https://github.com/Arquisoft/yovi_en1a/wiki/Session-5) |
| 13/03 | Pre-Release | 📄 [Reunion](https://github.com/Arquisoft/yovi_en1a/wiki/Reunion-before-second-Review) |
| 16/03 | **Week 7** | 🚩 [Prototype Review](https://github.com/Arquisoft/yovi_en1a/wiki/Version-0.1-Prototype-Review) |
</details>

<details>
<summary><b>Sprint 2: Final Deployment (v1.0)</b></summary>
<br>

| Date | Event | Documentation |
| :--- | :--- | :--- |
| 23/03 | Week 8 | 📄 [Session 6](https://github.com/Arquisoft/yovi_en1a/wiki/Session-6) |
| 06/04 | Week 9 | 📄 [Session 7](https://github.com/Arquisoft/yovi_en1a/wiki/Session-7) |
| 13/04 | **Week 10** | 🚩 [Version 1.0 Review](https://github.com/Arquisoft/yovi_en1a/wiki/Version-1.0-Review) |
</details>

<details>
<summary><b>Sprint 3: Continuous Deployment (v2.0)</b></summary>
<br>

| Date | Event | Documentation |
| :--- | :--- | :--- |
| 20/04 | Week 11 | 📄 [Session 8](https://github.com/Arquisoft/yovi_en1a/wiki/Session-8) |
| 27/04 | Week 12 | 📄 [Session 9](https://github.com/Arquisoft/yovi_en1a/wiki/Session-9) |
</details>

---

## Architectural Decisions (ADR)
> [!IMPORTANT]
> These records define our core stack and infrastructure constraints.

* **Database:** [ADR: MongoDB as our DBMS](https://github.com/Arquisoft/yovi_en1a/wiki/ADR:-MongoDB-as-DBMS)
* **Hosting:** [ADR: Microsoft Azure as VM Host](https://github.com/Arquisoft/yovi_en1a/wiki/ADR:-Microsoft-Azure-as-VM-Host)
* **Authentication:**  [ADR: JWT](https://github.com/Arquisoft/yovi_en1a/wiki/ADR:-JWT)
* **Tests:** 
  - **Load:** [ADR: Gatling](https://github.com/Arquisoft/yovi_en1a/wiki/ADR:-Gatling-as-Load-Testing-Tool)
  - **EndToEnd:**  [ADR: Cucumber](https://github.com/Arquisoft/yovi_en1a/wiki/ADR:-Cucumber-for-End‐to‐End-Testing)
  - **UI Testing:** [ADR: Playwright](https://github.com/Arquisoft/yovi_en1a/wiki/ADR%3A-Playwright-for-Browser-Automation-and-UI-Testing)
* **Password encryption:** [ADR: bcrypt](https://github.com/Arquisoft/yovi_en1a/wiki/ADR:-bcrypt-as-Password-Hashing-Library)
* **Internationalization:** [ADR: i18n](https://github.com/Arquisoft/yovi_en1a/wiki/ADR:-i18n-for-Internationalization)
* **API REST:** [ADR: gameyapi](https://github.com/Arquisoft/yovi_en1a/wiki/ADR:-gameyapi-as-Node.js-REST-API-Service)
---

## Technical Resource Center

> [!TIP]
> Use these guides for onboarding new team members to the codebase.

###  Development Guides
- [MongoDB Basic Info](https://github.com/Arquisoft/yovi_en1a/wiki/Guide:-MongoDB#important-mongodb-information)
- [UI Design & Navigation](https://github.com/Arquisoft/yovi_en1a/wiki/UI-Design-and-Navigation)
- [JSON-Web-Token-(JWT) in Game-Y](https://github.com/Arquisoft/yovi_en1a/wiki/JSON-Web-Token-(JWT)-in-Game-Y)

### Bots
- [Easy Level Bot AI Logic](https://github.com/Arquisoft/yovi_en1a/wiki/Easy-Level-Bot-AI-Logic)
- [Medium Level Bot AI Logic](https://github.com/Arquisoft/yovi_en1a/wiki/Guide:-GamerBot-Ai-Logic)
- [Hard Level Bot Logic](https://github.com/Arquisoft/yovi_en1a/wiki/Hard-Level-Bot-AI-Logic)

---
<p align="right">Last Updated: 01/04/2026</p>