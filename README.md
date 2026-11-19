# Bidzaar Global — Smart Reverse-Bidding & Valuation Super App

## 1. Project Vision & Core Concept
A global, multi-category service, logistics, and pre-owned goods marketplace operating on a **Smart Reverse-Bidding & AI Price-Estimation Model** (inspired by inDrive). Before posting a request or listing an item, the platform's **Smart Rate Engine** automatically calculates a fair market price range, allowing users and providers to negotiate transparently in real time.

## 2. Monorepo Architecture (Enterprise Standard)
Designed identically to our production-grade architecture for maximum code reuse and type safety:
- `shared/` — Shared TypeScript schemas (Zod), API client contracts, currency/country registries, i18n (EN/UR with RTL support), and validation rules.
- `backend/` — Node.js + **Express 5**, PostgreSQL (Drizzle ORM / Supabase), WebSockets/Realtime Bidding Engine, Inngest background job queues, and Escrow wallet ledger.
- `web-frontend/` — **Next.js (App Router)** + **Tailwind CSS** (Customer portal, Provider dashboard, and Super Admin control panel).
- `mobile-app/` — **React Native (Expo)** standalone native iOS & Android apps for Customers and Service Providers.

## 3. Five Core Categories (Modular Feature-Flag Launch)
All 5 modules are built into the backend and UI from Day 1, controlled via Admin Feature Flags (`ACTIVE` vs `COMING_SOON`):
1. **Home Services & Maintenance (Phase 1 — Launch Active):** Electricians, plumbers, AC technicians, painters, and handymen.
2. **Intercity & Local Cargo / Freight (Phase 2):** Return-trip truck, Suzuki, and courier load matching.
3. **Construction Raw Materials & Wholesale (Phase 3):** Bulk quote requests for bricks, cement, sand, and steel.
4. **Event Management & Catering (Phase 4):** Custom event packages based on guest count, venue, and menu.
5. **Pre-Owned Goods Auction & Instant Offers (Phase 5):** Used mobiles, electronics, vehicles, and furniture with AI price valuation, live buyer bidding, and integrated Cargo delivery + Escrow protection.

## 4. Core Engines & Must-Have Features
- **Smart Fare & Valuation Engine:** Uses Google Maps Distance Matrix API, item condition/market benchmarks, and local demand to auto-suggest a **Recommended Fair Price** alongside safe **Min/Max Bid Limits**.
- **Real-Time Counter-Bidding:** Ultra-low latency WebSockets for live offers, counter-offers, timer-based bid expiry, and instant deal locking.
- **Escrow & Milestone Wallet:** Holds funds securely for high-value jobs (Construction, Events, Used Goods) and releases payment only upon OTP/photo-verified completion.
- **Global Localization & Multi-Currency:** Auto-detects user country (`PKR`, `AED`, `USD`, `GBP`), applies local tax rules, and switches between English and Urdu (RTL).
- **Trust & KYC Verification:** Mandatory ID verification (CNIC, Emirates ID, Passport/License), live selfie check, and weighted trust ratings.

## 5. What NOT to Include (Strict Guardrails)
- **No Fixed-Price Carts:** Do not build traditional static e-commerce checkout carts; every transaction must flow through the Offer/Counter-Offer negotiation engine.
- **No Unverified Cash Bypass for High-Value Deals:** High-ticket categories (Construction, Events, Used Goods) must enforce Escrow or token-locked leads to prevent off-platform fee evasion.

## 6. Recommended Tools & Integrations
- **Backend & DB:** Node.js, Express 5, PostgreSQL, Redis / Inngest (for bid expiration timers & notifications).
- **Frontend & Mobile:** Next.js, Tailwind CSS, React Native (Expo), Lucide Icons.
- **Maps & Geo:** Google Maps Platform (Places, Routes, Distance Matrix, Geo-fencing).
- **Payments & Messaging:** Stripe (Global), JazzCash / EasyPaisa / Raast (Pakistan), WhatsApp Business API + Firebase Push Notifications.
