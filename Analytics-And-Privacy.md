This page captures Watered's analytics and privacy direction.

It is a product and architecture note, not an implementation guide for a specific analytics provider.

## Product Stance

Watered is not a data mine. The app should be as private as reasonably possible while still helping us understand whether the product is working for people.

The goal of analytics is to answer product questions such as:

- Are people logging drinks?
- Are people reaching their hydration goal?
- Are key flows, such as Add Drink, being used successfully?
- Which broad areas of the app are useful enough to keep improving?
- Can Watered publish fun aggregate stats without exposing personal behaviour?

Analytics should help make the product better. It should not try to build a detailed profile of the user.

## Current Status

The provider-independent analytics boundary is implemented in `0.4` under #85. Debug builds select a local logging client; Release builds select a no-op client.

The first two event types are wired under #86: Add Drink opening and successful drink submission through either the form or Recents. Debug builds write these events locally; Release builds discard them.

There is no production analytics SDK, network transport, event queue, user identity, or automatic capture. Provider selection remains open under #84; the boundary does not depend on that decision.

## Debug Logging Is Not Analytics

Debug logging and analytics have different jobs.

`wateredLog` is for local development and learning. It explains how data moves through the app while the product is being built.

Analytics is for privacy-reviewed product measurement. It should be intentionally named, minimal, and safe to send off-device.

Debug logging can say more because it stays in development builds. Analytics should say less because it may leave the device.

The debug analytics client uses `wateredLog` as its output mechanism. This does not turn other development logs into analytics events or authorise forwarding them to a future provider.

## Implemented Architecture

The implementation lives in `Watered/Watered/Analytics/`:

- `AnalyticsEvent` is a nonisolated, equatable enum defining event cases and their allowed properties. Constructing an event has no side effects.
- `AnalyticsClient` is a main-actor protocol with `track(_:)`.
- `NoOpAnalyticsClient` performs no logging, storage, or transmission.
- `DebugAnalyticsClient` is compiled only in Debug builds and writes explicitly formatted events through `wateredLog`.

`WateredApp` selects the client and passes it through `WateredRootView` to `WateredTabView`. The no-argument root and tab initialisers use the no-op client, including previews. The tab view records the opening event and supplies the client to `DrinkSubmissionHandler` for successful submissions.

`AddDrinkView` passes a `DrinkEntry` and the UI-owned `AddDrinkSubmissionMethod` to its parent. The handler translates `.form` or `.recent` into the analytics method only after saving succeeds. The sheet itself does not depend on analytics types or a provider. Submission method is not a new persisted drink field.

A future provider adapter can implement the same protocol. Leaf views, model calculations, and formatting helpers do not need a vendor SDK dependency.

## Event Placement

Events come from explicit app actions:

1. The floating Add Drink button sets the sheet presentation state and records `addDrinkOpened`. This measures the opening action, not completion of the presentation animation.
2. The form or a recent-drink shortcut creates an entry and reports its submission method to `WateredTabView`.
3. `DrinkSubmissionHandler` calls the supplied persistence operation. `persistDrinkEntry` inserts the SwiftData record and explicitly calls `modelContext.save()`.
4. After the save returns successfully, the handler updates `WateredStore` and records one `drinkAdded(method:)` event for that submission.
5. The parent dismisses the sheet after the handler returns successfully.

On a save error, the persistence operation rolls back pending context changes and rethrows. The handler does not update the store or record a success event. The parent keeps the sheet open and shows an alert so the submission can be retried.

Loading existing records is not a new drink submission and emits no addition event. Analytics must not determine whether the app action succeeds. There is no network-delivery or global deduplication guarantee; the current client only handles local calls.

Avoid analytics in:

- model computed properties
- formatting helpers
- SwiftUI computed properties that may run repeatedly during rendering
- temporary prototype-only controls

## Defined Events

The current typed contract contains only:

| Swift event | Debug event name | Allowed properties |
| --- | --- | --- |
| `addDrinkOpened` | `add_drink_opened` | None |
| `drinkAdded(method:)` | `drink_added` | `method`: `form` or `recent` |

