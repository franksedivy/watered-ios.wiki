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

## Settings Loading And Display-Unit Saves

`AppSettings.defaults` chooses US fluid ounces for a US measurement system and milliliters otherwise, including the UK. Imperial fluid ounces remain selectable in Profile. These are first-run defaults; loading an existing settings record preserves its saved preference rather than recalculating it from the current locale.

`WateredTabView` applies loaded settings to the runtime display unit and daily goal. Loading or mapping failures leave the current UI values unchanged and produce a debug log; no recovery UI is implemented for that path.

Under [#116](https://github.com/franksedivy/watered-ios/issues/116), Profile's selection passes through the `profileDisplayUnit` binding to `WateredTabView.commitDisplayUnit`. That action obtains settings through `AppSettingsPersistence.loadOrCreate` and calls `AppSettingsPersistence.saveDisplayUnit`. The selected runtime unit changes only after the operation returns successfully. This replaces the previous autosave-only path; the view no longer inserts or mutates settings records directly.

An unchanged stored unit returns `false` without writing, changing timestamps, or invoking the before-save callback. Loading saved settings assigns runtime values directly rather than using Profile's binding setter, so loading does not trigger another save.

For a changed unit, the persistence operation saves unrelated pending context edits first, updates `displayUnitID` and settings `updatedAt`, invokes the optional callback, and explicitly saves. If saving pending edits fails, the unit mutation does not begin. If the callback or unit save fails, rollback restores the previous unit and settings timestamp without discarding the edits saved before the operation.

The caller logs a failure, keeps the previous runtime selection, and presents an alert inside Profile. The sheet stays open for retry. Settings creation still uses the shared first-run path and its initial goal-history record; there is no separate creation path for unit switching.

Changing display units does not rewrite drink amounts, change the goal's stored unit, or append or alter existing goal history. Unit selections commit immediately; goal drafts still commit on Profile dismissal.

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

## Drink Loading And Mapping Limits

`WateredTabView` reads SwiftData drink records sorted by `loggedAt`, maps them into `DrinkEntry` values, and replaces the in-memory history in `WateredStore`. This runs on appearance and when the drink query changes. Loading existing entries does not emit drink-addition analytics.

The mapper rejects unrecognised drink-type, unit, or source identifiers. The loader skips these records and logs their count; it does not delete them from disk or display a recovery warning. Such records are absent from Today, Stats, and Recents even though they remain stored. This is a current limitation, not the agreed future unknown-catalogue-item policy. Catalogue identity and saved-history work is planned under [#100](https://github.com/franksedivy/watered-ios/issues/100) and [#103](https://github.com/franksedivy/watered-ios/issues/103).

### Planned Catalogue Snapshots

History policy agreed on 7 October 2026; saved-entry contract clarified on 10 October 2026. Snapshot persistence is not implemented yet; it belongs to #103. The 0.5 catalogue uses bundled JSON rather than SwiftData catalogue definitions. A future last-known-good cache is separate from persisted user drink history.

Keep the existing entry UUID, amount/unit, logged date, creation/update timestamps and source. The agreed additional or replacement fields are:

| Field | Contract |
| --- | --- |
| `drinkID` | Stable catalogue identity, replacing the old drink-type identifier. |
| `drinkName` | Saved readable display fallback when a definition is unavailable. |
| `caffeineVariant` | The regular/decaf option used when logging. |
| `shotCount` | Selected shot count, or `nil` when not applicable. |
| `hydrationContribution` | Resolved hydration contribution in millilitres; `nil` means unknown. |
| `caffeineAmount` | Resolved caffeine in milligrams; `nil` means unknown, while zero means known zero. |
| `catalogueVersion` | Identifies the catalogue content used when logging. |
| `calculationVersion` | Identifies the application calculation logic used when logging. |

These are logical model fields, not a prescribed SwiftData storage layout. Units must be explicit in documentation and the typed model rather than embedded in property names. #103 defines the concrete storage representation and mapping without changing these meanings.

Currently, `DrinkEntry` calculates hydration from its drink type when accessed. #103 replaces that behaviour with reading the saved resolved result. Do not copy the entire catalogue definition into each entry or require a current definition to display historical records.

`schemaVersion` describes catalogue JSON compatibility, `version` identifies catalogue content, and `calculationVersion` independently identifies calculation logic. Save the catalogue content version as `catalogueVersion`; it must not be confused with the schema version. Version identifiers provide context, not an instruction to recalculate history.

Catalogue changes apply to new logs only. Reading history, calculating Today, reopening the store and retrying pending HealthKit work must not resolve old entries against changed recipes. Saved facts needed for the approved export mapping must remain reproducible; #95/#96 define the additional policy and per-type export state required, separately from the drink's provenance.

Retired or removed definitions must not make logged entries disappear. Keep history visible and deletable using stored information, and exclude unavailable definitions from new selection and one-tap Recents. Repeating an available recent drink creates a new entry using active rules. Unknown estimates remain unknown, not zero or a guessed full contribution.

There are no production users, so preserving the nine old IDs, 0.4 compatibility aliases and development-store migration fixtures is not required. A schema-changing development reset may be documented and performed explicitly; do not reset stores automatically. Fresh-store persistence/reopen and preservation across subsequent catalogue updates are required tests. This exception is not a future production migration policy.

## Recent Drinks From History

`WateredStore.recentDrinkOptions` derives shortcuts from the full loaded history, not just today's drinks. It sorts by `loggedAt` newest first and keeps the first occurrence of each combination of drink type, numeric volume, and stored unit.

Equivalent volumes recorded in different units remain separate shortcuts. Each option retains its original amount and unit, even if the display preference later changes. Recents is recomputed from history rather than stored in a separate table.

Tapping a shortcut creates a new manual entry with a new UUID and the current logging time, then follows the same save path as a form submission. It does not reuse the historical entry's identity or dates. Deleting a drink removes its shortcut only if no matching entry remains; an empty history hides the section.

## Drink Submission And Save Failure

Both form submissions and recent-drink shortcuts pass through `DrinkSubmissionHandler`. Its supplied persistence operation, `WateredTabView.persistDrinkEntry`, delegates to `DrinkEntryPersistence.save`. The main-actor persistence component creates a `PersistentDrinkEntry`, inserts it into the supplied context, and explicitly calls `context.save()`. This extraction was implemented under [#115](https://github.com/franksedivy/watered-ios/issues/115).

Only after that save succeeds does the handler update `WateredStore` and record the successful addition event. The parent then dismisses Add Drink. This flow does not rely on autosave to establish submission success.

If the before-save callback or saving throws, `DrinkEntryPersistence.save` calls `context.rollback()` and rethrows. The handler skips the store update and success event. Add Drink stays open with a save-error alert and retains its form selections for retry. Rollback applies to pending changes in the shared context, not just the inserted drink; this is not an isolated transaction API. That limitation is unchanged by #115 and requires a separately agreed and tested follow-up.

The persistence component does not update `WateredStore`, present alerts, or emit product analytics. Under [#117](https://github.com/franksedivy/watered-ios/issues/117), `AppLaunchConfiguration` validates the test arguments and an app-owned `DebugSaveFailureController` tracks one-time drink and display-unit failures. The tab view only forwards supplied callbacks. The drink callback runs after insertion and before saving; the unit callback runs after settings mutation and before saving. The controller is absent from Release builds, which use empty callbacks.

The submission method (`form` or `recent`) describes the interaction, not stored provenance. Both paths still create manually logged drinks.

The [failure/retry UI test](Testing-Approach#save-failure-and-retry) exercises this rollback and presentation path using an injected error in an isolated in-memory store. Actual disk-write failures remain unverified.

## Drink Deletion

Individual drink deletion from Stats and the Debug-only bulk history reset were implemented under [#91](https://github.com/franksedivy/watered/issues/91).

Both currently hard-delete the selected SwiftData records. Individual deletion targets a stable drink UUID. The app saves pending changes before deleting, saves the deletion before updating the in-memory store, and rolls back a failed deletion. These operations delete only drink records, preserving profile settings and goal history. If the bulk reset dismisses Profile after a goal edit, normal Profile-dismissal handling also commits that draft.

Under #115, both paths delegate to `DrinkEntryPersistence.delete`. The caller supplies records belonging to the context. The component saves unrelated pending edits first, captures the records' UUIDs, marks the records for deletion, and explicitly saves. Only after success does it return the captured IDs for `WateredTabView` to remove from the in-memory history; callers do not need to read invalidated records.

An empty record list returns an empty set without saving pending edits or invoking the before-save callback. An already-absent UUID reaches this path through the view's record lookup. If saving pending edits fails, deletion does not begin. If the deletion callback or save fails, the deletion is rolled back and the error propagates; previously saved settings edits remain intact and the in-memory history is not updated.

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

Once iCloud sync is implemented, the intended behaviour is to restore previously synced drink entries, settings, and goal history after reinstall or on another device using the same iCloud account, subject to sync availability. Entries that never reached iCloud cannot be assumed recoverable. Sync timing, deletion propagation, and conflict handling need their own implementation and verification in that milestone.

The [manual persistence checklist and verification record](Testing-Approach#manual-persistence-verification) document what has been checked for [#80](https://github.com/franksedivy/watered/issues/80). Fresh reinstall and device migration are documented expectations, not completed test results.

## iCloud Readiness

CloudKit sync is not implemented in `0.4`. The following assumptions are documented under [#83](https://github.com/franksedivy/watered/issues/83), not a claim that the current schema has passed CloudKit validation.

| Data | Intended treatment |
| --- | --- |
| Drink entries | Sync stored facts with stable identity, amount/unit, timestamps, and provenance. |
| Profile settings | Sync current preferences, including display unit and daily goal. Settings already use SwiftData. |
| Goal history | Retain and sync each committed change independently of the current settings snapshot. |
| Today totals, progress, breakdowns, and Recents | Recompute from retained facts; do not sync separate copies of these derived values. |

Identity and timestamps were established in [#82](https://github.com/franksedivy/watered/issues/82), drink persistence in [#77](https://github.com/franksedivy/watered/issues/77), settings in [#78](https://github.com/franksedivy/watered/issues/78), and goal history in [#93](https://github.com/franksedivy/watered/issues/93). Preserve those boundaries when adding sync.

Apple's SwiftData integration does not support unique constraints and does not synchronize immediately. Stable IDs therefore need a reconciliation strategy; they do not provide a global uniqueness guarantee. Validate the generated schema, attribute defaults/optionality, and any future relationships before enabling CloudKit. Production schema evolution also needs planning. See [Apple's SwiftData sync guidance](https://developer.apple.com/documentation/swiftdata/syncing-model-data-across-a-persons-devices).

The logical settings ID `appSettings` is not a cross-device singleton guarantee. Two devices can independently create settings and initial goal history. Decide how to reconcile them, retain concurrent goal changes, and select the current goal. Device timestamps alone are not an agreed conflict policy. A local settings/history save must not be treated as a guarantee that another device receives both records together.

Current drink deletion is a hard delete under [#91](https://github.com/franksedivy/watered/issues/91). Review framework-managed deletion propagation before deciding whether app-owned tombstones or soft deletion are necessary. Verification must include offline devices and delete-versus-update conflicts.

The `0.5` readiness review is tracked in [#97](https://github.com/franksedivy/watered/issues/97). It does not enable iCloud sync or promise restoration in that milestone.

## HealthKit Mapping Assumptions

HealthKit integration is not implemented in `0.4`. The first integration is optional, export-only, with Watered remaining the source of truth for its manually logged drinks. Reading or importing other HealthKit data requires a separate product decision.

| Watered field or concept | Export assumption |
| --- | --- |
| Entry UUID | Stable Watered identity; a candidate for export deduplication, not the HealthKit sample UUID itself. |
| `drinkTypeID` and saved calculation context | Identify the logged drink and use its saved facts under the approved export policy; do not reinterpret its recipe through the newest catalogue. |
| Amount and unit | Convert to the agreed HealthKit water quantity without using rounded display strings. |
| Saved caffeine estimate (planned) | Map a known estimate to the approved caffeine mass quantity; unknown is not zero. |
| `loggedAt` | Basis for the sample date, not `createdAt`, `updatedAt`, or the time export succeeds. Exact start/end mapping remains part of the export policy. |
| `source` | Remains `manual` after export. Watered provenance, HealthKit sample-source attribution, and export status are separate concepts. |
| Settings and goal history | Remain Watered-owned; not part of the first drink export. |

Apple defines `dietaryWater` as consumed water measured in volume units. Watered's estimated hydration effect is a different concept and must not automatically become that quantity, particularly when an alcohol estimate is negative. Raw drink volume and estimated water content also need an explicit mapping decision. Eligibility for non-water, alcoholic, and unknown-contribution drinks remains unresolved. See [Apple's dietaryWater definition](https://developer.apple.com/documentation/healthkit/hkquantitytypeidentifier/dietarywater).

Agree those rules and examples before coding, under [#95](https://github.com/franksedivy/watered/issues/95).

On 7 October 2026, the planned 0.5 scope was narrowed to hydration and caffeine tracking and expanded explicitly to optional `dietaryCaffeine` export alongside water. Sugar and other nutrition export remain deferred. This is a scope decision, not an implemented integration or a completed quantity/eligibility policy. [Apple's dietaryCaffeine type](https://developer.apple.com/documentation/healthkit/hkquantitytypeidentifier/dietarycaffeine) uses mass units.

One logged drink may produce water and caffeine samples with separate authorization, success, retry and cleanup outcomes. #95/#96 must define unknown/zero handling, per-type identity and partial-failure behaviour. Retrying one failed type must not duplicate the successful type or adopt new catalogue estimates. No historical recalculation/re-export is triggered by a catalogue update.

Export may require sample linkage, status, retry state, and revision metadata. Their storage location is not decided. Evaluate HealthKit's [sync identifier and version metadata](https://developer.apple.com/documentation/healthkit/hkmetadatakeysyncidentifier) for repeatable export rather than assuming each retry should create another sample. Lifecycle and deletion decisions are tracked in [#96](https://github.com/franksedivy/watered/issues/96); no speculative export fields are added in `0.4`.

### Privacy And Failure Boundaries

- Request only the authorization needed for the agreed export types. Export-only does not justify permission to import health data.
- Keep local drink logging available when HealthKit is unavailable, denied, revoked, or temporarily failing. A failed export must not undo a saved drink.
- Keep drink details, health quantities, and sample identifiers out of product analytics. Diagnostic logs should report operational outcomes without exposing health payloads.
- Do not promise that deleting a Watered entry has removed its HealthKit sample until deletion behaviour is implemented and verified.
- Future iCloud sync must define account-change, unavailable-service, and recovery behaviour without treating cloud availability as a requirement for local logging.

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

| Decision | Follow-up in 0.5 |
| --- | --- |
| Export eligibility, quantity, unit conversion, and sample dates | [#95](https://github.com/franksedivy/watered/issues/95) |
| Export metadata location, authorization, initial-history export, retries, duplicate prevention, and deletion behaviour | [#96](https://github.com/franksedivy/watered/issues/96) |
| CloudKit schema validation, settings reconciliation, concurrent goals, and deletion propagation | [#97](https://github.com/franksedivy/watered/issues/97) |

These tickets require review of recommendations before adopting new policy. The CloudKit ticket is a readiness review, not a commitment to ship sync in `0.5`. HealthKit import and the eventual iCloud implementation remain separately scoped future work.
