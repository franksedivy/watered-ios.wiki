Watered exports three independently permitted types from saved drink facts. Hydration-goal credit is never sent as water.

| Health type | Saved quantity | Unit |
| --- | --- | --- |
| Dietary water | Estimated water content | ml |
| Dietary caffeine | Estimated caffeine | mg |
| Alcoholic beverages | Fractional standard drinks from saved volume and exact ABV | Count |

Positive finite quantities can be exported. Known zero and unknown values produce no sample. Invalid quantities fail independently; invalid drink dates or consumed volume prevent valid mapping. A missing recipe never supplies an invented estimate.

## Alcohol

```text
standard drinks = volume in ml × ABV fraction × 0.789 ÷ 14
```

This uses 0.789 g/ml for ethanol and 14 g per standard drink. It is not a count of glasses or UK alcohol units. Non-alcoholic preparations have an unknown exact ABV with a 0.5% upper bound, so their alcohol quantity is omitted rather than treated as zero.

## Examples

Values below assume consent and permission at entry creation. Alcohol counts are rounded here for readability; exports retain calculation precision.

| Drink | Water | Caffeine | Alcohol count |
| --- | ---: | ---: | ---: |
| Still water, 330 ml | 330 ml | Omitted: zero | Omitted |
| Latte, 250 ml, two regular shots | 225 ml | 120 mg | Omitted |
| Latte, 250 ml, two decaf shots | 225 ml | 10 mg | Omitted |
| Beer, 330 ml, 5% ABV | 306.9 ml | Omitted: zero | 0.929893 |
| Non-alcoholic Beer, 330 ml | 320.1 ml | Omitted: zero | Omitted: unknown |
| Cocktail, 200 ml, 10% ABV | 170 ml | Omitted: unknown | 1.127143 |

## Dates and identity

Both sample dates use the saved `loggedAt` instant. For a drink logged for `2026-11-14T20:00:00Z`, start and end remain that instant even when displayed in another timezone or retried later. Creation and export times do not replace it.

Samples retain manual-entry provenance and a stable entry/type sync identity. Frozen payloads use export policy `health-export-v1`, alcohol policy `alcohol-14g-v1` where applicable, and Health sync version 1. Retrying does not increment the sync version or recalculate quantities.

[[HealthKit Export Lifecycle]] explains eligibility and retries. The [mapping decision](https://github.com/franksedivy/watered-ios/blob/main/Docs/decisions/001-healthkit-export-mapping.md) retains the full validation rules and source rationale.
