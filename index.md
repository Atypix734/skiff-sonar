---
layout: home
title: Home
landing-title: 'Sonar (For Skiff)'
description: 'Custom Skiff v2.8 firmware with BLE-MIDI for the SMK-37 Elite and browser-based WebMIDI flasher.'
image: null
author: null
show_tile: false
---

<style>
  html {
    scroll-behavior: smooth;
  }
</style>

<ul class="actions">
  <li><a href="#flasher" class="button next scrolly">Build and Flash</a></li>
</ul>

---

{% capture readme_content %}{% include_relative README.md %}{% endcapture %}
{{ readme_content | markdownify }}

---

{% include flasher.html %}
