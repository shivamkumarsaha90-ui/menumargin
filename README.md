# MenuMargin — Delivery App Profit & Menu Pricing Calculator

Calculate realistic profit per order, platform commissions, GST on service fees, discounts, ad spend, TCS/TDS cash-flow withholding, and safe menu prices for food delivery orders directly from your phone.

## Live App
https://shivamkumarsaha90-ui.github.io/menumargin/

## Highlights
- **No login required** — runs locally in your browser
- **Installable PWA** — Android (Chrome -> Install app) & iPhone (Safari -> Add to Home Screen)
- **Offline-ready** — Service Worker v3 with network-first HTML updates
- **4 Core Modules:**
  - **Calculator:** Real payout breakdown, money-flow bar, Safe Menu Price solver (rounded to practical `9` endings), Max Safe Discount %
  - **Menu Matrix:** Multi-dish costing table, duplicate detection, weighted KPIs, formula-safe CSV export, WhatsApp summary, and Print / Save Audit PDF
  - **Break-Even Lab:** `0% -> 50%` inline SVG discount stress-test chart, Red Zone cliff badge, and monthly profit impact at 10/25/50 orders/day
  - **Launch & Audits:** Top-10 Best-Sellers Pricing Audit (`₹499`), Full Menu Redesign (`₹1,299`), Ready India Starter Pack (`₹299`), local waitlist, and Owner Setup + Security Self-Check drawer

## Security Architecture
- Zero external JavaScript/CSS CDN dependencies
- Strict Content Security Policy (`<meta http-equiv="Content-Security-Policy">`)
- Output escaping (`escHtml`) + DOM APIs (`textContent`) to prevent XSS
- Strict numeric clamping (`Discount %` locked to `0–100`)
- Prototype-pollution-safe JSON parsing (`safeJsonParse`)
- URL/UPI/WhatsApp/Email/Instagram validation + `rel="noopener noreferrer"` on outbound links
- Formula-injection protection (`csvCell`) on CSV exports
- Local-only user data (`localStorage`) — no MenuMargin backend database

## Ownership & Copyright
© 2026 MenuMargin. All rights reserved.
This source code and app are proprietary. Do not copy, redistribute, or resell without written permission.

## Disclaimer
MenuMargin is an independent tool and is not affiliated with, endorsed by, or connected to Zomato, Swiggy, DoorDash, Uber Eats, or any other delivery platform.

All payout, profit, fee, GST, TCS/TDS, and break-even calculations are estimates for planning and educational purposes only. Actual deductions vary by contract, city, tax status, and settlement cycle—always confirm final figures against your official weekly payout statement and a qualified CA.

## Privacy Notice
Menu items, costs, and calculator inputs stay locally in your browser (`localStorage`) and are not sent to any MenuMargin server. If you voluntarily contact support or submit an external form, WhatsApp message, or payment link, that information is handled under the respective third-party platform's privacy policy and used only to respond to your request or deliver purchased services/files.
