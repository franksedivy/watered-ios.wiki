Watered currently uses a simple model-first architecture.

The goal is to keep calculation, formatting, and SwiftUI layout separate.

## App Flow

`WateredApp` starts the app.

`ContentView` creates temporary sample data and displays a basic summary screen.

`HydrationTracker` calculates the current hydration state from drink entries and a daily goal.

`HydrationSnapshot` captures that calculated state at one point in time.

`HydrationSummaryViewData` converts the snapshot into display-ready strings and progress values.

`ContentView` displays those prepared values.

## Current Layers

### App Entry

`WateredApp.swift`

Starts the SwiftUI app and opens `ContentView`.

### View

`ContentView.swift`

Displays the current read-only Today screen.

Current sample data still lives directly in the view. This is temporary.

### Model

`DrinkAmount.swift`

Represents a quantity of liquid using a value and `LiquidUnit`.

`DrinkType.swift`

Represents the type of drink and its current hydration contribution assumptions.

`DrinkEntry.swift`

Represents one logged drink.

`HydrationGoal.swift`

Represents the daily hydration target.

`HydrationTracker.swift`

Performs the core calculations.

`HydrationSnapshot.swift`

Captures calculated state for the UI layer.

`DrinkBreakdown.swift`

Represents grouped totals by drink type.

### Formatting

`VolumeFormatter.swift`

Formats volume measurements for display.

`ProgressFormatter.swift`

Formats progress values as percentages.

`HydrationSummaryViewData.swift`

Prepares snapshot data for SwiftUI.

## Current Known Cleanup

- Move sample data out of `ContentView`
- Decide whether `HydrationSummaryViewData` becomes part of a view model later
- Review actor-isolation warnings and `await` usage in tests
- Remove or redesign `WateredDebug`