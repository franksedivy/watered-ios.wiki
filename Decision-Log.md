This log records significant choices and their rationale. Detailed behaviour lives on the linked pages; delivery scope lives in tickets. Dates are included where recorded.

## 22 November 2026 — HealthKit lifecycle handoff completed

**Approved under #96 / #106.** New entries only, eligibility by creation time and current per-type authorization. Disable pauses uploads without clearing existing Health samples; re-enable resumes eligible pending work without backfill. Persist frozen per-type payloads and retry identity. Soft deletion retains hidden drink details until Health cleanup resolves, then purges them; blocked cleanup has no expiry. Debug reset follows the same policy. No automatic recreation after acknowledged samples are deleted in Health; the unacknowledged-write crash limitation is accepted.

[Technical decision, verification scenarios and implementation slices](HealthKit-Export-Lifecycle). Historical export is deferred to #165. This supersedes earlier undecided lifecycle statements. Documentation is published; #109/#110 and the other integration children still own implementation and device verification.

## 14 November 2026 — HealthKit mapping handoff completed

**Approved under #95 / #106.** All 60 water estimates and positive saved caffeine
mapping are reviewed. Alcohol uses fractional 14 g standard drinks from saved
volume/exact ABV; unknown or bounded-only ABV omits alcohol. Types are independent;
use loggedAt and preserve manual provenance. No hydration-credit substitution,
historical recalculation or general read/import access.

