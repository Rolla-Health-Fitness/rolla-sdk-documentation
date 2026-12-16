# Permissions

Configure the required permissions and Mapbox token for the Rolla SDK to function properly. For the partner-facing justification of each permission for your privacy policy and Play Console **Data safety** form — see the [Permissions Rationale](#permissions-rationale) matrix at the bottom of this page.

## Internet Permission

Add the internet permission to your `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

## Mapbox Token

Add the Mapbox access token to `app/src/main/res/values/strings.xml` for map functionality:

```xml
<string name="mapbox_access_token">your-mapbox-token</string>
```

You will receive the Mapbox token from Rolla along with your partner credentials.

## Smartphone-Only Workouts (`ACTIVITY_RECOGNITION`)

Smartphone-only workout tracking lets workouts be started and tracked with no paired wearable, using the phone's step counter and motion sensors. Reading the phone's step counter on Android 10+ (API 29+) requires the `ACTIVITY_RECOGNITION` permission.

If you run the SDK without workout recording and the Rolla device, do not declare it; see [Running Without Bluetooth and Location](05-configuration.md#running-without-bluetooth-and-location). Otherwise you can add this permission yourself, or let the manifest merger pull it in from the SDK's bundled manifest — the SDK already declares it, so it merges in automatically:

```xml
<uses-permission android:name="android.permission.ACTIVITY_RECOGNITION" />
```

`ACTIVITY_RECOGNITION` is a runtime ("dangerous") permission, so the SDK requests it at runtime before starting a phone-tracked workout. Make sure your **Play Console** listing and privacy policy cover the activity-recognition rationale (see the [Permissions Rationale](#permissions-rationale) matrix below).

## Nutrition Photo Scan (CameraX manifest overrides)

AI meal estimation in the nutrition module can start from a photo of the meal, taken with CameraX inside the SDK. CameraX's library manifest merges four entries into your app:

- `CAMERA` — the scan needs it; keep it.
- `RECORD_AUDIO` — never used; it shows as Microphone on your Play listing.
- `WRITE_EXTERNAL_STORAGE`, capped at API 28 — it implies an uncapped `READ_EXTERNAL_STORAGE`; nothing to override, but expect both in your merged manifest.
- A **required** `android.hardware.camera.any` feature — it hides your app from devices without a camera.

The SDK cannot override a sibling library's manifest entries; only your app manifest outranks them. Add these two overrides inside the `<manifest>` element of your `AndroidManifest.xml`, and declare the tools namespace on that element (`xmlns:tools="http://schemas.android.com/tools"`) if it isn't there yet:

```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" tools:node="remove" />
<uses-feature android:name="android.hardware.camera.any"
    android:required="false"
    tools:replace="android:required" />
```

Apps that skip this still build and run, but they advertise a microphone permission they never use and lose camera-less devices from their store listing. Marking the camera optional is safe: the photo scan is one way to log a meal among several — search, recents, manual entry and a typed description all work without a camera.

## Health Connect (Android)

The SDK supports Google Health Connect. The SDK's bundled manifest declares only part of the Health Connect read set — the rest must come from your app, and Google's policy review evaluates the **merged** manifest under your app's identity. Declare the full set below in your `AndroidManifest.xml` (the manifest merger deduplicates the entries the SDK already carries), so your Play listing and Data Safety declarations match exactly what the app can request.

Add inside the `<manifest>` element, alongside your other `<uses-permission>` entries:

```xml
<!-- Health Connect permissions -->
<uses-permission android:name="android.permission.health.READ_HEART_RATE" />
<uses-permission android:name="android.permission.health.READ_HEART_RATE_VARIABILITY" />
<!-- Optional: without it, nights with no overnight heart rate have no resting heart rate -->
<uses-permission android:name="android.permission.health.READ_RESTING_HEART_RATE" />
<uses-permission android:name="android.permission.health.READ_STEPS" />
<uses-permission android:name="android.permission.health.READ_ACTIVE_CALORIES_BURNED" />
<uses-permission android:name="android.permission.health.READ_SLEEP" />
<uses-permission android:name="android.permission.health.READ_WEIGHT" />
<uses-permission android:name="android.permission.health.READ_BLOOD_PRESSURE" />
<uses-permission android:name="android.permission.health.READ_EXERCISE" />
<uses-permission android:name="android.permission.health.READ_EXERCISE_ROUTES" />
<uses-permission android:name="android.permission.health.READ_SPEED" />
<uses-permission android:name="android.permission.health.READ_DISTANCE" />
<uses-permission android:name="android.permission.health.READ_TOTAL_CALORIES_BURNED" />
<uses-permission android:name="android.permission.health.READ_HEALTH_DATA_HISTORY" />
```

### Permissions rationale intent-filter

Health Connect requires every app that requests health permissions to expose a "view permissions rationale" entry point so the user can read why each permission is requested. Add this intent-filter to **the activity that hosts the Rolla SDK** (the same `Activity` from which you call `rolla.show(activity)`):

```xml
<activity android:name=".MainActivity" ...>
    <!-- your existing intent-filters (LAUNCHER, deep links, etc.) -->

    <intent-filter>
        <action android:name="androidx.health.ACTION_SHOW_PERMISSIONS_RATIONALE" />
    </intent-filter>
</activity>
```

When the user taps "View permissions" inside the Health Connect app, Android launches your activity with this action. The Rolla SDK detects the action and routes the user to the appropriate rationale screen automatically — you do not need to handle the intent in your code.

### View Permission Usage activity-alias

For Android 14+ (API 34) Health Connect compliance, declare a `ViewPermissionUsageActivity` alias that targets your SDK host activity. This is the entry point Android 14 uses when a user inspects which apps are reading their health data:

```xml
<activity-alias
    android:name=".ViewPermissionUsageActivity"
    android:exported="true"
    android:permission="android.permission.START_VIEW_PERMISSION_USAGE"
    android:targetActivity=".MainActivity">
    <intent-filter>
        <action android:name="android.intent.action.VIEW_PERMISSION_USAGE" />
        <category android:name="android.intent.category.HEALTH_PERMISSIONS" />
    </intent-filter>
</activity-alias>
```

Replace `.MainActivity` with the activity that hosts the SDK. The alias must point at an activity that is `exported="true"` and that the system can launch directly — your SDK host activity satisfies both.

### Package visibility queries

Android 11+ (API 30) requires the host app to declare any package it intends to interact with via `<queries>`. The Health Connect client lives in `com.google.android.apps.healthdata`; without this entry, the SDK cannot detect whether Health Connect is installed on the device.

Add a `<queries>` block (or extend your existing one) at the `<manifest>` root:

```xml
<queries>
    <package android:name="com.google.android.apps.healthdata" />
    <intent>
        <action android:name="androidx.health.ACTION_SHOW_PERMISSIONS_RATIONALE" />
    </intent>
</queries>
```

The Garmin Connect and Oura package queries, which the SDK uses to open those companion apps from its sync dialogs, come from the SDK's own manifest — there is nothing to add for them.

### `minSdk` requirement

Health Connect requires `minSdk = 26`. Set this in your `app/build.gradle.kts`:

```kotlin
android {
    defaultConfig {
        minSdk = 26
    }
}
```

If your project was previously on `minSdk = 24`, the manifest merger will fail with a clear error pointing at the `health` plugin's manifest until you bump the floor.

### Privacy policy & Data Safety

Before shipping a build with Health Connect enabled, update:

- Your **privacy policy** to disclose that the app reads the listed health data types from Health Connect.
- The **Data Safety** section of your Play Console listing to declare each data type as collected and what it is used for.

Google's policy review compares the manifest entries above against these two surfaces. A mismatch is the most common reason for a Play rejection on a Health Connect-enabled build.

## Garmin and Oura Sign-In Return (`oauthCallbackScheme`)

Only needed if you set [`oauthCallbackScheme`](05-configuration.md#rollaconfiguration). The SDK then runs the Garmin and Oura sign-in in an in-app session through the `flutter_web_auth_2` plugin it bundles, and the provider's final redirect to your scheme must reach that plugin's `CallbackActivity`. Declare the activity inside the `<application>` element of your `AndroidManifest.xml`, with the same scheme you pass as `oauthCallbackScheme` — the `app_scheme` Rolla configures for your partner account:

```xml
<activity
    android:name="com.linusu.flutter_web_auth_2.CallbackActivity"
    android:exported="true"
    android:taskAffinity="">
    <intent-filter android:label="flutter_web_auth_2">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="your-app-scheme" />
    </intent-filter>
</activity>
```

Keep `android:taskAffinity=""` on the activity, as `flutter_web_auth_2` recommends; on browsers without Auth Tab support, such as Samsung Internet or Firefox, the SDK then brings its own screen back to the front once sign-in completes. Setting `oauthCallbackScheme` without this entry leaves the redirect with nowhere to land, so add both together.

## Notification Channels

On Android 8.0+ every notification is posted through a notification channel, and channels are user-visible: they appear under **your app's name** in system settings (Settings → Apps → Notifications). The SDK creates its channels automatically with brand-neutral names — you don't declare or configure anything:

| Channel ID | Name | Used for |
|------------|------|----------|
| `rolla_warnings` | Important Alerts | Important alerts and warnings (high importance) |
| `rolla_engagement` | Engagement Tips | Reminders and engagement nudges (default importance) |
| `location_tracking` | Location Tracking | The persistent notification of the GPS workout-tracking foreground service (low importance) |
| `ble_workout` | Workout (Bluetooth) | The persistent notification of the Bluetooth workout foreground service (low importance) |

The first two are created when the SDK's notification subsystem initializes inside the engine; the two service channels appear once the respective foreground service first runs during a workout.

> **Channel names are not configurable today.** The names ship brand-neutral precisely so they read naturally under any host app. If you insist on naming these channels yourself, please contact Rolla about the possibility of adding configurable notification-channel names to the SDK configuration.

## Notification Taps and Scheduled Reminders

Every notification the SDK posts carries a payload naming its tap destination, so your launcher activity can recognize a Rolla notification and route the tap — see [notificationTarget](08-api-reference.md#notificationtarget) in the API reference.

The SDK's scheduled reminders — the inactivity reminder and the evening battery warning — fire through `flutter_local_notifications`' `com.dexterous.flutterlocalnotifications.ScheduledNotificationReceiver`, and its `ScheduledNotificationBootReceiver` re-registers the pending ones after a reboot or an app update. The SDK's manifest declares both, so manifest merging adds them to your app — there is nothing for you to add. The one case that needs attention is an app that already declares these receivers because another Flutter module in it bundles `flutter_local_notifications` too: with the standard attributes (`android:exported="false"`) the merge is clean; different attributes need a `tools:replace`.

## Permissions Rationale

> **No Rolla device and no workout recording?** From 0.2.4 the SDK can run without Bluetooth and location, and your app can remove those declarations from its merged manifest. See [Running Without Bluetooth and Location](05-configuration.md#running-without-bluetooth-and-location).

This section is the partner-facing justification for every permission the SDK requests on Android. The wording is intended to be lifted into a privacy policy or pasted into the **Play Console → App content → Data safety** form. Permissions are grouped by the user-visible capability they gate.

### Location

| Permission | Required / Optional | Rationale |
|------------|---------------------|-----------|
| `ACCESS_FINE_LOCATION` | Required | During an outdoor activity the SDK records the user's GPS trace to draw the route polyline, compute distance, pace, and elevation, and to attribute the workout to a specific place. Fine (GPS-grade) accuracy is what produces a clean, on-the-road polyline; coarse-only fixes drift across blocks and make pace and split data unusable. |
| `ACCESS_COARSE_LOCATION` | Required | Android pairs fine and coarse location and asks the user to choose between *Precise* and *Approximate* at the runtime prompt. The SDK declares both so the prompt presents the choice; if the user picks Approximate, the route exists but is reduced to neighborhood-level granularity. |
| `ACCESS_BACKGROUND_LOCATION` | Optional, strongly recommended | Outdoor workouts are routinely longer than the screen-on timeout. A location foreground service started while the app is in use keeps receiving GPS after the screen locks, but *Always* location covers the cases those semantics alone don't: tracking that must survive the service being restarted while the app is backgrounded, and OEM/Android-version differences in how strictly foreground-service location access is enforced. The SDK pairs it with `FOREGROUND_SERVICE_LOCATION` and a persistent notification so the user can see that tracking is still active. |

### Bluetooth

| Permission | Required / Optional | Rationale |
|------------|---------------------|-----------|
| `BLUETOOTH_SCAN` (Android 12+) / `BLUETOOTH` (≤ Android 11) | Required | The SDK scans for nearby Rolla fitness bands during the pairing flow. The `neverForLocation` flag is set so this scan does *not* count as location access — Google's Data Safety form treats this distinction as material. |
| `BLUETOOTH_CONNECT` (Android 12+) / `BLUETOOTH_ADMIN` (≤ Android 11) | Required | After pairing, the SDK opens a GATT connection to the band to stream heart rate, steps, and activity events while the user wears the device. Without `BLUETOOTH_CONNECT`, the SDK can detect the band but cannot read from it. |
| `BLUETOOTH_ADVERTISE` | Optional | Currently declared for forward compatibility; the SDK does not actively advertise as a peripheral. Future band-companion features may require the host phone to advertise. |

### Health Connect

| Permission | Required / Optional | Rationale |
|------------|---------------------|-----------|
| `READ_HEART_RATE`, `READ_HEART_RATE_VARIABILITY` | Optional, recommended | Reads heart-rate samples and HRV recorded by other Health Connect-writing apps (Wear OS watches, Fitbit, Garmin Connect, etc.) so the user's Rolla feed combines band-recorded HR with off-band HR from their other devices. |
| `READ_RESTING_HEART_RATE` | Optional | Reads the resting heart rate another app reports, for nights with no overnight heart rate to work one out from (Whoop, for example, writes heart rate only during workouts), so Resting HR and Readiness still show a value. A resting heart rate worked out from overnight heart rate always wins over it. It is asked for in the same Health Connect dialog as the rest. A user who declines it, or who connected before your app declared it, stays connected without it and is not asked again; they can grant it later in Health Connect's app permissions for your app, and the next sync reads it. When you declare it, add resting heart rate to your Play Console Health Connect declaration, your Data Safety form and your privacy policy (see [Privacy policy & Data Safety](#privacy-policy--data-safety)). |
| `READ_EXERCISE`, `READ_EXERCISE_ROUTES` | Optional, recommended | Reads workout sessions written by other apps and their associated GPS traces. Used by `HealthConnectWorkoutDetailsBridge` to display a unified history of workouts regardless of which app recorded them. |
| `READ_STEPS`, `READ_DISTANCE`, `READ_SPEED` | Optional, recommended | Reads step counts, cumulative distance, and speed samples for daily activity totals and pace charts. These often originate from the device's onboard step counter (via Google Fit / Health Connect aggregation). |
| `READ_ACTIVE_CALORIES_BURNED`, `READ_TOTAL_CALORIES_BURNED` | Optional, recommended | Reads calories-burned samples (active = movement, total = active + basal) for the energy-balance view. |
| `READ_SLEEP` | Optional, recommended | Reads sleep sessions and stages so the user's sleep summary reflects the device they actually slept with (band, watch, ring, etc.). |
| `READ_WEIGHT`, `READ_BLOOD_PRESSURE` | Optional, recommended | Reads body-weight and blood-pressure measurements written by smart scales and BP cuffs that integrate with Health Connect, so trends in the Rolla profile reflect the user's full picture. |
| `READ_HEALTH_DATA_HISTORY` | Optional, recommended | By default Health Connect lets an app read only the last 30 days of data recorded before its first permission grant. This permission unlocks records older than that 30-day window, so a long-time Health Connect user's history isn't artificially cut off. |

### Activity Recognition

| Permission | Required / Optional | Rationale |
|------------|---------------------|-----------|
| `ACTIVITY_RECOGNITION` | Required for smartphone-only workouts | On Android 10+ (API 29+) the system gates the on-device step counter and cadence sensor behind this runtime permission. The SDK reads the phone's step counter to track workouts started with no paired wearable, and requests the permission at runtime before the first such workout. Its bundled manifest already declares the permission, so you don't need to add it yourself. |

### Camera

| Permission | Required / Optional | Rationale |
|------------|---------------------|-----------|
| `CAMERA` | Required for the nutrition photo scan | The SDK opens the camera so the user can photograph a meal for an AI nutrition estimate. Photos are cropped, turned upright and stripped of location and other hidden metadata on the phone, sent only when the user scans, and deleted once the estimate comes back. CameraX's manifest already declares the permission, so you don't need to add it yourself. |
| `RECORD_AUDIO` | Not needed — remove it | Merged in by CameraX and never used by the SDK. It shows as Microphone on your Play listing unless you remove it with `tools:node="remove"` — see [Nutrition Photo Scan](#nutrition-photo-scan-camerax-manifest-overrides). |

### Foreground Service

| Permission | Required / Optional | Rationale |
|------------|---------------------|-----------|
| `FOREGROUND_SERVICE` | Required | The SDK runs a foreground service while a workout is active so Android does not kill the process when the screen is off. The persistent notification it posts is the user's signal that tracking is in progress and is what the OS uses to justify the elevated process priority. |
| `FOREGROUND_SERVICE_LOCATION` (Android 14+) | Required for GPS-tracked activities | Android 14 split foreground services by purpose. `LocationService` is started with `ServiceInfo.FOREGROUND_SERVICE_TYPE_LOCATION` so the OS knows the service is consuming location and applies the correct policy (e.g. requiring `ACCESS_BACKGROUND_LOCATION`). |
| `FOREGROUND_SERVICE_CONNECTED_DEVICE` (Android 14+) | Required for BLE-only workouts and DFU | `BleForegroundService` and `DfuService` keep the BLE GATT connection alive while a workout or firmware update is in progress. Android 14 requires this dedicated foreground-service type for connected-device work. |
| `WAKE_LOCK` | Required | `LocationService` acquires a `PARTIAL_WAKE_LOCK` for the duration of the workout (cap: 12 hours) so the CPU stays awake to process incoming GPS fixes when the screen is off. Without it, Doze would batch fixes and the polyline would step rather than flow. |

### Notifications

| Permission | Required / Optional | Rationale |
|------------|---------------------|-----------|
| `POST_NOTIFICATIONS` (Android 13+) | Required for the foreground-service notification | Android 13 made notifications a runtime permission. Without it the foreground service still runs but the persistent notification is suppressed, which removes the user's only visible cue that workout tracking is active and gives the OS grounds to kill the service under memory pressure. |

### Engagement / Reminders

| Permission | Required / Optional | Rationale |
|------------|---------------------|-----------|
| `SCHEDULE_EXACT_ALARM` (Android 12+) | Not needed | The SDK schedules its reminders (the inactivity reminder and the evening battery warning) as inexact, Doze-tolerant alarms (`AlarmManager.setAndAllowWhileIdle`), which need no permission: a reminder arrives around its planned time, possibly somewhat later while the device is idle. Declaring this permission has no effect on SDK reminders, so if you declared it only for the SDK you can remove it. Removing a permission the user had granted makes Android cancel any pending exact alarm once; the SDK re-schedules its reminders the next time the app is opened. |
| `RECEIVE_BOOT_COMPLETED` | Required for scheduled reminders | Scheduled reminders are alarm-based; without this permission every pending reminder is lost when the device reboots. The SDK declares it itself, so it appears in your merged manifest automatically. |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Optional, strongly recommended | The SDK opens the system battery-optimization exemption screen so the user can whitelist the app. Without the exemption, OEM battery managers (Xiaomi, Huawei, Samsung "deep sleep") can suspend the foreground service mid-workout, dropping the polyline and disconnecting the band. |

### Network

| Permission | Required / Optional | Rationale |
|------------|---------------------|-----------|
| `INTERNET` | Required | The SDK posts workouts, syncs the user's profile, fetches firmware updates for the band, and exchanges OAuth tokens with Rolla's auth backend. None of these can be deferred — without internet the SDK runs in a read-only "no sync" mode. |

---

**Previous:** [Gradle Setup](02-gradle-setup.md) | **Next:** [Code Integration](04-code-integration.md) | **Home:** [README](README.md)
