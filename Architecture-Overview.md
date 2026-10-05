Watered uses a model-first architecture. The goal is to keep calculation, formatting, temporary app state, and SwiftUI layout separated enough that each part has a clear job.

## App Flow

Watered currently flows like this:

1. `WateredApp` starts the SwiftUI app.
2. `WateredRootView` provides the named root view for the app.
3. `WateredTabView` owns native tab navigation, sheet routing, `WateredStore`, and the connection to persisted drinks and settings.
4. `TodayView` receives today's entries, display unit, and daily goal as input.
5. The floating add action opens `AddDrinkView` as a bottom sheet.
6. `AddDrinkView` collects a drink type and predefined volume, or submits a recent-drink shortcut.
7. `AddDrinkDraft` and `RecentDrinkOption` convert UI selections into real `DrinkEntry` values.
8. `WateredTabView` delegates submission to `DrinkSubmissionHandler`, which saves through the supplied persistence operation before updating `WateredStore` and recording analytics. The parent closes the sheet on success or presents an error on failure.
9. `HydrationTracker` calculates the current hydration state from drink entries and a daily goal.
10. `HydrationSnapshot` captures that calculated state at one point in time.
11. `HydrationSummaryViewData` converts the snapshot into display-ready strings, progress values, and breakdown rows.
12. Today state views display those prepared values.

The current guiding principle remains:

1. Models calculate.
2. Snapshots summarise.
3. View data prepares.
4. Views display.

## Current Layers

### App Entry

- `WateredApp.swift` starts the SwiftUI app and opens `WateredRootView`.
- It registers the SwiftData models for drinks, current settings, and goal history. Debug UI tests can request isolated in-memory storage; normal launches use local persistent storage.
- `AppLaunchConfiguration` interprets launch arguments. `WateredApp` uses it to select storage and, in Debug builds, retains a `DebugSaveFailureController` in app-level state.
- `WateredRootView.swift` provides a named root view instead of using a generic template-style `ContentView`.

`ContentView` has been removed.

### Top-Level App Navigation

- `WateredTabView.swift` owns the native `TabView`.
- The visible tabs are Today and Stats. Stats currently uses the file named `LearnView.swift`.
- `WateredTabView.swift` owns the shared in-memory store and coordinates loading and saving SwiftData records.

Current state includes:

- selected tab
- logged drink entries in `WateredStore`, loaded from persistent history
- Add Drink sheet visibility
- Profile sheet visibility
- selected display unit and daily goal, loaded from persistent settings
- the uncommitted Profile goal draft
- Add Drink save-error presentation
- display-unit save-error presentation inside Profile
- the active local calendar day and goal-save error presentation

This state lives above Today, Add Drink, and Profile because those screens need access to shared app-level values.

Today needs the drink entries and selected display unit.

Add Drink needs the selected display unit so its predefined volume options match the user's current unit preference.

Profile needs to update the selected display unit.

`WateredStore` owns the in-memory drink collection; SwiftData owns its persisted records. `AppSettings` and `PersistentAppSettings` represent current settings. See [Persistence](Persistence) for storage and goal-history details.

### Persistence Loading

On appearance, `WateredTabView` maps its queried drink records into `WateredStore` and loads or creates settings through `AppSettingsPersistence`. Changes to the drink query trigger a store reload. Records with unrecognised type, unit, or source identifiers are skipped during mapping and counted in the debug log; they are not deleted from disk.

Settings loading applies the saved display unit and current goal. First-run settings and initial goal history are saved together. A settings load or mapping failure leaves the current UI values unchanged and is logged. This is not a general recovery or migration mechanism.

