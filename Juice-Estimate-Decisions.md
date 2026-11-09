# Juice Estimate Decisions

Approved 9 November 2026. Parent #99; catalogue population #101; estimate review #102.


Content `development-8` adds `juices.json` after Tea. The seed now has 25 drinks.
Manifest 1, schema 3 and calculation version 2 are unchanged. All four drinks have
250 ml defaults, known zero caffeine (`caffeine.kind: none`), no alcohol
(`alcohol.kind: none`) and no preparation or flavour controls.

| ID / display name, in order | Hydration contribution | Credit for 250 ml | Scope |
| --- | ---: | ---: | --- |
| `fruit-juice` / Fruit juice | 90% | 225 ml | 100% fruit juice; no sweetened/diluted fruit drinks or added caffeine |
| `vegetable-juice` / Vegetable juice | 95% | 237.5 ml | 100% vegetable juice, including vegetable-only blends; excludes fruit-and-vegetable blends |
| `smoothie` / Smoothie | 85% | 212.5 ml | Drinkable fruit/vegetable smoothies and blends; excludes milk, yoghurt and protein-based versions or caffeinated additions |
| `aloe-vera-drink` / Aloe vera drink | 90% | 225 ml | Ready-to-drink diluted aloe beverage, including pulp; representative estimate uses a sweetened bottled drink, excluding concentrates, supplements and caffeinated blends |

These are approved generic Watered accounting assumptions, not measured physiological
hydration fractions or market averages. They do not imply that the remainder causes
fluid loss. Fluid intake retains the entire consumed volume; goal credit uses the
fixed ratio. No extra caffeine penalty or health benefit is inferred.

### Evidence and limitations

- Fruit juice's 90% is a newly approved generic assumption. The
  [USDA fruit composition tables](https://www.ars.usda.gov/ARSUserFiles/80400535/Data/SR/SR28/reports/sr28fg09.pdf)
  report raw orange juice at 88.3 g water per 100 g, but composition by mass does not
  establish a volume-based hydration coefficient across fruit juices. An
  [orange-juice hydration trial](https://pubmed.ncbi.nlm.nih.gov/26702122/) does not
  establish a 10% hydration loss relative to water.
- Vegetable juice retains the audit's provisional 95%. The ingredient list for
  [V8 Original](https://www.campbells.com/v8/products/v8-vegetable-juice/original-100-vegetable-juice/)
  supports the vegetable-only, non-caffeinated example; it does not establish 95%
  physiological credit. Vegetable blends and solids vary.
- Smoothie retains the audit's provisional 85% for drinkable puree and juice.
  [Innocent's ingredient information](https://www.innocentdrinks.co.uk/get-in-touch/faqs)
  provides recipe context, not a measured coefficient. A component-based calculation
  remains unsupported without representative puree/juice proportions and rules.
- Aloe vera drink retains the audit's provisional 90%.
  [ALO Original](https://alodrink.com/alo-original/alo-exposed/) lists water, aloe juice,
  pulp and sweeteners without caffeine sources;
  [Aloevine Original](https://aloevine.com/flavors/original/) lists 8% aloe gel.
  Neither label establishes a hydration fraction; gel percentage is not hydration
  contribution. Unsweetened aloe water may differ from this representative recipe.

The [manufacturer audit](https://github.com/franksedivy/watered-ios/wiki/Research:-Drink-Manufacturer-Audit)
retains historical proposals; the approved values above supersede its older
unreviewed juice scores. Zero caffeine applies to the defined recipes, not tea,
coffee, guarana or energy blends.

### Presentation and history

Juices uses iOS orange (`Color.orange`) and `takeoutbag.and.cup.and.straw`. Selected
drink tiles retain the existing category-coloured border and neutral fill; names
retain the existing primary text style (black in light appearance). Bundled artwork
can be supplied under the four stable IDs; until then the existing fallback renders.

Existing Water/Coffee/Tea JSON, saved snapshots, unknown estimates and persistence
fields remain unchanged. Only new logs capture development-8; repeating a supported
recent drink resolves current rules without changing its original record. Serving
defaults apply only to untouched volume; chosen and restored amounts remain intact.
No database reset, HealthKit mapping, alcohol-policy or #149 sheet-layout change is
included. Tests cover catalogue membership, units, saved-fact round trips, repeats,
no preparation controls, volume defaults and saved hydration totals.

## Implementation and verification

Implemented on `feature/101-juices` at `5b52970`; no PR created. [Repository decision record](https://github.com/franksedivy/watered-ios/blob/5b529705225fd5db2be447dea60f166995a584e5/Docs/Drink-Catalogue-Files.md#juices--approved-9-november-2026-99--101--102).

All 21 prior definitions are byte-identical. JSON membership, local documentation links and whitespace checks passed. [Hosted CI](https://github.com/franksedivy/watered-ios/actions/runs/42592219560) is running; no suite pass is claimed yet. Juice artwork and physical-device review remain outstanding. #149 remains separate.
