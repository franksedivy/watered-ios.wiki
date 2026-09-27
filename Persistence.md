# Persistence

Watered introduces local persistence in `0.4`.

The goal of this milestone is to move from temporary in-memory state to app-owned data that survives app restarts, while keeping the model ready for future iCloud sync and HealthKit integration.

## Persistence Direction

Watered uses SwiftData for drink entries, profile settings, and hydration goal history.

The first implementation is local-only. CloudKit sync is intentionally deferred, but the persistent model should be shaped so CloudKit can be added later without redesigning the data from scratch.

SwiftData is the preferred direction because it is:

- Apple-native
- Swift-friendly
- well aligned with SwiftUI
- lighter than Core Data for the first version of Watered
- built on a persistence stack that has a future CloudKit path

## Why Not UserDefaults For Drink History

`UserDefaults` and `@AppStorage` are useful for small settings, but Watered should not use them for drink history.

Drink entries need:

- stable identity
- dates
- filtering by day
- source metadata
- future migration
- future sync readiness

Putting drink history into `UserDefaults` as arrays or JSON blobs would make those responsibilities harder to manage.

## Why Not JSON Files

Codable JSON files would be simple and easy to inspect, but they would make Watered responsible for too much storage behaviour too early.

A JSON approach would require the app to own:

- loading
- saving
- corruption handling
- migrations
- querying/filtering
- sync identity
- conflict handling

That is useful for learning, but not the right foundation for Watered's direction.

## Why Not Core Data First

Core Data is mature and remains a strong Apple-native persistence option, especially for CloudKit-backed apps.

For Watered, it is probably heavier than the app needs at this stage.

SwiftData gives the app a more modern Swift-first starting point while keeping the door open to Apple-native persistence and sync.

## HealthKit Is Not The Primary Store

HealthKit should be treated as a future integration, not Watered's primary app database.

Watered should own:

- manually logged drinks
- display settings
- hydration goals
- recent drink shortcuts
- app-specific metadata
- analytics boundaries

The first HealthKit integration should be export-only. Watered may later send hydration-relevant manual entries to HealthKit, but it should not retrieve or import HealthKit data in the first HealthKit milestone.

Watered may support HealthKit import later, but that should be a deliberate product decision rather than a persistence assumption.

This keeps Watered usable when HealthKit access is unavailable, limited, or revoked.

## First Persistent Drink Entry Shape

The persistent drink entry stores the facts needed to reconstruct Watered's model objects.

Implemented shape:

```text
PersistentDrinkEntry
- id: UUID
- drinkTypeID: String
- volumeValue: Double
- unitID: String
- loggedAt: Date
- createdAt: Date
- updatedAt: Date
- source: String
```

Initial source value:

```text
manual
```

Future source values may include:

```text
imported
healthKitImport
```

`source` describes where the Watered entry came from.

For the first HealthKit direction, a manually logged drink exported to HealthKit would still have `source: manual`. HealthKit export state is a separate concern from entry provenance and may later need its own metadata, such as a HealthKit sample identifier or export timestamp.

The persistent model should map cleanly back to:

- `DrinkEntry`
- `DrinkType`
- `DrinkAmount`
- `HydrationTracker`

Hydration summaries, progress percentages, and breakdown totals should not be stored as persistent facts in the first implementation. They should remain derived from the model.

### Timestamp Semantics

`createdAt` and `updatedAt` are already included in `DrinkEntry` and `PersistentDrinkEntry`; they were introduced before drink editing. `loggedAt` is the date the drink belongs to, not the date its stored record was last changed.

Settings also store both timestamps. Saving the display unit or committing a changed hydration goal updates `PersistentAppSettings.updatedAt`. Goal history separately stores `changedAt`, the timestamp of the goal commit, so a later unit-preference save does not change that historical timestamp. Drink editing is not implemented, so there is not yet an edit flow that advances a drink's `updatedAt`.

These timestamps do not constitute a revision history, a deletion record, or a complete sync conflict policy. Including them now does not resolve those future design decisions.

## First Persistent Settings Shape

