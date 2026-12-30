---
title: Safety and Limitations
description: Understand irreversible deletion and the limitations of file overwriting.
sidebar:
  label: Safety and Limitations
  order: 6
---

## Scrubbing is permanent

ScrubRS overwrites and removes the selected files and folders instead of sending them to the Recycle Bin. Verify the queue before proceeding: a completed scrub cannot be undone.

## Overwriting does not guarantee complete erasure

SSDs and other flash storage can remap writes through wear leveling, so overwriting a file may not reach every physical copy. TRIM and drive behavior do not guarantee immediate or complete sanitization. Filesystem journals, snapshots, backups, cloud sync, and other copies can also retain data.

For sensitive data, consider full-disk encryption in advance and use the storage manufacturer's recommended device sanitization procedure when appropriate. ScrubRS does not remove copies stored elsewhere.
