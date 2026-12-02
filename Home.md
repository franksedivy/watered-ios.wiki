Watered is a private, offline-first hydration tracker for iOS. It records drinks, estimates their contribution towards a daily goal, and optionally exports saved water, caffeine and alcohol estimates to Apple Health.

## Completed Foundations

- Drink logging, recent-drink shortcuts, Today summaries and individual drink deletion.
- Local SwiftData persistence for drinks, display units, the daily goal and committed goal-change history.
- Local calendar-day filtering and Stats views for inspecting saved entries.
- Local diagnostic analytics in Debug, with events discarded in Release.
- Persistence responsibilities separated from navigation, including explicit display-unit saves and isolated Debug failure controls.
- A validated bundled catalogue of 60 drinks across ten categories, integrated with Add Drink and immutable saved snapshots.
- Optional Apple Health export for water, caffeine and alcohol, with independent permissions, durable retries and scoped deletion cleanup.

## 0.6 internal checkpoint

Small/medium Home Screen and circular Lock Screen widgets are implemented. Normal midnight rollover now starts at 0% with saved goal/units. Integration verification is complete under #193, with remaining appearance work deferred to 0.9. The wiki documentation has been reviewed; the final #194 checkpoint decision remains open. See [[0.6 Release Notes]] for candidate evidence, privacy/recovery limits and agreed deferrals. No publication is implied.

## How Watered works

- [[Widgets]] — shared summary, refresh, navigation, privacy and verification.
- [[Architecture Overview]] — application layers and responsibilities.
- [[Hydration Model]] — calculations, units, estimates and worked examples.
- [[Drink Types And Contributions]] — all 60 drinks, serving defaults and preparation options.
- [[Persistence]] — local storage, preserved history, settings and deletion.
- [[HealthKit Export Mapping]] — quantities and dates sent to Apple Health.
- [[HealthKit Export Lifecycle]] — consent, retries and cleanup.
- [[Analytics And Privacy]] — local analytics and data boundaries.
- [[Testing Approach]] — coverage and verification limits.

## Research and decisions

- [[Decision Log]] — significant choices and their rationale.
- [[Research: Drink Hydration Evidence]] — evidence and its limitations.
- [[Research: Drink Manufacturer Audit]] — manufacturer information and recipe variation.
- [[Research: Alcohol And Hydration]] — alcohol research and historical proposals.
- [[Research Notes]] — earlier research and model assumptions.
- [[Design Engineer's Diary]] — reflections on building Watered.

Research proposals are not necessarily implemented. The behaviour pages describe the app; the Decision Log records adopted choices.

[Repository guidance](https://github.com/franksedivy/watered-ios#documentation) covers development and release procedures. Delivery status and release acceptance belong in GitHub issues and milestones.

The [project principles](https://github.com/franksedivy/watered-ios/blob/main/Docs/PRINCIPLES.md) explain these foundations and the wider product, design and engineering guidance.
