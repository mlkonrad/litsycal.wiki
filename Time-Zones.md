# Time Zones

Working with people in other cities? Litsycal can show their local time right in the calendar, and tell you how far ahead or behind them you are.

## World clocks

![Time zone clocks in the popup](images/time-zones.png)

In **[Preferences → General → Time Zones](Preferences#time-zones)**, click **Add a time zone** and search for a city or region. Each zone you add becomes a live clock between the agenda and the footer, sorted from west to east.

Clocks use the **Time format** from Preferences → Appearance (24-hour `13:05` or 12-hour `1:05pm`).

## Your home time zone

Set **Home Timezone** in the same section and each clock also shows how far it is from home:

```
São Paulo ........ 08:32 (-6h)
Tokyo ............ 20:32 (+6h)
```

Pick your home city from the list, or click **Detect my location**. Detection uses GNOME's location service, so **Settings → Privacy → Location Services** has to be on.

Home is kept separate from your computer's time zone on purpose. When you travel, your system clock changes to local time, but the offsets still tell you how far each city is from *home*. Only use **Detect my location** when you're actually at home; while travelling, pick your home city by hand.

If Home Timezone isn't set, the offsets are hidden and just the clocks show.

## Scheduling across time zones

![Time zone preview in the event form](images/event-tz-preview.png)

When you create or edit an event, the form lists what your chosen start and end times are in each of your zones. If any part of the meeting falls outside 8:00–18:00 somewhere, that zone is dimmed and marked with a moon.

## Events from other time zones

Litsycal always shows events in your own time. If an event was created in another zone (say, an invite from a colleague abroad), its details say *Originally scheduled in <city>*, so you know it was converted.

---

Next: **[Preferences →](Preferences)**
