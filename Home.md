**Welcome to the Security wiki!**
***
# Author
Author: Peter Heide<br>
E-Mail: pheide@t-online.de<br>
***
# Installation Instructions for Android 7 on Fairphone 2 with Lineage using Linux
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
## Place the LineageOS .zip package on the root of the `/sdcard` directory: 
### Push lineage image to your device 
`adb push lineage-14.1-xxxxxxxx-nightly-FP2-signed.zip /sdcard/`










