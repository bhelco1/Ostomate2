# Ostomate 2.0 — Development Plan

> Update this file as items complete. It is the source of truth for current phase and status.

## Status Summary

| Phase | Goal | Status |
|---|---|---|
| 0 | KMP spike — prove the stack | ✅ Complete |
| 1 | Wire platform features + stabilize | ✅ Complete |
| 2 | Physical device validation | ✅ Complete |
| 2.5 | Test hardening & QA infrastructure | ✅ Complete (2026-10-08) |
| 3 | Release prep (signing, store listings) | ⬜ |
| 4 | App Store + Play Store submission | ⬜ |
| 5 | Production release | ⬜ |

---

## Phase 0 — KMP Spike ✅ Complete

Proven: Android APK + iOS device build, Room KMP CRUD on iOS simulator, deep links both platforms, nav-compose, CI green. 60 shared tests passing on iOS simulator (M1).

---

## Phase 1 — Wire Platform Features + Stabilize

**Goal:** All implemented expect/actual features are wired and exercised. No new features.

### 1.1 — Wire Notifications ✅ Already implemented

All wiring was in place before Phase 1 began:
- `Notifier` registered in both platform Koin modules (Android: WorkManager, iOS: UNUserNotificationCenter)
- `NotificationScheduler` registered in `dataModule`
- `HomeViewModel.init` calls `reschedule()` reactively on every supply/event change
- Android: `POST_NOTIFICATIONS` permission requested in `MainActivity.onCreate()`
- iOS: authorization requested inside `Notifier.ios.kt` on first `schedule()` call

**Remaining:** verify on physical device (covered in Phase 2).

### 1.2 — Wire Biometric Auth into Settings ✅

`BiometricAuthenticator` injected into `SettingsViewModel`. Lock gate added to `SettingsScreen`:

- `isLocked` initialized in ViewModel `init` from persisted `lockSettings` setting
- `LaunchedEffect(isLocked)` auto-triggers the biometric prompt on entry
- `BiometricResult.NotEnrolled` → auto-unlock (matches v1 behavior)
- `BiometricResult.Failed` → shows error text, stays locked; Unlock button to retry
- `ON_RESUME` lifecycle observer calls `relockIfNeeded()` — covers tab-switching away and back
- Lock overlay (`Box` + `Column` + lock icon) shown instead of settings content when locked

**Remaining:** verify on physical device (covered in Phase 2).

### 1.3 — Verify Backup Round-Trip ✅

`BackupRepository`, `FileSharer`, and `FileImportLauncher` fully wired on both platforms:

- `CsvExporter`: 9 unit tests passing on both JVM and iOS simulator (69 total shared tests)
- `FileSharer.ios.kt`: writes CSV as raw UTF-8 bytes via `NSData.dataWithBytes` + `NSFileManager.createFileAtPath`, presents `UIActivityViewController`
- `FileImportLauncher.ios.kt`: `UIDocumentPickerViewController` with `DocumentPickerDelegate : NSObject()` (requires `import platform.darwin.NSObject`) reading file via `NSString.stringWithContentsOfURL`
- iOS Xcode build: `BUILD SUCCEEDED` after fixing pre-existing `String.format()` → `.replace()` and `kotlinx.datetime.Clock.System` → `kotlin.time.Clock.System` + epoch-millis bridge

**Remaining:** manual smoke test on physical device (covered in Phase 2).

### 1.4 — Wire CrashReporter to Sentry (iOS) ✅

Android is fully wired: `sentry-android` dep, `CrashReporter.android.kt`, `OstomateApp.init()` reads `SENTRY_DSN` from `BuildConfig`.
iOS has a no-op stub — Sentry is called from Swift, not Kotlin (by design).

**Human steps (Xcode):**
1. In Xcode: File → Add Package Dependencies → `https://github.com/getsentry/sentry-cocoa`, version `~> 8.0`
2. Link `Sentry` framework to the `iosApp` target
3. Add `SENTRY_DSN` to `iosApp/Configuration/Config.xcconfig` (local only, git-ignored)
4. Add `SENTRY_DSN` as a GitHub Secret for CI

**Code steps:**
- Expose `SENTRY_DSN` via `Info.plist` entry (read from xcconfig)
- Call `SentrySDK.start` in `iOSApp.swift` gated on the stored opt-in preference
- Read `crashReportingEnabled` from shared `DataStore` settings before init

### 1.5 — Integration Pass ✅

- All Phase 1 items complete
- ktlint + detekt green; 57 JVM / 69 iOS simulator tests passing; Android APK + iOS simulator build succeed
- CI green on `main` (push this commit to verify)
- Manual smoke test on physical iPhone + Android device (covered in Phase 2)

---

## Phase 2 — Physical Device Validation

**Goal:** App runs correctly on real hardware. All Maestro E2E flows pass.

### 2.1 — iOS Physical Device ✅
- Build for device: `xcodebuild -project iosApp.xcodeproj -target iosApp -configuration Debug -sdk iphoneos ARCHS=arm64`
- Install via Xcode or `ios-deploy`
- Run manual device checklist from `04-test-plan.md`
  - [x] 1. Launch / onboarding
  - [x] 2. Log bag change
  - [x] 3. QR deep link
  - [x] 4. Calendar
  - [x] 5. Biometric lock
  - [x] 6. Manage Supplies
  - [x] 7. QR Labels
  - [x] 8. Export CSV
  - [x] 9. Notifications
  - [x] 10. Dark mode
  - [x] 11. VoiceOver

### 2.2 — Android Physical Device ✅
- `./gradlew :androidApp:installDebug`
- Run manual device checklist from `04-test-plan.md`
- All 11 checklist items passed on Pixel 8 Pro
- Fixed: biometric gate moved from Settings screen to count-editing action only
- Fixed: biometric session resets on ManageSupplies exit

### 2.3 — Maestro E2E All Green ✅ (genuinely, as of 2026-07-13 — see the correction below)

