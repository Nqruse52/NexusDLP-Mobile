[日本語](README.md) | English | [简体中文](README.zh.md)

# NexusDLP-Mobile

A remote media downloader consisting of an iOS client (`NexusDLP`) and a Windows tray server (`NexusDLP-Server`).

> This repository is for binary distribution only. The source code is closed-source; please download release files (`.zip` / `.ipa`) from [Releases](https://github.com/Nqruse52/NexusDLP-Mobile/releases).

## Overview

Send URLs and download options from your iPhone or iPad to your Windows PC, where `dlp-engine.exe` downloads and post-processes video, image/gallery, and music files. Completed outputs can be transferred back to iOS or kept on the PC. The Windows server uses a portable directory layout with no hardcoded absolute paths.

## Features

- **Three download modes**
  - **yt-dlp (Video)**: Downloads and processes videos according to selected quality and format options
  - **gallery-dl (Image / Gallery)**: Site-specific handlers, metadata embedding, and optional uncompressed `.cbz` packaging per work (single CBZ sent directly; multiple outputs zipped)
  - **ms-dlp (Music)**: Output formats (m4a / mp3 / flac / opus), cover processing, square cover preservation, loudness normalization, and automatic lyrics embedding
- **Cookie management**: Uses domain-specific cookie files placed in the server's `cookies/` directory (per-job toggle on the home screen, default OFF)
- **Title & metadata language**: Configurable language (`ja`, `en`, `auto`, etc.)
- **Remote PC file cleanup**: Completed jobs support removing history entries or deleting the PC-side file (Recycle Bin or permanent delete)
- **Windows GUI & system tray**: Check status and open the `cookies/` folder directly from the tray menu or window

## Release Assets

Each release provides:

- **`NexusDLP-Mobile-V<version>.zip`** (all-in-one bundle)
  - `NexusDLP-V<version>.ipa`
  - `NexusDLP-Server.exe`
  - `config.example.toml`
  - `bin/dlp-engine.exe`
  - `cookies/` (folder for domain-specific cookie files)
- **`NexusDLP-V<version>.ipa`** (standalone iOS app package)

## Setup

### Windows Server

1. Download `NexusDLP-Mobile-V*.zip` from [Releases](https://github.com/Nqruse52/NexusDLP-Mobile/releases) and extract it to any folder.
2. Copy `config.example.toml` to `config.toml` and edit settings (port, auth token, etc.) as needed.
3. Place required external tools (`yt-dlp.exe`, `gallery-dl.exe`, `ffmpeg.exe`, `ffprobe.exe`, `exiftool.exe`, etc.) in `bin/`.
4. Launch `NexusDLP-Server.exe`.

### iOS App

1. `NexusDLP-V*.ipa` is **unsigned**. Sign and sideload it using your own tool (e.g., AltStore, SideStore, or Sideloadly).
2. In the app's **PC Server Connection** settings, enter your server address (LAN or Tailscale) and credentials.

## Notes

- The iOS `.ipa` is unsigned and cannot be installed without signing/sideloading.
- Windows binaries are unsigned, so Windows SmartScreen may show a warning on first launch.
- Please comply with applicable copyright laws and the terms of service of each platform. Use at your own responsibility.
