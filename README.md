# Komo Island

A dynamic island for Windows. Komo sits at the top of your screen with your music and lyrics, calendar, prayer times, Pomodoro, weather, markets and more.

This repository only hosts the installer. The app's source code is private.

## Download

**[Download the latest version (KomoIslandSetup.zip)](https://github.com/komo-labs/komo-island-releases/releases/latest/download/KomoIslandSetup.zip)**

All versions and their release notes are on the [Releases](https://github.com/komo-labs/komo-island-releases/releases) page.

## Requirements

- Windows 10 or 11, 64-bit
- Microsoft Edge WebView2 (already part of Windows 11; the installer adds it on Windows 10 if it is missing)

## Install

1. Download `KomoIslandSetup.zip` and extract it.
2. Run `KomoIslandSetup.exe`.
3. Choose whether Komo starts with Windows and whether to add a desktop shortcut, then click **Install**.

Komo installs for your user only, so no administrator prompt appears.

If Windows SmartScreen shows "Windows protected your PC", click **More info**, then **Run anyway**. This appears because the installer is not code-signed yet.

## Check the download

Each release lists the SHA-256 of `KomoIslandSetup.zip`. To compare, run this in PowerShell:

```powershell
Get-FileHash .\KomoIslandSetup.zip -Algorithm SHA256
```

## Uninstall

Open **Settings → Apps → Installed apps**, find **Komo Island** and choose **Uninstall**. Your settings are kept unless you tick "Delete the application data".
