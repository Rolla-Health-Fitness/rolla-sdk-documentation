# API Reference

The public Dart surface of `rolla_sdk` 0.2.3. Everything below is exported from the package root:

```dart
import 'package:rolla_sdk/rolla_sdk.dart';
```

**On this page:** [`RollaSDK`](#rollasdk) · [`RollaSdkHome`](#rollasdkhome) · [Host-driven navigation](#host-driven-navigation) · [Notification taps](#notification-taps) · [Headless calls](#headless-calls) · [Data sources](#data-sources) · [Types & enums](#types--enums) · [Other exports](#other-exports) · [Not available in Flutter](#not-available-in-flutter)

## `RollaSDK`

Static entry point. Initialize once, then render `RollaSdkHome`.

### `RollaSDK.initializeWithToken(...)`

Initializes the SDK with the tokens obtained from the Rolla auth API. Must complete before you render `RollaSdkHome`. Calling it again disposes the previous instance and re-initializes; a different `userId` first clears the previous user's local caches. Throws `ArgumentError` when neither `userId` nor the token's `sub` claim identifies a user.

```dart
static Future<void> initializeWithToken({
  required String accessToken,
  required String userId,
  required String partnerId,
  RollaEnvironment environment = RollaEnvironment.production,
  String? baseUrl,
  String? refreshToken,
  Future<TokenRefreshResult?> Function()? onTokenExpired,
  VoidCallback? onLogout,
  VoidCallback? onSessionExpired,
  VoidCallback? onRequestDismiss,
  Duration? tokenExpiresIn,
  bool hideBottomNavigation = false,
  bool showAddButton = true,
  bool showBackButton = false,
  bool showOptionsButton = true,
  bool showGoalsSection = false,
  bool showDataSourceScreens = true,
  bool removeRollaBandReferences = true,
  bool showAccountSettings = false,
  bool? isProfileComplete,
  String? oauthCallbackScheme,
  RollaLanguage? language,
  Set<RollaDisabledModule> disabledModules = const {},
  Set<RollaDataSource> disabledDataSources = const {},
  Branding? branding,
  void Function(RollaAccessStatus status)? onAccessChanged,
})
```

`onAccessChanged` is reserved for partners for whom Rolla has enabled access codes; leave it unset. Every other parameter is described in [Configuration → `initializeWithToken` parameters](05-configuration.md#initializewithtoken-parameters); the callbacks in [Code Integration](04-code-integration.md) and [Token Management](06-token-management.md).

### Session & Tokens

| Member | Description |
|--------|-------------|
| <code>static&nbsp;bool&nbsp;get&nbsp;isInitialized</code> | Whether an SDK instance exists. It turns `true` partway through `initializeWithToken` and is not reactive, so gate rendering on your own completion flag or the awaited future, not on this |
| <code>static&nbsp;Future&lt;bool&gt;&nbsp;updateToken({required&nbsp;String&nbsp;accessToken,&nbsp;String?&nbsp;refreshToken,&nbsp;Duration?&nbsp;expiresIn})</code> | Push fresh credentials — a proactive push, or the pair you refreshed elsewhere. Returns `false` when the SDK kept a newer pair it already held, or is not initialized. See [Token Management → Pushing a new token](06-token-management.md#pushing-a-new-token) |
| <code>static&nbsp;Future&lt;void&gt;&nbsp;logout()</code> | Sign the user out of the SDK: removes the tokens, cached profile, per-user caches and the SDK's other storage keys, leaving your app's own entries alone, and disposes the SDK instance. Works on a cold start too. Call when your user logs out of your app — see [Token Management → Logging out](06-token-management.md#logging-out) |
| <code>static&nbsp;Future&lt;void&gt;&nbsp;clearDeletedAccountGroupData()</code> | After your app deleted the user's account itself, erases that account's indoor group-session data on the device. Call while the SDK is initialized, before `logout()` — see [Token Management → Account deletion](06-token-management.md#account-deletion) |

### Navigation & Headless

| Member | Description |
|--------|-------------|
| <code>static&nbsp;Future&lt;RollaOpenScreenStatus&gt;&nbsp;openScreen(RollaScreen&nbsp;screen)</code> | Open the SDK UI directly on a specific screen — see [Host-driven navigation](#host-driven-navigation) |
| `openActivityReview`, `openMetricDetail`, `openScoreDetail` | Open a workout's review, a metric's or a score's detail page directly — see [Detail pages](#detail-pages) |
| <code>static&nbsp;Future&lt;RollaSyncResult&gt;&nbsp;syncHealthData({bool&nbsp;includeSamples&nbsp;=&nbsp;false,&nbsp;bool&nbsp;requestPermissions&nbsp;=&nbsp;false})</code> | Headless sync of the user's primary data source — see [`syncHealthData`](#synchealthdata) |
| <code>static&nbsp;Future&lt;BandBatteryResult&gt;&nbsp;getBandBatteryLevel()</code> | Headless live battery read from the paired Rolla Band — see [`getBandBatteryLevel`](#getbandbatterylevel) |
| <code>static&nbsp;Future&lt;PairedBandResult&gt;&nbsp;getPairedBandInfo()</code> | Headless paired-band query, zero Bluetooth — see [`getPairedBandInfo`](#getpairedbandinfo) |
| `getDataSources`, `connectDataSource`, `disconnectDataSource`, `setPrimaryDataSource`, `startHistoricalImport`, `skipHistoricalImport`, `dataSourceConnectFinished`, `historicalImportProgress` | Connect data sources and run the historical import from your own screens — see [Data sources](#data-sources) |
| <code>static&nbsp;Future&lt;void&gt;&nbsp;handleInsightGenerationPush({required&nbsp;String&nbsp;trigger,&nbsp;required&nbsp;String&nbsp;status})</code> | Forward a Rolla data-only FCM push (`{ trigger, status }`). `complete` refreshes the insights feed; any other status asks the backend for the generation state, so the feed's indicator for an insight in progress appears sooner (it does not depend on the push). Only relevant if your app owns Firebase Messaging and forwards Rolla pushes |

> **Advanced:** `RollaSDK.initialize(config: RollaSDKConfig(...))` lets you supply a custom `RollaAuthProvider` instead of a token. Most integrations should use `initializeWithToken`; the configuration options above are only supported via `initializeWithToken`. The other public statics on `RollaSDK` (`instance`, `reset`, the `set…` methods, `runDeliberateLogout`, the configuration getters and the rest) are not part of the integration this guide describes — do not call them.

## `RollaSdkHome`

The single widget that renders the entire SDK experience. It builds its **own** `MaterialApp.router`, so do not wrap it in another `MaterialApp` — render it directly from a route, as your authenticated root, or behind a `FutureBuilder` (see [Code Integration → Placing `RollaSdkHome`](04-code-integration.md#placing-rollasdkhome)).

```dart
const RollaSdkHome({
  Key? key,
  required String userId,      // must equal the userId passed to initializeWithToken
  bool isNativeModal = false,  // internal; leave false
})
```

```dart
// After initializeWithToken() completes:
return RollaSdkHome(userId: user.id);
```

`userId` must equal the value passed to `initializeWithToken`; a different value switches the SDK to another user's local storage. On mount it evaluates the mandatory startup gates (profile onboarding, consent, permissions, data-source connection) and shows whichever applies before Home. It also detects an activity interrupted by a crash and offers to resume, save or discard it.

Your app's own deep links stay yours. While `RollaSdkHome` is on screen, its router also sees a link that opens your app, such as `yourapp://auth/sign-up`; the SDK lands on Home, or keeps a mandatory startup step in place, and leaves the link to your app's own handling. Send the user to an SDK screen with [`openScreen`](#openscreen).

## Host-Driven Navigation

### `openScreen`

```dart
static Future<RollaOpenScreenStatus> openScreen(RollaScreen screen)
```

Navigates the SDK UI to a specific screen — for example from your own menu entries. The opened screen becomes the **root of the SDK UI**, so back returns the user straight to your app through `onRequestDismiss`, never to an SDK Home they did not visit. Each subsequent call replaces the root with the new screen; `RollaScreen.home` restores the regular Home entry point.

The router lives inside `RollaSdkHome`, so the call needs the widget on screen. If it is not mounted yet — typically because you call `openScreen` and push your SDK route in the same tap — the request waits up to 27 seconds for `RollaSdkHome` to mount and settle its startup gates, then resolves:

```dart
final status = await RollaSDK.openScreen(RollaScreen.insights);
if (status != RollaOpenScreenStatus.opened) {
  debugPrint('Not opened: ${status.name}');
}
```

Pass `onRequestDismiss` whenever you use `openScreen`, even with `showBackButton` off: it is how the opened screen's back affordance exits to your app.

### Detail pages

```dart
static Future<RollaOpenScreenStatus> openActivityReview(String activityId)
static Future<RollaOpenScreenStatus> openMetricDetail(RollaMetric metric, {RollaDetailRange range = RollaDetailRange.day})
static Future<RollaOpenScreenStatus> openScoreDetail(RollaScore score, {RollaDetailRange range = RollaDetailRange.day})
```

Open a workout's review, a health metric's detail page or a score's detail page directly. They work as `openScreen` does: the page becomes the root of the SDK UI, so back returns the user straight to your app through `onRequestDismiss`, and they resolve to the same `RollaOpenScreenStatus`; a newer request through any of the four calls supersedes an older one. `openActivityReview` takes the workout's backend id as the Rolla API returns it. The SDK looks for the workout on the device first, then asks the backend; a workout that is not the user's, does not exist, or cannot be loaded (offline and not on the device) resolves ``notFound`` and opens nothing. Deleting the workout from a review opened this way closes the SDK UI and returns to your app. Like `openScreen`, they need `RollaSdkHome` on screen and wait for it the same way.

| Type | Values |
|------|--------|
| `RollaMetric` | `steps`, `activeCalories`, `activePoints`, `moveHours`, `sleep`, `restingHeartRate`, `hrv` |
| `RollaScore` | `health`, `activity`, `readiness`, and the sub-scores `steps`, `moveHours`, `activePoints`, `sleep`, `restingHeartRate`, `hrv` |
| `RollaDetailRange` | `day` (default, today), `sevenDays`, `thirtyDays`, `year` (each counting today). The user can switch the period on the page |

```dart
final status = await RollaSDK.openActivityReview(workout.id);
if (status == RollaOpenScreenStatus.notFound) showWorkoutUnavailable();
await RollaSDK.openMetricDetail(RollaMetric.sleep, range: RollaDetailRange.sevenDays);
```

### `RollaScreen`

The screens your app can open directly — a deliberate whitelist:

| Value | Opens |
|-------|-------|
| `activities` | The Activities tab — the dashboard of the user's workouts (Active Points, weekly progress, training, recent activities, records), opened as the SDK root with a titled app bar and back |
| `activityHistory` | The activity history list — every recorded activity with month/day filtering |
| `goals` | The goals editor |
| `home` | The SDK Home screen — restores Home as the root, with its usual bottom navigation and back-to-host button |
| `insights` | The insights feed — requires the insights module to be enabled (see [`RollaDisabledModule`](05-configuration.md#rolladisabledmodule)) |
| `nutrition` | The Nutrition tab, opened as the SDK root — requires the nutrition module to be enabled. When the profile lacks an input for the calorie budget, it asks for it first, as the tab does |
| `resume` | No navigation at all: the SDK exactly as the user left it. Never `blockedByGate` or `screenDisabled`; resolves `opened` once `RollaSdkHome` is attached |

0.2.2 adds `activities` (0.2.0 added `nutrition`), so an exhaustive `switch` over `RollaScreen` needs those cases, or a `default` branch.

### `RollaOpenScreenStatus`

Every outcome is a typed status — the call never throws:

| Status | Meaning |
|--------|---------|
| `opened` | The SDK UI is on the requested screen |
| `notInitialized` | `initializeWithToken` has not completed. Nothing was opened |
| `screenDisabled` | The screen's module is in `disabledModules` (e.g. `insights` or `nutrition` with its module disabled) — nothing was opened |
| `blockedByGate` | A mandatory startup step (onboarding, consent, permissions, data-source connection), or the access lock screen, is in front of the user. The SDK kept that step in place; the request is not retried |
| `uiUnavailable` | `RollaSdkHome` did not mount within the wait — nothing was opened. Push your SDK route right after calling |
| `superseded` | A newer `openScreen` request replaced this one while waiting for the UI — only the latest request is honored |
| `notFound` | [`openActivityReview`](#detail-pages) only: the workout is not the user's or could not be loaded — nothing was opened |

## Notification Taps

The SDK posts its own notifications (a workout in progress on Android, the inactivity reminder, the band battery warning, a background-location warning) and handles a tap on any of them itself — there is no API to call. On iOS this needs your `AppDelegate` to be the notification-center delegate, one line described in [Permissions & Entitlements → Notification Delegate](03-permissions.md#notification-delegate):

| Notification | When the SDK posts it | Tap leads to |
|--------------|-----------------------|--------------|
| **Background tracking disabled** | The SDK UI leaves the foreground mid-workout and *Always* location is missing | The OS app-settings page, opened by the SDK |
| **Stay on track** (inactivity reminder) | Two calendar days after the SDK was last opened, at 10:00 — every open of the SDK re-arms it | The insights feed, or Home when the insights module was disabled at the time the reminder was scheduled |
| **Battery low** (band battery warning) | At most once a day, when a battery reading before 18:00 shows the band at 20% or heading there before midnight | Home |
| **Workout in progress** / **Location Tracking** (Android only — the foreground-service notifications) | For the whole of a Bluetooth or GPS workout | The live workout, exactly as the user left it |

A screen target is routed through `openScreen` under the hood, so it is subject to the same rule: a tap that cold-launched the app is kept until `initializeWithToken` has run, and from then the SDK waits up to 27 seconds for `RollaSdkHome` to be on screen. With `RollaSdkHome` as your authenticated root ([Option B](04-code-integration.md#option-b--make-it-your-apps-root)) every tap lands; with the SDK on a pushed route, a tap opens your app and the navigation is dropped unless your app presents the SDK on launch.

> **If your app also uses `flutter_local_notifications`**, both share the plugin's single instance and its single tap callback: whichever calls `initialize` last receives all taps, the SDK's included. Running your own local notifications alongside the SDK is not supported — tell Rolla if you need it.

## Headless Calls

Three methods run **headlessly** — no `RollaSdkHome` needs to be on screen, only `initializeWithToken` must have completed (before that, `getBandBatteryLevel` reports `noBandPaired`, `getPairedBandInfo` reports `unknown` and `syncHealthData` is `skipped` with `notInitialized` — check your own init state first). Because there is no SDK UI to prompt from, **your app owns OS permissions**: when one is missing, the methods return a typed reason instead of prompting, unless you call `syncHealthData` with [`requestPermissions`](#asking-for-a-missing-permission); the one prompt the SDK raises unasked is the notification permission, at `initializeWithToken`. They never throw; a transport failure is reported in the result.

### `syncHealthData`

```dart
static Future<RollaSyncResult> syncHealthData({bool includeSamples = false, bool requestPermissions = false})
```

Runs a full sync of the user's primary data source (band over BLE, Apple Health, or Health Connect) and returns a typed [`RollaSyncResult`](#rollasyncresult):

| Field | Meaning |
|-------|---------|
| `outcome` | `success`, `partial` (at least one stream failed, but new data still reached the server — see `streamResults`), `skipped` (expectedly did nothing — see `skipReason`), or `failure` (see `error` — also when streams failed and no new data reached the server) |
| `didRun` | Whether the sync ran — `true` on `success` and `partial` |
| `hasNewData` | Whether anything new was uploaded (`success`; always `true` on `partial`) |
| `source` | `band`, `appleHealth`, `healthConnect`, `garmin`, `oura`, or `unknown` |
| `startedAt` / `lastSyncAt` | When the sync started / completed on the device — together they give the sync duration. `startedAt` is `null` for `skipped` (nothing ran) and on overlapping syncs; `lastSyncAt` is set only on `success` and `partial` |
| `skipReason` | `noBandPaired`, `bandNotConnected` (a band is paired but couldn't be reached right now), `alreadyInProgress`, `serverSideSource` (Garmin/Oura sync server-side), `bluetoothPermissionRequired`, `bluetoothUnavailable`, `appleHealthPermissionRequired`, `healthConnectPermissionRequired`, `notInitialized`, `offline`, `accessRequired` (the user is locked out by access codes, an optional per-partner backend setting; your app never receives this value unless you asked Rolla to enable access codes for your users, so an empty `case` in an exhaustive `switch` is enough) |
| `error` | A `Failure` with a `message`, set on `failure` and `partial`. When streams failed, it is the first failed stream's error; each failed stream's own error is in `streamResults` |
| `syncedData` | Per-stream summary of what was uploaded; pass `includeSamples: true` to also receive the raw sample lists. `null` on `skipped` and `failure`, so a band sync where every stream failed reports no battery level — use [`getBandBatteryLevel`](#getbandbatterylevel) |
| `streamResults` | One `RollaSyncStreamResult` per stream the sync attempted, in upload order. `stream`: `heartRate`, `hrv`, `steps`, `sleep`, then `weight`, `bloodPressure`, `workouts` for Apple Health and Health Connect. `status`: `uploaded` (new data reached the server), `noNewData` (nothing new to upload), `failed` (reading or uploading failed), `permissionRequired` (needs a permission your app has not granted). `error`, a `Failure` on `failed` and `permissionRequired`, says what failed or which permission is missing. Empty when no stream ran — `skipped`, a failure before any stream started, Garmin/Oura refreshes |

#### Asking for a missing permission

By default a sync only checks permissions: when the one its source needs is missing, it ends as `skipped` with `healthConnectPermissionRequired`, `appleHealthPermissionRequired` or `bluetoothPermissionRequired`. With `requestPermissions: true` the SDK asks the member for that permission first (Health Connect's permission screen, Apple Health's sheet, or the Android Bluetooth dialog for a Rolla device) and syncs once it is granted. A member who declines Health Connect or Bluetooth gets the same `skipped` reason, and so does one who has declined often enough that Android no longer shows the dialog, so keep a way to send them to the system settings. Apple Health is the exception: Apple hides whether the member allowed reading, so after its sheet the sync runs either way and a member who allowed nothing gets a sync with no new data.

```dart
// From a screen the member is looking at, for example your home page.
final result = await RollaSDK.syncHealthData(requestPermissions: true);
```

Leave it off for a sync started in the background: no prompt can show there. A Bluetooth radio that is switched off is not a permission and still ends as `bluetoothUnavailable`. On Android 11 and older a Rolla device also needs location access, which this does not ask for. The option covers the access the source cannot sync without; a single stream reported as `permissionRequired` in `streamResults` is still yours to request. Available from 0.2.4.

**Reading `streamResults`.** A `permissionRequired` stream does not change the outcome: a sync whose other streams uploaded or had no new data is still `success`. The SDK cannot prompt during a sync, so request the permission from your app and the stream syncs from then on. HealthKit hides read denials, so a type whose read access is withheld reports `noNewData`, not `permissionRequired`. A `failed` stream is retried on every sync — one that fails for the same reason each time stays `failed` until the cause is fixed — and can still have uploaded part of its data: Health Connect steps upload day by day and workouts one at a time, and the accepted part is in `syncedData`. `error.message` is diagnostic text, not stable — don't parse it. Later versions may add values to `RollaSyncStream` and `RollaSyncStreamStatus`, so keep a `default` branch when switching over them.

```dart
final result = await RollaSDK.syncHealthData();
switch (result.outcome) {
  case RollaSyncOutcome.success:
  case RollaSyncOutcome.partial: // a stream failed, but new data still reached the server
    debugPrint('Synced ${result.source.name}: ${result.syncedData?.syncedDates}');
  case RollaSyncOutcome.skipped:
    debugPrint('Skipped because ${result.skipReason?.name}');
  case RollaSyncOutcome.failure:
    debugPrint('Failed: ${result.error?.message}');
}
for (final entry in result.streamResults) {
  if (entry.status == RollaSyncStreamStatus.failed) {
    debugPrint('${entry.stream.name} failed: ${entry.error?.message}');
  }
}
```

### Apple Health in the background

Available from 0.2.4, iOS only, and optional. With the HealthKit Background Delivery entitlement ([Permissions & Entitlements → Entitlements](03-permissions.md#entitlements)), iOS wakes your app when a watch or another app saves data to Apple Health, and the SDK runs the same sync as `syncHealthData()` with no UI, so a finished workout reaches Rolla without the user opening your app. Without the entitlement nothing changes.

There is nothing to call. One thing is yours: when iOS has to launch your app for a wake, no frame is drawn and no widget is built, so `RollaSDK.initializeWithToken` must run from `main()` for a signed-in user, not only from a widget:

```dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  final session = await sessionStore.read();       // your own signed-in check
  if (session != null) {
    await RollaSDK.initializeWithToken(/* the same arguments as on screen */);
  }
  runApp(const MyApp());
}
```

A wake that finds no session within 25 seconds is dropped, and its data is read by the next sync.

The SDK turns the delivery on while Apple Health is the user's primary data source and off when that changes or the user logs out. Wakes that arrive while your app is on screen are ignored, as the SDK syncs there anyway. iOS decides the timing: workouts, sleep, weight and blood pressure usually arrive within minutes, steps at most hourly, with heart rate, HRV and resting heart rate read on every wake. Nothing is delivered while the phone is locked, since Health data cannot be read then. The next sync reads whatever a wake missed. The result of a background sync is not delivered to Dart. Health Connect has no counterpart: Android does not notify apps of new Health Connect data.

### `getBandBatteryLevel`

```dart
static Future<BandBatteryResult> getBandBatteryLevel()
```

A **live BLE read** from the paired Rolla Band — the band must be reachable. Returns `status` and `level`: a percentage in `level` when `status` is `BandBatteryStatus.available`, otherwise a documented reason (`noBandPaired`, `bandNotConnected`, `bluetoothUnavailable`, `bluetoothPermissionRequired`, `notRollaDevice` — reserved, not currently returned — or `unknownError`). Never a stale value reported as live.

### `getPairedBandInfo`

```dart
static Future<PairedBandResult> getPairedBandInfo()
```

Answers "does this account currently have a Rolla Band?" with **zero Bluetooth** — no scan, no connect, no BLE permission; works with Bluetooth off. Returns `status` and `band`:

| Status | Meaning |
|--------|---------|
| `PairedBandStatus.bandPaired` | A band is paired — `band` carries its MAC address plus the last cached battery, firmware and serial, each `null` if the SDK hasn't read the band recently |
| `PairedBandStatus.noBandPaired` | The user's profile confirms no band is paired |
| `PairedBandStatus.unknown` | Could not be determined (offline with no local record) — reported instead of guessing |

The lookup is network-first: the profile is the authoritative pairing record, so a band unpaired remotely from another device is reported correctly. This is a pairing-state query, not a link-state one.

```dart
final paired = await RollaSDK.getPairedBandInfo();
if (paired.isPaired) {
  debugPrint('Band: ${paired.band!.macAddress}');
}
```

## Data Sources

Build your own screens for connecting Garmin, Oura, Apple Health and Health Connect, and for the historical import offer and its progress, while the SDK does the work: the provider's sign-in or the health permission, registering the connection, and reading and uploading the history. Pass [`showDataSourceScreens: false`](05-configuration.md#data-source-screens) so the SDK UI does not offer its own.

> **The Rolla device is not supported in a custom data sources UI.** Your screens connect Garmin, Oura, Apple Health and Health Connect only. A call with `RollaDataSource.band` answers `RollaDataSourceError.unsupportedSource`, and the device is not in `sources`. Pairing, device status and unpairing stay in the SDK UI.

The calls need only `initializeWithToken`; `RollaSdkHome` does not have to be on screen. They never throw: a refusal is a typed [`RollaDataSourceError`](#rolladatasourceerror) on the result, so you can word each case your own way, and `notInitialized` before `initializeWithToken` completes.

| Member | Description |
|--------|-------------|
| <code>static&nbsp;Future&lt;RollaDataSourcesStatus&gt;&nbsp;getDataSources()</code> | Each source's connection, which one is primary, and its historical import state |
| <code>static&nbsp;Future&lt;RollaConnectResult&gt;&nbsp;connectDataSource(RollaDataSource&nbsp;source,&nbsp;{bool&nbsp;setAsPrimary&nbsp;=&nbsp;true})</code> | Connect a source |
| <code>static&nbsp;Future&lt;RollaDataSourceActionResult&gt;&nbsp;disconnectDataSource(RollaDataSource&nbsp;source)</code> | Disconnect a source; when it was primary, another connected source becomes primary (see [How connections behave](#how-connections-behave)) |
| <code>static&nbsp;Future&lt;RollaDataSourceActionResult&gt;&nbsp;setPrimaryDataSource(RollaDataSource&nbsp;source)</code> | Make a connected source the primary one |
| <code>static&nbsp;Future&lt;RollaHistoricalImportProgress&gt;&nbsp;startHistoricalImport(RollaDataSource&nbsp;source)</code> | Start the import offered for a connected source, after the user accepts your offer, or run a failed import again; completes with the terminal step |
| <code>static&nbsp;Future&lt;RollaDataSourceActionResult&gt;&nbsp;skipHistoricalImport(RollaDataSource&nbsp;source)</code> | Decline the offer, or a failed import offered again. A skipped import can be offered again |
| <code>static&nbsp;Stream&lt;RollaConnectResult&gt;&nbsp;get&nbsp;dataSourceConnectFinished</code> | The result of every `connectDataSource` call as it ends, and of a Garmin / Oura connect the SDK finished at start (see [How connections behave](#how-connections-behave)). Works before `initializeWithToken`; a result finished at start while nothing listens is kept for the first listener. Connects made in the SDK UI do not appear |
| <code>static&nbsp;Stream&lt;RollaHistoricalImportProgress&gt;&nbsp;get&nbsp;historicalImportProgress</code> | Every step of every historical import, whether your app or the SDK's own offer started it. Empty until `initializeWithToken`; listen again after a re-initialization |

### Before you start

- **Apple Health (iOS):** the `NSHealthShareUsageDescription` key and the HealthKit capability — see [Permissions → Info.plist](03-permissions.md#infoplist) and [Entitlements](03-permissions.md#entitlements).
- **Health Connect (Android):** a `FlutterFragmentActivity` and the Health Connect manifest entries — see [Permissions → Host Activity](03-permissions.md#host-activity) and [AndroidManifest.xml](03-permissions.md#androidmanifestxml).
- **Garmin and Oura:** pass [`oauthCallbackScheme`](05-configuration.md#initializewithtoken-parameters), the `app_scheme` Rolla configures for your partner account, so the sign-in runs in an in-app session and returns by itself. iOS needs no URL scheme registration; Android registers the same scheme on `flutter_web_auth_2`'s `CallbackActivity` — see [Permissions → Garmin and Oura Sign-In Return](03-permissions.md#garmin-and-oura-sign-in-return-oauthcallbackscheme).
- **Connect results:** listen to `dataSourceConnectFinished` from a place that lives for the whole app session, so a connect the SDK finishes at start reaches your UI.

### The flow

1. Read `getDataSources` and show each source whose `isAvailable` is `true` (supported on this platform and not in `disabledDataSources`).
2. On tap, call `connectDataSource`. For Garmin and Oura the sign-in runs in an in-app session when [`oauthCallbackScheme`](05-configuration.md#initializewithtoken-parameters) is set; without it the sign-in opens in the browser, the result is `openedInBrowser`, and the connection completes there, so read `getDataSources` again when your app resumes.
3. Read `getDataSources` again. A source whose `historicalImport?.canStart` is `true` can be offered an import: show your offer, then call `startHistoricalImport` or `skipHistoricalImport`. When its `state` is `failed`, the last import stopped with an error, so word the offer as a retry. The SDK never starts an import on its own.
4. Follow the import on `historicalImportProgress`.

The SDK has no API for source names or logos: use your own copy and assets, and follow each provider's brand guidelines.

```dart
final connect = await RollaSDK.connectDataSource(RollaDataSource.oura);
switch (connect.outcome) {
  case RollaConnectOutcome.connected:
    final status = await RollaSDK.getDataSources();
    if (status[RollaDataSource.oura]?.historicalImport?.canStart ?? false) {
      showImportOffer(RollaDataSource.oura); // your screen; calls startHistoricalImport on accept
    }
  case RollaConnectOutcome.failed:
    showError(connect.error); // e.g. permissionDenied, network
  default:
    break;
}
```

### How connections behave

- **Closing the sign-in or the permission screen.** `cancelled` comes from the Garmin and Oura sign-in only (and from a sign-in the system interrupted, below). If the user closes the Garmin or Oura sign-in after Rolla already has the connection, the answer is `connected`. Closing the Health Connect permission screen answers `permissionDenied`; Apple Health answers `connected` (see below).
- **The in-app sign-in.** `browserUnavailable` happens only without `oauthCallbackScheme`, when no browser could open the sign-in. With the scheme set, an in-app sign-in that fails to open or complete without a known reason answers `unknown`.
- **One connect per source at a time.** A second `connectDataSource` for a source whose connect is still running answers `alreadyInProgress`; different sources can connect side by side. Connecting a source that is already connected runs the sign-in or the permission request again.
- **`setAsPrimary` with the browser flow.** With `openedInBrowser`, `setAsPrimary` is not applied: call `setPrimaryDataSource` once the connection shows in `getDataSources`.
- **Health Connect not installed.** `isAvailable` is `true` for Health Connect on Android even when Health Connect is not installed; the connect then answers `notAvailable`.
- **Disconnecting the primary source.** The first other connected Garmin, Oura, Apple Health or Health Connect source becomes primary; a Rolla device is never promoted. If that step fails the disconnect still reports success, so read `getDataSources` again after a disconnect. A disconnect while that source's import runs is refused at once with `alreadyInProgress`.
- **A sign-in the system interrupted.** If the system closes your app while the Garmin or Oura sign-in is open (Android does under memory pressure), the `connectDataSource` future never completes. The next time `initializeWithToken` runs for the same user, within an hour, the SDK finishes that connect: `connected` when Rolla's backend has the source (made primary if the call asked for it), otherwise `cancelled`. The result goes to `dataSourceConnectFinished` only, once.
- **A refused Health Connect permission** completes with `permissionDenied`. After repeated refusals Android stops showing the permission screen, and the connect completes with the same `permissionDenied` at once. Either way the SDK cannot ask again: send the user to Health Connect's settings yourself, then connect again.
- **Apple Health permissions.** HealthKit does not tell apps whether the user refused read access, so an Apple Health connect completes with `connected` even when the user turned every type off; its data then does not arrive. Apple Health never answers `permissionDenied`.
- **Disconnecting Apple Health or Health Connect** removes the connection at Rolla only; the system permissions stay granted. `getDataSources` shows Rolla's record of the connection, not the system permission state.
- **The Rolla device** is not in `sources`; see the [note above](#data-sources). `primarySource` can still be `RollaDataSource.band` for a user who paired a device in the SDK UI.

### Historical import

Garmin and Oura imports run on Rolla's servers: on success `startHistoricalImport` completes with `cloudStarted`, the only step these imports send, and the import's state then shows in `getDataSources`; a refusal from Rolla's backend sends `failed`. An Apple Health or Health Connect import runs on the device, **in the foreground**: keep your progress screen up until the terminal step (the SDK keeps the screen on while the run lasts). It sends `started`, `running` steps and one terminal step on `historicalImportProgress`:

```dart
final sub = RollaSDK.historicalImportProgress.listen((step) {
  setState(() => _progress = step.fraction);
});
final result = await RollaSDK.startHistoricalImport(RollaDataSource.appleHealth);
await sub.cancel();
```

| Phase | Meaning |
|-------|---------|
| `started` | The backend accepted the import; `from` / `to` carry the window it accepted |
| `running` | Reading and uploading; `stage` is the kind of data being read (`heartRate`, `hrv`, `steps`, `sleep`, `weight`, `bloodPressure`, `workouts`, in that order), `stageIndex` / `stageCount` its position, `fraction` the overall progress from 0 to 1 |
| `completed` | Every stage finished; `anyDataImported` says whether anything reached the server |
| `failed` | Refused or stopped; `error` says why (`importFailed` when the run stopped, with `stage` where it stopped). `anyDataImported` is set here too: what a failed import uploaded stays |
| `skipped` | The user declined the offer: `skipHistoricalImport` sends this step, for every source |
| `cloudStarted` | Garmin / Oura: the import runs on the server |

`historicalImport?.canStart` is `true` while an import is offered and its window `from` / `to` is known: its `state` is `eligible` (not answered yet), `skipped` (declined, and offered again) or `failed` (the last import stopped with an error). It is also `true` while an Apple Health or Health Connect import is running or was interrupted (the app was closed mid-run, see below); a start then joins or continues it. Start or skip only then; otherwise both answer `importNotOffered`. For a failed import, `startHistoricalImport` runs the same window again and `skipHistoricalImport` declines it; `errorCode` stays set while the failed import is offered. The SDK's own screens offer a failed import again as a retry, from the source's Import history action, and never open that offer by themselves. A second `startHistoricalImport` while a run for the same source is going joins that run. If the app is closed mid-run, the import stays in progress on the server, `canStart` turns `true` again, and the next `startHistoricalImport` continues the same window. `startHistoricalImport` never answers `alreadyInProgress`: a second start joins the running import. A `skipHistoricalImport` while the import runs answers `alreadyInProgress`.

A refusal the SDK makes before the import reaches Rolla's backend (`notInitialized`, `unsupportedSource`, `notAvailable`, `notConnected`, `importNotOffered`, and a failed status read such as `network`, `server` or `accessRequired`) completes the future only and does not appear on `historicalImportProgress`. A refusal of the start request itself (by Rolla's backend, or `network` when the request cannot be sent) does appear there, as a `failed` step with its `error`, for Garmin and Oura too.

### Keeping your screen current

- **Read `getDataSources` when your screen opens, when the app returns to the foreground, and after each of your own calls.** Nothing reports a disconnect, or a change made in the SDK UI or on another device.
- **The primary source.** Flutter has no primary-source-changed stream (see [Not Available in Flutter](#not-available-in-flutter)): read `primarySource` from `getDataSources`.
- **Connect results.** `dataSourceConnectFinished` reports your own `connectDataSource` calls and a Garmin or Oura connect the SDK finished at start; connects made in the SDK UI do not appear.
- **Garmin and Oura imports.** Follow them by reading `getDataSources` again: `historicalImport.state` moves through `queued`, `running`, then `completed` or `failed`. There is no progress fraction and no completion event for them.

### Syncing and onboarding

- **`lastSyncAt`** is the last time Rolla received data from that source.
- **Where the data comes from.** Garmin and Oura send data to Rolla server to server. Apple Health and Health Connect are read on the device; [`syncHealthData`](#synchealthdata) syncs the primary source only.
- **Onboarding.** With `showDataSourceScreens: false` the SDK never asks a user with no data source to pick one, so connect a source in your own onboarding. The goal selection the SDK offers after a first connect in its own screens is not shown for connects your app makes.
- **After `RollaSDK.logout()`** every call answers `notInitialized` until `initializeWithToken` runs again.
- **One import run.** An import the SDK's own screens started and one your app started are the same run: a start from your app joins it.

### Complete example

One screen that lists the sources, connects, offers the import (worded as a retry after a failure), shows the progress of an on-device import, makes a source primary, disconnects, and reads the sources again when the app resumes. Every error goes through one `switch` with a default branch.

```dart
import 'dart:async';

import 'package:flutter/material.dart';
import 'package:rolla_sdk/rolla_sdk.dart';

class DataSourcesPage extends StatefulWidget {
  const DataSourcesPage({super.key});

  @override
  State<DataSourcesPage> createState() => _DataSourcesPageState();
}

class _DataSourcesPageState extends State<DataSourcesPage> {
  RollaDataSourcesStatus? _status;
  RollaHistoricalImportProgress? _progress; // the running on-device import
  bool _busy = false;
  late final StreamSubscription<RollaHistoricalImportProgress> _importSteps;
  late final AppLifecycleListener _lifecycle;

  @override
  void initState() {
    super.initState();
    _importSteps = RollaSDK.historicalImportProgress.listen((step) {
      setState(() => _progress = step.phase.isTerminal ? null : step);
    });
    _lifecycle = AppLifecycleListener(onResume: _refresh);
    _refresh();
  }

  @override
  void dispose() {
    _lifecycle.dispose();
    _importSteps.cancel();
    super.dispose();
  }

  Future<void> _refresh() async {
    final status = await RollaSDK.getDataSources();
    if (!mounted) return;
    setState(() => _status = status);
    if (status.error case final error?) _show(_errorText(error));
  }

  /// Runs one call at a time, shows its error, then reads the sources again.
  Future<void> _run(Future<RollaDataSourceError?> Function() call) async {
    setState(() => _busy = true);
    final error = await call();
    if (!mounted) return;
    setState(() => _busy = false);
    if (error != null) _show(_errorText(error));
    await _refresh();
  }

  Future<RollaDataSourceError?> _connect(RollaDataSource source) async {
    final result = await RollaSDK.connectDataSource(source);
    if (result.outcome == RollaConnectOutcome.openedInBrowser) _show('Finish signing in, then come back to the app.');
    if (result.outcome == RollaConnectOutcome.cancelled) _show('Sign-in cancelled.');
    return result.error;
  }

  Future<RollaDataSourceError?> _import(RollaDataSource source) async {
    final result = await RollaSDK.startHistoricalImport(source);
    if (result.phase == RollaHistoricalImportPhase.completed) _show('Your history is imported.');
    if (result.phase == RollaHistoricalImportPhase.cloudStarted) _show('Importing your history. This can take a while.');
    return result.error;
  }

  void _show(String text) {
    if (mounted) ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text(text)));
  }

  @override
  Widget build(BuildContext context) {
    final status = _status;
    return PopScope(
      canPop: !_busy, // an on-device import stops when its screen goes
      child: Scaffold(
        appBar: AppBar(title: const Text('Data sources')),
        body: status == null
            ? const Center(child: CircularProgressIndicator())
            : ListView(children: [for (final info in status.sources) _source(info)]),
      ),
    );
  }

  Widget _source(RollaDataSourceInfo info) {
    final import = info.historicalImport;
    final progress = _progress?.source == info.source ? _progress : null;
    void Function()? action(Future<RollaDataSourceError?> Function() call) => _busy ? null : () => _run(call);
    return Card(
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          ListTile(
            title: Text(_sourceName(info.source)),
            subtitle: Text(info.isPrimary ? 'Primary' : (info.isConnected ? 'Connected' : 'Not connected')),
          ),
          if (progress != null) LinearProgressIndicator(value: progress.fraction),
          Wrap(
            spacing: 8,
            children: [
              if (!info.isConnected && info.isAvailable)
                TextButton(onPressed: action(() => _connect(info.source)), child: const Text('Connect')),
              if (import != null && import.canStart && progress == null) ...[
                TextButton(
                  onPressed: action(() => _import(info.source)),
                  child: Text(import.state == RollaHistoricalImportState.failed ? 'Try the import again' : 'Import history'),
                ),
                TextButton(
                  onPressed: action(() async => (await RollaSDK.skipHistoricalImport(info.source)).error),
                  child: const Text('Not now'),
                ),
              ],
              if (info.isConnected && !info.isPrimary)
                TextButton(
                  onPressed: action(() async => (await RollaSDK.setPrimaryDataSource(info.source)).error),
                  child: const Text('Make primary'),
                ),
              if (info.isConnected)
                TextButton(
                  onPressed: action(() async => (await RollaSDK.disconnectDataSource(info.source)).error),
                  child: const Text('Disconnect'),
                ),
            ],
          ),
        ],
      ),
    );
  }
}

String _sourceName(RollaDataSource source) => switch (source) {
  RollaDataSource.garmin => 'Garmin',
  RollaDataSource.oura => 'Oura',
  RollaDataSource.appleHealth => 'Apple Health',
  RollaDataSource.healthConnect => 'Health Connect',
  _ => source.name,
};

String _errorText(RollaDataSourceError error) => switch (error) {
  RollaDataSourceError.network => 'No connection. Check your internet and try again.',
  RollaDataSourceError.permissionDenied => 'Allow access in Health Connect settings, then connect again.',
  RollaDataSourceError.notAvailable => 'This source is not available on this phone.',
  RollaDataSourceError.providerError || RollaDataSourceError.invalidRequest => 'The sign-in did not finish. Try again.',
  RollaDataSourceError.providerCredentialsInvalid => 'This service cannot be connected right now.',
  RollaDataSourceError.browserUnavailable => 'Install or enable a browser, then try again.',
  RollaDataSourceError.accessRequired => 'Enter your access code to continue.',
  RollaDataSourceError.alreadyInProgress => 'Still working on it. Try again in a moment.',
  RollaDataSourceError.notConnected => 'This source is no longer connected.',
  RollaDataSourceError.importNotOffered => 'There is no history to import right now.',
  RollaDataSourceError.importFailed => 'The import stopped. What was imported stays; you can try again.',
  _ => 'Something went wrong. Try again later.',
};
```

### `RollaDataSourcesStatus`

| Field | Meaning |
|-------|---------|
| `primarySource` | The user's primary source; `RollaDataSource.band` for a Rolla device, `null` when there is none or the read failed |
| `sources` | One `RollaDataSourceInfo` per source you may offer or the user has connected, in the order the SDK's own picker uses. Also readable by source: `status[RollaDataSource.oura]` |
| `error` / `message` | Set when the read failed; `sources` then shows no source as connected (and is empty for `notInitialized`) |

`RollaDataSourceInfo` carries `source`, `isAvailable`, `isConnected`, `isPrimary`, `connectedAt`, `lastSyncAt` and `historicalImport` (`null` when the source is not connected or no import exists). `RollaHistoricalImportInfo` carries `state` (`notOffered`, `eligible`, `queued`, `running`, `completed`, `failed`, `skipped`), the window `from` / `to`, `canStart`, and `errorCode` for a failed import.

### `RollaConnectResult`

| Field | Meaning |
|-------|---------|
| `source` | The source the call connected |
| `outcome` | `connected`, `cancelled` (the user closed the Garmin or Oura sign-in before Rolla had the connection, or a sign-in the system interrupted did not connect; see [How connections behave](#how-connections-behave)), `failed` (see `error`), `openedInBrowser` (no `oauthCallbackScheme`; finish in the browser) |
| `isConnected` | `true` when `outcome` is `connected` |
| `error` / `message` | Set on `failed` |
| `isPrimary` | Whether the source is now the primary one |
| `exerciseRoutePermissionMissing` | Health Connect: connected, but the exercise route permission was not granted, so workouts come without their routes |

### `RollaDataSourceActionResult`

The result of `disconnectDataSource`, `setPrimaryDataSource` and `skipHistoricalImport`.

| Field | Meaning |
|-------|---------|
| `succeeded` | Whether the change was made |
| `error` | Why it was not, when `succeeded` is `false` |
| `message` | Diagnostic text for your logs, set with some errors |

### `RollaHistoricalImportProgress`

One step on `historicalImportProgress`, and the result of `startHistoricalImport` (its terminal step, or the refusal).

| Field | Meaning |
|-------|---------|
| `source` | The source being imported |
| `phase` | Where the run is; see the phase table in [Historical import](#historical-import). `phase.isTerminal` is `true` for every phase except `started` and `running`: nothing further follows for the run |
| `stage` | Apple Health / Health Connect: the kind of data being read while `running`; on `failed`, where the run stopped |
| `stageIndex` / `stageCount` | Zero-based position of `stage` among `stageCount` kinds of data |
| `fraction` | Share of the run done, 0.0 to 1.0; 1.0 on `completed` |
| `from` / `to` | The window Rolla's backend accepted; `null` on a refusal and on `skipped` |
| `anyDataImported` | Whether anything reached the server; set on `completed` and `failed` |
| `error` / `message` | Why the run failed or never started |

### `RollaDataSourceError`

| Value | Meaning | What your app does |
|-------|---------|--------------------|
| `notInitialized` | `initializeWithToken` has not completed | Call after `initializeWithToken` completes |
| `unsupportedSource` | The Rolla device is not supported in a custom data sources UI; pairing it stays in the SDK UI | Do not offer the device in your screens |
| `sourceDisabled` | The source is in `disabledDataSources` | Do not offer it |
| `notAvailable` | The source does not exist here (Apple Health on Android, Health Connect on iOS or not installed, no HealthKit) | Hide the source, or point the user to Health Connect on Google Play |
| `permissionDenied` | Health Connect: the user refused the permissions, or Android no longer shows the permission screen after repeated refusals. Never on Apple Health | Send the user to Health Connect's settings (or your app's settings), then connect again |
| `providerError` | Garmin or Oura refused or failed the sign-in | Let the user try again; contact Rolla if it persists |
| `invalidRequest` | The Garmin or Oura sign-in link expired or was refused before the user finished | Start the connect again |
| `providerCredentialsInvalid` | The Garmin or Oura app Rolla set up for your partner account cannot be used right now | Do not offer a retry: a retry does not help until Rolla has fixed it. Contact Rolla |
| `browserUnavailable` | Without `oauthCallbackScheme`: no browser could open the provider's sign-in. With the scheme set, a failed in-app sign-in answers `unknown` instead | Ask the user to install or enable a browser, then try again |
| `network` | The device could not reach Rolla's backend | Ask the user to check the connection, then try again |
| `server` | Rolla's backend refused or failed the request | Try again later; contact Rolla with `message` if it persists |
| `accessRequired` | The user is locked out by access codes (only where Rolla enabled them for your users) | Open `RollaSdkHome`, where the user enters a code |
| `alreadyInProgress` | On connect: a connect for the same source is running (different sources can connect side by side). On disconnect and skip: that source's import is running, and the call is refused at once. `startHistoricalImport` never answers it: a second start joins the running import | Wait for the running connect or the import's terminal step, then try again |
| `notConnected` | The source is not connected | Read `getDataSources` again and update your screen |
| `importNotOffered` | No historical import is offered for this source right now: there is none, it completed, or Garmin or Oura is still running it | Read `getDataSources` again; offer the import only while `canStart` is `true` |
| `importFailed` | The on-device import stopped before it finished; what it uploaded stays | Offer to try again: `canStart` is `true` for it, and `startHistoricalImport` runs the same window again |
| `unknown` | Anything else | Log `message`; let the user try again |

`message` next to an error is English diagnostic text, not copy for your users. Later versions may add values to these enums, so give a `switch` over them a `default` branch.

### Errors each call can return

"Backend errors" are `network`, `server` and `accessRequired`. `unknown` covers a refusal from Rolla's backend that has no more specific value, so any call that reaches the backend can return it.

| Call | Errors |
|------|--------|
| `getDataSources` (on `error`) | `notInitialized`, backend errors, `unknown` |
| `connectDataSource` | `notInitialized`, `unsupportedSource`, `notAvailable`, `sourceDisabled`, `alreadyInProgress`, `permissionDenied`, `providerError`, `invalidRequest`, `providerCredentialsInvalid`, `browserUnavailable`, backend errors, `unknown` |
| `disconnectDataSource` | `notInitialized`, `unsupportedSource`, `notAvailable`, `alreadyInProgress`, `notConnected`, backend errors, `unknown` |
| `setPrimaryDataSource` | `notInitialized`, `unsupportedSource`, `notAvailable`, `notConnected`, backend errors, `unknown` |
| `startHistoricalImport` | `notInitialized`, `unsupportedSource`, `notAvailable`, `notConnected`, `importNotOffered`, `importFailed`, backend errors, `unknown` |
| `skipHistoricalImport` | `notInitialized`, `unsupportedSource`, `notAvailable`, `notConnected`, `importNotOffered`, `alreadyInProgress`, backend errors, `unknown` |

`disabledDataSources` blocks only connecting: a source the user connected earlier can still be disconnected, made primary or imported.

## Types & Enums

### `RollaEnvironment`

```dart
enum RollaEnvironment {
  production('https://ross.rolla.cloud'),
  rnd('https://ross-rnd.rolla.cloud');

  final String baseUrl;
}
```

Must match the environment your token was issued for. `rnd` is the sandbox used during integration; `production` is the live backend. Note the default is `production`.

### `TokenRefreshResult`

Returned from `onTokenExpired`; return `null` instead to signal that you have nothing fresher.

```dart
class TokenRefreshResult {
  final String accessToken;
  final String? refreshToken;
  final Duration? expiresIn;

  const TokenRefreshResult({
    required this.accessToken,
    this.refreshToken,
    this.expiresIn,
  });
}
```

> `expiresIn` is a `Duration`, unlike the native SDKs' seconds. If your backend returns seconds, wrap it: `Duration(seconds: expiresIn)`.

### `RollaLanguage`

`english`, `german`, `spanish`, `croatian`, `bosnian`, `serbianLatin`, `serbianCyrillic`, `arabic`. See [Configuration → Language](05-configuration.md#language).

### `RollaDisabledModule`

`weight`, `bloodPressure`, `leaderboards`, `insights`, `nutrition`, `groupActivities`, `referrals`, `activityTracking`, `notifications` (the last two new in 0.2.4: an exhaustive `switch` needs the cases, or a `default` branch; `toModuleType()` now returns a nullable type, `null` for `notifications`). See [Configuration → Module configuration](05-configuration.md#module-configuration).

### `RollaDataSource`

`band`, `garmin`, `oura`, `appleHealth`, `healthConnect`. See [Configuration → Data source configuration](05-configuration.md#data-source-configuration).

### `Branding`

Host branding passed to `initializeWithToken`. Six fields are required by the constructor; the SDK UI reads `appName`, `primaryColor`, `defaultThemeMode`, `defaultLocale`, `headerLogoAsset` and `privacyUrl`. A passed `Branding` replaces the SDK's defaults as a whole — see [Configuration → Custom branding](05-configuration.md#custom-branding-optional).

```dart
class Branding {
  // Required
  final String appName;
  final ThemeMode defaultThemeMode;
  final Color primaryColor;
  final Color secondaryColor;   // accepted, not used by the SDK UI
  final Color accentColor;      // accepted, not used by the SDK UI
  final Brightness brightness;  // accepted, not used by the SDK UI

  // Optional
  final String? headerLogoAsset;
  final String? privacyUrl;
  final Locale? defaultLocale;
  final BrandingStyle style;          // new in 0.2.1, defaults to BrandingStyle.standard — see Configuration → Style
  final String? partnerId;            // not needed — pass partnerId to initializeWithToken
  final String? termsUrl;             // not rendered in this version
  final String? onboardingImageAsset; // not rendered in this version
  final String? signUpImageAsset;     // not rendered in this version
  final String? authBackgroundAsset, authBackgroundVideoAsset, authBackgroundPosterAsset; // not rendered
  final String? authTitle, authSubtitle;                                                   // not rendered
  final Map<String, String>? authTitleI18n, authSubtitleI18n;                              // not rendered
}
```

### `RollaScreen` / `RollaOpenScreenStatus`

See [Host-driven navigation](#host-driven-navigation).

### `RollaSyncResult`

```dart
enum RollaSyncOutcome { success, partial, skipped, failure }
enum RollaSyncSource { band, appleHealth, healthConnect, garmin, oura, unknown }
enum RollaSyncSkipReason {
  noBandPaired, bandNotConnected, alreadyInProgress, serverSideSource,
  bluetoothPermissionRequired, bluetoothUnavailable,
  appleHealthPermissionRequired, healthConnectPermissionRequired,
  notInitialized, offline, accessRequired,
}
enum RollaSyncStream { heartRate, hrv, steps, sleep, weight, bloodPressure, workouts }
enum RollaSyncStreamStatus { uploaded, noNewData, failed, permissionRequired }

class RollaSyncResult {
  final RollaSyncOutcome outcome;
  final bool hasNewData;
  final RollaSyncSource source;
  final DateTime? startedAt;
  final DateTime? lastSyncAt;
  final RollaSyncSkipReason? skipReason;
  final Failure? error;                 // error?.message
  final RollaSyncedHealthData? syncedData;
  final List<RollaSyncStreamResult> streamResults;

  bool get didRun;                      // success or partial
}

class RollaSyncStreamResult {
  final RollaSyncStream stream;
  final RollaSyncStreamStatus status;
  final Failure? error;                 // only on failed and permissionRequired
}

class RollaSyncedHealthData {
  final RollaSyncSource source;
  final List<String> syncedDates;       // 'YYYY-MM-DD'
  final int? batteryLevel;
  final RollaSyncedStreamSummary? heartRate;   // count, from, to (epoch milliseconds)
  final RollaSyncedStreamSummary? hrv;
  final RollaSyncedStepsSummary? steps;        // + total
  final RollaSyncedSleepSummary? sleep;        // + blocks, minutes
  final RollaSyncedStreamSummary? weight;
  final RollaSyncedStreamSummary? bloodPressure;
  final RollaSyncedStreamSummary? workouts;
  final RollaSyncedSamples? samples;    // only with includeSamples: true; see Sleep samples below
}
```

#### Sleep samples

With `includeSamples: true`, `syncedData.samples.sleep` holds one `RollaSyncedSleepSample` per sleep block: `startTime` and `endTime` are epoch milliseconds, and `stage` is one of `awake`, `light`, `deep`, `rem` or `sleeping`. `sleeping`, new in 0.2.3, is sleep the source recorded without stages. `stage` is a `String`, so treat a value you do not know like `sleeping`.

### `BandBatteryResult` / `PairedBandResult` / `RollaBandInfo`

```dart
enum BandBatteryStatus {
  available, noBandPaired, bandNotConnected, notRollaDevice,
  bluetoothUnavailable, bluetoothPermissionRequired, unknownError,
}

class BandBatteryResult {
  final BandBatteryStatus status;
  final int? level;            // 0–100, only when status == available
  bool get isAvailable;
}

enum PairedBandStatus { bandPaired, noBandPaired, unknown }

class PairedBandResult {
  final PairedBandStatus status;
  final RollaBandInfo? band;   // only when status == bandPaired
  bool get isPaired;
}

class RollaBandInfo {
  final String macAddress;
  final String? name;
  final int? rssi;
  final String? deviceType;
  final int? batteryPercent;
  final String? firmwareVersion;
  final String? serialNumber;
}
```

## Other Exports

| Export | Purpose |
| --- | --- |
| `JwtDecoder` | `extractUserId(token)` returns the JWT `sub` claim (the Rolla user ID), `extractExpiry(token)` the `exp` instant, `decode(token)` the payload map. Use it for the `userId` parameter instead of decoding the token yourself. |
| `showRollaSnackbar(...)` / `RollaSnackbarVariant` | SDK-styled snackbar (`success`, `error`, `info`), usable in host screens after init. |
| `rollaFlutterLocalizationsDelegates` | Flutter's Material, Cupertino and Widgets localizations, aligned with the SDK's Serbian convention (a bare `sr` locale is Latin). If your own `MaterialApp` renders SDK widgets, list them in its `localizationsDelegates` in place of `GlobalMaterialLocalizations.delegates`, not in addition — `Localizations` keeps only the first delegate of each type — so system-provided labels follow the SDK language, including the Latin script for Serbian (Latin). They apply to your whole tree, so if your own bare `sr` means Cyrillic, keep Flutter's delegates. |
| `rollaInstallationStorageKeys` | Secure-storage keys that identify this installation and hold no account data. If your app clears secure storage itself on logout, leave these in place — see [Token Management → Logging out](06-token-management.md#logging-out). |
| `RollaRoutes` | Route-path constants for the SDK's internal router; only needed for debugging. |
| `RollaModuleType`, `WeightModule`, `BloodPressureModule`, `ProfileModule`, `GoalsModule` | Module classes for advanced reads after init, via `RollaSDK.instance.getModule<T>(type)`. |
| `RollaSDKConfig`, `RollaAuthProvider`, `TokenAuthProvider`, `RollaAuthTokens` | Advanced `RollaSDK.initialize` configuration. |
| `Failure` and its subclasses | The error type carried by `RollaSyncResult.error` and the module read results. |

## Not Available in Flutter

The native wrappers expose a few things the Dart package does not. These remain native-only in 0.2.3:

- **Host event callbacks** (`rollaDidCompleteActivity`, `onBandPaired`, `onUiSyncCompleted`, …): there is no event-listener API. In Flutter you observe the SDK lifecycle through the callbacks you pass to `initializeWithToken` (`onLogout`, `onSessionExpired`, `onRequestDismiss`, `onTokenExpired`) and the typed results of the headless calls; a historical import reports its steps on [`RollaSDK.historicalImportProgress`](#data-sources), and a data-source connect its result on [`RollaSDK.dataSourceConnectFinished`](#data-sources).
- **The primary-source-changed event** (`rollaDidChangePrimarySource` / `onPrimarySourceChanged`): there is no stream for it. Read `primarySource` from [`RollaSDK.getDataSources`](#data-sources) instead (see [Keeping your screen current](#keeping-your-screen-current)).
- **The token-rotation callback** (`rollaDidRefreshToken` / `onTokenRefreshed`): the SDK keeps the rotated pair in its own storage and ignores an older pair passed to `initializeWithToken` or `updateToken` later, so the pair your app holds never overwrites a newer one — see [Token Management](06-token-management.md#your-apps-responsibilities).
- **`notificationTarget`**: the SDK routes its own notification taps itself — see [Notification taps](#notification-taps).
- **`warmUpEngine` / `destroyEngine` / `clearSession`**: there is no separate engine. `initializeWithToken` is the warm-up, `RollaSDK.logout()` the session clear.
- **`RollaTransition`**: `RollaSdkHome` is a widget in your tree; the route you push it on owns the animation.

If your integration needs one of them, tell Rolla.

---

**Previous:** [Token Management](06-token-management.md) | **Next:** [Troubleshooting](08-troubleshooting.md) | **Home:** [README](README.md)
