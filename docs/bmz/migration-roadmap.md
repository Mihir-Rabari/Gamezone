# Migration and acceptance plan

Existing repository: Jignesh5049/Gamezone. Preserve existing UI and data; replace old Next.js backend with fresh NestJS, not a copy of hardcoded logic. Keep old backend available until migration verification and cutover; remove only after rollback plan is validated. Work on reviewable branches, no production deploy without approval.

1. Establish monorepo, Docker, CI, local PostgreSQL/Redis, API contracts and tests.
2. Implement venue/resource/policy/pricing/availability modules and transactional constraints.
3. Implement booking holds, shifts, sessions and cancellation.
4. Integrate Razorpay sandbox, reconciliation, refunds and outbox.
5. Migrate existing SQLite records with backup, ID mapping, counts, financial totals and rollback rehearsal; separate web/dashboard and connect typed client.
6. Extract verified Figma tokens and implement React Native Android.
7. Deploy staging and run security, load, failure recovery and migration tests before production.

Acceptance: simultaneous overlapping holds allow only one; shared accessory capacity cannot be exceeded; adjacent intervals allowed; partial shifts rejected; later full slots selectable; second successful shift rejected; failed shift preserves original; cutoff boundary tested; show-up policy enforced; invalid prices rejected; monotonic pricing; duplicate webhooks harmless; payment after expiry reconciled; Redis outage and EC2 restart preserve correctness; tenant isolation; loyalty ledger consistent; backup restoration verified. CI lint/typecheck/build/unit/integration/e2e. k6 realistic burst and 100 concurrent user test. No tests executed by this documentation-only change.

Pending decisions: checkout hold defaults, billing basis and increments, show-up expiry and late check-in duration, customer shift eligibility, shift repricing, cancellation/refund/no-show charges, extensions, loyalty cross-price/add-on coverage/expiry and earning basis, multiple replacement tariffs, config effective dates. Do not silently choose these during implementation.