> **This item was marked ✅ on 2026-06-xx without the suite ever having passed — or ever
> having run.** Corrected 2026-07-13, when the flows executed green for the first time
> (run 29271755324: 02, 03, 04, 05, 08 all PASS). The fixes listed below were real, but they
> were never verified, and underneath them sat defects that could not have passed even once:
>
> - Text matchers were globs fed to a **regex** engine. `"Set*count"` means "Se" + zero-or-more
>   "t" + "count" — it can never match "Set Bag count".
> - **No `id:` selector could ever resolve**: `testTagsAsResourceId` was never set, so Compose
>   testTags were never published to the accessibility tree at all.
> - Selectors inside dialogs still could not resolve after that, because a Compose dialog is a
>   separate window with its own composition root.
> - `swipe: element:` is not a Maestro key (it is `from:`), so the delete gesture silently
>   degraded to a swipe across empty screen.
> - Even with `from:`, an element swipe travels ~40% of screen width while `SwipeToDismissBox`
>   needs 50% of the row width — it *cannot* dismiss, at any duration.
> - `clearText` is not a Maestro command (`eraseText` is).
> - The emulator had no `-no-window`, so it could never boot on a headless runner.
> - `tapOn: text: "Home"` matched the emulator's **system** Home button, backgrounding the app.
>
> **Lesson (now in CLAUDE.md): never mark a test item done without a run showing execution
> counts.** A gate that only runs post-merge gates nothing, and a suite nobody has watched
> pass is a suite that does not pass.

- Fixed all 5 CI flows (02–05, 08):
  - All flows: added `tapOn: "Skip" optional: true` to handle fresh onboarding after `clearState: true`
  - Flow 01: fixed wildcard `id: "overflowButton_*"` → `id: "overflowButton"` with `index: 0`
  - Flow 03: fixed `id: "dayCell_today"` (added testTag to CalendarScreen), `text: "Events"` → `text: "+ Add an entry*"`, `id: "eventRow"` (added testTag to HistoryScreen)
  - Flow 04: fixed button target (`editSupplyButton` → `supplyCount_*`) and dialog title assertion (`Edit*count` → `Set*count`)
  - Flow 05: fixed invalid YAML on `pressKey: BACK` (removed misindented `optional: true`)
  - Flow 08: rewrote biometric test — gate is on Settings screen, not Home overflow; now navigates back to Settings and asserts auto-unlock on emulator
- Push to main to trigger CI `android-e2e` job

---

## Phase 2.5 — Test Hardening & QA Infrastructure

**Goal:** Close the coverage and CI-gating gaps found in the 2026-06-22 QA audit
before shipping. Full rationale, target-state pyramid, and reporting design live
in `08-test-strategy.md` §7 (this is its rollout, ordered by
risk-reduction-per-effort). Every item lands with its own tests; verify
execution counts in `shared/build/test-results/`, not just BUILD SUCCESSFUL.

### 2.5.1 — Close the PR gate ✅ (done 2026-06-22)
*Highest impact. Approved split in `08` §4. Outcome: **all 69 shared tests now
run on the ubuntu host JVM (`testAndroidHostTest`), so every PR gates them — at
zero macOS cost.***

**Done:**
- [x] DataStore tests (`SettingsRepositoryTest`, 3) moved to `commonTest`; run on
      JVM host + iOS sim (DataStore needs no native SQLite).
- [x] The 9 SQLite tests (7 Room DAO + 2 migration) now run on **both** targets.
      The android `sqlite-bundled` artifact ships only Android-ABI natives
      (`UnsatisfiedLinkError: no sqliteJni`), so the JVM host run uses
      **Robolectric + `AndroidSQLiteDriver`** (Robolectric supplies a `Context`
      and a desktop-capable SQLite); iOS keeps the bundled native driver.
- [x] Shared assertions extracted to `commonTest` (`ChangeEventDaoScenarios`,
      `MigrationScenarios`); thin per-platform test classes feed them the right
      driver. Logic written once, exercised on both targets.
- [x] `buildDatabase(builder, driver = BundledSQLiteDriver())` — added a defaulted
      driver param so tests can inject the framework driver; production unchanged.
- [x] Migration tests call `Migration.migrate()` directly on an in-memory
      connection (dropped `MigrationTestHelper`/`room.testing`/schema env wiring).
- [x] New test deps (approved): `robolectric`, `androidx.test.core`,
      `sqlite-framework` on `androidHostTest` only.
- [x] CI: `detect-changes` + `ios` job still gates the **iOS build** on PRs when
      iOS/DB/build files change (catches iOS-specific compile breaks); the iOS
      test run validates the real native driver. Pure domain/UI/Android PRs stay
      ubuntu-only.

**Verified:** JVM host 69 green, iOS sim 69 green; ktlint clean for all new files.

**Trade-off noted:** dropped `MigrationTestHelper`'s exported-schema-JSON
validation (instrumentation-only on Android). Migration data-transform is still
tested; schema drift is caught by Room's build-time `exportSchema`. Re-add as an
optional check later if belt-and-suspenders wanted.

### 2.5.2 — Coverage measurement (JaCoCo) ✅ (done 2026-07-02)
- [x] JaCoCo wired to `:shared:testAndroidHostTest` (`jacocoHostTestReport`,
      `jacocoCoverageVerification`). Robolectric needs
      `isIncludeNoLocationClasses = true` or sandbox-loaded classes report 0%.
- [x] Scope: hand-written `domain` + `data` classes; excluded: Room-generated
      `*_Impl*`, generated `OstomateDatabaseConstructor`, platform
      `DatabaseBuilder_*` glue. (ViewModels live in `composeApp` — extend
      coverage there when 2.5.3 lands.)
- [x] **Baseline measured 2026-07-02: 52.6% line** (db 94.7%, settings 76.7%,
      domain 53.5%, repositories 22.0% — the 2.5.4 target). Floor set at 0.52;
      ratchet up as 2.5.3/2.5.4 land, never lower.
