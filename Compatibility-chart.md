
**Valid for versions >= 1.2.5**

| Feature / WM (DE) | menu   | dmenu   | grid     | bar   | notes                                         |
| ------------- | ------ | ------- | -------- | ----- | --------------------------------------------- |
| sway          | +      | +       | +        | +     | Overlay mode - display menu at `[-p]`ointer unavailable |
| i3            | +      | +       | +        | +     |                                               |
| Openbox       | +      | +       | +        | +     |                                               |
| FVWM          | +      | +       | +        | +     |                                               |
| dwm           | +      | +       | +        | +     | *see notes below                              |
| yaxwm 0.1     | +      | +       | +        | +     | *see notes below                              |
| qtile         | -      | -       | -        | -     |                                               |
| XFCE          | +/-    | +/-     | +        | +     | `[-y]` menu/dmenu margin takes unexpected values|
| GNOME         | -      | -       | +        | +     |                                               |

**(+)** - works well; **(+/-)** - partially works; **(-)** - works wrong / does not work

# Transparency
On every X11 WM you need a compositor like Compton to enable transparency.

# dwm, yaxwm
For proper positioning of menu / dmenu on secondary display, you need to set the `DESKTOP_SESSION` variable. It means: run the window manager from a Desktop Manager.

```text
$ printenv
(...)
DESKTOP_SESSION=/usr/share/xsessions/dwm
```