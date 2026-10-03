Tests cover model calculations, persistence, and user flows. Visual styling is outside the current automated test scope.

## Test Organisation

- Put new tests in focused files named after the type or behaviour being tested.
- Move existing test groups and their local helpers when working on them. Leave unrelated tests in `WateredTests.swift` for now.
- Keep file moves separate from behaviour changes where practical. Review the remaining file split after `0.4`.
- Use a short Given/When/Then comment above each test.

```swift
// Given saved settings, when an unchanged goal is submitted,
// then history and timestamps remain unchanged.
```

## Model Tests

| Area | Coverage |
| --- | --- |
| `DrinkAmount`, `VolumeCalculation` | Amount formatting, unit conversion, and calculation units |
| `DrinkType`, `DrinkEntry` | Contribution assumptions, entry values, dates, and metadata |
| `AddDrinkDraft` | Creating an entry from form selections |
| `HydrationTracker` | Raw volume, estimated hydration, remaining hydration, and drink breakdowns |
| `HydrationSnapshot` | Actual progress and clamped visual progress |
| Formatters, `HydrationSummaryViewData` | Volume and progress text, breakdown rows, impact percentages, and styles |

Alcohol tests check the current model assumptions: beer and cider have reduced positive contributions, wine at the default ABV and spirits have negative contributions, and raw volume still includes the full drink amount. These tests verify the implementation, not the scientific validity of the assumptions.

## Persistence And Store Tests

Coverage includes:

- mapping drinks, settings, and goal history to stored values and back
- preserving identifiers, amounts, units, timestamps, and sources
- rejecting unknown stored identifiers
- selecting locale-based first-run units
- loading and adding entries in `WateredStore`
- filtering Today by local calendar day without deleting older entries
- deriving recent drinks, including ordering, deduplication, and empty history

Mapping tests check value conversion. They do not verify disk persistence.

### Hydration Goal History

`AppSettingsPersistenceTests.swift` checks that:

- repeated loading creates only one settings record and one initial goal record
- a changed goal updates settings and appends history without replacing earlier records
- an unchanged goal leaves history and timestamps untouched
- a change to the goal's stored unit is recorded, even if its numeric value is unchanged
- reopening a disk-backed store preserves the current goal and both history records, including IDs, amounts, units, timestamps, and sources

The first four tests use isolated in-memory SwiftData containers and read saved records through a separate context. The fifth writes to a temporary disk store and opens it through a new container, with CloudKit and autosave disabled. It checks stored records without restarting the app process. Changing a goal's stored unit is distinct from changing the display-unit preference.

`ProfileUITests.swift` checks that repeated stepper edits followed by swipe dismissal and reopening retain the final goal. It does not inspect intermediate writes or history counts.

## Analytics Tests

`AnalyticsEventTests.swift` covers the provider-independent event contract:

- `drinkLoggingMethodsUseStableLabels` checks the `form` and `recent` raw values.
- `drinkAddedEventsDistinguishLoggingMethods` checks that events with different submission methods are unequal.

These tests check event construction, not app event emission. They do not verify debug log formatting, event timing or counts, failed-save suppression, or delivery to a provider. App action wiring and its verification belong to #86.

### Verified On 3 October 2026

- The full Debug suite passed: 96 tests, zero failures and zero skipped tests, including both analytics event tests.
- A Release build launched successfully with the no-op client selected by the build configuration.
- The no-op implementation was inspected and contains no analytics work; this is not a separate behavioural test.

The Release check was a build and launch check, not a full Release test-suite run. No production transport or real app-event emission was exercised.

## UI Tests

Current coverage includes:

- launching Today and opening Add Drink
- submitting default and selected volumes, including multiple drinks
- submitting recent drinks directly and dismissing the sheet
- deleting one of two identical drinks and updating Today
- dismissing deletion confirmation without deleting
- clearing drinks through the Debug reset while preserving profile settings
- committing the final Profile goal on dismissal

UI tests use `-uiTestingInMemory` and an English/UK locale for clean stores and predictable units. They do not test persistence across app launches.

Use stable accessibility identifiers. Assert text and amounts only where they are part of the behaviour under test, not to fix colours, typography, layout, or incidental labels.

Native confirmation dialogs may appear as popovers without a visible Cancel button. Cancellation tests dismiss outside the popover. Where actions expose nested accessibility buttons, target the actionable element in the inspected hierarchy.

`WateredUITestsLaunchTests.swift` is the original Xcode screenshot template and is excluded from active coverage.

## Manual Persistence Verification

Use the normal app on a physical device, without `-uiTestingInMemory`. Do not delete the app between restart checks.

1. Add drinks and note their values, dates, and IDs in Stats.
2. Change the display unit and goal in Profile. Dismiss Profile to commit the goal.
3. Terminate and reopen the app. Check Stats, Today's date filtering, Recents, and both settings.
4. Delete a drink and restart again. Check it stays deleted and other entries remain. A recent shortcut can remain if another matching entry exists.
5. Run the full automated suite before committing.

### Verified On 27 September 2026

- The full automated suite passed before adding the disk-store test, including the four in-memory goal-persistence tests and Profile dismissal test.
- The new disk-store reopening test passes independently.
- Manual restart checks confirm that drinks, recents, display units, and the current goal are retained.
- Individual drink deletion remains effective after restart.
- The goal committed on Profile dismissal remains after restart.

These checks cover [#80](https://github.com/franksedivy/watered/issues/80) and goal-history persistence in [#93](https://github.com/franksedivy/watered/issues/93). The disk-store test reopens a container; app-process restart checks remain manual.

### Not Yet Verified

- Goal-history retention after drink deletion or bulk reset
- Forced-save failure, rollback, and the failure alert
- Reinstall, device migration, or iCloud restoration

The deletion code targets drink records only, but the reset UI test checks current settings rather than goal history.

See [Persistence](Persistence#restart-reinstall-and-migration-expectations) for reinstall and future sync expectations. Use disposable data for destructive reinstall checks.
