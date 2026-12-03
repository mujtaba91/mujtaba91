## Hi, I'm Mujtaba 👋

Backend developer. I build APIs in **Go** and **TypeScript** on **PostgreSQL**, and I care most about the parts that break under load: concurrency, auth and data isolation, plus wiring LLMs into backends without letting them make things up.

### Featured projects

**[ticketing-api](https://github.com/mujtaba91/ticketing-api)** · Go, PostgreSQL, Docker
Event booking API where a seat can never be sold twice: 50 concurrent bookings on 10 seats, exactly 10 succeed. Refresh-token rotation with reuse detection, keyset pagination, Swagger generated from the handlers, integration tests on a real Postgres in CI.

**[docs-qa-api](https://github.com/mujtaba91/docs-qa-api)** · TypeScript, Fastify, pgvector, Gemini
RAG API that answers only from your own documents and cites its sources. When the answer isn't there it says "not found" without calling the model. Users are isolated in SQL, and evals check retrieval against the real model.

**[Hackathon](https://github.com/mujtaba91/Hackathon)** · C#, ASP.NET Core, PostgreSQL
Hackathon project: a developer matchmaking API with skills, connections, chat rooms and Gemini-powered project suggestions for a user or a team.

### Stack

Go · TypeScript / Node.js · C# / .NET · PostgreSQL · pgvector · Docker · GitHub Actions · Testcontainers

### How I work

- Write down the one rule the system must never break, then prove it with a test.
- Explain design decisions and trade-offs in the README, including what I left out on purpose.
- Keep it boring: one database when one is enough, no framework where a function will do.
