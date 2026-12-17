---
layout: home
title: Home
landing-title: 'skiff-sonar'
description: 'Custom Skiff v2.8 firmware with BLE-MIDI for the SMK-37 Elite'
image: null
author: null
show_tile: false
---

Flash the latest `skiff-sonar` build directly from your browser using WebMIDI, or download `smk37-sonar.patch` to build it yourself.

- **Web Flasher:** Put your original flasher HTML/JS in a subfolder (for example, `flasher/index.html`) so it is never overwritten by Jekyll's `index.md`, and link to it as `[Open Web Flasher]({{ '/flasher/' | relative_url }})`.
- **90-day build expiry:** If no build has run in the last 90 days, fork the repo and run the GitHub Actions workflow under the **Actions** tab to generate a fresh `.fwsc` artifact.
