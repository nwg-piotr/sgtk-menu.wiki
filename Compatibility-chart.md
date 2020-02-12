
**Valid for versions >= 1.2.5**

| Feature / WM (DE) | menu   | dmenu   | grid     | bar   | notes                                         |
| ------------- | ------ | ------- | -------- | ----- | --------------------------------------------- |
| sway          | +      | +       | +        | +     | Overlay mode - display menu at `[-p]`ointer unavailable |
| i3            | +      | +       | +        | +     |                                               |
| Openbox       | +      | +       | +        | +     |                                               |
| FVWM          | +      | +       | +        | +     |                                               |
| yaxwm 0.1     | +/-    | +/-     | +        | +     | More testing needed                           |
| qtile         | -      | -       | -        | -     |                                               |
| XFCE          | +/-    | +/-     | +        | +     | `[-y]` margin takes unexpected values           |
| GNOME         | -      | -       | +        | +     |                                               |

**(+)** - works well; **(+/-)** - partially works; **(-)** - works wrong / does not work

On every X11 WM you need a compositor to enable transparency.