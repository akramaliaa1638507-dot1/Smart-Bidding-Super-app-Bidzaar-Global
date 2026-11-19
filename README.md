# Bidzaar Global — Smart Reverse-Bidding & Valuation Super App

## 1. Project Vision & Core Concept
A global, multi-category service, logistics, and pre-owned goods marketplace operating on a **Smart Reverse-Bidding & AI Price-Estimation Model** (inspired by inDrive). Before posting a request or listing an item, the platform's **Smart Rate Engine** calculates a fair market price range, allowing users and providers to negotiate transparently in real time.

## 2. Enterprise Monorepo Architecture (ChatDukan Standard)
Built using **Turborepo** with strict TypeScript sharing, modular feature flags, and enterprise security:
- `shared/` — Centralized Zod schemas, API client contracts, currency/country registries, i18n (EN/UR with RTL guard tests), and validation rules.
- `backend/` — **Node.js + Express 5**, PostgreSQL, `pg-boss` job queue (for bid timers & notifications), WebSockets/Realtime Bidding Engine, and Escrow ledger.
- `supabase/` — Dedicated database migrations, Row-Level Security (RLS), and multi-tenant isolation SQL test suites.
- `web-frontend/` — **Next.js (App Router)** + **Tailwind CSS** (Customer web app, Provider portal, and Super Admin dashboard).
- `mobile/` — **React Native (Expo)** + **NativeWind** standalone iOS & Android apps for Customers and Providers.

## 3. Five Core Categories (Modular Feature-Flag Launch)
All 5 categories are built into the backend and UI from Day 1, controlled via Admin Feature Flags (`ACTIVE` vs `COMING_SOON`):
1. **Home Services & Maintenance (Phase 1 — Launch Active):** Electricians, plumbers, AC technicians, painters, and handymen.
2. **Intercity & Local Cargo / Freight (Phase 2):** Return-trip truck, Suzuki, and courier load matching.
3. **Construction Raw Materials & Wholesale (Phase 3):** Bulk quote requests for bricks, cement, sand, and steel.
4. **Event Management & Catering (Phase 4):** Custom event packages based on guest count, venue, and menu.
5. **Pre-Owned Goods Auction & Instant Offers (Phase 5):** Used mobiles, electronics, vehicles, and furniture with AI price valuation, live buyer bidding, and integrated Cargo delivery + Escrow protection.

## 4. Specialized Tools & Engines to Include
- **Smart Fare & Valuation Engine:** Google Maps Distance Matrix API + AI market benchmarking to auto-suggest **Recommended Fair Price** and safe **Min/Max Bid Limits**.
- **Real-Time Bidding & Geo-Matching:** PostGIS (geospatial database queries) + Redis/WebSockets for instant nearby provider matching and live counter-offers.
- **Escrow & Split-Payment Engine:** Stripe Connect / Local Gateways (JazzCash, EasyPaisa, Raast) with OTP/photo-verified payment release.
- **KYC & Identity Verification:** Sumsub / Onfido API integration for global ID cards (CNIC, Emirates ID, Passport) and live selfie checks.
- **Enterprise Security & CI/CD:** Envelope encryption for sensitive secrets, Gitleaks secret scanning, CodeQL security analysis, and Knip dead-code detection.

## 5. What NOT to Include (Strict Guardrails)
- **No Fixed-Price E-Commerce Carts:** Every deal must go through the Offer/Counter-Offer negotiation flow.
- **No Off-Platform Cash Bypass on High-Value Deals:** Construction, Events, and Used Goods must enforce Escrow or token-locked leads.
