# skiff-sonar
A patch that adds bluetooth midi and a DAW mode to [skiff](https://github.com/illuminus5/skiff) for the M-Vave SMK-37. Does NOT work on Skiff for the M-Vave FM-1. Only tested with SMK-37 Elite; SMK-37 Pro untested. Tested bluetooth hosting with a M-Vave FM-1 running [shrub](https://shrub.audio/) 2.27.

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
  - **Scale & Arpeggiator:**  Tap **SCALE** or **ARP** to get to skiff's scale/chord and arpeggiator menus, which ...work for MIDI signals. You can still reach skiff's settings menu by holding **PATCH**.
  - **Return to DAW Screen:** Briefly tap **PATCH** while in DAW Mode if you navigated to another page.
- **Drum Pad Mode (`FADER BANK + BT`):** Toggles the 16 pads between step-sequencer entry (`STEPS`) and live pad performance (`DRUMS`) on the active track's MIDI channel.
- **Synced Dual Start (Hold `SEQ PLAY`):** Launches both the SMK-37 and FM-1 sequencers simultaneously in phase using BLE queue-delta latency compensation. A short tap stops playback normally.

## How to Build
Because precompiled `.fwsc` images bundle proprietary JieLi Bluetooth stack binaries, this repository builds `skiff-smk37-elite.fwsc` directly from upstream source using `smk37-sonar.patch`.

### Option 1: One-Click Cloud Build (Recommended — Zero Setup)
Uses GitHub Actions (`.github/workflows/build.yaml`) to compile the firmware on a free GitHub Linux runner in ~60 seconds. No WSL, Python, Git, or compiler installation required.

1. Click **Fork** in the top-right corner of [`Atypix734/skiff-sonar`](https://github.com/Atypix734/skiff-sonar) to create a copy on your GitHub account.
2. In your forked repository, open the **Actions** tab and click **I understand my workflows, go ahead and enable them** (if prompted).
3. Select **Build Skiff Sonar Firmware** in the left sidebar, then click **Run workflow** -> **Run workflow**.
4. Wait ~60 seconds for the green checkmark, click the completed workflow run, and download **`skiff-smk37-elite-firmware`** under **Artifacts**.
5. Extract the `.zip` archive to get `skiff-smk37-elite.fwsc`.

### Option 2: Local Build (Linux / macOS — use Option 1 or WSL on Windows)
1. Fetch the required JieLi AC79 SDK boot/config files:
   ```bash
   git clone --depth 1 --filter=blob:none --sparse --branch AC79NN_SDK_V1.2.1_2023-12-13 \
     [https://gitee.com/Jieli-Tech/fw-AC79_AIoT_SDK.git](https://gitee.com/Jieli-Tech/fw-AC79_AIoT_SDK.git) "$HOME/fw-AC79_AIoT_SDK"
   git -C "$HOME/fw-AC79_AIoT_SDK" sparse-checkout set cpu/wl82/tools
   ```

2. Clone upstream `skiff` (`v2.8`) and apply the patch:
   ```bash
   git clone --branch v2.8 [https://github.com/illuminus5/skiff](https://github.com/illuminus5/skiff)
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

## Flashing
Once compiled, flash `build/skiff-smk37-elite.fwsc`/`build/skiff-smk37-pro.fwsc` to your SMK-37 Elite/Pro using [`M-Flasher`](https://github.com/jvitkauskas/m-flasher) and power-cycle the unit. Do not force-flash skiff-smk37-elite.fwsc onto an SMK-37 Pro (or vice versa), since differing GPIO pin mappings can break the screen and button-combo recovery mode.

## License
Licensed under the **GNU General Public License v3.0 (GPL-3.0)** to match upstream `illuminus5/skiff`.
