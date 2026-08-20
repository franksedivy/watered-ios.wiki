This page records important design decisions for Watered.

## Build Model-First
Watered is being built model-first.
The core hydration logic should work before the UI becomes more polished.

## Use Measurement<UnitVolume>
Watered uses Foundation's `Measurement<UnitVolume>` rather than hand-written conversion constants scattered through the app.
This keeps unit handling closer to Apple's frameworks.

## Separate Calculation Units From Display Units
Internal model calculations use a central calculation unit through `VolumeCalculation`.
Display units are handled separately by `VolumeFormatter` and `LiquidUnit`.

## Separate Raw Liquid From Hydration Contribution
Raw liquid volume answers:

```text
How much liquid did the user drink?
```
Hydration contribution answers:
```
How much did that drink contribute toward the hydration target?
```
The Today screen should lead with raw liquid consumed, while progress should use estimated hydration contribution.

## Unknown Beats Guessing
When Watered does not know a drink's hydration contribution, the model should return nil. It should not silently guess. This is why Other currently has unknown hydration contribution.