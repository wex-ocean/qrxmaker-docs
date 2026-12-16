# QRxMaker

[![Live Status](https://img.shields.io/badge/Live-qrxmaker.com-D9381E?style=flat-square)](https://qrxmaker.com)
[![Next.js](https://img.shields.io/badge/Next.js-16_App_Router-111113?style=flat-square&logo=nextdotjs&logoColor=white)](https://qrxmaker.com)
[![Cloudflare Workers](https://img.shields.io/badge/Edge-Cloudflare_Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white)](https://qrxmaker.com)
[![Lighthouse Performance](https://img.shields.io/badge/Lighthouse-95%2B_Target-047857?style=flat-square&logo=lighthouse&logoColor=white)](https://qrxmaker.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-52525B?style=flat-square)](./LICENSE)

**Permanent static and edge-powered QR codes with zero paywalls, zero 7-day trial lock-ins, and zero redirect ads.** Build custom-styled QR codes directly in your browser with live optical contrast verification, automatic logo recovery, and one-click vector SVG, print PDF, and high-DPI PNG exports at [https://qrxmaker.com](https://qrxmaker.com).

---

## Live Studio & Popular Generators

Open the split-screen workbench at **[qrxmaker.com](https://qrxmaker.com)** or jump straight into a pre-configured format or print guide:

| Generator / Guide | What It Encodes or Covers | Live Route |
| :--- | :--- | :--- |
| **QRxMaker Studio** | Full 30-template live editor with proof modes & instant export | [https://qrxmaker.com](https://qrxmaker.com) |
| **Website URL** | Permanent direct `https://` links with zero interstitial ads | [/qr/url](https://qrxmaker.com/qr/url) |
| **Wi-Fi Network** | One-scan WPA/WPA2/WPA3 join (`WIFI:`) generated locally in-browser | [/qr/wifi](https://qrxmaker.com/qr/wifi) |
| **vCard Contact** | Offline-readable vCard 3.0 contact sheet for iOS & Android Contacts | [/qr/vcard](https://qrxmaker.com/qr/vcard) |
| **UPI Payment** | Official NPCI `upi://pay` URI with optional fixed INR amount & note | [/qr/upi](https://qrxmaker.com/qr/upi) |
| **PDF Document** | Direct QR links to hosted catalogs, manuals, and spec sheets | [/qr/pdf](https://qrxmaker.com/qr/pdf) |
| **WhatsApp Chat** | Pre-filled `wa.me` chat launch without saving the phone number first | [/qr/whatsapp](https://qrxmaker.com/qr/whatsapp) |
| **Google Review** | Direct checkout card / receipt link to your Google review composer | [/qr/google-review](https://qrxmaker.com/qr/google-review) |
| **App Store Link** | Direct link to iOS App Store, Google Play, or universal download page | [/qr/app-store](https://qrxmaker.com/qr/app-store) |
| **Restaurants & Cafes** | Table-tent menu & guest Wi-Fi print specs (`2.5 × 2.5 cm` min) | [/use-cases/restaurants](https://qrxmaker.com/use-cases/restaurants) |
| **Business Cards** | Crisp vector vCard sizing (`2.0 × 2.0 cm` min) for `3.5 × 2 in` stock | [/use-cases/business-cards](https://qrxmaker.com/use-cases/business-cards) |
| **Product Packaging** | Shelf-ready packaging dielines & curved-surface ECC guidance | [/use-cases/product-packaging](https://qrxmaker.com/use-cases/product-packaging) |

> Browse all **30 QR templates** and **12 print guides** in [`docs/TEMPLATES.md`](./docs/TEMPLATES.md).

---

## Why QRxMaker

Most free QR generators silently wrap your destination behind an expiring redirect or inject interstitial ads after a trial window. QRxMaker encodes static payloads directly into the QR matrix inside your browser so printed codes work permanently.

| Capability | QRxMaker | Legacy Trial Platforms | Ad-Supported Free Generators |
| :--- | :--- | :--- | :--- |
| **Static Code Lifespan** | Permanent — never expires | Deactivates after 7-day trial | Often gated or capped |
| **Scan Behavior** | Direct destination URL — zero ads | Middleman redirect wrapper | Interstitial ads before redirect |
| **Privacy & Processing** | 100% in-browser HTML5 Canvas/SVG | Uploads credentials to server | Server-side tracking hops |
| **Vector SVG & Print PDF** | Free instant export (no sign-up) | Paywalled behind subscription | Watermarked or paywalled |
| **Optical Print Safety** | Live WCAG contrast + min print cm | Not included | Not included |

---

## Core Features & Optical Quality

- **30 Dedicated QR Templates:** Structured forms and payload builders across Static (`url`, `text`, `wifi`, `email`, `sms`, `phone`, `location`), Business (`vcard`, `calendar`, `google-review`, `google-forms`, `app-store`, `restaurant-menu`, `coupon`, `business-page`), Social (`whatsapp`, `instagram`, `facebook`, `tiktok`, `linkedin`, `x`, `telegram`, `discord`, `link-list`), Media (`youtube`, `spotify`, `pdf`), and Payments (`paypal`, `upi`, `crypto`).
- **Precision Styling Controls:**
  - **6 Module Patterns:** `square`, `dots`, `rounded`, `classy`, `classy-rounded`, and `extra-rounded`.
  - **Corner Geometry:** 3 outer eye frames (`square`, `extra-rounded`, `dot`) and 2 inner eye dots (`square`, `dot`).
  - **Color & Ink Presets:** Custom foreground/background hex inputs with 1-click swap and curated high-contrast ink swatches (Print-Registration Vermilion `#D9381E`, Carbon Black `#141413`, Forest Green, Deep Navy, Burgundy, Charcoal).
  - **Frame Callout Labels:** Optional bottom banner (`Scan to visit`, `View Menu`, `Join Wi-Fi`, `Save Contact`, `Leave a Review`, or custom text up to 40 chars) composited cleanly into PNG, SVG, and PDF exports.
- **Smart Auto-ECC Center Logos:** Drag-and-drop PNG, SVG, or JPG upload (up to `2 MB`, processed locally), safe `15%–28%` logo scale slider, and automatic promotion to Error Correction Level **`H` (30% recovery)** so embedded brand marks stay reliably scannable.
- **Live Optical Contrast & Print Intelligence:**
  - Real-time WCAG/ISO luminance contrast calculation (`>= 4.5:1` Optimal, `3.0–4.49:1` Warning, `< 3.0:1` Unscannable, plus inverted light-on-dark detection) with a 1-click **Fix contrast** reset.
  - Dynamic **Minimum Print Size** readout (`2.0 cm` to `3.5 cm`) calculated from encoded byte density, ECC overhead, and logo occlusion.
- **3 Optical Proof Surface Modes:** Switch between **Clean** (`#FFFFFF` quiet-zone tile preserved even in Dark Mode), **Print Marks** (corner crop marks, millimeter rulers, and quiet-zone boundary hairline), and **Dark Stock** (previewing white quiet-zone preservation on dark matte cardstock).
- **Zero-Friction Exports:** Instant client-side **PNG** (`512px`, `1024px`, `2048px`), **Vector SVG**, **Print PDF** (single-page A4 vector-framed JPEG composite), and **Clipboard Copy** with guaranteed `6%` quiet-zone margins.

---

## System Architecture

QRxMaker pairs a 100% client-side optical rendering pipeline (`qr-code-styling`) with static-first Next.js 16 App Router pages delivered from the Cloudflare Workers edge via `@opennextjs/cloudflare`.

```mermaid
flowchart LR
    U["User Browser (Client Studio)"] -->|"Structured Form + Style State"| E["qr-code-styling Engine (SVG & Canvas)"]
    E -->|"Contrast + Byte Density"| S["WCAG Contrast & Min Print Spec"]
    E -->|"100% Local Blob Generation"| X["PNG / Vector SVG / Print PDF / Clipboard"]
    W["Cloudflare Workers Edge (@opennextjs/cloudflare)"] -->|"47 Pre-Rendered SSG Routes"| U
    W -->|"Immutable /_next/static/* + Security Headers"| U
    W -->|"/llms.txt + /sitemap.xml + /robots.txt"| A["Search Crawlers & AI Agents"]
```

- **Frontend Stack:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, `next-themes` (dark-first zero-FOUC hydration), and `qr-code-styling`.
- **Edge Delivery:** `@opennextjs/cloudflare` serving statically pre-rendered category/industry routes (`generateStaticParams`), immutable static asset caching, security headers (`X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Cross-Origin-Opener-Policy`), and `/llms.txt` discovery.

See [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) for the full technical breakdown.

---

## Documentation Index

| Document | Description |
| :--- | :--- |
| [`docs/TEMPLATES.md`](./docs/TEMPLATES.md) | Complete directory of all 30 `/qr/[slug]` generators and 12 `/use-cases/[slug]` print guides |
| [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) | Client-side QR rendering, static SSG routing, Cloudflare Workers edge headers, and WCAG/Agentic design |
| [`docs/PRINT-AND-SCAN-GUIDE.md`](./docs/PRINT-AND-SCAN-GUIDE.md) | Quiet zones, ECC levels (`L`/`M`/`Q`/`H`), minimum print sizing, contrast thresholds, and SVG/PDF export specs |
| [`docs/ROADMAP.md`](./docs/ROADMAP.md) | Phase 1 (live static studio) and Phase 2 (sub-15ms KV dynamic redirects, R2 media hosting, bulk CSV ZIP) |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | How to request new QR templates, submit print-preset ideas, or report scannability edge cases |
| [`LICENSE`](./LICENSE) | MIT License for this public documentation and issue-tracking repository |

---

## Roadmap Snapshot

- **Phase 1 (Live):** 100% browser-side static QR Studio, 30 format templates, 12 industry & print guides, live contrast & print-size telemetry, `Clean / Print Marks / Dark Stock` proof modes, auto-ECC `H` logo embedding, and instant PNG/SVG/PDF exports.
- **Phase 2 (In Progress):** Sub-15ms edge dynamic QR redirects (Cloudflare KV + Cache API with zero trial lock-in), Cloudflare R2 hosting for menus/PDFs/audio, privacy-friendly scan analytics, smart device/geo routing, custom white-label domains, and client-side CSV bulk ZIP generation.

---

## Contributing & License

We welcome template requests, print specification feedback, and scannability bug reports via [GitHub Issues](./.github/ISSUE_TEMPLATE/template_request.md). Read [`CONTRIBUTING.md`](./CONTRIBUTING.md) before opening an issue or documentation PR.

This public documentation repository is licensed under the [MIT License](./LICENSE).
