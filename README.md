## Hi, I'm Mujtaba

Backend-focused full-stack developer working in **Go**, **Node.js / TypeScript**, **PostgreSQL** and **Vue**, based in Karbala, Iraq (UTC+3).

- Sole developer of a production Go + PostgreSQL system used by **300+ employees**: real-time messaging, calls, notifications and resource management, with tables of millions of rows.
- Most of my work is on authentication, authorization, transactional logic and integration testing.
- I also build RAG backends that answer only from your own data and say so when they don't know.
- Open to **part-time remote contract work** (5–10 h/week).

### Featured projects

**[ticketing-api](https://github.com/mujtaba91/ticketing-api)** · Go, chi, pgx, PostgreSQL, Docker
Event booking API where a seat can never be sold twice: 50 concurrent bookings on 10 seats, exactly 10 succeed (and the test fails when the lock is removed). Rotating refresh tokens that revoke every session on reuse, organization-scoped roles, keyset pagination, testcontainers + GitHub Actions CI.

**[docs-qa-api](https://github.com/mujtaba91/docs-qa-api)** · TypeScript, Fastify, PostgreSQL + pgvector, Gemini
RAG API that answers only from the user's own documents and cites the chunks it used. When the answer isn't there it returns "not found" without calling the model. Users are isolated in SQL, the AI sits behind interfaces with fakes so CI needs no API key, and evals run against the real model.

**[approvals-api](https://github.com/mujtaba91/approvals-api)** · C#, ASP.NET Core 10, EF Core, SQL Server, Docker
Request approval API (employee → manager → admin) where no step can be skipped and every change is saved together with its audit entry. Optimistic concurrency returns 409 when two people act at once, managers reach only their own department, and requests you can't see return 404. Testcontainers + GitHub Actions CI.

**[Hackathon](https://github.com/mujtaba91/Hackathon)** · C#, ASP.NET Core, PostgreSQL
Social networking API for developers, built in one week with an international remote team: skills, connections, chat rooms and Gemini-powered project suggestions.

### What I work with

| | |
|---|---|
| **Backend** | Go (chi, pgx, squirrel), Node.js (Fastify, Zod), C# (ASP.NET Core, EF Core), REST, JWT, RBAC, WebSockets |
| **Data** | PostgreSQL, SQL Server, pgvector, golang-migrate, transactions, row-level locking and optimistic concurrency |
| **AI** | RAG, embeddings, Gemini API, evals |
| **Testing & DevOps** | testcontainers, Vitest, xUnit, Go race detector, Docker, GitHub Actions, Swagger/OpenAPI |
| **Frontend** | Vue 3, TypeScript |
| **Also** | React, Firebase Cloud Messaging, LiveKit, Flutter |

### How I work

- Write down the one rule the system must never break, then prove it with a test that fails without the fix.
- Explain design decisions and trade-offs in the README, including what I left out on purpose.
- Keep it boring: one database when one is enough, no framework where a function will do.

### Contact

[LinkedIn](https://www.linkedin.com/in/mujtaba-hamoud) · mujtabahamoud1@gmail.com
