# AION Industrial Supply — B2B Safety Lighting Portal + Partner Factory Console

Static, bright-toned English B2B portal for factory-direct industrial safety lighting, with an automated HS-mapped DDP/FOB landed-cost quote engine, plus a bilingual (中文 / English) Partner Factory Console (`dashboard.html`) built around **AION's three proprietary engines**:

1. **AION Buyer Radar Engine** — B2B buyer targeting & outreach telemetry (DEMO / PILOT PREVIEW sample data; live RFQs surface automatically).
2. **AION Precision Landed-Cost & Compliance Engine** — HS 8512.20 / 8531.80 duty matrix, weight-tiered freight, destination VAT/GST, formal `RFQ-YYYYMMDD-XXXX` proforma quote, 10% partner commission ledger.
3. **AION GEO-Search & Shorts Distribution Engine** — JSON-LD / `llms.txt` / `sitemap.xml` / `robots.txt` readiness checks + **Factory Video Submission → English YouTube Shorts production queue**.

The public buyer page never exposes the partner factory name or factory model codes.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Buyer portal: 4 real-photo product cards with galleries & tier pricing, interactive DDP/FOB quote builder (product lines, destination, incoterm, freight mode, engraving, OEM packaging, VAT-registered toggle), print-ready formal proforma quote sheet (`@media print`), RFQ form (validation → localStorage → FormSubmit relay to `tnc.studio1@gmail.com` with receipt + mailto fallback), duty matrix table, FAQ, 3 JSON-LD blocks, and a floating **24/7 B2B AI Technical Sales Advisor** chat widget (rule engine over the live page data + `calcQuote`, 4 quick-prompt chips, in-chat “Generate Formal Quote” / “Submit RFQ”, logs inquiries to `aion_b2b_chat_inquiries_v1`). |
| `dashboard.html` | Partner Factory Console (bilingual 中文 / English toggle) with a compact header (Brand + Live Portal link + 中/EN) and a **sticky 4-tab top navigation bar** — only the active section is shown (wraps 2×2 on 390px mobile without horizontal overflow). **Tab 1 概览与买家雷达 / Overview & Buyer Radar**: hero + live portal status, KPI cards, **Target Market Alignment** card (read-only AION AI Recommended Markets with concrete OSHA/EU 2023/1230/cold-chain/mining reasons + interactive Factory Preferred Target Markets: 9 preset toggles USA / Germany-EU / UK / Canada / Australia / Japan / South Korea / Middle East / Brazil, custom country add/remove and notes, saved to `aion_factory_preferred_markets_v1` with instant ✓ 已保存 feedback and reflected in the Buyer Radar priority pill), Buyer Radar funnel & segment table (DEMO / PILOT PREVIEW), Captured Buyer Inquiries / AI Advisor chat log. **Tab 2 报价与出口退税 / RFQs, Commission & Tax Rebate**: Engine 2 telemetry, Live RFQ Leads + 10% Commission Ledger (live from localStorage; falls back to labelled DEMO rows), China Export Tax Rebate & Net RMB Profit Calculator, **Country-by-Country Export Landed Price, Duty & Tax Comparison** (linked to the calculator's product & quantity; 7 markets USA / Germany-EU / UK / Canada / Australia / South Korea / Japan; reuses index.html's verbatim `calcQuote` core; air DDP freight, import duty rate & est. duty, VAT/GST with recoverable note, final buyer DDP USD/unit & total; labelled reference estimate for HS 8512.20 / 8531.80) and the **🧰 老板百宝箱 / Factory Boss Export Toolkit** (zero external network): multi-currency converter (CNY ↔ USD/EUR/GBP/CAD/AUD/KRW/JPY, editable rates, RMB +¥0.10 appreciation order-profit sensitivity), volumetric weight (L×W×H÷5000) & 20GP/40HQ container load calculator, live global buyer clocks (NYC, Los Angeles, Berlin, London, Sydney, Seoul, Tokyo, Shanghai; business hours 09:00–17:30) and a 1-click printable English Proforma Invoice (PI) generator. **Tab 3 短视频与GEO / Shorts & GEO Engine**: GEO 4/4 checks (real fetch of `index.html`, `llms.txt`, `sitemap.xml`, `robots.txt`), Factory Video Submission (local file preview or Baidu Netdisk / 1688 / WeChat / Google Drive link → `aion_shorts_queue_v1`), Shorts Production & YouTube Upload Pipeline. **Tab 4 行业与竞争动态 / Market & Competitor Intel**: 2 inner tabs — Global Safety Regulations and China Domestic Competitor Export Watch. |
| `assets/*.webp` | 16 real product photographs sourced from the factory's public product pages (`xrllamp.com` / `xrlledlight.com`); caption band cropped where needed; no factory branding visible. Compressed to lightweight WebP (`<= 45KB` per image, ~584 KB total, down from ~1.33 MB JPEG) for instant loading in mainland China. |
| `llms.txt` | GEO AI-crawler index: products, tier pricing, HS-mapped duty matrix, freight tiers, FX, quote format. |
| `sitemap.xml`, `robots.txt` | GEO files. |
| `preview-mobile.html` | Helper page that frames `index.html` / `dashboard.html` in a 390×844 iframe (noindex) for mobile QA screenshots. |
| `vercel.json` | `cleanUrls: false` so `/dashboard.html` and `/index.html` serve HTTP 200 directly. |
| `verify.py` | Verification harness (297 checks): zero external font/CDN hosts + local system font stack (China loading), WebP asset budget ≤45KB + `loading="lazy"` on below-the-fold images, 4-tab dashboard switching, Target Market Alignment, Country Comparison (incl. South Korea / Japan), Factory Boss Export Toolkit (currency, volumetric/container, clocks, PI) in quickjs, plus html5lib strict parse, JS validity (esprima), **calc engine compared against an independent Python reference across 9,472 scenarios**, rebate calculator vs Python reference (888 scenarios, exact fen), hand-computed edges incl. KR/JP + invariants, quickjs DOM-shim tests for both pages incl. the AI advisor chat, dashboard briefing tabs, QuickJS DOM-shim tests for the rebate calculator and bilingual labels, responsive/print CSS checks. |
| `verification.txt` | Captured output of the last `verify.py` run. |

