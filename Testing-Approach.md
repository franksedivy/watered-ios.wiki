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

### Persistence Mapping And Store Behaviour

The `0.4` tests cover:

- mapping drink entries into persistent records and back, including UUIDs, volumes, units, dates, and source metadata
- rejecting an unknown stored drink-type identifier
- mapping display units and hydration goals into persistent settings and back
- rejecting unknown stored display-unit or goal-unit identifiers
- choosing first-run units from the locale
- loading drink entries into `WateredStore` and adding entries
- local-calendar-day filtering and refreshing the active Today date without deleting history
- deriving recent drinks from history, including empty history, ordering, and deduplication

Mapping tests verify conversion between model values. They do not, by themselves, prove a disk write or recovery after app termination.

### Hydration Goal History

Mapping tests cover goal identity, amount, unit, timestamp, and source, including rejection of unknown unit/source identifiers.

`AppSettingsPersistenceTests.swift` covers actual save operations in an isolated in-memory SwiftData container:

- loading twice creates only one settings record and one initial default-goal record
- a changed goal updates settings and appends manual history without replacing the initial record
- an unchanged goal leaves history and timestamps untouched
- changing only the goal's stored unit still records a change; this is distinct from changing the display-unit preference

The tests read saved records through a separate context. They do not prove recovery from a disk-backed store after app termination.

`ProfileUITests.swift` checks repeated stepper edits followed by swipe dismissal and reopening Profile. It verifies that the final selected goal is retained, but does not inspect history counts or intermediate writes.

On 27 September 2026, Frank reported all four persistence tests, the Profile UI test, and the full suite green. He also confirmed that a changed goal survives dismissing Profile, terminating the app, and reopening it. This restart check confirms the current goal, not direct inspection of historical rows after relaunch.

Historical-row recovery across restart, forced-save failure/rollback, and history-specific retention assertions after drink deletion have not been directly verified by these tests. The deletion code targets drink records only; the existing reset UI test checks current settings, not historical rows.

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

### Today, Add Drink, Profile And Deletion UI Tests

Watered has launch smoke tests and focused UI regression tests for Today, Add Drink, Profile, and deletion.

These tests exercise user-visible behaviour without asserting visual design.

They verify that:

- the app launches into Today
- the add-drink action exists
- tapping the add-drink action opens the Add Drink sheet
- submitting the default Add Drink form updates Today
- selecting a different predefined volume updates the submitted amount
- adding several drinks keeps the Today flow usable
- tapping a recent-drink shortcut submits directly and closes the sheet
- deleting one of two identical drinks leaves the other and updates Today's total
- dismissing the deletion confirmation leaves the drink untouched and its detail screen open
- the Debug-only history reset clears Stats and Recents and dismisses Profile
- the history reset preserves customised display units and hydration goal
- repeated Profile goal edits retain the final selection after swipe dismissal and reopening

These tests use accessibility identifiers rather than visual layout assertions.

The existing `WateredUITests` use `launchIsolatedApp()` to supply `-uiTestingInMemory` and an English/UK locale. `ProfileUITests` supplies the same launch arguments directly. This gives each test a clean store and predictable units. The tests exercise the app's persistence actions against an in-memory SwiftData container, not durable storage across launches.

Native confirmation dialogs can appear as popovers without a visible Cancel button. The cancellation test dismisses outside the popover and verifies that no deletion occurs. Some native actions expose nested accessibility buttons; queries follow the inspected hierarchy rather than assuming every action is a single button node.

Current identifiers include:

- `todayScreen`
- `addDrinkActionButton`
- `addDrinkSubmitButton`
- `addDrinkVolumePicker`
- `addDrinkRecentsScrollView`
- `todayTotalAmountText`

The UI tests should not assert:

- exact colours
- exact typography
- exact layout
- exact recent-drink labels when the behaviour under test does not depend on that text
- exact hydration totals beyond the behaviour being tested
- screenshots

`WateredUITestsLaunchTests.swift` is still the original Xcode launch screenshot template and is not part of the active smoke-test coverage.

## Manual Persistence Verification

This checklist covers the real local store, complementing the isolated UI tests. Run the app normally on a physical device, without `-uiTestingInMemory`, and do not delete the app between restart checks.

1. Add several drinks and note their types, amounts, dates, and IDs in Stats.
2. Change the display unit and hydration goal in Profile, then dismiss Profile to commit the goal draft.
3. Terminate the app and reopen it. Confirm the entries remain in Stats, Today shows only the current local day's entries, Recents is populated from history, and both settings are retained.
4. Delete an individual drink, terminate the app, and reopen it. Confirm the deleted entry stays absent and the remaining history is retained. A recent shortcut can remain if another entry has the same type, volume, and unit.
5. Run the full automated test suite before closing the persistence work.

### Verification Record

For [#80](https://github.com/franksedivy/watered/issues/80), Frank confirmed on 27 September 2026 that:

- drink entries, recents, display units, and hydration goal survive termination and reopening on a physical device; this has been checked multiple times
- individual drink deletion remains effective after restarting; this has also been checked multiple times
- the full test suite is green

These are developer-reported manual results, not automated disk-backed relaunch tests. Reinstall, device migration, iCloud restoration, and forced persistence failures were not reported as tested in this verification.

Reinstall and future sync expectations are documented under [Restart, Reinstall And Migration Expectations](Persistence#restart-reinstall-and-migration-expectations). Reinstall testing is destructive and should only use disposable test data.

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

New tests belong in focused suites and files named for the behaviour or type under test. When an existing test group needs changes, move the relevant group and its local helpers into a suitable file. Leave unrelated tests in `WateredTests.swift` until touched or until a separate post-0.4 cleanup; no wholesale migration is required now. Keep organisation-only moves separate from changes to test behaviour where practical.

Each test should tell one plain story:

```text
Given some input,
when one behaviour runs,
then one expected result is true.
```

Tests should protect behaviour without freezing visual design too early.
