Watered stores drinks, settings and goal history locally with SwiftData. Logging works offline; Apple Health is an optional export destination.

## What is stored

| Data | Purpose |
| --- | --- |
| Drink entries | Stable identity, amount/unit, drink time, record timestamps and manual provenance. |
| Catalogue snapshots | Captured name, preparation, hydration credit, water, caffeine, alcohol context and versions. |
| Settings and goal history | Applied display unit, current daily goal and committed goal changes. |
| Health export records | Device-local consent, frozen per-type payloads, acknowledgements, retries and cleanup. |

Today totals, progress and Recents are derived. Bundled catalogue definitions are reference data, not the history store.

## Saving and failure

Persistence saves a drink and eligible export intents before the runtime history and success analytics change. A failed save keeps the form available for retry. Unrelated pending edits are saved before the new transaction; rollback applies to the new operation, not those earlier saves.

Local success is independent of Health delivery. Export failures retain work for retry without removing a saved drink.

## Settings

First launch saves default settings and an initial goal record together. US measurement systems default to US fluid ounces; others default to millilitres. Imperial fluid ounces are also selectable. Saved preferences take precedence over later locale changes.

Display-unit changes save immediately without rewriting amounts or creating goal history. Goal edits commit once on dismissal if changed. Failed saves preserve the applied value; unchanged values do not create extra records.

## History and catalogue changes

Saved snapshots remain readable when definitions change, retire or disappear. Unknown estimates stay unknown. Recents includes only supported current definitions and preparations; repetition creates a new entry under current rules.

Old enum-only development rows are not automatically migrated or assigned invented estimates. Unreadable rows remain stored until explicitly deleted. The app never silently resets the database. This development decision is not a production migration guarantee.

## Deletion and recovery

Deletion updates visible history only after persistence succeeds. Drinks with possible Health writes stay hidden with their details until scoped cleanup resolves, then are purged. Debug bulk deletion follows the same policy and preserves settings and goal history. See [[HealthKit Export Lifecycle]].

Ordinary relaunch retains saved data. Reinstall, backup restoration and device transfer are separate recovery paths; Watered does not implement app-managed iCloud restoration or shared history.

## Future iCloud design

The following is reviewed design context, not implemented behaviour or passed device verification.

The reviewed direction is private shared history and new-phone restoration, with preserved snapshots, propagated deletion and no exports triggered by restored drinks. Health consent and export jobs remain device-local. Schema validation, conflict handling and device verification remain future work.

See [the iCloud design record](Decision-Log#icloud-readiness) for agreed behaviour, source-review findings and planned scenarios.

See the [repository architecture](https://github.com/franksedivy/watered-ios/blob/main/Docs/ARCHITECTURE.md) for source ownership.

## iPhone widgets

Widgets read a regenerable App Group summary. The authoritative SwiftData store stays in the app sandbox; cache recovery must never reset history. See [widget privacy and recovery](Widgets#privacy-and-recovery) for protection and system-held-content limitations.
