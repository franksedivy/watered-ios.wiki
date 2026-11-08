# Plain tea estimate decisions — 8 November 2026

**Agreed with Frank under [#102](https://github.com/franksedivy/watered-ios/issues/102); population under [#101](https://github.com/franksedivy/watered-ios/issues/101) is proposed in [PR #148](https://github.com/franksedivy/watered-ios/pull/148), not yet merged.**

## Approved first batch

Plain brewed tea without milk or sugar. The same estimates apply hot or cold; no temperature, brew-strength or steeping-time controls.

| Drink / stable ID | Default serving | Hydration credit | Regular caffeine per 250 ml | Decaf per 250 ml |
| --- | ---: | ---: | ---: | ---: |
| Black tea / `black-tea` | 250 ml | 99% | 50 mg | 5 mg |
| Green tea / `green-tea` | 250 ml | 99% | 30 mg | 5 mg |
| White tea / `white-tea` | 250 ml | 99% | 30 mg | 5 mg |
| Herbal tea / `herbal-tea` | 250 ml | 99% | 0 mg | Not applicable |

Black, Green and White default to regular and offer decaf. Herbal has no caffeine selector and means caffeine-free infusions such as plain peppermint, chamomile or rooibos; blends containing tea leaves, mate or added caffeine are outside this entry. No tea has a shot selector. All four declare no alcohol.

Caffeine scales with the physical amount logged; hydration remains a fixed 99% regardless of decaf. A 500 ml Black tea logs 500 ml intake, 495 ml goal credit and 100 mg regular or 10 mg decaf caffeine. The volume picker uses 250 ml while volume is untouched; deliberate user choices and restored drafts take precedence, including across display-unit changes.

## Evidence and assumptions

These are approved product defaults, not universal measured values. The 99% credit is an accounting assumption, not a measured 1% physiological loss or caffeine penalty. A [black-tea trial](https://pubmed.ncbi.nlm.nih.gov/21450118/) found no significant hydration difference from water under its tested conditions; it does not establish this coefficient for all four teas.

[Mayo Clinic](https://www.mayoclinic.org/healthy-lifestyle/nutrition-and-healthy-eating/in-depth/caffeine/art-20049372) lists 48 mg Black and 29 mg Green per 237 ml, supporting rounded 50/30 mg references for our 250 ml serving. White's 30 mg is a shared assumption, not a claim that White is inherently lower in caffeine: [Chin et al.](https://pubmed.ncbi.nlm.nih.gov/19007524/) found overlapping caffeine amounts across tea types and less than 12 mg per serving in their decaf samples.

[Bigelow's decaf Green tea](https://www.bigelowtea.com/collections/bigelow-classics/products/green-tea-decaf-40-count) reports 1–8 mg. We choose 5 mg per 250 ml across decaf Black, Green and White for simplicity; direct evidence for decaf White is limited. Herbal zero applies only to the defined caffeine-free recipe. Identical hot/cold estimates simplify the product and do not imply identical extraction for all brewing methods.

## History, versions and remaining scope

PR #148 proposes content `development-6`: 15 drinks across Water, Coffee and Tea. Manifest 1, schema 3 and calculation version 2 remain unchanged. Existing Water/Coffee values and saved-entry formats are unchanged. Saved snapshots retain original facts and unknown estimates; supported repeats are new entries under current rules. No historical recalculation or database reset.

The [repository format and tea contract](https://github.com/franksedivy/watered-ios/blob/f5486ac32e9b58e336924bea5bdfccaa998aaca8/Docs/Drink-Catalogue-Files.md#plain-tea--approved-8-november-2026-101--102) owns implementation details. PR #148 owns verification and delivery status. Existing artwork fallbacks are sufficient for this batch; final custom artwork is separate.

Matcha, Matcha latte, Yerba mate, bubble teas and bottled/canned iced tea remain unapproved here. This batch does not close #101 or #102. Alcohol hydration policy and HealthKit mapping remain separate.
