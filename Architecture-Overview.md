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

See [[Persistence]] for transaction behaviour and historical-data rules.

### Model And Catalogue

Domain models represent drink entries, amounts, units, goals and contribution rules. Calculations keep raw liquid volume separate from estimated hydration contribution and retain unknown values rather than treating them as zero. Foundation measurements support unit-aware calculations.

Snapshots collect calculated results for consumers without owning UI layout.

The catalogue has a bundled JSON contract, validation, lookup and local loader. It is not yet connected to the logging and saved-entry flows, which still use the existing drink types. See [[Hydration Model]] and [[Drink Types And Contributions]] for details.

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

## Cleanup And Open Questions

- **Catalogue integration:** connect saved entries, Add Drink and Recents to catalogue identities and preserve the estimates recorded at logging. [#103](https://github.com/franksedivy/watered-ios/issues/103), [#104](https://github.com/franksedivy/watered-ios/issues/104).
- **Add Drink timing:** define date/time editing before implementation. [#69](https://github.com/franksedivy/watered-ios/issues/69) captures the design work.
- **Volume entry:** are predefined volumes sufficient, or is custom input needed?
- **Native add-action placement:** evaluate whether system tab placement can replace the custom overlay without compromising the sheet interaction. [#94](https://github.com/franksedivy/watered-ios/issues/94).
- **Shared styling:** establish app-wide colour, typography and theme tokens.
- **Save isolation:** a failed drink insertion currently rolls back all pending changes in its shared context. Review how to protect unrelated edits; see [Persistence](Persistence#drink-submission-and-save-failure).
- **View-data responsibilities:** keep formatting separate from interaction state; revisit a fuller view model only if screen coordination becomes difficult to manage.

## Further Detail

- [[Persistence]] - storage, settings and history.
- [[Hydration Model]] - calculations and units.
- [[Drink Types And Contributions]] - catalogue and contribution rules.
- [[Analytics And Privacy]] - product events and privacy.
- [[Testing Approach]] - verification and development test configuration.
