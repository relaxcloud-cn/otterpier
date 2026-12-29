<p align="center"><img src="images/mark.svg" width="96" alt="OtterPier"></p>
<h1 align="center">OtterPier</h1>
<p align="center">Three small tools for three specific problems: backup, finding files, and keeping a computer awake.<br><a href="README.md">简体中文</a> · <a href="https://www.otterpier.com/en/">Website</a> · <a href="https://www.otterpier.com/en/downloads/">Download</a> · <a href="https://www.otterpier.com/en/guides/">Guides</a></p>

| The problem | The app | Platforms | What is free |
| --- | --- | --- | --- |
| Your phone or computer dies with your photos on it | [ArmoredVehicle](https://www.otterpier.com/en/armoredvehicle/) | Windows, macOS, Android | Scheduled backup to your own NAS or server, with no storage limit |
| The file is on a drive that isn't plugged in | [OtterSeek](https://www.otterpier.com/en/otterseek/) | Windows, macOS | Disk catalog with offline search, plus text inside PDF and Office files |
| Work stops when you close the lid or lock the screen | [OtterWake](https://www.otterpier.com/en/otterwake/) | macOS, Windows | Keeps running with the Mac lid closed or Windows locked, and stops on low battery |

The Mac apps need Apple silicon, the Windows apps are x64, and the Android app needs an ARM64 phone with Android 10 or later.

## ArmoredVehicle: back up photos and files to your own NAS

![Incremental backup in ArmoredVehicle](images/armoredvehicle.en.webp)

- Back up over SMB, S3-compatible storage, SFTP, WebDAV, FTPS or FTP. Synology, QNAP, UGREEN, fnOS and TrueNAS all work over SMB.
- After the first run, only new and changed files transfer. Photos deleted on the phone stay in the backup by default.
- The backup keeps your folder structure, so you can open the files without the app.

Guide: [How to back up Android photos to a NAS over SMB](https://www.otterpier.com/en/guides/android-backup-to-nas/)

## OtterSeek: a free disk catalog that finds which unplugged drive a file is on

![Searching an offline drive in OtterSeek](images/otterseek.en.webp)

- Connect and index each drive once. After that, file names, drive and folder stay searchable with the drive unplugged. There is no limit on drives or files.
- Save offline previews in advance. Opening the original still needs the drive.

Guide: [How to find a file on an unplugged external drive, with disk catalog software compared](https://www.otterpier.com/en/guides/search-offline-hard-drives/)

## OtterWake: close the lid or lock the screen, and work continues

![Keep Awake in OtterWake](images/otterwake.en.webp)

- Builds, downloads and command-line AI tasks keep running with the Mac lid closed or Windows locked.
- Set a time limit. Normal sleep returns on low battery or when the machine gets too hot.

Guide: [Prevent sleep during long Claude Code or Codex tasks](https://www.otterpier.com/en/guides/claude-code-prevent-sleep/)

## Download and install

Installers are only available from the [download page](https://www.otterpier.com/en/downloads/), with [SHA-256 checksums](https://www.otterpier.com/downloads/SHA256SUMS.txt) and [release notes](https://www.otterpier.com/en/changelog/).

The Mac builds are not notarized by Apple yet and the Windows installers are unsigned, so the system warns on first launch. On a Mac, double-click once, then choose Open Anyway in System Settings → Privacy & Security. On Windows, choose More info → Run anyway. The Android APK is signed.

## Pricing

The core features are free. Pro is optional, sold separately for each app, with a 45-day trial. See [pricing](https://www.otterpier.com/en/pricing/) for what each includes.

## Feedback

[Open an issue](https://github.com/relaxcloud-cn/otterpier/issues) in English or Chinese, or write to support@otterpier.com. Please leave out passwords, NAS addresses and logs with personal details.

> This repository holds product information and feedback only. It contains no source code, and the apps are not open source. © 2026 OtterPier
