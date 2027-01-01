# WireBench FRP Tool v1.2.2 — Pixel, Motorola & Samsung FRP + ADB Enable Proxy (Android 16 & 17)

**By TFast Digital Agency** · 🌐 **[tfastunlocker.com/wirebench-loader](https://tfastunlocker.com/wirebench-loader)** · 💬 **WhatsApp: [+256 751 399 620](https://wa.me/256751399620)**

[![Website](https://img.shields.io/badge/Website-tfastunlocker.com-2DD4BF?style=flat-square)](https://tfastunlocker.com/wirebench-loader)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-%2B256751399620-25D366?style=flat-square&logo=whatsapp&logoColor=white)](https://wa.me/256751399620)
[![Android](https://img.shields.io/badge/Android-16%20%7C%2017-4ADE80?style=flat-square)](https://tfastunlocker.com/wirebench-loader)
[![Version](https://img.shields.io/badge/WireBench-v1.2.2-0C0E12?style=flat-square)](https://github.com/tfastdigital/wirebench/releases/tag/v1.2.2)

![WireBench Target Selector](assets/screen-1-families.png)

![WireBench Workbench](assets/screen-2-proxi-pixel.png)

---

## Download Official Installer (v1.2.2 — VIP Exclusive)

- **Website:** [https://tfastunlocker.com/wirebench-loader](https://tfastunlocker.com/wirebench-loader)
- **Direct Offline Setup:** [TfastDigitalWireBenchLoader.v1.2.2.OfflineSetup.exe](https://tfastunlocker.com/downloads/TfastDigitalWireBenchLoader.v1.2.2.OfflineSetup.exe)
- **VIP Access / Activation:** [@tfastunlocker_bot](https://t.me/tfastunlocker_bot) · Channel: [@tfasthub](https://t.me/tfasthub)

---

## What's New in v1.2.2 (Applies to Pixel, Motorola & Samsung)

All three targets (**Google Pixel**, **Motorola**, and **Samsung**) share the same preflight, encrypted vault, and Wi-Fi proxy engine. Version **v1.2.2** resolves:

- **Fixed false "missing files" preflight errors on Motorola & Samsung:** Preflight now recognizes the embedded encrypted vault before pressing **Start** and passes the freshly mounted vault path directly into the pipeline on Start.
- **Automatic Windows Defender Firewall inbound TCP rules:** Automatically opens inbound TCP rules for the active proxy port (`8443`) and proxy engine so phones on Manual Wi-Fi Proxy or Hotspot receive full internet passthrough instead of staying *"Connected, no internet"*.
- **Smart physical LAN IPv4 detection:** Automatically detects the active physical Wi-Fi/Ethernet LAN IP and skips VirtualBox, VMware, Hyper-V, WSL, VPN, and APIPA (`169.254.x.x`) adapters.
- **Automatic stale proxy cleanup & bind verification:** Clears any orphaned proxy process holding port `8443` before startup and verifies the TCP socket is listening before accepting phone connections.
- **Automatic Manual IP fallback when Hotspot is unavailable:** If Windows Mobile Hotspot is busy/unavailable, WireBench automatically switches to the **Manual** tab with the live LAN IP & port (and allows switching between Hotspot + QR and Manual even while running).

---

## Overview

**WireBench FRP Tool** (**ADB Enable Proxy**) is an in-house commercial GSM & Android service solution built by **TFast Digital Agency** for enabling ADB on **Google Pixel**, **Motorola**, and **Samsung** devices directly through the **Google Setup Wizard** on **Android 16 and Android 17**. It is available for VIP users, commercial licensing, OEM/service-tool integration, and source-code licensing.

The Google Setup Wizard does not expose ADB by default; the local proxy supplies the provisioning response that enables USB debugging while the device remains in setup. **The proxy stops automatically as soon as ADB is authorized.**

### Primary Use Case: FRP Reset & ADB Enable

After a factory reset, a device with **Factory Reset Protection (FRP)** lands on the Google Setup Wizard with ADB disabled. **WireBench ADB Enable Proxy** enables ADB at that exact stage:

1. **Hotspot + QR / Manual Wi-Fi Proxy**: Device joins the local proxy during Google Setup Wizard.
2. **ADB Authorization**: Provisioning response enables USB debugging; proxy stops immediately once ADB is authorized.
3. **FRP Stage**: Brand-specific FRP workflow runs (`TradeInMode` on Google Pixel, `Root + Frp.bin` on Motorola, `Temp Root + FRP Erase` on Samsung).

---

## Supported Devices (Android 16 & 17)

### Google Pixel
- **Pixel 6 Series**: Pixel 6, Pixel 6a, Pixel 6 Pro
- **Pixel 7 Series**: Pixel 7, Pixel 7a, Pixel 7 Pro
- **Pixel 8 Series**: Pixel 8, Pixel 8a, Pixel 8 Pro
- **Pixel 9 Series**: Pixel 9, Pixel 9a, Pixel 9 Pro, Pixel 9 Pro XL, Pixel 9 Pro Fold
- **Pixel 10 Series**: Pixel 10, Pixel 10a, Pixel 10 Pro, Pixel 10 Pro XL, Pixel 10 Pro Fold
- **Pixel 11 Series**: Pixel 11, Pixel 11 Pro, Pixel 11 Pro XL, Pixel 11 Pro Fold

### Motorola
- **Edge Series**: Edge 50, Edge 50 Fusion, Edge 50 Neo, Edge 60 Fusion, Edge 60 Pro, Edge 70 Fusion, Edge 70 Pro
- **Moto G Series**: Moto G 2025, Moto G34 5G, Moto G37, Moto G56 5G, Moto G75 5G, Moto G85 5G, Moto G86 5G, Moto G Stylus 5G (2023)
- **Razr Series**: Razr 2023, Razr 70, Razr Fold

### Samsung
- **Samsung Galaxy**: ADB Enable (proxy) + temporary root + FRP over ADB

> Tested Motorola and Pixel models are validated on **Android 16 / 17**; compatibility also depends on the Google Setup Wizard / GMS version and device security patch.

---

## Requirements & Network Troubleshooting

- Device at the **Google Setup Wizard**
- Phone and host PC on the **same Wi-Fi network** (or **Hotspot + QR**), without AP/Client Isolation
- USB cable connected to accept the ADB authorization prompt
- **Authorized service use only**: Use only on devices you own or are authorized to service

### Manual Wi-Fi Proxy Troubleshooting (Pixel, Motorola & Samsung)
WireBench v1.2.2 automatically configures **Windows Defender Firewall** and picks the correct physical LAN IPv4. If a phone still shows **"Connected, no internet"** in Manual mode:
1. **Router AP / Client Isolation:** Guest, café, hotel, or office routers often block device-to-PC traffic on the same Wi-Fi. Use **Hotspot + QR** (or disable AP/Client Isolation in your router settings).
2. **Third-Party Antivirus Firewalls:** Security suites such as **Avast, Kaspersky, ESET, or Bitdefender** manage their own firewall independently of Windows Defender. Allow inbound **TCP port `8443`** on your private/local LAN (or temporarily pause the third-party firewall) during the operation.

---

## Google Pixel — Timer Temp-Root Profiles / FRP

| Kernel Version | Supported Pixel Models |
|---|---|
| `6.1.145-android14-11-gc1de4747ac59-ab14219743` | Pixel 8a |
| `6.1.145-android14-11-gfa1d6308d1fe-ab14691759` | Pixel 8a |
| `6.1.162-android14-11-g2ec90535fa34-ab15810641` | Pixel 9a, Pixel 10a |
| `6.1.162-android14-11-g9dd05ae3a1de-ab16261587` | Pixel 8 |
| `6.1.172-android14-11-g685790ab5382-ab16614533` | Pixel 6a, 7, 7 Pro, 7a, 8, 8 Pro, 8a, 9, 9 Pro, 9 Pro XL, 9a, 9 Pro Fold, Fold, Tablet |
| `6.1.172-android14-11-g7275f8d02a81-ab16585500` | Pixel 10a |
| `6.1.172-android14-11-g8d0115b07367-ab16385437` | Pixel 6a, 7, 7 Pro, 7a, 8, 8 Pro, 8a, 9, 9 Pro, 9 Pro XL, 9a, 9 Pro Fold, Fold |
| `6.6.118-android15-8-g1831c2a45d9b-ab15739706-4k` | Pixel 10 Pro |
| `6.6.127-android15-8-g91d825611104-ab16252310-4k` | Pixel 10, 10 Pro, 10 Pro XL, 10 Pro Fold |
| `6.12.69-android16-6-g70777328ed0e-ab16108597-4k` | Pixel 11, 11 Pro, 11 Pro XL, 11 Pro Fold |
| `6.12.81-android16-6-g4a1a020d156e-ab16388316-4k` | Pixel 10 Pro, Pixel 10 Pro XL* |
| `6.12.81-android16-6-gda51e9e59a3c-ab16583845-4k` | Pixel 11, 11 Pro, 11 Pro XL, 11 Pro Fold |
| `6.12.81-android16-6-ge0dafbce8d5c-ab16588451-4k` | Pixel 10, 10 Pro, 10 Pro XL, 10 Pro Fold |
| `6.12.81-android16-6-gf5369e7496cb-ab16467452-4k` | Pixel 11, 11 Pro, 11 Pro XL, 11 Pro Fold |

---

## Licensing & Contact (How to Buy)

For VIP access, commercial licensing, tool integration, source code access, or custom implementation:

- **WhatsApp**: [+256 751 399 620](https://wa.me/256751399620) (`+256751399620`)
- **Official Website**: [https://tfastunlocker.com/wirebench-loader](https://tfastunlocker.com/wirebench-loader)
- **Telegram Bot**: [@tfastunlocker_bot](https://t.me/tfastunlocker_bot)
- **Agency**: [https://tfastdigital.com](https://tfastdigital.com)
- **GitHub**: [@tfastdigital](https://github.com/tfastdigital)

---

**Keywords**: `WireBench` · `TFast Digital Agency` · `tfastunlocker.com` · `Pixel FRP` · `Pixel 10 FRP` · `Pixel 11 FRP` · `Motorola FRP Android 16` · `Motorola FRP Android 17` · `Samsung FRP` · `ADB Enable Proxy` · `Google Setup Wizard ADB` · `TradeInMode FRP` · `Timer Temp Root Pixel`

*Copyright © 2026–2027 TFast Digital Agency. All rights reserved.*
