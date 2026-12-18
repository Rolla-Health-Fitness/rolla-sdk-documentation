# Apple Health Integration

The Rolla SDK includes a full Apple Health integration for reading HealthKit data. This section covers required setup, supported data types, availability, and platform notes.

Partners do **not** need to write any HealthKit code — the SDK handles all reading automatically. However, your app must be configured correctly for HealthKit access.

## Required Setup

Make sure you have completed:

1. **Info.plist entries** — `NSHealthShareUsageDescription` (see [Permissions & Entitlements](03-permissions-and-entitlements.md))
2. **HealthKit capability** — Added via Xcode Signing & Capabilities (see [Permissions & Entitlements](03-permissions-and-entitlements.md))

No additional code is required. When the user opens the SDK and navigates to the integrations section, the SDK will prompt the user for Apple Health permissions automatically. If your app builds its own connect screen, `connectDataSource(.appleHealth)` shows the same prompt — see [API Reference → Data Sources](10-api-reference.md#data-sources).

## Supported Health Data Types

The SDK reads the following 15 HealthKit data types:

| Data Type | Read | Write |
|-----------|:----:|:-----:|
| Steps | Yes | No |
| Heart Rate | Yes | No |
| Heart Rate Variability (HRV) | Yes | No |
| Resting Heart Rate | Yes | No |
| Active Energy Burned | Yes | No |
| Sleep Analysis (with stages: awake, light, deep, REM; sleep recorded without stages is kept as Sleeping) | Yes | No |
| Workouts | Yes | No |
| Workout Routes | Yes | No |
| Distance Walking/Running | Yes | No |
| Distance Cycling | Yes | No |
| Cycling Cadence (iOS 17+) | Yes | No |
| Cycling Power (iOS 17+) | Yes | No |
| Running Speed (iOS 16+) | Yes | No |
| Weight (maps to HealthKit Body Mass) | Yes | No |
| Blood Pressure (systolic + diastolic) | Yes | No |

> **Note:** Resting Heart Rate is worked out from overnight heart rate whenever there is any. The value Apple Health reports is used only for nights without overnight heart rate. Reading it is new in 0.2.3: a user whose primary data source is Apple Health and who connected it on an earlier version sees the Health permission sheet once more, for resting heart rate, on the next sync from the SDK's Home screen or when your app calls `connectDataSource(.appleHealth)`, and stays connected whatever they answer. A headless [`syncHealthData`](10-api-reference.md#synchealthdata) keeps running for such a user before the sheet has been shown; resting heart rate is simply not read until then.

## Apple Health Availability

Apple Health support is built in and always available. The SDK gracefully handles devices without HealthKit support (e.g. iPads without the Health app) — on those devices, Apple Health features simply won't appear.

## Background Sync

Available from 0.2.4, and optional. With the HealthKit Background Delivery entitlement, iOS wakes your app when a watch or another app saves data to Apple Health, and the SDK runs the same sync as [`syncHealthData`](10-api-reference.md#synchealthdata) with no UI, so a finished workout reaches Rolla without the user opening your app. Without the entitlement nothing changes: Apple Health is read when the SDK is opened or when your app calls `syncHealthData`.

**Setup.** Add the Background Delivery option of the HealthKit capability (see [Permissions & Entitlements](03-permissions-and-entitlements.md#healthkit-background-delivery-optional)). No extra entry in `UIBackgroundModes` is needed.

**Code.** There is nothing to call. Every `Rolla` instance you create registers for the wakes, and the latest one runs the sync; the result arrives in [`rollaDidCompleteHealthDataSync(_:result:)`](10-api-reference.md#sync-events). Keep a strong reference to that instance for as long as the user is signed in: once it is released the SDK still syncs while its engine runs, but no delegate hears the result, and a wake that launches your app finds nothing to sync with. One thing is yours: when iOS has to launch your app for a wake, no screen is shown, so create the signed-in user's `Rolla` instance in `application(_:didFinishLaunchingWithOptions:)`, not only when a screen appears:

```swift
func application(_ application: UIApplication,
                 didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    if let session = SessionStore.current {          // your own signed-in check
        rolla = Rolla(configuration: makeRollaConfiguration(for: session))
        rolla?.delegate = self
    }
    return true
}
```

A wake that finds no instance within 25 seconds is dropped, and its data is read by the next sync.

**Behavior.** The SDK turns the delivery on while Apple Health is the user's primary data source and off when that changes or the user logs out. Wakes that arrive while your app is on screen are ignored, as the SDK syncs there anyway. iOS decides the timing: workouts, sleep, weight and blood pressure usually arrive within minutes, steps at most hourly, with heart rate, HRV and resting heart rate read on every wake. Nothing is delivered while the phone is locked, since Health data cannot be read then. The next sync reads whatever a wake missed.

---

**Previous:** [Configuration](05-configuration.md) | **Next:** [Token Management](07-token-management.md) | **Home:** [README](README.md)
