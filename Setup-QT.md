# Setup QT
In the [Previous Step](Setup Raspbian) you have setup Raspbian and you can log on to it remotely with SSH. The ipaddress used for this is important in this step. In the examples `10.0.0.1` will be used.

## Adding the Compiler
Start QTCreator on your host computer and open the options (Tools->options). Select `Build & Run` and select the `Compilers` tab.

Add a `GCC` compiler and rename it to (for example)`ARM_GCC`.

Enter `~/opt/gcc-4.7-linaro-rpi-gnueabihf/bin/arm-linux-gnueabihf-g++` as Compiler path and save.

## Adding QT Versions
Select the `QT Versions` tab and add a new QT version. Browse to `/usr/local/qt5pi/bin` and select `qmake`.

Apply the new settings.

## Adding a Device
Select `Devices` in the list to the left in the options screen and add a new Generic Linux Device.

Rename it to Raspberry Pi and enter the following settings:

Host name: `10.0.0.1` (The ipaddress of the Raspberry Pi)
Username: `pi`
Password: `raspberry` (Or other if changed)

Test the connection and save the device

## Adding a Kit
Select `Build & Run` and choose the tab `Kits`.

Add a new Kit and rename it (for example) `QT5PI`. Select The Raspberry Pi as Device, the ARM_GCC as compiler and the qt5pi as QT version. Save the settings and reboot QTCreator.

[Next Step: Test](Test)