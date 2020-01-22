When you start either `sgtk-menu` or `sgtk-bar` command, it first searches your `~/.config/sgtk-menu` folder. If one of default menus is not found, it's being recreated. Default menus are json-formatted files:

Default appendices:

- appendix | *preconfigured for sway
- appendix-i3
- appendix-ob

Default Exit button bars:

- exit | *preconfigured for sway*
- exit-i3
- exit-ob

If you only use a single window manager, you may adjust `appendix` end `exit` to your taste and forget other menus. Otherwise you need to use the `-af <filename>` argument for menus and `-bf <filename>` for button bars.