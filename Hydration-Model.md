> **7 November 2026 decision update:** [Coffee estimate decisions](Coffee-Estimate-Decisions) records the approved fixed hydration percentages, regular/decaf caffeine defaults, per-drink shot defaults and saved-history policy. The current seed has 11 drinks. Earlier recipe calculations and pending coffee sign-offs below are historical research context, not dynamic shot-based hydration rules. The decision record takes precedence for those 11 drinks; other proposals remain unapproved. Implementation merged in [PR #146](https://github.com/franksedivy/watered-ios/pull/146) on 7 November 2026; this is not release evidence. Repository documentation owns current implementation details.

Watered deliberately separates raw liquid intake from hydration contribution.
This matters because not every drink contributes to hydration equally.

## Core Concepts

### Total Liquid Volume

`totalVolume`

This is the raw amount of liquid consumed.

If the user drinks `1 L` of juice, total liquid volume is still `1 L`.

### Total Hydration Volume

`totalHydrationVolume`

This is the estimated hydration contribution from the drinks logged so far.

If the user drinks `1 L` of juice and juice has a hydration ratio of `0.89`, estimated goal credit is `890 ml`.

### Remaining Hydration Volume

`remainingHydrationVolume`

This is how much estimated hydration is still needed to reach the daily hydration target.

### Hydration Progress

`hydrationProgress`

This is progress toward the daily hydration target.

It is calculated from estimated hydration contribution, not raw liquid volume.

Example:

```text
daily goal = 2000 ml
juice consumed = 1000 ml
juice hydration contribution = 890 ml

hydration progress = 890 / 2000
hydration progress = 0.445
displayed progress = 45%
```

### Unknown Hydration Contribution
Some drinks may not have a known hydration contribution.
For example, `Other` currently returns `nil`.
This is deliberate.
`nil` means Watered does not know the hydration contribution.
It does not mean zero.

### Units

Watered uses Foundation's `Measurement<UnitVolume>` for volume values.

`LiquidUnit` defines the app-supported liquid units.

Current units:

```text
milliliters
US fluid ounces
imperial fluid ounces
```

`VolumeCalculation` centralises the internal calculation unit.

Display units are handled separately by `VolumeFormatter`.

This lets Watered calculate hydration consistently while still displaying values in the user's selected unit.

Display-unit switching is surfaced through the Profile sheet.

The selected display unit is passed into `TodayView`, then into `HydrationSummaryViewData`, where model values are formatted for display.

The selected display unit is also passed into `AddDrinkView`, where it controls the predefined volume options shown in the Add Drink picker.

Current flow:

```text
WateredTabView display unit
-> TodayView
-> HydrationSummaryViewData
-> formatted Today values

WateredTabView display unit
-> AddDrinkView
-> predefined Add Drink volume options
```

The selected unit currently affects:

- total liquid amount
- daily goal amount
- drink breakdown consumed volume text
- Add Drink volume picker options

The selected unit is stored in SwiftData through `PersistentAppSettings` and restored on relaunch. `AppSettings` represents the settings used by the app.

On first run, `AppSettings.defaults` selects US fluid ounces for a US measurement system and milliliters otherwise, including the UK. Imperial fluid ounces remain available as a manual selection. Saved preferences take precedence over later locale changes.

Changing the display preference does not rewrite stored drink amounts or the goal's stored unit. Recent-drink shortcuts retain the original drink amount and unit. See [Persistence](Persistence#settings-loading-and-display-unit-saves) for the current save behaviour.

## Add Drink Entry Creation

The 0.3 Add Drink flow creates real `DrinkEntry` values from UI selections.

The normal form path uses `AddDrinkDraft`:

```text
selected drink type
selected volume value
selected display unit
-> AddDrinkDraft
-> DrinkEntry
```

Recent-drink shortcuts use `RecentDrinkOption`, which carries enough structured data to create a `DrinkEntry` directly.

Both paths feed the same hydration model after submission. The Add Drink UI decides what the user selected, but the model still owns drink amounts, units, and hydration contribution rules.

In `0.4`, both paths are explicitly saved before `WateredStore` and Today update. A failed save leaves the sheet open for retry. Recents is derived from retained drink history, not placeholder data.

## Negative Hydration Contribution

Hydration contribution can now be negative. This is mainly used for alcoholic drinks.
A negative hydration contribution means the drink increases the remaining hydration target.

Example:
- daily goal: `500 ml`
- spirits logged: `25 ml`
- hydration contribution: `-75 ml`
- remaining hydration: `575 ml`

The raw liquid total still includes the full drink volume. The hydration target uses the calculated hydration contribution.

## Platform Support

Watered targets iOS 27 as its minimum supported version. The policy is to adopt the latest stable major iOS release as soon as practically possible after validation, rather than supporting the previous major version by default. See [Decision Log](Decision-Log#target-the-latest-stable-ios-release) for the platform policy and separate Swift language-mode setting.
