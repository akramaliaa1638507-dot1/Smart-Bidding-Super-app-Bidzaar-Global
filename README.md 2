# Bidzaar Global — Smart Reverse-Bidding Super App

## 1. Project Vision
A global, multi-category service and logistics marketplace operating on a **Smart Reverse-Bidding & Price-Estimation Model** (inspired by inDrive). Users receive an AI/algorithm-calculated fair market price before posting a job, can adjust their offer within safe minimum/maximum limits, and receive real-time counter-offers from verified providers.

## 2. Launch Strategy (Modular & Phased)
- **Architecture:** Built from Day 1 for global scale (Multi-currency, Multi-language with RTL support, Geo-fencing, and Country-based commission rules).
- **UI Strategy:** All 4 categories exist in the codebase from Day 1, controlled via Admin Feature Flags (`ACTIVE` vs `COMING_SOON`).
  - **Phase 1 (Launch):** Home Services & Maintenance (Electrician, Plumber, AC Repair, Painter).
  - **Phase 2:** Intercity & Local Cargo / Freight (Return-trip truck & Suzuki matching).
  - **Phase 3:** Construction Raw Materials & Wholesale Supply (Bulk quotes for cement, bricks, steel).
  - **Phase 4:** Event Management & Catering (Custom packages based on guest count & menu).

## 3. Core Engine: Smart Fare & Rate Estimator
- **Auto-Rate Calculation:** Uses distance (Maps API), item/service base rates, and local market data to suggest a **Recommended Fair Price**.
- **Flexible Offer Slider:** Shows the user the **Minimum Allowed Offer** (to protect provider earnings) and lets them bid lower or higher.
- **Real-Time Counter-Bidding:** Powered by WebSockets/Realtime engine for instant back-and-forth negotiation.

## 4. Trust, Safety & Monetization
- **Verification (KYC):** Global ID verification (CNIC, Emirates ID, Passport/License) and background checks.
- **Escrow Payments:** Secure payment holding for high-value jobs (Construction & Events) released upon milestone completion.
- **Revenue Streams:** 8%–15% commission on services, Lead/Bid tokens for bulk suppliers, and Featured Provider subscriptions.

## 5. Recommended Tech Stack
- **Mobile & Web:** React Native (Expo) + Next.js (TypeScript)
- **Backend & Realtime:** Node.js / Express + PostgreSQL + WebSockets / Supabase Realtime
- **Maps & Payments:** Google Maps Platform + Stripe / Local Gateways (JazzCash, EasyPaisa, Raast)
