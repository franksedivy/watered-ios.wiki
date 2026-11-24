## Product Principles

Watered owns its drink history, settings and goal history. Logging works offline, and integrations must not make local data dependent on network access or health permissions.

- Save changes before presenting them as successful.
- Keep recorded facts separate from derived summaries and display preferences.
- Preserve historical meaning when catalogue rules change.
- Treat restart persistence, backup recovery and cross-device sync as different capabilities.

## Persistence Direction

SwiftData stores local user data. Domain models remain separate from storage records; the runtime store holds loaded entries for the UI and calculations.

| Stored data | Purpose |
| --- | --- |
| Drink entries | Stable UUID, drink identity, amount and unit, logging date, creation/update timestamps and source. |
| Current settings | Display unit and daily goal, with creation/update timestamps. One logical record identified by `appSettings`. |
| Goal changes | Independent records containing identity, goal amount/unit, effective timestamp and source. |

Today totals, progress, breakdowns and Recents are derived, not separately persisted. Catalogue JSON is reference data, not the user-history store.

`loggedAt` records when a drink belongs in history; `createdAt` and `updatedAt` describe its record. These timestamps are not a revision history or a sync conflict policy.

The technology decision is recorded in [[Decision Log]].

## Current Behaviour

Historical baseline: some details below predate catalogue snapshots and HealthKit implementation. For current source responsibilities, use [repository Architecture](https://github.com/franksedivy/watered-ios/blob/main/Docs/ARCHITECTURE.md). The iCloud readiness section below records the 24 November review separately from shipped behaviour.

### Settings Loading And Display-Unit Saves

First launch saves default settings and an initial goal-history record together. Display units default to US fluid ounces for a US measurement system and millilitres otherwise, including the UK. Imperial fluid ounces remain selectable. Saved preferences take precedence over later locale changes.

Unit selection saves immediately, before changing the runtime selection. An unchanged selection does not write. Pending context edits are saved before the unit mutation; a failed unit save restores the previous setting and presents an alert in Profile for retry.

Changing display units does not rewrite drink amounts, change the goal's stored unit or append goal history. Settings-loading failures leave current UI values unchanged and are logged; that path has no recovery UI.

### Historical Hydration Goals

Profile edits a goal draft. Closing the sheet, including swipe dismissal, commits the final value once. Returning to the starting value produces no goal write or history entry; terminating before dismissal leaves the draft uncommitted.

A changed goal updates current settings and appends history in one explicit save, after saving unrelated pending edits. Failure rolls back both changes, keeps the previous applied goal and presents an alert asking the user to reopen Profile.

Each successful commit becomes effective immediately. Its `changedAt` remains independent of later settings updates. Multiple committed sessions can produce multiple records per day; intermediate stepper values are not retained.

Sources distinguish the initial `appDefault` from `manual` changes. `calculated` is reserved for future recommendations. Existing development settings are not backdated into invented history.

The current **2700 ml default is a placeholder**, not an evidence-backed recommendation. Historical storage is implemented; historical-goal charts and past-day goal selection are not.

### Drink Loading And Mapping Limits

Saved records are mapped into the runtime history on appearance and query changes. Loading does not emit drink-addition events. Today selects the current local day without clearing older entries.

The current mapper skips records with unrecognised drink-type, unit or source identifiers and logs their count. They remain on disk but disappear from Today, Stats and Recents, with no recovery warning. This limitation is distinct from the planned catalogue fallback policy below.

### Recent Drinks From History

Recents uses the full loaded history, newest first, deduplicated by drink type, numeric amount and stored unit. Equivalent volumes in different units remain separate. There is no separate Recents table.

A shortcut creates a new manual entry with a new UUID and current logging time. Deletion removes a shortcut only when no matching history remains; empty history hides the section.

### Drink Submission And Save Failure

Form submissions and Recents share one sequence: **save the entry, update runtime history, emit the success event, dismiss Add Drink**.

A failed save rolls back, leaves runtime history unchanged and retains the form for retry with an error alert. No success event is emitted. Persistence components report outcomes; they do not present UI or emit analytics.

The current insertion boundary saves unrelated pending edits before inserting the drink and eligible Health export intents. Failure rolls back the new operation; this local guarantee does not establish atomic delivery across devices.

[Failure/retry tests](Testing-Approach#save-failure-and-retry) inject an error into an isolated in-memory store. They verify the handling path, not real disk-write failure.

### Drink Deletion

Individual deletion and Debug bulk reset preserve settings and goal history. The current Health-aware path hides a drink while sent or possibly-sent samples need cleanup, then purges it after cleanup succeeds. A drink without possible Health writes can be removed immediately. See [HealthKit Export Lifecycle](HealthKit-Export-Lifecycle).

Deletion targets stable UUIDs, saves pending edits first, then saves deletions before updating runtime history or dismissing the detail view. Failure rolls back the deletion and retains the UI state. An already-absent entry is a no-op.

The local Health cleanup marker is not a cross-device deletion strategy. Future iCloud deletion must satisfy the agreed shared-history behaviour below.

## Restart, Reinstall And Migration Expectations

Saved drinks, settings and goal history survive ordinary relaunch; successful deletions remain deleted.

Deleting the app and installing fresh without backup restoration starts a new local store. Another device also starts independently. Watered has no app-managed iCloud sync or recovery. Offloading retains app data and is not a fresh-install test; see [Apple's storage guidance](https://support.apple.com/en-au/108429).

Device backup restoration and transfer are separate, unverified recovery paths. The [persistence verification record](Testing-Approach#manual-persistence-verification) distinguishes completed checks from expectations.

Development schema changes may require an explicit, documented reset. Never silently erase a store. This is not a production migration policy.

## Catalogue Snapshots

**Implemented saved-data contract.** Catalogue integration preserves saved, resolved estimates without current-catalogue reconstruction. See [#103](https://github.com/franksedivy/watered-ios/issues/103).

Alongside existing identity, amount, dates and source, retain:

| Saved fact | Meaning |
| --- | --- |
| `drinkID`, `drinkName` | Stable catalogue identity and readable fallback. |
| `caffeineVariant`, `shotCount` | Preparation choices used when logging. |
| `hydrationContribution`, `caffeineAmount` | Resolved estimates, documented in millilitres and milligrams respectively. Unknown is distinct from known zero. |
| `catalogueVersion`, `calculationVersion` | Content and calculation versions used, not the JSON schema version. |

These are logical fields, not a prescribed storage layout. Do not copy whole catalogue definitions into entries.

New rules apply to new logs only. Historical display and pending exports must use saved facts, not updated recipes. Retired drinks remain visible and deletable in history but unavailable for new selection or one-tap Recents. Repeating an available recent drink uses current rules.

See [[Drink Types And Contributions]] for the catalogue contract.

## Integration Boundaries

### HealthKit Is Not The Primary Store

Watered remains the source of truth. HealthKit integration is optional and export-only; denial, unavailability or export failure must not prevent local logging or undo a saved drink.

Export does not change an entry's manual provenance. Export state and HealthKit sample identifiers are separate from drink identity and source. Settings and goal history remain Watered-owned.

### HealthKit Mapping Assumptions

**Approved 14 November 2026 under #95.** [HealthKit Export Mapping](HealthKit-Export-Mapping)
records category eligibility, exclusions, quantities, worked examples and handoffs.
Export saved estimated water in ml, saved caffeine in mg, and alcohol as fractional
14 g standard drinks from saved volume/exact ABV. Never export hydration-goal credit
as water or replace unknown values with zero. Use loggedAt for both sample dates.
Preserve manual provenance and old snapshots; no current-catalogue reconstruction.

Water, caffeine and alcohol require independent authorization and per-type state.
The [approved lifecycle](HealthKit-Export-Lifecycle) defines per-type durable state,
creation-time eligibility, retries and soft deletion through cleanup. The current repository contains mapping, permissions, durable exports and cleanup;
release/device verification is tracked separately in #112. Watered stays the primary
store; Health payloads stay out of analytics. [Repository policy](https://github.com/franksedivy/watered-ios/blob/569bbd009bac8daba6000542374c03c323f76ea0/Docs/decisions/001-healthkit-export-mapping.md).

### iCloud Readiness

**Product decisions agreed with Frank on 24 November 2026 in [#97](https://github.com/franksedivy/watered-ios/issues/97). Not implemented.** The priority is installing Watered on a new phone and recovering drink history. Multi-device editing is a supporting correctness concern, not a reason to build a custom sync engine.

| Agreed behaviour | Boundary |
| --- | --- |
| One shared drink history | Deletions propagate across devices and reinstalls. An offline device must not resurrect a deleted drink. This is not an archive for recovering intentional deletions. |
| Automatic iCloud sync when available and permitted | No separate Watered opt-in step is required. Explain private iCloud storage; keep local logging working when iCloud is unavailable. |
| Log while history restores | Merge arriving history by stable entry identity. Repeated delivery must not duplicate an entry; separately logged identical drinks remain separate. Preserve original snapshots, dates and unknown estimates. |
| Honest restoration and sync status | Distinguish local save from confirmed cloud progress. Surface actionable problems without promising immediate completion. An initially empty import is not proof that history is empty. |
| Recovery covers data that reached iCloud | Drinks remaining only on a lost phone may be unrecoverable. Offline logging remains available. |
| Restored drinks never trigger Health exports | A fresh installation starts Health export disabled; explicitly enabling applies to new eligible logs only. Existing Apple Health data has its own lifecycle. Do not restore Watered history by re-exporting it. |
| Account changes never silently transfer or delete history | Account A's drinks must not silently upload into account B. Preserve unsynced local data and explain the situation before a destructive or transfer action. Exact framework behaviour remains to verify. |
| Restore goal and display unit as a convenience | Keep resolution simple. Untouched first-run defaults must not overwrite restored preferences; preserve explicit choices made during restoration. Rare conflicts requiring a person to change a preference again are acceptable. |

No custom settings versioning, causal clocks, conflict dialogs or elaborate reconciliation is approved. The earlier suggestion of goal predecessor/revision metadata is superseded. Preserve existing goal-history records, but do not use them to build a settings conflict engine. The precise simple duplicate-settings selection rule remains an implementation detail to verify; timestamps are not proof of actual edit order. Keep goal amount and unit coherent.

Totals, Today filtering and Recents remain derived. Bundled catalogue content/assets are separate from personal history. Health export consent, jobs, retries and acknowledgements remain device-local; restoring a drink or receiving it from another device is not a new local logging action.

#### Evidence and remaining schema gaps

Read-only source review used app revision `063a5a662fe85d4377db08ebf2459fe723d20750`. This is a source audit, not generated-schema validation or a CloudKit/device test.

- Drinks and goal-history models use primitive fields, declaration defaults/optional values and no relationships or uniqueness constraints. These are compatible design choices, not proof that the generated schema works with CloudKit.
- Settings have required properties without declaration defaults; initializer arguments do not establish generated schema defaults. Inspect and validate the generated model before enabling sync. `loadOrCreate` takes an unsorted first row; `appSettings` is a logical ID, not cross-device uniqueness.
- Health export/preference models use unique constraints and share the current app container. They cannot simply join a CloudKit-backed schema. Keep local ownership explicit and verify save/recovery boundaries if storage is separated; atomicity across stores must not be assumed.
- Current `deletedAt` supports local Health cleanup, followed by purge. It is not a durable cross-device tombstone. Remote deletion must not erase another device's unfinished Health cleanup intent.
- Apple documents unsupported uniqueness, optional relationships and additive production schema constraints in [SwiftData sync guidance](https://developer.apple.com/documentation/swiftdata/syncing-model-data-across-a-persons-devices) and [CloudKit model guidance](https://developer.apple.com/documentation/coredata/creating-a-core-data-model-for-cloudkit). Prefer framework-managed private-database deletion if verification satisfies the agreed behaviour. No tombstone strategy or retention period is selected here. Apple's public-database soft-delete advice is not a requirement to add private-database tombstones: see [TN3164](https://developer.apple.com/documentation/technotes/tn3164-debugging-the-synchronization-of-nspersistentcloudkitcontainer).

#### Smallest follow-up slices

These are separately scoped future work, not implementation authorized by #97. Track delivery in GitHub; do not create a general sync framework.

1. **Validate and prepare storage for native sync.** Validate generated drinks/settings/goal schema, resolve required defaults, and establish a device-local Health boundary with safe save/recovery behaviour. Include the simplest duplicate-settings handling; no settings versioning. Completion: schema evidence and existing-store/save-failure checks, without production sync.
2. **Implement shared history and new-phone restoration.** After separate authorization for CloudKit setup, use native private-account sync for preserved drink facts and simple preferences. Include logging during import, identity-based duplicate prevention, deletion propagation, no imported-drink Health exports, and preservation of local cleanup on remote deletion. Completion: old/new-phone restoration and offline-delete tests; choose deletion mechanics from evidence.
3. **Finish recovery behaviour and honest status.** Handle unavailable iCloud, account changes, delayed restoration and actionable failures using status the framework actually exposes. Verify reinstall and backup restoration without silently replaying Health jobs or losing unsynced data. Completion: the matrix below, with explicit limitations before release.

#### Verification scenarios (planned, not run)

| Scenario | Required result |
| --- | --- |
| Old phone syncs; fresh install on same account | Saved drinks and original facts restore; deleted drinks stay absent; no Health export is created. |
| New phone logs while old history arrives; repeated delivery | Both sets survive; one row per original identity; two genuine identical logs remain two drinks. |
| Two offline first launches create settings | Converge simply; defaults do not replace explicit preferences; no conflict dialog or custom revision system. |
| Concurrent goals/units, clock skew and reversed arrival | Coherent goal/unit and consistent eventual preferences; retained history; no claim to infer true chronology from clocks. |
| Offline deletion; stale device reconnects, including delete versus stale update | No resurrection; local Health cleanup intent survives until resolved. |
| No iCloud, delayed/failed upload, old phone lost | Logging works; status does not claim cloud safety; only successfully synced history can restore. |
| Sign out/account switch with unsynced entries | No silent history transfer or deletion; safe handling of pending local work. |
| Reinstall versus backup restore; Health enabled on old phone | No automatic historical exports or replay of restored jobs; fresh-install consent off; recovery limitations documented. |
| Existing store and future schema version | No silent reset, snapshot reinterpretation or unsupported destructive production schema change. |

## Cleanup And Open Questions

- **Catalogue persistence:** immutable estimates and readable history without a current definition are implemented under [#103](https://github.com/franksedivy/watered-ios/issues/103).
- **Recovery:** unreadable records and failed settings loads still need explicit recovery handling; insertion protects unrelated pending edits before starting its operation.
- **HealthKit mapping:** policy handoff complete under [#95](https://github.com/franksedivy/watered-ios/issues/95); mapping and durable context are implemented; see repository Architecture for current ownership.
- **HealthKit lifecycle:** policy complete under [#96](https://github.com/franksedivy/watered-ios/issues/96); the [approved handoff](HealthKit-Export-Lifecycle) is implemented under #109/#110, with wider verification tracked in #112. Historical export is deferred to #165.
- **CloudKit readiness:** product decisions are agreed under [#97](https://github.com/franksedivy/watered-ios/issues/97); generated-schema validation and the three implementation slices above remain future work. No sync is enabled.

## Further Detail

- [[Architecture Overview]] - responsibilities and data flow.
- [[Hydration Model]] - calculations, units and goal presentation.
- [[Testing Approach]] - persistence verification and failure tests.
