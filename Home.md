Welcome to the Watered project Wiki.

Watered is an iOS hydration tracker built as a Swift and SwiftUI learning project. The app is being built model-first: core behaviour first, richer UI later.

## Current Focus

The current milestone is `0.4 Persistence`, which moves Watered from temporary in-memory state to locally persisted app-owned data.

This includes:

* saving logged drink entries locally
* restoring drink entries after app restart
* persisting display unit and hydration goal settings
* deriving recent drinks from saved history
* shaping data for future iCloud sync and HealthKit integration
* recording the first privacy-aware product events locally through the app-owned analytics boundary

## Wiki Pages

- [[Architecture Overview]]
- [[Hydration Model]]
- [[Drink Types And Contributions]]
- [[Persistence]]
- [[Analytics And Privacy]]
- [[Research Notes]]
- [[Testing Approach]]
- [[Decision Log]]
- [[Design Engineer's Diary]]

## Guiding Principle
1. Models calculate.
2. Snapshots summarise.
3. View data prepares.
4. Views display.
