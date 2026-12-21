This log records significant choices and their rationale. Detailed behaviour lives on the linked pages; delivery scope lives in tickets. Dates are included where recorded.

## Watered 0.7 — Apple Watch and iCloud

The starting point was a workout with the iPhone left at home. Could someone check progress, log a drink without a connection and find that same drink on the phone later?

Dates below mark the recorded agreement or, where the discussion wasn't dated, the change that put it into practice. The links preserve the evidence for each choice. [Watch app & Widgets](Watch-app-%26-Widgets) describes the current experience. [Testing Approach](Testing-Approach#07-device-evidence) records what has been verified.

### 2 December 2026 — Let the Watch work away from the phone

We chose direct access to private iCloud history because a phone relay would leave the Watch waiting for the person to get home. Each device saves locally. CloudKit can deliver changes when connectivity and system scheduling allow. A replacement phone can only recover history that reached iCloud. This extended the [November recovery decision](#icloud-readiness) to everyday Watch use.

We put logging during a workout first and left workout recording and activity-based goals outside the app. We agreed on 4 December to start with Today while the Add Drink design was still open. [Original scope and subsequent ownership](https://github.com/franksedivy/watered-ios/issues/210)

### 4–5 December — Design Today around a glance

The Depth-inspired design puts the percentage and goal over a moving water level. The ruler gives the level a volume scale and the bottom Add button stays within thumb reach. We used sample levels and the Crown to review the design on the wrist before shared history was ready. This let us check the extremes of the scale without creating real drinks. [Watch foundation and design review](https://github.com/franksedivy/watered-ios/pull/224)

### 6 December — Separate shared history from local Health work

A drink belongs to shared history. Permission to write to Apple Health, outstanding work and sample receipts belong to the device that owns the export. We separated the stores so restoring history cannot transfer authority to export it. Because two stores cannot commit together, the history save determines success and local recovery resumes interrupted Health work.

We also chose a consistent rule for duplicate settings. A person's saved preferences take precedence over untouched first-run defaults, keeping the goal and its unit together. This protects restored choices without adding a conflict screen. [Storage preparation](https://github.com/franksedivy/watered-ios/pull/225)

### 7–8 December — Keep evidence of deletion

An absent drink may still be arriving. Treating absence as deletion could trigger Health cleanup during an incomplete import. Conversely, removing all evidence of a deletion could let an older offline copy bring a drink back.

We therefore retain a deletion marker against the drink ID, even after Health cleanup. It hides every copy of that drink, including a late arrival with a newer edit timestamp. This supersedes the earlier assumption that cleanup could purge the shared row. The trade-off is retaining markers without a scheduled purge. [Deletion trials and limitations](https://github.com/franksedivy/watered-ios/issues/176)

### 9–12 December — Protect existing history during migration

We introduced the shared store in stages, rehearsing interrupted imports and late arrivals before enabling Production sync. Migration preserves the original store, drink IDs, dates and estimates captured at logging. Matching IDs count once, while two separately logged identical drinks still count twice. This lets a phone reopen after interruption without resetting history or recalculating it from today's catalogue. [Existing-install migration](https://github.com/franksedivy/watered-ios/issues/226)

### 12 December — Use one history for progress, the list and offline logging

We first checked the iPhone-to-Watch path with a read-only Watch. Today and Today’s Drinks use the same local day and visible entries so the figures can be checked against the list. We kept the list newest first and left corrections on iPhone. On first setup the Watch waits for preferences so an incomplete import doesn't look like a confirmed empty day. [Today](https://github.com/franksedivy/watered-ios/issues/212) · [Today’s Drinks](https://github.com/franksedivy/watered-ios/issues/214)

We then started with still water to prove the return journey. After setup, logging works offline. A successful local save updates Today and triggers the haptic. A failed save keeps the selection and identity for retry. This makes the confirmation meaningful even when the phone is unreachable. [Quick logging](https://github.com/franksedivy/watered-ios/issues/213)

### By 12 December — Give each Health export one owner

For 0.7, only an eligible new drink logged on an iPhone can start an export on that phone, with consent at creation. Watch drinks, imports and migrated history create no automatic exports. This avoids duplicate samples when a drink appears on several devices. The cost is that a drink logged on Watch counts in Watered without adding a Health sample. [Health ownership](https://github.com/franksedivy/watered-ios/issues/215)

### 12 December — Start with one circular complication

We narrowed the initial set of placements to a single tap target that opens Today. The ring carries precise progress. A central drop replaces the visible percentage and fills in quarter steps with a curved surface. We reserve a full drop for an actual 100% so rounding never signals an early finish. VoiceOver retains the percentage and distinguishes unknown or unavailable progress.

The complication reads a summary published by Watch Today so it shares the app's calculations without maintaining another history store. WidgetKit can display an older summary between refreshes. Other placements and Smart Stack remain separate work. [Agreed design](https://github.com/franksedivy/watered-ios/issues/217)

### By 12 December — Reuse one physical release check

We chose one signed candidate and a physical iPhone and Watch pair for the shared smoke test. The same saved drinks can exercise sync, deletion and opt-in Health behaviour. Fresh installation covers restoration while logging. Reusing the evidence avoids repeating the same checks for several tickets. It leaves cellular routing, account switching and wider device coverage unproven. [Release verification](https://github.com/franksedivy/watered-ios/issues/216)

### 17–20 December — Update the toolchain while retaining OS support

We moved builds to Xcode 27.3 and kept the iOS and watchOS deployment targets at 27.0. This lets us check the latest SDKs without excluding people on earlier 27.x versions. Hosted unit results and device checks record their actual runtimes separately. [Compatibility review](https://github.com/franksedivy/watered-ios/issues/237)

### 18–20 December — Choose drinks on iPhone and keep the Watch list short

The original brief called for the full catalogue. We kept the choice of active drinks on iPhone, where there is room to browse categories, and put the selected subset on the wrist. Still water is always available. Energy, sports and electrolyte drinks start enabled alongside it.

Pairing determines whether the iPhone shows the preference, so it remains accessible when the Watch is away. Stable catalogue IDs travel through iCloud settings. The Watch keeps its last selection offline and changing availability leaves past drinks intact. [Drink availability](https://github.com/franksedivy/watered-ios/issues/234)

### 20 December — Turn for amount, tap for drink

The first picker sat above Amount. The revised inline flow keeps Today in place, gives the Crown one job stepping through serving sizes in the saved unit, and puts drink selection below the amount. With only water enabled, the drink selector disappears. Default preparations keep the wrist interaction short.

We freeze choices while Add is open so a sync cannot change the drink under someone's finger. Reopening picks up new choices. Changing the amount or drink creates a fresh draft identity, while retrying the same failed save keeps its identity. [Logging contract](https://github.com/franksedivy/watered-ios/issues/238) · [Crown and touch revision](https://github.com/franksedivy/watered-ios/pull/243)

### 20 December — Count development builds independently

We initially planned one build number across both apps. Watch-only iterations made independent counters more useful. Both apps share the marketing version, each widget follows its host, and building the embedded pair advances both counters once. The Watch shows its own build below Today’s Drinks so device reports can identify the installed app. Xcode manages distribution numbering separately. [Build numbering](https://github.com/franksedivy/watered-ios/issues/221)

## 21 December 2026 — 0.7 implementation review

We moved the project navigator to folders synchronised with disk so new files have a predictable home and Xcode no longer needs a Recovered References group. We removed temporary Watch controls and storage diagnostics once real history drove Today. The review also brought Swift documentation and the implementation map into line with the code. [Standards review](https://github.com/franksedivy/watered-ios/issues/240)

We agreed to defer the [Profile goal conflict](https://github.com/franksedivy/watered-ios/issues/245) to 0.8. Inspection found that dismissing an unchanged draft could overwrite a goal imported while Profile was open. Device reproduction was still pending at review. This remains a limitation of the simpler settings approach.

## 27 November 2026 — Document behaviour separately from delivery

Keep wiki behaviour pages focused on how the app works. Consolidate calculations in Hydration Model and drink properties in Drink Types And Contributions. Keep dated rationale here, detailed source evidence in the repository reference, and release status in GitHub.

The reviewed catalogue contains 60 drinks, replacing the provisional 64-entry proposal. Optional Health export covers water, caffeine and alcohol; the older two-type scope is superseded by the approved mapping. The catalogue and Health integration are implemented, but their delivery does not establish release approval.

Overhydration research (#40) is explicitly deferred beyond 0.5 to the post-launch milestone. No diagnostic warning, threshold or research conclusion is adopted. The iCloud review is complete; implementation remains separate future work with no sync enabled.


## 22 November 2026 — HealthKit lifecycle handoff completed

**Approved under #96 / #106.** New entries only, eligibility by creation time and current per-type authorization. Disable pauses uploads without clearing existing Health samples; re-enable resumes eligible pending work without backfill. Persist frozen per-type payloads and retry identity. Soft deletion retains hidden drink details until Health cleanup resolves, then purges them; blocked cleanup has no expiry. Debug reset follows the same policy. No automatic recreation after acknowledged samples are deleted in Health; the unacknowledged-write crash limitation is accepted.

[Technical decision, verification scenarios and implementation slices](Hydration-Data#consent-and-eligibility). Historical export is deferred to #165. This supersedes earlier undecided lifecycle statements. Documentation is published; #109/#110 and the other integration children still own implementation and device verification.

## 14 November 2026 — HealthKit mapping handoff completed

**Approved under #95 / #106.** All 60 water estimates and positive saved caffeine
mapping are reviewed. Alcohol uses fractional 14 g standard drinks from saved
volume/exact ABV; unknown or bounded-only ABV omits alcohol. Types are independent;
use loggedAt and preserve manual provenance. No hydration-credit substitution,
historical recalculation or general read/import access.

[Final matrix, examples, evidence and follow-ups](Hydration-Data#what-watered-sends).
This supersedes the pending-review statements in the 10 November entry below.
Catalogue and alcohol conversion unit CI passed; code is pushed, not merged or
released. #95 is complete as a policy decision; #96 lifecycle and #107–#112
integration remain separate. [Owning repository record](https://github.com/franksedivy/watered-ios/blob/569bbd009bac8daba6000542374c03c323f76ea0/Docs/decisions/001-healthkit-export-mapping.md).

## 10 November 2026 — HealthKit water content and saved snapshots

**Direction and structure agreed with Frank under #95 / #106; not merged or released.** HealthKit water should represent estimated water content, separate from beverage volume and hydration-goal credit. This supersedes the earlier narrow Still/Sparkling/Infused-only policy; the suggested full-beverage-volume approximation was also rejected. Beer can contain water despite zero Watered goal credit. The example 330 ml × 90% = 297 ml is illustrative, not an approved beer estimate.

Schema 5 / development-15 adds explicit unknown-or-fraction water content to all 60 definitions. All values remain unknown pending review. Calculation version 4 captures optional water millilitres in snapshots and SwiftData; existing rows remain unknown, and repeats use current rules. No historical recalculation, reset or HealthKit writes.

Positive saved caffeine estimates and point-in-time `loggedAt` semantics remain agreed. Alcohol export is a requested review direction; Apple's standard-drink count requires a separately reviewed conversion and permission scope. #96 lifecycle/backfill/retry/deletion remains undecided.

[Owning decision and implementation handoff](https://github.com/franksedivy/watered-ios/blob/f8531cea1fa2992fbbeb6f1c43d8f7523829538b/Docs/decisions/001-healthkit-export-mapping.md). Structure pushed on `feature/95-healthkit-mapping`; hosted CI pending at this entry. #95 remains open for per-drink water-content review and final mapping. No PR, merge or release authorized.


## 10 November 2026

### Give Alcohol Zero Goal Credit And Preserve Recorded History

**Agreed under #102; implementation pushed under #101, not merged or released.** Use Beer, Cider, Wine, Sparkling wine, Fortified wine, Spirits, Liqueur and Cocktail in that order, with iOS indigo and `wineglass.fill`. Full consumed volume remains fluid intake; alcoholic preparations contribute zero towards the hydration goal. This is a product policy, not a universal physiological dehydration claim. Supported non-alcoholic preparations use 95% credit, an upper bound of 0.5% ABV and unknown exact ABV. Cocktails and liqueurs retain unknown caffeine; the other six entries use 0 mg. Discrete ABV choices and preparation toggles are captured with new entries. Preserve all saved estimates, including historical negative and unknown values; repeats use current rules. No store reset. #149 and HealthKit mapping remain separate.

[Complete approved defaults, scopes, sources and schema/history contract](https://github.com/franksedivy/watered-ios/blob/0761c6cd7ab8c6d4342b7a5676e1c5826b611d04/Docs/Drink-Catalogue-Files.md#alcohol--approved-10-november-2026-99-101-102). Branch `feature/101-alcohol`, commit `0761c6c`; hosted unit CI pending, UI/device review outstanding, no PR created. The 11 October provisional main-goal question is resolved by this decision; separate supplementary-water guidance remains outside this implementation.

## 8 November 2026

### Add Four Plain Teas With Shared Serving and Hydration Defaults

**Agreed under #102; implementation proposed in [PR #148](https://github.com/franksedivy/watered-ios/pull/148) under #101.** Black, Green, White and caffeine-free Herbal use 250 ml serving defaults and 99% goal credit, equally hot or cold. Regular caffeine is 50/30/30/0 mg per 250 ml; decaf Black/Green/White use 5 mg. Explicit user volume choices and restored drafts take precedence over defaults. Preserve all saved history; the rest of the catalogue remains open.

[Reviewed tea estimates and implementation](https://github.com/franksedivy/watered-ios/pull/148).

## 7 November 2026

### Use Explicit Caffeine and Alcohol Content Objects

**Agreed; implementation merged in [PR #147](https://github.com/franksedivy/watered-ios/pull/147).** Use one typed object per content property: `none`, `unknown`, or caffeine `options` / alcohol `abv`. Omit irrelevant fields and reject contradictory or missing required data. Group caffeine defaults with their options; author alcohol ABV once, separately from hydration policy. Preserve all saved history and the reviewed coffee values. This remains part of #102.

[Schema and history changes](https://github.com/franksedivy/watered-ios/pull/147).

### Keep Fixed Hydration Contributions and Adopt Reviewed Coffee Caffeine Defaults

**Agreed; implementation merged in [PR #146](https://github.com/franksedivy/watered-ios/pull/146) on 7 November 2026. This does not establish a released app version.** Keep fluid intake separate from goal credit and retain existing per-drink hydration percentages. Shots and decaf affect caffeine only. Every espresso-based drink offers 0–4 shots with drink-specific defaults; brewed Coffee with milk and ready-to-drink Cold brew use volume-based estimates. Display contribution percentages rounded down to at most one decimal without changing calculation precision. Preserve all saved history; new logs and supported repeats use active rules.

[Reviewed coffee estimates and history policy](https://github.com/franksedivy/watered-ios/pull/146). Alcohol, HealthKit mapping and native menu warnings remain separate; #102 remains open.

## 11 October 2026

### Separate Alcohol Guidance From The Base Goal

**Provisional:** keep the base daily goal unchanged and show an alcohol warning with a separate suggested-water target. This makes alcohol visible without presenting an exact dehydration debt. The starting quantity, evidence limits and unresolved calculation rules are recorded in [Alcohol And Hydration Research](https://github.com/franksedivy/watered-ios/blob/main/Docs/Research/Alcohol-And-Hydration.md#provisional-product-direction). Not implemented; numerical guidance requires clinical review before release.

## 7 October 2026

### Use An Offline-First JSON Drink Catalogue

Use bundled, validated JSON with stable identities and explicit versions so content can evolve independently of the UI. The contract and loader are implemented; content expansion and app integration remain in progress. Remote delivery must retain a working local fallback.

[Catalogue design](Drink-Types-And-Contributions#reading-the-tables) | [#99](https://github.com/franksedivy/watered-ios/issues/99), [#100](https://github.com/franksedivy/watered-ios/issues/100), [#120](https://github.com/franksedivy/watered-ios/issues/120)

### Preserve Logged Contribution And Caffeine Estimates

**Agreed; implementation pending:** save the estimates used when logging. New catalogue rules apply to new entries, not historical totals or pending exports. Retired drinks remain readable in history but unavailable for new selection.

[Saved-entry policy](Hydration-Data#history-and-catalogue-changes) | [#103](https://github.com/franksedivy/watered-ios/issues/103)

### Focus On Hydration And Caffeine

Keep tracking focused on hydration, relevant alcohol content and caffeine, including preparation choices that materially affect estimates. Do not expand into a general nutrition diary. Planned HealthKit integration is optional water/caffeine export, not general reading or import; mapping and lifecycle decisions remain open.

[Catalogue choices](Drink-Types-And-Contributions), [HealthKit mapping](Hydration-Data#what-watered-sends) | [#99](https://github.com/franksedivy/watered-ios/issues/99), [#95](https://github.com/franksedivy/watered-ios/issues/95), [#96](https://github.com/franksedivy/watered-ios/issues/96), [#106](https://github.com/franksedivy/watered-ios/issues/106)

## 4 October 2026

### Save Display-Unit Selections Explicitly

Save the preference before applying it to the UI; retain the previous selection on failure. This prevents displayed and persisted settings from silently diverging.

[Settings persistence](Hydration-Data#settings) | [#116](https://github.com/franksedivy/watered-ios/issues/116)

### Defer Production Custom-Event Collection

Use Apple-provided reporting when available and local events during development. Release analytics remains a no-op until a collection mechanism and privacy approach are agreed; no provider has been selected.

[Analytics status and questions](Analytics-And-Privacy) | [#84](https://github.com/franksedivy/watered-ios/issues/84)

## 27 September 2026

### Target The Latest Stable iOS Release

Adopt the latest stable iOS SDK and minimum version after build, test and device validation, accepting reduced older-device compatibility to use current frameworks. The minimum is iOS 27; beta releases do not set the requirement. SDK adoption does not require a UI rewrite.

Swift language mode is a separate decision: app and test targets use Swift 5 mode, with MainActor default isolation on the app target. This is not a completed Swift 6 migration.

[Platform support](Architecture-Overview) | [#68](https://github.com/franksedivy/watered-ios/issues/68)

### Preserve Historical Hydration Goals

Keep a separate record of committed goal changes so future reporting can use the relevant historical goal. Profile commits the final draft on dismissal, not every intermediate adjustment; goal-change time is independent of later settings updates.

[Goal history](Hydration-Data#settings) | [#93](https://github.com/franksedivy/watered-ios/issues/93)

## Established Decisions

These choices have no decision date recorded here.

| Decision | Rationale and detail |
| --- | --- |
| Build model-first and separate responsibilities. | Keep calculations testable independently of UI; parent screens coordinate and child views present. [Architecture](Architecture-Overview#product-principles). |
| Use Foundation measurements and separate calculation from display units. | Centralise conversion and formatting rather than scattering conversion constants through views. [Units](Hydration-Model#amounts-and-units). |
| Put display-unit selection in Profile and persist it. | Use locale-based defaults until the user chooses; saved preferences take precedence without rewriting logged amounts. [Units](Hydration-Model#amounts-and-units), [#78](https://github.com/franksedivy/watered-ios/issues/78). |
| Separate raw liquid volume from estimated hydration contribution. | Show consumption independently of progress calculations; unknown contribution is not zero. [Hydration model](Hydration-Model#hydration-goal-credit). |
| Use an alcohol contribution rule rather than a fixed water-content ratio. | **Existing heuristic under review**, not validated fluid loss. [Current rule](Hydration-Model#hydration-goal-credit), [evidence audit](https://github.com/franksedivy/watered-ios/blob/main/Docs/Research/Alcohol-And-Hydration.md#audit-of-the-existing-formula), [#17](https://github.com/franksedivy/watered-ios/issues/17). |
| Use named root views and native tab navigation. | Make ownership clear and follow platform conventions; keep Add Drink as a separate sheet-opening action. [App and navigation](Architecture-Overview#app-and-navigation). Native placement is being evaluated in [#94](https://github.com/franksedivy/watered-ios/issues/94). |
| Convert form drafts and structured recent-drink shortcuts into new entries. | Keep model creation outside rendering; a recent shortcut creates a new drink rather than reusing history. [Entry creation](Hydration-Model#saved-facts-and-repeated-drinks), [Recents](Hydration-Data#history-and-catalogue-changes). |
| Give temporary UI clear ownership and separate appearance from coordination. | Let prototypes evolve without accumulating model logic or styling constants in screen coordinators. [Views and appearance](Architecture-Overview#views-and-appearance). |
| Log meaningful actions and state changes, not routine rendering. | Repeated SwiftUI evaluation makes render-time logs noisy and misleading. [#41](https://github.com/franksedivy/watered-ios/issues/41). |
| Store drinks and settings locally in SwiftData. | Keep related data in one Apple-native persistence layer rather than separate JSON or UserDefaults stores. Cloud sync remains a separate integration. [Persistence](Hydration-Data#what-is-stored), [#77](https://github.com/franksedivy/watered-ios/issues/77), [#78](https://github.com/franksedivy/watered-ios/issues/78). |
| Keep HealthKit separate from Watered's primary store. | Local logging must work independently of HealthKit availability or permissions. [Storage ownership](Hydration-Data#consent-and-eligibility). |
| Keep analytics minimal and provider-independent. | Measure product interactions without reconstructing personal drink histories or coupling views to an SDK. [Analytics and privacy](Analytics-And-Privacy), [#36](https://github.com/franksedivy/watered-ios/issues/36), [#85](https://github.com/franksedivy/watered-ios/issues/85), [#86](https://github.com/franksedivy/watered-ios/issues/86). |

## iCloud readiness

> Historical November review. The schema audit, proposed work and scenarios below describe the starting point.

Reviewed 24 November 2026; retained here as a future design decision, not implemented behaviour.

**Product decisions agreed with Frank on 24 November 2026 in [#97](https://github.com/franksedivy/watered-ios/issues/97). Not implemented.** The priority is installing Watered on a new phone and recovering drink history. Multi-device editing is a supporting correctness concern, not a reason to build a custom sync engine.

| Agreed behaviour | Boundary |
| --- | --- |
| One shared drink history | Deletions propagate across devices and reinstalls. An offline device must not resurrect a deleted drink. This is not an archive for recovering intentional deletions. |
| Automatic iCloud sync when available and permitted | No separate Watered opt-in step is required. Explain private iCloud storage; keep local logging working when iCloud is unavailable. |
| Log while history restores | Merge arriving history by stable entry identity. Repeated delivery must not duplicate an entry; separately logged identical drinks remain separate. Preserve original snapshots, dates and unknown estimates. |
| Honest restoration and sync status | Distinguish local save from confirmed cloud progress. Surface actionable problems without promising immediate completion. An initially empty import is not proof that history is empty. |
| Recovery covers data that reached iCloud | Drinks remaining only on a lost phone may be unrecoverable. Offline logging remains available. |
| Restored drinks never trigger Health exports | A fresh installation starts Health export disabled; explicitly enabling applies to new eligible logs only. Existing Apple Health data has its own lifecycle. Do not restore Watered history by re-exporting it. |
| Account changes never silently transfer or delete history | Account A's drinks must not silently upload into account B. Preserve unsynced local data and explain the situation before a destructive or transfer action. Exact framework behaviour remains to verify. |
| Restore goal and display unit as a convenience | Keep resolution simple. Untouched first-run defaults must not overwrite restored preferences; preserve explicit choices made during restoration. Rare conflicts requiring a person to change a preference again are acceptable. |

No custom settings versioning, causal clocks, conflict dialogs or elaborate reconciliation is approved. The earlier suggestion of goal predecessor/revision metadata is superseded. Preserve existing goal-history records, but do not use them to build a settings conflict engine. The precise simple duplicate-settings selection rule remains an implementation detail to verify; timestamps are not proof of actual edit order. Keep goal amount and unit coherent.

Totals, Today filtering and Recents remain derived. Bundled catalogue content/assets are separate from personal history. Health export consent, jobs, retries and acknowledgements remain device-local; restoring a drink or receiving it from another device is not a new local logging action.

#### Evidence and remaining schema gaps

Read-only source review used app revision `063a5a662fe85d4377db08ebf2459fe723d20750`. This is a source audit, not generated-schema validation or a CloudKit/device test.

- Drinks and goal-history models use primitive fields, declaration defaults/optional values and no relationships or uniqueness constraints. These are compatible design choices, not proof that the generated schema works with CloudKit.
- Settings have required properties without declaration defaults; initializer arguments do not establish generated schema defaults. Inspect and validate the generated model before enabling sync. `loadOrCreate` takes an unsorted first row; `appSettings` is a logical ID, not cross-device uniqueness.
- Health export/preference models use unique constraints and share the current app container. They cannot simply join a CloudKit-backed schema. Keep local ownership explicit and verify save/recovery boundaries if storage is separated; atomicity across stores must not be assumed.
- Current `deletedAt` supports local Health cleanup, followed by purge. It is not a durable cross-device tombstone. Remote deletion must not erase another device's unfinished Health cleanup intent.
- Apple documents unsupported uniqueness, optional relationships and additive production schema constraints in [SwiftData sync guidance](https://developer.apple.com/documentation/swiftdata/syncing-model-data-across-a-persons-devices) and [CloudKit model guidance](https://developer.apple.com/documentation/coredata/creating-a-core-data-model-for-cloudkit). Prefer framework-managed private-database deletion if verification satisfies the agreed behaviour. No tombstone strategy or retention period is selected here. Apple's public-database soft-delete advice is not a requirement to add private-database tombstones: see [TN3164](https://developer.apple.com/documentation/technotes/tn3164-debugging-the-synchronization-of-nspersistentcloudkitcontainer).

#### Smallest follow-up slices

These are separately scoped future work, not implementation authorized by #97. Track delivery in GitHub; do not create a general sync framework.

1. **Validate and prepare storage for native sync.** Validate generated drinks/settings/goal schema, resolve required defaults, and establish a device-local Health boundary with safe save/recovery behaviour. Include the simplest duplicate-settings handling; no settings versioning. Completion: schema evidence and existing-store/save-failure checks, without production sync.
2. **Implement shared history and new-phone restoration.** After separate authorization for CloudKit setup, use native private-account sync for preserved drink facts and simple preferences. Include logging during import, identity-based duplicate prevention, deletion propagation, no imported-drink Health exports, and preservation of local cleanup on remote deletion. Completion: old/new-phone restoration and offline-delete tests; choose deletion mechanics from evidence.
3. **Finish recovery behaviour and honest status.** Handle unavailable iCloud, account changes, delayed restoration and actionable failures using status the framework actually exposes. Verify reinstall and backup restoration without silently replaying Health jobs or losing unsynced data. Completion: the matrix below, with explicit limitations before release.

#### Verification scenarios (planned, not run)

| Scenario | Required result |
| --- | --- |
| Old phone syncs; fresh install on same account | Saved drinks and original facts restore; deleted drinks stay absent; no Health export is created. |
| New phone logs while old history arrives; repeated delivery | Both sets survive; one row per original identity; two genuine identical logs remain two drinks. |
| Two offline first launches create settings | Converge simply; defaults do not replace explicit preferences; no conflict dialog or custom revision system. |
| Concurrent goals/units, clock skew and reversed arrival | Coherent goal/unit and consistent eventual preferences; retained history; no claim to infer true chronology from clocks. |
| Offline deletion; stale device reconnects, including delete versus stale update | No resurrection; local Health cleanup intent survives until resolved. |
| No iCloud, delayed/failed upload, old phone lost | Logging works; status does not claim cloud safety; only successfully synced history can restore. |
| Sign out/account switch with unsynced entries | No silent history transfer or deletion; safe handling of pending local work. |
| Reinstall versus backup restore; Health enabled on old phone | No automatic historical exports or replay of restored jobs; fresh-install consent off; recovery limitations documented. |
| Existing store and future schema version | No silent reset, snapshot reinterpretation or unsupported destructive production schema change. |
