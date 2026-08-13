# VocApp roadmap

VocApp is being developed as a useful vocabulary-learning product and as an open engineering project. This roadmap communicates direction rather than fixed delivery dates or contractual commitments.

There is no paid plan in the current release. Future hosting, usage limits, and pricing decisions are not fixed; the roadmap does not promise that every hosted capability will always be free.

## Available now

- Account registration, email verification, login, logout, and password recovery.
- Personal source/target language lists and vocabulary items.
- Translation-assisted item creation with Google Cloud Translation.
- Source and target pronunciation with generated audio cached in S3.
- Bidirectional typed practice with hints, skips, immediate feedback, and resumable browser state.
- Persisted practice sessions and per-item results.
- Manual learning/mastered state and list-level progress.
- Responsive light and dark interfaces.
- Versioned REST API, OpenAPI documentation, automated tests, CI, and deployable web/API services.

## Next: learning insight and release readiness

- Add progress charts for accuracy, hints, errors, skipped items, mastery, and practice frequency.
- Improve the dashboard with recent activity, streaks or consistency indicators, and clearer recommendations for what to practise next.
- Expand Playwright coverage across registration, list creation, practice, recovery, and failure states.
- Complete an accessibility pass covering keyboard navigation, focus management, contrast, reduced motion, and screen-reader announcements.
- Add production observability for errors, request correlation, service health, and integration failures.
- Publish a stable, generated OpenAPI artefact and resolve remaining drift between annotations and handlers.
- Complete an authorization review of legacy top-level API resource routes before describing the API as a public integration surface.
- Improve onboarding and finish the planned localisation foundations.

## Later: stronger learning tools

- Introduce spaced-repetition scheduling and automatic review queues.
- Derive mastery recommendations from practice history while preserving an explicit user override.
- Add richer vocabulary metadata such as notes, example sentences, tags, and difficulty.
- Support CSV import/export and user-controlled data portability.
- Add flexible practice modes, including multiple choice, listening, and targeted review of missed words.
- Make session recovery work consistently across devices rather than only through browser storage.

## Exploring

- Public or shared lists, collaboration, and list discovery.
- Progressive Web App capabilities, offline study, and a future mobile client.
- Optional OAuth or passkey authentication and user-visible session/device management.
- Sustainable hosted-service options, including optional paid capabilities, without changing the repository's MIT license.
- Privacy-friendly aggregate product analytics that do not expose vocabulary content.

## Engineering direction

- Keep product routes owner-scoped and the browser token surface small through the BFF.
- Treat OpenAPI, migrations, automated tests, and architecture decision records as maintained product artefacts.
- Prefer measured database and caching changes based on observed usage rather than speculative scale.
- Preserve provider boundaries so translation, speech, storage, and email integrations remain replaceable.
- Document material architecture changes in [`docs/adr`](docs/adr/README.md).

## Suggesting changes

Open an issue describing the learner problem, the expected outcome, and any important trade-offs. Implementation proposals should follow [CONTRIBUTING.md](CONTRIBUTING.md).
