# NestJS: From Fundamentals to Expert

**A practical, interview-ready guide to NestJS 11 — the framework, the architecture behind it, and the decisions you'll defend in a senior interview.**

> **Status — complete.** All 36 chapters and 7 appendices, 1,239 questions
> with answers (899 in the chapters, 340 in Appendix A), and 112 coding challenges with worked
> solutions.

---

## Who This Book Is For

You know JavaScript and you've built an HTTP API before — probably with Express, probably by wiring routes to handlers by hand. You've heard NestJS described as "Angular for the backend" and you're not sure whether that's a recommendation or a warning.

This book does not teach you what an HTTP verb is. It teaches you why NestJS resolves a provider the way it does, what actually runs between the request arriving and your controller method being called, why your `REQUEST`-scoped provider quietly made the whole call chain request-scoped, and how to test a module without booting the world. NestJS is a small amount of framework wrapped around a large amount of *convention* — and the convention is the part interviews probe.

## How to Use This Book

Four passes work well:

1. **Linear read** — Chapters 1–36 in order. Each builds on the last.
2. **Guided path** — [Appendix D](appendices/D-roadmap.md) stages the book with "you're ready to move on when you can…" checkpoints.
3. **Interview prep** — Chapters 7–15 are the core of any NestJS interview, then
   [Appendix A](appendices/A-interview-questions.md) and [B](appendices/B-coding-challenges.md).
4. **Reference** — [Appendix F](appendices/F-cheatsheet.md) (cheat sheet) and
   [G](appendices/G-glossary.md) (glossary) once you're working.

Every chapter follows the same shape:

- Learning objectives
- Explanations with runnable, commented code
- Common mistakes and best practices
- A real-world example
- 20–28 questions (MCQ, short answer, output prediction, debugging, coding, scenario)
- Chapter summary
- Practice exercises
- Mini project (where the topic supports one)

Type the code out. Reading a decorator and knowing what metadata it emits are different skills, and only one of them survives an interview.

---

## Table of Contents

Times are for reading the chapter, code included. Questions, exercises, and mini projects are extra.

### Part I — Foundations

| # | Chapter | Core Idea | Time |
|---|---------|-----------|------|
| 1 | [What NestJS Is and Why It Exists](chapters/01-what-nestjs-is.md) | The problem Express leaves you with | ~20 min |
| 2 | [TypeScript and Decorators for NestJS](chapters/02-typescript-decorators.md) | Metadata is the whole trick | ~30 min |
| 3 | [Your First Application](chapters/03-first-application.md) | CLI, bootstrap, project anatomy | ~30 min |
| 4 | [Modules](chapters/04-modules.md) | The unit of encapsulation | ~30 min |
| 5 | [Controllers and Routing](chapters/05-controllers-routing.md) | Turning HTTP into method calls | ~25 min |
| 6 | [Providers and Services](chapters/06-providers-services.md) | Where the business logic goes | ~25 min |

### Part II — Dependency Injection

| # | Chapter | Core Idea | Time |
|---|---------|-----------|------|
| 7 | [Dependency Injection Deep Dive](chapters/07-dependency-injection.md) | The IoC container, resolved step by step | ~25 min |
| 8 | [Custom Providers](chapters/08-custom-providers.md) | `useClass`, `useValue`, `useFactory`, tokens | ~30 min |
| 9 | [Provider Scopes and Lifecycle](chapters/09-scopes-lifecycle.md) | Singleton, request, transient, and hooks | ~25 min |

### Part III — The Request Pipeline

| # | Chapter | Core Idea | Time |
|---|---------|-----------|------|
| 10 | [The Request Lifecycle](chapters/10-request-lifecycle.md) | The exact order everything runs in | ~25 min |
| 11 | [Middleware](chapters/11-middleware.md) | The Express layer underneath | ~20 min |
| 12 | [Guards](chapters/12-guards.md) | Can this request proceed? | ~30 min |
| 13 | [Interceptors](chapters/13-interceptors.md) | Wrapping the handler, both directions | ~30 min |
| 14 | [Pipes and Validation](chapters/14-pipes-validation.md) | DTOs, `class-validator`, transformation | ~30 min |
| 15 | [Exception Filters](chapters/15-exception-filters.md) | Turning throws into responses | ~30 min |

### Part IV — Data

| # | Chapter | Core Idea | Time |
|---|---------|-----------|------|
| 16 | [Configuration and Environments](chapters/16-configuration.md) | `@nestjs/config`, schema validation | ~30 min |
| 17 | [Databases with TypeORM](chapters/17-typeorm.md) | Entities, repositories, relations | ~30 min |
| 18 | [Migrations, Transactions, and Queries](chapters/18-migrations-transactions.md) | Production data work | ~30 min |
| 19 | [Prisma, and Choosing an ORM](chapters/19-prisma-choosing-orm.md) | The honest comparison | ~25 min |
| 20 | [Caching](chapters/20-caching.md) | Cache manager, Redis, invalidation | ~30 min |

### Part V — Authentication and Security

| # | Chapter | Core Idea | Time |
|---|---------|-----------|------|
| 21 | [Authentication](chapters/21-authentication.md) | Passport, JWT, refresh rotation | ~30 min |
| 22 | [Authorization](chapters/22-authorization.md) | RBAC, ABAC, CASL | ~30 min |
| 23 | [Securing a NestJS API](chapters/23-security.md) | Helmet, CORS, rate limits, secrets | ~25 min |

