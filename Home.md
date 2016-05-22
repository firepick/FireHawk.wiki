
## Intro ( WIKI IS A WIP )

The minimal optimized OS and Yocto meta for FirePick systems utilizing Raspberry Pi Models 2 and 3

This project provides [FirePick][1] users and developers the possibility to install a minimal optimized operating system on their Raspberry Pi. The project also encompasses a Yocto [firehawk-meta][2] which provides users with the ability to fully customize their FireHawk OS, see the [Yocto Getting Started Guide][3]

The Following FirePick specific packages installed in the image by default are:

- `FireSight`
- `firenodejs`&trade;
- `FireStep`

External packages installed in the image are as follows:
//TODO

## Features
 
 - Boots in less than 15 seconds
 - Can fit on a 2GB SD card
 - Install includes NTP to keep time
 - Many locations including /tmp are mounted as tmpfs to improve speed
 - No clutter and bloatware included, you only get the bare essential packages
 - 40 MB total RAM usage
 - Native WiFi support for usb dongles or the RPi 3 integrated WiFi

### To be added
 - NEON + VFP4 Optimized OpenCV
 - include fake-hwclock to save time on shutdown and bootup
 - Option to install root to USB drive instead of a SD Card
 - RPi Zero support

## Requirements
 - A Raspberry Pi Model 2B or 3
 - SD card of at least 2GB
 - A working Ethernet connection
 - A Raspberry Pi CSI Camera
 - `Optional:` FireStep compatible motion control board needed to interface machine with steppers

 _**Note:** The Raspberry Pi CSI Camera is needed for firenodejs to run properly. It is recommended that you install it on your Pi before starting the install process._

//Add link to camera stuff

## Writing the installer to the SD card
### Obtaining installer files on Windows and Mac
Installer archive is around **17MB** and contains all firmware files and the installer.

Go to [our latest release page](https://github.com/debian-pi/raspbian-ua-netinst/releases/latest) and download the .zip file.

Format your SD card as **FAT32** (MS-DOS on _Mac OS X_) and extract the installer files in.

_**Note:** If you get an error saying it can't mount /dev/mmcblk0p1 on /boot then the most likely cause is that you're using exFAT instead of FAT32._

Try formatting the SD card with this tool: https://www.sdcard.org/downloads/formatter_4/

### Alternative method for Mac, writing image to SD card
Prebuilt image is around **17MB** bzip2 compressed and **64MB** uncompressed. It contains the same files as the .zip but is more convenient for Mac users.

Go to [our latest release page](https://github.com/debian-pi/raspbian-ua-netinst/releases/latest) and download the .img.bz2 file.

Extract the .img file from the archive with `bunzip2 raspbian-ua-netinst-<latest-version-number>.img.bz2`.  
Find the _/dev/diskX_ device you want to write to using `diskutil list`. It will probably be 1 or 2.  

To flash your SD card on Mac:

    diskutil unmountDisk /dev/diskX
    sudo dd bs=1m if=/path/to/firehawk-ua-netinst-<latest-version-date>.img of=/dev/rdiskX
    diskutil eject /dev/diskX

_**Note:** the **r** in the of=/dev/rdiskX part on the dd line which should speed up writing the image considerably._

### SD card image for Linux
Prebuilt image is around **11MB** xz compressed and **64MB** uncompressed. It contains the same files as the .zip but is more convenient for Linux users.

Go to [our latest release page](https://github.com/debian-pi/raspbian-ua-netinst/releases/latest) and download the .img.xz file.

To flash your SD card on Linux:

    xzcat /path/to/firehawk-ua-netinst-<latest-version-date>.img.xz > /dev/sdX

Replace _/dev/sdX_ with the real path to your SD card.

In normal circumstances, you can just power on your Pi and cross your fingers. For indication purposes, your Pi will indicate the install has either succeeded or failed by controlling the on board PWR and ACT LED's. When the entire install process has finished successfully both the PWR and ACT LED's will flash in a strobe pattern. If an error has occurred, the PWR LED will stay solid. If the install has been completed successfully you should be able to access the nodejs web server on your favorite browser by clicking this link [firepick:8080](firepick:8080) . If you think a error has occurred, please continue to [Troubleshooting](https://github.com/daytonpid/FireHawk/wiki#troubleshooting) below.

_**Note:** If your Pi has indicated install completion and you can't access the nodejs server, this could be why:_

Your Pi is not using your router as the default DNS, resulting in your computer not being able to recognize the hostname of the Pi. Please try using `your-pi's-ip:8080`.

## After Install

The default username is **firehawk** and the password is **firepick**.

> Set new password: `passwd`

> Configure your default locale if needed: `dpkg-reconfigure locales`

> Configure your timezone: `dpkg-reconfigure tzdata`

The latest kernel and firmware packages are now automatically installed during the unattended installation process. If you need a kernel module that isn't loaded by default, you will still have to configure that manually in either the installed system or installer-config.

## Troubleshooting

**FireHawk is still in beta, so bugs are to be expected.**
**Please open an issue if you find any bugs, thank you.**

## Disclaimer
I and any other human will take no responsibility for ANY data loss. You will be reflashing your SD card anyway so it should be very clear to you what you are doing and will lose all your data on the card. Same goes for reinstallation.

See LICENSE for license information.