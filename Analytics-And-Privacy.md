This page captures Watered's analytics and privacy direction.

It is a product and architecture note, not an implementation guide for a specific analytics provider.

## Product Stance

Watered is not a data mine.

The app should be as private as reasonably possible while still helping us understand whether the product is working for people.

The goal of analytics is to answer product questions such as:

- Are people logging drinks?
- Are people reaching their hydration goal?
- Are key flows, such as Add Drink, being used successfully?
- Which broad areas of the app are useful enough to keep improving?
- Can Watered publish fun aggregate stats without exposing personal behaviour?

Analytics should help make the product better. It should not try to build a detailed profile of the user.

## Current Decision

As of 2026-09-04, Watered should not add a production analytics SDK in `0.3`.

For `0.3`, the app should continue using Apple-native debug logging for local development visibility.

Production analytics should begin in `0.4` only after Watered has a clearer app state or store boundary for drink logging and settings.

Provider selection remains open.

## Debug Logging Is Not Analytics

Debug logging and analytics have different jobs.

`wateredLog` is for local development and learning. It explains how data moves through the app while the product is being built.

Analytics is for privacy-reviewed product measurement. It should be intentionally named, minimal, and safe to send off-device.

Debug logging can say more because it stays in development builds. Analytics should say less because it may leave the device.

## Proposed Architecture

Watered should introduce an app-owned analytics boundary before choosing a provider.

Possible pieces:

- `AnalyticsClient` as a protocol or small interface for recording events.
- `AnalyticsEvent` for typed event names and allowed properties.
- `NoOpAnalyticsClient` as the default implementation that records nothing.
- `DebugAnalyticsClient` as an optional development implementation that writes analytics-shaped events through `wateredLog`.
- A future provider adapter once Watered chooses a production analytics tool.

This keeps views and model objects from depending directly on a vendor SDK.

## Event Placement

Analytics events should come from meaningful app or state boundaries.

Good places to emit analytics later:

- app launch boundary
- top-level navigation boundary
- Add Drink opened
- Drink Entry accepted by the store
- display unit changed through settings/profile
- hydration goal reached
- Learn content viewed, once Learn contains real content

Avoid analytics in:

- model computed properties
- formatting helpers
- SwiftUI computed properties that may run repeatedly during rendering
- temporary prototype-only controls

## Initial Candidate Events

The first event set should stay small:

| Event | Purpose |
| --- | --- |
| `app_opened` | Understand broad app usage. |
| `screen_viewed` | Understand which main app areas are used. |
| `add_drink_opened` | Understand whether the primary add flow is being started. |
| `drink_logged` | Understand whether users successfully log drinks. |
| `display_unit_changed` | Understand unit preferences at a broad level. |
| `hydration_goal_reached` | Understand whether the core outcome happens. |
| `learn_content_viewed` | Understand Learn usage once Learn contains real content. |

Only add more events when there is a clear product question behind them.

## Allowed Properties

Allowed properties should be broad, explicit, and non-personal.

Possible safe properties:

- screen name, such as `today`, `learn`, `profile`, or `add_drink`
- source, such as `manual_form` or `recent_drink`
- broad drink category, such as `water`, `caffeinated`, `alcoholic`, `other`, or `unknown`
- rounded or bucketed volume range
- selected display unit
- goal reached boolean
- app version
- build type

Avoid stable user identifiers unless the privacy impact is reviewed and the decision is documented.

## Disallowed Data

Watered should not send:

- user name
- email
- precise location
- raw HealthKit samples
- raw HealthKit-derived data
- raw daily drink history
- free-text notes
- exact timestamp of every drink unless explicitly reviewed
- advertising identifiers
- personally identifying device data

The default posture should be: if Watered does not need it to answer a clear product question, do not collect it.

## Aggregate Stats

Watered may eventually publish fun aggregate stats on the website.

Possible future examples:

- total litres logged across all users
- number of drinks logged
- number of goal-reached days
- broad drink category totals
- broad unit preference counts

These should be built from aggregate or heavily reduced data. Watered should not need to reconstruct individual drink histories to publish them.

## Provider Shortlist

### Apple App Store Connect Analytics

Apple App Store Connect Analytics is the baseline option.

It requires no extra SDK and can help with App Store and product performance metrics. It will not answer all product-specific questions, such as which Add Drink paths are working, but it should be used as a default baseline.

### TelemetryDeck

TelemetryDeck is a strong Apple-app candidate because it offers a Swift SDK and privacy-focused analytics.

It may be a good fit if Watered wants product dashboards and app-specific events while keeping a privacy-conscious story.

Review identifiers, session handling, App Store privacy guidance, and EU/data-processing implications before adoption.

### Aptabase

Aptabase is a strong simple analytics candidate because it is privacy-focused, open source, and supports manually tracked events.

It may be the best fit if Watered prefers simple anonymous product analytics over user-level retention analysis.

### PostHog

PostHog is powerful, but likely too broad for Watered's first analytics implementation.

Only consider it later if Watered needs deeper product analytics, feature flags, or experiments. Avoid automatic capture and session replay unless there is a very clear, documented reason.

### Firebase / Google Analytics

Firebase Analytics is not preferred for Watered's current privacy posture.

It is capable and common, but it brings a larger analytics and privacy disclosure surface than Watered needs at this stage.

### Custom Aggregate Backend

A custom aggregate backend may eventually be useful for public website stats.

This is too early for `0.3` and should be revisited after persistence and the website's public stats needs are clearer.

## App Store Privacy Notes

Any production analytics must be reflected in:

- App Store Connect app privacy answers
- the app privacy policy
- any privacy choices or opt-out UI
- the app privacy manifest if the app or SDK collects data

Apple's App Privacy Details include `Product Interaction` under Usage Data and define `Analytics` as a purpose for evaluating user behaviour and product features.

Because Watered may later work with HealthKit, analytics should avoid raw HealthKit data and raw health-related user history unless there is a separate, explicit decision.

## Open Questions

- Should Watered use opt-in or opt-out analytics before public release?
- Should Watered avoid stable anonymous identifiers entirely?
- Should public website stats come from product analytics, a separate aggregate backend, or both?
- Which provider best matches Watered's privacy posture once `0.4` state and persistence architecture exists?
- What needs to be disclosed in App Store Connect once a provider is selected?

## Related Tickets

- [#36 Establish analytics architecture](https://github.com/franksedivy/watered/issues/36)
- [#41 Implement Apple-native debug logging](https://github.com/franksedivy/watered/issues/41)
- [#74 Introduce app state store for drink logging and settings](https://github.com/franksedivy/watered/issues/74)
- [#75 Add privacy-aware analytics event boundary](https://github.com/franksedivy/watered/issues/75)

## References

- [Apple App Privacy Details](https://developer.apple.com/app-store/app-privacy-details/)
- [Apple App Store Connect Analytics](https://developer.apple.com/help/app-store-connect-analytics/)
- [Apple Privacy Manifest Documentation](https://developer.apple.com/documentation/bundleresources/adding-a-privacy-manifest-to-your-app-or-third-party-sdk)
- [TelemetryDeck Swift SDK](https://github.com/TelemetryDeck/SwiftSDK)
- [TelemetryDeck Privacy FAQ](https://telemetrydeck.com/docs/guides/privacy-faq/)
- [Aptabase](https://aptabase.io/)
- [Aptabase Swift SDK](https://github.com/aptabase/aptabase-swift)
- [PostHog iOS SDK](https://posthog.com/docs/libraries/ios)
- [Firebase Analytics Data Collection](https://support.google.com/analytics/answer/11593727)
