Welcome to the Watered project Wiki.

Watered is an iOS hydration tracker built as a Swift and SwiftUI learning project. The app is being built model-first: core behaviour first, richer UI later.

## Current Focus

The current milestone is `0.4 Persistence & Analytics`. Implementation is complete and the milestone is in documentation and release review.

This includes:

* saving logged drink entries locally
* restoring drink entries after app restart
* persisting display unit and hydration goal settings
* retaining committed hydration goal changes as separate history
* deriving recent drinks from saved history
* filtering Today by local calendar day and inspecting or deleting entries in Stats
* shaping data for future iCloud sync and HealthKit integration
* recording the first privacy-aware product events locally through the app-owned analytics boundary

Storage is local-only. HealthKit, iCloud sync, and production analytics collection are not implemented. The planned `0.5` milestone covers the drink catalogue and optional HealthKit export; it is not part of the current implementation.

## Wiki Pages

- [[Architecture Overview]]
- [[Hydration Model]]
- [[Drink Types And Contributions]]
- [[Persistence]]
- [[Analytics And Privacy]]
- [[Research Notes]]
- [[Research: Alcohol And Hydration]]
- [[Testing Approach]]
- [[Decision Log]]
- [[Design Engineer's Diary]]

## Guiding Principle
1. Models calculate.
2. Snapshots summarise.
3. View data prepares.
4. Views display.
