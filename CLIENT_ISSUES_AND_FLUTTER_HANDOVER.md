# Project Handover: Client Meeting Issues & Flutter Technical Breakdown

**Meeting Recording:** `Screen Recording 2026-11-01 155756.mp4` (35m 55s)  
**Target Mobile Repository:** `time_verse/` (Flutter / Dart / Provider / GoRouter / Dio / `alarm`)  
**Scope:** Documents all issues reported by the client (**Radu**) during the meeting, a file-by-file technical root-cause breakdown for the Flutter mobile application, and a high-level checklist of backend-dependent behaviors to verify against the live backend (no local `backend-1/` patches included, as the live backend differs from the local copy).

---

## Part 1: Problems Reported by the Client in the Meeting

| # | Timestamp | Screen / Feature | Problem Reported by Client (Radu) | Expected Behavior / Client Requirement |
| :- | :--- | :--- | :--- | :--- |
| **1** | `00:00 – 00:30` | **App Connectivity & Session** | When switching off mobile data/internet and re-opening the app, the UI does not load properly ("feels like it's disconnecting from the server") and no events are shown until the user manually logs out and logs back in. | The app must recover seamlessly when internet returns and restore/refresh the user's session and events without requiring a manual logout/login. |
| **2** | `00:18 – 00:26` | **Google Sign-In** | Signing in with Google displays the *"Google hasn't verified this app"* warning before requesting Google Calendar permissions. | Complete OAuth verification in Google Cloud Console so Google Sign-In + Calendar authorization proceeds cleanly. |
| **3** | `00:31 – 01:20` | **Profile Screen (Google Users)** | 1. When logged in with Google, the user's Google profile photo does not appear.<br>2. When picking a photo from the gallery and tapping **Update**, the app blocks the update with a message (`"Google profile photo comes from Google."` / `"Google profile cannot be updated from here"`). | Remove the restriction so Google Sign-In users can upload/change their profile picture and update their profile in the app. |
| **4** | `01:20 – 01:45` | **User Registration (OTP Flow)** | New users can currently create an account without verifying their email address. | Require email OTP verification during registration before completing onboarding. |
| **5** | `02:50 – 03:29` | **Share Quote Screen (Spelling)** | The screen header and card branding had spelling typos (`"Share Qoute"` / `"Inspired by InfiniQoute"`). | Ensure all occurrences are spelled **`Share Quote`** and **`Inspired by InfiniQuote`**. |
| **6** | `03:30 – 05:15` | **Share Quote Screen (Time Format)** | Under the event title on the quote card, the time showed seconds and only the start time (`Today • 09:16:00`). | 1. Omit seconds (`HH:mm` only).<br>2. Show both start and end time (e.g., `Today • 09:16 - 10:16`) so the event time range/duration is visible. |
| **7** | `02:14` & `05:42 – 06:00` | **Add Event (Date Picker Default)** | Opening the Date Picker in **Add Event** defaulted to `Wed, November 4` instead of today (`Sun, November 1`). | Default **Add Event** to today's date when no specific date was selected beforehand. |
| **8** | `06:41 – 07:45` & `12:00 – 12:20` | **Alarm Ringing & Snooze Vibration** | When the event alarm rings and the user presses **Snooze**, the audio stops, **but the phone continues vibrating non-stop** even after leaving the app. Only force-closing the app from Android Recents stops the vibration. | Pressing **Snooze** or **Stop** must immediately cancel both audio playback and all device vibration. |
| **9** | `12:18 – 12:32`, `25:45 – 26:12`, `33:25 – 34:00` | **Alarm Notification & App Crash/Freeze** | 1. Sometimes the top notification banner does not show a `STOP` button.<br>2. When an alarm triggers while using another screen (or returning to the app), dismissing/snoozing causes the app to freeze on the splash screen or crash (`"Now it crashed, it doesn't let me go back in"`). | Notification must provide a reliable `STOP` action, and dismissing/snoozing an alarm must never corrupt navigation or crash/freeze the app. |
| **10** | `08:39 – 10:00` & `22:05 – 22:36` | **Home Screen Horizontal Date Strip** | Tapping different days (`Sun 1`, `Mon 2`, `Tue 3`, `Wed 4`) on the Home screen horizontal calendar shows mismatched events:<br>- On `Sun 1`, only 1 event showed when 2 were created.<br>- Tapping `Mon 2` and `Wed 4` still showed Sunday's event (`Wash hands`), while `Tue 3` showed nothing.<br>- For a repeating daily event (`22:05`), `My Calendar` showed it every day, but tapping `Tue 3`–`Sat 7` on the Home screen showed `"No Event yet"`. | Selecting any date on the Home screen horizontal strip must accurately display all single and recurring events occurring on that exact date. |
| **11** | `10:04 – 10:29` | **My Calendar (Past Events Missing)** | Navigating to past dates or previous months (e.g., October) in **My Calendar** shows no events at all ("none of the past events are shown anymore, as if deleted"). | **My Calendar** must behave like a normal calendar where users can tap any past date (e.g., Oct 22) and view their previous events. |
| **12** | `10:30 – 11:38` & `12:50 – 13:32` | **Google Calendar 2-Way Sync & Timezone** | 1. Events created directly in Google Calendar (`"Test for InfiniQuote"`, `10:00 – 11:00`) did not sync/appear in the app.<br>2. Events pushed from the app to Google Calendar appeared with `(GMT+00:00) Coordinated Universal Time` or landed on the wrong day (Wednesday Nov 4 instead of Sunday Nov 1). | 1. Events created in Google Calendar must appear in the app.<br>2. Events synced to Google Calendar must preserve the user's local date and timezone. |
| **13** | `14:00 – 14:27` | **Edit Event (Date Not Updating)** | When editing an event (`"Wash hands"`) to move it to another date (Nov 2 or Nov 5), selecting the new date in the calendar modal does not update the Date field—it snaps back to `November 1, 2026`. | Selecting a new date in **Edit Event** must update the Date field and reschedule the event when saved. |
| **14** | `14:55 – 16:35` | **Duplicate Events (`Category` vs `Google Sync`)** | After editing `"Wash hands"`, the Home screen showed **two** `"Wash hands"` cards on the same day: one tagged `Education` and one tagged `Google Sync`. | Deduplicate events so the same event never appears twice on Home/Calendar, and avoid showing a redundant `Google Sync` duplicate card. |
| **15** | `16:15 – 17:48`, `19:55 – 22:05`, `29:40 – 30:12` | **Repeat / Custom Recurrence Bugs** | 1. Editing `"Wash hands"` caused it to repeat on **every single day of every month** (Nov, Dec, Jan–May 2027) in both the app and Google Calendar (and created 4 copies on Sunday).<br>2. Setting **Custom Recurrence** (`Repeat every 1 day`, **Ends On: `Sat, Nov 7`**) highlighted **every day of the entire month** in `My Calendar` instead of stopping on Nov 7.<br>3. Creating `"Meditation"` with Custom Recurrence (`Repeat every 1 day`, **Ends On: `Nov 10`**) only showed on Nov 1 and failed to appear on Nov 2–10.<br>4. Client requested bounded repeat shortcuts (e.g., *"Every day for 1 week"*, *"Every week for 1 month"*). | Fix recurrence rule mapping and end-date/occurrence enforcement across Add Event, Edit Event, Home, My Calendar, and Google Calendar sync, and add bounded repeat shortcuts. |
| **16** | `17:55 – 19:20` & `29:14 – 29:23` | **Delete Event Freezes App (30s+)** | Deleting an event in `My Calendar` shows `"Deleting... 1s ... 29s"` and freezes the entire app until force-closed. | Deleting an event should finish in ~1–2 seconds without blocking the UI. |
| **17** | `23:45 – 28:58` | **Home Screen Sorting & Past Events Collapse** | 1. An `Evening` event (`19:00 – 20:00`) appeared **above** a `Morning` event (`09:38 – 09:38`) because the evening event was created first.<br>2. Client requested that once morning events have passed (e.g., at 12:00 PM), past events should be hidden/collapsed on the Home screen so current and upcoming events appear first (with a `See all` / `See more` option when a day has many events). | 1. Sort `Today's Schedule` chronologically (`Morning` → `Afternoon` → `Evening`).<br>2. Collapse/hide past events on Home so current & upcoming events stay at the top. |
| **18** | `34:07 – 35:12` | **AI Quote Generator (Same-Title Duplicates)** | Creating two events with the same title (`"Meditation"`) at different times (`09:50 – 10:50` and `11:50 – 11:50`) generated the **exact same quote** for both events (and on every recurring day). | Events with the same title should still receive fresh, distinct AI quotes. |

