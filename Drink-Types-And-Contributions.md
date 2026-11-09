> **10 November 2026 Alcohol decision update (#99, #101, #102):** Alcoholic preparations give **0% hydration-goal credit** while their full volume counts as fluid intake. Supported non-alcoholic preparations give **95%**, covering up to **0.5% ABV** with exact ABV unknown. The eight entries, ABV presets, caffeine assumptions, evidence limits and preserved-history contract are owned by the [repository decision record](https://github.com/franksedivy/watered-ios/blob/0761c6cd7ab8c6d4342b7a5676e1c5826b611d04/Docs/Drink-Catalogue-Files.md#alcohol--approved-10-november-2026-99-101-102). Implementation is pushed on `feature/101-alcohol` at `0761c6c`; hosted unit CI is pending and no PR has been created. Earlier formula examples and unresolved goal-credit statements below are historical; saved estimates are not recalculated. Separate supplementary-water guidance and HealthKit mapping are outside this batch.

> **8 November 2026 tea decision update:** [Plain tea decisions](Tea-Estimate-Decisions) supersede earlier provisional values for Black, Green, White and Herbal tea. The four-drink implementation is proposed in PR #148; other Tea proposals remain open.

> **7 November 2026 decision update:** [Coffee estimate decisions](Coffee-Estimate-Decisions) records the approved fixed hydration percentages, regular/decaf caffeine defaults, per-drink shot defaults and saved-history policy. The current seed has 11 drinks. Earlier recipe calculations and pending coffee sign-offs below are historical research context, not dynamic shot-based hydration rules. The decision record takes precedence for those 11 drinks; other proposals remain unapproved. Implementation merged in [PR #146](https://github.com/franksedivy/watered-ios/pull/146) on 7 November 2026; this is not release evidence. Repository documentation owns current implementation details.

## Historical Nine-Drink Baseline

Watered now uses hydration contribution rules rather than assuming every drink has a simple water-content ratio.

The [drink hydration evidence review](Research:-Drink-Hydration-Evidence) and [manufacturer audit](Research:-Drink-Manufacturer-Audit) examine the expanded list. They do not change the rules below; manufacturer recipes, measured retention and app contribution percentages are kept separate.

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

> **Evidence and product update, 11 October 2026:** The formula below is the documented first-pass heuristic, not a measured physiological loss. A separate alcohol warning and supplementary water recommendation are now the provisional product direction. Approximately 350 ml alongside a typical alcoholic drink is a guidance-based starting candidate, not a validated fluid-loss calculation. The drink's main-goal contribution and the supplementary calculation remain unresolved. See [[Research: Alcohol And Hydration]] and [[Decision Log]]. This documentation does not change the implemented rules or historical entries.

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

**Status:** Catalogue list remains a draft for review. Foundation and initial tracking scope agreed on 7 October 2026; not implemented.

This proposal describes the initial generic drink catalogue for milestone 0.5. The sections above describe the current implementation; this proposal does not replace those rules or establish new hydration coefficients.

The catalogue separates browsing categories, drink identity, preparation options and composition data. Categories help people find drinks. They do not determine hydration contribution, alcohol content or HealthKit export eligibility.

### Agreed Foundation and Initial Scope

- Use bundled JSON loaded into typed Swift models. The initial implementation works entirely offline and does not require a catalogue service.
- Establish clean stable IDs now. There are no production users, so preserving the nine old identifiers or migrating 0.4 development stores is not a requirement. A documented development-store reset may be needed; never silently reset a store or treat this as the future production migration policy.
- Keep drink type, volume, hydration contribution, relevant ABV and optional caffeine estimates in scope. Include shot count and regular/decaf options where applicable.
- Defer sugar, carbohydrate, protein, sodium, CBD and general nutrition tracking. Do not populate or expose those fields merely because they were discussed in the initial proposal.
- Defer milk preferences, onboarding milk selection and per-drink milk overrides. Standalone milk/alternative drinks remain catalogue entries; mixed drinks use documented generic recipes.
- Save the preparation used, calculated contribution and available caffeine estimate with the logged entry, alongside rule/catalogue version information. Catalogue updates apply to new logs only, not existing entries, totals or pending export quantities. Exact field names and storage layout are implementation work under #100/#103.
- Retired or removed types stay visible in saved history but are unavailable for new logging, including through Recents. Repeating a currently available recent drink is a new log and uses the active rules; it does not copy the previous entry's estimates.
- Validate the catalogue before making it available. Never silently delete history or guess hydration/export eligibility when a definition is missing or invalid.

The HealthKit direction now includes optional water and caffeine export, not general nutrition export. Quantity/eligibility details, partial authorization, retry and deletion policies still require the #95/#96 review. Recording caffeine locally is not proof that the export integration exists.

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

### Initial Options

Options apply only to relevant drinks. The model and UI should not offer every option on every entry.

| Option | Proposed Behaviour |
| --- | --- |
| Regular / Decaf | Coffee option with separate caffeine estimates. Decaf must not automatically mean zero caffeine. Regular is the proposed initial default. |
| Single / Double shot | Espresso-based coffees. For latte-style drinks, changing shots keeps the total drink volume unchanged and changes the recipe proportions. Espresso can have shot-dependent serving defaults. |
| Hot / Iced | Preparation option where appropriate, without duplicating each drink in the catalogue. Cold brew and bottled iced tea remain distinct entries. |
| Still / Sparkling | Option for flavoured water. Flavoured water defaults to unsweetened. |
| Serving volume | An optional default per drink, with a fallback when absent. The user can change it. Volume refers to the finished drink. |

Shot count and regular/decaf are the required initial modifiers because they affect caffeine estimates. Hot/iced and still/sparkling remain catalogue preparation concepts; the exact 0.5 controls need review and must not grow into a full recipe editor. Diet cola remains a distinct entry without a required generic sugar-free switch.

For a latte, an additional shot replaces some milk within the selected total volume. Estimated caffeine follows the coffee dose. The total volume must not double when the user selects a double shot. Milk-derived nutrition is not tracked in this scope.

Milk preferences and overrides, protein-shake base selection, and detailed recipe customisation are deferred. Use a documented default recipe where required and leave unsupported estimates unknown.

### Initial Calculation Data

Calculation inputs and results are separate from category and display name. The initial scope is:

| Property | Proposed Representation |
| --- | --- |
| Alcohol | ABV percentage, with unknown distinct from zero. |
| Caffeine | Optional concentration for an appropriate prepared recipe, or a shot-based estimate for espresso-based drinks. Do not scale every coffee's caffeine directly with total cup volume. |
| Hydration contribution | An evidence-reviewed rule or explicit unknown, resolved and saved when a drink is logged. |
| Export policy | Separate water/caffeine eligibility and quantity policy references agreed in #95. A hydration contribution is not automatically consumed water. |

Each populated value should record its source and whether it is product-specific, a generic estimate or a declared label value. Unknown must not silently become zero. Decaf must not be assigned zero caffeine without supporting data.

These are catalogue properties, not mandatory questions for someone logging a drink. Broad entries such as smoothies and cocktails must not imply product-level precision. Values should remain unknown where a representative estimate cannot be supported. Caffeine content alone does not justify a hydration penalty.

### Deferred Nutrition and Customisation

The earlier proposal considered total sugar, carbohydrate, protein, sodium, CBD content, general water-content data, milk preferences and detailed recipe choices. General nutrition tracking and its UI are deferred to keep Watered focused on hydration and caffeine. No speculative nutrient fields or broad nutrition HealthKit permissions are required now. If #95 needs a water-content estimate for its water-export policy, review that narrowly rather than treating it as approval for nutrition tracking.

Milk and plant alternatives remain separate standalone drinks. A generic latte is not personalised to someone's milk choice, and its estimates must not claim otherwise. A CBD drink remains selectable without a tracked CBD dose or a CBD-specific hydration adjustment.

### Catalogue Contract Clarifications

Agreed on 10 October 2026 for #100 and its downstream implementation tickets:

- Keep `name` as the readable fallback. Derive localisation keys from stable IDs rather than requiring another JSON field. Localisation integration remains implementation work; fallback names must remain usable when a translation is unavailable.
- `schemaVersion` describes JSON compatibility; `version` identifies catalogue content. Version application calculation logic separately. Saved entries retain both the content version and calculation version used when logging; see [Persistence](Persistence#planned-catalogue-snapshots).
- Use a drink's optional `defaultVolume`, expressed in millilitres, converted to the selected display unit. When absent, retain the existing form defaults: 330 ml, 12 US fl oz or 8 imperial fl oz, according to the selected unit. Shared volume presets remain outside the catalogue for now.
- The form must be able to select a supplied default even when it is not one of its shared presets. The picker integration belongs to #104; the catalogue model does not require a per-drink preset list.
- Saved entries preserve identity, fallback name, preparation, amount/unit and resolved estimates rather than copying an entire definition. #103 implements the agreed snapshot contract; #95/#96 retain ownership of HealthKit policy and export state.

These decisions do not mean that catalogue-driven selection, localisation or snapshot persistence is already wired into the app.

### Offline-First Catalogue Updates

Future delivery is tracked in [#120](https://github.com/franksedivy/watered-ios/issues/120), separately from the initial bundled implementation:

- Ship bundled JSON so first launch works offline. Prefer the last successfully validated local catalogue once updates exist.
- Check periodically without blocking logging. Validate a complete candidate before atomically activating it; failed or invalid updates leave the working version intact.
- Version the schema separately from catalogue content. New drinks using supported capabilities can arrive remotely; new controls or calculation methods may require an app release. Remote data is not executable code.
- Keep bundled assets and SF Symbols where appropriate. New remote assets can be downloaded and cached with local fallbacks, so missing artwork never prevents logging.
- Retire entries from all new-selection paths without modifying saved history, stored estimates or exported HealthKit samples.

Hosting, update cadence, cache limits, trusted delivery and asset recovery remain follow-up decisions. No service or network implementation is required to close #100 or the initial #99 catalogue parent.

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
- **Sugar-free variants:** Diet cola remains separate. A general sugar-free control and sugar tracking are deferred, not blockers.
- **Mineral water:** Proposed as an attribute of still or sparkling water rather than a mutually exclusive drink type; confirm how it should appear in browsing and search.
- **Generic recipes:** Define representative hydration/caffeine assumptions for smoothies, milkshakes, bubble teas, Greek frappe, cocktails, mocktails and other broad entries. Document milk and other ingredient assumptions without requiring nutrition tracking or customisation controls.
- **Serving defaults:** Research serving volumes and default shot counts by drink. A generic default is a documented assumption, not a universal cafe standard.
- **Iced volume:** Define whether the logged volume excludes ice and how preparation affects composition estimates.
- **Evidence:** Research and review new hydration, ABV and caffeine defaults before assigning estimates. The historical policy is settled: saved results do not change when the catalogue changes.

Catalogue membership and recipe research do not block starting the model, bundled JSON loader, validation and lookup with a small fixture. Resolve the remaining content questions before finalising the full seed. The related work is tracked in #100 (contract), #101 (content), #102 (evidence/calculation), #103 (saved snapshots), #104 (selection), and #105 (verification).
