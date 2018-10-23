## Basics

After you have installed all the [dependencies](Dependencies) needed, you can build dunst:

```bash
# clone the repository
git clone https://github.com/dunst-project/dunst.git
cd dunst

# compile and install
make
sudo make install
```
On Debian systems the preferred method to install is to use [checkinstall](https://wiki.debian.org/CheckInstall) instead of `sudo make install`

```sh
PREFIX=/usr checkinstall # Prefix is necessary to systemclt service installation
sudo dpkg -i dunst_*_amd64.deb # Install generated .deb
```

### Optional `dunstify` binary

```sh
make dunstify
cp -vs $(pwd)/dunstify ~/.local/bin/
```