**Table of contents**

- [Update OS](#update-os)
- [Unlock the bootloader](#unlock-the-bootloader)
- [Root device](#root-device)
- [LineageOS](#lineageos)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# Installation

## Update OS
[Update OS](https://support.fairphone.com/hc/en-us/articles/360048639271-Update-FP3-FP3-to-the-latest-software)

## Unlock the bootloader
- [Manage the bootloader of your FP3/FP3+](https://support.fairphone.com/hc/en-us/articles/360048646311-Manage-the-bootloader-of-your-FP3-FP3-)
- If ```Settings > System > Advanced > Developer options > OEM unlocking``` is greyed out try:
  - Make sure WLAN is on
  - Reboot
  - Factory Reset
  - Make sure you are using the newest FP3 version
- Verify ```Settings > System > Advanced > Developer options > OEM unlocking``` is ```ON```
- [Unlock the bootloader](https://support.fairphone.com/hc/en-us/articles/360048646311-Manage-the-bootloader-of-your-FP3-FP3-)
  - ```adb reboot bootloader```
  - ```fastboot oem unlock```

## TWRP
- [Download](https://eu.dl.twrp.me/FP3/)
- Verify
  - ```md5sum twrp-3.5.1_9-0-FP3.img```
  - ```md5sum twrp-installer-3.5.1_9-0-FP3.zip```
  - ```sudo adb reboot bootloader```
  - ```sudo fastboot boot twrp.img```
- Install: [TWRP for Fairphone 3](https://twrp.me/fairphone/fairphone3.html)
- ```sudo adb push twrp.img /sdcard/```
- Once booted, navigate to the ```Advanced > Install Recovery Ramdisk``` option. This will ask you to select the image you want to install TWRP from. Select the TWRP image you just downloaded and copied into device storage. Proceed to install this image.
- You also need to use the ```Fix Recovery Bootloop``` option present in the same ```Advanced``` Tab. Use that option after you have installed the recovery ramdisk successfully to avoid boot loops happening from installing TWRP Permanently.
- ```fastboot flash boot```
- Do not boot

## LineageOS
 - [Info about FP3](https://wiki.lineageos.org/devices/FP3)
 -[Install LineageOS on FP3](https://wiki.lineageos.org/devices/FP3/install)
 - Verify<br>```sha256sum lineage-17.1-20210315-nightly-FP3-signed.zip```
 - ```sudo adb sideload lineage-17.1-20210315-nightly-FP3-signed.zip```
 - Go back
 - ```Reboot system```

## Factory Reset
 - If needed
 - [Factory Reset](https://support.fairphone.com/hc/en-us/articles/360048350352-Erase-all-data-factory-reset-FP3-FP3-)

     Settings → System → Advanced → Reset options → Erase all data (factory reset) → Reset phone

## Troubleshooting
 - [How to fix ‘OEM Unlock greyed out’ or ‘OEM Unlock disabled’ problem](https://nerdschalk.com/how-to-fix-oem-unlock-greyed-out-or-oem-unlock-disabled-problem/)
 - [How to Disable the DM-Verity option in your Android device](https://community.nxp.com/t5/i-MX-Processors-Knowledge-Base/How-to-Disable-the-DM-Verity-option-in-your-Android-device/ta-p/1126303)

# F-Droid.org

## Editor
[Editor](https://f-droid.org/en/packages/org.billthefarmer.editor/) is a simple generic text editor.

## K-9 Mail
[K-9 Mail](https://f-droid.org/en/packages/com.fsck.k9/) is a useful email client.

## Open Camera
[Open Camera](https://f-droid.org/en/packages/net.sourceforge.opencamera/) is a feature rich camera application.

## QR Scanner (Privacy Friendly)
[QR Scanner](https://f-droid.org/en/packages/com.secuso.privacyFriendlyCodeScanner/) belongs to the group of Privacy Friendly Apps from the research group SECUSO (Security, Usability and Society) by the Technische Universität Darmstadt, Germany.

## QuickDic
[QuickDic](https://f-droid.org/en/packages/de.reimardoeffinger.quickdic/) is an offline translation dictionary

## Simpletask Cloudless
[Simpletask](https://f-droid.org/en/packages/nl.mpcjanssen.simpletask/) is a Todo list manager working according to the Getting Things Done (GTD) methodology.

## Simple Calendar
The [Calendar](https://f-droid.org/en/packages/com.simplemobiletools.calendar/) app by Tibor Kaputa can be used offline.

## Simple Contacts
[Contacts](https://f-droid.org/packages/com.simplemobiletools.contacts/ Date: 30.04.2018) app by Tibor Kaputa can show, edit, export and import contacts.

## Weather Forecast
[Weather Forecast ](https://f-droid.org/en/packages/uk.org.boddie.android.weatherforecast/): This application downloads and displays weather forecasts from the yr.no service. 

## Weather (Privacy Friendly)
[Weather (Privacy Friendly)](https://f-droid.org/en/packages/org.secuso.privacyfriendlyweather/ Date: 27.03.2021)
- The app belongs to the group of Privacy Friendly Apps developed at the
SECUSO research group of Technische Universitaet
Darmstadt. It does not require any permission and relinquishes advertisement and tracking mechanisms.
- ''NonFreeNet:'' OpenWeatherMap service itself is not open source.
