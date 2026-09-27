# Keyboard Shortcuts

While the calendar popup is open, these keys work. Arrow keys and vi-style `h`/`j`/`k`/`l` both move the selected day around — use `j` in place of `Down` if the arrow key doesn't respond, since GNOME Shell reserves it for its own menu navigation. The rest mirror [Itsycal's own shortcuts](https://www.mowglii.com/itsycal/help), with Ctrl standing in for Itsycal's Command key (there's no Command key on Linux) — the one exception is opening the first active meeting, which picks up an extra Shift (`Ctrl+Shift+J` rather than plain `Ctrl+J`) so it doesn't collide with the add-week-row shortcut below.

| Key | Action |
| --- | --- |
| `←` / `h` | Previous day |
| `→` / `l` | Next day |
| `↑` / `k` | Previous week |
| `j` | Next week |
| `Shift + ←` / `Shift + H` | Previous month |
| `Shift + →` / `Shift + L` | Next month |
| `Shift + ↑` / `Shift + K` | Next year |
| `Shift + ↓` / `Shift + J` | Previous year |
| `Space` | Jump to today |
| `#` | Show selected day's offset from today and day of year |
| `Ctrl + J` / `Ctrl + K` | Add/remove a week row in the calendar |
| `P` | Pin the calendar open (unpinning is click-only — see below) |
| `W` | Show/hide calendar week numbers |
| `.` | Show/hide event locations in the agenda |
| `Ctrl + ,` | Open Settings |
| `Ctrl + O` | Open the default calendar app |
| `Ctrl + F` | Search events across every connected calendar, roughly a year back and forward |
| `Ctrl + Shift + J` | Open the first active virtual meeting in the agenda |
| `Ctrl + N` | Create a new event |
| `Ctrl + Shift + N` | Quick-add an event from a one-liner (e.g. "Lunch tomorrow 12pm at Cafe Nero") — opens the full form pre-filled with whatever it recognized, for you to confirm or fix before saving |
| `Ctrl + Shift + T` | Go to date |
| `Ctrl + Alt + R` | Refresh events |
| `Ctrl + Q` | Quit Litsycal |

Pinning is the one shortcut that only works in one direction: pressing `P` again does **not** unpin. A pinned calendar deliberately doesn't hold keyboard focus — that's the whole point, so the rest of your desktop stays usable while it stays visible — which means no key in this table reaches it once it's pinned. To unpin, click the pin button again, or click the panel button (or press the [global shortcut](#global-shortcut), if you've set one), which unpins and reopens the popup.

Quick-add recognizes weekday names in your system's own locale automatically (no translation needed for those), but the fixed keywords — "today", "tomorrow", "next", and the word for "at" — currently only match their English form until a translation adds the local equivalent.

## Event info popover

Clicking an event in the agenda opens a small read-only popover with its details, right next to the row — itsycal's own popover, ported. These keys work while it's open:

| Key | Action |
| --- | --- |
| `Esc` | Close the popover |
| `Backspace` / `Delete` | Delete the event (asks you to confirm first; for a repeating event, whether to delete just this one or all of them) |

Clicking anywhere outside the popover closes it; clicking a different event closes this one and opens that event's popover in the same click. Editing an event is one step further away now — right-click the event and choose **Edit…**.

## Global shortcut

Litsycal can also register a global keyboard shortcut to toggle the calendar popup from anywhere, without clicking the panel icon. Set it in **Preferences → General → Keyboard Shortcut**.
