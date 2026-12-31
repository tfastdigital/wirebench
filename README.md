# WireBench v1.2.0 — Pixel, Samsung & Motorola FRP + ADB Enable Proxy (Android 16 & 17)

**By TFast Digital Agency** · 🌐 **[tfastunlocker.com](https://tfastunlocker.com)** · 💬 **WhatsApp: [+256 751 399 620](https://wa.me/256751399620)**

[![Website](https://img.shields.io/badge/Website-tfastunlocker.com-2DD4BF?style=flat-square)](https://tfastunlocker.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-%2B256751399620-25D366?style=flat-square&logo=whatsapp&logoColor=white)](https://wa.me/256751399620)
[![Android](https://img.shields.io/badge/Android-16%20%7C%2017-4ADE80?style=flat-square)](https://tfastunlocker.com)
[![Version](https://img.shields.io/badge/WireBench-v1.2.0-0C0E12?style=flat-square)](https://tfastunlocker.com)

![WireBench Target Selector](assets/screen-1-families.png)
![WireBench Workbench](assets/screen-2-proxi-pixel.png)

---

## Overview

**WireBench** (**ADB Enable Proxy**) is a commercial GSM & Android service solution from **TFast Digital Agency** for enabling ADB on **Google Pixel** and **Motorola** devices (alongside **Samsung** root + FRP workflows) directly through the **Google Setup Wizard** on **Android 16 and Android 17**. It is available for licensing, OEM/service-tool integration, and commercial deployment.

The Google Setup Wizard does not expose ADB by default; the local proxy supplies the provisioning response that enables USB debugging while the device remains in setup. **The proxy stops automatically as soon as ADB is authorized.**

### Primary Use Case: FRP Reset & ADB Enable

After a factory reset, a device with **Factory Reset Protection (FRP)** lands on the Google Setup Wizard with ADB disabled. **WireBench ADB Enable Proxy** enables ADB at that exact stage:

1. **Hotspot + QR / Manual Wi-Fi Proxy**: Device joins the local proxy during Google Setup Wizard.
2. **ADB Authorization**: Provisioning response enables USB debugging; proxy stops immediately once ADB is authorized.
3. **FRP Stage**: Brand-specific FRP workflow runs (`TradeInMode` on Google Pixel, `Root + Frp.bin` on Motorola, `Temp Root + FRP Erase` on Samsung).

*Full technical documentation and integration kits are provided upon licensing agreement.*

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

> Only **Google Pixel** and **Motorola** are in the tested ADB Enable Proxy scope. Tested Motorola models are validated on **Android 16 / 17**; compatibility also depends on the Google Setup Wizard / GMS version and device security patch. Other models may work but are not officially tested.

---

## Requirements

- Device at the **Google Setup Wizard**
- Phone and host PC on the **same Wi-Fi network** (or **Hotspot + QR**), without client isolation
- USB cable connected to accept the ADB authorization prompt
- **Authorized service use only**: Use only on devices you own or are authorized to service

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

For commercial licensing, tool integration, source access, or custom implementation:

- **WhatsApp**: [+256 751 399 620](https://wa.me/256751399620) (`+256751399620`)
- **Official Store / Website**: [https://tfastunlocker.com](https://tfastunlocker.com)
- **Agency**: [https://tfastdigital.com](https://tfastdigital.com)
- **GitHub**: [@tfastdigital](https://github.com/tfastdigital)

---

**Keywords**: `WireBench` · `TFast Digital Agency` · `tfastunlocker.com` · `Pixel FRP` · `Pixel 10 FRP` · `Pixel 11 FRP` · `Motorola FRP Android 16` · `Motorola FRP Android 17` · `Samsung FRP` · `ADB Enable Proxy` · `Google Setup Wizard ADB` · `TradeInMode FRP` · `Timer Temp Root Pixel`

*Copyright © 2026 TFast Digital Agency. All rights reserved.*
