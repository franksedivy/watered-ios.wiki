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

HealthKit can later become a source or destination for hydration-related samples, but Watered should remain usable when HealthKit access is unavailable, limited, or revoked.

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
healthKit
imported
```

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

## Out Of Scope For 0.4

`0.4` does not include:

- iCloud sync implementation
- CloudKit container setup
- HealthKit read/write integration
- multi-device conflict resolution
- full drink history UI
- edit/delete drink history
- onboarding-based goal recommendations
- production analytics provider integration

## Open Questions

- Should settings use `UserDefaults` first, or move straight into SwiftData?
- Should `source` be a string, enum-backed string, or a dedicated type?
- Does `updatedAt` need to exist before edit/delete behaviour exists?
- Should deleted entries later use hard delete, soft delete, or tombstones for sync?
- Should daily goal changes be versioned historically, or is a single current setting enough for now?
