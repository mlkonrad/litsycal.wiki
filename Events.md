# Events

## The agenda

![The agenda below the calendar](images/agenda.png)

Below the grid, the agenda lists events for the selected day and the days after it: 7 days by default, or anywhere from 1 to 31 days (or hidden) in **[Preferences → General → Agenda](Preferences#agenda)**. Each event shows its time (or *All day*), its title, and a small marker in its calendar's colour.

- Press `.` to show or hide each event's **location** under its time.
- Turn on **Show days with no events** in Preferences to list every day in the range, including empty ones.
- If an event has a **video meeting link** (Google Meet, Zoom, Microsoft Teams and others), a camera button appears on its row from 15 minutes before it starts until it ends. Click it to join. `Ctrl+Shift+J` joins the first joinable meeting in the agenda.

## Event details

![The event details popover](images/event-popover.png)

**Click an event** in the agenda to see its details next to it:

- title, date and time
- *Originally scheduled in …*, when the event was created in another time zone (Litsycal always shows times in your own zone)
- location
- attendees, with a coloured dot for each reply: accepted, declined, tentative, or no response yet
- **Join meeting** and other links in the event
- notes

Press `Esc` or click outside to close it. Clicking another event switches straight to that one. The bin button, `Delete` or `Backspace` deletes the event (after asking first).

## More actions: right-click

![Right-click menu on an event](images/event-context-menu.png)

**Right-click an event** for:

- **Edit…**: open the event in the edit form
- **Open Calendar**: open your calendar app on that event's date
- **Copy**: copy the event's details to the clipboard, ready to paste into a chat or email
- **Delete…**: delete the event (after asking first)

For a repeating event, Litsycal asks whether to delete **only this one** or **all of them**.

## Creating an event

![The new event form](images/event-dialog.png)

Click **+** in the footer or press `Ctrl+N`. The form opens on the day you have selected.

| Field | Notes |
| --- | --- |
| **Title** | Required |
| **Calendar** | Which calendar to save it in. Litsycal remembers your last choice |
| **Location** | Optional |
| **URL** | A link, for example a meeting link. It needs `https://` in front |
| **All-day** | Hides the times |
| **Starts / Ends** | Type a time any way you like: `9`, `930`, `9:30`, `9.30`, `9h30`, `9:30pm`, `9 pm`. You can also click it to pick from a list in 15-minute steps. Changing the start moves the end with it, so the length stays the same |
| **Repeat** | Every day, week, 2 weeks, month or year, with an optional end date |
| **Alert** | A reminder at the time of the event or some time before |
| **Notes** | Anything else |

If you have [time zones](Time-Zones) set up, the form shows what your event's start and end times are in each one. Zones where the meeting falls outside 8:00–18:00 are dimmed and marked with a moon, so you can see at a glance whether you're asking someone to join at night.

Press **Save Event** to save it. `Tab` moves between fields and `Esc` cancels.

## Editing an event

Right-click the event in the agenda and choose **Edit…**. It opens the same form, already filled in, with a **Delete** button at the bottom.

## Quick add

![Quick add](images/quick-add.png)

Press `Ctrl+Shift+N` and type the event as a sentence:

> Lunch with Ana tomorrow 12:30pm at Cafe Nero

Litsycal picks out what it understands and opens the full form with it filled in, so you can check it before saving:

![The form after quick add](images/quick-add-result.png)

- **Day**: `today`, `tomorrow`, or a weekday (`friday`, `next fri`)
- **Time**: `3pm`, `3:30pm`, `15:30`, `15h30`, or `at 3`
- **Place**: whatever follows the last `at`, as long as it isn't a time
- **Title**: everything else

Weekday names work in your own language automatically. The words `today`, `tomorrow`, `next` and `at` are English only for now, until your language's translation adds them.

## Searching events

![Searching events](images/search.png)

Press `Ctrl+F` and start typing. Litsycal searches event titles, notes and locations in every calendar, from about a year back to a year ahead. Click a result to open its details.

---

Next: **[Time Zones →](Time-Zones)**
