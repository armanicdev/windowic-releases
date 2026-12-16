<p align="center">
  <img src="docs/hero.jpg" alt="Windowic" width="100%">
</p>

# Windowic

Windowic is a tiling window manager for macOS: it tiles your windows, gives you ten workspaces across your displays, and shows them in the notch.

This repository holds Windowic's published builds. The source code is kept private.

## Install

1. Download **[Windowic.dmg](https://github.com/armanicdev/windowic-releases/releases/latest/download/Windowic.dmg)**. The link always fetches the latest version.
2. Open it and drag **Windowic** onto **Applications**.
3. Open Windowic from Applications, and allow **Accessibility** when it asks: that's how it moves and resizes windows.

Windowic runs on Apple silicon and Intel Macs with macOS 26 or later.

Builds aren't notarized by Apple yet, so the first time you open Windowic macOS stops it. Open **System Settings › Privacy & Security**, scroll down, and choose **Open Anyway** next to Windowic. You do this once.

If you open Windowic straight from the disk image or from Downloads, it offers to move itself to Applications. It replaces any older copy there, and ejects the disk image for you.

## Upgrading from an early build

Builds before 0.2.0 were signed differently, and macOS treats them as a different app. If Windowic is switched on under **Privacy & Security › Accessibility** but still asks for access, select Windowic in that list, remove it with the **−** button, then click **Grant Access** in Windowic again. You do this once; every build since 0.2.0 carries the same signature, so permissions carry over from one version to the next.

## Updates

Windowic keeps itself up to date. Once a day it looks at this repository's latest release, downloads a new version in the background and installs it the next time Windowic quits. Every update is signed, and Windowic refuses any download that isn't.

To check by hand, or to change how updates happen, open **Settings › About**, or choose **Check for Updates…** in Windowic's menu bar panel.
