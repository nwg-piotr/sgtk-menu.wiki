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
```

Widgets are named as below:

![css-styling](http://nwg.pl/Lychee/uploads/big/784bb206eebcb3d10994cfbf941bc0f1.png)

To customize button bar styling, use names `#bar` and `#button`.

![button=bar-styling](http://nwg.pl/Lychee/uploads/big/ff1c1a8b02e0e3d7217e1d474761a68f.png)

```css
#bar {
    background-color: rgba(86, 100, 138, 0.5);
    padding-top: 20px;
    padding-bottom: 20px;
    padding-left: 10px;
    padding-right: 10px;
}
#button:hover {
    background-color: #8399d3
}
#button:focus {
    background-color: #56648a;
    color: #eee
}
```