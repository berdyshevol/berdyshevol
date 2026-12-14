## Oleg Berdyshev

I turn AI-generated (vibe-coded) prototypes into [production-ready systems](#-what-i-do-ai-prototype--production).
I build with [software factories](#-how-i-use-ai-now-software-factories): AI agents write the code; independent validators decide what is accepted.

Full-stack software engineer with 8 years of experience. Graduate student (MS in Information Systems) at Baylor University.

<br />

# 🚀 What I do: AI prototype → production

A prototype built with an AI coding tool shows the idea, but it is rarely ready for real users. I take
vibe-coded MVPs and make them production-ready:

- **Architecture:** clean, modular structure instead of one tangle of generated code.
- **Security:** auth, RBAC and row-level security, secrets kept on the server.
- **Data:** a real data model on PostgreSQL (Supabase, Neon, AWS RDS).
- **Quality:** automated tests and CI/CD, so changes stop breaking what already works.
- **Operations:** deploys on Vercel, Render, Fly, Railway or AWS, with observability.

I do this work with the same software factories described below: agents write the code, independent validators decide
whether it ships.

<br />

# 🏭 How I use AI now: software factories

*I engineer the builder; the builder builds the system.*

I build software factories: a factory is a builder for information systems, and I design it with established software
engineering practice. Requirements and user stories are written down, the architecture is layered and enforced by
tests, and every change must pass executable acceptance scenarios, CI gates and code review before it is accepted.
Design and the final walk-through stay with a person.

- **Validators of two kinds.**
  1. **Deterministic:** types, lint, unit and behaviour tests, architecture tests, executable acceptance scenarios.
  2. **Non-deterministic:** AI review of architecture, code and security, checked against the ADRs.
- **Three feedback loops.**
  1. **Development** (before the pull request): ticket → spec update → plan → tests and code → validators.
  2. **Review** (on the pull request): AI review in the factory and again in GitHub Actions; fixes go into the same
     pull request, at most 3 rounds, then a person decides.
  3. **Operations** (after deploy): walks of the deployed system and AI walks of user scenarios; every defect becomes a
     new ticket.
- **The factory is engineering.** A systematic defect in the system changes the factory that produced it, not only the
  code. A rule that failed as a sentence in a prompt becomes a check that fails the build.

### Where I have used it

| | Version 1: booking and membership platform for a private club (private, in production) | Version 2: [**CareerBridge**](https://github.com/berdyshevol/careerbridge-csi5324) (Baylor graduate SE course, 5-person team, public) |
|---|---|---|
| Stack | TypeScript, Next.js App Router, PostgreSQL, clean architecture in 8 domain modules | Spring Boot 4, Next.js, PostgreSQL |
| Size | 46-table data model, ~73,000 lines of production code, ~213,000 lines of tests | 77 Gherkin acceptance scenarios traced to use cases, one Playwright driver, the real stack |
| Key validators | Boundary (architecture) tests + dependency-cruiser, behaviour tests written from user stories before the code, four review agents that may not fix | ArchUnit layer rules, acceptance tests, a Claude reviewer in CI that checks every pull request against the spec and all ADRs |

[How the CareerBridge factory works →](https://github.com/berdyshevol/careerbridge-csi5324#how-it-was-built)

**Tools:** Claude Code (custom skills, sub-agents, worktrees), MCP, GitHub Actions, Playwright.

<br />

# 💻 Tech Stack:

## Backend:

![Node.js](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![NestJS](https://img.shields.io/badge/nestjs-%23E0234E.svg?style=for-the-badge&logo=nestjs&logoColor=white)
![Express](https://img.shields.io/badge/express-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB)
![Ruby on Rails](https://img.shields.io/badge/rails-%23CC0000.svg?style=for-the-badge&logo=ruby-on-rails&logoColor=white)
![Ruby](https://img.shields.io/badge/ruby-%23CC342D.svg?style=for-the-badge&logo=ruby&logoColor=white)
![Sidekiq](https://img.shields.io/badge/sidekiq-B1003E?style=for-the-badge&logo=sidekiq&logoColor=white)<br />
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Django](https://img.shields.io/badge/django-%23092E20.svg?style=for-the-badge&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/spring_boot-%236DB33F.svg?style=for-the-badge&logo=springboot&logoColor=white)<br />
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![GraphQL](https://img.shields.io/badge/-GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white)
![Hasura](https://img.shields.io/badge/hasura-1EB4D4?style=for-the-badge&logo=hasura&logoColor=white)
![REST](https://img.shields.io/badge/REST_API-02569B?style=for-the-badge)
![OAuth](https://img.shields.io/badge/OAuth_2.0_%2F_JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

## Frontend:

![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Next.js](https://img.shields.io/badge/next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![Redux](https://img.shields.io/badge/redux-%23593d88.svg?style=for-the-badge&logo=redux&logoColor=white)
![React Query](https://img.shields.io/badge/-React_Query-FF4154?style=for-the-badge&logo=react%20query&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)

## Database:

![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Neon](https://img.shields.io/badge/Neon-00E599?style=for-the-badge&logo=neon&logoColor=black)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white)<br />
![Drizzle](https://img.shields.io/badge/drizzle-C5F74F?style=for-the-badge&logo=drizzle&logoColor=black)
![TypeORM](https://img.shields.io/badge/TypeORM-FE0803?style=for-the-badge&logo=typeorm&logoColor=white)

## Clouds:

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logoColor=white)
![Vercel](https://img.shields.io/badge/vercel-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-131415?style=for-the-badge&logo=railway&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)
![Fly.io](https://img.shields.io/badge/Fly.io-7B3BE2?style=for-the-badge&logo=flydotio&logoColor=white)<br />
![Google Cloud](https://img.shields.io/badge/GoogleCloud-%234285F4.svg?style=for-the-badge&logo=google-cloud&logoColor=white)
![Heroku](https://img.shields.io/badge/heroku-%23430098.svg?style=for-the-badge&logoColor=white)
![Netlify](https://img.shields.io/badge/netlify-%23000000.svg?style=for-the-badge&logo=netlify&logoColor=%2300C7B7)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)

## AI:

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white)
![Anthropic API](https://img.shields.io/badge/Anthropic_API-191919?style=for-the-badge&logo=anthropic&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![LangChain](https://img.shields.io/badge/langchain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge)
