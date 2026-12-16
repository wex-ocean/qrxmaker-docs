# Print & Scan Engineering Guide

Practical production guidelines for designing QR codes in **[QRxMaker](https://qrxmaker.com)** that focus fast and scan reliably across real-world paper stocks, lighting conditions, and mobile cameras.

---

## 1. The Mandatory 4-Module Quiet Zone

Every QR code requires an empty border—the **quiet zone**—around all four sides of the matrix so camera software can isolate the three finder squares from surrounding artwork.

- **QRxMaker Default:** Exports automatically include a **6% quiet-zone margin** (`margin = size * 0.06`).
- **Printing on Dark Cardstock or Packaging:** Never knock out white modules directly onto dark paper without keeping a solid white backing tile behind the quiet zone. Use QRxMaker's **Dark Stock** proof mode to verify how your white quiet-zone tile frames the code on dark surfaces, and **Print Marks** mode to inspect the quiet-zone boundary hairline and corner crop marks.

---

## 2. Error Correction Levels (`L`, `M`, `Q`, `H`)

QR codes use Reed–Solomon error correction so damaged, scuffed, or partially covered modules can still be reconstructed:

| Level | Recovery Capacity | Best Used For |
| :--- | :--- | :--- |
| **Low (`L`)** | `7%` | Clean digital screens, slides, and short URLs in controlled lighting |
| **Medium (`M`)** | `15%` | Default for menus, business cards, flyers, and general print |
| **Strong (`Q`)** | `25%` | Retail stickers, UPI payment plaques, and curved bottles/pouches |
| **High (`H`)** | `30%` | Outdoor signage, crypto wallet stickers, and **any QR code with a center logo** |

### Center Logo Rules
- Uploading a PNG, SVG, or JPG center logo in QRxMaker **automatically promotes Error Correction to `H` (`30%`)** when set lower.
- Keep your center logo within the studio's safe **`15%–28%` scale range** and leave `hideBackgroundDots` clean so finder patterns and timing tracks remain unobstructed.

---

## 3. Minimum Print Dimensions & Scan Distance

QRxMaker computes a live **Min print** readout (`2.0 cm` to `3.5 cm`) based on encoded UTF-8 byte length, ECC overhead, and whether a center logo is embedded:

| Effective Payload Density | Typical Example | Minimum Recommended Print Size | Typical Handheld Scan Distance |
| :--- | :--- | :--- | :--- |
| **Low** | Short URL (`https://qrxmaker.com`), `tel:` | `2.0 × 2.0 cm` (`20 mm`) | `15–30 cm` |
| **Medium** | Wi-Fi credentials, medium URLs, `wa.me` | `2.5 × 2.5 cm` (`25 mm`) | `20–40 cm` |
| **High** | Full vCard 3.0, calendar `VEVENT`, long URLs + logo | `3.0–3.5 × 3.0–3.5 cm` (`30–35 mm`) | `25–65 cm` |

### The 10:1 Distance-to-Size Rule
For posters, yard signs, and storefront windows, divide your expected scan distance by **10**:
- **Table tent (`30 cm` away):** at least `2.5–3.0 cm`
- **Poster (`100 cm` / `1 m` away):** at least `10 cm`
- **Real estate yard sign (`200 cm` / `2 m` away):** at least `15–20 cm` (or `6.0 cm` minimum for close sidewalk scans)

---

## 4. Optical Contrast & Surface Finish

Smartphone cameras measure luminance contrast between dark modules and the light background—not hue difference alone.

| Contrast Ratio | QRxMaker Status | Guidance |
| :--- | :--- | :--- |
| **`>= 4.5:1`** (dark on light) | **Scannable (Optimal)** | Print-safe across indoor, outdoor, and dim dining room lighting |
| **`3.0:1 – 4.49:1`** or inverted | **Low contrast (Warning)** | May work on bright screens, unreliable on matte/warm paper or older scanners |
| **`< 3.0:1`** or dark-on-dark | **Unscannable (Fail)** | Use the 1-click **Fix contrast** button to reset to `#141413` on `#FFFFFF` |

- **Avoid Inverted Colors:** Light modules on a dark background fail on many legacy barcode readers and some stock camera pipelines.
- **Choose Matte Over High-Gloss:** On restaurant table tents, stickers, and acrylic counter stands, matte lamination prevents overhead specular glare from obscuring modules.
- **Watch Uncoated Fibrous Stock:** On heavily textured cotton paper, keep payloads concise (shorter URLs or focused vCard fields) and export vector SVG so ink spread doesn't bridge adjacent dots.

---

## 5. Choosing the Right Export Format

| Format | Specifications | When to Choose It |
| :--- | :--- | :--- |
| **Vector SVG** | Infinite resolution XML (`1000 × 1000` / `1000 × 1180` framed) | Figma, Illustrator, InDesign, packaging dielines, vinyl cutters, large signage |
| **Print PDF** | Single-page A4 print sheet (`1200px` high-quality composite) | Sending directly to local print shops, counter stand PDFs, flyers |
| **PNG (`512` / `1024` / `2048px`)** | Crisp raster bitmap with `6%` quiet zone | Pitch decks, PowerPoint/Google Slides, web pages, quick sharing |
