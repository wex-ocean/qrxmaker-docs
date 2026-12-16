# Contributing to QRxMaker

Thank you for helping make **[QRxMaker](https://qrxmaker.com)** a sharper, more reliable utility for designers, developers, and print teams.

This public repository hosts QRxMaker's documentation, live template catalog, print-and-scan specifications, roadmap, and community issue tracker (while the application runtime source remains in a private repository).

## How You Can Contribute

### 1. Request a New QR Template or Industry Print Guide
Missing a URI scheme, regional payment standard, or print medium specification?
- Open an issue using the **[Template Request template](./.github/ISSUE_TEMPLATE/template_request.md)**.
- Include the exact payload standard (for example, `WIFI:`, `upi://pay`, `geo:`, `BEGIN:VEVENT`), required fields, and a non-sensitive sample payload.

### 2. Report a Scannability, Export, or Accessibility Edge Case
If a generated PNG, SVG, or PDF fails to scan reliably on a specific camera app, or if you spot a contrast, keyboard navigation, or layout issue:
- Open an issue using the **[Bug Report template](./.github/ISSUE_TEMPLATE/bug_report.md)**.
- Share the QR template URL (e.g., `https://qrxmaker.com/qr/vcard`), styling settings (dot pattern, colors, logo, ECC level), export format, and scanner device/OS.

### 3. Improve Public Documentation
Pull requests improving clarity, print benchmarks, or developer guidance inside `README.md` or `docs/` are welcome:
1. Keep every live site link pointed to `https://qrxmaker.com/...` (canonical apex domain, HTTPS).
2. Verify any referenced `/qr/<slug>` or `/use-cases/<slug>` route exists in [`docs/TEMPLATES.md`](./docs/TEMPLATES.md).
3. Keep prose direct, factual, and grounded in physical print/scanning mechanics.

## Code of Conduct

Be respectful, concise, and constructive in issues and pull requests. Focus on reproducible behavior, clear print specifications, and open web standards.
