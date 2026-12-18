# Public API Reference

The complete public API of the Rolla SDK on Android: the `Rolla` class, the host-driven navigation and notification-tap types, the `RollaListener` interface and its host events, the headless methods, the data-source methods, and the error and close-reason types. `RollaConfiguration` and its option enums are documented on the [Configuration](05-configuration.md) page.

**On this page:** [Rolla Class](#rolla-class) · [RollaTransition](#rollatransition) · [Host-Driven Navigation](#host-driven-navigation) · [RollaListener Interface](#rollalistener-interface) · [Host Events](#host-events) · [Headless Methods](#headless-methods) · [Data Sources](#data-sources) · [RollaError](#rollaerror) · [RollaCloseReason](#rollaclosereason)

## Rolla Class

One instance per configuration. Create it, assign the listener, and present:

```kotlin
val rolla = Rolla(configuration)
rolla.listener = rollaListener
rolla.show(activity)
```

### Presentation

| Method / Property | Description |
|-------------------|-------------|
| <code>Rolla(configuration:&nbsp;RollaConfiguration)</code> | Create an instance — see [Configuration](05-configuration.md) for every option |
| <code>var&nbsp;listener:&nbsp;RollaListener?</code> | Receives every callback — see [RollaListener](#rollalistener-interface) |
| <code>val&nbsp;isPresenting:&nbsp;Boolean</code> | `true` from `show()` — or an [`openScreen`](#host-driven-navigation) that presents — until the SDK UI closes |
| <code>show(activity:&nbsp;Activity,&nbsp;transition:&nbsp;RollaTransition&nbsp;=&nbsp;DEFAULT)</code> | Present the SDK UI from an Activity. `transition` selects the open/close animation — see [RollaTransition](#rollatransition) |
| <code>show(fragment:&nbsp;Fragment,&nbsp;transition:&nbsp;RollaTransition&nbsp;=&nbsp;DEFAULT)</code> | Present the SDK UI from a Fragment (`androidx.fragment.app.Fragment`) |
| <code>openScreen(activity,&nbsp;screen,&nbsp;transition,&nbsp;callback)</code> | Open the SDK UI directly on a specific screen — see [Host-Driven Navigation](#host-driven-navigation) |
| `openActivityReview`, `openMetricDetail`, `openScoreDetail` | Open a workout's review, a metric's or a score's detail page directly — see [Detail pages](#detail-pages) |
| <code>companion&nbsp;fun&nbsp;notificationTarget(intent)</code> | Resolve a tapped Rolla notification to its destination, ready for `openScreen` — see [notificationTarget](#notificationtarget) |
| `dismiss()` | Dismiss the SDK UI; the engine stays alive — see [Engine Lifecycle](07-engine-lifecycle.md) |

### Session & Tokens

| Method | Description |
|--------|-------------|
| <code>updateToken(token,&nbsp;refreshToken?,&nbsp;expiresIn?,&nbsp;callback?)</code> | Push fresh credentials to the SDK. The `callback` is optional but recommended — if omitted, the update still executes but your app receives no success/failure feedback. See [Token Management](06-token-management.md) |
| `clearSession(callback?)` | Purge all persisted session data (tokens, auth metadata) — call on logout |

### Headless & Engine

> **Headless** means callable without the SDK UI ever being opened — no `show()` needed, no screen presented. The SDK runs its engine invisibly in the background and hands your app a typed result.

| Method | Description |
|--------|-------------|
| <code>warmUpEngine(context,&nbsp;callback?)</code> | Start and configure the engine ahead of time, without any UI — see [Headless Methods](#warmupengine) |
| <code>syncHealthData(context,&nbsp;includeSamples&nbsp;=&nbsp;false,&nbsp;requestPermissions&nbsp;=&nbsp;false,&nbsp;callback)</code> | Headless sync of the user's primary data source — see [Headless Methods](#synchealthdata) |
| <code>getBandBatteryLevel(context,&nbsp;callback)</code> | Headless live battery read from the paired Rolla band — see [Headless Methods](#getbandbatterylevel) |
| <code>getPairedBandInfo(context,&nbsp;callback)</code> | Headless paired-band query, zero Bluetooth — see [Headless Methods](#getpairedbandinfo) |
| `getDataSources`, `connectDataSource`, `disconnectDataSource`, `setPrimaryDataSource`, `startHistoricalImport`, `skipHistoricalImport` | Connect data sources and run the historical import from your own screens — see [Data Sources](#data-sources) |
| <code>companion&nbsp;fun&nbsp;destroyEngine()</code> | Fully tear down the Flutter engine and free its memory — see [Engine Lifecycle](07-engine-lifecycle.md) |

## RollaTransition

The optional `transition` parameter on both `show` overloads and [`openScreen`](#openscreen) selects how the SDK UI animates in — the closing animation always mirrors the opening one. Lives in `com.rolla.sdk.wrapper.config`. Omitting it keeps the existing behavior, so existing integrations need no changes (the `show` overloads are `@JvmOverloads`, so Java callers are unaffected too):

| Value | Animation |
|-------|-----------|
| <code>RollaTransition.DEFAULT</code> | The SDK's standard transition — identical to previous releases |
| <code>RollaTransition.FADE</code> | A 350&nbsp;ms cross-fade, on open and close |

```kotlin
rolla.show(activity, RollaTransition.FADE)
```

## Host-Driven Navigation

### openScreen

```kotlin
fun openScreen(activity: Activity, screen: RollaScreen, transition: RollaTransition = RollaTransition.DEFAULT, callback: (RollaOpenScreenStatus) -> Unit)
```

Opens the SDK UI directly on a specific screen. If the SDK UI is hidden, the call presents it, animating in with `transition`. If the SDK UI is already open, it just switches to the requested screen — and a successful open brings it back to the front when your own activities cover it (as after a notification tap). The opened screen becomes the **root of the SDK UI**, so the back button returns the user straight to your app — never to an SDK Home screen the user did not visit. Each subsequent call replaces the root with the new screen.

When the SDK UI is not showing, what happens next depends on the engine:

- **Warm engine**: the SDK stays hidden while it navigates, and is presented only if the request resolves as `OPENED`. Every other status leaves the SDK hidden and tells you why it was not presented. The engine is warm after a prior `show()`, a `warmUpEngine()`, or any headless call.
- **Cold engine**: it must present before it can navigate, so the SDK opens behind its loader and resolves the request while starting up. A failure such as `SCREEN_DISABLED` therefore leaves the SDK on the Home screen, and the status tells you why the requested screen could not be presented.

To avoid the cold start entirely, call `warmUpEngine()` before the first `openScreen` — typically right after login.

```kotlin
rolla.openScreen(activity, RollaScreen.INSIGHTS, RollaTransition.FADE) { status ->
    if (status != RollaOpenScreenStatus.OPENED) Log.d("Rolla", "Not opened: $status")
}
```

### Detail pages

```kotlin
fun openActivityReview(activity: Activity, activityId: String, transition: RollaTransition = RollaTransition.DEFAULT, callback: (RollaOpenScreenStatus) -> Unit)
fun openMetricDetail(activity: Activity, metric: RollaMetric, range: RollaDetailRange = RollaDetailRange.DAY, transition: RollaTransition = RollaTransition.DEFAULT, callback: (RollaOpenScreenStatus) -> Unit)
fun openScoreDetail(activity: Activity, score: RollaScore, range: RollaDetailRange = RollaDetailRange.DAY, transition: RollaTransition = RollaTransition.DEFAULT, callback: (RollaOpenScreenStatus) -> Unit)
```

Open a workout's review, a health metric's detail page or a score's detail page directly. They work as `openScreen` does: the page becomes the root of the SDK UI, so back returns the user straight to your app, and they resolve to the same `RollaOpenScreenStatus`; a newer request through any of the four calls supersedes an older one. `openActivityReview` takes the workout's backend id as the Rolla API returns it. The SDK looks for the workout on the device first, then asks the backend; a workout that is not the user's, does not exist, or cannot be loaded (offline and not on the device) resolves ``NOT_FOUND`` and opens nothing. Deleting the workout from a review opened this way closes the SDK UI and returns to your app. The enums live in `com.rolla.sdk.wrapper.features.navigation`:

| Type | Values |
|------|--------|
| `RollaMetric` | `STEPS`, `ACTIVE_CALORIES`, `ACTIVE_POINTS`, `MOVE_HOURS`, `SLEEP`, `RESTING_HEART_RATE`, `HRV` |
| `RollaScore` | `HEALTH`, `ACTIVITY`, `READINESS`, and the sub-scores `STEPS`, `MOVE_HOURS`, `ACTIVE_POINTS`, `SLEEP`, `RESTING_HEART_RATE`, `HRV` |
| `RollaDetailRange` | `DAY` (default, today), `SEVEN_DAYS`, `THIRTY_DAYS`, `YEAR` (each counting today). The user can switch the period on the page |

```kotlin
rolla.openActivityReview(activity, workout.id) { status ->
    if (status == RollaOpenScreenStatus.NOT_FOUND) showWorkoutUnavailable()
}
rolla.openMetricDetail(activity, RollaMetric.SLEEP, RollaDetailRange.SEVEN_DAYS) { }
```

Later versions may add values to these enums, so keep an `else` branch when switching over them.

### RollaScreen

The screens your app can open directly — a deliberate whitelist. Lives in `com.rolla.sdk.wrapper.features.navigation`:

| Value | Opens |
|-------|-------|
| `ACTIVITIES` | The Activities tab — the dashboard of the user's workouts (Active Points, weekly progress, training, recent activities, records), opened as the SDK root |
| `ACTIVITY_HISTORY` | The activity history list |
| `GOALS` | The goals editor |
| `HOME` | The SDK Home screen — restores Home as the root |
| `INSIGHTS` | The insights feed — requires the insights module to be enabled (see [RollaDisabledModule](05-configuration.md#rolladisabledmodule)) |
| `NUTRITION` | The Nutrition screen, opened as the SDK root — requires the nutrition module to be enabled (see [RollaDisabledModule](05-configuration.md#rolladisabledmodule)) |
| `RESUME` | No navigation at all: the SDK exactly as the user left it — the last opened screen while the engine stays alive, or Home on a fresh engine. Always resolves as `OPENED` |

**New value in 0.2.2.** `RollaScreen` gains `ACTIVITIES`. A `when` that covers every value needs a branch for it. Later versions may add values to `RollaScreen`, so keep an `else` branch when switching over it.

### RollaOpenScreenStatus

Every outcome is a typed status — the call never fails silently. Lives in `com.rolla.sdk.wrapper.features.navigation`:

| Status | Meaning |
|--------|---------|
| `OPENED` | The SDK UI is on the requested screen |
| `SCREEN_DISABLED` | The screen's module is in `disabledModules` (e.g. `INSIGHTS` or `NUTRITION` with its module disabled) — nothing was opened |
| `BLOCKED_BY_GATE` | A mandatory startup step (onboarding, consent, permissions, data-source connection) or the access lock screen is in front of the user. If the engine is cold, the SDK opens on that screen; if it is warm and the SDK is hidden, it stays hidden |
| `UI_UNAVAILABLE` | The SDK UI could not be shown — the `activity` is finishing, or the SDK never became ready to navigate |
| `SUPERSEDED` | A newer `openScreen` request replaced this one while waiting for the UI — only the latest request is honored |
| `NOT_FOUND` | [`openActivityReview`](#detail-pages) only: the workout is not the user's or could not be loaded — nothing was opened |
| `NOT_INITIALIZED` / `UNKNOWN_ERROR` | Internal problems; neither is an expected runtime condition |

**New value in 0.2.2.** `RollaOpenScreenStatus` gains `NOT_FOUND`. A `when` that covers every value needs a branch for it.

Presentation failures additionally fire `onRollaError(rolla, error)` exactly as a failed `show()` would — the callback status is additive, not a replacement for the listener.

### notificationTarget

```kotlin
// Companion member — call as Rolla.notificationTarget(intent)
fun notificationTarget(intent: Intent): RollaNotificationTarget?
```

Every notification the SDK posts opens your **launcher activity** when tapped — the activity carrying your `MAIN`/`LAUNCHER` intent filter, whether or not it is the one you present the SDK from — and carries a payload that names its destination. The one case that never reaches you is a workout notification tapped while the SDK UI is already open: the SDK brings its own UI to the front and your activity stays out of it. `notificationTarget` reads that payload off the delivering intent. `null` means the intent is not a Rolla notification tap (a plain launch, or a notification of your own); otherwise you get a typed destination to act on, typically by calling [`openScreen`](#openscreen). The payload itself is the `payload` string extra on that intent, if you ever need it.

These are the notifications the SDK posts and where a tap leads (English copy shown; the reminders and the warning follow the SDK language):

| Notification | When the SDK posts it | Tap resolves to |
|--------------|-----------------------|-----------------|
| **Background tracking disabled** | The SDK UI leaves the foreground mid-workout — the app goes to the background, or one of your screens covers it — and *Always* location is missing; on Android 12+ only during a GPS workout | `AppSettings` — the fix is a permission, so the OS app-settings page is the destination |
| **Stay on track** (inactivity reminder) | Two calendar days after the SDK was last opened, at 10:00 — every open of the SDK re-arms it | `Screen(INSIGHTS)`, or `Screen(HOME)` when the insights module was disabled at the time the reminder was scheduled |
| **Battery low** (band battery warning) | At most once a day, when a battery reading before 18:00 shows the band at 20% or heading there before midnight — right away if it is already there, otherwise at 18:00 | `Screen(HOME)` |
| **Workout in progress** / **Location Tracking** (the ongoing workout notifications) | For the whole of a Bluetooth or GPS workout | `Screen(RESUME)` — the live workout, exactly as the user left it. With the SDK UI already open, the tap brings it to the front by itself and your activity receives nothing |

All of them resolve through the same call, so your code never needs to tell them apart — pass whatever screen you receive straight to `openScreen`, or handle the tap however suits your app best. The destination is our recommendation, not an obligation.

A tap can reach your launcher activity in two places, so handle both: `onCreate` (a new instance) and `onNewIntent` (the instance already on screen). In `onCreate`, route only on a fresh launch — a configuration change recreates the activity with the same intent, and routing again would replay the tap.

```kotlin
/** The instance you present the SDK with — null until the user is signed in (see "Where `rolla` lives"). */
private var rolla: Rolla? = null
/** A screen tap that arrived before sign-in, for your first signed-in screen to open. */
private var pendingNotificationScreen: RollaScreen? = null

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    // Fresh launch only — a configuration change recreates the activity with the same intent.
    // A fresh instance that is not the root of its task was stacked by the tap on top of your
    // already-running app: it finishes itself once the tap is routed (see below).
    if (savedInstanceState == null) handleNotificationTap(intent, tapCreatedThisInstance = !isTaskRoot)
    setContentView(R.layout.activity_main) // build your UI as usual
}

override fun onNewIntent(intent: Intent) {
    super.onNewIntent(intent)
    // Delivered to the instance the user is already looking at — never finish that one.
    handleNotificationTap(intent, tapCreatedThisInstance = false)
}

private fun handleNotificationTap(intent: Intent, tapCreatedThisInstance: Boolean) {
    when (val target = Rolla.notificationTarget(intent)) {
        null -> return // A plain launch, or a notification of your own.
        is RollaNotificationTarget.AppSettings -> {
            startActivity(Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS, Uri.fromParts("package", packageName, null)))
            if (tapCreatedThisInstance) finish()
        }
        is RollaNotificationTarget.Screen -> {
            // Needs a Rolla instance — null until the user is signed in.
            val rolla = this.rolla ?: run {
                pendingNotificationScreen = target.screen // open it from your first signed-in screen
                return
            }
            rolla.openScreen(this, target.screen) { status ->
                if (status != RollaOpenScreenStatus.OPENED) Log.d("Rolla", "Not opened: $status")
                // Only from inside this callback, and only once the SDK UI is actually on screen.
                if (tapCreatedThisInstance && rolla.isPresenting) finish()
            }
        }
    }
}
```

**Which callback runs** depends on your launcher activity's `launchMode`. No manifest change is needed; the mode only decides where the tap lands:

- `singleTop`, with your launcher already the top activity: the tap comes through `onNewIntent` on the live instance.
- Otherwise — a `standard` launcher, or a `singleTop` one with the SDK UI or another of your activities on top: Android stacks a new instance on the task and the tap comes through its `onCreate`.
- Avoid `singleTask` and `singleInstance`: a `singleTask` launcher takes a reminder or warning tap by destroying every activity above it, an open SDK UI included (the workout notifications are spared — with the SDK UI open they bring it to the front without going through your activity), and a `singleInstance` launcher lives alone in its task, so the tap brings that task forward and leaves the SDK UI behind.

`notificationTarget` also returns `null` for the copy of a tap intent that Android re-delivers when the user relaunches the app from Recents, so an old tap never replays.

**Why the `finish()`.** A tap on a running app usually stacks a *new* launcher instance over whatever the user had open. That instance only exists to route the tap; left alive, it is a stale copy of your launch screen the user comes back to after Settings or the SDK. So it finishes itself once its job is done, with `isPresenting` as the test: it is `true` whenever the SDK UI ended up on screen — the requested screen opened, the SDK was already open underneath the tap, or a cold engine presented Home while resolving a request that then failed. If the SDK stayed hidden (a warm engine's non-`OPENED` status, or a launch failure), the instance stays as the screen the user sees. Decide `tapCreatedThisInstance` in `onCreate` only: a fresh instance that is not the task root was stacked over a running app, while a cold start *is* the root and stays. Never finish from `onNewIntent`, where the tap reached the user's real screen. And call `finish()` only from inside the callback — `openScreen` is asynchronous, and a finishing activity cannot present (`UI_UNAVAILABLE`).

**Where `rolla` lives.** The SDK delivers `onRollaClosed`, the error callbacks and the host events to the `Rolla` object whose call presented the UI, along with the token callbacks for as long as the UI is shown (see [Listener Callbacks](06-token-management.md#listener-callbacks)), and keeps that object alive itself — in the example, the call comes from a launcher instance that finishes moments later. So the listener must not depend on this activity: give it the application context and let it talk to your session state rather than to the activity's views, view model or `lifecycleScope`. Leave `rolla` `null` until the user is signed in: a tap that arrives earlier keeps `target.screen` aside for your first signed-in screen to open, and that activity stays up — by the time it routes, it is the screen the user is using.

Resolve the tap first thing in `onCreate` and build your UI as usual. `openScreen` does the rest — presenting the SDK, navigating it in place, or bringing it back in front of your activities — so your launcher is visible only for a moment: until the SDK UI appears on a warm engine, or until the SDK's loader appears on a cold one.

### RollaNotificationTarget

Where a recognized tap should lead. Lives in `com.rolla.sdk.wrapper.features.notifications`:

| Target | Meaning |
|--------|---------|
| `AppSettings` | Take the user to the OS app-settings page (`Settings.ACTION_APPLICATION_DETAILS_SETTINGS` for your package) — carried by the background-location warning, see the table above |
| `Screen(screen)` | Open the [`RollaScreen`](#rollascreen) it carries via `openScreen` — the table above lists which notification leads where |

## RollaListener Interface

All eighteen methods have default empty implementations — override only the ones you need, and existing integrations compile unchanged when new methods are added. The interface has two halves:

- **Presentation & token callbacks** (below) — the SDK needs your app to react: dismissal, errors, token exchange.
- **[Host events](#host-events)** — the SDK tells your app what happened inside it: syncs, activities, band, profile. Purely observational.

### Presentation & Token Callbacks

| Callback | Method | Called when |
|----------|--------|-------------|
| SDK&nbsp;closed | <code>onRollaClosed(rolla,&nbsp;reason)</code> | The SDK UI was dismissed — see [RollaCloseReason](#rollaclosereason) |
| Error&nbsp;occurred | <code>onRollaError(rolla,&nbsp;error)</code> | An error occurred — see [RollaError](#rollaerror) |
| Token&nbsp;refreshed | <code>onTokenRefreshed(rolla,&nbsp;token,&nbsp;refreshToken?,&nbsp;expiresIn?)</code> | The SDK refreshed tokens internally — store them for future use |
| Token&nbsp;refresh&nbsp;needed | `onTokenExpired(rolla)` | The SDK could not refresh the token — obtain fresh tokens from the Rolla auth API and call `updateToken` (see [Token Management](06-token-management.md)) |

## Host Events

Fourteen listener methods push SDK events to your app, so you never have to poll. Two rules apply to all of them:

- **Engine-scoped, engine-lifetime delivery, presenter-first.** Events are armed by any of `show()`, `openScreen`, `warmUpEngine()`, or any headless call, and keep flowing after the SDK UI closes — an upload that completes moments after dismissal still reports. While the SDK UI is presented (or being opened) they stay with the `Rolla` instance that presented it: a headless call from another instance in that time does not take them over, so a throwaway instance without a listener cannot swallow the open UI's events (if that open never presents, the turned-away caller takes them when it ends). With nothing presented, the instance that most recently called the SDK receives them. Delivery stops only at `destroyEngine()`. Nothing fires while the engine is cold, and nothing is delivered retroactively.
- **Main thread.** Like all SDK callbacks, events arrive on the main thread.

### Sync Events

| Event | Method | Fires when |
|-------|--------|-----------|
| Headless&nbsp;sync&nbsp;completed | <code>onSyncHealthDataCompleted(rolla,&nbsp;result)</code> | A headless [`syncHealthData`](#synchealthdata) reaches a terminal outcome — with the same `RollaSyncResult` the callback receives |
| UI&nbsp;sync&nbsp;completed | <code>onUiSyncCompleted(rolla,&nbsp;result)</code> | A sync completes inside the SDK UI (auto-sync on open, return from background, manual refresh) |

**`syncedData` on UI syncs.** On a successful or partial band / Apple Health / Health Connect UI sync, `RollaSyncResult.syncedData` carries the same per-stream summary as the headless result (samples never included). It is `null` when there is nothing attributable to report — failures, Garmin/Oura content-only refreshes, syncs that recorded nothing, or overlapping syncs — never wrong or double-reported data.

**Outcomes on UI syncs.** `outcome` and `streamResults` follow the same rules as the headless result, so a UI sync where a stream failed reports `PARTIAL` when new data still reached the server and `FAILURE` when none did, even while the SDK UI itself shows the sync as complete.

### Activity Events

| Event | Method | Fires when |
|-------|--------|-----------|
| Activity&nbsp;started | <code>onActivityStarted(rolla,&nbsp;activity)</code> | A live tracking session starts — `RollaStartedActivity.origin` distinguishes a fresh start from a crash-recovery resume |
| Activity&nbsp;completed | <code>onActivityCompleted(rolla,&nbsp;activity)</code> | An activity reaches a lifecycle phase: `FINISHED` (saved in-SDK), then `UPLOADED` or `UPLOAD_FAILED` |
| Activity&nbsp;removed | <code>onActivityRemoved(rolla,&nbsp;activity)</code> | An activity's record is removed without a kept result — `reason` is `CANCELED` (the user discarded it: the incomplete-activity dialog when stopping, or the crash-recovery prompt; also a session that recorded no data) or `DELETED` (user deleted it, backend-confirmed) |

An activity's `type` is `walk`, `run`, `cycling`, `cardio` or `other`: golf reports `walk`, and kayaking, skiing, snowboarding, horseback riding, roller skating and wheelchair workouts report `other` in `type` and `category`, where earlier versions reported `cycling`.

**Lifecycle guarantees.** Every started activity terminates in a `FINISHED` completion or a removal — possibly in a *different app session* if the app dies in between (crash recovery resolves on the next launch, re-firing `onActivityStarted` with origin `CRASH_RECOVERY`). Two exceptions are cleaned up silently, without an event: a session abandoned mid-tracking for over a day, and an interrupted session neither resumed nor discarded before the user starts their next activity. Dedupe on `activityId`, and treat `(activityId, phase)` as the idempotency key for completions — `UPLOADED`/`UPLOAD_FAILED` can re-fire across retries. Manually logged activities enter the lifecycle at `FINISHED` (no started event); pause/resume inside a session fires nothing.

### Band Events

| Event | Method | Fires when |
|-------|--------|-----------|
| Band&nbsp;paired | <code>onBandPaired(rolla,&nbsp;band)</code> | The user pairs a band inside the SDK UI |
| Band&nbsp;unpaired | <code>onBandUnpaired(rolla,&nbsp;band)</code> | The user unpairs the band inside the SDK UI (backend-confirmed) |
| Band&nbsp;connected | <code>onBandConnected(rolla,&nbsp;band)</code> | The paired band establishes a live BLE link |
| Band&nbsp;disconnected | <code>onBandDisconnected(rolla,&nbsp;band)</code> | The paired band loses its live BLE link (debounced a few seconds) |

**Link events are not a proximity signal.** `onBandConnected`/`onBandDisconnected` report genuine BLE link transitions of the user's own band only: connect fires immediately, disconnect only after the BLE supervision timeout plus a ~3-second debounce (a drop with an immediate reconnect reports nothing). They are orthogonal to paired/unpaired — an unpair or logout drops the physical link too, so a disconnect legitimately accompanies those. Use [`getPairedBandInfo`](#getpairedbandinfo) for the pairing state.

### Profile & Settings Events

| Event | Method | Fires when |
|-------|--------|-----------|
| Primary&nbsp;source&nbsp;changed | <code>onPrimarySourceChanged(rolla,&nbsp;change)</code> | The user's primary data source changes |
| Goals&nbsp;changed | <code>onGoalsChanged(rolla,&nbsp;change)</code> | The user saves goal changes inside the SDK UI (backend-confirmed) — one call per save |
| Profile&nbsp;updated | <code>onProfileUpdated(rolla,&nbsp;update)</code> | The user updates profile data inside the SDK UI — carries only the changed fields |

### Data Source Events

| Event | Method | Fires when |
|-------|--------|-----------|
| Connect&nbsp;finished | <code>onDataSourceConnectFinished(rolla,&nbsp;result)</code> | A [`connectDataSource`](#data-sources) call finishes — with the same `RollaConnectResult` its callback receives — or the SDK finishes at start a Garmin / Oura connect whose app was closed by the system during the sign-in (see [How connections behave](#how-connections-behave)). Connects made in the SDK UI do not fire it |
| Historical&nbsp;import&nbsp;progress | <code>onHistoricalImportProgress(rolla,&nbsp;progress)</code> | Every step of a historical import, whether your app or the SDK's own offer started it — see [Historical import](#historical-import) |

## Headless Methods

Four methods run **headlessly** — no SDK UI needs to be opened. Each starts the engine automatically on first use. Because there is no UI to prompt from, **your app owns OS permissions**: when one is missing, the methods fail fast with a typed reason instead of prompting. From 0.2.4 `syncHealthData` can ask for it itself: see [Asking for a missing permission](#asking-for-a-missing-permission).

### warmUpEngine

```kotlin
fun warmUpEngine(context: Context, callback: ((Result<Unit>) -> Unit)? = null)
```

Starts and configures the engine ahead of time so the headless calls — and the first `show()` — have zero start-up latency. Optional: the methods below warm the engine themselves if needed; this only moves the one-time cost to a moment you control (a common pattern is right after login). Safe to call repeatedly — a repeat call for the same user is a no-op that preserves the session. See [Engine Lifecycle](07-engine-lifecycle.md#warming-up-the-engine).

### syncHealthData

```kotlin
fun syncHealthData(context: Context, includeSamples: Boolean = false, requestPermissions: Boolean = false, callback: (Result<RollaSyncResult>) -> Unit)
```

Runs a full sync of the user's primary data source (band over BLE, or Health Connect) and resolves to a typed `RollaSyncResult` — the call never throws, and the same result is also delivered to `onSyncHealthDataCompleted(rolla, result)`. The result types live in `com.rolla.sdk.wrapper.features.sync`:

| Field | Meaning |
|-------|---------|
| `outcome` | `SUCCESS`, `PARTIAL` (at least one stream failed, but new data still reached the server — see `streamResults`), `SKIPPED` (expectedly did nothing — see `skipReason`), or `FAILURE` (see `error` — also when streams failed and no new data reached the server) |
| `didRun` | Whether the sync ran — `true` on `SUCCESS` and `PARTIAL` |
| `hasNewData` | Whether anything new was uploaded (`SUCCESS`; always `true` on `PARTIAL`) |
| `source` | `BAND`, `APPLE_HEALTH`, `HEALTH_CONNECT`, `GARMIN`, `OURA` |
| `startedAt` / `lastSyncAt` | When the sync started / completed on the device — together they give the sync duration. `startedAt` is `null` for `SKIPPED` (nothing ran) and on overlapping syncs; `lastSyncAt` is present only on `SUCCESS` and `PARTIAL` |
| `skipReason` | `NO_BAND_PAIRED` (no band on the account), `BAND_NOT_CONNECTED` (a band is paired but couldn't be reached right now), `ALREADY_IN_PROGRESS`, `SERVER_SIDE_SOURCE` (Garmin/Oura sync server-side), `BLUETOOTH_PERMISSION_REQUIRED`, `BLUETOOTH_UNAVAILABLE`, `APPLE_HEALTH_PERMISSION_REQUIRED`, `HEALTH_CONNECT_PERMISSION_REQUIRED`, `NOT_INITIALIZED`, `OFFLINE`, `ACCESS_REQUIRED` (the user is locked out by access codes, an optional per-partner backend setting; your app never receives this value unless you asked Rolla to enable access codes for your users, so adding an empty `case` to an exhaustive `switch` or `when` statement is enough) |
| `error` | Set on `FAILURE` and `PARTIAL`. When streams failed, it is the first failed stream's error; each failed stream's own error is in `streamResults` |
| `syncedData` | Per-stream summary of what was uploaded; pass `includeSamples = true` to also receive raw sample arrays. `null` on `SKIPPED` and `FAILURE`, so a band sync where every stream failed reports no battery level — use [`getBandBatteryLevel`](#getbandbatterylevel) |
| `streamResults` | One `RollaSyncStreamResult` per stream the sync attempted, in upload order. `stream`: `HEART_RATE`, `HRV`, `STEPS`, `SLEEP`, then `WEIGHT`, `BLOOD_PRESSURE`, `WORKOUTS` for Health Connect. `status`: `UPLOADED` (new data reached the server), `NO_NEW_DATA` (nothing new to upload), `FAILED` (reading or uploading failed), `PERMISSION_REQUIRED` (needs a permission your app has not granted). `error`, on `FAILED` and `PERMISSION_REQUIRED`, says what failed or which permission is missing. Empty when no stream ran — `SKIPPED`, a failure before any stream started, Garmin/Oura refreshes |

#### Asking for a missing permission

By default a sync only checks permissions: when the one its source needs is missing, it ends as `SKIPPED` with `HEALTH_CONNECT_PERMISSION_REQUIRED` or `BLUETOOTH_PERMISSION_REQUIRED`. With `requestPermissions = true` and the activity on screen as `context`, the SDK asks the member for that permission first (Health Connect's permission screen, or the Bluetooth dialog for a Rolla band) and syncs once it is granted. A member who declines gets the same `SKIPPED` reason, and so does one who has declined often enough that Android no longer shows the dialog, so keep a way to send them to the system settings.

```kotlin
// From the activity the member is looking at.
rolla.syncHealthData(activity, requestPermissions = true) { result -> /* ... */ }
```

The prompt runs in a transparent activity of the SDK, the same one `connectDataSource` uses; the sync itself stays off screen. Java callers: `requestPermissions` is a new argument between `includeSamples` and the callback from 0.2.4, so an existing Java call no longer compiles until it passes one; `false` keeps the earlier behavior. Kotlin calls that use the trailing lambda are unaffected. With a context that is not an activity, or once that activity has left the screen, nothing is asked. Leave the option off for a sync started in the background, for example from WorkManager: no prompt can show there. A Bluetooth radio that is switched off is not a permission and still ends as `BLUETOOTH_UNAVAILABLE`. On Android 11 and older a Rolla band also needs location access, which this does not ask for. Java callers pass `requestPermissions` as the third argument, before the callback. The option covers the access the source cannot sync without; a single stream reported as `PERMISSION_REQUIRED` in `streamResults` is still yours to request. Available from 0.2.4.

**Reading `streamResults`.** A `PERMISSION_REQUIRED` stream does not change the outcome: a sync whose other streams uploaded or had no new data is still `SUCCESS`. The SDK cannot prompt during a sync, so request the permission from your app and the stream syncs from then on — Health Connect workouts need Health Connect's past-data permission (`READ_HEALTH_DATA_HISTORY`). A `FAILED` stream is retried on every sync — one that fails for the same reason each time stays `FAILED` until the cause is fixed — and can still have uploaded part of its data: Health Connect steps upload day by day and workouts one at a time, and the accepted part is in `syncedData`. `error` is diagnostic text, not stable — don't parse it. Later versions may add values to `RollaSyncStream` and `RollaSyncStreamStatus`, so keep an `else` branch when switching over them.

```kotlin
rolla.syncHealthData(context) { result ->
    result.onSuccess { sync ->
        if (sync.didRun) println("Synced, new data: ${sync.hasNewData}") // SUCCESS or PARTIAL
        sync.streamResults.filter { it.status == RollaSyncStreamStatus.FAILED }
            .forEach { println("${it.stream} failed: ${it.error}") }
    }
}
```

#### Sleep samples

With `includeSamples = true`, `syncedData.samples.sleep` holds one `RollaSyncedSleepSample` per sleep block: `startTime` and `endTime` are epoch milliseconds, and `stage` is one of `awake`, `light`, `deep`, `rem` or `sleeping`. `sleeping`, new in 0.2.3, is sleep the source recorded without stages. `stage` is a `String`, so treat a value you do not know like `sleeping`.

### getBandBatteryLevel

```kotlin
fun getBandBatteryLevel(context: Context, callback: (Result<RollaBatteryResult>) -> Unit)
```

A **live BLE read** from the paired Rolla band — the band must be reachable. Resolves to a typed `RollaBatteryResult`: a percentage when `status` is `AVAILABLE`, otherwise a documented reason (`NO_BAND_PAIRED`, `BAND_NOT_CONNECTED` — a band is paired but couldn't be reached, `NOT_ROLLA_DEVICE` — reserved for forward compatibility, not currently returned, `BLUETOOTH_UNAVAILABLE`, `BLUETOOTH_PERMISSION_REQUIRED`, `UNKNOWN_ERROR`). Never a stale value reported as live.

### getPairedBandInfo

```kotlin
fun getPairedBandInfo(context: Context, callback: (Result<RollaPairedBandResult>) -> Unit)
```

Answers "does this account currently have a Rolla band?" with **zero Bluetooth** — no scan, no connect, no BLE permission; works with Bluetooth off. Resolves to a typed `RollaPairedBandResult`:

| Status | Meaning |
|--------|---------|
| `BAND_PAIRED` | A band is paired — `band` carries its MAC address (always present) plus the last cached battery/firmware/serial, each possibly null if the SDK hasn't read the band recently |
| `NO_BAND_PAIRED` | The user's profile confirms no band is paired |
| `UNKNOWN` | Could not be determined (offline with no local record) — reported instead of guessing |

The lookup is network-first: the profile is the authoritative pairing record, so a band unpaired remotely from another device is reported correctly. This is a pairing-state query, not a link-state one — live connect/disconnect transitions arrive via `onBandConnected`/`onBandDisconnected`.

```kotlin
rolla.getPairedBandInfo(context) { result ->
    result.onSuccess { info ->
        if (info.isPaired) println("Band: ${info.band!!.macAddress}")
    }
}
```

## Data Sources

Build your own screens for connecting Garmin, Oura and Health Connect, and for the historical import offer and its progress, while the SDK does the work: the provider's sign-in or the Health Connect permission screen, registering the connection, and reading and uploading the history. Set [`showDataSourceScreens = false`](05-configuration.md#data-source-screens) so the SDK UI does not offer its own.

> **The Rolla device is not supported in a custom data sources UI.** Your screens connect Garmin, Oura and Health Connect only (Apple Health is iOS only). A call with `RollaDataSource.BAND` answers `RollaDataSourceError.UNSUPPORTED_SOURCE`, and the device is not in `sources`. Pairing, device status and unpairing stay in the SDK UI.

All six methods start the engine on first use and deliver on the main thread. A refusal is a success carrying a typed [`RollaDataSourceError`](#rolladatasourceerror), so you can word each case your own way. A failed `Result` carries a `RollaError` only when the call did not get an answer from the SDK: the engine did not start or could not be configured (`EngineFailedToStart`, `InitializationFailed`), or the answer failed or could not be read (`FlutterError`, with the code `INVALID_RESPONSE` for an unreadable answer). The payload types are in `com.rolla.sdk.wrapper.features.datasources`.

| Method | Description |
|--------|-------------|
| <code>getDataSources(context,&nbsp;callback)</code> | Each source's connection, which one is primary, and its historical import state — a `RollaDataSourcesStatus` |
| <code>connectDataSource(activity,&nbsp;source,&nbsp;setAsPrimary&nbsp;=&nbsp;true,&nbsp;callback)</code> | Connect a source — a `RollaConnectResult`. Takes the activity on screen; see [Connecting from your activity](#connecting-from-your-activity) |
| <code>disconnectDataSource(context,&nbsp;source,&nbsp;callback)</code> | Disconnect a source; when it was primary, another connected source becomes primary (see [How connections behave](#how-connections-behave)) — a `RollaDataSourceActionResult` |
| <code>setPrimaryDataSource(context,&nbsp;source,&nbsp;callback)</code> | Make a connected source the primary one — a `RollaDataSourceActionResult` |
| <code>startHistoricalImport(context,&nbsp;source,&nbsp;callback)</code> | Start the import offered for a connected source, after the user accepts your offer, or run a failed import again — the terminal `RollaHistoricalImportProgress` |
| <code>skipHistoricalImport(context,&nbsp;source,&nbsp;callback)</code> | Decline the offer, or a failed import offered again — a `RollaDataSourceActionResult`. A skipped import can be offered again |

### Before you start

- **Health Connect:** the Health Connect manifest entries — see [Permissions → Health Connect](03-permissions.md#health-connect-android).
- **Garmin and Oura:** set [`oauthCallbackScheme`](05-configuration.md#rollaconfiguration) to the `app_scheme` Rolla configures for your partner account, and register the same scheme on `flutter_web_auth_2`'s `CallbackActivity` in your manifest — see [Permissions → Garmin and Oura Sign-In Return](03-permissions.md#garmin-and-oura-sign-in-return-oauthcallbackscheme). The sign-in then runs in an in-app session and returns by itself.
- **Activity:** pass the activity on screen to `connectDataSource` — see [Connecting from your activity](#connecting-from-your-activity).
- **Listener:** set `rolla.listener` before the first call that starts the SDK (`warmUpEngine`, `show`, a headless or data-source method), so [`onDataSourceConnectFinished`](#data-source-events) can receive a connect the SDK finishes at start (see below).

### The flow

1. Read `getDataSources` and show each source whose `isAvailable` is `true` (supported on this device and not in `disabledDataSources`).
2. On tap, call `connectDataSource`. For Garmin and Oura the sign-in runs in an in-app session when [`oauthCallbackScheme`](05-configuration.md#rollaconfiguration) is set; without it the sign-in opens in the browser, the result is `OPENED_IN_BROWSER`, and the connection completes there, so read `getDataSources` again when your activity resumes.
3. Read `getDataSources` again. A source whose `historicalImport?.canStart` is `true` can be offered an import: show your offer, then call `startHistoricalImport` or `skipHistoricalImport`. When its `state` is `FAILED`, the last import stopped with an error, so word the offer as a retry. The SDK never starts an import on its own.
4. Follow the import on [`onHistoricalImportProgress`](#data-source-events).

The SDK has no API for source names or logos: use your own copy and assets, and follow each provider's brand guidelines.

```kotlin
rolla.connectDataSource(activity, RollaDataSource.HEALTH_CONNECT) { result ->
    val connect = result.getOrNull() ?: return@connectDataSource
    when (connect.outcome) {
        RollaConnectOutcome.CONNECTED -> rolla.getDataSources(activity) { status ->
            if (status.getOrNull()?.get(RollaDataSource.HEALTH_CONNECT)?.historicalImport?.canStart == true) {
                showImportOffer(RollaDataSource.HEALTH_CONNECT) // your screen; calls startHistoricalImport on accept
            }
        }
        RollaConnectOutcome.FAILED -> showError(connect.error) // e.g. PERMISSION_DENIED, NETWORK
        else -> Unit
    }
}
```

### Connecting from your activity

The Health Connect permission screen and the in-app Garmin / Oura sign-in need an activity. While the SDK UI is not on screen, `connectDataSource` starts a transparent SDK activity from the one you pass; it draws nothing, carries the connect, and closes itself when the connect ends. While it is in front, between the provider's screens, it holds touches back from your activity, like a modal. Pass the activity the user tapped in. Nothing to add to your manifest: the SDK declares the activity.

### How connections behave

- **Closing the sign-in or the permission screen.** `CANCELLED` comes from the Garmin and Oura sign-in only (and from a sign-in the system interrupted, below). If the user closes the Garmin or Oura sign-in after Rolla already has the connection, the answer is `CONNECTED`. Closing the Health Connect permission screen answers `PERMISSION_DENIED`.
- **The in-app sign-in.** `BROWSER_UNAVAILABLE` happens only without `oauthCallbackScheme`, when no browser could open the sign-in. With the scheme set, an in-app sign-in that fails to open or complete without a known reason answers `UNKNOWN`.
- **One connect per source at a time.** A second `connectDataSource` for a source whose connect is still running answers `ALREADY_IN_PROGRESS`; different sources can connect side by side. Connecting a source that is already connected runs the sign-in or the permission request again.
- **`setAsPrimary` with the browser flow.** With `OPENED_IN_BROWSER`, `setAsPrimary` is not applied: call `setPrimaryDataSource` once the connection shows in `getDataSources`.
- **Health Connect not installed.** `isAvailable` is `true` for Health Connect even when Health Connect is not installed on the device; the connect then answers `NOT_AVAILABLE`.
- **Disconnecting the primary source.** The first other connected Garmin, Oura or Health Connect source becomes primary; a Rolla device is never promoted. If that step fails the disconnect still reports success, so read `getDataSources` again after a disconnect. A disconnect while that source's import runs is refused at once with `ALREADY_IN_PROGRESS`.
- **A sign-in the system interrupted.** If Android closes your app while the Garmin or Oura sign-in is open (for example under memory pressure), the `connectDataSource` callback never comes. The next time the SDK starts for the same user, within an hour, it finishes that connect: `CONNECTED` when Rolla's backend has the source (made primary if the call asked for it), otherwise `CANCELLED`. The result goes to `onDataSourceConnectFinished` only, once.
- **A refused Health Connect permission** answers `PERMISSION_DENIED`. After repeated refusals Android stops showing the permission screen, and the connect answers the same `PERMISSION_DENIED` at once. Either way the SDK cannot ask again: send the user to Health Connect's settings yourself (for example with the `HealthConnectClient.ACTION_HEALTH_CONNECT_SETTINGS` intent), then connect again.
- **Disconnecting Health Connect** removes the connection at Rolla only; the Health Connect permissions stay granted. `getDataSources` shows Rolla's record of the connection, not the system permission state.
- **The Rolla device** is not in `sources`; see the [note above](#data-sources). `primarySource` can still be `BAND` for a user who paired a device in the SDK UI.

### Historical import

Garmin and Oura imports run on Rolla's servers: on success `startHistoricalImport` answers `CLOUD_STARTED`, the only step these imports send, and the import's state then shows in `getDataSources`; a refusal from Rolla's backend sends `FAILED`. A Health Connect import runs on the device, **in the foreground**: keep your progress screen up until the terminal step, and keep the screen on there (`FLAG_KEEP_SCREEN_ON`), since the SDK cannot while none of its screens is shown. It sends `STARTED`, `RUNNING` steps and one terminal step to `onHistoricalImportProgress(rolla, progress)`, and the callback receives the last one:

```kotlin
// Your progress screen, an Activity
window.addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)
rolla.startHistoricalImport(this, RollaDataSource.HEALTH_CONNECT) { result ->
    window.clearFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)
    result.onSuccess { last -> showImportResult(last) } // COMPLETED or FAILED
}

// In your RollaListener
override fun onHistoricalImportProgress(rolla: Rolla, progress: RollaHistoricalImportProgress) {
    if (progress.phase == RollaHistoricalImportPhase.RUNNING) {
        progressBar.progress = (progress.fraction * 100).toInt()
    }
}
```

| Phase | Meaning |
|-------|---------|
| `STARTED` | The backend accepted the import; `from` / `to` carry the window it accepted |
| `RUNNING` | Reading and uploading; `stage` is the kind of data being read (`HEART_RATE`, `HRV`, `STEPS`, `SLEEP`, `WEIGHT`, `BLOOD_PRESSURE`, `WORKOUTS`, in that order), `stageIndex` / `stageCount` its position, `fraction` the overall progress from 0 to 1 |
| `COMPLETED` | Every stage finished; `anyDataImported` says whether anything reached the server |
| `FAILED` | Refused or stopped; `error` says why (`IMPORT_FAILED` when the run stopped, with `stage` where it stopped). `anyDataImported` is set here too: what a failed import uploaded stays |
| `SKIPPED` | The user declined the offer: `skipHistoricalImport` sends this step, for every source |
| `CLOUD_STARTED` | Garmin / Oura: the import runs on the server |

`historicalImport?.canStart` is `true` while an import is offered and its window `from` / `to` is known: its `state` is `ELIGIBLE` (not answered yet), `SKIPPED` (declined, and offered again) or `FAILED` (the last import stopped with an error). It is also `true` while a Health Connect import is running or was interrupted (the app was closed mid-run, see below); a start then joins or continues it. Start or skip only then; otherwise both answer `IMPORT_NOT_OFFERED`. For a failed import, `startHistoricalImport` runs the same window again and `skipHistoricalImport` declines it; `errorCode` stays set while the failed import is offered. The SDK's own screens offer a failed import again as a retry, from the source's Import history action, and never open that offer by themselves. A second `startHistoricalImport` while a run for the same source is going joins that run. If the app is closed mid-run, the import stays in progress on the server, `canStart` turns `true` again, and the next `startHistoricalImport` continues the same window. `startHistoricalImport` never answers `ALREADY_IN_PROGRESS`: a second start joins the running import. A `skipHistoricalImport` while the import runs answers `ALREADY_IN_PROGRESS`.

A refusal the SDK makes before the import reaches Rolla's backend (`NOT_INITIALIZED`, `UNSUPPORTED_SOURCE`, `NOT_AVAILABLE`, `NOT_CONNECTED`, `IMPORT_NOT_OFFERED`, and a failed status read such as `NETWORK` or `SERVER`) answers on the callback only and does not reach `onHistoricalImportProgress`. A refusal of the start request itself (by Rolla's backend, or `NETWORK` when the request cannot be sent) does reach it, as a `FAILED` step with its `error`, for Garmin and Oura too.

### Errors each call can return

"Backend errors" are `NETWORK`, `SERVER` and `ACCESS_REQUIRED`. Every call can also answer `UNKNOWN`, since a request Rolla's backend refuses for another reason maps to it.

| Call | Errors |
|------|--------|
| `getDataSources` (`status.error`) | `NOT_INITIALIZED`, backend errors |
| `connectDataSource` | `NOT_INITIALIZED`, `UNSUPPORTED_SOURCE`, `NOT_AVAILABLE`, `SOURCE_DISABLED`, `ALREADY_IN_PROGRESS`, `PERMISSION_DENIED`, `PROVIDER_ERROR`, `INVALID_REQUEST`, `PROVIDER_CREDENTIALS_INVALID`, `BROWSER_UNAVAILABLE`, backend errors |
| `disconnectDataSource` | `NOT_INITIALIZED`, `UNSUPPORTED_SOURCE`, `NOT_AVAILABLE`, `ALREADY_IN_PROGRESS`, `NOT_CONNECTED`, backend errors |
| `setPrimaryDataSource` | `NOT_INITIALIZED`, `UNSUPPORTED_SOURCE`, `NOT_AVAILABLE`, `NOT_CONNECTED`, backend errors |
| `startHistoricalImport` | `NOT_INITIALIZED`, `UNSUPPORTED_SOURCE`, `NOT_AVAILABLE`, `NOT_CONNECTED`, `IMPORT_NOT_OFFERED`, `IMPORT_FAILED`, backend errors |
| `skipHistoricalImport` | `NOT_INITIALIZED`, `UNSUPPORTED_SOURCE`, `NOT_AVAILABLE`, `NOT_CONNECTED`, `IMPORT_NOT_OFFERED`, `ALREADY_IN_PROGRESS`, backend errors |

`disabledDataSources` blocks only connecting: a source the user connected earlier can still be disconnected, made primary or imported.

### Keeping your screen current

- **Read `getDataSources` when your screen opens, when the app returns to the foreground (`onResume`), and after each of your own calls.** Nothing reports a disconnect, or a change made in the SDK UI or on another device.
- **The primary source.** [`onPrimarySourceChanged`](#profile--settings-events) also fires for changes your own calls make (a connect with `setAsPrimary`, `setPrimaryDataSource`, a disconnect that promotes another source), with the previous and current source as `RollaSyncSource`.
- **Connect results.** `onDataSourceConnectFinished` reports your own `connectDataSource` calls and a Garmin or Oura connect the SDK finished at start; connects made in the SDK UI do not fire it.
- **Garmin and Oura imports.** Follow them by reading `getDataSources` again: `historicalImport.state` moves through `QUEUED`, `RUNNING`, then `COMPLETED` or `FAILED`. There is no progress fraction and no completion event for them.

### Syncing and onboarding

- **`lastSyncAt`** is the last time Rolla received data from that source.
- **Where the data comes from.** Garmin and Oura send data to Rolla server to server. Health Connect is read on the device; [`syncHealthData`](#synchealthdata) syncs the primary source only.
- **Onboarding.** With `showDataSourceScreens = false` the SDK never asks a user with no data source to pick one, so connect a source in your own onboarding. The goal selection the SDK offers after a first connect in its own screens is not shown for connects your app makes.
- **After `clearSession()`.** Each data-source call first configures the SDK with its `Rolla` instance's configuration, so a call through an instance that still holds the signed-out user's token starts a session for that user again. After a logout, make the calls only through a `Rolla` instance created with the next user's configuration.
- **One import run.** An import the SDK's own screens started and one your app started are the same run: a start from your app joins it.

### Complete example

One screen that lists the sources, connects, offers the import (worded as a retry after a failure), shows its progress, makes a source primary, disconnects, refreshes on resume, and words every error. `MyApp.rolla` stands for your app's `Rolla` instance, and your `RollaListener` forwards `onHistoricalImportProgress` to `onImportProgress`.

```kotlin
import android.os.Bundle
import android.view.WindowManager
import android.widget.*
import androidx.appcompat.app.AppCompatActivity
import com.rolla.sdk.wrapper.Rolla
import com.rolla.sdk.wrapper.config.RollaDataSource
import com.rolla.sdk.wrapper.features.datasources.*

class DataSourcesActivity : AppCompatActivity() {
    private val rolla: Rolla get() = (application as MyApp).rolla
    private lateinit var list: LinearLayout
    private var importing: RollaDataSource? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        list = LinearLayout(this).apply { orientation = LinearLayout.VERTICAL }
        setContentView(ScrollView(this).apply { addView(list) })
    }

    // Also picks up a browser sign-in and changes made elsewhere.
    override fun onResume() {
        super.onResume()
        refresh()
    }

    private fun refresh() {
        rolla.getDataSources(this) { result ->
            val status = result.getOrElse { return@getDataSources showMessage(GENERIC_ERROR) }
            status.error?.let { showError(null, it) }
            render(status)
        }
    }

    private fun render(status: RollaDataSourcesStatus) {
        list.removeAllViews()
        for (info in status.sources) {
            val source = info.source
            val name = label(source)
            if (!info.isConnected) {
                addText(name)
                if (info.isAvailable) addButton("Connect $name") { connect(source) }
                continue
            }
            addText(if (info.isPrimary) "$name, connected, primary" else "$name, connected")
            val offer = info.historicalImport
            when {
                importing == source -> addText("Importing your history...")
                offer?.canStart == true -> {
                    val retry = offer.state == RollaHistoricalImportState.FAILED
                    addButton(if (retry) "Retry history import" else "Import history") { startImport(source) }
                    addButton("Not now") { rolla.skipHistoricalImport(this, source) { onAction(source, it) } }
                }
                offer?.state == RollaHistoricalImportState.QUEUED ||
                    offer?.state == RollaHistoricalImportState.RUNNING -> addText("Importing your history...")
                else -> Unit
            }
            if (!info.isPrimary) {
                addButton("Make primary") { rolla.setPrimaryDataSource(this, source) { onAction(source, it) } }
            }
            addButton("Disconnect") { rolla.disconnectDataSource(this, source) { onAction(source, it) } }
        }
    }

    private fun connect(source: RollaDataSource) {
        rolla.connectDataSource(this, source) { result ->
            val connect = result.getOrElse { return@connectDataSource showMessage(GENERIC_ERROR) }
            when (connect.outcome) {
                RollaConnectOutcome.CONNECTED -> showMessage("${label(source)} is connected.")
                RollaConnectOutcome.OPENED_IN_BROWSER -> showMessage("Finish signing in in your browser, then come back.")
                RollaConnectOutcome.FAILED -> showError(source, connect.error)
                else -> Unit // CANCELLED: the user closed the sign-in
            }
            refresh()
        }
    }

    private fun startImport(source: RollaDataSource) {
        importing = source
        window.addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)
        refresh()
        rolla.startHistoricalImport(this, source) { result ->
            importing = null
            window.clearFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)
            result.onSuccess { step ->
                when (step.phase) {
                    RollaHistoricalImportPhase.COMPLETED -> showMessage("Your ${label(source)} history is imported.")
                    RollaHistoricalImportPhase.CLOUD_STARTED -> showMessage("${label(source)} is sending your history. This can take a while.")
                    RollaHistoricalImportPhase.FAILED -> showError(source, step.error)
                    else -> Unit
                }
            }.onFailure { showMessage(GENERIC_ERROR) }
            refresh()
        }
    }

    fun onImportProgress(progress: RollaHistoricalImportProgress) {
        if (progress.source == importing && progress.phase == RollaHistoricalImportPhase.RUNNING) {
            title = "Importing ${(progress.fraction * 100).toInt()}%"
        }
    }

    private fun onAction(source: RollaDataSource, result: Result<RollaDataSourceActionResult>) {
        result.onSuccess { if (!it.succeeded) showError(source, it.error) }
            .onFailure { showMessage(GENERIC_ERROR) }
        refresh()
    }

    private fun showError(source: RollaDataSource?, error: RollaDataSourceError?) {
        val name = source?.let(::label) ?: "This source"
        showMessage(when (error) {
            RollaDataSourceError.PERMISSION_DENIED -> "Allow access in Health Connect's settings, then connect again."
            RollaDataSourceError.PROVIDER_CREDENTIALS_INVALID -> "$name can't be connected right now. Please contact support."
            RollaDataSourceError.PROVIDER_ERROR -> "$name couldn't complete the sign-in. Please try again."
            RollaDataSourceError.INVALID_REQUEST -> "The $name sign-in expired. Please connect again."
            RollaDataSourceError.BROWSER_UNAVAILABLE -> "Install or turn on a web browser to sign in to $name."
            RollaDataSourceError.NOT_AVAILABLE -> "$name isn't available on this device."
            RollaDataSourceError.NETWORK -> "You're offline. Check your connection and try again."
            RollaDataSourceError.SERVER -> "Something went wrong on our side. Please try again later."
            RollaDataSourceError.ACCESS_REQUIRED -> "Enter your access code first."
            RollaDataSourceError.ALREADY_IN_PROGRESS -> "$name is still busy. Wait until it finishes."
            RollaDataSourceError.IMPORT_FAILED -> "The $name history import stopped. You can retry it."
            RollaDataSourceError.NOT_CONNECTED, RollaDataSourceError.IMPORT_NOT_OFFERED -> "This changed in the meantime. The list is up to date now."
            RollaDataSourceError.NOT_INITIALIZED -> "Please sign in again."
            else -> GENERIC_ERROR // UNKNOWN, and values a newer SDK adds
        })
    }

    private fun label(source: RollaDataSource) = when (source) {
        RollaDataSource.GARMIN -> "Garmin"
        RollaDataSource.OURA -> "Oura"
        RollaDataSource.HEALTH_CONNECT -> "Health Connect"
        else -> source.rawValue
    }

    private fun addText(text: String) = list.addView(TextView(this).apply { this.text = text })

    private fun addButton(text: String, onClick: () -> Unit) =
        list.addView(Button(this).apply { this.text = text; setOnClickListener { onClick() } })

    private fun showMessage(text: String) = Toast.makeText(this, text, Toast.LENGTH_LONG).show()

    private companion object {
        const val GENERIC_ERROR = "Something went wrong. Please try again."
    }
}
```

### RollaDataSourcesStatus

| Field | Meaning |
|-------|---------|
| `primarySource` | The user's primary source; `BAND` for a Rolla device, `null` when there is none or the read failed |
| `sources` | One `RollaDataSourceInfo` per source you may offer or the user has connected, in the order the SDK's own picker uses. Also readable by source: `status[RollaDataSource.OURA]` |
| `error` / `message` | Set when the read failed; `sources` then shows no source as connected, and is empty for `NOT_INITIALIZED` |

`RollaDataSourceInfo` carries `source`, `isAvailable`, `isConnected`, `isPrimary`, `connectedAt`, `lastSyncAt` and `historicalImport` (`null` when the source is not connected or no import exists). `RollaHistoricalImportInfo` carries `state` (`NOT_OFFERED`, `ELIGIBLE`, `QUEUED`, `RUNNING`, `COMPLETED`, `FAILED`, `SKIPPED`), the window `from` / `to`, `canStart`, and `errorCode` for a failed import. `connectedAt`, `lastSyncAt`, `from` and `to` are `java.time.Instant`.

### RollaConnectResult

| Field | Meaning |
|-------|---------|
| `source` | The source the connect was for |
| `outcome` | `CONNECTED`, `CANCELLED` (the user closed the Garmin or Oura sign-in before Rolla had the connection, or a sign-in the system interrupted did not connect; see [How connections behave](#how-connections-behave)), `FAILED` (see `error`), `OPENED_IN_BROWSER` (no `oauthCallbackScheme`; finish in the browser) |
| `isConnected` | `true` when `outcome` is `CONNECTED` |
| `error` / `message` | Set on `FAILED` |
| `isPrimary` | Whether the source is now the primary one |
| `exerciseRoutePermissionMissing` | Health Connect: connected, but the exercise route permission was not granted, so workouts come without their routes |

### RollaDataSourceActionResult

The answer of `disconnectDataSource`, `setPrimaryDataSource` and `skipHistoricalImport`.

| Field | Meaning |
|-------|---------|
| `succeeded` | Whether the call did what it was asked |
| `error` | Set when `succeeded` is `false` |
| `message` | English diagnostic text next to `error` |

### RollaHistoricalImportProgress

The answer of `startHistoricalImport` (the terminal step) and the payload of `onHistoricalImportProgress` (every step).

| Field | Meaning |
|-------|---------|
| `source` | The source being imported |
| `phase` | The step; see [Historical import](#historical-import). `phase.isTerminal` is `true` when no further step follows for this run (every phase except `STARTED` and `RUNNING`) |
| `stage` | The kind of data being read while `phase` is `RUNNING`, and where a failed run stopped; `null` otherwise |
| `stageIndex` / `stageCount` | Zero-based position of `stage` out of the number of stages |
| `fraction` | Overall progress from 0 to 1 |
| `from` / `to` | The window being imported (`java.time.Instant`) |
| `anyDataImported` | Whether any data reached the server, on `COMPLETED` and on `FAILED` |
| `error` / `message` | Set on `FAILED` |

### RollaDataSourceError

| Value | Meaning | What your app does |
|-------|---------|--------------------|
| `NOT_INITIALIZED` | The SDK has no session | Check the token and partner ID in your configuration and call again |
| `UNSUPPORTED_SOURCE` | `BAND`: the Rolla device is not supported in a custom data sources UI; pairing it stays in the SDK UI | Do not offer the device in your screens |
| `SOURCE_DISABLED` | The source is in `disabledDataSources` | Do not offer it |
| `NOT_AVAILABLE` | The source does not exist here (`APPLE_HEALTH` on Android, or Health Connect not installed) | Hide the source, or point the user to Health Connect on Google Play |
| `PERMISSION_DENIED` | The user refused the Health Connect permissions or closed the permission screen, or Android no longer shows the permission screen after repeated refusals | Send the user to Health Connect's settings (or your app's settings), then connect again |
| `PROVIDER_ERROR` | Garmin or Oura refused or failed the sign-in | Let the user try again; contact Rolla if it persists |
| `INVALID_REQUEST` | The Garmin or Oura sign-in link expired or was refused before the user finished | Start the connect again |
| `PROVIDER_CREDENTIALS_INVALID` | The Garmin or Oura app Rolla set up for your partner account cannot be used right now | Do not offer a retry: a retry does not help until Rolla has fixed it. Contact Rolla |
| `BROWSER_UNAVAILABLE` | No `oauthCallbackScheme` is set and no browser could open the provider's sign-in | Ask the user to install or enable a browser, then try again |
| `NETWORK` | The device could not reach Rolla's backend | Ask the user to check the connection, then try again |
| `SERVER` | Rolla's backend refused or failed the request | Try again later; contact Rolla with `message` if it persists |
| `ACCESS_REQUIRED` | The user is locked out by access codes (only where Rolla enabled them for your users) | Open the SDK UI, where the user enters a code |
| `ALREADY_IN_PROGRESS` | A connect for the same source is running, or the source's import is running (on a disconnect or a skip) | Wait for the running connect or the import's terminal step, then try again |
| `NOT_CONNECTED` | The source is not connected | Read `getDataSources` again and update your screen |
| `IMPORT_NOT_OFFERED` | No historical import is offered for this source right now: there is none, it completed, or Garmin or Oura is still running it | Read `getDataSources` again; offer the import only while `canStart` is `true` |
| `IMPORT_FAILED` | The on-device import stopped before it finished; what it uploaded stays | Offer to try again: `canStart` is `true` for it, and `startHistoricalImport` runs the same window again |
| `UNKNOWN` | Anything else, including values a newer SDK sends | Log `message`; let the user try again |

`message` next to an error is English diagnostic text, not copy for your users. Later versions may add values to these enums, so end a `when` over them with `else`. `RollaConnectOutcome`, `RollaHistoricalImportState`, `RollaHistoricalImportPhase`, `RollaHistoricalImportStage` and `RollaDataSourceError` each have an `UNKNOWN` value for a value this version does not know; a source this version does not know is left out of `sources`.

## RollaError

```kotlin
sealed class RollaError(val code: String, val message: String) : Exception(message) {
    class EngineFailedToStart
    class InitializationFailed(details: String)
    class FlutterError(errorCode: String, errorMessage: String)
    class AlreadyPresenting
    class InvalidContext
    class Underlying(throwable: Throwable)
    class Unknown(details: String?)
}
```

Recommended host app actions for each subclass:

| Error Class | Code | Meaning | Host App Recovery |
|-------------|------|---------|-------------------|
| `EngineFailedToStart` | `ENGINE_FAILED` | Flutter engine failed to start | Retry after a delay. If persistent, call `destroyEngine()` and re-initialize. Check device memory. |
| `InitializationFailed(details)` | `INIT_FAILED` | SDK init failed — detail string explains why | Check detail message. Common causes: invalid credentials, network failure, expired token. Verify config and retry. |
| `FlutterError(errorCode, errorMessage)` | `FLUTTER_ERROR` | Internal Flutter error | Log code and message. Retry. If persistent, `destroyEngine()` and re-init. Report to Rolla support with error code. |
| `AlreadyPresenting` | `ALREADY_PRESENTING` | `show()` called while SDK is already visible | Check `isPresenting` before calling `show()`. Call `dismiss()` first if needed. |
| `InvalidContext` | `INVALID_CONTEXT` | Activity/Fragment not in a valid state | Ensure the Activity is resumed or the Fragment is attached before calling `show()`. |
| `Underlying(Throwable)` | `UNDERLYING_ERROR` | Wraps a platform-native error | Inspect the wrapped throwable. Handle based on underlying cause. |
| `Unknown(details?)` | `UNKNOWN` | Unrecognized error | Log all details. Retry. Report to Rolla support if persistent. |

## RollaCloseReason

```kotlin
sealed class RollaCloseReason {
    data class FlutterRequested(val reason: String?)
    data object HostNavigationBack
    data object HostModalDismiss
    data object Programmatic
    data object HostStackReplaced
    data object Unknown
}
```

When each reason is triggered:

| Close Reason | When Triggered |
|-------------|----------------|
| `FlutterRequested(reason)` | SDK's internal UI initiated the close (e.g. user tapped close/done). Optional `reason` may provide context. |
| `HostNavigationBack` | User pressed the system back button. |
| `HostModalDismiss` | User dismissed the modal via gesture or system action. |
| `Programmatic` | Host app called `dismiss()` programmatically. |
| `HostStackReplaced` | Reserved — not currently emitted on Android: replacing the activity stack while the SDK is on screen surfaces as `HostModalDismiss`. |
| `Unknown` | Reserved fallback — not currently emitted on Android. |

---

**Previous:** [Engine Lifecycle](07-engine-lifecycle.md) | **Next:** [Troubleshooting](09-troubleshooting.md) | **Home:** [README](README.md)
