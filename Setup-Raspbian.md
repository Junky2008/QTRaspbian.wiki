# Setup Raspbian
If you haven't followed the [Previous Step](Build QT) please do so.
If you have, you should now have an SD card with Raspbian and the QT Libraries.

## Setup
Connect your Raspberry Pi to a screen, insert the SD card, connect a keyboard and boot it up.

The first time you boot Raspbian, a blue setup screen will show, choose the following options in the menu:

- Expand filesystem
- Enable Camera
- Enable SSH (Advanced options)
- Enable SPI (Advanced options)

Then select finish and reboot the Raspberry Pi. From now on, the Pi does not need to be connected as you can log in with ssh, on your device use `ssh pi@<ipaddress>` to log in.

## Installing drivers
Now login to Raspbian with user: `pi` and password: `raspberry` (default)
Connect the Raspberry Pi to the internet and download the required files:

- `wget http://adafruit-download.s3.amazonaws.com/libraspberrypi-bin-adafruit.deb`
- `wget http://adafruit-download.s3.amazonaws.com/libraspberrypi-dev-adafruit.deb`
- `wget http://adafruit-download.s3.amazonaws.com/libraspberrypi-doc-adafruit.deb`
- `wget http://adafruit-download.s3.amazonaws.com/libraspberrypi0-adafruit.deb`
- `wget http://adafruit-download.s3.amazonaws.com/raspberrypi-bootloader-adafruit-112613.deb`

Install all packages with:

> `dpkg -i -B *.deb`

Disable Accelerated X Framebuffer:

> `sudo mv /usr/share/X11/xorg.conf.d/99-fbturbo.conf ~`

Reboot

> `sudo reboot`

## Enable touchscreen
Enable the touchscreen with the following commands:

> `sudo modprobe spi-bcm2708`<br>
> `sudo modprobe fbtft_device name=adafruitts rotate=90`

To automate this edit `sudo nano /etc/modules` and add the following at the end:

> `spi-bcm2708`<br>
> `fbtft_device`

And edit `sudo nano /etc/modprobe.d/adafruit.conf` and add the following:

> `options fbtft_device name=adafruitts rotate=90 frequency=32000000`

Then reboot the Raspberry Pi. From now on, it is not needed to log on to the Raspberry Pi, as QT will handle this.

[Next Step: Setup QT](Setup QT)