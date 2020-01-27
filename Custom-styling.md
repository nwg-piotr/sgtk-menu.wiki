You may use the `~/.config/sgtk-menu/style.css` file, or another one, forced with the `-css <filename>` argument, to override some theme settings, e.g.:

```css
#separator {
    margin: 10px
}
#separator {
    margin: 10px;
}
#menu {
    background-color: #a3bfce
}
#submenu {
    background-color: #a3bfce
}
#button {
    background-color: #a3bfce
}
#button:hover {
    background-color: #aeccdd
}
#button:focus {
    background-color: #337eff;
    color: #eee
}
```

Widgets are named as below:

![css-styling](http://nwg.pl/Lychee/uploads/big/784bb206eebcb3d10994cfbf941bc0f1.png)

For styling button bars, the only name available is `#button`.