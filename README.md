# Termo Studio

A browser app for printing on cheap Bluetooth thermal "cat printers", with real control over image quality. It replaces the vendor app (Fun Print, iPrint and similar).

**Live app:** https://mchigh.github.io/termo-studio/

## Supported printers

- **MXW01 / "C9"** (Fun Print app), including 16-level grayscale printing
- **GB01, GB02, GB03, GT01, MX05–MX11** and other printers that use the classic `0x51 0x78` protocol (1-bit only)

The protocol is detected automatically when you connect. You can also choose it manually.

## Features

- **Tone:** auto levels with adjustable clipping, brightness, contrast, gamma, unsharp masking, invert
- **12 dithering algorithms:** Floyd–Steinberg, Atkinson, Jarvis–Judice–Ninke, Stucki, Burkes, Sierra Lite, Bayer 4×4 and 8×8, halftone dots (adjustable cell size and angle), line engraving (with waviness), random noise, plain threshold
- **16 shades of gray** on the MXW01
- **Text and captions:** several typefaces, adjustable size, line height and alignment; placed above or below the image
- **Layout:** crop, rotate, mirror, width and alignment on the paper
- **Printer settings:** intensity, heating energy, speed, quality, paper feed, copies
- **Presets** (photo, portrait, sketch, pop-art halftone, engraving, text/QR), and you can save your own
- **Calibration chart** for tuning intensity to your paper
- **Paper simulation preview** at 1:1 pixel scale
- **Bluetooth log** for debugging and protocol exploration
- Installs as a PWA and works offline after the first visit

## Requirements

- A browser with **Web Bluetooth**: Chrome or Edge on Android, Windows, macOS or Linux. Firefox and Safari/iOS are not supported.
- The page must be served over **https** (or `localhost`). It will not connect if opened as a local file.

## Usage

> The interface is available in **English and Polish**. It follows your device language, and you can switch with the EN/PL button in the header. Polish labels are given in parentheses below.

1. Turn on Bluetooth and the printer.
2. Open the app in Chrome. Optional: menu ⋮ → **Install app** to get a home-screen icon.
3. Tap **Connect** (*Połącz*) and pick your printer. If it is not listed, enable *Show all Bluetooth devices* (*Pokaż wszystkie urządzenia BT*) in the Printer section (*Drukarka*).
4. Load a photo, type text, or load the calibration chart (*Wzorzec*), then adjust the settings and tap **Print** (*Drukuj*).

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Print is upside down | Change *Rotate 180° when sending* (*Obróć 180° przy wysyłce*) |
| Image is chopped into 8-pixel stripes | Toggle *LSB first* (*Bity od najmłodszego*) under Advanced (*Zaawansowane*) |
| Print skips lines or stops | Lower the packet size and increase the delay under Advanced |
| Gray mode looks wrong | Toggle *Swap nibbles* (*Zamień kolejność półbajtów*) under Advanced |
| Too light or too dark | Adjust intensity (MXW01) or energy and speed (classic), then gamma |

## Self-hosting

It is a static site with no build step and no dependencies:

```
index.html             the whole app (HTML, CSS, JS)
manifest.webmanifest   PWA manifest
sw.js                  service worker (offline cache)
icon-192.png, icon-512.png
```

Host the files on any https server. GitHub Pages works: Settings → Pages → Deploy from branch `main`, folder `/ (root)`.

## Protocol notes

- BLE service `0xAE30` (some units advertise `0xAF30`). Characteristics: `AE01` commands, `AE02` notifications, `AE03` image data (MXW01 only).
- Packets are framed as `[header] cmd 00 len_lo len_hi payload crc8 FF`, where crc8 uses polynomial 0x07.
- **Classic printers** use header `51 78`. Rows are sent with `A2`, 48 bytes per 384 px row, LSB first. Flow control uses `AE` notifications.
- **MXW01** uses header `22 21`. The sequence is intensity (`A2`), status (`A1`), print request (`A9`: rows, `0x30`, mode 0 = 1 bpp or 2 = 4 bpp), rows on `AE03`, flush (`AD`), then wait for `AA`. A 4 bpp row is 192 bytes, with the even pixel in the high nibble.

Credit for the protocol work goes to the community reverse-engineering projects: NaitLee/Cat-Printer, rbaron/catprinter, WerWolv's write-up, and the MXW01 projects (dave9123, MaikelChan, and others).

## Disclaimer

This is an unofficial project with no affiliation to any printer manufacturer. Very high energy or intensity settings may shorten the life of the print head.
