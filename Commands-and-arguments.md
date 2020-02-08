The sgtk-menu package provides three commands:

- `sgtk-menu` - displays the system menu, organized in categories, w/ optional favourites (most used entries) above and a custom menu below;
- `sgtk-dmenu` (beta) - displays the menu of commands found in `$PATH`, and optionally a custom menu below;
- `sgtk-bar` - displays a custom menu as a button bar;
- `sgtk-grid` - displays a GNOME-like application grid.

# sgtk-menu

- `[-b, --bottom]` - display menu at the bottom (sway & i3 only)
- `[-c, --center]` - center menu on the screen (sway & i3 only)
- `[-f, --favourites]` - prepend 5 most used items | *On top of the menu*
- `[-fn FN]` - prepend `<FN>` most used items | *On top of the menu*
- `[-a, --append]` - append custom menu from ~/.config/sgtk-menu/appendix | *Default `appendix` file runs the Exit menu bar w/ commands suitable for sway on Arch Linux; this way you can use a predefined file for i3 / OB or your custom one.*
- `[-af AF]` - append custom menu from ~/.config/sgtk-menu/`<AF>` | *Custom, json-formatted menu file, see [Templates](https://github.com/nwg-piotr/sgtk-menu/wiki/Templates).*
- `[-n, --no-menu]` - skip menu, display appendix only | *In case you'd like to display your custom menu only*
- `[-l L]` - force language (e.g. "de" for German) | *Omit auto-detected system language*
- `[-s S]` - menu icon size (min: 16, max: 48, default: 20)
- `[-w W]` - menu width in px (integer, default: screen width / 8)
- `[-d D]` - menu delay in milliseconds (default: 100; sway & i3 only) | *Wait for the overlay window to appear, before displaying the menu; increase default value if the menu doesn't position properly on your machine.*
- `[-o O]` - overlay opacity (min: 0.0, max: 1.0, default: 0.3; sway & i3 only)
- `[-t T]` - sway submenu lines limit (default: 30) | *On sway 1.2 Gtk.Menu partially freezes if the menu height exceeds the screen height; this is to override the issue; if 30 lines don't fit in your screen, decrease the value*
- `[-y Y]` - y offset from edge to display menu at (sway & i3 only) | *E.g. in case you'd like the menu not to cover the panel*
- `[-css CSS]` - use alternative ~/sgtk-menu/<CSS> style sheet instead of style.css | *Override some theme settings*

# sgtk-bar

- `[-bf BF]` - build from file (default: ~/.config/sgtk-menu/exit) | *Default `exit` file runs the Exit menu bar w/ commands suitable for sway on Arch Linux; this way you can use a predefined file for i3 / OB or your custom one.*
- `[-bw BW]` - minimum button width (default: 90)
- `[-bh BH]` - minimum button height (default: 90)
- `[-b, --bottom]` - display bar at the bottom
- `[-t, --top]` - display bar at the top
- `[-x X]` - horizontal offset from edge
- `[-y Y]` - vertical offset from edge
- `[-v, --vertical]` - arrange buttons vertically
- `[-p P]` - button padding (default: 20)
- `[-s S]` - icon size (min: 16, max: 48, default: 32)
- `[-d D]` - bar delay in milliseconds (default: 100; sway & i3 only) | *Wait for the overlay window to appear, before displaying the bar; increase default value if the bar doesn't position properly on your machine.*
- `[-o O]` - overlay opacity (min: 0.0, max: 1.0, default: 0.3) | *In case of the bar, the overlay window opacity works for all window managers*
- `[-css CSS]` - use alternative ~/.config/sgtk-menu/<CSS> style sheet instead of style.css  | *Override some theme settings*

# sgtk-dmenu

- `[-b, --bottom]` - display menu at the bottom (sway & i3 only)
- `[-c, --center]` - center menu on the screen (sway & i3 only)
- `[-a, --append]` - append custom menu from ~/.config/sgtk-menu/appendix
- `[-af AF]` - append custom menu from ~/.config/sgtk-menu/`<AF>`
- `[-s S]` - menu icon size (min: 16, max: 48, default: 20)
- `[-w W]` - menu width in px (integer, default: screen width / 8)
- `[-d D]` - menu delay in milliseconds (default: 100; sway & i3 only)
- `[-o O]` - overlay opacity (min: 0.0, max: 1.0, default: 0.3; sway & i3 only)
- `[-t T]` - lines limit (default: 20)
- `[-y Y]` - y offset from edge to display menu at (sway & i3 only)
- `[-css CSS]` - use alternative ~/.config/sgtk-menu/<CSS> style sheet instead of style.css

# sgtk-grid

**New in version 1.2.0, beta!**

*This command comes together with the `~/.config/sgtk-menu/grid.css` style sheet, which overrides your theme settings, for the UI to look similar to the GNOME application grid. You can edit the style or leave the file empty to use your theme styling. If you just delete the file, it'll be recreated w/ default values.*

- `[-c C]` - number of grid columns (default: 6)
- `[-t T]` - top margin width in px (default: 30)
- `[-b B]` - bottom margin width in px (default: 15)
- `[-f]` - prepend 1 row of favourites (most used items)
- `[-fn FN]` - prepend `<FN>` rows of favourites
- `[-d D]` - window delay in milliseconds (default: 50; i3 only)
- `[-l L]` - force language (e.g. "de" for German)
- `[-s S]` - menu icon size (min: 16, max: 96, default: 72)
- `[-o O]` - overlay opacity (min: 0.0, max: 1.0, default: 0.9)
- `[-css CSS]` - use alternative ~/.config/sgtk-menu/<CSS> style sheet instead of grid.css

## Positioning (concerns sgtk-menu and sgtk-dmenu command)

On sway and i3 the default menu position it top left corner. Use `-b` or `-c` to place it at the bottom or in the center of the screen. Use `[-y <Y>]` argument to add a vertical offset from the edge. On floating WMs the `-b` and `-c` arguments will be ignored. The menu position will always follow the mouse pointer, provided that you installed the python-pynput package.