## Calculator rules (2026 schedules, China origin)

- **Products (FOB baseline, USD/unit)**
  - Virtual Laser Safety Line Projector — HS **8512.20** — 1–4 $79 · 5–19 $69 · 20–49 $64 · 50+ $59 — 0.8 kg
  - Overhead Crane LED Safety Warning Light — HS **8531.80** — 1–4 $149 · 5–19 $135 · 20–49 $125 · 50+ $115 — 5.0 kg
  - AI Forklift Pedestrian Detection System — HS **8531.80** — 1–4 $269 · 5–19 $249 · 20–49 $235 · 50+ $219 — 6.5 kg
  - Forklift Red/Blue Zone & U-Shaped LED Safety Light — HS **8512.20** — 1–4 $39 · 5–19 $35 · 20–49 $31 · 50+ $28 — 1.2 kg
- **Options**: laser logo engraving $2.50/unit under 50 units → FREE at 50+; OEM packaging $150 setup under 100 units → FREE at 100+.
- **Freight tiers (air express)**: parcel <5 kg (min $39 / sea-air min $70) → standard 5–49.9 kg → consolidation 50–99.9 kg → wholesale 100–299.9 kg (−10%) → container-load 300+ kg (−20%). Rates $/kg: US 12.50 · UK 13.50 · EU 13.00 · CA 14.00 · AU 11.50 · KR 8.50 · JP 9.50 (sea-air = 55%).
- **Duty matrix** (per HS line; CIF basis for UK/EU/KR/JP):
  - US: 8512.20 **40.0%** (2.5% MFN + 25% §301 List 3 + 12.5% §301 2026) · 8531.80 **20.0%** (MFN Free + 7.5% §301 List 4A + 12.5%) · + MPF 0.3464% · entry $25 · no de minimis.
  - UK: 8512.20 2.0% / 8531.80 0.0% above £135; ≤ £135 duty-free, VAT at POS; Import VAT 20%; entry $15.
  - EU (DE 19% / NL 21%): 8512.20 2.7% / 8531.80 0.0% above €150; ≤ €150 €3 flat per HS category; + €2 handling per HS category; entry $12.
  - Canada: 0% / 0%; GST 5%; entry $18.
  - Australia: ChAFTA Free (8512.20 general 5% without CoO) / 0%; GST 10%; ≤ A$1,000 GST at POS; entry A$98 ≈ $64.47.
  - South Korea: 8512.20 / 8531.80 **8.0% MFN** on CIF — **0% with a China–Korea FTA Certificate of Origin (中韩FTA原产地证)**; Korea VAT 10% (recoverable); entry $15.
  - Japan: 8512.20 / 8531.80 **0.0% MFN** (RCEP / industrial LED & warning light); Japan Consumption Tax (JCT) 10% (recoverable); entry $15.
- **FX planning rates**: 1 USD = £0.79 · €0.92 · C$1.38 · A$1.52 · ₩1,380 · ¥155.
- All math is done in integer cents with half-up rounding; totals always equal the sum of the itemised rows.

## localStorage keys

`aion_b2b_rfq_leads_v1` (RFQ leads) · `aion_b2b_quotes_v1` (quote snapshots) · `aion_b2b_chat_inquiries_v1` (AI advisor chat inquiries) · `aion_shorts_queue_v1` (Shorts production queue) · `aion_dashboard_lang_v1` (dashboard language) · `aion_factory_preferred_markets_v1` (factory preferred target markets: `{markets:[], custom:[], notes:""}`).

## Verify

```bash
cd b2b-safety-portal
python3 verify.py            # exit 0 = all passed; --quiet to hide PASS lines
```

## Deploy

100% static HTML/CSS/JS — zip `index.html`, `dashboard.html`, `llms.txt`, `sitemap.xml`, `robots.txt`, `assets/*.webp` (no build step) and drop onto Vercel / Netlify Drop / Cloudflare Pages. Live canonical URLs are recorded in `docs/AION-CHRONICLE.md` (Vercel: `https://aion-industrial-supply.vercel.app/`; GitHub Pages mainland-China test mirror: `https://dok53594-wq.github.io/aion-industrial-supply/`). For mainland-China access without a VPN, point a custom domain at Cloudflare Pages (the site is fully portable with zero server-side dependency).
