# Changelog

**Tags used in this changelog:**

- `[breaking]` — changes that require immediate attention in order to avoid a failed build.
- `[feature]` — new SDK capability.
- `[improvement]` — existing behavior enhanced, optimized or refactored.
- `[documentation]` — documentation-only change.
- `[fix]` — bug fix.

---

## 0.2.6

### iOS

- **[feature] The SDK installs through Swift Package Manager.** Add `https://github.com/Rolla-Health-Fitness/rolla-sdk-release-ios.git` in Xcode instead of the pod; CocoaPods keeps working. This is for native iOS apps; Flutter and React Native apps install the SDK as before. Setup, and the move from CocoaPods, are in [Swift Package Manager Setup](ios/02-spm-setup.md).

---

## 0.2.5

### All platforms

- **[fix] Sleep is no longer counted twice on a night when one source writes sleep phases and another writes plain "asleep".** On a night with phase data (Light, Deep or REM), unstaged Sleeping is not uploaded at all, from Apple Health or Health Connect; it stays the fallback for nights without phases. Nights imported before this fix keep their stored data until they are imported again.

- **[improvement] General bugfixes and stability improvements.**

### iOS

- **[fix] Apple Health steps and active calories no longer come out higher than in the Health app when a source writes long samples (WHOOP writes one step sample per day).** HealthKit's merged total across sources is right for hour buckets but over-counts for the 1-minute buckets the SDK reads; each hour's minutes are now scaled to HealthKit's total for that hour, so daily totals match the Health app. Days imported before this fix keep their stored values until they are imported again.

---

## 0.2.4

### All platforms

