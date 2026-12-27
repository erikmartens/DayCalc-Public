<!--
Generated from DayCalc app legal JSON.
Do not edit manually.
Version: 1.11
Last updated: 2026-12-26
-->

# Privacy Policy

---

🌍 **This Document is available in other Languages:**

🇺🇸 English | [🇩🇪 Deutsch](legal/de-DE/privacy-policy.de.md)

---



**Version:** 1.11

**Last updated:** 2026-12-26

## 1. Overview

DayCalc respects your privacy. The App provides calendar, reminder, date calculation, location and World Clock features and processes your app-specific data primarily on your device.

## 2. Accounts, Tracking, and Advertising

DayCalc does not require a user account. The App does not sell personal data, use advertising identifiers, or create advertising or tracking profiles.

## 2a. DayCalc Pro purchases

DayCalc Pro is optional. You use your Apple Account for purchases. When you open the purchase screen, DayCalc asks the App Store for available offers and prices. Apple handles billing. DayCalc does not receive your payment card details or Apple Account password. Apple describes how it processes account, purchase and payment information in [App Store & Privacy](https://www.apple.com/legal/privacy/data/en/app-store/).

DayCalc uses Apple’s StoreKit to check which purchases give you access to Pro. On your device, the App checks verified transaction information such as the product, subscription status and any revocation. It checks again when you open or return to the App, when Apple reports a change and when you buy or restore purchases. Restoring purchases asks Apple to sync your purchase information and may require you to sign in.

DayCalc keeps the current access status in memory while the App runs. DayCalc does not maintain its own purchase history or send transaction records to a DayCalc server. DayCalc’s optional iCloud sync excludes purchases. Deleting the App leaves your App Store purchase history and any active subscription in place.

## 3. Local Data Storage

DayCalc may store the following information locally on your device:

- local calendars, reminder lists, events and reminders, including names, colors, titles, notes, dates, time zones, URLs, locations, recurrence, alert choices, completion history and competing versions
- supported Deadline archives from version 2.3.7 until their automatic conversion to local reminders is verified, plus migration completion and recovery records
- transfer progress and verification evidence, including source/destination identities, revisions and keyed content fingerprints
- recent date-calculation results
- calendar visibility, appearance, language, and other app preferences
- technical state needed for the app installation and the one-time migration of existing DayCalc data

If access to a calendar or reminder list becomes unavailable while you are editing, you can choose to save a recovery draft on your device. The draft may contain the values you entered and the original values needed to check for conflicting edits, such as titles, notes, dates, list or calendar identifiers, URLs and locations. Opening a draft does not automatically save it to Calendar or Reminders. You can delete a draft; after a confirmed successful submission, DayCalc attempts to remove it and may retain it for cleanup if removal fails. Drafts with an unresolved save outcome remain on the device without automatically repeating the save. These drafts are not a copy of your Calendar or Reminders database and are not uploaded to a DayCalc server.

The App and its widgets share local organizer data on this device. Notification queues, transfer recovery, app preferences and synchronization consent remain device-local. This app data is not uploaded to a DayCalc server for the App to operate. Optional iCloud synchronization is described below.

## 4. Calendar and Reminders Access

If you grant calendar access, DayCalc reads the calendar, event, and calendar-metadata values needed by the selected features and writes the changes you confirm through Apple's EventKit framework. Connected calendar data remains in the iOS-managed calendar store; DayCalc does not copy the entire calendar store into its own persistent database.

If you grant Reminders access, DayCalc reads and writes your reminders through EventKit: the list, title, notes, URL, location, start and due dates, priority, completion state, alarms, and repeat rules of the reminders you view or edit in DayCalc. iOS grants Reminders access only as full access. DayCalc uses it solely to show, create, complete, edit, and delete reminders when you do so in the App. Connected reminders remain in the iOS-managed Reminders store; DayCalc does not copy the Reminders store into its own persistent database. The recovery drafts described above may retain individual edited values and their original baselines locally.

When you search for a calendar event or reminder location in DayCalc, DayCalc sends the search text you enter to Apple's Maps service through MapKit to retrieve matching places and addresses. DayCalc does not request your device's current location for this search. When you save, the selected place can be written to the event or reminder through EventKit, including an arriving or leaving condition for a reminder if you choose one. Apple processes the search request under its privacy terms.

DayCalc does not inspect Calendar or Reminders content for analytics, diagnostics, product decisions, or support, and does not transmit existing Calendar or Reminders content for those purposes. The user-initiated address search described above sends the search text you enter to Apple Maps. Map previews for event and reminder locations also use Apple Maps to display the relevant area; they do not request your device's current location.

Local calendars and reminders work without either EventKit permission. When you expressly copy or move an event or reminder between a connected account and the local account, DayCalc transfers the reviewed supported values between those accounts. A copy imported into the local account becomes app-owned content and can participate in optional iCloud synchronization. Transfers that require verified copies retain the originals until a separate deletion confirmation. CSV export creates a temporary file containing the selected or all-readable content for the destination you choose in the system share sheet; cancellation does not change the source items, and DayCalc removes its temporary file afterwards. Calendar and Reminders accounts and their synchronized services are managed by Apple or the relevant account provider and are subject to their privacy terms. You can change calendar and Reminders permission at any time in iOS Settings.

## 4a. My Location and Apple Maps

My Location lets you set a place for local weather. You can use Device GPS, choose a fixed address or map pin, or select None. While the app is in the foreground, DayCalc sends the coordinates of the selected location to Apple through [WeatherKit](https://developer.apple.com/weatherkit/) to request current conditions and a forecast. The weather request does not include your address, calendar events or reminders. DayCalc keeps the most recent successful result and its coordinates in memory until a new result replaces them or the app process ends. This lets DayCalc reuse the result when you move a short distance. Choosing None stops these requests and hides local weather.

For weather, DayCalc asks for location access only when you tap the activation button on Today or choose to use GPS in the location picker. You can dismiss the Today prompt and decide later in Settings.

With your permission, DayCalc uses the device’s position while the App is in the foreground to update your location and show it on the map. iOS controls the accuracy of the position it provides. For weather, DayCalc requests “While Using the App” access. You can [change location access in iOS Settings](https://support.apple.com/en-us/102647) at any time.

DayCalc stores your choice and permission status on your device. It can also store coordinates, an approximate position and the corresponding address. Choosing a fixed location or None stops automatic GPS updates for weather. A previous GPS position can remain stored locally. Changing the source does not change your iOS permission.

You can choose a fixed location without granting GPS access. When you use [Apple Maps](https://www.apple.com/legal/privacy/data/en/apple-maps/) or look up an address, Apple may process the area displayed, your search text and coordinates to show the map, find a place or match a pin to an address.

## 4b. World Clock weather

World Clock weather is independent of My Location. DayCalc sends the city and country associated with a saved time zone to Apple to look up its coordinates. The App and its detailed World Clock widget request current conditions and forecasts for those city coordinates through [Apple WeatherKit](https://developer.apple.com/weatherkit/). Denying GPS access or selecting None does not disable weather for saved cities.

DayCalc stores saved time zones locally. The App and widget share a local cache of weather data, city coordinates and observation times. The detailed widget can refresh its city while the App is closed. Removing a clock can leave cached weather on the device until a later cleanup.

## 5. Local Notifications

DayCalc schedules local notifications for supported alerts on local events and reminders and for timers using Notification mode. Notification requests can contain item titles and timing information and are managed on the device by iOS. DayCalc does not use remote push notifications to deliver these local alerts. The saved queue shares up to 64 scheduled requests and refills when the App runs; background refill and delivery are not guaranteed. Each synchronized device manages its own alerts, and an offline device may still show an older scheduled alert. Connected Calendar and Reminders accounts use their system notification owners. You can change notification permission in iOS Settings.

DayCalc can also ask for location access when you set up a location alert for a local reminder. iOS monitors the chosen area and can notify you while DayCalc is closed. The selected place, radius and arrival or departure setting are part of your reminder and sync with it if you enable iCloud synchronization. Access and notification permissions apply separately on each device.

If you have more than 20 pending location alerts for local reminders, DayCalc may ask for “Always” access. This allows iOS to report significant changes of position in the background so DayCalc can select nearby alerts. With “While Using the App” access, DayCalc updates the selection in the foreground. DayCalc processes these positions in memory on your device. It saves the resulting order of alerts locally and does not record your movements for this feature. Extra monitoring stops when at most 20 location alerts remain. You can change access in iOS Settings.

## 5a. Optional iCloud Synchronization

Synchronization is off by default on each device. If you enable iCloud Synchronization in Settings → Preferences, DayCalc sends its local calendar and reminder records, completion history, saved World Clock time zone identifiers and their order, conflicting versions and the metadata needed to synchronize changes and deletions to your private iCloud database through Apple CloudKit. Each device obtains World Clock weather independently. Weather data, cached forecasts and widget settings are excluded from synchronization. Calendar and reminder records include supported content you deliberately copied into the local account. Apple provides this storage under its iCloud terms. DayCalc does not synchronize your whole EventKit store, unrelated app preferences, recovery drafts, transfer journals or device notification receipts through this feature. CloudKit can use silent change notifications to refresh synchronized content; these are separate from the local alerts above.

Turning synchronization off retains local and cloud data; other enabled devices may continue syncing. Signing out, switching iCloud accounts or detected removal of DayCalc cloud data turns synchronization off and requires fresh opt-in. Local records remain available. Safe changes merge automatically; unresolved versions remain available for review. Local saving does not guarantee immediate cloud delivery.

## 6. Diagnostics and Error Reporting

DayCalc keeps a bounded technical error log on your device to investigate failures. Entries include the time, an error category and code, a fixed operation name, device model, operating-system version, and app version/build. Local crash entries can include system-delivered crash codes and limited build/symbolication information. iOS controls whether and when these crash reports become available; the log is not a complete record of every crash. DayCalc excludes the contents you enter, calendar/reminder/communication contents, raw error messages, file paths, URLs, device names, and user or installation identifiers from its own log entries.

The local history retains at most 512 entries and 1 MiB of encoded log data, plus database overhead. Entries older than seven days are removed on the next log write or read. Logging remains available when automatic reporting is disabled. In the error-reporting scene you can open a readable JSON report. Creating this report also reads total and available device storage, if available, to help diagnose storage failures. This storage snapshot is included only in the report you choose to view or attach; DayCalc does not add it to automatic error submissions.

A separate extended-diagnostics section records fixed scene and action categories with timestamps, selected non-content settings (such as view mode and visibility switches), and counts of visibility overrides. It does not record screen contents, search text, calendar or reminder identities, selected dates, or personal contents. This context is kept only on your device and is never sent to Firebase. It retains at most 200 entries and 256 KiB of encoded data; entries older than 24 hours are removed on the next context write or read. The first age, count or size limit reached removes whole oldest entries. Context and error history have independent limits. The App and its widgets share the bounded local error history; widget errors are stored locally and are not uploaded later by the App. Extended diagnostics is included in the JSON report only when you view it or choose to attach it to an email.

If Firebase Crashlytics is available in the distributed App, automatic reporting is enabled by default. You can turn it off in Privacy or Help. New app-reported errors are then withheld; restart the App as indicated to stop an already configured Firebase runtime completely. If Firebase is unavailable or its configuration is absent, automatic reporting remains disabled. Turning reporting off does not delete reports already sent to Google.

When enabled, the sanitized app-reported errors are also sent to Firebase Crashlytics. Crashlytics separately captures native crashes and its own technical context, including stack traces, exception information, device/OS/app information, and memory or storage state. Firebase uses its own Crashlytics installation UUID, Firebase installation ID and session identifiers to process these reports. These reports are therefore not described as fully anonymous. DayCalc supplies no user ID, advertising ID, account profile or additional installation identifier, and does not create cross-app or cross-device tracking. It does not use Firebase Analytics to track product usage.

Google processes Crashlytics reports to diagnose and improve stability. Its documented retention period for crash traces and associated identifiers is 90 days before removal begins. Further details are available in [Firebase Privacy and Security](https://firebase.google.com/support/privacy) and [Firebase's Apple-platform data disclosures](https://firebase.google.com/docs/ios/app-store-data-collection). Firebase's own crash capture is separate from the filtered local log; do not assume both contain identical information.

## 7. Support and External Services

When you choose Email in the error-reporting scene, DayCalc asks whether to attach the diagnostic JSON report. You can attach it, continue without it, or cancel. No email is sent automatically. An attached report includes the technical information and current storage snapshot described above; your email also reveals the sender address you use. Review the report and your message before sending.

If you contact support by email or through GitHub, your message and any information you voluntarily attach are processed by the relevant external service. Do not include information you do not want to share.

DayCalc may use Apple Maps search or open websites, email applications, GitHub, or iOS system interfaces. These external services are outside DayCalc's control and are governed by their own privacy terms.

## 8. Retention and Deletion

You can remove World Clock cities, local organizer items, recovery drafts, calculation history and preferences through available App controls. Synchronization retains change/deletion evidence and unresolved versions needed for safe reconciliation; deleting a visible item does not immediately erase every historical version. Deleting the App removes app data stored locally by DayCalc, subject to normal iOS backup behavior, but does not delete existing DayCalc iCloud content. Reinstallation starts with synchronization off; explicit opt-in can retrieve retained cloud content. Manage DayCalc cloud-data removal separately in iOS iCloud settings. When removal is detected, local content remains and fresh consent is required before upload resumes.

Events exported to Apple Calendar are not automatically deleted when DayCalc is removed. Connected reminders and verified copies also remain in their account until explicitly deleted there or through an authorized DayCalc action. Files saved or shared outside DayCalc remain under the destination's control.

## 9. Security

You are responsible for protecting your device and connected calendar and Reminders accounts with available system security such as a passcode, Touch ID, or Face ID. No storage or transmission system can be guaranteed to be completely secure.

## 10. Children

DayCalc is not directed specifically to children and does not knowingly collect personal data from children.

## 11. Changes

This Privacy Policy may be updated when features or data handling change. The current version will be made available in the App and in the public legal documents.

## Contact

For questions, contact: [erikmartens.developer@gmail.com](mailto:erikmartens.developer@gmail.com)
