TABLE OF CONTENTS<br>
1. [Author](#author)
2. [Disclaimer](#disclaimer)
3. [Installation](#installation)
  - [Links](#links)
  - [ADB and Fastboot](#adb-and-fastboot)
  - [Downloads](#downloads)
    - [LineageOS Fairphone 2 Builds](#lineageos-fairphone-2-build)
    - [TWRP](#twrp)
  - [Load the battery to 100 %](#load-the-battery-to-100)
  - [Reboot](#reboot)
    - [Phone](#phone)
    - [Bootloader](#bootloader)
  - [Make sure fastboot can see your device](#make-sure-fastboot-can-see-your-device)
  - [Flash recovery onto your device](#flash-recovery-onto-your-device)
  - [Reboot into recovery to verify the installation](#reboot-into-recovery-to-verify-the-installation)
  - [Copy the Lineage file to your smartphone](#copy-the-lineage-file-to-your-smartphone)
  - [Reboot into recovery](#reboot-into-recovery)
  - [Make a backup](#make-a-backup)
  - [Wipe](#wipe)
  - [Install](#install)
    - [Root the device](#root-the-device)
    - [Reboot](#reboot)
4. [Updates](#4.-updates)
***
1. # Author
Author: Peter Heide<br>
E-Mail: pheide@t-online.de<br>
***
2. # Disclaimer
Installing Lineage on your smarphone might lead to a data loss or hardware damage. The author is not responsible for this, when you try it then it is your own risk.
***
3. # Installation
Installation Instructions for Android 7 on Fairphone 2 with Lineage using Linux
Lineage will help you to install Android as Open Source.<br>
## Links
See the Lineage [Installation Instructions](https://wiki.lineageos.org/devices/FP2).
## ADB and Fastboot
[Install](https://wiki.lineageos.org/adb_fastboot_guide.html#installing-adb-and-fastboot) ADB and Fastboot<br> 
For the installation you need to install adb and fastboot. You can check if adb and fastboot are installed with the following commands:<br>
`adb --help`<br>
`fastboot`
## Downloads
### LineageOS Fairphone 2 Build
Download [LineageOS Fairphone 2 Build](https://download.lineageos.org/FP2)<br>
Verify signature: `sha256sum lineage-14.1-xxxxxxxx-nightly-FP2-signed.zip`
### TWRP
Download [TWRP](https://dl.twrp.me/FP2/)
## Load the battery to 100 %
## Reboot
### Phone
Turn the Fairphone 2 off, hold the volume-down button and then press the power
button until the Fairphone logo appears. The device is now in fastboot mode,
plug it to your computer.
### Bootloader
`adb reboot bootloader`
## Make sure fastboot can see your device
`fastboot devices`
## Flash recovery onto your device
`fastboot flash recovery twrp-x.x.x-x-FP2.img`
## Reboot into recovery to verify the installation
With the device powered off, hold [Volume Up + Power]. Release when boot logo appears.
## Copy the Lineage file to your smartphone
Place the LineageOS .zip package on the root of the `/sdcard` directory<br>
Push lineage image to your device<br> 
`adb push lineage-14.1-xxxxxxxx-nightly-FP2-signed.zip /sdcard/`<br>
This will copy the file to `/internal` Storage, you can copy it from there to the `/sdcard`
## Reboot into recovery
With the device powered off, hold [Volume Up + Power]. Release when boot logo appears.
Choose `Swipe to allow modifications`
## Make a backup
Press `Backup button`<br>
Select `Cache`, `System` and `Data partitions` to be wiped<br>
Choose `Swipe to Backup`
Choose `Back` to come back to main menu
## Wipe
Wipes Data, Cach, and Dalvik<br>
(not including internal storage)<br>
Choose `swipe to factory reset`
## Install
Choose `Install`<br>
Select the `lineage-14.1-xxxxxxxx-nightly-FP2-signed.zip`<br>
Switch off `Zip signature verification`<br>
### Root the device
Choose if you want to [root](https://en.wikipedia.org/wiki/Rooting_(Android)) the device. It will give you full admin right on the Operation System. This is necessary, otherwise the Firewall AFWall+ from F-Droid will not work.
### Reboot
Choose `Reboot System`
***
# 4. Updates
Check for updates on a regularly basis using `Settings -> About Phone -> LineageOS updates`.<br>
All the following actions can be done completely on your smartphone, there is no Laptop required.<br>
You need a browser on your smartphone and you need to grant  rights to download files and store them to your smartphone. For example you can use Firefox Klar from the [f-droid](https://f-droid.org/)<br>
When there is a new update available, download and install it:
* Download it from [LineageOS Fairphone 2 Builds](https://download.lineageos.org/FP2) and store it to your device, e.g. into the `Download` folder of your `Internal Storage`.
* Install it from `Settings -> About Phone -> LineageOS updates`.
* The device should reboot now. The TWRP menu should be displayed. Click `Install`.
* Install, for example from `/data/lineageos_updates` or `/sdcard/Download/lineage-14.1-xxxxxxxx-nightly-FP2-signed.zip`.
* Switch the signature verification option off.










