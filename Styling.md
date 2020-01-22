# Styling

You may use the `~/.config/sgtk-menu/style.css` file, or another one, forced with the `-css <filename>` argument, to override some theme settings, e.g.:

```css
#separator {
    margin: 10px;
}
#button:hover {
    border-top: 1px solid #aaa;
    border-left: 1px solid #aaa;
    border-right: 1px solid #111;
    border-bottom: 1px solid #111
}
```

Widgets are named as below:

![css-styling](http://nwg.pl/Lychee/uploads/big/3e2faa61abc70c89e277b7a54aa8e392.png)

For styling button bars, the only name available is `#button`.