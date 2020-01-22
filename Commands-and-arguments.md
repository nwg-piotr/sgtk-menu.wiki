The sgtk-menu package provides two commands:

- `sgtk-menu` - displays the system menu, organized in categories, w/ optional favourites (most used entries) above and a custom menu below
- `sgtk-bar` - displays a custom menu as a button bar

# sgtk-menu

```text
$ sgtk-menu -h
usage: sgtk-menu [-h] [-b | -c] [-f | -fn FN] [-a | -af AF] [-n] [-l L] 
                 [-s S] [-w W] [-d D] [-o O] [-t T] [-y Y] [-css CSS]

GTK menu for sway, i3 and some floating WMs

optional arguments:
  -h, --help        show this help message and exit
  -b, --bottom      display menu at the bottom (sway & i3 only)
  -c, --center      center menu on the screen (sway & i3 only)
  -f, --favourites  prepend 5 most used items
  -fn FN            prepend <FN> most used items
  -a, --append      append custom menu from ~/.config/sgtk-menu/appendix
  -af AF            append custom menu from ~/.config/sgtk-menu/<AF>
  -n, --no-menu     skip menu, display appendix only
  -l L              force language (e.g. "de" for German)
  -s S              menu icon size (min: 16, max: 48, default: 20)
  -w W              menu width in px (integer, default: screen width / 8)
  -d D              menu delay in milliseconds (default: 100; sway & i3 only)
  -o O              overlay opacity (min: 0.0, max: 1.0, default: 0.3; sway 
                    & i3 only)
  -t T              sway submenu lines limit (default: 30)
  -y Y              y offset from edge to display menu at (sway & i3 only)
  -css CSS          use alternative ~/sgtk-menu/<CSS> style sheet instead 
                    of style.css
```

# sgtk-bar

```text
$ sgtk-bar -h
usage: sgtk-bar.py [-h] [-bf BF] [-bw BW] [-bh BH] [-b | -t] [-x X] [-y Y] 
                   [-v] [-p P] [-s S] [-d D] [-o O] [-css CSS]

Button bar for sgtk-menu

optional arguments:
  -h, --help      show this help message and exit
  -bf BF          build from file (default: ~/.config/sgtk-menu/exit)
  -bw BW          minimum button width (default: 90)
  -bh BH          minimum button height (default: 90)
  -b, --bottom    display bar at the bottom
  -t, --top       display bar at the top
  -x X            horizontal offset from edge
  -y Y            vertical offset from edge
  -v, --vertical  arrange buttons vertically
  -p P            button padding (default: 20)
  -s S            icon size (min: 16, max: 48, default: 32)
  -d D            bar delay in milliseconds (default: 100; sway & i3 only)
  -o O            overlay opacity (min: 0.0, max: 1.0, default: 0.3)
  -css CSS        use alternative ~/.config/sgtk-menu/<CSS> style sheet
                  instead of style.css
```

