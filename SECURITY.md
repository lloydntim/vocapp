# Security policy

VocApp is an early-stage application that handles account credentials and private vocabulary data. Security reports are welcome and should be shared privately.

## Supported versions

Security fixes are applied to the latest code on `main`. No older release line is currently maintained.

| Version                | Supported |
| ---------------------- | --------- |
| `main`                 | Yes       |
| Older commits or forks | No        |

## Reporting a vulnerability

Use **Report a vulnerability** in the repository's **Security** tab to open a private GitHub security advisory. Do not include vulnerability details, credentials, tokens, or personal data in a public issue.

If private vulnerability reporting is unavailable, contact the maintainer through the GitHub profile linked from the repository and ask for a private reporting channel before sharing technical details.

Please include:

- the affected component and route;
- the conditions required to reproduce the issue;
- a minimal proof of concept, with secrets and personal data removed;
- the likely impact;
- any remediation ideas you have; and
- whether the issue has been disclosed elsewhere.

The maintainer will aim to acknowledge the report, confirm its scope, and coordinate a fix and disclosure. Response times may vary because the project is independently maintained and does not currently offer a security-response SLA or bug bounty.

## Security boundaries

- Browser clients use the Next.js Backend for Frontend (BFF). It stores access and refresh tokens in secure, HTTP-only cookies and forwards bearer-authenticated requests to the Express API.
- Passwords are hashed with Argon2. Opaque refresh, verification, and password-reset tokens are hashed before database storage.
- Primary product routes combine input validation, authentication, and owner-scoped resource lookups. A final authorization review of legacy and compatibility routes is tracked before public API support.
- Helmet, CORS controls, request-size limits, and rate limiting provide additional request-layer protection.
- Production credentials are supplied through environment variables and must never be committed.

The API is not yet offered as a supported public integration platform. Before enabling direct third-party API access, the remaining legacy top-level resource routes require a dedicated authorization and abuse-resistance review.

## Safe testing

Only test systems and accounts you own or have explicit permission to assess. Avoid privacy violations, denial of service, automated high-volume traffic, and access to data belonging to other users. Stop testing and report the issue if sensitive data becomes accessible.

## Operational guidance

For a self-hosted deployment:

- terminate traffic over HTTPS;
- use unique, high-entropy production secrets;
- restrict database, Redis, and object-storage network access;
- use least-privilege cloud credentials;
- apply migrations and dependency updates promptly;
- review logs without recording tokens, passwords, or sensitive request bodies; and
- run `pnpm audit:high` as part of regular maintenance.
