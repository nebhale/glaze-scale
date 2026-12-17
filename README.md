# Glaze Scale

[![Verify](https://github.com/nebhale/glaze-scale/actions/workflows/ci.yaml/badge.svg)](https://github.com/nebhale/glaze-scale/actions/workflows/ci.yaml)

ESPHome touchscreen scale for Glaze Manager. The simulator and WT32-SC01 Plus
firmware share the **Glaze Manager Lilac** theme (option 4, purple Ardoise),
including its Montserrat type, gradient panels, and 480×320 layout.

![Glaze Manager Lilac weighing a jar](docs/glaze-manager-lilac.png)

## Desktop simulator

On macOS install Xcode Command Line Tools, SDL2 (`brew install sdl2`), and the
ESPHome CLI version pinned in `requirements.txt`. Use `brew install esphome` if
it offers that version, or install the pin into a Python virtual environment.
Linux requires a C++ compiler, Git, Make, the SDL2 development package, and the
same CLI. The initial build downloads dependencies.

Run `uv sync --locked` in the sibling `glaze-manager` checkout, then run
`make sim` here. It opens the studio UI and starts the real Manager API on a
loopback port using a temporary database. Each launch starts with fresh jars.
For another checkout, set `GLAZE_MANAGER_DIR` and, if needed, `MANAGER_PYTHON`.

| Key | Studio simulator action |
| --- | --- |
| **1** | Place known jar #1 at 756 g gross |
| **2** | Place a new tag at 600 g gross |
| **3** | Place jar #1 at 224 g, below its 250 g tare |
| **0** | Remove the jar and tag |
| **4 / 5** | Simulate NFC initialization failure / read failure |
| **↑ / ↓** | Add or remove 10 g, including on an untagged platform |
| **F12** | Capture the current screen |

Keep screen regions at fixed heights as the scale changes state. The main
screen reserves space for jar identity, weight, stock level, and feedback so
each appears in the same place during selection, weighing, saving, and removal.

The scale loads the jar list and weighing details into RAM when Wi-Fi connects. Other lists load on first use. After one minute, opening a cached list refreshes it in the background. An open list keeps its rows in place until you close it. Glaze Manager 1.7.0 supplies jar details with the list.

**Tare** sets the platform zero once the reading settles. **Save**
requires a settled weight and a selected jar. Choose a jar in the dropdown or
place a jar with a known NFC tag on the scale to select it automatically. You
can choose a jar before placing it on the platform. After you lift it off, the
manual selection clears when the gross weight settles at zero. Choose **Create jar...**
at the bottom of the regular dropdown to create an untagged jar with Glaze Manager
1.6.0 or later. Choose a glaze and place the jar on the scale. **Create** saves
the jar and its first settled weight together. An unknown tag shows **Unlinked jar** on the weighing screen.
Open its dropdown to link an untagged jar or choose **New jar...**. Choose a
glaze, optionally select a container preset, enter a location or tap a matching
suggestion, and enter the cost in USD. **Create** links the tag and
records the first reading. **New glaze...** opens glaze creation. The optional
**Viscosity** field accepts free text and suggests values saved in Glaze Manager.

![New glaze with optional viscosity between cone and classification](docs/new-glaze-viscosity.png)

**Save** and **New jar → Create** keep one pending request in RAM. While the
scale is powered, you can lift or replace the jar and it will keep retrying the
original weight with the same request ID. Restarting or unplugging the scale
discards the pending request. If the scale restarts before confirmation, check
Manager before submitting again. It may already have recorded the weigh-in or
created the jar. The large number stays live, and the status line shows the
weight being saved. Another save becomes
available once Manager confirms or rejects the pending one. A changed jar
requires review before a new submission.

The selected jar’s number appears beside the glaze name. The status bar shows
Glaze Manager, NFC, and Wi-Fi from left to right, followed by Settings. Each
warning expands beside its icon. The inventory icon is dim while the scale
cannot verify the service and stays yellow after a failed request until a retry
or another inventory request succeeds. Tap a yellow **Unavailable** warning to act
on it. Wi-Fi opens the network picker and starts a scan. The inventory warning
offers **Retry**, which checks whether the scale can read jars from Glaze Manager.
Tap the gear to open **Settings** from the weighing screen. The red **×** returns to weighing.

![The four settings tiles on the 480×320 display](docs/scale-settings.png)

| Tile | Controls |
| --- | --- |
| **Connection** | The picker shows the current network and scans nearby Wi-Fi on entry. Pick a network, enter its password, and tap **Connect** to switch. The password is visible as you type and the field clears when you connect or cancel. **Scan now** refreshes the list. The simulator offers **Workshop** with password `studio`. |
| **Scale** | Calibrate with an empty platform and a known reference mass. In the simulator, press **0**, capture the empty platform, press **↑** ten times, wait a second, and enter **100** grams. |
| **Display** | Adjust brightness from 10–100% and choose a screen-off delay of 30 seconds or 1, 2, 5, or 10 minutes. Defaults are 100% and 2 minutes. Both use ESPHome’s normal persistence. Upgrading from the old display settings restores these two defaults once. |
| **System** | View the current IP address, Glaze Scale software version, and ESPHome version. Released builds show their release tag. Development and modified builds retain a Git revision or `-dirty` suffix. |

A tap wakes the screen and leaves the underlying control untouched. A detected
NFC tag or a stable increase of at least 3 g on the calibrated scale also wakes
it. A stationary load can time out. The physical scale turns off its backlight;
the simulator dims or blanks its own window.

`make test-studio` runs the UI headlessly and checks the resulting inventory,
including a lost save receipt, a repeated tap, a setup conflict and a fresh
confirmation. `make scaffold` runs the original neutral touch demo.

## Theme review

Run `make themes` to compare five LVGL themes and their purple variants.
Press **P** to toggle the current theme between original and lilac on the same
screen. The gallery opens on **Glaze Manager Lilac**. **T** cycles through
all ten palettes.
The window title and terminal show the current palette.

Press **1** for a stable jar, **2** for below tare, or **3** for the new-jar
keyboard. Click the keyboard to edit the location. The fixtures are local and
all save actions are demonstrations.

![Stable jar in each theme, with the original on the left and lilac on the right](docs/theme-comparison.png)

The [five purple variants across three views](docs/lilac-theme-views.png)
show the selection in row four. Compare the same pairs with a [below-tare warning](docs/theme-comparison-warning.png)
or the [new-jar keyboard](docs/theme-comparison-form.png).

**F12** captures the current 480×320 screen. Run `make previews` to export all
30 captures without a desktop. Each run prints a fresh output directory.
`make test-touch` checks the scaffold's initial label and sends SDL mouse
press and release events through the ESPHome touchscreen driver.

Each purple variant uses the typography, gradient treatment, and control shapes
of its original. **Glaze Manager Lilac** is the Ardoise variant. The five
original palettes are adapted from [Axellum's Tab5 themes](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL/tree/9bb801e780e10f9f37e4800cc09a2c2e1ee2af3f/Tab5/themes).
The palette license and the Bodoni Moda and Jersey 10 font licenses are in `ui/`.

## Studio firmware

Copy `secrets.example.yaml` to `secrets.yaml` and set the HTTPS origin,
Cloudflare Access service-token pair, local OTA password, fallback hotspot
password, and default Wi-Fi credentials. Run `make firmware` to build or `esphome run scale.yaml --device
<USB-port>` to install over USB. For subsequent local OTA installs supply
the device IP. `make check-firmware` cross-compiles the same target with a
reserved test hostname and example credentials.

If you use the Home Assistant package, upgrade Home Assistant to 2026.9.0
or later before installing firmware built with ESPHome 2026.12.

ESPHome 2026.12 preserves calibration, brightness and the screen timeout on
upgrade. A downgrade to 2026.11 or earlier can reset all three. After a
rollback, check the display settings and verify zero and a known mass before
saving any weights. Recalibrate if necessary.

On first boot the scale tries `wifi_ssid` from your ESPHome secrets.
At the studio, open **Settings → Connection**, select the network, and enter
its password. ESPHome remembers that selection across ordinary restarts.
A firmware update that changes the ESPHome configuration hash or version can
return the scale to the configured network. After 90 seconds without a
connection, the scale offers its password-protected `glaze-scale` hotspot.

**Settings → Scale** captures the
empty platform, then asks for a steady reference mass in grams. Tare and calibration
take effect immediately. ESPHome saves the zero and counts per gram together on
its normal preference write interval (60 seconds by default). Unplugging before
the next flush can lose the latest change. The 2 kg cell needs physical
qualification: check zero and known masses across its range, repeat after a
power cycle, and verify readings to ±1 g before studio use.

USB serial logs include `scale_adc` diagnostics every five seconds at DEBUG
level: the latest ten readings' mean, minimum, maximum, range, age, and ADC
health. INFO-level `calibration` logs record the empty capture and each
reference attempt, including counts per gram and the exact rejection reason.
The screen distinguishes
missing readings, no load change, a noisy reference, and a noisy empty capture.
Both empty and loaded ranges must be no greater than the signal change for 1 g.
The ADC runs at 10 conversions per second for lower noise and 50/60 Hz
interference rejection; firmware reads it every 125 ms. Diagnostics also show
the calibrated mean in grams and the current stability decision.
Hardware drivers retain their WARN/ERROR fault logs.

## Hardware bench

`make bench` builds a USB bench image for the WT32-SC01 Plus with the same
touch target as the scaffold. Serial logs show detected PN532 UIDs and raw
NAU7802 values. Raw ADC values are uncalibrated. With the kit connected, use
`esphome run bench.yaml --device <USB-port>` and test touch at the center of
the button. Verify landscape orientation, I²C devices, increasing load, and
tag placement and removal on the actual assembly.

The build targets the 16 MB, quad-PSRAM Plus board and separate I²C buses for
touch and the external scale peripherals. Check the board marking and wire
by signal using the [SpoolmanScale wiring guide](https://niko11111.github.io/SpoolmanScale-Docs/build/wiring/).

Leave the PN532 reset wire disconnected for normal use. Consider adding it if
the reader repeatedly stops recognizing known-good tags and only unplugging
and repowering the scale restores scanning after **Retry read** and **Restart
scale** fail. Recovery through the wire would require both a connection from
I/O connector pin 7 (GPIO14) to the PN532’s `RSTPDN` input and a firmware
change to pulse that pin and reinitialize the reader.

The studio firmware sets the PN532's Type A transmitter drive (`CWGsP`) to **7**
at each boot. This was verified with a jar tag about **1 mm** from the antenna:
the default value of 63 briefly detected the tag and then lost it, while 7
kept it detected after removal and replacement. This is a driver-conductance
value, not a power percentage. It can reduce the usable reading range. Override
the `nfc_tx_drive` substitution with a value from 1 to 63 to qualify another
antenna/tag arrangement; 63 restores NXP's default. The standard ESPHome reader
continues to handle scanning and tag contents.

Remote service access is described in [Operations](docs/operations.md).

## Releases

Publish a GitHub Release from a tag such as `v1.0.0` or `v1.0.0-rc.1`. Mark a
release candidate as a prerelease. Use GitHub’s generated notes to summarize
the changes since the previous tag, including hardware checks and any change
to the compatible Glaze Manager version.

The release workflow repeats the simulator tests and builds both the bench
and studio firmware. It attaches the tested `glaze-scale-<tag>.tar.gz` and
`SHA256SUMS` to the release. Download both and run `shasum -a 256 -c SHA256SUMS`
before extracting. The archive includes its tag for Settings → System when
building outside Git. Build the studio image locally with your own
`secrets.yaml`. The bench target can be built and flashed directly over USB.

When a Git build has no local tag for its commit, including ESPHome's shallow
dashboard caches, version detection makes a read-only query to `origin` for
matching release tags. It leaves the checkout
unchanged and falls back to the local Git description if the remote is
unavailable. The query has a ten-second timeout; release archives and checkouts
with an exact local tag need no network lookup.

## License

Glaze Scale is licensed under [Apache 2.0](LICENSE). The adapted palettes
retain their [MIT license](ui/palette-LICENSE.txt). Bodoni Moda and Jersey 10
retain their respective [Bodoni Moda](ui/fonts/BodoniModa-LICENSE.txt) and
[Jersey 10](ui/fonts/Jersey10-LICENSE.txt) font licenses.
