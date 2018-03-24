##### Table of Contents  
[Headers](#headers)  
[Emphasis](#emphasis)  
[Author](#author)  
[Installation](#installation)  
[Test](#test)  
...snip...    
<a name="headers"/>
<a name="emphasis"/>
<a name="author"/>
<a name="installation"/>
<a name="test"/>
# Headers
content
# Emphasis
content
# Author
Author: Peter Heide<br>
E-Mail: pheide@t-online.de<br>
***
# Installation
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
### LineageOS Faiphone 2 Build
Download [LineageOS Fairphone 2 Build](https://download.lineageos.org/FP2)
### TWRP
Download [TWRP](https://dl.twrp.me/FP2/)
## Load the battery to 100 %
## Reboot the phone
Turn the Fairphone 2 off, hold the volume-down button and then press the power
button until the Fairphone logo appears. The device is now in fastboot mode,
plug it to your computer.
## Reboot the bootloader
`adb reboot bootloader`
## Make sure fastboot can see your device
`fastboot devices`
## Flash recovery onto your device
`fastboot flash recovery twrp-x.x.x-x-FP2.img`
## Reboot into recovery to verify the installation
With the device powered off, hold [Volume Up + Power]. Release when boot logo appears.
# Install LineageOS from recovery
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
## Install
Choose `Install`<br>
Select the `lineage-14.1-xxxxxxxx-nightly-FP2-signed.zip`
## Do not root the device
Choose if you want to [root](https://en.wikipedia.org/wiki/Rooting_(Android)) the device. It will give you full admin right on the Operation System. You will loose the warranty, but not with Fairphone. I have chosen not to root the device.
## Reboot
Choose `Reboot System`
# Test











