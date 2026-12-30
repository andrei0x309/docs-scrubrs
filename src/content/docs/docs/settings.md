---
title: Options
description: Configure overwrite modes, SSD optimization, safety, and Explorer integration.
sidebar:
  label: Options
  order: 2
---

Open the **Options** tab and select **Save Preferences** after changing the algorithm, SSD optimization, or confirmation setting.

## Scrubbing algorithm

- **1-Pass (Zeros):** One overwrite with zeros; the default for a fresh configuration.
- **2-Pass (Random + Zeros):** A random pass followed by zeros.
- **3-Pass (DoD 5220.22-M):** A legacy three-pass mode using zeros, ones, and random bytes.

## SSD support

SSD optimization is enabled by default. When an SSD or NVMe drive is detected, ScrubRS switches multi-pass operations to one pass of zeros and uses NTFS TRIM to reduce unnecessary writes. This is not a guarantee of complete erasure; see [safety and limitations](/docs/privacy).

## Safety and integration

The confirmation prompt is enabled by default. You can turn it off, but scrubbing remains irreversible.

Use **Enable Context Menu** or **Remove Context Menu** to manage the Windows Explorer integration. The app also provides a **Check for Updates** button and a link to its GitHub repository.
