This page records important design decisions for Watered.

# Platform & Toolchain

## Target The Latest Stable iOS Release

Decided on 27 September 2026: target the latest stable public iOS release and make it the minimum supported version as soon as practically possible.

For each major iOS release:

- Adopt the stable Xcode release and iOS SDK.
- Validate builds, unit tests, active UI tests, and behaviour on simulator and a physical device before raising the minimum deployment target.
- Review relevant platform APIs for simpler native implementations. An SDK upgrade does not require an automatic UI rewrite.
- Record the minimum-version change and any exceptions or blockers. Supporting the previous major version is not the default policy.

This reduces compatibility work and lets Watered build on current Apple frameworks. The trade-off is that people need a device running the supported iOS version.

Watered's minimum launch requirement is **iOS 27**. No iOS 26 compatibility work is planned. Beta releases do not become the minimum requirement under this policy.

Swift language mode is a separate decision from the SDK and minimum iOS version.

The 0.4 app and test targets currently use Swift 5 language mode (`SWIFT_VERSION = 5.0`). The app target uses MainActor default isolation; model types and tests declare isolation explicitly where needed. The actor-isolation warning cleanup was completed under #88. Adopting the newer SDK did not switch the project to Swift 6 language mode, and this records the current configuration rather than a completed Swift 6 migration.

