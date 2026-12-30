# Permissions & Entitlements

This section covers configuring permissions in `Info.plist` and entitlements in your `.entitlements` file. For the partner-facing justification of each permission for your privacy policy and **App Store Connect → App Privacy** form — see the [Permissions Rationale](#permissions-rationale) matrix at the bottom of this page.

## Configure Info.plist

Add the following permissions to your `Info.plist` file:

### Background Modes

```xml
<key>UIBackgroundModes</key>
<array>
    <string>location</string>
    <string>bluetooth-central</string>
</array>
```

> **No Rolla device and no workout recording?** From 0.2.4 leave both modes out; see [Running Without Bluetooth and Location](05-configuration.md#running-without-bluetooth-and-location).

### Bluetooth Permissions

```xml
<key>NSBluetoothAlwaysUsageDescription</key>
<string>Bluetooth access allows the app to connect to your fitness band and keep syncing health data and activity metrics reliably.</string>

<key>NSBluetoothPeripheralUsageDescription</key>
<string>The app uses Bluetooth to connect to your fitness band and sync health data and activity metrics.</string>
```

### Location Permissions

```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>The app uses your location to track outdoor activities like running and cycling. With 'While Using the App', your route is recorded only when the app is open on screen.</string>

<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string>The app uses your location to accurately track outdoor activities like running and cycling even when your phone is locked or the app is in the background.</string>
```

### Mapbox Token

The SDK uses Mapbox for map rendering (e.g. activity route maps). Add the Mapbox access token to your `Info.plist`:

```xml
<key>MBXAccessToken</key>
<string>your-mapbox-access-token</string>
```

You will receive the Mapbox token from Rolla along with your partner credentials.

### Apple Health Permissions

```xml
<key>NSHealthShareUsageDescription</key>
<string>The app reads your Apple Health data — such as heart rate, steps, sleep, and workouts — to provide personalised health insights and keep your metrics in sync.</string>
```

> **Note:** The SDK reads Apple Health data only — it does not write to HealthKit. Only `NSHealthShareUsageDescription` is required.

### Motion & Fitness (Required for smartphone-only workouts)

Smartphone-only workout tracking lets workouts be started and tracked with no paired wearable, using the phone's pedometer for steps and cadence. The SDK uses `CMPedometer` for this, which requires a motion usage description:

```xml
<key>NSMotionUsageDescription</key>
<string>Used to count steps and measure cadence during workouts when no fitness band is connected.</string>
```

> **Breaking — add this key or the app will crash.** iOS terminates any app that calls `CMPedometer.startUpdates` without an `NSMotionUsageDescription` string declared in its `Info.plist`. If you omit the key, the app will `SIGABRT` the first time a user starts a smartphone-only workout. Add the key with a user-facing rationale (the string above is a suggestion — adjust the wording to match your app's voice).

### Camera (Required for the nutrition photo scan)

AI meal estimation in the nutrition module can start from a photo of the meal, taken with the camera inside the SDK. Opening the camera requires a camera usage description:

```xml
<key>NSCameraUsageDescription</key>
<string>The app uses the camera to photograph a meal and estimate its nutrition. Photos are only sent when you choose to scan one, and nothing is logged until you confirm the estimate.</string>
```

> **Breaking — add this key or the app will close.** iOS terminates any app that asks for the camera without an `NSCameraUsageDescription` string declared in its `Info.plist`, so add the key before updating to 0.2.0. Add it even if AI meal estimation is not enabled for your app yet — Rolla can enable it later without an SDK update. No Podfile change is needed. The string above is a suggestion — adjust the wording to match your app's voice.

## Configure Entitlements

Bluetooth needs no entitlement: the `bluetooth-central` entry in `UIBackgroundModes` (see [Background Modes](#background-modes)) is what keeps the band connected in the background.

### HealthKit (Required for Apple Health)

Add the HealthKit capability in Xcode:

1. Select your target in Xcode
2. Go to Signing & Capabilities tab
3. Click **+ Capability**
4. Add **HealthKit**

This adds to the entitlements file:

```xml
<key>com.apple.developer.healthkit</key>
<true/>
<key>com.apple.developer.healthkit.access</key>
<array/>
```

> **Note:** The HealthKit entitlement requires the app to be registered on an Apple Developer account.

### HealthKit Background Delivery (Optional)

Available from 0.2.4. To have Apple Health sync while your app is in the background, tick **Background Delivery** under the HealthKit capability in Xcode. This adds to the entitlements file:

```xml
<key>com.apple.developer.healthkit.background-delivery</key>
<true/>
```

The App ID needs HealthKit with the Background Delivery option enabled on your Apple Developer account, and provisioning profiles made before that must be regenerated. Without the entitlement the SDK behaves as before. What it does and the one line of code it needs: [Apple Health → Background Sync](06-apple-health.md#background-sync).

## Permissions Rationale

This section is the partner-facing justification for every permission the SDK requests on iOS. The wording is intended to be lifted into a privacy policy or pasted into the **App Store Connect → App Privacy** form. Permissions are grouped by the user-visible capability they gate.

### Location

| Permission | Required / Optional | Rationale |
|------------|---------------------|-----------|
| `NSLocationWhenInUseUsageDescription` | Required for any GPS-tracked activity | During an outdoor activity the SDK records the user's GPS trace via `CLLocationManager` to draw the route polyline, compute distance, pace, and elevation. *While Using the App* authorization is enough to record a workout that stays in the foreground (e.g. on a phone-mounted handlebar with the screen on). |
| `NSLocationAlwaysAndWhenInUseUsageDescription` | Optional, strongly recommended | Outdoor workouts are routinely longer than the screen-on timeout. *Always* authorization combined with `UIBackgroundModes: location` lets `CLLocationManager` keep delivering fixes when the app is backgrounded or the phone is locked. Without it, **the polyline drops out as soon as the user locks the phone** — runs longer than the screen-on timeout will record incomplete routes. The SDK explicitly sets `allowsBackgroundLocationUpdates = true` and `pausesLocationUpdatesAutomatically = false` so iOS does not opportunistically pause the stream during a workout. |

> **Note on `NSLocationAlwaysUsageDescription`:** This is a legacy iOS-10-and-below key. iOS 11+ uses `NSLocationAlwaysAndWhenInUseUsageDescription` exclusively. Declaring the legacy key alongside it is harmless and is what Rolla's own app does for safety; new integrations targeting iOS 12+ can omit it.

### Bluetooth

| Permission | Required / Optional | Rationale |
|------------|---------------------|-----------|
| `NSBluetoothAlwaysUsageDescription` | Required for any band-paired feature | The SDK initializes a `CBCentralManager` to scan for and connect to Rolla fitness bands. iOS 13+ shows the system Bluetooth prompt the moment `CBCentralManager` is allocated: when the SDK starts in the engine, and never when the host disables both `activityTracking` and the `band` data source. |
| `NSBluetoothPeripheralUsageDescription` | Optional | Legacy iOS-12-and-below companion key. The SDK does not act as a peripheral (no `CBPeripheralManager` allocations), but Apple's static analyzer will warn if only one of the two Bluetooth keys is present, so we recommend declaring it for compatibility with older deployment targets and to silence the warning. |

### Apple Health

| Permission | Required / Optional | Rationale |
|------------|---------------------|-----------|
| `NSHealthShareUsageDescription` | Optional, strongly recommended | The SDK reads the user's HealthKit data — heart rate, resting heart rate, HRV, steps, distance, calories, sleep, workouts, weight, blood pressure — via `HKHealthStore.requestAuthorization(toShare: [], read: readTypes)` so the Rolla feed reflects every workout the user does, including ones recorded by Apple Watch, Strava, Nike Run Club, etc. Without it, the user only sees workouts recorded inside Rolla. |
| HealthKit Entitlement | Required if Apple Health is enabled (build-time) | App Store capability that authorizes the HealthKit APIs the SDK uses to read Apple Health data. Configured in `.entitlements`, not `Info.plist`. |
| HealthKit Background Delivery Entitlement | Optional | Lets iOS wake the app when new data is saved to Apple Health, so the SDK can upload it without the user opening the app. The same data types are read as in the foreground; nothing is written. |

> **Note on `NSHealthUpdateUsageDescription`:** The SDK passes an empty `toShare` array — it does **not** write back to HealthKit. Rolla's own app declares the write key out of caution, but a partner integration whose product does not write to HealthKit can omit it. If you call any HealthKit write API in your own host code, declare it.

### Motion & Fitness

| Permission | Required / Optional | Rationale |
|------------|---------------------|-----------|
| `NSMotionUsageDescription` | Required if smartphone-only workouts are reachable | The SDK uses `CMPedometer` to count steps and measure cadence when a workout is tracked from the phone alone (no paired band). iOS shows the system Motion & Fitness prompt the first time `CMPedometer` is started, and **hard-terminates the app (`SIGABRT`) if the key is absent** — so the key must be present in any build where a user can start a phone-only workout, even if the user later denies the prompt. With the permission denied the workout still records via GPS, but step- and cadence-based metrics are unavailable. |

### Camera

| Permission | Required / Optional | Rationale |
|------------|---------------------|-----------|
| `NSCameraUsageDescription` | Required | The SDK opens the camera so the user can photograph a meal for an AI nutrition estimate. iOS shows the system camera prompt the first time the camera opens, and **terminates the app if the key is absent** — so the key must be present in every build, even before AI meal estimation is enabled for your app. Photos are cropped, turned upright and stripped of location and other hidden metadata on the phone, sent only when the user scans, and deleted once the estimate comes back. |

### Background Modes

| Permission | Required / Optional | Rationale |
|------------|---------------------|-----------|
| `UIBackgroundModes: location` | Required for full-route recording with *Always* location | Pairs with `NSLocationAlwaysAndWhenInUseUsageDescription` to let `CLLocationManager` deliver fixes while the app is backgrounded. |
| `UIBackgroundModes: bluetooth-central` | Required for sustained band connection | Allows the SDK's `CBCentralManager` to maintain its GATT connection to the band when the user locks the phone or switches apps mid-workout. Without this background mode, iOS suspends the connection within ~10 seconds of the app going to the background and the band shows as "disconnected" on the workout screen. |
| `UIBackgroundModes: remote-notification` | Optional | Currently declared by Rolla's own app for silent-push delivery of post-workout insights from the Rolla backend. A partner integration that does not subscribe to those silent pushes can omit it. |

### Live Activities

| Permission | Required / Optional | Rationale |
|------------|---------------------|-----------|
| `NSSupportsLiveActivities` | Optional | During an active workout the SDK posts a Live Activity via `Activity.request(attributes:content:pushType: nil)` that displays elapsed time, current pace, and heart rate on the lock screen and in the Dynamic Island. |
| `NSSupportsLiveActivitiesFrequentUpdates` | Optional, recommended alongside the above | Lets the SDK push updates more often than the default ~1/15s budget, which is what makes the on-screen pace number flow rather than tick. |

---

**Previous:** [Swift Package Manager Setup](02-spm-setup.md) or [CocoaPods Setup](02-cocoapods-setup.md) | **Next:** [Code Integration](04-code-integration.md) | **Home:** [README](README.md)
