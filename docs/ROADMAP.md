# QRxMaker Product Roadmap

QRxMaker is built in two clear phases so static QR codes stay permanently free, private, and ad-free on scans while Phase 2 adds optional edge-hosted dynamic capabilities.

---

## Phase 1 — Live Static Studio & Print SEO Engine (Live at [qrxmaker.com](https://qrxmaker.com))

- [x] **100% Client-Side Split-Screen Studio:** Live `qr-code-styling` SVG/Canvas preview, zero account requirement, zero redirect ads, and zero 7-day trial expiration.
- [x] **30 Structured QR Templates:** Static, Business, Social, Media, and Payment formats with field-level validation and safe URI sanitization.
- [x] **12 Pre-Rendered Industry & Print Guides:** Dedicated sizing and placement guides (`/use-cases/[slug]`) statically pre-rendered at build time.
- [x] **Optical Proofing & Print Intelligence:**
  - `Clean`, `Print Marks` (crop marks + millimeter rulers + quiet-zone hairline), and `Dark Stock` proof modes.
  - Real-time WCAG/ISO contrast evaluation with 1-click **Fix contrast**.
  - Dynamic **Min print** size readout (`2.0 cm`–`3.5 cm`) based on byte density, ECC, and logo coverage.
  - Drag-and-drop center logo upload (`15%–28%` safe scale slider) with automatic Error Correction Level `H` (`30%`) promotion.
  - Live syncing from the studio onto 4 physical print mockups.
- [x] **Instant Multi-Format Exports:** Client-side PNG (`512px`, `1024px`, `2048px`), Vector SVG, Print PDF, and Clipboard Copy.
- [x] **Edge Hardening & Agentic Readiness:** Security headers, immutable static asset caching, dark-first zero-FOUC rendering, WCAG AA accessibility, and `/llms.txt`.

---

## Phase 2 — Edge Dynamic QR Codes, Media Hosting & Pro Workflows (Planned)

- [ ] **Sub-15ms Edge Dynamic Redirects:** Dynamic short links (`qrxmaker.com/r/:slug`) resolved at the Cloudflare edge via **Cloudflare KV + Cache API** with instant cache invalidation on edit—with **zero 7-day expiration traps** and **zero scan-blocking ads**.
- [ ] **Edge Media & Document Hosting:** Zero-egress **Cloudflare R2** storage for hosted PDFs, digital restaurant menus, image galleries, and MP3/audio files.
- [ ] **Privacy-Friendly Scan Analytics:** Asynchronous scan telemetry (`ctx.waitUntil()` / Cloudflare Queues) tracking scan volume over time, country/city, and device OS without slowing down redirects.
- [ ] **Smart Device & Geo Routing:** Automatic edge routing based on request headers (e.g., iOS App Store vs. Android Play Store, or region-specific landing pages).
- [ ] **Custom White-Label Domains:** Branded short links (`qr.yourbrand.com`) powered by Cloudflare for SaaS.
- [ ] **Client-Side Bulk CSV Studio:** Parse CSV batches completely inside the browser, render styled QR codes via `qr-code-styling`, and package all PNG/SVG assets into a single client-side ZIP download.

---

Have a feature or template priority you want to see next? Open a **[Template Request](../.github/ISSUE_TEMPLATE/template_request.md)**!
