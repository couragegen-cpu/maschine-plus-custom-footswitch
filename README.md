# Maschine+ Custom Footswitch

Configure your footswitch (single 1-button or dual TRS 2-button) directly from **Settings → Hardware → Page 2** on Native Instruments **Maschine+** (tested on 3.7.3). Settings are automatically saved on the SD card.

## Features
- **Pedal Type:** `Simple (1 btn)` or `Double (TRS)` (independent Tip & Ring assignment)
- **Polarity:** `Normal (NO)` or `Inverted (NC)` (supports both normally-open and normally-closed pedals)
- **8 Assignable Actions:**
  1. **Restart / Stop** – restarts from the beginning if stopped, stops if playing
  2. **Rec Seq** – toggles sequencer recording
  3. **Sampling** – starts/stops sampling on the focused pad from any page
  4. **Looper** – arms/records in Loop mode without stopping transport
  5. **Morph** – cycles through your saved Lock States/Snapshots in a loop (`1 → 2 → 3 → 1`) with full morphing
  6. **Scene Prev / Scene Next** – switches Scenes/Sections with wrap-around (loops back to the first/last scene)
  7. **CC 64** – real MIDI Sustain pedal (`127` on press / `0` on release)

## Download
Download `MaschinePlus-Footswitch-Pack.zip` from the **[Releases](../../releases)** page on the right.

## Prerequisites on Maschine+
In **Settings → System → Advanced**:
- Unlock Maschine+ Lab advanced features
- Set **Custom Resources** = **ON**
- Set **SSH Access** = **ON** (note the displayed password)
- Connect Maschine+ to the same Wi-Fi network as your computer

## Installation

### Method 1: Automatic Installer (Recommended – Mac & Windows)
Installs the Lua scripts + the virtual MIDI bridge required for **Morph** (Lock State cycling) and **CC 64**.

1. Unzip `MaschinePlus-Footswitch-Pack.zip`.
2. Run the installer:
   - **Mac:** Right-click `INSTALL_MAC.command` → **Open**
   - **Windows:** Double-click `INSTALL_WINDOWS.bat`
3. Press **Enter** (or type your Maschine+ IP if needed), type `yes` if asked, and enter your SSH password.
4. On your Maschine+:
   - **Settings → System → Advanced → RELOAD**
   - **Settings → MIDI → Page 1:** enable **`Maschine+ Footswitch`** under *Input Devices* *(reboot Maschine+ if it doesn't show up yet)* and make sure *MIDI Input → Default* is set to **Focus** (for CC 64).
   - **Settings → MIDI → Page 2 (*MIDI Change*):** set **Lock**, Source = **Program Change**, Channel = **16**.
   - **Settings → Hardware → Page 2:** configure `PEDAL TYPE`, `TIP`, `RING`, and `POLARITY`!

### Method 2: Manual SD Card Install (No SSH / No Terminal)
Copy the `Custom` folder to your SD card under `Native Instruments/Maschine Resources/Custom/`, then press **RELOAD** on Maschine+. *(All actions work except Snapshot Morph cycling & CC 64.)*

## Uninstall
Run `UNINSTALL_MAC.command` (Mac) or `UNINSTALL_WINDOWS.bat` (Windows), then press **RELOAD** on Maschine+.
