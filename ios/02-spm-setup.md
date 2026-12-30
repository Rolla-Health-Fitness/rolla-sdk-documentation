# Swift Package Manager Setup

This section covers adding the Rolla SDK to your project with Swift Package Manager (SPM), and moving to it from CocoaPods.

> **SDK 0.2.6 or later.** Earlier versions do not build through SPM. If your app stays on CocoaPods, follow [CocoaPods Setup](02-cocoapods-setup.md) instead. Use one or the other, not both: with both, the SDK is embedded twice.

## Add the Package

1. In Xcode, choose **File > Add Package Dependencies...**
2. Enter the package URL:

   ```
   https://github.com/Rolla-Health-Fitness/rolla-sdk-release-ios.git
   ```

3. Set the dependency rule to **Exact Version** and enter `0.2.6`.
4. Click **Add Package**, then add the `RollaSDK` library to your app target.

If your dependencies live in a `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/Rolla-Health-Fitness/rolla-sdk-release-ios.git", exact: "0.2.6")
],
targets: [
    .target(name: "YourTarget", dependencies: [
        .product(name: "RollaSDK", package: "rolla-sdk-release-ios")
    ])
]
```

The first download is about 260 MB. Xcode embeds and signs the frameworks for you: there is no build setting to change and no script phase to add.

> Check the [iOS release repo](https://github.com/Rolla-Health-Fitness/rolla-sdk-release-ios) for the latest version.

## Libraries Your App Already Uses

- **Mapbox and Turf** are part of the Rolla SDK package. If your app also adds the Mapbox Maps SDK or Turf through SPM, in any version, Xcode refuses both with `multiple packages declare targets with a conflicting name`. Contact Rolla support before you integrate.
- **NordicDFU and ZIPFoundation** are resolved as ordinary packages, so your app and the SDK share one copy. The SDK needs exactly NordicDFU `4.16.0` and ZIPFoundation `0.9.19`; if your own requirement does not allow those versions, Xcode cannot resolve the packages.

## Move from CocoaPods

1. Remove `pod 'RollaSDK'` and the `rolla-sdk-release-ios.git` `source` line from your `Podfile`.
2. If other pods remain, run `pod install` and keep opening the `.xcworkspace`. If none remain, run `pod deintegrate` and open the `.xcodeproj` from now on.
3. Add the package as described above.

Your code does not change: `import RollaSDK` and the whole API stay the same.

If you use [Live Activities](09-live-activities.md), the SDK's `LiveWorkoutAttributes.swift` is no longer under `Pods/`. Take it from the [iOS release repo](https://github.com/Rolla-Health-Fitness/rolla-sdk-release-ios) at the tag of your SDK version, in `Sources/LiveActivities/`, or in Xcode under **Package Dependencies > RollaSDK**.

---

**Previous:** [Prerequisites](01-prerequisites.md) | **Next:** [Permissions & Entitlements](03-permissions-and-entitlements.md) | **Home:** [README](README.md)
