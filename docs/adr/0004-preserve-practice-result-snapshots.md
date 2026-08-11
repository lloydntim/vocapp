# ADR 0004: Preserve practice-result snapshots

## Status

Accepted

## Context

Vocabulary items are mutable learning content. Learners may correct or delete an item after practising it, but historical results still need to describe what appeared during the session. Storing only a required item foreign key would either rewrite history or prevent deletion.

## Decision

Store `sourceText` and `targetText` on every practice result in addition to an optional `itemId`. Use `ON DELETE SET NULL` for the item relationship.

Keep session-wide totals on `PracticeSession` and per-item timing, hints, errors, and skip state on `PracticeResult`.

## Consequences

- Historical wording survives deletion of an individual vocabulary item.
- Analytics can work from per-item evidence rather than only aggregate totals.
- Text is intentionally duplicated and must be treated as a historical snapshot, not joined back as current content.
- Deleting an entire list currently cascades through its sessions, so this decision is not yet a general long-term retention policy.
- Future privacy/export/delete behaviour must account for copied text in practice results.
