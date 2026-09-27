# Preferences

Open preferences from the extension's entry in the GNOME Extensions app, or run:

```bash
gnome-extensions prefs litsycal@mlkonrad.github.com
```

You can also open it from Litsycal itself: click the gear button in the footer and choose **Settings** or **Appearance**, or press `Ctrl+,` while the calendar is open.

The preferences window has three pages: **General**, **Appearance**, and **About**.

![Preferences, General page](images/prefs-general.png)

## General

### Calendar
- **First day of week**
- **Calendar system** — Gregorian or Buddhist. Buddhist shows the year as Gregorian + 543 in the header, day-cell accessible names, and event date pickers. Only the *displayed* year changes — month/day layout and the dates actually saved to events stay Gregorian.

### Calendars
- One switch per calendar found via GNOME's calendar backend (Evolution Data Server), with its colour shown as a dot. Toggle a calendar off to hide its events from the popup and agenda.
- If none are found, buttons to open **GNOME Calendar** or **Online Accounts** are shown directly.

### Agenda
- **Show upcoming events for** — how far ahead the agenda list below the calendar looks: Hidden, 1–7 days, 14 days, or 31 days.

### Keyboard Shortcut
- **Show / hide calendar** — click to record a global shortcut that toggles the calendar popup from anywhere. Press `Esc` to cancel the recording, `Backspace` to clear the shortcut.

### Time Zones
- **Add a time zone** — a searchable list of every IANA time zone id on your system. Added zones show up as a small block of live clocks between the agenda and the footer, sorted west-to-east by current UTC offset, and are also previewed in the New Event/Edit form next to whatever start time you pick.
- **Home Timezone** — sets a reference point for a relative offset shown next to every zone above, e.g. `São Paulo 5:42 (-6h)`, so scheduling across zones doesn't need mental math. Pick it manually from the same zone list, or click **Detect my location** to set it automatically via GNOME's location service (requires **Settings → Privacy → Location Services** to be on). Leave unset to hide the offset labels entirely.

  Detecting sets home to wherever you're *physically located right now* — correct only if you're actually at home when you click it. If you're traveling, pick your real home city from the list manually instead.

### Other
- **Beep on the hour** — plays a sound at the start of every hour, with a speaker button to preview it.
- **Sound file** — use your own audio file for the beep instead of the default one, or reset back to it.

## Appearance

![Preferences, Appearance page](images/prefs-appearance.png)

### Panel Icon
- **Icon style** — Number (light/dark), Calendar (light/dark), or Text with no background.
- **Show month in icon**, **Show day of week in icon**, **Show time in icon**.
- **Show countdown to next meeting** — when today has an upcoming video-call meeting, shows a countdown (e.g. `5m`, `now`) next to a camera icon. **When a meeting is coming up** chooses whether the countdown replaces the icon text or sits alongside it.
- **Time format** — 24-hour (`13:05`) or 12-hour (`1:05pm`), used by the icon's clock and by the [time zone](Time-Zones) clocks.
- **Custom datetime pattern** — a strftime-style pattern (e.g. `%d/%m`) that overrides the other icon text options when set; a help button shows the supported codes and examples.
- **Hide icon** — hides the panel icon entirely.

### Calendar
- **Size** and **Font size** sliders (both apply on-the-fly).
- **Show week numbers** — ISO week number beside each row of the grid (also toggled with `W`).
- **Short day names** — single-letter weekday headers instead of three-letter abbreviations.

### Event Dots
- **Show event dots** — small dots under each day marking that day's events.
- **Dot colour** — per-calendar colour, or a single monochrome colour.

### Agenda
- **Show event location** — under each event's time, when it has one (also toggled with `.`).
- **Show days with no events** — list every day in the agenda range instead of skipping empty ones.

### Highlighted Days
- **Highlight columns** — pick which weekday columns get tinted across the whole calendar grid.

### Theme
- **Colour scheme** — System (follows your GNOME appearance setting, shown live as "currently: Light/Dark"), Light, or Dark.

### Weekend Days
- **Weekend day colour** — Default (red), No colour, or Custom (opens a colour picker).

## About

Version number, credits, a **Report an Issue** link for bug reports and feature requests, and a link to support Litsycal's development.
