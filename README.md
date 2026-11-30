# bitclock E-Ink Desk Clock and Air Monitor

![bitclock e-paper desk clock showing the time and air quality readings in its printed case](images/cover.jpg)

A quiet desk companion: a 2.71 inch e-paper screen shows the time, the weather and your room air, with CO2 from a Sensirion SCD40, VOC and NOx indices from an SGP41 and temperature and humidity from an SHT40. An ESP32-S3 runs it all, and you set it up from your browser over Bluetooth. The two-part case snaps together without screws.

Remix of [bitclock](https://github.com/goat-hill/bitclock) by Goat Hill Electronics, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

Files of the original project that this guide mentions (PCB, firmware, code, drawings, pictures) are in `source/upstream/` of this repository, under the same folder names; the print files are in `print-files/`.

### How it works

The bitclock board carries an ESP32-S3-WROOM-1-N8 module, a Sensirion SCD40 CO2 sensor, an SGP41 VOC/NOx sensor and an SHT40 temperature and humidity sensor (`bitclock-pcb/rev3a/order/bom.csv`). A 2.71 inch e-paper panel plugs into its 24-pin FPC connector. The firmware (ESP-IDF, FreeRTOS tasks per sensor and for the display) syncs the clock and the weather over Wi-Fi, and you enter the Wi-Fi details from a browser over Bluetooth. Power is any USB-C source of at least 250 mA at 5 V.

### What you need

The Bill of Material lists the cable, the USB power adapter and the filament. Two parts are named purchases, because neither shop lists them:

- **The assembled bitclock board, revision rev3a.** The order files are in this repository (`source/upstream/`) under `bitclock-pcb/rev3a/order/`: Gerbers and drill files, `bom-jlcpcb.csv` (with JLCPCB part numbers for every part) and `pip-jlcpcb.csv` (placement). Upload them to JLCPCB's PCB assembly service as a 4-layer board (the Gerbers include two inner copper layers). The connectors J1 (FH34SRJ-24S display FPC) and J4 (USB-C) are in the BOM file; check the assembly preview for every part before you pay. J2 (a second FPC connector) is for the unreleased BMV080 particulate sensor: the author notes that it and its supporting capacitors can be left off (`bitclock-pcb/README.md`).
- **The e-paper panel: Pervasive Displays E2271KS0C1** (2.71 inch, 176 x 264, 24-pin FPC). The firmware's display driver is written for exactly this panel (`bitclock-fw/main/tasks/eink_display.c`). Buy it from Pervasive Displays or a distributor such as DigiKey or Mouser. Another 2.7 inch panel will not work without driver changes.

Tools: a computer (macOS or Linux) for the firmware build, a USB-C data cable, a 3D printer, and Chrome on a desktop or laptop for the setup.

### 1. Build and flash the firmware first

Flash the board on the bench before it goes into the case.

1. Install ESP-IDF v5.3.4 for the ESP32-S3 (from `bitclock-fw/README.md`):

```
git clone -b v5.3.4 --recursive https://github.com/espressif/esp-idf.git
cd esp-idf
./install.sh esp32s3
source export.sh
```

On macOS the README first installs `cmake ninja dfu-util python@3.12` with Homebrew.

2. Clone the firmware **with its submodules**, because the display library (LVGL) is a git submodule:

```
git clone --recursive https://github.com/goat-hill/bitclock.git
```

3. Build and flash the target for the rev3a board:

```
cd bitclock/bitclock-fw/target-rev2-esp32s3
idf.py build
idf.py flash
idf.py monitor
```

Why `target-rev2-esp32s3`: it compiles with `BOARD_TARGET=2` (`target-rev2-esp32s3/CMakeLists.txt` line 10), and the board-2 pin table in `bitclock-fw/main/pins.h` (SPI MOSI GPIO1, MISO GPIO2, clock GPIO6, display CS GPIO10, BUSY GPIO4, RST GPIO5, DC GPIO7, I2C SDA GPIO8, SCL GPIO9) matches the module nets on the rev3a board file (`bitclock-pcb/rev3a/kicad/canary.kicad_pcb`). The other targets are for older boards.

The board connects through its own USB-C port (the ESP32-S3 native USB). If flashing does not start, hold the BOOT button while plugging in USB.

### 2. Print the case

- `front.stl` and `back.stl` (enclosure version 6.2).
- Print both with the flat side down, no supports. The author tested PLA and PETG on a Prusa Mini+ at 0.2 mm (`bitclock-enclosure/README.md`); PETG has been the most reliable (web FAQ). About 2 hours.
- Tune the first layer well: the bed side of the front shell is the visible front of the clock.

### 3. Assemble

1. Peel the protective film off the e-paper panel.
2. With the board unpowered, open the FPC latch of J1, slide the panel's 24-pin ribbon in fully with the contacts the right way round, and close the latch.
3. Lay the panel into the front shell, then the board behind it.
4. Snap the back shell onto the front. The enclosure is snap-fit: there are no screws (bitclock web page).

Handle the panel by its edges: the glass is thin and the ribbon is fragile at the fold.

### 4. First setup

1. Plug the clock into a USB power adapter with the USB-C cable. An always-on source is best.
2. On a desktop or laptop, open https://bitclock.io/connect in Google Chrome with Bluetooth enabled. The setup page uses Web Bluetooth, which most mobile browsers do not support (web FAQ).
3. Connect to the clock and enter your Wi-Fi name and password. The clock connects, sets its time and loads the weather.

### 5. What the screen shows

Time, weather and the indoor air readings: CO2 in ppm from the SCD40, the SGP41 VOC and NOx indices, and temperature and humidity from the SHT40. The SCD40 and the SGP41 need some minutes of running before their readings settle. E-paper keeps the last picture with no power, so a frozen screen after unplugging is normal.

### Troubleshooting

| Problem | What to check |
|---|---|
| `idf.py build` cannot find LVGL | The repository was cloned without `--recursive`: run `git submodule update --init --recursive` |
| `idf.py flash` finds no port | USB-C data cable, not a charge-only one; hold BOOT while plugging in |
| Blank or garbled screen | Ribbon fully inserted and latched; panel is an E2271KS0C1; correct target (`target-rev2-esp32s3`) |
| Setup page cannot find the clock | Use Chrome on desktop; Bluetooth on; clock powered |
| Time or weather never update | Wi-Fi details; 2.4 GHz network in range |
| Case does not close | Board and panel fully seated; clean any stringing on the snap hooks |

### Files

- Model files: `front.stl`, `back.stl` (OnShape source linked from `bitclock-enclosure/README.md`).
- PCB: KiCad project and JLCPCB order files in this repository (`source/upstream/`) under `bitclock-pcb/rev3a/`.
- Firmware: `bitclock-fw/` in this repository (`source/upstream/`) (the LVGL submodule comes from the upstream clone).

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-bitclock-eink-desk-clock/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=bitclock-eink-desk-clock)
- [Bill of Material (PDF)](docs/bitclock%20E-Ink%20Desk%20Clock%20and%20Air%20Monitor%20%28ESP32-S3%29%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/bitclock%20E-Ink%20Desk%20Clock%20and%20Air%20Monitor%20%28ESP32-S3%29%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the front and back case parts (STL), unchanged from the original.
- `source/upstream/` - the original bitclock repository at commit `b8724d67`: firmware under `bitclock-fw/` (the LVGL submodule is fetched from its own repository when you clone upstream), the KiCad PCB and order files under `bitclock-pcb/`, the enclosure under `bitclock-enclosure/`, the setup web app under `bitclock-web/`, README and the MIT `LICENSE`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, and the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Goat Hill Electronics, bitclock - https://github.com/goat-hill/bitclock (commit `b8724d67`).

Licensed under the MIT License - see `LICENSE` (the upstream licence text, (c) 2024 Goat Hill Electronics LLC, also kept at `source/upstream/LICENSE`). Fonts bundled in the web app keep their own SIL Open Font License.

Changes in this repository: a new build guide and Bill of Material, and the print files collected in `print-files/`. The firmware, PCB, enclosure and web app files are unchanged.
