Approved 22 November 2026 under [#96](https://github.com/franksedivy/watered-ios/issues/96) / [#106](https://github.com/franksedivy/watered-ios/issues/060). This completes the policy handoff; HealthKit runtime implementation remains separate.

[Canonical technical decision and verification matrix](https://github.com/franksedivy/watered-ios/blob/e5ce679c188b508c2bceacd10716a25caaf4f888/Docs/decisions/002-healthkit-export-lifecycle.md). That record owns the storage fields, state transitions, crash recovery, schema additions and implementation slices.

## Agreed behaviour

- Sync only new entries created while enabled, for water, caffeine and alcohol types currently authorized. Creation time controls eligibility; `loggedAt` remains the sample time, including backdated drinks.
- Disable pauses eligible pending uploads and stops new ones. In-flight work may finish. Re-enable resumes eligible pending work without filling the disabled gap or backfilling newly granted types.
- Persist per-type frozen payloads, policy version and stable sync identity. Retry temporary failures without resending successful types. Permission-blocked work waits; invalid payloads stop automatic retries. No background or exactly-once guarantee.
- Soft deletion immediately hides a drink after the local transaction succeeds. Retain details and cleanup intent until all sent or possibly-sent samples are resolved, then permanently purge. Unresolved cleanup has no expiry, including revoked permission.
- Cleanup continues independently of the sync switch. Debug bulk reset follows the same rules and preserves the cleanup queue and settings; never wipe the database file.
- Samples deleted directly in Health are not recreated after acknowledged export. Accepted limitation: an unacknowledged successful write may be retried after a crash and recreate a manually deleted sample.
- Historical export is deferred to [#165](https://github.com/franksedivy/watered-ios/issues/165). Apple Health retention is unrelated to this eligibility boundary.

## Implementation handoff

[#107](https://github.com/franksedivy/watered-ios/issues/107) permissions, [#108](https://github.com/franksedivy/watered-ios/issues/108) mapping, [#109](https://github.com/franksedivy/watered-ios/issues/109) durable state/retries, [#110](https://github.com/franksedivy/watered-ios/issues/110) deletion/reset, [#111](https://github.com/franksedivy/watered-ios/issues/111) status and consent copy, [#112](https://github.com/franksedivy/watered-ios/issues/112) integration and controlled-device verification. Device-local state is not a CloudKit design. The canonical record lists required success, partial failure, rollback, crash, relaunch, deletion-race and safe-purge scenarios.

Documentation reviewed with local-link and whitespace checks. No runtime or device tests were performed for this documentation change. Repository decision is committed and pushed on feature/96-healthkit-lifecycle; it is not yet merged.

[Mapping decision](HealthKit-Export-Mapping) · [Persistence](Persistence) · [Issue #96](https://github.com/franksedivy/watered-ios/issues/96).
