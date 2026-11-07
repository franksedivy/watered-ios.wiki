# Coffee estimate decisions — 7 November 2026

**Status: agreed with Frank; implementation merged in [PR #146](https://github.com/franksedivy/watered-ios/pull/146) on 7 November 2026. This does not establish a released app version.** This records the decisions from the #102 review. Hosted verification is reported in the PR; this page is not release evidence.

## Hydration meaning and fixed contributions

Fluid intake and hydration contribution remain separate. Fluid intake records the full consumed beverage volume; hydration contribution is the estimated credit towards the daily hydration target. For example, 2,100 ml of water at 100% meets a 2,100 ml target; a drink credited at 91% contributes 1,911 ml and leaves 189 ml.

Retain the existing per-drink percentages. They are product accounting assumptions, not measured water content or individual physiological retention. Do not replace this model with full-volume credit for every non-alcoholic drink.

| Currently seeded drink | Fixed hydration contribution |
| --- | ---: |
| Still water | 100% |
| Sparkling water | 100% |
| Infused water | 100% |
| Coconut water | 95% |
| Latte | 90.6% |
| Cappuccino | 91% |
| Iced coffee | 99% |
| Espresso | 95% |
| Coffee with milk | 98.1% |
| Cold brew | 99% |
| Americano | 99.4% |

Shots and regular/decaf do not change these percentages or the total logged cup volume. Dynamic ingredient blending was considered and declined because the small differences do not justify the added complexity. The earlier 91% latte example was illustrative rounding; its retained catalogue value is 90.6%.

Display contribution percentages rounded down to at most one decimal place, retaining full precision in calculations and saved estimates. The implementation uses mathematical floor, including for negative historical values. Daily goal-progress formatting is separate.

## Caffeine and preparation

Every espresso-based drink offers 0–4 shots, including Espresso itself. Two shots is a default where specified, not a fixed count. Caffeine is selected shots multiplied by 60 mg regular or 5 mg decaf, independent of cup volume.

| Drink | Default shots | Regular caffeine | Decaf caffeine |
| --- | ---: | ---: | ---: |
| Espresso | 1 | 60 mg/shot | 5 mg/shot |
| Cappuccino | 1 | 60 mg/shot | 5 mg/shot |
| Latte | 2 | 60 mg/shot | 5 mg/shot |
| Americano | 2 | 60 mg/shot | 5 mg/shot |
| Iced coffee | 2 | 60 mg/shot | 5 mg/shot |
| Coffee with milk | No shot selector | 100 mg/250 ml | 5 mg/250 ml |
| Cold brew | No shot selector | 200 mg/400 ml | 10 mg/200 ml |

Iced coffee is explicitly espresso-based for this generic recipe. Coffee with milk is brewed coffee with milk (the existing 225 ml coffee + 25 ml milk reference), not a second latte entry. Cold brew means ready-to-drink liquid, not concentrate. Volume-based caffeine scales with the physical volume logged, without display rounding. Milk customisation remains deferred.

| Selected shots | Regular caffeine | Decaf caffeine |
| ---: | ---: | ---: |
| 0 | 0 mg | 0 mg |
| 1 | 60 mg | 5 mg |
| 2 | 120 mg | 10 mg |
| 3 | 180 mg | 15 mg |
| 4 | 240 mg | 20 mg |

At 250 ml, a latte contributes 226.5 ml towards the goal regardless of shot count or variant. A two-shot regular latte estimates 120 mg caffeine; decaf estimates 10 mg. A 400 ml cold brew estimates 200 mg regular or 20 mg decaf. A 500 ml coffee with milk estimates 200 mg regular or 10 mg decaf.

## Evidence and uncertainty

These are reviewed product defaults, not universal averages or measured amounts. [Mayo Clinic](https://www.mayoclinic.org/healthy-lifestyle/nutrition-and-healthy-eating/in-depth/caffeine/art-20049372) lists 63 mg per 30 ml regular espresso; 60 mg is the chosen rounded reference. Its decaf reference is lower than the chosen default. [McCusker et al.](https://pubmed.ncbi.nlm.nih.gov/17132260/) measured 3–15.8 mg per decaf espresso shot in a small commercial sample; 5 mg is a chosen assumption, not that study's average.

Coffee-with-milk and cold-brew values were selected from ranges supplied during the review. Those ranges' original sources were not independently verified. The 250 ml coffee-with-milk serving and 400 ml regular cold-brew reference were explicitly agreed; decaf cold brew uses 10 mg per 200 ml. Do not infer a universal decaffeination reduction percentage from these recipes.

The [hydration evidence review](Research:-Drink-Hydration-Evidence) remains relevant to limitations: beverage volume, water composition, experimental retention and app goal credit are distinct. No caffeine penalty, wellness claim or medical warning is introduced.

## Saved history and versions

New logs, including supported recent-drink repeats, use the active catalogue. Saved entries retain their original preparation, resolved estimates and versions; old unknown caffeine remains unknown. No historical recalculation, database reset or migration is authorised.

PR #146 introduced content version `development-4`; manifest 1, schema 2 and calculation version 2 stay unchanged because the existing typed rules support these values. Supported repeats retain their previously selected shots even if a default changes. Older Iced coffee entries have no shot count: they remain readable but are excluded from Recents under the existing unsupported-preparation rule, rather than guessing shots.

The repository [Drink Catalogue Files](https://github.com/franksedivy/watered-ios/blob/c3e55fb711f9dcce95a28c0367e6eb3d5adcd0ef/Docs/Drink-Catalogue-Files.md) owns implementation details. [PR #146](https://github.com/franksedivy/watered-ios/pull/146) owns verification and delivery status.

## Follow-up: simpler caffeine and alcohol JSON

**Agreed 7 November 2026; implementation proposed in [PR #147](https://github.com/franksedivy/watered-ios/pull/147), not yet merged.** Keep this structure change within #102. Each drink declares a `caffeine` and an `alcohol` object with an explicit `kind`; there are no separate `containsCaffeine` or `containsAlcohol` switches.

- Water declares `caffeine: {"kind":"none"}` and `alcohol: {"kind":"none"}` without caffeine options.
- Configurable caffeine uses `kind: "options"`, with `defaultVariant` and `options` inside the same object. Reviewed coffee estimates and shot defaults stay unchanged.
- Alcohol uses `kind: "abv"` and a fractional `value` (0.05 means 5%). ABV is authored once; an independently selected alcohol hydration rule uses it without a duplicate `defaultABV` field.
- `kind: "unknown"` preserves uncertainty. Missing required values and contradictory fields fail validation rather than silently becoming zero.
- Catalogue schema 3 / content `development-5` retains legacy catalogue reading. Saved-entry formats, captured history and calculation version 2 remain unchanged. Supported repeats create new entries using current rules.

Alcohol hydration policy and HealthKit mapping remain separate decisions. The schema does not introduce alcoholic seed drinks or new coefficients. [Repository format and validation contract](https://github.com/franksedivy/watered-ios/blob/4f1e5f45b55d789c47ef753d6528d38af0781bd9/Docs/Drink-Catalogue-Files.md) owns implementation details; PR #147 owns verification and delivery status.

## Scope boundaries

The actual seeded inventory is 11 drinks (four waters, seven coffees), not the 64-entry provisional proposal or the manufacturer appendix's 71 research labels. No catalogue expansion was approved here.

Alcohol rules, ABV defaults and supplementary-water proposals remain separate. HealthKit eligibility, quantities and mapping remain separate under #95/#108; hydration credit must not be exported as consumed water. Native context-menu hierarchy warnings are separate from #102. No general nutrition, personalised goals or HealthKit writes are included.

This decision record does not close [#102](https://github.com/franksedivy/watered-ios/issues/102).