---

## Part 2: Detailed Flutter Side Technical Breakdown (`time_verse/`)

### 1. Edit Event Date Resets on Rebuild & State Leaks Across Edits (Client Issues #13 & #15)
* **Files:**
  * `time_verse/lib/features/edit_event/view/edit_event_view.dart` (lines 21–39, 169–182)
  * `time_verse/lib/features/edit_event/controller/edit_event_controller.dart` (lines 43–111, 213–226)
  * `time_verse/lib/features/edit_event/repository/edit_event_repo.dart` (lines 94–138)
* **Root Causes in Current Code:**
  1. `EditEventPage` is a `StatelessWidget` that runs `editEventController.initEditPage(eventId)` inside `WidgetsBinding.instance.addPostFrameCallback` on **every `build()`** (lines 31–39). Whenever `CustomDatePickerDialog` closes or the keyboard opens/closes, `EditEventPage` rebuilds and `initEditPage()` re-fetches the original event from the API, overwriting `dateController.text`, `titleController.text`, and time controllers back to the original values.
  2. `CustomDatePickerDialog` in `edit_event_view.dart` (line 173) passes `Provider.of<CalendarController>(context, listen: false).selectedDay ?? DateTime.now()` as `initialDate` instead of the parsed date from `editEventController.dateController.text`.
  3. In `EditEventController.initEditPage()` (lines 97, 99, 103), `selectedCategory`, `selectedRepeat`, and `selectedReminder` are assigned with `??=` instead of `=`. If a previous edit selected a repeat rule (e.g., `'Every 1 day'`), editing a subsequent non-repeating event retains the old `selectedRepeat` value in provider state!
  4. `EditEventController` lacks `'Custom...'` in `repeatOptions` (lines 43–49) and maps repeats via `_mapRepeatToApi` (lines 63–77) to `'daily'`/`'weekly'`/`'monthly'`/`'yearly'`, whereas `AddEventController` sends `'1 day'`/`'1 week'`/`'1 month'`/`'1 year'`/`'custom'`.
  5. Note on API endpoint: `EditEventRepository.updateEvent` (line 106) currently sends `PATCH ${baseUrl}api/v1/event/create/?id=$id`. Verify with the live backend team whether updates should target `/api/v1/event/create/?id=$id` or `/api/v1/event/$id/`.
