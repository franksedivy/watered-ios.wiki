## Product Stance

Watered is not a data mine. The app should be as private as reasonably possible while still helping us understand whether the product is working for people.

The goal of analytics is to answer product questions such as:

- Are people logging drinks?
- Are people reaching their hydration goal?
- Are key flows, such as Add Drink, being used successfully?
- Which broad areas of the app are useful enough to keep improving?
- Can Watered publish fun aggregate stats without exposing personal behaviour?

Analytics should help make the product better. It should not try to build a detailed profile of the user.

## Analytics behaviour

Analytics events are logged locally in Debug builds and discarded in Release builds. There is no production provider, event upload, queue, user identity or automatic capture. Cross-user usage and aggregate volume are not currently measured.

## Architecture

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

## Defined events

| Event | Meaning | Properties |
| --- | --- | --- |
| `add_drink_opened` | Add Drink button action | None |
| `drink_added` | Successful local save | `method`: `form` or `recent` |
| `apple_health_permissions_opened` | Apple Health screen opened | None |
| `apple_health_permissions_review_tapped` | Review permissions action | None |
| `apple_health_sync_enabled` | Successfully committed off-to-on preference change | None |

Sync enablement counts actions, not unique people, permission grants or successful exports. Re-enabling counts again; failed saves, already-on choices and disabling do not emit it.

## Privacy Rules

The only event property is the submission method. It describes the interaction, not the drink.

- Do not include drink contents or amounts, goals, entry IDs, drink timestamps, personal details, precise location, free text, HealthKit data, drink history or identifying user/device data.
- Add properties only for a defined product question, with privacy review and an explicit change to the typed contract.
- Review any future provider's automatic metadata, identifiers, retention and consent requirements, not just the properties Watered supplies.
- Aggregated reporting does not by itself make collection anonymous.

Production collection must be reviewed against the privacy policy, App Store privacy answers and applicable privacy-manifest requirements. No future provider's App Store privacy classification has been decided.

## Private iCloud storage

When available, Watered automatically syncs drink snapshots, deletion markers, goals, units and Watch drink choices through the person’s private iCloud database. Only data that reached iCloud can return on a new phone. Deletions propagate too. The Watch complication shares a progress summary locally. Analytics events stay outside this sync.

## Apple Health

Consent, retry jobs and acknowledgements stay on the originating iPhone. A fresh install starts with export off. Enabling it does not backfill restored history or export Watch drinks. The separate Debug recovery tool below requires deliberate action.

Optional one-way export writes saved water, caffeine and alcohol estimates. The normal export flow requests no Health read access and sends no drink history or Health payloads to a developer server. Local logging remains available without permission.

Turning sync off pauses uploads; deleting a drink requests scoped cleanup, which can retain hidden local details until confirmed. Apple handles Health data under the person's Health and iCloud settings. See [Apple Health](Hydration-Data#apple-health) for consent and retention behaviour.

Reassess the earlier Data Not Collected position against the signed build and its iCloud services. This is not evidence of submitted App Store answers or a published privacy policy. The [privacy review](https://github.com/franksedivy/watered-ios/blob/main/Docs/HealthKit-Privacy.md) owns publication and archive checks.

## References

- [Apple App Privacy Details](https://developer.apple.com/app-store/app-privacy-details/)
- [Apple App Store Connect Analytics](https://developer.apple.com/help/app-store-connect-analytics/)
- [Apple Privacy Manifest Documentation](https://developer.apple.com/documentation/bundleresources/adding-a-privacy-manifest-to-your-app-or-third-party-sdk)

## iPhone widgets

Widget summaries contain personal aggregate progress, goal and units, without drink history or Health records. After-first-unlock protection allows access on subsequent relock; system privacy controls can redact presentation. Opening a widget does not log a drink. A successfully saved widget-started form uses the existing widget method; resumed drafts retain their original method. Debug remains local and Release discards events. See [Lock Screen privacy](Watch-app-%26-Widgets#lock-screen-privacy).

## Debug Health recovery

The Debug-only recovery tool in Profile is an explicit exception to the normal
export-only flow: it checks scoped existing Health samples before restoring selected,
previously acknowledged exports with their original frozen payloads. It requires
preview and confirmation, does not run automatically, and is excluded from Release.
Exact matches are skipped; conflicts or inconclusive checks stop recovery. Explicit
recovery can recreate samples deliberately removed in Health, and Health iCloud sync
may propagate changes. It is not a general import or automatic backfill feature.
See [Health recovery evidence and limitations](https://github.com/franksedivy/watered-ios/blob/main/Docs/releases/0.6-evidence.md#agreed-limitations-and-health-recovery).
