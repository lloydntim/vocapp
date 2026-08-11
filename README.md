# VocApp

![VocApp - Vocabulary that actually sticks](web/src/app/opengraph-image.jpg)

[![CI](https://github.com/lloydntim/vocapp/actions/workflows/ci.yml/badge.svg)](https://github.com/lloydntim/vocapp/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

VocApp is an open-source vocabulary learning application for building personal word lists, practising recall in either translation direction, and turning new words into lasting knowledge.

The application supports the complete learning loop: create a list, add or translate vocabulary, hear its pronunciation, practise with immediate feedback, and track what is learning or mastered. VocApp is currently free to use and under active development. There is no paid plan in the current release; future hosting and pricing decisions are not fixed.

VocApp is built in public as a production-oriented full-stack product, with secure authentication, a documented REST API, automated testing, and independently deployable web and backend services.

[Architecture](docs/architecture.md) · [API guide](docs/api.md) · [Roadmap](ROADMAP.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

## The learning experience

- Create an account with email verification and password recovery.
- Organise vocabulary into personal source/target language lists.
- Add words manually or use Google Cloud Translation to prefill a translation.
- Hear source and target pronunciation generated with Google Cloud Text-to-Speech.
- Practise in either direction with typed answers, hints, skips, and immediate feedback.
- Resume an interrupted session from browser storage and review the completed session.
- Mark individual words as learning or mastered and monitor list-level progress.
- Use the responsive interface in light or dark mode.

Progress charts, deeper learning insights, and stronger release-readiness work are planned. See the [roadmap](ROADMAP.md) for direction without fixed delivery promises.

## Project status

VocApp is an early-stage product with a working core experience. It is suitable for exploration, self-hosting, technical review, and contribution, but it does not yet offer a service-level agreement or a stable public third-party API contract.

The repository is licensed under the [MIT License](LICENSE). That license covers the source code; it does not make a permanent promise about the price or availability of any hosted service.

## Engineering highlights

- **Backend for Frontend:** Next.js route handlers proxy API calls and keep access and refresh tokens in secure, HTTP-only cookies.
- **Layered authentication:** Argon2 password hashing, short-lived JWT access tokens, rotating opaque refresh tokens, token hashing at rest, and a concurrency-safe refresh grace window.
- **Owner-scoped product design:** Primary user/list/item/session routes carry explicit ownership context, with a final authorization review tracked before public API support.
- **Reliable session creation:** Client-generated idempotency keys, Redis coordination, and a database uniqueness constraint prevent duplicate practice sessions.
- **Historical practice evidence:** Session summaries and item-level result snapshots retain what was practised even if an individual vocabulary item is removed.
- **Efficient integrations:** Supported languages are cached in Redis; speech is content-addressed, cached in S3, and delivered through short-lived presigned URLs.
- **Maintainable boundaries:** Feature-first applications separate HTTP, domain, persistence, UI, state, and provider concerns.
- **Automated delivery:** CI provisions PostgreSQL and Redis, applies migrations, lints, type-checks, tests, and builds both applications.

## Architecture at a glance

```mermaid
flowchart LR
    Browser[Browser]
    Web[Next.js web and BFF]
    API[Express REST API]
    DB[(PostgreSQL)]
    Redis[(Redis)]
    Google[Google Cloud]
    S3[(Amazon S3)]
    Email[Mailpit or Resend]

    Browser -->|pages and same-origin /api requests| Web
    Web -->|Bearer token and JSON| API
    API --> DB
    API --> Redis
    API -->|Translation and Text-to-Speech| Google
    API -->|audio cache| S3
    API -->|transactional email| Email
```

The browser normally talks to the Next.js BFF. The BFF reads server-owned authentication cookies, forwards requests to `/api/v1`, and normalises upstream errors. Express validates and authorizes the request before delegating through controller, service, and repository layers.

Read the [architecture guide](docs/architecture.md) for authentication and practice sequences, the current data model, integration boundaries, deployment topology, and the differences between the original plan and the implemented system.

## Documentation

| Document                                     | Purpose                                                                                      |
| -------------------------------------------- | -------------------------------------------------------------------------------------------- |
| [Architecture](docs/architecture.md)         | System context, request flows, data model, integrations, deployment, and planning history.   |
| [REST API guide](docs/api.md)                | Conventions, authentication, route catalogue, examples, rate limits, and deletion behaviour. |
| [Architecture decisions](docs/adr/README.md) | The reasoning and trade-offs behind lasting technical choices.                               |
| [Roadmap](ROADMAP.md)                        | Current capabilities and likely product/engineering direction.                               |
| [Contributing](CONTRIBUTING.md)              | Setup, conventions, tests, and pull-request expectations.                                    |
| [Security](SECURITY.md)                      | Supported versions, private reporting, boundaries, and self-hosting guidance.                |

The API also generates interactive OpenAPI documentation at `/docs` and JSON at `/docs.json` in non-production environments. OpenAPI annotations beside the route handlers are the machine-readable endpoint contract.

## Technology stack

| Area                   | Technologies                                                             |
| ---------------------- | ------------------------------------------------------------------------ |
| Web                    | Next.js 16, React 19, TypeScript, Tailwind CSS 4                         |
| Client data and forms  | TanStack Query, React Hook Form, Zod, Zustand                            |
| API                    | Express 5, TypeScript, Zod, Pino, Swagger/OpenAPI                        |
| Authentication         | JWT, rotating refresh tokens, HTTP-only cookies, Argon2                  |
| Data                   | PostgreSQL 16, Prisma 7, Redis                                           |
| Cloud services         | Google Cloud Translation, Google Cloud Text-to-Speech, Amazon S3, Resend |
| Testing and UI quality | Vitest, Supertest, Playwright, Storybook, accessibility tooling          |
| Delivery               | pnpm workspaces, Docker Compose, GitHub Actions, Render                  |

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 24 (the pinned version is in `.node-version`)
- [Corepack](https://nodejs.org/api/corepack.html) and pnpm 10
- [Docker](https://docs.docker.com/get-docker/) with Docker Compose
- Google Cloud credentials with Translation API and Text-to-Speech API access
- An Amazon S3 bucket and credentials with read/write access

The API validates its integration settings at startup. Placeholder cloud values are enough to explore authentication, lists, and local infrastructure, but valid Google Cloud and AWS credentials are required for translation and pronunciation.

### 1. Clone and install

```bash
git clone https://github.com/lloydntim/vocapp.git
cd vocapp
corepack enable
pnpm install
```

### 2. Configure the environment

```bash
cp api/.env.example api/.env
cp web/.env.example web/.env.local
```

Update `api/.env` with your Google Cloud and AWS credentials. The checked-in defaults connect the API to local PostgreSQL, Redis, and Mailpit containers.

Generate a development JWT secret if needed:

```bash
openssl rand -base64 48
```

Paste the result into `JWT_ACCESS_SECRET` in `api/.env`.

### 3. Start local infrastructure

```bash
pnpm --filter @vocapp/api db:up
pnpm --filter @vocapp/api db:generate
pnpm --filter @vocapp/api db:migrate
```

### 4. Start the applications

Run the API and web app in separate terminals:

```bash
pnpm dev:api
```

```bash
pnpm dev:web
```

| Service              | Local URL                                                          |
| -------------------- | ------------------------------------------------------------------ |
| Web application      | [http://localhost:3001](http://localhost:3001)                     |
| REST API health      | [http://localhost:3000/health](http://localhost:3000/health)       |
| Interactive API docs | [http://localhost:3000/docs](http://localhost:3000/docs)           |
| OpenAPI JSON         | [http://localhost:3000/docs.json](http://localhost:3000/docs.json) |
| Mailpit inbox        | [http://localhost:8025](http://localhost:8025)                     |

After signing up, open Mailpit and follow the welcome-email link to verify the account.

## Useful commands

Run commands from the repository root unless noted otherwise.

| Command                               | Purpose                                      |
| ------------------------------------- | -------------------------------------------- |
| `pnpm dev:api`                        | Start the API with file watching.            |
| `pnpm dev:web`                        | Start Next.js on port 3001.                  |
| `pnpm lint`                           | Lint both workspaces.                        |
| `pnpm test`                           | Run workspace test suites.                   |
| `pnpm build`                          | Build both applications.                     |
| `pnpm --filter @vocapp/web typecheck` | Generate Next.js types and check TypeScript. |
| `pnpm --filter @vocapp/web test:e2e`  | Run Playwright end-to-end tests.             |
| `pnpm --filter @vocapp/web storybook` | Open the component workshop on port 6006.    |
| `pnpm --filter @vocapp/api db:status` | Inspect migration status.                    |
| `pnpm --filter @vocapp/api db:studio` | Open Prisma Studio.                          |
| `pnpm --filter @vocapp/api db:down`   | Stop local containers.                       |

## Repository layout

```text
.
├── api/
│   ├── prisma/                 # Schema and database migrations
│   └── src/
│       ├── features/           # Auth, users, languages, lists, practice, audio
│       ├── middleware/         # Authentication, authorization, validation, limits
│       ├── shared/             # Email providers and shared types
│       └── config/             # Validated environment and infrastructure clients
├── web/
│   └── src/
│       ├── app/                # Pages, layouts, and BFF route handlers
│       ├── components/ui/      # Reusable design-system components
│       ├── features/           # Feature UI, hooks, schemas, and API adapters
│       └── i18n/               # Locale-aware routing infrastructure
├── docs/                       # Architecture, API, and decision records
├── .github/workflows/ci.yml    # Continuous integration pipeline
├── render.yaml                 # Render infrastructure blueprint
└── pnpm-workspace.yaml         # Monorepo workspace definition
```

## Contributing and reviewing

Contributions are welcome; start with [CONTRIBUTING.md](CONTRIBUTING.md). Please report vulnerabilities privately using [SECURITY.md](SECURITY.md).

For a technical review, useful entry points are the [web feature modules](web/src/features), [API feature modules](api/src/features), [Prisma schema](api/prisma/schema.prisma), [OpenAPI definition](api/src/docs/swagger.ts), and [CI workflow](.github/workflows/ci.yml).
