# VocApp REST API guide

The VocApp API is a versioned JSON API implemented with Express and TypeScript. It supports the web application, while the Next.js Backend for Frontend (BFF) is the recommended browser-facing integration.

This guide explains the implemented contract and its design conventions. Endpoint schemas and examples are maintained in OpenAPI annotations beside the route handlers.

## Status and source of truth

The API is under active development and is not yet offered as a stable third-party integration platform. Routes may change before a formal public API release.

When documentation differs, use these sources in order:

1. route validation, handlers, and tests under `api/src/features`;
2. the Prisma schema and migrations under `api/prisma`;
3. generated OpenAPI at `/docs.json`; and
4. this guide.

OpenAPI UI and JSON are intentionally enabled only outside production:

| Resource     | Local URL                         |
| ------------ | --------------------------------- |
| API health   | `http://localhost:3000/health`    |
| Swagger UI   | `http://localhost:3000/docs`      |
| OpenAPI JSON | `http://localhost:3000/docs.json` |

The versioned base URL is:

```text
http://localhost:3000/api/v1
```

## Access patterns

### Browser application

The browser calls same-origin Next.js `/api` handlers. The BFF stores both tokens in HTTP-only cookies, forwards the access token as `Authorization: Bearer <token>`, refreshes an expired access token, and normalises upstream failures. Client-side JavaScript does not need to read either token.

### Direct API clients

Authenticated Express routes expect:

```http
Authorization: Bearer <access-token>
Content-Type: application/json
```

Direct API clients are responsible for secure token handling and refresh rotation. This mode is useful for development and service-to-service testing but is not yet covered by a public compatibility guarantee.

## Conventions

| Area            | Convention                                                                                        |
| --------------- | ------------------------------------------------------------------------------------------------- |
| Versioning      | URI versioning under `/api/v1`.                                                                   |
| Payload fields  | camelCase JSON.                                                                                   |
| Database fields | snake_case through Prisma mappings.                                                               |
| Resource IDs    | UUID strings.                                                                                     |
| Dates           | ISO 8601 date-time strings in UTC.                                                                |
| Content type    | JSON unless returning `204 No Content`.                                                           |
| Updates         | `PATCH` for partial updates and state transitions.                                                |
| Ownership       | Primary product resources are nested under `/users/{userId}` and require the authenticated owner. |
| Validation      | Zod validates route parameters, queries, bodies, and the session idempotency header.              |

Successful responses normally use a message and optional data envelope:

```json
{
  "message": "User Vocabulary Lists successfully retrieved",
  "data": []
}
```

Errors currently use:

```json
{
  "message": "Vocabulary List for this User does not exist",
  "code": "NOT_FOUND"
}
```

Common statuses are `200`, `201`, `204`, `400`, `401`, `403`, `404`, `409`, `429`, and `500`. Rate-limited responses include `X-RateLimit-*` and `Retry-After` headers.

## Authentication lifecycle

The current authentication model uses local username/password credentials.

1. Registration creates the user and Argon2 credential, then emails a short-lived verification link.
2. Verification marks the account verified and issues an access/refresh pair.
3. Login verifies the password and issues a new token pair.
4. Access tokens are HS256 JWTs with a two-minute lifetime.
5. Refresh tokens are random opaque values with a seven-day lifetime. Only their SHA-256 hashes are persisted.
6. Refresh rotates the presented token. The old record is revoked and a new record is created.
7. Logout revokes the current refresh token and clears the cookie.
8. Verification and password-reset tokens are purpose-specific, hashed at rest, and currently expire after 15 minutes.

The API's auth cookie is HTTP-only, secure in production, and limited to `/api/v1/auth`. The BFF consumes the returned pair and sets same-origin HTTP-only cookies for the web application.

## Route catalogue

All paths below are relative to `/api/v1`.

### Authentication

