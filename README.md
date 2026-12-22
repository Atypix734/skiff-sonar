Open-source **GPL-3.0** firmware that adds Bluetooth MIDI (via the open-source **Optimist** stack) and a DAW mode to [Skiff](https://github.com/illuminus5/skiff) for the M-Vave SMK-37. Does NOT work on Skiff for the M-Vave FM-1. Only tested with SMK-37 Elite; SMK-37 Pro untested. Tested Bluetooth hosting with an M-Vave FM-1 running [shrub](https://shrub.audio/) 2.27.

# Features
- **Open-Source Bluetooth Stack (Optimist):** Uses Henri David's open-source GPL-3.0 **Optimist** BLE-MIDI stack instead of the proprietary JieLi Bluetooth stack.
- **Synced Dual Start (`SEQ PLAY` hold >= 0.4 s):** Launches both the SMK-37 and FM-1 sequencers in phase using dynamic BLE queue-delta latency compensation (`ble_tx_delta_ms`).
- **DAW Mode Soloing (`KNOB BANK + BT`):** Keeps your SMK-37 backing sequence playing internally while routing live keys, arpeggiator notes, Channel 10 drum pads (`notes 36–51`), wheels, faders, and encoders exclusively to the FM-1.
- **In-Playback Bluetooth Control (`PATCH + BT`):** Allows enabling the Bluetooth radio and connecting as host or device.

# Usage & Controls

## 1. Connecting via Bluetooth
1. Press **PATCH + BT** to open the Bluetooth menu (works even while a sequence is actively playing).
2. Turn **Radio** to **ON** using **K5** or **OCT+**.
3. Scroll using **K4** and make sure mode is set to **CONNECT OUT**.
4. Select your target device from the list at the bottom of the menu, and turn **K5** or **OCT+** to link.
5. Press **OCT-** to exit back to the main screen.

## 2. Switching Modes & Controls
- **DAW Mode (`KNOB BANK + BT`):** Toggles DAW Mode on or off.
  - **Keys, Arp & Wheels:** Mutes the SMK-37's internal key voices and routes live keys, arpeggiated notes (single notes and chords), pitch bend, mod wheel, and sustain pedal exclusively to the connected BLE MIDI device (FM-1) while any running SMK-37 backing sequence continues playing locally.
  - **16 Pads:** Sends GM drum notes (`36–51`) on **MIDI Channel 10**.
  - **Faders & Knobs:** Sends MIDI CCs on **MIDI Channel 2** (with **FADER BANK** switching fader CC banks).
  - **Scale & Arpeggiator:** Tap **SCALE** or **ARP** to access Skiff's scale/chord and arpeggiator menus, which work for MIDI signals. You can still reach Skiff's settings menu by holding **PATCH**.
  - **Return to DAW Screen:** Briefly tap **PATCH** while in DAW Mode if you navigated to another page.
- **Drum Pad Mode (`FADER BANK + BT`):** Toggles the 16 pads between step-sequencer entry (`STEPS`) and live pad performance (`DRUMS`) on the active track's MIDI channel.
- **Synced Dual Start (Hold `SEQ PLAY`):** Launches both the SMK-37 and FM-1 sequencers simultaneously in phase using BLE queue-delta latency compensation. A short tap stops playback normally.

# Flashing the Firmware (.fwsc)

## Option 1: Direct WebMIDI Flasher (Recommended)
1. Download the latest `skiff-smk37-elite.fwsc` from the **Releases** page.
2. Connect your SMK-37 Elite directly to your computer with a USB data cable and power it on.
3. Hold **OCT+** and **OCT-** to enter **Update Mode** (`UPDATE MODE IN 3/2/1`).
4. Close any other apps, DAWs, or browser tabs that might be using the keyboard's MIDI ports.
5. Open the GitHub Pages flasher in Chrome or Edge, allow MIDI access when prompted, select your `.fwsc` file, and start the flash.
6. Keep the keyboard plugged in and powered on until the update reaches `100%` and reboots.

## Option 2: Command-Line / Desktop Updater
Flash `skiff-smk37-elite.fwsc` to your SMK-37 Elite (or `skiff-smk37-pro.fwsc` to an SMK-37 Pro) using [`M-Flasher`](https://github.com/jvitkauskas/m-flasher) or `tools/fm1_install.py`, then power-cycle the unit. Do not force-flash `skiff-smk37-elite.fwsc` onto an SMK-37 Pro (or vice versa), since differing GPIO pin mappings can break the screen and button-combo recovery mode.

# Building from Source (Linux / macOS)
This firmware uses the open-source **Optimist** Bluetooth stack and builds into a standalone `.fwsc` image using the repository's compiler toolchain and Python build scripts:

1. Install the build toolchain (`./tools/get_toolchain.sh`) and required Python packages (`Pillow` and `fonttools`):
   - Debian / Ubuntu:
     ```bash
     ./tools/get_toolchain.sh
     sudo apt install -y python3-pil python3-fonttools
     ```
   - Any Linux / macOS (local venv):
     ```bash
     ./tools/get_toolchain.sh
     python3 -m venv .venv && .venv/bin/pip install Pillow fonttools
     ```
2. Compile the firmware for your exact hardware model:
   - SMK-37 Elite:
     ```bash
     BOARD=smk37 MODEL=elite FELUCCA_SLICE=0 ./build.sh
     ```
   - SMK-37 Pro (untested):
     ```bash
     BOARD=smk37 FELUCCA_SLICE=0 ./build.sh
     ```
   *(If using the local `.venv`, activate it first or prefix with `PATH="$PWD/.venv/bin:$PATH"`.)*

# License
This project is licensed under **GPL-3.0-only**, matching upstream [Skiff](https://github.com/illuminus5/skiff) and the open-source **Optimist** Bluetooth stack.
