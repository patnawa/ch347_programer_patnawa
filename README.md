# CH347 II — V2.13 (Patnawa)

A Windows GUI programmer for **SPI NOR flash (25-series)** and **I²C EEPROM
(24-series)** chips, driven over a **WCH CH347T** USB adapter. This build
(`CH347 II 2.13 Patnawa`) ships the application, the CH347 USB driver package,
and the chip database.

![Main window](docs/screenshots/main.png)

---

## Features

- **Read / Write / Erase / Verify / Blank-check** SPI flash and I²C EEPROM
- **Auto** one-click sequence (ID check → erase → write → verify), configurable
  via *Auto Option*
- **Chip Detect** — reads the JEDEC ID and matches it against the built-in
  database of 1500+ chips (Winbond, GigaDevice, Macronix, MXIC, and more)
- **Mass Production** mode — repeats the operation each time a new chip is
  seated in the socket, for batch programming
- Built-in **hex editor** with Fill, Find, and Go-To
- Per-chip **supply voltage** selection (1.8 V / 3.3 V)
- Firmware update for the CH347 adapter, hardware info, and self-check
- Multi-language UI (English / 简体中文 / 繁體中文)

![Operation menu](docs/screenshots/operation-menu.png)

---

## Requirements

- Windows 10 / 11, 64-bit (also runs on Windows 7/8 with the legacy driver)
- A **CH347T** USB adapter (USB `VID_1A86` `PID_55DB`)
- The **CH341PAR** driver installed (included under `Driver/`)

The CH347T USB programmer with a chip seated in its ZIF socket:

<p align="center">
  <img src="docs/hardware.jpg" alt="CH347T USB programmer with ZIF socket" width="420">
</p>

---

## Installation

1. **Install the USB driver** (once per machine). Run as Administrator:
   - `Driver/CH347T-Driver/CH341PAR/SETUP.EXE` — WCH's one-click installer, or
   - manually:
     `pnputil /add-driver "Driver/CH347T-Driver/CH341PAR/WIN 1X/CH341WDM.INF" /install`

   After install, the CH347T shows up in Device Manager as
   *USB HighSpeed-SPI/I2C… CH347T* (class **WCH**). See
   [`Driver/CH347T-Driver/README.txt`](Driver/CH347T-Driver/README.txt) for the
   full driver notes and troubleshooting.

2. **Get the application.** Either:
   - Download the ready-to-run zip from the
     [**Releases**](https://github.com/patnawa/ch347_programer_patnawa/releases)
     page and unzip it, **or**
   - clone this repository.

   Keep **all files in the same folder** — `ch347.exe` needs `CH347DLL.DLL`,
   `borlndmm.dll`, the `*.ini` language files, and `login.dat` (the chip
   database) alongside it.

3. Run **`ch347.exe`**.

---

## Usage

1. Plug in the CH347T. The status bar shows **Device online** and the firmware
   version (e.g. `CH347_VR1.0`) when it's connected.
2. Seat the chip in the ZIF socket. Click **Detect** to auto-identify it, or
   pick **Type → Manufacturer → Name** manually. The *Chip Info* panel fills in
   size, page size, and voltage.
3. Set the **Output Voltage** (1.8 V / 3.3 V) to match the chip. ⚠️ Applying
   3.3 V to a 1.8 V-only part can damage it.
4. To program:
   - **Read** → save the chip contents to a file (*File → Save*).
   - **Write** a file: *File → Open* to load it into the buffer, then
     **Erase** → **Write** → **Verify**, or just click **Auto**.
   - **Blank** checks whether the chip is already erased.
5. For batch work, use **Operation → Mass Production** and swap chips; click
   **Stop** to end.

The log pane and the **Suc / Fal** counters in the status bar report the result
of each operation, with total time and a checksum.

---

## Repository layout

| Path | What it is |
|------|------------|
| `ch347.exe` | The programmer application |
| `CH347DLL.DLL`, `borlndmm.dll` | Required runtime libraries |
| `login.dat` | Chip database (opened by `ch347.exe`) |
| `CN.ini` / `TC.ini` / `EN.ini` | Language files (Simplified / Traditional / English) |
| `dev.ini` | Last-used device/project settings |
| `Driver/` | CH347T USB driver package (WCH CH341PAR v2.6) + the CH347/CH341 SDK headers and import libs |

---

## Notes

- `login.dat` is a Microsoft Jet database that `ch347.exe` opens with a
  built-in password — no separate password is needed to run the program.
- The chip catalog can be extended from within the app via
  *HardWare → Chip Database Modfy*.
- The CH347T's UART interface (a virtual COM port) is served by a separate
  driver, `CH343SER.EXE`, also included under `Driver/`.
