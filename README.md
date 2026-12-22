<div align="center">

<img src="images/hero.jpg" alt="Bridge Ops" width="100%">

<br><br>

[![Download Bridge Ops](https://img.shields.io/badge/Download-Bridge%20Ops-FF9966?style=for-the-badge)](https://github.com/E11i0t09/Bridge-Ops-frame-rust/releases/latest/download/Bridge-Ops-frame-rust.zip)
[![Download Airspace](https://img.shields.io/badge/Second%20screen-Airspace-CC99CC?style=for-the-badge)](https://github.com/E11i0t09/Bridge-Ops-frame-rust/releases/latest/download/Bridge-Ops-Airspace-frame-rust.zip)
[![Download Sensor](https://img.shields.io/badge/System%20values-Sensor-9999FF?style=for-the-badge)](https://github.com/E11i0t09/Bridge-Ops-frame-rust/releases/latest/download/Bridge-Ops-Sensor-v2.2.1.zip)

[![frame-rust](https://img.shields.io/badge/for-frame--rust-CC99CC?style=flat-square)](https://github.com/aliumutidiz/frame-rust)
![Languages](https://img.shields.io/badge/Language-EN%20%7C%20DE-FFCC66?style=flat-square)
![Resolution](https://img.shields.io/badge/Resolution-1080p%20to%204K-9999FF?style=flat-square)
![License](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-CC6666?style=flat-square)

</div>

I'm not a real Trekkie. I couldn't tell you which deck sickbay is on. But I grew up with **TNG** and **Voyager**, and those glowing computer consoles never quite left my head. So I finally gave my desktop the treatment: **Bridge Ops**, an animated console-style wallpaper, here in the edition for [frame-rust](https://github.com/aliumutidiz/frame-rust) (Windows 10/11). No official logos, just a lot of rounded bars and a slightly unhealthy love for weather data.

## What's on the console

| | |
|---|---|
| **Weather** | current conditions, 7-day forecast, 24-hour chart |
| **Air & health** | air quality, UV index, pollen |
| **Aviation weather** | METAR/TAF for nearby airports and your favourites |
| **Flight radar** | live traffic, click an aircraft for details, flown track and planned route |
| **Situation view** | rain radar, weather warnings, river levels |
| **System** | load with history (with the sensor), audio visualizer |
| **Stardate** | TNG style, of course |

There's a dimmer and an animation toggle for when the bridge gets too busy, plus English/German (English by default) and metric/imperial.

## Second screen: Airspace

**Bridge Ops – Airspace** turns another monitor into a big live radar: coastlines, airfields, a traffic list sorted by distance and details on click. It uses the same ADS-B relay as the main wallpaper and takes over place, proxy, language and units once Bridge Ops is set up.

![Airspace](images/airspace.jpg)

## Fits your desktop

Bridge Ops scales to any resolution and screen size, from 1080p to 4K and ultrawide. Set the interface size in the frame-rust settings.

Your desktop icons get their own space: the **icon zone** keeps a strip on the left free. Set columns, column width and row height to match your icon grid exactly, and a calibration grid shows you where things line up. The taskbar gap is adjustable too, and the frame around the icon zone can be switched off.

## Getting started

1. Download `Bridge-Ops-frame-rust.zip` (and `Bridge-Ops-Airspace-frame-rust.zip` for a second screen) from [Releases](../../releases/latest). Do not unzip them.
2. In frame-rust open **Import**, choose the zip (or drag it into the window) and apply it to a screen.
3. Enter your place under **Place** in the settings panel next to the wallpaper.
4. The gear button in the top right opens the wizard for everything else: language, units, colours, icon zone.
5. *Recommended:* install the sensor. frame-rust itself delivers no CPU, GPU, RAM or network values; without the sensor the system area shows demo values, marked as such.
6. *Optional:* enable the flight radar (see below).

frame-rust passes neither keyboard nor mouse wheel to wallpapers, so place, proxy URL and sensor port are text fields in the frame-rust settings. Every change there restarts the wallpaper for a moment.

Built for frame-rust 2.4.0. No Steam, no Wallpaper Engine needed. The source is in [`Bridge-Ops`](Bridge-Ops), [`Bridge-Ops-Airspace`](Bridge-Ops-Airspace) and [`Bridge-Ops-Sensor`](Bridge-Ops-Sensor).

> [!TIP]
> **Flight radar:** the free ADS-B services don't allow requests straight from a wallpaper, so the radar needs a tiny relay. `adsb.php` is included. Put it on any web space with PHP and enter its URL under **ADS-B proxy URL** in the frame-rust settings (guide in `PROXY-HOSTING.txt`). Please run it for yourself only.
>
> No web space? No problem. Everything else works anyway, and the center shows the situation view instead.

> [!NOTE]
> **Bridge-Ops-Sensor (Windows):** delivers CPU, GPU, RAM and VRAM load, network speed and drive usage. Unzip it and run `Install.cmd`. frame-rust needs version **2.2.1 or newer**. It listens on `127.0.0.1` only and never sends anything anywhere.
>
> The script isn't digitally signed, so Windows SmartScreen will warn you. That's expected. The source is plain text, have a look first if you like.

## Gallery

**Four colour schemes**

![Colour schemes](images/colour-schemes.jpg)

<sub>Screenshots: rendered from this edition in a browser with simulated data for Edinburgh.</sub>

## What is different from the Lively edition

Same wallpaper, other host. [`frame-adapter.js`](Bridge-Ops/frame-adapter.js) translates between frame-rust's Wallpaper Engine web API and the original code: settings, audio, mouse clicks, pausing. The settings list lives in [`project.json`](Bridge-Ops/project.json).

Looking for Lively Wallpaper? → **[Bridge-Ops](https://github.com/E11i0t09/Bridge-Ops)**

## The boring but important part

> [!IMPORTANT]
> **Not for real-world decisions.** METAR/TAF and the flight radar are just for fun, never for flight planning or navigation. For weather warnings, only your national weather service counts.

<details>
<summary><b>Warranty, privacy, trademarks and license (click to expand)</b></summary>

<br>

**No warranty.** All data is shown as is and may be delayed, incomplete or wrong. Use at your own risk.

**Privacy.** Settings stay on your computer. To load data, your PC talks directly to the services listed in `LEGAL.txt`, which see your IP address and the coordinates of your location. If you host `adsb.php`, the same goes for your own server.

**Non-commercial.** Free to use and share, but not for commercial purposes, because several data sources only allow non-commercial use.

**Fan project.** Not affiliated with or endorsed by Paramount/CBS or anyone else. Star Trek, TNG and Voyager are trademarks of their respective owners. All artwork is original, no official logos or assets.

**Host app.** [frame-rust](https://github.com/aliumutidiz/frame-rust) by aliumutidiz (MIT or Apache-2.0), a separate project. This wallpaper is not affiliated with or endorsed by it, and contains none of its code.

**License.** © 2026 E11iot, [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). Use and share it unchanged with credit, non-commercially. Data sources and fonts keep their own licenses.

**Data:** Open-Meteo, MET Norway, aviationweather.gov, RainViewer, adsb.lol, airplanes.live, hexdb.io, DWD and PEGELONLINE. Full credits in `LEGAL.txt`.

</details>

---

Feedback is very welcome, especially from real Trekkies who can tell me everything I got wrong.

*Engage.*
**E11iot**