| Method | Path                   | Access                       | Purpose                                            |
| ------ | ---------------------- | ---------------------------- | -------------------------------------------------- |
| `POST` | `/auth/register`       | Public, rate limited         | Create an account and send verification email.     |
| `POST` | `/auth/login`          | Public, rate limited         | Authenticate a username/password and issue tokens. |
| `POST` | `/auth/verify`         | Public, rate limited         | Verify an email token and issue tokens.            |
| `POST` | `/auth/forgotpassword` | Public, rate limited         | Request a password-reset message.                  |
| `POST` | `/auth/resetpassword`  | Public, rate limited         | Replace a password using a reset token.            |
| `POST` | `/auth/refresh`        | Refresh cookie, rate limited | Rotate the refresh token and issue a new pair.     |
| `POST` | `/auth/logout`         | Refresh cookie, rate limited | Revoke the refresh token and clear the cookie.     |

### Users and owner-scoped product resources

| Method   | Path                                                                           | Purpose                                          |
| -------- | ------------------------------------------------------------------------------ | ------------------------------------------------ |
| `GET`    | `/users/me`                                                                    | Return the authenticated user's profile.         |
| `GET`    | `/users/{userId}`                                                              | Return the owner's profile.                      |
| `PATCH`  | `/users/{userId}`                                                              | Update mutable owner profile fields.             |
| `DELETE` | `/users/{userId}`                                                              | Delete the owner account.                        |
| `GET`    | `/users/{userId}/lists`                                                        | List owned vocabulary lists with mastery totals. |
| `POST`   | `/users/{userId}/lists`                                                        | Create an owned vocabulary list.                 |
| `GET`    | `/users/{userId}/lists/{listId}`                                               | Return one owned list with progress.             |
| `PATCH`  | `/users/{userId}/lists/{listId}`                                               | Update name or language codes.                   |
| `DELETE` | `/users/{userId}/lists/{listId}`                                               | Delete the list and dependent records.           |
| `GET`    | `/users/{userId}/lists/{listId}/items`                                         | Return list items.                               |
| `POST`   | `/users/{userId}/lists/{listId}/items`                                         | Add an item.                                     |
| `GET`    | `/users/{userId}/lists/{listId}/items/{itemId}`                                | Return one item.                                 |
| `PATCH`  | `/users/{userId}/lists/{listId}/items/{itemId}/status`                         | Set `LEARNING` or `MASTERED`.                    |
| `DELETE` | `/users/{userId}/lists/{listId}/items/{itemId}`                                | Delete an item.                                  |
| `GET`    | `/users/{userId}/lists/{listId}/items/{itemId}/audio?field={source-or-target}` | Return cached or generated pronunciation.        |
| `GET`    | `/users/{userId}/lists/{listId}/sessions`                                      | List practice sessions.                          |
| `POST`   | `/users/{userId}/lists/{listId}/sessions`                                      | Start an idempotent session.                     |
| `GET`    | `/users/{userId}/lists/{listId}/sessions/{sessionId}`                          | Return one session.                              |
| `PATCH`  | `/users/{userId}/lists/{listId}/sessions/{sessionId}`                          | Complete a session and save totals.              |
| `POST`   | `/users/{userId}/lists/{listId}/sessions/{sessionId}/results/batch`            | Store per-item practice results.                 |

Every route in this section requires a bearer token. The contract is designed around a token subject that matches `{userId}` and nested lookups constrained by their parents. A final route-by-route authorization audit remains on the roadmap before the API is offered directly to third parties.

### Languages and translation

| Method | Path                     | Purpose                                                |
| ------ | ------------------------ | ------------------------------------------------------ |
| `GET`  | `/languages?q={query}`   | Return supported languages, optionally filtered.       |
| `POST` | `/languages/translation` | Translate up to 200 characters between language codes. |

Both routes require authentication. Supported-language responses are cached in Redis.

### Administrative and compatibility routes

