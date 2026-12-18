# Public API Reference

The complete public API of the Rolla SDK on iOS: the `Rolla` class, the host-driven navigation and notification-tap types, the `RollaDelegate` protocol and its host events, the headless methods, the data-source methods, and the error and close-reason types. `RollaConfiguration` and its option enums are documented on the [Configuration](05-configuration.md) page.

**On this page:** [Rolla Class](#rolla-class) · [RollaTransition](#rollatransition) · [Host-Driven Navigation](#host-driven-navigation) · [RollaDelegate Protocol](#rolladelegate-protocol) · [Host Events](#host-events) · [Headless Methods](#headless-methods) · [Data Sources](#data-sources) · [RollaError](#rollaerror) · [RollaCloseReason](#rollaclosereason)

## Rolla Class

One instance per configuration. Create it, assign the delegate, and present:

```swift
let rolla = Rolla(configuration: configuration)
rolla.delegate = self
rolla.show(from: self)
```

### Presentation

| Method / Property | Description |
|-------------------|-------------|
| <code>Rolla(configuration:&nbsp;RollaConfiguration)</code> | Create an instance — see [Configuration](05-configuration.md) for every option |
| <code>var&nbsp;delegate:&nbsp;RollaDelegate?</code> | Receives every callback — see [RollaDelegate](#rolladelegate-protocol) |
| <code>var&nbsp;isPresenting:&nbsp;Bool</code> | `true` from `show(from:)` — or an [`openScreen`](#host-driven-navigation) that presents — until the SDK UI closes |
| <code>show(from:&nbsp;UIViewController,&nbsp;transition:&nbsp;RollaTransition&nbsp;=&nbsp;.default)</code> | Present the SDK UI modally. `transition` selects the open/close animation — see [RollaTransition](#rollatransition) |
| <code>openScreen(_:from:transition:completion:)</code> | Open the SDK UI directly on a specific screen — see [Host-Driven Navigation](#host-driven-navigation) |
| `openActivityReview(activityId:from:transition:completion:)`, `openMetricDetail(_:range:from:transition:completion:)`, `openScoreDetail(_:range:from:transition:completion:)` | Open a workout's review, a metric's or a score's detail page directly — see [Detail pages](#detail-pages) |
| <code>static&nbsp;notificationTarget(userInfo:)</code> / <code>static&nbsp;notificationTarget(response:)</code> | Resolve a tapped Rolla notification to its destination, ready for `openScreen` — see [notificationTarget](#notificationtarget) |
| `dismiss()` | Dismiss the SDK UI; the engine stays alive — see [Engine Lifecycle](08-engine-lifecycle.md) |

### Session & Tokens

| Method | Description |
|--------|-------------|
| `updateToken(token:refreshToken:expiresIn:completion:)` | Push fresh credentials to the SDK. The `completion` handler is optional but recommended — if omitted, the update still executes but your app receives no success/failure feedback. See [Token Management](07-token-management.md) |
| `clearSession(completion:)` | Purge all persisted session data (tokens, auth metadata) — call on logout |

### Headless & Engine

> **Headless** means callable without the SDK UI ever being opened — no `show(from:)` needed, no screen presented. The SDK runs its engine invisibly in the background and hands your app a typed result.

| Method | Description |
|--------|-------------|
| `warmUpEngine(completion:)` | Start and configure the engine ahead of time, without any UI — see [Headless Methods](#warmupengine) |
| `syncHealthData(includeSamples:requestPermissions:completion:)` | Headless sync of the user's primary data source — see [Headless Methods](#synchealthdata) |
| `getBandBatteryLevel(completion:)` | Headless live battery read from the paired Rolla band — see [Headless Methods](#getbandbatterylevel) |
| `getPairedBandInfo(completion:)` | Headless paired-band query, zero Bluetooth — see [Headless Methods](#getpairedbandinfo) |
| `getDataSources(completion:)`, `connectDataSource(_:setAsPrimary:completion:)`, `disconnectDataSource`, `setPrimaryDataSource`, `startHistoricalImport`, `skipHistoricalImport` | Connect data sources and run the historical import from your own screens — see [Data Sources](#data-sources) |
| <code>static&nbsp;destroyEngine()</code> | Fully tear down the Flutter engine and free its memory — see [Engine Lifecycle](08-engine-lifecycle.md) |

## RollaTransition

The optional `transition` parameter on `show(from:)` and [`openScreen`](#openscreen) selects how the SDK UI animates in — the closing animation always mirrors the opening one. Omitting it keeps the existing behavior, so existing integrations need no changes:

| Value | Animation |
|-------|-----------|
| `.default` | The SDK's standard transition — identical to previous releases |
| `.fade` | A 0.35&nbsp;s cross-fade, on open and close |

```swift
rolla.show(from: self, transition: .fade)
```

## Host-Driven Navigation

### openScreen

```swift
func openScreen(_ screen: RollaScreen, from viewController: UIViewController, transition: RollaTransition = .default, completion: @escaping (RollaOpenScreenStatus) -> Void)
```

Opens the SDK UI directly on a specific screen. If the SDK UI is hidden, the call presents it, animating in with `transition`. If the SDK UI is already visible, it just switches to the requested screen. The opened screen becomes the **root of the SDK UI**, so back returns the user straight to your app — never to an SDK Home screen the user did not visit. Each subsequent call replaces the root with the new screen.

When the SDK UI is not showing, what happens next depends on the engine:

- **Warm engine**: the SDK stays hidden while it navigates, and is presented only if the request resolves as `.opened`. Every other status leaves the SDK hidden and tells you why it was not presented. The engine is warm after a prior `show(from:)`, a `warmUpEngine()`, or any headless call.
- **Cold engine**: it must present before it can navigate, so the SDK opens behind its loader and resolves the request while starting up. A failure such as `.screenDisabled` therefore leaves the SDK on the Home screen, and the status tells you why the requested screen could not be presented.

To avoid the cold start entirely, call `warmUpEngine()` before the first `openScreen` — typically right after login.

```swift
rolla.openScreen(.insights, from: self, transition: .fade) { status in
    if status != .opened { print("Not opened: \(status)") }
}
```

### Detail pages

```swift
func openActivityReview(activityId: String, from viewController: UIViewController, transition: RollaTransition = .default, completion: @escaping (RollaOpenScreenStatus) -> Void)
func openMetricDetail(_ metric: RollaMetric, range: RollaDetailRange = .day, from viewController: UIViewController, transition: RollaTransition = .default, completion: @escaping (RollaOpenScreenStatus) -> Void)
func openScoreDetail(_ score: RollaScore, range: RollaDetailRange = .day, from viewController: UIViewController, transition: RollaTransition = .default, completion: @escaping (RollaOpenScreenStatus) -> Void)
```

Open a workout's review, a health metric's detail page or a score's detail page directly. They work as `openScreen` does: the page becomes the root of the SDK UI, so back returns the user straight to your app, and they resolve to the same `RollaOpenScreenStatus`; a newer request through any of the four calls supersedes an older one. `openActivityReview` takes the workout's backend id as the Rolla API returns it. The SDK looks for the workout on the device first, then asks the backend; a workout that is not the user's, does not exist, or cannot be loaded (offline and not on the device) resolves ``.notFound`` and opens nothing. Deleting the workout from a review opened this way closes the SDK UI and returns to your app.

| Type | Values |
|------|--------|
| `RollaMetric` | `.steps`, `.activeCalories`, `.activePoints`, `.moveHours`, `.sleep`, `.restingHeartRate`, `.hrv` |
| `RollaScore` | `.health`, `.activity`, `.readiness`, and the sub-scores `.steps`, `.moveHours`, `.activePoints`, `.sleep`, `.restingHeartRate`, `.hrv` |
| `RollaDetailRange` | `.day` (default, today), `.sevenDays`, `.thirtyDays`, `.year` (each counting today). The user can switch the period on the page |

```swift
rolla.openActivityReview(activityId: workout.id, from: self) { status in
    if status == .notFound { showWorkoutUnavailable() }
}
rolla.openMetricDetail(.sleep, range: .sevenDays, from: self) { _ in }
```

Later versions may add cases to these enums, so end a `switch` over them with `@unknown default`.

### RollaScreen

The screens your app can open directly — a deliberate whitelist:

| Value | Opens |
|-------|-------|
| `.activities` | The Activities tab — the dashboard of the user's workouts (Active Points, weekly progress, training, recent activities, records), opened as the SDK root |
| `.activityHistory` | The activity history list |
| `.goals` | The goals editor |
| `.home` | The SDK Home screen — restores Home as the root |
| `.insights` | The insights feed — requires the insights module to be enabled (see [RollaDisabledModule](05-configuration.md#rolladisabledmodule)) |
| `.nutrition` | The Nutrition screen, opened as the SDK root — requires the nutrition module to be enabled (see [RollaDisabledModule](05-configuration.md#rolladisabledmodule)) |
| `.resume` | No navigation at all: the SDK exactly as the user left it — the last opened screen while the engine stays alive, or Home on a fresh engine. Always resolves as `.opened` |

**New value in 0.2.2.** `RollaScreen` gains `.activities`. A `switch` that covers every case needs one for it. Later versions may add cases to `RollaScreen`, so end a `switch` over it with `@unknown default`.

### RollaOpenScreenStatus

Every outcome is a typed status — the call never fails silently:

| Status | Meaning |
|--------|---------|
| `.opened` | The SDK UI is on the requested screen |
| `.screenDisabled` | The screen's module is in `disabledModules` (e.g. `.insights` or `.nutrition` with its module disabled) — nothing was opened |
| `.blockedByGate` | A mandatory startup step (onboarding, consent, permissions, data-source connection) or the access lock screen is in front of the user. If the engine is cold, the SDK opens on that screen; if it is warm and the SDK is hidden, it stays hidden |
| `.uiUnavailable` | The SDK UI could not be shown — the `from` view controller is not attached to a window, or the SDK never became ready to navigate |
| `.superseded` | A newer `openScreen` request replaced this one while waiting for the UI — only the latest request is honored |
| `.notFound` | [`openActivityReview`](#detail-pages) only: the workout is not the user's or could not be loaded — nothing was opened |
| `.notInitialized` / `.unknownError` | Internal problems; neither is an expected runtime condition |

**New value in 0.2.2.** `RollaOpenScreenStatus` gains `.notFound`. A `switch` that covers every case needs one for it.

Presentation failures additionally fire `rollaDidFailWithError(_:error:)` exactly as a failed `show(from:)` would — the completion status is additive, not a replacement for the delegate.

### notificationTarget

```swift
static func notificationTarget(userInfo: [AnyHashable: Any]) -> RollaNotificationTarget?
static func notificationTarget(response: UNNotificationResponse) -> RollaNotificationTarget?
```

Every notification the SDK posts carries a payload that names its destination. The SDK never claims your app's `UNUserNotificationCenter` delegate — your app owns it and receives every tap through it, including the SDK's, and the same delegate is what lets a Rolla notification that arrives while your app is frontmost show as a banner (see `willPresent` below). `notificationTarget` reads the payload: `nil` means the notification is not Rolla's; otherwise you get a typed destination to act on — typically by calling [`openScreen`](#openscreen). The payload itself is `userInfo["payload"]` on the notification content, if you ever need it.

These are the notifications the SDK posts on iOS and where a tap leads (English copy shown; the SDK localizes the text):

| Notification | When the SDK posts it | Tap resolves to |
|--------------|-----------------------|-----------------|
| **Background tracking disabled** | The SDK UI leaves the foreground mid-workout — the app goes to the background, or your own screen covers it — and *Always* location is missing | `.appSettings` — the fix is a permission, so the OS app-settings page is the destination |
| **Stay on track** (inactivity reminder) | Two calendar days after the SDK was last opened, at 10:00 — every open of the SDK re-arms it | `.screen(.insights)`, or `.screen(.home)` when the insights module was disabled at the time the reminder was scheduled |
| **Battery low** (band battery warning) | At most once a day, when a battery reading before 18:00 shows the band at 20% or heading there before midnight — right away if it is already there, otherwise at 18:00 | `.screen(.home)` |

All of them resolve through the same call, so your code never needs to tell them apart — pass whatever screen you receive straight to `openScreen`, or handle the tap however suits your app best. The destination is our recommendation, not an obligation.

Two rules shape the handler. Assign the delegate inside `application(_:didFinishLaunchingWithOptions:)` and not later: when a tap cold-launches your app, iOS delivers `didReceive` right after launch, and only to a delegate that is already in place. And do not present the SDK from the delegate itself: the inactivity reminder fires days after the last open, so its tap usually cold-launches the app — before your `Rolla` session and your UI exist. Keep the screen aside and let the view controller that owns your `Rolla` instance open it once it is on screen.

```swift
// AppDelegate.swift — UIKit lifecycle. SwiftUI lifecycle: drop @main here and expose the class via @UIApplicationDelegateAdaptor.
@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    /// A tapped Rolla screen waiting for the view controller that owns your Rolla instance.
    static var pendingRollaScreen: RollaScreen?
    /// That view controller while it is alive — it registers itself in viewDidLoad (below).
    static weak var rollaHost: YourViewController?

    func application(_ application: UIApplication,
                     didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        UNUserNotificationCenter.current().delegate = self
        return true
    }
}

extension AppDelegate: UNUserNotificationCenterDelegate {

    // Foreground arrivals: while your app is frontmost iOS shows nothing unless you say so here.
    // Rolla's permission warning can arrive while iOS still counts your app as foreground, so show
    // Rolla's as banners — and keep deciding for your own notifications exactly as you do today.
    func userNotificationCenter(_ center: UNUserNotificationCenter,
                                willPresent notification: UNNotification,
                                withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void) {
        if Rolla.notificationTarget(userInfo: notification.request.content.userInfo) != nil {
            completionHandler([.banner, .list, .sound])
        } else {
            completionHandler([]) // Your own notifications: your existing decision goes here.
        }
    }

    func userNotificationCenter(_ center: UNUserNotificationCenter,
                                didReceive response: UNNotificationResponse,
                                withCompletionHandler completionHandler: @escaping () -> Void) {
        defer { completionHandler() }
        guard let target = Rolla.notificationTarget(response: response) else { return }
        switch target {
        case .appSettings:
            if let url = URL(string: UIApplication.openSettingsURLString) { UIApplication.shared.open(url) }
        case .screen(let screen):
            // Never present from here. Stash the screen; the owning view controller routes it now
            // if it is already up, otherwise from its viewDidAppear.
            Self.pendingRollaScreen = screen
            Self.rollaHost?.routePendingRollaScreen()
        @unknown default:
            break // A destination newer than this app — a plain launch is the right fallback.
        }
    }
}

// In the view controller that owns your Rolla instance:
override func viewDidLoad() {
    super.viewDidLoad()
    AppDelegate.rollaHost = self
}

override func viewDidAppear(_ animated: Bool) {
    super.viewDidAppear(animated)
    routePendingRollaScreen()
}

func routePendingRollaScreen() {
    // Needs a session (rolla is nil until the user is signed in) and a place to present from: the SDK UI
    // already up (its full-screen presentation takes this view out of the window), or this view in a window.
    guard let screen = AppDelegate.pendingRollaScreen, let rolla,
          rolla.isPresenting || viewIfLoaded?.window != nil else { return }
    AppDelegate.pendingRollaScreen = nil
    rolla.openScreen(screen, from: self) { status in
        if status != .opened { print("Not opened: \(status)") }
    }
}
```

Present from the view controller that is actually on screen — the one you would pass to `show(from:)`, never a root that is busy presenting something else. `RollaNotificationTarget` is built with library evolution enabled, so an exhaustive `switch` over it warns unless it ends in `@unknown default`.

### RollaNotificationTarget

Where a recognized tap should lead:

| Target | Meaning |
|--------|---------|
| `.appSettings` | Take the user to the OS app-settings page (`UIApplication.openSettingsURLString`) — carried by the background-location warning, see the table above |
| `.screen(RollaScreen)` | Open the [`RollaScreen`](#rollascreen) it carries via `openScreen` — the table above lists which notification leads where |

## RollaDelegate Protocol

All eighteen methods have default empty implementations — implement only the ones you need, and existing integrations compile unchanged when new methods are added. The protocol has two halves:

- **Presentation & token callbacks** (below) — the SDK needs your app to react: dismissal, errors, token exchange.
- **[Host events](#host-events)** — the SDK tells your app what happened inside it: syncs, activities, band, profile. Purely observational.

### Presentation & Token Callbacks

| Callback | Method | Called when |
|----------|--------|-------------|
| SDK&nbsp;closed | `rollaDidClose(_:reason:)` | The SDK UI was dismissed — see [RollaCloseReason](#rollaclosereason) |
| Error&nbsp;occurred | `rollaDidFailWithError(_:error:)` | An error occurred — see [RollaError](#rollaerror) |
| Token&nbsp;refreshed | `rollaDidRefreshToken(_:token:refreshToken:expiresIn:)` | The SDK refreshed tokens internally — store them for future use |
| Token&nbsp;refresh&nbsp;needed | `rollaDidRequestTokenRefresh(_:)` | The SDK could not refresh the token — obtain fresh tokens from the Rolla auth API and call `updateToken` (see [Token Management](07-token-management.md)) |

## Host Events

Fourteen delegate methods push SDK events to your app, so you never have to poll. Two rules apply to all of them:

- **Engine-scoped, engine-lifetime delivery, presenter-first.** Events are armed by any of `show(from:)`, `openScreen`, `warmUpEngine()`, or any headless call, and keep flowing after the SDK UI closes — an upload that completes moments after dismissal still reports. While the SDK UI is presented (or being opened) they stay with the `Rolla` instance that presented it: a headless call from another instance in that time does not take them over, so a throwaway instance without a delegate cannot swallow the open UI's events (if that open never presents, the turned-away caller takes them when it ends). With nothing presented, the instance that most recently called the SDK receives them. Delivery stops only at `destroyEngine()`. Nothing fires while the engine is cold, and nothing is delivered retroactively.
- **Main thread.** Like all SDK callbacks, events arrive on the main thread.

### Sync Events

| Event | Method | Fires when |
|-------|--------|-----------|
| Headless&nbsp;sync&nbsp;completed | `rollaDidCompleteHealthDataSync(_:result:)` | A headless [`syncHealthData`](#synchealthdata) reaches a terminal outcome — with the same `RollaSyncResult` the completion handler receives. Also fires for each [background Apple Health sync](06-apple-health.md#background-sync) |
| UI&nbsp;sync&nbsp;completed | `rollaDidCompleteUISync(_:result:)` | A sync completes inside the SDK UI (auto-sync on open, return from background, manual refresh) |

**`syncedData` on UI syncs.** On a successful or partial band / Apple Health / Health Connect UI sync, `RollaSyncResult.syncedData` carries the same per-stream summary as the headless result (samples never included). It is `nil` when there is nothing attributable to report — failures, Garmin/Oura content-only refreshes, syncs that recorded nothing, or overlapping syncs — never wrong or double-reported data.

**Outcomes on UI syncs.** `outcome` and `streamResults` follow the same rules as the headless result, so a UI sync where a stream failed reports `partial` when new data still reached the server and `failure` when none did, even while the SDK UI itself shows the sync as complete.

### Activity Events

| Event | Method | Fires when |
|-------|--------|-----------|
| Activity&nbsp;started | `rollaDidStartActivity(_:activity:)` | A live tracking session starts — `RollaStartedActivity.origin` distinguishes a fresh start from a crash-recovery resume |
| Activity&nbsp;completed | `rollaDidCompleteActivity(_:activity:)` | An activity reaches a lifecycle phase: `finished` (saved in-SDK), then `uploaded` or `uploadFailed` |
| Activity&nbsp;removed | `rollaDidRemoveActivity(_:activity:)` | An activity's record is removed without a kept result — `reason` is `canceled` (the user discarded it: the incomplete-activity dialog when stopping, or the crash-recovery prompt; also a session that recorded no data) or `deleted` (user deleted it, backend-confirmed) |

An activity's `type` is `walk`, `run`, `cycling`, `cardio` or `other`: golf reports `walk`, and kayaking, skiing, snowboarding, horseback riding, roller skating and wheelchair workouts report `other` in `type` and `category`, where earlier versions reported `cycling`.

**Lifecycle guarantees.** Every started activity terminates in a `finished` completion or a removal — possibly in a *different app session* if the app dies in between (crash recovery resolves on the next launch, re-firing `rollaDidStartActivity` with origin `crashRecovery`). Two exceptions are cleaned up silently, without an event: a session abandoned mid-tracking for over a day, and an interrupted session neither resumed nor discarded before the user starts their next activity. Dedupe on `activityId`, and treat `(activityId, phase)` as the idempotency key for completions — `uploaded`/`uploadFailed` can re-fire across retries. Manually logged activities enter the lifecycle at `finished` (no started event); pause/resume inside a session fires nothing.

### Band Events

| Event | Method | Fires when |
|-------|--------|-----------|
| Band&nbsp;paired | `rollaDidPairBand(_:band:)` | The user pairs a band inside the SDK UI |
| Band&nbsp;unpaired | `rollaDidUnpairBand(_:band:)` | The user unpairs the band inside the SDK UI (backend-confirmed) |
| Band&nbsp;connected | `rollaDidConnectBand(_:band:)` | The paired band establishes a live BLE link |
| Band&nbsp;disconnected | `rollaDidDisconnectBand(_:band:)` | The paired band loses its live BLE link (debounced a few seconds) |

**Link events are not a proximity signal.** `rollaDidConnectBand`/`rollaDidDisconnectBand` report genuine BLE link transitions of the user's own band only: connect fires immediately, disconnect only after the BLE supervision timeout plus a ~3-second debounce (a drop with an immediate reconnect reports nothing). They are orthogonal to paired/unpaired — an unpair or logout drops the physical link too, so a disconnect legitimately accompanies those. Use [`getPairedBandInfo`](#getpairedbandinfo) for the pairing state.

### Profile & Settings Events

| Event | Method | Fires when |
|-------|--------|-----------|
| Primary&nbsp;source&nbsp;changed | `rollaDidChangePrimarySource(_:change:)` | The user's primary data source changes |
| Goals&nbsp;changed | `rollaDidChangeGoals(_:change:)` | The user saves goal changes inside the SDK UI (backend-confirmed) — one call per save |
| Profile&nbsp;updated | `rollaDidUpdateProfile(_:update:)` | The user updates profile data inside the SDK UI — carries only the changed fields |

### Data Source Events

| Event | Method | Fires when |
|-------|--------|-----------|
| Connect&nbsp;finished | `rollaDidFinishConnectingDataSource(_:result:)` | A [`connectDataSource`](#data-sources) call finishes — with the same `RollaConnectResult` its completion receives — or the SDK finishes at start a Garmin / Oura connect whose app was terminated during the sign-in (see [How connections behave](#how-connections-behave)). Connects made in the SDK UI do not fire it |
| Historical&nbsp;import&nbsp;progress | `rollaDidUpdateHistoricalImport(_:progress:)` | Every step of a historical import, whether your app or the SDK's own offer started it — see [Historical import](#historical-import) |

## Headless Methods

Four methods run **headlessly** — no SDK UI needs to be opened. Each starts the engine automatically on first use. Because there is no UI to prompt from, **your app owns OS permissions**: when one is missing, the methods fail fast with a typed reason instead of prompting. From 0.2.4 `syncHealthData` can ask for it itself: see [Asking for a missing permission](#asking-for-a-missing-permission).

### warmUpEngine

```swift
func warmUpEngine(completion: ((Result<Void, RollaError>) -> Void)? = nil)
```

Starts and configures the engine ahead of time so the headless calls — and the first `show(from:)` — have zero start-up latency. Optional: the methods below warm the engine themselves if needed; this only moves the one-time cost to a moment you control (a common pattern is right after login). Safe to call repeatedly — a repeat call for the same user is a no-op that preserves the session. See [Engine Lifecycle](08-engine-lifecycle.md#warming-up-the-engine).

### syncHealthData

```swift
func syncHealthData(includeSamples: Bool = false, requestPermissions: Bool = false, completion: @escaping (Result<RollaSyncResult, RollaError>) -> Void)
```

Runs a full sync of the user's primary data source (band over BLE, or Apple Health) and resolves to a typed `RollaSyncResult` — the call never throws, and the same result is also delivered to `rollaDidCompleteHealthDataSync(_:result:)`:

| Field | Meaning |
|-------|---------|
| `outcome` | `success`, `partial` (at least one stream failed, but new data still reached the server — see `streamResults`), `skipped` (expectedly did nothing — see `skipReason`), or `failure` (see `error` — also when streams failed and no new data reached the server) |
| `didRun` | Whether the sync ran — `true` on `success` and `partial` |
| `hasNewData` | Whether anything new was uploaded (`success`; always `true` on `partial`) |
| `source` | `band`, `appleHealth`, `healthConnect`, `garmin`, `oura` |
| `startedAt` / `lastSyncAt` | When the sync started / completed on the device — together they give the sync duration. `startedAt` is `nil` for `skipped` (nothing ran) and on overlapping syncs; `lastSyncAt` is present only on `success` and `partial` |
| `skipReason` | `noBandPaired` (no band on the account), `bandNotConnected` (a band is paired but couldn't be reached right now), `alreadyInProgress`, `serverSideSource` (Garmin/Oura sync server-side), `bluetoothPermissionRequired`, `bluetoothUnavailable`, `appleHealthPermissionRequired`, `healthConnectPermissionRequired`, `notInitialized`, `offline`, `accessRequired` (the user is locked out by access codes, an optional per-partner backend setting; your app never receives this value unless you asked Rolla to enable access codes for your users, so adding an empty `case` to an exhaustive `switch` or `when` statement is enough) |
| `error` | Set on `failure` and `partial`. When streams failed, it is the first failed stream's error; each failed stream's own error is in `streamResults` |
| `syncedData` | Per-stream summary of what was uploaded; pass `includeSamples: true` to also receive raw sample arrays. `nil` on `skipped` and `failure`, so a band sync where every stream failed reports no battery level — use [`getBandBatteryLevel`](#getbandbatterylevel) |
| `streamResults` | One `RollaSyncStreamResult` per stream the sync attempted, in upload order. `stream`: `heartRate`, `hrv`, `steps`, `sleep`, then `weight`, `bloodPressure`, `workouts` for Apple Health. `status`: `uploaded` (new data reached the server), `noNewData` (nothing new to upload), `failed` (reading or uploading failed), `permissionRequired` (needs a permission your app has not granted). `error`, on `failed` and `permissionRequired`, says what failed or which permission is missing. Empty when no stream ran — `skipped`, a failure before any stream started, Garmin/Oura refreshes |

#### Asking for a missing permission

By default a sync only checks permissions: with Apple Health as the primary source and its read access never asked for, it ends as `skipped` with `appleHealthPermissionRequired`. With `requestPermissions: true` the SDK presents Apple's Health access sheet first and syncs once the member answers. Apple shows that sheet once per set of data types, and hides whether the member allowed reading, so a member who turned everything off gets a sync with no new data, not a skip.

```swift
// From a screen the member is looking at.
rolla.syncHealthData(requestPermissions: true) { result in /* ... */ }
```

Leave it off for a sync started in the background: the sheet cannot be presented there. The Bluetooth prompt for a Rolla band is not part of this; iOS shows it when the SDK is initialized. Available from 0.2.4.

**Reading `streamResults`.** A `permissionRequired` stream does not change the outcome: a sync whose other streams uploaded or had no new data is still `success`. The SDK cannot prompt during a sync, so request the permission from your app and the stream syncs from then on. HealthKit hides read denials, so a type whose read access is withheld reports `noNewData`, not `permissionRequired`. A `failed` stream is retried on every sync — one that fails for the same reason each time stays `failed` until the cause is fixed — and can still have uploaded part of its data: workouts upload one at a time, and the accepted part is in `syncedData`. `error` is diagnostic text, not stable — don't parse it. Later versions may add cases to `RollaSyncStream` and `RollaSyncStreamStatus`, so end a `switch` over them with `@unknown default`.

```swift
rolla.syncHealthData { result in
    guard case .success(let sync) = result else { return }
    if sync.didRun { print("Synced, new data: \(sync.hasNewData)") } // success or partial
    for entry in sync.streamResults where entry.status == .failed {
        print("\(entry.stream) failed: \(entry.error ?? "")")
    }
}
```

#### Sleep samples

With `includeSamples: true`, `syncedData.samples.sleep` holds one `RollaSyncedSleepSample` per sleep block: `startTime` and `endTime` are epoch milliseconds, and `stage` is one of `awake`, `light`, `deep`, `rem` or `sleeping`. `sleeping`, new in 0.2.3, is sleep the source recorded without stages. `stage` is a `String`, so treat a value you do not know like `sleeping`.

#### Apple Health in the background

From 0.2.4, with the HealthKit Background Delivery entitlement, the latest `Rolla` instance runs this same sync whenever iOS wakes your app for new Apple Health data, and reports it through `rollaDidCompleteHealthDataSync(_:result:)`. There is nothing to call, but the signed-in user's instance must exist when the wake arrives: create it in `application(_:didFinishLaunchingWithOptions:)` and keep a strong reference to it. See [Apple Health → Background Sync](06-apple-health.md#background-sync).

### getBandBatteryLevel

```swift
func getBandBatteryLevel(completion: @escaping (Result<RollaBatteryResult, RollaError>) -> Void)
```

A **live BLE read** from the paired Rolla band — the band must be reachable. Resolves to a typed `RollaBatteryResult`: a percentage when `status` is `available`, otherwise a documented reason (`noBandPaired`, `bandNotConnected` — a band is paired but couldn't be reached, `notRollaDevice` — reserved for forward compatibility, not currently returned, `bluetoothUnavailable`, `bluetoothPermissionRequired`, `unknownError`). Never a stale value reported as live.

### getPairedBandInfo

```swift
func getPairedBandInfo(completion: @escaping (Result<RollaPairedBandResult, RollaError>) -> Void)
```

Answers "does this account currently have a Rolla band?" with **zero Bluetooth** — no scan, no connect, no BLE permission; works with Bluetooth off. Resolves to a typed `RollaPairedBandResult`:

| Status | Meaning |
|--------|---------|
| `bandPaired` | A band is paired — `band` carries its MAC address (always present) plus the last cached battery/firmware/serial, each possibly nil if the SDK hasn't read the band recently |
| `noBandPaired` | The user's profile confirms no band is paired |
| `unknown` | Could not be determined (offline with no local record) — reported instead of guessing |

The lookup is network-first: the profile is the authoritative pairing record, so a band unpaired remotely from another device is reported correctly. This is a pairing-state query, not a link-state one — live connect/disconnect transitions arrive via `rollaDidConnectBand`/`rollaDidDisconnectBand`.

```swift
rolla.getPairedBandInfo { result in
    if case .success(let info) = result, info.isPaired {
        print("Band: \(info.band!.macAddress)")
    }
}
```

## Data Sources

Build your own screens for connecting Garmin, Oura and Apple Health, and for the historical import offer and its progress, while the SDK does the work: the provider's sign-in or the HealthKit permission sheet, registering the connection, and reading and uploading the history. Set [`showDataSourceScreens: false`](05-configuration.md#data-source-screens) so the SDK UI does not offer its own.

> **The Rolla device is not supported in a custom data sources UI.** Your screens connect Garmin, Oura and Apple Health only. A call with `.band` answers `.unsupportedSource`, and the device is not in `sources`. Pairing, device status and unpairing stay in the SDK UI.

All six methods run headless (the engine starts on first use, no UI is shown) and deliver on the main thread. A refusal is a `.success` carrying a typed [`RollaDataSourceError`](#rolladatasourceerror), so you can word each case your own way. `.failure(RollaError)` means the call got no typed answer: the engine did not start or could not be configured (`.engineFailedToStart`, `.initializationFailed`), the SDK raised an error (`.flutterError`), or its answer could not be read (`.flutterError` with the code `INVALID_RESPONSE`). See [RollaError](#rollaerror).

| Method | Description |
|--------|-------------|
| `getDataSources(completion:)` | Each source's connection, which one is primary, and its historical import state — a `RollaDataSourcesStatus` |
| `connectDataSource(_:setAsPrimary:completion:)` | Connect a source — a `RollaConnectResult`. `setAsPrimary` defaults to `true` |
| `disconnectDataSource(_:completion:)` | Disconnect a source; when it was primary, the next connected source becomes primary (see [How connections behave](#how-connections-behave)) — a `RollaDataSourceActionResult` |
| `setPrimaryDataSource(_:completion:)` | Make a connected source the primary one — a `RollaDataSourceActionResult` |
| `startHistoricalImport(_:completion:)` | Start the import offered for a connected source, after the user accepts your offer, or run a failed import again — the terminal `RollaHistoricalImportProgress` |
| `skipHistoricalImport(_:completion:)` | Decline the offer, or a failed import offered again — a `RollaDataSourceActionResult`. A skipped import can be offered again |

### Before you start

- **Apple Health:** the `NSHealthShareUsageDescription` key and the HealthKit capability — see [Apple Health Permissions](03-permissions-and-entitlements.md#apple-health-permissions) and [HealthKit](03-permissions-and-entitlements.md#healthkit-required-for-apple-health).
- **Garmin and Oura:** set [`oauthCallbackScheme`](05-configuration.md#rollaconfiguration) to the `app_scheme` Rolla configures for your partner account, so the sign-in runs in an in-app session and returns by itself. iOS needs no URL scheme registration in `Info.plist`.
- **Delegate:** set `rolla.delegate` before the first call that starts the SDK (`warmUpEngine`, `show`, a headless or data-source method), so [`rollaDidFinishConnectingDataSource`](#data-source-events) can receive a connect the SDK finishes at start (see below).

### The flow

1. Read `getDataSources` and show each source whose `isAvailable` is `true` (supported on this platform and not in `disabledDataSources`).
2. On tap, call `connectDataSource`. For Garmin and Oura the sign-in runs in an in-app session when [`oauthCallbackScheme`](05-configuration.md#rollaconfiguration) is set; without it the sign-in opens in the browser, the result is `openedInBrowser`, and the connection completes there, so read `getDataSources` again when your app returns to the foreground.
3. Read `getDataSources` again. A source whose `historicalImport?.canStart` is `true` can be offered an import: show your offer, then call `startHistoricalImport` or `skipHistoricalImport`. When its `state` is `failed`, the last import stopped with an error, so word the offer as a retry. The SDK never starts an import on its own.
4. Follow the import on [`rollaDidUpdateHistoricalImport`](#data-source-events).

```swift
rolla.connectDataSource(.garmin) { result in
    guard case .success(let connect) = result else { return }
    switch connect.outcome {
    case .connected:
        rolla.getDataSources { status in
            if case .success(let status) = status, status[.garmin]?.historicalImport?.canStart == true {
                showImportOffer(for: .garmin) // your screen; calls startHistoricalImport on accept
            }
        }
    case .failed:
        showError(connect.error) // e.g. .network, .providerError
    default:
        break
    }
}
```

### How connections behave

- **A sign-in the system interrupted.** If iOS terminates your app while the Garmin or Oura sign-in is open, the `connectDataSource` completion never comes. The next time the SDK starts for the same user, within an hour, it finishes that connect: `connected` when Rolla's backend has the source (made primary if the call asked for it), otherwise `cancelled`. The result goes to `rollaDidFinishConnectingDataSource` only, once.
- **Apple Health permissions.** HealthKit does not tell apps whether the user refused read access, so an Apple Health connect answers `connected` even when the user turned every type off; its data then does not arrive. Apple Health never answers `permissionDenied`. The user changes the access in the Health app.
- **`cancelled` comes from the Garmin and Oura sign-in only**, and from a sign-in the system interrupted (above). An Apple Health connect never answers it. If the user closes the Garmin or Oura sign-in after Rolla's backend already has the connection, the answer is `connected`.
- **`browserUnavailable` happens only without `oauthCallbackScheme`**, when no browser could open the sign-in. With the scheme set, an in-app sign-in that cannot open or complete for no reason Garmin, Oura or Rolla's backend gives answers `unknown`.
- **One connect per source at a time.** A second connect for a source whose connect is still running answers `alreadyInProgress`; different sources can connect side by side.
- **Connecting a source that is already connected** runs the sign-in or the permission sheet again.
- **`setAsPrimary` with `openedInBrowser`** is not applied: the connection completes in the browser, after the call has answered. Call `setPrimaryDataSource` once the connection shows in `getDataSources`.
- **Disconnecting the primary source.** The first other connected Garmin, Oura or Apple Health source becomes primary; a Rolla device is never made primary this way. If that step fails, the disconnect still reports success, so read `getDataSources` again after a disconnect. `primarySource` can still be `.band` for a user who paired a device in the SDK UI.
- **Disconnecting during an import.** While this app runs that source's historical import, a disconnect is refused at once with `alreadyInProgress`.
- **Disconnecting Apple Health** removes the connection at Rolla only; the HealthKit permissions stay granted. `getDataSources` shows Rolla's record of the connection, not the system permission state.
- **`disabledDataSources` blocks only connecting.** A source the user connected earlier can still be disconnected, made primary or imported.
- **The Rolla device is not in `sources`**: see the note at the top of [Data Sources](#data-sources).

### Historical import

Garmin and Oura imports run on Rolla's servers: on success `startHistoricalImport` answers `cloudStarted`, the only step these imports send, and the import's state then shows in `getDataSources`; a refusal from Rolla's backend sends `failed` instead. An Apple Health import runs on the device, **in the foreground**: keep your progress screen up and the device awake until the terminal step (the SDK keeps the screen on while the run lasts). It sends `started`, `running` steps and one terminal step to `rollaDidUpdateHistoricalImport(_:progress:)`, and the completion receives the last one:

| Phase | Meaning |
|-------|---------|
| `started` | The backend accepted the import; `from` / `to` carry the window it accepted |
| `running` | Reading and uploading; `stage` is the kind of data being read (`heartRate`, `hrv`, `steps`, `sleep`, `weight`, `bloodPressure`, `workouts`, in that order), `stageIndex` / `stageCount` its position, `fraction` the overall progress from 0 to 1 |
| `completed` | Every stage finished; `anyDataImported` says whether anything reached the server |
| `failed` | Refused by Rolla's backend or stopped; `error` says why (`importFailed` when the run stopped, with `stage` where it stopped). `anyDataImported` says whether anything reached the server; what a failed import uploaded stays |
| `skipped` | The user declined the offer (`skipHistoricalImport`, for every source) |
| `cloudStarted` | Garmin / Oura: the import runs on the server |

`historicalImport?.canStart` is `true` while an import is offered, its `state` being `eligible` (not answered yet), `skipped` (declined, and offered again) or `failed` (the last import stopped with an error), and its window `from` / `to` is known. It is also `true` while an Apple Health import is running or was interrupted (the app was closed mid-run, see below); a start then joins or continues it. Start or skip only then; otherwise both answer `importNotOffered`. For a failed import, `startHistoricalImport` runs the same window again and `skipHistoricalImport` declines it; `errorCode` stays set while the failed import is offered. The SDK's own screens offer a failed import again as a retry, from the source's Import history action, and never open that offer by themselves. A second `startHistoricalImport` while a run for the same source is going joins that run. If the app is closed mid-run, the import stays in progress on the server, `canStart` turns `true` again, and the next `startHistoricalImport` continues the same window. A refusal the SDK makes before the import reaches Rolla's backend (`notInitialized`, `unsupportedSource`, `notAvailable`, `notConnected`, `importNotOffered`, and a failed status read: `network`, `server`, `accessRequired`) completes the call only and does not reach `rollaDidUpdateHistoricalImport`. A refusal of the start request itself (by Rolla's backend, or `network` when the request cannot be sent) does reach it, as a `failed` step with its `error`, for Garmin and Oura too. A successful `skipHistoricalImport` sends a `skipped` step, for every source.

An Apple Health progress screen follows the steps on the delegate:

```swift
func rollaDidUpdateHistoricalImport(_ rolla: Rolla, progress: RollaHistoricalImportProgress) {
    guard progress.source == .appleHealth else { return }
    progressView.isHidden = progress.phase.isTerminal
    switch progress.phase {
    case .started, .running:
        progressView.setProgress(Float(progress.fraction), animated: true)
    case .completed:
        showImportDone(anyDataImported: progress.anyDataImported)
    case .failed:
        showImportRetry(progress.error) // canStart is true again: startHistoricalImport runs it again
    default:
        break
    }
}
```

### Errors each call can return

"Backend errors" are `network`, `server` and `accessRequired`.

| Call | Errors |
|------|--------|
| `getDataSources` | `notInitialized`, backend errors, `unknown` (in `RollaDataSourcesStatus.error`) |
| `connectDataSource` | `notInitialized`, `unsupportedSource`, `notAvailable`, `sourceDisabled`, `alreadyInProgress`, `providerError`, `invalidRequest`, `providerCredentialsInvalid`, `browserUnavailable`, backend errors, `unknown` |
| `disconnectDataSource` | `notInitialized`, `unsupportedSource`, `notAvailable`, `alreadyInProgress`, `notConnected`, backend errors, `unknown` |
| `setPrimaryDataSource` | `notInitialized`, `unsupportedSource`, `notAvailable`, `notConnected`, backend errors, `unknown` |
| `startHistoricalImport` | `notInitialized`, `unsupportedSource`, `notAvailable`, `notConnected`, `importNotOffered`, `importFailed`, backend errors, `unknown` |
| `skipHistoricalImport` | `notInitialized`, `unsupportedSource`, `notAvailable`, `notConnected`, `importNotOffered`, `alreadyInProgress`, backend errors, `unknown` |

`unknown` stands for a failure the SDK cannot classify, such as a refusal from Rolla's backend it has no case for. `permissionDenied` is never answered on iOS. `disabledDataSources` blocks only connecting: a source the user connected earlier can still be disconnected, made primary or imported.

### Keeping your screen current

- **Read `getDataSources`** when your screen opens, when the app returns to the foreground, and after each of your own calls. Nothing reports a disconnect, or a change made in the SDK UI or on another device.
- **`rollaDidChangePrimarySource(_:change:)`** (see [Profile & Settings Events](#profile--settings-events)) also fires for the changes your own calls make: a connect with `setAsPrimary`, `setPrimaryDataSource`, and the promotion after a disconnect.
- **`rollaDidFinishConnectingDataSource(_:result:)`** reports your own `connectDataSource` calls and a Garmin or Oura connect the SDK finished at start. Connects made in the SDK UI do not appear.
- **Garmin and Oura imports** run on Rolla's servers: follow them by reading `getDataSources` again (`queued`, `running`, `completed`, `failed`). There is no progress fraction and no completion event for them.

### Syncing and onboarding

- **`lastSyncAt`** is the last time Rolla received data from that source.
- **Garmin and Oura** send data to Rolla server to server. Apple Health is read on the device, and [`syncHealthData`](#synchealthdata) syncs the primary source only.
- **Onboarding.** With `showDataSourceScreens: false` the SDK never asks a user with no data source to pick one, so connect a source in your own onboarding. The goal selection the SDK offers after a first connect in its own screens is not shown for connects your app makes.
- **One import run.** An import the SDK's own screens started and one your app started are the same run: a start from your app joins it.
- **Signing out.** `clearSession` ends the SDK session. A later call on a `Rolla` instance starts a new session with that instance's configuration, so after your app signs a user out, create a new `Rolla` with the next user's tokens before calling again.
- **Names and logos.** The SDK has no API for source names or logos. Use your own copy and assets, and follow each provider's brand guidelines.

### Complete example

One screen built on these methods: it lists the sources, connects them, offers the import (as a retry when the last one failed), shows the Apple Health progress, makes a source primary, disconnects, and reads the state again when the app returns to the foreground. The screen's own `Rolla` instance is its delegate; with no SDK UI presented, host events go to the instance that most recently called the SDK (see [Host Events](#host-events)). In the Swift 6 language mode, declare the conformance as `@preconcurrency RollaDelegate`.

```swift
import UIKit
import RollaSDK

final class DataSourcesViewController: UITableViewController, RollaDelegate {
    private lazy var rolla: Rolla = {
        let rolla = Rolla(configuration: configuration) // showDataSourceScreens: false
        rolla.delegate = self
        return rolla
    }()
    private let configuration: RollaConfiguration
    private var sources: [RollaDataSourceInfo] = []
    private let progressView = UIProgressView(progressViewStyle: .default)

    init(configuration: RollaConfiguration) {
        self.configuration = configuration
        super.init(style: .insetGrouped)
    }
    required init?(coder: NSCoder) { fatalError("init(coder:) has not been implemented") }

    override func viewDidLoad() {
        super.viewDidLoad()
        title = "Data sources"
        progressView.isHidden = true
        tableView.tableHeaderView = progressView
        NotificationCenter.default.addObserver(self, selector: #selector(refresh),
            name: UIApplication.willEnterForegroundNotification, object: nil)
        refresh()
    }

    @objc private func refresh() {
        rolla.getDataSources { [weak self] result in
            guard let self, case .success(let status) = result else { return }
            if let error = status.error { self.show(error) }
            self.sources = status.sources
            self.tableView.reloadData()
        }
    }

    // MARK: Rows

    override func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int { sources.count }

    override func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let info = sources[indexPath.row]
        let cell = UITableViewCell(style: .subtitle, reuseIdentifier: nil)
        cell.textLabel?.text = name(info.source) + (info.isPrimary ? " (primary)" : "")
        cell.detailTextLabel?.text = info.isConnected ? "Connected" : (info.isAvailable ? "Not connected" : "Not offered")
        return cell
    }

    override func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        tableView.deselectRow(at: indexPath, animated: true)
        let info = sources[indexPath.row], source = info.source
        let sheet = UIAlertController(title: name(source), message: nil, preferredStyle: .actionSheet)
        if !info.isConnected, info.isAvailable {
            sheet.addAction(UIAlertAction(title: "Connect", style: .default) { _ in self.connect(source) })
        }
        if info.isConnected, !info.isPrimary {
            sheet.addAction(UIAlertAction(title: "Make primary", style: .default) { _ in
                self.rolla.setPrimaryDataSource(source) { self.handle($0) }
            })
        }
        if let history = info.historicalImport, history.canStart {
            let title = history.state == .failed ? "Try the history import again" : "Import history"
            sheet.addAction(UIAlertAction(title: title, style: .default) { _ in self.startImport(source) })
            sheet.addAction(UIAlertAction(title: "Not now", style: .default) { _ in
                self.rolla.skipHistoricalImport(source) { self.handle($0) }
            })
        }
        if info.isConnected {
            sheet.addAction(UIAlertAction(title: "Disconnect", style: .destructive) { _ in
                self.rolla.disconnectDataSource(source) { self.handle($0) }
            })
        }
        sheet.addAction(UIAlertAction(title: "Cancel", style: .cancel))
        sheet.popoverPresentationController?.sourceView = tableView.cellForRow(at: indexPath)
        present(sheet, animated: true)
    }

    // MARK: Calls

    private func connect(_ source: RollaDataSource) {
        rolla.connectDataSource(source) { [weak self] result in
            guard let self, case .success(let connect) = result else { return }
            // openedInBrowser finishes in the browser: refresh() runs again on return.
            if connect.outcome == .failed { self.show(connect.error ?? .unknown) }
            self.refresh() // a source whose canStart is true now offers its import in the sheet
        }
    }

    private func startImport(_ source: RollaDataSource) {
        rolla.startHistoricalImport(source) { [weak self] result in
            guard let self, case .success(let progress) = result else { return }
            if progress.phase == .failed { self.show(progress.error ?? .unknown) }
            self.refresh()
        }
    }

    private func handle(_ result: Result<RollaDataSourceActionResult, RollaError>) {
        if case .success(let action) = result, !action.succeeded { show(action.error ?? .unknown) }
        refresh()
    }

    // MARK: Delegate

    func rollaDidUpdateHistoricalImport(_ rolla: Rolla, progress: RollaHistoricalImportProgress) {
        progressView.isHidden = progress.phase.isTerminal
        progressView.setProgress(Float(progress.fraction), animated: true)
        if progress.phase.isTerminal { refresh() }
    }

    func rollaDidFinishConnectingDataSource(_ rolla: Rolla, result: RollaConnectResult) {
        refresh() // also a Garmin or Oura connect the SDK finished at start
    }

    // MARK: Copy

    private func show(_ error: RollaDataSourceError) {
        let text: String
        switch error {
        case .network: text = "Check your internet connection and try again."
        case .server: text = "Something went wrong on our side. Please try again later."
        case .providerError, .invalidRequest: text = "The sign-in did not finish. Please try again."
        case .providerCredentialsInvalid: text = "This source cannot be connected at the moment."
        case .browserUnavailable: text = "Turn on a browser and try again."
        case .alreadyInProgress: text = "This is already in progress. Please wait until it finishes."
        case .importFailed: text = "The history import stopped. What was imported is kept; you can try again."
        case .importNotOffered, .notConnected: text = "This is not available right now."
        case .accessRequired: text = "Your access is locked. Enter your access code to continue."
        case .notInitialized: text = "Please sign in again."
        default: text = "Something went wrong. Please try again."
        }
        let alert = UIAlertController(title: nil, message: text, preferredStyle: .alert)
        alert.addAction(UIAlertAction(title: "OK", style: .default))
        present(alert, animated: true)
    }

    private func name(_ source: RollaDataSource) -> String {
        switch source {
        case .garmin: return "Garmin"
        case .oura: return "Oura"
        case .appleHealth: return "Apple Health"
        default: return source.rawValue
        }
    }
}
```

### RollaDataSourcesStatus

| Field | Meaning |
|-------|---------|
| `primarySource` | The user's primary source; `.band` for a Rolla device, `nil` when there is none or the read failed |
| `sources` | One `RollaDataSourceInfo` per source you may offer or the user has connected, in the order the SDK's own picker uses. Also readable by source: `status[.oura]` |
| `error` / `message` | Set when the read failed; `sources` then shows no source as connected, and is empty for `notInitialized` |

`RollaDataSourceInfo` carries `source`, `isAvailable`, `isConnected`, `isPrimary`, `connectedAt`, `lastSyncAt` (the last time Rolla received data from that source) and `historicalImport` (`nil` when the source is not connected or no import exists). `RollaHistoricalImportInfo` carries `state` (`notOffered`, `eligible`, `queued`, `running`, `completed`, `failed`, `skipped`), the window `from` / `to`, `canStart`, and `errorCode` for a failed import.

### RollaConnectResult

| Field | Meaning |
|-------|---------|
| `source` | The source the connect was for |
| `outcome` | `connected`, `cancelled` (the user closed the Garmin or Oura sign-in, or a sign-in the system interrupted did not connect; see [How connections behave](#how-connections-behave)), `failed` (see `error`), `openedInBrowser` (no `oauthCallbackScheme`; finish in the browser) |
| `isConnected` | `true` when `outcome` is `connected` |
| `error` / `message` | Set on `failed` |
| `isPrimary` | Whether the source is now the primary one |
| `exerciseRoutePermissionMissing` | Health Connect only; always `false` on iOS |

### RollaDataSourceActionResult

The answer of `disconnectDataSource`, `setPrimaryDataSource` and `skipHistoricalImport`.

| Field | Meaning |
|-------|---------|
| `succeeded` | Whether the change was made |
| `error` | Why not, when `succeeded` is `false` |
| `message` | English diagnostic text next to `error` |

### RollaHistoricalImportProgress

One step of a historical import: the payload of `rollaDidUpdateHistoricalImport(_:progress:)`, and the terminal step `startHistoricalImport` completes with.

| Field | Meaning |
|-------|---------|
| `source` | The source being imported |
| `phase` | The step, see [Historical import](#historical-import). `phase.isTerminal` is `true` for every phase but `started` and `running`: no further step follows for this run |
| `stage` | The kind of data being read while `running`, and where a failed run stopped; `nil` otherwise |
| `stageIndex` / `stageCount` | Zero-based position of `stage` and the number of stages; on-device imports only |
| `fraction` | Overall progress from 0 to 1 |
| `from` / `to` | The window being imported |
| `anyDataImported` | Whether any data reached Rolla's backend; set on `completed` and `failed` |
| `error` / `message` | Set on `failed` |

### RollaDataSourceError

| Value | Meaning | What your app does |
|-------|---------|--------------------|
| `notInitialized` | The SDK has no session | Check the token and partner ID in your configuration and call again |
| `unsupportedSource` | The Rolla device is not supported in a custom data sources UI; pairing it stays in the SDK UI | Do not offer the device in your screens |
| `sourceDisabled` | The source is in `disabledDataSources` | Do not offer it |
| `notAvailable` | The source does not exist on this device (`.healthConnect` on iOS, or no HealthKit) | Hide the source |
| `permissionDenied` | Not answered on iOS (see [How connections behave](#how-connections-behave)) | — |
| `providerError` | Garmin or Oura refused or failed the sign-in | Let the user try again; contact Rolla if it persists |
| `invalidRequest` | The Garmin or Oura sign-in link expired or was refused before the user finished | Start the connect again |
| `providerCredentialsInvalid` | The Garmin or Oura app Rolla set up for your partner account cannot be used right now | Do not offer a retry: a retry does not help until Rolla has fixed it. Contact Rolla |
| `browserUnavailable` | Without `oauthCallbackScheme` only: no browser could open the provider's sign-in. With the scheme set, a sign-in that cannot open answers `unknown` | Ask the user to enable a browser, then try again |
| `network` | The device could not reach Rolla's backend | Ask the user to check the connection, then try again |
| `server` | Rolla's backend refused or failed the request | Try again later; contact Rolla with `message` if it persists |
| `accessRequired` | The user is locked out by access codes (only where Rolla enabled them for your users) | Open the SDK UI, where the user enters a code |
| `alreadyInProgress` | On connect: a connect for the same source is running (different sources can connect side by side). On disconnect or skip: this source's historical import is running, and the call was refused at once. `startHistoricalImport` never answers it: a second start joins the running import | Wait for the running connect or the import's terminal step, then try again |
| `notConnected` | The source is not connected | Read `getDataSources` again and update your screen |
| `importNotOffered` | No historical import is offered for this source right now: there is none, it completed, or Garmin or Oura is still running it | Read `getDataSources` again; offer the import only while `canStart` is `true` |
| `importFailed` | The on-device import stopped before it finished; what it uploaded stays | Offer to try again: `canStart` is `true` for it, and `startHistoricalImport` runs the same window again |
| `unknown` | Anything else, including values a newer SDK sends | Log `message`; let the user try again |

`message` next to an error is English diagnostic text, not copy for your users. `RollaConnectOutcome`, `RollaDataSourceError`, `RollaHistoricalImportState`, `RollaHistoricalImportPhase` and `RollaHistoricalImportStage` each have an `unknown` case for a value this version of the SDK does not know. Later versions may add cases to these enums, so end a `switch` over them with `default`.

## RollaError

```swift
public enum RollaError: Error {
    case engineFailedToStart
    case initializationFailed(String)
    case flutterError(code: String, message: String)
    case alreadyPresenting
    case invalidPresentationContext
    case underlying(Error)
    case unknown
}
```

Recommended host app actions for each case:

| Error Case | Code | Meaning | Host App Recovery |
|------------|------|---------|-------------------|
| `.engineFailedToStart` | `ENGINE_FAILED` | Flutter engine failed to start | Retry after a delay. If persistent, call `destroyEngine()` and re-initialize. Check device memory. |
| `.initializationFailed(String)` | `INIT_FAILED` | SDK init failed — detail string explains why | Check detail message. Common causes: invalid credentials, network failure, expired token. Verify config and retry. |
| `.flutterError(code:message:)` | `FLUTTER_ERROR` | Internal Flutter error | Log code and message. Retry. If persistent, `destroyEngine()` and re-init. Report to Rolla support with error code. |
| `.alreadyPresenting` | `ALREADY_PRESENTING` | `show()` called while SDK is already visible | Check `isPresenting` before calling `show()`. Call `dismiss()` first if needed. |
| `.invalidPresentationContext` | `INVALID_CONTEXT` | View controller not in window hierarchy | Ensure the view controller is visible and in the hierarchy before calling `show(from:)`. |
| `.underlying(Error)` | `UNDERLYING_ERROR` | Wraps a native error | Inspect the wrapped error. Handle based on underlying cause. |
| `.unknown` | `UNKNOWN` | Unrecognized error | Log all details. Retry. Report to Rolla support if persistent. |

## RollaCloseReason

```swift
enum RollaCloseReason {
    case flutterRequested(reason: String?)
    case hostNavigationBack
    case hostModalDismiss
    case programmatic
    case hostStackReplaced
    case unknown
}
```

When each reason is triggered:

| Close Reason | When Triggered |
|-------------|----------------|
| `.flutterRequested(reason:)` | SDK's internal UI initiated the close (e.g. user tapped close/done). Optional `reason` may provide context. |
| `.hostNavigationBack` | User pressed back gesture or navigation back. |
| `.hostModalDismiss` | User dismissed the modal via swipe-down gesture. |
| `.programmatic` | Host app called `dismiss()` programmatically. |
| `.hostStackReplaced` | Host app replaced the navigation stack while SDK was presenting. This can occur if the host app programmatically pops multiple view controllers or pushes a new root while the SDK is on screen. |
| `.unknown` | Close reason could not be determined. |

---

**Previous:** [Live Activities](09-live-activities.md) | **Next:** [Troubleshooting](11-troubleshooting.md) | **Home:** [README](README.md)
