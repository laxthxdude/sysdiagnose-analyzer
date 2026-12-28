<p align="center">
  <img src="images/icon.png" alt="Sysdiagnose Analyzer icon" width="160">
</p>

# Sysdiagnose Analyzer

Sysdiagnose Analyzer is a native Mac app that opens an Apple sysdiagnose archive and turns it into a readable report. It looks through crashes, panics, memory pressure, power and sleep, networking, Wi-Fi, Bluetooth, storage, and startup security, then groups what it finds so you can see what the Mac was doing.

Analysis stays on the Mac that opens the file. The app is fully sandboxed, written in Swift and does not send the archive or any data. It is designed to quickly and easily triage a sysdiagnose for your Mac.

<p align="center">
  <img src="images/screenshot.png" alt="Sysdiagnose Analyzer waiting for a sysdiagnose archive" width="860">
</p>

## Download

**[Sysdiagnose Analyzer 1.0](https://github.com/laxthxdude/sysdiagnose-analyzer/releases/download/v1.0/Sysdiagnose-Analyzer-1.0.dmg)**

Apple silicon, macOS 26 or later.

The same disk image is in this repository: [Sysdiagnose-Analyzer-1.0.dmg](Sysdiagnose-Analyzer-1.0.dmg).

## Install

1. Open the disk image.
2. Drag **Sysdiagnose Analyzer** onto the Applications folder.
3. Open the app from Applications.

## What you can do with it

Open a sysdiagnose `.tar.gz`, or a folder that already contains an unpacked sysdiagnose. The app reads the archive and shows:

- Crashes, jetsam events, kernel panics, and hangs
- Power, sleep, shutdown, restart, and battery health
- Wi-Fi, Bluetooth, and network connections
- Storage, installed software, and system information
- Startup security, including SIP, Gatekeeper, Lockdown Mode, Developer Mode, the firewall, and configuration profiles
- iCloud status, launch services, system extensions, and a hardware tree
- On-device explanations of findings when Apple Intelligence is turned on
- A Markdown copy of a section, or an HTML or PDF report

The app can also walk you through collecting a fresh sysdiagnose on the Mac you are using. It does not run that system collection itself.

## Privacy

The app has no network access. A sysdiagnose stays on your Mac. Serial numbers, hardware identifiers, and network names inside a dump are shown in full, because the report is for the person who opened it.

## Requirements

- An Apple silicon Mac
- macOS 26 or later
- Apple Intelligence is optional. Turn it on in System Settings if you want the on-device explanations.
