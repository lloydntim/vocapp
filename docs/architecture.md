# VocApp architecture

This document describes the system implemented in this repository. Earlier planning material informed the design, but the Prisma schema, route handlers, migrations, tests, and deployment configuration are the current sources of truth.

## System context

VocApp is a web application for building personal vocabulary lists and practising translation recall. The repository contains two independently deployable applications:

- a Next.js web application that renders the interface and acts as a Backend for Frontend (BFF); and
- an Express REST API that owns authentication, domain behaviour, integrations, and persistence.

```mermaid
flowchart LR
    Learner[Learner]
    Browser[Browser]
    Web[Next.js web and BFF]
    API[Express REST API]
    Postgres[(PostgreSQL)]
    Redis[(Redis)]
    Google[Google Cloud APIs]
    S3[(Amazon S3)]
    Email[Mailpit or Resend]

    Learner --> Browser
    Browser -->|pages and same-origin /api calls| Web
    Web -->|JSON and bearer token| API
    API --> Postgres
    API --> Redis
    API -->|Translation and Text-to-Speech| Google
    API -->|audio objects and presigned URLs| S3
    API -->|transactional messages| Email
```

## Component responsibilities

| Component             | Responsibilities                                                                                                                                      |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Browser               | Renders the interface, holds no script-readable auth tokens, and temporarily stores an interrupted practice state.                                    |
| Next.js web           | Server rendering, locale-aware routes, UI composition, BFF route handlers, secure cookies, upstream error normalisation, and automatic token refresh. |
| Express API           | Versioned HTTP contract, validation, authentication, authorization, domain services, provider coordination, and structured application logging.       |
| PostgreSQL and Prisma | Users, credentials, token records, lists, items, practice sessions, item-level results, constraints, and migrations.                                  |
| Redis                 | Supported-language caching, refresh concurrency grace data, and practice-session idempotency coordination.                                            |
| Google Cloud          | Supported languages, translation assistance, and speech synthesis.                                                                                    |
| Amazon S3             | Content-addressed audio cache returned through short-lived presigned URLs.                                                                            |
| Mailpit or Resend     | Local email inspection or production delivery of verification and password-reset messages.                                                            |

Both applications use feature-first modules. The API then separates HTTP, domain, and persistence responsibilities into routes, controllers, services, and repositories. The web application keeps feature UI, hooks, schemas, and API adapters together while sharing reusable components through `components/ui`.

## Request and authentication flow

The browser normally calls same-origin Next.js route handlers rather than the Express API directly.

```mermaid
sequenceDiagram
    participant Browser
    participant BFF as Next.js BFF
    participant API as Express API
    participant DB as PostgreSQL

    Browser->>BFF: POST /api/auth/login
    BFF->>API: POST /api/v1/auth/login
    API->>DB: Verify Argon2 credential
    API->>DB: Store refresh-token hash
    API-->>BFF: User and token pair
    BFF-->>Browser: User response plus HTTP-only cookies

    Browser->>BFF: GET /api/users/{id}/lists
    BFF->>API: GET /api/v1/users/{id}/lists with Bearer token
    API->>API: Validate token and ownership
    API->>DB: Query lists and mastery counts
    API-->>BFF: JSON response
    BFF-->>Browser: Normalised JSON response
```

Current access tokens expire after two minutes. Opaque refresh tokens expire after seven days and are hashed with SHA-256 before storage. Rotation revokes the presented refresh-token record and creates a new one. Redis keeps the successful replacement pair for a short grace window so nearly simultaneous refreshes from page navigation and client requests do not produce a false reuse alarm.

Verification and password-reset tokens are also opaque, hashed at rest, single-purpose, and time limited. Passwords are hashed with Argon2.

The Express API supports bearer authentication for direct server-to-server use, but a stable public integration service is not yet part of the supported product surface. See the [API guide](api.md) and [security policy](../SECURITY.md).

## Practice flow and reliable writes

Practice state is split into a session summary and one result per vocabulary item. This replaced the early proposal for one aggregate `practice_results` row and retains enough detail for future learning analytics.

```mermaid
sequenceDiagram
    participant Web
    participant API
    participant Redis
    participant DB as PostgreSQL

    Web->>API: POST .../sessions with Idempotency-Key
    API->>Redis: Reserve UUID key
    API->>DB: Insert session with unique idempotencyKey
    API->>Redis: Cache created response
    API-->>Web: 201 created

    Web->>API: POST .../sessions/{id}/results/batch
    API->>DB: Insert per-item result snapshots, skipping duplicates
    API-->>Web: 201 created

    Web->>API: PATCH .../sessions/{id}
    API->>DB: Store completion time and totals
    API-->>Web: Completed session
```

Session creation combines a caller-generated UUID, Redis coordination, and a database uniqueness constraint. A retry after successful creation receives the existing response; a concurrent request still being processed receives `409 Conflict`.