Both events are now called by the app. Debug output for opening, form submission, and recent-drink submission has been checked. Handler tests verify successful event counts and failure suppression; see [Testing Approach](Testing-Approach#analytics-tests).

#86 lists possible initial events rather than requiring every candidate. This implementation deliberately uses the two events above; the broader property examples in the ticket are not part of the current contract.

Display-unit and daily-goal change events are possible later additions, not part of the implemented contract. App-open, screen-view, goal-reached, and Learn-content events remain deferred until there is a clear product question behind them.

## Allowed Properties

The only current property is the submission method: `form` or `recent`. It describes the interaction, not the contents of the drink entry.

Drink type, category, amount, selected unit, goal value, entry UUID, timestamps, and stable user or device identifiers are not included. New properties require a documented product purpose, privacy review, and an explicit change to the typed contract. A future adapter must also be reviewed for metadata it adds automatically.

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

## Aggregate Volume Proposal

The desired public metric is total litres logged across Watered, not individual user histories. It is not implemented, and the current events contain no volume property.

Proposed counting rules to confirm before implementation:

- Count raw liquid volume from successfully saved new drinks, not estimated hydration contribution.
- Normalise amounts to millilitres for calculation and display the total in litres.
- Treat the number as volume ever logged, without subtracting later deletions.
- Exclude development and test activity and prevent retries from counting the same submission twice.

The collection mechanism, consent policy, retry handling, and public presentation remain undecided. Offline use or non-participation may mean the result represents reported volume rather than every drink logged by every user.

An aggregate dashboard or batched payload does not by itself make collection anonymous. This proposal does not authorise sending individual drink amounts or health-related histories off-device.

## Provider Decision

No provider has been selected. Apple-native reporting remains the baseline; custom product-event reporting is a separate decision under #84.

Matomo and Simple Analytics have been discussed more recently than the original TelemetryDeck and Aptabase shortlist. None has been adopted. The choice should consider privacy, extensibility, dashboard needs, and the actual payload and metadata collected, rather than a provider's positioning alone.

A separate aggregate backend remains an option for public volume statistics, not an agreed architecture. No SDK or backend is required to complete the current boundary and local event wiring.

## App Store Privacy Notes

Any production analytics must be reflected in:

- App Store Connect app privacy answers
- the app privacy policy
- any privacy choices or opt-out UI
- applicable app and SDK privacy manifest requirements

Apple's App Privacy Details include `Product Interaction` under Usage Data and define `Analytics` as a purpose for evaluating user behaviour and product features.

Because Watered may later work with HealthKit, analytics should avoid raw HealthKit data and raw health-related user history unless there is a separate, explicit decision.

No App Store privacy classification, including "Data Not Linked to You", has been decided for a future provider. That assessment must use the final collection and configuration, not the current no-op implementation or an aggregated dashboard.

## Open Questions

- Should Watered use opt-in or opt-out analytics before public release?
- Can the required product questions be answered without introducing stable identifiers? The current contract has none.
- Should public website stats come from product analytics, a separate aggregate backend, or both?
- Which provider, if any, best matches Watered's privacy and extensibility requirements?
- What collection and counting rules should apply to the proposed cumulative volume metric?
- What needs to be disclosed in App Store Connect once a provider is selected?

## Related Tickets

- [#36 Establish analytics architecture](https://github.com/franksedivy/watered-ios/issues/36)
- [#41 Implement Apple-native debug logging](https://github.com/franksedivy/watered-ios/issues/41)
- [#75 Analytics boundary parent](https://github.com/franksedivy/watered-ios/issues/75)
- [#84 Provider research and reporting direction](https://github.com/franksedivy/watered-ios/issues/84)
- [#85 Provider-independent boundary implementation](https://github.com/franksedivy/watered-ios/issues/85)
- [#86 App event wiring](https://github.com/franksedivy/watered-ios/issues/86)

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