* **Required Flutter Changes:**
  * Convert `EditEventPage` to a `StatefulWidget` and invoke `initEditPage(widget.eventId)` once inside `initState()`.
  * Parse `editEventController.dateController.text` to populate `CustomDatePickerDialog.initialDate`.
  * Reset and assign `selectedCategory`, `selectedRepeat`, and `selectedReminder` directly (`=`) inside `initEditPage()`.
  * Align `EditEventController` repeat options and custom recurrence support with `AddEventController`.

---

### 2. Deleting an Event Freezes the UI for ~30 Seconds (Client Issue #16)
* **Files:**
  * `time_verse/lib/config/services/alerm_service.dart` (`stopAlarmForEvent`, lines 321–341)
  * `time_verse/lib/config/services/alerm_notification_service.dart` (`cancelNotificationsForEvent`, lines 227–238)
  * `time_verse/lib/features/calender/controller/calender_controller.dart` (`deleteEvent`, `removeEventFromList`, `runWithLoaderAndTimer`, lines 80–185)
  * `time_verse/lib/features/all_events/controller/all_events.dart` (`deleteEvent`, `runWithLoaderAndTimer`, lines 99–172)
  * `time_verse/lib/features/all_events/repository/all_event_repository.dart` (`deleteEvent`, lines 87–138)
