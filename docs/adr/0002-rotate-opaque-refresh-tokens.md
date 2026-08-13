# ADR 0002: Rotate opaque refresh tokens

## Status

Accepted

## Context

Short-lived access tokens limit the useful lifetime of a leaked bearer token, but requiring a learner to sign in every few minutes would make the application unusable. Long-lived refresh credentials require revocation and reuse controls. Concurrent navigation and data fetching can also submit the same valid refresh token almost simultaneously.

## Decision

Issue short-lived HS256 JWT access tokens and random opaque refresh tokens. Persist only a SHA-256 hash of each refresh token with its user, expiry, and revocation time.

On refresh:

1. hash and look up the presented token;
2. reject missing, expired, or invalid state;
3. revoke the old record;
4. create a new access/refresh pair and store the new refresh hash; and
5. cache the successful replacement pair against the old hash in Redis for a short concurrency grace window.

Verification and password-reset links use the same opaque-token and hash-at-rest principle in a separate purpose-specific table.

## Consequences

- Refresh tokens can be revoked without persisting access tokens.
- A database disclosure does not directly reveal usable opaque tokens.
- Rotation provides evidence of unexpected token reuse.
- Redis is part of the smooth-refresh path for legitimate concurrent requests.
- The current grace mechanism stores a token pair briefly in Redis, so Redis access and expiry policy are security-sensitive.
- Direct API clients must replace their stored refresh token after every successful refresh.
