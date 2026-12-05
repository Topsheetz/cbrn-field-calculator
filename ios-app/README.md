```text
CBRN DEFENCE FIELD CALCULATOR - OFFLINE iPHONE / iPAD APP (source kit)
=====================================================================

WHY AN APP
iPhone will not run an HTML file saved on the device: Files, Mail and other
previews open it with scripts switched off. The only fully local, offline way
to run the calculator on iPhone is to package it as an iOS app. This kit is
that app: a thin native wrapper that shows the calculator from files inside
the app. Nothing is downloaded or sent anywhere; there is no server.

WHAT YOU NEED
- A Mac with Xcode 15 or later (free from the Mac App Store)
- An Apple ID for signing. For unit-wide use: your organization's Apple
  Developer Enterprise / MDM channel (see "Distributing" below)
- iPhone/iPad on iOS 16 or later (iOS 17.4+ for PDF import in References)

BUILD STEPS (about 10 minutes)
1. Xcode > File > New > Project > iOS > App.
   Product Name: CBRNCalc   Interface: SwiftUI   Language: Swift
   Uncheck "Include Tests". Save.
2. In the project navigator delete ContentView.swift and CBRNCalcApp.swift
   (Move to Trash).
3. Drag CBRNCalcApp.swift from this kit into the CBRNCalc group.
   Tick "Copy items if needed" and the CBRNCalc target.
4. Make a folder named "web" containing index.html, icon-192.png and
   icon-512.png from the top of this repository, and drag it into the project. Choose "Create folder references" (blue folder) and
   tick the CBRNCalc target. It must contain index.html.
5. Target CBRNCalc > General:
   - Minimum Deployments: iOS 16.0
   - App Icons: drag icon-512.png (or your own 1024x1024 icon) into
     Assets > AppIcon.
   Target > Signing & Capabilities: choose your Team.
6. Plug in the iPhone, select it as the run destination, press Run.
   (First time: on the iPhone, Settings > General > VPN & Device
   Management > trust the developer.)

DISTRIBUTING TO OTHERS (no internet needed on the phones)
- Personal Apple ID: installs only on devices plugged into the Mac; the app
  stops opening after 7 days and must be re-installed. Testing only.
- Apple Developer Program: Product > Archive > Distribute App > Ad Hoc
  (register each device) or Enterprise/Custom App through your unit's
  Mobile Device Management. For managed government devices, give the
  archive (.ipa) and this source to your IT / MDM authority - they sign and
  push it. TestFlight and the public App Store need Apple's servers and are
  usually not suitable for classified work.

HOW IT BEHAVES
- Same calculator as the standalone web version, fully offline.
- Saved sessions, the dose register and settings stay in the app's private
  storage on the device (removed only if the app is deleted).
- Exports (Excel, transfer files, sessions) open the iOS Share sheet:
  Save to Files, AirDrop, Mail, etc.
- "Open weather report" and other web links open in Safari (they need a
  connection; the calculator itself does not).
- "Use my location" is not available inside the app; enter the site grid.

UPDATING
Replace the files in the "web" folder with the new index.html from this repository,
increase the Build number (Target > General), and rebuild/redistribute.

CHECK BEFORE DEPLOYING
This source has not been compiled here (no Mac available in the build
environment). Build and test it on a device before issuing it. The app
contains CAF B-GJ-005-311 planning figures and ERG 2024 data; follow your
release and device-security policies. The dose register holds personal
dose records.

```
