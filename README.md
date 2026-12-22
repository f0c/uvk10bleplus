# BLE Asst Plus for UV-K10 Pro

<table>
  <tr>
    <td width="96" align="center">
      <img src="images/icon.png" width="76" alt="BLE Asst Plus for UV-K10 Pro" />
    </td>
    <td>
      <strong>BLE Asst Plus for UV-K10 Pro</strong> (Home Screen: <em>K10 BLE Plus</em>)<br />
      iPhone · iOS 16.0+ · Free / 免费<br /><br />
      <a href="https://apps.apple.com/app/ble-asst-plus-for-uv-k10-pro/id6846593900"><strong>Download on the App Store / 前往 App Store 下载 &rarr;</strong></a><br />
      <sub><code>https://apps.apple.com/app/ble-asst-plus-for-uv-k10-pro/id6846593900</code></sub>
    </td>
    <td width="150" align="center">
      <a href="https://apps.apple.com/app/ble-asst-plus-for-uv-k10-pro/id6846593900">
        <img src="images/appstore-qr.png" width="128" alt="App Store QR Code" />
      </a><br />
      <sub>Scan for App Store / 扫码下载</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="images/app-banner.jpg" alt="BLE Asst Plus for UV-K10 Pro Showcase" width="100%" />
</p>

A Bluetooth companion for the **UV-K10 Pro** handheld amateur radio. Hear the radio on your iPhone, automatically record every reception, decode SSTV pictures live, follow APRS stations on the map, and track amateur satellites with live Doppler tuning.

**UV-K10 Pro** 业余无线电手台的 iOS 蓝牙配套应用。在 iPhone 上收听电台音频、自动保存每次接收录音、实时解码 SSTV 图片、在地图上查看 APRS，并支持业余卫星过境预报与实时多普勒调频。

> This repository hosts the app's documentation and support pages; the iOS app source code is not published here. The app is independent and not affiliated with the radio's manufacturer.

## Screenshots / 应用截图

<table>
  <tr>
    <td><img src="images/promo1-sstv.jpg" alt="Live SSTV decoding" width="160" /></td>
    <td><img src="images/promo2-shortwave.jpg" alt="Shortwave remote control" width="160" /></td>
    <td><img src="images/promo3-aprs.jpg" alt="APRS map & stations" width="160" /></td>
    <td><img src="images/promo4-pass.jpg" alt="Satellite pass tracking" width="160" /></td>
    <td><img src="images/promo5-radio.jpg" alt="Radio control & settings" width="160" /></td>
  </tr>
</table>

## Features / 核心功能

- **Receive Audio & Live SSTV / 接收音频与实时 SSTV** — Listen through iPhone speaker or headphones (including in the background), auto-record every reception, and decode SSTV images (`Robot 36`, etc.) live as they arrive.
- **Shortwave Remote / 短波遥控** — Tune AM / LSB / USB / FM on the shortwave receiver with IARU S-meter & dBuV display, SSB fine-tuning, speaker mute, favorite sync, and auto-split shortwave recordings.
- **Satellites / 业余卫星** — Pass predictions, sky view, camera AR aiming view, site pass-quality scoring with terrain/buildings, live Doppler tuning over BLE during a pass, and hands-free pass recording.
- **APRS** — View APRS-IS and radio-decoded stations on one map, browse decoded frames and messages, and optionally enable RX iGate (TX is performed on the radio).
- **Radio Control & Channels / 电台控制与写频** — Monitor VFO A/B, RSSI, and battery; sync time and GPS position; edit 1,024 memory channels (`.csv` / `.bin`); apply all radio settings live without reboot; back up and restore factory calibration.

*(The map and satellite pass predictions also work without a radio connected. / 地图和卫星过境预报不连电台也可单独使用。)*

## Companion Firmware & Web Flasher / 配套固件与网页刷机

Receive audio (live listening, recording, SSTV), shortwave remote control, live satellite Doppler tuning, and instant settings sync require the companion open-source custom firmware **v1.3.3 or later** (with matching overlay apps) on your UV-K10 Pro. Tested on v1.3.3: Doppler SSTV reception, shortwave remote control and recording, normal recording, and APRS decoding:

- **Web Flasher / 网页一键刷机工具（Chrome / Edge）**: https://f0c.github.io/uv-k10-pro-flasher/
- **Custom Firmware Repository / 定制固件源码仓库**: https://github.com/f0c/uv-k10-pro-firmware-custom
- **Firmware Online Manual / 固件在线使用说明**: https://f0c.github.io/uv-k10-pro-firmware-custom/docs/

## Usage Guide / App 使用说明

Full illustrated bilingual manual: **[User Guide / 完整使用说明](https://f0c.github.io/uvk10bleplus/guide.html)**

1. **Install Companion Firmware / 刷入配套固件** — Connect your UV-K10 Pro to a computer via USB-C, hold **PTT** while powering on to enter Bootloader mode, and flash the latest firmware using the [Web Flasher](https://f0c.github.io/uv-k10-pro-flasher/) in Chrome or Edge. *(Back up external flash / calibration first.)*
2. **Enable BLE on the Radio / 开启电台蓝牙** — On the UV-K10 Pro, open `MENU → GNSS/BLE → BLE` and turn Bluetooth **ON**.
3. **Connect in the App / 连接电台** — Open **BLE Asst Plus for UV-K10 Pro** (`K10 BLE Plus`), go to the **Radio / 电台** tab, and tap your radio to connect over Bluetooth.
4. **Daily Use / 日常使用** —
   - **Audio & SSTV**: Tap listen to stream RX audio to iPhone; receptions auto-save to the library and SSTV signals decode live.
   - **Satellites**: Pick an upcoming pass, use the Sky/AR view to aim your antenna, and enable live Doppler tuning & pass recording.
   - **APRS**: View nearby APRS-IS + RF stations on the map and monitor decoded packets; turn on RX iGate if desired.
   - **Channels & Calibration**: Import/export 1,024 channels (`.csv`/`.bin`), adjust radio settings live without rebooting, and export a factory calibration backup.

## Website & Support / 网站与支持

- **App Store**: https://apps.apple.com/app/ble-asst-plus-for-uv-k10-pro/id6846593900
- **Home / 主页**: https://f0c.github.io/uvk10bleplus/
- **User Guide / 使用说明**: https://f0c.github.io/uvk10bleplus/guide.html
- **Support / 技术支持**: https://f0c.github.io/uvk10bleplus/support.html
- **Privacy Policy / 隐私政策**: https://f0c.github.io/uvk10bleplus/privacy.html

Questions and problem reports: open a [GitHub Issue](https://github.com/f0c/uvk10bleplus/issues). Please include the log from **Settings → Diagnostics → Export Log** and your iOS version.

APRS symbols in the app: [aprs-symbols](https://github.com/hessu/aprs-symbols) by Heikki Hannikainen (OH7LZB) and other authors.
