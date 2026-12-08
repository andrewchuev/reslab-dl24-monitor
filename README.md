<div align="center">

<a href="https://dl24mon.reslab.pro"><img src="https://dl24mon.reslab.pro/assets/og-image.png" alt="Reslab DL24 Monitor: test batteries like a lab" width="100%"></a>

# Reslab DL24 Monitor

**Test batteries like a lab.** Live telemetry, capacity tests and full load control
for the **Atorch DL24** electronic load, on Windows, macOS, Linux and Android.

[![Download](https://img.shields.io/github/v/release/andrewchuev/reslab-dl24-monitor?label=download&style=for-the-badge&color=2f81f7)](https://github.com/andrewchuev/reslab-dl24-monitor/releases/latest)
[![Website](https://img.shields.io/badge/website-dl24mon.reslab.pro-22d3ee?style=for-the-badge)](https://dl24mon.reslab.pro)

Free · No account · No ads · Works offline

</div>

---

## Why

The DL24 is a great little load, but its screen shows one number at a time and forgets everything
when the test ends. DL24 Monitor turns it into an instrument: every reading is charted against real
time, the whole discharge curve is kept for the session, and the load is driven from the app.

![Live telemetry, dark theme](docs/screenshots/Screenshot_1.png)

## Highlights

| | |
| --- | --- |
| **Live telemetry** | Voltage, current and power, each on its own auto-scaled chart with a wall-clock time axis. Hover one chart and the cursor follows on all three. |
| **Capacity tests** | Capacity (Ah), energy (Wh), temperature and runtime. Set the current and the cut-off voltage, and the load stops on its own when the battery is empty. |
| **Control Center** | Load on/off, set current, cut-off voltage and timeout, reset the counters, all from the app. |
| **Full session history** | Zoom the live view to 30 s, 5 m or 15 m, or show the whole session. Nothing is dropped. |
| **CSV and Excel export** | CSV with full-precision readings and timestamps; `.xlsx` with a readable table and native, editable charts. |
| **Three ways to connect** | USB serial and Bluetooth SPP on desktop, Bluetooth LE on desktop and Android. The last port or device reconnects on launch. |
| **Your language** | English, Ukrainian or Russian, picked from the system on first launch. Dark and light themes. |
| **Private by design** | The app talks only to your load. Sessions, exports and logs stay on your device. |

## Screenshots

| Combined chart | Light theme |
| --- | --- |
| ![Combined chart, dark theme](docs/screenshots/Screenshot_2.png) | ![Dashboard, light theme](docs/screenshots/Screenshot_3.png) |

| Phone | Phone, combined chart | Excel: telemetry | Excel: charts |
| --- | --- | --- | --- |
| ![Compact layout, dark theme](docs/screenshots/Screenshot_5.png) | ![Compact combined chart, dark theme](docs/screenshots/Screenshot_6.png) | ![Excel export, telemetry sheet](docs/screenshots/Screenshot_9.png) | ![Excel export, charts sheet](docs/screenshots/Screenshot_10.png) |

## Download

Get the latest version from **[Releases](https://github.com/andrewchuev/reslab-dl24-monitor/releases/latest)**
or from **[dl24mon.reslab.pro](https://dl24mon.reslab.pro/#download)**, which picks the right file for your system.

| Platform | File |
| --- | --- |
| Windows 10/11 | `…_x64-setup.exe` or `…_x64_en-US.msi` |
| macOS, Apple silicon | `…_aarch64.dmg` |
| macOS, Intel | `…_x64.dmg` |
| Linux | `…_amd64.AppImage`, `…_amd64.deb` or `…x86_64.rpm` |
| Android (Bluetooth LE) | `app-universal-release.apk` |

## Supported hardware

The Atorch DL24 family, including the DL24P, which speaks the PX-100 command protocol.
The load works in constant-current mode only, so the app sets the current, the cut-off voltage
and the timeout; there is no CV, CR or CP mode to switch to.

## About this repository

This repository hosts the releases, the screenshots and this page. The source code is kept
in a private repository.

Questions, bug reports and ideas: use the [contact form](https://dl24mon.reslab.pro/#contact)
on the website or open an [issue](https://github.com/andrewchuev/reslab-dl24-monitor/issues).

<div align="center">
<sub>Made by <a href="https://reslab.pro">Chuev Research</a> · <a href="https://dl24mon.reslab.pro/privacy/">Privacy</a></sub>
</div>
