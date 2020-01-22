When you start either `sgtk-menu` or `sgtk-bar` command, it first searches your `~/.config/sgtk-menu` folder. If one of default menus is not found, it's being recreated, so you may safely delete them to restore defaults. Default menus are json-formatted files:

Default appendices:

- appendix | *preconfigured for sway
- appendix-i3
- appendix-ob

Default Exit button bars:

- exit | *preconfigured for sway*
- exit-i3
- exit-ob

If you only use a single window manager, you may adjust `appendix` end `exit` to your taste and forget other menus. Otherwise you need to use the `-af <filename>` argument for menus and `-bf <filename>` for button bars.

# Appendix

Default `appendix-ob`, designed for Openbox, creates a 2-items long menu:

```json
[
  {
    "name": "Reconfigure",
    "exec": "openbox --reconfigure",
    "icon": "openbox"
  },
  {
    "name": "Exit",
    "exec": "sgtk-bar -bf exit-ob",
    "icon": "exit"
  }
]
```
- `name` - the item name to display
- `exec` - command to execute
- `icon` - system icon name or full path to an .svg file

The second item executes `sgtk-bar` created from the `exit-ob` file content.

# Button bar

Default button bar for sway (`exit`) creates 4 buttons, and displays them horizontally in the center of the screen:

```json
[
  {
    "name": "Lock",
    "exec": "swaylock -f -c 000000",
    "icon": "lock"
  },
  {
    "name": "Logout",
    "exec": "swaymsg exit",
    "icon": "exit"
  },
  {
    "name": "Reboot",
    "exec": "systemctl reboot",
    "icon": "reload"
  },
  {
    "name": "Shutdown",
    "exec": "systemctl -i poweroff",
    "icon": "window-close"
  }
]
```
