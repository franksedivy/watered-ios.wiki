Welcome to the Watered project Wiki.

Watered is an iOS hydration tracker built as a Swift and SwiftUI learning project. The app is being built model-first: core behaviour first, richer UI later.

## Current Focus

The current milestone is `0.3 Add Drink Flow`, which turns Watered from a read-only Today prototype into an app that can create real drink entries from the UI.

This includes:

* opening Add Drink from the floating add action
* selecting a drink type
* selecting a predefined volume in the active display unit
* submitting the selected drink into Today
* using recent-drink shortcuts for direct submission
* keeping temporary state in memory until persistence is introduced

## Wiki Pages

- [[Architecture Overview]]
- [[Hydration Model]]
- [[Drink Types And Contributions]]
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
