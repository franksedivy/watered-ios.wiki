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

## Proposal: Expanded Drink Catalogue

**Status:** Draft for review, 6 October 2026. Not implemented.

This proposal describes the initial generic drink catalogue for milestone 0.5. The sections above describe the current implementation; this proposal does not replace those rules or establish new hydration coefficients.

The catalogue separates browsing categories, drink identity, preparation options and composition data. Categories help people find drinks. They do not determine hydration contribution, alcohol content or HealthKit export eligibility.

### Proposed Categories and Drink Types

| Category | Drink Types |
| --- | --- |
| Water | Still water, sparkling water, coconut water, flavoured water |
| Coffee | Latte, cappuccino, espresso, white coffee, cold brew, Greek frappe, americano, mocha, flat white, filter/drip coffee |
| Tea | Green tea, herbal tea, black tea, white tea, matcha, matcha latte, bubble milk tea, bubble fruit tea, yerba mate, bottled/canned iced tea |
| Juices | Fruit juice, vegetable juice, smoothie, aloe vera drink |
| Soft Drinks | Cola, diet cola, lemonade, tonic water, fruit drink, soda drink, ginger beer, squash |
| Wellness | CBD drink, apple cider vinegar drink, greens drink, vitamin drink, kombucha |
| Sports & Energy | Energy drink, sports drink, protein shake |
| Milk & Alternatives | Cow's milk, drinking yoghurt, milkshake, kefir, soy milk, rice milk, almond milk, chocolate milk, oat milk, hot chocolate |
| Alcohol | Beer, wine, spirits, mocktail, cocktail, sparkling wine, cider, non-alcoholic beer |
| Other | Broth, miso soup |

There are **64 provisional entries**, before resolving the white-coffee naming question or adding any further types.

### Scope and Naming

- Filter and drip coffee share one entry. Americano remains separate because its recipe is espresso-based and supports shot selection.
- Cold brew describes a brewing method, not just serving temperature. Greek frappe means the Greek-style iced coffee, not a blended cafe-style milk drink.
- Bottled/canned iced tea is a ready-to-drink product type, separate from choosing an iced preparation for another tea.
- Fruit juice and fruit drink remain separate. Soda drink covers Fanta/7UP-style drinks; exact generic recipe assumptions still need research.
- Squash appears only under Soft Drinks and means the prepared, diluted drink. Cordial can be an alternative search term.
- Ginger beer replaces ginger ale in this draft. They are different drinks, not alternative names for the same entry. This entry means the non-alcoholic soft drink.
- Drinking yoghurt, broth and miso soup describe prepared drinks. ACV drinks, greens and protein shakes likewise describe the prepared beverage, not vinegar, powder, paste or concentrate.
- Mocktails and non-alcoholic beer stay under Alcohol for browsing alongside their counterparts. Their actual alcohol content must come from the drink definition, not the category.
- Wellness describes product positioning, not an endorsement of health, cleansing or detox claims.

### Options and Preferences

Options apply only to relevant drinks. The model and UI should not offer every option on every entry.

| Option | Proposed Behaviour |
| --- | --- |
| Regular / Decaf | Coffee option with separate caffeine estimates. Decaf must not automatically mean zero caffeine. Regular is the proposed initial default. |
| Single / Double shot | Espresso-based coffees. For latte-style drinks, changing shots keeps the total drink volume unchanged and changes the recipe proportions. Espresso can have shot-dependent serving defaults. |
| Hot / Iced | Preparation option where appropriate, without duplicating each drink in the catalogue. Cold brew and bottled iced tea remain distinct entries. |
| Milk choice | A preference collected during onboarding and stored in Profile. Applicable drinks use it by default; a per-drink override does not change the saved preference. |
| Water / Milk base | Proposed preparation option for protein shakes. A milk preparation uses the Profile preference unless overridden. |
| Still / Sparkling | Option for flavoured water. Flavoured water defaults to unsweetened. |
| Serving volume | An optional default per drink, with a fallback when absent. The user can change it. Volume refers to the finished drink. |

