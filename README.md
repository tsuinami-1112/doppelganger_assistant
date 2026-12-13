# Doppelgänger Assistant

A professional GUI application for calculating card data and automating Proxmark3 operations for every card type that Doppelgänger Core and Stealth support. This tool streamlines the card-writing process for physical penetration testing by providing an intuitive interface with dual output displays, visual separators, and one-click clipboard copying, eliminating the need to memorize complex Proxmark3 syntax or dig through notes.

![Doppelgänger Assistant GUI](https://github.com/tweathers-sec/doppelganger_assistant/blob/main/img/assistant_gui_write.png)

## Features

* **Modern GUI Interface**: Intuitive two-column layout with dedicated status and command output displays
* **Card Operations**: Automatically generates and executes Proxmark3 commands for writing, verifying, and simulating cards
* **Direct Execution**: Execute write, verify, and simulate operations directly from the GUI with your Proxmark3
* **Cross-Platform**: Available for macOS, Linux, and Windows (via WSL)
* **Card Discovery**: Automatically detect card types and read card data
* **Hotel Access Control**: Complete MIFARE card recovery and analysis tools
* **Terminal Integration**: Launch Proxmark3 in a separate terminal window
* **Flipper Zero Export**: Save any supported card as a Flipper Zero file (`.rfid`, `.picopass` or `.nfc`) to copy to its SD card and emulate

## Installation

These steps install this fork, which adds [Flipper Zero export](#flipper-zero-export). The upstream installers and release downloads install the original app without it, so the app is built from this repository.

### Windows (WSL)

1. Open **PowerShell as Administrator** and run the installer. It sets up WSL2 with Ubuntu, USB passthrough for the Proxmark3, the Proxmark3 software and desktop shortcuts. It needs physical hardware, not a virtual machine.

   ```powershell
   irm https://raw.githubusercontent.com/tsuinami-1112/doppelganger_assistant/main/installers/doppelganger_install_windows.ps1 | iex
   ```

   - Choose **Ubuntu 24.04**. If it asks you to reboot, reboot, run the same command again and answer **y** to re-install.
   - It builds the Proxmark3 firmware for an **RDV4 with Blueshark** without asking. Answer **y** to "Flash Proxmark3 firmware?" only if that is your device, and plug it in first. Otherwise answer **N** and see [Proxmark3 firmware on Windows](#proxmark3-firmware-on-windows).

2. The installer puts the upstream app into WSL. To replace it with this fork, open WSL with `wsl -d Ubuntu-doppelganger_assistant` and run [Build the app](#build-the-app).

3. Start the app from the **Launch Doppelganger Assistant** desktop shortcut. Flipper Zero files are saved to `\\wsl.localhost\Ubuntu-doppelganger_assistant\home\doppelganger\doppelganger_flipper`.

#### Proxmark3 firmware on Windows

To flash later (for example, if the Proxmark3 wasn't plugged in during the installer), plug it in and run the command at the end of this section. Don't re-run the installer for this: it wipes WSL and starts over.

For any model other than an RDV4 with Blueshark, first rebuild Proxmark3 inside WSL for your device (`easy-512kb` or `rdv4-no-blueshark`). Answer **n** to reinstalling Doppelganger Assistant and **y** to reinstalling Proxmark3:

```bash
bash /mnt/c/doppelganger_assistant/wsl_doppelganger_install.sh --device easy-512kb
```

To flash, plug in the Proxmark3 and run this in a new PowerShell window as Administrator:

```powershell
powershell -ExecutionPolicy Bypass -File C:\doppelganger_assistant\proxmark_flash.ps1
```

### Linux and Raspberry Pi

For Ubuntu, Debian, Kali and Raspberry Pi OS on x86-64 or 64-bit ARM. On a Raspberry Pi 5, use a 64-bit OS.

1. [Build the app](#build-the-app).
2. Build and install Proxmark3 (Iceman):

   ```bash
   sudo apt install --no-install-recommends -y git ca-certificates build-essential pkg-config \
     libreadline-dev gcc-arm-none-eabi libnewlib-dev qtbase5-dev \
     libbz2-dev liblz4-dev libbluetooth-dev libpython3-dev libssl-dev libgd-dev
   git clone https://github.com/RfidResearchGroup/proxmark3.git ~/src/proxmark3
   cd ~/src/proxmark3 && cp Makefile.platform.sample Makefile.platform
   nano Makefile.platform   # set your device, see below
   make clean && make -j$(nproc) && sudo make install PREFIX=/usr/local
   sudo usermod -aG dialout $USER   # serial port access; log out and back in afterwards
   ```

   In `Makefile.platform`, set the lines for your device and comment out any other `PLATFORM=` line:
   - **RDV4 with Blueshark:** `PLATFORM=PM3RDV4` and `PLATFORM_EXTRAS=BTADDON`
   - **RDV4 without Blueshark:** `PLATFORM=PM3RDV4`
   - **Proxmark3 Easy (512KB):** `PLATFORM=PM3GENERIC` and `PLATFORM_SIZE=512`

   Then plug in the Proxmark3 and flash the matching firmware with `pm3-flash-all`.

3. Start the app with `doppelganger_assistant`.

### macOS

Install the Xcode Command Line Tools (`xcode-select --install`) and [Homebrew](https://brew.sh) first.

```bash
brew install go && brew install --cask xquartz
brew tap RfidResearchGroup/proxmark3
brew install --HEAD --with-blueshark rfidresearchgroup/proxmark3/proxmark3
git clone https://github.com/tsuinami-1112/doppelganger_assistant.git ~/src/doppelganger_assistant
cd ~/src/doppelganger_assistant/src
go mod init doppelganger_assistant && go get fyne.io/fyne/v2@v2.8.4 && go mod tidy
go build -o doppelganger_assistant . && sudo mkdir -p /usr/local/bin && sudo install -m 0755 doppelganger_assistant /usr/local/bin/
```

The third line installs Proxmark3 for an RDV4 with Blueshark. Use `--HEAD` alone for an RDV4 without Blueshark, or `--HEAD --with-generic` for a Proxmark3 Easy. Start the app with `doppelganger_assistant`.

### Build the app

The Windows (inside WSL), Linux and Raspberry Pi steps use this. It installs Go from go.dev, because the Fyne GUI library needs Go 1.26 or newer, and pins Fyne to the tested version.

```bash
sudo apt update && sudo apt install -y git curl build-essential pkg-config xterm \
  libgl1-mesa-dev xorg-dev libwayland-dev libxkbcommon-dev
curl -fsSL "https://go.dev/dl/go1.27.5.linux-$(dpkg --print-architecture).tar.gz" -o /tmp/go.tgz \
  && sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf /tmp/go.tgz && rm /tmp/go.tgz
sudo ln -sf /usr/local/go/bin/go /usr/local/bin/go
git clone https://github.com/tsuinami-1112/doppelganger_assistant.git ~/src/doppelganger_assistant
cd ~/src/doppelganger_assistant/src
go mod init doppelganger_assistant && go get fyne.io/fyne/v2@v2.8.4 && go mod tidy
go build -o doppelganger_assistant . && sudo install -m 0755 doppelganger_assistant /usr/local/bin/
```

To confirm this fork is installed, run the command below. It should print a `FLIPPER ZERO` block; the upstream app rejects `-f`.

```bash
doppelganger_assistant -t prox -bl 26 -fc 123 -cn 4567 -f
```

### Updating

Run this (on Windows, inside WSL):

```bash
cd ~/src/doppelganger_assistant && git pull && cd src && go mod tidy && go build -o doppelganger_assistant . && sudo install -m 0755 doppelganger_assistant /usr/local/bin/
```

Ignore the app's "Update Available" popup, which refers to the upstream app. On Windows, don't run `wsl_update.ps1`: it replaces this fork with the upstream app. If that happens, run the command above.

To update Proxmark3 on Linux or in WSL, run `cd ~/src/proxmark3 && git pull && make clean && make -j$(nproc) && sudo make install PREFIX=/usr/local`. On macOS, run `brew upgrade --fetch-HEAD proxmark3`. Then flash it with `pm3-flash-all`, or with `proxmark_flash.ps1` on Windows.

### Uninstalling

- **Windows:** in PowerShell as Administrator, run the command below. It removes the WSL environment, `C:\doppelganger_assistant`, the desktop shortcuts and usbipd.

  ```powershell
  powershell -ExecutionPolicy Bypass -Command "irm https://raw.githubusercontent.com/tsuinami-1112/doppelganger_assistant/main/scripts/uninstall.ps1 | iex"
  ```

- **Linux, Raspberry Pi and macOS:** run `sudo rm /usr/local/bin/doppelganger_assistant && rm -rf ~/src/doppelganger_assistant`. To remove Proxmark3, run `sudo make uninstall PREFIX=/usr/local` in `~/src/proxmark3` (Linux), or `brew uninstall proxmark3` (macOS).

## What Doppelgänger Assistant Can Do

The Doppelgänger Assistant provides a complete card analysis and cloning workflow, from initial detection through successful write operations. The application automatically identifies card technologies, extracts credential data, recovers encryption keys, and writes cloned cards with verification.

### Intelligent Card Detection

The Card Discovery feature automatically scans for both Low Frequency and High Frequency chips, identifying dual-chip cards and determining specific card technologies including HID Prox, iCLASS, PicoPass, MIFARE, and more. Results include decoded Wiegand data with facility codes and card numbers when available.

![Card Discovery](https://github.com/tweathers-sec/doppelganger_assistant/blob/main/img/assistant_detect_card_type.png)

### Hotel Key Card Analysis

The Hotel Access Control section provides specialized tools for MIFARE-based hotel key systems. Card Info retrieval automatically identifies Saflok hotel key cards and displays detailed card information including UID, card type, magic capabilities, and PRNG detection. The raw Proxmark3 output includes comprehensive Saflok metadata when available.

![Saflok Hotel Key Detection](https://github.com/tweathers-sec/doppelganger_assistant/blob/main/img/assistant_detect_hotel_key.png)

### Automated Key Recovery

The MIFARE attack tools include multiple recovery methods: Autopwn (automatic multi-method), Darkside, Nested, Hardnested, Static Nested, Bruteforce, and NACK vulnerability testing. Autopwn automatically selects the best attack method based on card characteristics. Results display comprehensive recovery summaries showing sectors recovered, total keys found, recovery methods used, and automatic dump file generation for immediate card cloning.

![MIFARE Autopwn](https://github.com/tweathers-sec/doppelganger_assistant/blob/main/img/assistant_mifare_autopwn.png)

### Corporate Access Card Operations

The Corporate Access Control section supports reading and writing iCLASS, PicoPass, AWID, HID Prox, Indala, Avigilon, and other corporate card technologies. Card data is automatically parsed from Proxmark3 output to extract facility codes, card numbers, bit lengths, format types (H10301, C1k35s, etc.), CSN values, and raw hex data. The integrated workflow allows immediate writing to blank cards with optional verification.

![iCLASS Card Reading](https://github.com/tweathers-sec/doppelganger_assistant/blob/main/img/assistant_read_corporate_card.png)

### Complete Cloning Workflow

Doppelgänger Assistant integrates seamlessly with Doppelgänger RFID hardware and Proxmark3 devices. Credentials captured with Doppelgänger readers can be directly imported into the GUI for analysis and writing. The application supports reading cards from multiple manufacturers, parsing the data from the web interface, and executing write operations with real-time status updates and verification.

![Integrated Write Workflow](https://github.com/tweathers-sec/doppelganger_assistant/blob/main/img/assistant_gui_write.png)

### Flipper Zero Export

Every card type in the Corporate Access Control section can also be saved as a Flipper Zero file instead of being written or simulated with a Proxmark3. Choose **Export Flipper Zero File** as the action in the GUI, or add `-f` on the command line. The file is saved in the Flipper's SD card folder layout, ready to copy over and emulate with the Flipper's 125 kHz RFID or NFC app, or the PicoPass app for iCLASS. See [Exporting cards to a Flipper Zero](#exporting-cards-to-a-flipper-zero) for the file types and steps.

## Changelog

### Unreleased

**New Features:**
* Added Flipper Zero export: the **Export Flipper Zero File** action in the GUI and the `-f` / `-o <dir>` flags on the command line save the card as a `.rfid`, `.picopass` or `.nfc` file for the Flipper's SD card, with no Proxmark3 needed
* PROX, Avigilon and Indala 27/29-bit cards export as HID keys that send the same frame as `lf hid sim -w <format>`; AWID, Indala 26-bit and EM4100 cards use the Flipper's native key types
* iCLASS cards export as legacy PicoPass files with HID standard keys, their own CSN and an encrypted credential block, ready for the PicoPass app to emulate
* MIFARE cards export as MIFARE Classic 1K files with the captured UID, and PIV cards as UID-only ISO14443-4A files
* Each export prints the SD card path, a copy command, where to emulate it on the Flipper and, for LF cards, the Flipper CLI `rfid emulate` command

**Development:**
* Added Go unit tests for the Wiegand packing, iCLASS key diversification and Flipper file contents, checked against Proxmark3 and Flipper firmware test vectors

### Version 1.1.2 (December 18, 2025)

**New Features:**
* Added LAUNCH PM3 button to open Proxmark3 in a separate terminal window
* Added Card Discovery section with automatic card type detection
* Added READ CARD DATA functionality for all supported card types
* Added Hotel / Residence Access Control section with MIFARE tools
* Added dual chip card detection for cards with both LF and HF capabilities
* Added automatic card info retrieval when MIFARE cards are detected

**Improvements:**
* Improved card detection to show specific MIFARE types and magic capabilities
* Enhanced card verification with clearer success messages
* Better error handling and user feedback throughout the application
* Improved iCLASS card reading with automatic decryption support

### Version 1.1.1

* Initial release with core card writing, verification, and simulation features
* Support for PROX, iCLASS, AWID, Indala, Avigilon, EM4100, PIV, and MIFARE cards

## Doppelgänger Devices

You can purchase a Stealth reader, Doppelgänger Dev Board, or fully assembled long-range readers from the [Physical Exploitation Store](https://store.physicalexploit.com/). For the open-source firmware, check out [Doppelgänger Core](https://github.com/mwgroup-io/Doppelganger_Core).

## Supported Proxmark3 Devices

Doppelgänger Assistant works with the [Iceman fork of Proxmark3](https://github.com/RfidResearchGroup/proxmark3) and supports the following device types:

* **Proxmark3 RDV4** - With or without Blueshark Bluetooth addon
* **Proxmark3 Easy (512KB)** - Generic platform support

Set your device type when you install Proxmark3 (see [Installation](#installation)).

## Corporate PACS Card Types

Below are the officially supported corporate PACS card types based on Doppelgänger firmware. Hotel/Mifare key card support was added in version 1.1.2 with key recovery and cloning capabilities. Note, hotel key card / detailed Mifare anaylsis s not in alignment with captured data using Doppelgänger products. This is just an added feature to support physical penetration testing efforts and is considered a work in progress.

| Card Types                  | Core | Stealth | FC Range    | CN Range        |
| --------------------------- | ---- | ------- | ----------- | --------------- |
| Keypad PIN Codes            |      | X       | N/A         | N/A             |
| HID H10301 26-bit           | X    | X       | 0–255       | 0–65,535        |
| Indala 26-bit               | X    | X       | 0–255       | 0–65,535        |
| Indala 27-bit               | X    | X       | 0–4,095     | 0–8,191         |
| 2804 WIEGAND 28-bit         | X    | X       | 0–255       | 0–16,383        |
| Indala 29-bit               | X    | X       | 0–4,095     | 0–32,767        |
| ATS Wiegand 30-bit          | X    | X       | 0–2,047     | 0–32,767        |
| HID ADT 31-Bit              | X    | X       | 0–15        | 0–8,388,607     |
| EM4102 / Wiegand 32-bit     | X    | X       | 0–32,767    | 0–65,535        |
| HID D10202 33-bit           | X    | X       | 0–127       | 0–16,777,215    |
| HID H10306 34-bit           | X    | X       | 0–65,535    | 0–65,535        |
| HID Corporate 1000 35-bit   | X    | X       | 0–4,095     | 0–1,048,575     |
| HID Simplex 36-bit (S12906) | X    | X       | 0–255       | 0–65,535        |
| HID H10304 37-bit           | X    | X       | 0–65,535    | 0–524,287       |
| HID H800002 46-bit          | X    | X       | 0–16,383    | 0–1,073,741,823 |
| HID Corporate 1000 48-bit   | X    | X       | 0–4,194,303 | 0–8,388,607     |
| AWID 50-bit                 | X    | X       | 0–65,535    | 0–8,388,607     |
| Avigilon 56-bit             | X    | X       | 0–1,048,575 | 0–4,194,303     |
| C910 PIVKey                 | X    | X       | N/A         | N/A             |
| MIFARE (Various Types)      | X    | X       | N/A         | N/A             |

Supported technologies include:

* iCLASS(Legacy/SE/Seos) *Note: Captured SE and Seos cards can only be written to iCLASS 2k cards*
* PROX
* Indala
* AWID
* Avigilon
* EM4102
* PIV (UID Only - As that is what is provided via the readers wiegand output)
* MIFARE (UID Only - As that is what is provided via the readers wiegand output)

## Development

### Building from Source

To build Doppelganger Assistant from source:

```bash
# Clone the repository
git clone https://github.com/tsuinami-1112/doppelganger_assistant.git
cd doppelganger_assistant

# Build for current platform
./build.sh

# Build for all platforms (requires Docker)
./build_all.sh
```

### Project Structure

- **`src/`** - Contains all Go source code and module files
- **`installers/`** - Platform-specific installation scripts
- **`scripts/`** - Utility scripts for WSL and Windows setup
- **`build.sh`** - Single-platform build script
- **`build_all.sh`** - Multi-platform build script using fyne-cross

### Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes in the `src/` directory
4. Test your changes with `./build.sh`
5. Submit a pull request

## Usage

### Launching the GUI

The Doppelgänger Assistant GUI launches by default when you run the application:

```sh
doppelganger_assistant
```

Or explicitly launch in GUI mode:

```sh
doppelganger_assistant -g
```

### GUI Workflow

1. **Select Card Type**: Choose from PROX, iCLASS, AWID, Indala, Avigilon, EM4100, PIV, or MIFARE
2. **Choose Bit Length**: Select the appropriate bit length for your card type (automatically filtered based on card type)
3. **Enter Card Data**: Input facility code, card number, hex data, or UID as required for the selected card type
4. **Choose Action**:
   - **Generate Only**: Displays Proxmark3 commands for manual execution without writing
   - **Write & Verify**: Writes card data to a blank card and verifies the result
   - **Simulate Card**: Simulates the card using your Proxmark3 device
   - **Export Flipper Zero File**: Saves the card as a Flipper Zero file under `~/doppelganger_flipper/` (no Proxmark3 needed); see [Exporting cards to a Flipper Zero](#exporting-cards-to-a-flipper-zero)
5. **Execute**: Click the EXECUTE button to run the operation
6. **Monitor Output**: 
   - **Status Output** (top panel): Color-coded status messages with operation progress
   - **Command Output** (bottom panel): Detailed Proxmark3 command results with visual separators
7. **Copy Results**: Click COPY OUTPUT to copy all command results to your clipboard
8. **Reset**: Click RESET to clear all fields and start over

The dual output panels provide clear separation between status updates and command results, with visual spacers (e.g., `|----------- WRITE #1 -----------|`) making it easy to distinguish between multiple write attempts or verification steps.

### Video Demo

Below is a quick video demo of the usage:

[![Doppelgänger Assistant Demo](https://img.youtube.com/vi/RfWKgS-U8ws/0.jpg)](https://youtu.be/RfWKgS-U8ws)

### Commandline Usage Examples

#### Generating commands for writing iCLASS cards

This command will generate the command needed to encode iCLASS (Legacy/SE/Seos) card data to an iCLASS 2k card:

```sh
doppelganger_assistant -t iclass -bl 26 -fc 123 -cn 4567

[>>] Writing to iCLASS 2k card...
[>>] Command: hf iclass encode -w H10301 --fc 123 --cn 4567 --ki 0
```

#### Writing iCLASS card data with verification

By adding the `-w` (write) and `-v` (verify) flags, the application will use your Proxmark3 to write and verify the card data:

```sh
doppelganger_assistant -t iclass -bl 26 -fc 123 -cn 4567 -w -v

|----------- WRITE -----------|
[..] Encoding iCLASS card data...
[>>] Command: hf iclass encode -w H10301 --fc 123 --cn 4567 --ki 0

[=] Session log /Users/user/.proxmark3/logs/log_20250105120000.txt
[+] loaded `/Users/user/.proxmark3/preferences.json`
[+] execute command from commandline: hf iclass encode -w H10301 --fc 123 --cn 4567 --ki 0
[+] Using UART port /dev/tty.usbmodem101
[+] Communicating with PM3 over USB-CDC
[+] Encoding successful

[OK] Write complete - starting verification

|----------- VERIFICATION -----------|
[..] Verifying card data - place card flat on reader...

[=] Session log /Users/user/.proxmark3/logs/log_20250105120005.txt
[+] execute command from commandline: hf iclass rdbl --blk 7 --ki 0
[+] Using key[0] AE A6 84 A6 DA B2 32 78
[+] block   7/0x07 : 00 00 00 00 06 F6 23 AE

[OK] Verification successful - Block 7: 00 00 00 00 06 F6 23 AE
[OK] Card contains: 26-bit, FC: 123, CN: 4567
```

#### Simulating PIV/MF Cards

Using the UID provided by Doppelgänger (Core and Stealth), you can simulate the exact wiegand signal with a Proxmark3.

```sh
doppelganger_assistant -uid 5AF70D9D -s -t piv
 
Handling PIV card... 
 
Simulating the PIV card on your Proxmark3: 
 
Executing command: hf 14a sim -t 3 --uid 5AF70D9D 
  
[=] Session log /Users/tweathers/.proxmark3/logs/log_20240614152754.txt
[+] loaded `/Users/tweathers/.proxmark3/preferences.json`
[+] execute command from commandline: hf 14a sim -t 3 --uid 5AF70D9D

[+] Using UART port /dev/tty.usbmodem2134301

```

#### Writing HID Prox cards with multiple attempts

LF cards (Prox, AWID, Indala, Avigilon, EM) automatically perform 5 write attempts with visual separators:

```sh
doppelganger_assistant -t prox -bl 46 -fc 123 -cn 4567 -w

[..] Writing Prox card (5 attempts)...

|----------- WRITE #1 -----------|
[+] Using UART port /dev/tty.usbmodem101
[+] Communicating with PM3 over USB-CDC
[+] Wrote block successfully
[..] Move card slowly... Write attempt #1 complete

|----------- WRITE #2 -----------|
[+] Using UART port /dev/tty.usbmodem101
[+] Communicating with PM3 over USB-CDC
[+] Wrote block successfully
[..] Move card slowly... Write attempt #2 complete

|----------- WRITE #3 -----------|
... (continues for all 5 attempts)

[OK] All 5 write attempts complete
```

#### Writing Avigilon 56-bit cards

Avigilon cards are written with 5 attempts like other LF cards:

```sh
doppelganger_assistant -t avigilon -bl 56 -fc 118 -cn 1603 -w

[..] Writing Avigilon card (5 attempts)...

|----------- WRITE #1 -----------|
[+] Using UART port /dev/tty.usbmodem101
[+] Communicating with PM3 over USB-CDC
lf hid clone -w Avig56 --fc 118 --cn 1603
[..] Move card slowly... Write attempt #1 complete

... (continues for all 5 attempts)
```

#### Simulating Avigilon cards

Using the Avigilon card data, you can simulate the exact signal with a Proxmark3:

```sh
doppelganger_assistant -t avigilon -bl 56 -fc 118 -cn 1603 -s

Simulating the Avigilon card on your Proxmark3: 

Executing command: lf hid sim -w Avig56 --fc 118 --cn 1603 

Simulation is in progress... If your Proxmark3 has a battery, you can remove the device and the simulation will continue. 

To end the simulation, press the `pm3 button`.
```

#### Exporting cards to a Flipper Zero

The `-f` flag saves the card as a file that the Flipper Zero's own apps load from its SD card, so a captured credential can be emulated with a Flipper instead of a Proxmark3. Files are written to `~/doppelganger_flipper/` (change it with `-o <dir>`) in the same folder layout as the SD card, so the folder's contents can be copied straight onto the card's root.

```sh
doppelganger_assistant -t prox -bl 26 -fc 123 -cn 4567 -f

|----------- FLIPPER ZERO -----------|
Saved:    /home/user/doppelganger_flipper/lfrfid/prox_H10301_123_4567.rfid
SD card:  /ext/lfrfid/prox_H10301_123_4567.rfid
Copy:     cp "/home/user/doppelganger_flipper/lfrfid/prox_H10301_123_4567.rfid" "<SD card mount>/lfrfid/"
Emulate:  125 kHz RFID > Saved > prox_H10301_123_4567 > Emulate
CLI:      rfid emulate H10301 7B11D7

Filetype: Flipper RFID key
Version: 1
Key type: H10301
Data: 7B 11 D7
```

Copy the file with an SD card reader or qFlipper's file manager, then emulate it from the app shown on the `Emulate` line. For LF cards, the `CLI` line emulates the same card from the Flipper's USB command line without copying anything.

| Card type | Flipper file | SD card folder | Emulate from |
| --- | --- | --- | --- |
| PROX 26-bit | `.rfid` (H10301) | `/ext/lfrfid/` | 125 kHz RFID |
| PROX 28–37-bit, Indala 27/29-bit | `.rfid` (HIDProx) | `/ext/lfrfid/` | 125 kHz RFID |
| PROX 46/48-bit, Avigilon 56-bit | `.rfid` (HIDExt) | `/ext/lfrfid/` | 125 kHz RFID |
| AWID 26/50-bit | `.rfid` (AWID) | `/ext/lfrfid/` | 125 kHz RFID |
| Indala 26-bit | `.rfid` (Indala26) | `/ext/lfrfid/` | 125 kHz RFID |
| EM4100 / Net2 | `.rfid` (EM4100) | `/ext/lfrfid/` | 125 kHz RFID |
| iCLASS | `.picopass` (legacy, standard keys) | `/ext/apps_data/picopass/` | PicoPass app (Flipper Apps catalog) |
| MIFARE | `.nfc` (MIFARE Classic 1K) | `/ext/nfc/` | NFC |
| PIV | `.nfc` (ISO14443-4A, UID only) | `/ext/nfc/` | NFC |

HID formats are encoded so the Flipper puts the same frame on the air as `lf hid sim -w <format>`. A few things to know before relying on an exported file:

* **iCLASS:** files are legacy cards using HID's standard keys and transport encryption, each with its own CSN in HID's range. Readers configured for Elite or SE/Seos keys will not accept them, and emulating them needs the PicoPass app from the Flipper Apps catalog.
* **Indala 26-bit:** files follow the Flipper's own FC/CN conversion, which stores the Wiegand parity bits in the frame. Proxmark3's default `lf indala clone` sets those two bits differently for roughly half of all FC/CN combinations, so test against the target reader.
* **PIV:** files emulate the UID only, for readers that send the UID over Wiegand.
* **Command line:** PROX 28-bit and AWID 50-bit cards export from the GUI; the command line's bit-length checks do not accept them yet.

## Legal Notice

This application is intended for professional penetration testing and authorized security assessments only. Unauthorized or illegal use/possession of this software is the sole responsibility of the user. Mayweather Group LLC, Practical Physical Exploitation, and the creator are not liable for illegal application of this software.

## License

[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/)

This work is licensed under a [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License](https://creativecommons.org/licenses/by-nc-nd/4.0/).

**You are free to:**
* **Share** — copy and redistribute the material in any medium or format

**Under the following terms:**
* **Attribution** — You must give appropriate credit, provide a link to the license, and indicate if changes were made.
* **NonCommercial** — You may not use the material for commercial purposes.
* **NoDerivatives** — If you remix, transform, or build upon the material, you may not distribute the modified material.

See the [LICENSE](LICENSE) file for the full license text.

## Support

For professional support and documentation, visit:
* [Practical Physical Exploitation Documentation](https://docs.physicalexploit.com/)
* [GitHub Issues](https://github.com/tweathers-sec/doppelganger_assistant/issues)
* [Professional Store](https://store.physicalexploit.com/)

## Credits

Developed by Travis Weathers ([@tweathers-sec](https://github.com/tweathers-sec))  
Copyright © 2025 Mayweather Group, LLC

---

*This software works in conjunction with [Doppelgänger Core](https://github.com/mwgroup-io/Doppelganger_Core) and Doppelgänger hardware devices.*
