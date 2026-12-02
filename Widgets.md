# iPhone widgets

Implemented ownership and verification guidance for the 0.6 internal checkpoint. See [[0.6 Release Notes]] for recorded evidence and accepted limitations.

## Widget summary boundary (#189)

`WidgetSummary/WidgetSummaryDerivation.swift` derives a daily summary from supplied
visible committed entries and applied `AppSettings`, using the same Calendar day
selection as `WateredStore` and the existing `HydrationTracker` snapshot. It never
consults the current catalogue, reads persistence, or changes goal history. Callers
must supply committed state, excluding drafts and deleted rows; the publication coordinator owns that boundary.

`WidgetSummary.swift` defines Codable JSON v1 and a bounded codec. All eleven keys
are required, with Unix-second timestamps, calendar/time-zone identifiers, durable
Profile unit IDs and canonical millilitres. Unknown hydration encodes three explicit
nulls; unavailable data is a separate result. Known negative and over-goal values
remain unclamped. Arithmetic uses absolute/relative tolerance `1e-9`; remaining is
nonnegative. Strict app validation requires the current Calendar day and time zone, generation
within that day and no later than the read clock. There is no same-day age expiry.
The widget reader explicitly permits a valid older same-calendar/time-zone summary
to supply only saved goal/units for a derived empty current day. Current-day data
is returned unchanged; future-clock or inconsistent metadata remains unavailable.
Unsupported schemas, extra/missing fields, malformed values and payloads over 64 KiB
are unavailable. The file reader also bounds I/O before decoding.
The payload excludes history, liquid totals and Health data. Derivation and validation remain independent of WidgetKit, storage I/O and rendering.

### Shared cache and extension (#190)

`WidgetSummaryReader` opens one file handle and reads at most 64 KiB plus one
oversize sentinel byte. Missing containers, inaccessible files and invalid payloads
return unavailable. `WidgetSummaryWriter` is app-only and MainActor-serialized;
publication callers must supply fresh committed state in order. It stages atomic
Data writes with after-first-unlock protection, verifies protection before rename
and on the final file, and atomically renames within the dedicated App Group cache
directory. Failed staging/replacement preserves the prior summary. Orphan staging
files from an interrupted process are removed on the next publication. The directory
has matching protection and is excluded from backup. There are no payload logs.
Simulator storage tests inject protection read-back while exercising real file I/O;
the hosted filesystem did not return the required protection class. Policy checks
reject missing/different classes and verify failure-before-replacement behavior.
Debug simulator builds tolerate a protection attribute mismatch so a signed
simulator build can publish and render live data. They still request the same
protection when writing and propagate file I/O failures. Physical devices and
Release builds require the expected protection class. Direct directory, staging and final-file attribute reads passed on the identified
signed Release 0.6 (136); earlier reboot/relock observations remain separate evidence
in #193. File availability does not prove what a system-cached widget displays.

Production resolution refuses preview, XCTest/Swift Testing and isolated UI-test
launches. Tests inject disposable directories; gallery previews use unavailable
entries without resolving the container. The extension compiles its WidgetKit shell/views, summary/codec, reader, timeline,
presentation/route and unit-formatting dependencies. It has no writer, SwiftData or Health worker.
`PrimaryStoreConfiguration` explicitly disables SwiftData group-container discovery
and CloudKit for the existing unnamed app-sandbox store; adding an App Group must
not cause SwiftData's automatic relocation. The schema and export ownership remain
unchanged. App tests/previews use an in-memory container. Opening failures stop
initialization without deleting or replacing the store. The signed synthetic upgrade recorded in #193 preserved history/settings and an
empty export queue; populated-queue upgrade coverage is not established.

The app and extension share `group.com.franksedivy.wateredapp-ios`; the extension ID
is `com.franksedivy.wateredapp-ios.widget`, on the app's device team `A5EYYY25C3`.
Only the extension declares the after-first-unlock default-protection entitlement.
Existing app signing remains manual; extension signing is automatic and requires
matching provisioning. #193 records signed Release 0.6 (136) app/extension metadata,
App Group entitlements and physical cache protection checks on `f9bf6f1`.

