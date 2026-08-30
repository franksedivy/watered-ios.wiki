This page records important design decisions for Watered.

# Model & Units
## Build Model-First

Watered is being built model-first. The core hydration logic should work before the UI becomes more polished. This lets the app grow from clear behaviour rather than from visual design alone.

## Use Measurement<UnitVolume>

Watered uses Foundation's `Measurement<UnitVolume>` rather than hand-written conversion constants scattered through the app. This keeps unit handling closer to Apple's frameworks and makes the model easier to extend across different volume units.

## Separate Calculation Units From Display Units

Internal model calculations use a central calculation unit through `VolumeCalculation`. Display units are handled separately by `VolumeFormatter` and `LiquidUnit`.

This means the model can calculate consistently while the UI can display values in different supported units.

Current supported display units:

- milliliters
- US fluid ounces
- imperial fluid ounces

## Separate Raw Liquid From Hydration Contribution

Raw liquid volume answers:

```text
How much liquid did the user drink?
```

Hydration contribution answers:

```text
How much did that drink contribute toward the hydration target?
```

The Today screen should lead with raw liquid consumed, while progress should use estimated hydration contribution.

Example:

If the user drinks `1 L` of juice:

- raw liquid consumed is `1 L`
- hydration contribution may be `890 ml`
- progress is based on `890 ml`, not `1 L`

## Unknown Beats Guessing

When Watered does not know a drink's hydration contribution, the model should return `nil`.

It should not silently guess.

This is why `Other` currently has unknown hydration contribution.

- Unknown does not mean zero.
- Unknown does not mean negative.
- Unknown means the app does not have enough information to calculate the value responsibly.

## Alcohol Hydration Modelling

For ticket [#17](https://github.com/franksedivy/watered/issues/17), Watered will model alcohol through hydration contribution rather than simple water content.

These decisions are based on the alcohol research captured in [[Research Notes]].

### Beer And Cider

Beer and cider will be treated the same in the first alcohol model.

They are both lower-strength, higher-volume alcoholic drinks, so they can use the same alcohol hydration formula with a default ABV.

Initial default:
| Type     | ABV % |
| -------- | ------- |
| beer     | 5%    |
| cider     | 5%    |

### Wine

Wine will use the same alcohol hydration formula rather than being hard-coded as negative.

Initial default:
| Type     | ABV % |
| -------- | ------- |
| wine     | 13%    |

This means wine is likely to be negative in common serving sizes, but lighter wines could become positive later once custom ABV is supported.

### Spirits

Spirits will use the same alcohol hydration formula.

Initial default:
| Type     | ABV % |
| -------- | ------- |
| spirits     | 40%    |

This means spirits are negative by default because they have high alcohol concentration and low serving volume.

### Custom ABV

Custom ABV is out of scope for ticket [#17](https://github.com/franksedivy/watered/issues/17).

It should be added later, probably once Watered has a proper add-drink flow.

### App Visibility

For `0.1`, alcohol assumptions live in the Wiki and tests.

Later, Watered should expose these assumptions in the app, likely through educational content or a Learn view.

Longer term, Watered may also support:

- weekly alcohol consumption summaries
- monthly alcohol consumption summaries
- alcohol-free streaks

## Alcohol Hydration Modelling Status

The first alcohol hydration model was implemented in ticket [#17](https://github.com/franksedivy/watered/issues/17).

Watered now models drink hydration through `HydrationContributionRule`.

Current rule types:

- `ratio(Double)` for simple hydration contribution ratios
- `alcohol(defaultABV: Double)` for alcoholic drinks
- `unknown` when Watered should not guess

Alcoholic drinks are no longer forced into a simple water-content ratio.

The first alcohol formula is:

`hydration contribution = drink volume - ((drink volume multiplied by ABV fraction) multiplied by 10)`

This allows alcoholic drinks to have positive, zero, or negative hydration contribution.

# User Interface
## Current UI structure & data

The temporary demo data can remain temporary, but Today UI components should be named and organised as real app UI that can evolve.

## Parent Views Coordinate, Child Views Present

Parent screen views should own state, configuration, derived display data, state selection, body composition, actions, and routing.

Child views should own their local layout and typography.

## Separate Today Appearance From TodayView

TodayAppearance owns parent-level Today styling values such as gradients, screen padding, bottom bar padding, and shared control tint.