* **Root Causes in Current Code:**
  1. On deletion, `EventAlarmService.cancelReminders(eventId)` (and `AllEventsController.deleteEvent()`) calls both `AlarmHelper.stopAlarmForEvent(eventId)` and `NotificationService.cancelNotificationsForEvent(eventId)`.
  2. `AlarmHelper.stopAlarmForEvent()` executes `for (int i = 0; i < 50; i++)` with sequential `await stopAlarm(alarmId)` calls, followed by `await Alarm.getAlarms()`.
  3. `NotificationService.cancelNotificationsForEvent()` executes `for (int i = 0; i < 50; i++)` with **two** sequential `await _notifications.cancel(...)` calls per iteration (100 sequential platform-channel awaits).
  4. Executing 150+ sequential platform channel calls inside the blocking `runWithLoaderAndTimer` dialog causes the `"Deleting... 1s ... 29s"` UI freeze.
  5. Additionally, `CalendarController.deleteEvent()` (line 103) omits `&date=...` when `deleteType == 'single'` (unlike `AllEventRepository.deleteEvent()` on lines 116–121) and does not refresh `HomeController` after deletion.
* **Required Flutter Changes:**
  * In `AlarmHelper.stopAlarmForEvent(eventId)`, fetch `await Alarm.getAlarms()` once, match active alarms belonging to `eventId` (via `alarm.payload == eventId.toString()` or computed occurrence IDs), and stop only matching alarms in parallel via `Future.wait`.
  * In `NotificationService.cancelNotificationsForEvent(eventId)`, query `_notifications.pendingNotificationRequests()` once and cancel only matching IDs via `Future.wait` (or run cancellations concurrently instead of sequentially).
  * Unify `CalendarController.deleteEvent()` to use `AllEventRepository.deleteEvent()` (passing `dateStr` for single-occurrence deletes) and trigger `HomeController.loadHomeScreenData()` on success.

---

### 3. Alarm Vibration Stuck After Snooze & Navigation Freeze/Crash (Client Issues #8 & #9)
* **Files:**
  * `time_verse/lib/core/components/alarm.dart` (`_snooze`, `_stop`, `_closeScreen`, lines 75–204)
  * `time_verse/lib/config/services/alerm_service.dart` (`_killAllActiveRingingHardware`, `snoozeAlarm`, `listenToAlarmRingtone`, lines 344–421)
  * `time_verse/lib/config/services/alerm_notification_service.dart` (`scheduleNotification`, lines 129–216)
* **Root Causes in Current Code:**
  1. **Continuous vibration after Snooze:** In `AlarmHelper.snoozeAlarm()` (lines 379–406), `_killAllActiveRingingHardware(settings.id)` stops `primaryAlarmId` and checks `Alarm.isRinging(alarm.id)` on other alarms before immediately calling `Alarm.set()` for the snooze time. If the Android `alarm` plugin or native `Vibrator` service has not fully released vibration (or if a duplicate alarm ID / fallback notification is concurrently active), hardware vibration continues indefinitely in the background.
  2. **Navigation freeze / splash screen lock:** `AlarmHelper.listenToAlarmRingtone(BuildContext context)` (lines 414–421) calls `context.push('/alarm', extra: alarmSettings)` using a widget `BuildContext`, while `_closeScreen()` in `alarm.dart` (lines 182–190) calls `Navigator.of(context, rootNavigator: true).pop()` or `appRouter.go('/home')`. If a modal dialog or secondary route is open when the alarm rings, popping `rootNavigator` or calling `go('/home')` can clash with `GoRouter` / splash routing and freeze the app.
  3. **Missing `STOP` button on fallback notifications:** `AlarmSettings` sets `stopButton: 'STOP'` (line 217 of `alerm_service.dart`), whereas `NotificationService.scheduleNotification()` (lines 172–210 of `alerm_notification_service.dart`) does not register any `AndroidNotificationAction` buttons on fallback reminder notifications.