Related: [#68](https://github.com/franksedivy/watered/issues/68).

# Model & Units

## Build Model-First

Watered is being built model-first. The core hydration logic should work before the UI becomes more polished. This lets the app grow from clear behaviour rather than from visual design alone.

## Use Measurement<UnitVolume>

Watered uses Foundation's `Measurement<UnitVolume>` rather than hand-written conversion constants scattered through the app. This keeps unit handling closer to Apple's frameworks and makes the model easier to extend across different volume units.

## Separate Calculation Units From Display Units

Internal model calculations use a central calculation unit through `VolumeCalculation`. Display units are handled separately by `VolumeFormatter` and `LiquidUnit`.

This means the model can calculate consistently while the UI can display values in different supported units.

Current supported display units:

- milliliters
- US fluid ounces
- imperial fluid ounces

## Surface Display Unit Switching Through Profile

Watered exposes display-unit switching through the Profile sheet.

The selected display unit is owned by `WateredTabView` and passed down to:

- `TodayView`, which uses it to display formatted volume values
- `ProfileView`, which receives a binding and lets the user change it
- `AddDrinkView`, which uses it to choose the first-pass predefined volume options

This proves the unit-aware model can support multiple display units end to end.

In 0.4, `AppSettings` and `PersistentAppSettings` replaced the temporary preference with SwiftData-backed settings. The selection survives relaunch. First-run defaults use US fluid ounces for a US measurement system and milliliters otherwise, including the UK; imperial fluid ounces can be selected manually. Saved settings take precedence over locale defaults.

The display preference does not change the units stored on existing drinks or hydration goals. See [Persistence](Persistence#settings-loading-and-display-unit-saves) for the current save boundary.

## Save Display-Unit Selections Explicitly

Decided on 4 October 2026 under [#116](https://github.com/franksedivy/watered-ios/issues/116): explicitly save a selected display unit before applying it to the UI, replacing the autosave-only path. On failure, retain the previous selection and show an alert inside Profile. This prevents the app from silently presenting a preference that failed to save.

`AppSettingsPersistence` owns the write and skips unchanged units. Existing pending edits are saved before mutation to protect them from rollback. Display-unit saves update current settings, not hydration-goal history. Goal edits remain drafts until Profile closes; the two settings deliberately have different commit points.

## Separate Raw Liquid From Hydration Contribution

Raw liquid volume answers:

```text
How much liquid did the user drink?
```

Hydration contribution answers:

```text
How much did that drink contribute toward the hydration target?
```

The Today screen should lead with raw liquid consumed, while progress should use estimated hydration contribution.

Example:

If the user drinks `1 L` of juice:

- raw liquid consumed is `1 L`
- hydration contribution may be `890 ml`
- progress is based on `890 ml`, not `1 L`

## Unknown Beats Guessing

When Watered does not know a drink's hydration contribution, the model should return `nil`.

It should not silently guess.

This is why `Other` currently has unknown hydration contribution.

- Unknown does not mean zero.
- Unknown does not mean negative.
- Unknown means the app does not have enough information to calculate the value responsibly.

## Alcohol Hydration Modelling

> **Status update, 11 October 2026:** This section records the first-pass implementation, not a validated physiological loss estimate. The provisional supplementary-water direction below does not yet replace that calculation. See [[Research: Alcohol And Hydration]] for the evidence and source-unit audit.

For ticket [#17](https://github.com/franksedivy/watered/issues/17), Watered models alcohol through hydration contribution rather than simple water content.

These decisions are based on the alcohol research captured in [[Research Notes]].

### Beer And Cider

Beer and cider are treated the same in the first alcohol model.

They are both lower-strength, higher-volume alcoholic drinks, so they use the same alcohol hydration formula with a default ABV.

Initial default:

| Type | ABV % |
| --- | ---: |
| beer | 5% |
| cider | 5% |

### Wine

Wine uses the same alcohol hydration formula rather than being hard-coded as negative.

Initial default:

| Type | ABV % |
| --- | ---: |
| wine | 13% |

This means wine is likely to be negative in common serving sizes, but lighter wines could become positive later once custom ABV is supported.

### Spirits

Spirits use the same alcohol hydration formula.

Initial default:

| Type | ABV % |
| --- | ---: |
| spirits | 40% |

This means spirits are negative by default because they have high alcohol concentration and low serving volume.

### Custom ABV

Custom ABV is out of scope for the first alcohol model.

It should be added later, probably once Watered has a proper add-drink flow.

### App Visibility

For now, alcohol assumptions live in the Wiki and tests.

Later, Watered should expose these assumptions in the app, likely through educational content or a Learn view.

Longer term, Watered may also support:

- weekly alcohol consumption summaries
- monthly alcohol consumption summaries
- alcohol-free streaks
- alcohol-free challenges

## Alcohol Hydration Modelling Status

The first alcohol hydration model was implemented in ticket [#17](https://github.com/franksedivy/watered/issues/17).

Watered now models drink hydration through `HydrationContributionRule`.

Current rule types:

- `ratio(Double)` for simple hydration contribution ratios
- `alcohol(defaultABV: Double)` for alcoholic drinks
- `unknown` when Watered should not guess

Alcoholic drinks are no longer forced into a simple water-content ratio.

The first alcohol formula is:

```text
hydration contribution = drink volume - ((drink volume multiplied by ABV fraction) multiplied by 10)
```

This allows alcoholic drinks to have positive, zero, or negative hydration contribution.

## Add An Alcohol Warning And A Separate Supplementary Water Recommendation

**Date:** 11 October 2026.

**Status:** Agreed provisional product direction; not implemented. Numerical policy requires further definition and clinical review before release.

Keep the user's base daily hydration goal unchanged. When alcohol is logged, show a warning and a separately labelled **Suggested additional water** segment. Display alcohol consumed as an intake estimate, not a blood alcohol level or an assertion of current impairment.

Use approximately **350 ml alongside a typical alcoholic drink** as the starting recommendation to evaluate. This rounds Cleveland Clinic's practical advice of 12 US fluid ounces, approximately 355 ml, after an alcoholic drink. NHS advice supports alternating alcoholic drinks with water or non-alcoholic drinks but does not specify a volume. Neither source establishes an extra daily requirement above an already-completed goal. [Cleveland Clinic](https://health.clevelandclinic.org/does-alcohol-dehydrate-you), [NHS](https://www.nhs.uk/live-well/alcohol-advice/tips-on-cutting-down-alcohol/).

Water logged alongside alcohol should count toward the recommendation; it should not be requested again. Additional alcoholic drinks can increase the recommendation, but no unlimited per-bottle formula, scaling coefficient or safety cap is approved.

Proposed short warning:

> **Alcohol affects hydration**
> Alcohol can increase fluid loss. Alternate alcoholic drinks with water.

Completing the base goal or supplementary segment must not imply that alcohol's effects have been cancelled. Supporting information should explain that drinking water does not reduce intoxication.

Still to decide:

- The main-goal contribution of alcoholic drinks and the meaning of the main progress measure.
- What constitutes a typical serving, including different strengths and multiple servings in one entry.
- Accumulation, time window, limits and medical exceptions.
- Which water entries qualify and how progress is allocated without duplicate accounting.
- Backdated entries, corrections, unknown ABV and recommendation history.

This decision does not change application calculations, saved goals, historical entries or HealthKit exports. See [[Research: Alcohol And Hydration]] for the detailed rationale, evidence limitations and review requirements.

# User Interface

## Use Named Root Views Instead Of Template Views

Watered no longer uses the starter-style `ContentView` as the app's main view.

`WateredApp` now opens `WateredRootView`, which then hands off to `WateredTabView`.

This makes the app structure easier to understand:

- `WateredApp` starts the app
- `WateredRootView` is the named root of the Watered interface
- `WateredTabView` owns top-level app navigation

## Use Native TabView As The Navigation Foundation

Watered uses SwiftUI's native `TabView` for top-level navigation.

The current tabs are:

- Today
- Stats

Stats uses the existing `LearnView` file to show retained drink history grouped by date. Its detail screen exposes entry metadata and individual deletion. The educational Learn experience remains future work.

Using the native `TabView` keeps the app closer to Apple's platform conventions and avoids maintaining a custom tab bar before there is a clear product reason to do so.

## Keep The Add Drink Action Separate From Navigation Tabs

The add-drink action is visually near the tab bar, but it is not itself a navigation tab.

Watered keeps it as a separate action button because it opens an Add Drink sheet rather than switching to a persistent app section.

This is an intentional custom UI exception.

The native `TabView` remains responsible for app navigation.

The separate add-drink action is responsible for starting the add-drink flow.

## Convert Add Drink Form State Through AddDrinkDraft

The 0.3 Add Drink flow creates real `DrinkEntry` values instead of temporary random demo drinks.

Watered uses `AddDrinkDraft` as the small boundary between SwiftUI form state and model data.

This means:

- `AddDrinkView` owns temporary UI selections, such as selected drink type and selected volume
- `AddDrinkDraft` knows how to turn those selections into a `DrinkEntry`
- `WateredTabView` receives completed entries and delegates to `DrinkSubmissionHandler`, which saves before updating `WateredStore` and recording a successful-addition event

This keeps the view focused on interaction and keeps model creation out of the SwiftUI body.

## Represent Recent Drinks As Structured Shortcuts

Recent-drink pills are complete shortcuts rather than partial form controls.

Watered represents them with `RecentDrinkOption` values instead of plain strings.

Each option carries:

- drink type
- volume value
- display unit
- generated display label

This allows a recent-drink pill to submit directly through the same `DrinkEntry` path as the normal Add Drink form.

In 0.4, `WateredStore` derives Recents from the full retained history, newest first, deduplicating by drink type, numeric volume, and stored unit. A shortcut creates a new entry with a new identity and current logging time; it does not reuse the historical record. See [Persistence](Persistence#recent-drinks-from-history).

## Parent Views Coordinate, Child Views Present

Parent screen views should own state, configuration, derived display data, state selection, body composition, actions, and routing.

Child views should own their local layout and typography.

For the current UI:

- `WateredTabView` owns shared runtime state and routing, and currently coordinates persistence operations.
- `TodayView` coordinates the Today screen.
- Today state views present specific Today states.
- Shared Today views present reusable display pieces.

## Treat Temporary UI As Real Structure

Earlier milestones used non-persistent display-unit selection, placeholder recent drinks, and in-memory-only entries. In 0.4 these have been replaced by persisted settings and drink history, with an in-memory store for the UI.

Even so, the UI code should be named, separated, and organised as real app UI that can evolve.

Temporary behaviour should not mean disposable structure.

In 0.3, random demo drinks were replaced by the first real Add Drink flow. Change-time/date selection, the full drink catalogue destination, and Add Drink configuration remain future work.

## Separate Today Appearance From TodayView

`TodayAppearance` owns parent-level Today styling values such as gradients and screen padding.

This keeps `TodayView` focused on screen coordination instead of collecting styling constants inline.

Longer term, Watered still needs app-wide colour, typography, and theme tokens.

## Keep Debug Logging At Meaningful Boundaries

Watered uses `wateredLog` while learning and prototyping.

Debug logs should describe meaningful state changes or handoffs between responsibilities, such as:

- selected tab changes
- add-drink flow opened
- Add Drink form submitted
- recent drink submitted
- drink entry added
- profile opened
- display unit changed

Avoid logging inside SwiftUI computed properties that are read during rendering unless investigating render behaviour specifically.

SwiftUI may evaluate computed properties multiple times, which can make logs noisy and misleading.

# Persistence & Sync

## Use SwiftData For Drink Entries In 0.4

Watered uses SwiftData for drink entry persistence in `0.4`.

The implementation is local-only. Future CloudKit schema and conflict behaviour still require validation; stable identity and timestamps alone do not establish sync readiness.

The persisted drink entry model includes:

- stable entry identity
- logged-at date
- creation timestamp
- update timestamp, already included in the 0.4 models
- source metadata, such as manual entry now and possible import later
- simple mapping back into the existing hydration model

SwiftData is the preferred direction because it is Apple-native, modern, Swift-friendly, and gives Watered a clearer path toward future iCloud sync than hand-written JSON files or direct SQLite.

Core Data remains the more mature persistence option, especially for long-lived CloudKit-backed apps, but it is heavier than Watered needs for the first persistence milestone.

## Keep HealthKit As An Integration, Not The Primary Store

HealthKit should not be Watered's primary source of persisted app state.

Watered should own its drink entries, settings, recents, and app-specific metadata.

The first HealthKit integration should be export-only. Watered may later send hydration-relevant manual entries to HealthKit, but it should not retrieve or import HealthKit data in the first HealthKit milestone.

HealthKit import may be supported later, but only as a deliberate product decision.

This keeps Watered usable even when HealthKit permissions are unavailable, limited, or changed by the user.

## Persist Settings In SwiftData, Defer Cloud Sync

Display units and the daily hydration goal use SwiftData from `0.4`, implemented under [#78](https://github.com/franksedivy/watered/issues/78). There is no interim `UserDefaults` settings store.

`AppSettings` represents the app's settings values; `PersistentAppSettings` stores the current values with a stable record identifier and creation/update timestamps. Profile changes update that record, and both preferences survive relaunch.

This keeps settings alongside drink history in the persistence architecture and avoids an interim storage migration. Settings remain sync-worthy user preferences, but iCloud sync is a future implementation, not an existing capability.

The current settings record is not itself a history. Separate hydration goal records were added under [#93](https://github.com/franksedivy/watered/issues/93), as described below and on the [Persistence](Persistence) page.

## Preserve Historical Hydration Goals

Decided on 27 September 2026: retain a historical record of daily hydration goal changes, rather than only the latest setting.

Goal changes are meaningful user history, including when someone starts training, moves, or changes their routine. Preserving them supports future progress reporting against the relevant historical goal instead of retrospectively applying today's goal to every day.

Implemented in `0.4` under [#93](https://github.com/franksedivy/watered/issues/93), with these agreed boundaries:

- Profile edits a draft and commits its final goal when the sheet closes, including swipe dismissal. Intermediate stepper values are not history.
- The goal becomes current after a successful save. Returning to the original value and unit produces no goal-history write.
- Current settings and the new history record are saved together. Failures roll back the operation, keep the previous applied goal, and show an alert.
- History has its own `changedAt` timestamp, independent of later settings updates. Records preserve a stable ID, amount, unit, and source.
- A fresh store records the initial `appDefault` goal. Profile changes use `manual`; `calculated` is reserved for a future flow.
- No production-user migration or development-data backfill is required. Existing development settings remain valid, but earlier history cannot be inferred from them.
- The current 2700 ml default is a placeholder. An evidence-backed default and onboarding recommendations are separate future work.

Historical reporting, past-day goal selection, and calculated recommendations are not implemented by this decision. See [Persistence](Persistence#historical-hydration-goals) for the stored shape and [Testing Approach](Testing-Approach#hydration-goal-history) for verification limits.

## Use An Offline-First JSON Drink Catalogue

Decision recorded on 7 October 2026 for #99/#100. Agreed direction; not implemented.

- Start with bundled JSON decoded into typed Swift models, with stable category/drink IDs, explicit ordering, version information, retirement status and validated references.
- There are no existing production users. Do not require compatibility aliases for the nine old drink IDs or an upgrade path from 0.4 development stores. Establish clean IDs now and keep them stable going forward. Any necessary development-store reset must be explicit, not automatic.
- Future catalogue delivery can be online while the app remains offline-first: bundled first-launch fallback, last-known-good local catalogue, non-blocking checks and validation before atomic activation.
- Keep bundled assets/SF Symbols and allow future downloaded/cached assets with fallbacks. A failed asset fetch must not prevent logging.
- Remote content must fit capabilities understood by the installed app; schema changes, new controls or calculation methods may still require an app release.
- Track remote delivery separately in #120; it does not block the initial bundled catalogue in 0.5. Hosting and update scheduling are not selected yet.

See [Drink Types And Contributions](Drink-Types-And-Contributions#proposal-expanded-drink-catalogue) for the draft list and unresolved content details.

## Preserve Logged Contribution And Caffeine Estimates

Decision recorded on 7 October 2026 for #100/#103. Agreed direction; not implemented.

A drink uses the active rules when it is logged. Save its chosen preparation, calculated hydration contribution and available caffeine estimate with rule/catalogue version information. The persistence layout remains implementation work; a mutable current-catalogue lookup alone is not sufficient to preserve historical results.

New catalogue versions apply to new logs only. Existing entries, totals and already exported quantities do not change automatically. Pending export/retry must not recalculate an entry using a newer drink recipe. Any future historical recalculation and HealthKit reconciliation requires separate scope and consent.

Retired or missing drinks remain visible and deletable in history using saved information, but cannot be selected for new logging, including through Recents. A new log created from an available recent drink uses active rules, not the previous entry's saved calculation. Missing definitions must not cause silent record omission or guessed eligibility/contribution.

## Focus Initial Tracking On Hydration And Caffeine

Decision recorded on 7 October 2026 for #99 and #106. Agreed scope; not implemented.

- Track drink identity/volume, hydration contribution, relevant alcohol content and optional evidenced caffeine estimates.
- Include shot count and regular/decaf modifiers where applicable. Milk-based coffee volume stays independent of shot count.
- Defer sugar and general nutrient tracking, CBD dosage, milk preferences, onboarding milk selection and per-drink milk overrides. Keep standalone milk/alternative drinks selectable and use documented generic recipes for mixed drinks.
- Keep hot/iced and still/sparkling as preparation concepts without requiring a full recipe editor. Detailed interaction scope belongs in #104.
- Include optional water and caffeine HealthKit export, with per-type write authorization and no general read/import access. Other nutrient export is not authorised.
- #95/#96 must still review exact eligibility/quantity/date rules, opt-in/backfill, partial authorization, per-sample retry and deletion. Caffeine support does not imply that every drink has a known caffeine value or that unknown equals zero.

# Analytics & Privacy

## Keep Watered Analytics Private By Default

Watered should not behave like a data mine.

Analytics should help answer whether the product is working, whether key flows are successful, and whether people are reaching the core hydration outcome.

It should not collect more data than needed, reconstruct personal drink histories, or build detailed user profiles.

This direction is documented in [[Analytics And Privacy]].

## Add An Analytics Boundary Before Adding A Provider

The provider-independent boundary is implemented in `0.4` under #85. It defines typed events and a main-actor client protocol without a production SDK or network transport.

Debug builds select a local `wateredLog` implementation. Release builds and no-argument preview construction use a no-op implementation. The dependency is passed from `WateredApp` through the root view to the tab view.

The initial contract contains only Add Drink opening and successful drink addition, with `form` or `recent` as the submission method. It contains no drink amounts, types, goal values, entry identifiers, or user identities. These events are now wired under #86.

Drink addition is recorded only after an explicit successful save and the in-memory store update. `DrinkSubmissionHandler` owns that sequence and maps the UI submission method to the analytics method. The sheet remains independent of analytics; the parent handles dismissal or the save-error alert. Failed saves and loading existing entries do not produce successful-addition events.

The #84 review retains Apple-native reporting as the baseline and defers provider selection beyond 0.4. Discussion of Matomo and Simple Analytics has not resulted in adoption of either.

The proposed cumulative litres metric needs a separate collection and privacy decision. It is not part of the current event contract, and no backend or App Store privacy classification has been agreed for it.

Views and model objects should not depend directly on a provider SDK.

## Use Apple-Native Reporting And Defer Production Analytics

Decision recorded on 4 October 2026 for #84.

- Use App Store Connect for high-level distribution and usage reporting when available, and TestFlight for beta feedback and diagnostics.
- Retain OSLog-based Debug logging for development visibility. Release analytics remains a no-op.
- Defer MetricKit integration and app-owned persistent counters; neither is required for the current development questions.
- Accept that custom Add Drink usage, cross-user completion measurement, and cumulative volume cannot be centrally reported by this baseline.
- Defer provider or backend selection until collection requirements and privacy tradeoffs have been reviewed. No SDK, network analytics, or production dashboard is introduced in 0.4.
- Treat tester feedback and diagnostics as potentially sensitive. Apple-native tooling does not imply anonymity or authorise forwarding development logs.

The review satisfies #84 without selecting a provider. The options, limitations, sources, and deferred work are recorded in [Analytics And Privacy](Analytics-And-Privacy#apple-native-options-review).