- [x] CI: PR gate runs report + verification; coverage table in the Actions job
      summary; HTML/XML report + JUnit XML uploaded as artifacts (feeds 2.5.5).

### 2.5.3 — ViewModel tests ✅ (done 2026-07-02)
*Fulfills the existing `04-test-plan.md` policy that previously had 0 implementations.*
- [x] 42 tests covering the `UiState` transitions of all 7 ViewModels, green on
      JVM host + iOS sim (`composeApp/src/commonTest/.../ui/`).
- [x] Fakes sit at the **DAO / platform-interface boundary** (`FakeSupplyTypeDao`,
      `FakeChangeEventDao`, `InMemoryDataStore`), so the real repositories are
      exercised, not mocked away. Testability seams added in `shared`:
      `ReminderNotifier`, `BiometricAuth`, `CrashReporting` interfaces that the
      `expect class` platform types implement (Koin `bind`s them; production
      behavior unchanged).
- [x] BUG-02 regression (leading-zero input) at the ViewModel layer:
      `OnboardingViewModelTest.countInputStripsLeadingZerosAndNonDigits`.
- [x] JaCoCo extended to `:composeApp` (ViewModel + UiState scope): baseline
      **93.3% line**, floor 0.93. CI gates both modules' floors on every PR and
      runs the composeApp suite on JVM (PR) + iOS sim (post-merge/dispatch).

### 2.5.4 — Repository tests ✅ (done 2026-07-02)
- [x] All five targets have direct tests, run against a **real in-memory Room DB**
      on both platforms (`RepositoryScenarios` in `commonTest` + thin per-platform
      classes, same pattern as `ChangeEventDaoScenarios`): 12 scenarios × 2 targets.
- [x] **Backup round-trip proven**: export → import into a fresh DB → event parity
      (timestamps + kinds); re-import of own export is idempotent (all skipped);
      v1 import maps kinds to seeded supplies; parse errors counted without losing
      good rows; >10 MB import rejected untouched.
- [x] `ChangeEventRepository`: delete restocks / reinsert consumes inventory,
      update stamps `editedAtMillis`, deep-link debounce, custom-supply `id:` links.
- [x] `SupplyRepository`/`SupplyTypeDao`: custom supply sort-order append, archived
      supplies skipped by kind lookup, on-hand/threshold adjustments persist.
- [x] `NotificationScheduler`: 5 pure tests via a recording `ReminderNotifier`
      (no history / out-of-stock / below threshold / healthy delay / per-supply tags).
- [x] Shared suite now **86 tests per target** (was 69). Coverage rose 52.6% → 92.0%
      line; floor ratcheted 0.52 → 0.91.

### 2.5.5 — Zero-cost reporting + dashboard ✅ (done 2026-07-02; design updated for the Pi)
- [x] Actions job summary shows coverage tables for both modules on every PR;
      JUnit XML + JaCoCo HTML/XML uploaded as artifacts (90-day retention). *(2.5.2/2.5.3)*
- [x] **Static dashboard** (`scripts/generate_test_dashboard.py`, no deps): groups
      results into **Unit / Integration / UI / CI-CD**, with per-suite table,
      coverage %, and a run-trend strip (`history.json`, last 200 runs). The CI
      `dashboard` job regenerates it on every main merge/dispatch and force-pushes
      to the **`test-dashboard` branch** (single commit; trend lives in the JSON).
- [x] **Raspberry Pi**: `scripts/pi/update-dashboard.sh` pulls the branch and
      serves it (cron example + `--serve` mode in the script header). Decision
      2026-07-02: Pi-pull replaces the GitHub Pages design — no secrets in CI,
      the Pi stays private.
- [x] README: CI status badge + dashboard link; stale Phase-0 status corrected.
- [x] **Codecov** step added (approved in `08` §6) — inert until Bobby adds the
      `CODECOV_TOKEN` repo secret (Settings → Secrets → Actions; token from
      codecov.io after signing in with GitHub).
- **Done when** ✅: suite health + coverage trend readable without opening CI logs.

### 2.5.6 — iOS E2E ✅
*Was the biggest remaining hole — iOS correctness had been 100% manual.*
- New `ios-e2e` CI job: creates a fresh iPhone simulator, builds + installs the app,
  runs Maestro. Post-merge / `workflow_dispatch` only, same gate as `android-e2e`.
- Covers the clusters where device bugs appeared: onboarding (`ios/00`), deep link
  (`ios/01`), log a change (`ios/02`), backup/share (`ios/05`), plus the reused
  platform-neutral `08_biometric_gate.yaml`.
- iOS variants exist because Maestro full-string-matches `text:` on iOS, because
  `launchApp.arguments.url` does not trigger `onOpenURL` (use `openLink`), and
  because `pressKey: BACK` / `hideKeyboard` are no-ops there. Android flows untouched.
- Onboarding was previously skipped by every flow on both platforms; `ios/00` is the
  first automated test that walks the wizard.
- **Done when:** iOS E2E runs post-merge alongside the Android Maestro suite. ✅

**Known gap left for 2.5.8:** `04_set_inventory.yaml` uses `clearText`, which is not
a Maestro command (it is `eraseText`) and is a hard error in 2.x — so it cannot run on
either platform yet, and is not in the iOS job.

### 2.5.7 — Screenshot tests ✅ (2026-07-13)
- **Engine: Roborazzi** (`08` §8 decision closed). Runs under the Robolectric setup
  the repo already had, inside `:composeApp:testAndroidHostTest` — no new CI job,
  no emulator, no new recurring cost.
- [x] 10 baselines committed in `composeApp/screenshots/`: Home (3: stocked, low
      stock, empty), Onboarding (3: appliance type, **counts — the BUG-03 screen**,
      QR explainer), Calendar (2: month with events, empty month), QrLabels (2: grid,
      empty).
