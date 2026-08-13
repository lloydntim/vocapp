# Architecture decision records

Architecture decision records (ADRs) explain decisions that materially shape VocApp. They capture why a choice was made and the trade-offs accepted at the time; they are not substitutes for the current [architecture](../architecture.md) or [API contract](../api.md).

## Records

| ADR                                                       | Decision                                  | Status   |
| --------------------------------------------------------- | ----------------------------------------- | -------- |
| [0001](0001-use-a-nextjs-backend-for-frontend.md)         | Use a Next.js Backend for Frontend        | Accepted |
| [0002](0002-rotate-opaque-refresh-tokens.md)              | Rotate opaque refresh tokens              | Accepted |
| [0003](0003-make-practice-session-creation-idempotent.md) | Make practice-session creation idempotent | Accepted |
| [0004](0004-preserve-practice-result-snapshots.md)        | Preserve practice-result snapshots        | Accepted |
| [0005](0005-deploy-web-and-api-separately.md)             | Deploy the web and API separately         | Accepted |

## Adding a record

Create the next numbered Markdown file with these sections:

- Status
- Context
- Decision
- Consequences

Do not rewrite an accepted decision to hide history. If the decision changes, add a new ADR that supersedes the old one.