* **Required Flutter Changes:**
  * Use `appRouter.push('/alarm', extra: alarmSettings)` directly inside `listenToAlarmRingtone` (without relying on a captured widget `BuildContext`), and close the ring screen consistently via `appRouter.pop()` when `appRouter.canPop()` is true, otherwise `appRouter.go('/home')`.
  * Ensure `_snooze()` and `_stop()` await `Alarm.stopAll()` / `_killAllActiveRingingHardware()` and native `cancelVibration` + `stopRingtone` **and** cancel any ringing/pending `flutter_local_notifications` before rescheduling a snoozed alarm. Inspect `android/app/src/main/kotlin/.../MainActivity.kt` to verify `cancelVibration` cancels any repeating Android `Vibrator` / `VibrationEffect` regardless of which component started it.
  * Add a `STOP` action button (`AndroidNotificationAction`) to `NotificationService.scheduleNotification()` and handle it in `onDidReceiveNotificationResponse`.

---

### 4. Profile Photo Update Blocked for Google Sign-In Users (Client Issue #3)
* **Files:**
  * `time_verse/lib/features/settings/profile/controller/profile_controller.dart` (lines 89–98)
  * `time_verse/lib/config/services/google_service.dart` (lines 99–106)
* **Root Causes in Current Code:**
  * `ProfileController.updateProfile()` explicitly aborts for Google login accounts:
    ```dart
    final isGoogleLogin = await AppPrefs.isGoogleLogin();
    if (isGoogleLogin) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(
          content: Text("Google profile cannot be updated from here"),
        ),
      );
      return;
    }
    ```
* **Required Flutter Changes:**
  * Remove the `if (isGoogleLogin)` guard in `ProfileController.updateProfile()` so Google-authenticated users can pick a profile image (`pickedImage`), update their name, and update their birth date via `_userService.updateUserProfile()`.
  * Ensure `ProfileController.loadUserProfile()` properly falls back to the Google `photoUrl` saved in `UserSession().profileImageUrl` / `AppPrefs` when the backend `profile_picture` is empty, and prioritizes the custom uploaded image once set.

---

### 5. "Share Quote" Screen Typo & Missing End Time (Client Issues #5 & #6)
* **File:** `time_verse/lib/features/all_events/view/event_details.dart` (lines 83–95, line 103, line 214)
* **Root Causes in Current Code:**
  1. Line 214 still contains the typo `'Inspired by InfiniQoute'` (though line 103 header is now `'Share Quote'`).
  2. Lines 83–95 only format `eventDetail.startTime` (`_formatTimeWithoutSeconds(eventDetail.startTime)`) and omit `eventDetail.endTime`, so the card displays `Today • 09:16` instead of `Today • 09:16 - 10:16`.
* **Required Flutter Changes:**
  * Fix `'Inspired by InfiniQoute'` → `'Inspired by InfiniQuote'` on line 214.
  * Format both `startTime` and `endTime` with `_formatTimeWithoutSeconds()` and combine them as `'$startNoSec - $endNoSec'` when both are present.

---

### 6. Home Screen Date Strip Mismatch, Chronological Order & Duplicate Cards (Client Issues #10, #14, #17)
* **Files:**
  * `time_verse/lib/features/home/repository/event_repository.dart` (`fetchTodaysEvents`, lines 24–53)
  * `time_verse/lib/features/home/controller/home_controller.dart` (`loadHomeScreenData`, `_fetchGoogleCalendarEventsForHome`, lines 154–259)
  * `time_verse/lib/features/home/view/home_view.dart` (lines 690–875, 1300–1424)
* **Root Causes in Current Code:**
  1. **Home date strip shows wrong day's events:** `EventRepository.fetchTodaysEvents()` calls `GET api/v1/event/?date=YYYY-MM-DD` and only checks `event.user.toString() == userId.toString()`. It does **not** filter by date or expand recurring events client-side (unlike `CalendarSyncService.fetchBackendEvents()`), so if the API returns events from multiple dates or unexpanded parent recurring events, the Home horizontal calendar strip shows wrong/missing events for `Mon 2`, `Tue 3`, `Wed 4`, etc.
  2. **Duplicate cards (`Category` vs `Google Calendar`):** `HomeController.loadHomeScreenData()` merges `backendEvents` and `_fetchGoogleCalendarEventsForHome()` separately from `CalendarSyncService`. When backend timestamps/timezones or `googleCalendarEventId` values don't match `gEvent.location`, deduplication fails and two cards render for the same event.
  3. **Home schedule event limit:** While `HomeView._parseAndSortScheduleItems()` (lines 1300–1359) now sorts chronologically and collapses past events (`_buildApplePastEventsStack`), verify the `"See more"` / max visible events behavior on the Home card as discussed with the client (`25:20 – 28:58`).
