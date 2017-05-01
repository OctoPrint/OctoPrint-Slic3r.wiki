# How to install Slic3r on RPi

The latest versions of prusa3d Slic3r use [Intel Threading Building Blocks](https://www.threadingbuildingblocks.org/).  It you want to install [Prusa3d Slic3r](https://github.com/prusa3d/Slic3r) version 1.34 or later, you must follow those instructions.  The other instructions are for all other versions of Slic3r.

## Installing Prusa3d Slic3r versions before 1.34 or any alexrj version of Slic3r.

Follow these steps in order.  Some steps will take a long time depending on how fast your RPi is.  These steps assume that your RPi is connected to the network and you are logged in to it.

1. Increase swap size to 1000MB so that we have enough memory to compile.
   1. `sudo nano /etc/dphys-swapfile`
   2. Find the line that starts with `CONF_SWAPSIZE=`
   3. Change that line to `CONF_SWAPSIZE=1000`.
   4. `sudo reboot now` to reboot the system.
2. `sudo apt-get update` to update all packages.
3. `sudo apt-get install git libboost-all-dev libboost-geometry-utils-perl libboost-system-dev libboost-thread-dev git-core build-essential libgtk2.0-dev libwxgtk2.8-dev libwx-perl libmodule-build-perl libnet-dbus-perl cpanminus libextutils-cbuilder-perl gcc-4.7 g++-4.7 libwx-perl libperl-dev` to install necessary packages.
4. `cd ~` to return to home directory.
5. `git clone https://github.com/alexrj/Slic3r.git` (change `alexrj` to `prusa3d` if you prefer the prusa3d slic3r.
6. `cd Slic3r`
7. `git checkout version_1.33.8` only if using prusa3d Slic3r.
8. `sudo perl Build.PL` to build Slic3r.  This may take 1-2 hours.
9. `./slic3r.pl --help`

If you see slic3r's help page, you have succeeded.

## Installing Prusa3d Slic3r versions 1.34 or later.

1. First try the steps above for installing prusa3d version 1.33.8.  If that doesn't work, this certainly won't!