- [x] Screens render from the real ViewModels over the existing DAO/platform fakes
      (`FakeSupplyTypeDao`, `FakeChangeEventDao`, `InMemoryDataStore`), so a baseline
      is state the app can actually produce, not a hand-built preview.
- [x] Determinism: `CalendarViewModel` takes an injected `Clock` (Koin `single<Clock>`)
      and `HomeScreen` an injectable `today`; screenshot runs pin both to 2026-03-15
      and the JVM zone to UTC. Device size/density pinned by Robolectric qualifiers.
- [x] `changeThreshold = 0.2%` of pixels — **measured, not guessed.** Baselines are
      recorded on macOS/arm64 but verified on ubuntu CI, and the two platforms' native
      Skia builds antialias curves/text differently: up to **0.08%** of pixels across the
      10 baselines. A *one-dp* padding change moves **1.3–1.8%**. 0.2% sits ~2.5x above the
      noise and ~6.5x below the smallest regression, so the suite is portable between the
      M1 and CI without going blind. Verified in both directions: a 1dp change still fails.
      Raising this to silence a failure defeats the item — re-record instead.
- [x] CI: verification is on by default in the existing gate; a mismatch fails the
      build and uploads the `screenshot-diffs` artifact (reference | diff | new).
      Adds ~11 s to the ubuntu `android` job.
- Re-record after an intended UI change:
  `./gradlew :composeApp:testAndroidHostTest -Pscreenshot.record`, then commit the PNGs.
- **Done when** ✅: baseline images committed; diffs fail CI on layout change.

### 2.5.8 — Wire orphan Maestro flows ✅
- [x] Add `01_cold_start_qr_log.yaml` and `09_store_screenshots.yaml` to the CI
  `android-e2e` job — done in PR #20; all 7 run and pass (run 36666728008).
- [x] Flow `08` asserts the biometric **gate logic** (2026-10-07). The lock never guarded
  the Settings screen: it guards count edits in Manage Supplies, and the old flow made no
  edit, so it passed whatever the gate did. Doing an edit found a **real bug**: on Android
  9–10 androidx.biometric rejects STRONG | DEVICE_CREDENTIAL as unsupported, the app mapped
  that to Failed, and every locked edit was silently dropped (fixed: WEAK on API 28–29;
  `BiometricAuthenticatorTest` asks the real library on API 29 and 34). Flow 08 (both
  platforms) now makes both locked edits with nothing enrolled; new Android flow 10 sets a
  PIN over adb and checks prompt, Back-blocks, PIN-unlocks, unlocked-for-the-visit and
  re-lock on leaving.
- **Done when:** all 7 flows run in CI with meaningful assertions.

### 2.5.9 — Comprehensive extras ✅
- [x] Mutation testing on the pure domain layer (2026-10-05). `:shared:pitestDomain` runs
  Pitest 1.30.0 against `com.ostomate.app.domain` in the CI `android` test step and fails
  below a 95% mutation score; report artifact `mutation-report`. Not the Gradle plugin: it
  cannot see AGP-KMP classes, so the task calls Pitest's CLI on the host-test classpath.
  First real run: 50/54 killed (93%). The survivors were two real gaps: nothing tested the
  supply sitting *exactly* at its warning threshold, and `DeepLinkParser.parseCustomId` had
  no domain test. Four tests added → 53/54 (98%). The one survivor is equivalent (a removed
  compiler-inserted null check).