- **[breaking] `RollaDisabledModule` gains `activityTracking` and `notifications` on all three platforms (`.activityTracking` and `.notifications` in Swift, `ACTIVITY_TRACKING` and `NOTIFICATIONS` in Kotlin).** A Dart `switch`, Kotlin `when` or Swift `switch` that covers every case needs one for each. In Dart, `RollaDisabledModule.toModuleType()` now returns a nullable type, null for `notifications`. Hosts that only pass a set of disabled modules are not affected. See the [iOS](ios/05-configuration.md#rolladisabledmodule) / [Android](android/05-configuration.md#rolladisabledmodule) / [Flutter](flutter/05-configuration.md#rolladisabledmodule) / [React Native](react-native/05-configuration.md#rolladisabledmodule) configuration guides.

- **[feature] `syncHealthData` can ask for a missing permission.** Pass `requestPermissions: true` (`requestPermissions = true` in Kotlin) when you call it from a screen the member is looking at: if the member's primary source is missing its permission (Health Connect or Apple Health read access, Bluetooth on Android for a Rolla device), the SDK asks for it and syncs once it is granted, where before your app had to ask and call again. A member who declines Health Connect or Bluetooth gets the same `skipped` reason as before; after Apple's sheet the sync runs either way, since Apple hides the answer. It is off by default, and a sync started in the background must leave it off: no prompt can show there. See `syncHealthData` in the [iOS](ios/10-api-reference.md#synchealthdata) / [Android](android/08-api-reference.md#synchealthdata) / [Flutter](flutter/07-api-reference.md#synchealthdata) / [React Native](react-native/08-api-reference.md#synchealthdata) API references.

- **[feature] Turn the SDK's notifications off.** `notifications` in `disabledModules` stops the SDK from asking for the notification permission and from posting or scheduling anything: the inactivity reminder, the device battery warning, the access reminder and the missing background location alert. Reminders it scheduled earlier are cancelled at the next app launch. The ongoing Android notification of a running workout stays, as the system requires it. See Running Without Notifications: [iOS](ios/05-configuration.md#running-without-notifications) / [Android](android/05-configuration.md#running-without-notifications) / [Flutter](flutter/05-configuration.md#running-without-notifications) / [React Native](react-native/05-configuration.md#running-without-notifications).

- **[feature] Run the SDK without Bluetooth and location.** `activityTracking` is a new value of `disabledModules` (`.activityTracking` in Swift, `ACTIVITY_TRACKING` in Kotlin): it removes live workout recording, and with it heart rate monitors and group activities, while workout history, manual entries and imported workouts stay. Set together with `band` in `disabledDataSources`, the SDK never asks for Bluetooth, location or motion access, and the permission screens and Settings rows for them are gone. See Running Without Bluetooth and Location: [iOS](ios/05-configuration.md#running-without-bluetooth-and-location) / [Android](android/05-configuration.md#running-without-bluetooth-and-location) / [Flutter](flutter/05-configuration.md#running-without-bluetooth-and-location) / [React Native](react-native/05-configuration.md#running-without-bluetooth-and-location).

- **[improvement] General bugfixes and stability improvements.**

### Android

- **[breaking] Java callers of `Rolla.syncHealthData` pass one more argument.** `requestPermissions` sits between `includeSamples` and the callback; pass `false` to keep today's behavior. Kotlin callers that use the trailing lambda need no change. To have the SDK ask, pass the activity on screen as `context`: its prompt runs in a transparent activity of the SDK, the same one `connectDataSource` uses, and with any other context nothing is asked. See [Android API Reference → syncHealthData](android/08-api-reference.md#synchealthdata).

- **[feature] A host without the device and without workout recording can drop the Bluetooth, location and activity-recognition declarations, with the location and connected-device foreground services.** With `activityTracking` in `disabledModules` and `band` in `disabledDataSources`, remove the SDK's declarations in your app manifest with `tools:node="remove"`; the block is in Running Without Bluetooth and Location: [Android](android/05-configuration.md#running-without-bluetooth-and-location) / [Flutter](flutter/05-configuration.md#running-without-bluetooth-and-location) / [React Native](react-native/05-configuration.md#running-without-bluetooth-and-location).

- **[feature] A host that turns the SDK's notifications off can remove `RECEIVE_BOOT_COMPLETED` and the two scheduled-notification receivers from its manifest, and `POST_NOTIFICATIONS` too when it also disables `activityTracking` and posts none of its own.** The block is in Running Without Notifications: [Android](android/05-configuration.md#running-without-notifications) / [Flutter](flutter/05-configuration.md#running-without-notifications) / [React Native](react-native/05-configuration.md#running-without-notifications).

- **[improvement] Connecting Health Connect no longer asks for location and physical activity access.** Health Connect needs neither; only its own permission screen is shown.

### iOS

- **[feature] Apple Health syncs in the background.** When a watch or another app saves data to Apple Health, iOS wakes your app and the SDK syncs it with no UI, so a finished workout reaches Rolla without the member opening the app. Add the HealthKit Background Delivery entitlement (`com.apple.developer.healthkit.background-delivery`) to turn it on; without it nothing changes. A native app has nothing to call: its `Rolla` instance syncs on each wake and gets the result in `rollaDidCompleteHealthDataSync`; create the signed-in member's instance in `application(_:didFinishLaunchingWithOptions:)` so a wake that has to launch your app finds it. A Flutter app must call `initializeWithToken` from `main()` for a signed-in member, since a background launch builds no screen. iOS decides the timing: workouts and sleep usually within minutes, steps and heart rate at most hourly, nothing while the phone is locked. See [iOS Apple Health → Background Sync](ios/06-apple-health.md#background-sync), [Flutter](flutter/07-api-reference.md#apple-health-in-the-background) and [React Native](react-native/08-api-reference.md#apple-health-in-the-background) API references; a React Native app passes the signed-in user's configuration as its JavaScript starts.

- **[improvement] A host that disabled both the device and workout recording never shows the Bluetooth permission prompt.** In a Flutter app the prompt for every other host now appears when `initializeWithToken` runs, no longer when the app launches; native and React Native hosts see it as before, when the SDK starts. See [Flutter Configuration → Running Without Bluetooth and Location](flutter/05-configuration.md#running-without-bluetooth-and-location).

### Flutter

- **[improvement] With the SDK's notifications off, `flutter_local_notifications` is left uninitialized, so a host can run its own local notifications with that plugin.** With them on, the two still share one tap callback.

- **[improvement] `flutter_blue_plus` and `geolocator` are no longer dependencies of the package.**

---

## 0.2.3

### All platforms

- **[feature] Resting heart rate from the health app for nights without overnight heart rate.** When Health Connect or Apple Health has no overnight heart rate for a night (Whoop writes heart rate only during workouts), Resting HR and Readiness show the resting heart rate the health app reports. A resting heart rate worked out from overnight heart rate always wins over it. On iOS, users whose primary source is Apple Health and who connected it on an earlier version see the Health permission sheet once more, for resting heart rate, on the next sync from the SDK's Home screen or when your app calls `connectDataSource(.appleHealth)`; headless sync keeps running whether or not they have seen it. See [iOS Apple Health](ios/06-apple-health.md#supported-health-data-types).

- **[fix] Sleep without stage data shows as Sleeping and Awake, not as all Light.** Sources that write no stages (Whoop through Health Connect, "asleep unspecified" in Apple Health) are now stored as a generic Sleeping phase, and the Sleep 1D chart and statistics show only Sleeping and Awake for such a night, plus In Bed where the source records it. A night with stages looks as before. Synced sleep samples (`RollaSyncedSleepSample.stage`) can now carry `sleeping`; a host that switches on the stage should handle it. In Flutter, `BrandingStyle.sleepStages` gains an optional `sleeping` color, which falls back to the `light` color. See the sleep samples in the [iOS](ios/10-api-reference.md#sleep-samples) / [Android](android/08-api-reference.md#sleep-samples) / [Flutter](flutter/07-api-reference.md#sleep-samples) / [React Native](react-native/08-api-reference.md#sleep-samples) API references and [Flutter Configuration → Style](flutter/05-configuration.md#style-brandingstyle).

- **[improvement] General bugfixes and stability improvements.**

### Android

- **[feature] Health Connect resting heart rate is an optional read.** Declare `android.permission.health.READ_RESTING_HEART_RATE` in your app manifest to have it, and add resting heart rate to your Play Console Health Connect declaration, Data Safety form and privacy policy. It is asked for in the same Health Connect dialog as the rest; a user who declines it, or who connected before your app declared it, stays connected without it and is not asked again, and can grant it later in Health Connect's app permissions, after which the next sync reads it. See [Android](android/03-permissions.md#health-connect-android) / [Flutter](flutter/03-permissions.md#androidmanifestxml) / [React Native](react-native/03-permissions.md#androidmanifestxml) Permissions.

- **[fix] Health Connect steps are no longer undercounted for sources that write long step records.** Whoop writes one record a day; its steps came in 12-16% short. Each day now carries all of the source's steps, still placed minute by minute. Days imported before keep their count until they are read again, for example by a history import.

- **[fix] A workout two apps write to Health Connect is imported once.** Some trackers (Whoop among them) copy a workout another app recorded and add their own heart rate, so Health Connect holds two copies with the same start and end, each with only part of the data. The two now become one activity, with heart rate, speed and route taken from whichever app recorded each. A workout imported twice before becomes one when it is read again, for example by a history import.

- **[fix] A stationary bike ride from Health Connect is imported as indoor cycling, not Other.** The same goes for soccer, ice and roller hockey, stretching and paddling. Workouts imported before keep their type until they are read again, for example by a history import.

---

## 0.2.2

### All platforms

- **[documentation] The Data Sources guide now covers everything a custom data sources UI needs.** It states that the Rolla device is not supported in your own data source screens: a call with the band source answers `unsupportedSource`, and pairing stays in the SDK UI. It corrects when `cancelled`, `browserUnavailable` and `alreadyInProgress` are answered, which source becomes primary after a disconnect, when `canStart` is `true`, and which steps reach the progress event. New sections list the errors each call can return, how to keep your screen current, how syncing and onboarding work with `showDataSourceScreens: false`, every public field of the result types, and a complete example screen. See the [iOS](ios/10-api-reference.md#data-sources) / [Android](android/08-api-reference.md#data-sources) / [Flutter](flutter/07-api-reference.md#data-sources) / [React Native](react-native/08-api-reference.md#data-sources) API references and the [iOS](ios/05-configuration.md#data-source-screens) / [Android](android/05-configuration.md#data-source-screens) / [Flutter](flutter/05-configuration.md#data-source-screens) / [React Native](react-native/05-configuration.md#data-source-screens) configuration guides.

- **[breaking] `RollaOpenScreenStatus` gains `notFound` on every platform (`.notFound` in Swift, `NOT_FOUND` in Kotlin, `'notFound'` in React Native).** A Dart `switch`, Kotlin `when`, Swift `switch` or exhaustive TypeScript `switch` that covers every case needs one for it. Only the new workout review entry point answers it. See the [Android](android/08-api-reference.md#rollaopenscreenstatus) / [iOS](ios/10-api-reference.md#rollaopenscreenstatus) / [Flutter](flutter/07-api-reference.md#rollaopenscreenstatus) / [React Native](react-native/08-api-reference.md#rollaopenscreenstatus) API references.

- **[breaking] `RollaScreen` gains `activities` on every platform (`.activities` in Swift, `ACTIVITIES` in Kotlin, `'activities'` in React Native).** A `switch` or `when` that covers every case needs one for it. See the [Android](android/08-api-reference.md#rollascreen) / [iOS](ios/10-api-reference.md#rollascreen) / [Flutter](flutter/07-api-reference.md#rollascreen) / [React Native](react-native/08-api-reference.md#rollascreen) API references.

- **[feature] `openScreen(RollaScreen.activities)` opens the Activities tab, and Home shows an Activities row while the bottom navigation is hidden.** Until now a host that hid the bottom navigation, or wanted to open Activities from its own menu, had no way into it. The row leads the Home entry card, before Nutrition and Insights, on every native and React Native host. See [iOS](ios/05-configuration.md#module-configuration) / [Android](android/05-configuration.md#module-configuration) / [Flutter](flutter/05-configuration.md#module-configuration) / [React Native](react-native/05-configuration.md#module-configuration) configuration.

- **[feature] Hosts can open a workout's review, a health metric's detail page or a score's detail page directly.** `openActivityReview` takes the workout's backend id as the Rolla API returns it; a workout that is not the user's, or cannot be loaded, answers `notFound` and opens nothing. `openMetricDetail` takes a `RollaMetric` (steps, active calories, Active Points, move hours, sleep, resting heart rate, HRV) and `openScoreDetail` a `RollaScore` (Health, Activity, Readiness, steps, move hours, Active Points, sleep, resting heart rate, HRV), each with an optional `RollaDetailRange` (today, 7 days, 30 days, 1 year) the page opens on. They work as `openScreen` does: Flutter `RollaSDK`, and `Rolla` on iOS, Android and React Native, which present the SDK UI first when needed; the page is the root of the SDK UI and back returns to the host app. See [iOS](ios/10-api-reference.md#detail-pages) / [Android](android/08-api-reference.md#detail-pages) / [Flutter](flutter/07-api-reference.md#detail-pages) / [React Native](react-native/08-api-reference.md#detail-pages).

- **[feature] Hosts can build their own screens for connecting Garmin, Oura, Apple Health and Health Connect and for the historical import offer, while the SDK does the work.** `getDataSources` reads each source's connection, which one is primary and whether a historical import can be offered; `connectDataSource` runs the provider's sign-in or the health permission and registers the connection; `disconnectDataSource`, `setPrimaryDataSource`, `startHistoricalImport` and `skipHistoricalImport` do the rest. A failed import can be offered again: `canStart` is `true` for it, `startHistoricalImport` runs it again and `skipHistoricalImport` declines it, and the SDK's own Import history action offers it as a retry. Every refusal is a typed `RollaDataSourceError` your app can word its own way. An Apple Health or Health Connect import runs on the device in the foreground and reports each step (stage, overall fraction, terminal result) to the new `rollaDidUpdateHistoricalImport` / `onHistoricalImportProgress` event, or the `historicalImportProgress` stream in Flutter; a connect also reports to `rollaDidFinishConnectingDataSource` / `onDataSourceConnectFinished`, or the `dataSourceConnectFinished` stream in Flutter. If the system closes the app while the Garmin or Oura sign-in is open, the SDK finishes that connect the next time it starts for the same user, within an hour, and reports it there. A Garmin or Oura connect answers `providerCredentialsInvalid` when the Garmin or Oura app Rolla set up for your partner account cannot be used right now; contact Rolla. The new `showDataSourceScreens` option (default `true`) set to `false` hides the SDK's own Connections page, data-source picker and import offer; Rolla device pairing is not affected. On Android, `connectDataSource` takes the activity on screen (React Native passes the foreground activity itself). See the [iOS](ios/10-api-reference.md#data-sources) / [Android](android/08-api-reference.md#data-sources) / [Flutter](flutter/07-api-reference.md#data-sources) / [React Native](react-native/08-api-reference.md#data-sources) API references and the [iOS](ios/05-configuration.md#data-source-screens) / [Android](android/05-configuration.md#data-source-screens) / [Flutter](flutter/05-configuration.md#data-source-screens) / [React Native](react-native/05-configuration.md#data-source-screens) configuration guides.

- **[improvement] General bugfixes and stability improvements.**

---

## 0.2.1

### All platforms

- **[breaking] `RollaDisabledModule` gains `referrals` on all three platforms (`.referrals` in Swift, `REFERRALS` in Kotlin), and the Dart `RollaModuleType` gains `referrals`.** A Dart `switch`, Kotlin `when` or Swift `switch` that covers every case needs one for it. Hosts that only pass a set of disabled modules change nothing. See the [Android](android/05-configuration.md#rolladisabledmodule) / [iOS](ios/05-configuration.md#rolladisabledmodule) / [Flutter](flutter/05-configuration.md#rolladisabledmodule) / [React Native](react-native/05-configuration.md#rolladisabledmodule) module tables.

- **[feature] The bottom navigation is three feature tabs plus a fixed More tab, and More lists every feature and the account pages.** The default tabs are Health, Activities and Nutrition. A feature outside the bar opens from More as a top-level page, with the same app bar, bottom navigation and add button. The More page has Explore (every feature in navigation order; More carries the Insights unread badge while Insights is not a tab) and Account & settings: Profile, Connections, Referral (when the account offers it), App settings and Help & FAQ. App settings holds Theme, Language & units, Permissions, the access code row while the access gate is on, Log out and the app version; the avatar upload and Sign in & security move to Profile, and Privacy to Help & FAQ. Edit App Navigation lets the user drag which three features are tabs; the order is kept on the device for the signed-in user and removed at logout, and there is no partner default order. The Profile tab and the swipe between tabs are gone; `/settings` stays routable for deep links. A disabled module drops its feature from the bar and from More, and `hideBottomNavigation` hides the feature tabs and More. Hosts that hide the bar, which includes every native iOS, Android and React Native host, keep Home with its Nutrition and Insights entry card as in 0.2.0; the tabs, the More page and the pages only they lead to are not shown there. No public API changes. See [Flutter → Bottom Navigation](flutter/05-configuration.md#bottom-navigation).

- **[feature] The Activities tab is a dashboard of the user's workouts: Active Points, Weekly progress and the workout Streak, Today's training, Recent activities and Latest records.** The Active Points header shows this week's Active Points against the weekly goal and opens the Active Points pages (1 week, 4 weeks, 12 weeks and 1 year), from which the weekly goal is set. Weekly progress shows the last 7 weeks against the goal that applied each week. The Streak card counts consecutive Monday-to-Sunday weeks with at least one workout and opens the workout calendar. Today's training shows today's level (Rest day, Light, Moderate or Hard workout) from Readiness and the last hard session; the Training card under it shows the training load status and the time by intensity of the last 4 weeks. Recent activities shows the 3 latest workouts, and a workout waiting for the connection or whose upload failed says so and can be retried. Latest lists the 5 latest personal records and opens Personal records, with each record's 12-month progress and best efforts. A part whose data the backend does not offer yet hides itself. Queued workouts now upload as soon as the connection returns. No public API changes.

- **[feature] Activity history is one list by month that loads earlier months as the user scrolls, with Jump to month.** The month pager, day slider and calendar grid are gone. Each month has a header with its activity count, time and Active Points and a share button for that month's summary. The calendar button in the app bar opens Jump to month: every month back to the first activity with its count; a month that is not loaded yet opens directly, without reading the months between. Offline the list shows what was read before. No public API changes.

- **[feature] A workout is set up on a sheet over its map, can pause and resume on its own, and its sensors can be changed while it records.** The setup sheet shows the workout, the Sensors and Group actions and Start; a GPS activity is set up on its map. Start never waits for a sensor: a device that is out of reach only renames the button to Start without sensors. What a GPS activity cannot record without (Location Services off, location not allowed) shows as a banner with a fix button in place of Start; Bluetooth off or not allowed and a refused motion permission show as banners too, and a workout without motion access starts and records no steps. Auto-pause pauses on a confirmed stop and resumes on movement, dated back to when the user really stopped; it is on by default for outdoor rides, outdoor runs and indoor walks and runs, off for walks and hikes, and never pauses on a lost GPS signal. Each activity has a settings page with Auto-pause and Keep screen on, kept per user on the device. During a workout a settings button opens the same sheet: a heart-rate monitor that connects takes over as the heart-rate source, and letting it go hands the workout back to the Rolla device. The workout map has Minimal, Outdoor and Satellite styles, one choice per device, and the full-screen map carries live stats and the pause control. No public API changes and no new permissions.

- **[feature] Group sessions work for outdoor activities: users riding or running together see each other on their workout map.** The Group action shows on the outdoor setup sheet as indoors. Every other user recording with GPS gets a marker with their name, speed or pace and heart rate; a paused user reads Paused, a position older than 30 seconds dims, and users without GPS stay in the list only. Tapping a marker makes the map follow that user, markers that would overlap merge into a cluster, and the full-screen map has a Group card listing everyone nearby, nearest first. The group screens are one redesigned panel with the session code, the participants, and for the host Rename session, End session and Remove participant. A session created from an outdoor GPS activity starts with late joining off, so a stranger with the code cannot join a live session and see where everyone is; the host can turn it on. A user recording outdoors in a group shares their position every 5 seconds, with the screen locked too. As in 0.2.0, group sessions show only where the backend has them enabled for the tenant and `groupActivities` is not disabled. No public API changes.

- **[feature] Live Sharing: a user can turn on a link for their workout and send it to people, who watch it live on a web page.** Offered only where Rolla's backend has Live Sharing on for the tenant; everywhere else the action is not shown, so nothing changes for existing apps. The Live Sharing panel on the setup sheet and during a workout has the switch, the link with copy and Share link, and an optional password that is never part of the link. The sharer sees who is watching, by the name each viewer typed, and a Sharing live chip on the map; the link stops working when the workout ends. A Save battery switch sends an update about every 3 minutes instead of every few seconds. In a group session the host chooses whether users or only the host can share, every other user is told who turned sharing on, and the host can end a user's share. Disabling `groupActivities` hides Live Sharing too. No public API changes.

- **[feature] Outdoor workouts show how much the user climbed, and downhill skiing and snowboarding how much they descended.** Altitude comes from the phone's barometer, set against GPS, or from GPS alone where the phone has none or the motion permission is off. The climb shows live and on the summary for hiking, outdoor and e-bike rides and cross-country skiing, on the summary only for outdoor walks, dog walks and outdoor runs, and the descent for downhill skiing and snowboarding; it also shows on the review's splits and on the share cards. Apple Health imports carry HealthKit's elevation totals. No public API changes and no new permissions.

- **[feature] A workout with a GPS route can be replayed on its review: a 3D Flyover by default, or 2D from above.** Replay plays the workout's active time at 20 times its own pace (an hour in 3 minutes), or faster at 2x and 4x, with live distance, pace or speed and heart rate, a draggable timeline, and the totals at the end. Flyover follows behind the position with terrain and 3D buildings; the 2D / 3D choice is kept on the device. The review's maps use the map style picked on the workout map. No public API changes.

- **[feature] A workout that has not uploaded yet can be trimmed on its summary, for when recording started too early or stopped too late.** The summary's trash icon becomes a three-dot menu with Trim workout and Delete workout. The Trim page sets the start and end time and shows the new totals next to the recorded ones; distance, duration, calories, Active Points and steps lose what the cut parts added, and heart rate, zones, splits, charts and route are rebuilt from the kept part. A trim can be changed or reset until Done, which uploads the workout; what was cut is never sent. Manual workouts pick their start and end times on the same hour and minute wheel. No public API changes.

- **[feature] Finishing a workout plays a short celebration before its review opens.** The workout's icon, a message by sport (Nice walk!, Nice run!, Nice ride!, Nice work!) and the duration show for 2.5 seconds while the workout is saved; a tap skips to the review as soon as the save is done. With Reduce Motion it shows without animation, and partners with the decorative rings off get no rings. No public API changes.

- **[feature] The add button in the bottom bar can be hidden with the new `showAddButton` configuration flag.** `RollaSDK.initializeWithToken` and the iOS and Android `RollaConfiguration` gain an optional `showAddButton` (default `true`). When `false`, the add button and its quick actions are not shown; together with `hideBottomNavigation` (always on for native hosts) no bottom bar is drawn at all. See the [Android](android/05-configuration.md#add-button) / [iOS](ios/05-configuration.md#add-button) / [Flutter](flutter/05-configuration.md#bottom-navigation) / [React Native](react-native/05-configuration.md#add-button) configuration guides.

- **[feature] New Referral page under More: the user's invite code with copy and native share, and how many people joined with it.** Referrals are off for every partner until Rolla turns them on, and the row shows only for an account the backend offers it to. Share invite sends the link the backend returns and leaves it out when the partner has none; the share text uses the host app name. The page works offline from what was read last. `RollaDisabledModule` `referrals` hides it everywhere.

- **[feature] The Nutrition streak is weekly: a Monday-to-Sunday week counts when 5 or more of its days have a meal logged, and the streak card opens a streak calendar.** The card shows the streak in weeks, this week's days and where the week stands; the current week never ends the streak before Sunday is over. The calendar lists the weeks by month back to the first logged meal, and tapping a past day opens Plan & History on that day.

- **[feature] Macro targets follow the user's weight goal, the training they mostly do and the day's budget, and the goal is split into a Goal overview and a two-step setup.** The Goal row in Nutrition settings opens a read-only overview: the weight goal with its plan and date, and the daily targets (calories, a protein / carbs / fat split, training and macro mode), each with Edit, plus Reset goal. Setup is two steps: Weight goal, then Daily targets with a Casual / Strength / Endurance / Both choice and an Automatic or My own switch for the macros. A user with no weight reading is asked for today's weight on the setup instead of seeing an error, and today's weight can be edited there; a host with the weight module disabled keeps the read-only card and the "Finish setting up your profile" notice.

- **[feature] The drawer under the Log meal camera is the user's meal library: every meal they logged, one entry each, with Quick add, Customize, Rename, Edit and Hide.** It shows as a grid or a list with chips for Most logged, Recent, Breakfast, Lunch, Dinner and Snacks, and a search over the whole library. Quick add logs a meal again at its last portion and offers Undo. Tapping a meal opens its sheet with Quick add and Customize: ingredients out or back in, each one's portion, the name, meal and time, with live totals, and Save as a new meal, which never changes the original. Each meal's menu has Rename, Edit (the next Quick add logs the edited meal; entries already logged keep their copy) and Hide from library, with Undo. From Plan & History a library meal is planned on a day ahead.

- **[feature] The Log meal camera takes more than one quick photo: zoom, a photo from the gallery, a description, up to 4 photos of one meal, and several gallery photos logged as separate meals.** The top bar has a zoom control that jumps between the phone's lenses, with pinch in between, and the camera opens at the zoom it was last left on. The gallery button opens the system photo picker, which needs no photo-library permission on iOS or Android, so the host app adds no `Info.plist` or manifest entry; the user places a 1:1 square on the photo and scans it like a capture. A photo can carry a description of up to 200 characters, and Add details collects up to 4 photos of one meal with a description into one estimate. Picking two or more gallery photos (up to 10) opens Review photos, grouped into meals by when they were taken; each meal is estimated on its own and the drafts open in time order. The description and the grouped estimates show only while the user's setting for describing meals in words is on.

- **[feature] A meal draft asks about a food it was not sure of, and can be corrected in the user's own words.** An uncertain row becomes a Check this ingredient card with one chip per food it may be, the top guess picked, so Add Meal works without an answer; another chip swaps the row and the totals in place. Every draft has a "Not quite right? Fix it" link: the user says what is wrong and the estimate is run again with it. Fix it is offered only while describing a meal in words is on.

- **[feature] A meal added from a photo scan keeps its photo, and a meal without one shows an icon for its kind of food.** The photo shows as a thumbnail in the day's meals and the meal library and at the top of the meal's detail, where several photos swipe. The photo-scan agreement moves to version 2 to say that the photo is kept with the entry, and every user is asked to accept the new text once before the next scan. Photos are cached on the device and removed with the entry, at sign-out and when the user changes. Meals without a photo show one of 15 food category icons or a generic meal icon.

- **[feature] The Create plan wizard takes meals the user types.** Every meal step ends with Add your own meal, and a Your meals step before Review works them all out at once; a meal that could not be worked out is flagged and left out until it is rewritten. Shown only while describing a meal in words is on for the partner and the user.

- **[fix] Apple Health and Health Connect data that another app writes or deletes for an earlier time is now picked up.** When an app such as Whoop syncs late into Apple Health or Health Connect, the steps, heart rate, HRV, sleep, weight or blood pressure for a time already uploaded changed there but not in Rolla. Each sync now asks the health store what changed and re-uploads each affected day of the last 30 in full. A workout deleted in the health store stays in Rolla; the user deletes it in the app. A re-read counts in `RollaSyncResult.syncedData` and the UI-sync-completed event by its days only, so samples already counted are not counted twice. No public API changes.

- **[fix] A workout's pauses now travel with it, so its review and replay are right on another device or after a reinstall.**

- **[improvement] The Nutrition tab, Budget page, Food detail and Nutrition settings follow the current design.** The tab loads with skeletons shaped like its cards, shows an empty state when nothing is logged or planned, and logs through the add button of the bottom navigation only. Nutrition has no setup form of its own any more: a user without a weight goal gets Set Goal in place of the tab, ready to save. The Budget page is one card with today's budget, what it is built from and today's progress. Nutrition settings has Weight goal, Eat back and a switch for each AI setting; turning photo scan on opens the photo-scan agreement. A meal scan or typed estimate that fails shows a dialog over the screen the user asked from, with Try again where a retry can help.

- **[improvement] General bugfixes and stability improvements.**

### Android

- **[improvement] The Android Maven repository no longer bundles `ucrop`.** The image cropper that needed it is replaced by the SDK's own crop screen. Hosts need to do nothing; an app that relied on getting `ucrop` through the SDK declares it itself.

### iOS

- **[improvement] The iOS artifacts no longer ship `image_cropper.xcframework` and `TOCropViewController.xcframework`.** The image cropper that needed them is replaced by the SDK's own crop screen. `pod install` picks up the smaller set; hosts need to do nothing.

### Flutter

- **[feature] `Branding` takes an optional `style` (`BrandingStyle`) that restyles the SDK screens beyond the primary color: background, surfaces, card fill and border, dividers, text, accent, metric, score and sleep stage colors, font family, button corner radius, and the decorative rings.** Every color takes a light value and an optional dark one (`ThemedColor`); in branding JSON it is a `style` object, read with `BrandingStyle.fromJson`. Every option is optional and an unset one keeps the SDK's own look, so a branding without `style` renders as before. The button radius applies to the SDK's primary and secondary buttons. Native and React Native hosts cannot set it yet. See [Flutter → Style](flutter/05-configuration.md#style-brandingstyle).

- **[documentation] A Flutter host's `MainActivity` must extend `FlutterFragmentActivity`, not the `FlutterActivity` that `flutter create` generates.** The SDK's Health Connect permission flow registers an activity-result contract on the host activity, so on a plain `FlutterActivity` Health Connect never becomes available on Android. See [Flutter → Host Activity](flutter/03-permissions.md#host-activity).

### React Native

- **[feature] `@rolla-health/react-native-sdk` 0.2.1 exposes `showAddButton` and the `referrals` value of `RollaDisabledModule`.** Both pass through to the native SDK unchanged. See [React Native → Configuration](react-native/05-configuration.md).

---

## 0.2.0

### All platforms

- **[breaking] `RollaSyncSkipReason` gains `accessRequired` (`ACCESS_REQUIRED` on Android).** Your app will never receive this value unless you have explicitly asked Rolla to enable access codes for your users: an optional, per-partner backend setting that requires a user to enter an access code before they can use the Rolla experience. The only action needed is to add the case to any exhaustive Swift `switch` or Kotlin `when` over the skip reasons, if you have one, so your app keeps compiling. See the [Android](android/08-api-reference.md#synchealthdata) / [iOS](ios/10-api-reference.md#synchealthdata) `syncHealthData` references.

- **[feature] Indoor group sessions.** Users can create or join a group from the indoor activity setup with a session code and follow the other participants live — heart rate, Active Points, paused and delayed states — while their own recording continues unchanged. First use asks for a dedicated sharing consent, which the user can review and withdraw in Privacy settings. Rolla's backend decides availability per tenant, so nothing appears where it is off; to hide group sessions regardless, pass `RollaDisabledModule.groupActivities` (`GROUP_ACTIVITIES` on Android) in `disabledModules`. `RollaDisabledModule` gains two values in this release, `groupActivities` and `nutrition` (`GROUP_ACTIVITIES` and `NUTRITION` on Android), so a Swift `switch` over it needs both cases or `@unknown default`, and a Kotlin `when` over it needs both branches or an `else`. See the [Android](android/05-configuration.md#rolladisabledmodule) / [iOS](ios/05-configuration.md#rolladisabledmodule) configuration guides.

- **[feature] Nutrition, on by default.** Upgrading apps gain a Nutrition screen, reached from a new row on Home above Insights, a Meal entry in the quick-action (+) menu, and calls to the nutrition endpoints. It covers the daily calorie budget, meals, water, weight goals, meal plans and reusable day templates, all stored on the user's account. The budget needs the profile's gender, height and birthdate, a weight reading and a chosen weight goal; the screen asks for whatever is missing before it opens. Hosts that do not want it pass `RollaDisabledModule.nutrition` in `disabledModules`, which removes the screen, the quick action and the Home entry. A Swift `switch` over `RollaScreen` or `RollaDisabledModule` needs the new case or `@unknown default`; a Kotlin `when` over them must stay exhaustive, so add the branch or an `else`. See the [Android](android/05-configuration.md#rolladisabledmodule) / [iOS](ios/05-configuration.md#rolladisabledmodule) configuration guides.

- **[feature] AI meal estimation from a photo or a short description.** The user can edit the estimate — renaming it, changing portions, removing items — and nothing is logged until they confirm; it is saved as one meal with the foods as its ingredients. Rolla enables it per partner on the backend, so there is nothing to configure in the SDK, and where it is off the photo scan and the typed-description option don't appear. Where it is on, the user agrees before the camera opens for the first time and can withdraw that agreement in the Nutrition settings screen. Photos are cropped, turned upright and stripped of location and other hidden metadata on the phone, sent only when the user scans, and deleted once the estimate comes back. The photo scan needs a host change on each platform even before AI estimation is enabled for your app — see the [Android](android/03-permissions.md#nutrition-photo-scan-camerax-manifest-overrides) / [iOS](ios/03-permissions-and-entitlements.md#camera-required-for-the-nutrition-photo-scan) permissions guides.

- **[feature] Nutrition entry on the Home screen, above Insights.** The Home Overview section's entry card now holds two rows in the tab order: Nutrition, then Insights with its unread count. Each row opens its screen, and leaving it returns to Home. Disabling a module removes only its row; with both disabled, there is no card. See the [Android](android/05-configuration.md#rolladisabledmodule) / [iOS](ios/05-configuration.md#rolladisabledmodule) configuration guides.

- **[feature] Open the Nutrition screen directly with `RollaScreen.nutrition` (`NUTRITION` on Android).** `openScreen` opens it as the SDK root, so back returns the user to your app. With the nutrition module disabled the request resolves as `.screenDisabled` (`SCREEN_DISABLED` on Android), as it does for `insights`. See the [Android](android/08-api-reference.md#rollascreen) / [iOS](ios/10-api-reference.md#rollascreen) API references.

- **[feature] `syncHealthData` now reports the result of each data stream, and returns `partial` when a stream fails but new data still reaches the server.** The new `RollaSyncResult.streamResults` lists every stream the sync attempted as uploaded, no new data, failed with an error, or waiting for a permission. A sync where at least one stream failed but new data still reached the server now returns `partial` (`hasNewData` true, `error` set to the first failure) instead of `success` — handle it as a sync that ran (`didRun` is `true`) — and one where streams failed and no new data reached the server returns `failure`. A stream that needs a permission your app has not granted reports `permissionRequired` without changing the outcome; the SDK cannot prompt during a sync, so request it from your app (on Android, Health Connect workouts need Activity Recognition, Location and Health Connect's past-data permission). UI syncs reported through [`onUiSyncCompleted`](android/08-api-reference.md#sync-events) / [`rollaDidCompleteUISync`](ios/10-api-reference.md#sync-events) follow the same rules; syncs where no stream fails are unchanged. See the [Android](android/08-api-reference.md#synchealthdata) / [iOS](ios/10-api-reference.md#synchealthdata) `syncHealthData` references.

- **[feature] Access codes.** Access codes are an optional per-partner setting on Rolla's backend that asks users for a code before they can use the Rolla experience. The setting is off for every partner, only Rolla can turn it on, and Rolla does so only at a partner's written request; there is nothing to configure or call in your app. Where it is on, the SDK shows its own lock screen while a user's access is locked and pauses every sync, upload and background call until a code is redeemed. Everywhere else, the SDK makes one small status request a day.

- **[feature] The Insights feed shows when an insight is being generated.** After a saved workout of 15 minutes or more, a weight or blood-pressure entry, or a sync that starts an insight, the feed's Today section shows a placeholder card naming what is being analyzed and the Insights entry shows a spinner badge until the insight is ready; the real card then takes its place without a manual refresh. While Home is on screen, the SDK may switch to Insights on its own when the backend starts writing an insight within a minute of that event; it never navigates away from any other screen. There is nothing to do in your app. The SDK reads the state from `GET /insights/generation-state`; a backend without that endpoint answers 404 once, and the SDK stops asking for the rest of the session.

- **[feature] Connecting Garmin or Oura can now return the user to your app automatically after sign-in.** Set the new optional `oauthCallbackScheme` in `RollaConfiguration` to the `app_scheme` Rolla configures for your partner account, and the connect runs in an in-app sign-in session that closes itself when the provider is done — no more switching back from the browser by hand. Android apps also register that scheme on `flutter_web_auth_2`'s `com.linusu.flutter_web_auth_2.CallbackActivity` in their manifest; iOS needs no registration. Apps that don't set it keep the existing browser flow. See the [Android](android/05-configuration.md#rollaconfiguration) / [iOS](ios/05-configuration.md#rollaconfiguration) configuration guides and the Android [manifest entry](android/03-permissions.md#garmin-and-oura-sign-in-return-oauthcallbackscheme).

- **[fix] Token callbacks now reach your app during headless calls.** `rollaDidRefreshToken` / `onTokenRefreshed` and `rollaDidRequestTokenRefresh` / `onTokenExpired` previously fired only while the SDK UI was presented, so a `syncHealthData` or `getBandBatteryLevel` call that rotated the tokens left your app holding a spent refresh token, and a failed refresh made the call wait 10 seconds before failing. Both callbacks now fire for the engine's lifetime, UI or not — to the presenting `Rolla` instance while the SDK UI is shown, otherwise to the instance that most recently called the SDK — and a failed refresh with no delegate/listener attached fails the request right away. See the [Android](android/06-token-management.md#how-it-works) / [iOS](ios/07-token-management.md#how-it-works) Token Management guides.

- **[fix] After `clearSession` and a new configuration on the same engine, the SDK UI now starts fresh for the new user.** The previous user's screens and startup checks stayed mounted until the engine was destroyed. An `openScreen` right after the switch now waits for the new user's startup checks, as a cold open does, instead of being answered by the previous user's UI, which could report `.blockedByGate` (`BLOCKED_BY_GATE` on Android), or `.opened` (`OPENED`) while the UI landed on Home. See the [Android](android/07-engine-lifecycle.md#clearsession-vs-destroyengine) / [iOS](ios/08-engine-lifecycle.md#clearsession-vs-destroyengine) Engine Lifecycle guides.

- **[fix] Every host event now stays with the `Rolla` instance presenting the SDK UI.** While the UI is shown, a `syncHealthData`, `getBandBatteryLevel`, `getPairedBandInfo` or `warmUpEngine()` call from another `Rolla` instance no longer takes over the activity, UI-sync, band, primary-source, goals and profile events — previously a call from an instance without a delegate/listener silently dropped them until the UI was closed and reopened. The token callbacks already followed this rule, which now covers all of them. With no UI shown, the most recent caller still receives every event. See the [Android](android/08-api-reference.md#host-events) / [iOS](ios/10-api-reference.md#host-events) Host Events sections.

- **[fix] A token pair pushed with `updateToken` while the engine is running is used by the next request.** Previously the SDK kept sending the previous access token, and judging proactive refresh against the previous expiry, until that token was refused with a 401 — which then spent the pushed refresh token on an internal refresh and reported another rotation. The token re-sent by a repeat configuration for the same user behaves the same way, a pair pushed in answer to `rollaDidRequestTokenRefresh` / `onTokenExpired` is retried with its own expiry, and a push without `expiresIn` no longer keeps the previous token's expiry. A push the SDK rejects as older than the pair it holds leaves the current token untouched. See the [Android](android/06-token-management.md) / [iOS](ios/07-token-management.md) Token Management guides.

- **[fix] A 401 that arrives after the SDK has already rotated the pair no longer rotates it again.** Requests failing together could each trigger a rotation, every one reported through `rollaDidRefreshToken` / `onTokenRefreshed`; the SDK now retries such a request with the pair it already holds and refreshes only when it has nothing newer than the token that failed.

- **[fix] A workout the server refuses no longer keeps the workouts stream, or a history-import window, failing.** Such a workout (a 4xx answer to its upload) is skipped and logged, since the same payload would be refused on every sync; only network and server errors fail the stream — and, during the history import, the window. The Apple Health history import now reports such a window as failed, as the Health Connect import already did; previously it skipped every failed upload silently.

- **[fix] An imported workout whose upload fails for a reason a retry can fix is no longer lost.** The Apple Health and Health Connect workout imports now move the server checkpoint only past workouts the server accepted or refused, so a workout that hit a network error or a server outage is read and uploaded again on the next sync. A history import that hits such a failure finishes the remaining windows and data types, then ends as failed with a Retry instead of reporting itself complete without that workout; the retry uploads the missing one.

- **[fix] Walking, running and hiking routes resume after a stretch in a vehicle.** After the user got out of a car mid-activity, the route and distance stayed frozen on iOS for the rest of the activity or for ten-plus minutes of walking, and on Android the drive could leak a few points and add its length to the distance. Both platforms now resume within a few seconds once the pace is consistent with the activity again, and the distance covered in the vehicle is left out of the live distance, the saved total, the splits, the pace and speed charts and a crash-recovered activity alike; the route map joins the two stretches with a straight line.

- **[fix] Sauna, Steam Room, Cold Plunge, Jacuzzi and Meditation no longer earn calories or Active Points.** These passive wellness activities are now saved as duration-only logs that don't count toward daily totals, the Activity score or the leaderboards; entries saved before this change keep their values.

- **[fix] The average speed of an activity recorded in the app now matches its average pace.** It previously ignored time spent standing still and could read several times too fast; it is now distance over recorded time.

- **[fix] The inactivity reminder and the evening band-battery warning now fire once and no longer repeat a year later.** A band-battery warning left repeating by an earlier SDK version is cleared once after the update.

- **[fix] Golf, skiing, snowboarding, kayaking, horseback riding, roller skating and wheelchair workouts are no longer reported as cycling.** Golf is now a walk, the others use the new neutral "other" type, only real bike rides are reported as cycling, and golf and soccer now count steps. Activity events carry the new values: `type` and `category` `"other"` for these activities and `type` `"walk"` for golf, where they previously carried `"cycling"` — if your app maps `type` or `category`, handle `"other"`. Their calories and Active Points no longer use the cycling heart-rate model: with a measured heart rate totals rise about 6%; without one they fall, about 43% for golf and 27% for the rest. See the [Android](android/08-api-reference.md#activity-events) / [iOS](ios/10-api-reference.md#activity-events) Activity Events.

- **[improvement] The stale-data and refresh-complete dialogs now offer a shortcut into the Garmin Connect or Oura app.** A user told to sync in the companion app can open it straight from the dialog, or the provider's web portal when the app is not installed. Android opens the app by package name, and the SDK's own manifest declares the `<queries>` entries this needs, so there is no host manifest change; iOS opens it through its URL scheme.

- **[improvement] Stopping an activity that looks incomplete now asks before saving.** When less than a minute has elapsed, or an activity whose distance is recorded live ended with effectively none, the stop button opens a Continue / Save anyway / Discard dialog instead of going straight to the summary. Save anyway keeps the previous behavior and Continue resumes tracking. Discard deletes the activity without saving it and fires `rollaDidRemoveActivity` / `onActivityRemoved` with reason `canceled` (`CANCELED` on Android), which previously only crash recovery produced. See the [Android](android/08-api-reference.md#activity-events) / [iOS](ios/10-api-reference.md#activity-events) Activity Events.

- **[improvement] An "Other" category for workouts Rolla does not model.** Imported workouts of unsupported sports now show as "Other" instead of "Cardio", while fishing, American football, lacrosse, pickleball and other sports Rolla already knows import under their own names from Apple Health and Health Connect. Manual logging gains the same "Other" category, which earns the neutral calorie rate, about 30% less than before.

- **[improvement] General bugfixes and stability improvements.**

### Android

- **[breaking] Override two entries CameraX merges into your app manifest.** The nutrition photo scan pulls in CameraX, whose manifest adds `RECORD_AUDIO` — never used, but shown as Microphone on your Play listing — and a required `android.hardware.camera.any` feature that hides your app from devices without a camera. The SDK cannot override a sibling library's entries; only your app manifest outranks them. Remove `RECORD_AUDIO` with `tools:node="remove"` and mark the camera feature `android:required="false"`. Apps that skip this still build and run. See [Nutrition Photo Scan](android/03-permissions.md#nutrition-photo-scan-camerax-manifest-overrides) for the snippet.

- **[fix] The SDK screen no longer crashes when Android restores it after the app's process was killed.** With the SDK UI on screen when the system reclaimed the process, returning to the app from Recents recreated the SDK screen without the engine behind it and the app crashed. The restored screen now closes itself at once and the app continues on your activity underneath; no close event is delivered for it.

- **[fix] Steps and active calories now import from Health Connect after a long gap between syncs.** They previously stopped arriving for good once a device had gone about three and a half days without syncing new steps, including during the one-time history import.

- **[fix] Health Connect workouts now import during headless `syncHealthData` calls.** The workout import requested its permissions on every sync, which a sync without the SDK UI cannot do, so workouts waited for the next sync inside the SDK UI. Workouts now import whenever the permissions they need are already granted, and the workouts stream reports `permissionRequired` instead of failing when they are not.

- **[improvement] SDK reminders no longer use exact alarms.** The inactivity reminder and the band-battery warning now arrive around their planned time whether or not `SCHEDULE_EXACT_ALARM` is granted, so hosts that declared it only for the SDK can remove it. Removing it cancels a pending reminder once on update; the SDK schedules it again on the next app open or band reading. See the updated row in the [permissions guide](android/03-permissions.md#notification-taps-and-scheduled-reminders).

- **[improvement] Tapping an ongoing workout notification while the SDK UI is open brings that UI to the front.** The "Workout in progress" and "Location Tracking" notifications now open an invisible SDK-owned activity that returns the live SDK screen directly, so a `singleTask` launcher no longer closes and re-opens it, and your launcher activity receives no tap in that case. With the SDK UI closed, or the app not running, the tap reaches your launcher activity exactly as before, through `onNewIntent` or `onCreate` by your `launchMode`, with the same `payload` for `Rolla.notificationTarget`. The reminder and permission notifications are unchanged. See [notificationTarget](android/08-api-reference.md#notificationtarget).

### iOS

- **[breaking] Add `NSCameraUsageDescription` to your `Info.plist` before updating.** The nutrition photo scan opens the camera, and iOS terminates an app that asks for the camera without the key. Add it even if AI meal estimation is not enabled for your app yet — Rolla can enable it later without an SDK update. No Podfile change is needed. See [Camera](ios/03-permissions-and-entitlements.md#camera-required-for-the-nutrition-photo-scan) for a ready-to-use string.

- **[breaking] The minimum iOS version is now 15.0, up from 14.0.** Set your app's deployment target and your Podfile's `platform :ios` to `'15.0'` or higher, or `pod install` refuses the SDK. Every device that runs iOS 14 can update to iOS 15. On Xcode 27, pods that still declare an older deployment target fail the build too — RollaSDK's `ZIPFoundation` dependency declares iOS 12.0 — so add the `post_install` hook from [Deployment target errors after an Xcode update](ios/11-troubleshooting.md#deployment-target-errors-after-an-xcode-update) to your Podfile. See [Prerequisites](ios/01-prerequisites.md).

- **[feature] The cycling Live Activity now shows live speed instead of distance.** Outdoor and e-bike cycling workouts show instantaneous speed on the Lock Screen and in the Dynamic Island, in km/h or mph per the user's unit setting. Every other activity shows the same secondary metric as the in-app metrics grid, and band heart rate on the Lock Screen is now the same 10-second average as the in-app tile. `secondaryMetricKind` gains the value `"speed"` (alongside `"distance"` and `"activePoints"`), so add a `"speed"` case where your widget extension switches on it — an extension that handles only `"distance"` falls through to its default branch, which is safe but shows the wrong icon and label for cycling. For an activity with no meaningful second metric, such as Meditation, the field is absent and `metrics` holds the heart-rate entry alone; read `metrics[1]` only when it is present, as the reference widget does. See [Live Activities](ios/09-live-activities.md#step-3-widget-extension-files).

- **[improvement] NordicDFU and ZIPFoundation now install from source.** `pod install` adds the `NordicDFU` pod (4.16.0, the same firmware-update code as before) and `ZIPFoundation` 0.9.19 as source pods instead of prebuilt frameworks, so a `post_install` hook that raises every pod to your deployment target now applies to them too and no longer breaks the build. Apps that depend on either pod themselves must allow these versions.

- **[documentation] The listed minimum Xcode version is now 26.0.** See [Prerequisites](ios/01-prerequisites.md).

- **[documentation] Simplified the Live Activities guide on the `LiveWorkoutAttributes.swift` data contract.** The file belongs to the widget extension target only — the SDK compiles its own copy for the app side — and the simplest setup is to use the SDK's file as-is from `Pods/RollaSDK/Sources/LiveActivities/LiveWorkoutAttributes.swift`. The [Live Activities](ios/09-live-activities.md#step-7-verify-target-membership-and-the-data-contract) guide no longer asks for the file in both targets, explains what actually happens when a widget copy declares a field the SDK does not send (the Live Activity stays hidden rather than crashing), and gives a one-line `cmp` check for confirming the copy.

### Flutter

- **[breaking] `ActivityType` and `ActivityCategory` gain an `other` value, and `WorkoutController.startLocationTracking` now takes a `GpsFilter`.** An exhaustive `switch` over either enum needs an `other` case, and a `WorkoutController` implementation needs the new signature. See [Prerequisites → Versioning](flutter/01-prerequisites.md#versioning).

- **[feature] `rolla_sdk` 0.2.0 on pub.dev ships in lockstep with the native SDK.** The package version is the SDK version it contains and, from this release on, it is published the same day as the native artifacts; pin it exactly with `flutter pub add rolla_sdk:0.2.0`. A page-only republish keeps the version and adds a build number (`0.2.0+1`). See [Prerequisites → Versioning](flutter/01-prerequisites.md#versioning).

- **[fix] Logging out no longer clears your app's own secure storage and preferences.** A sign-out inside the SDK used to delete every `flutter_secure_storage` entry and every `SharedPreferences` key of the app, which also signed your app out of its own session; the SDK now removes only its own keys. `RollaSDK.logout()`, which used to clear only the session tokens, now also clears the SDK's cached profile, per-user caches and the same keys, even when called on a cold start before `initializeWithToken`, so a logout your app drives leaves nothing of the previous user behind. See [Token Management → Logging Out](flutter/06-token-management.md#logging-out).

- **[fix] Opening your app through one of its own links no longer shows a "Page not found" screen.** When a signed-in user opened the app via a link such as `yourapp://auth/sign-up` while `RollaSdkHome` was on screen, the SDK showed an error page instead of Home; it now lands on Home (or stays on a mandatory startup step such as consent, if one is showing) and leaves such links to your app. See [`RollaSdkHome`](flutter/07-api-reference.md#rollasdkhome).

- **[improvement] `RollaSDK.clearDeletedAccountGroupData()` for apps that delete accounts themselves.** Call it once the account deletion is confirmed, before `RollaSDK.logout()`, and if your app clears secure storage itself on logout, leave the keys in `rollaInstallationStorageKeys` in place. See [Token Management → Account Deletion](flutter/06-token-management.md#account-deletion).

- **[improvement] `rollaFlutterLocalizationsDelegates` for apps that wrap SDK widgets in their own `MaterialApp`.** List them in place of `GlobalMaterialLocalizations.delegates`, not in addition — `Localizations` keeps only the first delegate of each type — so system-provided labels follow the SDK language, including the Latin script for Serbian (Latin). See [Other Exports](flutter/07-api-reference.md#other-exports).

- **[improvement] `handleInsightGenerationPush` with a status other than `complete` now asks for the generation state instead of doing nothing.** The feed's indicator for an insight in progress then appears sooner; it does not depend on the push. See [Navigation & Headless](flutter/07-api-reference.md#navigation--headless).

- **[documentation] The Flutter guide now covers the Xcode 27 setup and the Live Activity data contract in its setup steps.** The Podfile `post_install` hook is in [Installation](flutter/02-installation.md#2-ios--deployment-target-and-pods) and the scene manifest in [Permissions & Entitlements](flutter/03-permissions.md#scene-manifest-xcode-27). The [Live Activities](flutter/03-permissions.md#live-activities-optional-ios-161) section puts `LiveWorkoutAttributes.swift` in the widget target only, taken as-is from the plugin's `ios/Classes/LiveActivities/`, with a `cmp` check.

### React Native

- **[feature] `@rolla-health/react-native-sdk` 0.2.0 ships in lockstep with the native SDK and exposes the full 0.2.0 API.** The package version is again the native version it links; `0.1.16`, which linked native `0.1.15`, was the one React Native-only release. In JavaScript, `syncHealthData()` and `onUiSyncCompleted` now carry `streamResults` and the `'partial'` outcome, `openScreen()` accepts `'nutrition'`, `disabledModules` accepts `'nutrition'` and `'groupActivities'`, `RollaConfiguration` takes `oauthCallbackScheme`, `skipReason` can be `'accessRequired'` (only for partners who asked Rolla to enable access codes), and `onTokenRefreshed` / `onTokenExpired` also fire during headless calls. A `switch` with a `default` branch keeps compiling; code that is exhaustive over `RollaScreen`, `RollaDisabledModule` or `RollaSyncSkipReason` needs the new values. Every iOS and Android entry above applies to React Native hosts too, including the camera usage description and the CameraX overrides — see [Permissions & Entitlements](react-native/03-permissions.md). See [Prerequisites → Versioning](react-native/01-prerequisites.md#versioning), [Configuration](react-native/05-configuration.md#rolladisabledmodule) and the [`syncHealthData` reference](react-native/08-api-reference.md#synchealthdata).

- **[improvement] The `ZIPFoundation` `pre_install` / `post_install` Podfile hooks are no longer needed.** `NordicDFU` 4.16.0 and `ZIPFoundation` 0.9.19 now install from source and compile at your project's deployment target. When upgrading from 0.1.16, delete the `pre_install` block and the `ZIPFoundation` branch of `post_install` — left in place, the iOS 14.0 pin fails the build on Xcode 27 — and keep a `post_install` loop that raises every target below 15.1 to 15.1, because React Native's own post-install raises the pods but not their resource bundles. See [Troubleshooting](react-native/09-troubleshooting.md#upgrading-from-0116-or-earlier-remove-the-zipfoundation-podfile-hooks).

## 0.1.15

### Both platforms

- **[feature] Recognize Rolla notification taps and route them to the matching SDK screen.** Every notification the SDK posts now carries a payload naming its tap destination, and the new `Rolla.notificationTarget` resolver turns the tap your app receives into a typed `RollaNotificationTarget`. It returns `null`/`nil` for a notification that is not Rolla's, an app-settings request for the background-location warning, or a `RollaScreen` to pass straight to `openScreen`. The inactivity reminder targets Insights (Home when the insights module is disabled), the band battery warning targets Home, and Android's ongoing workout notifications — "Workout in progress" and "Location Tracking", the latter previously inert when tapped — target `resume`, the live workout. Routing the tap is your app's job: the SDK never takes over your launcher activity or your notification-center delegate. See the [Android](android/08-api-reference.md#notificationtarget) / [iOS](ios/10-api-reference.md#notificationtarget) `notificationTarget` references.

- **[fix] The loading indicator shown while the SDK starts now follows your `primaryColor` and `themeMode`.** Previously an off-brand spinner (mauve in light mode, teal in dark mode) appeared between your app and the SDK UI even when `RollaBranding.primaryColor` was set. It is now seeded from the configured primary color, matching the SDK's in-app indicators, and follows the configured theme mode instead of always following the device. See the [Android](android/05-configuration.md#custom-branding-optional) / [iOS](ios/05-configuration.md#custom-branding-optional) branding configuration.

- **[fix] Manually added activities now count toward the daily Active Points and Active Calories totals.** Previously a manual activity kept its own points, but the daily totals on Home never included them.

- **[improvement] Swimming activities now show pace per 100 m (per 100 yd for imperial units) instead of per km.** Swim summaries also display distance and average pace when the activity carries that data, such as swims imported from Garmin.

- **[improvement] General bugfixes and stability improvements.**

### Android

- **[fix] Swiping your app away from Recents mid-workout no longer resumes a stale SDK session on the next launch.** While a GPS or Bluetooth workout (or a band firmware update) is running, the SDK's foreground service keeps the app process alive through a Recents swipe, so the cached engine survived and the next `show()` re-presented the in-progress activity screen instead of a fresh Home. The swipe now stops workout tracking and tears the engine down, so the next launch behaves like a cold start and the interrupted activity is offered for Continue / Save / Discard, as on iOS. Closing the SDK with the back button and re-opening it in the same session still resumes seamlessly.

- **[fix] `openScreen` now brings an already-open SDK UI back to the front when your activities cover it.** Previously the navigation succeeded — the status reported `OPENED` — but happened invisibly behind the covering activity. The common trigger is a notification tap, which always launches your launcher activity on top of the presenting SDK. See [openScreen](android/08-api-reference.md#openscreen).

- **[fix] Scheduled reminders (the inactivity reminder and the evening battery warning) never displayed.** `flutter_local_notifications` delivers scheduled notifications through two broadcast receivers, and no consuming app had them in its merged manifest, so the alarms were silently dropped. The SDK now declares the receivers itself, together with `RECEIVE_BOOT_COMPLETED` so pending reminders survive a reboot, and falls back to an inexact alarm when exact scheduling is not permitted. No host change needed; details in the [permissions guide](android/03-permissions.md#notification-taps-and-scheduled-reminders).

- **[fix] Steps, sleep and HRV data no longer silently go missing.** An interrupted band transfer could stall the sync on that metric, and a corrupt band record could push the sync window into the future, hiding the metric for days. Transfers now recover on their own, a corrupt record can no longer move the sync window, and an interrupted transfer resumes on the next sync.

## 0.1.14

### Both platforms

- **[breaking] `showSettingsButton` is renamed to `showOptionsButton`, and the entry moved into the top-right app bar actions.** The Settings button that was positioned at the very bottom of the Home screen is now a three-dot options action at the trailing edge of the Home app bar, visible without scrolling. It opens the same bottom sheet of shortcuts as before, now titled "Options". The flag's meaning and default (`true`) are unchanged — just rename the parameter on your `RollaConfiguration`. See the [Android](android/05-configuration.md#rollaconfiguration) and [iOS](ios/05-configuration.md#rollaconfiguration) configuration guides.

- **[feature] Open a specific SDK screen from your app.** The new `openScreen` method opens the Insights feed, the activity history, the goals editor, the SDK Home screen, or the last-opened state (`resume`) directly — presenting the SDK UI when it is hidden, honoring the optional `RollaTransition`. The opened screen is the root of the SDK UI, so back returns the user straight to your app, and `home` restores Home as the root. Every outcome is a typed `RollaOpenScreenStatus`; the SDK's mandatory startup steps (onboarding, consent, permissions, data-source connection) always take precedence. See the [Android](android/08-api-reference.md#host-driven-navigation) / [iOS](ios/10-api-reference.md#host-driven-navigation) API references.

- **[feature] Bluetooth heart rate monitor support.** A standard Bluetooth heart rate monitor (Polar, Garmin, Wahoo and similar chest straps and arm bands) can now be connected from the activity setup screen and used as a workout's heart rate source instead of the Rolla Band. Previously connected monitors are remembered and reconnected automatically when in range, and one that drops mid-workout reconnects on its own. A workout tracked with a monitor does not use a paired Band at all.

- **[feature] Manual sleep logging and editing.** A user can log a night their wearable missed, or correct one it got wrong, from the sleep detail screen — adjusting the sleep window on the chart or through time fields, and assigning a stage to stretches the device did not record. A night with no stage detail can be logged as a single in-bed block and is shown as a sleep-duration clock. A manual entry replaces whatever was stored for that night and survives later device syncs, and sleep metrics, scores and the home screen refresh as soon as one is saved. Available for the last 7 days.

- **[feature] One-time historical data import when a source is connected.** After connecting Apple Health, Health Connect, Garmin or Oura, the user is offered a backfill of the date range the backend reports as available, and can accept it, skip it (it stays re-offerable), or start it later from the "Import history" action in Data Sources. Apple Health and Health Connect are read on-device with per-stage progress while the screen stays open; Garmin and Oura are backfilled by the backend and the screen just confirms the job started. An on-device import that was interrupted is picked up again from the same action.

- **[fix] Home totals update immediately after deleting an activity.** The Active Points and Active Calories tiles and the Activity score card now refetch as soon as an activity is deleted, instead of correcting only after a manual reload.

- **[fix] Steps, Move Hours and Active Points show the full statistics grid over 7d/30d/1y.** These metric detail pages showed a single "Total" card; they now show Avg, Min, Max and Score, computed over the days that have data.

- **[improvement] Hardened token handling.** You can no longer break a session by passing outdated tokens — the SDK ignores anything older than what it already holds. And answering `onTokenExpired` (Android) / `rollaDidRequestTokenRefresh` (iOS) with `updateToken()` within 10 seconds now recovers the failing request invisibly, with no error state. See the [Android](android/06-token-management.md) / [iOS](ios/07-token-management.md) Token Management guides.

- **[improvement] Notification texts are now translated for every supported language.** The engagement and battery notification strings moved into the SDK's localization system, and date-of-birth fields now render month names in the selected language, including Latin-script Serbian.

- **[improvement] General bugfixes and stability improvements.**

- **[documentation] Rewritten Token Management guides.** The [Android](android/06-token-management.md) and [iOS](ios/07-token-management.md) pages now spell out the host app's token obligations — persist rotated tokens, answer the token-expired callback, always initialize with the latest pair — along with token lifetimes and the single-use refresh-token rotation rule; the [Android](android/09-troubleshooting.md#token-related-issues) and [iOS](ios/11-troubleshooting.md#token-related-issues) troubleshooting guides gained an expanded symptoms table for diagnosing 401 errors.

### Android

- **[breaking] The public API types moved into sub-packages — update your imports.** No type was renamed and no behavior changed, so the fix is import lines only; most IDEs re-import automatically. `Rolla` and `RollaListener` are unchanged in `com.rolla.sdk.wrapper`. Everything else moved: `RollaConfiguration`, `RollaBranding`, `RollaLanguage`, `RollaThemeMode`, `RollaTransition`, `RollaDataSource` and `RollaDisabledModule` to `com.rolla.sdk.wrapper.config`; `RollaError` and `RollaCloseReason` to `…features.session`; the activity payloads to `…features.activity`; the band payloads to `…features.band`; `RollaSyncResult` and `RollaPrimarySourceChanged` to `…features.sync`; `RollaGoalsChanged` to `…features.goals`; `RollaProfileUpdated` to `…features.profile`. Enums travel with the file that declares them — `RollaSyncOutcome` is in `…features.sync`, `RollaBatteryStatus` in `…features.band`. If you declare the SDK activity in your own manifest, it is now `com.rolla.sdk.wrapper.engine.RollaFlutterActivity`.

- **[fix] Pairing a band again right after unpairing it now works reliably.** Until now that attempt could quietly fail — the screen returned to the start of pairing with no message — and only succeeded after waiting around a minute.

- **[fix] Pulse data no longer silently goes missing on Android.** An interrupted band transfer could leave heart rate unsynced for days — the sync appeared to succeed while steps and sleep kept updating. The transfer now recovers on its own within seconds, and any missed stretch is fetched by the next sync.

## 0.1.13

### Both platforms

- **[feature] Insights entry on the Home screen.** A new Insights entry card in the Home Overview section shows the unread insights count and opens the insights feed page. This option can be disabled alongside all other insights UI by adding `RollaDisabledModule.insights` value to the `disabledModules`. See the [Android](android/05-configuration.md#rolladisabledmodule) / [iOS](ios/05-configuration.md#rolladisabledmodule) configuration guides.

- **[feature] Optional Goals section on Home via the new `showGoalsSection` configuration flag.** `RollaConfiguration` gains an optional `showGoalsSection` (default `false`). When `true`, the bottom of the Home screen shows the user's enabled goals with an edit action — or a select-goals call-to-action when zero goals are selected. See the [Android](android/05-configuration.md#goals-on-home) / [iOS](ios/05-configuration.md#goals-on-home) configuration guides.

- **[feature] New `RollaTransition` animation on the `show()` method.** A new optional `transition` parameter controls how the SDK UI opens and closes: `.default` is the existing animation, `.fade` is a cross-fade. The closing transition always mirrors the opening one. See the [Android](android/08-api-reference.md#rollatransition) / [iOS](ios/10-api-reference.md#rollatransition) API references.

- **[fix] Confirmation before changing the primary data source.** Switching your primary data source now asks for confirmation first, so it can no longer happen from an accidental tap.

- **[improvement] Refined Serbian translations.** Both Serbian scripts — Latin and Cyrillic — received a native-speaker terminology pass across the entire SDK UI.

- **[improvement] General bugfixes and stability improvements.**

## 0.1.12

### Both platforms

- **[feature] New headless public SDK methods.** Four methods run **headlessly** — no SDK UI needs to be opened:
  - **`warmUpEngine()`** — start the engine ahead of time so the first `show()` presents instantly.
  - **`syncHealthData()`** — full sync of the user's primary data source, returning a typed result: outcome, skip reason, per-stream `syncedData` breakdown, and `startedAt`/`lastSyncAt` timing.
  - **`getBandBatteryLevel()`** — live battery read from the paired Rolla band, or a typed "unavailable" reason.
  - **`getPairedBandInfo()`** — paired-band query with zero Bluetooth: `bandPaired`/`noBandPaired`/`unknown`.

  See the [Android](android/08-api-reference.md#headless-methods) / [iOS](ios/10-api-reference.md#headless-methods) API references and the [Android](android/07-engine-lifecycle.md#warming-up-the-engine) / [iOS](ios/08-engine-lifecycle.md#warming-up-the-engine) engine-lifecycle guides.

- **[feature] Host event callbacks: twelve new delegate/listener methods.** `RollaDelegate` (iOS) / `RollaListener` (Android) gains methods your app can override to observe the SDK without polling — all with default no-op bodies, delivered for the engine's lifetime (they keep flowing after the SDK UI closes):

  | Event | iOS | Android |
  |-------|-----|---------|
  | Activity&nbsp;started | `rollaDidStartActivity` | `onActivityStarted` |
  | Activity&nbsp;completed | `rollaDidCompleteActivity` | `onActivityCompleted` |
  | Activity&nbsp;removed | `rollaDidRemoveActivity` | `onActivityRemoved` |
  | UI&nbsp;sync&nbsp;completed | `rollaDidCompleteUISync` | `onUiSyncCompleted` |
  | Headless&nbsp;sync&nbsp;completed | `rollaDidCompleteHealthDataSync` | `onSyncHealthDataCompleted` |
  | Band&nbsp;paired | `rollaDidPairBand` | `onBandPaired` |
  | Band&nbsp;unpaired | `rollaDidUnpairBand` | `onBandUnpaired` |
  | Band&nbsp;connected | `rollaDidConnectBand` | `onBandConnected` |
  | Band&nbsp;disconnected | `rollaDidDisconnectBand` | `onBandDisconnected` |
  | Primary&nbsp;source&nbsp;changed | `rollaDidChangePrimarySource` | `onPrimarySourceChanged` |
  | Goals&nbsp;changed | `rollaDidChangeGoals` | `onGoalsChanged` |
  | Profile&nbsp;updated | `rollaDidUpdateProfile` | `onProfileUpdated` |

  See the [Android](android/08-api-reference.md#host-events) / [iOS](ios/10-api-reference.md#host-events) Host Events sections for the payloads and delivery semantics.

- **[feature] Host-controlled SDK language (`language` on `RollaConfiguration`).** Typed by the new `RollaLanguage` enum; when set it is authoritative for the engine's lifetime — persisted in-SDK picks and the backend profile can't override it — and is written to the user's backend profile at startup so backend-generated content (goal labels, insights) matches the UI language. Unset keeps the profile-driven behavior. The SDK now ships eight languages: English, German, **Spanish (new)**, Croatian, Bosnian, **Serbian — Latin and Cyrillic (new)**, and Arabic. See the [Android](android/05-configuration.md#language) / [iOS](ios/05-configuration.md#language) configuration guides.

- **[feature] New Leaderboards module — and a `leaderboards` value in `RollaDisabledModule` to hide it.** Opt-in weekly/monthly rankings comparing users in your tenant on Health Score or Active Points, with join/leave controls. Enabled by default; pass `RollaDisabledModule.leaderboards` in `disabledModules` to hide it everywhere in the SDK UI. See the [Android](android/05-configuration.md#rolladisabledmodule) / [iOS](ios/05-configuration.md#rolladisabledmodule) configuration guides.

- **[feature] Hide selected data sources from the SDK UI (`disabledDataSources`).** A new `RollaConfiguration` parameter that hides specific connect options (band, Garmin, Oura, Apple Health, Health Connect) wherever the user picks a source. Deny-list semantics: omit it or pass an empty set to offer everything; already-connected sources stay visible for viewing/disconnecting; disabling every source keeps the Rolla Band as a floor, and when the band is the only source left the picker is skipped — onboarding goes straight to pairing. See the [Android](android/05-configuration.md#data-source-configuration) / [iOS](ios/05-configuration.md#data-source-configuration) configuration guides.

- **[breaking] `RollaBranding` reworked to hold exactly the options that affect the SDK.** Six fields, all optional: `hostAppName`, `primaryColor`, `themeMode` (renamed from `defaultThemeMode`, typed by the new `RollaThemeMode` enum), `headerLogoAsset`, `privacyUrl`, and `removeRollaBandReferences` (moved from `RollaConfiguration`, same semantics). A set field overrides the SDK default individually; an unset field keeps it — previously, passing any branding replaced all defaults at once. The removed options — `appName`, `secondaryColor`, `accentColor`, `brightness`, `defaultLocale`, `termsUrl` — had no effect on the SDK UI. See the [Android](android/05-configuration.md#custom-branding-optional) / [iOS](ios/05-configuration.md#custom-branding-optional) configuration guides.

- **[improvement] Skip the SDK's onboarding by setting the profile in advance.** Call `POST /api/setprofile` before first presenting the SDK: a profile carrying username, birthdate, gender, height, and weight skips the account-details onboarding entirely; a partial profile pre-fills the form. Weight is always required — the SDK uses it to calculate calories, even with the weight module disabled. See the new [Profile](sdk-auth-api/03-profile.md) guide.

- **[improvement] Split the combined permission screen into separate Bluetooth and Location pages.** Each permission now has its own page with contextual copy explaining why it is needed.

- **[fix] Bugs and stability fixes.** Various internal fixes and stability improvements.

- **[documentation] Updated and restructured the documentation for this release's many new features and breaking changes.** The *Branding & Modules* pages became the per-platform [Configuration](ios/05-configuration.md) guides ([Android](android/05-configuration.md)) covering every `RollaConfiguration` option, and the `RollaConfiguration` reference moved there from the API references.

### Android

- **[improvement] Brand-neutral notification channel names.** The two SDK-created notification channels end users see in system settings were renamed from "Rolla Warnings" and "Engagement" to "Important Alerts" and "Engagement Tips", so they read naturally under the host app's branding. A new [Notification Channels](android/03-permissions.md#notification-channels) section documents every channel the SDK creates.

### iOS

- **[breaking] `RollaDelegate` error method renamed: `rolla(_:didFailWithError:)` → `rollaDidFailWithError(_:error:)`.** A signature-only change aligning the one anonymous-form method with the rest of the `rollaDid…` delegate family — same parameters, same behavior: `func rollaDidFailWithError(_ rolla: Rolla, error: RollaError)`. See the [iOS API reference](ios/10-api-reference.md#rolladelegate-protocol).

## 0.1.11

### Both platforms

- **[breaking] Module configuration switched from an enable-list to an opt-out list (`disabledModules`).** The previous enable-list parameter — documented as `modules`, named `enabledModules` in the SDK — has been removed and replaced by `disabledModules`. Pass a set of `RollaDisabledModule` values to hide a module's entire UI, or omit it to keep everything enabled. `weight` and `bloodPressure` are the first two modules supported for disabling. Any integration that passed an enable-list must switch to `disabledModules`. See the [Android](android/05-configuration.md#module-configuration) and [iOS](ios/05-configuration.md#module-configuration) configuration guides and the [Android](android/05-configuration.md#rolladisabledmodule) / [iOS](ios/05-configuration.md#rolladisabledmodule) `RollaDisabledModule` values.

- **[feature] Added the `removeRollaBandReferences` flag to `RollaConfiguration`, default `true`.** When `true` the SDK UI uses generic "fitness device" wording; set it to `false` to show Rolla Band-specific references. See the [Android](android/05-configuration.md#rolla-band-references) and [iOS](ios/05-configuration.md#rolla-band-references) configuration guides.

- **[feature] Smartphone-only workout tracking.** Workouts can now be started and tracked without a paired wearable, using the phone's pedometer and motion sensors. This adds a new permission requirement on each platform — see the Android and iOS notes below.

- **[feature] Added an Activity History screen.** Users can open it from **View All Activities** at the bottom of the activities section on the SDK Home screen, and browse all past workouts in a monthly calendar view with summary stats and shareable card previews.

- **[feature] Added in-app usage events analytics.** The SDK records basic usage events within its UI (screen views and feature interactions) and reports them to the Rolla backend, queued locally and delivered across offline periods.

- **[feature] Manual activity logging.** Users can manually log a past workout — pick an activity type, set duration and intensity — and the SDK estimates calories from heart-rate samples where available, falling back to a metabolic-equivalents (MET) model otherwise.

- **[feature] New activity types: Spa and Calisthenics.** Calisthenics joins the Strength category and can be live-tracked or logged manually; a new Spa category (Sauna, Steam Room, Cold Plunge, Jacuzzi) is available from the manual activity logger only and does not appear in the live-tracking start list.

- **[improvement] Redesigned the Insights experience into a dedicated Insights tab.** Insights moved off the Home screen into its own tab in the SDK bottom navigation, with a daily scrollable feed, filters, full article views, and ratings. This is visible only to partners using the SDK's bottom navigation bar — partners with their own navigation will no longer see the Insights section.

- **[improvement] Redesigned the SDK bottom navigation bar.** The bottom navigation is now a floating pill with a blurred backdrop, an animated active-tab indicator, and a separated circular button for starting workouts; three primary tabs (Home, Insights, Profile). Partners not using the SDK's bottom navigation will only see the Plus button move from bottom-centre to bottom-right.

- **[improvement] Reduced the SDK payload size by 73 MB, removing unused bundled media assets and lowering your app's download size significantly.**

- **[fix] Apple Health and Health Connect now sync as a secondary source.** Workouts, weight, and blood pressure from a secondary Apple Health / Health Connect connection are now uploaded on each Home resume; previously they stopped syncing when another source was primary. Heart rate, HRV, steps, and sleep remain owned by the primary source.

### Android

- **[breaking] Smartphone-only workouts require `ACTIVITY_RECOGNITION` (API 29+).** The SDK's bundled manifest already declares `android.permission.ACTIVITY_RECOGNITION` to read the phone's step counter, so the manifest merger adds it for you — or you can declare it yourself. Make sure your Play Console listing covers the activity-recognition rationale. See [Smartphone-Only Workouts](android/03-permissions.md#smartphone-only-workouts-activity_recognition) and the updated [Permissions Rationale](android/03-permissions.md#permissions-rationale).

### iOS

- **[breaking] `NSMotionUsageDescription` now required in the host app's `Info.plist`.** Smartphone-only workouts use `CMPedometer`, and iOS hard-terminates any app that starts it without an `NSMotionUsageDescription` string declared. Add the key with a user-facing rationale or smartphone-only workouts will crash the app on first start. See [Motion & Fitness](ios/03-permissions-and-entitlements.md#motion--fitness-required-for-smartphone-only-workouts).

- **[improvement] Live Workout widget honors phone-only mode.** `LiveWorkoutAttributes.ContentState` gained an `isPhoneOnly` flag (defaulted to `false`) so the Dynamic Island and Lock Screen views can hide band-specific elements when a workout is tracked from the phone alone. If you copied an older data contract into your widget, add the field to match the current SDK. See [Live Activities](ios/09-live-activities.md#step-3-widget-extension-files).

---

## 0.1.10

### Both platforms

- **[feature] Added the `showSettingsButton` boolean config on `RollaConfiguration`.** Renders a Settings button on the Home screen that opens a sheet with Data Sources and Goals shortcuts. Defaults to `true` since most partners need it automatically. See the [Android](android/05-configuration.md#rollaconfiguration) and [iOS](ios/05-configuration.md#rollaconfiguration) configuration guides.

- **[improvement] Improved the GPS tracking to be more accurate on iOS and Android.** The location pipeline has been refactored on both platforms to hold steady when you're standing still, filter out GPS zig-zags, and recover cleanly when you start moving again. Additionally, the in-app map views got some general UX improvements and polishing.

- **[documentation] Added a permissions rationale matrix to the iOS and Android permissions docs.** Each permission is grouped by capability (Location, Bluetooth, Health Connect / Apple Health, etc.) and carries a required/optional status plus a partner-ready rationale suitable for App Store and Play Console submissions. See [Android permissions rationale](android/03-permissions.md#permissions-rationale) and [iOS permissions rationale](ios/03-permissions-and-entitlements.md#permissions-rationale).

### Android

- **[breaking] `minSdk` raised from 24 to 26.** Required by the bundled Health Connect plugin's manifest.

- **[breaking] Host-app Kotlin floor raised to 2.2.0.** Required by the bundled `health` plugin's transitive `kotlin-stdlib-jdk7:2.2.10`. Kotlin ≥ 2.1.0 should work as well because of the [version tolerance](https://kotlinlang.org/docs/metadata-jvm.html#maven) rule, but 2.2.0 is still the recommended minimum.

- **[feature] Google Health Connect support.** Android health data can now be synced and tracked from Health Connect. For more information about permissions, please see [Health Connect](android/03-permissions.md#health-connect-android).

- **[improvement] Build JDK floor lowered from 21 to 17.** AAR is now compiled with Java 17 (class file major version 61).

### iOS

- **[improvement] Simulator support added (Debug configuration).** `0.1.10` runs on iPhone simulators under the Debug configuration, in addition to the existing Release-on-device support. Hardware-backed features (Bluetooth, etc.) still only work on physical devices. See the [iOS Quick Start](ios/00-quick-start.md).

---

## 0.1.9 — First stable release

`0.1.9` is the first stable release of the Rolla SDK. Per-change entries begin at `0.1.10`.
