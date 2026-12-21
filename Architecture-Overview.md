## Product Principles

Watered is a private, offline-first hydration tracker. Its architecture keeps everyday logging dependable while allowing the drink catalogue, calculations and interface to evolve independently.

- **Local-first:** logging and saved history do not depend on a network connection.
- **Clear responsibilities:** navigation, persistence, calculations and presentation have distinct roles.
- **Native foundations:** use SwiftUI and system controls by default; introduce custom behaviour for a clear product reason.
- **Honest estimates:** distinguish recorded drink amounts from estimated hydration effects and unknown values.
- **Testable behaviour:** keep calculations independent of views and dependencies explicit at action boundaries.

The guiding principle is: **models calculate, snapshots summarise, view data prepares, views display.**

## App Flow

1. The app loads saved drinks and settings into shared runtime state.
2. Today shows the current local day's progress; Stats exposes saved history; Profile manages preferences.
3. Add Drink creates an entry from the form or a recent-drink shortcut.
4. The app saves the entry before updating shared state and closing the sheet. A failed save keeps the form available for retry.
5. Models recalculate the summary, view data formats it, and SwiftUI updates the screen.

A new calendar day changes which entries Today displays; it does not clear saved history.

## Current Layers

### App And Navigation

The app entry point configures storage and shared dependencies. The navigation layer coordinates tabs, sheets, alerts and user actions, delegating persistence and calculations to their owning components.

Parent screens own shared presentation state and routing. Child views receive inputs and report actions; they own their local layout rather than the wider flow.

### State And Persistence

SwiftData stores drinks, settings and goal-change history. The observable runtime store holds loaded drink entries and derives daily selections and recent-drink shortcuts.

Persistence components handle loading, saving and deletion. They report results to the caller rather than presenting UI or updating the runtime store themselves. The coordinating layer applies successful changes and handles errors.

See [Local storage](Hydration-Data#local-storage) for transaction behaviour and historical-data rules.

### Model And Catalogue

Domain models represent drink entries, amounts, units, goals and contribution rules. Calculations keep raw liquid volume separate from estimated hydration contribution and retain unknown values rather than treating them as zero. Foundation measurements support unit-aware calculations.

Hydration snapshots summarise calculated results for display. A saved catalogue snapshot has a separate role: preserving the facts captured when a drink was logged.

The bundled JSON catalogue supplies 60 drinks across ten categories. Add Drink resolves selections into saved snapshots; history uses those snapshots without consulting newer recipes. Recents offers supported preparations and creates new entries using current rules. See [[Hydration Model]] and [[Drink Types And Contributions]] for details.

### View Data And Formatting

View data converts model snapshots into display-ready summaries, progress values and breakdown rows. Shared formatters apply the selected volume unit and consistent numeric presentation.

Views render prepared values; they do not calculate hydration totals or contribution rules. Changing display units changes presentation, not the underlying logged amount.

### Views And Appearance

Today selects an empty, first-drink, in-progress or goal-reached presentation from the prepared state. Shared components provide consistent summaries, progress and drink breakdowns.

Add Drink, Profile and Stats handle their own interactions while leaving persistence and shared-state coordination to the parent. Appearance values and reusable layout components stay separate from domain calculations.

## File Structure

The project groups code by responsibility: app setup, models, catalogue loading, persistence, runtime state, view data, utilities and feature-based views. Tests are grouped around the behaviour they verify.

Within a parent SwiftUI view, prefer:

1. Inputs and owned state.
2. Derived display data and appearance helpers.
3. Body.
4. Actions and child-view helpers.
5. Previews.

Child views usually need only inputs, a body, small helpers and previews. Keep files focused on a coherent responsibility; the structure is a guide, not a reason to add unnecessary layers.

## Optional Apple Health export

The normal iPhone export flow requests write permission for water, caffeine and alcohol, with no Health read access. Only new eligible iPhone logs create export work on that device. A separate coordinator processes frozen per-type payloads, retries failures and handles deletion cleanup. Health failure never undoes a saved drink.

## Shared history in 0.7

Each device reads and writes a local SwiftData replica. Private CloudKit carries saved drink snapshots, goal history and settings including display units and Watch choices. Release devices use Production. Debug Watch and the iPhone Development replica use Development. WatchConnectivity reports pairing for Profile. CloudKit delivers the choices.

Today and Add share the Watch store. The complication reads a separate summary. On iPhone, imports and foreground refreshes update derived views. Matching drink IDs appear once. A retained deletion marker hides all copies even after Health cleanup. A missing row during import cannot establish deletion.

History and iPhone Health work use separate stores. The history commit determines save success. Reconciliation resumes pending local work without creating jobs for imports. See [recovery limits](Hydration-Data#deletion-and-recovery) and the [implementation map](https://github.com/franksedivy/watered-ios/blob/main/Docs/ARCHITECTURE.md).

## Further Detail

- [Local storage](Hydration-Data#local-storage) - storage, settings and history.
- [[Hydration Model]] - calculations and units.
- [[Drink Types And Contributions]] - catalogue and contribution rules.
- [[Analytics And Privacy]] - product events and privacy.
- [[Testing Approach]] - verification and development test configuration.

## iPhone widgets

The app publishes a small daily summary for small/medium Home Screen and circular Lock Screen widgets. The extension reads that cache; it does not open the primary database or export to Health. Current ownership, refresh, navigation and protection contracts belong in the [widget architecture](https://github.com/franksedivy/watered-ios/blob/main/Docs/ARCHITECTURE.md#widget-summary-boundary-189).
