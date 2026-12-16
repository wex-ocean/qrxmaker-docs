# QRxMaker System Architecture

QRxMaker is engineered as an **edge-delivered, client-rendered optical studio**. Static pages pre-render globally at the Cloudflare edge, while every QR code—including Wi-Fi passwords, vCards, crypto addresses, and uploaded brand logos—is encoded and exported exclusively inside the user's browser.

---

## High-Level Data & Rendering Flow

```mermaid
flowchart TB
    subgraph Browser["Browser Runtime (Zero Server Upload)"]
        Form["Structured Payload Form + Input Sanitizer"] -->|"Validated URI / vCard / WIFI"| Matrix["qr-code-styling SVG Renderer (90ms Debounce)"]
        Style["Pattern, Color, Logo (15-28%) & ECC State"] --> Matrix
        Matrix -->|"150ms Event Bus"| LiveMockups["Live Print Mockups Sync"]
        Form -->|"UTF-8 Byte Length + ECC + Logo"| Spec["Print Spec & WCAG Contrast Engine"]
        Matrix -->|"6% Quiet-Zone Composite"| Exporter["PNG (512/1024/2048px) / Vector SVG / Print PDF / Clipboard"]
    end

    subgraph Edge["Cloudflare Workers Edge (@opennextjs/cloudflare)"]
        Router["Next.js 16 App Router (47 Static/SSG Routes)"]
        Static["Immutable /_next/static/* Cache"]
        Discovery["/llms.txt · /sitemap.xml · /robots.txt"]
        Headers["Security Headers (X-Frame-Options, COOP, nosniff, Referrer-Policy)"]
    end

    Edge -->|"Static HTML + Zero-FOUC Dark Theme"| Browser
```

---

## 1. 100% Client-Side QR Pipeline

- **Zero-Roundtrip Encoding:** Payload builders validate and normalize `https://`, `WIFI:`, `BEGIN:VCARD`, `mailto:`, `smsto:`, `tel:`, `geo:`, `BEGIN:VEVENT`, `upi://pay`, and cryptocurrency URIs client-side while blocking unsafe schemes (`javascript:`, `data:`, `vbscript:`, `file:`, `blob:`) and control characters.
- **Smooth 60fps Studio Rendering:** `qr-code-styling` is lazily imported once and cached. Rapid keystrokes debounce preview regeneration by `90ms` inside a fixed-dimension square container (`aspect-square`, `232px` mobile / `256px` desktop) to guarantee `CLS = 0` during hydration and editing.
- **Live Cross-Section Bus:** Studio edits emit a debounced (`150ms`) client event carrying the rendered SVG data URL so the four print artifacts (*Table Tent*, *Business Card*, *Packaging Label*, *Event Badge*) reflect the user's actual code in real time.
- **Self-Contained Exports:**
  - **PNG (`512px`, `1024px`, `2048px`):** Rendered on HTML5 Canvas with a proportional `6%` quiet-zone margin and optional composited frame label.
  - **Vector SVG (`1000 × 1000` or `1000 × 1180` framed):** Lossless XML SVG output ready for Illustrator, Figma, InDesign, and vinyl cutters.
  - **Print PDF:** Browser-generated single-page A4 PDF embedding a `1200px`-scale high-quality JPEG frame directly in memory (`Blob`) with zero external PDF server calls.

---

## 2. Static-First App Router & Edge Delivery

- **Pre-Rendered Programmatic SEO:** `generateStaticParams` pre-builds all **30 `/qr/[slug]`** generator pages and **12 `/use-cases/[slug]`** print guides at build time alongside `/`, `/robots.txt`, and `/sitemap.xml` (**47 static/SSG outputs**), paired with structured JSON-LD (`WebApplication`, `HowTo`, and `FAQPage`).
- **Cloudflare Workers Runtime:** Built via `@opennextjs/cloudflare` with `keep_names: false` in Wrangler bundling so inline pre-paint scripts execute cleanly without esbuild helper collisions.
- **Asset Caching:** Immutable Next.js build assets under `/_next/static/*` are served with `Cache-Control: public, max-age=31536000, immutable`.

---

## 3. Security Headers & Agentic Discoverability

All responses from [https://qrxmaker.com](https://qrxmaker.com) enforce strict browser hardening and clean machine-readable discovery:

| Header / Endpoint | Value / Purpose |
| :--- | :--- |
| `X-Frame-Options` | `DENY` (prevents clickjacking / UI framing) |
| `X-Content-Type-Options` | `nosniff` (blocks MIME-type sniffing) |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Cross-Origin-Opener-Policy` | `same-origin` |
| `X-Powered-By` | Disabled (`poweredByHeader: false`) |
| [`/llms.txt`](https://qrxmaker.com/llms.txt) | Markdown index of studio capabilities, generators, and guides for AI agents |
| [`/sitemap.xml`](https://qrxmaker.com/sitemap.xml) | Complete XML sitemap covering all 42 programmatic routes |
| [`/robots.txt`](https://qrxmaker.com/robots.txt) | Crawler permissions pointing to `https://qrxmaker.com/sitemap.xml` |

---

## 4. Visual System, Zero-FOUC Dark Mode & Accessibility

- **Dark-First Pre-Paint Hydration:** `<html>` ships with the `dark` class and root canvas background token (`--bg-canvas: #09090b`) before first paint while `next-themes` respects saved `localStorage` preferences without hydration warnings.
- **Optical Proof Sheet Rule:** Even in Dark Mode, the live QR preview sits on a `#FFFFFF` optical proof tile by default so users can evaluate true physical ink-on-paper contrast.
- **WCAG AA Compliance:** Dedicated accessible text tokens (`--accent-text`: `#b82c15` light / `#ff6b4e` dark), semantic `role="img"` and `aria-label` hygiene, keyboard-navigable type filtering (`ArrowUp`/`ArrowDown`/`Enter`/`Escape`), and `prefers-reduced-motion` support across all transitions.
