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
- `WateredRootView.swift` provides a named root view instead of using a generic template-style `ContentView`.

`ContentView` has been removed.

### Top-Level App Navigation

- `WateredTabView.swift` owns the native `TabView`.
- `WateredTabView.swift` owns the shared in-memory store and coordinates loading and saving SwiftData records.

Current state includes:

- selected tab
- logged drink entries in `WateredStore`, loaded from persistent history
- Add Drink sheet visibility
- Profile sheet visibility
- selected display unit and daily goal, loaded from persistent settings
- the uncommitted Profile goal draft
- Add Drink save-error presentation

This state lives above Today, Add Drink, and Profile because those screens need access to shared app-level values.

Today needs the drink entries and selected display unit.

Add Drink needs the selected display unit so its predefined volume options match the user's current unit preference.

Profile needs to update the selected display unit.

`WateredStore` owns the in-memory drink collection; SwiftData owns its persisted records. `AppSettings` and `PersistentAppSettings` represent current settings. See [Persistence](Persistence) for storage and goal-history details.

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

Display-unit changes are saved through the parent. The final goal draft is committed on Profile dismissal, with a history record when the goal changes.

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

`WateredTabView.persistDrinkEntry` inserts and explicitly saves each submission. On failure it rolls back pending context changes and rethrows. The handler updates the store and records analytics only after this operation succeeds; the parent owns dismissal and the alert.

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

Logs should describe meaningful state changes and responsibility boundaries, such as navigation changes, display-unit changes, Add Drink opening, form submission, recent-drink submission, and entries being added to app state.

Logs should avoid noisy SwiftUI render tracing from computed properties unless that is intentionally being investigated.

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
- Decide how debug logging should behave in production builds.
- Review whether `HydrationSummaryViewData` should remain view data or evolve into a fuller view model later.
- Review actor-isolation warnings and `await` usage as Swift 6 adoption tightens.