Matcha latte and bubble milk tea should participate in the milk-preference behaviour. The final recipe rules and supported milk choices still need review.

For a latte, an additional shot replaces some milk within the selected total volume. Estimated caffeine, and milk-derived composition where modelled, should reflect that recipe change. The total volume must not double when the user selects a double shot.

A logged drink should preserve the preparation and milk choice used at submission. Changing a Profile preference later must not reinterpret previous entries. The exact persistence representation remains an implementation decision.

### Composition Data

Composition is separate from category, display name and hydration calculation. The following fields are proposed; they are not all required for every drink.

| Property | Proposed Representation |
| --- | --- |
| Alcohol | ABV percentage, with unknown distinct from zero. |
| Caffeine | Optional concentration for an appropriate prepared recipe, or a shot-based estimate for espresso-based drinks. Do not scale every coffee's caffeine directly with total cup volume. |
| Total sugar | Optional grams per 100 ml of the prepared drink. Added sugar is not required initially. |
| CBD | Optional declared mg per 100 ml, retaining the original labelled serving and source. Do not invent a default dose for the generic CBD drink. |
| Sodium | Optional mg per 100 ml. |
| Carbohydrate | Optional grams per 100 ml, separate from the total-sugar field. |
| Protein | Optional grams per 100 ml. |
| Water content | Optional evidenced estimate, with its measurement basis documented. Water content is not a hydration-effectiveness multiplier. |

Each populated value should record its source and whether it is product-specific, a generic estimate or a declared label value. Unknown must not silently become zero. An unsweetened preparation does not, by itself, establish a verified zero-sugar value.

These are catalogue properties, not mandatory questions for someone logging a drink. Broad entries such as smoothies and cocktails must not imply product-level precision. Values should remain unknown where a representative estimate cannot be supported.

Recording caffeine, sugar, sodium or CBD does not automatically justify a hydration penalty or benefit. Hydration contribution rules require separate evidence and review. CBD data would describe composition, not recommend doses.

### Future Branded Products

The proposed progression is:

```text
Category -> Generic drink -> Specific product
Soft Drinks -> Cola -> Coca-Cola Original
Soft Drinks -> Cola -> Pepsi
```

The initial catalogue stops at generic drinks. Each category and generic drink should have a stable identity independent of its display name. A future branded product can reference its generic drink and provide product-specific composition and serving information.

Generic estimates should have a documented basis, not an unexplained average of brands. Adding a specific product later must not retrospectively turn previously logged generic drinks into that product.

An external product catalogue or brand integration is a future extension, not part of this initial proposal.

### Open Decisions and Research

- **White coffee:** Keep a generic entry, or use it as a search term for coffee with milk? It remains in the count until this is agreed.
- **Additional coffees:** Instant coffee, cortado and espresso macchiato were suggested but have not been confirmed. Ristretto, lungo, Turkish coffee and Vietnamese coffee are later candidates, not included entries.
- **Sugar-free variants:** Diet cola remains separate for now. A broader Regular / Sugar-free option for applicable soft drinks is undecided.
- **Mineral water:** Proposed as an attribute of still or sparkling water rather than a mutually exclusive drink type; confirm how it should appear in browsing and search.
- **Milk defaults:** Research the initial Profile preference, cow's milk fat level, and sweetening assumptions for plant milks. Confirm any initial milk-specific override options.
- **Generic recipes:** Define representative recipes for smoothies, milkshakes, bubble teas, Greek frappe, cocktails, mocktails and other broad entries. Clarify included toppings and sweetening where relevant.
- **Serving defaults:** Research serving volumes and default shot counts by drink. A generic default is a documented assumption, not a universal cafe standard.
- **Iced volume:** Define whether the logged volume excludes ice and how preparation affects composition estimates.
- **Evidence and history:** Review composition sources and contribution rules separately, and agree how rule changes affect historical calculations before implementation.

The next review should resolve catalogue membership and option boundaries before numerical defaults are populated or the related implementation tickets are updated.