Settings went straight into SwiftData in `0.4`, rather than using `UserDefaults` or `@AppStorage` as an interim store. This was implemented under [#78](https://github.com/franksedivy/watered/issues/78).

`AppSettings` represents the values used by the app. `PersistentAppSettings` maps those values into the stored record:

```text
PersistentAppSettings
- id: String
- displayUnitID: String
- dailyGoalValue: Double
- dailyGoalUnitID: String
- createdAt: Date
- updatedAt: Date
```

The settings record uses the identifier `appSettings` and represents the current preferences. `AppSettingsPersistence.loadOrCreate` returns existing settings or saves first-run settings and an initial default-goal history record together. It does not create a settings version for every change.

Display units and the daily hydration goal survive relaunch. Using the same persistence technology as drink history avoids an interim settings-store migration and keeps these preferences within the intended future sync scope. Cloud sync is not yet implemented.

## Goal Editing

Profile now exposes basic hydration goal editing through a native stepper:

- Opening Profile copies the currently applied goal into a draft.
- Stepper taps change that draft, not the persisted goal.
- Editing retains the goal's existing unit; display-unit selection is a separate preference.
- Closing Profile, including swipe dismissal, commits the final draft once.
- Today receives the changed goal only after the save succeeds.
- The changed goal survives app restart.

Closing without a goal change, including moving the stepper back to its starting value, does not append history or update the settings timestamp through the goal-save operation. Display-unit saves remain separate. Terminating the app before Profile closes leaves the goal draft uncommitted.

If the goal save fails, the settings mutation and new history insertion are rolled back. Today keeps the previous goal, the failure is logged, and an alert asks the user to reopen Profile and try again.

## Drink Deletion

Individual drink deletion from Stats and the Debug-only bulk history reset were implemented under [#91](https://github.com/franksedivy/watered/issues/91).

Both currently hard-delete the selected SwiftData records. Individual deletion targets a stable drink UUID. The app saves pending changes before deleting, saves the deletion before updating the in-memory store, and rolls back a failed deletion. These operations delete only drink records, preserving profile settings and goal history. If the bulk reset dismisses Profile after a goal edit, normal Profile-dismissal handling also commits that draft.

There is no app-owned soft-delete flag or tombstone record. This documents the local-only implementation, not a decision about how deletions will propagate through future iCloud or HealthKit integrations.

## Restart, Reinstall And Migration Expectations

In `0.4`, Watered stores drink entries and profile settings locally with SwiftData. It does not yet implement app-managed iCloud syncing or restoration.

| Scenario | Expected behaviour in 0.4 |
| --- | --- |
| Terminate and reopen the app | Saved entries, display unit, and hydration goal remain. Today uses the current local day; Recents is derived from the retained history. |
| Delete a drink, then reopen the app | The deleted entry stays deleted. Other entries and settings remain. |
| Delete the app, then install it fresh without restoring a device backup | The local app data is removed. Expect empty history and first-run settings, including locale-based display units and the default hydration goal. Watered cannot retrieve the old data from iCloud. |
| Offload and reinstall the app | Offloading preserves documents and data, so this is not equivalent to testing a fresh install after deletion. |
| Install on another device without backup restoration or device transfer | Watered starts with a new local store. There is no app-managed cross-device sync in 0.4. |

Apple distinguishes deleting an app, which removes its related data, from offloading it, which retains documents and data. See [Apple's storage guidance](https://support.apple.com/en-au/108429).

OS-level device backup restoration and device transfer are separate from Watered's future CloudKit sync. Those paths are not verified by the current restart checks and should not be presented as a tested Watered recovery guarantee.

Once iCloud sync is implemented, the intended behaviour is to restore previously synced drink entries and settings after reinstall or on another device using the same iCloud account, subject to sync availability. Entries that never reached iCloud cannot be assumed recoverable. Sync timing, deletion propagation, and conflict handling need their own implementation and verification in that milestone.

The [manual persistence checklist and verification record](Testing-Approach#manual-persistence-verification) document what has been checked for [#80](https://github.com/franksedivy/watered/issues/80). Fresh reinstall and device migration are documented expectations, not completed test results.

## iCloud Readiness

CloudKit sync is out of scope for `0.4`, but the persistence model should avoid choices that make future sync painful.

That means thinking about:

- stable identifiers
- timestamps
- source metadata
- simple value types
- future conflict handling
- settings that may need to sync with the user

Settings already live in SwiftData. The intended future sync scope includes both drink entries and user preferences; there is no pending choice between `UserDefaults` and SwiftData for the current settings implementation.

Stable IDs and timestamps are preparation, not proof of CloudKit compatibility. Schema requirements, deletion propagation, and conflict handling still need verification when sync is implemented.

## HealthKit Mapping Assumptions

HealthKit integration is out of scope for `0.4`, but the persisted drink shape should leave a clear path for future export.

Initial HealthKit direction:

- Watered sends data to HealthKit before it tries to retrieve data from HealthKit.
- Watered remains the source of truth for manually logged drinks.
- HealthKit import is future scope and may never be a core use case.
- Export status should be separate from `source`.

Likely future mapping:

- `loggedAt` maps to the HealthKit sample date.
- `amount` maps to a HealthKit volume quantity when the drink is appropriate to export.
- `source` remains `manual` for app-created entries, even after export.

Not every Watered drink should be assumed to map cleanly to HealthKit water intake.

Water and other non-alcoholic drinks may be reasonable export candidates depending on the final HealthKit interpretation. Alcoholic drinks and unknown-contribution drinks may need separate treatment or may remain Watered-only.

Future HealthKit export may need additional metadata, such as:

- HealthKit sample identifier
- export timestamp
- export status
- last export error, if export can fail

Those fields should not be added in `0.4` unless the persistence implementation clearly needs them before the HealthKit milestone.

## Out Of Scope For 0.4

`0.4` does not include:

- iCloud sync implementation
- CloudKit container setup
- HealthKit export/import integration
- multi-device conflict resolution
- a fully designed drink-history browsing experience beyond the current Stats list and detail views
- editing previously logged drinks
- onboarding-based goal recommendations
- production analytics provider integration

## Historical Hydration Goals

**Decision, 27 September 2026:** preserve a historical record of daily hydration goal changes. A single current setting is not sufficient as the long-term record.

Changes to a person's goal can be meaningful alongside training, a move, or other changes in circumstances. Keeping the history will support later analysis of how goals evolve and comparison of progress against the relevant historical goal, rather than applying the latest goal to every past day. This does not add training or location tracking to the scope.

Implemented under [#93](https://github.com/franksedivy/watered/issues/93). `PersistentAppSettings` remains the current settings snapshot; earlier goals live in separate records:

```text
PersistentHydrationGoalChange
- id: UUID
- goalValue: Double
- goalUnitID: String
- changedAt: Date
- source: String
```

`HydrationGoalChange` is the immutable app-model representation. Its persistence mapper preserves identity, amount, unit, timestamp, and source, and rejects unknown stored units or sources. `WateredApp` registers the history model alongside drinks and settings.

`HydrationGoalSource` has stable values `appDefault`, `manual`, and `calculated`. The current app writes `appDefault` when creating first-run settings and `manual` for Profile commits. `calculated` reserves provenance for a future calculation flow; it does not implement one.

`AppSettingsPersistence.saveGoal` compares the numeric value and stored unit. A changed goal updates current settings and appends one history record in a single save, using the same timestamp for settings `updatedAt` and history `changedAt`. Earlier history remains untouched. Unrelated pending context changes are saved before this operation so its rollback does not discard them.

Each changed Profile session becomes effective on its successful commit, not at midnight. Several committed sessions in one day can therefore produce several records, ordered by `changedAt`. Intermediate stepper values are deliberately not retained. Loading settings or changing display preferences alone does not append goal history.

There are no existing production users to migrate. Existing development settings are returned unchanged without inventing a baseline or backdating history; only subsequent changed goals are recorded. A fresh store receives its initial default record. The current 2700 ml default remains a placeholder, not an evidence-backed recommendation. Research, onboarding, and any calculated recommendation remain future work.

This supplies historical storage, not a historical-goal chart, a past-day goal-selection API, or retrospective progress calculations. Test coverage and its limits are recorded on [Testing Approach](Testing-Approach#hydration-goal-history).

## Deferred Integration Decisions

These questions remain open but do not require speculative schema changes in the local-only `0.4` implementation:

- **Deletion and sync:** before enabling iCloud sync, decide how deletions propagate and whether an app-owned soft-delete or tombstone record is needed. Current local behaviour is hard deletion; the future choice must account for offline devices and conflict handling. HealthKit export will also need its own deletion behaviour defined.
- **HealthKit export metadata:** before implementing export, decide whether sample identifiers, export status, timestamps, and errors belong on the persisted drink entry or in a separate export record. Export-first and separation from `source` are already established; the storage location is not.
