# Configuration

Everything you can shape about the SDK — branding, language, modules, data sources — is set through `RollaConfiguration`, the object you pass to every `Rolla` method. This page is the complete configuration reference: the full field table first, then a closer look at each configurable surface. Every value is passed to the native SDK verbatim; the wrapper never substitutes fallbacks of its own.

> **Configuration is read at engine start.** Apart from tokens, which you can push live with `updateToken()` (see [Token Management](06-token-management.md)), a `RollaConfiguration` applies for the engine's lifetime. To change branding, language, modules, or data sources, call `Rolla.destroyEngine()` and pass the new configuration to your next call — see [Engine Lifecycle](07-engine-lifecycle.md).

## RollaConfiguration

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `token` | `string` | Yes | — | JWT access token from `POST /api/login` |
| `partnerId` | `string` | Yes | — | Partner identifier provided by Rolla |
| `refreshToken` | `string` | No | unset | Refresh token for automatic credential renewal |
| `tokenExpiresIn` | `number` | No | unset | Token lifetime in seconds |
| `userId` | `string` | No | Extracted from JWT | User identifier for local data namespacing (per-user storage isolation); defaults to the `sub` claim in the JWT if not provided. Not sent as a request header |
| `environment` | `'production' \| 'rnd'` | No | `'rnd'` | Target environment. See [Code Integration](04-code-integration.md#environment-values) |
| `language` | `RollaLanguage` | No | unset (profile-driven) | Forces the SDK UI language for the engine's lifetime. See [Language](#language) |
| `disabledModules` | `RollaDisabledModule[]` | No | `[]` (nothing disabled) | Modules whose entire UI is hidden across the SDK. See [Module Configuration](#module-configuration) |
| `disabledDataSources` | `RollaDataSource[]` | No | `[]` (all offered) | Data sources whose connect option is hidden wherever the user picks a source to connect. See [Data Source Configuration](#data-source-configuration) |
| `branding` | `RollaBranding` | No | unset | Visual identity overrides — every field optional, per-field merge. See [Custom Branding](#custom-branding-optional) |
| `showOptionsButton` | `boolean` | No | `true` | Render a three-dot options action at the trailing edge of the Home top app bar. Tapping it opens an "Options" bottom sheet with shortcuts into the SDK's features that you haven't disabled. Defaults to true because most partners need this entry point |
| `showGoalsSection` | `boolean` | No | `false` | Show the user's goals at the bottom of the Home screen, with an edit action. See [Goals on Home](#goals-on-home) |
| `oauthCallbackScheme` | `string` | No | unset (browser flow) | Custom URL scheme that brings the user back to your app after a Garmin or Oura sign-in. Must match the `app_scheme` Rolla configures for your partner account; Android apps also register it in their manifest. See [Garmin and Oura Sign-In](#garmin-and-oura-sign-in) |
| `showAddButton` | `boolean` | No | `true` | The add (+) button at the bottom of the SDK screens, which opens the quick actions (start a workout, log a meal, ...). `false` hides the button and its quick actions, leaving no bottom bar at all. See [Add Button](#add-button) |
| `showDataSourceScreens` | `boolean` | No | `true` | The SDK's own screens for connecting Garmin, Oura, Apple Health and Health Connect and for the historical import offer. `false` when your app builds them with the [data-source methods](08-api-reference.md#data-sources). See [Data Source Screens](#data-source-screens) |

For the identity and auth essentials (`token`, `partnerId`, `environment`) and a minimal setup example, see [Code Integration](04-code-integration.md).

## Custom Branding (Optional)

Every `RollaBranding` field is optional: a set field overrides the SDK's built-in default individually, and an unset field keeps it. Passing no branding at all keeps the complete default look.

```ts
import type { RollaBranding, RollaConfiguration } from '@rolla-health/react-native-sdk';

const branding: RollaBranding = {
  hostAppName: 'Your App Name',              // names your app in SDK copy — see below
  primaryColor: '#1976D2',                   // seeds the SDK's entire color scheme
  themeMode: 'system',                       // 'system' | 'light' | 'dark'
  headerLogoAsset: undefined,                // partner logo asset path (provided by Rolla)
  privacyUrl: 'https://example.com/privacy', // privacy link on the consent screen
};

const configuration: RollaConfiguration = {
  token,
  partnerId,
  branding,
};
```

- **`hostAppName`** — your app's display name. When set, SDK copy that refers to the app names it explicitly — the consent screen's legal intro and the battery-optimization / motion-permission prompts — in every SDK language. Unset keeps the generic "this app" wording.
- **`primaryColor`** — seeds the whole SDK color scheme (buttons, navigation, inputs, charts, share cards) in both light and dark themes; it is not just an accent. A hex string, `'#RRGGBB'` or `'#RRGGBBAA'`, parsed natively on both platforms — do **not** use React Native's `processColor()`, which returns a platform-specific integer the SDK does not accept.
- **`themeMode`** — the theme the SDK UI runs in: `'light'`, `'dark'`, or following the device setting (`'system'`).
- **`headerLogoAsset`** — path of your logo inside the SDK bundle (see [Branding Assets](#branding-assets) below).
- **`privacyUrl`** — your privacy policy, linked from the consent screen's "privacy policy" text. Unset keeps the SDK's default policy link.
- **`removeRollaBandReferences`** — whether the SDK uses generic "fitness device" wording or Rolla Band-specific naming. See [Rolla Band References](#rolla-band-references) below.

## Branding Assets

Image assets used by the SDK (such as partner logos referenced by `headerLogoAsset`) must be **pre-bundled inside the SDK** at build time — they cannot be shipped from your React Native bundle at runtime. The SDK runs in its own Flutter engine and has no access to your app's asset registry.

During onboarding, coordinate with Rolla to supply:

- Your partner logo (SVG format preferred) for use in the app header and share cards
- Any other brand assets you want displayed within the SDK

Rolla will bundle these into the SDK and provide the correct asset path to use in your `branding` configuration.

## Rolla Band References

The SDK can refer to the paired wearable either generically ("fitness device") or specifically as the "Rolla Band" throughout its UI. This is controlled by the `removeRollaBandReferences` flag on `RollaBranding`:

```ts
const configuration: RollaConfiguration = {
  token,
  partnerId,
  branding: {
    removeRollaBandReferences: true, // Default — generic "fitness device" wording
  },
};
```

- `true` (**default**, also when unset) — the SDK uses generic "fitness device" wording. This is the right choice for most partner apps, which pair with their own-branded or third-party wearables rather than a Rolla-branded band.
- `false` — the SDK shows Rolla Band-specific references (naming, imagery, and copy that call out the Rolla Band by name).

## Language

By default the SDK renders in the language of the user's backend profile (see the [Profile guide](../sdk-auth-api/03-profile.md)). To force a specific UI language instead, set `language`:

```ts
const configuration: RollaConfiguration = {
  token,
  partnerId,
  language: 'german',
};
```

- **Authoritative when set.** The configured language wins for the engine's lifetime — persisted in-SDK picks and the backend profile language cannot override it.
- **Applied at engine start.** Changing the language requires destroying and recreating the engine, like any configuration change — see [Engine Lifecycle](07-engine-lifecycle.md).
- **Kept in sync with the backend.** When the configured language differs from the user's profile, the SDK writes it to the profile at startup, so backend-generated content (goal labels, insights) arrives in the same language as the SDK UI.
- **Unset keeps the profile-driven behavior.** With `language` unset, the SDK follows the profile's language — which your app can set via [`POST /api/setprofile`](../sdk-auth-api/03-profile.md) if you manage language selection server-side.

### RollaLanguage

| Value | Language |
|-------|----------|
| `'english'` | English |
| `'german'` | German (Deutsch) |
| `'spanish'` | Spanish (Español) |
| `'croatian'` | Croatian (Hrvatski) |
| `'bosnian'` | Bosnian (Bosanski) |
| `'serbianLatin'` | Serbian — Latin script (Srpski) |
| `'serbianCyrillic'` | Serbian — Cyrillic script (Српски) |
| `'arabic'` | Arabic (العربية) |

## Module Configuration

By default every module is enabled. To hide a module's entire UI everywhere it appears in the SDK, pass its `RollaDisabledModule` value in the `disabledModules` array (or omit the field / pass `[]` to keep everything enabled):

```ts
const configuration: RollaConfiguration = {
  token,
  partnerId,
  disabledModules: ['weight', 'bloodPressure'],
};
```

### RollaDisabledModule

`disabledModules` accepts the following `RollaDisabledModule` values. These are the modules that can currently be turned off per integration:

| Value | Hides |
|-------|-------|
| `'weight'` | The Weight tracking module (weight logging, BMI, and targets) |
| `'bloodPressure'` | The Blood Pressure tracking and manual-logging module |
| `'leaderboards'` | The Leaderboards module (weekly/monthly competitive rankings) |
| `'insights'` | The Insights module (the insights feed, the Home screen's Insights entry, and its unread badge) |
| `'nutrition'` | The Nutrition module (the Nutrition screen, the Meal quick action, the Home screen's Nutrition entry, and the `'nutrition'` screen of `openScreen()`) |
| `'groupActivities'` | Group sessions (creating or joining a group from the activity setup, following the participants live, and Live Sharing) |
| `'referrals'` | The Referral page (the user's invite code and how many people joined with it) |
| `'activityTracking'` | Live workout recording, and with it heart rate monitors and group sessions. Workout history, manual entries and workouts imported from a data source stay. See [Running Without Bluetooth and Location](#running-without-bluetooth-and-location) |
| `'notifications'` | The SDK's own notifications (the inactivity reminder, the device battery warning, the access reminder and the missing background location alert) and the permission request for them. See [Running Without Notifications](#running-without-notifications) |

Leaderboards let users compare their Health Score or Active Points against other users in your tenant over weekly and monthly periods, with join/leave controls per challenge type. Disable the module to hide competitive rankings everywhere in the SDK UI.

Insights are short personalized reads generated from the user's own health data, refreshed as new data syncs. Disable the module to remove the feed and every path to it from the SDK UI.

The Home screen's Overview section shows one entry card: an Activities row (always shown), a Nutrition row, then an Insights row carrying the unread count. Each row opens its screen, and leaving the screen returns to Home. Disabling a module removes only its row.

Nutrition is on by default. It adds a Nutrition screen, opened from its row in the Home entry card, plus a Meal entry in the quick-action (+) menu and calls to the nutrition endpoints. It covers the daily calorie budget, meals, water, weight goals, meal plans and reusable day templates, all stored on the user's account. The budget needs the profile's gender, height and birthdate, a weight reading and a chosen weight goal; the screen asks for whatever is missing before it opens — see the [Profile guide](../sdk-auth-api/03-profile.md) for setting profile data in advance.

Apps updating from 0.1.16 or earlier gain Nutrition unless they pass `'nutrition'` in `disabledModules`. That removes the Home row and the quick action, and `openScreen()` with `'nutrition'` resolves as `'screenDisabled'`.

AI meal estimation turns a photo or a short typed description into a meal. The user can edit the estimate — rename it, change portions, remove items — and nothing is logged until they confirm; it is saved as one meal, with the foods as its ingredients. Rolla enables it per partner on the backend, so there is nothing to configure in the SDK; where it is off, the photo scan and the typed-description option simply don't appear. Where it is on, the user agrees before the camera opens for the first time and can withdraw that agreement in the Nutrition settings screen. Photos are cropped, turned upright and stripped of location and other hidden metadata on the phone, sent only when the user scans, and deleted once the estimate comes back. The photo scan needs `NSCameraUsageDescription` in your iOS `Info.plist` and two overrides in your Android manifest — see [Permissions & Entitlements → Info.plist](03-permissions.md#infoplist) and [AndroidManifest.xml](03-permissions.md#androidmanifestxml).

Group sessions let users create or join a group from the activity setup with a session code and follow the other participants live — heart rate, Active Points, paused and delayed states — while their own recording continues unchanged. From 0.2.1 they also work for outdoor activities: every participant recording with GPS shows on the others' workout map with their name, speed or pace and heart rate, and shares their position every few seconds while the session runs, with the screen locked too. A session created from an outdoor activity starts with late joining off, so nobody can join with the code alone unless the host allows it. First use asks for a dedicated sharing consent, which the user can review and withdraw in Privacy settings. Rolla's backend decides availability per tenant, so nothing appears where it is off; pass `'groupActivities'` to hide group sessions regardless.

Live Sharing lets a user turn on a link for their workout and send it to people, who watch it live on a web page, optionally behind a password; the link stops working when the workout ends. Rolla's backend decides availability per tenant and it is off unless Rolla enables it for you, so nothing appears where it is off and there is nothing to configure in the SDK. It is part of group sessions: `'groupActivities'` in `disabledModules` hides it too.

The Referral page shows the user's invite code with copy and share, and how many people joined with it. Referrals are off for every partner until Rolla turns them on, so the page appears only where the backend offers it to the account; pass `'referrals'` in `disabledModules` to hide it regardless.

**New values in 0.2.4.** `RollaDisabledModule` gains `'activityTracking'` and `'notifications'`. Code that only passes values in keeps compiling, and so does a `switch` with a `default` branch; code that is exhaustive over the union needs the new values.

**New value in 0.2.1.** `RollaDisabledModule` gains `'referrals'`. Code that only passes values in keeps compiling, and so does a `switch` with a `default` branch; code that is exhaustive over the union needs the new value.

**New values in 0.2.0.** `RollaDisabledModule` gains `'nutrition'` and `'groupActivities'`, and `RollaScreen` gains `'nutrition'`. Code that only passes these values in keeps compiling, and so does a `switch` with a `default` branch. Code that is exhaustive over either union — a `switch` with no `default` that must return from every case, a check against `never`, or a `Record<RollaDisabledModule, …>` — reports the new values as missing until you add them.

Additional modules will become disable-able in future releases. If there is a module you need to hide that isn't listed yet, contact Rolla during onboarding and we will prioritize adding it to `RollaDisabledModule`.

## Running Without Bluetooth and Location

Available from 0.2.4. An app that offers neither the Rolla device nor workout recording (its users connect Garmin, Oura, Apple Health or Health Connect) switches both off:

```ts
const configuration: RollaConfiguration = {
  token,
  partnerId,
  disabledModules: ['activityTracking'],
  disabledDataSources: ['band'],
};
```

With both set the SDK never asks for Bluetooth, location or motion access: there is no pairing and no workout recording, and the permission screens and Settings rows for them are gone. Workout history, manual entries and workouts imported from a data source stay. What the SDK still asks for is notifications (unless you [turn them off](#running-without-notifications)), the camera for the nutrition photo scan, and Apple Health or Health Connect when the user connects one. A Rolla device paired under an earlier configuration is no longer connected or synced, and the headless band calls answer `'noBandPaired'`.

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

With both values set the SDK never creates its Bluetooth manager, so iOS never shows the Bluetooth permission prompt. Otherwise the prompt appears when the SDK starts in the engine: on `warmUpEngine()`, the first `show()` or a headless call.

## Running Without Notifications

Available from 0.2.4. An app that sends its own notifications, or wants none from the SDK, switches the SDK's off:

```ts
const config: RollaConfiguration = {
  // ...
  disabledModules: ['notifications'],
};
```

The SDK then never asks for the notification permission and posts and schedules nothing: no inactivity reminder, no device battery warning, no access reminder, no missing background location alert. Reminders it scheduled before the value was set are cancelled at the next app launch.

The ongoing Android notification of a running workout is not affected: Android requires it of a foreground service. The SDK no longer asks for the permission that shows it on Android 13 and later, so an app that keeps workout recording asks for `POST_NOTIFICATIONS` itself.

### Android

The SDK's manifest still merges its notification declarations into your app. Remove the scheduling ones in `android/app/src/main/AndroidManifest.xml` (with `xmlns:tools="http://schemas.android.com/tools"` on `<manifest>`), unless something else in your app starts at boot:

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

## Add Button

On by default. The add (+) button sits at the bottom of the SDK screens and opens the quick actions: start a workout, log a meal and the other entries your enabled modules offer. Pass `showAddButton: false` if your app starts those flows from its own UI; the SDK then draws no bottom bar at all, since its tab bar is always hidden for native hosts:

```ts
const configuration: RollaConfiguration = {
  token,
  partnerId,
  showAddButton: false,
};
```

## Goals on Home

Off by default. With `showGoalsSection: true`, the bottom of the Home screen shows a Goals section — the user's selected goals, with an Edit action that opens the goals editor, or a select-goals call to action when none are selected yet:

```ts
const configuration: RollaConfiguration = {
  token,
  partnerId,
  showGoalsSection: true,
};
```

The section is the bottom-most element of the Home scroll. It is particularly useful together with `showOptionsButton: false`, where it becomes the user's way to view and edit goals directly from Home. Users who reach the SDK with goals never selected are asked to choose them once, right after their first data-source connect — see [Goal selection after the first data-source connect](../sdk-auth-api/03-profile.md#goal-selection-after-the-first-data-source-connect).

## Data Source Configuration

By default the SDK offers every data source the user can connect (Rolla Band, Garmin, Oura, Apple Health, Health Connect). To hide specific sources, pass their `RollaDataSource` values in the `disabledDataSources` array (or omit the field / pass `[]` to offer everything):

```ts
const configuration: RollaConfiguration = {
  token,
  partnerId,
  disabledDataSources: ['garmin', 'oura', 'appleHealth'],
};
```

A hidden source's connect option is suppressed everywhere the user picks a source to connect — the Data Sources screen and the onboarding data-source step. This is useful when you want to route users toward a specific source: disabling everything except the band, for example, sends users straight to the "Pair your band" flow.

### Behavior notes

- **Deny-list semantics.** An empty array (the default) offers every source. Each value present hides that source. This matches `disabledModules`.
- **Already-connected sources stay visible.** If a user has already connected a source that you later disable, it still appears on the Data Sources screen so they can view or disconnect it — only offering a *new* connection is suppressed.
- **The band is a safety floor.** At least one source is always connectable. If you disable *every* source, the SDK keeps the Rolla device available so onboarding never dead-ends.
- **Band-only skips the picker.** If the Rolla Band is the only source left enabled, there is no data-source selection screen — onboarding takes the user straight to the band pairing screen, and the Data Sources entry is hidden from the Options sheet. Band status and unpairing remain available from the band button on the Home screen.

### RollaDataSource

`disabledDataSources` accepts the following `RollaDataSource` values:

| Value | Hides |
|-------|-------|
| `'band'` | The Rolla Band pairing option |
| `'garmin'` | Garmin Connect |
| `'oura'` | Oura |
| `'appleHealth'` | Apple Health (iOS only) |
| `'healthConnect'` | Health Connect (Android only) |

## Data Source Screens

On by default. The SDK UI offers its own Connections page, asks a user with no data source to pick one, and offers the historical import after a connect. Pass `showDataSourceScreens: false` if your app connects sources and offers the import from its own screens through the [data-source methods](08-api-reference.md#data-sources); the SDK then shows none of those screens. The Rolla device is not supported in a custom data sources UI. With `showDataSourceScreens: false`, the SDK UI pairs a device only from its More page, under Connections, and the More page belongs to the bottom navigation, which the SDK never shows in a React Native app. So with this option off, a user cannot pair a Rolla device; a device that has connected on this phone keeps its status page and unpairing behind the device button on Home while it is the primary source. Keep `showDataSourceScreens` on if your users pair a Rolla device.

```ts
const configuration: RollaConfiguration = {
  token,
  partnerId,
  showDataSourceScreens: false,
};
```

## Garmin and Oura Sign-In

Connecting Garmin or Oura signs the user in on the provider's web page. By default that page opens in the external browser, and the user switches back to your app by hand once the connection is made. With `oauthCallbackScheme` set, the SDK runs the sign-in in an in-app session that returns to your app by itself:

```ts
const configuration: RollaConfiguration = {
  token,
  partnerId,
  oauthCallbackScheme: 'your-app-scheme', // the app_scheme Rolla configures for your partner account
};
```

- **Agree the scheme with Rolla.** It must match the `app_scheme` Rolla configures for your partner account on the backend. Use a scheme unique to your app, made of lowercase letters, digits, `+`, `-` and `.`.
- **iOS** needs nothing else.
- **Android** must register the same scheme on `flutter_web_auth_2`'s `CallbackActivity`, which receives the provider's final redirect. Add it inside `<application>` in `android/app/src/main/AndroidManifest.xml`:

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

Setting `oauthCallbackScheme` without this entry leaves the redirect with nowhere to land on Android, so add both together. Why the activity keeps `android:taskAffinity=""` is explained in [Android Permissions → Garmin and Oura Sign-In Return](../android/03-permissions.md#garmin-and-oura-sign-in-return-oauthcallbackscheme). Leave `oauthCallbackScheme` unset to keep the browser flow.

## Transition

`Rolla.show()` and `Rolla.openScreen()` take an optional `{ transition }` that selects how the SDK UI animates in — the closing animation always mirrors the opening one. Omitting it keeps the default:

| Value | Animation |
|-------|-----------|
| `'default'` | The platform's standard presentation — a slide-in from the trailing edge on iOS, the standard activity animation on Android |
| `'fade'` | A cross-fade between your screen and the SDK UI, on open and close |

```ts
await Rolla.show(configuration, { transition: 'fade' });
```

## Invalid Values

Every union above mirrors a native SDK enum by its raw value, and the strings are passed to the native side verbatim. A value the SDK does not know — a misspelled module name, an unparsable color, an unknown language or transition — rejects the call with `INVALID_CONFIG` instead of being silently ignored, so a typo surfaces in development rather than as a missing feature in production. TypeScript catches most of these at compile time.

---

**Previous:** [Code Integration](04-code-integration.md) | **Next:** [Token Management](06-token-management.md) | **Home:** [README](README.md)
