<!--
========================================================================================
AEDI - IONITY GLOBAL (PTY) LTD - BRAND / PRODUCT-MARKS / FORMAT (PARTITION MASTER)
Author: Johan Wilhelm van Antwerp | Ionity Global (Pty) Ltd | AEDI | Policy 986 AED
(c) 2018-2026 Antwerp Designs | Ionity Global (Pty) Ltd - All Rights Reserved - TM2
Web: https://www.ionity.today | Ref: https://www.ionity.co.za
========================================================================================
-->

# `brand/product-marks/format` - Format (Ionity Partition Master)

Official icon pack for **Format**, the Ionity Partition Master for Windows.

- **Product:** Format - Ionity Partition Master
- **Site:** https://format.ionity.co.za
- **Source:** https://github.com/Ionity-Global-Pty-Ltd/ionity-partition-master
- **Governance:** Policy 986 AED (v7.3.1) · Licence CC BY-NC-SA 4.0 · marks TM2

## The mark

The Ionity **node orb**: an orbit ring with a focal node, above a four-plate
partition stack, with the active slot in brand teal (`#00F4D6`). One geometry, one
brand gradient (`#5746E3 → #00D4B8 → #00D2FF`), one clear space.

- **Clear space:** 0.25 × mark height on every side
- **Minimum size:** 24 px on screen, 20 mm in print

## Folder map

| Path | Contents |
|---|---|
| `svg/` | Vector masters: 512, 1024, 256, 64, monochrome |
| `png/` | PNG set: 16, 24, 32, 48, 64, 96, 128, 180, 192, 256, 384, 512, 1024 |
| `ico/` | Multi-size Windows `partition-master.ico` (16→256) + per-size `.ico` |
| `web/` | WebP 64→512 + `favicon.ico` |
| `ios/` | iOS home-screen set (`AppIcon-*.png`) + `Contents.json` (opaque, no alpha) |
| `android/` | Adaptive icon layers + mipmaps (mdpi→xxxhdpi) |
| `spec.json` | Machine-readable size → file → usage map |
| `wordmark.svg` | Horizontal lockup: node mark + IONITY / PARTITION MASTER |
| `preview.png` | Size-sheet + clear-space proof (1280×760) |

## Usage

```html
<link rel="icon" type="image/png" href="/assets/favicon.png">
<link rel="apple-touch-icon" href="/assets/apple-touch-icon.png">
```

```json
{ "icons": [
  { "src": "png/icon-192.png", "sizes": "192x192", "type": "image/png" },
  { "src": "png/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "any maskable" }
] }
```

## Regenerate

The icon pack is generated deterministically from one geometry:

```console
python scripts/generate_icons.py
```

---

*(c) 2018-2026 Antwerp Designs | Ionity Global (Pty) Ltd - All Rights Reserved - TM2 · Policy 986 AED · Building Tomorrow, Today.*
