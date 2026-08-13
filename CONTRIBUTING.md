# Contributing to VocApp

Thank you for helping improve VocApp. Contributions to the learning experience, accessibility, documentation, tests, and platform reliability are welcome.

VocApp is in active early-stage development. For a substantial feature or architectural change, open a discussion or issue before writing a large patch so the intended behaviour and scope can be agreed first.

## Before you start

- Read the [README](README.md), [architecture guide](docs/architecture.md), [API guide](docs/api.md), and [roadmap](ROADMAP.md).
- Search existing issues and pull requests before opening a duplicate.
- Report suspected vulnerabilities privately according to [SECURITY.md](SECURITY.md).
- Keep changes focused. Separate unrelated refactors from product changes.

## Local development

Prerequisites and the full setup are documented in the [README](README.md#getting-started). The short version is:

```bash
corepack enable
pnpm install
cp api/.env.example api/.env
cp web/.env.example web/.env.local
pnpm --filter @vocapp/api db:up
pnpm --filter @vocapp/api db:generate
pnpm --filter @vocapp/api db:migrate
```

Run the applications in separate terminals:

```bash
pnpm dev:api
pnpm dev:web
```

## Development conventions

- Use TypeScript and follow the existing feature-first module boundaries.
- Use camelCase for TypeScript and JSON fields. Prisma maps database-facing names to snake_case.
- Validate request inputs with Zod at the route boundary.
- Keep HTTP concerns in routes/controllers, domain behaviour in services, and persistence in repositories.
- Add or update OpenAPI annotations when an API contract changes.
- Preserve accessibility and responsive behaviour in UI work.
- Never commit `.env` files, credentials, generated tokens, or user data.
- Add a migration for schema changes; do not edit an existing applied migration.

Architecture decisions with lasting consequences should be recorded in `docs/adr/`. Use the existing records as the format.

## Quality checks

Run the checks relevant to your change before opening a pull request. For a repository-wide change, run:

```bash
pnpm lint
pnpm --filter @vocapp/web typecheck
pnpm test
pnpm build
```

Useful focused commands include:

```bash
pnpm --filter @vocapp/api test
pnpm --filter @vocapp/web test:unit
pnpm --filter @vocapp/web test:e2e
pnpm --filter @vocapp/web storybook
```

Tests should cover the behaviour being changed, including authorization and validation failures for API work. UI changes should include component, accessibility, or end-to-end coverage where appropriate.

## Pull requests

A good pull request:

- explains the user or engineering problem;
- describes the chosen solution and important trade-offs;
- links the relevant issue;
- includes screenshots or recordings for visible UI changes;
- identifies migrations, new environment variables, or deployment impact;
- updates documentation and OpenAPI where needed; and
- confirms which checks were run.

Small, reviewable commits are preferred. Commit messages may follow the existing conventional style, such as `feat(web): ...`, `fix(api): ...`, or `docs: ...`.

## Licensing

By contributing, you agree that your contribution may be distributed under the repository's [MIT License](LICENSE).
