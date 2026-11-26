Watered is a private, offline-first hydration tracker for iOS. It records drinks, estimates their contribution towards a daily goal, and optionally exports saved water, caffeine and alcohol estimates to Apple Health.

## Completed Foundations

- Drink logging, recent-drink shortcuts, Today summaries and individual drink deletion.
- Local SwiftData persistence for drinks, display units, the daily goal and committed goal-change history.
- Local calendar-day filtering and Stats views for inspecting saved entries.
- Local diagnostic analytics in Debug, with events discarded in Release.
- Persistence responsibilities separated from navigation, including explicit display-unit saves and isolated Debug failure controls.
- A validated bundled catalogue of 60 drinks across ten categories, integrated with Add Drink and immutable saved snapshots.
- Optional Apple Health export for water, caffeine and alcohol, with independent permissions, durable retries and scoped deletion cleanup.

## How Watered works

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

## Working principles

1. Models calculate. Snapshots summarise. View data prepares. Views display.
2. Keep logging available offline and local saving independent of optional integrations.
3. Preserve recorded history; new catalogue rules must not silently reinterpret past entries.
4. Distinguish measured facts, estimates, recommendations and unknown values.
5. Deliver focused changes through reviewed pull requests, with relevant tests and documentation.

The [project principles](https://github.com/franksedivy/watered-ios/blob/main/Docs/PRINCIPLES.md) explain these foundations and the wider product, design and engineering guidance.
