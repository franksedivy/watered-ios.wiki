# Hydration Model

Watered deliberately separates raw liquid intake from hydration contribution.

This matters because not every drink contributes to hydration equally.

## Core Concepts

### Total Liquid Volume

`totalVolume`

This is the raw amount of liquid consumed.

If the user drinks `1 L` of juice, total liquid volume is still `1 L`.

### Total Water Volume

`totalWaterVolume`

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