The API also contains top-level `/users` and `/lists` resource routes. `GET /users` and `GET /lists` require the `ADMIN` role. The remaining top-level list operations predate the owner-scoped web contract and are not recommended for new clients. They are scheduled for an authorization and contract review before any public API release.

## Selected requests

### Register

```http
POST /api/v1/auth/register
Content-Type: application/json
```

```json
{
  "firstName": "Ada",
  "lastName": "Lovelace",
  "email": "ada@example.com",
  "username": "ada_l",
  "password": "a-long-development-password",
  "locale": "en"
}
```

Usernames are 3-30 characters and accept lowercase letters, numbers, hyphens, and underscores. Passwords are 8-128 characters.

### Create a vocabulary list

```http
POST /api/v1/users/550e8400-e29b-41d4-a716-446655440000/lists
Authorization: Bearer <access-token>
Content-Type: application/json
```

```json
{
  "name": "French essentials",
  "sourceLanguageCode": "en",
  "targetLanguageCode": "fr"
}
```

### Start a practice session safely

Generate one UUID per logical attempt and reuse it if the request must be retried:

```http
POST /api/v1/users/550e8400-e29b-41d4-a716-446655440000/lists/660e8400-e29b-41d4-a716-446655440001/sessions
Authorization: Bearer <access-token>
Idempotency-Key: 8cd338ef-e764-4660-92b6-9b4194d90e70
Content-Type: application/json
```

```json
{
  "startedAt": "2026-08-11T10:00:00.000Z"
}
```

The first successful request returns `201`. A completed retry returns the original session with `200`. A concurrent duplicate still being processed returns `409`.

### Submit per-item results

```json
{
  "results": [
    {
      "itemId": "770e8400-e29b-41d4-a716-446655440002",
      "sourceText": "house",
      "targetText": "maison",
      "startedAt": "2026-08-11T10:00:03.000Z",
      "completedAt": "2026-08-11T10:00:08.000Z",
      "hints": 0,
      "errors": 1,
      "skipped": false
    }
  ]
}
```

`sourceText` and `targetText` are stored as historical snapshots. Batch insertion ignores records that match the database duplicate key, making a repeated submission tolerant of already-stored items.

## Data and deletion behaviour

- Deleting a user cascades to credentials, tokens, lists, sessions, and results.
- Deleting a list currently hard-deletes its items and practice sessions; session deletion cascades to results.
- Deleting an individual item sets the result's `itemId` to `null` while preserving its source/target snapshots.
- A `deletedAt` list field exists for future policy work but is not currently used to implement soft deletion.

Consumers should not infer an archival guarantee for deleted lists until a retention policy is adopted.

## Rate limiting

The current in-process limits are:

| Scope                                 | Limit                                                  |
| ------------------------------------- | ------------------------------------------------------ |
| All API requests                      | 300 requests per IP per 15 minutes.                    |
| Registration, login, and verification | 10 attempts per IP plus username/email per 15 minutes. |
| Password reset                        | 5 attempts per IP plus email per hour.                 |
| Refresh and logout                    | 30 requests per IP per 15 minutes.                     |

These values are implementation defaults, not a public service quota. Distributed enforcement is part of future production hardening.

## How the implementation evolved

The early API design was a useful architectural baseline, but it was not copied unchanged:

- `/api/v1`, JSON/camelCase payloads, relational PostgreSQL, feature modules, local credentials, and OpenAPI were retained.
- Vocabulary lists use `name` rather than the proposed `title`.
- Primary product routes are owner-scoped under `/users/{userId}` rather than `/vocabulary-lists`.
- Aggregate practice results became sessions plus per-item result snapshots.
- Refresh-token rotation, verification/reset token records, Redis coordination, audio, translation, and mastery state were added.
- The proposed RFC Problem Details response is not implemented; the current contract is `{ message, code }`.
- Dedicated time-series progress endpoints remain roadmap work; current list reads calculate total, mastered, and percentage progress.

These choices are described further in the [architecture guide](architecture.md) and [architecture decision records](adr/README.md).