### Part VI — Beyond REST

| # | Chapter | Core Idea | Time |
|---|---------|-----------|------|
| 24 | [GraphQL](chapters/24-graphql.md) | Code-first, resolvers, N+1 | ~30 min |
| 25 | [WebSockets and Gateways](chapters/25-websockets.md) | Real-time, rooms, auth | ~30 min |
| 26 | [Microservices and Transports](chapters/26-microservices.md) | Patterns, TCP, Redis, gRPC, Kafka | ~25 min |
| 27 | [Queues and Background Jobs](chapters/27-queues-jobs.md) | BullMQ, retries, idempotency | ~30 min |
| 28 | [CQRS and Event-Driven Design](chapters/28-cqrs-events.md) | Commands, queries, sagas | ~30 min |

### Part VII — Quality and Production

| # | Chapter | Core Idea | Time |
|---|---------|-----------|------|
| 29 | [Unit Testing](chapters/29-unit-testing.md) | `Test.createTestingModule`, doubles | ~25 min |
| 30 | [Integration and E2E Testing](chapters/30-e2e-testing.md) | Supertest, real databases | ~25 min |
| 31 | [File Uploads and Streaming](chapters/31-file-uploads-streaming.md) | Multipart, streams, `StreamableFile` | ~30 min |
| 32 | [Task Scheduling](chapters/32-task-scheduling.md) | Cron, intervals, and the multi-instance trap | ~30 min |
| 33 | [Logging and Observability](chapters/33-logging-observability.md) | Structured logs, tracing, health checks | ~30 min |
| 34 | [Performance and Scaling](chapters/34-performance-scaling.md) | Fastify, clustering, measuring | ~25 min |
| 35 | [Architecture Patterns](chapters/35-architecture-patterns.md) | Layered, hexagonal, monorepo, DDD | ~30 min |
| 36 | [NestJS 11 → 12 and the Ecosystem](chapters/36-nestjs-11-to-12.md) | Version reference and migration | ~30 min |

### Appendices

| # | Appendix | Contents |
|---|----------|----------|
| A | [Interview Questions](appendices/A-interview-questions.md) | By topic and level, each with a follow-up |
| B | [Coding Challenges](appendices/B-coding-challenges.md) | Worked solutions and common wrong answers |
| C | [Real-World Projects](appendices/C-projects.md) | Easy → expert, specs only |
| D | [The NestJS Roadmap](appendices/D-roadmap.md) | Staged plan, plus an interview sprint |
| E | [Best Practices Checklist](appendices/E-best-practices.md) | Reviewable items |
| F | [Cheat Sheet](appendices/F-cheatsheet.md) | Decorators, CLI, lifecycle, tables throughout |
| G | [Glossary](appendices/G-glossary.md) | Cross-referenced to chapters |

---

## Conventions

Code blocks are runnable unless marked otherwise. Output is shown as a trailing comment:

```ts
const doubled = [1, 2, 3].map((n) => n * 2);
console.log(doubled); // [2, 4, 6]
```

A file path labels the block whenever the file it belongs in is not obvious:

```ts
// src/users/users.controller.ts
@Controller('users')
export class UsersController {}
```

Warnings look like this:

> ⚠️ **Gotcha** — Injecting a `REQUEST`-scoped provider into a singleton silently promotes that
> singleton to request scope, and everything that depends on it too.

Interview-relevant points are flagged:

> 💼 **Interview** — "Walk me through what happens between the request arriving and your controller
> method running" is the single most common NestJS interview question.

Questions carry an inline type label and a collapsible answer, so you can self-test:

**1.** MCQ — Which runs first? a) pipe b) guard c) interceptor d) filter
<details><summary>Answer</summary>**b)** Guards run before interceptors, which run before pipes. Filters run last, and only on a throw.</details>

Wrong and right examples are marked `// ❌` and `// ✅`.

Shell commands are shown without a prompt character, so they can be copied directly:

```bash
nest generate resource users
```

---

## A Note on Environment

Everything here targets **NestJS 11** (11.2.x) on **Node.js 22 or 24 LTS** (Node 20 is the minimum, but it reached end-of-life in April 2026), with TypeScript 5.x and `experimentalDecorators` enabled — the default in a `nest new` project.

NestJS 12 shipped in August 2026, and it is a significant break: ESM-only official packages (CommonJS apps can still load them on Node 20.19+ or 22.12+), Standard Schema support in route decorators, and a default toolchain for new projects that swaps Jest for Vitest (in ESM projects), ESLint for oxlint, and webpack for Rspack. Nothing in Chapters 1–35 assumes it, and v11 still receives patch releases. [Chapter 36](chapters/36-nestjs-11-to-12.md) covers what changes and how to upgrade, and anything v12 alters is flagged where it appears. Because npm's `latest` tag is now v12, install packages for this book with explicit versions (`@nestjs/testing@11`, `@nestjs/config@4`).

Where an example is Express-specific or Fastify-specific, it's labeled — NestJS runs on both, and the platform leaks through more often than the docs suggest.

Start with [Chapter 1](chapters/01-what-nestjs-is.md).
