# Persistence

Watered introduces local persistence in `0.4`.

The goal of this milestone is to move from temporary in-memory state to app-owned data that survives app restarts, while keeping the model ready for future iCloud sync and HealthKit integration.

## Persistence Direction

Watered will use SwiftData for drink entry persistence.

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

The first persistent drink entry should store the facts needed to reconstruct Watered's model objects.

Suggested shape:

```text
PersistentDrinkEntry
- id: UUID
- drinkType: String
- volumeValue: Double
- unit: String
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

## First Persistent Settings Shape

The first persistent settings should include:

```text
WateredSettings
- displayUnit: String
- dailyGoalValue: Double
- dailyGoalUnit: String
- updatedAt: Date
```

The selected display unit should persist because it affects Today and Add Drink.

The daily hydration goal should persist because Today already depends on a goal, and `0.4` is the right point to stop treating that value as hardcoded screen configuration.

## Goal Editing

Once settings persistence exists, Watered should expose basic hydration goal editing in Profile.

The first version should stay native and simple:

- Profile shows the current daily hydration goal
- the user can change the goal value
- the user can choose or reuse the goal unit
- Today updates from the changed goal
- the changed goal survives app restart

This does not need final visual polish in `0.4`.

## iCloud Readiness

CloudKit sync is out of scope for `0.4`, but the persistence model should avoid choices that make future sync painful.

That means thinking about:

- stable identifiers
- timestamps
- source metadata
- simple value types
- future conflict handling
- settings that may need to sync with the user

For tiny settings, iCloud key-value storage may be enough later.

If settings grow into a broader hydration profile, they should likely live in SwiftData and sync alongside drink entries.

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
- full drink history UI
- edit/delete drink history
- onboarding-based goal recommendations
- production analytics provider integration

## Open Questions

- Should settings use `UserDefaults` first, or move straight into SwiftData?
- Does `updatedAt` need to exist before edit/delete behaviour exists?
- Should deleted entries later use hard delete, soft delete, or tombstones for sync?
- Should daily goal changes be versioned historically, or is a single current setting enough for now?
- Should HealthKit export metadata live on the persisted drink entry or in a separate export record?
