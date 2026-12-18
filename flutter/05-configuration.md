# Configuration

Everything you can shape about the SDK — branding, language, modules, data sources, UI chrome — is a parameter of `RollaSDK.initializeWithToken(...)`. This page is the complete configuration reference: the full parameter table first, then a closer look at each configurable surface.

> **Configuration is read at initialization.** Apart from tokens, which you can push live with `RollaSDK.updateToken()` (see [Token Management](06-token-management.md)), the options apply for the lifetime of the SDK instance. To change branding, language, modules or data sources, call `initializeWithToken` again with the new values — it disposes and rebuilds the SDK — and re-render `RollaSdkHome`.

## `initializeWithToken` Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `accessToken` | `String` | Yes | — | JWT access token from `POST /api/login` |
| `userId` | `String` | Yes | — | User identifier for local data namespacing (per-user storage isolation). Pass the JWT `sub` claim (`JwtDecoder.extractUserId`) or your own stable id, never empty, and the same value to `RollaSdkHome`. Never sent to the backend |
| `partnerId` | `String` | Yes | — | Partner identifier provided by Rolla |
| `environment` | `RollaEnvironment` | No | `production` | Target backend: `rnd` (sandbox) or `production`. Must match where the token was issued — see [Code Integration](04-code-integration.md#environment-values) |
| `baseUrl` | `String?` | No | from `environment` | Override the backend URL; leave unset to use `environment.baseUrl` |
| `refreshToken` | `String?` | No | unset | Refresh token for the SDK's own credential renewal |
| `tokenExpiresIn` | `Duration?` | No | unset | Access-token lifetime, for proactive refresh. A `Duration`, not seconds — wrap `expires_in` with `Duration(seconds: …)` |
| `onTokenExpired` | `Future<TokenRefreshResult?> Function()?` | No | unset | Invoked when the SDK cannot refresh internally. See [Token Management](06-token-management.md) |
| `onLogout` | `VoidCallback?` | No | unset | The user signed out from inside the SDK |
| `onSessionExpired` | `VoidCallback?` | No | unset | Every refresh path failed; the session is unrecoverable |
| `onRequestDismiss` | `VoidCallback?` | No | unset | The SDK asks your app to pop its route (back button, or back from a screen opened with `openScreen`). **Pure-Flutter hosts must supply this** to use the back button |
| `hideBottomNavigation` | `bool` | No | `false` | Hide the bottom navigation (the feature tabs and More), leaving only the add (＋) button. See [Bottom navigation](#bottom-navigation). Home then shows an entry card with an Activities row, and a Nutrition row and an Insights row while their modules are enabled, so all three stay reachable; back from any returns to Home |
| `showAddButton` | `bool` | No | `true` | The add (＋) button in the bottom bar, which opens the quick actions (start a workout, log a meal, ...). `false` hides the button and its quick actions; together with `hideBottomNavigation: true` no bottom bar is drawn at all. See [Bottom navigation](#bottom-navigation) |
| `showBackButton` | `bool` | No | `false` | Back button in the SDK's top app bar that calls `onRequestDismiss` |
| `showOptionsButton` | `bool` | No | `true` | Three-dot options action at the trailing edge of the Home app bar. Tapping it opens an "Options" bottom sheet with shortcuts into the SDK's features that you haven't disabled. See [Options button](#options-button) |
| `showGoalsSection` | `bool` | No | `false` | Show the user's goals at the bottom of the Home screen, with an edit action. See [Goals on Home](#goals-on-home) |
| `showDataSourceScreens` | `bool` | No | `true` | The SDK's own screens for connecting data sources and for the historical import offer. `false` when your app builds them with the [data-source calls](07-api-reference.md#data-sources). See [Data source screens](#data-source-screens) |
| `showAccountSettings` | `bool` | No | `false` | Credential-management screens in Settings (change / reset password, change e-mail, delete account) — for hosts that let the SDK manage the Rolla account |
| `removeRollaBandReferences` | `bool` | No | `true` | Generic "fitness device" wording instead of Rolla Band naming. See [Rolla Band references](#rolla-band-references) |
| `isProfileComplete` | `bool?` | No | `null` | Whether the user's profile is already complete. See [Profile completeness](#profile-completeness) |
| `oauthCallbackScheme` | `String?` | No | unset (browser flow) | Custom URL scheme that brings the user back to your app after a Garmin or Oura sign-in: the connect runs in an in-app sign-in session that closes itself when the provider is done. Must match the `app_scheme` Rolla configures for your partner account. Android apps also register it in their manifest — see [Permissions → Garmin and Oura sign-in return](03-permissions.md#garmin-and-oura-sign-in-return-oauthcallbackscheme); iOS needs no registration. Unset keeps the existing flow in the external browser |
| `language` | `RollaLanguage?` | No | unset (profile-driven) | Forces the SDK UI language for the instance's lifetime. See [Language](#language) |
| `disabledModules` | `Set<RollaDisabledModule>` | No | `{}` (nothing disabled) | Modules whose entire UI is hidden across the SDK. See [Module configuration](#module-configuration) |
| `disabledDataSources` | `Set<RollaDataSource>` | No | `{}` (all offered) | Data sources whose connect option is hidden wherever the user picks a source to connect. See [Data source configuration](#data-source-configuration) |
| `branding` | `Branding?` | No | unset (SDK defaults) | Visual identity. See [Custom branding](#custom-branding-optional) |

The same options exist on the native wrappers' `RollaConfiguration`; the changelog names them by their native names. The differences in naming: the native `RollaBranding.hostAppName` is `Branding.appName`, `RollaBranding.themeMode` is `Branding.defaultThemeMode`, and `RollaBranding.removeRollaBandReferences` is the `removeRollaBandReferences` parameter here.

For the identity and auth essentials (`accessToken`, `partnerId`, `environment`) and a minimal setup example, see [Code Integration](04-code-integration.md).

## Custom Branding (Optional)

Pass a `Branding` instance via the `branding:` parameter. Colors are `dart:ui` `Color` values — use the `0xAARRGGBB` literal, not a hex string:

```dart
import 'package:flutter/material.dart';
import 'package:rolla_sdk/rolla_sdk.dart' show Branding;

const Branding partnerBranding = Branding(
  // These shape the SDK UI
  appName: 'Your App Name',                  // names your app in consent and permission copy
  primaryColor: Color(0xFF1976D2),           // seeds the SDK's entire color scheme, light and dark
  defaultThemeMode: ThemeMode.system,        // light | dark | system
  headerLogoAsset: null,                     // your logo, pre-bundled into the SDK by Rolla; null shows no logo
  privacyUrl: 'https://example.com/privacy', // privacy link on the consent screen
  defaultLocale: null,                       // fallback locale when no language is configured or stored

  // Required by the constructor, not used by the SDK UI
  secondaryColor: Color(0xFF625B71),
  accentColor: Color(0xFF7D5260),
  brightness: Brightness.light,
);
```

Then hand it to the initializer (see [Code Integration](04-code-integration.md) for the full call):

```dart
await RollaSDK.initializeWithToken(
  // ... credentials, environment, and callbacks ...
  branding: partnerBranding,
);
```

- **`appName`** — your app's display name. SDK copy that refers to the app names it explicitly — the consent screen's legal intro and the battery-optimization / motion-permission prompts — in every SDK language. It is also the `MaterialApp.title` of the SDK shell.
- **`primaryColor`** — seeds the whole SDK color scheme (buttons, navigation, inputs, charts, share cards) in both light and dark themes; it is not just an accent. The loading indicator shown while the SDK starts uses it too.
- **`defaultThemeMode`** — the theme the SDK UI runs in: `ThemeMode.light`, `ThemeMode.dark`, or following the device setting (`ThemeMode.system`).
- **`headerLogoAsset`** — path of your logo inside the SDK bundle (see [Branding assets](#branding-assets) below). `null` shows no logo: a `Branding` you pass replaces the defaults, so the SDK's default logo is not used.
- **`privacyUrl`** — your privacy policy, linked from the consent screen's "privacy policy" text.
- **`defaultLocale`** — a fallback UI locale, consulted only when `language` is unset and the user has neither a stored pick nor a profile language yet.

> **A `Branding` you pass replaces the SDK's built-in defaults as a whole**, not field by field. Unlike the native wrappers, where an unset `RollaBranding` field keeps the default, a `null` `privacyUrl` here means the consent screen has no privacy link. Set every field you care about. Passing no `branding` at all keeps the complete default look.

> **Color literals only.** `Color(0xFF1976D2)` is opaque blue — the leading `FF` is the alpha byte. Passing a bare `0x1976D2` yields a fully transparent color.

The class declares further optional fields (`termsUrl`, `onboardingImageAsset`, `signUpImageAsset`, the `auth*` text and background fields, `partnerId`) that this version of the SDK does not render. Leave them unset. The full declaration is in [API Reference → `Branding`](07-api-reference.md#branding).

### Style (`BrandingStyle`)

New in 0.2.1. `Branding.style` restyles the SDK screens beyond the primary color. Every option is optional and an unset one keeps the SDK's own look, so a `Branding` without `style` renders exactly as before.

```dart
import 'package:rolla_sdk/rolla_sdk.dart' show Branding, BrandingStyle, ThemedColor;

const BrandingStyle partnerStyle = BrandingStyle(
  fontFamily: 'Inter',          // a Google Fonts family, or a font your app bundles
  buttonRadius: 12,             // corner radius of the SDK's primary and secondary buttons
  decorativeRings: false,       // the dotted rings behind some headers
  background: ThemedColor(Color(0xFFFBF8F5), Color(0xFF141012)), // light, then an optional dark value
  cardBackground: ThemedColor(Color(0xFFF7F3EF), Color(0xFF1E1A1C)),
  textPrimary: ThemedColor(Color(0xFF2B1A24), Color(0xFFF7F1F4)),
  accent: ThemedColor(Color(0xFF6B2A55), Color(0xFFE5B8D5)),
);
```

Pass it as `style: partnerStyle` in your `Branding`.

| Option | Type | Restyles |
|--------|------|----------|
| `fontFamily` | `String?` | The SDK's text. Cyrillic text falls back to Noto Sans |
| `buttonRadius` | `double?` | Corner radius of the primary and secondary buttons |
| `decorativeRings` | `bool` | The decorative rings; `false` removes them |
| `background`, `surface` | `ThemedColor?` | Page background and surfaces such as sheets |
| `cardBackground`, `cardBorder` | `ThemedColor?` | Card fill and border |
| `divider` | `ThemedColor?` | Dividers |
| `textPrimary`, `textSecondary` | `ThemedColor?` | Text colors |
| `accent` | `ThemedColor?` | Accent color |
| `metricIcon` | `ThemedColor?` | Metric icons |
| `metrics` | `BrandingMetricColors` | One color per metric: `sleep`, `heartRate`, `restingHeartRate`, `hrv`, `steps`, `activePoints`, `activeCalories`, `moveHours`, `weight`, `bloodPressure` |
| `scores` | `BrandingScoreColors` | `readiness`, `activity`, `health`, and the score bars `barHigh`, `barModerate`, `barLow` |
| `sleepStages` | `BrandingSleepStageColors` | `awake`, `light`, `deep`, `rem`, `inBed`, `sleeping` (sleep recorded without stages; falls back to the `light` color) |

A `ThemedColor` takes the light value and an optional dark one; without a dark value the light one is used in both themes. If you keep your branding as JSON, the same options form a `style` object with `#RRGGBB` or `#AARRGGBB` strings, read with `BrandingStyle.fromJson`:

```json
{
  "fontFamily": "Inter",
  "buttonRadius": 12,
  "decorativeRings": false,
  "background": {"light": "#FBF8F5", "dark": "#141012"},
  "metrics": {"heartRate": {"light": "#C2185B"}}
}
```

`style` is available to Flutter hosts only; the native iOS, Android and React Native `RollaBranding` cannot set it yet.

## Branding Assets

Image assets used by the SDK (such as the logo referenced by `headerLogoAsset`) must be **pre-bundled inside the SDK package** at build time — they are loaded from the SDK's own asset bundle, not from your app's `pubspec.yaml` assets, and the header logo must be an **SVG** (the SDK renders it with its own SVG widget).

During onboarding, coordinate with Rolla to supply:

- Your partner logo (SVG) for use in the app header and share cards
- Any other brand assets you want displayed within the SDK

Rolla will bundle these into the SDK and provide the correct asset path to use in your `Branding`.

## Rolla Band References

The SDK can refer to the paired wearable either generically ("fitness device") or specifically as the "Rolla Band" throughout its UI. This is controlled by the `removeRollaBandReferences` parameter:

```dart
await RollaSDK.initializeWithToken(
  // ...
  removeRollaBandReferences: true, // Default — generic "fitness device" wording
);
```

- `true` (**default**) — the SDK uses generic "fitness device" wording. This is the right choice for most partner apps, which pair with their own-branded or third-party wearables rather than a Rolla-branded band.
- `false` — the SDK shows Rolla Band-specific references (naming, imagery, and copy that call out the Rolla Band by name).

## Language

By default the SDK renders in the language of the user's backend profile (see the [Profile guide](../sdk-auth-api/03-profile.md)). To force a specific UI language instead, set `language`:

```dart
await RollaSDK.initializeWithToken(
  // ...
  language: RollaLanguage.german,
);
```

- **Authoritative when set.** The configured language wins for the instance's lifetime — persisted in-SDK picks and the backend profile language cannot override it.
- **Applied at initialization.** Changing the language means calling `initializeWithToken` again, like any configuration change.
- **Kept in sync with the backend.** When the configured language differs from the user's profile, the SDK writes it to the profile when `RollaSdkHome` first mounts, so backend-generated content (goal labels, insights) arrives in the same language as the SDK UI.
- **Unset keeps the profile-driven behavior.** With `language` unset, the SDK follows the profile's language — which your app can set via [`POST /api/setprofile`](../sdk-auth-api/03-profile.md) if you manage language selection server-side.

### `RollaLanguage`

| Value | Language |
|-------|----------|
| `english` | English |
| `german` | German (Deutsch) |
| `spanish` | Spanish (Español) |
| `croatian` | Croatian (Hrvatski) |
| `bosnian` | Bosnian (Bosanski) |
| `serbianLatin` | Serbian — Latin script (Srpski) |
| `serbianCyrillic` | Serbian — Cyrillic script (Српски) |
| `arabic` | Arabic (العربية), right-to-left |

## Module Configuration

By default every module is enabled. To hide a module's entire UI everywhere it appears in the SDK, pass its `RollaDisabledModule` value in `disabledModules` (or omit the parameter to keep everything enabled):

```dart
await RollaSDK.initializeWithToken(
  // ...
  disabledModules: {RollaDisabledModule.weight, RollaDisabledModule.bloodPressure},
);
```

### `RollaDisabledModule`

`disabledModules` accepts the following values. These are the modules that can currently be turned off per integration:

| Value | Hides |
|-------|-------|
| `weight` | The Weight tracking module (weight logging, BMI, and targets) |
| `bloodPressure` | The Blood Pressure tracking and manual-logging module |
| `leaderboards` | The Leaderboards module (weekly/monthly competitive rankings) |
| `insights` | The Insights module (the Insights tab, the Home entry card's Insights row, and its unread badge). Also makes `RollaSDK.openScreen(RollaScreen.insights)` resolve as `screenDisabled` |
| `nutrition` | The Nutrition module (the Nutrition tab, the Meal quick action, the Home entry card's Nutrition row, and `RollaScreen.nutrition`, which then resolves as `screenDisabled`) |
| `groupActivities` | Group sessions (creating or joining a group from the activity setup, following the participants live, and Live Sharing) |
| `referrals` | The Referral page (the user's invite code and how many people joined with it), and its row on the More page |
| `activityTracking` | Live workout recording, and with it heart rate monitors and group sessions. Workout history, manual entries and workouts imported from a data source stay. See [Running without Bluetooth and location](#running-without-bluetooth-and-location) |
| `notifications` | The SDK's own notifications (the inactivity reminder, the device battery warning, the access reminder and the missing background location alert) and the permission request for them. See [Running Without Notifications](#running-without-notifications) |

Leaderboards let users compare their Health Score or Active Points against other users in your tenant over weekly and monthly periods, with join/leave controls per challenge type. Disable the module to hide competitive rankings everywhere in the SDK UI.

Insights are short personalized reads generated from the user's own health data, refreshed as new data syncs. Disable the module to remove the feed and every path to it from the SDK UI.

With the bottom navigation shown, Nutrition and Insights are features of the bar: each is a tab or a row on the More page, as the user arranged it (see [Bottom navigation](#bottom-navigation)). With `hideBottomNavigation: true`, the Home screen's Overview section shows one entry card instead: an Activities row (always shown), a Nutrition row, then an Insights row carrying the unread count. Each row opens its screen, and leaving the screen returns to Home. Disabling a module removes only its row.

Nutrition is on by default. It adds the Nutrition tab (one of the three default tabs of the bottom navigation), a Meal entry in the quick-action (＋) menu, and calls to the nutrition endpoints. It covers the daily calorie budget, meals, water, weight goals, meal plans and reusable day templates, all stored on the user's account. The budget needs the profile's gender, height and birthdate, a weight reading and a chosen weight goal; the SDK's onboarding collects the profile, and a user without a weight goal sets one in place of the tab — see the [Profile guide](../sdk-auth-api/03-profile.md) for setting profile data in advance. Apps updating from 0.1.15 gain the tab unless they pass `RollaDisabledModule.nutrition`.

AI meal estimation turns a photo or a short typed description into a meal. The user can edit the estimate — rename it, change portions, remove items — and nothing is logged until they confirm; it is saved as one meal, with the foods as its ingredients. Rolla enables it per partner on the backend, so there is nothing to configure in the SDK; where it is off, the photo scan and the typed-description option don't appear. Where it is on, the user agrees before the camera opens for the first time and can withdraw that agreement in the Nutrition settings screen. Photos are cropped, turned upright and stripped of location and other hidden metadata on the phone, sent only when the user scans, and deleted once the estimate comes back. The photo scan needs `NSCameraUsageDescription` on iOS and two manifest overrides on Android — see [Permissions & Entitlements](03-permissions.md).

Group sessions let users create or join a group from the activity setup with a session code and follow the other participants live — heart rate, Active Points, paused and delayed states — while their own recording continues unchanged. From 0.2.1 they also work for outdoor activities: every participant recording with GPS shows on the others' workout map with their name, speed or pace and heart rate, and shares their position every few seconds while the session runs, with the screen locked too. A session created from an outdoor activity starts with late joining off, so nobody can join with the code alone unless the host allows it. First use asks for a dedicated sharing consent, which the user can review and withdraw in Privacy settings. Rolla's backend decides availability per tenant, so nothing appears where it is off; pass `RollaDisabledModule.groupActivities` to hide group sessions regardless.

Live Sharing lets a user turn on a link for their workout and send it to people, who watch it live on a web page, optionally behind a password; the link stops working when the workout ends. Rolla's backend decides availability per tenant and it is off unless Rolla enables it for you, so nothing appears where it is off and there is nothing to configure in the SDK. It is part of group sessions: `RollaDisabledModule.groupActivities` hides it too.

The Referral page shows the user's invite code with copy and share, and how many people joined with it. Referrals are off for every partner until Rolla turns them on, so the page appears only where the backend offers it to the account; pass `RollaDisabledModule.referrals` to hide it regardless.

0.2.1 adds `referrals` to `RollaDisabledModule`, and 0.2.0 added `nutrition` and `groupActivities` to it and `nutrition` to `RollaScreen`, so an exhaustive `switch` over either enum needs the new cases, or a `default` branch.

0.2.4 adds `activityTracking` and `notifications` to `RollaDisabledModule`, so an exhaustive `switch` over it needs the new cases, or a `default` branch.

Additional modules will become disable-able in future releases. If there is a module you need to hide that isn't listed yet, contact Rolla during onboarding and we will prioritize adding it to `RollaDisabledModule`.

## Running Without Bluetooth and Location

Available from 0.2.4. An app that offers neither the Rolla device nor workout recording (its users connect Garmin, Oura, Apple Health or Health Connect) switches both off:

```dart
await RollaSDK.initializeWithToken(
  // ...
  disabledModules: {RollaDisabledModule.activityTracking},
  disabledDataSources: {RollaDataSource.band},
);
```

With both set the SDK never asks for Bluetooth, location or motion access: there is no pairing and no workout recording, and the permission screens and Settings rows for them are gone. Workout history, manual entries and workouts imported from a data source stay. What the SDK still asks for is notifications (unless you [turn them off](#running-without-notifications)), the camera for the nutrition photo scan, and Apple Health or Health Connect when the user connects one. A Rolla device paired under an earlier configuration is no longer connected or synced, and the headless band calls answer `noBandPaired`.

With only one of the two set, Bluetooth stays in use, for the Rolla device or for a heart rate monitor during a workout. Keep at least one other data source offered: if `disabledDataSources` hides every source your platform supports, the SDK keeps the Rolla device available (see [Data Source Configuration](#data-source-configuration)) and Bluetooth stays in use.

### Android

The SDK's manifest still merges its Bluetooth, location, activity-recognition and foreground-service declarations into your app, and only your app's manifest can remove them. Add this to `android/app/src/main/AndroidManifest.xml` (with `xmlns:tools="http://schemas.android.com/tools"` on `<manifest>`); your Play Console listing then needs no location or foreground-service declaration for the SDK:

```xml
<uses-permission android:name="android.permission.BLUETOOTH" tools:node="remove" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" tools:node="remove" />
<uses-permission android:name="android.permission.BLUETOOTH_ADVERTISE" tools:node="remove" />
<uses-permission android:name="android.permission.BLUETOOTH_SCAN" tools:node="remove" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" tools:node="remove" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" tools:node="remove" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" tools:node="remove" />
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" tools:node="remove" />
<uses-permission android:name="android.permission.ACTIVITY_RECOGNITION" tools:node="remove" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_LOCATION" tools:node="remove" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_CONNECTED_DEVICE" tools:node="remove" />

<application>
    <service android:name="com.rolla.sdk.location.LocationService" tools:node="remove" />
    <service android:name="com.rolla.sdk.ble.BleForegroundService" tools:node="remove" />
    <service android:name="com.rolla.sdk.dfu.DfuService" tools:node="remove" />
</application>
```

Remove them only with both values set: with one of the two, the SDK still uses Bluetooth and needs every declaration.

### iOS

Leave `location` and `bluetooth-central` out of `UIBackgroundModes`. Keep the Bluetooth, location and motion purpose strings in `Info.plist`: the SDK's Bluetooth, location and motion code is still part of your binary, and App Store Connect rejects an upload that links those frameworks without them. They are never shown to the user.

Live Activities run only during a recorded workout, so the widget extension and its setup ([Live Activities](../ios/09-live-activities.md)) are not needed either.

From 0.2.4 the iOS Bluetooth permission prompt appears when `initializeWithToken` runs, no longer when your app launches, and with both values set it never appears.

## Running Without Notifications

Available from 0.2.4. An app that sends its own notifications, or wants none from the SDK, switches the SDK's off:

```dart
await RollaSDK.initializeWithToken(
  // ...
  disabledModules: {RollaDisabledModule.notifications},
);
```

The SDK then never asks for the notification permission and posts and schedules nothing: no inactivity reminder, no device battery warning, no access reminder, no missing background location alert. Reminders it scheduled before the value was set are cancelled at the next app launch. The SDK also leaves `flutter_local_notifications` uninitialized, so your app can use that plugin for its own local notifications.

The ongoing Android notification of a running workout is not affected: Android requires it of a foreground service. The SDK no longer asks for the permission that shows it on Android 13 and later, so an app that keeps workout recording asks for `POST_NOTIFICATIONS` itself.

### Android

The SDK's manifest still merges its notification declarations into your app. Remove the scheduling ones in `android/app/src/main/AndroidManifest.xml` (with `xmlns:tools="http://schemas.android.com/tools"` on `<manifest>`), unless your own code schedules notifications with `flutter_local_notifications` or something else in your app starts at boot:

```xml
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" tools:node="remove" />

<application>
    <receiver android:name="com.dexterous.flutterlocalnotifications.ScheduledNotificationReceiver" tools:node="remove" />
    <receiver android:name="com.dexterous.flutterlocalnotifications.ScheduledNotificationBootReceiver" tools:node="remove" />
</application>
```

An app that also disables workout recording (`activityTracking`) and posts no notification of its own can remove the permission as well:

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" tools:node="remove" />
```

### iOS

Nothing to declare or remove. The Live Activity of a running workout is not a notification and stays.

## Bottom Navigation

The SDK's bottom bar holds three feature tabs, a fixed More tab and the add (＋) button. The default tabs are Health, Activities and Nutrition; every other feature (Insights, for example) opens from the More page, which also lists the account pages: Profile, Connections, Referral where the account offers it, App settings and Help & FAQ. With Edit App Navigation the user chooses which three features are tabs; the order is kept on the device for the signed-in user. There is no partner default order. A disabled module is left out of the bar and of More.

Two parameters shape the bar:

| `hideBottomNavigation` | `showAddButton` | The bar |
|------------------------|-----------------|---------|
| `false` (default) | `true` (default) | Three feature tabs, More and the add button |
| `false` | `false` | Three feature tabs and More |
| `true` | `true` | The add button only |
| `true` | `false` | No bottom bar |

```dart
await RollaSDK.initializeWithToken(
  // ...
  hideBottomNavigation: true, // your app provides the surrounding navigation
  showAddButton: false,       // and starts workouts and meal logging from its own UI
);
```

With the bar hidden the user stays on Home, so the tabs, the More page and the pages only More leads to are not shown. Activities, Nutrition and Insights stay reachable through the Home entry card (see [Module configuration](#module-configuration)), and your app can open individual screens with `openScreen` (see [API Reference → Host-Driven Navigation](07-api-reference.md#host-driven-navigation)).

## Options Button

On by default. The three-dot action at the trailing edge of the Home app bar opens an "Options" bottom sheet with shortcuts to Data Sources, Goals, Leaderboards and the FAQ — the entries for modules you disabled are left out. Pass `showOptionsButton: false` if your app reaches those screens through its own navigation, for example with `openScreen` (see [API Reference → Host-Driven Navigation](07-api-reference.md#host-driven-navigation)) or by leaving them to the SDK's More tab.

## Goals on Home

Off by default. With `showGoalsSection: true`, the bottom of the Home screen shows a Goals section — the user's selected goals, with an Edit action that opens the goals editor, or a select-goals call to action when none are selected yet:

```dart
await RollaSDK.initializeWithToken(
  // ...
  showGoalsSection: true,
);
```

The section is the bottom-most element of the Home scroll. It is particularly useful together with `showOptionsButton: false`, where it becomes the user's way to view and edit goals directly from Home. Users who reach the SDK with goals never selected are asked to choose them once, right after their first data-source connect — see [Goal selection after the first data-source connect](../sdk-auth-api/03-profile.md#goal-selection-after-the-first-data-source-connect).

## Data Source Configuration

By default the SDK offers every data source the user can connect (Rolla Band, Garmin, Oura, Apple Health on iOS, Health Connect on Android). To hide specific sources, pass their `RollaDataSource` values in `disabledDataSources` (or omit the parameter to offer everything):

```dart
await RollaSDK.initializeWithToken(
  // ...
  disabledDataSources: {RollaDataSource.garmin, RollaDataSource.oura, RollaDataSource.appleHealth},
);
```

A hidden source's connect option is suppressed everywhere the user picks a source to connect — the Data Sources screen and the onboarding data-source step. This is useful when you want to route users toward a specific source: disabling everything except the band, for example, sends users straight to the "Pair your band" flow.

### Behavior Notes

- **Deny-list semantics.** An empty set (the default) offers every source. Each value present hides that source. This matches `disabledModules`.
- **Already-connected sources stay visible.** If a user has already connected a source that you later disable, it still appears on the Data Sources screen so they can view or disconnect it — only offering a *new* connection is suppressed.
- **The band is a safety floor.** At least one source is always connectable. If you disable *every* source, the SDK keeps the Rolla device available so onboarding never dead-ends.
- **Band-only skips the picker.** If the Rolla Band is the only source left enabled, there is no data-source selection screen — onboarding takes the user straight to the band pairing screen, and the Data Sources entry is hidden from the Options sheet. Band status and unpairing remain available from the band button on the Home screen.

### `RollaDataSource`

| Value | Hides |
|-------|-------|
| `band` | The Rolla Band pairing option |
| `garmin` | Garmin Connect |
| `oura` | Oura |
| `appleHealth` | Apple Health (iOS only) |
| `healthConnect` | Health Connect (Android only) |

## Data Source Screens

On by default. The SDK UI offers its own Connections page, asks a user with no data source to pick one, and offers the historical import after a connect. Pass `showDataSourceScreens: false` if your app connects sources and offers the import from its own screens through the [data-source calls](07-api-reference.md#data-sources); the SDK then shows none of those screens. The Rolla device is not supported in a custom data sources UI. With `showDataSourceScreens: false`, a user pairs a device from the SDK UI's More page, under Connections, which is not shown when the bottom navigation is hidden ([`hideBottomNavigation: true`](#bottom-navigation)); with both options set, the device cannot be paired, so keep one of them off if your users pair a Rolla device. The Connections row is left out too when `RollaDataSource.band` is in `disabledDataSources`.

```dart
await RollaSDK.initializeWithToken(
  accessToken: accessToken,
  userId: userId,
  partnerId: partnerId,
  showDataSourceScreens: false,
);
```

## Profile Completeness

The SDK's own onboarding (consent, account details, goals) runs in front of Home when the user's profile is incomplete. `isProfileComplete` tells the SDK what to assume:

| Value | Behavior |
|-------|----------|
| `null` (default) | The SDK fetches the backend profile at startup and skips its account-details onboarding when the profile already carries a username, birthdate, gender, height and weight — which your backend can set in advance via [`POST /api/setprofile`](../sdk-auth-api/03-profile.md). Weight stays mandatory when the weight module is disabled, because calorie calculations depend on it |
| `true` | Your app owns onboarding and guarantees a complete profile; the SDK skips the check without an API call |
| `false` | Always run the account-details onboarding — a deterministic hook for testing |

## Invalid Values

Every option above is a Dart enum or typed value, so a misspelled module, language or data source is a compile error rather than a silent no-op. The only runtime check is on identity: `initializeWithToken` throws an `ArgumentError` when neither `userId` nor the token's `sub` claim resolves to a user — see [Code Integration](04-code-integration.md#initialize-with-a-token).

---

**Previous:** [Code Integration](04-code-integration.md) | **Next:** [Token Management](06-token-management.md) | **Home:** [README](README.md)
