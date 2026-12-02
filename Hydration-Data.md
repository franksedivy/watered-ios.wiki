Watered keeps your drink history, settings and goals on your device. Logging works offline. You can choose to send estimates for water, caffeine and alcohol to Apple Health from Profile.

[Local storage](#local-storage) · [Apple Health](#apple-health)

## Local storage

### What is stored

| Data | Purpose |
| --- | --- |
| Drink entries | Stable identity, amount/unit, drink time, record timestamps and manual provenance. |
| Catalogue snapshots | Captured name, preparation, hydration credit, water, caffeine, alcohol context and versions. |
| Settings and goal history | Applied display unit, current daily goal and committed goal changes. |
| Health export records | Device-local consent, frozen per-type payloads, acknowledgements, retries and cleanup. |

Today totals, progress and Recents are derived. Bundled catalogue definitions are reference data, not the history store.

### Saving and failure

Persistence saves a drink and eligible export intents before the runtime history and success analytics change. A failed save keeps the form available for retry. Unrelated pending edits are saved before the new transaction; rollback applies to the new operation, not those earlier saves.

Local success is independent of Health delivery. Export failures retain work for retry without removing a saved drink.

### Settings

First launch saves default settings and an initial goal record together. US measurement systems default to US fluid ounces; others default to millilitres. Imperial fluid ounces are also selectable. Saved preferences take precedence over later locale changes.

Display-unit changes save immediately without rewriting amounts or creating goal history. Goal edits commit once on dismissal if changed. Failed saves preserve the applied value; unchanged values do not create extra records.

### History and catalogue changes

Saved snapshots remain readable when definitions change, retire or disappear. Unknown estimates stay unknown. Recents includes only supported current definitions and preparations; repetition creates a new entry under current rules.

Old enum-only development rows are not automatically migrated or assigned invented estimates. Unreadable rows remain stored until explicitly deleted. The app never silently resets the database. This development decision is not a production migration guarantee.

### Deletion and recovery

Deletion updates visible history only after persistence succeeds. Drinks with possible Health writes stay hidden with their details until scoped cleanup resolves, then are purged. Debug bulk deletion follows the same policy and preserves settings and goal history. See [deleting a drink](#deleting-a-drink) for Apple Health cleanup.

Ordinary relaunch retains saved data. Reinstall, backup restoration and device transfer are separate recovery paths; Watered does not implement app-managed iCloud restoration or shared history.

#### Future iCloud design

The following is reviewed design context, not implemented behaviour or passed device verification.

The reviewed direction is private shared history and new-phone restoration, with preserved snapshots, propagated deletion and no exports triggered by restored drinks. Health consent and export jobs remain device-local. Schema validation, conflict handling and device verification remain future work.

See [the iCloud design record](Decision-Log#icloud-readiness) for agreed behaviour, source-review findings and planned scenarios.

#### iPhone widgets

Widgets read a regenerable App Group summary. The authoritative SwiftData store stays in the app sandbox; cache recovery must never reset history. See [repository architecture](https://github.com/franksedivy/watered-ios/blob/main/Docs/ARCHITECTURE.md#widget-summary-boundary-189) for cache protection and recovery.

## Apple Health

### What Watered sends

Watered exports three independently permitted types from saved drink facts. Hydration-goal credit is never sent as water.

| Health type | Saved quantity | Unit |
| --- | --- | --- |
| Dietary water | Estimated water content | ml |
| Dietary caffeine | Estimated caffeine | mg |
| Alcoholic beverages | Fractional standard drinks from saved volume and exact ABV | Count |

Positive finite quantities can be exported. Known zero and unknown values produce no sample. Invalid quantities fail independently; invalid drink dates or consumed volume prevent valid mapping. A missing recipe never supplies an invented estimate.

#### Alcohol quantities

```text
standard drinks = volume in ml × ABV fraction × 0.789 ÷ 14
```

This uses 0.789 g/ml for ethanol and 14 g per standard drink. It is not a count of glasses or UK alcohol units. Non-alcoholic preparations have an unknown exact ABV with a 0.5% upper bound, so their alcohol quantity is omitted rather than treated as zero.

#### Examples

Values below assume consent and permission at entry creation. Alcohol counts are rounded here for readability; exports retain calculation precision.

| Drink | Water | Caffeine | Alcohol count |
| --- | ---: | ---: | ---: |
| Still water, 330 ml | 330 ml | Omitted: zero | Omitted |
| Latte, 250 ml, two regular shots | 225 ml | 120 mg | Omitted |
| Latte, 250 ml, two decaf shots | 225 ml | 10 mg | Omitted |
| Beer, 330 ml, 5% ABV | 306.9 ml | Omitted: zero | 0.929893 |
| Non-alcoholic Beer, 330 ml | 320.1 ml | Omitted: zero | Omitted: unknown |
| Cocktail, 200 ml, 10% ABV | 170 ml | Omitted: unknown | 1.127143 |

#### Dates and identity

Both sample dates use the saved `loggedAt` instant. For a drink logged for `2026-11-14T20:00:00Z`, start and end remain that instant even when displayed in another timezone or retried later. Creation and export times do not replace it.

Samples retain manual-entry provenance and a stable entry/type sync identity. Frozen payloads use export policy `health-export-v1`, alcohol policy `alcohol-14g-v1` where applicable, and Health sync version 1. Retrying does not increment the sync version or recalculate quantities.

### Consent and eligibility

The sync switch and Health write permissions are separate. Only new entries saved while sync is enabled and the relevant type is authorized become eligible. Water, caffeine and alcohol are handled independently; completing a permission request does not mean every type was granted.

Creation determines eligibility, while the saved drink time determines both sample dates. A newly entered backdated drink can therefore be eligible. Existing history, entries created while disabled and previously denied types are not automatically backfilled.

Turning sync off pauses pending uploads and prevents new starts; an in-flight upload may finish. Turning it back on resumes previously eligible work without filling the disabled gap. Permission changes do not create jobs for old entries.

### Saving and retrying

The drink and its export intents are saved together before local success is shown. A local database failure prevents success; a later Health failure does not undo the drink.

Each type retains its frozen quantity, unit, date, provenance, policy and stable entry/type identity. Retries reuse these values and sync version rather than consulting the current catalogue. Successful types stay complete when another type fails.

Temporary failures retry with bounded delays while execution is available, or through Retry now. Permission-blocked work waits for permission restoration without repeated prompts. Invalid payloads stop automatic retries. There is no guarantee of background completion or an exactly-once transaction across Watered and Health.

### Deleting a drink

After local deletion succeeds, the drink disappears from history, totals and Recents. Uploads that never started are cancelled. Sent or possibly-sent samples receive cleanup work scoped to that drink, type and Watered's source; other apps' data is untouched.

Cleanup continues with sync off. Hidden drink details remain until all required cleanup succeeds, including after relaunch. Blocked cleanup has no automatic expiry; restoring permission allows another attempt. A successful zero-match deletion resolves cleanup, but manually deleting a sample in Health does not itself acknowledge the local job.

Debug Delete all drinks uses the same rules and preserves settings, goal history and pending cleanup. It does not wipe the database.

### Deleting directly in Health

“Sent to Apple Health” records an acknowledged write, not a promise that the sample still exists. The normal export flow does not read Health to check for missing samples or recreate acknowledged samples deleted there. The explicit Debug recovery tool is described below.

If Health saves a sample but Watered stops before recording acknowledgement, recovery can recreate a sample deleted in the meantime. Export state and retry ownership are device-local, not a cross-device sync mechanism.

### Debug recovery

Debug builds include Profile → Developer Tools → Health recovery for explicitly
selected, previously acknowledged exports. Preview a date range before confirming
recovery. The tool checks scoped existing samples, skips exact matches and stops on
conflicts or inconclusive results. It reuses the original frozen quantities, dates
and sync identities without changing local history or deleting Health samples.

This tool never runs automatically and is excluded from Release. Explicit recovery
can recreate samples deliberately deleted in Health; Health iCloud sync may propagate
changes. The one-off historical recovery and the reusable tool have different
verification coverage. See the [recorded limitations](https://github.com/franksedivy/watered-ios/blob/main/Docs/releases/0.6-evidence.md#agreed-limitations-and-health-recovery).

## Technical detail

- [Repository architecture](https://github.com/franksedivy/watered-ios/blob/main/Docs/ARCHITECTURE.md) — local storage, widget cache and Health export ownership.
- [Sample mapping](https://github.com/franksedivy/watered-ios/blob/main/Docs/decisions/001-healthkit-export-mapping.md) — validation rules, policy and source rationale.
- [Export lifecycle](https://github.com/franksedivy/watered-ios/blob/main/Docs/decisions/002-healthkit-export-lifecycle.md) — transactions, retries and recovery details.