The WidgetKit shell supports small/medium Home Screen and circular Lock Screen.
StandBy/CarPlay are disfavored for small, and iPhone widgets on Mac for small/medium.
[Disfavoring](https://developer.apple.com/documentation/swiftui/widgetconfiguration/disfavoredlocations(_:for:))
is not exclusion; Today View is also incidental. Dedicated incidental-placement
coverage is deferred, and CarPlay cannot open Watered. System privacy/redaction
controls take precedence before first unlock.

`WidgetTimelinePolicy` supplies validated current entries and prepares a zero-progress
entry at Calendar's next day boundary, with saved goal/units and the full goal
remaining, using `.atEnd` reload policy. Render-time validation and widget provider
recreation can derive subsequent empty days from valid older same-calendar/time-zone
data. Old hydration totals are never carried forward. The app reader stays strict,
so foreground/commit reconciliation republishes actual current-day data. Missing,
unreadable, corrupt or unsupported data and calendar/time-zone mismatch retain
fallback. This adds no extension writes, history reads or schema change. Preview snapshots are
isolated synthetic data; placeholders use unavailable. The renderer revalidates the
current day/time zone/clock and uses the isolated icon drop for fallback, respecting
privacy redaction. `WidgetPresentation` formats saved units and the reviewed
zero/negative, unknown, over-goal and unavailable states; `WidgetSummaryView` renders
the small/medium rings, goals and remaining text, plus the percentage-only circular
layout. Unavailable uses the existing isolated drop without a ring. Native container
backgrounds, accented rendering and privacy-sensitive values respect system treatment.
Previews include all six reviewed states; platform appearance/device acceptance is
separate from these implementations.

`WidgetRoute` accepts only `watered://widget/today` and
`watered://widget/add-drink`, with no parameters, credentials, fragments or extra paths.
The widget's main URL selects Today; medium keeps an independent Add Drink link in
all states. `WateredNavigationState` preserves open/retained form selections and their
original method. Profile dismissal finishes its existing goal commit before a pending
Add Drink route presents. Routing does not save drinks or request Health consent.
A fresh widget form uses `drink_added.method=widget` only after the existing successful
persistence boundary. Failed saves retain attribution; shortcuts remain `recent` and
do not consume an unrelated form draft. Debug stays local and Release stays no-op.

`WidgetPublicationCoordinator` is a single app-owned MainActor instance. The shell
wraps successful form/Recents saves, deletion/explicit Debug reset and goal/unit
commits; launch, active foreground and significant-time changes reconcile as well.
It reads visible committed rows and saved settings through a fresh, non-autosaving
context, never Profile drafts or the UI query. Like Today, it only counts restorable,
visible entries from the current day. Reads, derivation and atomic publication are
synchronous, so delayed triggers cannot publish captured older state. Publication
failure is contained outside the primary transaction; the local action and its
analytics retain normal success.

A valid same-day cache with identical content is retained without age expiry.
Missing/invalid or different content is republished; failures retry at the next
successful action/foreground. Successful writes coalesce kind-specific reloads in
a 250 ms window across all three families, flushing before app inactivity.
No repeated polling or background work
is scheduled. Reload requests and precomputed midnight entries cannot guarantee
when WidgetKit replaces system-held content, including after deletion. Device
midnight, time-zone and redaction observations are recorded in closed #193; none
establishes a guaranteed refresh deadline.

### Privacy and recovery

The shared `widget-summary/widget-summary-v1.json` contains daily aggregate hydration,
goal, units and validation metadata. Although it excludes drink details and Health
records, it is personal progress data and can remain readable after the first unlock,
including on subsequent relock. Privacy-sensitive rendering lets system controls hide
values; file protection and system-held timeline rendering are separate boundaries.

The app-sandbox database remains authoritative. Missing, corrupt or unsupported cache
content falls back safely and is rebuilt on app foreground or the next successful
mutation. A cache failure must never trigger a database reset or app reinstall as a
recovery step. Retry with the app unlocked; investigate provisioning/protection if
publication still fails. Any controlled cache removal must target only the regenerable
widget cache, preserving history and Health export state. System-held snapshots may
outlive cache replacement, so a reload request is not immediate erasure. A code revert
alone does not prove cache, signing or persisted-data rollback safety; recheck the
replacement build against the retained store before accepting recovery.

## Integration checkpoint (#193)

Verification is complete under the recorded #193 acceptance, with remaining appearance
review deferred to 0.9. The table below is reusable scenario guidance, not a list of
outstanding 0.6 blockers or a claim that every scenario received a device pass.

Use [#193](https://github.com/franksedivy/watered-ios/issues/193) for current observations
and [#194](https://github.com/franksedivy/watered-ios/issues/194) for checkpoint acceptance.
The [0.6 notes](0.6-Release-Notes) summarize evidence without replacing the
issue matrix. Record source SHA and dirty files, installed app/extension version/build,
configuration, device/OS, synthetic fixture and actual observation for each session.
Build numbers alone do not identify source. Reuse unchanged evidence with its limits.

| Area | Observable checks |
| --- | --- |
| Installation and upgrade | Fresh install before/after first launch; signed app/extension discovery, remove/re-add and multiple instances. Preserve synthetic 0.5 history, settings, goal history and export state; identify whether the queue is empty or populated. |
| Committed data | Compare Today and each family after form save, Recents, single deletion, explicitly authorized synthetic reset, goal dismissal and unit changes. Failed saves and unsaved drafts must not publish. |
| Recovery and time | Missing/corrupt cache and publication failure recover on foreground/next commit without duplicate drinks/events. Observe app-closed midnight and time-zone fallback separately from injected DST/calendar tests; record observation times without promising refresh latency. |
| Navigation and presentation | Small/medium/circular, cold/warm routes from Stats, existing drafts and failed-save retry; no accidental save or Health prompt. Review relevant appearances, VoiceOver, text sizes and smaller iPhone simulator. Keep the agreed 0.9 deferral of all remaining appearance review/refinement explicit. |
| Protection and privacy | Inspect signed Debug/Release entitlements, shared group and directory/staged/final file attributes. Record reboot-before-first-unlock, first unlock, app foreground, relock and system privacy controls separately. Visible cached content does not prove current file access. |
| Release boundaries | Check matching app/extension metadata, no Release test hooks or production analytics, no payload logs and no extension Health worker/database access. Unit CI and unsigned archives cannot prove signed-device properties. |
| Incidental placements | Verify configured supported/disfavored families. Record any Today View observation narrowly; dedicated StandBy/CarPlay/Mac support is deferred and CarPlay cannot open Watered. |

Use disposable fixtures for fault injection and never reset personal history. The
existing signed upgrade fixture has an empty export queue; its success does not prove
populated-queue upgrade behavior. Test recovery against the retained store, not a fresh
replacement. Agent-run simulator suites stay on hosted CI; local UI execution requires
separate authorization, and old task-specific exceptions do not carry forward.
