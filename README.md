# skiff-sonar
A patch that adds bluetooth midi and a DAW mode to [skiff](https://github.com/illuminus5/skiff) for the M-Vave SMK-37. Does NOT work on Skiff for the the M-Vave FM-1. Only tested with SMK-37 Elite; SMK-37 Pro untested. 

**[v1.0 OF SKIFF SONAR](https://github.com/Atypix734/skiff-sonar/releases/tag/v1.0_BETA) ONLY TESTED WITH [SKIFF 2.8](https://github.com/illuminus5/skiff/releases/tag/v2.8)!** Unknown if later versions of skiff will patch with later versions of skiff-sonar.

## Features
- **Synced Dual Start (`SEQ PLAY` hold >= 0.4 s):** Launches both the SMK-37 and FM-1 sequencers in phase using dynamic BLE queue-delta latency compensation (`ble_tx_delta_ms`).
- **DAW Mode Soloing (`KNOB BANK + BT`):** Keeps your SMK-37 backing sequence playing internally while routing live keys, Channel 10 drum pads (`notes 36–51`), wheels, faders, and encoders exclusively to the FM-1.
- **In-Playback Bluetooth Control (`PATCH + BT`):** Allows enabling the Bluetooth radio and connecting as host or device.

## Usage & Controls

### 1. Connecting via Bluetooth
1. Press **PATCH + BT** to open the Bluetooth menu (works even while a sequence is actively playing).
2. Turn **Radio** to **ON** using **K5** or **OCT+**
3. Scroll using **K4** and make sure mode is set to **CONNECT OUT**.
4. Select your target device from the list at the bottom of the menu, and turn **K5** or **OCT+** to link.
5. Press **OCT-** to exit back to the main screen.

### 2. Switching Modes & Controls
- **DAW Mode (`KNOB BANK + BT`):** Toggles DAW Mode on or off.
  - **Keys & Wheels:** Mutes the SMK-37's internal key voices and routes live keys, pitch bend, mod wheel, and sustain pedal exclusively to the connected BLE MIDI device (FM-1) while any running SMK-37 backing sequence continues playing locally.
  - **16 Pads:** Sends GM drum notes (`36–51`) on **MIDI Channel 10**.
  - **Faders & Knobs:** Sends MIDI CCs on **MIDI Channel 2** (with **FADER BANK** switching fader CC banks).
  - **Scale & Arpeggiator:**  Tap **SCALE** or **ARP** to get to skiff's scale/chord and arpeggiator menus, which work for midi signals. You can still reach skiff's settings menu by holding **PATCH**
  - **Return to DAW Screen:** Briefly tap **PATCH** while in DAW Mode if you navigated to another page.
- **Drum Pad Mode (`FADER BANK + BT`):** Toggles the 16 pads between step-sequencer entry (`STEPS`) and live pad performance (`DRUMS`) on the active track's MIDI channel.
- **Synced Dual Start (Hold `SEQ PLAY`):** Launches both the SMK-37 and FM-1 sequencers simultaneously in phase using BLE queue-delta latency compensation. A short tap stops playback normally.

## How to Build
Because precompiled `.fwsc` images bundle proprietary JieLi Bluetooth stack binaries, apply `smk37-sonar.patch` and compile locally after setting up the JieLi AC791N toolchain per upstream `SMK37.md`.

### Bash (Linux / macOS / WSL)
1. Clone the upstream repository and apply the patch:
   ```bash
   git clone https://github.com/illuminus5/skiff
   cd skiff
   git apply /path/to/smk37-sonar.patch
   ```
2. Install the two required Python build dependencies (`Pillow` and `fonttools`) and compile:
   
  - **Option A — Debian / Ubuntu / WSL (system packages, no venv needed):**
   ```bash
   sudo apt install -y python3-pil python3-fonttools
   FELUCCA_CAST=0 ./build.sh --board smk37 --model elite
   ```

  - **Option B — Any Linux / macOS (isolated local venv):**
   ``` bash
   python3 -m venv .venv && .venv/bin/pip install Pillow fonttools
   PATH="$PWD/.venv/bin:$PATH" FELUCCA_CAST=0 ./build.sh --board smk37 --model elite
   ```

### PowerShell (Windows)
> **Prerequisite:** Install [Git for Windows](https://git-scm.com/download/win) (includes `git` and Git Bash) or Windows Subsystem for Linux (**WSL**) with a Linux distro installed (`wsl --install`).

1. Clone the upstream repository and apply the patch:
   ```powershell
   git clone https://github.com/illuminus5/skiff
   Set-Location skiff
   git apply C:\path\to\smk37-sonar.patch
   ```
2. Install `Pillow` and `fonttools` and compile using **either** Git Bash or WSL:

   - **Option A — Using Git Bash (Recommended on Windows):**
   ```powershell
   & "C:\Program Files\Git\bin\bash.exe" -c './tools/get_toolchain.sh && python -m venv .venv && cp .venv/Scripts/python.exe .venv/Scripts/python3.exe && .venv/Scripts/pip install Pillow fonttools && PATH="$PWD/.venv/Scripts:$PATH" FELUCCA_CAST=0 ./build.sh --board smk37 --model elite'
   ```

   - **Option B — Using WSL (if you have Ubuntu/Debian installed in WSL):**
   ```powershell
   wsl -e bash -c './tools/get_toolchain.sh && sudo apt install -y python3-pil python3-fonttools && FELUCCA_CAST=0 ./build.sh --board smk37 --model elite'
   ```

## Flashing
Once compiled, flash `build/skiff-smk37-elite.fwsc` to your SMK-37 Elite using [`M-Flasher`](https://github.com/jvitkauskas/m-flasher) and power-cycle the unit.

## License
Licensed under the **GNU General Public License v3.0 (GPL-3.0)** to match upstream `illuminus5/skiff`.