* **Required Flutter Changes:**
  * Route `HomeController.loadHomeScreenData()` through `CalendarSyncService().fetchCombinedEvents(targetDate)` (or share the exact same date-matching, recurrence expansion, and Google Calendar deduplication pipeline) so Home and My Calendar never diverge.
  * Ensure Google Calendar event times are converted to local time (`DateTime.tryParse(isoString)?.toLocal()`) before normalizing and deduplicating against backend events.

---

### 7. "My Calendar" Grid, Past Events & Custom Recurrence Expansion (Client Issues #11 & #15)
* **Files:**
  * `time_verse/lib/features/calender/widget/custom_calender_widget.dart` (`eventLoader`, `markerBuilder`, lines 39–93)
  * `time_verse/lib/features/calender/controller/calender_controller.dart` (`fetchUpcomingEvents`, lines 69–78)
  * `time_verse/lib/features/calender/services/calender_sync_service.dart` (`isEventOccurringOnDate`, lines 23–106)
  * `time_verse/lib/features/calender/view/calender_view.dart` (line 193)
* **Root Causes in Current Code:**
  1. In `FancyCalendarView.eventLoader` (line 42 of `custom_calender_widget.dart`), the event start date is parsed from:
     ```dart
     final rawDateStr = event.createdAt.isNotEmpty ? event.createdAt : event.date;
     ```
     Using `createdAt` instead of `event.date` places events on the day they were created rather than their scheduled date.
  2. `FancyCalendarView.eventLoader` (lines 58–76) completely ignores `event.customRepeat` (`end_date`, `end_count`, `repeat_days`, `repeat_every`, `repeat_unit`) and ignores `'daily'` / `'custom'` values.
  3. `markerBuilder` (lines 91–93) returns `const SizedBox.shrink()`, so days with events are not visually marked on the month grid.
  4. `CalendarSyncService.isEventOccurringOnDate()` (lines 48–81) checks `ends == 'on'` (`end_date`), **but does not check `ends == 'after'` (`end_count` / `occurrences`)**.
  5. `CalendarController.fetchUpcomingEvents()` only loads `_events` for the single `selectedDay`, so the month grid cannot highlight other days in the visible month (including past months like October), and `CalenderView` (line 193) hardcodes the section label `'Upcoming Events'` even when inspecting past dates.
* **Required Flutter Changes:**
  * Replace the duplicate recurrence logic in `FancyCalendarView.eventLoader` with `CalendarSyncService().isEventOccurringOnDate(event, day, null)`, using `event.date` (not `createdAt`).
  * Add `ends == 'after'` (`end_count` / `occurrences`) support in `CalendarSyncService.isEventOccurringOnDate()`.
  * Cache monthly/all user events in `CalendarController` so `TableCalendar` shows markers for all days with events (past, present, and future), and update the list header in `CalenderView` dynamically for past dates (e.g., `'Events on <Date>'`).

---

### 8. Add Event Date Default & Repeat Presets (Client Issues #7 & #15)
* **Files:**
  * `time_verse/lib/features/calender/view/add_event.dart` (lines 23–39, 174–187)
  * `time_verse/lib/features/calender/controller/add_event_controller.dart` (lines 38–53)
  * `time_verse/lib/features/calender/widget/custom_repeate_widget.dart` (lines 11–355)
