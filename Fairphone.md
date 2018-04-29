TABLE OF CONTENTS<br>

- [1. Disclaimer](#1-disclaimer)
- [2. F-droid](#2-f-droid)
  - [2.1 Fennec](#21-fennec)
  - [2.2 Firefox Klar](#22-firefox-Klar)
  - [2.3 IceCatMobile](#22-icecatmobild)
- [3. Unknown Sources](#3-unknown-sources)
- [4. Lineage](#4-lineage)
  - [4.1 Download](#41-download)
  - [4.2 Install](#42-install)
  - [4.3 Udpate](#43-update)
- [5. Backup](#5-backup)
  - [5.1 Calendar](#51-calendar)
  - [5.2 Camera](#52-camera)
  - [5.3 Contacts](#53-contacts)
  - [5.4 Open Camera](#54-open-camera)
  - [5.5 Simple Task Cloudless](#55-simple-task-cloudless)
  - [5.6 Text Edit](#56-text-edit)
***
# 1. Disclaimer
Installing Lineage on your smartphone might lead to a data loss or hardware damage. The author is not responsible for this, when you try it then it is your own risk.
# 2. F-droid
Install the app store from f-droid.org. Then install only apps from this store.
***
## 2.1 Fennec2
Do not use the Fennec Browser, according to f-droid it has the [Tracking Antifeature](https://f-droid.org/wiki/page/org.mozilla.fennec_fdroid).
## 2.2 Firefox Klar
* Install the Firefox Klar browser from f-droid for private surfing. 
* In `Settings` choose `Search`: `DuckDuckGo`
## 2.2 IceCatMobile
Install the IceCatMobile browser from f-droid.
***
# 3. Unknown Sources
Make sure that the option `Settings -> Security -> Unknown Sources` is switched off. Only switch it on temporarily during the time you need it, e.g. for installing f-droid.
***
# 4. Lineage
<a href="url"><img src="https://upload.wikimedia.org/wikipedia/commons/f/f3/LineageOS_Logo.svg" height="200" width="200"></a><br>
Source: [Wikimedia](https://upload.wikimedia.org/wikipedia/commons/f/f3/LineageOS_Logo.svg)<br>
Non-copyright restrictions: https://commons.wikimedia.org/wiki/Commons:Non-copyright_restrictions<br>
***
## 4.1 Download
Check for updates on a regularly basis using `Settings -> About Phone -> LineageOS updates`.<br>
When there is a new update available, download and install it:
* Not every browser on you smartphone can download files. You can try for example `Firefox Klar` or `IceCatMobile`<br>
* Download `lineage-14.1-xxxxxxxx-nightly-FP2-signed.zip` from [LineageOS Downloads]
(https://download.lineageos.org/FP2) and store it on your device, e.g. into the `Download` folder of your `Internal Storage`.
## 4.2 Install
* Reboot in Recovery Mode
  * Switch the Fairphone Off
  * Switch it on again by holding the `Power` and `Volume Down` buttons at the same time.
  * Release the buttons as soon as you see the Fairphone logo.
* Team Win Recovery Project 
  * Make sure the device is loaded 100% and plugged in to a power source.
  * Click `Install`.
  * Select the file `lineage-14.1-xxxxxxxx-nightly-FP2-signed.zip`, for example from `/sdcard/Download/` or `/data/lineageos_updates`.
  * Switch the signature verification option off.
  * Swipe to confirm flash
## 4.3 Udpate
* Download the newest file to your laptop from [Builds for FP2](https://download.lineageos.org/FP2 "Date: 29.04.2018").
* Verify checksum: `sha256sum lineage-14.1-yyyymmdd-nightly-FP2-signed.zip`
* Download the newest file to [root the Fairphone](https://eu.dl.twrp.me/FP2/ "Date: 29.04.2018").
***
# 5. Backup
An easy way is to backup data to the SD-Card.
## 5.1 Calendar
In the `Simple Calendar` app choose `Settings` :arrow_right: `Export events to a .ics file`. Export to the `Internal` storage root folder where you should have write rights. Then copy the file to your SD card.
## 5.2 Camera
Copy pictures from `FP2` :arrow_right: `DCIM` :arrow_right: `Camera` to SD-Card.
## 5.3 Contacts
In the `Simple Contacts` app choose `Settings` :arrow_right: `Export contacts to a .vcf file`. Export to the `Internal` storage root folder where you should have write rights. Then copy the file to your SD card.
## 5.2 Open Camera
Copy pictures from `FP2` :arrow_right: `DCIM` :arrow_right: `OpenCamera` to SD-Card.
## 5.5 Simple Task Cloudless
With the `Storage & USB tool` in `Settings` copy
* From: `Internal Storage` :arrow_right: `Explore` :arrow_right: `data` :arrow_right: `nt.mpcjannsen.simpletask` :arrow_right: `todo.txt` and `done.txt`.
* To: SD-Card.
## 5.6 Text Edit
Copy
* from `Internal storage` :arrow_right: Explore :arrow_right: Texte 
* to SD card
You can also check in `Text Edit` where the text files are located.

