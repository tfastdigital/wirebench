# WireBench v1.2.0 — by TFast Digital Agency

**Pixel · Samsung · Motorola FRP & ADB Enable Proxy (Android 16 & 17)**

![WireBench Target Selector](assets/screen-1-families.png)
![WireBench Workbench](assets/screen-2-proxi-pixel.png)

---

## Overview

**ADB Enable Proxy** in **WireBench** is a commercial solution by **TFast Digital Agency** for enabling ADB on **Google Pixel** and **Motorola** devices (plus **Samsung** root + FRP workflows) directly through the Google Setup Wizard. It is available for licensing and integration into an existing service product. Its primary use is FRP service on devices that are still at the Google Setup Wizard.

The Setup Wizard does not expose ADB by default; the local proxy supplies the provisioning response that enables it. **The proxy stops automatically as soon as ADB is authorized.**

### Primary Use Case: FRP

After a factory reset, a device that still has Factory Reset Protection (FRP) lands on the Google Setup Wizard with ADB disabled. **ADB Enable Proxy** is used at that point to enable ADB while the device remains in the wizard. Once ADB is authorized, the proxy stops and the next stage of the FRP workflow runs.

- **ADB-Enabling Stage**: Handled via `Hotspot + QR` or `Manual` Wi-Fi proxy.
- **FRP Stage**: Handled per brand (`TradeInMode` on Pixel, `Root + Frp.bin` on Motorola, `Root + Erase` on Samsung).
- *Full integration documentation is provided upon licensing agreement.*

---

## Supported Devices

### Google Pixel
- **Pixel 6 series**: Pixel 6, 6a, 6 Pro
- **Pixel 7 series**: Pixel 7, 7a, 7 Pro
- **Pixel 8 series**: Pixel 8, 8a, 8 Pro
- **Pixel 9 series**: Pixel 9, 9a, 9 Pro, 9 Pro XL, 9 Pro Fold
- **Pixel 10 series**: Pixel 10, 10a, 10 Pro, 10 Pro XL, 10 Pro Fold
- **Pixel 11 series**: Pixel 11, 11 Pro, 11 Pro XL, 11 Pro Fold

### Motorola
- **Edge series**: Edge 50, Edge 50 Fusion, Edge 50 Neo, Edge 60 Fusion, Edge 60 Pro, Edge 70 Fusion, Edge 70 Pro
- **Moto G series**: Moto G 2025, G34 5G, G37, G56 5G, G75 5G, G85 5G, G86 5G, G Stylus 5G (2023)
- **Razr series**: Razr 2023, Razr 70, Razr Fold

> Only Pixel and Motorola are in the tested ADB Enable Proxy scope. The tested Motorola models are validated on **Android 16 / 17**; compatibility also depends on the Google Setup Wizard / GMS version and the device security patch. Other models may work but are not officially tested.

---

## Requirements

- Device at the **Google Setup Wizard**
- Phone and host PC on the **same Wi-Fi network** (or via **Hotspot + QR**), without client isolation
- USB connection available to accept the ADB authorization prompt
- **Authorized use only**: Use only on devices you own or are authorized to service

---

## Google Pixel — Timer Temp-Root Profiles / FRP

| Kernel | Models |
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

## How to Buy

For licensing, integration, source access, or a custom implementation, contact **TFast Digital Agency**:

- **Website**: [tfastdigital.com](https://tfastdigital.com)
- **GitHub**: [@tfastdigital](https://github.com/tfastdigital)

---

*Copyright © 2026 TFast Digital Agency. All rights reserved.*
