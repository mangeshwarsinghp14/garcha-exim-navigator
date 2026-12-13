# GARCHA EXIM Navigator

India export–import guide app — **no AI needed**, works offline, and **collects the latest DGFT & RBI rulings, foreign buyer leads and tenders every day** automatically.

## Open / install
- **Open in Chrome:** https://mangeshwarsinghp14.github.io/garcha-exim-navigator/
- **Install on phone (Android):** open the link in Chrome → ⋮ → **Install app** / **Add to Home screen**. Works offline after the first open; your data stays on your device (move it with *Backup & Export*).

## What's inside
**v11:** ⚠️ **Honest freshness.** When DGFT blocks the daily robot (it has returned 403 on most runs since late November 2026), the Updates page and the dashboard now say so in red, with each source's last successful read date and direct links to the official DGFT pages. The robot keeps a `lastOk` date per source and retries 3 times. The RoDTEP end date in `data/rules.json` now drives every RoDTEP mention; once it passes, the dashboard warns you to check DGFT for an extension before counting RoDTEP in a price. v10 stays on the `main` branch untouched.

**v10:** ↩️ **In-app navigation** · a Back button in the header (“← Back to Sell & Source”, or 🏠 Home when there is nothing to go back to); every page change and every step inside a page (Trade Map tab/product/country, Sell & Source sell/buy tab) is a Back step, and coming back restores that page's filters, opened sections and scroll position (phone back button / browser back too); opened sections stay open while you type or change settings; after a reload you return to the same place; ↑ Top button on long pages; “clear search” on Source by State/City.

**v9:** 💰 Sell & Source shows **price & costs per kg** for each line with a tracked product: most you can pay the supplier → **FCA your warehouse** (buyer's forwarder collects) → FOB Indian port → CIF buyer's port, against what that country pays on average (customs records); your own buying price and kg per container can be entered; ⚙️ cost settings (local charges, margin, freight per 20-ft by region); daily ₹/US$ rate (`scripts/fetch-fx.mjs` → `data/fx.json`); option to list buyers who can collect from your warehouse first (tenders, which need delivery, go last).

**v8:** 🔗 **Sell & Source** · one list: *what is wanted and where* (live tenders & buyer news, plus big buying countries where India sells little) with *where to procure it in India* in front (best-matching districts/clusters, export council, find-manufacturers link) · Buy-abroad view: what India imports most with the countries to procure from and their trade-promotion bodies · Share on WhatsApp.

**v7:** 🗺 **Trade Map — who buys & who sells what** · pick a product to see the biggest buying countries (with 1-year growth and how much they already buy from India), the biggest selling countries (India's rank and share), who supplies the top buyers, where India sells now and who sells to India · pick a country to see everything it buys and sells · **Best gaps for India**: big buyers that take under 5% from India for products India already sells well. Figures: UN Comtrade, 66 products (edit `data/trademap-products.json`).

**v6:** 🤝 Buyer Leads & Tenders (World Bank-funded tenders, EU TED supply tenders, news of foreign brands sourcing from India — unread items tagged *New*, with dates & deadline countdown) · 📈 Top Exports from India (30 groups, FY 2015-16 → FY 2025-26, where to source, who buys, price-check links) · 📍 Source by State / City (181 districts & clusters across all 36 states/UTs) · 📦 What to Import & From Where (26 import groups, supplier countries, official foreign trade-promotion bodies).

Also: Before-You-Start checklist · Trade Planner (type “export basmati rice to UK” → full flowchart with permissions, whom to meet, documents, money plan) · Step-by-step roadmaps · **Latest Rulings & Updates** · Shipment / licence / task trackers · Calculators (export price, import landed cost, CBM, FEMA deadline) · Documents library · Finance · Schemes · Procure & Sell · Markets & FTAs · Legal & Incoterms · Glossary with hover meanings.

## How it stays up to date (no AI)
- `.github/workflows/update-rulings.yml` runs twice a day (07:00 & 19:00 IST) on GitHub's free servers.
- `scripts/fetch-updates.mjs` reads **official sources only** (`data/sources.json`): DGFT Notifications, Public Notices, Trade Notices, Circulars; RBI Notifications & Press Releases (trade/forex only). Items are tagged by keywords (`data/watch.json`) and saved to `data/updates.json`; source health to `data/status.json`.
- `scripts/fetch-leads.mjs` collects buyer leads & tenders: World Bank procurement notices API (Invitation for Bids, goods & non-consulting services, India-based notices skipped), EU TED search API (supply contract notices, last 3 days), Google News RSS (foreign buyers sourcing from India). Saved to `data/leads.json` and `data/leads-status.json`; old/closed items drop off automatically.
- The app shows them on **📰 Latest Rulings & Updates**, with "New" and "Important" flags and a warning when an item may affect one of the app's built-in rules.
- **Rules sheet:** `data/rules.json` holds the facts the app calculates with (FEMA realisation months, RoDTEP end date, key rules, FTA list). When a ruling changes one of them, edit that line on GitHub (pencil icon) — every user gets the change on next open. Run the updater manually from *Actions → Update EXIM rulings → Run workflow*.

- `.github/workflows/update-trademap.yml` runs 4 times a day (03:10, 09:10, 15:10, 21:10 IST); each run `scripts/fetch-trademap.mjs` refreshes up to 20 products not updated in the last 6 days from the free UN Comtrade public API (no key, about 200 calls before a 20-minute pause), so every product is renewed about once a week; it moves to the newer year once ~90% of countries have reported it. Saved to `data/trademap.json` and `data/trademap-status.json`. To refresh everything at once: *Actions → Update Trade Map → Run workflow → tick “Refresh every product”* (it stops when the API quota runs out; later runs finish the rest).

## Source files
`index.html` (built app) is assembled from `shell.html` + `data.js` + `planner_data.js` + `prep_data.js` + `trade_data.js` + `app.js` (build: `python3 build_garcha.py .`). `manifest.webmanifest`, `sw.js`, icons = installable/offline app.

Guidance only — always open the official notification before acting.
© Mangeshwar Garcha (mangeshwarsinghp14) — All rights reserved.
