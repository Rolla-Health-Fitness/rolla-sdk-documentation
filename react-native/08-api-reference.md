# Public API Reference

The complete public API of `@rolla-health/react-native-sdk`: the `Rolla` class, host-driven navigation and notification taps, all 19 events, the headless methods, the data-source methods, the TypeScript types, and the error and close-reason values. `RollaConfiguration` and its option unions are documented on the [Configuration](05-configuration.md) page.

**On this page:** [Rolla Class](#rolla-class) · [Host-Driven Navigation](#host-driven-navigation) · [Notification Taps](#notification-taps) · [Events](#events) · [Headless Methods](#headless-methods) · [Data Sources](#data-sources) · [Types](#types) · [Errors](#errors) · [RollaCloseReason](#rollaclosereason)

## Rolla Class

All methods are static and return promises. Every entry point takes the configuration it runs under, exactly as a native host builds a `Rolla(configuration)` per call; the SDK engine itself is process-wide and shared by all of them.

```ts
import { Rolla } from '@rolla-health/react-native-sdk';

const close = await Rolla.show(configuration);
```

### Presentation

| Method | Description |
|--------|-------------|
| `show(config, options?)` | Present the SDK UI. Resolves with a [`RollaCloseEvent`](#rollacloseevent) when it is dismissed; rejects with `{ code, message }` when it could not be presented — see [Errors](#errors). `options.transition` selects the open/close animation — see [Transition](05-configuration.md#transition) |
| `openScreen(config, screen, options?)` | Open the SDK UI directly on a specific screen — see [Host-Driven Navigation](#host-driven-navigation) |
| `openActivityReview(config, activityId, options?)` | Open the SDK UI on a workout's review — see [Detail pages](#detail-pages) |
| `openMetricDetail(config, metric, options?)` / `openScoreDetail(config, score, options?)` | Open the SDK UI on a health metric's or a score's detail page — see [Detail pages](#detail-pages) |
| `dismiss()` | Dismiss the SDK UI; the engine stays alive — see [Engine Lifecycle](07-engine-lifecycle.md) |
| `isPresenting()` | Resolves `true` from `show()` — or an `openScreen()` that presents — until the SDK UI closes |
| `getInitialNotificationTarget()` | The Rolla notification tap that launched or resumed the app, or `null`; clears on read — see [Notification Taps](#notification-taps) |
| `notificationTarget(payload)` | Resolve a notification payload your own notification handling received; `null` when it is not Rolla's — see [Notification Taps](#notification-taps) |

### Session & Tokens

| Method | Description |
|--------|-------------|
| `updateToken(token, refreshToken?, expiresIn?)` | Push fresh credentials to the SDK — the answer to `onTokenExpired`, or a proactive push. Needs a running engine (`NO_ACTIVE_SESSION` otherwise); an older pair than the SDK holds is ignored and still resolves. See [Token Management](06-token-management.md) |
| `clearSession(config?)` | Purge all persisted session data (tokens, auth metadata) — call on logout. With `config`, warms the engine first when none is running; without it, a cold engine rejects with `NO_ACTIVE_SESSION`. Call `destroyEngine()` after it resolves |

### Headless & Engine

> **Headless** means callable without the SDK UI ever being opened — no `show()` needed, no screen presented. The SDK runs its engine invisibly in the background and hands your app a typed result.

| Method | Description |
|--------|-------------|
| `warmUpEngine(config)` | Start and configure the engine ahead of time, without any UI — see [Headless Methods](#warmupengine) |
| `syncHealthData(config, options?)` | Headless sync of the user's primary data source — see [Headless Methods](#synchealthdata) |
| `getBandBatteryLevel(config)` | Headless live battery read from the paired Rolla band — see [Headless Methods](#getbandbatterylevel) |
| `getPairedBandInfo(config)` | Headless paired-band query, zero Bluetooth — see [Headless Methods](#getpairedbandinfo) |
| `getDataSources(config)`, `connectDataSource(config, source, options?)`, `disconnectDataSource(config, source)`, `setPrimaryDataSource(config, source)`, `startHistoricalImport(config, source)`, `skipHistoricalImport(config, source)` | Connect data sources and run the historical import from your own screens — see [Data Sources](#data-sources) |
| `destroyEngine()` | Fully tear down the Flutter engine and free its memory — see [Engine Lifecycle](07-engine-lifecycle.md) |
| `getNativeSdkVersion()` | The native SDK version this package links (`'0.2.4'` for package `0.2.4`) — see [Prerequisites → Versioning](01-prerequisites.md#versioning) |

### Events

| Method | Description |
|--------|-------------|
| `addListener(event, listener)` | Subscribe to any event in the [Events](#events) table. Returns a `RollaSubscription` whose `remove()` you call in your effect cleanup |
| `removeAllListeners()` | Drop every subscription made through `addListener` — a hard reset, useful between integration tests |

## Host-Driven Navigation

### openScreen

```ts
Rolla.openScreen(
  config: RollaConfiguration,
  screen: RollaScreen,
  options?: { transition?: 'default' | 'fade' },
): Promise<RollaOpenScreenStatus>
```

Opens the SDK UI directly on a specific screen. If the SDK UI is hidden, the call presents it, animating in with `transition`. If the SDK UI is already visible, it just switches to the requested screen. The opened screen becomes the **root of the SDK UI**, so back returns the user straight to your app — never to an SDK Home screen the user did not visit. Each subsequent call replaces the root with the new screen. Close events arrive through `onClose`, exactly like a `show()`.

When the SDK UI is not showing, what happens next depends on the engine:

- **Warm engine**: the SDK stays hidden while it navigates, and is presented only if the request resolves as `'opened'`. Every other status leaves the SDK hidden and tells you why it was not presented. The engine is warm after a prior `show()`, a `warmUpEngine()`, or any headless call.
- **Cold engine**: it must present before it can navigate, so the SDK opens behind its loader and resolves the request while starting up. A failure such as `'screenDisabled'` therefore leaves the SDK on the Home screen, and the status tells you why the requested screen could not be presented.

To avoid the cold start entirely, call `warmUpEngine()` before the first `openScreen()` — typically right after login.

```ts
const status = await Rolla.openScreen(configuration, 'insights', { transition: 'fade' });
if (status !== 'opened') {
  console.log('Not opened:', status);
}
```

### Detail pages

```ts
Rolla.openActivityReview(
  config: RollaConfiguration,
  activityId: string,
  options?: { transition?: 'default' | 'fade' },
): Promise<RollaOpenScreenStatus>

Rolla.openMetricDetail(
  config: RollaConfiguration,
  metric: RollaMetric,
  options?: { range?: RollaDetailRange; transition?: 'default' | 'fade' },
): Promise<RollaOpenScreenStatus>

Rolla.openScoreDetail(
  config: RollaConfiguration,
  score: RollaScore,
  options?: { range?: RollaDetailRange; transition?: 'default' | 'fade' },
): Promise<RollaOpenScreenStatus>
```

Open a workout's review, a health metric's detail page or a score's detail page directly. They work as `openScreen()` does: the page becomes the root of the SDK UI, so back returns the user straight to your app, and they resolve to the same `RollaOpenScreenStatus`; a newer request through any of the four calls supersedes an older one. `openActivityReview()` takes the workout's backend id as the Rolla API returns it. The SDK looks for the workout on the device first, then asks the backend; a workout that is not the user's, does not exist, or cannot be loaded (offline and not on the device) resolves `'notFound'` and opens nothing. Deleting the workout from a review opened this way closes the SDK UI and returns to your app.

| Type | Values |
|------|--------|
| `RollaMetric` | `'steps'`, `'activeCalories'`, `'activePoints'`, `'moveHours'`, `'sleep'`, `'restingHeartRate'`, `'hrv'` |
| `RollaScore` | `'health'`, `'activity'`, `'readiness'`, and the sub-scores `'steps'`, `'moveHours'`, `'activePoints'`, `'sleep'`, `'restingHeartRate'`, `'hrv'` |
| `RollaDetailRange` | `'day'` (default, today), `'sevenDays'`, `'thirtyDays'`, `'year'` (each counting today). The user can switch the period on the page |

```ts
const status = await Rolla.openActivityReview(configuration, workout.id);
if (status === 'notFound') {
  showWorkoutUnavailable();
}
await Rolla.openMetricDetail(configuration, 'sleep', { range: 'sevenDays' });
```

An unknown metric, score or range rejects the promise with `INVALID_CONFIG`. Later versions may add values to these unions, so give a `switch` over them a `default` branch.

### RollaScreen

The screens your app can open directly — a deliberate whitelist:

| Value | Opens |
|-------|-------|
| `'activities'` | The Activities tab — the dashboard of the user's workouts (Active Points, weekly progress, training, recent activities, records), opened as the SDK root |
| `'activityHistory'` | The activity history list |
| `'goals'` | The goals editor |
| `'home'` | The SDK Home screen — restores Home as the root |
| `'insights'` | The insights feed — requires the insights module to be enabled (see [RollaDisabledModule](05-configuration.md#rolladisabledmodule)) |
| `'nutrition'` | The Nutrition screen, opened as the SDK root — requires the nutrition module to be enabled (see [RollaDisabledModule](05-configuration.md#rolladisabledmodule)) |
| `'resume'` | No navigation at all: the SDK exactly as the user left it — the last opened screen while the engine stays alive, or Home on a fresh engine. Always resolves as `'opened'` |

`'nutrition'` is new in 0.2.0: code that is exhaustive over `RollaScreen` needs the new value, while a `switch` with a `default` branch keeps compiling — see the note under [RollaDisabledModule](05-configuration.md#rolladisabledmodule).

**New value in 0.2.2.** `RollaScreen` gains `'activities'`. A `switch` that covers every value needs a case for it.

### RollaOpenScreenStatus

Every outcome is a typed status — the call never fails silently:

| Status | Meaning |
|--------|---------|
| `'opened'` | The SDK UI is on the requested screen |
| `'screenDisabled'` | The screen's module is in `disabledModules` (e.g. `'insights'` or `'nutrition'` with its module disabled) — nothing was opened |
| `'blockedByGate'` | A mandatory startup step (onboarding, consent, permissions, data-source connection) or the access lock screen is in front of the user. If the engine is cold, the SDK opens on that step; if it is warm and the SDK is hidden, it stays hidden |
| `'uiUnavailable'` | The SDK UI could not be shown — no foreground activity or view controller to present from, or the SDK never became ready to navigate |
| `'superseded'` | A newer `openScreen()` request replaced this one while waiting for the UI — only the latest request is honored |
| `'notFound'` | [`openActivityReview()`](#detail-pages) only: the workout is not the user's or could not be loaded — nothing was opened |
| `'notInitialized'` / `'unknownError'` | Internal problems; neither is an expected runtime condition |

Presentation failures additionally fire `onError` exactly as a failed `show()` would — the status is additive, not a replacement for the event. An unknown `screen` or `transition` value rejects the promise with `INVALID_CONFIG`.

**New value in 0.2.2.** `RollaOpenScreenStatus` gains `'notFound'`. A `switch` that covers every value needs a case for it.

## Notification Taps

The SDK posts its own notifications (a workout in progress, reminders, a permission warning). Every one of them carries a payload that names its destination, and the wrapper resolves it to a [`RollaNotificationTarget`](#rollanotificationtarget): `{ kind: 'screen', screen }` to route with `openScreen()`, or `{ kind: 'appSettings' }` to send the user to the OS app-settings page.

Taps reach JavaScript in two ways, so handle both:

- **While the app is running**, a tap arrives as the `onNotificationTap` event.
- **When a tap launches the app** — or resumes it before your listeners are attached — call `Rolla.getInitialNotificationTarget()` once your app is up and route the result. It resolves `null` for a plain launch and clears on read, so an old tap never replays.

```ts
Rolla.getInitialNotificationTarget(): Promise<RollaNotificationTarget | null>
Rolla.notificationTarget(payload: Record<string, unknown>): Promise<RollaNotificationTarget | null>
```

`notificationTarget()` is for apps whose own notification handling — a push library, for example — already owns the tap: hand it the notification's user-info dictionary on iOS, or `{ payload }` with the intent's `payload` string extra on Android. `null` means the notification is not Rolla's.

These are the notifications the SDK posts and where a tap leads (English copy shown; the SDK localizes the text):

| Notification | When the SDK posts it | Tap resolves to |
|--------------|-----------------------|-----------------|
| **Background tracking disabled** | The SDK UI leaves the foreground mid-workout — the app goes to the background, or your own screen covers it — and *Always* location is missing | `{ kind: 'appSettings' }` — the fix is a permission, so the OS app-settings page is the destination |
| **Stay on track** (inactivity reminder) | Two calendar days after the SDK was last opened, at 10:00 — every open of the SDK re-arms it | `{ kind: 'screen', screen: 'insights' }`, or `'home'` when the insights module was disabled at the time the reminder was scheduled |
| **Battery low** (band battery warning) | At most once a day, when a battery reading before 18:00 shows the band at 20% or heading there before midnight — right away if it is already there, otherwise at 18:00 | `{ kind: 'screen', screen: 'home' }` |
| **Workout in progress** / **Location Tracking** (Android only — the ongoing workout notifications) | For the whole of a Bluetooth or GPS workout | `{ kind: 'screen', screen: 'resume' }` — the live workout, exactly as the user left it. With the SDK UI already open, the tap brings it to the front by itself and no `onNotificationTap` arrives |

All of them resolve the same way, so your code never needs to tell them apart — pass whatever screen you receive straight to `openScreen()`, or handle the tap however suits your app best. The destination is our recommendation, not an obligation.

### Routing a tap

Do not present the SDK from the tap handler itself: the inactivity reminder fires days after the last open, so its tap usually cold-launches the app — before a user session exists. Keep the screen aside and route it once the user is signed in and the screen that owns your SDK calls is up. The pattern below is what the [React Native demo](https://github.com/Rolla-Health-Fitness/rolla-sdk-demo-react-native) does in `App.tsx`:

```tsx
import { useEffect, useState } from 'react';
import { Linking } from 'react-native';
import { Rolla, RollaNotificationTarget, RollaScreen } from '@rolla-health/react-native-sdk';

// A tapped Rolla screen waiting for a signed-in session to open it.
const [pendingScreen, setPendingScreen] = useState<RollaScreen | null>(null);

useEffect(() => {
  const route = (target: RollaNotificationTarget | null) => {
    if (target === null) return;               // a plain launch, or a notification of your own
    if (target.kind === 'appSettings') {
      Linking.openSettings();                  // the background-location permission warning
      return;
    }
    setPendingScreen(target.screen);           // your signed-in screen opens it with openScreen()
  };

  Rolla.getInitialNotificationTarget().then(route);   // the tap that launched the app, if any
  const sub = Rolla.addListener('onNotificationTap', route); // taps while the app is running
  return () => sub.remove();
}, []);

// In the screen that owns your session, once it is on screen:
useEffect(() => {
  if (pendingScreen === null || !session) return;
  setPendingScreen(null);
  Rolla.openScreen(configuration, pendingScreen).then((status) => {
    if (status !== 'opened') console.log('Not opened:', status);
  });
}, [pendingScreen, session]);
```

### iOS setup

The SDK never claims your app's `UNUserNotificationCenter` delegate — your app owns it and receives every tap through it, including the SDK's. The wrapper ships `RollaBridgeNotifications` for that delegate: `handle(response:)` identifies Rolla's notifications and delivers the destination to JavaScript (as `onNotificationTap`, or queued for `getInitialNotificationTarget()` when no listener is attached yet); `isRollaNotification(_:)` lets Rolla's notifications show as banners while your app is frontmost. Assign the delegate inside `application(_:didFinishLaunchingWithOptions:)` and not later — when a tap cold-launches your app, iOS delivers `didReceive` right after launch, and only to a delegate that is already in place:

```swift
// ios/YourApp/AppDelegate.swift
import UserNotifications
import RollaWrapper

@main
class AppDelegate: UIResponder, UIApplicationDelegate {
  func application(_ application: UIApplication,
                   didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]? = nil) -> Bool {
    UNUserNotificationCenter.current().delegate = self
    // … the React Native factory setup your template already has …
    return true
  }
}

extension AppDelegate: UNUserNotificationCenterDelegate {

  // Foreground arrivals: while your app is frontmost iOS shows nothing unless you say so here.
  // Show Rolla's as banners — and keep deciding for your own notifications exactly as you do today.
  func userNotificationCenter(_ center: UNUserNotificationCenter,
                              willPresent notification: UNNotification,
                              withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void) {
    let isRolla = RollaBridgeNotifications.isRollaNotification(notification)
    completionHandler(isRolla ? [.banner, .list, .sound] : [])
  }

  // Taps: returns false for notifications that are not Rolla's — handle those yourself.
  func userNotificationCenter(_ center: UNUserNotificationCenter,
                              didReceive response: UNNotificationResponse,
                              withCompletionHandler completionHandler: @escaping () -> Void) {
    defer { completionHandler() }
    _ = RollaBridgeNotifications.handle(response: response)
  }
}
```

If a push library already owns the delegate, hand it the notification's user-info dictionary from JavaScript instead: `Rolla.notificationTarget(userInfo)`. The native details — payload shape and the notification table — are in [iOS notificationTarget](../ios/10-api-reference.md#notificationtarget).

### Android setup

Nothing to add. Every notification the SDK posts opens your launcher activity when tapped; the wrapper reads the payload off the delivering intent — in `onNewIntent` for the running `MainActivity`, or from the launch intent when the tap started the app — and delivers it to JavaScript. The one exception is a workout notification tapped while the SDK UI is open: the SDK brings its own UI to the front, and your launcher activity — and so JavaScript — receives no tap. The React Native template's `singleTask` launch mode is the right one for a React Native host: a tap reaches the running `MainActivity` through `onNewIntent`, arrives as `onNotificationTap`, and your `openScreen()` presents the SDK on the tapped screen — see [Permissions & Entitlements → Launch mode](03-permissions.md#launch-mode). The native details are in [Android notificationTarget](../android/08-api-reference.md#notificationtarget).

### RollaNotificationTarget

Where a recognized tap should lead:

| Target | Meaning |
|--------|---------|
| `{ kind: 'appSettings' }` | Take the user to the OS app-settings page (`Linking.openSettings()`) — carried by the background-location warning, see the table above |
| `{ kind: 'screen', screen }` | Open the [`RollaScreen`](#rollascreen) it carries via `openScreen()` — the table above lists which notification leads where |

## Events

All 19 events are subscribed through `Rolla.addListener(event, listener)`; the payload type of each is `RollaEventMap[event]`. They fall in three groups:

- **Presentation & token events** — the SDK needs your app to react: dismissal, errors, token exchange.
- **[Host events](#host-events)** — the SDK tells your app what happened inside it: syncs, activities, band, profile, data sources. Purely observational.
- **`onNotificationTap`** — the user tapped one of the SDK's notifications while the app was running — see [Notification Taps](#notification-taps).

### Presentation & Token Events

| Event | Payload | Fires when |
|-------|---------|-----------|
| `onClose` | [`RollaCloseEvent`](#rollacloseevent) — `{ reason, detail? }` | The SDK UI was dismissed — see [RollaCloseReason](#rollaclosereason). Also resolves the pending `show()` |
| `onError` | [`RollaErrorEvent`](#rollaerrorevent) — `{ code, message, presentationFailed }` | An error occurred — see [Errors](#errors). `presentationFailed` is `true` when the error ended a pending `show()` (no `onClose` follows and that `show()` rejects), `false` for errors raised while the SDK UI is running |
| `onTokenRefreshed` | `{ token, refreshToken?, expiresIn? }` | The SDK refreshed tokens internally, with or without the SDK UI on screen — store them for future use; refresh tokens are single-use |
| `onTokenExpired` | `{}` | The SDK could not refresh the token, with or without the SDK UI on screen — obtain fresh tokens from the Rolla auth API and call `updateToken()` (see [Token Management](06-token-management.md)) |

### Host Events

Fourteen events push SDK happenings to your app, so you never have to poll. Two rules apply to all of them:

- **Engine-scoped, engine-lifetime delivery.** Events are armed by any of `show()`, `openScreen()`, `warmUpEngine()`, or any headless call, and keep flowing after the SDK UI closes — an upload that completes moments after dismissal still reports. Delivery stops only at `destroyEngine()`. Nothing fires while the engine is cold, and nothing is delivered retroactively — they reach whichever listeners are attached at that moment.
- **Payload conventions.** Dates are ISO-8601 strings; sample timestamps inside `syncedData.samples` are epoch milliseconds; fields the SDK did not report are omitted rather than `null`.

#### Sync Events

| Event | Payload | Fires when |
|-------|---------|-----------|
| `onSyncHealthDataCompleted` | [`RollaSyncResult`](#rollasyncresult) | A headless [`syncHealthData()`](#synchealthdata) reaches a terminal outcome — with the same result the promise resolves with. On iOS it also fires for each [background Apple Health sync](#apple-health-in-the-background) |
| `onUiSyncCompleted` | [`RollaSyncResult`](#rollasyncresult) | A sync completes inside the SDK UI (auto-sync on open, return from background, manual refresh) |

**`syncedData` on UI syncs.** On a successful or partial band / Apple Health / Health Connect UI sync, `syncedData` carries the same per-stream summary as the headless result (samples never included). It is omitted when there is nothing attributable to report — failures, Garmin/Oura content-only refreshes, syncs that recorded nothing, or overlapping syncs — never wrong or double-reported data.

**Outcomes on UI syncs.** `outcome` and `streamResults` follow the same rules as the headless result, so a UI sync where a stream failed reports `'partial'` when new data still reached the server and `'failure'` when none did, even while the SDK UI itself shows the sync as complete.

#### Activity Events

| Event | Payload | Fires when |
|-------|---------|-----------|
| `onActivityStarted` | `{ activityId, type?, startTime?, origin, catalogId? }` | A live tracking session starts — `origin` is `'fresh'` or `'crashRecovery'` |
| `onActivityCompleted` | [`RollaCompletedActivity`](#activity-payloads) | An activity reaches a lifecycle phase: `'finished'` (saved in-SDK), then `'uploaded'` or `'uploadFailed'` |
| `onActivityRemoved` | `{ activityId, reason }` | An activity's record is removed without a kept result — `reason` is `'canceled'` (the user discarded it: the incomplete-activity dialog when stopping, or the crash-recovery prompt; also a session that recorded no data) or `'deleted'` (user deleted it, backend-confirmed) |

An activity's `type` is `'walk'`, `'run'`, `'cycling'`, `'cardio'` or `'other'`: golf reports `'walk'`, and kayaking, skiing, snowboarding, horseback riding, roller skating and wheelchair workouts report `'other'` in `type` and `category`, where earlier versions reported `'cycling'`.

**Lifecycle guarantees.** Every started activity terminates in a `'finished'` completion or a removal — possibly in a *different app session* if the app dies in between (crash recovery resolves on the next launch, re-firing `onActivityStarted` with origin `'crashRecovery'`). Two exceptions are cleaned up silently, without an event: a session abandoned mid-tracking for over a day, and an interrupted session neither resumed nor discarded before the user starts their next activity. Dedupe on `activityId`, and treat `(activityId, phase)` as the idempotency key for completions — `'uploaded'` / `'uploadFailed'` can re-fire across retries. Manually logged activities enter the lifecycle at `'finished'` (no started event); pause/resume inside a session fires nothing.

#### Band Events

| Event | Payload | Fires when |
|-------|---------|-----------|
| `onBandPaired` | [`RollaBandInfo`](#rollabandinfo) | The user pairs a band inside the SDK UI |
| `onBandUnpaired` | [`RollaBandInfo`](#rollabandinfo) | The user unpairs the band inside the SDK UI (backend-confirmed) |
| `onBandConnected` | [`RollaBandInfo`](#rollabandinfo) | The paired band establishes a live BLE link |
| `onBandDisconnected` | [`RollaBandInfo`](#rollabandinfo) | The paired band loses its live BLE link (debounced a few seconds) |

**Link events are not a proximity signal.** `onBandConnected` / `onBandDisconnected` report genuine BLE link transitions of the user's own band only: connect fires immediately, disconnect only after the BLE supervision timeout plus a ~3-second debounce (a drop with an immediate reconnect reports nothing). They are orthogonal to paired/unpaired — an unpair or logout drops the physical link too, so a disconnect legitimately accompanies those. Use [`getPairedBandInfo()`](#getpairedbandinfo) for the pairing state.

#### Profile & Settings Events

| Event | Payload | Fires when |
|-------|---------|-----------|
| `onPrimarySourceChanged` | `{ previousSource, currentSource }` — [`RollaSyncSource`](#rollasyncresult) values | The user's primary data source changes |
| `onGoalsChanged` | `{ changedGoals, enabledGoals }` — arrays of `{ id, name, enabled }` | The user saves goal changes inside the SDK UI (backend-confirmed) — one event per save |
| `onProfileUpdated` | `{ changedFields }` — only the changed fields, keyed by the SDK's field names | The user updates profile data inside the SDK UI |

#### Data Source Events

| Event | Payload | Fires when |
|-------|---------|-----------|
| `onDataSourceConnectFinished` | [`RollaConnectResult`](#rollaconnectresult) | A [`connectDataSource()`](#data-sources) call finishes — with the same result its promise resolves with — or the SDK finishes at start a Garmin / Oura connect whose app was closed during the sign-in (see [How connections behave](#how-connections-behave)). Connects made in the SDK UI do not fire it |
| `onHistoricalImportProgress` | [`RollaHistoricalImportProgress`](#rollahistoricalimportprogress) | Every step of a historical import, whether your app or the SDK's own offer started it — see [Historical import](#historical-import) |

## Headless Methods

Four methods run **headlessly** — no SDK UI needs to be opened. Each starts the engine automatically on first use. Because there is no UI to prompt from, **your app owns OS permissions**: when one is missing, the methods resolve with a typed reason instead of prompting. From 0.2.4 `syncHealthData` can ask for it itself: see [Asking for a missing permission](#asking-for-a-missing-permission). They reject only on a transport failure — the engine not starting, or an SDK `RollaError` (the rejection `code` is the native error code).

### warmUpEngine

```ts
Rolla.warmUpEngine(config: RollaConfiguration): Promise<void>
```

Starts and configures the engine ahead of time so the headless calls — and the first `show()` — have zero start-up latency. Optional: the methods below warm the engine themselves if needed; this only moves the one-time cost to a moment you control (a common pattern is right after login). Safe to call repeatedly — a repeat call for the same user is a no-op that preserves the session. See [Engine Lifecycle → Warming Up the Engine](07-engine-lifecycle.md#warming-up-the-engine).

### syncHealthData

```ts
Rolla.syncHealthData(config: RollaConfiguration, options?: { includeSamples?: boolean; requestPermissions?: boolean }): Promise<RollaSyncResult>
```

Runs a full sync of the user's primary data source (band over BLE, Apple Health, or Health Connect) and resolves with a typed [`RollaSyncResult`](#rollasyncresult) — the same result is also delivered to `onSyncHealthDataCompleted` listeners:

| Field | Meaning |
|-------|---------|
| `outcome` | `'success'`, `'partial'` (at least one stream failed, but new data still reached the server — see `streamResults`), `'skipped'` (expectedly did nothing — see `skipReason`), or `'failure'` (see `error` — also when streams failed and no new data reached the server). Handle `'partial'` as a sync that ran |
| `hasNewData` | Whether anything new was uploaded (`'success'`; always `true` on `'partial'`) |
| `source` | `'band'`, `'appleHealth'`, `'healthConnect'`, `'garmin'`, `'oura'` |
| `startedAt` / `lastSyncAt` | When the sync started / completed on the device — together they give the sync duration. `startedAt` is omitted for `'skipped'` (nothing ran) and on overlapping syncs; `lastSyncAt` is present only on `'success'` and `'partial'` |
| `skipReason` | `'noBandPaired'` (no band on the account), `'bandNotConnected'` (a band is paired but couldn't be reached right now), `'alreadyInProgress'`, `'serverSideSource'` (Garmin/Oura sync server-side), `'bluetoothPermissionRequired'`, `'bluetoothUnavailable'`, `'appleHealthPermissionRequired'`, `'healthConnectPermissionRequired'`, `'notInitialized'`, `'offline'`, `'accessRequired'` (the user is locked out by access codes, an optional per-partner backend setting; your app never receives this value unless you asked Rolla to enable access codes for your users, so adding an empty `case` to an exhaustive `switch` is enough) |
| `error` | Set on `'failure'` and `'partial'`. When streams failed, it is the first failed stream's error; each failed stream's own error is in `streamResults` |
| `syncedData` | Per-stream summary of what was uploaded; pass `{ includeSamples: true }` to also receive raw sample arrays. Set on `'success'` and `'partial'`; omitted on `'skipped'` and `'failure'`, and on a sync that overlapped another one. A band sync where every stream failed is a `'failure'` and reports no battery level — use [`getBandBatteryLevel()`](#getbandbatterylevel) |
| `streamResults` | One `RollaSyncStreamResult` per stream the sync attempted, in upload order. `stream`: `'heartRate'`, `'hrv'`, `'steps'`, `'sleep'`, then `'weight'`, `'bloodPressure'`, `'workouts'` for Apple Health and Health Connect. `status`: `'uploaded'` (new data reached the server), `'noNewData'` (nothing new to upload), `'failed'` (reading or uploading failed), `'permissionRequired'` (needs a permission your app has not granted). `error`, on `'failed'` and `'permissionRequired'`, says what failed or which permission is missing. Empty when no stream ran — `'skipped'`, a failure before any stream started, Garmin/Oura refreshes |

#### Asking for a missing permission

By default a sync only checks permissions: when the one its source needs is missing, it resolves as `'skipped'` with `'healthConnectPermissionRequired'`, `'appleHealthPermissionRequired'` or `'bluetoothPermissionRequired'`. With `requestPermissions: true` the SDK asks the member for that permission first (Health Connect's permission screen, Apple Health's sheet, or the Android Bluetooth dialog for a Rolla band) and syncs once it is granted. A member who declines Health Connect or Bluetooth gets the same `skipReason`, and so does one who has declined often enough that Android no longer shows the dialog, so keep a way to send them to the system settings. Apple Health is the exception: Apple hides whether the member allowed reading, so after its sheet the sync runs either way and a member who allowed nothing gets a sync with no new data.

```ts
// From a screen the member is looking at, for example your home screen.
const result = await Rolla.syncHealthData(config, { requestPermissions: true });
```

Leave it off for a sync started in the background, for example from a headless JS task: no prompt can show there, and on Android nothing is asked without an activity on screen. A Bluetooth radio that is switched off is not a permission and still resolves as `'bluetoothUnavailable'`. On Android 11 and older a Rolla band also needs location access, which this does not ask for. The option covers the access the source cannot sync without; a single stream reported as `'permissionRequired'` in `streamResults` is still yours to request. Available from 0.2.4.

**Reading `streamResults`.** A `'permissionRequired'` stream does not change the outcome: a sync whose other streams uploaded or had no new data is still `'success'`. The SDK cannot prompt during a sync, so request the permission from your app and the stream syncs from then on — on Android, Health Connect workouts need Health Connect's past-data permission (`READ_HEALTH_DATA_HISTORY`). On iOS, HealthKit hides read denials, so a type whose read access is withheld reports `'noNewData'`, not `'permissionRequired'`. A `'failed'` stream is retried on every sync — one that fails for the same reason each time stays `'failed'` until the cause is fixed — and can still have uploaded part of its data: Health Connect steps upload day by day and workouts upload one at a time, and the accepted part is in `syncedData`. `error` is diagnostic text, not stable — don't parse it. Later versions may add values to `RollaSyncStream` and `RollaSyncStreamStatus`, so keep a `default` branch when switching over them.

```ts
const result = await Rolla.syncHealthData(configuration);
switch (result.outcome) {
  case 'success':
  case 'partial': // the sync ran; on 'partial' at least one stream failed
    console.log('Synced', result.source, result.syncedData?.syncedDates);
    break;
  case 'skipped':
    console.log('Skipped because', result.skipReason);
    break;
  case 'failure':
    console.warn(result.error);
    break;
}
for (const entry of result.streamResults) {
  if (entry.status === 'failed') console.warn(`${entry.stream} failed: ${entry.error}`);
}
```

### Apple Health in the background

Available from 0.2.4, iOS only, and optional. With the HealthKit Background Delivery entitlement ([Permissions & Entitlements → Entitlements](03-permissions.md#entitlements)), iOS wakes your app when a watch or another app saves data to Apple Health, and the SDK runs the same sync as `syncHealthData()` with no UI, so a finished workout reaches Rolla without the user opening your app. Without the entitlement nothing changes.

There is no method for it. The SDK syncs with the configuration of the latest call that took one, so one thing is yours: when iOS has to launch your app for a wake, no screen is shown, so pass the signed-in user's configuration as your JavaScript starts, not only from a screen:

```ts
// index.js, before AppRegistry.registerComponent
const session = sessionStore.readSync();           // your own signed-in check
if (Platform.OS === 'ios' && session) {
  Rolla.warmUpEngine(makeRollaConfig(session)).catch(() => {});
}
```

A wake that finds no configuration within 25 seconds is dropped, and its data is read by the next sync. The result arrives in [`onSyncHealthDataCompleted`](#sync-events) when a listener is subscribed.

The SDK turns the delivery on while Apple Health is the user's primary data source and off when that changes or the user logs out. Wakes that arrive while your app is on screen are ignored, as the SDK syncs there anyway. iOS decides the timing: workouts, sleep, weight and blood pressure usually arrive within minutes, steps at most hourly, with heart rate, HRV and resting heart rate read on every wake. Nothing is delivered while the phone is locked, since Health data cannot be read then. The next sync reads whatever a wake missed. Health Connect has no counterpart: Android does not notify apps of new Health Connect data.

### getBandBatteryLevel

```ts
Rolla.getBandBatteryLevel(config: RollaConfiguration): Promise<RollaBatteryResult>
```

A **live BLE read** from the paired Rolla band — the band must be reachable. Resolves with `{ status, level? }`: a percentage in `level` when `status` is `'available'`, otherwise a documented reason (`'noBandPaired'`, `'bandNotConnected'` — a band is paired but couldn't be reached, `'notRollaDevice'` — reserved for forward compatibility, not currently returned, `'bluetoothUnavailable'`, `'bluetoothPermissionRequired'`, `'unknownError'`). Never a stale value reported as live.

### getPairedBandInfo

```ts
Rolla.getPairedBandInfo(config: RollaConfiguration): Promise<RollaPairedBandResult>
```

Answers "does this account currently have a Rolla band?" with **zero Bluetooth** — no scan, no connect, no BLE permission; works with Bluetooth off. Resolves with `{ status, band? }`:

| Status | Meaning |
|--------|---------|
| `'bandPaired'` | A band is paired — `band` carries its MAC address (always present) plus the last cached battery/firmware/serial, each possibly omitted if the SDK hasn't read the band recently |
| `'noBandPaired'` | The user's profile confirms no band is paired |
| `'unknown'` | Could not be determined (offline with no local record) — reported instead of guessing |

The lookup is network-first: the profile is the authoritative pairing record, so a band unpaired remotely from another device is reported correctly. This is a pairing-state query, not a link-state one — live connect/disconnect transitions arrive via `onBandConnected` / `onBandDisconnected`.

```ts
const paired = await Rolla.getPairedBandInfo(configuration);
if (paired.status === 'bandPaired') {
  console.log('Band:', paired.band?.macAddress);
}
```

## Data Sources

Build your own screens for connecting Garmin, Oura, Apple Health and Health Connect, and for the historical import offer and its progress, while the SDK does the work: the provider's sign-in or the platform's health permission screen, registering the connection, and reading and uploading the history. Set [`showDataSourceScreens: false`](05-configuration.md#data-source-screens) so the SDK UI does not offer its own.

> **The Rolla device is not supported in a custom data sources UI.** Your screens connect Garmin, Oura, Apple Health and Health Connect only. A call with the band source answers `'unsupportedSource'`, and the device is not in `sources`. Pairing, device status and unpairing stay in the SDK UI.

All six methods are static on `Rolla`, take the configuration first, and run headless like the [Headless Methods](#headless-methods): the engine starts on first use and no SDK UI is shown. A refusal resolves with a typed [`RollaDataSourceError`](#rolladatasourceerror) in `error`, so you can word each case your own way. The promise rejects only when:

- the configuration is invalid or `source` is not a `RollaDataSource` value (`INVALID_CONFIG`);
- on Android, `connectDataSource()` finds no foreground activity (`NO_ACTIVITY`);
- the transport fails: the engine does not start (`ENGINE_FAILED`), the SDK cannot initialize with the configuration (`INIT_FAILED`), or the call fails between the native layer and the SDK (`FLUTTER_ERROR`, whose `message` carries the SDK's own code, for example `INVALID_RESPONSE` for an answer the native layer could not read). See [Errors](#errors).

| Method | Resolves with |
|--------|---------------|
| `getDataSources(config)` | Each source's connection, which one is primary, and its historical import state — a [`RollaDataSourcesStatus`](#rolladatasourcesstatus) |
| `connectDataSource(config, source, options?)` | Connect a source — a [`RollaConnectResult`](#rollaconnectresult). `options.setAsPrimary` defaults to `true` |
| `disconnectDataSource(config, source)` | Disconnect a source; when it was primary, another connected source becomes primary (see [How connections behave](#how-connections-behave)) — a [`RollaDataSourceActionResult`](#rolladatasourceactionresult) |
| `setPrimaryDataSource(config, source)` | Make a connected source the primary one — a [`RollaDataSourceActionResult`](#rolladatasourceactionresult) |
| `startHistoricalImport(config, source)` | Start the import offered for a connected source, after the user accepts your offer, or run a failed import again — the terminal [`RollaHistoricalImportProgress`](#rollahistoricalimportprogress) |
| `skipHistoricalImport(config, source)` | Decline the offer, or a failed import offered again — a [`RollaDataSourceActionResult`](#rolladatasourceactionresult). A skipped import can be offered again |

### Before you start

- **Apple Health (iOS):** the `NSHealthShareUsageDescription` key and the HealthKit capability — see [Permissions → Info.plist](03-permissions.md#infoplist) and [Entitlements](03-permissions.md#entitlements).
- **Health Connect (Android):** the Health Connect manifest entries — see [Permissions → AndroidManifest.xml](03-permissions.md#androidmanifestxml).
- **Garmin and Oura:** set [`oauthCallbackScheme`](05-configuration.md#garmin-and-oura-sign-in) to the `app_scheme` Rolla configures for your partner account, so the sign-in runs in an in-app session and returns by itself. iOS needs no URL scheme registration; Android registers the same scheme on `flutter_web_auth_2`'s `CallbackActivity` in its manifest.
- **Events:** subscribe to `onDataSourceConnectFinished` before the first call that starts the SDK (`warmUpEngine`, `show`, a headless or data-source method). The wrapper does not keep events for later subscribers, so a connect the SDK finishes at start (see below) is lost without one.

### The flow

1. Read `getDataSources()` and show each source whose `isAvailable` is `true` (supported on this platform and not in `disabledDataSources`).
2. On tap, call `connectDataSource()`. For Garmin and Oura the sign-in runs in an in-app session when [`oauthCallbackScheme`](05-configuration.md#garmin-and-oura-sign-in) is set; without it the sign-in opens in the browser, the outcome is `'openedInBrowser'`, and the connection completes there, so read `getDataSources()` again when your app returns to the foreground.
3. Read `getDataSources()` again. A source whose `historicalImport?.canStart` is `true` can be offered an import: show your offer, then call `startHistoricalImport()` or `skipHistoricalImport()`. When its `state` is `'failed'`, the last import stopped with an error, so word the offer as a retry. The SDK never starts an import on its own.
4. Follow the import on [`onHistoricalImportProgress`](#data-source-events).

```ts
const connect = await Rolla.connectDataSource(configuration, 'garmin');
if (connect.outcome === 'connected') {
  const status = await Rolla.getDataSources(configuration);
  const garmin = status.sources.find((s) => s.source === 'garmin');
  if (garmin?.historicalImport?.canStart) {
    showImportOffer('garmin'); // your screen; calls startHistoricalImport on accept
  }
} else if (connect.outcome === 'failed') {
  showError(connect.error); // e.g. 'permissionDenied', 'network'
}
```

The SDK has no API for source names or logos: use your own copy and assets, and follow each provider's brand guidelines.

On Android, the Health Connect permission screen and the in-app Garmin / Oura sign-in need an activity. While the SDK UI is not on screen, `connectDataSource()` starts a transparent SDK activity from your foreground activity; it draws nothing, carries the connect, and closes itself when the connect ends. Call it from a mounted, focused screen. Nothing to add to your manifest.

### How connections behave

- **A sign-in the system interrupted.** If the system closes your app while the Garmin or Oura sign-in is open (Android does under memory pressure), the `connectDataSource()` promise never settles. The next time the SDK starts for the same user, within an hour, it finishes that connect: `'connected'` when Rolla's backend has the source (made primary if the call asked for it), otherwise `'cancelled'`. The result goes to `onDataSourceConnectFinished` only, once.
- **`'cancelled'` comes from the Garmin and Oura sign-in only**, and from the interrupted sign-in above. If the user closes the sign-in after Rolla already has the connection, the connect resolves `'connected'`. Closing the Health Connect permission screen resolves `'permissionDenied'`, and Apple Health resolves `'connected'` (see below).
- **In-app sign-in failures.** `'browserUnavailable'` comes only from the browser flow, without `oauthCallbackScheme`. With the scheme set, an in-app sign-in that fails to open or complete without a reason Rolla knows resolves `'failed'` with `'unknown'`.
- **Opened in the browser.** With `'openedInBrowser'`, `setAsPrimary` is not applied. Once the connection shows in `getDataSources()`, call `setPrimaryDataSource()` if you want it primary.
- **One connect per source.** A second `connectDataSource()` for a source whose connect is still running resolves `'alreadyInProgress'`. Different sources can connect side by side.
- **Connecting a connected source** runs the sign-in or the permission request again.
- **A refused Health Connect permission** resolves `'permissionDenied'`. After repeated refusals Android stops showing the permission screen, and the connect resolves the same `'permissionDenied'` at once. Either way the SDK cannot ask again: send the user to Health Connect's settings yourself, then connect again.
- **Apple Health permissions.** HealthKit does not tell apps whether the user refused read access, so an Apple Health connect resolves `'connected'` even when the user turned every type off; its data then does not arrive. Apple Health never answers `'permissionDenied'`.
- **Health Connect not installed.** On Android, Health Connect's `isAvailable` is `true` even when Health Connect is not installed; the connect then resolves `'failed'` with `'notAvailable'`.
- **Disconnecting Apple Health or Health Connect** removes the connection at Rolla only; the system permissions stay granted. `getDataSources()` shows Rolla's record of the connection, not the system permission state.
- **Disconnecting the primary source.** The first other connected Garmin, Oura, Apple Health or Health Connect source becomes primary; a Rolla device is never promoted. If that step fails, the disconnect still reports success, so read `getDataSources()` again after a disconnect.
- **The Rolla device** is not in `sources`: see the note at the top of this section. `primarySource` can still be `'band'` for a user who paired a device in the SDK UI.

### Historical import

Garmin and Oura imports run on Rolla's servers: on success `startHistoricalImport()` resolves `'cloudStarted'`, the only step these imports send, and the import's state then shows in `getDataSources()`; a refusal from Rolla's backend sends `'failed'`. An Apple Health or Health Connect import runs on the device, **in the foreground**: keep your progress screen up and the device awake until the terminal step. On iOS the SDK keeps the screen on while the run lasts; on Android it cannot while none of its screens is shown, so keep the screen on from your progress screen (for example with a keep-awake library). It sends `'started'`, `'running'` steps and one terminal step to `onHistoricalImportProgress`, and the promise resolves with the last one:

| `phase` | Meaning |
|---------|---------|
| `'started'` | The backend accepted the import; `from` / `to` carry the window it accepted |
| `'running'` | Reading and uploading; `stage` is the kind of data being read (`'heartRate'`, `'hrv'`, `'steps'`, `'sleep'`, `'weight'`, `'bloodPressure'`, `'workouts'`, in that order), `stageIndex` / `stageCount` its position, `fraction` the overall progress from 0 to 1 |
| `'completed'` | Every stage finished; `anyDataImported` says whether anything reached the server |
| `'failed'` | Refused by Rolla's backend, or stopped; `error` says why (`'importFailed'` when the run stopped, with `stage` where it stopped). `anyDataImported` is set here too: what a failed import uploaded stays |
| `'skipped'` | The user declined the offer: `skipHistoricalImport()` sends this step for every source |
| `'cloudStarted'` | Garmin / Oura: the import runs on the server |

```ts
const sub = Rolla.addListener('onHistoricalImportProgress', (p) => {
  setProgress(p.fraction); // your progress bar
});
const result = await Rolla.startHistoricalImport(configuration, 'appleHealth');
sub.remove();
if (result.phase === 'failed') {
  showError(result.error);
}
```

`historicalImport?.canStart` is `true` while an import is offered and its window `from` / `to` is known: its `state` is `'eligible'` (not answered yet), `'skipped'` (declined, and offered again) or `'failed'` (the last import stopped with an error). It is also `true` while an Apple Health or Health Connect import is running or was interrupted because the app was closed mid-run (see below); a start then joins or continues it. Start or skip only then; otherwise both answer `'importNotOffered'`. For a failed import, `startHistoricalImport()` runs the same window again and `skipHistoricalImport()` declines it; `errorCode` stays set while the failed import is offered. The SDK's own screens offer a failed import again as a retry, from the source's Import history action, and never open that offer by themselves. A second `startHistoricalImport()` while a run for the same source is going joins that run, and so does a start from your app while an import the SDK's own screens started is running: it is the same run. If the app is closed mid-run, the import stays in progress on the server, `canStart` turns `true` again, and the next `startHistoricalImport()` continues the same window.

A refusal the SDK makes before the import reaches Rolla's backend resolves the promise only and does not appear on `onHistoricalImportProgress`: `'notInitialized'`, `'unsupportedSource'`, `'notAvailable'`, `'notConnected'`, `'importNotOffered'`, and a status read that failed (`'network'`, `'server'`, `'accessRequired'`, `'unknown'`). A refusal from Rolla's backend does appear on the event, as a `'failed'` step, for Garmin and Oura too.

### Keeping your screen current

- **Read `getDataSources()`** when your screen opens, when the app returns to the foreground, and after each of your own calls. Nothing reports a disconnect, or a change made in the SDK UI or on another device.
- **[`onPrimarySourceChanged`](#profile--settings-events)** also fires for primary source changes your own calls make, and for a change made elsewhere once the SDK reads the status.
- **[`onDataSourceConnectFinished`](#data-source-events)** reports your own `connectDataSource()` calls and a Garmin or Oura connect the SDK finished at start. Connects made in the SDK UI do not appear.
- **Garmin and Oura imports:** follow them by reading `getDataSources()` again, where `historicalImport.state` moves through `'queued'`, `'running'`, `'completed'` or `'failed'`. There is no progress fraction and no completion event for them.

### Syncing and onboarding

- **`lastSyncAt`** is the last time Rolla received data from that source.
- **Garmin and Oura** send data to Rolla server to server. **Apple Health and Health Connect** are read on the device, and [`syncHealthData()`](#synchealthdata) syncs the primary source only.
- **Onboarding.** With `showDataSourceScreens: false` the SDK never asks a user with no data source to pick one, so connect a source in your own onboarding. The goal selection the SDK offers after a first connect in its own screens is not shown for connects your app makes.
- **After `clearSession()`** the session is gone. Every call takes the configuration and initializes the SDK again from it, so pass the current user's configuration; `'notInitialized'` means a call found no session.

### RollaDataSourcesStatus

| Field | Meaning |
|-------|---------|
| `primarySource` | The user's primary source; `'band'` for a Rolla device, omitted when there is none or the read failed |
| `sources` | One `RollaDataSourceInfo` per source you may offer or the user has connected, in the order the SDK's own picker uses |
| `error` / `message` | Set when the read failed. `sources` is empty for `'notInitialized'`; for any other error it lists the sources you may offer, none of them connected |

`RollaDataSourceInfo` carries `source`, `isAvailable`, `isConnected`, `isPrimary`, `connectedAt`, `lastSyncAt` and `historicalImport` (omitted when the source is not connected or no import exists). `RollaHistoricalImportInfo` carries `state` (`'notOffered'`, `'eligible'`, `'queued'`, `'running'`, `'completed'`, `'failed'`, `'skipped'`), the window `from` / `to`, `canStart`, and `errorCode` for a failed import. Dates are ISO-8601 strings.

### RollaConnectResult

| Field | Meaning |
|-------|---------|
| `source` | The source the connect was for |
| `outcome` | `'connected'`, `'cancelled'` (the user closed the Garmin or Oura sign-in before Rolla had the connection, or a sign-in the system interrupted did not connect), `'failed'` (see `error`), `'openedInBrowser'` (no `oauthCallbackScheme`; finish in the browser) |
| `error` / `message` | Set on `'failed'` |
| `isPrimary` | Whether the source is now the primary one |
| `exerciseRoutePermissionMissing` | Health Connect: connected, but the exercise route permission was not granted, so workouts come without their routes. Always `false` on iOS |

To check for a connection, compare `outcome === 'connected'`.

### RollaDataSourceActionResult

The result of `disconnectDataSource()`, `setPrimaryDataSource()` and `skipHistoricalImport()`.

| Field | Meaning |
|-------|---------|
| `succeeded` | Whether the change was made |
| `error` | Set when `succeeded` is `false`: a [`RollaDataSourceError`](#rolladatasourceerror) |
| `message` | Diagnostic text next to `error`, not copy for your users |

### RollaHistoricalImportProgress

One import step: the result of `startHistoricalImport()` (the terminal step) and the payload of `onHistoricalImportProgress` (every step). Every `phase` but `'started'` and `'running'` is terminal: no further step follows for that run.

| Field | Meaning |
|-------|---------|
| `source` | The source being imported |
| `phase` | The step; see [Historical import](#historical-import) |
| `stage` | The kind of data being read while `phase` is `'running'`, and where a failed run stopped |
| `stageIndex` / `stageCount` | The zero-based position of `stage`, out of `stageCount` |
| `fraction` | Overall progress from 0 to 1 |
| `from` / `to` | The window being imported, ISO-8601 strings |
| `anyDataImported` | Whether any data reached Rolla's backend; set on `'completed'` and `'failed'` |
| `error` / `message` | Set on `'failed'` |

### RollaDataSourceError

| Value | Meaning | What your app does |
|-------|---------|--------------------|
| `'notInitialized'` | The SDK has no session | Check the token and partner ID in your configuration and call again |
| `'unsupportedSource'` | The Rolla device is not supported in a custom data sources UI; pairing it stays in the SDK UI | Do not offer the device in your screens |
| `'sourceDisabled'` | The source is in `disabledDataSources` | Do not offer it |
| `'notAvailable'` | The source does not exist on this platform (`'healthConnect'` on iOS, `'appleHealth'` on Android, Health Connect not installed, or no HealthKit) | Hide the source, or point the user to Health Connect on Google Play |
| `'permissionDenied'` | Health Connect: the user refused the permissions, or Android no longer shows the permission screen after repeated refusals. Never on Apple Health | Send the user to Health Connect's settings (or your app's settings), then connect again |
| `'providerError'` | Garmin or Oura refused or failed the sign-in | Let the user try again; contact Rolla if it persists |
| `'invalidRequest'` | The Garmin or Oura sign-in link expired or was refused before the user finished | Start the connect again |
| `'providerCredentialsInvalid'` | The Garmin or Oura app Rolla set up for your partner account cannot be used right now | Do not offer a retry: a retry does not help until Rolla has fixed it. Contact Rolla |
| `'browserUnavailable'` | Without `oauthCallbackScheme`: no browser could open the provider's sign-in. With the scheme set, a failed in-app sign-in answers `'unknown'` instead | Ask the user to install or enable a browser, then try again |
| `'network'` | The device could not reach Rolla's backend | Ask the user to check the connection, then try again |
| `'server'` | Rolla's backend refused or failed the request | Try again later; contact Rolla with `message` if it persists |
| `'accessRequired'` | The user is locked out by access codes (only where Rolla enabled them for your users) | Open the SDK UI, where the user enters a code |
| `'alreadyInProgress'` | On connect: a connect for the same source is running (different sources can connect side by side). On disconnect and skip: this source's import is running, and the call is refused at once. `startHistoricalImport()` never answers it: a second start joins the running import | Wait for the running connect or the import's terminal step, then try again |
| `'notConnected'` | The source is not connected | Read `getDataSources()` again and update your screen |
| `'importNotOffered'` | No historical import is offered for this source right now: there is none, it completed, or Garmin or Oura is still running it | Read `getDataSources()` again; offer the import only while `canStart` is `true` |
| `'importFailed'` | The on-device import stopped before it finished; what it uploaded stays | Offer to try again: `canStart` is `true` for it, and `startHistoricalImport()` runs the same window again |
| `'unknown'` | Anything else, including a request Rolla's backend refused as invalid and values a newer SDK sends | Log `message`; let the user try again |

`message` next to an error is English diagnostic text, not copy for your users. Later versions may add values to these unions, so give a `switch` over them a `default` branch.

### Errors each call can return

"Backend errors" are `'network'`, `'server'` and `'accessRequired'`. Every call can also answer `'unknown'`, which includes a request Rolla's backend refused as invalid.

| Call | Errors |
|------|--------|
| `getDataSources()` | `'notInitialized'`, backend errors, `'unknown'` |
| `connectDataSource()` | `'notInitialized'`, `'unsupportedSource'`, `'notAvailable'`, `'sourceDisabled'`, `'alreadyInProgress'`, `'permissionDenied'`, `'providerError'`, `'invalidRequest'`, `'providerCredentialsInvalid'`, `'browserUnavailable'`, backend errors, `'unknown'` |
| `disconnectDataSource()` | `'notInitialized'`, `'unsupportedSource'`, `'notAvailable'`, `'alreadyInProgress'`, `'notConnected'`, backend errors, `'unknown'` |
| `setPrimaryDataSource()` | `'notInitialized'`, `'unsupportedSource'`, `'notAvailable'`, `'notConnected'`, backend errors, `'unknown'` |
| `startHistoricalImport()` | `'notInitialized'`, `'unsupportedSource'`, `'notAvailable'`, `'notConnected'`, `'importNotOffered'`, `'importFailed'`, backend errors, `'unknown'` |
| `skipHistoricalImport()` | `'notInitialized'`, `'unsupportedSource'`, `'notAvailable'`, `'notConnected'`, `'importNotOffered'`, `'alreadyInProgress'`, backend errors, `'unknown'` |

`disabledDataSources` blocks only connecting: a source the user connected earlier can still be disconnected, made primary or imported.

### Complete example

One full screen: it lists the sources, connects them, offers the import (as a retry when the last one failed), shows the progress of an on-device import, makes a source primary, disconnects, reads the status again when the app returns to the foreground, and words every error in your own copy.

```tsx
import React, { useCallback, useEffect, useState } from 'react';
import { Alert, AppState, Button, ScrollView, Text, View } from 'react-native';
import {
  Rolla,
  type RollaConfiguration,
  type RollaDataSource,
  type RollaDataSourceError,
  type RollaDataSourceInfo,
  type RollaDataSourcesStatus,
  type RollaHistoricalImportProgress,
} from '@rolla-health/react-native-sdk';

// Your own names: the SDK has none.
const NAMES: Record<RollaDataSource, string> = {
  band: 'Device',
  garmin: 'Garmin',
  oura: 'Oura',
  appleHealth: 'Apple Health',
  healthConnect: 'Health Connect',
};

function errorText(error: RollaDataSourceError | undefined): string {
  switch (error) {
    case 'network':
      return 'No connection. Check your internet and try again.';
    case 'permissionDenied':
      return 'Allow access in Health Connect settings, then connect again.';
    case 'providerCredentialsInvalid':
      return 'This source cannot be connected right now.';
    case 'browserUnavailable':
      return 'Install or enable a browser, then try again.';
    case 'alreadyInProgress':
      return 'This is already in progress. Try again when it has finished.';
    case 'notConnected':
    case 'importNotOffered':
      return 'This changed in the meantime. The list is up to date now.';
    case 'importFailed':
      return 'The import stopped. You can try again.';
    default:
      return 'Something went wrong. Please try again.';
  }
}

export function DataSourcesScreen({ configuration }: { configuration: RollaConfiguration }) {
  const [status, setStatus] = useState<RollaDataSourcesStatus | null>(null);
  const [progress, setProgress] = useState<RollaHistoricalImportProgress | null>(null);
  const [busy, setBusy] = useState(false);

  const refresh = useCallback(async () => {
    setStatus(await Rolla.getDataSources(configuration));
  }, [configuration]);

  useEffect(() => {
    refresh();
    const subs = [
      Rolla.addListener('onHistoricalImportProgress', (step) => {
        setProgress(step);
        if (step.phase !== 'started' && step.phase !== 'running') refresh();
      }),
      Rolla.addListener('onDataSourceConnectFinished', () => refresh()),
      AppState.addEventListener('change', (state) => {
        if (state === 'active') refresh();
      }),
    ];
    return () => subs.forEach((sub) => sub.remove());
  }, [refresh]);

  // Runs one call. A rejection is a transport failure, not a typed refusal.
  const act = async (source: RollaDataSource, call: () => Promise<RollaDataSourceError | undefined>) => {
    setBusy(true);
    try {
      const error = await call();
      if (error) Alert.alert(NAMES[source], errorText(error));
    } catch {
      Alert.alert(NAMES[source], errorText(undefined));
    } finally {
      setBusy(false);
      refresh();
    }
  };

  // Apple Health and Health Connect imports run in the foreground until the
  // terminal step. On Android, keep the screen on meanwhile (a keep-awake library).
  const offerImport = (info: RollaDataSourceInfo) => {
    const retry = info.historicalImport?.state === 'failed';
    Alert.alert(retry ? 'Try the import again?' : 'Import your history?', `Bring in your earlier ${NAMES[info.source]} data.`, [
      { text: 'Later', style: 'cancel' },
      { text: 'Skip', onPress: () => act(info.source, async () => (await Rolla.skipHistoricalImport(configuration, info.source)).error) },
      { text: retry ? 'Try again' : 'Import', onPress: () => act(info.source, async () => (await Rolla.startHistoricalImport(configuration, info.source)).error) },
    ]);
  };

  const connect = (source: RollaDataSource) =>
    act(source, async () => {
      const result = await Rolla.connectDataSource(configuration, source);
      if (result.outcome !== 'connected') return result.error; // set on 'failed' only
      const fresh = await Rolla.getDataSources(configuration);
      setStatus(fresh);
      const info = fresh.sources.find((s) => s.source === source);
      if (info?.historicalImport?.canStart) offerImport(info);
      return undefined;
    });

  const makePrimary = (source: RollaDataSource) =>
    act(source, async () => (await Rolla.setPrimaryDataSource(configuration, source)).error);
  const disconnect = (source: RollaDataSource) =>
    act(source, async () => (await Rolla.disconnectDataSource(configuration, source)).error);

  if (!status) return null;
  return (
    <ScrollView>
      {status.error && <Text>{errorText(status.error)}</Text>}
      {status.sources.map((info) => {
        const step = progress?.source === info.source ? progress : null;
        const running = step?.phase === 'started' || step?.phase === 'running';
        const history = info.historicalImport;
        const serverImport = !history?.canStart && (history?.state === 'queued' || history?.state === 'running');
        return (
          <View key={info.source}>
            <Text>{NAMES[info.source]}{info.isPrimary ? ' (main source)' : ''}</Text>
            {step && running && <Text>Importing {Math.round(step.fraction * 100)}%</Text>}
            {serverImport && <Text>Importing your history</Text>}
            {!info.isConnected && info.isAvailable && (
              <Button title="Connect" disabled={busy} onPress={() => connect(info.source)} />
            )}
            {info.isConnected && !info.isPrimary && (
              <Button title="Make main source" disabled={busy} onPress={() => makePrimary(info.source)} />
            )}
            {history?.canStart && !running && (
              <Button title={history.state === 'failed' ? 'Retry import' : 'Import history'} disabled={busy} onPress={() => offerImport(info)} />
            )}
            {info.isConnected && (
              <Button title="Disconnect" disabled={busy} onPress={() => disconnect(info.source)} />
            )}
          </View>
        );
      })}
    </ScrollView>
  );
}
```

## Types

Every type below is exported from the package. The unions mirror the native SDK enums by their raw values. `RollaConfiguration`, `RollaBranding` and their option unions are on the [Configuration](05-configuration.md) page.

### RollaCloseEvent

```ts
interface RollaCloseEvent {
  reason: RollaCloseReasonKind;  // see RollaCloseReason below
  detail?: string;               // present when reason is 'flutterRequested'
}
```

### RollaErrorEvent

```ts
interface RollaErrorEvent {
  code: string;                  // a native RollaError code, e.g. 'ENGINE_FAILED', 'INIT_FAILED', 'FLUTTER_ERROR'
  message: string;
  presentationFailed: boolean;   // true when the error ended a pending show()
}
```

### RollaSyncResult

```ts
type RollaSyncOutcome = 'success' | 'partial' | 'skipped' | 'failure' | 'unknown';
type RollaSyncSource = 'band' | 'appleHealth' | 'healthConnect' | 'garmin' | 'oura' | 'unknown';

type RollaSyncStream = 'heartRate' | 'hrv' | 'steps' | 'sleep' | 'weight' | 'bloodPressure' | 'workouts' | 'unknown';
type RollaSyncStreamStatus = 'uploaded' | 'noNewData' | 'failed' | 'permissionRequired' | 'unknown';

interface RollaSyncResult {
  outcome: RollaSyncOutcome;
  hasNewData: boolean;
  source: RollaSyncSource;
  startedAt?: string;            // ISO-8601
  lastSyncAt?: string;           // ISO-8601; 'success' and 'partial'
  skipReason?: RollaSyncSkipReason;  // 'skipped' only
  error?: string;                // 'failure' and 'partial'
  syncedData?: RollaSyncedHealthData;  // 'success' and 'partial'
  streamResults: RollaSyncStreamResult[];  // one per stream the sync attempted
}

interface RollaSyncStreamResult {
  stream: RollaSyncStream;
  status: RollaSyncStreamStatus;
  error?: string;                // 'failed' and 'permissionRequired' only; diagnostic text
}

interface RollaSyncedHealthData {
  source: RollaSyncSource;
  syncedDates: string[];         // 'YYYY-MM-DD'
  batteryLevel?: number;
  heartRate?: RollaSyncedStreamSummary;   // { count, from?, to?, total?, blocks?, minutes? }
  hrv?: RollaSyncedStreamSummary;
  steps?: RollaSyncedStreamSummary;
  sleep?: RollaSyncedStreamSummary;
  weight?: RollaSyncedStreamSummary;
  bloodPressure?: RollaSyncedStreamSummary;
  workouts?: RollaSyncedStreamSummary;
  samples?: RollaSyncedSamples;  // only with includeSamples; timestamps are epoch milliseconds; see Sleep samples below
}
```

#### Sleep samples

With `{ includeSamples: true }`, each entry of `syncedData.samples.sleep` is a sleep block `{ startTime, endTime, stage }`: `startTime` and `endTime` are epoch milliseconds, and `stage` is one of `'awake'`, `'light'`, `'deep'`, `'rem'` or `'sleeping'`. `'sleeping'`, new in 0.2.3, is sleep the source recorded without stages. `stage` is typed as `string`, so treat a value you do not know like `'sleeping'`.

### Activity payloads

```ts
interface RollaStartedActivity {
  activityId: string;
  type?: string;
  startTime?: string;            // ISO-8601
  origin: 'fresh' | 'crashRecovery' | 'unknown';
  catalogId?: string;
}

interface RollaCompletedActivity {
  activityId: string;
  phase: 'finished' | 'uploaded' | 'uploadFailed' | 'unknown';
  source: 'rolla' | 'manual' | 'unknown';
  catalogId?: string;
  type?: string;
  environment?: string;
  category?: string;
  totalDurationS?: number;
  totalDistanceM?: number;
  totalCalories?: number;
  startTime?: string;            // ISO-8601
  endTime?: string;              // ISO-8601
}

interface RollaRemovedActivity {
  activityId: string;
  reason: 'canceled' | 'deleted' | 'unknown';
}
```

### RollaBandInfo

```ts
interface RollaBandInfo {
  macAddress: string;
  name?: string;
  rssi?: number;
  deviceType?: string;
  batteryPercent?: number;
  firmwareVersion?: string;
  serialNumber?: string;
}
```

### Data source types

The types of the [Data Sources](#data-sources) methods and events. The wrapper adds `'unknown'` to the outcome, state, phase and stage unions (and `RollaDataSourceError` has its own) for a value this version does not know; `RollaDataSource` has no `'unknown'`.

```ts
type RollaDataSource = 'band' | 'garmin' | 'oura' | 'appleHealth' | 'healthConnect';

type RollaDataSourceError =
  | 'notInitialized' | 'unsupportedSource' | 'sourceDisabled' | 'notAvailable'
  | 'permissionDenied' | 'providerError' | 'invalidRequest' | 'browserUnavailable'
  | 'network' | 'server' | 'accessRequired' | 'alreadyInProgress' | 'notConnected'
  | 'importNotOffered' | 'importFailed' | 'providerCredentialsInvalid' | 'unknown';

type RollaHistoricalImportState =
  | 'notOffered' | 'eligible' | 'queued' | 'running' | 'completed' | 'failed' | 'skipped' | 'unknown';

interface RollaHistoricalImportInfo {
  state: RollaHistoricalImportState;
  from?: string;                 // ISO-8601; start of the window
  to?: string;                   // ISO-8601; end of the window
  canStart: boolean;
  errorCode?: string;            // the backend's error code for a failed import
}

interface RollaDataSourceInfo {
  source: RollaDataSource;
  isAvailable: boolean;          // supported on this platform and not in disabledDataSources
  isConnected: boolean;
  isPrimary: boolean;
  connectedAt?: string;          // ISO-8601
  lastSyncAt?: string;           // ISO-8601
  historicalImport?: RollaHistoricalImportInfo;
}

interface RollaDataSourcesStatus {
  primarySource?: RollaDataSource;
  sources: RollaDataSourceInfo[];
  error?: RollaDataSourceError;
  message?: string;              // diagnostic text
}

type RollaConnectOutcome = 'connected' | 'cancelled' | 'failed' | 'openedInBrowser' | 'unknown';

interface RollaConnectResult {
  source: RollaDataSource;
  outcome: RollaConnectOutcome;
  error?: RollaDataSourceError;  // 'failed' only
  message?: string;              // diagnostic text
  isPrimary: boolean;
  exerciseRoutePermissionMissing: boolean;
}

interface RollaConnectDataSourceOptions {
  setAsPrimary?: boolean;        // default true
}

interface RollaDataSourceActionResult {
  succeeded: boolean;
  error?: RollaDataSourceError;  // when succeeded is false
  message?: string;              // diagnostic text
}

type RollaHistoricalImportPhase =
  | 'started' | 'running' | 'completed' | 'failed' | 'skipped' | 'cloudStarted' | 'unknown';

type RollaHistoricalImportStage =
  | 'heartRate' | 'hrv' | 'steps' | 'sleep' | 'weight' | 'bloodPressure' | 'workouts' | 'unknown';

interface RollaHistoricalImportProgress {
  source: RollaDataSource;
  phase: RollaHistoricalImportPhase;
  stage?: RollaHistoricalImportStage;
  stageIndex?: number;           // zero-based index of stage out of stageCount
  stageCount?: number;
  fraction: number;              // 0 to 1
  from?: string;                 // ISO-8601
  to?: string;                   // ISO-8601
  anyDataImported: boolean;
  error?: RollaDataSourceError;
  message?: string;              // diagnostic text
}

interface RollaPrimarySourceChanged {
  previousSource: RollaSyncSource;
  currentSource: RollaSyncSource;
}
```

### RollaSubscription

```ts
interface RollaSubscription {
  remove(): void;
}
```

## Errors

Method promises reject with an `Error` carrying a `code`; `onError` carries the same code for errors raised by the native SDK. The wrapper's own codes come first, then the native `RollaError` codes pass through verbatim:

| `code` | Raised by | Meaning | Host App Recovery |
|--------|-----------|---------|-------------------|
| `INVALID_CONFIG` | `show`, `openScreen`, the detail-page calls, headless and data-source calls | An invalid configuration object, or a value the SDK does not know — a misspelled module, data source, language, transition, screen, metric, score or range, an unparsable color, a missing `token` or `partnerId` | Fix the value; TypeScript catches most of these at compile time |
| `ALREADY_PRESENTING` | `show` (wrapper or native) | `show()` called while another `show()` is pending or the SDK UI is on screen | Check `isPresenting()` before calling; `dismiss()` first if needed |
| `NO_PRESENTER` (iOS) / `NO_ACTIVITY` (Android) | `show`, `openScreen`, the detail-page calls; `connectDataSource` (Android only) | No view controller or foreground activity to present from | Call from a mounted, settled screen — see [Code Integration](04-code-integration.md#present-the-sdk) |
| `NO_ACTIVE_SESSION` | `updateToken`, `clearSession` | The engine is cold, so there is no session to update or clear | `updateToken`: pass the newest pair in your next configuration. `clearSession`: pass the configuration so the wrapper warms the engine first |
| `UPDATE_TOKEN_FAILED` / `CLEAR_SESSION_FAILED` | `updateToken`, `clearSession` | The native SDK reported a failure without a code of its own (Android always; iOS passes the SDK's `RollaError` code through when it has one) | Inspect `message`; retry |
| `SHOW_FAILED` | `show` | The native SDK failed to launch without a more specific code | Inspect `message`; retry, then `destroyEngine()` and re-initialize |
| `ENGINE_FAILED` | native | Flutter engine failed to start | Retry after a delay. If persistent, `destroyEngine()` and re-initialize. Check device memory |
| `INIT_FAILED` | native | SDK init failed — `message` explains why | Common causes: invalid credentials, network failure, expired token. Verify the configuration and retry |
| `FLUTTER_ERROR` | native | Internal Flutter error. `message` carries the SDK's own code, for example `INVALID_RESPONSE` when a headless or data-source answer could not be read | Log code and message. Retry. If persistent, `destroyEngine()` and re-init. Report to Rolla support with the code |
| `INVALID_CONTEXT` | native | The presenting view controller or activity was not in a valid state | Present from a screen that is on screen and resumed |
| `UNDERLYING_ERROR` | native | Wraps a platform-native error | Inspect `message`; handle based on the underlying cause |
| `UNKNOWN` | native | Unrecognized error | Log all details. Retry. Report to Rolla support if persistent |

The wrapper's own codes reject the promise only; the native codes reject the pending `show()` **and** arrive through `onError` (with `presentationFailed: true` when they ended a presentation). The native codes and their meaning are the same as on the native platforms — see [iOS RollaError](../ios/10-api-reference.md#rollaerror) and [Android RollaError](../android/08-api-reference.md#rollaerror).

## RollaCloseReason

```ts
type RollaCloseReasonKind =
  | 'flutterRequested'
  | 'hostNavigationBack'
  | 'hostModalDismiss'
  | 'programmatic'
  | 'hostStackReplaced'
  | 'unknown';
```

When each reason is triggered:

| Close Reason | When Triggered |
|-------------|----------------|
| `'flutterRequested'` | The SDK's internal UI initiated the close (e.g. the user tapped close/done). The optional `detail` may provide context |
| `'hostNavigationBack'` | The user pressed the back gesture or navigation back (Android) |
| `'hostModalDismiss'` | The user dismissed the SDK UI via the swipe-down gesture, or the view controller it was presented on was dismissed (iOS) |
| `'programmatic'` | Your app called `dismiss()` |
| `'hostStackReplaced'` | Your app replaced the navigation stack while the SDK was presenting |
| `'unknown'` | The close reason could not be determined |

---

**Previous:** [Engine Lifecycle](07-engine-lifecycle.md) | **Next:** [Troubleshooting](09-troubleshooting.md) | **Home:** [README](README.md)
