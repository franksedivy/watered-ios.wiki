Watered uses tests to protect model behaviour as the app grows.
The project is being built in small, testable steps.

## Why Tests Matter Here
Hydration calculations can easily become confusing because the app separates:
- raw liquid consumed
- estimated hydration contribution
- remaining hydration
- display formatting

Tests help make those distinctions explicit.

## Current Test Areas
### DrinkAmount
Tests amount formatting and conversion into Foundation measurements.

### DrinkType
Tests each drink type's hydration contribution assumption.

### DrinkEntry
Tests that one logged drink stores type, amount, date, and estimated water volume.

### HydrationTracker
Tests the core calculations:
- total raw liquid volume
- total estimated water volume
- remaining hydration volume
- drink breakdown grouped by type
- unknown hydration behaviour

### HydrationSnapshot
Tests progress toward the hydration target.

### VolumeCalculation
Tests centralised conversion into and out of the model calculation unit.

### Formatters
Tests display formatting for volume and progress.

### HydrationSummaryViewData
Tests that model values are turned into display-ready text without moving calculations into SwiftUI.

## Testing Principle
Each test should tell one plain story:
Given some input, when one behaviour runs, then one expected result is true.