[Final matrix, examples, evidence and follow-ups](HealthKit-Export-Mapping).
This supersedes the pending-review statements in the 10 November entry below.
Catalogue and alcohol conversion unit CI passed; code is pushed, not merged or
released. #95 is complete as a policy decision; #96 lifecycle and #107–#112
integration remain separate. [Owning repository record](https://github.com/franksedivy/watered-ios/blob/569bbd009bac8daba6000542374c03c323f76ea0/Docs/decisions/001-healthkit-export-mapping.md).

## 10 November 2026 — HealthKit water content and saved snapshots

**Direction and structure agreed with Frank under #95 / #106; not merged or released.** HealthKit water should represent estimated water content, separate from beverage volume and hydration-goal credit. This supersedes the earlier narrow Still/Sparkling/Infused-only policy; the suggested full-beverage-volume approximation was also rejected. Beer can contain water despite zero Watered goal credit. The example 330 ml × 90% = 297 ml is illustrative, not an approved beer estimate.

Schema 5 / development-15 adds explicit unknown-or-fraction water content to all 60 definitions. All values remain unknown pending review. Calculation version 4 captures optional water millilitres in snapshots and SwiftData; existing rows remain unknown, and repeats use current rules. No historical recalculation, reset or HealthKit writes.

Positive saved caffeine estimates and point-in-time `loggedAt` semantics remain agreed. Alcohol export is a requested review direction; Apple's standard-drink count requires a separately reviewed conversion and permission scope. #96 lifecycle/backfill/retry/deletion remains undecided.

[Owning decision and implementation handoff](https://github.com/franksedivy/watered-ios/blob/f8531cea1fa2992fbbeb6f1c43d8f7523829538b/Docs/decisions/001-healthkit-export-mapping.md). Structure pushed on `feature/95-healthkit-mapping`; hosted CI pending at this entry. #95 remains open for per-drink water-content review and final mapping. No PR, merge or release authorized.


## 10 November 2026

### Give Alcohol Zero Goal Credit And Preserve Recorded History

**Agreed under #102; implementation pushed under #101, not merged or released.** Use Beer, Cider, Wine, Sparkling wine, Fortified wine, Spirits, Liqueur and Cocktail in that order, with iOS indigo and `wineglass.fill`. Full consumed volume remains fluid intake; alcoholic preparations contribute zero towards the hydration goal. This is a product policy, not a universal physiological dehydration claim. Supported non-alcoholic preparations use 95% credit, an upper bound of 0.5% ABV and unknown exact ABV. Cocktails and liqueurs retain unknown caffeine; the other six entries use 0 mg. Discrete ABV choices and preparation toggles are captured with new entries. Preserve all saved estimates, including historical negative and unknown values; repeats use current rules. No store reset. #149 and HealthKit mapping remain separate.

[Complete approved defaults, scopes, sources and schema/history contract](https://github.com/franksedivy/watered-ios/blob/0761c6cd7ab8c6d4342b7a5676e1c5826b611d04/Docs/Drink-Catalogue-Files.md#alcohol--approved-10-november-2026-99-101-102). Branch `feature/101-alcohol`, commit `0761c6c`; hosted unit CI pending, UI/device review outstanding, no PR created. The 11 October provisional main-goal question is resolved by this decision; separate supplementary-water guidance remains outside this implementation.

## 8 November 2026

### Add Four Plain Teas With Shared Serving and Hydration Defaults

**Agreed under #102; implementation proposed in [PR #148](https://github.com/franksedivy/watered-ios/pull/148) under #101.** Black, Green, White and caffeine-free Herbal use 250 ml serving defaults and 99% goal credit, equally hot or cold. Regular caffeine is 50/30/30/0 mg per 250 ml; decaf Black/Green/White use 5 mg. Explicit user volume choices and restored drafts take precedence over defaults. Preserve all saved history; the rest of the catalogue remains open.

[Full tea decisions, sources and uncertainty](Tea-Estimate-Decisions).

## 7 November 2026

### Use Explicit Caffeine and Alcohol Content Objects

**Agreed; implementation merged in [PR #147](https://github.com/franksedivy/watered-ios/pull/147).** Use one typed object per content property: `none`, `unknown`, or caffeine `options` / alcohol `abv`. Omit irrelevant fields and reject contradictory or missing required data. Group caffeine defaults with their options; author alcohol ABV once, separately from hydration policy. Preserve all saved history and the reviewed coffee values. This remains part of #102.

[Decision details and schema/history boundaries](Coffee-Estimate-Decisions#follow-up-simpler-caffeine-and-alcohol-json).

### Keep Fixed Hydration Contributions and Adopt Reviewed Coffee Caffeine Defaults

**Agreed; implementation merged in [PR #146](https://github.com/franksedivy/watered-ios/pull/146) on 7 November 2026. This does not establish a released app version.** Keep fluid intake separate from goal credit and retain existing per-drink hydration percentages. Shots and decaf affect caffeine only. Every espresso-based drink offers 0–4 shots with drink-specific defaults; brewed Coffee with milk and ready-to-drink Cold brew use volume-based estimates. Display contribution percentages rounded down to at most one decimal without changing calculation precision. Preserve all saved history; new logs and supported repeats use active rules.

[Full decision tables, assumptions, history policy and scope](Coffee-Estimate-Decisions). Alcohol, HealthKit mapping and native menu warnings remain separate; #102 remains open.

## 11 October 2026

### Separate Alcohol Guidance From The Base Goal

**Provisional:** keep the base daily goal unchanged and show an alcohol warning with a separate suggested-water target. This makes alcohol visible without presenting an exact dehydration debt. The starting quantity, evidence limits and unresolved calculation rules are recorded in [Alcohol And Hydration Research](./Research:-Alcohol-And-Hydration#provisional-product-direction). Not implemented; numerical guidance requires clinical review before release.

## 7 October 2026

### Use An Offline-First JSON Drink Catalogue

Use bundled, validated JSON with stable identities and explicit versions so content can evolve independently of the UI. The contract and loader are implemented; content expansion and app integration remain in progress. Remote delivery must retain a working local fallback.

[Catalogue design](Drink-Types-And-Contributions#agreed-foundation-and-initial-scope) | [#99](https://github.com/franksedivy/watered-ios/issues/99), [#100](https://github.com/franksedivy/watered-ios/issues/100), [#120](https://github.com/franksedivy/watered-ios/issues/120)

### Preserve Logged Contribution And Caffeine Estimates

**Agreed; implementation pending:** save the estimates used when logging. New catalogue rules apply to new entries, not historical totals or pending exports. Retired drinks remain readable in history but unavailable for new selection.

[Saved-entry policy](Persistence#planned-catalogue-snapshots) | [#103](https://github.com/franksedivy/watered-ios/issues/103)

### Focus On Hydration And Caffeine

Keep tracking focused on hydration, relevant alcohol content and caffeine, including preparation choices that materially affect estimates. Do not expand into a general nutrition diary. Planned HealthKit integration is optional water/caffeine export, not general reading or import; mapping and lifecycle decisions remain open.

[Catalogue choices](Drink-Types-And-Contributions#initial-options), [HealthKit mapping](Persistence#healthkit-mapping-assumptions) | [#99](https://github.com/franksedivy/watered-ios/issues/99), [#95](https://github.com/franksedivy/watered-ios/issues/95), [#96](https://github.com/franksedivy/watered-ios/issues/96), [#106](https://github.com/franksedivy/watered-ios/issues/106)

## 4 October 2026

### Save Display-Unit Selections Explicitly

Save the preference before applying it to the UI; retain the previous selection on failure. This prevents displayed and persisted settings from silently diverging.

[Settings persistence](Persistence#settings-loading-and-display-unit-saves) | [#116](https://github.com/franksedivy/watered-ios/issues/116)

### Defer Production Custom-Event Collection

Use Apple-provided reporting when available and local events during development. Release analytics remains a no-op until a collection mechanism and privacy approach are agreed; no provider has been selected.

[Analytics status and questions](Analytics-And-Privacy) | [#84](https://github.com/franksedivy/watered-ios/issues/84)

## 27 September 2026

### Target The Latest Stable iOS Release

Adopt the latest stable iOS SDK and minimum version after build, test and device validation, accepting reduced older-device compatibility to use current frameworks. The minimum is iOS 27; beta releases do not set the requirement. SDK adoption does not require a UI rewrite.

Swift language mode is a separate decision: app and test targets use Swift 5 mode, with MainActor default isolation on the app target. This is not a completed Swift 6 migration.

[Platform support](Hydration-Model#platform-support) | [#68](https://github.com/franksedivy/watered-ios/issues/68)

### Preserve Historical Hydration Goals

Keep a separate record of committed goal changes so future reporting can use the relevant historical goal. Profile commits the final draft on dismissal, not every intermediate adjustment; goal-change time is independent of later settings updates.

[Goal history](Persistence#historical-hydration-goals) | [#93](https://github.com/franksedivy/watered-ios/issues/93)

## Established Decisions

These choices have no decision date recorded here.

| Decision | Rationale and detail |
| --- | --- |
| Build model-first and separate responsibilities. | Keep calculations testable independently of UI; parent screens coordinate and child views present. [Architecture](Architecture-Overview#product-principles). |
| Use Foundation measurements and separate calculation from display units. | Centralise conversion and formatting rather than scattering conversion constants through views. [Units](Hydration-Model#units). |
| Put display-unit selection in Profile and persist it. | Use locale-based defaults until the user chooses; saved preferences take precedence without rewriting logged amounts. [Units](Hydration-Model#units), [#78](https://github.com/franksedivy/watered-ios/issues/78). |
| Separate raw liquid volume from estimated hydration contribution. | Show consumption independently of progress calculations; unknown contribution is not zero. [Hydration model](Hydration-Model#core-concepts). |
| Use an alcohol contribution rule rather than a fixed water-content ratio. | **Existing heuristic under review**, not validated fluid loss. [Current rule](Drink-Types-And-Contributions#alcohol-contribution), [evidence audit](./Research:-Alcohol-And-Hydration#audit-of-the-existing-formula), [#17](https://github.com/franksedivy/watered-ios/issues/17). |
| Use named root views and native tab navigation. | Make ownership clear and follow platform conventions; keep Add Drink as a separate sheet-opening action. [App and navigation](Architecture-Overview#app-and-navigation). Native placement is being evaluated in [#94](https://github.com/franksedivy/watered-ios/issues/94). |
| Convert form drafts and structured recent-drink shortcuts into new entries. | Keep model creation outside rendering; a recent shortcut creates a new drink rather than reusing history. [Entry creation](Hydration-Model#add-drink-entry-creation), [Recents](Persistence#recent-drinks-from-history). |
| Give temporary UI clear ownership and separate appearance from coordination. | Let prototypes evolve without accumulating model logic or styling constants in screen coordinators. [Views and appearance](Architecture-Overview#views-and-appearance). |
| Log meaningful actions and state changes, not routine rendering. | Repeated SwiftUI evaluation makes render-time logs noisy and misleading. [#41](https://github.com/franksedivy/watered-ios/issues/41). |
| Store drinks and settings locally in SwiftData. | Keep related data in one Apple-native persistence layer rather than separate JSON or UserDefaults stores. Cloud sync remains a separate integration. [Persistence](Persistence#persistence-direction), [#77](https://github.com/franksedivy/watered-ios/issues/77), [#78](https://github.com/franksedivy/watered-ios/issues/78). |
| Keep HealthKit separate from Watered's primary store. | Local logging must work independently of HealthKit availability or permissions. [Storage ownership](Persistence#healthkit-is-not-the-primary-store). |
| Keep analytics minimal and provider-independent. | Measure product interactions without reconstructing personal drink histories or coupling views to an SDK. [Analytics and privacy](Analytics-And-Privacy), [#36](https://github.com/franksedivy/watered-ios/issues/36), [#85](https://github.com/franksedivy/watered-ios/issues/85), [#86](https://github.com/franksedivy/watered-ios/issues/86). |
