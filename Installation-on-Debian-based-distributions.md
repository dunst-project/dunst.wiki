first of all, install dependencies (package names may vary)

`sudo apt-get install libxss-dev libdbus-1-dev libxinerama-dev git`

download, extract and build iniparser (if youre distribution provides a package for iniparser you can follow the normal manual installation described [here](http://knopwob.github.com/dunst)

`wget http://ndevilla.free.fr/iniparser/iniparser-3.1.tar.gz`

`tar -xvf iniparser-3.1.tar.gz`

`cd iniparser`

`make`

`cd ..`

clone dunst repo

`git clone http://github.com/knopwob/dunst`

`cd dunst`

edit config.mk and append this to the line beginning with "INCS = -I${X11INC}..."

`-I/path/to/iniparser/src`

and this to the next line (beginning with "LIBS = -L${X11LIB"):

`-L/path/to/iniparser`

Note that the first points to iniparser/src and the second one only to iniparser.

after that you should be able to run

`make`

`sudo make install`

or

`make`

`sudo checkinstall`

or however you manage your self compiled programs.