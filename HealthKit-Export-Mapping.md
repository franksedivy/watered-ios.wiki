# HealthKit export mapping

Approved by Frank; #95 decision handoff completed 14 November 2026.
The [repository decision record](https://github.com/franksedivy/watered-ios/blob/569bbd009bac8daba6000542374c03c323f76ea0/Docs/decisions/001-healthkit-export-mapping.md) owns the policy and implementation
contract. This wiki summary records the accepted matrix and examples for handoff.

Approved write types: dietaryWater (saved estimated ml), dietaryCaffeine (saved mg),
and numberOfAlcoholicBeverages (fractional standard-drink count). Watered adopts
14 g pure alcohol per standard drink with approximate ethanol density 0.789 g/ml:
`count = savedVolumeMl × exactSavedABV × 0.789 / 14`. This is Watered's documented
convention, not an Apple-mandated grams definition. Known zero omits a sample;
unknown or upper-bound-only ABV remains unknown and omits alcohol. Water/caffeine
are independent. No broad read/import permission or general nutrition export.

## Eligibility matrix and validation

The following covers all 60 reviewed definitions. “Eligible” means that a supported
saved positive quantity may produce a sample after opt-in and type authorization;
it does not infer eligibility from a category or the current mutable catalogue.
Older snapshots with missing quantities remain unknown. Recipe scope/exclusions
are in the [catalogue contract](https://github.com/franksedivy/watered-ios/blob/569bbd009bac8daba6000542374c03c323f76ea0/Docs/Drink-Catalogue-Files.md).

| Category (entries) | Water | Caffeine | Alcohol count |
| --- | --- | --- | --- |
| Water (4) | Saved water eligible | Known zero; omit | No captured exact positive ABV; omit |
| Coffee (7) | Saved water eligible | Positive saved regular/decaf estimate eligible; zero-shot zero omitted | Omit |
| Tea (10) | Saved water eligible | Positive saved estimate eligible; caffeine-free/known zero omitted | Omit |
| Juices (4) | Saved water eligible | Known zero; omit | Omit |
| Soft Drinks (6) | Saved water eligible | Regular Cola positive; caffeine-free Cola and other five zero | Omit |
| Wellness (3) | Saved water eligible | Kombucha positive; other two zero | Kombucha unknown; omit |
| Sports & Energy (4) | Saved water eligible | Energy drink positive; other three zero | Omit |
| Milk & Alternatives (12) | Saved water eligible | Chocolate milk/Hot chocolate positive; other ten zero | Omit |
| Alcohol (8) | Saved selected-strength/preparation water eligible | Cocktail/Liqueur unknown; other six zero | Exact saved positive ABV eligible; non-alcoholic upper-bound-only omitted |
| Other (2) | Saved water eligible | Known zero; omit | Omit |

Map `waterAmount` directly to dietaryWater in ml and `caffeineAmount` directly to
dietaryCaffeine in mg. Positive finite quantities are eligible; zero means no sample,
nil means unknown/no sample, negative or non-finite values are invalid/no sample.
Water must not exceed valid consumed volume. Alcohol uses the approved conversion
above. Invalidity of one quantity must not suppress otherwise valid independent
types; invalid logged time prevents all sample construction for that entry.
Reject invalid/nonpositive/non-finite consumed volume and invalid dates explicitly.
Unknown or negative hydration-goal credit is never a reason to change an otherwise
valid saved water/caffeine quantity. No sample is inferred from a missing recipe.

Sugar, calories, protein, CBD and other nutrition types are excluded. No general
HealthKit reads/import, goal calculations or historical quantity reconstruction.
Retirement, renaming and new recipes do not alter captured export facts. Older
snapshots with no exact ABV cannot distinguish known alcohol-free from unknown;
both omit alcohol, without inventing a zero value.

## Worked mapping examples

Values below assume authorized types and a valid `loggedAt`. Rounded counts are
for reading only; export retains full precision. “Omit” does not write a zero sample.

| Saved facts | Water sample | Caffeine sample | Alcohol-count sample |
| --- | ---: | ---: | ---: |
| Still water, 330 ml | 330 ml | Omit (zero) | Omit |
| Latte, 250 ml, 2 regular shots | 225 ml | 120 mg | Omit |
| Latte, 250 ml, 2 decaf shots | 225 ml | 10 mg | Omit |
| Beer, 330 ml, 5% ABV; goal credit zero | 306.9 ml | Omit (zero) | 0.929893 |
| Non-alcoholic beer, 330 ml, exact ABV unknown ≤0.5% | 320.1 ml | Omit (zero) | Omit (unknown) |
| Cocktail, 200 ml, 10% ABV | 170 ml | Omit (unknown) | 1.127143 |
| Synthetic historical snapshot: water nil, caffeine 60 mg, ABV nil, goal credit unknown | Omit (unknown) | 60 mg | Omit (unknown) |
| Synthetic historical snapshot: water/caffeine/ABV nil, goal credit −20 ml | Omit | Omit | Omit |
| Synthetic saved facts: water 170 ml, caffeine 40 mg, 200 ml at 10% ABV | 170 ml | 40 mg | 1.127143 |

The final fixture illustrates independent three-type mapping, not a new approved
catalogue recipe. All actual recipes must stay within reviewed scope.

Supported input units are ml, US fl oz and Imperial fl oz. For example, an 8 US fl oz
5% beer is 236.5882365 ml; 8 Imperial fl oz is 227.3045 ml. At the reviewed 93% water
fraction, capture `volumeMl × 0.93`; alcohol count is `volumeMl × 0.05 × 0.789 / 14`.
Use Foundation physical-volume conversion without rounding either stage. Later
unit-display changes leave the saved quantities unchanged.

For `loggedAt = 2026-11-14T20:00:00Z`, both start and end are that same instant,
including when displayed as 21:00 in Madrid or retried later. Neither `createdAt`
nor export time substitutes for it. NaN/infinite dates are rejected. A manually
logged entry stays manual (`HKMetadataKeyWasUserEntered = true` at the future
sample boundary); export does not become a new provenance source.


## Delivery and follow-ups

- Catalogue: 60 reviewed definitions, content development-25/schema 6/calculation 5;
  52 fixed water fractions and 8 Alcohol strength tables. Existing history stays intact.
- `9881bad`: catalogue and snapshot tests; [hosted unit CI passed](https://github.com/franksedivy/watered-ios/actions/runs/42910205501).
- `a299568`: alcohol quantity policy/conversion tests; [hosted unit CI passed](https://github.com/franksedivy/watered-ios/actions/runs/43632446726).
- Xcode 27.1, iPhone Air/iOS 27.0; WateredTests only, UI suites excluded. Frank confirmed
  manual logging/strength/repeat/relaunch checks; no physical-device HealthKit review.
- #96 owns opt-in/backfill, per-type durable state, retries, deduplication and deletion.
- #107/#111 own three-type write permissions, provenance and honest estimate wording.
- #108 owns pure sample mapping, date validation and immutable pending policy context
  with #96. `alcohol-14g-v1` is implemented as a conversion constant, not a durable queue.
- #112 owns boundary tests and controlled-device verification for zero to three types.

Source is pushed on `feature/95-healthkit-mapping`, not merged/released. Closing #95
settles policy only; it does not complete #96/#106 or implement HealthKit writes.
