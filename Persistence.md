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

**Current limitation:** insertion failure rolls back all pending changes in the shared context, not just the new drink. This is not an isolated transaction.

[Failure/retry tests](Testing-Approach#save-failure-and-retry) inject an error into an isolated in-memory store. They verify the handling path, not real disk-write failure.

### Drink Deletion

Individual deletion from Stats and the Debug-only bulk reset hard-delete drink records, preserving settings and goal history. Normal Profile-dismissal handling still applies if a reset closes an edited goal draft.

Deletion targets stable UUIDs, saves pending edits first, then saves deletions before updating runtime history or dismissing the detail view. Failure rolls back the deletion and retains the UI state. An already-absent entry is a no-op.

There are no app-owned deletion tombstones. Future sync and HealthKit cleanup need explicit policies.

## Restart, Reinstall And Migration Expectations

Saved drinks, settings and goal history survive ordinary relaunch; successful deletions remain deleted.

Deleting the app and installing fresh without backup restoration starts a new local store. Another device also starts independently. Watered has no app-managed iCloud sync or recovery. Offloading retains app data and is not a fresh-install test; see [Apple's storage guidance](https://support.apple.com/en-au/108429).

Device backup restoration and transfer are separate, unverified recovery paths. The [persistence verification record](Testing-Approach#manual-persistence-verification) distinguishes completed checks from expectations.

Development schema changes may require an explicit, documented reset. Never silently erase a store. This is not a production migration policy.

## Planned Catalogue Snapshots

**Agreed contract, not yet implemented.** Catalogue integration will replace runtime recalculation from the old drink type with saved, resolved estimates. See [#103](https://github.com/franksedivy/watered-ios/issues/103).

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

Watered remains the source of truth. Planned HealthKit integration is optional and export-only; denial, unavailability or export failure must not prevent local logging or undo a saved drink.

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
creation-time eligibility, retries and soft deletion through cleanup. Implementation
and durable policy/version context remain #109/#110/#108; sample mapping,
permissions and HealthKit writes remain integration work. Watered stays the primary
store; Health payloads stay out of analytics. [Repository policy](https://github.com/franksedivy/watered-ios/blob/569bbd009bac8daba6000542374c03c323f76ea0/Docs/decisions/001-healthkit-export-mapping.md).

### iCloud Readiness

The intended sync data is drink history, current settings and goal changes, not derived totals or Recents. Sync is not implemented, and stable IDs and timestamps alone do not establish readiness.

Schema validation, duplicate settings, concurrent goal changes, deletion propagation and recovery need review. The logical `appSettings` ID does not guarantee one record across devices, nor does a local settings/history save guarantee atomic delivery elsewhere.

## Cleanup And Open Questions

- **Catalogue persistence:** implement immutable estimates and readable history without a current definition. [#103](https://github.com/franksedivy/watered-ios/issues/103).
- **Save isolation and recovery:** protect unrelated pending edits during drink-insertion rollback; define recovery for unreadable records and failed settings loads.
- **HealthKit mapping:** policy handoff complete under [#95](https://github.com/franksedivy/watered-ios/issues/95); implement sample mapping and durable context under #108/#96.
- **HealthKit lifecycle:** policy complete under [#96](https://github.com/franksedivy/watered-ios/issues/96); implement the [approved handoff](HealthKit-Export-Lifecycle) under #109/#110. Historical export is deferred to #165.
- **CloudKit readiness:** validate schema, reconciliation, concurrent goals and deletion behaviour before enabling sync. [#97](https://github.com/franksedivy/watered-ios/issues/97).

## Further Detail

- [[Architecture Overview]] - responsibilities and data flow.
- [[Hydration Model]] - calculations, units and goal presentation.
- [[Testing Approach]] - persistence verification and failure tests.
