
**Valid for versions >= 1.2.5**

| Feature / WM (DE) | menu   | dmenu   | grid     | bar   | notes                                         |
| ------------- | ------ | ------- | -------- | ----- | --------------------------------------------- |
| sway          | +      | +       | +        | +     | Overlay mode - display menu at `[-p]`ointer unavailable |
| i3            | +      | +       | +        | +     |                                               |
| dwm           | +      | +       | +        | +     |                                               |
| Openbox       | +      | +       | +        | +     |                                               |
| FVWM          | +      | +       | +        | +     |                                               |
| yaxwm 0.1     | +/-    | +/-     | +        | +     | on secondary display menu/dmenu always centered horizontally |
| qtile         | -      | -       | -        | -     |                                               |
| XFCE          | +/-    | +/-     | +        | +     | `[-y]` menu/dmenu margin takes unexpected values|
| GNOME         | -      | -       | +        | +     |                                               |

**(+)** - works well; **(+/-)** - partially works; **(-)** - works wrong / does not work

On every X11 WM you need a compositor to enable transparency.