Watered uses tests to protect model behaviour as the app grows. The project is being built in small, testable steps.

## Why Tests Matter Here

Hydration calculations can easily become confusing because the app separates:

- raw liquid consumed
- estimated hydration contribution
- remaining hydration
- display formatting
- temporary UI state

Tests help make those distinctions explicit.

## Current Test Areas

### DrinkAmount

Tests amount formatting and conversion into Foundation measurements.

### DrinkType

Tests each drink type's hydration contribution assumption.

### DrinkEntry

Tests that one logged drink stores type, amount, date, and estimated hydration contribution.

### AddDrinkDraft

Tests that selected Add Drink form values can be converted into a real `DrinkEntry`.

This keeps the conversion from UI state to model data outside SwiftUI.

### HydrationTracker

Tests the core calculations:

- total raw liquid volume
- total hydration contribution volume
- remaining hydration volume
- drink breakdown grouped by type
- unknown hydration behaviour

### HydrationSnapshot

Tests progress toward the hydration target.

This includes both:

- actual hydration progress, which can go below `0` or above `1`
- visual hydration progress, which is clamped for SwiftUI progress views

### VolumeCalculation

Tests centralised conversion into and out of the model calculation unit.

### Formatters

Tests display formatting for volume and progress.

### HydrationSummaryViewData

Tests that model values are turned into display-ready text without moving calculations into SwiftUI.

This includes:

- total liquid display text
- hydration goal display text
- remaining hydration display text
- progress display text
- visual progress value
- drink breakdown rows
- hydration impact percentages
- hydration impact styles

### Today And Add Drink UI Smoke Tests

Watered has lightweight UI tests for the Today screen and the first Add Drink flow.

These tests are intentionally smoke-level.

They verify that:

- the app launches into Today
- the add-drink action exists
- tapping the add-drink action opens the Add Drink sheet
- submitting the default Add Drink form updates Today
- selecting a different predefined volume updates the submitted amount
- adding several drinks keeps the Today flow usable
- tapping a recent-drink shortcut submits directly and closes the sheet

These tests use accessibility identifiers rather than visual layout assertions.

Current identifiers include:

- `todayScreen`
- `addDrinkActionButton`
- `addDrinkSubmitButton`
- `addDrinkVolumePicker`
- `addDrinkRecentsScrollView`
- `todayTotalAmountText`

The smoke tests should not assert:

- exact colours
- exact typography
- exact layout
- exact recent-drink labels while recent data is still placeholder-based
- exact hydration totals beyond the behaviour being tested
- screenshots

`WateredUITestsLaunchTests.swift` is still the original Xcode launch screenshot template and is not part of the active smoke-test coverage.

## Alcohol Model Tests

The test suite covers the first alcohol hydration model.

Current alcohol tests prove that:

- beer has positive but reduced hydration contribution
- cider follows the same first-pass alcohol formula as beer
- wine has negative hydration contribution with the current default ABV
- spirits have negative hydration contribution
- raw liquid totals still include alcoholic drinks at full volume
- hydration totals use net hydration contribution
- negative alcohol contribution increases remaining hydration
- drink breakdown rows can display hydration impact text

## Testing Principle

Each test should tell one plain story:

```text
Given some input,
when one behaviour runs,
then one expected result is true.
```

Tests should protect behaviour without freezing visual design too early.
