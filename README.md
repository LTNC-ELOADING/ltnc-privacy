# LTNC ELOADING APP

Mobile-first Web App/PWA starter for LTouch N Connect. Includes a local demo account and simulated workflows.

## Run locally
Open `index.html` in a browser. For PWA install/offline support, host the folder on HTTPS (or run a local static server).

Demo login:
- Mobile: `09067071745`
- Password: `1234`

## Included demo modules
- Login/sign-up, local demo account persistence
- OWNER / DEALER / RETAILER role views
- AP and LP demo wallet balances
- Load/promo SMS preview
- TV/Cable SMS preview
- LP and LOAD transfer SMS preview
- SIM activation simulation and bonus credit
- Retailer-to-Dealer demo level up
- Owner user creation, funds allocation, sales/transaction report
- Transaction history, receipt print, profile settings
- PWA manifest and service worker

## Important limitations — not production-ready
This is a front-end prototype. It does **not** connect to Smart, Globe, TM, DITO, GOMO, SATLITE, CIGNAL, GSAT, SIM registration/activation providers, or payment/fund-transfer gateways. SMS links only open the phone's messaging app; they do not prove that a transaction was accepted or fulfilled.

All data is stored in the browser's localStorage. It is not shared across devices, not securely authenticated, and can be edited/cleared by the device owner. Do not store real customer data, passwords, or real wallet funds here. Before live use, implement:
- Secure backend API + database and server-side wallet ledger
- Password hashing, sessions, role-based authorization, audit logs
- Idempotent transaction processing and provider callbacks/reconciliation
- Authorized reseller/gateway API credentials and approved promo catalogue
- SMS gateway/provider integration and signed transaction status
- Backup, privacy policy, terms, fraud controls and security testing

Facebook sign-in is a placeholder; it requires a Meta developer app and OAuth configuration.

## Android APK
This folder is a PWA-ready web project, not a signed APK. To package it as an Android app, use Capacitor:
1. Install Node.js and Android Studio.
2. In this folder run `npm install`.
3. Run `npx cap add android`.
4. Run `npx cap sync android`.
5. Run `npx cap open android`.
6. In Android Studio, build a signed APK (Build > Generate Signed Bundle / APK).

The Android project/build requires Android SDK tooling and signing credentials. Do not distribute an APK until production security and provider integrations are complete.
\n## Branding update\nThe login, signup and dashboard have been restyled to follow the supplied LTNC blue/gold reference images. The supplied brand header crop is in `assets/ltnc-brand.jpg`.\n
## SMS-only gateway workflow
- The app prepares SMS commands and opens the Android SMS composer for the selected gateway number.
- The user must review and tap Send in the SMS app.
- Sending/opening SMS does not prove the provider processed the request.
- Load and activation wallet changes remain pending until an OWNER manually verifies the gateway response and marks the transaction successful in the demo admin screen.
- This local manual confirmation is a prototype only. Production must use a server-side ledger, audit trail, authenticated owner access, and a trusted reconciliation process. Browser localStorage is not safe for real funds.

## Regular Load and Promo Load
- Choose `Regular Load` to enter a numeric amount, e.g. `100`; generated command: `09XXXXXXXXX 100`.
- Choose `Promo Load` to enter a provider keyword, e.g. `UTP15`, `GIGA50`, or `ALLTEXT10`; generated command: `09XXXXXXXXX UTP15`.
- Choose one of the configured SMS gateways: `225687`, `09501353795`, or `09999083566`.
- Promo price is shown only when a matching network/code exists in the local reference catalogue. Unknown promo price is recorded as 0 until verified; do not use this local prototype ledger for real-money accounting.

## Promo quick-select catalogue
- Promo buttons filter automatically by selected network.
- Tapping a promo button switches Load Type to Promo Load and fills the promo code field.
- Current local sample catalogue includes SMART: UTP15, GIGA50; GLOBE: ALLTEXT10; GOMO: GOMO99.
- These are sample codes only, not a live carrier catalogue. Confirm active codes, eligibility and pricing with the gateway/provider.

## Owner Promo Management
- Owner Admin Panel has Add, Edit and Delete controls for local promo catalogue entries.
- Each entry stores network, code and price and appears in the Load & Promo quick-select buttons for that network.
- Data persists in the current browser localStorage only. It does not sync to other users/devices.
- Promo prices and availability are owner-entered reference values, not verified live carrier data. Production requires server-side access control and a shared database.


## TV/Cable Promo Catalogue (sample entries)
- SATLITE: `S99` — reference price ₱99 (based on the sample command supplied).
- CIGNAL: `SD175` — reference price ₱175 (based on the sample command supplied).
- GSAT: `G99` — reference price ₱99 (based on the sample command supplied).
- TV/Cable page shows provider-specific quick-select buttons. Owner Admin Panel can add, edit, and delete catalogue entries.
- These codes/prices are only starter references from the supplied command examples, not verified live offers. Confirm active codes and current prices with the authorized gateway/provider.
