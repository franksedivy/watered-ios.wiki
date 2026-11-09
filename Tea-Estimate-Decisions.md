# Tea estimate decisions — 8 November 2026

**Agreed with Frank under [#102](https://github.com/franksedivy/watered-ios/issues/102); the first batch under [#101](https://github.com/franksedivy/watered-ios/issues/101) was merged in [PR #148](https://github.com/franksedivy/watered-ios/pull/148) as `f09c7b3` on 9 November 2026.**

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

PR #148 delivered content `development-6`: 15 drinks across Water, Coffee and Tea. Manifest 1, schema 3 and calculation version 2 remain unchanged. Existing Water/Coffee values and saved-entry formats are unchanged. Saved snapshots retain original facts and unknown estimates; supported repeats are new entries under current rules. No historical recalculation or database reset.

The [repository format and tea contract](https://github.com/franksedivy/watered-ios/blob/f5486ac32e9b58e336924bea5bdfccaa998aaca8/Docs/Drink-Catalogue-Files.md#plain-tea--approved-8-november-2026-101--102) owns implementation details. PR #148 owns verification and delivery status. The merged first batch includes artwork for all four plain teas.

The six remaining teas were subsequently approved below. Neither batch closes the wider #101 or #102. Alcohol hydration policy and HealthKit mapping remain separate.

## Approved second batch — 8 November 2026

| Drink / stable ID | Default serving | Hydration credit | Regular caffeine per 250 ml | Caffeine-free option |
| --- | ---: | ---: | ---: | --- |
| Matcha / `matcha` | 250 ml | 99% | 60 mg | No |
| Matcha latte / `matcha-latte` | 250 ml | 92% | 60 mg | No |
| Bubble milk tea / `bubble-milk-tea` | 250 ml | 93% | 60 mg | No |
| Bubble fruit tea / `bubble-fruit-tea` | 250 ml | 95% | 30 mg | Yes: 0 mg |
| Yerba mate / `yerba-mate` | 250 ml | 99% | 80 mg | No |
| Iced tea / `iced-tea` | 330 ml | 95% | 20 mg | Yes: 0 mg |

The two **Caffeine-free** toggles start off and represent a recipe without a caffeinated tea base, not decaffeination. Hydration stays fixed for both variants. No other preparation controls are included. Bubble-tea volume is drinkable liquid only, excluding pearls, jelly and unconsumed ice. Iced tea means lightly sweetened bottled/canned tea. Matcha and brewed mate have the same hot/cold estimates; bottled energy-style mate is excluded.

Matcha assumes 2 g powder per 250 ml; Matcha latte uses the same dose with 50 ml water and 200 ml milk. Bubble milk tea retains the audit's 150 ml lightly sweetened tea / 100 ml milk recipe. These are generic accounting and caffeine assumptions, not universal measured hydration values. The Iced tea caffeine default is an agreed approximation; stronger branded products can contain substantially more.

The [repository decision record and sources](https://github.com/franksedivy/watered-ios/blob/2071114604f68cac206f241339f41a445234bdec/Docs/Drink-Catalogue-Files.md#remaining-teas--approved-8-november-2026-99--101--102) owns full recipes, source limitations and implementation details. The six-tea implementation is on `feature/101-six-teas` at `acf5384`, content `development-7` (21 drinks), including Frank's six artwork sets and merged PR #148. No PR requested or created. [Hosted CI](https://github.com/franksedivy/watered-ios/actions/runs/42580573933) passed on this revision: **228 unit tests and 37 UI tests**, zero failures (Xcode 27.1 / iPhone Air / iOS 27.0). It covers estimates, units, caffeine-free persistence, unchanged old snapshots/unknowns, repeat logging, serving defaults and the new toggle flow. The hosted Iced tea screenshot was inspected: bundled artwork, Caffeine-free control and 330 ml default render correctly. Local Xcode 27.2 build-for-testing passed on the implementation before the artwork was added; no local simulator tests were run. Physical-device review remains outstanding.

The distinct `caffeine-free` stored value is additive; existing regular/decaf raw values and all saved estimates remain unchanged. No historical recalculation or database reset. Supported repeats create fresh entries under current rules. Manifest 1, schema 3 and calculation version 2 are unchanged. All six new asset sets are supplied at 1×, 2× and 3×; existing fallback rendering remains available if an asset is missing. Sheet layout/animation remains separate in #149; no PR is created without Frank's explicit request.

## First batch verification update

PR #148 at `352cc78` passed [hosted CI](https://github.com/franksedivy/watered-ios/actions/runs/42526027045): **223 unit tests and 36 UI tests**, zero failures, on Xcode 27.1 / iPhone Air / iOS 27.0. It includes the four tea artwork sets and shortened Water/White display names; existing IDs, estimates and captured history are unchanged. The successful result artifact was published, but its download timed out, leaving agent screenshot review incomplete. Physical-device review remains outstanding. Frank merged PR #148 as `f09c7b3` on 9 November 2026. The six-tea batch remains separate, without a PR.
