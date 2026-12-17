<div align="center">

# KETHER BAR

**A glass status bar for Windows 11, inspired by macOS Sonoma.**

Minimal. Translucent. Native.

<br>

![Stars](https://img.shields.io/github/stars/Kernzzy/Kether-Bar?style=flat-square&color=white&labelColor=1c1c1e)
![Platform](https://img.shields.io/badge/Windows_11-YASB-white?style=flat-square&labelColor=1c1c1e)

<br>

<img width="1917" height="32" alt="KetherBar" src="https://github.com/user-attachments/assets/9372e298-c85a-4277-8828-d283b089db92" />

<br>

[Features](#features) · [Install](#install) · [Configure](#configure) · [Gallery](#gallery)

</div>

---

## Features

- **Glass material.** Blurred, translucent bar and popups that share one consistent look.
- **Sonoma typography.** SF Pro Rounded throughout, with Fluent and Nerd Font icons.
- **Mac-style icons.** Battery, home, notification and Control Center icons come from the bundled MacBarIcons font. Wi-Fi shows signal strength and Bluetooth shows on, connected and off.
- **Compact media control.** One button on the bar; the full player lives in a popup.
- **Quick Launch.** Search apps, files and the web with `Alt + Space`.
- **Everyday widgets.** Home menu, app launcher, system tray, weather, battery, Wi-Fi, Bluetooth, microphone and clock with calendar.

---

## Requirements

| | |
|---|---|
| OS | Windows 11 |
| Bar | Latest [YASB](https://yasb.dev) |
| Fonts | SF Pro Rounded, JetBrainsMono Nerd Font (`JetBrainsMono NFP`) and `MacBarIcons` (included in [`fonts/`](fonts/MacBarIcons.ttf)) |
| Icons | Segoe Fluent Icons (included with Windows 11) |
| Weather | A free [WeatherAPI](https://www.weatherapi.com/) key |

---

## Install

1. Install YASB.
2. Install the fonts: SF Pro Rounded, JetBrainsMono Nerd Font, and `fonts/MacBarIcons.ttf` from this repository (right-click the file, then **Install**; choose **Install for all users** if YASB does not pick it up).
3. Replace your YASB `config.yaml` and `styles.css` with the files from this repository.
4. Personalize the config (see below).
5. Restart YASB from the tray icon.

Without MacBarIcons the battery, notification and Control Center icons show as blank boxes.

---

## Configure

Open `config.yaml` and set these before restarting:

| Setting | Section | Action |
|---|---|---|
| `api_key` | `widgets.weather` | Replace `YOUR_API_KEY` with your WeatherAPI key |
| `location` | `widgets.weather` | Replace `COUNTRY_CITY_ZIPCODE` with your location (`COUNTRY CITY ZIP_CODE`, or just a city) |
| Browser button | `widgets.apps` | Defaults to Microsoft Edge; point it to your browser's `.exe` |
| App buttons | `widgets.apps` | Edit or remove File, Code, Terminal and Notepad |
| Bar widgets | `bars.status-bar.widgets` | `active_window`, `settings` (Control Center icon) and `notifications` are on; remove any you do not want |

Until you replace both weather placeholders the weather widget stays empty. Everything else works out of the box. Komorebi settings at the top of the file are ignored unless you use komorebi.

---

## Gallery

**Media**

<img width="530" height="247" alt="Media popup" src="https://github.com/user-attachments/assets/0879d363-ceb7-4caf-add2-d15e00d8b84a" />

**Quick Launch**

<img width="932" height="565" alt="Quick Launch popup" src="https://github.com/user-attachments/assets/9fdbdf4a-b974-4772-8068-0a88941d5237" />

**Home**

<img width="547" height="660" alt="Home popup" src="https://github.com/user-attachments/assets/ab747076-b447-435c-afcd-9a0d5e0f8d60" />

**Calendar**

<img width="655" height="237" alt="Calendar popup" src="https://github.com/user-attachments/assets/8a6a0deb-5323-4900-b148-21d377b59bbe" />

---

<div align="center">

Designed & built by **Kenzzy**

Built on [YASB](https://yasb.dev) · Microsoft Fluent Icons · Design inspired by Apple

</div>