* **Root Causes in Current Code:**
  1. `AddEventPage` is a `StatelessWidget` that invokes `addEventController.fetchCategories()` inside `addPostFrameCallback` on every `build()`.
  2. When opened without `?selectedDate=...`, `addEventController.dateController.text` starts empty, and tapping the Date field initializes `CustomDatePickerDialog` from `CalendarController.selectedDay ?? DateTime.now()`—meaning a previously selected date in `My Calendar` (e.g., Nov 4) overrides today's date.
  3. Repeat options only include unbounded presets (`Every 1 day`, `Every 1 week`, `Every 1 month`, `Every 1 year`) plus `Custom...`. The client specifically asked for bounded shortcuts (e.g., *"Every day for 1 week"*, *"Every week for 1 month"*) so selecting daily repeat doesn't populate every day indefinitely.
* **Required Flutter Changes:**
  * Convert `AddEventPage` to a `StatefulWidget`, fetch categories once in `initState()`, and default `dateController.text` to today (`DateTime.now()`) when no `selectedDate` parameter is supplied.
  * Initialize `CustomDatePickerDialog` from `addEventController.dateController.text` (falling back to `DateTime.now()`).
  * Add client-requested bounded repeat presets (mapping cleanly to `custom_repeat` payloads with `ends: "on"` / `end_date` or `ends: "after"` / `end_count`).

---

### 9. Offline-to-Online Recovery & Signup OTP Routing (Client Issues #1 & #4)
* **Files:**
  * `time_verse/lib/config/services/offline_service.dart` (lines 17–25)
  * `time_verse/lib/core/network/auth_interceptor.dart` (lines 54–121)
  * `time_verse/lib/features/auth/signup/controller/signup_controller.dart` (lines 158–196)
* **Root Causes in Current Code:**
  1. `OfflineSyncService.initListener()` flushes the offline creation queue when connectivity returns, but does **not** notify `HomeController`, `ProfileController`, or `CalendarController` to re-fetch fresh data—leaving the UI empty/stale until a manual refresh or re-login. Furthermore, `HomeController.todaysEvents` is not cached locally for offline viewing.
  2. `SignupController.signupAndAutoLogin()` (lines 158–196) logs the newly registered user directly into the app without routing through `OtpView` for email verification.
* **Required Flutter Changes:**
  * Add a local cache (e.g., `SharedPreferences`) for `HomeController.todaysEvents` and `CalendarController` events so the schedule remains visible offline, and automatically trigger a data refresh when `Connectivity().onConnectivityChanged` detects reconnection.
  * Update the signup flow to navigate to `OtpView` for email verification (once aligned with the live backend registration contract).

---

## Part 3: Live Backend Behavior Checklist (For Backend Coordination)

Since the live backend differs from the local `backend-1/` snapshot, verify the following behaviors with the backend team rather than patching local `backend-1/` files:

1. **Email OTP Verification on Signup (Issue #4):** Confirm whether `/api/v1/register/` sends an email verification OTP and requires `/api/v1/verify-otp/` (plus `/api/v1/resend-otp/`) before login/activation.
2. **Profile Image & Profile Update for Google Users (Issue #3):** Confirm `PUT/PATCH /api/v1/profile/` permits multipart `profile_picture` uploads and name/birth-date updates for accounts created via Google Sign-In.
3. **Date Filtering & Past Events on `GET /api/v1/event/` (Issues #10 & #11):** Confirm `GET /api/v1/event/?date=YYYY-MM-DD` returns only the authenticated user's events (including past dates like October and expanded recurring occurrences) for that specific date.
4. **Recurrence Persistence & End-Date Enforcement (Issue #15):** Confirm create/update endpoints persist `repeat` and `custom_repeat` (`ends`, `end_date`, `end_count`, `repeat_days`) and stop generating occurrences past the end date/count.
5. **Fast Update & Delete Endpoints (Issues #13 & #16):** Confirm the exact update URL/method and ensure event deletion responds quickly (offloading Google Calendar deletes asynchronously if needed).
6. **Google Calendar 2-Way Sync & Timezone Accuracy (Issues #12 & #14):** Confirm events synced to Google Calendar use the client's `X-Timezone` (not hardcoded `UTC`) and return `google_calendar_event_id` so the Flutter app can deduplicate events cleanly.
7. **Unique AI Quotes for Same-Title Events (Issue #18):** Confirm the AI quote generator produces distinct quotes when multiple events share the same title (e.g., `"Meditation"` at different times of day).
