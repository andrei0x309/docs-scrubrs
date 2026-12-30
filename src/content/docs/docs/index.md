---
title: Getting Started
description: Install ScrubRS and safely start your first scrub.
sidebar:
  label: Getting Started
  order: 1
---

ScrubRS is a Windows application for permanently removing files and folders. Before you begin, read [safety and limitations](/docs/privacy): scrubbing bypasses the Recycle Bin and cannot be undone.

## Install ScrubRS

Download a release from [GitHub Releases](https://github.com/andrei0x309/ScrubRS/releases). Choose the setup executable, Windows Installer (`.msi`), or portable ZIP. Run an installer, or extract the ZIP and launch `ScrubRS.exe`.

The setup executable offers optional shortcuts, Explorer context menu integration, and adding ScrubRS to `PATH`.

## Scrub files or folders

1. Open ScrubRS and use **+ Add Files**, **+ Add Folder**, or drag and drop items into the **Shredder** tab. You can also queue Recycle Bin items.
2. Review the queue and remove any items you do not want to scrub.
3. Check the overwrite algorithm and other preferences in **Options**.
4. Select **Scrub Now**, review the confirmation, and proceed only when you are sure.

You can enable **Scrub with ScrubRS** in the Explorer context menu from **Options**. Closing the window minimizes the app to the system tray; left-click the tray icon to restore it, or right-click for the menu.

For terminal use, see [Command Line](/docs/command-line).

## Build from source

Install the Rust toolchain for `x86_64-pc-windows-msvc`, then run:

```powershell
git clone https://github.com/andrei0x309/ScrubRS.git
cd ScrubRS
cargo build --release
```

The executable is created at `target\release\ScrubRS.exe`.
