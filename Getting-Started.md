# Getting Started

Once Litsycal is [installed](Installation), a small date badge appears on the right side of the top bar. Everything starts there.

## The panel icon

![Panel icon styles](images/panel-icons.png)

The badge shows today's date. You can change how it looks in **[Preferences → Appearance → Panel Icon](Preferences#panel-icon)**: a number or a little calendar page (light or dark), or plain text. You can also add the month, weekday, or current time, or write your own format such as `%a %d %b`.

When a video meeting is coming up today, the badge can show a countdown next to a camera icon: `2h 15m`, `12m`, and then `now` once the meeting is less than 15 minutes away (when its join button appears). Turn this on with **Show countdown to next meeting**.

**Click the badge** to open the calendar. Click it again, press `Esc`, or click anywhere else to close it. If you'd rather use the keyboard, set a global shortcut under **[Preferences → General → Keyboard Shortcut](Preferences#keyboard-shortcut)**.

## The popup, part by part

![The Litsycal popup with its parts labelled](images/popup-annotated.png)

1. **Header**: the month and year, with arrow buttons to move a month back or forward. The dot between the arrows jumps back to today.
2. **Month grid**: today is filled with your accent colour, and the day you've selected gets a lighter tint of it. The small dots under a day are its events (up to three), in each calendar's colour. Weekends are tinted red by default.
3. **Resize handle**: drag the thin bar under the grid down to show more weeks after the current month, or up to hide them again.
4. **Agenda**: the events for the selected day and the days after it (7 days by default). Click an event for its details, or right-click it for more actions. See [Events](Events).
5. **Time zones** (optional): live clocks for other cities. See [Time Zones](Time-Zones).
6. **Footer buttons**, from left to right:

| Button | What it does |
| --- | --- |
| **New event** | Opens the new-event form for the selected day (`Ctrl+N`) |
| **Pin** | Keeps the calendar open while you work in other windows (`P`) |
| **Sync** | Refreshes events from all your calendars (`Ctrl+Alt+R`) |
| **Calendar app** | Opens your default calendar app (`Ctrl+O`) |
| **Settings menu** | Go to date, Settings, Appearance, Help, About, Quit |

Hover over any footer button to see what it does.

## The settings menu

![The settings menu](images/settings-menu.png)

The gear button opens a small menu:

- **Go to date…**: jump to any date by typing it (`Ctrl+Shift+T`).
- **Settings** and **Appearance**: open [Preferences](Preferences) on that page.
- **Help**: opens this wiki.
- **About**: version and credits.
- **Quit Litsycal**: turns the extension off (`Ctrl+Q`). Turn it back on from the Extensions app.

## Where do my events come from?

Litsycal reads the calendars GNOME already has set up, through the same service GNOME Calendar uses (Evolution Data Server). To add a calendar:

- **Google, Microsoft 365, Nextcloud and other online calendars**: add the account in **Settings → Online Accounts** and make sure **Calendar** is switched on for it.
- **Local calendars or calendar URLs (ICS/CalDAV)**: add them in **GNOME Calendar**.

To hide a calendar in Litsycal without removing it from GNOME, switch it off in **[Preferences → General → Calendars](Preferences#calendars)**.

---

Next: **[Navigating the Calendar →](Navigating-the-Calendar)**
