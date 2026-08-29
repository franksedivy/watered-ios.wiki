Watered currently uses a simple model-first architecture.

The goal is to keep calculation, formatting, and SwiftUI layout separate.

## App Flow

* `WateredApp` starts the app.

* `ContentView` creates temporary sample data and displays a basic summary screen.

* `HydrationTracker` calculates the current hydration state from drink entries and a daily goal.

* `HydrationSnapshot` captures that calculated state at one point in time.

* `HydrationSummaryViewData` converts the snapshot into display-ready strings and progress values.

* `ContentView` displays those prepared values.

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

## SwiftUI View File Structure

SwiftUI views in Watered should tell a clear story from top to bottom.

For parent screen views, prefer this order:

1. State owned by the view
2. Configuration needed by the view
3. Appearance/styling helpers used by the view
4. Derived display data
5. Top-level view conditions or screen mode selection
6. Body
7. User actions
8. Child view routing or helper view builders

The goal is for a parent view to read like a screen coordinator:

- what state does it own?
- what does it need to be configured?
- what visual appearance does it apply?
- what display data does it prepare?
- what mode/state is active?
- what does it render?
- what can the user do?
- which child view should be shown?

Child views should be smaller and may use a simpler structure:

1. Input properties
2. Body
3. Private helper views or formatting helpers, if needed

A child view should usually own its local layout and typography, but it should not own parent screen state, model calculations, or routing decisions.

This structure is a guide, not a rigid rule. If a file reads more clearly with a slightly different order, clarity wins.

## Current Known Cleanup

- Move sample data out of `ContentView`
- Decide whether `HydrationSummaryViewData` becomes part of a view model later
- Review actor-isolation warnings and `await` usage in tests
- Remove or redesign `WateredDebug`