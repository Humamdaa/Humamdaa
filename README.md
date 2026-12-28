<p align="center">
  <img src="assets/hero.svg" alt="Humam Daas — Software Engineer, Backend and Full-Stack Developer, and AI Engineer." width="100%" />
</p>

<h1 align="center">Humam Daas</h1>
<h3 align="center">Software Engineer | Backend & Full-Stack Developer | AI Engineer</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/humam-daas-3a41b127a/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect with Humam Daas on LinkedIn" /></a>
  <a href="mailto:homamdaas11@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Humam Daas" /></a>
  <a href="https://humam-portfolio-flax.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Visit-168B86?style=for-the-badge&logo=vercel&logoColor=white" alt="Visit portfolio" /></a>
</p>

## Navigation

- [About Me](#about-me)
- [Featured Projects](#featured-projects)
- [Technical Skills](#technical-skills)
- [Professional Experience](#professional-experience)
- [Education, Training & Recognition](#education-training--recognition)
- [Current Engineering Interests](#current-engineering-interests)
- [GitHub Activity](#github-activity)
- [Contact](#contact)

## About Me

I'm a **Software Engineer and Information Technology Engineering student at Damascus University**, specializing in Artificial Intelligence, with professional experience in backend and full-stack development and practical project work across AI, machine learning, computer vision, and data analysis.

I build database-driven applications and backend systems, design APIs and business workflows, and integrate intelligent capabilities into real products. My interests include scalable software architecture, performance and data consistency, applied machine learning, visual understanding, and data-informed problem-solving.

- **Professional focus:** Backend engineering, full-stack applications, and applied AI.
- **Education:** B.Sc. in Information Technology Engineering — Artificial Intelligence specialization; expected 2027.
- **Location:** Damascus, Syria.
- **Engineering approach:** Build maintainable systems, validate behavior, and connect technical decisions to real product needs.

> Building reliable systems. Engineering intelligent solutions.

## Featured Projects

### 1. PixMind (SmartStudio) — Offline-First AI Photo Gallery

[Flutter application](https://github.com/Humamdaa/SmartStudio) · [Text embedding backend](https://github.com/Humamdaa/SmartStudio-Text-Embedding-Backend)

An AI-powered mobile gallery that brings intelligent photo discovery and organization onto the device, with privacy-conscious, offline-first visual search.

- **Computer vision:** Object detection, OCR, face detection and person-based organization.
- **Visual retrieval:** EfficientNetB0 image features are projected into normalized 256-dimensional embeddings stored locally in SQLite for similarity search.
- **Semantic search:** A companion FastAPI service uses Universal Sentence Encoder v4 and a trained projection model to map text queries into the shared 256-dimensional image-search space. The service receives text queries, not personal photos.
- **On-device models:** TensorFlow Lite / LiteRT, EfficientNetB0, YOLO, and MobileFaceNet.
- **Stack:** Flutter, Dart, Python, FastAPI, TensorFlow Lite, SQLite, Riverpod, Universal Sentence Encoder.

### 2. AR Word Search — Real-Time Classical Computer Vision

[Source code](https://github.com/Humamdaa/ar-wordsearch-cv)

A desktop application that detects printed word-search grids from a webcam, video, or still images, recognizes English and Arabic letters, solves target words, and projects detected paths back onto the original view.

- **Vision pipeline:** Image preprocessing, quadrilateral grid detection, perspective correction with homography, cell segmentation, and glyph normalization.
- **Recognition:** OpenCV/NumPy template matching for English and Arabic letters, including Arabic detached-dot analysis.
- **Live processing:** Forward/backward Lucas–Kanade optical flow, RANSAC motion estimation, periodic redetection, and evidence aggregation across frames.
- **Algorithms:** Eight-direction straight-line search and trie-pruned free-path search.
- **Engineering detail:** Includes a from-scratch NumPy validation path compared against OpenCV implementations.
- **Stack:** Python, OpenCV, NumPy, image processing, homography, template matching, optical flow, DFS, and trie-based search.

### 3. Kart Nard — Board Game Rental & E-Commerce Platform

[Backend repository](https://github.com/Humamdaa/kart-nard-backend) · [Original team repository](https://github.com/Aya-Husien/kart-nard) · [Live platform](https://kartnard.aishat.duckdns.org/)

A collaborative bootcamp project for board-game rentals and purchases. The backend follows a **modular monolith** architecture with domain-focused modules and transactional workflows.

- **My engineering focus:** Backend implementation, architecture, data modeling, business rules, and integration.
- **Engineering highlights:** Inventory and rental availability, transactional operations, concurrency control and database locking, Redis caching, BullMQ background jobs, scheduled processing, recovery flows, automated testing, and CI/CD.
- **AI integration:** A Gemini-powered assistant that invokes controlled backend functions.
- **Stack:** NestJS, TypeScript, PostgreSQL, Sequelize, Redis, BullMQ, Vitest, Swagger, GitHub Actions.

*Kart Nard is a modular monolith, not a microservices system. Collaborative product capabilities are distinguished from my backend contribution.*

### 4. Scalable E-Commerce Backend — Performance Engineering

[Team repository](https://github.com/fouaddalloul1/ecommerce)

A Laravel backend project focused on correctness and behavior under concurrent workloads.

- Implemented **7 of 10 non-functional requirements**.
- Redis caching, asynchronous queues, distributed locking, race-condition handling, and cache-stampede protection.
- Modular service/repository architecture and weighted Nginx load balancing across three application servers.
- Load testing with k6 scenarios targeting **100 concurrent users**.
- **Stack:** Laravel 12, PHP, MySQL, Redis, Nginx, Apache, Laravel Queues, Sanctum, k6.

### 5. Neural Network Framework from Scratch

[Repository](https://github.com/Humamdaa/nn-framework-scratch)

An educational neural-network framework implemented from scratch to understand the mechanics behind deep-learning libraries.

- Dense layers, activation and loss functions, forward propagation, backpropagation, and training loops.
- SGD, AdaGrad, and Adam optimizers.
- Batch normalization, dropout, hyperparameter tuning, and training/testing accuracy tracking.

### 6. Halaqat — Quran Study Circle Management

[Mobile/platform repository](https://github.com/Humamdaa/halaqat-platform) · [Registration portal](https://github.com/Humamdaa/halaqat-join)

An integrated multi-role platform combining a Flutter application with a React enrollment portal.

- Supervisor, teacher, and student workflows; authentication and authorization.
- PostgreSQL Row-Level Security, attendance and memorization tracking, scoring and rankings, audited point adjustments, migrations, and invitation-based enrollment.
- **Stack:** Flutter, Dart, Supabase, PostgreSQL, React.

### 7. Medical Conferences & CPD Management Platform

Professional volunteer project · Ministry of Health

A platform supporting medical conferences and continuing professional development workflows.

- **My role:** Full-Stack Developer (Volunteer).
- REST APIs, physician registration and eligibility rules, dynamic forms, role-based access control, participation tracking, CPD points, certificate workflows, and frontend/backend integration.
- **Stack:** NestJS, TypeScript, React, Prisma, PostgreSQL.

*This is an organizational project; its private source code is not linked or published here.*

### Additional Projects

| Project | Focus | Repository |
|---|---|---|
| Field Operations Service | Service requests, technician assignment workflows, validation, filtering, and API documentation | [Repository](https://github.com/Humamdaa/field-ops-service) |
| Smart Flower Exhibition Planner | Rule-based expert system, A* search, heuristic planning, and optimization | [Repository](https://github.com/Humamdaa/Smart-Flower-Exhibition-Planner) |
| Book Explorer | Flutter app, REST integration, and local SQLite persistence | [Repository](https://github.com/Humamdaa/book-explorer) |
| Alameen Automation | Windows desktop workflow automation | [Repository](https://github.com/Humamdaa/alameen-pywinauto-automation) |
| Managing Things | Task-management backend and React frontend | [Backend](https://github.com/Humamdaa/managing-things-Back) · [Frontend](https://github.com/Humamdaa/managing-things-Front) |

## Technical Skills

My skills span three connected engineering domains. Badges identify tools, technologies, and methods used in projects, professional work, or documented training; they do not imply identical proficiency across every item.

### 💻 Software Engineering

**Programming Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Solidity](https://img.shields.io/badge/Solidity-363636?style=for-the-badge&logo=solidity&logoColor=white)

**Backend Development & APIs**

![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white) ![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge&logo=express&logoColor=white) ![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![REST APIs](https://img.shields.io/badge/REST%20APIs-2563EB?style=for-the-badge) ![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-111827?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

**Frontend & Mobile Development**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![Redux](https://img.shields.io/badge/Redux-764ABC?style=for-the-badge&logo=redux&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white) ![Livewire](https://img.shields.io/badge/Livewire-4E56A6?style=for-the-badge&logo=livewire&logoColor=white) ![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white) ![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white) ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white) ![Riverpod](https://img.shields.io/badge/Riverpod-168AAD?style=for-the-badge) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**Databases & Caching**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-D82C20?style=for-the-badge&logo=redis&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=black) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white) ![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?style=for-the-badge&logo=sequelize&logoColor=white) ![Eloquent ORM](https://img.shields.io/badge/Eloquent%20ORM-F05340?style=for-the-badge&logo=laravel&logoColor=white)

**Architecture & Engineering**

![Modular Monolith](https://img.shields.io/badge/Modular%20Monolith-334155?style=for-the-badge) ![Microservices](https://img.shields.io/badge/Microservices-334155?style=for-the-badge) ![Event-Driven Architecture](https://img.shields.io/badge/Event--Driven%20Architecture-334155?style=for-the-badge) ![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white) ![Object-Oriented Programming](https://img.shields.io/badge/Object--Oriented%20Programming-334155?style=for-the-badge) ![SOLID Principles](https://img.shields.io/badge/SOLID%20Principles-334155?style=for-the-badge) ![Design Patterns](https://img.shields.io/badge/Design%20Patterns-334155?style=for-the-badge) ![Service Repository Pattern](https://img.shields.io/badge/Service%20Repository%20Pattern-334155?style=for-the-badge) ![Concurrency Control](https://img.shields.io/badge/Concurrency%20Control-334155?style=for-the-badge) ![Distributed Locking](https://img.shields.io/badge/Distributed%20Locking-334155?style=for-the-badge)

**Development Tools, DevOps & Testing**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white) ![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white) ![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white) ![PHPUnit](https://img.shields.io/badge/PHPUnit-366488?style=for-the-badge&logo=php&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white) ![Apache](https://img.shields.io/badge/Apache-D22128?style=for-the-badge&logo=apache&logoColor=white) ![Swagger / OpenAPI](https://img.shields.io/badge/Swagger%20%2F%20OpenAPI-85EA2D?style=for-the-badge&logo=swagger&logoColor=black) ![k6](https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white) ![CI/CD](https://img.shields.io/badge/CI%2FCD-2563EB?style=for-the-badge) ![OpenGL](https://img.shields.io/badge/OpenGL-FFFFFF?style=for-the-badge&logo=opengl&logoColor=black)


### 🧠 Artificial Intelligence

AI is a core part of my technical profile, demonstrated through mobile AI integration, computer-vision pipelines, semantic retrieval, and neural-network implementation.

**Core Artificial Intelligence**

![Artificial Intelligence](https://img.shields.io/badge/Artificial%20Intelligence-7C3AED?style=for-the-badge) ![Machine Learning](https://img.shields.io/badge/Machine%20Learning-2563EB?style=for-the-badge) ![Deep Learning](https://img.shields.io/badge/Deep%20Learning-6D28D9?style=for-the-badge) ![Neural Networks](https://img.shields.io/badge/Neural%20Networks-6D28D9?style=for-the-badge) ![CNNs](https://img.shields.io/badge/CNNs-6D28D9?style=for-the-badge) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

**Computer Vision & Image Processing**

![Computer Vision](https://img.shields.io/badge/Computer%20Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white) ![Image Processing](https://img.shields.io/badge/Image%20Processing-0F766E?style=for-the-badge) ![Image Filtering](https://img.shields.io/badge/Image%20Filtering-0F766E?style=for-the-badge) ![Image Segmentation](https://img.shields.io/badge/Image%20Segmentation-0F766E?style=for-the-badge) ![Feature Extraction](https://img.shields.io/badge/Feature%20Extraction-0F766E?style=for-the-badge) ![Object Detection](https://img.shields.io/badge/Object%20Detection-0F766E?style=for-the-badge) ![Optical Flow](https://img.shields.io/badge/Optical%20Flow-0F766E?style=for-the-badge) ![Homography](https://img.shields.io/badge/Homography-0F766E?style=for-the-badge) ![Template Matching](https://img.shields.io/badge/Template%20Matching-0F766E?style=for-the-badge) ![Real-Time Video Processing](https://img.shields.io/badge/Real--Time%20Video%20Processing-0F766E?style=for-the-badge) ![Optical Character Recognition OCR](https://img.shields.io/badge/Optical%20Character%20Recognition%20OCR-0F766E?style=for-the-badge)

**Deep Learning Models & On-Device AI**

![TensorFlow Lite](https://img.shields.io/badge/TensorFlow%20Lite-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white) ![EfficientNetB0](https://img.shields.io/badge/EfficientNetB0-FF6F00?style=for-the-badge) ![YOLO](https://img.shields.io/badge/YOLO-00FFFF?style=for-the-badge) ![MobileFaceNet](https://img.shields.io/badge/MobileFaceNet-FF6F00?style=for-the-badge) ![Model Inference](https://img.shields.io/badge/Model%20Inference-6D28D9?style=for-the-badge) ![On-Device AI](https://img.shields.io/badge/On--Device%20AI-6D28D9?style=for-the-badge)

**NLP, Embeddings & Local LLMs**

![Natural Language Processing](https://img.shields.io/badge/Natural%20Language%20Processing-2563EB?style=for-the-badge) ![Large Language Models LLMs](https://img.shields.io/badge/Large%20Language%20Models%20LLMs-7C3AED?style=for-the-badge) ![Transformers](https://img.shields.io/badge/Transformers-7C3AED?style=for-the-badge) ![Text Embeddings](https://img.shields.io/badge/Text%20Embeddings-7C3AED?style=for-the-badge) ![Semantic Search](https://img.shields.io/badge/Semantic%20Search-7C3AED?style=for-the-badge) ![Universal Sentence Encoder](https://img.shields.io/badge/Universal%20Sentence%20Encoder-4285F4?style=for-the-badge) ![LFM3](https://img.shields.io/badge/LFM3-7C3AED?style=for-the-badge) ![Local LLM Inference](https://img.shields.io/badge/Local%20LLM%20Inference-7C3AED?style=for-the-badge) ![LoRA Adapter Integration](https://img.shields.io/badge/LoRA%20Adapter%20Integration-7C3AED?style=for-the-badge)

**AI Foundations & Algorithms**

![Expert Systems](https://img.shields.io/badge/Expert%20Systems-2563EB?style=for-the-badge) ![Heuristic Search](https://img.shields.io/badge/Heuristic%20Search-2563EB?style=for-the-badge) ![A* Search](https://img.shields.io/badge/A*%20Search-2563EB?style=for-the-badge) ![DFS](https://img.shields.io/badge/DFS-2563EB?style=for-the-badge) ![Backpropagation](https://img.shields.io/badge/Backpropagation-2563EB?style=for-the-badge) ![Optimization Algorithms](https://img.shields.io/badge/Optimization%20Algorithms-2563EB?style=for-the-badge)


*LLM note: My local-model work includes LFM3 inference and LoRA adapter integration. This describes integrating and using an adapter, not training a foundation model from scratch. I have not listed PEFT, Hugging Face tooling, or model fine-tuning as verified hands-on skills here because I could not confirm them from the accessible project files.*

### 📊 Data Analysis

**Data Processing & Analysis**

![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge) ![Data Cleaning](https://img.shields.io/badge/Data%20Cleaning-0F766E?style=for-the-badge) ![Data Preprocessing](https://img.shields.io/badge/Data%20Preprocessing-0F766E?style=for-the-badge) ![Exploratory Data Analysis EDA](https://img.shields.io/badge/Exploratory%20Data%20Analysis%20EDA-0F766E?style=for-the-badge) ![Statistical Analysis](https://img.shields.io/badge/Statistical%20Analysis-0F766E?style=for-the-badge)

**Data Visualization & Reporting**

![Matplotlib](https://img.shields.io/badge/Matplotlib-FFFFFF?style=for-the-badge&logo=matplotlib&logoColor=black) ![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white) ![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge) ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black) ![Data Visualization](https://img.shields.io/badge/Data%20Visualization-0F766E?style=for-the-badge) ![KPI Reporting](https://img.shields.io/badge/KPI%20Reporting-0F766E?style=for-the-badge)

**Development & Analysis Environment**

![Jupyter Notebook](https://img.shields.io/badge/Jupyter%20Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)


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

- Reliable backend systems, domain modeling, and data consistency.
- Distributed systems, event-driven workflows, concurrency, and resilient background processing.
- Practical AI: computer vision, semantic retrieval, NLP, and privacy-conscious on-device inference.
- Data analysis, KPI reporting, and evidence-based decision-making.

## GitHub Activity

GitHub activity and language cards are snapshots of public repository activity—not measures of professional proficiency.

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Humamdaa&show_icons=true&hide_border=true&rank_icon=github&theme=transparent" alt="GitHub repository and contribution statistics" height="165" />
  <img src="https://nirzak-streak-stats.vercel.app/?user=Humamdaa&hide_border=true&theme=transparent" alt="GitHub contribution streak" height="165" />
</p>
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Humamdaa&layout=compact&hide_border=true&theme=transparent" alt="Most-used languages across public repositories; not a measure of skill level" height="165" />
</p>

## Contact

- **Portfolio:** [humam-portfolio-flax.vercel.app](https://humam-portfolio-flax.vercel.app/)
- **LinkedIn:** [Humam Daas](https://www.linkedin.com/in/humam-daas-3a41b127a/)
- **Email:** [homamdaas11@gmail.com](mailto:homamdaas11@gmail.com)
- **GitHub:** [@Humamdaa](https://github.com/Humamdaa)

---

<p align="center">
  <sub>Engineering dependable software and intelligent applications.</sub>
</p>
