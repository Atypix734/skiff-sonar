---
layout: home
title: Home
landing-title: 'skiff-sonar'
description: 'Custom Skiff v2.8 firmware with BLE-MIDI for the SMK-37 Elite'
image: null
author: null
show_tile: false
---

<style>
  html {
    scroll-behavior: smooth;
  }
</style>

Flash the latest `skiff-sonar` build directly from your browser using WebMIDI, or download `smk37-sonar.patch` to build it yourself.

<ul class="actions">
  <li><a href="#how-to-build" class="button next scrolly">Build</a></li>
</ul>

---

{% capture readme_content %}{% include_relative README.md %}{% endcapture %}
{{ readme_content | markdownify }}
