# Installation

Litsycal isn't yet on extensions.gnome.org, so for now it's installed manually from source.

1. Clone the repository:

   ```bash
   git clone git@github.com:mlkonrad/litsycal.git
   ```

2. Copy it into your GNOME extensions directory:

   ```bash
   cp -r litsycal ~/.local/share/gnome-shell/extensions/litsycal@mlkonrad.github.com
   ```

3. Compile the settings schema:

   ```bash
   glib-compile-schemas ~/.local/share/gnome-shell/extensions/litsycal@mlkonrad.github.com/schemas/
   ```

4. Restart GNOME Shell, then enable the extension:

   ```bash
   gnome-extensions enable litsycal@mlkonrad.github.com
   ```

   - On X11, restart Shell with `Alt+F2` then type `r` and press Enter.
   - On Wayland, log out and back in instead — Shell can't restart in place there.

## Requirements

- GNOME Shell 48, 49, or 50.
- To see events in the calendar, add at least one calendar through **GNOME Calendar** or an online account in **Settings → Online Accounts**. Litsycal reads from the same calendar backend (Evolution Data Server) that those use.

## Next steps

See **[Getting Started](Getting-Started)** for a tour of the calendar.

## Updating

Pull the latest changes into your clone, then repeat steps 2–4 above. If only `.js`/`.css` files changed (no `schemas/*.xml` changes), you can skip the schema-compile step.