Each practice result copies `sourceText` and `targetText`. Its `itemId` is nullable and uses `ON DELETE SET NULL`, so removing one vocabulary item does not erase the wording that was practised.

## Data model

```mermaid
erDiagram
    USER ||--o| CREDENTIAL : authenticates_with
    USER ||--o{ REFRESH_TOKEN : owns
    USER ||--o{ TOKEN : receives
    USER ||--o{ VOCABULARY_LIST : creates
    LANGUAGE o|--o{ VOCABULARY_LIST : source_for
    LANGUAGE o|--o{ VOCABULARY_LIST : target_for
    VOCABULARY_LIST ||--o{ VOCABULARY_LIST_ITEM : contains
    USER ||--o{ PRACTICE_SESSION : starts
    VOCABULARY_LIST ||--o{ PRACTICE_SESSION : practised_in
    PRACTICE_SESSION ||--o{ PRACTICE_RESULT : records
    VOCABULARY_LIST_ITEM o|--o{ PRACTICE_RESULT : snapshots
```

Important modelling choices:

- UUIDs are canonical resource identifiers; email and username remain mutable user-facing identifiers.
- Prisma fields and JSON payloads use camelCase while database tables and columns map to snake_case.
- Source and target language codes are stored on each list even when an optional language-table relation exists. This keeps the chosen codes available independently of the provider cache.
- Vocabulary item positions are unique within a list.
- Item mastery is currently an explicit `LEARNING` or `MASTERED` state. List progress is calculated from mastered and total item counts.
- Practice sessions own aggregate totals; practice results contain the per-item evidence.
- List deletion is currently a hard delete that cascades to items and sessions. The `deletedAt` column is reserved but is not yet used as an active soft-delete policy.

The exact schema and referential actions are maintained in [`api/prisma/schema.prisma`](../api/prisma/schema.prisma) and its migrations.

## External integration boundaries

External services are isolated behind service or provider modules:

- language discovery results are cached in Redis;
- translation is requested only when a learner asks for assistance;
- speech objects use a hash-derived key so identical language/text input can reuse an existing S3 object;
- callers receive an expiring S3 URL rather than public bucket access; and
- email uses local SMTP/Mailpit in development and Resend in production.

This structure permits a provider to be replaced without pushing provider-specific behaviour into list, practice, or authentication modules.

## Deployment topology

`render.yaml` defines the current production shape:

```mermaid
flowchart TB
    Internet[Internet]
    WebService[Render web service: vocapp-web]
    APIService[Render web service: vocapp-api]
    Database[(Managed PostgreSQL 16)]
    Cache[(Managed Redis-compatible key-value service)]

    Internet --> WebService
    WebService --> APIService
    APIService --> Database
    APIService --> Cache
```

Web and API builds use path filters so an unaffected service does not rebuild. The API applies Prisma migrations before starting. Both services expose health endpoints. Cloud translation, speech, storage, and production email remain external managed dependencies.

## Quality and operational controls

- Zod validates bodies, parameters, queries, and selected headers at route boundaries.
- Authentication, role checks, and owner checks are middleware concerns on the primary product routes.
- Helmet, configured CORS, request-size limits, and layered rate limits protect the request surface.
- Pino provides structured application logs; secrets and password material must not be logged.
- Vitest and Supertest exercise API behaviour; Vitest, Playwright, Storybook, and accessibility tooling cover the web application.
- CI provisions PostgreSQL and Redis, applies migrations, lints, type-checks, tests, and builds both applications.

Production error monitoring, request correlation, backups/recovery exercises, and a final authorization review of legacy top-level routes remain release-readiness work tracked in the [roadmap](../ROADMAP.md).

## Planning history and current authority

The original design established the resource-oriented API, PostgreSQL, local credentials, JWT access, OpenAPI, and feature-based structure. Implementation resolved or changed several open questions:

| Early design topic                                  | Implemented decision                                                                                                                                        |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| One aggregate practice result per completed session | Separate `PracticeSession` summary and per-item `PracticeResult` records.                                                                                   |
| Optional refresh-token persistence                  | Rotating opaque refresh tokens, hashed at rest, with revocation records.                                                                                    |
| Top-level vocabulary-list resources                 | Owner-scoped user/list/item/session routes are the primary product contract; a smaller top-level list surface remains for compatibility and administration. |
| Problem Details error format                        | Current handlers use a compact `{ message, code }` envelope. Standardisation remains possible before a stable public API release.                           |
| Progress reporting endpoints                        | Current list responses calculate mastery totals and percentages; time-series charts are planned.                                                            |
| Delete policy undecided                             | Current repository operations hard-delete lists and cascade dependent sessions; item result snapshots survive individual item deletion.                     |

Material decisions are recorded in [`docs/adr`](adr/README.md).
