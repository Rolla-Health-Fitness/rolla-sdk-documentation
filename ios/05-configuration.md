# Configuration

Everything you can shape about the SDK — branding, language, modules, data sources — is set through `RollaConfiguration`, the object you pass when creating a `Rolla` instance. This page is the complete configuration reference: the full parameter table first, then a closer look at each configurable surface.

> **Configuration is read at engine start.** Apart from tokens, which you can push live with `updateToken` (see [Token Management](07-token-management.md)), a `RollaConfiguration` applies for the engine's lifetime. To change branding, language, modules, or data sources, call `Rolla.destroyEngine()` and create a new `Rolla` with the new configuration — see [Engine Lifecycle](08-engine-lifecycle.md).

## RollaConfiguration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `token` | `String` | Yes | — | JWT access token from `POST /api/login` |
| `partnerId` | `String` | Yes | — | Partner identifier provided by Rolla |
| `refreshToken` | `String?` | No | `nil` | Refresh token for automatic credential renewal |
| `tokenExpiresIn` | `TimeInterval?` | No | `nil` | Token lifetime in seconds. Note: Android uses `Int` for this parameter |
| `userId` | `String?` | No | Extracted from JWT | User identifier for local data namespacing (per-user storage isolation); defaults to the `sub` claim in the JWT if not provided. Not sent as a request header |
| `environment` | `String` | No | `"rnd"` | Target environment: `"production"` or `"rnd"`. See [Code Integration](04-code-integration.md#environment-values) |
| `language` | `RollaLanguage?` | No | `nil` (profile-driven) | Forces the SDK UI language for the engine's lifetime. See [Language](#language) |
| `disabledModules` | `Set<RollaDisabledModule>` | No | `[]` (nothing disabled) | Modules whose entire UI is hidden across the SDK. See [Module Configuration](#module-configuration) |
| `disabledDataSources` | `Set<RollaDataSource>` | No | `[]` (all offered) | Data sources whose connect option is hidden wherever the user picks a source to connect. See [Data Source Configuration](#data-source-configuration) |
| `branding` | `RollaBranding?` | No | `nil` | Visual identity overrides — every field optional, per-field merge. See [Custom Branding](#custom-branding-optional) |
| `showOptionsButton` | `Bool` | No | `true` | Render a three-dot options action at the trailing edge of the Home top app bar. Tapping it opens an "Options" bottom sheet with shortcuts into some of the SDK's features that you haven't disabled in your `RollaConfiguration`. Defaults to true because most partners need this entry point |
| `showGoalsSection` | `Bool` | No | `false` | Show the user's goals at the bottom of the Home screen, with an edit action. See [Goals on Home](#goals-on-home) |
| `oauthCallbackScheme` | `String?` | No | `nil` (browser flow) | Custom URL scheme that brings the user back to your app after a Garmin or Oura sign-in: the connect runs in an in-app sign-in session that closes itself when the provider is done. Must match the `app_scheme` Rolla configures for your partner account. iOS needs no scheme registration (Android apps register it in their manifest). `nil` keeps the existing flow in the external browser |
| `showAddButton` | `Bool` | No | `true` | The add (+) button at the bottom of the SDK screens, which opens the quick actions (start a workout, log a meal, ...). `false` hides the button and its quick actions, leaving no bottom bar at all. See [Add Button](#add-button) |
| `showDataSourceScreens` | `Bool` | No | `true` | The SDK's own screens for connecting Garmin, Oura and Apple Health and for the historical import offer. `false` when your app builds them with the [data-source methods](10-api-reference.md#data-sources). See [Data Source Screens](#data-source-screens) |

For the identity and auth essentials (`token`, `partnerId`, `environment`) and a minimal setup example, see [Code Integration](04-code-integration.md).

## Custom Branding (Optional)

Every `RollaBranding` field is optional: a set field overrides the SDK's built-in default individually, and an unset field keeps it. Passing no branding at all keeps the complete default look.

```swift
let branding = RollaBranding(
    hostAppName: "Your App Name",              // names your app in SDK copy — see below
    primaryColor: .systemBlue,                 // seeds the SDK's entire color scheme
    themeMode: .system,                        // RollaThemeMode: .system, .light, or .dark
    headerLogoAsset: nil,                      // partner logo asset path (provided by Rolla)
    privacyUrl: "https://example.com/privacy"  // privacy link on the consent screen
)

let configuration = RollaConfiguration(
    token: token,
    partnerId: partnerId,
    branding: branding
)
```

- **`hostAppName`** — your app's display name. When set, SDK copy that refers to the app names it explicitly — the consent screen's legal intro and the battery-optimization / motion-permission prompts — in every SDK language. Unset keeps the generic "this app" wording.
- **`primaryColor`** — seeds the whole SDK color scheme (buttons, navigation, inputs, charts, share cards) in both light and dark themes; it is not just an accent.
- **`themeMode`** — the theme the SDK UI runs in: light, dark, or following the device setting (system).
- **`headerLogoAsset`** — path of your logo inside the SDK bundle (see [Branding Assets](#branding-assets) below).
- **`privacyUrl`** — your privacy policy, linked from the consent screen's "privacy policy" text. Unset keeps the SDK's default policy link.
- **`removeRollaBandReferences`** — whether the SDK uses generic "fitness device" wording or Rolla Band-specific naming. See [Rolla Band References](#rolla-band-references) below.

## Branding Assets

Image assets used by the SDK (such as partner logos referenced by `headerLogoAsset`) must be **pre-bundled inside the SDK** at build time — they cannot be transferred from the host app at runtime. This means any custom logos, icons, or images need to be provided to Rolla in advance so they can be included in your SDK build.

During onboarding, coordinate with Rolla to supply:

- Your partner logo (SVG format preferred) for use in the app header and share cards
- Any other brand assets you want displayed within the SDK

Rolla will bundle these into the SDK and provide the correct asset path to use in your `RollaBranding` configuration.

## Rolla Band References

The SDK can refer to the paired wearable either generically ("fitness device") or specifically as the "Rolla Band" throughout its UI. This is controlled by the `removeRollaBandReferences` flag on `RollaBranding`:

```swift
let configuration = RollaConfiguration(
    token: token,
    partnerId: partnerId,
    branding: RollaBranding(
        removeRollaBandReferences: true  // Default — generic "fitness device" wording
    )
)
```

- `true` (**default**, also when unset) — the SDK uses generic "fitness device" wording. This is the right choice for most partner apps, which pair with their own-branded or third-party wearables rather than a Rolla-branded band.
- `false` — the SDK shows Rolla Band-specific references (naming, imagery, and copy that call out the Rolla Band by name).

## Language

By default the SDK renders in the language of the user's backend profile (see the [Profile guide](../sdk-auth-api/03-profile.md)). To force a specific UI language instead, set `language`:

```swift
let configuration = RollaConfiguration(
    token: token,
    partnerId: partnerId,
    language: .german
)
```

- **Authoritative when set.** The configured language wins for the engine's lifetime — persisted in-SDK picks and the backend profile language cannot override it.
- **Applied at engine start.** Changing the language requires destroying and recreating the engine, like any configuration change — see [Engine Lifecycle](08-engine-lifecycle.md).
- **Kept in sync with the backend.** When the configured language differs from the user's profile, the SDK writes it to the profile at startup, so backend-generated content (goal labels, insights) arrives in the same language as the SDK UI.
- **Unset keeps the profile-driven behavior.** With `language` unset, the SDK follows the profile's language — which your app can set via [`POST /api/setprofile`](../sdk-auth-api/03-profile.md) if you manage language selection server-side.

### RollaLanguage

| Value | Language |
|-------|----------|
| `.english` | English |
| `.german` | German (Deutsch) |
| `.spanish` | Spanish (Español) |
| `.croatian` | Croatian (Hrvatski) |
| `.bosnian` | Bosnian (Bosanski) |
| `.serbianLatin` | Serbian — Latin script (Srpski) |
| `.serbianCyrillic` | Serbian — Cyrillic script (Српски) |
| `.arabic` | Arabic (العربية) |

## Module Configuration

By default every module is enabled. To hide a module's entire UI everywhere it appears in the SDK, pass its `RollaDisabledModule` value in the `disabledModules` set (or omit the parameter / pass `[]` to keep everything enabled):

```swift
let configuration = RollaConfiguration(
    token: token,
    partnerId: partnerId,
    disabledModules: [.weight, .bloodPressure]
)
```

### RollaDisabledModule

`disabledModules` accepts the following `RollaDisabledModule` values. These are the modules that can currently be turned off per integration:

| Value | Hides |
|-------|-------|
| `.weight` | The Weight tracking module (weight logging, BMI, and targets) |
| `.bloodPressure` | The Blood Pressure tracking and manual-logging module |
| `.leaderboards` | The Leaderboards module (weekly/monthly competitive rankings) |
| `.insights` | The Insights module (the insights feed, the Home screen's Insights entry, and its unread badge) |
| `.nutrition` | The Nutrition module (the Nutrition screen, the Meal quick action, the Home screen's Nutrition entry, and `RollaScreen.nutrition`) |
| `.groupActivities` | Group sessions (creating or joining a group from the activity setup, following the participants live, and Live Sharing) |
| `.referrals` | The Referral page (the user's invite code and how many people joined with it) |
| `.activityTracking` | Live workout recording, and with it heart rate monitors and group sessions. Workout history, manual entries and workouts imported from a data source stay. See [Running Without Bluetooth and Location](#running-without-bluetooth-and-location) |
| `.notifications` | The SDK's own notifications (the inactivity reminder, the device battery warning, the access reminder and the missing background location alert) and the permission request for them. See [Running Without Notifications](#running-without-notifications) |

Leaderboards let users compare their Health Score or Active Points against other users in your tenant over weekly and monthly periods, with join/leave controls per challenge type. Disable the module to hide competitive rankings everywhere in the SDK UI.

Insights are short personalized reads generated from the user's own health data, refreshed as new data syncs. Disable the module to remove the feed and every path to it from the SDK UI.

The Home screen's Overview section shows one entry card, in the tab order: an Activities row (always shown), a Nutrition row, then an Insights row carrying the unread count. Each row opens its screen, and leaving the screen returns to Home. Disabling a module removes only its row.

Nutrition is on by default. It adds the Nutrition screen, reached from its row in the Home entry card, a Meal entry in the quick-action (+) menu, and calls to the nutrition endpoints. It covers the daily calorie budget, meals, water, weight goals, meal plans and reusable day templates, all stored on the user's account. The budget needs the profile's gender, height and birthdate, a weight reading and a chosen weight goal; the screen asks for whatever is missing before it opens — see the [Profile guide](../sdk-auth-api/03-profile.md) for setting profile data in advance.

Apps updating from 0.1.15 or earlier gain it unless they pass `.nutrition` in `disabledModules`. That removes the screen, the quick action and the Home row, and opening `RollaScreen.nutrition` resolves as `.screenDisabled`. Both `RollaScreen` and `RollaDisabledModule` gain a `.nutrition` case, and `RollaDisabledModule` also gains `.groupActivities` for indoor group sessions (below), so a `switch` over either needs the new cases or `@unknown default`.

AI meal estimation turns a photo or a short typed description into a meal. The user can edit the estimate — rename it, change portions, remove items — and nothing is logged until they confirm; it is saved as one meal, with the foods as its ingredients. Rolla enables it per partner on the backend, so there is nothing to configure in the SDK; where it is off, the photo scan and the typed-description option simply don't appear. Where it is on, the user agrees before the camera opens for the first time and can withdraw that agreement in the Nutrition settings screen. Photos are cropped, turned upright and stripped of location and other hidden metadata on the phone, sent only when the user scans, and deleted once the estimate comes back. The photo scan needs a camera usage description in your `Info.plist` — see [Camera](03-permissions-and-entitlements.md#camera-required-for-the-nutrition-photo-scan).

Group sessions let users create or join a group from the activity setup with a session code and follow the other participants live — heart rate, Active Points, paused and delayed states — while their own recording continues unchanged. From 0.2.1 they also work for outdoor activities: every participant recording with GPS shows on the others' workout map with their name, speed or pace and heart rate, and shares their position every few seconds while the session runs, with the screen locked too. A session created from an outdoor activity starts with late joining off, so nobody can join with the code alone unless the host allows it. First use asks for a dedicated sharing consent, which the user can review and withdraw in Privacy settings. Rolla's backend decides availability per tenant, so nothing appears where it is off; pass `.groupActivities` to hide group sessions regardless.

Live Sharing lets a user turn on a link for their workout and send it to people, who watch it live on a web page, optionally behind a password; the link stops working when the workout ends. Rolla's backend decides availability per tenant and it is off unless Rolla enables it for you, so nothing appears where it is off and there is nothing to configure in the SDK. It is part of group sessions: `.groupActivities` in `disabledModules` hides it too.

The Referral page shows the user's invite code with copy and share, and how many people joined with it. Referrals are off for every partner until Rolla turns them on, so the page appears only where the backend offers it to the account; pass `.referrals` in `disabledModules` to hide it regardless.

**New value in 0.2.1.** `RollaDisabledModule` gains `.referrals`. A `switch` that covers every case needs one for it, or a `default` branch; code that only passes values in keeps compiling.

**New values in 0.2.4.** `RollaDisabledModule` gains `.activityTracking` and `.notifications`. A `switch` that covers every case needs one for each, or a `default` branch; code that only passes values in keeps compiling.

Additional modules will become disable-able in future releases. If there is a module you need to hide that isn't listed yet, contact Rolla during onboarding and we will prioritize adding it to `RollaDisabledModule`.

## Running Without Bluetooth and Location

Available from 0.2.4. An app that offers neither the Rolla device nor workout recording (its users connect Garmin, Oura, Apple Health or Health Connect) switches both off:

```swift
let configuration = RollaConfiguration(
    token: token,
    partnerId: partnerId,
    disabledModules: [.activityTracking],
    disabledDataSources: [.band]
)
```

With both set the SDK never asks for Bluetooth, location or motion access: there is no pairing and no workout recording, and the permission screens and Settings rows for them are gone. Workout history, manual entries and workouts imported from a data source stay. What the SDK still asks for is notifications (unless you [turn them off](#running-without-notifications)), the camera for the nutrition photo scan, and Apple Health or Health Connect when the user connects one. A Rolla device paired under an earlier configuration is no longer connected or synced, and the headless band calls answer `.noBandPaired`.

With only one of the two set, Bluetooth stays in use, for the Rolla device or for a heart rate monitor during a workout. Keep at least one other data source offered: if `disabledDataSources` hides every source your platform supports, the SDK keeps the Rolla device available (see [Data Source Configuration](#data-source-configuration)) and Bluetooth stays in use.

Leave `location` and `bluetooth-central` out of `UIBackgroundModes`. Keep the Bluetooth, location and motion purpose strings in `Info.plist`: the SDK's Bluetooth, location and motion code is still part of your binary, and App Store Connect rejects an upload that links those frameworks without them. They are never shown to the user.

Live Activities run only during a recorded workout, so the widget extension and its setup ([Live Activities](09-live-activities.md)) are not needed either.

With both values set the SDK never creates its Bluetooth manager, so iOS never shows the Bluetooth permission prompt. Otherwise the prompt appears when the SDK starts in the engine: on `warmUpEngine()`, the first `show()` or a headless call.

## Running Without Notifications

Available from 0.2.4. An app that sends its own notifications, or wants none from the SDK, switches the SDK's off:

```swift
let config = RollaConfiguration(
    // ...
    disabledModules: [.notifications]
)
```

The SDK then never asks for the notification permission and posts and schedules nothing: no inactivity reminder, no device battery warning, no access reminder, no missing background location alert. Reminders it scheduled before the value was set are cancelled at the next app launch. There is nothing to declare or remove in your project. The Live Activity of a running workout is not a notification and stays.

## Add Button

On by default. The add (+) button sits at the bottom of the SDK screens and opens the quick actions: start a workout, log a meal and the other entries your enabled modules offer. Pass `showAddButton: false` if your app starts those flows from its own UI; the SDK then draws no bottom bar at all, since its tab bar is always hidden for native hosts:

```swift
let configuration = RollaConfiguration(
    token: token,
    partnerId: partnerId,
    showAddButton: false
)
```

## Data Source Screens

On by default. The SDK UI offers its own Connections page, asks a user with no data source to pick one, and offers the historical import after a connect. Pass `showDataSourceScreens: false` if your app connects sources and offers the import from its own screens through the [data-source methods](10-api-reference.md#data-sources); the SDK then shows none of those screens. The Rolla device is not supported in a custom data sources UI. Elsewhere a user pairs a device from the SDK UI's More page, under Connections, but the More page is part of the bottom navigation, which the SDK UI never shows for native hosts. So on iOS, with `showDataSourceScreens: false` a user cannot pair a Rolla device. A device that has connected on this phone keeps its status page and unpairing behind the device button on Home while it is the primary source. Keep `showDataSourceScreens` on if your users pair a Rolla device.

```swift
let configuration = RollaConfiguration(
    token: token,
    partnerId: partnerId,
    showDataSourceScreens: false
)
```

## Goals on Home

Off by default. With `showGoalsSection: true`, the bottom of the Home screen shows a Goals section — the user's selected goals, with an Edit action that opens the goals editor, or a select-goals call to action when none are selected yet:

```swift
let configuration = RollaConfiguration(
    token: token,
    partnerId: partnerId,
    showGoalsSection: true
)
```

The section is the bottom-most element of the Home scroll. It is particularly useful together with `showOptionsButton: false`, where it becomes the user's way to view and edit goals directly from Home. Users who reach the SDK with goals never selected are asked to choose them once, right after their first data-source connect — see [Goal selection after the first data-source connect](../sdk-auth-api/03-profile.md#goal-selection-after-the-first-data-source-connect).

## Data Source Configuration

By default the SDK offers every data source the user can connect on iOS (Rolla Band, Garmin, Oura, Apple Health). To hide specific sources, pass their `RollaDataSource` values in the `disabledDataSources` set (or omit the parameter / pass `[]` to offer everything):

```swift
let configuration = RollaConfiguration(
    token: token,
    partnerId: partnerId,
    disabledDataSources: [.garmin, .oura, .appleHealth]
)
```

A hidden source's connect option is suppressed everywhere the user picks a source to connect — the Data Sources screen and the onboarding data-source step. This is useful when you want to route users toward a specific source: disabling everything except the band, for example, sends users straight to the "Pair your band" flow.

### Behavior notes

- **Deny-list semantics.** An empty set (the default) offers every source. Each value present hides that source. This matches `disabledModules`.
- **Already-connected sources stay visible.** If a user has already connected a source that you later disable, it still appears on the Data Sources screen so they can view or disconnect it — only offering a *new* connection is suppressed.
- **The band is a safety floor.** At least one source is always connectable. If you disable *every* source, the SDK keeps the Rolla device available so onboarding never dead-ends.
- **Band-only skips the picker.** If the Rolla Band is the only source left enabled, there is no data-source selection screen — onboarding takes the user straight to the band pairing screen (the gate becomes band pairing instead of source choosing), and the Data Sources entry is hidden from the Options sheet. Band status and unpairing remain available from the band button on the Home screen.

### RollaDataSource

`disabledDataSources` accepts the following `RollaDataSource` values:

| Value | Hides |
|-------|-------|
| `.band` | The Rolla Band pairing option |
| `.garmin` | Garmin Connect |
| `.oura` | Oura |
| `.appleHealth` | Apple Health |
| `.healthConnect` | Health Connect (Android only) |

---

**Previous:** [Code Integration](04-code-integration.md) | **Next:** [Apple Health Integration](06-apple-health.md) | **Home:** [README](README.md)
