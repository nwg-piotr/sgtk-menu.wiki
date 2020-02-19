
**Valid for versions >= 1.3.0**

| Feature / WM (DE) | menu   | dmenu   | grid     | bar   | notes                                     |
| ------------- | ------ | ------- | -------- | ----- | --------------------------------------------- |
| sway          | +      | +       | +        | +     | display at `[-p]`ointer unavailable      |
| i3            | +      | +       | +        | +     |                                               |
| Openbox       | +      | +       | +        | +     |  see tint2 & Openbox below                    |
| FVWM          | +      | +       | +        | +     |                                               |
| dwm           | +      | +       | +        | +     |                               |
| yaxwm 0.1     | +      | +       | +        | +     |                               |
| qtile         | +/-    | +/-     | +/-      | +/-   | primary screen only; `auto_fullscreen` must be set `True`|
| XFCE          | +      | +       | +        | +     |                               |
| GNOME (Xorg)  | +      | +       | +        | +     |                                               |

**(+)** - works well; **(+/-)** - partially works; **(-)** - works wrong / does not work

# Transparency
On every X11 WM you need a compositor like Compton to enable transparency.

# tint2 & Openbox
In Openbox menu / dmenu vertical positioning at the bottom happens to me to be unexpected, if a bottom panel is turned on; remember you can use negative `[-y]` values.