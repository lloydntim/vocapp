# ADR 0005: Deploy the web and API separately

## Status

Accepted

## Context

The Next.js application owns rendering and BFF behaviour, while Express owns the domain API and integrations. They have different runtime concerns, health endpoints, scaling pressures, and change frequency.

## Decision

Build and deploy the web and API as separate services from one pnpm workspace. Connect the web service to the API through a server-only `API_URL`. Use managed PostgreSQL and Redis-compatible services for shared state.

Use deployment path filters so changes isolated to one application do not rebuild the other. Apply Prisma migrations before the API process starts.

## Consequences

- Web and API releases, scaling, and failures can be managed independently.
- The monorepo retains shared tooling and one CI workflow.
- Cross-service configuration, CORS, health monitoring, and network latency become operational concerns.
- A web deployment must remain compatible with the API version it calls.
- Database migrations must be backward-aware when old and new service versions can overlap during deployment.
