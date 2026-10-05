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

### Drink Persistence Operations

`DrinkEntryPersistenceTests.swift`, added under [#115](https://github.com/franksedivy/watered-ios/issues/115), covers:

- saving a drink with its identity, amount, unit, timestamps, and source preserved
- failed insertion preserving previously saved drinks
- deleting one of two drinks with identical values using its UUID
- bulk deletion preserving pending settings changes
- failed deletion restoring drinks while preserving pending settings changes
- empty deletion leaving pending changes unsaved and not invoking the save callback

These six tests use isolated in-memory SwiftData containers with autosave disabled on the operation context. Separate contexts verify saved state. Failure tests throw from a before-save callback after insertion or marking records for deletion; they exercise rollback without forcing SwiftData itself to fail. They do not verify disk writes or app relaunches.

The failed-insertion test does not establish that unrelated unsaved edits survive rollback. Insertion still rolls back the whole supplied context; deletion protects existing pending edits by saving them first.

On 4 October 2026, the full suite, including UI tests, passed locally in Xcode after the #115 extraction and persistence tests. This is a local verification result, not a CI or Release test-suite result.

### Calendar Day Refresh

`TodayCalendarDay` tests use a fixed calendar and time zone to check same-day inclusion, previous-day exclusion, and updating the active date. `WateredStore` tests separately check filtering retained history by calendar day.

These are model-level checks. They do not exercise delivery of the system significant-time-change notification, background/resume across midnight, daylight-saving transitions, or a runtime time-zone change. The current helper retains the calendar captured at initialisation. Those scenarios require separate verification before claiming broader rollover coverage.

### Hydration Goal History

`AppSettingsPersistenceTests.swift` checks that:

- repeated loading creates only one settings record and one initial goal record
- a changed goal updates settings and appends history without replacing earlier records
- an unchanged goal leaves history and timestamps untouched
- a change to the goal's stored unit is recorded, even if its numeric value is unchanged
- reopening a disk-backed store preserves the current goal and both history records, including IDs, amounts, units, timestamps, and sources

The first four tests use isolated in-memory SwiftData containers and read saved records through a separate context. The fifth writes to a temporary disk store and opens it through a new container, with CloudKit and autosave disabled. It checks stored records without restarting the app process. Changing a goal's stored unit is distinct from changing the display-unit preference.

`ProfileUITests.swift` checks that repeated stepper edits followed by swipe dismissal and reopening retain the final goal. It does not inspect intermediate writes or history counts.

### Display-Unit Persistence

Under [#116](https://github.com/franksedivy/watered-ios/issues/116), `AppSettingsPersistenceTests.swift` also checks that:

- a changed display unit is explicitly saved without modifying the goal or its history
- an unchanged unit skips saving and the callback, preserving settings timestamps
- failure after mutation restores the previous unit and timestamp
- an unrelated pending drink is saved before the unit mutation and survives its rollback
- reopening a disk-backed store retains the unit and settings timestamps without replacing or appending goal history

The first four tests use isolated in-memory containers and separate verification contexts. The reopening test writes to a temporary disk store, then opens it through a new container with CloudKit and autosave disabled. It is not an app-process restart test. Failures are injected through the before-save callback, not caused by an actual disk-write failure.

### Launch Configuration And Failure Controller

Under [#117](https://github.com/franksedivy/watered-ios/issues/117), `AppLaunchConfigurationTests.swift` checks that failure flags without isolated storage enable neither failure. Its Debug-only test covers isolated storage alone, either requested failure independently, and both together. Its Release-only test supplies all test flags and expects persistent storage with both failures disabled.

`DebugSaveFailureControllerTests.swift` is compiled only in Debug builds. It checks that the configured drink and display-unit failures each occur once independently, retries succeed, and unconfigured callbacks remain harmless on repeated calls.

### Verified On 5 October 2026

- The full Debug suite, including UI tests, passed locally in Xcode after the #116/#117 changes.
- The targeted Release command for `WateredTests/AppLaunchConfigurationTests` completed with `TEST SUCCEEDED` on the iPhone Air simulator. It used `ENABLE_TESTABILITY=YES` for `@testable import`, without defining `DEBUG` or changing the saved scheme.
- Manual unit-switching checks confirmed the selection remains after closing and reopening Profile and after relaunching the app.

These are local results, not CI results. The Release run was a targeted test build with testability enabled, not a full Release test suite or a production archive. UI tests depend on Debug-only isolated storage and failure configuration; they were not run in Release.

## Analytics Tests

`AnalyticsEventTests.swift` covers the provider-independent event contract:

- `drinkLoggingMethodsUseStableLabels` checks the `form` and `recent` raw values.
- `drinkAddedEventsDistinguishLoggingMethods` checks that events with different submission methods are unequal.

These tests check event construction rather than app action wiring.

`DrinkSubmissionHandlerTests.swift` checks the submission boundary using a recording analytics client and supplied save operations:

- A form submission saves the expected entry once, then updates the store and records exactly one `.form` event.
- A recent-drink submission follows the same sequence and records exactly one `.recent` event.
- During each successful save operation, the store and analytics client remain unchanged.
- A parameterised failure test runs for both methods, checking error propagation, one save attempt, preservation of an existing entry, and no success event.

These handler tests do not use SwiftData. They verify sequencing and failure suppression, not disk persistence. The Add Drink opening event and Debug output were checked manually; automated assertions do not inspect console formatting or count opening events. There is no production delivery implementation to test.

### Verified On 3 October 2026

- At the #85 checkpoint, the full Debug suite passed with 96 tests, zero failures, and zero skipped tests. A Release build also launched successfully with the no-op client selected.
- After the #86 handler tests were added, the full suite passed again. Debug checks confirmed opening, form, and recent-drink events.
- The subsequently added failure/retry UI test passed, and the UI tests passed after disabling their parallel execution in the explicit test plan.

The Release check predates #86's event wiring and was a build/launch check, not a Release test-suite run. The full-suite result above predates the final failure-injection and test-plan changes; the later confirmation covers UI tests. No new full-suite or Release run is claimed for that final revision.

## UI Tests

Current coverage includes:

- launching Today and opening Add Drink
- submitting default and selected volumes, including multiple drinks
- submitting recent drinks directly and dismissing the sheet
- displaying a save-error alert, preserving the selected volume, and retrying without a doubled total
- deleting one of two identical drinks and updating Today
- dismissing deletion confirmation without deleting
- clearing drinks through the Debug reset while preserving profile settings
- committing the final Profile goal on dismissal
- retaining the previous unit after a failed save, retrying, and retaining the new selection when Profile reopens

UI tests run in Debug and use `-uiTestingInMemory` and an English/UK locale for clean stores and predictable units. They do not test persistence across app launches. Release deliberately ignores these test arguments.

### Save Failure And Retry

`AddDrinkFailureUITests.testFailedSavePreservesVolumeAndAllowsRetry` selects 500 ml, submits, dismisses the save-error alert, and checks that the sheet still holds 500 ml. A second submission succeeds, dismisses the sheet, and leaves Today's total at 500 ml rather than 1000 ml.

The test launches with both `-uiTestingInMemory` and `-uiTestingFailFirstDrinkSave`. `AppLaunchConfiguration` requires both arguments in Debug. `WateredApp` retains a `DebugSaveFailureController` and passes its callback through the root and tab views to `DrinkEntryPersistence.save`. The callback throws after inserting the first drink but before calling `context.save()`. The controller consumes the failure before throwing, allowing the retry to use the normal save path. The tab view no longer reads launch arguments or owns the one-time flag. Release omits the controller and ignores test arguments.

This exercises the real rollback and alert paths around a simulated save error. It does not force SwiftData itself to throw, simulate disk exhaustion, or inspect disk records. Analytics suppression is asserted separately in the handler tests.

### Display-Unit Failure And Retry

`ProfileUITests.testFailedDisplayUnitSavePreservesSelectionAndAllowsRetry` launches with `-uiTestingInMemory` and `-uiTestingFailFirstDisplayUnitSave`. It opens Profile with metric units selected, requests US fluid ounces, and verifies the save-error alert. After dismissing the alert, Profile remains open with the metric selection unchanged. Retrying selects US fluid ounces; closing and reopening Profile retains that selection.

The app-owned controller supplies the failure after the settings mutation and before saving. The persistence unit tests separately verify rollback, saved records, pending-edit protection, and disk-store reopening. The UI test does not inspect disk records or relaunch the app.

### Test Plan And Execution

`Watered/Watered.xctestplan` is the explicit plan referenced by the shared Watered scheme. Unit tests retain parallel execution; UI-test parallelization is disabled to make the simulator interactions visible during local debugging. The plan, shared scheme, and project reference are version-controlled together.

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

- System-notification delivery and background/resume, daylight-saving, or runtime time-zone behaviour for Today refresh
- Goal-history retention after drink deletion or bulk reset
- Actual SwiftData or disk-write errors, rather than the injected drink and display-unit failures above
- Goal-save failure, rollback, and its separate alert
- Reinstall, device migration, or iCloud restoration

The deletion code targets drink records only, but the reset UI test checks current settings rather than goal history.

See [Persistence](Persistence#restart-reinstall-and-migration-expectations) for reinstall and future sync expectations. Use disposable data for destructive reinstall checks.
