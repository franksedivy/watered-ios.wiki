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

Analytics events are logged locally in Debug builds and discarded in Release builds. There is no production provider, event upload, queue, user identity or automatic capture. Cross-user usage and aggregate volume are not currently measured.

## Implemented Architecture

The analytics boundary lives in `Watered/Watered/Analytics/`:

- `AnalyticsEvent` defines the events and their allowed properties.
- `AnalyticsClient` exposes `track(_:)`.
- `DebugAnalyticsClient` logs events locally; `NoOpAnalyticsClient` discards them.

`WateredApp` supplies the client to `WateredTabView` and `DrinkSubmissionHandler`. Views and models remain independent of provider SDKs; a future provider implements the same protocol.

## Event Placement

1. The floating Add Drink button requests sheet presentation and records `addDrinkOpened`.
2. The form or a recent-drink shortcut supplies an entry and submission method.
3. `DrinkSubmissionHandler` saves through `DrinkEntryPersistence`.
4. Only after saving succeeds, the handler updates `WateredStore` and records `drinkAdded(method:)`.
5. The parent dismisses the sheet.

A failed save produces no store update or success event. The sheet remains open for retry. Loading existing records does not count as adding a drink.

Record events at explicit action boundaries, not in model calculations, formatting helpers or SwiftUI computed properties that may run repeatedly. Analytics must not determine whether an app action succeeds.

## Defined Events

| Swift event | Event name | Allowed properties |
| --- | --- | --- |
| `addDrinkOpened` | `add_drink_opened` | None |
| `drinkAdded(method:)` | `drink_added` | `method`: `form` or `recent` |
| `appleHealthPermissionsOpened` | `apple_health_permissions_opened` | None |
| `appleHealthPermissionsReviewTapped` | `apple_health_permissions_review_tapped` | None |
| `appleHealthSyncEnabled` | `apple_health_sync_enabled` | None; approved 24 November 2026, implementation on the #111 feature branch |

The drink-open event measures the button action, not completion of the sheet animation. Submission records success, not an attempt.

On 24 November 2026 Frank approved the property-free sync-enablement event under [#111](https://github.com/franksedivy/watered-ios/issues/111). Profile reports it only after an off-to-on preference change commits. Failed saves, repeated on, disabling, screen reopening and operational/harness calls do not report enablement. Re-enabling counts as another action, not another unique person. The event says nothing about Health grants or successful exports.

The enablement change is implemented on `feature/111-healthkit-profile`; this is not a merge or release claim. Debug still logs locally and Release discards events. No production adoption reporting is enabled. [Repository privacy review](https://github.com/franksedivy/watered-ios/blob/feature/111-healthkit-profile/Docs/HealthKit-Privacy.md) and [verification](https://github.com/franksedivy/watered-ios/blob/feature/111-healthkit-profile/Docs/TESTING.md) own the current contract/evidence.

Handler tests cover successful event counts and failure suppression. See [Testing Approach](Testing-Approach#analytics-tests).

## Privacy Rules

The only event property is the submission method. It describes the interaction, not the drink.

- Do not include drink contents or amounts, goals, entry IDs, drink timestamps, personal details, precise location, free text, HealthKit data, drink history or identifying user/device data.
- Add properties only for a defined product question, with privacy review and an explicit change to the typed contract.
- Review any future provider's automatic metadata, identifiers, retention and consent requirements, not just the properties Watered supplies.
- Aggregated reporting does not by itself make collection anonymous.

Production collection must be reviewed against the privacy policy, App Store privacy answers and applicable privacy-manifest requirements. No future provider's App Store privacy classification has been decided.

## Open Questions

- Which provider or collection mechanism best fits the product questions and privacy requirements?
- Should analytics be opt-in or opt-out, and can it work without stable identifiers?
- How should public aggregate litres be collected and counted? The desired metric is total volume logged across Watered, not individual histories. Consent, retries, deletions, test activity and incomplete reporting still need decisions.
- Which additional events would answer a useful question, such as goal completion or settings changes?
- What privacy disclosures and controls will the selected collection approach require?

## References

- [Apple App Privacy Details](https://developer.apple.com/app-store/app-privacy-details/)
- [Apple App Store Connect Analytics](https://developer.apple.com/help/app-store-connect-analytics/)
- [Apple Privacy Manifest Documentation](https://developer.apple.com/documentation/bundleresources/adding-a-privacy-manifest-to-your-app-or-third-party-sdk)
