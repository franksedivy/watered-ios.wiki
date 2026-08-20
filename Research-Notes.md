# Research Notes
This page captures research used to inform Watered's hydration model.
These notes guide product and model decisions. They are not medical advice.

## Current App Assumptions
Watered currently assumes:

- Water contributes 100% toward hydration.
- Tea contributes around 99% toward hydration.
- Coffee contributes around 99% toward hydration.
- Juice contributes around 89% toward hydration.
- Other drinks are unknown unless explicitly modelled.

These assumptions should be revisited as research improves.

## Alcohol And Hydration
Status: research note for ticket #17.

### Core Finding

Alcohol can increase urine output because ethanol can suppress vasopressin, also known as antidiuretic hormone or ADH.
ADH normally helps the kidneys conserve water. When alcohol suppresses that response, the body may produce more dilute urine.
However, the hydration effect of an alcoholic drink depends on both:
- the amount of fluid in the drink
- the amount and concentration of alcohol in the drink

This means low-strength, high-volume drinks such as beer may still produce a net fluid gain, while stronger drinks such as wine and spirits may contribute little or negatively to hydration.

## Research Questions

### What evidence supports alcohol reducing hydration through increased urine output?

Evidence supports an acute diuretic effect from alcohol.

Eisenhofer and Johnson studied ethanol, vasopressin, and water balance in humans. Their findings support the idea that ethanol can inhibit vasopressin release and affect free water clearance.

Epstein's review of alcohol and kidney function also describes alcohol's diuretic effect and links it to acute inhibition of ADH or vasopressin.

A later randomized crossover trial in elderly men found that wine and spirits caused a short-term increase in urine output compared with non-alcoholic equivalents or water, while beer did not significantly differ from non-alcoholic beer.

### Is the “1 ml alcohol causes 10 ml water loss” model good enough for a first app model?

Probably yes as a simple first-pass heuristic, but only if clearly documented as an estimate.

Benelam and Wyness use this model in their hydration review to illustrate alcoholic drink effects on water balance:

- estimated water loss = alcohol volume multiplied by 10
- net hydration contribution = drink volume minus estimated water loss

This is useful for Watered because it is:

- simple
- testable
- explainable
- capable of producing positive, zero, or negative hydration contribution

But it should not be presented as precise physiology. Later evidence suggests alcohol's diuretic effect can be temporary, context-dependent, and weaker for low-strength drinks.

### Should beer and cider usually remain net positive?

Yes, for a first model.

Beer is low-strength compared with wine or spirits and contains a large amount of water. The simple Benelam-style model keeps typical beer net positive.

Example using 5% ABV beer:

- drink volume: 330 ml
- alcohol volume: 330 ml multiplied by 0.05 = 16.5 ml alcohol
- estimated water loss: 16.5 ml multiplied by 10 = 165 ml
- estimated hydration contribution: 330 ml minus 165 ml = 165 ml

Cider can probably follow the same initial treatment as beer when ABV is similar, although cider-specific hydration evidence should be treated as inferred rather than directly established.

### Should wine be low contribution, neutral, or negative?

For the first model, wine should probably be slightly negative.

Example using 13% ABV wine:

- drink volume: 175 ml
- alcohol volume: 175 ml multiplied by 0.13 = 22.75 ml alcohol
- estimated water loss: 22.75 ml multiplied by 10 = 227.5 ml
- estimated hydration contribution: 175 ml minus 227.5 ml = -52.5 ml

This aligns with the idea that wine is more concentrated than beer and may produce a short-term diuretic effect.

### Should spirits be negative by default?

Yes.

Spirits have high alcohol concentration and low fluid volume, so they should be negative by default in the first model.

Example using 40% ABV spirits:

- drink volume: 25 ml
- alcohol volume: 25 ml multiplied by 0.40 = 10 ml alcohol
- estimated water loss: 10 ml multiplied by 10 = 100 ml
- estimated hydration contribution: 25 ml minus 100 ml = -75 ml

Mixed drinks should be handled separately later because the mixer may contribute meaningful fluid.

## First Model Recommendation

Alcohol should not be represented with the same simple water-content ratio concept used for non-alcoholic drinks.

Watered should support hydration contribution as a value that can be:

- positive
- zero
- negative
- unknown

Suggested first defaults:

| Drink Type | Assumed ABV | First Model Hydration Impact |
| --- | ---: | --- |
| Beer | 5% | positive but reduced |
| Cider | 5% | positive but reduced |
| Wine | 13% | slightly negative |
| Spirits | 40% | negative |

Possible first formula:

hydration contribution = drink volume - ((drink volume multiplied by ABV fraction) multiplied by 10)

This keeps the model simple while allowing alcohol to increase remaining hydration when appropriate.

## Open Questions

- Should beer and cider share one calculation path?
- Should wine always be negative, or should serving size and ABV drive the result entirely?
- Should spirits be modelled alone first, with mixed drinks later?
- Should users eventually be able to customise ABV?
- Should Watered show alcohol assumptions in the app, or only in documentation?
- How should the UI communicate negative hydration contribution without sounding judgemental?

## Sources

- [Benelam and Wyness, Hydration and health: a review](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1467-3010.2009.01795.x)
- [Eisenhofer and Johnson, Effect of ethanol ingestion on plasma vasopressin and water balance in humans](https://pubmed.ncbi.nlm.nih.gov/7081477/)
- [Epstein, Alcohol's Impact on Kidney Function](https://pmc.ncbi.nlm.nih.gov/articles/PMC6826793/)
- [The Diuretic Action of Weak and Strong Alcoholic Beverages in Elderly Men](https://pmc.ncbi.nlm.nih.gov/articles/PMC5537780/)
- [Oral Rehydration Beverages for Treating Exercise-Associated Dehydration](https://pmc.ncbi.nlm.nih.gov/articles/PMC11789751/)