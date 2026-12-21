Watered uses Swift Testing for domain and persistence checks and XCTest for UI flows. Tests establish software behaviour, not the scientific validity of generic drink estimates.

## Coverage

| Area | Checks |
| --- | --- |
| Catalogue | Complete bundle loading, validation, lookup, preparation options and retired/missing definitions. |
| Calculations | Units, goal credit, water/caffeine estimates, alcohol conversion and unknown values. |
| Saved history | Snapshot round trips, disk reopen, catalogue changes and current-rule repeats. |
| Persistence | Save-before-success, rollback, settings, goal history and deletion. |
| Health export | Independent permissions/types, frozen payloads, retries, recovery and scoped cleanup using fakes. |
| UI | Logging, draft retention, units, saved details, Profile controls and failure recovery. |
| Analytics | Approved properties, successful-action timing and failure suppression. |

In-memory tests do not prove disk durability. Reopening a temporary disk store does not prove process restart or device restoration. Fake Health clients do not prove platform authorization, provisioning or real-device delivery.

## Execution and evidence

Hosted CI currently runs unit tests only. The shared local plan includes UI tests but excludes `WateredUITestsLaunchTests`. A green CI run is not a full unit/UI pass. Contributor-led local tests should record their revision, Xcode, device/runtime, selection, results and exclusions.

Use synthetic data and isolated storage. Agent-run simulator suites use hosted CI; the runner's local-execution guard must not be bypassed. Documentation changes need link and whitespace checks, not an iOS suite.

## Manual review

Review persistence after relaunch, failed-save recovery, repeat semantics, unit changes, deletion and affected Apple Health flows. Check large text, VoiceOver, Reduce Motion, light/dark appearance and sheet interaction on representative devices. Automated assertions and screenshots do not replace hands-on accessibility review.

Release evidence must distinguish focused tests, full configured selections, Debug/Release builds and physical-device checks. Accepted limitations remain limitations; later changes need candidate-specific assessment.

The repository [Testing guide](https://github.com/franksedivy/watered-ios/blob/main/Docs/TESTING.md) holds detailed scenarios and recorded results. [Continuous Integration](https://github.com/franksedivy/watered-ios/blob/main/Docs/Continuous-Integration.md) owns runner configuration. Release acceptance stays in the release review, not this page.

## iPhone widgets

Widget unit tests establish model/storage/timeline contracts, not WidgetKit refresh deadlines or physical file protection. The [repository testing guide](https://github.com/franksedivy/watered-ios/blob/main/Docs/TESTING.md#widget-layouts-and-navigation-192) describes the checks; [#193](https://github.com/franksedivy/watered-ios/issues/193) records candidate evidence and [#194](https://github.com/franksedivy/watered-ios/issues/194) owns the internal checkpoint decision.

The 0.6 integration review (#193) is closed. The [release evidence](https://github.com/franksedivy/watered-ios/blob/main/Docs/releases/0.6-evidence.md#verification-and-checkpoint-status)
distinguishes 384 hosted unit tests on the pre-merge head, signed Release 136
protection checks and earlier device observations. Midnight behavior is accepted;
all remaining appearance review is deferred to 0.9. Closed Health incident/recovery
tickets retain the [accepted verification limits](https://github.com/franksedivy/watered-ios/blob/main/Docs/releases/0.6-evidence.md#agreed-limitations-and-health-recovery).

## 0.7 device evidence

- [Shared history (#176)](https://github.com/franksedivy/watered-ios/issues/176) records earlier iPhone sync and recovery work. Development fixtures with fake Health clients cannot establish real Health delivery.
- [Offline water (#213)](https://github.com/franksedivy/watered-ios/issues/213) survived Watch relaunch and eventually appeared once on iPhone. [Drink selection (#238)](https://github.com/franksedivy/watered-ios/issues/238) tracks delayed preference delivery, cooled-device retesting and accessibility.
- [Circular complication (#217)](https://github.com/franksedivy/watered-ios/issues/217) matched Today and opened it on tap. Midnight, Always On and VoiceOver remain separate review gaps outside the candidate smoke test.

### Pending signed candidate

[Release review #216](https://github.com/franksedivy/watered-ios/issues/216) needs one revision, both builds, hosted unit result and one physical pair with OS versions. Earlier observations lack a confirmed candidate match. Check iPhone creation and deletion on Watch, one offline Watch entry arriving once on iPhone, then fresh-install recovery of history, goal and units with continued logging.

With consent, verify one matching Water sample for the iPhone log and its removal on deletion. Expect none for the Watch log, export off after reinstall and no backfill after opting in again. Skip manual recovery. Record blocked checks, limitations and the release decision in #216.
