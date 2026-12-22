---
layout: home
title: Home
landing-title: 'Sonar (For Skiff)'
description: 'Open-source Skiff-based firmware (GPL-3.0) with BLE-MIDI and DAW mode for the SMK-37 Elite.'
image: null
author: null
show_tile: false
---

<style>
  html {
    scroll-behavior: smooth;
  }
</style>

{% capture readme_content %}{% include_relative README.md %}{% endcapture %}
{{ readme_content | markdownify }}

---

{% include flasher.html %}
