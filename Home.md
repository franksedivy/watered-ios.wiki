Watered is a private, offline-first hydration tracker for iOS, built with Swift and SwiftUI. The ambition is a useful daily companion with tactile drink visuals and thoughtful guidance, grounded in reliable data and clearly stated assumptions.

This wiki records the architecture, research, product decisions and development approach. Implemented behaviour is distinguished from proposals and future work.

## Current Status

**Updated:** 11 October 2026.

`0.4 Persistence & Analytics` is complete. The current milestone is [0.5 Drink Catalogue & HealthKit syncing](https://github.com/franksedivy/watered-ios/milestone/5).

### Completed Foundations

- Drink logging, recent-drink shortcuts, Today summaries and individual drink deletion.
- Local SwiftData persistence for drinks, display units, the daily goal and committed goal-change history.
- Local calendar-day filtering and Stats views for inspecting saved entries.
- An app-owned analytics boundary: local diagnostic events in Debug, with no production analytics collection.
- Persistence responsibilities extracted from the navigation view, including explicit display-unit saves and app-level Debug failure configuration. [#114](https://github.com/franksedivy/watered-ios/issues/114)
- The bundled JSON catalogue contract, validation, lookup and local loader, with hydration/caffeine rule and preparation models. The bundled data is still a minimal development seed, not the full catalogue or a replacement for the current drink picker. [#100](https://github.com/franksedivy/watered-ios/issues/100)

### Current Work

Alcohol goal-credit policy and eight drink definitions were agreed on 10 November 2026: alcoholic preparations give zero goal credit while full volume remains fluid intake; supported non-alcoholic preparations give 95%. [Defaults, evidence and history policy](https://github.com/franksedivy/watered-ios/blob/0761c6cd7ab8c6d4342b7a5676e1c5826b611d04/Docs/Drink-Catalogue-Files.md#alcohol--approved-10-november-2026-99-101-102) are implemented on `feature/101-alcohol` at `0761c6c`, pending hosted unit CI and review; no PR created or release claimed. Older provisional alcohol guidance is historical context. Separate supplementary-water guidance and HealthKit mapping remain outside this batch. See [[Research: Alcohol And Hydration]] and [[Decision Log]].

The remaining 0.5 work covers:

- **Catalogue content and integration:** reviewed drink definitions, saved catalogue identities and immutable estimates, Add Drink/Recents selection, and integration tests. [#99](https://github.com/franksedivy/watered-ios/issues/99)
- **Optional HealthKit export:** water and caffeine mapping, opt-in, independent export outcomes, retries, deletion and device verification. General HealthKit reading/import is outside the initial scope. [#106](https://github.com/franksedivy/watered-ios/issues/106)
- **Research and readiness:** overhydration guidance and future iCloud schema, conflict and deletion considerations. These do not enable warning thresholds or cloud sync. [#40](https://github.com/franksedivy/watered-ios/issues/40), [#97](https://github.com/franksedivy/watered-ios/issues/97)
- **Release review:** reconcile documentation, implementation and verification before tagging 0.5. [#113](https://github.com/franksedivy/watered-ios/issues/113)

Storage remains local-only. HealthKit export, iCloud sync, remote catalogue updates, widgets, a Watch app and production analytics collection are not implemented.

## Wiki Guide

### Architecture And Behaviour

- [[Architecture Overview]] - application layers, ownership and data flow.
- [[Hydration Model]] - amounts, units, contribution calculations and summaries.
- [[Drink Types And Contributions]] - current rules and the expanded catalogue proposal.
- [[Persistence]] - local storage, goal history and future integration boundaries.
- [[Analytics And Privacy]] - event scope, privacy decisions and collection status.

### Research And Decisions

- [[Research: Drink Hydration Evidence]] - drink-by-drink research findings, study limits and manufacturer audit; proposed values remain unapproved.
- [[Research Notes]] - model assumptions and earlier research; read alongside the newer alcohol review.
- [[Research: Alcohol And Hydration]] - evidence, limitations and provisional product direction.
- [[Decision Log]] - recorded choices, rationale and explicitly provisional decisions.

### Development

- [[Testing Approach]] - test structure, coverage and verification practices.
- [[Design Engineer's Diary]] - reflections on building and learning.

## Working Principles

1. Models calculate. Snapshots summarise. View data prepares. Views display.
2. Keep logging available offline and local saving independent of optional integrations.
3. Preserve recorded history; new catalogue rules must not silently reinterpret past entries.
4. Distinguish measured facts, estimates, recommendations and unknown values.
5. Deliver focused changes through reviewed pull requests, with relevant tests and documentation.

Wiki changes are reviewed in the local checkout before committing and pushing. Release tagging is a separate step.
