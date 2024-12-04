## Install with package manager

Dunst is available in many package repositories. Chances are you can simply install it with your package manager.
If not, don't worry, it's not hard to build it yourself.

You can check the version of Dunst available with your package manager on [Repology](https://repology.org/project/dunst/versions).

### Optional tools

Dunst comes with it's own script for sending notifications, `dunstify`. This will probably be installed together with dunst. You might find it useful, however, to use a standard tool for that job. If so, install `notify-send`. It can't do everything that dunstify can, but it will work for most things.

## Building it yourself

After you have installed all the [dependencies](../Dependencies) needed, you can build dunst:

```sh
# clone the repository
git clone https://github.com/dunst-project/dunst.git
cd dunst

# compile and install
make
sudo make install
```

On Debian (and derivatives) systems the preferred method to install is to use [checkinstall](https://wiki.debian.org/CheckInstall) instead of `sudo make install`

```sh
PREFIX=/usr checkinstall # Prefix is necessary to systemctl service installation
sudo dpkg -i dunst_*_amd64.deb # Install generated .deb
```

### Optional dunstify binary

Dunstify is enabled by default. To build without dunstify set `DUNSTIFY` to `0`.

```sh
# This builds without dunstify
DUNSTIFY=0 make all
```

Dunstify is then install by `make install` (given that it was not disabled).

### Make parameters

Dunst can be customized by defining environmental variables when invoking make.
The accepted parameters are listed below.

Make sure to run all make calls with the same parameter set.
So when building with `make PREFIX=/usr`, you have to install it with `make PREFIX=/usr install`, too.

| Variable | Values | Default | Description|
|----------|--------|---------|------------|
| DESTDIR             |`<PATH>` | `/`               | Set the destination directory of the installation.|
| PREFIX              |`<PATH>` | `/usr/local`      | Set the prefix of the installation.|
| BINDIR              |`<PATH>` | `${PREFIX}/bin`   | Set the dunst executable's path.|
| DATADIR             |`<PATH>` | `${PREFIX}/share` | Set the path for shared files.|
| BASHCOMPLETIONDIR   |`<PATH>` | `${DATADIR}/bash-completion/completions` | Set the path for installation of bash completion files. |
| FISHCOMPLETIONDIR   |`<PATH>` | `${DATADIR}/fish/vendor_completions.d` | Set the path for installation of fish completion files. |
| ZSHCOMPLETIONDIR    |`<PATH>` | `${DATADIR}/zsh/site-functions`| Set the path for installation of zsh completion files. |
| SYSCONFDIR          |`<PATH>` | `${PREFIX}/etc/xdg`| Set the base directory for system config files. |
| SYSCONFFILE         |`<PATH>` | `${SYSCONFDIR}/dunst/dunstrc`| Set the absolute path to which the default dunstrc shall be installed. |
| SYSCONF\_FORCE\_NEW |`[0/1]`  | `0` (don't overwrite) | Overwrite existing `${SYSCONFFILE}`. |
| MANDIR              |`<PATH>` | `${DATADIR}/man`| Set the prefix of the manpage. |
| SYSTEMD             |`[0/1]`  | _unset_ (autodetect systemd) | Disable/Enable the systemd unit. |
| WAYLAND             |`[0/1]`  | `1` (enabled)| Disable/Enable wayland support. |
| X11                 |`[0/1]`  | `1` (enabled)| Disable/Enable X11 support. |
| DUNSTIFY            |`[0/1]`  | `1` (enabled)| Disable/Enable the libnotify *dunstify* utility. |
| COMPLETIONS         |`[0/1]`  | `1` (enabled)| Disable/Enable installation of shell completions. |
| SERVICEDIR\_SYSTEMD |`<PATH>` | `${PREFIX}/lib/systemd/user`| The path to put the systemd user service file. Unused, if `SYSTEMD=0`. |
| SERVICEDIR\_DBUS    |`<PATH>` | `${DATADIR}/dbus-1/services` | The path to put the dbus service file. |
| EXTRA\_CFLAGS       |`<FLAGS>`| _unset_ | Additional flags for the compiler.|
