Watered keeps consumed volume, hydration-goal credit, estimated water content and caffeine separate. These are useful accounting estimates, not measurements of an individual's fluid balance or medical safety thresholds.

## Amounts and units

Amounts use Foundation `Measurement<UnitVolume>`. Calculations use millilitres; presentation supports millilitres, US fluid ounces and Imperial fluid ounces. Changing display units does not change a saved amount or create goal history.

A serving default is a starting suggestion. An explicitly selected amount or restored draft takes precedence. Converted amounts retain their physical value rather than snapping to a picker preset; selecting a different picker value changes the amount.

## Hydration-goal credit

For a ratio-based drink:

```text
hydration credit = consumed volume × contribution ratio
progress = total hydration credit ÷ daily goal
remaining = max(daily goal − total hydration credit, 0)
```

Remaining hydration is floored at zero. Visual progress is clamped separately without changing the saved estimates. Today selects entries for the local calendar day before calculating totals.

Contribution percentages display rounded down to at most one decimal; calculations retain their precision.

For example, 250 ml of Latte at 90.6% contributes 226.5 ml towards the goal. Its estimated water content is 225 ml. Neither value changes when shots or decaf change.

Alcoholic preparations receive zero goal credit while their full volume still counts as fluid intake. Supported non-alcoholic preparations receive 95% credit. This is a product policy, not a claim that every alcoholic drink causes a particular amount of dehydration.

Unknown contribution remains unknown, rather than becoming zero. Historical negative and unknown values remain intact; they are not recalculated under today's rules.

## Water content

Most drinks use a fixed estimated water fraction:

```text
water content = consumed volume × water fraction
```

Alcohol drinks use the table for the selected ABV, or a separate non-alcoholic estimate. Water content is not inferred from goal credit or simply calculated as one minus ABV.

For 330 ml of 5% Beer, estimated water is 306.9 ml and goal credit is zero. All 60 catalogue drinks have reviewed generic water estimates; older snapshots without an estimate remain unknown.

## Caffeine

Shot-based coffee uses the selected shot count: 60 mg per regular shot or 5 mg per decaf shot, with 0–4 shots supported. Latte, Americano and Iced coffee default to two shots; Espresso and Cappuccino default to one. Shots affect caffeine, not drink volume or hydration credit.

Other caffeine estimates scale with volume:

```text
caffeine = consumed millilitres ÷ 100 × milligrams per 100 ml
```

A 250 ml Latte with two regular shots records 120 mg; two decaf shots record 10 mg. A 250 ml regular Cold brew records 125 mg. Known zero and unknown are distinct. Decaf is not necessarily caffeine-free.

## Saved facts and repeated drinks

Logging captures the selected preparation, resolved estimates and catalogue/calculation versions. History displays those captured values even if a definition changes or disappears. Repeating a supported recent drink creates a new entry using current rules; it does not copy old estimates.

[[Drink Types And Contributions]] lists every drink and its properties. [Apple Health](Hydration-Data#apple-health) explains how saved quantities become Health samples. The [catalogue reference](https://github.com/franksedivy/watered-ios/blob/main/Docs/Drink-Catalogue-Files.md) retains detailed recipe scopes, source links and uncertainty. Generic estimates are approved product assumptions, not universal composition or physiological coefficients.
