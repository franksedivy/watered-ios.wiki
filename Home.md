Watered is a private, offline-first hydration tracker for iOS. It records drinks, estimates their contribution towards a daily goal, and optionally exports saved water, caffeine and alcohol estimates to Apple Health.

## Current focus

For 0.7, we’re planning a Watch app that lets you log any drink in the Watered catalogue and see your daily progress while your iPhone is at home. Logging works offline, and drink history syncs directly between Watch and iPhone through iCloud when connectivity and system scheduling allow. [0.7 Watch App & iCloud sync](https://github.com/franksedivy/watered-ios/milestone/7)

## Completed Foundations

- Drink logging, recent-drink shortcuts, Today summaries and individual drink deletion.
- Local SwiftData persistence for drinks, display units, the daily goal and committed goal-change history.
- Local calendar-day filtering and Stats views for inspecting saved entries.
- Local diagnostic analytics in Debug, with events discarded in Release.
- Persistence responsibilities separated from navigation, including explicit display-unit saves and isolated Debug failure controls.
- A validated bundled catalogue of 60 drinks across ten categories, integrated with Add Drink and immutable saved snapshots.
- Optional Apple Health export for water, caffeine and alcohol, with independent permissions, durable retries and scoped deletion cleanup.
- Small and medium Home Screen widgets and a circular Lock Screen widget for daily hydration progress, with links to Today and Add Drink.

## How Watered works

- [[Architecture Overview]] — application layers and responsibilities.
- [[Hydration Model]] — calculations, units, estimates and worked examples.
- [[Drink Types And Contributions]] — all 60 drinks, serving defaults and preparation options.
- [[Hydration Data]] — saved drinks, settings, deletion and optional Apple Health export.
- [[Analytics And Privacy]] — local analytics and data boundaries.
- [[Watch app & Widgets]] — daily progress on the Home Screen and Lock Screen.
- [[Testing Approach]] — coverage and verification limits.

## Research and decisions

- [[Decision Log]] — significant choices and their rationale.
- [[Research]] — evidence reviews, manufacturer sources and historical research in the repository.
- [[Design Engineer's Diary]] — reflections on building Watered.

Research proposals are not necessarily implemented. The behaviour pages describe the app; the Decision Log records adopted choices.

[Repository guidance](https://github.com/franksedivy/watered-ios#documentation) covers development and release procedures. Delivery status and release acceptance belong in GitHub issues and milestones.

The [project principles](https://github.com/franksedivy/watered-ios/blob/main/Docs/PRINCIPLES.md) explain these foundations and the wider product, design and engineering guidance.
