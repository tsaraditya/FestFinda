# FestFinda

A festival discovery platform covering **1,633 festivals across 71 countries** — searchable by country, month, genre, price and age limit, available on the web and as an Android app.

🌐 **[www.festfinda.com](https://www.festfinda.com)**

---

## About

FestFinda was a freelance commission for **FestFinda Ltd**, founded by **Anna Dawson**. I worked as the sole developer, taking the product from concept through to release — architecture, data pipeline, front end, authentication, deployment and the Android build.

Every festival listing was verified individually against primary sources rather than scraped, so cancelled and defunct events don't linger in the results.

---

## Features

**Search and discovery**
- Filter 1,633 festivals by country, month, genre, price band and age restriction
- A–Z index across all listings
- Interactive location map for each festival
- Guided quiz for visitors who don't know what they're looking for

**Accounts and favourites**
- Email sign-up and sign-in
- Save festivals to a personal favourites list
- Guests can save favourites for 24 hours without an account, which merge into their profile if they later sign up
- Admin dashboard with access enforced server-side

**Platform**
- Installable as a Progressive Web App on desktop and mobile
- Works offline — previously viewed festivals and saved favourites stay available with no connection
- Published to the Google Play Store as a Trusted Web Activity, so the website and the app ship from one codebase
- Localised into 12 languages: English, Español, Italiano, Français, Deutsch, Polski, Cymraeg, Português, Nederlands, Українська, Română, Türkçe

**Privacy**
- Analytics run behind Google Consent Mode — nothing is tracked before a visitor consents
- Cookie consent banner across every public page
- UK GDPR compliant by design rather than retrofitted

---

## Built with

| Layer | Technology |
|---|---|
| Front end | HTML5, CSS3, vanilla JavaScript, Tailwind CSS |
| Auth & database | Supabase (PostgreSQL, Row Level Security) |
| Maps | Leaflet, OpenStreetMap, Nominatim geocoding |
| Build pipeline | Python |
| Hosting | Cloudflare |
| Mobile | Progressive Web App wrapped as a Trusted Web Activity |
| Analytics | Google Analytics 4 with Consent Mode |

No front-end framework. The site is statically generated, which keeps pages fast and the hosting footprint small.

---

## Architecture notes

The site is **statically generated**. A Python pipeline reads verified festival data and produces a standalone page per festival, plus the A–Z index. That means no server-side rendering at request time and no database query on a page view — pages are served straight from Cloudflare's edge.

**Security decisions worth calling out:**

- Admin privileges are checked **server-side** through a Postgres function, never read from browser-editable user metadata. A user cannot grant themselves admin access by editing local storage or a token payload.
- Row Level Security is enabled on user data, so the database enforces access rules independently of the front end.
- The service worker deliberately bypasses authentication and analytics endpoints, so nothing sensitive is ever written to the offline cache.

---

## Status

The web app is live. The Android app is in testing on the Google Play Store ahead of production release.

---

## Roadmap

- Accommodation affiliate integration across festival pages
- Outbound ticketing partnerships
- Paid listings for festival organisers
- Vendor and trader promotion

---

## Credits

Built by **Aditya Tsara** for **FestFinda Ltd**.

Concept and direction: **Anna Dawson**, Founder.

Festival data verified manually against official festival sources.

---

## Licence

© FestFinda Ltd. All rights reserved.

This repository is published for portfolio and reference purposes. The FestFinda name, branding and festival dataset remain the property of FestFinda Ltd.
