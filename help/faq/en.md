<h1>Frequently Asked Questions</h1>

---

🌍 **This document is available in other languages:**  
🇺🇸 English | [🇩🇪 Deutsch](de.md)

---

27 December 2026

## How do I delete an event?

Tap Delete event at the bottom of the event details or editor. The alert asks you to confirm. For a repeating event, choose whether to delete only this occurrence or this and all future occurrences. Tap Cancel to keep the event. If deletion fails, dismiss the error to return to the event.

## Invitations inbox

The Calendar tab shows an inbox button when an event in any readable calendar has a pending invitation for your account, or when you are an invitee and your provider reports no response status. The inbox covers the past year and the next three years, including calendars hidden from the main view. Pending invitations are grouped by month. The Response unknown section lists invitations for which the provider cannot say whether you have answered. Each card shows its date. Tap it to open the event. In Day and Multi Day, your incoming copy uses a gray card with a dotted outline, like a tentative event.

When your provider syncs a response, the inbox updates. An invitation can move between sections or leave the inbox after you accept, decline or reply Maybe. If the provider keeps reporting an unknown response, the entry stays in that section. Respond in Apple Calendar. The system event details may also offer response controls for your account. DayCalc displays event invitations exposed by EventKit. Apple Calendar manages its own notices about changes to shared calendars.

## Which app sends calendar event alerts?

For events saved in connected system calendars, the system Calendar app sends notifications, even when you set the alert in DayCalc. DayCalc saves the alert with the event and does not send a second notification. Check Calendar’s notification settings if an alert is missing.

DayCalc sends alerts for events in its local account. Save an alert with the event. DayCalc requests notification permission when it first tries to schedule a future local alert. You can also allow notifications in Settings → Notifications; denied access offers a link to system settings. Once allowed, that access section disappears. This is independent of system-calendar access. Local alerts respect notification and Focus settings. Tapping an alert opens its local occurrence when still available.

Local event alerts, reminder alerts and Notification-mode timers share up to 64 scheduled requests. Up to 20 location alerts take priority. DayCalc uses the remaining slots for the earliest time alerts and keeps later ones in the queue. Open the app regularly to refill it; background refill and unlimited future coverage are not guaranteed. Notification problems do not discard saved events or reminders. An offline device may still deliver an old alert until it receives the edit or deletion.

## Which app sends reminder and location alerts?

For reminders in connected system accounts, the system Reminders app sends notifications, including arrival and departure alerts set in DayCalc. DayCalc saves these settings with the reminder. Check Reminders’ notification and location permissions when troubleshooting a location alert.

