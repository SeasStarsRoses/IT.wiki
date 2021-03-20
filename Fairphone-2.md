TABLE OF CONTENTS<br>
{:toc max_level=3}

- [Disclaimer](#disclaimer)
- [F-droid](#f-droid)
  - [Communication](#Communication)
    - [Conversations](#conversations)
    - [K-9 Mail](#k-9-mail)
  - [File and Directory Manager](#file-and-directory-manager)
    - [Amaze](#amaze)
    - [File Manager](#file-manager)
  - [Organizer](#Organizer)
    - [Book Reader](#book-reader)
    - [Contacts](#contacts)
    - [Editor](#editor)
    - [Simple Calendar](#simple-calendar)
    - [Simpletask](#simpletask)
    - [Text Edit](#text-edit)
  - [Photo](#photo)
    - [Open Camera](#open-camera)
    - [Open Note Scanner](#open-note-scanner)
  - [Security](#security)
    - [AFWall+](#afwall+)
    - [Firefox Klar](#firefox-klar)
    - [Netguard](#netguard)
  - [Travel](#travel)
    - [OsmAnd](#osmand)
    - [QuickDic](#quickdic)
    - [Weather Forecast](#weather-forecast)
  - [Miscellaneous](#miscellaneous)
    - [QR Scanner+](#qr-scanner)
    - [Simple Draw](#simple-draw)
    - [Termux](#termux)
- [Settings Unknown Sources](#settings-unknown-sources)
- [Android Debug Bridge (adb)](#android-debug-bridge-adb)
  - [Developer Mode](#developer-mode)
  - [Run](#run)
- [TeamWin Recovery Project (TWRP)](#teamwin-recovery-project-TWRP)
  - [Download](#download)
  - [Wipe](#wipe)
  - [Install](#install)
- [Lineage](#lineage)
  - [Download](#download)
  - [Install](#install)
  - [Update](#update)
  - [Upgrade](#upgrade)
- [Backup](#backup)
  - [Calendar](#calendar)
  - [Camera](#camera)
  - [Contacts](#contacts)
  - [Open Camera](#open-camera)
  - [Simple Task Cloudless](#simple-task-cloudless)
- [Factory reset](#factory-reset)
- [Fairphone Open Source](#fairphone-open-source)
- [SD-Card](sd-card)
***
# Disclaimer
Installing Lineage on your smartphone might lead to a data loss or hardware damage. The author is not responsible for this, when you try it then it is your own risk.

# F-Droid
* Install the free online app store [F-Droid](f-droid.org).
* In `Settings` enable the option `Grey out anti-feature apps`.

## Communication

### Conversations
[Conversations](https://f-droid.org/en/packages/eu.siacs.conversations/) from the Chaos Computer Club is for anonymous chats.

### K-9 Mail
[K-9 Mail](https://f-droid.org/en/packages/com.fsck.k9/) is a useful email client.

## File and Directory Manager

### Amaze
[Amaze](https://f-droid.org/en/packages/com.amaze.filemanager/) is a useful file manager.

### File Manager
* Useful [File Manager](https://f-droid.org/en/packages/com.simplemobiletools.filemanager/) with [Apache License, Version 2.0](https://www.gnu.org/licenses/license-list.html#apache2).
* For example this app can unzip files

## Organizer

### Book Reader
[Book Reader](https://f-droid.org/en/packages/com.github.axet.bookreader/) can read PDF files.

### Contacts
[Contacts](https://f-droid.org/packages/com.simplemobiletools.contacts/ "Date: 30.04.2018) can show, edit, export and import contacts.

### Editor
[Editor](https://f-droid.org/en/packages/org.billthefarmer.editor/) is a simple generic text editor.

### Simple Calendar
The [Calendar](https://f-droid.org/en/packages/com.simplemobiletools.calendar/) app by Tibor Kaputa can be used offline.

## Simpletask
[Simpletask](https://f-droid.org/en/packages/nl.mpcjanssen.simpletask/) is a Todo list manager working according to the Getting Things Dond (GDT) methodology.

## Text Edit
[Text Edit](https://f-droid.org/en/packages/org.paulmach.textedit/) edits simple text files. Unfortunately this app is not recommended for large files. Also it might not be maintained anymore in the future according to F-Droid.

## Photo

### Open Camera
[Open Camera](https://f-droid.org/en/packages/net.sourceforge.opencamera/) is a feature rich camera application.

### Open Note Scanner
The [Open Note Scanner](https://f-droid.org/en/packages/com.todobom.opennotescanner/) app can photograph a page on a table very well. The focus is automatically so that you are getting the page and not the table. :smiley:

## Security

### AFWall+
[AFWall+](https://f-droid.org/en/packages/dev.ukanth.ufirewall/) needs a rooted device to work properly. It has the e [NonFreeAdd Antifeature](https://f-droid.org/wiki/page/dev.ukanth.ufirewall).

### Firefox Klar
The Mozilla Firefox Klar browser protects your privacy.

### Netguard
Blocks network traffic without root access.

## Travel

### OsmAnd+
* [OsmAnd+](https://f-droid.org/en/packages/net.osmand.plus/) means OSM Automated Navigation Directions.
* The app is using Open Streetmap maps.
* According to f-droid, the app has the [antifeatures](https://f-droid.org/wiki/page/net.osmand.plus): NonFreeAdd, NonFreeAssets and NonFreeNet.
* Download Maps with Street Informations and Wikipedia.
* In `Settings` :arrow_forward: `Navigation Settings`
  * You can choose between Car, Bycicle and Pedestrian.
  * Set `Turn Screen On` to a value like for example `30 seconds`, otherwise the screen will be always displayed and you might run out of power after a while.

### QuickDic
[QuickDic](https://f-droid.org/en/packages/de.reimardoeffinger.quickdic/) is an offline translation dictionary

### Weather
[Weather Forecast](https://f-droid.org/en/packages/uk.org.boddie.android.weatherforecast/) shows weather information and forecast.

## Miscellaneous

### QR Scanner
The [QR Scanner](https://f-droid.org/en/packages/com.secuso.privacyFriendlyCodeScanner/) is under a free [GNU General Public License (GPL) version 3](https://www.gnu.org/licenses/license-list.html#GNUGPLv3).

### Simple Draw
[Simple Draw](https://f-droid.org/en/packages/com.simplemobiletools.draw/) from Tibor Kaputa lets you paint on the screen.

### Termux
[Termux](https://f-droid.org/en/packages/com.termux/) is a Linux Terminal emulator with command shell under [GNU General Public License (GPL) version 3](https://www.gnu.org/licenses/license-list.html#GNUGPLv3).

***
# Settings Unknown Sources
Make sure that the option `Settings -> Security -> Unknown Sources` is switched off. Only switch it on temporarily during the time you need it, e.g. for installing f-droid.
***

# Android Debug Bridge (adb)

## Developer Mode
Enable Developer Mode on Smartphone:<br>
* Click seven times at `Settings -> About phone -> Build number`
* A message shows up like: `You are now a developer` or `Developer mode has been enabled`
* Enable USB Debugging on Smartphone: Choose `Settings ->  Developer Options -> USB debugging -> on`
* To be able to flash the device: Choose `Settings ->  System -> Developer Options -> OEM Unlocking -> on`

## Run
On you Linux Laptop run the following commands.<br>push
* Launch adb server: `sudo adb start-server`
* List your smartphone: `sudo adb devices`
* Get root: `sudo adb root`. You might need to confirm the question `Allow USB-Debugging` on your device with `Yes`. Then you might need to type `sudo adb root` again.
* Get a shell: `sudo adb shell`. You might need to confirm the question `Allow USB-Debugging` on your device with `Yes`.
* Copy all files in `Download directory` from Smartphone to Laptop: `sudo adb pull /storage/self/primary/Download`
* Copy a file from Laptop to Smartphone `Download directory`:
  * `sudo adb push <filename> /storage/self/primary/Download`or <br>
  * `sudo adb push <filename> /sdcard/`
* Remount for write rights: `sudo adb remount`
* Restart in recovery mode: `sudo adb reboot recovery`
* [ADB Sideload](https://twrp.me/faq/ADBSideload.html "Date: 30.04.2018")
  * Smartphone: Reboot in recovery mode. Activate sideload in TWRP
  * Laptop: `sudo adb sideload <filename>`

***

# TeamWin Recovery Project (TWRP)

## Download
Download for Fairphone 2:
* [Image](https://twrp.me/Devices/Fairphone/)
  Verify checksum: `md5sum twrp-3.2.2-0-FP2.img`
* [App](https://twrp.me/fairphone/fairphone2.html)

## Wipe
The TWRP `Wipe` option lets you for example delete old data, before you update LineageOS.
* The TWRP FAQs answer the question [What should I wipe in TWRP?](https://twrp.me/faq/whattowipe.html)
* Wikipedia explains what <a href="https://en.wikipedia.org/wiki/Dalvik_(software)">Dalvik</a> is

## Install
Download and install according to [LineageOS wiki](https://wiki.lineageos.org/devices/FP2/install)
* Rename `twrp-x.x.x-x-FP2.img` to `twrp.img`
* Flash image:
```
adb reboot bootloader
fastboot devices
fastboot flash recovery twrp.img
```
* Restart in recovery mode: `sudo adb reboot recovery`

***
# Lineage
<a href="url"><img src="https://upload.wikimedia.org/wikipedia/commons/f/f3/LineageOS_Logo.svg" height="200" width="200"></a><br>
Source: [Wikimedia](https://upload.wikimedia.org/wikipedia/commons/f/f3/LineageOS_Logo.svg)<br>
Non-copyright restrictions: https://commons.wikimedia.org/wiki/Commons:Non-copyright_restrictions<br>
***

## Download
Check for updates on a regularly basis using `Settings -> About Phone -> LineageOS updates`.<br>
When there is a new update available, download and install it:
* Not every browser on you smartphone can download files. You can try for example `Firefox Klar` or `IceCatMobile`<br>
* Download `lineage-14.1-xxxxxxxx-nightly-FP2-signed.zip` from [LineageOS Downloads]
(https://download.lineageos.org/FP2) and store it on your device, e.g. into the `Download` folder of your `Internal Storage`.

## Install
* Reboot in Recovery Mode
  * Switch the Fairphone Off
  * Switch it on again by holding the `Power` and `Volume Down` buttons at the same time.
  * Release the buttons as soon as you see the Fairphone logo.
  * In case this is not working use the following workound: Download and install from `Settings -> About Phone -> LineageOS updates`, this launches TWRP for you.
* Reboot to TWRP
  * Switch the Fairphone Off
  * Switch it on again by holding the `Power` and `Volume Up` buttons at the same time.
  * Release the button when the following text is displayed: `FAIRPHONE, POWERED BY android`
* Team Win Recovery Project (TWRP)
  * Wipe when necessary as described in FAQ: [What should I wipe in TWRP](https://twrp.me/faq/whattowipe.html)
  * Make sure the device is loaded 100% and plugged in to a power source.
  * Click `Install`.
  * Select the file `lineage-14.1-xxxxxxxx-nightly-FP2-signed.zip`, for example from `/sdcard/Download/` or `/data/lineageos_updates`.
  * Switch the signature verification option off.
  * Swipe to confirm flash
* Root the device as described in [root the Fairphone](https://wiki.lineageos.org/devices/FP2/install "Date: 30.04.2018"). Use the [su (arm) package 15.1](https://download.lineageos.org/extras "Date: 30.04.2018").

## Update
* Download the newest file to your laptop from [Builds for FP2](https://download.lineageos.org/FP2 "Date: 29.04.2018").
* Verify checksum: `sha256sum lineage-14.1-yyyymmdd-nightly-FP2-signed.zip`
* Root the device again.
* Troubleshoting: When the Fairphone can not download the newest Lineage file, then switch the Firewall off.

## Upgrade
The Upgrade to LineageOS 15.1 (Android 8.1) is discussed on the [Fairphone support pages](https://forum.fairphone.com/t/fairphone-2-lineageos-15-1-android-8-1-installation-error/43187)
***

# Backup
An easy way is to backup data to the SD-Card.

## Calendar
In the `Simple Calendar` app choose `Settings` :arrow_right: `Export events to a .ics file`. Export to the `Internal` storage root folder where you should have write rights. Then copy the file to your SD card.

## Camera
Copy pictures from `FP2` :arrow_right: `DCIM` :arrow_right: `Camera` to SD-Card.

## Contacts
In the `Simple Contacts` app choose `Settings` :arrow_right: `Export contacts to a .vcf file`. Export to the `Internal` storage root folder where you should have write rights. Then copy the file to your SD card.

## Open Camera
Copy pictures from `FP2` :arrow_right: `DCIM` :arrow_right: `OpenCamera` to SD-Card.

## Simple Task Cloudless
With the `Storage & USB tool` in `Settings` copy
* From: `Internal Storage` :arrow_right: `Explore` :arrow_right: `data` :arrow_right: `nt.mpcjannsen.simpletask` :arrow_right: `todo.txt` and `done.txt`.
* To: SD-Card.
***

# Factory reset
* [How to return to Factory settings on my Fairphone 2](https://support.fairphone.com/hc/en-us/articles/115001610926-How-to-return-to-Factory-settings-on-my-Fairphone-2)
* [Manually install Fairphone OS](https://support.fairphone.com/hc/en-us/articles/207914363-Manually-install-Fairphone-OS-for-the-Fairphone-2)
  * Download and extract `FP2 - Binary images of Fairphone OS 19.05.3 (~766MB)`
  * Boot into TWPR
  * Choose the menus to reboot in bootloader mode
  * ./flash-for-unix.sh
* Troubleshooting
  * Error Message
```
System UI wurde beendet (System UI was closed)
App schließen (Close App)
```
  * [Support]
     * [Fairphone](https://forum.fairphone.com/t/system-ui-wurde-beendet-crashed/18229)
     * [Other](https://praxistipps.chip.de/com-android-systemui-wurde-beendet-das-koennen-sie-tun_42180)
  * Workaround:
    * Boot and press `Down` Button to launch TWRP
    * Wipe, restart and wait patiently

# Fairphone Open Source
The company maintains its own [Fairphone Open Source](https://code.fairphone.com/projects/fp-osos/user/fairphone-open-source-os-installation-instructions.html) operating system.
# SD-Card
Use the SD-Card as portable storage with `Settings / Storage / Portable Storage`.
