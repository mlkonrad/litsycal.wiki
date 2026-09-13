# FAQ & Troubleshooting

### The calendar is empty / I don't see my events

Litsycal reads calendars from the same backend GNOME Calendar and Online Accounts use (Evolution Data Server). Add a calendar via **GNOME Calendar** or **Settings → Online Accounts**, then make sure it's switched on in **Litsycal Preferences → General → Calendars**.

### I changed a setting (or updated the extension) and nothing happened

GNOME Shell doesn't always reload extension code right away after a disable/enable cycle:

- On **X11**, restart Shell with `Alt+F2` → `r`.
- On **Wayland**, Shell can't restart in place — log out and back in.

If a setting still doesn't stick after that, it's worth checking for a newer version of Litsycal, since a fix may already be out.

### Which GNOME Shell versions are supported?

48, 49, and 50.

### The panel icon looks wrong after changing icon settings

Try toggling **Preferences → Panel Icon** options off and back on, or a Shell restart as above — icon text/style changes are usually applied live, but a stale render can occasionally stick around.

### An event shows "Originally scheduled in <zone>" — what does that mean?

Litsycal converts every event's time to your system's local timezone automatically, so the time shown in the calendar always matches your own clock. That note appears when an event's own timezone (e.g. a calendar invite from someone in another region) is different from yours, so you know the conversion happened rather than assuming the event was already scheduled in your zone.

### "Detect my location" in Preferences isn't finding my timezone

It uses GNOME's own location service (GeoClue2), gated by **Settings → Privacy → Location Services** — turn that on and try again. You can always skip detection and pick your home timezone manually from the same list instead.

### Where do I report a bug or request a feature?

Open an issue on the [GitHub repository](https://github.com/mlkonrad/litsycal/issues).