Apple documents both notification owners in [Setting an alarm](https://developer.apple.com/documentation/eventkit/setting-an-alarm).

Touch and hold a local reminder notification and choose Mark Completed to stop time and location alerts for that occurrence. Marking the reminder incomplete in DayCalc restores its location alert and any future time alerts. You may need to unlock your iPhone. Tap the notification itself to open the reminder.

Only time alerts offer Postpone 1 Hour and Postpone 24 Hours. The delay starts at the due time or now, whichever is later. DayCalc sets an alert at the new due time and keeps your other alerts. For a repeating reminder, the change applies to the remaining schedule too. If the reminder has changed since the notification arrived, check it in DayCalc.

DayCalc sends time alerts for local reminders independently of access to system Reminders. A repeating local reminder has one outstanding occurrence: completing it advances the reminder and updates its alert. DayCalc does not schedule a backlog of later reminder occurrences. For local arrival and departure alerts, allow notifications and precise location for DayCalc on each device. With While Using the App, iOS checks active areas even while DayCalc is closed. See the next section if you have more than 20 location alerts. If you enable iCloud sync, the chosen place and alert settings sync with the reminder.

If a new alert can’t be saved, check both permissions in Location Alert. Allow access there or open Settings, then save again. Cancel keeps your draft. Save Without These Alerts saves the reminder and removes any previous alert you were replacing, including on synced devices.

Turning off a permission leaves existing alerts saved and queued. Without notification access, delivery pauses on that device. Without Precise Location, location monitoring pauses and time alerts still work. Approximate location is insufficient even with Always access. If iOS suspends DayCalc, the app can update its alerts only when it runs again. Restore access and reopen DayCalc to resume pending alerts. Missed crossings aren’t replayed. If you grant access while a warning is open, close the warning and tap Save again to keep your new alerts.

While a reminder is open, its location alert can sound on every arrival or every departure, whichever you chose. This applies with or without a due date or time. For example, if you choose When Arriving at home, you need to leave the circle and come back for another alert. Staying inside won’t trigger another one. Time alerts keep their own schedule.

Each active location alert keeps one slot after it fires. To stop it, complete the reminder or remove the location alert and save. For a recurring reminder, completing the current occurrence moves the alert to the next one.

If iOS stops watching a saved area, DayCalc automatically schedules it again at the next refresh when the reminder is open, access is allowed and a slot is available.

When you complete or delete a reminder, DayCalc cancels its pending alerts for that occurrence. If you mark it incomplete again, DayCalc restores future time alerts and can schedule the location alert again even if it already fired. Access and available slots still apply. With iCloud sync, each device updates its alerts after it receives the change. An offline device may still show an older alert.

## Why does DayCalc ask for Always access? What if I decline or turn it off later?

DayCalc asks only when more than 20 local location alerts are waiting to fire and you’ve already allowed While Using the App. It can keep up to 20 active. Always lets DayCalc refresh the selection in the background when iOS reports significant movement. Weather alone never requires this upgrade.

With While Using the App, iOS can still deliver active alerts when DayCalc is closed if notifications and Precise Location are on. Open DayCalc well before you reach Landau, for example, so a waiting Landau reminder can replace one farther away. Even with Always, updates can be delayed.

If you switch from Always to While Using the App in Settings while DayCalc is closed, iOS may not wake DayCalc to report the change. The previous selection can stay active as you travel. If you’re travelling, reopen DayCalc at a safe stop well before you reach the area. DayCalc checks access again. It may use a recent position first, so leave it open to get your current location. If the device clock changed, check Date & Time. DayCalc ignores readings dated in the future. An alert must be active when you cross its boundary. DayCalc can’t replay missed crossings.

Departure alerts for areas you’re in come first, followed by nearby boundaries. The 50 km search area helps DayCalc find candidates. Your chosen circle controls the alert. Once 20 or fewer remain, extra monitoring stops. To change your choice later, check Settings → Privacy & Security → Location Services → DayCalc, turn on Precise Location and select Always if available. If access is restricted, check with the device administrator. Also check notification permission and Focus.

## Does exporting reminders delete them, and which reminders are included?

No. Choose Export as CSV for the selected reminders, or use More → Export as CSV in one reminder’s long-press menu. The file contains exactly those items, including a selected completed entry. It does not add other occurrences, hidden reminders or conflict versions. The scene menu has no Export All action.

Export and share cancellation leave your reminders unchanged. Reminders from system accounts require existing access. Export does not request permission or enable iCloud sync. If a selected source is unavailable or incomplete, restore access and try again.

The CSV has one header and one row per item, with readable user fields and no internal identifiers or JSON. It is intended for spreadsheet use, not backup or restore. Import text columns as text. Choose the destination in the system share sheet; DayCalc removes only its temporary export file afterwards.

## Does a due date always mean I will get an alert?

Do not assume that a date alone guarantees a notification at a particular time. A due date organizes the reminder, while alerts specify when or where to notify you. The system Reminders app also has its own setting for notifications for reminders due on a day without a time.

Check the reminder’s alert details in DayCalc or Apple Reminders, the system notification settings, and any active Focus. For calendar events, check the event’s selected alert in Calendar as well.

## What happens to changes in a repeating event when I copy it?

This Event copies the selected occurrence with its current details as a standalone event.

When copying All Future Events from a connected account, DayCalc imports the original repeating schedule from the selected occurrence’s original date onward. Individual edits, moved occurrences and deletions are not imported. A moved occurrence can return to its original time, and a deleted occurrence can reappear. The confirmation explains this before you continue; this also applies when you choose a local calendar for the copy. Your original event remains unchanged.

This is a limitation of the system calendar interface: DayCalc cannot read a complete list of a native series’ exceptions. It does not mean that the copy failed. If the original schedule itself cannot be read, DayCalc cannot make the series copy. Use This Event or try an unchanged occurrence.

Copies between DayCalc’s local calendars preserve the known individual changes for the chosen scope.

## Which timers are free?

You can run multiple Single timers at once for free. Starting, editing or restarting a Repeating or Pomodoro timer requires DayCalc Pro. If Pro access ends, active timers can finish and you can still view and delete recent timers.

System Default is free. Tap the play button to preview any custom alarm sound for free. Selecting one requires DayCalc Pro. Without Pro, new alarms use System Default and running alarms keep their sound.

## Why can’t I see the timer mini-player?

The mini-player above the tab bar requires iOS 26 or later and at least one running or paused timer. It shows the first timer in the active list and disappears when no active timers remain.

On earlier supported iOS versions, open a timer from the Timers list. Paged timer details are available on all supported versions, including iOS 17: swipe between active timers or use the dots at the top. Selecting a timer in the list opens its page.

The mini-player works with No Alert, Notification and Alarm. A Live Activity is not required; the separate Alarm-only requirement for timer Live Activities does not apply to the mini-player.

## What do timer Live Activities show?

Live Activities require Alarm mode on iOS 26 or later and are off by default for each new timer. For a timer shorter than 24 hours in total, choose Alarm in setup, then enable Live Activity. At 24 hours or more, every alarm is still scheduled and the switch is disabled. If you shorten the timer, you can turn the switch on again. AlarmKit owns the session's final countdown and removes its Live Activity when the final alarm is dismissed, even while DayCalc is closed. Intermediate interval or phase alarms do not end the session. Stop ends the whole chain.

Single timers show a countdown; Repeating and Pomodoro show their end clock time and scheduled progress bars. Pomodoro has a Focus and Break bar for each set. Unused bars stay grey. New sessions fit on one page, with up to 30 intervals or 15 Pomodoro sets.

Why only Alarm mode? Ordinary local Live Activities cannot schedule their own future dismissal while the app is suspended. DayCalc therefore does not create one for No Alert or Notification. Use timer widgets for those modes, including in a Smart Stack: small 2×2 for Single timers, medium 2×4 for Repeating and Pomodoro. Bottom dots page within each group, with independent selections. Widget updates and Smart Rotate are controlled by iOS and may be delayed; the widget does not replace alert delivery. Open DayCalc for the latest timer state.

## Why are flags, tags, subtasks or attachments missing?

Apple’s public reminder interface does not expose flags, structured tag information, parent–subtask relationships, or attached files and photos to DayCalc. DayCalc cannot reliably display or edit those features. Priority is available and is separate from the flag.

Text that looks like a tag may still be visible in a title or note. A subtask may appear as an ordinary reminder without its hierarchy. Use Apple Reminders to manage these features. Their absence from DayCalc does not establish that they are absent from your account.

See Apple’s [EKReminder](https://developer.apple.com/documentation/eventkit/ekreminder) and inherited [EKCalendarItem](https://developer.apple.com/documentation/eventkit/ekcalendaritem) interfaces.

## Can I recover deleted reminders in DayCalc?

DayCalc cannot access the Recently Deleted list, recover reminders or permanently delete items from that list. Apple’s public reminder interface does not provide those operations.

Open Apple Reminders and check Recently Deleted if it is available for your account and system version. Apple documents a 30-day recovery period in its Reminders app. This does not guarantee that every deletion made through DayCalc or every account provider can be recovered.

See Apple’s [recovery instructions](https://support.apple.com/guide/iphone/iph51b488c05/ios).

This applies to connected system accounts. DayCalc’s local account has no Recently Deleted browser. A conflict review is not a trash or undo feature; confirm deletion only after reviewing its outcome.

## Can I edit or delete reminder lists?

Yes. In the Reminders list directory, touch and hold an individual editable list. Edit changes its name and color; the account cannot be changed. Delete requires confirmation and removes all reminders in that list too. Canceling the alert changes nothing. Permissions and provider restrictions can limit these actions. DayCalc does not provide recovery of deleted lists or reminders; check the system Reminders app for any recovery options available there.

An editable local list keeps its Delete row while another local list remains. In calendar selection, touch and hold a calendar to edit or delete it. Separate calendars and reminder lists delete only their own contents. If an account exposes a combined calendar and reminder list, the alert warns about both events and reminders; deleting it requires full access to both. Deletion is unavailable if either permission is missing.

## What happens to earlier completions when I change a repeating reminder’s list?

They stay in the original list. For example, if you completed Monday’s reminder and move Tuesday’s occurrence to another list, Monday stays checked in the old list. Tuesday and its remaining repeats move together. Within one account you can change lists and save directly. A move to another account, including On my iPhone, asks for confirmation. Cancel takes you back to your edits.

## Why is my calendar or reminder list missing?

First check that the account and its calendars or reminders are available in the system apps. Then check DayCalc’s access in device settings and the calendars or lists hidden by DayCalc’s visibility controls. Search filters and the option to hide completed reminders can also hide items.

Permission to read data does not create an account or a writable destination. Some accounts are read-only or support only part of the available functionality. If DayCalc shows an error, use its retry action after resolving the underlying problem.

Open Settings → Calendar or Settings → Reminders in DayCalc to find the access action at the top. Expand the section with its arrow if it is collapsed. This section cannot be dismissed. Calendar and Reminders remember its collapsed or expanded state independently on this device, even after restarting DayCalc. General preferences remain available without access.

DayCalc’s local calendar and reminder accounts need no access to system calendars or reminders. Initial setup offers a local creation hint; ordinary use keeps creation in the existing add controls. Setup does not return just because a date or filter is empty. Closing an access tile hides only that resource’s prompt on this device; calendar and reminder choices remain separate. Closing a reminder-access tile applies in both Calendar and Reminders. Access controls remain available in Settings.

Calendar and Search identify local reminder loading problems separately from event and system-account problems. Use the retry action on the affected notice. A loading failure does not establish that an item has been deleted or that the calendar is empty.

## Cancelled, tentative and suggested events

In event lists, a badge in the calendar’s color shows Cancelled, Tentative or Invitation beside the calendar name. A cancelled event also has a line through its title. In event details and on the Day and Multi Day timelines, the status appears before the title. Cancellation takes precedence over an invitation, then tentative status. Titles stored in your calendar stay unchanged. In lists and on the Day and Multi Day timelines, the leading ribbon on timed events and the circular symbol on all-day events keep their calendar’s color. Timeline cards use a light grey fill, darker text and a dotted outline.

Cancellation and tentative status depend on what the system and account provider return. Tentative is informational and still blocks time in availability calculations. Cancelled events can appear when Show events is enabled, but do not block time or make an opening uncertain.

Apple does not expose its Siri Suggestions calendar to third-party apps through the public calendar interface. Suggestions found in Mail or Messages cannot currently be read or reliably labelled SUGGESTED in DayCalc. Use Apple Calendar to review and accept or ignore them. After acceptance, an event can appear in a normal readable calendar, but DayCalc cannot recover a suggestion label from its title or origin. Tentative events are a different state. See Apple’s [explanation](https://developer.apple.com/forums/thread/771770).

## What happens if my default calendar or list disappears?

DayCalc names your first local calendar and reminder list in the app language at setup. You can rename them at any time. Changing the app language keeps their stored names. You can delete any local calendar or list while another of the same kind remains, including one hidden from view. If your preferred local destination was deleted, a new event or reminder uses the only remaining local destination. With several, choose one in the editor. If there are none after syncing, add one in the destination picker. Connected accounts keep their system-default behavior.

Review Settings → Calendar or Settings → Reminders if you want to choose a different destination.

## Will edits also appear in Apple’s apps and on other devices?

For connected system accounts, DayCalc works with the calendar and reminder stores on your device. An accepted edit affects the underlying event or reminder, rather than a separate DayCalc copy. Account synchronization is handled by the system and the account provider; its timing and supported features can vary.

DayCalc’s local calendars, reminders and World Clock cities can sync between devices through Settings → Preferences → iCloud Synchronization. Enable it on each device using the same iCloud account. Local events and reminders stay in DayCalc. They do not appear in Apple Calendar or Apple Reminders.

World Clock syncs the list of cities and their order. Each device loads weather separately, so readings may differ. If two devices change the order at once, DayCalc automatically chooses one order. For a city added on one device and removed on another, use Data Alerts in World Clock to choose whether to keep it.

Turning it off stops synchronization on that device without deleting local or cloud data; other enabled devices can continue syncing.

## Does collapsing or filtering delete anything?

No. Collapsing a section, changing the grouping or sort order, filtering visible calendars or lists, and hiding completed reminders change the view. Completing, deleting or moving an item is a separate action and may affect the underlying account. Check your selection before applying an action to several items.

When moving a recurring event to another calendar, choose whether the change applies to this occurrence or this and all future occurrences. Calendar and Search ask for this choice before showing the review. Earlier occurrences stay in their original calendar. Cancelling the choice or closing the review changes nothing and keeps your selection.

## Which calculations require DayCalc Pro?

Date Calculations is free. DayCalc Pro unlocks the four tools in Calendar Organizer — Leave Budget, Leave Opportunity, Dwell Time and Find Availability. The same access applies to Find Availability in Calendar. Creating an event or calendar is free.

## Why do day counts differ from what I expected?

Check whether the start and end dates are included. Distance Between Dates counts calendar days, not fixed blocks of 24 hours, and treats Monday through Friday as working days. It does not subtract public holidays.

Use Leave Budget for a custom workweek and a selected holiday calendar. Its holiday coverage is limited to that calendar. Month and year addition follow calendar units, so results can differ from adding a fixed number of days.

## Why do event times change when I travel?

An event’s time zone and the time zone used to display it can affect the clock time you see. Review the event’s time zone and the calendar time-zone override in DayCalc’s settings. Daylight saving changes can also alter the difference between cities. All-day events represent calendar dates rather than a chosen time of day.

## Why is the travel time I saved in Apple Calendar missing in DayCalc?

Apple’s public EventKit interface does not expose the travel duration saved with an event. The value remains in Apple Calendar, but DayCalc cannot read or display it, even with full calendar access. Availability uses event start and end times, plus any before/after buffers you set yourself. It does not currently calculate travel times. Calculating our own estimates is a planned future improvement.

## Why can’t I edit an item or use an advanced option?

Editing depends on the account’s permissions and the fields available to DayCalc. Subscribed or shared calendars may be read-only. Use the system editor for invitations and additional event options; use Apple Reminders for unsupported reminder features. A system editor cannot override account permissions.

## Do I need network access?

The manual, FAQ and independent date calculations are available offline. Local events and reminders are stored on your device. Leave Opportunity can use those local calendars without access to connected calendars; with no holiday calendars selected, it uses only your workweek. Content from connected accounts depends on what the system has made available on the device. Synchronization, map or address results, weather and external links can require a connection. An offline edit may take time to reach other devices.

## How do I get help without sharing private data?

Open Help → Bug Report, or Email when available. Describe the issue and steps to reproduce it. Redact private titles, notes, addresses and other people’s details before attaching screenshots.

The Privacy section explains optional technical error reporting and links to the Privacy Policy. Calendar and reminder content is not intentionally included in automatic technical reports.

## Why are some availability openings grey?

Grey outlined openings are uncertain: the all-day uncertainty option is enabled and an included all-day item overlaps that day. A missing or failed selected calendar prevents calculation until restored or deselected; it does not establish free time. When Include scheduled reminders is on, date-only reminders also count as all-day items. Timed events and included timed reminders, with your before/after buffers, still block time. A reminder with only a due time splits openings at that instant. All-day items do not automatically block every hour. Check their context before creating an event. Green openings mean only that the included data has no blocking timed item in that interval. Grey background areas, without outlined cards, indicate hours or days excluded from the search.

## Can a local calendar be my default?

Yes. Open Calendar Settings and choose a calendar in On my iPhone • Local as the calendar for new events. Connected accounts remain available alongside it. If your saved local calendar cannot be opened, DayCalc shows it as unavailable and keeps your choice until you change it.

## What does choosing a conflict version change?

Show Details or an item tap opens the field-by-field comparison for the whole conflict group. Keep beside a version badge opens a confirmation to keep that version and delete the other variants. For a deletion conflicting with an edit, Keep Edited Version discards the deletion; Apply Deletion deletes the item and discards the edited versions. The confirmation explains the chosen result. This action cannot be undone. The primary Keep All action at the bottom of a group, when offered for an event or reminder, preserves each reviewed version as a separate item. Both actions require confirmation; Cancel changes nothing.

A newer unseen version invalidates the review instead of being silently discarded. Return to the conflict inbox and review again. Incomplete history, unavailable parent calendars or lists, or a failed save may also prevent a decision. The inbox shows these states and offers a fresh review where possible; it never resolves conflicts automatically.

When the current version is one of the competing candidates, it appears first as Version A in both the overview and Details.

## Can I use Calendar widgets without system calendar access?

Yes. Local calendars and reminders remain available without access to system accounts. Widgets show the readable sources selected in Calendar, with the usual counts and clear-day behavior. They do not add permission warnings. Manage system access in the app’s existing Calendar and Reminders preferences and pickers. iOS controls when a refreshed widget snapshot appears.

## How do repeats and alerts work for local items?

Open Repeat from an event or reminder form. Its subtitle shows the current schedule. Choose a preset or Custom. Custom offers daily, weekly, monthly and yearly frequencies, an inline interval wheel, and the relevant weekday, month-day or month choices. Monthly repeats support Each or On the; yearly repeats offer months and an optional Days of Week setting. Choose an ending with separate date and time controls where applicable.

The form has separate Alert and Second Alert rows, each showing its selected time in the subtitle. Each opens the same choice scene and returns after a selection. Set the first alert before adding the second. Save commits the changes. Every occurrence uses these alert settings. Saving changes to a repeating event asks whether to change only that occurrence or that occurrence and all future events.

Reminders need a due date before Repeat or Early Reminder becomes available; a due time is optional. Reminder presets also include weekdays, weekends, and three- or six-month intervals. Hourly repetition is unavailable. Early Reminder sets one amount of time before the due date.

Done returns recurrence changes to the form; Cancel discards those changes. Alert choices update the form directly. Save commits the form; cancelling the form keeps the original item. Imported schedules remain unchanged until you edit them.

## Why should I reopen DayCalc regularly for notifications?

DayCalc can keep up to 64 local notification requests scheduled with iOS at once. Local event alerts, local reminder alerts and timers using Notification mode share this budget. Each alert for each occurrence takes one slot; 64 is not a limit on saved events or reminders. Alerts from connected system calendars and reminder accounts are scheduled by their own apps.

DayCalc gives priority to up to 20 location alerts. The earliest time alerts fill the remaining slots. When an earlier alert needs space, a later alert returns to the saved queue and can be scheduled again when space becomes available. The event, reminder or timer is not deleted. There is no fixed number of occurrences or days scheduled ahead.

Open DayCalc in the foreground regularly and let its notification refresh finish. With many near-term alerts, the 64 slots cover a shorter period, so you need to reopen the app more frequently, before the currently scheduled alerts run out. Already scheduled alerts can appear while DayCalc is closed, but their delivery does not reliably wake the app to schedule more. Background refill is not guaranteed. Notification permission, Focus and other system settings still control presentation.

DayCalc asks for notification permission when it first tries to schedule a local alert. You can also allow notifications in Settings → Notifications. If access is denied, tap the warning row there to open system settings. Once access is allowed, that section disappears.
