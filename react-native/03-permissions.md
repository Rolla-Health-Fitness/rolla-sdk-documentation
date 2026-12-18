# Permissions & Entitlements

The Rolla SDK uses Bluetooth Low Energy, Core Location, Core Motion, HealthKit / Health Connect, the camera, Photos, and Mapbox. The wrapper does not change which permissions are required — they are declared in your `ios/` and `android/` projects exactly as in a native app. This page lists what a React Native template is missing and links to the native pages for the rationale and the exact wording.

## iOS

### Info.plist

iOS calls `abort()` (SIGABRT) the moment the SDK touches Bluetooth, Location, Motion, HealthKit, the camera or Photos without a corresponding usage-description string in `Info.plist` — there is no JavaScript error to catch. A fresh React Native template ships only an empty `NSLocationWhenInUseUsageDescription`; every other key below must be added by hand.

Also required: a `MBXAccessToken` (Mapbox public token) and a `UIBackgroundModes` array with `bluetooth-central` and `location`, so the band stays paired and outdoor tracking continues when the app is backgrounded.

Add the following inside the top-level `<dict>` of `ios/YourApp/Info.plist`. Customize the strings to match your app's wording — they are shown to the user in the OS permission dialog:

```xml
<key>MBXAccessToken</key>
<string>YOUR_MAPBOX_PUBLIC_TOKEN</string>

<key>NSBluetoothAlwaysUsageDescription</key>
<string>Bluetooth access lets the app connect to your fitness band and keep syncing data, even when the app isn't open.</string>

<key>NSBluetoothPeripheralUsageDescription</key>
<string>The app uses Bluetooth to connect to your fitness band and sync health data.</string>

<key>NSCameraUsageDescription</key>
<string>The app uses the camera to photograph a meal and estimate its nutrition. Photos are only sent when you choose to scan one, and nothing is logged until you confirm the estimate.</string>

<key>NSHealthShareUsageDescription</key>
<string>The app reads your health and fitness data to track workouts, monitor activity, and surface insights.</string>

<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string>The app uses your location to accurately track outdoor activities like running and cycling — even when your phone is locked or the app is backgrounded.</string>

<key>NSLocationWhenInUseUsageDescription</key>
<string>The app uses your location to track outdoor activities like running and cycling. With 'While Using the App', your route is recorded only when the app is open.</string>

<key>NSMotionUsageDescription</key>
<string>Motion data is used to detect activities and estimate calorie burn.</string>

<key>NSPhotoLibraryAddUsageDescription</key>
<string>Save your activity images to Photos.</string>

<key>NSPhotoLibraryUsageDescription</key>
<string>Access your photo library to select a profile picture.</string>

<key>UIBackgroundModes</key>
<array>
  <string>location</string>
  <string>bluetooth-central</string>
</array>
```

| Key | Required for | Missing it means |
|-----|--------------|------------------|
| `NSBluetoothAlwaysUsageDescription`, `NSBluetoothPeripheralUsageDescription` | Band pairing and sync | Crash at `CBCentralManager` init |
| `NSLocationWhenInUseUsageDescription`, `NSLocationAlwaysAndWhenInUseUsageDescription` | Outdoor and background activity tracking | Crash at `CLLocationManager` request |
| `NSMotionUsageDescription` | Smartphone-only workouts, activity detection | Crash at `CMMotionManager` start |
| `NSHealthShareUsageDescription` | Apple Health read | Crash at HealthKit authorization |
| `NSCameraUsageDescription` | Nutrition photo scan | Crash the first time the user opens the scan |
| `NSPhotoLibraryUsageDescription`, `NSPhotoLibraryAddUsageDescription` | Profile picture, saving activity images | Crash at the photo picker |
| `MBXAccessToken` | Route maps | Blank maps |
| `UIBackgroundModes` (`location`, `bluetooth-central`) | Band connection and GPS while backgrounded | Tracking stops when the app leaves the foreground |

