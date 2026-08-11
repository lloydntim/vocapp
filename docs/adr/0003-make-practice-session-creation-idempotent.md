# ADR 0003: Make practice-session creation idempotent

## Status

Accepted

## Context

Starting a practice session is a state-creating operation. Browser retries, double submissions, network timeouts, or a refresh can otherwise create multiple server sessions for one learner action and distort later progress data.

## Decision

Require a caller-generated UUID in the `Idempotency-Key` header when starting a session. Use:

- Redis to reserve the key while creation is in progress and to cache the completed response;
- a unique PostgreSQL constraint on `PracticeSession.idempotencyKey` as the durable backstop; and
- the same key for every retry of one logical start action.

A first successful request returns `201 Created`. A retry after completion returns the original session with `200 OK`. A duplicate while processing returns `409 Conflict`.

## Consequences

- Ordinary retries do not create duplicate practice sessions.
- Correctness does not depend only on a transient Redis lock because the database also enforces uniqueness.
- Redis key lifetime and error recovery require care; an abandoned `processing` marker can temporarily block a retry.
- Clients must generate, persist for the request lifetime, and reuse a valid UUID.
- Changing the request semantics for an existing key is not supported.
