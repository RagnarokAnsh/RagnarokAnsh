# Hi, I'm Ansh Sharma 👋

**Full Stack Developer at the United Nations** · Delhi, India

I build and deploy production web platforms for UN country offices, sister agencies and government clients across **India, Kenya and Southern Africa**. I work end to end: Python and TypeScript backends, React and Angular frontends, and the AWS/Linux servers they run on.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-connectansh-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/connectansh/)
[![Email](https://img.shields.io/badge/Email-connectansh%40outlook.com-0078D4?style=flat&logo=microsoftoutlook&logoColor=white)](mailto:connectansh@outlook.com)

---

## 🛠️ Tech Stack

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)

**Backend**
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat&logo=laravel&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)

**Frontend**
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat&logo=angular&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat&logo=pwa&logoColor=white)

**Databases**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![TypeORM](https://img.shields.io/badge/TypeORM-FE0803?style=flat&logo=typeorm&logoColor=white)

**Machine Learning**
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?style=flat&logoColor=black)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=flat)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)

**DevOps & Cloud**
![AWS](https://img.shields.io/badge/AWS_(EC2,_S3)-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![PM2](https://img.shields.io/badge/PM2-2B037A?style=flat&logo=pm2&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat&logo=jira&logoColor=white)

---

## 🚀 Featured Work

### 🥛 Clean Milk Scorecard · [milk-platform](https://github.com/RagnarokAnsh/milk-platform)
`Node.js` `Angular` `MySQL` `PWA`
Dairy quality scoring platform in production across districts of **Rajasthan and Uttar Pradesh**, holding **millions of farmer records**. Field staff score farmers on site. Rebuilt from React Native into a Progressive Web App to cope with patchy rural connectivity.

### 🎓 Student Dropout Early Warning System · [Early-Warning-System](https://github.com/RagnarokAnsh/Early-Warning-System)
`Python` `FastAPI` `CatBoost` `scikit-learn` `React` `Vite`
Audited an existing XGBoost model that looked accurate but caught only **1.6%** of real dropouts: it trained on the wrong label column, used 2 of 16 features and silently dropped 31% of rows. Rebuilt it as a CatBoost ensemble on **73,525** Assam student records, reaching **AUC-ROC 0.903** and **F1 0.626**, served from FastAPI with a React frontend. Wrote the user manual and technical reference so the client team can retrain it.

### 🎫 Centralised Support & Issue Management Platform (CIMP)
`NestJS` `TypeScript` `PostgreSQL` `TypeORM` `React` `Docker` `AWS`
Consolidates support tickets from multiple product portals into one triage queue with real-time updates over **Server-Sent Events**.
- Account-free reporter auth via short-lived, portal-signed **JWTs**; staff permissions come from the database, so revoking access works immediately
- Two-way **Jira** sync, **ClamAV** scanning on uploads, pluggable S3/local storage
- Postgres full-text search (tsvector + GIN index), optimistic locking with HTTP 409 on stale writes
- Unit + E2E tests, a typed API client generated from OpenAPI, and **GitHub Actions CI/CD with two-phase rollback** on AWS EC2

### 🤝 FAFICS Volunteer Application Platform · [FAFICS-expertise-pool](https://github.com/RagnarokAnsh/FAFICS-expertise-pool)
`Next.js` `NestJS` `PostgreSQL` `TypeScript`
Monorepo handling applications, shortlisting and case management so international civil servants can volunteer with FAFICS.

### 📄 SortCv: CV Screening Tool · [CV-Ranking](https://github.com/RagnarokAnsh/CV-Ranking)
`Python` `Django` `FastAPI` `Angular`
Screens and ranks incoming CVs to reduce manual shortlisting during hiring.

### Also shipped
- **BRMS / SLA System** *(currently leading)*: tracks each project from lead through proposal, SLA, costing and budget to the final cost sheet
- **School Ready Children** (Angular, Laravel, MySQL): piloted in Assam with Anganwadi workers
- **Gender-Based Violence Information Portal** (React, MySQL): public portal for a Southern African regional body
- **PMAS** (Spring Boot, MySQL): staff records and appraisal cycles for the Kenya country office

---

## 💼 Experience

| Role | Organisation | Period |
|---|---|---|
| Software Developer | United Nations | Feb 2025 – Present |
| Software Developer Intern | United Nations | Aug 2024 – Feb 2025 |
| Web Development Intern | Callisto Infotech | Jul – Aug 2023 |
| Web Development Intern | OctaNet | Apr – May 2023 |

🎓 **B.Tech, Computer Science Engineering**, Maharishi University, Lucknow (2020–2024) · CGPA 8.6

---

💬 Let's connect: reach me on [LinkedIn](https://www.linkedin.com/in/connectansh/) or at [connectansh@outlook.com](mailto:connectansh@outlook.com).