Under [#114](https://github.com/franksedivy/watered-ios/issues/114), drink insertion and deletion delegate to `DrinkEntryPersistence` (#115), display-unit writes delegate to `AppSettingsPersistence` (#116), and Debug save-failure configuration is supplied from app startup (#117). Drink-query observation, initial store loading, and presentation/state coordination remain in the view. Settings are loaded through `AppSettingsPersistence.loadOrCreate`; the tab view no longer owns a settings query or directly mutates its records.

### Drink Persistence Operations

`DrinkEntryPersistence` is a main-actor component that inserts or deletes drink records, explicitly saves the supplied context, and rolls back a failed operation. It does not update `WateredStore`, present UI, or emit product analytics.

Deletion saves pending context changes first and captures the selected records' UUIDs before saving invalidates those records. It returns the deleted IDs only after success; `WateredTabView` then updates the in-memory history. Empty deletion returns an empty set without saving pending changes.

Insertion retains the existing whole-context rollback behaviour. A failed insertion save can discard unrelated unsaved changes in the supplied context. Protecting those changes is a separate follow-up, not part of the extraction.

### Today View

- `TodayView.swift` coordinates the Today screen.
- It receives drink entries and selected display unit from `WateredTabView`.
- It receives the persisted daily goal from the app shell rather than owning it.
- It builds the tracker and summary view data.
- It chooses which Today screen state should be displayed.

Today screen states are separated into their own files:

- `EmptyTodayView.swift`
- `FirstDrinkTodayView.swift`
- `InProgressTodayView.swift`
- `GoalReachedTodayView.swift`

These state views display their assigned state. They do not decide which state is active.

### Local Calendar Day

`TodayCalendarDay` holds the active date and calendar. `WateredTabView` filters the store's full history for that local day before passing entries to Today. It listens for `UIApplication.significantTimeChangeNotification` and refreshes the active date when notified, including the day-change path implemented under #90.

Refreshing Today does not delete yesterday's drinks or reset persisted history. Stats and Recents continue to use the full history. The helper currently captures its calendar at initialisation and refreshes only its date; this should not be read as a guarantee that every runtime time-zone or background/resume scenario has been verified.

### Stats And Deletion

`LearnView` currently presents Stats: a date-grouped list of retained drinks, newest first. `StatsDrinkEntryDetailView` shows the amount, type, source, UUID, and logged/created/updated timestamps.

Individual deletion is available outside Debug builds. The detail view requests deletion by UUID, dismisses after success, and presents an error after failure. The parent finds matching stored records and delegates deletion to `DrinkEntryPersistence`; the detail view does not own persistence. The separate bulk history reset in Profile is Debug-only and uses the same persistence operation. See [Persistence](Persistence#drink-deletion) for save and rollback behaviour.

### Today Shared Views

Reusable Today display pieces live separately from the state views:

- `TodaySummaryView.swift` displays the main amount, daily goal, and progress.
- `TodayProgressView.swift` displays hydration progress.
- `TodayDrinkBreakdownView.swift` displays grouped drink breakdown rows.
- `TodayScreenMode.swift` defines the named Today states.
- `TodayAppearance.swift` holds Today-level appearance values such as gradients and shared padding.

This keeps `TodayView` focused on coordination rather than layout details.

### Profile

- `ProfileView.swift` shows the Profile sheet with a segmented display-unit picker and daily-goal stepper.
- The selected unit and goal draft are passed in as bindings from `WateredTabView`.

Profile can change the unit, but it does not own the unit state.

Profile's display-unit binding calls `WateredTabView.commitDisplayUnit`, which explicitly saves through `AppSettingsPersistence.saveDisplayUnit` before applying the selection to app state. A failed save keeps the previous selection and presents an alert inside Profile. Unchanged units produce no writes; loading saved settings updates runtime state without invoking the binding's setter.

The final goal draft is still committed only when Profile closes, with a history record when the goal changes. Its save-error alert is attached outside the sheet so it can appear after dismissal. Unit selection and goal editing intentionally have different commit points. See [Persistence](Persistence#settings-loading-and-display-unit-saves) for transaction boundaries.

### Add Drink

- `AddDrinkActionButton.swift` shows the prominent add-drink action near the tab bar.
- `AddDrinkView.swift` shows the first real Add Drink sheet.
- `AddDrinkPillRow.swift` provides the shared horizontally scrolling pill row used by recent drinks and drink types.
- `AddDrinkDraft.swift` converts selected form values into a `DrinkEntry`.
- `RecentDrinkOption.swift` represents complete recent-drink shortcuts that can submit directly.
- `AddDrinkSubmissionMethod.swift` distinguishes form and recent-drink interactions without coupling the sheet to analytics.
- `DrinkSubmissionHandler.swift` coordinates persistence, store updates, and successful submission events.

The current Add Drink flow is intentionally still small, but it now creates real app model data.

Tapping the floating add button opens the Add Drink sheet.

The sheet currently supports:

- selecting a drink type
- selecting a predefined volume in the active display unit
- submitting with the checkmark action
- tapping a recent-drink shortcut to submit immediately
- closing the sheet after a drink entry is successfully saved
- showing a save-error alert while retaining the form for retry

Recent drinks are derived by `WateredStore` from saved history and exposed as `RecentDrinkOption` values. The section is hidden when no options exist.

The initial sheet height is smaller without Recents and taller when shortcuts exist; both configurations allow expansion to full height.

`WateredTabView.persistDrinkEntry` delegates insertion and explicit saving to `DrinkEntryPersistence.save`. On failure, the persistence component rolls back pending context changes and rethrows. The handler updates the store and records analytics only after this operation succeeds; the parent owns dismissal and the alert. The view forwards the before-save callback supplied at app startup; it does not read test arguments or track simulated failures.

The change-time affordance, full drink catalogue, custom volume entry, and Add Drink settings/configuration screen remain future work.

### Model

- `DrinkAmount.swift` represents a quantity of liquid using a value and `LiquidUnit`.
- `LiquidUnit.swift` defines the volume units Watered supports.
- `DrinkType.swift` represents drink types and their hydration contribution rules.
- `DrinkEntry.swift` represents one logged drink.
- `DrinkBreakdown.swift` represents grouped totals by drink type.
- `HydrationGoal.swift` represents the daily hydration target.
- `HydrationTracker.swift` performs the core calculations.
- `HydrationSnapshot.swift` captures calculated state for the UI layer.
- `AddDrinkDraft.swift` represents Add Drink form selections before they become a logged drink.
- `RecentDrinkOption.swift` represents a complete recent-drink shortcut.

The model uses `Measurement<UnitVolume>` so Watered can rely on Foundation for unit-aware volume values.

### View Data And Formatting

- `HydrationSummaryViewData.swift` prepares model output for SwiftUI.
- `VolumeFormatter.swift` formats volume measurements.
- `ProgressFormatter.swift` formats progress values.
- `VolumeCalculation.swift` centralises the internal calculation unit.

This layer keeps formatting and display preparation out of SwiftUI views.

Views should not calculate hydration totals, remaining hydration, contribution values, or progress percentages directly.

### Debug Logging

- `WateredDebug.swift` currently provides the `wateredLog` helper.

Debug logging is used to make app behaviour visible while learning and prototyping.

`wateredLog` writes through `OSLog.Logger` in Debug builds and is a no-op in Release builds. These development logs are not forwarded to a reporting service.

Logs should describe meaningful state changes and responsibility boundaries, such as navigation changes, display-unit changes, Add Drink opening, form submission, recent-drink submission, and entries being added to app state.

Logs should avoid noisy SwiftUI render tracing from computed properties unless that is intentionally being investigated.

### Debug Save-Failure Configuration

`AppLaunchConfiguration.swift` lives in App and interprets the launch arguments for both build configurations. Debug failure requests require `-uiTestingInMemory` plus the corresponding `-uiTestingFailFirstDrinkSave` or `-uiTestingFailFirstDisplayUnitSave` flag. Release ignores all three flags and uses persistent storage.

`DebugSaveFailureController.swift` lives in Debug and is compiled only in Debug builds. `WateredApp` retains one controller across view updates and supplies its two callbacks through `WateredRootView` to `WateredTabView`. Each configured failure is consumed independently before throwing, allowing a retry to succeed. The persistence operations invoke those callbacks after mutation and before saving, preserving rollback coverage.

Release uses the callbacks' empty defaults and does not construct a failure controller. This is a small UI-test hook, not a general fault-injection framework. See [Testing Approach](Testing-Approach#launch-configuration-and-failure-controller).

### Analytics

Watered does not currently ship production analytics.

Analytics is documented separately in [[Analytics And Privacy]] because it has product, privacy, App Store, and architecture implications.

The app-owned analytics boundary is implemented in `0.4` under #85, without a provider SDK or network transport.

- `AnalyticsEvent` defines `addDrinkOpened` and `drinkAdded(method:)`, with `form` and `recent` as the only method values.
- `AnalyticsClient` defines the main-actor `track(_:)` boundary.
- `DebugAnalyticsClient` writes events through `wateredLog` and is compiled only in Debug builds.
- `NoOpAnalyticsClient` performs no analytics work and is selected in Release builds.

`WateredApp` selects the implementation and injects it through `WateredRootView` into `WateredTabView`. No-argument root and tab initialisers use the no-op client, including previews.

Under #86, the floating add action records `addDrinkOpened`. `DrinkSubmissionHandler` receives the injected client, saves the submitted entry, updates the store, and then records `drinkAdded(method:)`. Save failures and loading existing records do not emit addition events.

Analytics should not be emitted from model computed properties or formatting helpers. Leaf views and model objects remain independent of any provider SDK. A future adapter can implement `AnalyticsClient` after provider and privacy decisions are complete.

## SwiftUI View File Structure

SwiftUI views in Watered should tell a clear story from top to bottom.

For parent screen views, prefer this order:

1. State owned by the view.
2. Configuration needed by the view.
3. Appearance or styling helpers used by the view.
4. Derived display data.
5. Top-level view conditions or screen mode selection.
6. Body.
7. User actions.
8. Child view routing or helper view builders.

The goal is for a parent view to read like a screen coordinator:

- what state does it own?
- what does it need to be configured?
- what visual appearance does it apply?
- what display data does it prepare?
- what mode or state is active?
- what does it render?
- what can the user do?
- which child view should be shown?

Child views should be smaller and may use a simpler structure:

1. Input properties.
2. Body.
3. Private helper views or styling helpers, if needed.
4. Preview.

A child view should usually own its local layout and typography, but it should not own parent screen state, model calculations, or routing decisions.

This structure is a guide, not a rigid rule. If a file reads more clearly with a slightly different order, clarity wins.

## Current Known Cleanup

- Add real change-time/date selection to Add Drink.
- Add the real drink catalogue destination for choosing from all drink types.
- Decide whether custom volume entry is needed beyond predefined values.
- Establish app-wide colour, typography, and theme tokens.
- Address the existing whole-context insertion rollback limitation separately from the extractions under [#114](https://github.com/franksedivy/watered-ios/issues/114).
- Review whether `HydrationSummaryViewData` should remain view data or evolve into a fuller view model later.
- Keep future Swift language-mode changes separate from SDK upgrades. The #88 warning cleanup is complete; current language-mode settings are recorded in [Decision Log](Decision-Log#target-the-latest-stable-ios-release).
