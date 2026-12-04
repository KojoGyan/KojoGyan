![Banner image](<./Gemini_Generated_Image_hgpbf7hgpbf7hgpb (1).png>)

# Robert Afful

Software developer and third-year IT student at KNUST, focused on backend engineering and AWS cloud, and exploring DevOps and AI infrastructure.

## Projects

### Stock Trend Predictor (group project, Group 21)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)

Predicts next-day price direction for 50 large-cap US stocks.
[ML pipeline](https://github.com/BIT268-group21/predictor_ML_model) · [Backend](https://github.com/BIT268-group21/predictorBackend)

- Trains logistic regression and random forest models per stock and sends predictions in a nightly batch
- **My work:** wrote ML pipeline code and the backend changes it needed, including batch prediction ingestion and token authentication
- **Deployment (sole AWS deployer):**
  - ML job: Docker image in ECR, running on Lambda, scheduled nightly with EventBridge Scheduler, secrets in Parameter Store
  - Backend: ECS Express Mode (Fargate) with RDS PostgreSQL
  - Debugged a live CORS and blue-green deployment issue

### TaskFlow: team task management API (private repository)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)

A REST API for managing tasks across team workspaces.

- JWT authentication with hashed refresh tokens, email verification and password reset
- Admin, manager and member roles per workspace
- Tasks, comments, notifications and activity logs
- Rate limiting, Zod validation and Vitest integration tests

### [Sproutly: Habit and Todo Tracker](https://github.com/KojoGyan/Habit-Tacker-App-Vanilla)

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white) ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)

A single-page app for tracking daily and weekly habits and todos.

- Streaks, scores and statistics charts
- Search, filtering and inline editing
- Light and dark themes, responsive layout
- Data stored in the browser with localStorage

### [Wiki Encyclopedia](https://github.com/KojoGyan/wiki) (CS50W course project)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)

A small Wikipedia-style site built with Django.

- Browse, create and edit Markdown entries
- Open a random entry

### [To-Do App](https://github.com/KojoGyan/To_Do_App)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

Add, edit, complete and delete tasks through a REST API. The link is the frontend; the Express and SQLite backend is in a private repository.

## Smaller projects and practice

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

- [Calculator](https://github.com/KojoGyan/calculator): chained operations and keyboard input, with state managed by `useReducer`
- [QR Code Generator](https://github.com/KojoGyan/qr-code-app): turns text into a downloadable QR code using the goQR API
- [NeetCode solutions](https://github.com/KojoGyan/neetcode-submissions): data structures and algorithms practice in Java

---

[LinkedIn](https://www.linkedin.com/in/kojogyan)
