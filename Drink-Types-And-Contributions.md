## Current Drink Types

Watered now uses hydration contribution rules rather than assuming every drink has a simple water-content ratio.

| Drink Type | Rule | Current Assumption |
| --- | --- | ---: |
| Water | Ratio | 1.0 |
| Coffee | Ratio | 0.99 |
| Tea | Ratio | 0.99 |
| Juice | Ratio | 0.89 |
| Beer | Alcohol | 5% ABV |
| Cider | Alcohol | 5% ABV |
| Wine | Alcohol | 13% ABV |
| Spirits | Alcohol | 40% ABV |
| Other | Unknown | Unknown |

## Alcohol Contribution

Alcoholic drinks use a first-pass alcohol impact formula.

Beer and cider usually remain positive but reduced.

Wine and spirits can become negative because their alcohol concentration is higher.

Example:

- `330 ml` beer at `5%` ABV contributes `165 ml`
- `150 ml` wine at `13%` ABV contributes `-45 ml`
- `25 ml` spirits at `40%` ABV contributes `-75 ml`

## Hydration Impact Display

Watered now shows each drink breakdown row with a hydration impact percentage.

This percentage compares the drink type's estimated hydration contribution against the raw liquid amount consumed for that drink type.

Example:

```text
water consumed = 300 ml
water hydration contribution = 300 ml
hydration impact = 100%
```

```text
beer consumed = 330 ml
beer hydration contribution = 165 ml
hydration impact = 50%
```

```text
spirits consumed = 50 ml
spirits hydration contribution = -150 ml
hydration impact = -300%
```

Hydration impact is also assigned a semantic style for the UI:

| Style | Meaning |
| --- | --- |
| Positive | Full or near-full hydration contribution |
| Reduced | Some hydration contribution, but meaningfully reduced |
| Negative | Low contribution band, including zero and net negative estimates |
| Unknown | Watered cannot calculate the contribution responsibly |

Current thresholds:

| Hydration Impact | Style |
| ---: | --- |
| 80% and above | Positive |
| At least 30% and below 80% | Reduced |
| Below 30% | Negative |
| Unknown | Secondary |

`Negative` names a UI style, not a guarantee that the estimated contribution is below zero. For example, a positive contribution of 20% would use this style. These bands describe presentation, not medical risk thresholds.
