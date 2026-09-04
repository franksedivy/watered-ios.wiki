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

If the user drinks `1 L` of juice and juice has a hydration ratio of `0.89`, estimated water volume is `890 ml`.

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

Display-unit switching is currently surfaced through the temporary Profile sheet.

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

The selected unit is temporary and non-persistent.

It resets when the app relaunches.

A later settings or persistence milestone should move this into a dedicated settings model.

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

## Negative Hydration Contribution

Hydration contribution can now be negative. This is mainly used for alcoholic drinks.
A negative hydration contribution means the drink increases the remaining hydration target.

Example:
- daily goal: `500 ml`
- spirits logged: `25 ml`
- hydration contribution: `-75 ml`
- remaining hydration: `575 ml`

The raw liquid total still includes the full drink volume. The hydration target uses the calculated hydration contribution.

## Support Recent iOS Versions

Watered will initially target the latest iOS version, or the latest version plus one previous major release during transition periods.

This keeps the codebase simpler while the app is young and allows Watered to use modern SwiftUI, SF Symbols, HealthKit, WidgetKit, WatchKit, and platform design APIs without carrying unnecessary compatibility code.
