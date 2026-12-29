# Folksio Kit (`kit.folksio.com`)

A zero-build, zero-backend GitHub Pages hub hosting **16 free browser-based business tools** for founders, D2C sellers, and small businesses. Everything runs locally in your browser — no login required and no data leaves your device.

- **Live Hub:** [https://kit.folksio.com/](https://kit.folksio.com/)

## Tools Directory (16 Live Tools)

| Tool | Category | Path | What It Does |
| :--- | :--- | :--- | :--- |
| **Business Health Calculators** | Finance | `/tools/business-calculators/` | 4 core calculators: ROI, Working Capital, EBITDA, and Revenue Run Rate (RRR). |
| **CTC to In-Hand & Freelance Rate Calculator** | Finance | `/tools/ctc-freelance-calculator/` | Salary take-home estimator (FY 2025–26 / 2026–27 New Tax Regime) and freelance hourly/project rate calculator. |
| **Simple Expense & Profit Tracker** | Finance | `/tools/expense-tracker/` | Local income/expense ledger with monthly trend chart (Chart.js), category bars, CSV export, and JSON backup/restore. |
| **Business Goal & Daily Target Splitter** | Finance | `/tools/goal-splitter/` | Breaks monthly, quarterly, or yearly revenue goals into daily orders, weekly targets, and traffic goals. |
| **GST & Invoice Calculator** | Tax | `/tools/gst-calculator/` | India GST 2.0 (0%, 5%, 18%, 40%, plus special & legacy rates) inclusive/exclusive calculator, CGST/SGST/IGST splits, Rule 46 invoice builder, and rate/HSN reference. |
| **Simple Invoice & Quotation Generator** | Tax | `/tools/invoice-generator/` | Standalone Tax Invoice (Rule 46), Quotation, and Bill of Supply (Rule 49) generator with logo upload, live UPI QR, JSON save/load, and A4 PDF print. |
| **Universal Product Pricing & Profit Calculator** | Pricing | `/tools/pricing-calculator/` | Unit economics, net/gross margin, break-even price, safe discount limits, bundle check, and profit-rescue levers. |
| **COD vs. Prepaid Profit Simulator** | Pricing | `/tools/cod-prepaid-simulator/` | Simulates RTO and courier fees per 100 orders, finds the break-even prepaid discount, and models shifting COD share to Prepaid. |
| **Bundle & Offer Builder** | Pricing | `/tools/bundle-offer-builder/` | Compares Single Unit, Buy 2 Get X% Off, Buy 2 Get 1 Free (`33.3%` off), and Custom Combo margins side-by-side. |
| **Meta / Google Ads Budget & ROAS Planner** | Marketing | `/tools/ads-budget-planner/` | Reverse-funnel planner from revenue goal to daily ad spend, max safe CPA, break-even ROAS, and CVR sensitivity. |
| **WhatsApp Link & Template Builder** | Marketing | `/tools/whatsapp-link-builder/` | Official `wa.me` click-to-chat links, 6 message templates, formatting toolbar, live preview bubble, HTML snippet, and QR PNG download. |
| **Reorder Point & Stock Alert Calculator** | Operations | `/tools/reorder-point-calculator/` | Simple & precise safety stock, reorder point, stockout/order-by dates, and a local 10-SKU tracker with CSV export. |
| **MOQ & Cash Flow Planner** | Operations | `/tools/moq-cashflow-planner/` | Cash payback days, weekly cash balance timeline, and Quote A vs. Quote B bulk comparison. |
| **Shipping Volumetric Weight Calculator** | Operations | `/tools/volumetric-weight-calculator/` | Courier chargeable weight (`5000`/`6000`/`4000` divisors, `0.5 kg`/`1 kg` slabs, ≤1 kg flyer rule), multi-box totals, and box-height optimizer. |
| **UPI QR & Payment Link Generator** | Utilities | `/tools/upi-qr-generator/` | NPCI-compliant `upi://pay?` links, scannable QR PNG download, WhatsApp share, and printable counter standee. |
| **Percentage, Markup & Discount Cheat Sheet** | Utilities | `/tools/percentage-cheat-sheet/` | 6 instant mini-calculators including stacked discounts, reverse discounts, and Markup vs. Margin converter. |

## Repository Structure

```text
.
├── .nojekyll
├── CNAME                                    # kit.folksio.com
├── README.md
├── index.html                               # Searchable & filterable tools directory
└── tools/
    ├── ads-budget-planner/index.html
    ├── bundle-offer-builder/index.html
    ├── business-calculators/index.html
    ├── cod-prepaid-simulator/index.html
    ├── ctc-freelance-calculator/index.html
    ├── expense-tracker/index.html
    ├── goal-splitter/index.html
    ├── gst-calculator/index.html
    ├── invoice-generator/index.html
    ├── moq-cashflow-planner/index.html
    ├── percentage-cheat-sheet/index.html
    ├── pricing-calculator/index.html
    ├── reorder-point-calculator/index.html
    ├── upi-qr-generator/index.html
    ├── volumetric-weight-calculator/index.html
    └── whatsapp-link-builder/index.html
```

## Shared Conventions

- **Stack:** Zero build step — self-contained HTML files using Tailwind CSS CDN (`3.4.17`), Google Fonts (`Inter`), and Lucide Icons (`0.460.0`), plus `qrcodejs` (`1.0.0`) and `Chart.js` (`4.4.1`) only where needed.
- **Local storage:** Global kebab-case keys prefixed with `folksio-`, all wrapped in `try/catch`:
  - `folksio-currency` (shared across Business Health Calculators, Pricing Calculator, Percentage Cheat Sheet, and Goal Splitter)
  - `folksio-gst-invoice-draft-v1`
  - `folksio-invoice-gen-draft-v1`
  - `folksio-upi-id` & `folksio-business-name`
  - `folksio-reorder-skus-v1`
  - `folksio-expenses-v1`
- **Privacy & compatibility:** No backend, no `alert()`/`confirm()`/`prompt()`, `execCommand('copy')` fallbacks, responsive layouts from mobile (`375px`) to desktop, and clean A4 print CSS (`@page { margin: 0 }` with inner page padding).

## Adding a New Tool

1. Create `tools/<your-tool-slug>/index.html`.
2. Add a matching entry to the `TOOLS` array in `index.html`:
   ```js
   {
     title: 'Your Tool Name',
     description: 'Short one-line plain-English description.',
     category: 'Finance', // Finance | Tax | Pricing | Marketing | Operations | Utilities
     href: './tools/<your-tool-slug>/',
     icon: 'calculator', // any Lucide icon name
     status: 'live',
   },
   ```
3. Commit and push to `main`. GitHub Pages publishes it automatically to `https://kit.folksio.com/tools/<your-tool-slug>/`.

## Hosting on GitHub Pages

1. Keep `.nojekyll` (empty marker file) and `CNAME` (`kit.folksio.com`) in the repository root.
2. Push changes to `main`.
3. In GitHub, open **Settings → Pages**, deploy from branch **`main`** → **`/ (root)`**, and configure your DNS CNAME record for `kit.folksio.com`.
