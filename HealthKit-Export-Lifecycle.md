Apple Health integration is optional, export-only and independent of local logging. Watered remains the source of truth for its drink history.

## Consent and eligibility

The sync switch and Health write permissions are separate. Only new entries saved while sync is enabled and the relevant type is authorized become eligible. Water, caffeine and alcohol are handled independently; completing a permission request does not mean every type was granted.

Creation determines eligibility, while the saved drink time determines both sample dates. A newly entered backdated drink can therefore be eligible. Existing history, entries created while disabled and previously denied types are not automatically backfilled.

Turning sync off pauses pending uploads and prevents new starts; an in-flight upload may finish. Turning it back on resumes previously eligible work without filling the disabled gap. Permission changes do not create jobs for old entries.

## Saving and retrying

The drink and its export intents are saved together before local success is shown. A local database failure prevents success; a later Health failure does not undo the drink.

Each type retains its frozen quantity, unit, date, provenance, policy and stable entry/type identity. Retries reuse these values and sync version rather than consulting the current catalogue. Successful types stay complete when another type fails.

Temporary failures retry with bounded delays while execution is available, or through Retry now. Permission-blocked work waits for permission restoration without repeated prompts. Invalid payloads stop automatic retries. There is no guarantee of background completion or an exactly-once transaction across Watered and Health.

## Deleting a drink

After local deletion succeeds, the drink disappears from history, totals and Recents. Uploads that never started are cancelled. Sent or possibly-sent samples receive cleanup work scoped to that drink, type and Watered's source; other apps' data is untouched.

Cleanup continues with sync off. Hidden drink details remain until all required cleanup succeeds, including after relaunch. Blocked cleanup has no automatic expiry; restoring permission allows another attempt. A successful zero-match deletion resolves cleanup, but manually deleting a sample in Health does not itself acknowledge the local job.

Debug Delete all drinks uses the same rules and preserves settings, goal history and pending cleanup. It does not wipe the database.

## Deleting directly in Health

“Sent to Apple Health” records an acknowledged write, not a promise that the sample still exists. Watered does not read Health to check for missing samples or recreate acknowledged samples deleted there.

If Health saves a sample but Watered stops before recording acknowledgement, recovery can recreate a sample deleted in the meantime. Export state and retry ownership are device-local, not a cross-device sync mechanism.

See [[HealthKit Export Mapping]] for quantities and [[Persistence]] for local storage. The [technical lifecycle record](https://github.com/franksedivy/watered-ios/blob/main/Docs/decisions/002-healthkit-export-lifecycle.md) documents transaction and recovery details.
