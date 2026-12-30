---
title: Command Line
description: Use ScrubRS from PowerShell or Command Prompt.
sidebar:
  label: Command Line
  order: 3
---

Run `ScrubRS.exe` from its directory, or add its location to `PATH`. Use `--cli` for command-line operation:

```powershell
ScrubRS.exe --cli .\example.txt
ScrubRS.exe --cli --algo dod3 .\example-folder
ScrubRS.exe --cli --recycle-bin
```

ScrubRS asks for confirmation in the terminal unless `--yes` is supplied. Always check the paths before confirming.

| Option | Description |
| --- | --- |
| `-a, --algo <ALGO>` | Use `1pass`, `2pass`, or `dod3` instead of the saved algorithm. |
| `--no-ssd-opt` | Disable automatic SSD optimization for this run. |
| `-y, --yes` | Skip the confirmation prompt. |
| `--recycle-bin` | Queue items from the current user's Recycle Bin on fixed drives. |
| `--check-update` | Check GitHub for a newer version. |
| `-V, --version` | Print the version. |
| `-h, --help` | Show command-line help. |

Scrubbing is irreversible and cannot guarantee erasure of every physical or backup copy. Read [safety and limitations](/docs/privacy).
