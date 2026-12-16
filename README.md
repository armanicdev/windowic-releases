# Windowic

Windowic is a tiling window manager for macOS: it tiles your windows, gives you ten workspaces across your displays, and shows them in the notch.

This repository holds Windowic's published builds. The source code is kept private.

## Install

1. Download `Windowic-<version>.zip` from the [latest release](https://github.com/armanicdev/windowic-releases/releases/latest).
2. Unzip it and move **Windowic.app** to your Applications folder.
3. Open it, and allow Accessibility when it asks: that's how it moves and resizes windows.

Windowic needs macOS 26 or later. Builds aren't notarized by Apple yet, so the first time you open Windowic on a new Mac, macOS may stop it: choose **Open Anyway** in System Settings › Privacy & Security.

## Updates

Windowic keeps itself up to date. Once a day it looks at this repository's latest release, downloads a new version in the background and installs it the next time Windowic quits. Every update is signed, and Windowic refuses any download that isn't.

To check by hand, or to change how updates happen, open **Settings › About**, or choose **Check for Updates…** in Windowic's menu bar panel.
