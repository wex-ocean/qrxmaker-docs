# QRxMaker Templates & Print Guides Directory

Complete directory of all **30 live QR code generators** (`/qr/[slug]`) and **12 industry & print guides** (`/use-cases/[slug]`) available at [https://qrxmaker.com](https://qrxmaker.com).

Every generator encodes its payload locally in your browser using standard URI schemes or structured text formats—with zero middleman redirects and zero expiration.

---

## QR Code Generators (30 Formats)

### Core Static (7)

| Template | Live Generator | Payload Standard | Default ECC | Ideal Use Cases |
| :--- | :--- | :--- | :--- | :--- |
| **Website URL** | [`/qr/url`](https://qrxmaker.com/qr/url) | `https://...` | `M` (15%) | Landing pages, posters, product links, packaging |
| **Plain Text** | [`/qr/text`](https://qrxmaker.com/qr/text) | Raw UTF-8 text (up to 2,000 chars) | `M` (15%) | Serial numbers, lot tags, offline instructions |
| **Wi-Fi Network** | [`/qr/wifi`](https://qrxmaker.com/qr/wifi) | `WIFI:T:WPA;S:<SSID>;P:<PASS>;H:<hidden>;;` | `M` (15%) | Guest Wi-Fi stands, hotels, cafes, offices |
| **Email** | [`/qr/email`](https://qrxmaker.com/qr/email) | `mailto:<to>?subject=...&body=...` | `M` (15%) | Support desks, sales inquiries, warranty claims |
| **SMS Text Message** | [`/qr/sms`](https://qrxmaker.com/qr/sms) | `smsto:<phone>:<message>` | `M` (15%) | Opt-in keywords, appointment confirmations |
| **Phone Call** | [`/qr/phone`](https://qrxmaker.com/qr/phone) | `tel:<phone>` | `M` (15%) | Support hotlines, booking desks, signage |
| **Location & Map** | [`/qr/location`](https://qrxmaker.com/qr/location) | `geo:<lat>,<lng>?q=<lat>,<lng>(<label>)` | `M` (15%) | Storefronts, trailheads, event entrances, parking |

### Business & Commerce (8)

| Template | Live Generator | Payload Standard | Default ECC | Ideal Use Cases |
| :--- | :--- | :--- | :--- | :--- |
| **vCard Contact** | [`/qr/vcard`](https://qrxmaker.com/qr/vcard) | vCard 3.0 (`BEGIN:VCARD` / `END:VCARD`) | `M` (15%) | Business cards, conference badges, resumes |
| **Calendar Event** | [`/qr/calendar`](https://qrxmaker.com/qr/calendar) | iCalendar (`BEGIN:VEVENT` / `DTSTART` / `DTEND`) | `M` (15%) | Event invitations, workshops, save-the-date cards |
| **Google Review** | [`/qr/google-review`](https://qrxmaker.com/qr/google-review) | Direct Google Business review URL (`https://...`) | `M` (15%) | Checkout counters, receipts, table tents |
| **Google Forms** | [`/qr/google-forms`](https://qrxmaker.com/qr/google-forms) | Direct Google Forms URL (`https://...`) | `M` (15%) | Intake waivers, RSVPs, classroom attendance |
| **App Store Download** | [`/qr/app-store`](https://qrxmaker.com/qr/app-store) | Apple App Store / Google Play URL (`https://...`) | `M` (15%) | Packaging inserts, onboarding cards, posters |
| **Restaurant Menu** | [`/qr/restaurant-menu`](https://qrxmaker.com/qr/restaurant-menu) | Direct menu webpage or PDF URL (`https://...`) | `M` (15%) | Table tents, coasters, window decals |
| **Coupon & Promo** | [`/qr/coupon`](https://qrxmaker.com/qr/coupon) | Auto-apply discount or promo URL (`https://...`) | `M` (15%) | Package inserts, flyers, retail receipts |
| **Business Landing Page** | [`/qr/business-page`](https://qrxmaker.com/qr/business-page) | Direct storefront/booking URL (`https://...`) | `M` (15%) | Store windows, brochures, service vehicles |

### Social & Messaging (9)

| Template | Live Generator | Payload Standard | Default ECC | Ideal Use Cases |
| :--- | :--- | :--- | :--- | :--- |
| **WhatsApp** | [`/qr/whatsapp`](https://qrxmaker.com/qr/whatsapp) | `https://wa.me/<digits>?text=...` | `M` (15%) | Customer support, bookings, order inquiries |
| **Instagram** | [`/qr/instagram`](https://qrxmaker.com/qr/instagram) | `https://www.instagram.com/<handle>` or URL | `M` (15%) | Packaging, retail bags, cafe signage |
| **Facebook** | [`/qr/facebook`](https://qrxmaker.com/qr/facebook) | `https://www.facebook.com/<page>` or URL | `M` (15%) | Local business pages, community events |
| **TikTok** | [`/qr/tiktok`](https://qrxmaker.com/qr/tiktok) | `https://www.tiktok.com/@<handle>` or URL | `M` (15%) | Merch tags, receipts, creator cards |
| **LinkedIn** | [`/qr/linkedin`](https://qrxmaker.com/qr/linkedin) | `https://www.linkedin.com/in/<handle>` or URL | `M` (15%) | Resumes, speaker slides, networking cards |
| **X (Twitter)** | [`/qr/x`](https://qrxmaker.com/qr/x) | `https://x.com/<handle>` or status URL | `M` (15%) | Speaker decks, stickers, event badges |
| **Telegram** | [`/qr/telegram`](https://qrxmaker.com/qr/telegram) | `https://t.me/<username>` or invite URL | `M` (15%) | Community groups, channels, support bots |
| **Discord Invite** | [`/qr/discord`](https://qrxmaker.com/qr/discord) | `https://discord.gg/<code>` or invite URL | `M` (15%) | Meetups, classrooms, gaming communities |
| **Link List Bio** | [`/qr/link-list`](https://qrxmaker.com/qr/link-list) | Direct link-hub webpage URL (`https://...`) | `M` (15%) | Merch, portfolios, multi-channel bios |

### Documents & Media (3)

| Template | Live Generator | Payload Standard | Default ECC | Ideal Use Cases |
| :--- | :--- | :--- | :--- | :--- |
| **YouTube** | [`/qr/youtube`](https://qrxmaker.com/qr/youtube) | `https://www.youtube.com/@<handle>` or video URL | `M` (15%) | Equipment tutorials, product setup guides |
| **Spotify** | [`/qr/spotify`](https://qrxmaker.com/qr/spotify) | `https://open.spotify.com/...` | `M` (15%) | Playlists, podcasts, album promos, posters |
| **PDF Document** | [`/qr/pdf`](https://qrxmaker.com/qr/pdf) | Direct hosted PDF URL (`https://...`) | `M` (15%) | Brochures, spec sheets, syllabi, user manuals |

### Payments (3)

| Template | Live Generator | Payload Standard | Default ECC | Ideal Use Cases |
| :--- | :--- | :--- | :--- | :--- |
| **PayPal Payment** | [`/qr/paypal`](https://qrxmaker.com/qr/paypal) | `https://www.paypal.com/paypalme/<handle>/<amount>` | `M` (15%) | Markets, invoices, tips, studio checkouts |
| **UPI Payment** | [`/qr/upi`](https://qrxmaker.com/qr/upi) | `upi://pay?pa=<vpa>&pn=<name>&cu=INR&am=...&tn=...` | `Q` (25%) | Retail counters, invoices (GPay, PhonePe, Paytm, BHIM) |
| **Crypto Wallet** | [`/qr/crypto`](https://qrxmaker.com/qr/crypto) | `<bitcoin\|ethereum\|solana\|litecoin>:<address>?amount=...` | `H` (30%) | Hardware/wallet transfers, durable stickers |

---

## Industry & Print Medium Guides (12 Guides)

Each guide pre-loads the studio with tested sample payloads, minimum physical print sizes, target scan distances, and export recommendations.

### Industries (8)

| Industry Guide | Live Route | Pre-Loaded Template | Min Print Size | Scan Distance | Recommended Format |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Restaurants & Cafes** | [`/use-cases/restaurants`](https://qrxmaker.com/use-cases/restaurants) | [`restaurant-menu`](https://qrxmaker.com/qr/restaurant-menu) | `2.5 × 2.5 cm` | `20–40 cm` | `SVG` |
| **Real Estate Signage** | [`/use-cases/real-estate`](https://qrxmaker.com/use-cases/real-estate) | [`location`](https://qrxmaker.com/qr/location) | `6.0 × 6.0 cm` | `100–250 cm` | `SVG` |
| **Retail Stores & Checkout** | [`/use-cases/retail-stores`](https://qrxmaker.com/use-cases/retail-stores) | [`coupon`](https://qrxmaker.com/qr/coupon) | `3.0 × 3.0 cm` | `25–60 cm` | `PDF` |
| **Events & Invitations** | [`/use-cases/events-and-tickets`](https://qrxmaker.com/use-cases/events-and-tickets) | [`calendar`](https://qrxmaker.com/qr/calendar) | `2.5 × 2.5 cm` | `20–50 cm` | `SVG` |
| **Hotels & Hospitality** | [`/use-cases/hotels-and-hospitality`](https://qrxmaker.com/use-cases/hotels-and-hospitality) | [`wifi`](https://qrxmaker.com/qr/wifi) | `3.0 × 3.0 cm` | `25–45 cm` | `PDF` |
| **Gyms & Wellness Studios** | [`/use-cases/gym-and-wellness`](https://qrxmaker.com/use-cases/gym-and-wellness) | [`google-forms`](https://qrxmaker.com/qr/google-forms) | `3.5 × 3.5 cm` | `30–70 cm` | `SVG` |
| **Education & Classrooms** | [`/use-cases/education`](https://qrxmaker.com/use-cases/education) | [`pdf`](https://qrxmaker.com/qr/pdf) | `3.0 × 3.0 cm` | `30–120 cm` | `SVG` |
| **Clinics & Healthcare** | [`/use-cases/healthcare`](https://qrxmaker.com/use-cases/healthcare) | [`business-page`](https://qrxmaker.com/qr/business-page) | `3.0 × 3.0 cm` | `25–60 cm` | `PDF` |

### Print Mediums (4)

| Print Medium Guide | Live Route | Pre-Loaded Template | Min Print Size | Scan Distance | Recommended Format |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Business Cards** | [`/use-cases/business-cards`](https://qrxmaker.com/use-cases/business-cards) | [`vcard`](https://qrxmaker.com/qr/vcard) | `2.0 × 2.0 cm` | `15–30 cm` | `SVG` |
| **Product Packaging** | [`/use-cases/product-packaging`](https://qrxmaker.com/use-cases/product-packaging) | [`url`](https://qrxmaker.com/qr/url) | `2.0 × 2.0 cm` | `15–35 cm` | `SVG` |
| **Flyers & Posters** | [`/use-cases/flyers-and-posters`](https://qrxmaker.com/use-cases/flyers-and-posters) | [`url`](https://qrxmaker.com/qr/url) | `4.0 × 4.0 cm` | `50–150 cm` | `PDF` |
| **Stickers & Labels** | [`/use-cases/stickers-and-labels`](https://qrxmaker.com/use-cases/stickers-and-labels) | [`url`](https://qrxmaker.com/qr/url) | `2.0 × 2.0 cm` | `15–30 cm` | `SVG` |
