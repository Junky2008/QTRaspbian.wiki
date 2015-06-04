# Test
In the [Previous Step](Setup QT) you have configured QTCreator to use the ARM compiler for the Raspberry Pi device. Next we will test if everything works as expected.

To use the configuration from the Raspberry Pi, The image you have made needs to be mounted.

> `sudo mount -o loop,offset=62914560 2015-02-16-raspbian-wheezy.img /mnt/rasp-pi-rootfs`

First download the test files in this repository:

> `git clone https://github.com/Junky2008/QTRaspbian.git`

Open the Pitest project in QTCreator. Select QT5PI as Kit.

Build the project.

Enter the project settings and configure the `Run` step of the Kit.

Here a few settings should be added. First in the `Run` step add the Arguments: `-platform linuxfb:fb=/dev/fb1`

Then add the following variables to the `Run Environment` step:

> `QT_QPA_EVDEV_TOUCHSCREEN_PARAMETERS` `rotate=90`<br>
> `QT_QPA_EGLFS_WIDTH` `320`<br>
> `QT_QPA_EGLFS_HEIGHT` `240`<br>
> `QT_QPA_EGLFS_PHYSICAL_WIDTH` `57`<br>
> `QT_QPA_EGLFS_PHYSICAL_HEIGHT` `45`

Now run Pitest. On your Raspberry Pi the application should start and you should be able to use the buttons.

## Now you
If you start your own project for the Raspberry Pi, There is another setting important. In the `.pro` file of your project, add:

> `target.path = /home/pi/programs/$${TARGET}/bin`<br>
> `INSTALLS += target`

This will make sure the application is transfered to the Raspberry Pi.

## Without QTCreator

If you want to run the application without QTCreator, login to the Raspberry Pi. Set the environment variables:

> `export QT_QPA_EVDEV_TOUCHSCREEN_PARAMETERS=rotate=90`<br>
> `export QT_QPA_EGLFS_WIDTH=320`<br>
> `export QT_QPA_EGLFS_HEIGHT=240`<br>
> `export QT_QPA_EGLFS_PHYSICAL_WIDTH=57`<br>
> `export QT_QPA_EGLFS_PHYSICAL_HEIGHT=45`

Enter the directory of the program:

> `cd ~/programs/Pitest/bin`

And run the program:

> `./Pitest -platform linuxfb:fb=/dev/fb1`