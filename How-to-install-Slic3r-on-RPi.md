# How to install Slic3r on RPi

The latest versions of prusa3d Slic3r use [Intel Threading Building Blocks](https://www.threadingbuildingblocks.org/).  It you want to install [Prusa3d Slic3r](https://github.com/prusa3d/Slic3r) version 1.34 or later, you must follow those instructions.  The other instructions are for all other versions of Slic3r.

## Installing Prusa3d Slic3r versions before 1.34 or any alexrj version of Slic3r.

Follow these steps in order.  Some steps will take a long time depending on how fast your RPi is.  These steps assume that your RPi is connected to the network and you are logged in to it.

1. Set up.  Use the defaults below or change them.  To use the latest TBB, find the latest Source (tar.gz) from the [TBB releases](https://github.com/01org/tbb/releases).  The version number should probably match the version of the release (the number after the "U").  Change the name and email if you want.
```
SLIC3R_REPO="https://github.com/alexrj/Slic3r.git"
SLIC3R_VERSION="master"
SLIC3R_DIR="~/slic3r"
TBB_RELEASE="https://github.com/01org/tbb/archive/2017_U5.tar.gz"
TBB_DIR="~/tbb"
TBB_VERSION="5"
YOUR_NAME="Your Name"
YOUR_EMAIL="email address"
```
1. Increase swap size to 1000MB so that we have enough memory to compile.
   1. `sudo nano /etc/dphys-swapfile`
   2. Find the line that starts with `CONF_SWAPSIZE=`
   3. Change that line to `CONF_SWAPSIZE=1000`.
   4. `sudo reboot now` to reboot the system.
2. Log in again and then copy and paste all of this:
```
sudo apt-get update
sudo apt-get install git libboost-all-dev libboost-geometry-utils-perl libboost-system-dev libboost-thread-dev git-core build-essential libgtk2.0-dev libwxgtk2.8-dev libwx-perl libmodule-build-perl libnet-dbus-perl cpanminus libextutils-cbuilder-perl gcc-4.7 g++-4.7 libwx-perl libperl-dev

if [ ! -z "${TBB_DIR}" ]; then
cd ${TBB_DIR}
wget ${TBB_RELEASE}
cd tbb*
make tbb CXXFLAGS="-DTBB_USE_GCC_BUILTINS=1 -D__TBB_64BIT_ATOMICS=0"
cd ${TBB_DIR}
mkdir libtbb-dev_${TBB_VERSION}_armhf
cd libtbb-dev_${TB_VERSION}_armhf
mkdir -p usr/local/lib/pkgconfig
mkdir -p usr/local/include
mkdir DEBIAN

cd ${TBB_DIR}/libtbb-dev_${TBB_VERSION}_armhf/DEBIAN
cat > control << EOF
Package: libtbb-dev
Priority: extra
Section: universe/libdevel
Maintainer: ${YOUR_NAME} <${YOUR_EMAIL}>
Architecture: armhf
Version: ${TBB_VERSION}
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

cd ${TBB_DIR}/usr/local/lib
cp ${TBB_DIR}/tbb-*/build/*_release/libtbb.so.2 .
ln -s libtbb.so.2 libtbb.so

cd ${TBB_DIR}/tbb*/include
cp -r serial tbb ~/Downloads/libtbb-dev_4.5-1_armhf/usr/local/include

cd ${TBB_DIR}/libtbb-dev_${TB_VERSION}_armhf/usr/local/lib/pkgconfig
cat > tbb.pc << EOF
# Manually added pkg-config file for tbb - START
prefix=/usr/local
exec_prefix=\${prefix}
libdir=\${exec_prefix}/lib
includedir=\${prefix}/include
Name: tbb
Description: thread building block
Version: ${TBB_VERSION}
Cflags: -I\${includedir} -DTBB_USE_GCC_BUILTINS=1 -D__TBB_64BIT_ATOMICS=0
Libs: -L\${libdir} -ltbb
# Manually added pkg-config file for tbb - END
EOF

cd ${TBB_DIR}
sudo chown -R root:staff libtbb-dev_${TB_VERSION}_armhf
sudo dpkg-deb --build libtbb-dev_${TB_VERSION}_armhf

sudo dpkg -i ${TBB_DIR}/libtbb-dev_${TB_VERSION}_armhf.deb
sudo ldconfig
fi

sudo perl Build.PL
./slic3r.pl --help

If you see slic3r's help page, you have succeeded.