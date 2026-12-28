<!-- Hero banner -->
<p align="center">
  <img src="assets/hero.svg" alt="Humam Daas — Software Engineer. Backend Engineering, Full-Stack Development, and Applied AI." width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/humam-daas-3a41b127a/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:homamdaas11@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-D14836?style=flat&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://humam-portfolio-flax.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Visit-168B86?style=flat&logo=vercel&logoColor=white" alt="Portfolio" /></a>
</p>

## About

I'm an **Information Technology Engineering student at Damascus University**, specializing in Artificial Intelligence, with hands-on professional experience building backend services and full-stack applications.

I enjoy turning complex requirements into maintainable software: modeling data and business rules, designing APIs, improving performance, and integrating intelligent capabilities into useful products. My work spans backend engineering, web and mobile development, database systems, applied AI, and automation.

- **Current focus:** Backend engineering, software architecture, performance, and practical AI.
- **Education:** B.Sc. in Information Technology Engineering — Artificial Intelligence specialization; expected 2027.
- **Location:** Damascus, Syria.
- **Engineering approach:** Understand the domain, design for correctness, measure behavior, and build for maintainability.

> Building reliable systems. Engineering intelligent solutions.

## Engineering Focus Areas

A visual overview of four areas I work with across software engineering and applied AI. These are engineering domains and project capabilities—not claims that each graphic represents a separate shipped product.

<p align="center">
  <img src="assets/engineering-focus.svg" width="100%" alt="Four engineering illustrations: computer vision scanning, deep learning networks, data analysis dashboards, and NLP and language model processing." />
</p>

