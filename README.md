# Shipped products: two web apps and an Android app

Three products taken from idea to live, on free-tier infrastructure and zero budget. Source code is private (commercial products); the links below are public.

| Product | What it does | Live | Status |
|---|---|---|---|
| **Suqtool** | Profit calculator for cash-on-delivery online stores | https://suqtool.pages.dev | Closed trial |
| **Suqtool app** | Android app of the same calculator | Debug build, shared with testers (no store listing) | Closed trial |
| **Taqrir** (تقرير) | Client-ready ad performance reports for media buyers | https://taqrir-report.pages.dev | Live, not yet announced |

![Suqtool home page](images/suqtool-home.png)

## Suqtool

Cash-on-delivery stores sell first and get paid on delivery, so the profit per order is not the sale price minus the product. Suqtool takes the sale price, shipping, product cost, return rate and the ad share per order, and shows the net profit per order and the loss on a returned order.

- **Site:** 109 pages in 15 languages (Arabic, English, French, German, Spanish, Italian, Portuguese, Turkish, Russian, Indonesian, Malay, Persian, Urdu, Bengali, Chinese), with per-language captions on the explainer videos.
- **App:** the same calculator as an installable Android app, offline first, sharing the site's design system.
- **Connectors:** WooCommerce with a read-only key (tested against a live test store), Shopify (in progress, not shipped), Meta Ads CSV import.
- **Validation:** run against 98,666 orders from the public Olist dataset; every figure matched an independent recalculation. Return handling was tested on a published synthetic copy, not on a real store's data.
- **Status:** closed trial through an invite form. No public launch, no revenue.

<p>
<img src="images/suqtool-mobile.png" width="300" alt="Suqtool on mobile">
</p>

## Taqrir (تقرير)

Media buyers rebuild the same campaign report by hand every week. Taqrir takes the numbers from Meta, Google, TikTok and Snapchat and produces a client-ready report with the client's logo, in Arabic or English, plus a short WhatsApp summary.

- Runs entirely in the browser: no account, no server, no network calls, data stays on the device.
- Exports a print-ready A4 PDF and plain text for WhatsApp.
- Installable as a PWA.
- Arabic and English interface, with Arabic numerals and separators handled on input and output.
- Tested with a 10,000-row stress run, input validation and injection checks.

![Taqrir landing page](images/taqrir-landing.png)

![Taqrir report form with demo data](images/taqrir-app.png)

## Tech

- **Suqtool site:** hand-written HTML, CSS and vanilla JavaScript, one static page per language, deployed on Cloudflare Pages. The invite form is a small Cloudflare Worker with KV storage, rate limiting and an admin page.
- **Suqtool app:** TypeScript, Vite and Capacitor with Android and iOS projects in the same repo. GitHub Actions builds the APK, runs UI tests on an Android emulator, runs a multi-hour soak test, and builds for the iOS simulator.
- **Taqrir:** single-page vanilla JavaScript with no build step, localStorage for saved reports, print CSS for the A4 PDF, and a PWA manifest.
- **Both sites:** SEO basics (sitemap, robots, per-page metadata), custom domain-free deployment, analytics without cookies.

## Honest status

- Both products are pre-revenue and were built and tested without paid services.
- The Android build is debug-signed and handed to testers directly. It is not on Google Play or any other store. iOS builds have only been run on a simulator, never on a device.
- The Shopify connector is not shipped.
- Taqrir is public and usable, but it has not been announced yet.
- Product source code is private. The site source for Suqtool and the full source of Taqrir are in private repositories.

## نبذة

ثلاثة منتجات وصلت من الفكرة إلى نسخة تعمل: موقع وأندرويد لحساب صافي ربح متاجر الدفع عند الاستلام (Suqtool)، وأداة عربية لتقارير أداء الحملات للميديا باير (تقرير). كله مبني ومختبر بدون ميزانية، والكود المصدري خاص.
