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

Similar to the steps above but with the installation of TBB.  If this doesn't work, try the steps above for an older version first!  These instructions are taken from https://www.theimpossiblecode.com/blog/intel-tbb-on-raspberry-pi/

Follow these steps in order.  Some steps will take a long time depending on how fast your RPi is.  These steps assume that your RPi is connected to the network and you are logged in to it.

1. Increase swap size to 1000MB so that we have enough memory to compile.
   1. `sudo nano /etc/dphys-swapfile`
   2. Find the line that starts with `CONF_SWAPSIZE=`
   3. Change that line to `CONF_SWAPSIZE=1000`.
   4. `sudo reboot now` to reboot the system.
2. `sudo apt-get update` to update all packages.
3. `sudo apt-get install git libboost-all-dev libboost-geometry-utils-perl libboost-system-dev libboost-thread-dev git-core build-essential libgtk2.0-dev libwxgtk2.8-dev libwx-perl libmodule-build-perl libnet-dbus-perl cpanminus libextutils-cbuilder-perl gcc-4.7 g++-4.7 libwx-perl libperl-dev` to install necessary packages.
4. `cd ~` to return to home directory.
5. `git clone https://github.com/prusa3d/Slic3r.git` (change `alexrj` to `prusa3d` if you prefer the prusa3d slic3r.
6. `cd Slic3r`
7. `wget https://github.com/01org/tbb/archive/2017_U5.tar.gz` to get the TBB source code.  That is the latest at time of writing.  If you want to try a later one, go to https://github.com/01org/tbb/releases and get the newest "source code (tar.gz)" available.
8. `cd tbb-2017_U5` to go to the TBB directory.  If you downloaded a different TBB source, go to that directory.
9. `make tbb CXXFLAGS="-DTBB_USE_GCC_BUILTINS=1 -D__TBB_64BIT_ATOMICS=0"`.
10. Copy and paste all this (change the directory name if you didn't use the TBB source version above):
    ```
    cd ~/Slic3r
    mkdir libtbb-dev_5_armhf
    cd libtbb-dev_5_armhf
    mkdir -p usr/local/lib/pkgconfig
    mkdir -p usr/local/include
    mkdir DEBIAN
    ```
11. Now make the control file.  Copy and paste all this (change the name and email address and version if you want):
    ```
    cd DEBIAN
    cat > control << EOF
    Package: libtbb-dev
    Priority: extra
    Section: universe/libdevel
    Maintainer: Your Name <email address>
    Architecture: armhf
    Version: 5
    Homepage: http://threadingbuildingblocks.org/
    Description: parallelism library for C++ - development files
     TBB is a library that helps you leverage multi-core processor
     performance without having to be a threading expert. It represents a
     higher-level, task-based parallelism that abstracts platform details
     and threading mechanism for performance and scalability.
     .
     (Note: if you are a user of the i386 architecture, i.e., 32-bit Intel
     or compatible hardware, this package only supports Pentium4-compatible
     and higher processors.)
     .
     This package includes the TBB headers, libs and pkg-config
    EOF
    ```
12. Insert the library:
```
cd ../usr/local/lib
cp ../../../../tbb-*/build/*_release/libtbb.so.2 .
ln -s libtbb.so.2 libtbb.so
13. Insert the headers:
```
cd ~/Slic3r/tbb*/include
cp -r serial tbb ~/Slic3r-latest/libtbb*/usr/local/include
```
14. Insert pkgconfig
cd ~/Slic3r/libtbb*/usr/local/lib/pkgconfig
cat > tbb.pc << EOF
# Manually added pkg-config file for tbb - START
prefix=/usr/local
exec_prefix=${prefix}
libdir=${exec_prefix}/lib
includedir=${prefix}/include
Name: tbb
Description: thread building block
Version: 5
Cflags: -I${includedir} -DTBB_USE_GCC_BUILTINS=1 -D__TBB_64BIT_ATOMICS=0
Libs: -L${libdir} -ltbb
# Manually added pkg-config file for tbb - END
EOF

15. Build the package, with correct ownership:
```
cd ~/Slic3r
sudo chown -R root:staff libtbb*
sudo dpkg-deb --build libtbb*
```

16. Install the package
```
sudo dpkg ~/Slic3r/libtbb*.deb

cd ~/Downloads/tbb44_20160526oss/include
cp -r serial tbb ~/Downloads/libtbb-dev_4.5-1_armhf/usr/local/include
7. `sudo perl Build.PL` to build Slic3r.  This may take 1-2 hours.
8. `./slic3r.pl --help`


