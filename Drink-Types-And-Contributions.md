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