| Focus area | Related work and tools |
|---|---|
| **Computer Vision** | [AR Word Search](https://github.com/Humamdaa/ar-wordsearch-cv) — OpenCV, image processing, grid detection, OCR-style character recognition, and optical flow. |
| **Deep Learning** | [PixMind / SmartStudio](https://github.com/Humamdaa/SmartStudio) — TensorFlow Lite, EfficientNetB0, YOLO, MobileFaceNet, and on-device inference. |
| **Data Analysis** | SQL, Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook, and Power BI for analysis, reporting, and KPI visualization. |
| **NLP & LLM Processing** | NLP training and practical AI integration, including the controlled Gemini assistant in [Kart Nard](https://github.com/Humamdaa/kart-nard-backend). |

## Featured Engineering Projects

The projects below are selected for their engineering depth and the problems they demonstrate—not simply their recency.

### 1. Kart Nard — Board Game Rental & E-Commerce Platform

[Backend repository](https://github.com/Humamdaa/kart-nard-backend) · [Original team repository](https://github.com/Aya-Husien/kart-nard) · [Live platform](https://kartnard.aishat.duckdns.org/)

A collaborative bootcamp project for managing board-game rentals and purchases. The backend is structured as a **modular monolith**, with domain-focused modules and transactional workflows.

- **My engineering focus:** Backend implementation and architecture, data modeling, business rules, and integration.
- **Engineering highlights:** Inventory and rental availability, transactional operations, concurrency control and database locking, Redis caching, BullMQ background jobs, scheduled processing, recovery flows, automated testing, and CI/CD.
- **AI integration:** A Gemini-powered assistant that invokes controlled backend functions.
- **Stack:** NestJS, TypeScript, PostgreSQL, Sequelize, Redis, BullMQ, Vitest, Swagger, GitHub Actions.

*This is a modular monolith—not a microservices system. Features delivered collaboratively are presented as team capabilities; the contribution line identifies my backend focus.*

### 2. PixMind (SmartStudio) — AI-Powered Photo Gallery

[Flutter application](https://github.com/Humamdaa/SmartStudio) · [Text embedding service](https://github.com/Humamdaa/SmartStudio-Text-Embedding-Backend)

An offline-first mobile gallery combining on-device computer vision with semantic image retrieval. The mobile app and its Python embedding service are components of the same project.

- **Engineering highlights:** On-device inference, visual similarity search, object detection, OCR, face detection and person-based organization, image/text embeddings, and local embedding storage.
- **AI architecture:** EfficientNetB0-based visual features, YOLO object detection, MobileFaceNet face processing, TensorFlow Lite inference, and a FastAPI text-embedding service. The retrieval pipeline uses normalized 256-dimensional vectors.
- **Product focus:** Private, local-first photo organization and natural-language image discovery.
- **Stack:** Flutter, Dart, Python, FastAPI, TensorFlow Lite, EfficientNetB0, YOLO, MobileFaceNet, SQLite, Riverpod, Universal Sentence Encoder.

### 3. AR Word Search — Real-Time Classical Computer Vision

[Source code](https://github.com/Humamdaa/ar-wordsearch-cv)

A desktop computer-vision application that detects printed word-search grids from a webcam, video, or still images, recognizes English and Arabic letters, solves target words, and projects the found paths back onto the original view as augmented-reality overlays.

- **Computer vision pipeline:** Image preprocessing, quadrilateral grid detection, perspective rectification using homography, cell segmentation, and glyph normalization.
- **Recognition:** Classical OpenCV/NumPy template matching for English A–Z and Arabic letters, including Arabic dot-feature analysis.
- **Real-time processing:** Feature tracking with Lucas–Kanade optical flow, RANSAC-based motion estimation, and temporal evidence aggregation across frames.
- **Search algorithms:** Eight-direction straight-line search and trie-pruned depth-first search for free paths that can turn between neighboring cells.
- **Validation:** Includes synthetic and photographed test cases, recognition benchmarks, and a from-scratch NumPy implementation validated against OpenCV. Recorded offline validation is documented in the repository; live camera validation remains an ongoing check.
- **Stack:** Python, OpenCV, NumPy, classical computer vision, image processing, homography, template matching, optical flow, DFS, and trie-based search.

*This project demonstrates practical computer vision and algorithm engineering without relying on a deep-learning recognition model.*

### 4. Scalable E-Commerce Backend — Performance Engineering

[Team repository](https://github.com/fouaddalloul1/ecommerce)

A Laravel backend engineering project focused on correctness and behavior under concurrent workloads.

- **My contribution:** Implemented **7 of 10 non-functional requirements**.
- **Engineering highlights:** Redis caching, asynchronous queues, distributed locking, race-condition handling, cache-stampede protection, modular service/repository architecture, and weighted Nginx load balancing.
- **Deployment topology:** Three application servers behind Nginx.
- **Load testing:** k6 scenarios targeting **100 concurrent users**.
- **Stack:** Laravel 12, PHP, MySQL, Redis, Nginx, Apache, Laravel Queues, Sanctum, k6.

The repository documents local test results and observed bottlenecks; I avoid presenting unverified throughput or percentage improvements as production performance claims.

### 5. Medical Conferences & CPD Management Platform

Professional volunteer project · Ministry of Health

A platform supporting medical conferences and continuing professional development workflows.

- **My role:** Full-Stack Developer (Volunteer).
- **Engineering work:** REST APIs, physician registration and eligibility rules, dynamic registration forms, role-based access control, CPD points, participation tracking, frontend/backend integration, and certificate workflows.
- **Stack:** NestJS, TypeScript, React, Prisma, PostgreSQL.

*This is an organizational project. Its private source code is not linked or published here.*

### 6. Halaqat — Quran Study Circle Management

[Mobile/platform repository](https://github.com/Humamdaa/halaqat-platform) · [Registration portal](https://github.com/Humamdaa/halaqat-join)

An integrated multi-role system for managing study circles and student progress, combining a Flutter application with a React enrollment portal.

- **Engineering highlights:** Supervisor, teacher, and student workflows; authentication and authorization; PostgreSQL Row-Level Security; attendance and memorization tracking; performance scoring and rankings; audited point adjustments; migrations; and invitation-based enrollment.
- **Stack:** Flutter, Dart, Supabase, PostgreSQL, React.

### Additional Projects

| Project | Engineering focus | Technologies |
|---|---|---|
| [Field Operations Service](https://github.com/Humamdaa/field-ops-service) | Service requests, technician assignment rules, validation, filtering, and API documentation | Node.js, Express, MongoDB, Mongoose, Zod, Docker |
| [Smart Flower Exhibition Planner](https://github.com/Humamdaa/Smart-Flower-Exhibition-Planner) | Rule-based expert system, A* search, heuristic planning, and optimization | Python, Experta, A* |
| [Book Explorer](https://github.com/Humamdaa/book-explorer) | Flutter app with REST integration, local SQLite persistence, and CI | Flutter, Dart, SQLite, GitHub Actions |
| [Alameen Automation](https://github.com/Humamdaa/alameen-pywinauto-automation) | Windows desktop workflow automation for ERP operations | Python, Pywinauto |
| [Managing Things](https://github.com/Humamdaa/managing-things-Back) | Task-management backend and React frontend | NestJS, Prisma, MySQL, React |

## Technical Expertise

I organize my skills around engineering problems and systems. Technologies listed here reflect a mix of professional use, project implementation, and ongoing development—not a claim of equal proficiency in every tool.

| Domain | Technologies and practices |
|---|---|
| **Backend Engineering** | TypeScript, JavaScript, Node.js, NestJS, Express, PHP, Laravel, Python, FastAPI; REST APIs, WebSockets, authentication, authorization, RBAC, validation, service-layer design |
| **Architecture & Distributed Systems** | Modular monoliths, SOLID, design patterns, service/repository patterns, background processing, queues, idempotency, transactional workflows; continued study of microservices, event-driven architecture, Kafka, and transactional outbox |
| **Database & Performance** | PostgreSQL, MySQL, MongoDB, Redis, SQLite, Supabase; Prisma, Sequelize, TypeORM, Eloquent; relational modeling, ACID transactions, indexing, query optimization, caching, concurrency control, distributed locking, load balancing, k6 |
| **Applied AI & Machine Learning** | Python, machine learning, deep learning, NLP, computer vision, TensorFlow, TensorFlow Lite, embeddings, semantic search, on-device inference, model integration, expert systems, heuristic search |
| **Frontend & Mobile** | React, Flutter, Dart, Riverpod, Tailwind CSS, API integration |
| **DevOps & Quality** | Docker, Docker Compose, Linux, Nginx, Apache, Git, GitHub Actions, CI/CD, Jest, Vitest, PHPUnit, Postman, Swagger/OpenAPI, unit/integration/E2E testing |
| **Automation** | n8n, Selenium, Pywinauto, Python scripting, workflow automation |

**Developing areas:** LLM application patterns, retrieval-augmented generation (RAG), and deeper ML tooling. I keep these separate from capabilities demonstrated in completed projects.

## Professional Experience

### Full-Stack Developer (Volunteer) — Ministry of Health
**November 2026 – Present** · NestJS, TypeScript, React, Prisma, PostgreSQL

Contributing to a medical conferences and CPD management platform, including REST APIs, physician eligibility and registration workflows, dynamic forms, role-based access, participation tracking, CPD points, certificate workflows, and frontend/backend integration.

### Full-Stack Developer — Ceybra
**June 2025 – December 2025** · Laravel 12, PHP, MySQL, React

Developed REST APIs across six ERP and education-management domains, including classes, weekly schedules, news, exams, teachers, and teaching-time workflows. Worked on Eloquent query optimization, schema improvements, role-aware validation, business logic, and React API integration within a three-developer team using Git branches, pull requests, and code reviews.

### Backend Developer — Point Company
**March 2025 – May 2025** · Laravel, PHP, MySQL

Progressed from Backend Developer Intern and developed APIs for two Laravel applications: Zaker exam preparation and institute/student management. Worked with authentication, validation, API resources, services and repositories, query optimization, Laravel Telescope, eager loading, indexing, N+1 prevention, API testing, and frontend integration.

### Independent Laravel Developer — Freelance / Project-Based
**2024 – Present**

Delivered project-based backend enhancements involving database operations, validation, and business logic.

## Education, Training & Recognition

- **B.Sc. Information Technology Engineering — Artificial Intelligence**, Damascus University · Expected 2027.
- **SANAD — Backend and Database Development:** Completed the backend training program and multidisciplinary bootcamp in 2026. Training covered backend engineering, database design, software architecture, scalability, concurrency, distributed systems, event-driven architecture, Apache Kafka, microservices, and CI/CD. Final collaborative bootcamp project: Kart Nard.
- **Natural Language Processing Training** — Syrian Association for AI & Entrepreneurship · February–May 2026.
- **Bronze Medal** — World Robot Olympiad (WRO).

## Current Engineering Interests

- Designing reliable backend systems with clear domain boundaries and strong data consistency.
- Distributed systems, event-driven workflows, concurrency, and resilient background processing.
- Practical AI: computer vision, semantic retrieval, NLP, and privacy-conscious on-device inference.
- Improving software quality through automated testing, observability, and performance measurement.

## GitHub Activity

Explore my repositories and pinned projects for implementation details, code, and project documentation. GitHub language statistics reflect repository composition, not engineering proficiency.

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Humamdaa&show_icons=true&hide_border=true&rank_icon=github&theme=transparent" alt="Humam Daas GitHub contribution and repository statistics" height="165" />
</p>

## Contact

- **Portfolio:** [humam-portfolio-flax.vercel.app](https://humam-portfolio-flax.vercel.app/)
- **LinkedIn:** [Humam Daas](https://www.linkedin.com/in/humam-daas-3a41b127a/)
- **Email:** [homamdaas11@gmail.com](mailto:homamdaas11@gmail.com)
- **GitHub:** [@Humamdaa](https://github.com/Humamdaa)

---

<p align="center">
  <sub>Engineering dependable software, from data models and APIs to intelligent applications.</sub>
</p>
