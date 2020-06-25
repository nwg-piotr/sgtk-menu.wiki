Since v1.4 it's possible to create sgtk-dmenu and sgtk-menu from stdin. This creates a possibility to use them together with own scripts to create dynamic content.

*Example:*

`printf "neofetch\ngtop\nsome-other-command" | sgtk-dmenu`

![picture](http://nwg.pl/Lychee/uploads/big/b8955a0b6bf9b931a0774c33a7bf1ca7.png)

For sgtk-menu the stdin input must produce a valid json [template](https://github.com/nwg-piotr/sgtk-menu/wiki/Templates). The "name" and "exec" fields are madatory. The "icon" field is optional.

*Example:*

`$ cat ~/path/to/template | sgtk-menu`

*Example:*

`$ echo '[{"name":"Reload","exec":"swaymsg reload","icon":"reload"},{"name":"Exit","exec":"swaymsg exit"}]' | sgtk-menu`

*Example:*

```python
# !/usr/bin/env python3

# Simple script to find all downloaded pdf files and display sgtk-menu to open them with Evince

from pathlib import Path

line = '['
for path in Path('/home/piotr/Downloads').rglob('*.pdf'):
    line += '{'
    line += '"name": "%s", "exec": "evince \\"%s\\"", "icon": "evince"' % (path, path)
    line += '},'
# strip trailing comma
line = line[:-1]
line += ']'
print(line)
```

![picture](http://nwg.pl/Lychee/uploads/big/0ae50f3371eb593a7f1532d3859ea188.png)