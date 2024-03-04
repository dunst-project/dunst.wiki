Dunst requires these libraries to compile.

gio-2.0
gdk-pixbuf-2.0
glib-2.0
pangocairo 
libnotify
wayland-client
wayland-cursor
x11
xinerama
xext
xrandr
xscrnsaver




This is a list of packages needed to compile dunst for different distributions. If you find that anything is missing, please edit this page accordingly.

- dbus
- libxinerama
- libxrandr
- libxft
- libxss
- libxdg-basedir
- glib
- gdk-pixbuf
- librsvg (runtime dependency of gdk-pixbuf)
- pango/cairo
- libnotify (for dunstify, optional)
- wayland-client (for wayland, optional)
- wayland-cursor (for wayland, optional)

**note: the sections below are out of date**

On Debian and Debian-based distros you'll probably also need the *-dev packages.

## Arch

Available from the AUR as [dunst-git](https://aur.archlinux.org/packages/dunst-git/)

## Debian

Using Debian Jessie, the dependencies are the same as the Ubuntu ones listed below:

```
libdbus-1-dev libx11-dev libxinerama-dev libxrandr-dev libxss-dev libglib2.0-dev libpango1.0-dev libgtk-3-dev libxdg-basedir-dev libnotify-dev
```

## Fedora

```
dbus-devel libX11-devel libXrandr-devel glib2-devel pango-devel gtk3-devel libxdg-basedir-devel libXScrnSaver-devel libnotify-devel
```

## Solus

**Out of date, updates needed:**
Gtk2 was dropped in favour of gtk3

```
libcairo glibc libx11 libxinerama libxdg-basedir pango glib2 libxscrnsaver libxrandr-devel
```

## Ubuntu

### 

```
libdbus-1-dev libx11-dev libxinerama-dev libxrandr-dev libxss-dev libglib2.0-dev libpango1.0-dev libgtk-3-dev libxdg-basedir-dev
```

#### Optional dunstify dependency
```
apt install libnotify-dev
```