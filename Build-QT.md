# Build QT

QT will be built for ARM to enable you to make projects for the Raspberry Pi.

## prerequisites
You should have installed QTcreator, if you haven't please do so with:

> `sudo apt-get install qtcreator`

If you are running a 64 bit OS please install ia32-libs:

> `sudo apt-get install ia32-libs`

## download
Create a folder in witch QT can be build, the example uses `~/opt`

    cd ~
    mkdir opt
    cd opt

Then download the files:
- latest Raspbian image

> [`raspbian`](https://www.raspberrypi.org/downloads/)

- Toolchain

> `wget https://www.dropbox.com/s/sl919ly0q79m1e6/gcc-4.7-linaro-rpi-gnueabihf.tbz`

- Cross-compile library

> `git clone https://gitorious.org/cross-compile-tools/cross-compile-tools.git`

- QT5

> `git clone https://gitorious.org/qt/qt5.git`

Unpack and initialize:

> `tar -xf gcc-4.7-linaro-rpi-gnueabihf.tbz`<br>
> `cd qt5`<br>
> `./init-repository`

If you are behind a firewall please use:

> `sed -i 's/git:/https:git./' .gitmodules`<br>
> `./init-repository -f`

Now mount the raspbian image:

> `sudo mkdir /mnt/rasp-pi-rootfs`<br>
> `sudo mount -o loop,offset=62914560 2015-02-16-raspbian-wheezy.img /mnt/rasp-pi-rootfs`

## Building
To build QT, first the toolchain should be configured:

> `cd ~/opt/cross-compile-tools`<br>
> `sudo ./fixQualifiedLibraryPaths /mnt/rasp-pi-rootfs/ ~/opt/gcc-4.7-linaro-rpi-gnueabihf/bin/arm-linux-gnueabihf-gcc`

Then QTBase should be built:

> `cd ~/opt/qt5/qtbase`<br><br>
> `./configure -opengl es2 -device linux-rasp-pi-g++ -device-option CROSS_COMPILE=~/opt/gcc-4.7-linaro-rpi-gnueabihf/bin/arm-linux-gnueabihf- -sysroot /mnt/rasp-pi-rootfs -opensource -confirm-license -optimized-qmake -reduce-exports -release -make libs -prefix /usr/local/qt5pi`<br><br>
> `make -j 4`<br>
> `sudo make install`

Now that the QTBase is build we can build the modules, all modules can be build the same way, the following are recomended: `qtimageformats`, `qtsvg`, `qtscript`, `qtxmlpatterns`, `qtdeclarative`, `qtsensors`, `qt3d`, `qtgraphicaleffects`, `qtlocation`

To build a module:

> `cd qtimageformates`<br>
> `/mnt/rasp-pi-rootfs/usr/local/qt5pi/bin/qmake .`<br>
> `make -j 4`<br>
> `sudo make install`

Now QT is build, the qt5pi folder should be copied to your filesystem:

> `sudo cp -r /mnt/rasp-pi-rootfs/usr/local/qt5pi /usr/local`

Then unmount the image and write it to your sdcard (I use DiskImageWriter)

> `sudo umount /mnt/rasp-pi-rootfs`

[Next Step: Setup Raspbian](Setup Raspbian)