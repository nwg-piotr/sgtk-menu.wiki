# Arch Linux

Install [sgtk-menu](https://aur.archlinux.org/packages/sgtk-menu) from AUR.

PKGBUILD for the development version:

```bash
# Maintainer: Piotr Miller <nwg.piotr@gmail.com>

pkgname=sgtk-menu-git
pkgver=0.8.0.r2.ge96733a
pkgrel=1
pkgdesc="GTK menu for sway, i3 and some floating WMs (development version)"
arch=('x86_64')
url="https://github.com/nwg-piotr/sgtk-menu"
license=('GPL3')
conflicts=('sgtk-menu')
provides=('sgtk-menu')
depends=('gtk3' 'python' 'python-gobject' 'python-cairo' 'python-i3ipc')
optdepends=('python-pynput: for positioning in floating window managers')

source=("git+https://github.com/nwg-piotr/sgtk-menu.git")
md5sums=('SKIP')

pkgver() {
  cd sgtk-menu
  git describe --long --tags | sed 's/^v//;s/\([^-]*-g\)/r\1/;s/-/./g'
}

package() {
  cd sgtk-menu
  /usr/bin/python setup.py install --root="$pkgdir/" --optimize=1
  install -D -m 755 dist/sgtk-menu-arch "$pkgdir"/usr/bin/sgtk-menu
  install -D -m 755 dist/sgtk-bar-arch "$pkgdir"/usr/bin/sgtk-bar
}

``` 

# Other distributions

1. Make sure you have installed all the dependencies:

- gtk3
- python (python3) >= 3.4
- python-gobject
- python-cairo | python-cairocffi
- python-i3ipc
- python-pynfo: *optionally for use in floating WMs; if the package is unavailable for your Linux distro, you may install `pynfo` with PIP*

2. download and unpack a tarball from the [latest release](https://github.com/nwg-piotr/sgtk-menu/releases/latest);
3. edit the script below according to your python version and path, save as `sgtk-menu`, make executable and copy to your bin folder:

```bash
#!/usr/bin/env bash

cd /path/to/unpacked/folder/sgtk-menu/sgtkmenu
exec /usr/bin/python3 sgtk-menu.py "$@"
```

4. edit the code below according to your python version and path, save as `sgtk-bar`, make executable and copy to your bin folder:

```bash
#!/usr/bin/env bash

cd /path/to/unpacked/folder/sgtk-menu/sgtkmenu
exec /usr/bin/python3 sgtk-bar.py "$@"
```
# Launching

## Sample sway key binding:

```bash
bindsym mod1+F1 exec sgtk-menu -f -a
```

## Sample i3 key binding:

```bash
bindsym Mod1+F1 exec --no-startup-id sgtk-menu -f -af appendix-i3
```

## As a replacement to Openbox menu

You need to edit the mouse right click binding, e.g. like this:

```xml
<mousebind action="Press" button="Right">
  <action name="Execute">
    <command>sgtk-menu -f -af appendix-ob</command>
  </action>
</mousebind>
```

See Commands for more options.