Add `NSCameraUsageDescription` before updating to 0.2.0, even if AI meal estimation is not enabled for your app yet — Rolla can enable it later without an SDK update. See [iOS Permissions & Entitlements → Camera](../ios/03-permissions-and-entitlements.md#camera-required-for-the-nutrition-photo-scan).

You will receive the Mapbox token from Rolla along with your partner credentials. Use a **public** token (`pk.` prefix) — secret tokens are not valid client-side.

For the rationale behind every key, in wording you can lift into your privacy policy and the App Store Connect privacy form, see [iOS Permissions & Entitlements → Permissions Rationale](../ios/03-permissions-and-entitlements.md#permissions-rationale).

### Entitlements

One capability lives in your app target's `.entitlements` file, not in `Info.plist` — a fresh React Native template does not have it:

- **HealthKit** — required for Apple Health. Add the capability in Xcode (Signing & Capabilities → + Capability → HealthKit); it writes `com.apple.developer.healthkit` and the empty `com.apple.developer.healthkit.access` array. The App ID must have HealthKit enabled on your Apple Developer account.
- **HealthKit Background Delivery** — optional, from 0.2.4: tick Background Delivery under the HealthKit capability (`com.apple.developer.healthkit.background-delivery`) to have Apple Health sync while your app is in the background. See [API Reference → Apple Health in the background](08-api-reference.md#apple-health-in-the-background).

Bluetooth needs no entitlement: the `bluetooth-central` entry in `UIBackgroundModes` above is what keeps the band connected in the background. Exact keys and steps: [iOS Permissions & Entitlements → Configure Entitlements](../ios/03-permissions-and-entitlements.md#configure-entitlements). Apple Health needs no code on your side — the SDK reads the 15 HealthKit types listed in [iOS Apple Health Integration](../ios/06-apple-health.md) and prompts the user from its own UI.

### Live Activities (optional, iOS 16.1+)

The SDK drives a Lock Screen / Dynamic Island Live Activity during workouts. Everything it needs is native and lives in your `ios/` project exactly as in a Swift app: a Widget Extension target named `liveworkout`, three Swift files (the shared `LiveWorkoutAttributes` data contract compiled into both targets, the widget bundle, and the SwiftUI UI you own and can restyle), the Push Notifications capability on both targets, and two keys in the main app's `Info.plist`:

```xml
<key>NSSupportsLiveActivities</key>
<true/>
<key>NSSupportsLiveActivitiesFrequentUpdates</key>
<true/>
```

No JavaScript is involved. Follow the step-by-step procedure and copy the complete Swift sources from [iOS Live Activities](../ios/09-live-activities.md); the [React Native demo](https://github.com/Rolla-Health-Fitness/rolla-sdk-demo-react-native) carries a working `ios/liveworkout` target you can compare against. Apps whose deployment target is below 16.1 still build — the SDK skips Live Activities on older devices.

## Android

### Mapbox Token

Route maps need the Mapbox public token in `android/app/src/main/res/values/strings.xml` — the Android counterpart of `MBXAccessToken`:

```xml
<string name="mapbox_access_token">YOUR_MAPBOX_PUBLIC_TOKEN</string>
```

Without it the SDK runs, but every map stays blank — see [Android Permissions → Mapbox Token](../android/03-permissions.md#mapbox-token).

### AndroidManifest.xml

> **No Rolla device and no workout recording?** From 0.2.4 the SDK can run without Bluetooth and location, and your app can remove those declarations from its merged manifest. See [Running Without Bluetooth and Location](05-configuration.md#running-without-bluetooth-and-location).

The native `com.rolla.sdk:android_release` AAR declares the Bluetooth, location, activity-recognition, foreground-service, notification and boot permissions it needs, and the manifest merger pulls them into your app. A few things are still yours to declare, because Google reviews the **merged** manifest under your app's identity:

**Health Connect.** The SDK's bundled manifest declares only part of the Health Connect read set. Declare the full set, the permissions-rationale intent-filter on the activity that hosts the SDK (your `MainActivity`), the `ViewPermissionUsageActivity` alias for Android 14, and the `<queries>` block that lets the SDK detect the Health Connect app:

```xml
<manifest …>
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

    <application …>
        <activity android:name=".MainActivity" …>
            <!-- your existing intent-filters (LAUNCHER, deep links, etc.) -->

            <!-- Health Connect "View permissions" rationale entry point; the SDK handles the intent. -->
            <intent-filter>
                <action android:name="androidx.health.ACTION_SHOW_PERMISSIONS_RATIONALE" />
            </intent-filter>
        </activity>

        <!-- Android 14 Health Connect compliance -->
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
    </application>

    <!-- Package visibility: lets the SDK detect the Health Connect app on Android 11+. -->
    <queries>
        <package android:name="com.google.android.apps.healthdata" />
        <intent>
            <action android:name="androidx.health.ACTION_SHOW_PERMISSIONS_RATIONALE" />
        </intent>
    </queries>
</manifest>
```

Every entry is explained in [Android Permissions → Health Connect](../android/03-permissions.md#health-connect-android), including the privacy-policy and Data Safety updates a Health Connect build needs. The React Native demo's `android/app/src/main/AndroidManifest.xml` is the same set applied to a React Native template.

**Nutrition photo scan.** The scan uses CameraX, whose manifest merges `RECORD_AUDIO` — never used, but shown as Microphone on your Play listing — and a required `android.hardware.camera.any` feature that hides your app from devices without a camera. Only your app manifest outranks a library's entries, so add these two overrides inside `<manifest>`, with the tools namespace declared on that element:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.RECORD_AUDIO" tools:node="remove" />
    <uses-feature android:name="android.hardware.camera.any"
        android:required="false"
        tools:replace="android:required" />
    …
</manifest>
```

Apps that skip this still build and run. Marking the camera optional is safe: search, recents, manual entry and a typed description all log a meal without one — see [Android Permissions → Nutrition Photo Scan](../android/03-permissions.md#nutrition-photo-scan-camerax-manifest-overrides).

**Garmin and Oura sign-in.** Only if you set `oauthCallbackScheme`: register the same scheme on the sign-in callback activity — see [Configuration → Garmin and Oura Sign-In](05-configuration.md#garmin-and-oura-sign-in).

**Optional permissions the SDK leaves to you.** `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` for the OEM battery-manager exemption — see the [Permissions Rationale](../android/03-permissions.md#permissions-rationale) and [OEM Battery Optimization](../android/09-troubleshooting.md#oem-battery-optimization). `SCHEDULE_EXACT_ALARM` is not needed: the SDK's reminders arrive around their planned time without it, so if you declared it only for the SDK you can remove it — see [Engagement / Reminders](../android/03-permissions.md#engagement--reminders).

**Your Play listing.** Declare the permissions you ship in the Data Safety form and your privacy policy; the rationale matrix on the Android permissions page is written to be lifted into both. Listing the SDK-merged permissions explicitly in your own manifest, as the demo does, keeps that declaration reviewable in one place.

### Launch mode

The React Native template declares `MainActivity` with `android:launchMode="singleTask"`, and that is the right mode for a React Native host: the alternative, `singleTop`, would stack a second `MainActivity` — a second React root — over the SDK UI whenever the SDK is on top. With `singleTask`, a tap on a Rolla notification reaches the running `MainActivity` through `onNewIntent`, arrives in JavaScript as the `onNotificationTap` event, and your `openScreen()` call presents the SDK on the tapped screen — see [API Reference → Notification Taps](08-api-reference.md#notification-taps). The one tap that skips `MainActivity` is a workout notification tapped while the SDK UI is open: the SDK brings its own UI to the front, and no `onNotificationTap` arrives.

### Notification Channels

The SDK creates its notification channels itself, with brand-neutral names that read naturally under your app's name in system settings — nothing to declare. See [Android Permissions → Notification Channels](../android/03-permissions.md#notification-channels).

## Runtime Prompts

Runtime permission prompts — the Bluetooth, location, motion, camera and Health Connect dialogs — are driven by the SDK from its own UI when the user reaches the feature that needs them. Your React Native code calls no permission API. The exception on iOS is Bluetooth: its prompt appears when the SDK starts in the engine (`warmUpEngine()`, the first `show()` or a headless call), unless both `'activityTracking'` and `'band'` are disabled. The exception is the headless methods: because there is no SDK UI to prompt from, a missing permission makes them resolve with a typed reason (`bluetoothPermissionRequired`, `healthConnectPermissionRequired`, …), or report a single sync stream as `permissionRequired`, instead of prompting, unless `syncHealthData` runs with `requestPermissions` (from 0.2.4) — see [API Reference → Headless Methods](08-api-reference.md#headless-methods).

---

**Previous:** [Installation](02-installation.md) | **Next:** [Code Integration](04-code-integration.md) | **Home:** [README](README.md)
