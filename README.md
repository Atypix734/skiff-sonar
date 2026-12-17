A patch that adds bluetooth midi and a DAW mode to [skiff](https://github.com/illuminus5/skiff) for the M-Vave SMK-37. Does NOT work on Skiff for the M-Vave FM-1. Only tested with SMK-37 Elite; SMK-37 Pro untested. Tested bluetooth hosting with a M-Vave FM-1 running [shrub](https://shrub.audio/) 2.27.

**[v1.0 OF SKIFF SONAR](https://github.com/Atypix734/skiff-sonar/releases/tag/v1.0_BETA) ONLY TESTED WITH [SKIFF 2.8](https://github.com/illuminus5/skiff/releases/tag/v2.8)!** Unknown if later versions of skiff will patch with later versions of skiff-sonar.

# Features
- **Synced Dual Start (`SEQ PLAY` hold >= 0.4 s):** Launches both the SMK-37 and FM-1 sequencers in phase using dynamic BLE queue-delta latency compensation (`ble_tx_delta_ms`).
- **DAW Mode Soloing (`KNOB BANK + BT`):** Keeps your SMK-37 backing sequence playing internally while routing live keys, Channel 10 drum pads (`notes 36–51`), wheels, faders, and encoders exclusively to the FM-1.
- **In-Playback Bluetooth Control (`PATCH + BT`):** Allows enabling the Bluetooth radio and connecting as host or device.

# Usage & Controls

## 1. Connecting via Bluetooth
1. Press **PATCH + BT** to open the Bluetooth menu (works even while a sequence is actively playing).
2. Turn **Radio** to **ON** using **K5** or **OCT+**
3. Scroll using **K4** and make sure mode is set to **CONNECT OUT**.
4. Select your target device from the list at the bottom of the menu, and turn **K5** or **OCT+** to link.
5. Press **OCT-** to exit back to the main screen.

## 2. Switching Modes & Controls
- **DAW Mode (`KNOB BANK + BT`):** Toggles DAW Mode on or off.
  - **Keys & Wheels:** Mutes the SMK-37's internal key voices and routes live keys, pitch bend, mod wheel, and sustain pedal exclusively to the connected BLE MIDI device (FM-1) while any running SMK-37 backing sequence continues playing locally.
  - **16 Pads:** Sends GM drum notes (`36–51`) on **MIDI Channel 10**.
  - **Faders & Knobs:** Sends MIDI CCs on **MIDI Channel 2** (with **FADER BANK** switching fader CC banks).
  - **Scale & Arpeggiator:**  Tap **SCALE** or **ARP** to get to skiff's scale/chord and arpeggiator menus, which ...work for MIDI signals. You can still reach skiff's settings menu by holding **PATCH**.
  - **Return to DAW Screen:** Briefly tap **PATCH** while in DAW Mode if you navigated to another page.
- **Drum Pad Mode (`FADER BANK + BT`):** Toggles the 16 pads between step-sequencer entry (`STEPS`) and live pad performance (`DRUMS`) on the active track's MIDI channel.
- **Synced Dual Start (Hold `SEQ PLAY`):** Launches both the SMK-37 and FM-1 sequencers simultaneously in phase using BLE queue-delta latency compensation. A short tap stops playback normally.

# How to Build
Because precompiled `.fwsc` images bundle proprietary JieLi Bluetooth stack binaries, this repository builds `skiff-smk37-elite.fwsc` directly from upstream source using `smk37-sonar.patch`.

## Option 1: Flashing via Web Browser (Recommended)

You can flash the latest `skiff-sonar` build to your SMK-37 Elite directly from a WebMIDI-compatible browser (such as Chrome, Edge, or Brave):

1. Connect your SMK-37 Elite directly to your computer with a USB data cable and power it on.
2. Close any other apps, DAWs, or browser tabs that might be using the keyboard's MIDI ports.
3. Open the web flasher page in your browser and allow MIDI access when prompted.
4. Click **Load latest build** to fetch the most recent `.fwsc` firmware artifact, then start the flash.
5. Keep the keyboard plugged in and powered on until the update reaches `100%` and reboots.

### If no build is available (90-day artifact expiry)

Pre-built firmware files are stored as GitHub Actions artifacts, which GitHub automatically deletes after **90 days**. If a build hasn't been run in the last 90 days and **Load latest build** comes up empty, you will need to trigger a fresh build yourself:

1. Fork this repository on GitHub (or open your own copy).
2. Go to the **Actions** tab and enable workflows if prompted.
3. Select the build workflow and click **Run workflow**.
4. Once it finishes, download the generated `skiff-smk37-elite-2.8.fwsc` artifact from the run summary and flash it using the web flasher (or `tools/fm1_install.py` locally).

## Option 2: Local Build (Linux / macOS — use Option 1 or WSL on Windows)
1. Fetch the required JieLi AC79 SDK boot/config files:
   ```bash
   git clone --depth 1 --filter=blob:none --sparse --branch AC79NN_SDK_V1.2.1_2023-12-13 \
     [https://gitee.com/Jieli-Tech/fw-AC79_AIoT_SDK.git](https://gitee.com/Jieli-Tech/fw-AC79_AIoT_SDK.git) "$HOME/fw-AC79_AIoT_SDK"
   git -C "$HOME/fw-AC79_AIoT_SDK" sparse-checkout set cpu/wl82/tools
   ```

2. Clone upstream `skiff` (`v2.8`) and apply the patch:
   ```bash
   git clone --depth 1 --branch v2.8 https://github.com/illuminus5/skiff
   cd skiff
   git apply /path/to/smk37-sonar.patch
   ```

3. Install the JieLi toolchain and required Python packages (`Pillow` and `fonttools`):
   - Debian / Ubuntu (system packages, no venv needed):
   ```bash
   ./tools/get_toolchain.sh
   sudo apt install -y python3-pil python3-fonttools
   ```
   - Any Linux / macOS (isolated local venv):
   ```bash
   ./tools/get_toolchain.sh
   python3 -m venv .venv && .venv/bin/pip install Pillow fonttools
   ```

5. Compile the firmware for your exact hardware model:
   - For the SMK-37 Elite:
   ```bash 
   FELUCCA_CAST=0 ./build.sh --board smk37 --model elite
   ```
   
   - For the SMK-37 Pro (untested):
   ```bash
   FELUCCA_CAST=0 ./build.sh --board smk37
   ```
   *(If you used the local `.venv` in step 3, prefix the build command with `PATH="$PWD/.venv/bin:$PATH"`.)*

   The compiled firmware is saved to `build/skiff-smk37-elite.fwsc` (Elite) or `build/skiff-smk37.fwsc` (Pro).

# Flashing
Once compiled, flash `build/skiff-smk37-elite.fwsc`/`build/skiff-smk37-pro.fwsc` to your SMK-37 Elite/Pro using [`M-Flasher`](https://github.com/jvitkauskas/m-flasher) and power-cycle the unit. Do not force-flash skiff-smk37-elite.fwsc onto an SMK-37 Pro (or vice versa), since differing GPIO pin mappings can break the screen and button-combo recovery mode.

# License & Modifications

This project is licensed under **GPL-3.0-only**, matching upstream [Skiff](https://github.com/illuminus5/skiff) (`v2.8`). All modifications are distributed as `smk37-sonar.patch` in the root of this repository alongside the GitHub Actions workflow used to build it. Notable changes relative to stock Skiff `v2.8`:

- Adds BLE-MIDI support for the SMK-37 Elite (`firmware/src/ble/`, `firmware/hal/`).
- Keeps stock `v2.8` flash boundaries (`FLASH_SIZE` / `PRCT` `0x9D000`, `APP_SLOT` `0x97400`) so builds flash cleanly over stock Skiff `v2.8` without overlapping the `VM` region.
- Sets `BLE_DIAG` to `0` (`firmware/src/ble/ble_diag.h`) and disables the built-in `BREAK` and `FUNK` SLICE loops (`tools/gen_samples.py`) to fit within the stock `0x97400` app slot.