- [x] Automated accessibility semantics checks (Home + Settings) (2026-10-08).
  `AccessibilityTest` (composeApp JVM host, every PR) asserts every clickable gives a
  screen reader something to announce. It found a **real bug**: the Biometric Lock and
  Crash reporting switches had no accessible name (TalkBack: "Switch, off"); each Settings
  row is now the toggle. Test deps: `androidx.compose.ui:ui-test-junit4` + `ui-test-manifest`
  1.11.1. Two things tried and dropped, both caught by self-tests: Google's ATF
  (`enableAccessibilityChecks()` is a logged no-op under Robolectric) and a 48dp touch-target
  rule (Compose expands every pointer target to 48dp at hit time, so a layout-size rule only
  flagged Material 3's standard 40dp buttons). Manual VoiceOver/TalkBack stays for feel.
- [x] Flakiness tracking / E2E quarantine lane (2026-10-08): tracking is testpulse's
  attempts-per-commit measure; **no quarantine lane, by decision** — every E2E flake so far was
  a real defect. The root-cause procedure is in `04-test-plan.md` ("Flaky tests").
- **Done when:** the full target-state pyramid in `08` §3 is in place. ✅ 2026-10-08.

### Shipped outside the plan (2026-09-29)
Recorded so the plan matches what is on main; neither was a checklist item.
- **Calendar (PR #25):** "Used this month" totals per active supply under the grid
  (zeros included; "Used in <Month Year>" for other months) and horizontal swipe between
  months. New ViewModel test; both calendar screenshot baselines re-recorded. A small UX
  change Bobby asked for, taken ahead of 2.5.9 despite "parity before new features".
- **E2E reporting (PRs #26–#29):** Maestro writes JUnit per flow; both E2E jobs report to
  testpulse and keep `e2e-junit-*` artifacts; the Pi dashboard lists every E2E job (it
  showed only the first). JVM test steps use `--continue` so every module reports on a red
  run. Debug artifact names are sanitized (flow titles contain `:`, which upload-artifact
  rejects). The iOS deep-link flow's snackbar wait is optional — `openLink` blocks ~24 s on
  a cold runner — and the History `eventRow` check stays the real assertion. E2E jobs are
  capped at 45 min, and the iOS debug step keeps crash reports + the simulator log, also
  on cancel.
- **Open, feeds 2.5.9's flakiness item:** intermittent iOS "App crashed or stopped" right
  after launch (see CLAUDE.md "Current status").

---

## Outside the phase plan

### FEAT-03 — Daily Google Drive backup (Android, toggled from developer mode) ✅ PR #47
Requested by Bobby 2026-10-29, outside the phase plan. Once a day, upload the same JSON as
Settings → Export backup to an "Ostomate backups" folder in his own Google Drive, keeping the
newest 14. Details and privacy posture: `06-security-privacy.md` ("Daily Google Drive backup").
- [x] Switch in a dev-mode-only Developer section; consent via Play services
  `AuthorizationClient`, scope `drive.file`; enabled + scheduled only on success.
- [x] Daily WorkManager job (unique periodic, 1 day, network, KEEP), re-enqueued at app start.
- [x] Status line in regular Settings while on (last run time / not run yet / failed + why).
- [x] Settings → Backup while the daily backup is on (Bobby, 2026-10-29): uploads the same
  JSON to the same folder instead of opening the share sheet (consent screen if Google needs
  it), confirms "Saved to Google Drive" or says why not (no fallback to sharing), records the
  run for the status line, and counts toward the newest 14. With the feature off (and on
  iOS) Backup is unchanged: the share sheet.
- [x] iOS: no feature; switch and status are hidden.
- [x] Google Cloud Console: Drive API enabled, OAuth consent screen with the `drive.file`
  scope, Android OAuth client for `com.ostomate.app` with the debug SHA-1.
- [x] Verified on Bobby's phone (2026-10-29): a backup file appears in Drive; status line
  shows the run.
- [ ] Release builds: another Android OAuth client with the upload/Play signing SHA-1s
  (after the Phase 3 keystore exists).

### FEAT-04 — NFC sticker logging ✅ (verified on both phones 2026-11-20)
Requested by Bobby 2026-11-16, outside the phase plan. The phone camera always shows a
"tap to open" chip for a QR code, and no app can skip it. An NFC sticker on the supply box
can hold the same `ostomate://log?item=bag|flange` link, so touching the phone to it logs
the change with no extra tap. The link goes through the existing deep-link path (confirm,
10 s Undo, scan audit) unchanged. Reading a sticker happens on the phone only, with no
network.
- [x] Bobby buys NTAG213/215 stickers (one-off, about $10 for 10; on-metal tags only for
  metal surfaces) and writes the bag link with the free NFC Tools app (Write → URL/URI).
  Bag and flange stickers written 2026-11-18.
- [x] Android: `NDEF_DISCOVERED` intent filter for `ostomate://log` on `MainActivity`, added
  up front rather than relying on Android's fallback. On an API 35 emulator the NFC intent
  opened Ostomate and logged one flange; Journey 11 in the Android E2E job checks the filter.
- [x] Android on the Pixel: tap a real sticker, unlocked; Ostomate opens and logs, no chip.
  2026-11-18, build 2edf433: every tap came from `com.google.android.nfc` as NDEF_DISCOVERED
  with no chooser; the 15:25 flange and bag taps saved events 205 and 206, one each, both
  `source:nfc`. A tap repeated within seconds was suppressed, as for QR.
- [x] iOS: a plain sticker shows a banner, so set up a Shortcuts personal automation
  (NFC → the sticker → Open URL `ostomate://log?item=bag&src=nfc` → Run Immediately) on the
  iPhone. `&src=nfc` is what marks it as NFC there; iOS gives the app no other sign.
  Bag and flange automations set up 2026-11-18; Bobby reports both open Ostomate and log.
- [x] Own event source (Bobby, 2026-11-16): NFC taps are tagged `source:nfc`, not `source:qr`.
  Android knows from the NFC intent, so stickers keep the plain link; on iOS the Shortcut's
  link carries `&src=nfc`. A confirmed "Add another?" repeat keeps the NFC source. The web
  dashboard ignores tags, so its backup contract is unchanged.
- [x] Verified on both phones: bag and flange stickers each log exactly one event. Pixel
  above; on the iPhone each Nov 19 tap saved one bag tagged `source:nfc` (events 204–206),
  and a quick second tap got the "Add another?" prompt or was suppressed, as for QR.
- [x] Later, only if wanted: write stickers from Settings → QR Labels instead of NFC Tools.
  Wanted (Bobby, 2026-11-20): became FEAT-05 below.

### FEAT-05 — Labels & stickers: set up QR codes and NFC stickers for any item ✅ (verified on the phones 2026-11-20; one Maestro check open)
Requested by Bobby 2026-11-20, outside the phase plan. Anyone should be able to set up QR
labels and NFC stickers for every item they track, without NFC Tools or help: bag, flange
and each custom item (custom items use the existing `item=id:<n>` link). Builds on FEAT-04;
reading and writing stickers happen on the phone only, with no network.
- [x] Settings → QR Labels becomes **Labels & stickers** (Bobby, 2026-11-20). One row per
  item, with **QR code** (print; sharing removed below) and **NFC sticker**. `LabelsScreen` +
  `LabelsViewModel`; onboarding's hint now points at Settings → Labels & stickers.
- [x] One shared link builder in `shared` for QR, NFC and Copy link, replacing the two copies
  (`QrPrinter.android.kt`, `QrLabelsScreen.kt`), with unit tests for bag, flange and custom.
  `domain/SupplyLink` (+ `SupplyLinkTest`); it also replaced a third copy in `QrPrinter.ios.kt`.
- [x] QR size and colour, from Bobby's printed test sheet (black vs the app's bag green
  #16A34A, 3.3:1 on white, and flange orange #E65100, 3.8:1, at 8–40 mm on both phones):
  print codes in the item's colour only if colour reads at the same sizes as black;
  otherwise keep the code black with an item-colour border and name band. Default label
  size = the smallest that both phones read reliably, with margin.
  Result (Bobby, 2026-11-20): both phones read every code down to 8 mm in black, green and
  orange, so labels print in the item's light-theme colour with the symbol 25 mm square
  (Bobby's choice), name in the item colour, link in small grey, 4 × 6 per Letter page and
  on to more pages. Shared `QrLabelLayout` (both printers) + `supplyPrintColor`; on-screen
  QR codes use the same colour. Physical size still to check with a ruler.
- [x] Android writes the sticker (Bobby, 2026-11-20): "Write sticker", hold a blank sticker
  to the phone; NFC reader mode writes one NDEF URI record with the item's link (taps don't
  log while writing), then reads it back. Clear outcome for each case: written, sticker
  locked / read-only, too small, moved away too soon, NFC off (link to settings). Hidden on
  phones without NFC. Never locks stickers (locking is permanent; add only if Bobby asks).
  Adds `android.permission.NFC` (normal permission, no prompt).
  Code done: `domain/StickerWriter` decides each outcome (JVM-tested with a fake tag);
  `AndroidNfcStickerWriting` runs reader mode only while the dialog is open and the screen is
  resumed, and has no lock call at all. An unreadable read-back says "hold it again", and a
  card that is not an NDEF sticker gets its own message. Checked on hardware: the box below.
- [x] iPhone: steps to write the sticker (NFC Tools or an Android phone) and to create the
  Shortcuts automation (apps can't create it), with a **Copy link** button for the item's
  `&src=nfc` link. In-app writing on iPhone needs Apple's NFC capability, which needs the
  paid Developer account, so it waits for enrollment.
  Done as a dialog from the row's **NFC sticker** button (`StickerCard`, strings EN + ES).
  Writing the sticker is optional on iPhone (Bobby, 2026-11-20): his test showed a blank
  sticker plus the automation logs, because Shortcuts keys on the sticker's own ID. The steps
  are now the automation and a test tap; writing is a note for Android use.
- [x] A custom item's sticker still works after a backup restore on a new phone: test that
  restore keeps supply ids (the link holds the id). `customItemStickerSurvivesRestore` (JVM +
  iOS sim): a custom item with id 41 restores onto a phone with its own custom item, and both
  its plain and `&src=nfc` links log it.
- [x] One print path, no sharing (Bobby, 2026-11-20). Share QR went first ("Lets remove the
  'Share QR' from the app"), then the share-all-links icon ("yes, remove the share icon
  too"). A per-item full-page Print QR was tried and removed: "There is never a scenario
  that I can think of where I would want a full sheet of paper QR Code." The top bar's
  Print (25 mm sheet of every item) is the only way to print; `QrCodeEncoder.encodeToPng`
  is gone with Share QR.
- [ ] Tests: link builder + write-outcome mapping (unit), ViewModel/UiState, screenshot
  baselines for the new screen, a Maestro check of the rows and Copy link. The emulator
  has no NFC chip, so writing is checked by hand.
  Done: `SupplyLinkTest`, `StickerWriterTest`, `LabelsViewModelTest`, 9 Roborazzi baselines
  (`labels_*`, `sticker_*`), accessibility checks for the screen and every dialog state.
  The store-screenshot flows open the screen and wait on its rows on both platforms (green
  in run 44847570632). Open: a Maestro check of Copy link.
- [x] Verified on the Pixel: write a blank sticker for bag and for a custom item; tapping
  each logs exactly one event of that item on both phones.
  Bobby, 2026-11-20 on build 638059e: wrote a rings sticker, then rewrote it as bag; taps
  logged the right item each time (scan log: rings event 230, then deleted as a test). The
  top Print's 25 mm colour sheet printed and scanned correctly from both phones. Both phones
  run 47d9fe1 (#71) since 19:01.

### FEAT-06 — One-tap stickers on iPhone without Shortcuts ⬜ (planned 2026-11-27)
Requested by Bobby 2026-11-27: "Right now it is pretty technical to go in and create the
scripts on the iphone. I don't like that." Other people must be able to set up a sticker
with no Shortcuts automation.

Why Shortcuts is needed today: iPhones (XS and later) read NFC stickers in the background
and offer to open the matching app, but Apple's "Adding Support for Background Tag Reading"
says: "Background tag reading doesn't support custom URL schemes. Use universal links
instead." Our links are `ostomate://…`, a custom scheme, so iOS ignores them.

The fix: labels and stickers carry an https link on our own subdomain,
**`https://ostomate-app.helcolabs.com/log?item=<bag|flange|id:N>`** (Bobby, 2026-11-27).
iPhone: hold the phone to the sticker → "Open in Ostomate" banner → tap → logged; no setup.
Android: the same link opens the app directly as a verified App Link. A phone without the
app opens a static "Get Ostomate" page instead.

Decisions (Bobby, 2026-11-27):
- Domain: `ostomate-app.helcolabs.com`. Bobby owns helcolabs.com, so there is no new cost
  (07-business-plan.md). Not `ostomate.helcolabs.com`: that hosts Bobby's own usage
  dashboard, and a stranger's sticker must never lead there.
- The subdomain must stay up for as long as anyone uses Ostomate stickers or labels: a link
  stored on a sticker or printed in a QR code can't be changed afterwards. Keep helcolabs.com
  renewed.

Privacy: the app itself still makes no new network call. The phone's OS fetches the two
verification files from our domain (Apple through its CDN, Android when the app is
installed), and they hold no user data. Record this in 06-security-privacy.md.

**A. Domain and site (no Apple account needed)**
- [ ] Bobby: DNS record `CNAME ostomate-app → bhelco1.github.io` at helcolabs.com's DNS
  provider, and verify helcolabs.com in GitHub (Settings → Pages → Verified domains), which
  stops anyone else claiming the subdomain on GitHub Pages.
- [ ] Set the repo's Pages custom domain to `ostomate-app.helcolabs.com` with HTTPS
  enforced. The whole `docs/` site moves, so the privacy policy becomes
  `https://ostomate-app.helcolabs.com/privacy.html` (GitHub redirects the old address).
  Update `docs/store-listing.md`, `fastlane/metadata` and 3.5 below to the new address.
- [ ] `docs/log/index.html`: the "Get Ostomate" page for a phone without the app. Static,
  no scripts, no tracking.
- [ ] `docs/.well-known/` served as-is (add `docs/.nojekyll`). Check with
  `curl -sI https://ostomate-app.helcolabs.com/.well-known/assetlinks.json`: a 200 straight
  away, no redirect.

**B. Android App Links (no Apple account needed)**
- [ ] `docs/.well-known/assetlinks.json` with the SHA-256 of the upload key and of Play's
  app-signing key (from the Play Console after the first upload). For debug builds, test with
  `adb shell pm set-app-links` instead of adding the debug key.
- [ ] `MainActivity`: an `autoVerify` VIEW filter and an `NDEF_DISCOVERED` filter for
  `https://ostomate-app.helcolabs.com/log`. The `ostomate://` filters stay, so existing
  stickers, labels and the widget keep working.
- [ ] `DeepLinkParser` accepts both forms and nothing else: `ostomate://log?…` and
  `https://ostomate-app.helcolabs.com/log?…`, rejecting other hosts, paths and http.
  Unit tests for each.

**C. iPhone universal links (needs the paid Apple Developer account)**
- [ ] Associated Domains entitlement `applinks:ostomate-app.helcolabs.com` and
  `docs/.well-known/apple-app-site-association` with the paid team's ID (it may differ from
  the free team's) and `/log` as the only path. Check what Apple serves:
  `https://app-site-association.cdn-apple.com/a/v1/ostomate-app.helcolabs.com`.
- [ ] Receive the link in `iOSApp.swift`. A sticker read arrives as a browsing-web user
  activity carrying the tag's NDEF message, and a QR scan arrives as plain URL. Use that to
  tag NFC taps `source:nfc` on iPhone without `&src=nfc`. Confirm on the iPhone which SwiftUI
  handler gets each one.
- [ ] In-app sticker writing on iPhone (Core NFC, deferred from FEAT-05 for the paid
  account), so an iPhone-only user needs no other app or phone.

**D. Switch the stickers and labels over (after B and C work on real phones)**
- [ ] `SupplyLink` builds the https link. Printed labels, written stickers and Copy link
  all follow. The widgets keep their own `ostomate://` links (in-app only, no change needed).
- [ ] Labels & stickers: the iPhone sticker steps become "write the sticker, then tap it";
  the Shortcuts automation steps are removed.
- [ ] Tests: `SupplyLinkTest`, `DeepLinkParserTest`, the Labels screenshots and the
  Copy-link Maestro check (still open in FEAT-05). An Android Maestro flow opens the https
  link with the app link force-approved. The simulator can't verify a domain, so the iOS
  https path is checked by hand on the iPhone; the simulator keeps testing `ostomate://`.
- [ ] Verified on both phones: a newly written https sticker and a reprinted label each log
  exactly one event with the right source. An old `ostomate://` sticker still logs on the
  Pixel. On an iPhone with no Shortcuts automation, the banner opens Ostomate and logs.

### TRIAL-01 — Month of parallel logging: no change lost ✅ (2026-10-30 → 11-30)
After QR scans went unsaved on the Pixel on Oct 18–20 and 25 (fixed and audited in PR #46),
Bobby logged every bag and flange change three ways for a month: on the Pixel, on the iPhone
and on paper. The three were compared weekly from data pulled off each phone (database and
scan log) and a photo of the paper sheet.

Result: **no app lost a change.** From Oct 30 to Nov 30 each phone holds 39 events (31 bags,
8 flanges), and every one pairs with the other phone's within minutes. Stock fell by exactly
that much on both (bags 169 → 138, flanges 15 → 7). Every QR scan and NFC tap that reached
the app was logged: each RECEIVED in the scan log has its LOGGED. Weeks 1–5 all passed.

Every difference found was outside the app's logging:
- Nov 14: a bag missed on the iPhone because its free 7-day signing profile had expired and
  the app wouldn't open; added by hand. Release builds don't expire this way.
- Nov 17: a QR scan that never reached the app (no RECEIVED on either phone); logged with the
  button instead.
- Nov 11 (time written wrong), Nov 24 (not written down): paper errors; both phones agreed.
- Nov 26: a bag logged on the iPhone by Calendar while away, and added to the Pixel later.

Data copies from each comparison are kept outside the repo, in `~/Projects/Ostomate2-trial-data/`.

---

## Phase 3 — Release Preparation

**Goal:** Signed release builds. Store listings ready. Fastlane configured for iOS.

### 3.1 — Android Release Signing ✅ (2026-11-01)

**Human step:** Generate keystore:
```bash
keytool -genkey -v -keystore ostomate-release.jks -alias ostomate \
  -keyalg RSA -keysize 2048 -validity 10000
```
Store `.jks` in password manager. Never commit it. It is the Play *upload* key: enroll in
Play App Signing so Google holds the app signing key and a lost upload key can be reset.
Add GitHub Secrets: `KEYSTORE_FILE` (`base64 -i ostomate-release.jks | pbcopy`),
`KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`. (`SENTRY_DSN` is already set.)

**Code ✅ (2026-10-05):** `androidApp/build.gradle.kts` signs release builds when
`KEYSTORE_PATH`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` are all set (env vars, or
`local.properties` locally); with none set it builds unsigned, and a partial set fails the
build. CI job `build-release` (main pushes + dispatch) builds the AAB with the Sentry DSN,
checks the signature, and uploads artifact `androidApp-release`. Until the secrets exist it
skips with a notice in the run summary. **3.1 is done when a main run uploads a signed AAB.**

**Done 2026-11-01:** keystore created (kept outside every repo, backed up in Bobby's password
manager) and the 4 secrets added. Main run 41359746379 (PR #52's merge) uploaded
`androidApp-release`: `jarsigner` says "jar verified", signed by CN=Robert Helco, versionCode 173
(its run number).

**versionCode ✅ (2026-11-01):** `build-release` passes `-PversionCode=<GitHub run number>`,
so each uploaded AAB has a higher versionCode than the last; builds without the property
(local, debug) stay at 1, and a value that is not an integer from 1 to 2100000000 fails the build.

### 3.2 — iOS Release Signing ⬜

**Human step:**
1. Enroll in Apple Developer Program (developer.apple.com, $99/year)
2. Create App ID `com.ostomate.app` in developer.apple.com
3. Create distribution certificate + provisioning profile
4. Add to Fastlane match or manual download

**Code:** Configure `iosApp/Configuration/Config.xcconfig` for release target. Add Fastlane lane for TestFlight upload.

### 3.3 — App Icon ✅ (2026-07-12)

Branded mark: white "O" progress ring with dot on brand blue (#2563EB), replacing the
placeholder stoma illustration. Artwork fits the 66 dp adaptive-icon safe zone.
- Android: adaptive icon vectors (foreground/background/monochrome) + legacy mipmap PNGs
- iOS: 1024 × 1024 PNG in Assets.xcassets → AppIcon (no rounded corners; this is the source)

### 3.4 — Store Listings ⬜

See `planning/07-business-plan.md` and `docs/store-listing.md`.

- Google Play: store listing content + screenshots (2 minimum, 4+ at 1080 px for promotion;
  long side ≤ 2× short side, so 1080 × 1920 — a Pixel 6 shot is too tall). Feature graphic ✅
  (`scripts/feature_graphic.swift`). Phone screenshots ✅ (2026-11-09) — 8 at 1080 × 1920 on
  the `store_pixel2_api35` emulator (`scripts/store-screenshots.sh android`, fake demo data).
- App Store Connect: metadata + screenshots. Apple now requires the 6.1"/6.3" Dynamic Island
  (medium) size; the 6.9" set is the largest. iPhone 6.9" + 6.3" screenshots ✅
  (`scripts/store-screenshots.sh ios`, fake demo data; re-captured 2026-11-09 after #58).
  iPhone-only since #58, so no iPad set.
- Privacy policy URL: **https://bhelco1.github.io/Ostomate2/** (serves `docs/privacy.html`).
  There is no `/docs/privacy-policy.html` — that path never existed.

### 3.5 — Enable GitHub Pages ✅ (already live; verified 2026-07-13)

Pages is **already enabled**: source `main` / folder `/docs`, published at
https://bhelco1.github.io/Ostomate2/, where `docs/index.html` redirects to
`docs/privacy.html`. Nothing to do here — this item was stale, not pending.

Before store submission, re-verify the page loads and that its crash-reporting section
still matches what the app actually does.

---

## Phase 4 — Store Submission

### 4.1 — Google Play Internal Testing ⬜

1. Create app in Play Console → package `com.ostomate.app`
2. Complete the Data Safety form and the Health apps declaration from the draft answers in
   **`docs/data-safety.md`** (sources quoted there). It is **not** "no data collected": opt-in
   Sentry sends crash data. The draft covers the FEAT-03 Drive backup question (recommended:
   not collected, per Play's own-cloud-storage FAQ) and lists the steps due first: block IP
   storage in Sentry, confirm Sentry retention. (Play's health disclaimer is in
   `docs/store-listing.md`, and crash reports carry no install ID, since 2026-11-01.)
   There is no app account, so no account-deletion flow is needed.
3. Upload signed AAB from CI `build-release` artifact
4. Publish to Internal Testing track
5. Install on device via Play Store

### 4.2 — App Store TestFlight ⬜

1. Create app in App Store Connect → bundle ID `com.ostomate.app`. Fill App Privacy from
   **`docs/data-safety.md`** (opt-in Sentry: Diagnostics, not linked, not tracking, App
   Functionality). FEAT-03 (Drive backup) is Android-only and not in the iOS build, so it does
   not change the iOS label today; if it is ever ported to iOS, the label must be revisited.
2. Upload IPA via Fastlane or Xcode Organizer
3. Submit for TestFlight review
4. Install on device via TestFlight

---

## Phase 5 — Production Release

### 5.1 — Real-Device Test Period (minimum 3–5 days) ⬜
- Use app daily on primary devices
- Monitor **Sentry** for crashes (not Crashlytics — that was never what shipped). Note it is
  opt-in and OFF by default, so enable it on the test devices or you will see nothing.
- File GitHub Issues for any bugs found

### 5.2 — Pre-Release Audit ⬜
See `04-test-plan.md` manual device checklist. All items must pass.

### 5.3 — Promote to Production ⬜
- Google Play: Production track, 20% rollout → 100% after 48h if crash-free ≥ 99%
- App Store: Submit for review → release

**v1.0 shipped when:** Both stores at 100% rollout, crash-free rate ≥ 99% for 7 days.

---

## Later ideas (not scheduled)

### IDEA-01 — Help system and streamlining
Raised by Bobby 2026-11-20, explicitly for the future, not now. There are now four ways to log
a change (button, home-screen widget, QR code, NFC sticker), which can look daunting to anyone
who isn't Bobby, and not everyone will buy NFC stickers or set them up. The app risks feeling
bloated.
- Start new users on the simplest path (the button); offer the widget, QR labels and NFC
  stickers as optional "make it faster" extras behind one help screen, instead of up front.
- Decide which features earn their place by how people actually log. Bobby's idea is to log
  user actions and remove what isn't used; that conflicts with the local-first, no-analytics
  posture (`06-security-privacy.md`) and the store privacy answers, so it needs a privacy
  decision first. Lighter options that keep the posture:
  - every event already records how it was logged (`source:qr|manual|widget|nfc`), so a
    person's own backup shows their methods;
  - ask the Play closed-test testers to share a backup or answer a short survey (consent);
  - an opt-in, on-device usage summary the person chooses to send, like opt-in crash reports.
